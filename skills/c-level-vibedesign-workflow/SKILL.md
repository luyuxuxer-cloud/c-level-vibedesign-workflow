---
name: c-level-vibedesign-workflow
description: Use when the user wants to run the C-level Vibedesign Workflow / C级 Vibedesign Workflow: collaborate on a product design/vibedesign request from PRD to Figma delivery, especially for mature product surfaces that need component-based additions, optimizations, warnings, states, annotations, or handoff docs. Trigger when the user says 使用 c-level-vibedesign-workflow, 使用 c-level-vibedesign-workflow，帮我处理这个设计需求, / c-level-vibedesign-workflow, /c-level-vibedesign-workflow, C-level vibedesign workflow, C级 vibedesign workflow, vibedesign, vibecoding design, PRD-to-Figma, design flow, Figma handoff, small validation module, design annotations, or asks to turn a product requirement into Figma screens using existing components.
metadata:
  short-description: C-level Vibedesign Workflow
---

# C-level Vibedesign Workflow

Use this skill to turn a product requirement into a Figma-ready design flow while keeping the work grounded in the user's existing product architecture and component library.

## Best Fit

Use this workflow for:

- Existing product pages that need a module, state, warning, drawer, empty state, or copy/logic adjustment.
- Requirements with a PRD, Figma source, existing component library, and constrained design space.
- B-side or operational tools where consistency, hierarchy, spacing, and handoff clarity matter more than visual exploration.
- Work that needs both design output and研发交付说明.

Be cautious for:

- 0-to-1 product exploration with unclear direction.
- Brand-heavy, campaign-heavy, or highly creative pages.
- Requirements without clear states, rules, or target Figma page.
- Work that requires new component design before the component library decision is made.

## Default Workflow

1. **Collect inputs first**
   - PRD or requirement link/content
   - Target Figma page/section link where work must be created
   - Original design frame(s)
   - Component guidance: prefer a component-library/design-system skill when available; avoid asking the agent to read a full component library file if metadata is too large. If no skill exists, provide target component node links, reference component links, or style/token examples instead.
   - Existing demo/HTML/code repo if available
   - Delivery target: Figma only, annotations, dev doc, code, or all

2. **Understand before editing**
   - Summarize the user goal, trigger conditions, user scenarios, affected pages, states, fields, CTA, and edge cases.
   - Map requirement points to product flow and Figma nodes.
   - Identify which parts are visual changes and which are business/display logic.

3. **Start with a small validation module**
   - Suggest one smallest module/state to validate.
   - Do not expand to the full flow until the user confirms the validation module.
   - The validation must be created directly in the user's target Figma page/section, not only shown as a screenshot.
   - Return a Figma node link for review.

4. **Iterate narrowly**
   - If the user says the validation is wrong, modify only that module.
   - Ask what to align with only when the correction cannot be inferred from the Figma/page context.
   - Do not update dev docs while the design is still being validated.

5. **Scale to complete flow**
   - After validation is accepted, extend the same pattern to the full page flow, drawer, empty/error states, and related screens.
   - Preserve existing product hierarchy, spacing, typography, tokens, and component usage.
   - Prefer cloning and adapting existing Figma nodes/components over redrawing from scratch.

6. **Finalize annotations**
   - Use concise design annotations that explain position, trigger, display rules, fields, interaction, and edge cases.
   - Avoid long list-heavy annotations inside the canvas.
   - Keep annotation titles in English if useful for handoff; use Chinese body text when the team discussion is in Chinese.

7. **Prepare engineering handoff only after design confirmation**
   - Include Figma links, changed pages/modules, display logic, data fields, sorting, limits, CTA behavior, empty states, and QA checklist.
   - If the user works with a dev AI Agent, write a precise implementation prompt describing only the intended code changes and acceptance criteria.

## Required Guardrails

- Always require a target Figma page/section link before creating design.
- Work directly in the provided Figma file/page when the user asks for design output.
- Use existing components, component instances, and local patterns whenever possible.
- For component library input, prefer reusable skills or precise component/reference links over a full library file, because full library metadata can be too large and noisy.
- Do not introduce new component design unless the user explicitly approves it.
- Treat screenshots as previews only; final confirmation happens in Figma.
- Preserve unrelated user edits in Figma and in local files.
- Keep dev docs separate until the visual design is approved.

## Response Pattern

When starting a new vibedesign request, first output:

1. PRD理解摘要
2. 页面 flow / 状态清单
3. 设计改动点
4. 建议先验证的小模块
5. 需要用户确认的问题

If enough information is already available and the user asks to execute, create the validation module directly in Figma and return its node link.

## Feedback Template

When the user says a validation module is wrong, interpret their feedback in this structure:

```md
这个验证模块还不对，请先只改这个模块，不要继续做后面的 flow。

Figma 位置：
- Page / section：
- Frame / node：

具体问题：
1.
2.
3.

请对齐：
-

我期望你怎么改：
-

请直接改回我给你的 Figma 设计稿里。改完后给我这个模块的 Figma node 链接，我会在 Figma 原稿里确认。不要扩展其他页面，不要更新研发 Doc。
```

## Naming

Use **C-level Vibedesign Workflow** as the human-facing name.
