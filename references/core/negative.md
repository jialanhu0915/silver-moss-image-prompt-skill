# 负面提示词

## 1. 官方基线

官方测试给出的有效负面 tag（原文，供参考；本 skill 的默认基线见 §2 L0）：

```text
nsfw, worst quality, bad anatomy, watermark, jpeg artifact
```

**`nsfw` 的位置**：本 skill 的默认基线不带它（决定见 `docs/decisions/0001`）。两点要分清：
1. 负面词只是把采样推离某个方向，**不是内容过滤器**——既不保证拦住，也替代不了部署层的审核与年龄核验。
2. 不带它，等于模型对该方向没有额外压制，输出会更放。公开服务、多人共用、可能触达未成年人的场景，把 `nsfw` 加回 L0，**并且**在部署层做真正的审核。

责任划分见 `DISCLAIMER.md`。

- Python API 的负面提示词**默认为空**，负面词得自己填。
- 训练数据不做质量过滤，**想要什么得在正面写出来**；负面词只能压制方向，不能替代正面描述。

## 2. 分层拼法

拼装顺序 `L0 → L1 → L2 → L3`，从官方基线往外扩，**不要把所有层都塞满**，按场景取用。

### L0 基线（默认必带）

`worst quality, bad anatomy, watermark, jpeg artifact`，默认不带 `nsfw`，需要更保守的输出时前面加上（见 §1）。

画面要出现文字时，**去掉 `watermark` 和 `text`**，只留 `worst quality, bad anatomy, jpeg artifact`，必要时加 `signature`。这两个词会把正常文字一起压掉（【推断】，官方未单独测过，出现“字整体消失”时先查这里）。

### L1 通用解剖与画质

```text
blurry, out of focus, lowres, bad hands, extra limbs, extra arms, extra legs, extra hands, extra fingers, fused fingers, missing fingers, deformed hands, fused bodies, malformed limbs, distorted face, asymmetrical eyes, cross-eyed, low quality
```

需要外观互异时，可按问题选 `identical faces` 或 `cloned faces`。相同外观、同型产品和所需身体部位要保留。

### L2 风格候选词（按成图目标选用）

写实通道（`styles/photo.md`）：`anime, 2d, illustration, cel shading, painting, 3d render, cgi, doll, plastic skin, airbrushed skin, smooth waxy skin, cosplay, wig, synthetic hair, digital art`

二次元通道（`styles/anime.md`）：`photorealistic, real human, photograph, live action, camera flash, film grain, microscopic pores, 3d render, cgi, plastic skin, sketch, rough sketch, uncolored patches, thick black outlines, vector art, oversaturated neon colors`

两组是按需取词的候选池。先删与目标媒介或镜头效果冲突的词。例如动画原画保留 `sketch` 及未上色部分，扁平矢量保留 `vector art`，粗线条漫画保留 `thick black outlines`，复古动画若要胶片颗粒就保留 `film grain`。这些目标词应从负面池剔除。要求浅景深、运动模糊、同色发或双胞胎时，L1 也按同样原则筛选。

### 混合通道（`styles/hybrid.md`）

写实组里的 `anime, 2d, illustration` 会杀掉你要的 2D 角色，二次元组里的 `photorealistic, photograph` 会杀掉你要的实景。混合画面**不能把两套 L2 都打开**，只封杀你不想要的第三态：`style bleeding` 等通用词；四类混合各自的追加词与「刻意不加」见 `styles/hybrid.md` §6——例如三渲二不能带 `3d render, cgi`。

### L3 场景追加

| 场景 | 追加 |
| :--- | :--- |
| 遮眼 / 闭眼 / 熟睡 | `visible eyes, open eyes, pupils, looking at viewer, eye contact` |
| 悬空腿 / 高脚凳 | `feet on floor, standing, touching the ground` |
| 脚部特写 | `missing toes, fused toes, extra toes` |
| 图内印字可能导致幼化（本意不是幼年角色时） | `child, toddler, loli, babyface` |
| 图内印字可能导致发胖 | `fat, chubby, plump, thick thighs, wide hips` |
| 黑白 / 单色画面 | `color, colorful, red, blue, saturated` |
| 去掉多余人头（分镜 inset） | `multiple heads, extra head` |

## 3. 纪律

1. 比较正面改动时固定负面词。只有负面压掉了目标细节或确实需要排除某个全局元素时，再单独调整负面词。
2. **从短列表起步**：L1、L2、L3 只加与当前问题有关的词。40–80 词可以作为长列表的复核提示，收益和阈值均未验证。增删时固定正面和采样参数，只改一项再看结果。
3. **负面词不是越狠越好**：`ugly, worst quality, bad` 这类堆叠会同时压低细节能量，档 Q 下尤其明显。
4. **逐项检查排除范围**：数量、动作分工和版位由正面描述。逐个检查附加负面词是否也能指向目标本身、它的上位类别或所需效果。例如 `passengers` 涵盖唯一的旅客，`pigeons` 涵盖指定的白鸽，`duplicate shoe` 可能碰到同款鞋。需要直接出字时还要查 `lettering` 等泛称。只保留确实指向多余物件或工艺错误的项，含义容易重叠时省去该项。

## 4. 交付格式

```text
worst quality, bad anatomy, watermark, jpeg artifact, text, people
```

上例用于用户明确要求无人无字的画面。一行写完，用逗号分隔。其他场景从 L0 取用，按具体画面追加词。
