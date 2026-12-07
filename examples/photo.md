# 写实通道示例

两例为未出图的写法示例。采样参数使用档 Q 作为起点，实际使用时按工作流设置。

## 例 1：夜雨便利店门口

**需求**：一个在便利店门口避雨的女生，夜雨，别太亮。

```text
【正面提示词】
A realistic photograph of a young woman sheltering from night rain under a convenience store awning. Cool window light catches one edge of her face and reflects in a narrow strip on the wet pavement. Most of the street stays dark.

【负面提示词】
worst quality, bad anatomy, watermark, jpeg artifact

【采样参数】
1024×1536 / Steps 50 / CFG 3.0 / Shift 5.0 / Sampler Euler / SLG uncond_skip_layers=[22] / Seed 随机
```

檐下站位交代避雨。窗光同时照到脸侧和湿地面，让暗场里的人与街道都能辨认。

## 例 2：绿色霓虹下的人像

**需求**：像王家卫电影里的一帧，绿色霓虹，人在暗处。

```text
【正面提示词】
A 1990s Hong Kong film still. A woman sits sideways in a booth in a dark noodle shop. Green neon from outside the frame grazes her jaw and shoulder through a beaded curtain. The front of her face stays in deep shadow, with faint green halation around the brightest edges.

【负面提示词】
worst quality, bad anatomy, watermark, jpeg artifact, flat front lighting

【采样参数】
1456×1456 / Steps 50 / CFG 3.0 / Shift 5.0 / Sampler Euler / SLG uncond_skip_layers=[22] / Seed 随机
```

用绿边光和暗面确定人物的可见范围。珠帘交代光从哪里进来，光晕保留原需求的剧照气质。
