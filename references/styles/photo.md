# 通道 A：三次元写实

> 本文件里关于「模型会怎样」的效果断言，除已标注者外，均为未经对照实验的工作经验（证据分级见 `diagnostics/sources.md`）。

## 1. 何时走这条
真人、纪实摄影、电影剧照、时尚大片、商品与空间写实，需要「像拍出来的」而不是「像画出来的」。反例（该走 `anime.md`）：插画、动画截帧、漫画、赛璐璐、明显笔触。

## 2. 机制前提：写「看得见的结果」，不写「器材的名字」
官方 caption 规范只描述 `composition / key subjects / actions / setting / colors / lighting / artistic style`，且 `Include only information visible in the image`；型号与引擎是画面上看不见的推断信息。只选任务所需的可见特征，例如直闪造成的墙面硬影。

| 无效（单写不值钱） | 有效（写它造成的可见结果） |
| :--- | :--- |
| `Contax T2` | `harsh direct on-camera flash, hard black drop shadow on the wall, dark corner vignette` |
| `Polaroid SX-70` | `faded milky low-contrast color, soft bluish shadows, slight edge falloff` |
| `Unreal Engine 5` | 别写；写实渲染人物不是这条通道的能力范围，见 §9 |
| `film grain` 单独写 | 加重量级：`coarse visible 35mm grain in the shadows` |

## 3. 开场模组库
用户指定了对应影像风格时，可从表中查光学或显影特征。按构图需要选取可见特征，保留指定时间、亮度与色彩。明亮画面优先保留关键表面的浅调明差，表中的过曝和配色只在题意需要时使用。

| # | 风格 | 参考短句 | 可选的可见特征 |
| :--- | :--- | :--- | :--- |
| 1 | 90s 一次性胶片直闪 | `raw 1990s disposable 35mm film snapshot, harsh direct on-camera flash, hard black drop shadow cast on the wall behind the subject, dark corner vignette, coarse analog grain` | 墙面硬投影、四角暗角、皮肤油光 |
| 2 | 暗室单束光 | `low-key chiaroscuro photograph in a pitch-black room, lit only by one narrow warm beam from the side, half the face and body sunk in deep shadow, zero front fill light` | 半脸入暗、明确的暗部位置 |
| 3 | 港片霓虹慢门 | `1990s Hong Kong arthouse film still, saturated emerald-green and warm amber tungsten neon, slow-shutter motion blur trailing behind the subject, red halation blooming on highlights` | 翠绿+暖黄、拖影、红色光晕 |
| 4 | 银盐黑白 | `monochrome black-and-white silver gelatin print, high-contrast grayscale lighting, crushed blacks and crisp silver highlights, coarse HP5-style grain` | 删掉正文所有颜色词 |
| 5 | 落日逆光 | `golden hour backlit portrait, low sun directly behind the subject, glowing rim light along stray hair strands, natural optical lens flare` | 发丝金边、真实眩光 |
| 6 | 冷峻漂白 | `desaturated bleach-bypass cinema still, crushed shadows, cold silver-teal grading, harsh overcast window light, raw micro skin texture` | 低饱和金属银青、深黑暗部 |
| 7 | 双色色片 | `nighttime neon portrait, split two-tone gel lighting, electric cyan on the left side of the face, hot magenta on the right, wet glass reflections` | **写清左右两侧各自的颜色** |
| 8 | 湿版老照片 | `1880s sepia wet-plate albumen print, faded brown-yellow monochrome, chemical edge staining, dust scratches and paper creases, soft swirly Petzval vignette` | 药水边缘腐蚀、折痕 |
| 9 | 家用 VHS | `1994 lo-fi home VHS tape still, horizontal CRT scanlines, RGB chroma bleed, magnetic tape noise, glowing green OSD text reading "PLAY  1994.10.17"` | 扫描线、色散、OSD 时间戳 |
| 10 | 红外监控 | `green monochrome night-vision CCTV footage, high corner camera angle, phosphor-green IR illumination, glowing white infrared eyes, digital compression noise, timestamp "CAM-04 02:14:09"` | 荧光绿、反光白瞳、俯拍时间戳 |
| 11 | 日系高调过曝 | `airy overexposed pastel film photograph, high-key diffused window daylight, milky lifted shadows, pale cyan-mint and warm cream cast, dreamy summer haze` | 提亮暗部、薄荷奶油调 |
| 12 | 青橙宽银幕 | `cinematic anamorphic widescreen movie still, teal-and-orange grading, deep teal shadows and warm amber skin, oval vertical bokeh orbs, horizontal blue flare streak` | 椭圆焦外光斑、水平拉丝 |

## 4. 暗部与逆光
暗部是画面重点时，写明主光照到哪里，以及哪块表面留在暗处。例如 `a thin rim light traces her jaw, with the front of her face in shadow`。若仍需认出暗部里的人或物，给必要的轮廓或表面留光。茶馆修正版用窗光保住报纸的分栏边缘，见 `diagnostics/sources.md` §五。

遇到成图擅自给人物补平光时，可试 `flat front lighting`。如果问题是亮部丢失纹理，单独检查光线描述和曝光。

## 5. 主体：年龄、骨相、身材
### 5.1 双向排除
防老与防幼的默认偏移方向相反，两边都要写否定：
```text
a slender 15-to-16-year-old girl with true adolescent proportions — neither a big-headed 10-year-old child nor a mature 25-year-old woman — with a softly tapered chin and a long graceful neck.
```

- 防老/防胖不写 `woman, gorgeous, mature, curvy, wide hips, bone structure, deep-set eyes, defined nose bridge`；防幼不写 `very young, babyface, chubby cheeks, button nose, petite, budding`。
- 年龄感来自骨相，不来自数字：`softly tapered chin` + `long neck` 比 `15 years old` 有用。

### 5.2 全身镜头必须交代脚与地面
删掉脚下关系，头身比会缩成五头身。写 `both feet planted on the wet asphalt, full body from head to shoes visible`，或明确悬空 `legs hang freely in mid-air well above the floor`（负面加 `feet on floor, standing`）。

### 5.3 皮肤与毛发
- 真实感来自**不均匀**：`visible microscopic pores, faint uneven skin tone, a few tiny moles, slight oil sheen on the forehead`；毛发写「细+乱」：`natural fine real hair with thin wispy bangs and loose flyaway strands`，只写 `blonde hair` 会得到假发。
- 双色发分清主体与发梢：`blonde hair with pastel-pink tips`，不要反写；脸红只写 `faint pink blush`，不写 `deeply flushed / burning red`。

### 5.4 眼睛与表情
遮眼、闭眼、熟睡时**删掉所有眼神动词**（`looking, gazing, staring, wide-eyed`），改写 `eyes completely closed, unaware of the camera`，负面加 `visible eyes, open eyes, looking at viewer`。

## 6. 动作与接触
动作本身是用户要求时，保留动作，并写清发生接触的部位和表面。涉及衣物、道具和肢体的动作若出现额外的手，用户允许用结果替代动作时，可试写成最终姿势：

| 别写 | 改成 |
| :--- | :--- |
| `pulling up her shirt` | `shirt already pushed up above the waist` |
| `taking off her jacket` | `jacket already slipped off one shoulder` |
| `holding up two cups` | `one cup in each hand` |

## 7. 多人同框
- 按位置写清指定人数、分工和彼此的关系。例如 `On the platform, the traveler on the left holds a suitcase while the traveler on the right waves.`
- 只保留用户指定的外观，以及辨认人物或动作确实需要的外观差异。若重叠挡住关键动作，可试斜侧视角。

## 8. 剧照感：让它不像证件照
先定画面的大形和焦点。需要剧照感时，从下列手法里挑能支持意图的内容，优先使用现场已有的形状、光源或物件：
1. **特殊机位与遮挡**：`first-person dashcam POV through the windshield with the dark dashboard and wiper blades along the bottom edge`。
2. **前景虚化层**：`in the left foreground, the out-of-focus back of a man's head and shoulder in an over-the-shoulder frame`。
3. **灯具形态与受光位置**：`two harsh emerald fluorescent tubes diagonal across the upper-left ceiling, catching her nose tip and forehead while the rest of her face stays in shadow`。
4. **年代与颗粒**：`1950s black-and-white 35mm Hollywood still`、`warm tungsten-lit 1990s period drama close-up`。
5. **现场物件的状态**：用已有物件的错位、朝向或磨损交代刚发生的事，写清它与焦点的关系。

## 9. 这条通道的专有坑
- 纯摄影任务若混入插画质感，先查正文里是否残留了 `anime`、`cel shading` 等画种词。低调光照按 §4 保留关键轮廓。
- **不要指望写出写实 3A 游戏角色**：`Unreal Engine 5`、`CGI character`、`3D render` 会退化成塑料人偶或厚涂；要写实游戏角色，用真拍写法（胶片、直闪、毛孔），不要提引擎。
- **档 R**：手、眼、文字或图案有问题时，可先试一条针对性描述，例如 `five distinct natural fingers clearly visible`。对比时保持其他条件一致，按实际结果决定是否保留。

## 10. 写法示例
按需求选用片段，负面词从短基线起步。

### A：胶片直闪
```text
raw 1990s disposable 35mm film snapshot, harsh direct on-camera flash, hard black drop shadow on the wall behind her, dark corner vignette, coarse analog grain, deep depth of field.
[主体：a slender 20-year-old woman with natural fine dark-brown hair, loose flyaway strands, faint pink blush, no makeup].
[姿态与服饰：static, already-seated pose, oversized white shirt slipping off one shoulder, bare feet on a wooden floor].
[场景：a cramped apartment kitchen at night, one fluorescent tube overhead, a kettle and two mismatched mugs on the counter].
Unretouched skin with microscopic pores and a slight sheen under the flash, realistic shadow falloff, zero flat front fill light.
```
若成图出现平光，可试追加 `flat front lighting`。

### B：日系柔光
```text
soft diffused window daylight from the left, warm skin-tone shadow contrast, shallow depth of field with a calm background.
[主体：a slender 18-year-old woman with natural fine black hair, airy wispy bangs, a shy sideways glance].
[服饰与动作：a cream knit cardigan over a white cotton dress, sitting sideways on a windowsill, knees drawn up].
[场景：a quiet tatami room with a low table, a glass of iced tea catching the light].
Smooth supple real skin with a soft luminous finish, gentle falloff into shadow, fine natural film grain.
```
若亮部丢失面部轮廓，可试追加 `blown highlights`。

### C：黑白纪实
```text
monochrome black-and-white silver gelatin print, high-contrast lighting, crushed blacks, crisp silver highlights, coarse grain.
[主体：a lean 30-year-old man with close-cropped hair, deep-set eyes, a scar above one eyebrow].
[动作与服饰：leaning against a concrete pillar, a worn wool coat, both hands in his pockets].
[场景：a rain-soaked alley at night, one bare bulb overhead].
```
**正文必须删掉所有颜色词**，只留明暗关系（`deep shadow`, `bright highlight`）。负面追加 `color, colorful, saturated`。
