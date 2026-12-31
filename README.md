# UI 精修与原型微调 · UI Polish

Lightweight design feedback and focused edits for existing web, mobile app, and mini program prototypes.

适用于已有 Web、H5、小程序和 App 原型的局部调整。问建议时只给判断；明确要改时，沿用现有设计，先查共享组件影响范围，再改指定区域。

## V2 如何验证

- **L0**：无布局或行为风险的短文案、图标或颜色调整，静态检查足够时免预览。
- **L1**：布局、间距或换行有变化，检查目标尺寸下的实际呈现和相邻元素。
- **L2**：交互变化，验证主路径和一个高风险分支；涉及布局时同轮检查。

按最高相关风险选一档。修复本次引入的问题后可定向复查一次，不默认生成完整 QA 报告。移动端按需配合可用的 `mobile-ui-design`，它不是安装依赖。

新增页面、整体改版、精确复刻、正式验收或全面审查应使用相应的完整流程。公开分享和部署不属于本技能。

## Install

本仓库已公开，可直接使用 Skills CLI 安装。

```bash
npx skills add night-silence-z/skill-product-design-fast --skill ui-polish
```

旧调用名为 `$product-design-fast`。新安装使用 `$ui-polish`。需要继续使用旧提示词时，请保留新技能，并将仓库中的 [旧名入口](product-design-fast/) 一并放入同一技能目录，两个文件夹并列。旧名入口只转交请求。

Copy `ui-polish/` into your user-level skills directory, then start a new Codex task.

```text
%USERPROFILE%\.codex\skills\ui-polish\
```

Invoke it explicitly with `$ui-polish`.

## Repository structure

```text
ui-polish/
  SKILL.md
  agents/
    openai.yaml
```
