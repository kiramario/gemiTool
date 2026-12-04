# 需求分析

用户希望把此前手动做的「视频体积诊断」能力固化进 VideoSlim 工具：选一个视频后，信息面板除了现有编码/码率/分辨率，还要能直接说明「为什么这么大」，并展示帧率、Profile、字幕流（数量/语言/类型）等信息，为后续「按目标体积压缩」打基础。本次只做第一层（信息分析增强），不涉及压缩参数自动填入和 2-pass 编码。

用户明确要求：先做第一层，试用后再决定是否继续第二/三层。

# 方案调研

考虑过三种方案：

1. **新增独立「分析」按钮 + 独立面板**：另起一套 ffprobe 调用和 UI。优点是与现有逻辑解耦；缺点是重复探测同一文件（慢），且信息割裂。类比 Java：等于另建一个 Service 重复查同一份数据，不如复用已有 DTO。
2. **扩展现有 `Get-VideoInfo` / `Format-VideoInfo`**（选用）：现有 `Get-VideoInfo` 已经用一次 ffprobe JSON 拿到 format + streams，字幕流、Profile、帧率都在同一份 JSON 里，只需多取几个字段；展示复用 `TxtInfo`。类比 Python：在已有 dict 上多塞几个 key，而不是再写一个解析函数；JS 里等同于扩展已有对象的属性，不改数据流。
3. **引入 MediaInfo CLI**：数据更全，但要新增外部依赖，与「纯 ffmpeg/ffprobe」现状冲突，放弃。

字幕体积统计需要 `-show_packets` 扫全片，代价高。第一层权衡后只做「字幕条数 / 语言 / 类型」，不做精确体积；诊断结论聚焦「时长 × 码率」这个体积主因，这也是用户案例的真实原因。

生活化类比：诊断「箱子为什么重」不需要把每件物品单独称重（逐包扫描），看「装了多久（时长）× 每单位密度（码率）」就能得出主要结论。

# 方案确认

采用方案 2：在 `Get-VideoInfo` 现有 ffprobe JSON 解析中补充 FrameRate / Profile / AudioChannels / SubCount / SubDescs 字段；在 `Format-VideoInfo` 中补充展示与「体积诊断结论」；把 `TxtInfo` 高度从 150 调到 230 以容纳新增内容。不新增外部依赖、不改编码状态机、不改委托结构（函数原地扩展，现有委托绑定自动生效）。

# 方案详细说明

数据流：选文件 → `Show-Info` → `Get-VideoInfo`（扩展字段）→ `$script:CurrentInfo` → `Format-VideoInfo`（扩展展示）→ `TxtInfo`。

关键约束：`Get-VideoInfo` 可能跨 Runspace 执行，只能依赖 `$Ctx` 传入的函数表；本次新增字段全部在已有函数体内就地解析 ffprobe JSON，不新增跨线程调用，因此无需改动 `Ctx.Fns`。

帧率换算：`r_frame_rate` 形如 `24000/1001`，转为小数并保留 3 位（23.976fps）；无效值留空。

诊断结论计算：取 `$Info.TotalBitrateKbps`（缺失时 `Complete-VideoInfo` 会按体积/时长估算）与 `$Info.DurationSec`，输出「X 分钟 × Y Mbps ≈ Z GB」，并指出体积主因是时长与码率的乘积、字幕通常占比较小；码率为估算值时标注「约」。

# 代码修改点

## 修改

1. `Tools/VideoSlim.ps1` — `Get-VideoInfo`：`$info` 初始化新增 FrameRate / Profile / AudioChannels / SubCount / SubDescs 字段；ffprobe JSON 分支中从视频流读取 profile 与 r_frame_rate、从音频流读取 channels、统计 subtitle 流并拼接语言/类型描述。
2. `Tools/VideoSlim.ps1` — `Format-VideoInfo`：新增「帧率 / Profile」「字幕条数与语言类型」「体积诊断结论」三行；诊断使用时长 × 码率推算，估算值加「约」。
3. `Tools/VideoSlim.ps1` — XAML `TxtInfo`：Height 150 → 230。

## 新增

1. `docs/20261204_vslim_media_analysis.md` — 本变更文档。

## 删除

无。

# commit信息

1). VideoSlim 视频信息增强：采集帧率/Profile/声道/字幕流并输出体积诊断结论
2). 调高信息面板高度以容纳新增内容
