# ppt-template-rebuilder-skill

这是一个用于“基于模板 PPT 和参考图片生成可编辑 PowerPoint”的 AI Skill 包。

## 核心能力

- 启动时先询问/检测模板 PPT 和参考图片。
- 不要求用户手动输入页面标题和正文。
- 从参考图片自动提取标题、正文、表格、流程图文字、卡片文字、图表标签和图标。
- 复制模板 PPT 作为输出基础，不从空白 PPT 新建。
- 继承 slide master、slide layout、theme fonts、theme colors、页脚、logo、页码、安全标识。
- 用 PowerPoint 原生可编辑对象重建页面。
- 禁止整页截图式 PPT。
- 输出页面映射表、内容提取置信度和 QA 结果。

## 目录结构

```text
ppt-template-rebuilder-skill/
  SKILL.md
  references/
    ppt-generation-workflow.md
    template-inheritance-rules.md
    reference-image-content-extraction.md
    icon-cropping-rules.md
    qa-checklist.md
    user-input-template.md
    test-cases.md
  assets/
    .gitkeep
  scripts/
    .gitkeep
```

## 使用方式

把整个目录作为 AI Skill 包导入目标环境，或将 `SKILL.md` 内容复制到支持 Skill 的 AI 工具中。

第一版为 instruction-only Skill，不依赖脚本运行。
