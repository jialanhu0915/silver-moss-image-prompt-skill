# 二次元通道示例

两例为未出图的写法示例。参数按所选画幅和用途起步，实际使用时按工作流设置。

## 例 1：冷色厚涂半身像

**需求**：一张轻小说封面感的少女半身，冷色调，避免塑料质感。

```text
【正面提示词】
A cool-toned light novel cover illustration, half-length portrait of a girl in a navy coat. Her face and hair have fine painted edges, while the coat is rendered with broad matte gouache strokes against a pale blue-grey background.

【负面提示词】
worst quality, bad anatomy, watermark, jpeg artifact, glossy plastic skin

【采样参数】
1248×1248 / Steps 50 / CFG 3.0 / Shift 5.0 / Sampler Euler / SLG uncond_skip_layers=[22] / Seed 随机
```

用面部细边、衣服大笔触和哑光表面区分主体的细节层次。背景与衣服共同维持冷色调。

## 例 2：带字幕的动画截帧

**需求**：番剧正片截图，教室走廊里一个学生回头，底部直出黄色字幕「等等！」。

```text
【正面提示词】
A cel-shaded TV anime frame, medium shot of a student looking back over her shoulder in a classroom corridor. The far end of the corridor is softly out of focus. At the bottom center, a single line of large yellow Chinese subtitle text with a black outline reads "等等！".

【负面提示词】
worst quality, bad anatomy, jpeg artifact, extra subtitles

【采样参数】
1024×1024 / Steps 30 / CFG 3.0 / Shift 5.0 / Sampler Euler / SLG 关 / Seed 随机
```

这是约 1MP 的自定义快试设置。字幕区若预留约 80px，单行字高可按约 60px 规划。成图后逐字检查「等等！」的笔画、标点、位置和对比度。
