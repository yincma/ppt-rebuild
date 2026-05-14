---
name: ppt-template-rebuilder
description: 当用户需要基于指定 PowerPoint 模板文件和参考图片生成可编辑 PPTX 时使用。此 Skill 会先收集模板 PPTX/POTX 与参考图片，从参考图片自动提取标题、正文、表格、流程图文字、卡片文字、图表标签和图标，然后复制模板文件作为输出基础，继承 slide master、slide layout、theme fonts、theme colors、页脚、logo、页码和安全标识，最后用 PowerPoint 原生可编辑对象重建页面并执行渲染 QA。不要用于只写大纲、只润色文案、只生成图片或用户要求整页截图入 PPT 的任务。
version: 1.0.0
language: zh-CN
---

# Editable PowerPoint Template Rebuilder Skill

## 1. Skill 定位

本 Skill 用于把“模板 PPT + 参考图片”转换成**可编辑 PowerPoint 文件**。

核心目标不是简单生成一个看起来像模板的 PPT，而是：

1. **先复制用户提供的 `template_pptx` / `template_potx` 作为输出文件基础。**
2. **在复制件上编辑，不从空白 PPT 新建。**
3. **继承模板中的 slide master、slide layout、theme fonts、theme colors、页脚、logo、页码、安全标识。**
4. **从参考图片中自动提取页面标题、正文、表格、流程图文字、卡片文字、图表标签和图标。**
5. **用 PowerPoint 原生可编辑元素重建页面。**
6. **禁止把参考图片作为整页截图或整页背景插入 PPT。**
7. **交付前必须渲染预览并完成 QA。**

> 最高优先级原则：`template_pptx` 不是视觉参考，而是输出 PPTX 的基础文件。必须复制模板并在复制件上编辑。如果无法继承模板母版、版式或主题，必须停止或明确标记为不合规，不得生成“近似模板风格”的假成品。

---

## 2. 触发条件

### 2.1 应触发本 Skill 的情况

当用户提出以下需求时，应触发本 Skill：

- “基于 sample.pptx / template.pptx 生成 PPT”。
- “按照公司模板生成 PPT”。
- “参考这些截图/图片，还原成可编辑 PPT”。
- “不要插入整页截图，所有文字、表格、流程图都要可编辑”。
- “使用客户模板 / 品牌模板 / Capgemini 模板 / 公司模板生成”。
- “标题和正文从参考图片里提取”。
- “从参考图片还原页面结构，但保留指定 PPT 模板风格”。
- “帮我把参考图里的页面做成 PPT，图标可以裁剪，但正文要可编辑”。

### 2.2 不应触发本 Skill 的情况

以下情况不要触发本 Skill：

- 用户只是想写 PPT 大纲。
- 用户只是想润色文案。
- 用户只是想生成演讲稿。
- 用户只是想生成图片、海报或图示。
- 用户没有提供模板文件，也没有要求模板继承。
- 用户明确要求“直接把图片一页一张放进 PPT”。
- 用户要求绕过版权、品牌、安全分类、公司模板限制。
- 用户只是要把现有 PPT 转成 PDF、图片或其他格式。

---

## 3. 必需输入与可选输入

### 3.1 必需输入

```yaml
template_pptx:
  required: true
  accepted_extensions: [.pptx, .potx]
  description: 用户提供的模板 PPTX / POTX 文件。必须作为输出 PPTX 的基础文件。必须复制该文件并在复制件上编辑。

reference_images:
  required: true
  accepted_extensions: [.png, .jpg, .jpeg, .webp, .bmp, .tiff]
  description: 用户提供的参考图片列表。Skill 必须从这些图片中提取页面结构、标题、正文、表格、流程图文字、卡片文字、图表标签、局部图标和视觉层级。
```

### 3.2 可选输入

```yaml
output_filename:
  required: false
  description: 用户可提供；若未提供，自动生成合理文件名，例如 rebuilt_deck.pptx。

output_directory:
  required: false
  description: 用户可提供；若未提供，默认输出到模板文件相同目录或当前工作目录。

special_requirements:
  required: false
  description: 用户可提供，例如语言、页数、是否保留安全标识、是否需要更严格还原、是否保留页脚说明、是否需要页面映射表等。
```

### 3.3 不要求用户手动输入的内容

```yaml
page_titles:
  required: false
  user_input_required: false
  description: 不要求用户手动提供。必须由 Skill 从参考图片中自动提取。如果无法识别，可合理推断并标记为 inferred；不可凭空编造。

page_contents:
  required: false
  user_input_required: false
  description: 不要求用户手动提供。必须由 Skill 从参考图片中自动提取，包括正文、bullet、表格、流程图文字、卡片文字、图表标签和 Key Message。
```

> 重要：默认不要要求用户手动填写每页标题和正文。用户只需要提供模板 PPT 与参考图片即可启动流程。

---

## 4. Initial Intake Gate / 启动输入采集门槛

Skill 一旦被触发，第一步不是生成 PPT，也不是分析模板，而是先收集并确认最小必要输入。

### 4.1 启动时必须收集

只收集以下内容：

1. `template_pptx` / `template_potx`。
2. `reference_images`。
3. 可选 `output_filename`。
4. 可选 `special_requirements`。

不要默认询问用户手动提供页面标题或正文内容。标题和正文必须从参考图片中自动提取。

### 4.2 自动检测规则

如果对话中已经有文件，先自动识别，不要盲目追问。

```text
模板候选：
- 以 .pptx 或 .potx 结尾的文件
- 文件名包含 sample、template、模板、ppt、deck、standard template 等词

参考图片候选：
- 以 .png、.jpg、.jpeg、.webp、.bmp、.tiff 结尾的文件
- 文件名包含 ref、reference、sample image、截图、参考图、图片、slide 等词

内容候选：
- 参考图片中的可见文本
- 用户在对话中明确给出的补充要求
- 相关 Markdown / Text 文件中的说明，但默认以参考图片为页面内容来源
```

### 4.3 缺少输入时的行为

如果缺少 `template_pptx`：

```text
停止流程，要求用户上传或指定模板 PPTX / POTX 文件。
不要继续分析、生成、重建或创建 PPTX。
```

如果缺少 `reference_images`：

```text
停止流程，要求用户上传每页对应的参考图片。
不要要求用户改为手动输入标题和正文。
```

如果缺少 `output_filename`：

```text
可以询问用户，也可以自动生成，例如 rebuilt_from_reference.pptx。
缺少 output_filename 不应阻塞流程。
```

如果模板或参考图片顺序存在歧义：

```text
只询问具体歧义，例如“这 6 张图片是否按文件名顺序一张对应一页？”
不要要求用户重写每页内容。
```

### 4.4 首轮询问模板

当必要输入缺失时，应使用类似以下话术：

```markdown
为了开始制作可编辑 PPT，请先提供以下材料：

## 必填

1. 模板 PPT 文件  
   请上传或指定 `.pptx` / `.potx` 文件。  
   这个文件会作为输出 PPT 的基础文件，我会复制它并继承母版、版式、主题字体、主题色、页脚、logo、页码和安全标识。

2. 参考图片  
   请上传每一页对应的参考图片，例如 `.png` / `.jpg` / `.jpeg` / `.webp`。  
   我会从参考图片中自动提取：
   - 页面标题
   - 小标题
   - 正文
   - bullet
   - 表格文字
   - 流程图文字
   - 卡片文字
   - 图表标签
   - Key Message
   - 局部图标

参考图片只用于识别内容、结构、排版、信息层级和局部图标，不会作为整页截图插入 PPT。

## 可选

3. 输出文件名  
   例如：`final_deck.pptx`

4. 特殊要求  
   例如页数、语言、是否保留安全标识、是否需要更严格还原等。
```

### 4.5 已检测到文件时的首轮确认

如果已经检测到模板和参考图片，应使用类似以下话术：

```markdown
我已检测到以下材料：

## 模板候选

- `sample.pptx`

## 参考图片候选

- `ref_01.png`
- `ref_02.png`
- `ref_03.png`

我会从参考图片中自动提取每页标题、正文、表格、流程图文字、卡片文字、图表标签和图标。  
请只确认以下信息：

1. 是否使用 `sample.pptx` 作为模板？
2. 参考图片是否按当前顺序一张对应一页？
3. 输出文件名是否需要指定？
4. 是否有特殊要求？
```

### 4.6 Intake 完成条件

只有当以下条件全部满足后，才可进入 PPT 生成流程：

```text
1. 已识别一个明确的 template_pptx / template_potx。
2. 已识别 reference_images 列表。
3. 已知或可推断参考图片顺序。
4. 已知输出文件名，或可以自动生成。
5. 用户没有提出与模板继承相冲突的要求。
```

---

## 5. 运行原则

### 5.1 模板继承优先

```text
template_pptx 不是视觉参考，而是输出 PPTX 的基础文件。
必须先复制 template_pptx 为输出文件，然后在复制件上编辑。
禁止从空白 PPTX 新建后手工模仿模板。
```

必须保留：

- slide master
- slide layout
- theme fonts
- theme colors
- page size
- footer
- logo
- page number
- copyright notice
- security classification / security patch
- template chrome / repeated brand elements

如果无法读取、复制或继承这些模板要素，必须停止或明确标记输出不合规。

### 5.2 优先级规则

当模板与参考图片存在冲突时，按以下优先级处理：

```text
1. template_pptx 的 slide master、slide layout、theme fonts、theme colors、页脚、logo、页码、安全标识
2. 参考图片中的页面内容：标题、正文、表格、图表标签、流程图文字、卡片文字
3. 参考图片中的页面结构、信息层级和内容组织方式
4. 参考图片中的局部图标
5. 参考图片的颜色，仅在不违反模板主题色时可参考
```

如果参考图片与模板冲突，必须以模板为准。

### 5.3 可编辑性原则

除局部图标外，所有内容必须尽量使用 PowerPoint 原生可编辑对象。

```text
标题：文本框
小标题：文本框
正文：文本框
bullet：文本框
卡片：矩形或圆角矩形 + 文本框
标题栏：矩形 + 文本框
表格：PPT 原生表格
流程图：PPT 原生形状 + 连接线
箭头：PPT 原生形状或连接线
页码：模板母版页码或文本框
Key Message：文本框 + 形状
图标：从参考图片裁剪得到的独立 PNG 图片对象
```

### 5.4 参考图片原则

参考图片同时是：

1. 页面结构参考。
2. 内容提取来源。
3. 局部图标裁剪来源。

但参考图片绝不能作为：

- 整页截图。
- 整页背景。
- 不可编辑内容层。
- 用于伪装成可编辑 PPT 的图片。

### 5.5 禁止事项

明确禁止以下行为：

- 禁止从空白 PPTX 新建后手工模仿模板。
- 禁止把整页参考图片插入 PPT。
- 禁止把参考图片设为整页背景。
- 禁止用截图伪装成可编辑页面。
- 禁止手工近似重建页脚、logo、安全标识来代替模板继承。
- 禁止忽略 slide master 和 layout。
- 禁止出现默认 Office 空白模板痕迹。
- 禁止留下 “Click to add title” 等占位符。
- 禁止要求用户手动填写每页标题和正文作为默认流程。
- 禁止对看不清的文字胡乱猜测。

---

## 6. Standard Workflow

### 0. Initial Intake Gate

收集并确认：

- `template_pptx` / `template_potx`
- `reference_images`
- optional `output_filename`
- optional `special_requirements`

不要要求用户手动提供页面标题或正文内容。

### 1. Copy Template

1. 复制 `template_pptx` 为输出 PPTX。
2. 在复制件上编辑。
3. 不从空白 PPT 新建。
4. 输出文件必须保留原模板 package 结构和主题关系。

如果无法复制模板，停止并报告。

### 2. Analyze Template

读取并记录：

- 页面尺寸和比例
- slide master 数量
- slide layout 名称或编号
- theme fonts
- theme colors
- 默认字体层级
- 默认 bullet 样式
- 页脚位置
- logo 位置
- 页码位置
- copyright notice
- security classification / security patch
- 可复用页面类型：cover、agenda、section break、content、table、timeline、chart、closing 等

### 3. Analyze Reference Images

对每张参考图片分析：

- 页面结构
- 视觉层级
- 内容块位置
- 阅读顺序
- 标题区
- 正文区
- 表格区
- 图表区
- 流程图区
- 卡片区
- Key Message 区
- 局部图标位置
- 与模板页脚/页码/品牌元素的重叠风险

不要把参考图片整页插入 PPT。

### 4. Extract Text and Content from Reference Images

对每张参考图片提取全部可见页面内容，包括：

```text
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
18. Footnotes and source text, only if they are part of the slide content
```

应忽略以下内容，除非用户明确要求保留为正文：

```text
1. 模板页脚
2. 页码
3. 版权声明
4. 安全分类
5. 公司 logo
6. 重复模板装饰元素
```

这些模板元素必须来自 `template_pptx`，不得从参考图片截图复制。

### 5. Build Content Extraction Table

生成或内部维护如下内容提取表：

```markdown
| Ref Image | Output Page | Extracted Title | Extracted Body Summary | Tables / Diagrams Detected | Icons Detected | Confidence | Notes |
|---|---:|---|---|---|---|---|---|
| ref_01.png | 1 | ... | ... | ... | ... | High / Medium / Low | ... |
| ref_02.png | 2 | ... | ... | ... | ... | High / Medium / Low | ... |
```

如果用户没有要求展示中间过程，可以将表作为内部工作产物。最终交付必须说明是否存在低置信度提取。

### 6. Create Page Mapping Table

每个输出页必须映射到：

- 一个参考图片
- 一个模板源页或 source layout
- 一个提取标题
- 一个提取内容结构

表格格式：

```markdown
| Output Page | Reference Image | Extracted Title | Source Template Page / Layout | Extracted Content Type | Icons | Confidence | Status |
|---:|---|---|---|---|---|---|---|
| 1 | ref_01.png | ... | sample.pptx page X / layout name | title + bullets + cards | 3 | High | Ready |
| 2 | ref_02.png | ... | sample.pptx page Y / layout name | table + key message | 2 | Medium | Needs QA |
```

没有页面映射表，不得开始重建幻灯片。

### 7. Crop Icons

从参考图片中单独裁剪图标。

要求：

- 每个图标保存为独立 PNG。
- 保留完整边界和适度 padding。
- 不带入多余线条、文字、表格边框、bullet 点。
- 小图标、圆形图标、箭头图标、带外圈图标要重点检查。
- 不使用整页截图遮挡的方式伪装图标。

### 8. Rebuild Slides

使用 PowerPoint 原生可编辑对象重建：

- 文本框用于标题、正文、bullet、标签。
- PPT 原生表格用于表格。
- PPT 原生形状和连接线用于流程图、箭头、结构图。
- 独立 PNG 用于裁剪图标。
- 模板母版/版式用于页脚、logo、页码、安全标识。

注意：

- 参考图片中的文字必须转成可编辑文本。
- 表格必须转成可编辑表格。
- 流程图文字必须转成可编辑文本框。
- 图标可以是图片，但必须是独立对象。
- 页面底部内容不得压住模板页脚或页码。

### 9. Render and QA

生成后必须渲染所有页面预览图，逐页检查：

- 模板继承是否正确
- 页面比例是否正确
- 文字是否溢出
- 文字是否重叠
- 表格是否可编辑
- 图标是否裁切完整
- 页脚、logo、页码、安全分类是否来自模板
- 是否存在整页截图
- 是否存在默认 Office 样式痕迹
- 是否存在占位符残留

发现问题必须修正并重新渲染检查。

### 10. Final Delivery

最终交付必须包含：

- PPTX 文件路径
- 输出文件名
- 使用的模板文件
- 参考图片数量
- 页面数量
- 模板继承状态
- 内容提取置信度摘要
- 页面映射表
- QA 检查结果
- 字体替换风险
- 已知限制

---

## 7. 内容提取规则

### 7.1 标题提取规则

- 优先将页面顶部最大、最醒目、最接近标题区域的文本识别为页面标题。
- 如果顶部没有明显标题，则从页面主标题、章节标题或最大字号文本中判断标题。
- 如果参考图片没有明确标题，可以基于主要内容生成简洁标题，但必须标记为 `inferred`。
- 不得凭空编造与参考图片无关的标题。
- 标题必须保留原始语言，除非用户明确要求翻译。

### 7.2 正文提取规则

- 保留参考图片中的原始语言。
- 保留 bullet 层级。
- 保留数字、日期、百分比、单位、金额、专有名词、缩写。
- 保留表格行列关系。
- 保留流程图节点之间的逻辑顺序。
- 保留卡片标题与卡片正文的对应关系。
- 对看不清的文字标记为 `[unclear]`。
- 对可能识别错误的文字标记为 `low confidence`。
- 不要为了“好看”擅自改写原文含义。

### 7.3 表格提取规则

- 识别表头、行名、列名、合并单元格、备注。
- 保持行列结构。
- 重建为 PPT 原生表格。
- 表格文字不得贴边或溢出单元格。
- 如果行列边界不清，标记为 `low confidence` 并优先保守重建。

### 7.4 流程图 / 图表 / 卡片提取规则

- 识别节点、连线、箭头方向、分组关系。
- 保留流程顺序和逻辑方向。
- 图表标题、轴标签、图例、数据标签必须提取为可编辑文本。
- 卡片标题和卡片正文必须保持对应。
- 图形主体优先用原生形状重建，复杂局部图标可裁剪为独立 PNG。

---

## 8. 图标裁剪规则

每个图标必须从参考图片中单独裁剪，并作为独立 PNG 图片对象插入。

### 8.1 裁剪要求

- 每个图标必须是单独图片对象。
- 不允许插入整页截图后遮挡。
- 裁剪时必须保留完整图标边界。
- 不能切断圆形边框、箭头尖端、外圈、阴影或图标线条。
- 图标本体四周建议保留 6–12 px padding。
- 不要把分隔线、表格线、卡片边框、bullet 点、标题栏竖线裁进图标。
- 如果裁剪不干净，必须重新调整裁剪区域。
- 不要用 PPT 内遮罩掩盖错误裁剪。
- 同页同类图标大小、留白、视觉重量必须统一。

### 8.2 图标 QA

裁剪后必须检查：

- 图标没有被切断。
- 图标没有多余横线/竖线/表格线。
- 图标没有带入不相关文字或 bullet。
- 图标边缘有足够留白。
- 图标在 PPT 中缩放后仍完整显示。
- 图标背景透明或与参考页一致。

---

## 9. 字体和品牌规则

### 9.1 默认字体规则

如果模板没有其他明确字体规则，默认使用：

```text
Title: Ubuntu Medium, 32pt
Subtitle: Ubuntu, 20pt
Heading: Ubuntu, 14pt
Body: Ubuntu, 14pt
```

### 9.2 模板字体优先

如果模板声明了不同的 theme fonts，则模板 theme fonts 优先。

如果运行环境缺少字体：

- PPTX 内仍必须声明目标字体。
- 预览渲染可能发生字体替换。
- 最终交付说明必须报告字体替换风险。

### 9.3 品牌元素

品牌颜色、logo、页脚、页码、安全标识必须从模板继承。

不得通过手工画类似图形的方式伪造模板继承。

---

## 10. Quality Gates / Definition of Done

输出只有在以下条件全部满足时才合格。

### 10.1 文件与模板继承

- PPTX 文件可以打开。
- 页面数量正确。
- 页面比例与模板一致，通常为 16:9。
- 输出 PPTX 是从 `template_pptx` 复制生成，而不是空白新建。
- slide master 已保留。
- slide layouts 已保留或继承。
- theme fonts 已保留。
- theme colors 已保留。
- 页脚、logo、页码、安全分类已保留。
- 没有明显默认 Office 空白模板痕迹。

### 10.2 内容提取 QA

- 每页标题已从参考图片中自动提取或合理推断。
- 每页正文已从参考图片中自动提取。
- bullet 层级已保留。
- 表格文字已按行列关系提取并重建为 PPT 原生表格。
- 流程图文字、图表标签、卡片文字已提取并重建。
- 没有要求用户手动输入页面标题和正文。
- 没有把参考图片中的整页文字作为截图插入。
- 看不清或低置信度文字已标记并说明。
- 模板页脚、页码、logo、安全标识来自模板，而不是从参考图片截图复制。

### 10.3 可编辑性 QA

- 标题可编辑。
- 小标题可编辑。
- 正文可编辑。
- bullet 可编辑。
- 表格为 PPT 原生表格。
- 卡片为形状 + 文本框。
- 流程图为形状 + 连接线 + 文本框。
- 箭头为形状或连接线。
- 页码来自模板母版或可编辑文本。
- 图标是独立 PNG 图片对象。
- 没有整页参考图或整页截图。

### 10.4 视觉 QA

- 文字没有溢出。
- 文字没有重叠。
- 卡片内边距充足。
- 表格文字不贴边。
- 流程箭头和连接线对齐。
- Key Message 区域完整显示。
- 页面底部内容没有压住页脚或页码。
- 图标没有被切断。
- 图标没有带入多余线条。
- 没有占位符残留，例如 “Click to add title”。
- 所有页面已渲染预览并逐页检查。

---

## 11. Failure Handling / 失败处理

### 11.1 无法读取或复制模板

如果无法读取或复制 `template_pptx`：

1. 停止。
2. 说明模板继承无法完成。
3. 不生成近似模板风格 PPT。
4. 请求用户重新上传有效模板文件。

### 11.2 无法保留 slide master 或 layout

如果无法保留 slide master 或 layout：

1. 停止，或明确标记输出为 `non-compliant`。
2. 不得声称输出已继承模板。
3. 说明受影响的模板元素。

### 11.3 参考图片文字不可读

如果参考图片中文字不可读：

1. 不要编造缺失文字。
2. 将不清楚部分标记为 `[unclear]`。
3. 只针对不可读区域提出定向问题。
4. 不要求用户重写整页内容。
5. 如果用户不补充，带着 `[unclear]` 或省略该部分继续，并在交付说明中列出限制。

### 11.4 参考图片分辨率过低

如果图片分辨率过低导致大部分内容无法提取：

1. 请求用户上传更高清版本。
2. 不要求用户手动重写全部内容。
3. 如果用户接受限制，则继续并标记低置信度。

### 11.5 图标裁剪不可靠

如果图标裁剪不干净：

1. 重新调整裁剪区域。
2. 不要用遮罩掩盖错误裁剪。
3. 标记存在风险的图标。
4. 在最终交付说明中列出风险。

### 11.6 字体渲染不可用

如果本地环境缺少目标字体：

1. PPTX 仍声明目标字体。
2. 报告预览字体替换风险。
3. 不因预览替换而擅自改用默认 Office 字体。

### 11.7 无法渲染预览

如果无法渲染预览图：

1. 说明视觉 QA 未完成。
2. 不声称已完成逐页渲染检查。
3. 仍执行文件结构和可编辑性检查。

---

## 12. 输出契约 / Output Contract

最终回复必须包含以下结构。

```markdown
## Delivery Summary

- PPTX path:
- Output filename:
- Template used:
- Reference images used:
- Number of slides:
- Page size:
- Template inheritance status:
- Slide master preserved: Yes / No / Unknown
- Layouts preserved: Yes / No / Unknown
- Theme fonts preserved: Yes / No / Unknown
- Theme colors preserved: Yes / No / Unknown
- Reference image content extracted: Yes / No
- Render QA completed: Yes / No
- Font substitution risk:
- Known limitations:

## Page Mapping Table

| Output Page | Reference Image | Extracted Title | Source Template Page/Layout | Extracted Content Type | Confidence | Status |
|---:|---|---|---|---|---|---|

## Content Extraction Confidence

| Output Page | Ref Image | Confidence | Unclear Items | Notes |
|---:|---|---|---|---|

## QA Checklist

| Check Item | Result | Notes |
|---|---|---|
```

---

## 13. 正例

### 正例 1

```markdown
User:
请基于 sample.pptx 和这 5 张参考图片，生成一个可编辑 PPT。标题正文从图片里提取，不要插入整页截图，必须继承模板。

Expected Skill Behavior:
- Trigger this skill.
- Detect or ask for template and reference images.
- Do not ask user to manually provide titles or body text.
- Copy sample.pptx as output.
- Analyze template master/layout/theme.
- Extract titles and body content from images.
- Build page mapping.
- Crop icons.
- Rebuild slides with native PPT objects.
- Render QA.
- Deliver PPTX and QA report.
```

### 正例 2

```markdown
User:
帮我把这张截图还原成一页公司模板风格的 PPT，所有文字和表格都要可编辑。

Expected Skill Behavior:
- Trigger this skill.
- Require or detect template_pptx.
- Use screenshot as structural and content reference only.
- Extract title/body/table text automatically.
- Rebuild text/table/shapes natively.
- Crop only icons as images.
```

### 正例 3

```markdown
User:
我上传了 template.pptx 和 8 张 slide 截图，帮我做成正式可编辑版本。

Expected Skill Behavior:
- Trigger this skill.
- Ask only whether the images are in slide order if ambiguous.
- Do not request manual page titles.
- Extract content from the screenshots.
- Rebuild using copied template.
```

---

## 14. 反例

### 反例 1

```markdown
User:
帮我写一个 PPT 大纲。

Expected Behavior:
- Do not trigger this skill.
- This is content planning, not template-based editable PPT reconstruction.
```

### 反例 2

```markdown
User:
直接把这些图片放进 PPT，每张图片一页。

Expected Behavior:
- Do not trigger this skill unless the user also requires editable reconstruction.
- This skill forbids screenshot-only slide generation.
```

### 反例 3

```markdown
User:
不用模板，随便做一个好看的 PPT。

Expected Behavior:
- Do not trigger this skill.
- This skill is specifically for template-based editable PPT reconstruction.
```

### 反例 4

```markdown
User:
参考图片里已经有内容，帮我还原成可编辑 PPT。

Wrong Behavior:
- 请提供每页标题和正文。

Correct Behavior:
- 我会从参考图片中自动提取标题和正文。请提供模板 PPT 和参考图片。
```

---

## 15. 关联参考文档

本 Skill 可参考以下文件：

- `references/ppt-generation-workflow.md`
- `references/template-inheritance-rules.md`
- `references/reference-image-content-extraction.md`
- `references/icon-cropping-rules.md`
- `references/qa-checklist.md`
- `references/user-input-template.md`
- `references/test-cases.md`

这些文件用于展开细节，但 `SKILL.md` 的规则具有最高执行优先级。
