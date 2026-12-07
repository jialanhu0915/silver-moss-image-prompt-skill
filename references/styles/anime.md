# 通道 B：二次元插画

> 本文件里关于「模型会怎样」的效果断言，除已标注者外，均为未经对照实验的工作经验（证据分级见 `diagnostics/sources.md`）。

## 1. 何时走这条
动漫插画、TV 动画截帧、Galgame CG、漫画、轻小说封面、二次元海报、角色设定图、Q 版。按画种和景别描写轮廓、色片或笔触。毛孔等摄影细节会带入写实感，用户指定的复古放映颗粒或纸纹可照意图保留。

## 2. 通道一：画种与技法词
写明用户指定的画种，挑能体现它的造型特征。把线条、色片或笔触落实到具体区域，主体和背景可采用不同的边缘处理，共用一套光色关系。表中的删改只适用于该画法覆盖的区域。赛璐璐角色可以保留硬边色片，同时让手绘背景用笔触或柔和过渡。

| 风格 | 画种词示例 | 该画法区域的检查项 |
| :--- | :--- | :--- |
| 90s 复古赛璐璐 OVA | `1990s (style), retro artstyle, anime screencap, cel shading, hand-painted cel animation, VHS color bleed` | 删掉 `painterly, painterly gouache, soft blending` |
| 黑白漫画网点 | `manga page, monochrome, greyscale, screentones, inked lineart, bold black ink outlines, pen crosshatching` | **删掉正文所有具体颜色词**（`red, silver, navy`…），否则会变局部留色漫画 |
| 透明水彩 | `watercolor (medium), traditional media, ink and wash, soft pigment bleed on rough cold-press paper` | 删掉 `flat color, crisp vector` |
| 扁平矢量波普 | `flat color, vector illustration, bold thick colored outlines, hard geometric cel shading, pop palette` | 删掉 `gradient, airbrush, soft shading` |
| 厚涂刮刀 | `impasto, oil painting (medium), heavy visible brushstrokes, thick palette knife texture, painterly lineless` | 删掉 `black outlines, lineart` |
| 动画原画手稿 | `anime genga, production art, rough pencil sketch, uncolored layout sheet, blue and red construction lines on paper` | 删掉所有上色词 |
| Q 版 | `chibi, super deformed, 2-head-tall proportions, oversized head, tiny body, bold outlines` | 删掉写实比例词（`7.5-head-tall` 之类） |
| 浮世绘 / 日本画 | `ukiyo-e, traditional Japanese woodblock print, nihonga, flat mineral pigments on aged washi, sumi ink contours` | 删掉 `volumetric light, gradient, airbrush, 3d render` |
| PC-98 像素 | `pixel art, 16-bit PC-98 adventure game graphic, visible square pixel grid, checkerboard dithering, limited palette` | 删掉 `smooth, gradient` |
| 无描边粉彩 | `lineless anime illustration, soft oil pastel on rough paper, no black outlines, grainy chalk texture` | 删掉 `lineart, ink` |
| 水墨重彩 | `Chinese wild ink and wash painting, expressive dry-brush sumi calligraphy outlines with flying-white texture, splashed black ink mixed with traditional mineral pigments of cinnabar red and indigo on coarse yellowed xuan paper` | 删掉 `flat color, vector art, glossy, airbrush` |

检查项来自画种常识，【推断】，未在本模型验证。保留用户指定的区域分工和颜色，负面词按全画共同排除的效果来选。

`[Q,R]` 两档都可用画种词。档 R 下笔触类细节（网点、像素格）更容易糊。

## 3. 通道二：用版式容器反推画风
用户需要对话框、字幕或卡面时，写清容器的位置及指定文字。单张动画截帧可用取景、线条和色片交代画种。

| 目标画风 | 开头 | 结尾的容器句 |
| :--- | :--- | :--- |
| Galgame / 视觉小说 CG | `visual novel cg, Japanese galgame screenshot, glossy anime coloring` | `At the bottom of the frame, a semi-transparent dark-blue dialogue box with a pink nameplate reading "葵" and crisp white text reading "……你终于来了。"` |
| TV 动画正片截帧 | `anime screencap, TV anime broadcast screenshot, cel shading, flat anime coloring` | `At the bottom center, crisp yellow subtitle text with a black outline reading "别回头。"` |
| 角色设定集 | `anime character reference sheet, official design sheet on clean white background, multiple views` | `full-body front view plus three expression headshots, clean cel-shaded lineart, a row of color swatches at the bottom` |
| 集换式卡牌 | `SSR anime trading card, ornate golden holographic frame border, dazzling illustration` | `a top title bar reading "苍之骑士", five gold stars at the top right, a bottom stat box reading "ATK 2500 / DEF 2100"` |

## 4. 通道三：配色
- Layout 的 `summary.palette` / `items[].palette` 是字符串数组，见上游 prompt-enhancer 的编译脚本；`USERGUIDE` 未记载，是否接受 HEX、效果如何均【未验证】。Layout 本身不稳定（见 `core/layout.md`）。
- caption 里先保留指定色，再写颜色所在的形状、面积和相邻明度。需要限色时，用自然语言说明哪种颜色铺成背景、哪种留在焦点，以及哪里需要低彩度或简化。

## 5. 完成度：主次分级
把清楚的边缘和细节留给当前焦点。环境里的小人物先保住轮廓、姿态和指定色。下面是一例原创角色半身像，展示脸、衣料和背景如何分配细节。按题目选择造型，用自然换行分段：
```text
[画师触发词，无则整行删除]
High-taste 2D digital painting with selective focus: finely rendered luminous facial features and delicate hair strands, contrasted against expressive breathable painterly gouache brushwork on the clothing and a softly blurred background. Muted low-saturation palette of [2~3 色名]. Zero rough sketch lines.
[景别] of a slender [年龄] girl with balanced facial proportions, a softly tapered chin and a slender neck. [头颈微动态], she gazes with [眼神]. Soft blush on the nose tip and cheeks, glossy pale lips.
Her silky [发色] hair styled into [发型，加 slightly loose / airy translucent wisps], [手部与道具的简洁动作].
She wears [服装，加 clean matte fabric blocks, without gaudy patterns], set against a softly out-of-focus [背景].
```
可选：给每段套 `<|style_and_aesthetic|>…<|/style_and_aesthetic|>` 这类闭合标签（段名自拟）。这是**社区写法**，不在官方文档里；用之前自己 A/B 一次，判据：同一 seed 下脸是否更稳、特征是否串味。

原创角色需要调整细节时，可按画面目标取用：
1. **不要往衣服上加复杂花纹**：`golden floral embroidery` 会分走注意力，写 `without gaudy embroidery, plain matte borders`，大色块更干净。
2. **发髻/丸子头写「微松」**：`neat round twin buns` → 两个黑球；`slightly loose round buns with airy translucent wisps` → 有层次的头发。
3. **眼睛不写 `jewel-like, sparkling, ultra detailed`**：会触发大头大眼的幼态脸型，写 `luminous, water-clear eyes with soft highlights`。

## 6. 主体控制

- **已有角色**：保留作品名和角色名。按用户指定的版本、参考图或能确认的原作特征写可见的辨识点。**用户没指定换装时一律保留经典服饰**，不因居家、雨天、季节或画面气质另配一套，也不用「便服」「居家服」这类概括词代替。发型与服装同属识别点，同样按经典造型写，不自行发明。若用户指定换装，写清新服装和保留的其余辨识点。
- **日常动作**：先写活动和时点，再逐人写位置、动作以及手里拿的东西。食物有辨识要求时，保留名称，再补当前景别可见的轮廓或截面，例如油豆腐可以写成一块带薄炸皮、缺角露出浅色多孔内里的方片。要表现正在吃，就把咬的接触写出来。共享桌面取能同时看到脸、手和各自食物的角度。题目委托营造气氛时，可用环境光或一个动作自然带出的表情来表现。
- **原创角色**：按题目选脸型、发型和体态；上面的半身像模板只是一个造型示例。手参与表演时，优先写手如何握住道具、靠近或接触哪里。

## 7. 画师与 LoRA
- **tag 串形式**里有 Artist 位：`Quality -> Score -> Meta -> Year -> Character -> Series -> Artist -> General`，官方示例用了 `@foo bar` 这种写法。
- **散文形式**里写画师名 / `XXX style` 效果很弱：训练 caption 由 VLM 重新生成，规范只描述可见信息（`[推断]`，见 `diagnostics/sources.md`）。
- 想稳定拿到某个画师的笔触只有两条路：① 用别人训好的 LoRA；② 自己训 LoRA（官方要求：训 LoRA 时**冻结 Text Encoder**）。
- 触发词格式由**该 LoRA 的作者**定义，常见形如 `<|artist|>fkey<|/artist|>`，写在正面提示词第一行、不加空格不加句号；强度按作者建议（常见 0.4~0.8），用之前看模型卡。
- 不用零碎几何词硬凑画师手癖（`四角星高光 + 斜杠腮红 + 贴纸白边`），会机械拼贴出一张拼图脸。

## 8. 母版
### 母版 D：厚涂半身像（交付级，档 Q）
```text
High-taste 2D digital painting with selective focus: finely rendered luminous facial features, delicate hair strands, expressive breathable painterly gouache brushwork on the clothing, softly blurred background. Muted low-saturation palette of dusty blue, warm cream and desaturated terracotta. Zero rough sketch lines.
Medium close-up of a slender 17-year-old girl with balanced facial proportions, a softly tapered chin, a slender neck. Tilting her head slightly at a three-quarter angle, she gazes through half-lidded, languid hazel eyes with quiet teenage aloofness. Soft blush on the nose tip, glossy pale lips.
Her silky dark-chestnut hair is pulled into slightly loose low twin buns with airy translucent wisps of bangs across her forehead; one hand rests on the collar of her coat.
She wears a plain matte navy wool coat with clean fabric blocks and no gaudy patterns, against a softly out-of-focus snow-covered courtyard at dusk.
```
负面从 L0 起步。若成图有塑料光泽，可试 `glossy plastic skin`。保留示例指定的柔焦背景。

### 母版 E：TV 动画截帧（快档，档 R 或 Q）
```text
anime screencap, TV anime broadcast screenshot, cel shading, flat anime coloring, crisp lineart.
Medium shot of a 16-year-old girl in a school uniform standing in a classroom corridor, one hand on the door frame, looking back over her shoulder with a surprised expression, two-tone flat shadows.
Late afternoon sunlight through the windows, warm dust in the air.
At the bottom center, crisp yellow subtitle text with a black outline reading "等等！"
```

## 9. 这条通道的专有坑
- **写实词残留**：检查 `microscopic pores, camera flash, film grain, unretouched` 是否服务目标画种。纯黑白任务核对正文颜色词，有意局部留色时写清颜色范围。
- **`cel shading` 单独一个词切不动画风**：正文还挂着 150 词写实毛孔描述时全被压制，要么整套换，要么不换。
- **小分镜里不写 `petite, child, little, 10-year-old`**，哪怕是否定式（`neither a 10-year-old`）也会被抽出来用；换 `slender, tall, teenage`。
- **Q 版通道不混入正常比例的全身描述**，否则会出半 Q 半正常。
- **档 R**：手指、眼睛或发丝表现不稳时，可单独试一项可见描述，例如 `relaxed hands with five distinct fingers`。按实际问题和用户想保留的画风选择。
