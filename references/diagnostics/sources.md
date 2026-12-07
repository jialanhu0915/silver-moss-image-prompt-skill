# 出处与证据等级

本 skill 的证据分五级（下表）；带出处或等级标记的条目按其标记使用，**没有标注来源的断言，一律视为作者未验证的个人偏好。**已标注的条目以【官方】与【推断】为主；【实测】自 2026-10 起有同 seed A/B 记录，见 §五，但只有单 seed、单一权重，属方向性证据。

| 标记 | 含义 | 你需要做什么 |
| :--- | :--- | :--- |
| 【官方】 | 可在 MOSS-Image 官方仓库原文中找到 | 直接用 |
| 【推断】 | 由官方事实 + 通用知识推出的机制解释 | 可以用，但它不是实验结论 |
| 【社区】 | 来自公开 skill、论坛、他人经验 | 先自己 A/B 一次再用 |
| 【实测】 | 作者在指定参数下验证过 | 注意参数档，不要外推 |
| 【未验证】 | 流传很广但没有任何公开对照实验 | 不要当成规则 |

## 一、官方出处清单

全部来自 `OpenMOSS/MOSS-Image`（Apache-2.0）：

| 内容 | 出处 |
| :--- | :--- |
| 分辨率 1M/1.5M/2M、可外推 0.25M~4M、边长必须是 16 的正整数倍 | `USERGUIDE_ZH.md` §推理参数配置 |
| Steps ≥ 50 最佳 | 同上 |
| CFG 默认 3.0（区间 3.0–6.0）；长 prompt 用 3.0，短 prompt 适当调高 | 同上 |
| Shift 5.0；Sampler 默认 Euler（Flow-matching） | 同上 / `README_ZH.md` §采集参数 |
| SLG 两种：标准（scale 3, 0.01–1.0）与二次采样（`uncond skip`，skip layer 22，22/24/26 均可） | 同上 |
| `关闭 SLG 会使输出的图像非常真实, 但是可能会造成细节的崩坏` | 同上 |
| Python API 参数名 `height/width/num_inference_steps/guidance_scale/uncond_skip_layers`；负面提示词默认为空 | `README_ZH.md` §Python |
| 语言：默认推荐英文，中文等多语言亦支持 | `USERGUIDE_ZH.md` §Prompt 规范 |
| 推荐负面 tag：`nsfw, worst quality, bad anatomy, watermark, jpeg artifact` | 同上 |
| Tag 顺序：`Quality -> Score -> Meta -> Year -> Character -> Series -> Artist -> General`（示例含 `@foo bar`） | 同上 |
| 文字排版：模型会自动换行但未必符合预期，需要精确控制时写 `\n` 或真实换行 | 同上 |
| Layout JSON 标为实验性；`bbox_coord_space: "abs_centralized"`（中心原点）、`bbox_format: "yxyx"`、字段 `summary.caption/meta/canvas` 与 `items[].label/caption/text/bbox`；`label` 三值 `object/character/text`；`canvas` 三值 `single/multi_panel/collage`；左上原点坐标分别减 `W/2`、`H/2` 转换 | `USERGUIDE_ZH.md` §Layout Prompt、`README_ZH.md` §Layout 布局生成 |
| Layout 可选字段 `summary.palette`、`items[].tags`、`items[].palette`（字符串数组）；像素草稿（`abs` + `xyxy`）经脚本编译为 `abs_centralized` + `yxyx`，左上取 floor、右下取 ceil，越界直接报错 | `skills/moss-image-prompt-enhancer/`（`SKILL.md`、`references/layout.md`、`scripts/compile_prompt.py`），非 `USERGUIDE` |
| 采用绝对像素坐标的理由：`更适合不同分辨率和长宽比下的布局控制` | 同上 |
| 自然语言与结构化输入可混用 | 同上 |
| 训练 caption 规范：`Describe the composition, key subjects, actions, setting, colors, lighting, and artistic style in detail.` / `Include only information visible in the image.` / 逐字保留可见文字、不做翻译改写 / Watermark 用 0–1000 归一化坐标 | `USERGUIDE_ZH.md` §图片标注 §Caption Prompt |
| 官方推荐的 caption 模型：Gemma 4、Qwen 3.5 27B、Qwen 3.5 35B-A3B；建议开 thinking | `USERGUIDE_ZH.md` §Caption Model |
| 训 LoRA 时保持 Text Encoder 冻结 | `USERGUIDE_ZH.md` §LoRA |
| 核心特点：布局控制、文字渲染、4K tokens 长提示词、动漫与照片级写实、5B 主干 | `README_ZH.md` §动态 |
| Base 与 SFT 对比：SFT 的文字分组更清晰、排版更有条理 | `README_ZH.md` §Base 与 SFT 对比 |
| 架构：5B 单流 DiT（42 层）、Qwen3.5-9B 文本编码器、FLUX.2 VAE | `README_ZH.md`（HTML 注释与正文） |

## 二、推断链（机制解释，非实验结论）

### 推断 1：语序敏感 → `caption.md` §1、各风格文件的「开头词组」

文本编码器是 Qwen3.5-9B。它为前后文提供不同的编码上下文，至于把光线句前置是否会让生成器更遵循光色要求，需要只改语序的出图对照。§五 T1 同时改了内容与语序。

### 推断 2：写「器材名」不如写「可见结果」 → `photo.md` §2、`anime.md` §7

**事实**：训练 caption 规范要求 `Include only information visible in the image`，且列出的维度是 composition/subjects/actions/setting/colors/lighting/artistic style。**推断**：相机型号、胶片型号、渲染引擎名、画师 ID 属于不可见信息，不会出现在生成的 caption 里；模型没有学过「型号 → 质感」的映射，所以型号名只有和它造成的可见结果写在同一句里才安全。**边界**：官方 tag 串排序里确实有 Artist 位，说明**标签形式的**画师信息在训练数据中存在——「画师名完全无效」不成立，准确说法是「散文形式里很弱」。社区流传的「80% 训练 caption 由 VLM 重新生成」这个比例，官方文档只写了会重写并给了 prompt、没有给比例，**不要引用这个数字**，除非你能在技术报告里找到页码。

### 推断 3：档 R 需要人工补偿 → `params.md` §2、`photo.md` §9、`anime.md` §9

官方指出关闭 SLG 可能更真实，也可能损失细节。R 同时降低步数和分辨率，公开对照无法分辨这几个参数各自的影响。档位相关的防崩词可按症状尝试，是否有收益需要单独对照。

### 推断 4：长负面池的边际收益未知 → `negative.md` §3

官方给了 5 个推荐 tag。本 skill 建议从短列表起步并按症状加词。词数阈值、CFG 下额外负面词的边际收益均未验证。

### 推断 5：`craft/` 三份文件的定位

**事实**：官方标注规范把 `colors`、`lighting`、`artistic style` 列为必描述维度。**推断**：落在这三个维度里的词（光位、色相、笔触、材质）有稳定像素对应；不落在其中的词（作者名、平台名、渲染器名）没有。**边界**：`craft/camera.md`、`craft/composition.md`、`craft/aesthetics.md` 里的技法条目来自摄影与绘画的通行知识，**不是**本模型上的实验结论。凡涉「在本模型上更有效」处已标【需核】，引用时请保留该标注。

## 三、明确不采用的社区说法

| 说法 | 状态 | 本 skill 的处理 |
| :--- | :--- | :--- |
| `<\|概念\|>...<\|/概念\|>` 闭合标签能把信噪比提升十几倍 | 【未验证】官方文档无此语法，也未给出任何分隔格式实验 | 标为实验性，默认用自然分段；要用先自测（`caption.md` §1） |
| `SLG=""` 是「写实/二次元」的画风开关 | 【推断】官方只说关闭更真实、可能崩细节 | 改述为：关 SLG 提升真实感，画风由提示词本体决定 |
| 指定「负向分支跳过第 22 层」对应某种画风 | 【未验证】官方只说 22/24/26 都能改善质量 | 不赋予层号画风含义 |
| `single_layers` / `double_layers` 是通用参数名 | 【未验证】这是某个 ComfyUI 节点的字段命名 | 统一用官方 Python API 的 `uncond_skip_layers`，并提示用户以自己界面的字段为准 |
| 具体相机型号、渲染引擎名能切画风 | 【未验证】与推断 2 冲突 | 一律改成可见结果描述 |
| 单写某个画师名或 `XXX style` 能还原笔触 | 【推断】散文 caption 里不可见 | 走 LoRA |

## 四、如何自己补一条【实测】

```text
日期 / 权重及版本(Base、SFT 或社区版) / 工作流与改写器状态
固定项：尺寸、Steps、CFG、Shift、Sampler、Scheduler、SLG、负面词
变量：只改一处，记录完整的正负提示词与实际改动项
结果：多组 seed；每组 A/B 用同一个 seed，附图并记录差异
评估：原需求符合度、新增要求落地程度、主观画面评价
```

报告在什么条件下观察到复现、失败或差异不明确。验证语序时保留句子内容，仅移动目标句。验证参数档时固定其他条件，分别比较 SLG、步数、尺寸与补偿词。

验证创意层或导演层时，另守两条：

1. **一次只改 1–2 个变量**（先只换概念，再只加镜头，再只加光色），否则无法归因。
2. **基线 = 只有概念层的提示词**；对照组才加导演决策。关闭 prompt upsampler，或两组都开，不要一边开一边关。

补完把结论写进对应文件，并在这里加一行记录。

## 五、已实测记录

共同条件：社区微调权重（型号未公开）、本机 ComfyUI、1360×752、25 步、CFG 3.0、Euler + simple、SLG 关闭，Shift 未记录。每组仅一个 seed，正面 caption 有多处差别。A 组另有改写器开关。这个设置介于预设 Q 与 R 之间。

| # | 结论 | 变量 | 判定 | 图 |
| :--- | :--- | :--- | :--- | :--- |
| T1 | 关闭改写器时，具体写入的绿檐灯、湿地反光和冷暖分区出现在 skill 图里。开启时基线也出现了雨夜质感 | seed 738835547678523；两份 caption × 改写器开关 | 整套写法的方向性观察，语序未单独验证 | `imgs/a_*_off.png`、`imgs/a_*_up.png` |
| T2 | 开改写器时，室内阅读室、人物与尺度参照、窗棂切月在 skill 图里可见 | seed 197301879477886；两份概念与构图不同的 caption | 整条工作流的方向性观察 | `imgs/b_*_up.png` |
| T3 | 茶馆修正版呈现了盖碗、报纸分栏、红尾灯与底部栏杆 | seed 551418087126216；简短基线与完整修正版，改写器关 | 修正版示例，原失败稿未存档 | `imgs/c_*_off.png` |

本次工作流的改写指令要求「媒介与主体 → 场景与构图 → 光线颜色和细节」，并规定 80–200 词及引号内原样保留可见文案。其他改写器须看实际输出。完整 caption 与参数见 [同 seed 对照](../../examples/ab-test.md)。
