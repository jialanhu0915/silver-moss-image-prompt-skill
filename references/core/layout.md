# Layout JSON（实验性空间控制）

官方将 Layout 标为实验性。本仓库已验证草稿编译与坐标转换，成图中的位置、尺寸和字形准确率仍待验证。直接使用时，需要工作流把完整 JSON 作为正面提示词传入 MOSS-Image。若前面有文本改写器，检查它是否会改动结构。

## 1. 结构

```json
{
  "summary": {"meta": ["poster"], "canvas": "single", "caption": "A minimalist travel poster with a cream background, a blue mountain illustration, and the title EXPLORE at the top."},
  "items": [
    {"label": "text", "caption": "Large dark-blue uppercase title centered at the top.", "text": "EXPLORE", "bbox": [-416, -384, -288, 384]},
    {"label": "object", "caption": "A flat blue mountain illustration in the lower center.", "bbox": [-192, -288, 384, 288]}
  ],
  "bbox_coord_space": "abs_centralized",
  "bbox_format": "yxyx"
}
```

| 字段 | 取值 | 说明 |
| :--- | :--- | :--- |
| `summary.caption` | 非空字符串 | 整体场景与风格。风格句、光线句写在这里 |
| `summary.meta` | 字符串数组 | 类型标签，如 `poster`、`screenshot` |
| `summary.canvas` | `single` / `multi_panel` / `collage` | 单画面 / 多分镜 / 拼贴 |
| `items[].label` | `object` / `character` / `text` | 只有这三种 |
| `items[].caption` | 非空字符串 | 该元素的外观；**不要写坐标与 JSON 说明** |
| `items[].text` | 字符串 | `label: "text"` 必填，要渲染的原文 |
| `items[].bbox` | 4 个数字 | `abs_centralized` + `yxyx` |
| `items[].tags`、`items[].palette`、`summary.palette` | 字符串数组，可选 | 仅见于上游 enhancer 的编译脚本，`USERGUIDE` 未记载；有用才加，效果【未验证】 |
| `bbox_coord_space` | 固定 `"abs_centralized"` | 以画布中心为原点 |
| `bbox_format` | 固定 `"yxyx"` | `[y_min, x_min, y_max, x_max]` |

不要加 `children`、`parent`、`id`、`elements` 等字段——公开 schema 里没有，加了也不会被理解（上游编译脚本遇到未知字段会直接报错）。

## 2. 坐标换算

**优先用本仓库随附的上游脚本，不要手算。** `scripts/vendor/openmoss/compile_prompt.py` 是 OpenMOSS/MOSS-Image 上游编译器的原样副本（来源与固定版本见 `scripts/UPSTREAM.md`），只使用 Python 标准库；运行前可先阅读脚本。它接收像素草稿（左上角原点、`[x_min,y_min,x_max,y_max]`、`bbox_coord_space:"abs"`、`bbox_format:"xyxy"`，外加顶层 `width`/`height`），转成中心原点 `yxyx` 整数坐标，并拒绝越界或非法框，不会静默裁剪。草稿格式是上游 skill 的内部约定，**不是**模型吃的格式，模型只吃编译后的那一行。

把草稿保存在用户可编辑的位置。下例从 skill 根目录运行；在其他目录工作时，用 skill 目录下脚本的绝对路径：

```bash
python scripts/vendor/openmoss/compile_prompt.py draft.json --output prompt.txt
```

宽高必须是 16 的正整数倍；`width`/`height` 不进入编译结果，生成时要在提示词外单独填同样的尺寸。文字框用全局画布坐标，叠在物体上的文字也一样；框只是位置标注，不是要画出来的边框。

没有 Python 环境时才手算，以画布中心为原点，x 向右、y 向下递增；把常规左上角原点的坐标分别减去 `W/2` 与 `H/2`：

```text
yxyx_centered = [y1 - H/2, x1 - W/2, y2 - H/2, x2 - W/2]
```

分数边缘：左上坐标向下取整（floor），右下坐标向上取整（ceil），保证宽高为正整数。按官方示例（1024×1024，`W/2 = H/2 = 512`）反推：

| | 官方 centered `yxyx` | 减回去得到左上原点 `xyxy` |
| :--- | :--- | :--- |
| 标题 | `[-416, -384, -288, 384]` | x 128→896，y 96→224 |
| 山 | `[-192, -288, 384, 288]` | x 128→800，y 320→896 |

## 3. 交付前校验

1. 宽高是 16 的正整数倍，且与生成时实际用的尺寸**一致**（尺寸写在提示词外面，生成参数里单独设）。
2. 每个框 `x1 < x2`、`y1 < y2`，且都在画布范围内。
3. 顺序是 `yxyx` 不是 `xyxy`，原点在中心不是左上角。
4. 一条提示词 = 一行 JSON（`json.dumps` 压缩后）。从编译输出复制整行，或使用工作流的 Layout 节点输出。若经聊天窗口复制、改写器或其他文本节点，检查送入文本编码器的实际字符串能否用 `json.loads` 解析，并与编译输出一致。界面上的视觉折行可以保留，JSON 字符串内部的实际换行必须按原文编码为 `\n`。如果复制带入额外断行，重新从编译输出复制。
5. `label: "text"` 的项都有 `text` 字段，内容逐字正确、换行用 `\n`。
6. `caption` 里没有 bbox、坐标、字段名这类工具说明。
7. 有成图时，用原始画幅核对留白边界、主体尺寸与位置，再看接触或遮挡是否符合要求。比较 bbox 的作用时，固定采样设置与描述内容，只改变是否提供 bbox。

## 4. 何时使用 bbox

用户明确要求 Layout 或 bbox 时，按本流程交付。未指定格式时，如果换一个位置、占比或排列就会违背需求，且工作流支持 Layout，优先用框规划。例如封面主体必须停在标题区之外，商品必须各占一个完整展示区，或人物必须小到能看出环境尺度。位置和大小由模型发挥的任务可直接用 caption。

## 5. 从需求画到可用的框

1. **固定生成画布。** 先定比例和实际像素尺寸，再用左上角为原点画草稿。把用户的比例换成边界。例如 `1024×1536` 的上三分之一止于 `y=512`，需避让该区的主体从 `y=512` 以下开始放置，并为轮廓向外延伸留余量。
2. **选需要独立定位的元素。** 独立控制的人物、物件或需要直接生成的可见文字各占一项。作为整体排列的部分可以合成一项。例如同一个商品的瓶身和自带泵头可共用一框。背景、光线和空白区用 `summary.caption` 描述。无字封面留出空区，并让元素的框避开。
3. **先布大形，再写关系。** 框给元素分配大致可见范围。需要留缝就让框分开。需要遮挡或叠压时，可以触边或重叠，并在描述里写清前后、接触点与承托面。两个框相交只表示各自的矩形范围有重叠。姿势、视线、接触和透射仍需可见的描写。整幅场景、时刻、光色和硬约束放进 `summary.caption`，各元素的外观与局部状态放进对应条目。
4. **反查并编译。** 从框的位置反推画面，检查有没有越过留白、盖住关键部位、摆反左右，或漏出用户要求的裁切关系。用上游编译器输出单行 JSON。若改了画幅，按新画布检查各框和留白后再编译。

见 [海报和空间关系示例](../../examples/layout.md) 及 [故障排查](../diagnostics/troubleshooting.md)。
