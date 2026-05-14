# Reference Image Content Extraction Rules

本文件定义从参考图片中提取标题、正文、表格、图表、流程图和卡片文字的规则。

## 一、总原则

用户不需要手动提供页面标题和正文。

参考图片既是视觉布局参考，也是内容提取来源。但参考图片不能作为整页截图或整页背景插入 PPT。

提取后的文字必须用 PowerPoint 原生可编辑对象重建。

## 二、必须提取的内容

每张参考图片应尽量提取：

1. Page title
2. Subtitle
3. Section heading
4. Body text
5. Bullet points
6. Numbered lists
7. Table headers
8. Table body cells
9. Flowchart labels
10. Diagram labels
11. Card titles
12. Card body text
13. Chart titles
14. Axis labels
15. Legend labels
16. Data labels
17. Key Message text
18. Footnotes and source text, only when part of slide content

## 三、应忽略的模板元素

不要把以下元素作为页面正文提取，除非用户明确要求：

- 模板页脚
- 页码
- 版权声明
- 安全分类
- 公司 logo
- 重复模板装饰元素

这些元素必须来自模板 PPT。

## 四、标题提取

- 优先选择页面顶部最大、最醒目的文本作为标题。
- 如果顶部没有标题，从最大字号或页面主语义中判断。
- 如果没有明确标题，可以推断简短标题，但必须标记为 `inferred`。
- 不得凭空编造无关标题。

## 五、正文提取

- 保留原始语言。
- 保留 bullet 层级。
- 保留数字、日期、百分比、单位、金额、专有名词。
- 保留表格行列关系。
- 保留流程图逻辑顺序。
- 对看不清的内容标记 `[unclear]`。
- 对可能识别错误的内容标记 `low confidence`。

## 六、置信度标记

建议使用：

- `High`：文字清晰，结构明确。
- `Medium`：大部分文字清晰，少量不确定。
- `Low`：多处模糊、遮挡或结构不明确。

## 七、不要过度询问用户

只有在以下情况才询问用户：

- 图片过于模糊。
- 关键文字不可读。
- 阅读顺序有多种可能。
- 图片顺序与页面顺序不明确。
- 不确认会严重影响输出质量。

即使询问，也只问具体不清楚的部分，不要求用户重写整页内容。
