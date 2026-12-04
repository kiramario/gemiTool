# 需求分析

在完成第一层（视频信息诊断）后，用户要求实现第二层：在 VideoSlim 里增加「目标体积反算」功能。用户希望输入目标体积（如 1GB），工具自动算出所需视频码率，并一键填入「⑤ 自定义参数」，从而把"为什么这么大"的诊断进一步变成"压到指定体积"的可执行参数。

# 方案调研

考虑过两种填参方式：

1. **直接填入码率（-b:v）**：需要改造 `Get-EncodeArgs` 支持码率模式（ABR），改动编码核心，风险高；且 VideoSlim 现有全部场景都是 CRF 模式，混用会破坏一致性。放弃。
2. **反算码率 → 映射到推荐 CRF → 填入现有 CRF 下拉**（选用）：保持编码核心不变，只做"码率→CRF"的经验映射，填入编码器/CRF/色深/分辨率/容器。类似 Java：不改底层 Encoder 接口，只在配置层（Config DTO）做一次值转换；像 Python 里把 kbps 经过一个 lookup table 映射成 CRF 档位。

"码率→CRF"不是精确对应（高度依赖内容复杂度），因此映射采用"按像素归一化 + 保守取档"（选体积不超标的档位），并在 UI 明确标注"经验估算；精确命中需 2-pass（第三层）"。

生活化类比：这就像按"目标行李重量"倒推"该买多大的箱子"——先扣掉必带物品（音频/字幕预留），再按经验选一个箱子规格（CRF 档位），但不能保证分毫不差。

# 方案确认

在视频信息面板下方新增「按目标体积反算码率」区：目标体积输入框 + 「计算码率」按钮 + 结果说明 + 「填入自定义参数」按钮。新增纯函数 `Calculate-TargetBitrate`（反算）与 `Apply-BitrateToCustom`（填参），均通过 `$script:fnXxx` 委托调用（遵守本项目 dot-source 作用域约定）。不改 `Get-EncodeArgs` 编码核心、不改状态机。

# 方案详细说明

反算公式：
```
目标字节 = TargetGB × 1GB
可用字节 = 目标字节 × 0.95          (5% 容器开销预留)
总码率(kbps) = 可用字节 × 8 / 时长秒 / 1000
视频码率 = 总码率 − 音频预留(128k) − 字幕预留(每条约20k，第一层 SubCount)
```

码率→CRF 映射：以 1920×1080 为基准的 x265 medium 经验表（CRF18≈8000k … CRF44≈90k），按源像素数归一化后，取"表中首个 ≤ 归一化码率"的档位（保守，保证体积不超）。填参时：编码器=HEVC libx265，CRF=推荐档，色深沿用源（10bit 源保持 10bit，避免色带），分辨率=原分辨率（不糊的关键），容器=MKV（保 PGS 字幕），音频=AAC 128k。

关键约束：反算只依赖第一层已采集的 `DurationSec / Width / Height / SubCount / Depth`，不新增 ffprobe 调用；函数在同一脚本作用域定义，绑定 `$script:fnXxx` 供事件回调使用。

# 代码修改点

## 修改

1. `Tools/VideoSlim.ps1` — XAML：在 `TxtInfo` 后新增「按目标体积反算码率」Border 区（`TxtTargetGB` / `BtnCalcBitrate` / `TxtBitrateResult` / `BtnApplyBitrate`）。
2. `Tools/VideoSlim.ps1` — 新增 `Calculate-TargetBitrate`、`Apply-BitrateToCustom` 两个函数（放在 `Format-VideoInfo` 之后）。
3. `Tools/VideoSlim.ps1` — 控件引用区：新增三个控件引用；委托绑定区：新增两个委托；事件绑定区：新增两个按钮点击处理。
4. `Tools/VideoSlim.ps1` — 状态变量区：新增 `$script:LastBitrateResult`。

## 新增

1. `docs/20261204_vslim_target_bitrate.md` — 本变更文档。

## 删除

无。

# commit信息

1). 新增目标体积反算码率区，反算视频码率并映射到推荐 CRF
2). 一键填入自定义参数（编码器/CRF/色深/原分辨率/MKV），并记录反算结果
