# PPT Generation Request

请用下面模板向 AI 提交需求。默认不需要手动填写每页标题和正文，AI 会从参考图片中自动提取。

## Template PPTX / 模板 PPT

请上传或指定：

```text
/path/to/sample.pptx
```

说明：这个文件会被复制为输出 PPT 的基础文件，不是普通视觉参考。

## Reference Images / 参考图片

请上传每页对应的参考图片，例如：

```text
/path/to/ref_01.png
/path/to/ref_02.png
/path/to/ref_03.png
/path/to/ref_04.png
/path/to/ref_05.png
```

AI 会从参考图片中自动提取：

- 页面标题
- 正文
- bullet
- 表格文字
- 流程图文字
- 卡片文字
- 图表标签
- Key Message
- 局部图标

## Output / 输出

```text
File name: final_deck.pptx
Output directory: /path/to/output
```

如果不指定文件名，AI 可自动生成。

## Special Requirements / 特殊要求

可选填写：

```text
- 参考图片按文件名顺序一张对应一页
- 保留模板中的安全标识
- 所有正文保持原始语言
- 图标从参考图片裁剪
- 输出页面映射表和 QA 检查结果
```

## Example Request

```markdown
请基于我上传的 `sample.pptx` 和 5 张参考图片生成一个可编辑 PPT。

要求：
- 使用 `sample.pptx` 作为输出 PPT 的基础文件，不要从空白 PPT 新建。
- 参考图片按上传顺序一张对应一页。
- 页面标题、正文、表格、流程图文字都从参考图片中自动提取。
- 不要把参考图片整页插入 PPT。
- 图标从参考图片中单独裁剪成独立 PNG。
- 最终输出 PPTX、页面映射表、内容提取置信度和 QA 结果。
```
