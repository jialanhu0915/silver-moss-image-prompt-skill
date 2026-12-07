# 图内文字渲染

## 1. 基本写法（官方）

- 要渲染的字符串用**引号**包起来，跟描述语混在同一段散文里。
- 换行直接写 `\n` 或真实换行，模型照着断行，不写就由模型自己排；中英文都能渲染，中文直接给中文正文，不要用英文描述「一段中文标题」。

```text
A wide view of a refrigerator beside a kitchen counter with a fruit bowl. A small sticky note on the refrigerator door is handwritten in Chinese:
"记得买牛奶和鸡蛋！\n牛奶两盒，鸡蛋一打。\n顺便带一袋面包。"
```

## 2. 字号能不能放下（没有脚本时怎么估）

```text
字高(px) ≈ 区域高度 ÷ 行数
每行字数 ≈ 区域宽度 ÷ 字高
能放下的总字数 ≈ 每行字数 × 行数
```

| 字高 | 结果 |
| :--- | :--- |
| 约 40px 及以上 | 可用来估算大字所需面积 |
| 约 24–40px | 成图后重点查辨识度与笔画 |
| 低于约 24px | 小字风险较高 |

这些是空间估算用的经验值。还要留行距和边距，最终逐字检查。举例，200×100 的区域按 25px 方字粗估，最多 4 行×8 字，40 字需要扩大区域或提高输出尺寸。精简文案须先得到用户授权。

## 3. 竖排中文的坑

竖排（`vertical Chinese text`）按日式/中式网格逐格排字，两个高频故障：

- **半角阿拉伯数字**可能挤在一个字格。保留用户原文，版式允许时给数字单独做横排，或在后期排版处理。用户允许改写时可试汉字数字。
- **姓名中的半角空格**可能被画成 `O`。保留用户指定的空格，必要时后期排版。竖排或横排都在 caption 里写清。

```text
Clean vertical Chinese text reading "七百二十日元" inside the frame.
Clean horizontal Chinese text reading "¥720" printed on the price tag.
```

## 4. 文字会反过来污染画面

| 图内文字 | 副作用 | 对策 |
| :--- | :--- | :--- |
| `LOLITA`、`148cm`、`12岁` | 人物外观被带向幼年 | 本意不是幼年角色时：正文写清年龄与体型，负面加 `child, toddler, loli, babyface`；本意就是儿童（如亲子照）则无需处理 |
| `AGE : 19`、`BUST 92` | 人物被画胖、画成熟 | 正文写清体型，如 `very slender, visible collarbone`；负面加 `fat, chubby, curvy` |
| `cosplay`、`コスプレ` | 可能带出假发感或塑料服装 | 可见文案照原文保留，正文写清希望呈现的发质与服装材质 |

## 5. 提高正确率的四个手段

1. **拆分长文案**：用多个文字块分担长度。保留用户要求的措辞与行序。
2. **试提高分辨率与开启 SLG**：密集小字可参考 [采样参数](params.md#4-按文字密度调) 的起点，成图后逐字核对。
3. **给字体感而不是字体名**：`bold condensed sans-serif with tight letter spacing`（粗压缩黑体、字距紧）比 `思源黑体 Bold` 有用，品牌字体名基本无效。
4. **给版面关系**：`centered at the top`、`left-aligned on two lines`、`small caption in the lower-right corner`；只说「有标题」模型会把字随手丢。

## 6. 与 Layout 的关系

直接出字时，caption 用方位词和版面关系表达大致位置，例如 `a large title across the top third`。需要指定位置框时，可试 [实验性 Layout](layout.md) 的 `label: "text"`、`text` 与 `bbox`，并检查成图是否落位和逐字正确。

关键文案必须准确且用户未要求直接出字时，交付可直接生成的无字底图提示词，并附按版位对应的完整排版原文。底图用可见的空区、尺寸和背景明度预留版位。排版原文逐字复制，保留标点、大小写、全半角、空格与指定换行。字形、对齐和校对说明应与原文字符相符，统一字符宽度、替换标点等处理需按用户要求执行。版式安排见 [海报与图文版式](../direction/poster.md)。
