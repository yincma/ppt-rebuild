# Template Inheritance Rules

## 核心规则

`template_pptx` 不是视觉参考，而是输出 PPTX 的基础文件。

必须：

1. 复制 `template_pptx` 为输出文件。
2. 在复制件上编辑。
3. 保留 slide master。
4. 保留 slide layout。
5. 保留 theme fonts。
6. 保留 theme colors。
7. 保留页脚、logo、页码、安全标识。
8. 保留模板中的页面比例和尺寸。

禁止：

- 从空白 PPTX 新建后手工模仿模板。
- 手工画一个类似页脚来替代模板页脚。
- 手工贴一个 logo 来假装继承模板。
- 忽略 slide master / layout。
- 使用默认 Office / Aptos / Calibri 空白模板风格。

## 模板与参考图片冲突时的优先级

1. 模板母版、版式、主题字体、主题色、页脚、logo、页码、安全标识。
2. 参考图片中的文本内容。
3. 参考图片中的页面结构。
4. 参考图片中的局部图标。
5. 参考图片配色，仅在不违反模板主题色时参考。

## 失败处理

如果无法继承模板，应停止或标记为不合规，不得声称已使用模板。
