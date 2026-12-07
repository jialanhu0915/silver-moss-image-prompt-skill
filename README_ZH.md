# silver-moss-image-prompt-skill

[English](README.md) · **简体中文**

写给 [MOSS-Image](https://github.com/OpenMOSS/MOSS-Image) 的提示词 skill。把一个想法、一段参考描述或一堆 Danbooru tag，写成保留用户约束、突出关键画面关系的 caption，再配上负面提示词和采样参数。

三条风格通道——**写实**、**二次元**、**混合**（跨次元合成、三渲二、媒介叠合、同图双画风）——之下是一层风格无关的技法词典：镜头、构图、美学。

## 它不是什么

- 不是 OpenMOSS 官方项目，只是按官方规范写出来的工作方法（出处见 [NOTICE.md](NOTICE.md)）
- 不是模板库，没有一键套用的固定句式大全
- 不生成图片。可选的 Layout 编译脚本只校验并转换 JSON 草稿；使用 Python 标准库，不额外安装依赖

## 内容怎么组织

skill 在任务命中时才被加载，所以结构直接决定模型实际读到什么。这里每一层只放一类知识：

| 层 | 目录 | 放什么 | 加载时机 |
| :--- | :--- | :--- | :--- |
| 入口 | `SKILL.md` | 起稿步骤、按任务仿写、交付与自检 | 每次 |
| 契约 | `references/core/` | caption 写法、采样、负面词、图内文字、Layout | 按交付需求 |
| 创意 | `references/creative/` | 模式判定、创意机制、淘汰判据、执行预算 | 需要发明视觉概念时 |
| 导演 | `references/direction/` | 画面类型、主体尺度、冲突取舍、导演简报、海报版式 | 需要构图决策或版式时 |
| 风格 | `references/styles/` | 写实 / 二次元 / 混合，只写该通道独有的决定 | 一次只读一个 |
| 技法 | `references/craft/` | 镜头、构图、美学——与画风无关 | 按条目查 |
| 诊断 | `references/diagnostics/` | 症状排查、出处与证据等级 | 出错或要溯源时 |

入口按任务确定创作空间，提供保底写法和美术进阶。没有成形的方案时，用例句补场景、动作和画面重点。已有好方案时，保留特色，再针对具体薄弱处精修视觉引导、构图或光色。专项参考按需查。需要 Layout 时，从已定稿的画面提取元素和框位。

## 同 seed 对照看到了什么

三组同 seed 展示，1360×752，25 步，CFG 3.0，Euler + simple，SLG 关闭。每组仅一个 seed，同一社区权重。每组两份 caption 有多处差异，A 组另交叉比较改写器开关。完整 caption、负面与观察见 [同 seed 对照](examples/ab-test.md)。

**写实光色。** 关闭改写器时，skill 版本里能看到指定的绿檐灯、湿地绿反光、蓝黑街道和暖色货架。修订版同时改变了取景，并把柜台买咖啡改成了捧杯。语序的单独收益待测。

| 基线 | skill 写法 |
| :---: | :---: |
| ![基线](imgs/a_base_off.png) | ![skill](imgs/a_skill_off.png) |

**创意层 + 导演层。** 基线让巨月悬在图书馆上方。修订版把视点移到阅览室内，加入坐着的人与桌灯。成图能看到窗棂横过月面，以及冷月光和暖桌灯。

| 基线 | skill 写法 |
| :---: | :---: |
| ![基线](imgs/b_base_up.png) | ![skill](imgs/b_skill_up.png) |

**茶馆完整修订。** 右图能看到报纸分栏、盖碗、红尾灯和底部虚焦栏杆。公开对照保留了简短基线和完整修正版。

| 基线 | skill 写法 |
| :---: | :---: |
| ![基线](imgs/c_base_off.png) | ![skill](imgs/c_skill_off.png) |

可以逐项核对哪些视觉决定进了画面。原始需求符合度、独立技巧的收益和审美评价还需要各自验证。

## 安装

放进 Agent Skills 目录，目录名需与 frontmatter 里的 `name` 一致：

```text
<skills-dir>/silver-moss-image-prompt-skill/SKILL.md
```

支持 [Agent Skills 规范](https://agentskills.io/specification) 的客户端可直接使用。也可以把 `SKILL.md` 粘进系统提示词末尾，其余文件当参考手册查。

## 目录

```text
SKILL.md                            路由、流程、自检
DISCLAIMER.md / DISCLAIMER_EN.md    法律声明与使用者责任
references/
├── core/
│   ├── caption.md                  散文交付物：语序、tag 串、长度、语言
│   ├── params.md                   采样参数、两档预设、分辨率速查
│   ├── negative.md                 负面词分层
│   ├── text-in-image.md            字号估算、竖排陷阱、文字反噬主体
│   └── layout.md                   Layout JSON（实验性空间控制）
├── creative/
│   └── concept.md                  先定概念：模式、强度、创意机制、执行预算
├── direction/
│   ├── compose.md                  构图决策：画面类型、主体尺度、冲突检测
│   ├── brief.md                    导演简报：六问、2–5 项上限、任务档案
│   └── poster.md                   海报层级、标题安全区、阅读路径、图文关系
├── styles/
│   ├── photo.md                    写实：开场模组、暗部控制、骨相、剧照感
│   ├── anime.md                    二次元：画种、版式容器、完成度、LoRA
│   └── hybrid.md                   混合：跨次元、三渲二、媒介叠合、双画风
├── craft/
│   ├── camera.md                   焦距、景别、机位、景深、画幅
│   ├── composition.md              版式、三层空间、留白、群像、事故预防
│   └── aesthetics.md               光位、色彩、技法、流派、材质、情绪
└── diagnostics/
    ├── troubleshooting.md          症状 → 原因 → 改法
    └── sources.md                  出处、证据等级、明确不采用的社区说法
scripts/
├── UPSTREAM.md                       上游脚本来源与更新流程
└── vendor/openmoss/compile_prompt.py 可选 Layout 草稿编译器
examples/
├── photo.md                        写实两例
├── anime.md                        二次元两例
├── creative.md                     创意四例，含海报改前 / 改后
├── ab-test.md                      同 seed 对照：caption、参数、观察记录
└── layout.md                       实验性 JSON Layout：草稿与编译结果
docs/decisions/                     决策记录（ADR）及索引
imgs/                               README 引用的同 seed 对照图
```

## 三个设计决定

**参数预设作为起点。** **Q** 用于优先尝试细节（开 SLG、50 步、1–2MP），**R** 用于快速试图（关 SLG、16–30 步、约 0.6MP）。有明确工作流时沿用其设置。档位相关补偿词按症状尝试，收益尚未单独验证。

**只写可见信息。** 官方标注规范要求描述构图、主体、动作、场景、颜色、光线与画风，且只描述图上可见内容。所以相机型号、渲染引擎、软件名、画师 ID 单写基本无效——要写它们造成的可见结果。这条贯穿全部文件。

**证据分级，写在前面。** 证据分【官方】【推断】【社区】【实测】【未验证】五级（见 `sources.md`）。已标注的条目以官方与推断为主；未标注的断言是作者未经验证的工作经验；凡是需要对照实验才能下结论的，一律标为未验证，而不是当作事实陈述。`sources.md` 还列出了本 skill **明确不采用**的社区流传说法。

## 已知边界

- **Layout 是实验性功能。** 位置、尺度或留白是验收要求且工作流支持时，优先用 bbox 规划。随附编译器可校验草稿字段与坐标。成图的落位与文字准确率待验证。见 [Layout](references/core/layout.md) 和 [示例](examples/layout.md)。
- **规则只做了部分验证。** 目前有一轮同 seed 对照（`examples/ab-test.md`、`sources.md` §五），单 seed、单一社区权重；技法层其余条目仍来自摄影与插画的通行知识，「在本模型上更有效」这类断言维持未验证标记。
- **语序仍待单独验证。** 无改写器且光色优先时可以试光线前置。使用改写器时，以实际送入采样器的 caption 为准，检查关键视觉要求有没有保留。
- **创意层是品味，不是测量。** 模式、机制清单与淘汰判据是作者判断，均标未验证；它们说明「怎么想一张图」，不说明模型会画出什么。`examples/creative.md` 四例都没有确认出图。
- **导演层借用的是影视与设计通行经验。** 构图、镜头、光色建议不针对本模型实测；「2–5 项」上限是防提示词臃肿的护栏，不是验证过的阈值。
- **只写了三条通道。** 多分镜漫画、游戏 HUD 尚未成篇；海报已有 `direction/poster.md` 的层级、标题安全区、阅读路径与图文关系，但复杂信息图、多栏宣传物、精确文字落位仍缺专项流程与实测；core 与 craft 的条目大多可以复用，但各自缺专项规则。

## 待做

- [ ] 为每条未验证条目补同 seed 的 A/B 对照（模板见 `sources.md`；首轮见 [`examples/ab-test.md`](examples/ab-test.md)）
- [ ] 四场景创意 A/B（关 upsampler）：图书馆（强化）、宇宙海报（奇观）、城堡石桥（忠实）、茶海报（平面）；每组 2–3 seed，盲评第一眼冲击力、概念独特性、构图清晰度、需求符合度
- [ ] 导演层单因素对照：同一概念，每次只加一项决策
- [ ] 多 seed 对照：同一份 caption 只移动光线句，另分别验证 SLG、步数、尺寸和补偿词
- [ ] 多分镜漫画通道（待 Layout 稳定性改善）
- [ ] 扩展海报专项：复杂信息图、多栏宣传物、精确文字落位（基础版式见 `direction/poster.md`）
- [ ] 游戏实机截图 / HUD 通道
- [ ] ComfyUI 与 Python API 字段对照（官方 API 是 `uncond_skip_layers`，各界面命名不一）

## 致谢

- [OpenMOSS/MOSS-Image](https://github.com/OpenMOSS/MOSS-Image)：模型、用户指南、标注规范、Layout schema 与随附的 Layout 编译器（Apache-2.0）；署名见 [NOTICE.md](NOTICE.md) 和 [`scripts/UPSTREAM.md`](scripts/UPSTREAM.md)
- 技法层的中英对照，以及「术语必须降维成可见事实」这一原则，整理自摄影、电影摄影与插画教学的通行内容

变更记录见 [CHANGELOG.md](CHANGELOG.md)。

## 法律声明

本项目不构成法律意见，按现状提供。生成内容及其使用的全部法律风险由使用者自行承担；本项目不强制内容过滤（私人部署自行决定）。涉及未成年人或幼态外观的性内容是绝对红线。使用前请阅读 [DISCLAIMER.md](DISCLAIMER.md)（[English](DISCLAIMER_EN.md)）。

## 许可证

[Apache License 2.0](LICENSE)，与上游 MOSS-Image 同协议。允许商用、修改与再分发；分发时需保留版权声明、`LICENSE` 与 [NOTICE.md](NOTICE.md) 中的署名，修改过的文件需标明改动。不提供担保，但包含明示的专利授权。
