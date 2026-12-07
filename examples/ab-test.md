# 同 seed A/B 记录

三组同 seed 展示，2026-10-23，本机 ComfyUI。每组只有一个 seed，使用同一社区微调权重（未公开型号），历史记录没有 Shift。A 组交叉比较两份 caption 和一个改写器的开关；三组 caption 均有多处变化。

## 固定项

```text
分辨率 1360×752（16:9 / 1MP）
Steps 25 / CFG 3.0 / Euler / simple / SLG 关闭
每组两张同 seed，只改正面 caption；A 组另改 upsampler 开关
改写器 = 工作流内的 Qwen3.5-9B 文本节点（ComfySwitchNode 控制，开/关）
```

**三组共用负面**

```text
worst quality, lowres, bad anatomy, bad hands, extra fingers, extra limbs, watermark, signature, jpeg artifact, blurry, oversaturated, flat front lighting, evenly lit skin, studio fill light, anime, 2d, illustration, cel shading, cartoon, 3d render, cgi, doll, plastic skin
```

---

## A 组：写实 caption × 改写器（2×2）

seed `738835547678523`。比较两份写实 caption 在这个改写器开、关时的结果。两份 caption 同时改变了光源、材质、镜头、站位和语序。修订版把购买咖啡的动作改成捧杯。

|  | 基线 | skill 写法 |
| :--- | :--- | :--- |
| upsampler 关 | `a_base_off.png` | `a_skill_off.png` |
| upsampler 开 | `a_base_up.png` | `a_skill_up.png` |

**基线**

```text
A young woman in a beige coat buying a hot coffee from a convenience store counter on a rainy night, realistic photography, cinematic lighting, high detail, shallow depth of field.
```

**skill 写法**

```text
Saturated green fluorescent light from the store canopy is the only light on her, cut off at the awning edge so the rainy street beyond falls into blue darkness, 35mm at chest height from across the wet pavement.
A 24-year-old woman in a damp beige wool coat stands at the counter in the right third, both hands around a paper cup, steam rising across her chin, a thin warm amber band from the interior shelf lights the left side of her face.
The counter glass carries green reflection and fingerprint smears; behind her the empty street recedes as small blurred puddles, and the wet asphalt in the foreground reflects the canopy edge as one broken green stripe.
Visible skin pores, fine damp hair strands stuck to her temple, light film grain, hard shadow falloff on the right side of her face.
```

**观察**

- 关改写器：skill 版的绿檐灯、路面绿反射、街道蓝黑、右侧暖货架、蒸汽受光全部出现；基线版是暖白平光、没有绿、没有雨、招牌还长出了乱码中文。差异可归因到 caption。
- 开改写器：基线被补成一张合格的温馨便利店图，两组差距明显变小，skill 版的脸也被改写器推向整体暖调。
- 没能完全落地的：`both hands around a paper cup` 变成了单手持杯，`fingerprint smears` 没有出现。

## B 组：创意层 + 导演层

seed `197301879477886`，两组都开 upsampler。

**基线** → `b_base_up.png`

```text
A giant moon hanging above an old library at night, surreal concept art, epic composition, highly detailed, dramatic lighting.
```

**skill 写法** → `b_skill_up.png`

```text
Cold blue moonlight floods through a giant arched window that the moon itself fills, its pale disc so large that the window mullions cut it into rectangular panes, seen from a low seat inside an old reading room.
An old man in a dark coat sits at a long wooden table in the lower-left third, small against the window, a single amber desk lamp lighting his newspaper and the near edge of the table while his back stays in silhouette.
Rows of empty reading desks and green-shaded lamps recede to the right, dust drifting in the moon beam, the floorboards cold grey with a single dropped glove beside his chair.
```

**观察**

- 基线按室外视点展示图书馆，巨月悬在建筑上方。
- 修订版改为室内视点，加入老人、桌灯与窗棂。成图可见窗棂切过月面、冷蓝月光、桌面暖光、右侧成排的绿罩灯和地上的手套。
- 瑕疵：老人背后的光束从右侧入画，和正后方月亮的方向矛盾；报纸内容不可辨。

## C 组：茶馆的完整修订

seed `551418087126216`，两组都关 upsampler。

**基线** → `c_base_off.png`

```text
An old man reading a newspaper by the window on the second floor of a teahouse, rainy day outside, warm interior light, realistic photo, detailed.
```

**skill 写法（修正版）** → `c_skill_off.png`

```text
Cold rainy daylight stays the main light on him, while a single warm ceiling lamp pools over the corner of the table, the rest of the teahouse sinking into brown shadow, 40mm from a seat at the same level.
Seen past a narrow blurred strip of wooden railing that occupies only the bottom sixth of the frame, a thin 70-year-old man fills the left third, a folded newspaper open at chest height and lit well enough to read the column edges, a lidded tea cup at his elbow, his shoulder edged by the grey window light.
Rain runs down the glass in long streaks and the street below is a soft grey blur with one red tail light; the empty chairs behind him are stacked.
```

**观察**

- 前一版（未留存）写的是「落进褐色阴影 + 前景虚焦栏杆」，结果整体欠曝、报纸不可读、人脸沉暗、栏杆吃掉约四分之一画幅——绝对句被执行到了失效。
- 修正版出现了盖碗茶、能看见分栏的报纸、窗外红尾灯、底部虚焦栏杆和堆叠椅子。栏杆的精确占比和报纸文案可读性没有测量。
- 可查的图是简短基线与完整修正版。未留存的失败稿只能作为回顾，无法据此归因到某一条修正。

## 解读边界

这些图展示了具体视觉决定如何进入成图。评价原始需求符合度、画面美感和各条写法的独立贡献，需要另做对照。A/B/C 的历史条件都介于 Q 与 R 预设之间。B 组两边都经过同一改写器，观察对应整条工作流。
