# C-level Vibedesign Workflow

> A structured AI workflow for turning mature product requirements into Figma-ready design flows, validation modules, annotations, and engineering handoff notes.

## 中文

**C-level Vibedesign Workflow** 是一个面向产品设计师的 AI workflow。它适合在已有产品架构、已有组件库、已有 PRD 的基础上，帮助设计师和 AI 一起完成从需求理解到 Figma 设计落地的流程。

它尤其适合这类需求：

- 在成熟产品页面上新增模块、状态、warning、drawer、empty state 或文案逻辑。
- 根据 PRD 梳理页面 flow、触发条件、展示规则、字段和 CTA。
- 先做一个小模块验证 AI 的设计还原能力，再逐步扩展到完整 flow。
- 直接在用户提供的 Figma page/section 中创建设计，而不是只输出截图。
- 最后统一补充设计标注和研发交付说明。

### 适用场景

- B 端工具、运营后台、广告/创作者平台、数据看板等成熟产品界面。
- 设计空间较小、需要严格沿用现有组件和页面结构的需求。
- 需要同时给设计团队和研发团队交付的改版、增补、优化类需求。

### 不太适合

- 0 到 1 的探索型产品方向。
- 品牌活动页、强视觉创意页、营销型页面。
- PRD 不清楚、没有目标 Figma 页面、没有参考组件的需求。

### 推荐触发方式

```txt
使用 c-level-vibedesign-workflow，帮我处理这个设计需求。
```

或者：

```txt
/c-level-vibedesign-workflow
```

### 推荐输入

```txt
我想使用 c-level-vibedesign-workflow 做一个设计需求。

PRD：
- [贴链接或需求摘要]

Figma 目标页面：
- [必须提供 page / section / frame link]

参考设计：
- [原页面、相关 flow、参考组件 node link]

组件约束：
- 优先给组件库 skill；如果没有，就给目标组件或参考组件的 Figma link。
- 不要直接丢完整组件库大文件，元数据太大时会影响判断。

我希望先验证的小模块：
- [一个最小模块或状态]

最终交付：
- Figma 设计稿
- 设计标注
- 研发交付说明 / AI Agent 实现 prompt
```

## English

**C-level Vibedesign Workflow** is an AI-assisted product design workflow for designers working on mature product surfaces. It helps convert PRDs into Figma-ready flows while preserving existing product architecture, component usage, spacing, typography, and engineering handoff clarity.

It is especially useful for:

- Adding modules, states, warnings, drawers, empty states, or copy/logic updates to existing product pages.
- Mapping PRD requirements to page flows, trigger conditions, display rules, fields, and CTAs.
- Starting with a small validation module before scaling to the full flow.
- Creating designs directly inside the user's target Figma page or section.
- Producing concise design annotations and engineering handoff notes after the design is confirmed.

### Best fit

- B2B tools, operation consoles, creator/ad platforms, dashboards, and mature product interfaces.
- Requirements with constrained design space and strong component-library dependency.
- Incremental product changes that need both design and engineering handoff.

### Less ideal for

- 0-to-1 product exploration.
- Brand-heavy, campaign-heavy, or highly creative landing pages.
- Requests without a clear PRD, target Figma page, or reference component.

### Suggested trigger

```txt
Use c-level-vibedesign-workflow to help me handle this design request.
```

or:

```txt
/c-level-vibedesign-workflow
```

### Suggested input

```txt
I want to use c-level-vibedesign-workflow for a design request.

PRD:
- [Link or requirement summary]

Target Figma page:
- [Required page / section / frame link]

Reference design:
- [Original page, related flow, reference component node links]

Component constraints:
- Prefer a component-library skill when available. If not, provide target component or reference component Figma links.
- Avoid sending a full component library file when the metadata is too large.

Small validation module:
- [One smallest module or state to validate first]

Final deliverables:
- Figma design
- Design annotations
- Engineering handoff doc / AI Agent implementation prompt
```

## Skill Package

The actual skill lives at:

```txt
skills/c-level-vibedesign-workflow/SKILL.md
```

Install or publish this folder as a Codex-compatible skill.

