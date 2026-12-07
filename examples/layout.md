# Layout 示例（实验性，未验证出图）

本例演示草稿格式与坐标转换，**没有提交给 MOSS-Image 生成图片**，不证明文字渲染或版面质量；验证状态见文末。

## 需求

方形茶品海报：左下放陶壶，上方标题，右下两行副标题。画布 `1024×1024`。

## 可编辑草稿

使用上游编译草稿格式：左上角原点、`xyxy`、顶层宽高。`bbox` 顺序是 `[x_min, y_min, x_max, y_max]`。

```json
{
  "width": 1024,
  "height": 1024,
  "bbox_coord_space": "abs",
  "bbox_format": "xyxy",
  "summary": {
    "meta": ["poster", "product photography"],
    "canvas": "single",
    "caption": "A square minimalist tea poster on warm ivory paper. A handmade ceramic teapot sits in the lower-left area under soft window light; dark-green typography occupies the clear upper band and lower-right corner. Calm editorial styling, tactile glaze and subtle paper grain."
  },
  "items": [
    {
      "label": "object",
      "caption": "A small cream ceramic teapot with a rounded handle, subtle speckled glaze and a soft contact shadow, viewed at a three-quarter angle.",
      "bbox": [96, 280, 584, 896]
    },
    {
      "label": "text",
      "caption": "Large dark-green uppercase sans-serif title, centered in the upper band with generous letter spacing.",
      "text": "MORNING TEA",
      "bbox": [96, 96, 928, 232]
    },
    {
      "label": "text",
      "caption": "Small dark-green subtitle in two short lines, right-aligned in the lower-right corner.",
      "text": "A quiet\nstart",
      "bbox": [650, 800, 930, 930]
    }
  ]
}
```

## 编译

从本仓库根目录运行随附脚本；将可编辑草稿另存为 `draft.json`：

```powershell
python scripts/vendor/openmoss/compile_prompt.py draft.json --output prompt.txt
```

## 编译结果

以下单行 JSON 可粘贴到 MOSS-Image 正向提示词中。生成参数在提示词外设置为 `1024×1024`。

```json
{"summary":{"meta":["poster","product photography"],"canvas":"single","caption":"A square minimalist tea poster on warm ivory paper. A handmade ceramic teapot sits in the lower-left area under soft window light; dark-green typography occupies the clear upper band and lower-right corner. Calm editorial styling, tactile glaze and subtle paper grain."},"items":[{"label":"object","caption":"A small cream ceramic teapot with a rounded handle, subtle speckled glaze and a soft contact shadow, viewed at a three-quarter angle.","bbox":[-232,-416,384,72]},{"label":"text","caption":"Large dark-green uppercase sans-serif title, centered in the upper band with generous letter spacing.","text":"MORNING TEA","bbox":[-416,-416,-280,416]},{"label":"text","caption":"Small dark-green subtitle in two short lines, right-aligned in the lower-right corner.","text":"A quiet\nstart","bbox":[288,138,418,418]}],"bbox_coord_space":"abs_centralized","bbox_format":"yxyx"}
```

## 负面提示词与采样参数

Layout 只替换正向提示词，负面与参数照常交付。有图内文字，所以负面按 `core/negative.md` §2 去掉 `watermark` 和 `text`；中等字号标题，按 `core/params.md` §4 走档 Q。

```text
worst quality, bad anatomy, jpeg artifact, blurry, out of focus, lowres, anime, 2d, illustration, cel shading, painting, 3d render, cgi, digital art
```

```text
1024×1024 / Steps 50 / CFG 3.0 / Shift 5.0 / Euler / SLG uncond_skip_layers=[22] / Seed 随机
```

## 本次验证

- 副标题框原先落在右侧中部（y 340–520），与「右下角」的描述不符，已改为 `[650,800,930,930]`。编译器只检查语法和边界，查不出这类位置与描述的不一致，需要人工对照。
- 当前示例已用本仓库随附的上游编译器副本编译；输出与上方单行 JSON 一致。该校验只覆盖格式和坐标，不覆盖文字是否准确出图。
- MOSS-Image 实际出图：**未测试**。

## 空间关系示例：机器人过门槛

画布为 `1024×1024`。绿色巡检机器人占画面中部，低门槛从右侧入画。前轮压在顶面，后轮仍在低处。机器人框与门槛框有交叠，给跨过棱边的车身和前轮留空间。两个接触点由 `summary.caption` 交代。

| 元素 | 草稿框 `xyxy` | 位置与范围 |
| :--- | :--- | :--- |
| 机器人 | `[208, 240, 792, 768]` | 可见全身居中，后轮的最低处落在低地面上 |
| 门槛 | `[576, 544, 1024, 928]` | 右侧延伸至画外，顶面与立面入画 |

### 机器人草稿

```json
{
  "width": 1024,
  "height": 1024,
  "bbox_coord_space": "abs",
  "bbox_format": "xyxy",
  "summary": {
    "canvas": "single",
    "caption": "方幅三渲二插画，从略高于轮轴的斜侧面看一只绿色巡检机器人向右爬过低水泥门槛。前轮压在门槛的水平顶面，后轮仍踩在低处地面，两处接触均可见。车壳、地面和背景用哑光硬边色片表现，背景只留一面浅灰墙。"
  },
  "items": [
    {"label": "object", "caption": "一只完整入画的小型绿色轮式巡检机器人，前高后低，外壳轮廓简洁。", "bbox": [208, 240, 792, 768]},
    {"label": "object", "caption": "从右侧伸入画面的低水泥门槛，浅灰顶面和较暗的立面在同一条清楚的棱边相接。", "bbox": [576, 544, 1024, 928]}
  ]
}
```

### 机器人编译结果

```json
{"summary":{"canvas":"single","caption":"方幅三渲二插画，从略高于轮轴的斜侧面看一只绿色巡检机器人向右爬过低水泥门槛。前轮压在门槛的水平顶面，后轮仍踩在低处地面，两处接触均可见。车壳、地面和背景用哑光硬边色片表现，背景只留一面浅灰墙。"},"items":[{"label":"object","caption":"一只完整入画的小型绿色轮式巡检机器人，前高后低，外壳轮廓简洁。","bbox":[-272,-304,256,280]},{"label":"object","caption":"从右侧伸入画面的低水泥门槛，浅灰顶面和较暗的立面在同一条清楚的棱边相接。","bbox":[32,64,416,512]}],"bbox_coord_space":"abs_centralized","bbox_format":"yxyx"}
```

采样尺寸设为 `1024×1024`，其余参数沿用当前工作流。该例用于验证分框思路、格式和坐标转换，成图位置和轮胎接触待验证。
