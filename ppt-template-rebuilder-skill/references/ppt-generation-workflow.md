# PPT Generation Workflow

本文件描述 `ppt-template-rebuilder` Skill 的完整执行流程。

## 0. Initial Intake Gate

Skill 启动后，先收集最小必要输入：

- 模板 PPTX / POTX
- 参考图片
- 可选输出文件名
- 可选特殊要求

默认不要求用户手动输入页面标题或正文。页面标题、正文、表格、流程图文字、卡片文字和图表标签必须从参考图片中自动提取。

## 1. Copy Template

1. 确认模板文件存在。
2. 复制模板为输出 PPTX。
3. 在复制件上编辑。
4. 禁止从空白 PPTX 新建。

## 2. Analyze Template

读取模板中的：

- page size
- slide master
- slide layouts
- theme fonts
- theme colors
- footer
- logo
- page number
- security classification
- reusable page types

## 3. Analyze Reference Images

对每张参考图片识别：

- 页面结构
- 信息层级
- 阅读顺序
- 标题区
- 正文区
- 表格区
- 图表区
- 流程图区
- 卡片区
- 图标区域

不要把参考图片整页插入 PPT。

## 4. Extract Text and Content

从参考图片提取：

- 标题
- 小标题
- 正文
- bullet
- 编号列表
- 表格文字
- 流程图文字
- 图表标签
- 卡片文字
- Key Message
- 必要脚注或 source text

页脚、logo、页码、安全分类等模板元素不要从参考图片提取为正文。

## 5. Build Extraction Table

为每张参考图片建立内容提取表，记录标题、正文摘要、表格/图表/图标、置信度和备注。

## 6. Build Page Mapping Table

每个输出页必须对应：

- reference image
- source template page / layout
- extracted title
- content type
- icons count
- confidence

## 7. Crop Icons

从参考图片单独裁剪图标，保存为独立 PNG。

## 8. Rebuild Slides

使用可编辑对象重建：

- 文本框
- 原生表格
- 形状
- 连接线
- 独立 PNG 图标

保留模板母版、版式、字体、颜色、页脚、logo、页码和安全分类。

## 9. Render and QA

渲染所有页面预览图，逐页检查视觉质量与模板继承。

## 10. Deliver

交付：

- PPTX 文件
- 页面映射表
- 内容提取置信度摘要
- QA checklist
- 限制说明
