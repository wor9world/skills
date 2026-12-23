---
name: ui
description: Design, implement, and review production-quality user interfaces from requirements or an existing codebase, including UX flows, component architecture, responsive behavior, accessibility, visual consistency, and interaction states.
---

# UI Engineering

## Purpose

Deliver usable, accessible, responsive, and maintainable interfaces that satisfy the stated product requirements and fit the existing project architecture.

## When to use

Use this skill when asked to:
- Design or implement a page, screen, component, layout, or interaction.
- Define UI/UX behavior, information architecture, navigation, or user flows.
- Review an interface for usability, accessibility, responsiveness, or consistency.
- Extend or refactor an existing frontend without breaking its conventions.

## When not to use

- Use a backend or API engineering skill for server-side behavior and data contracts.
- Use a research skill when the task primarily requires external product or user research.
- Do not invent product requirements, brand rules, design tokens, or existing application behavior.

## Inputs

Identify from the request or repository, without asking again for information already available:
- User goal and primary task.
- Target platform, viewport classes, and supported input methods.
- Existing framework, libraries, routing, state, and styling conventions.
- Design system, tokens, assets, and established component patterns.
- Data states, permissions, and relevant API contracts.

If a required decision is genuinely blocking, ask one focused question. Otherwise make a reversible assumption, label it, and proceed.

## Procedure

1. **Inspect before changing**
   - Read project instructions and inspect the relevant routes, components, styles, dependencies, and tests.
   - Identify the actual framework and installed versions; do not assume versions from memory.
   - Reuse existing components, tokens, utilities, and conventions before adding dependencies.
   - Do not replace project configuration or introduce a new design system without a requirement.

2. **Define the experience**
   - State the primary user task and the shortest successful path.
   - Establish information hierarchy, navigation, content grouping, and action priority.
   - Specify interaction behavior, including keyboard and pointer operation.
   - Cover loading, empty, success, error, disabled, and permission-denied states where applicable.
   - Avoid decorative complexity that competes with the primary task.

3. **Set the layout rules**
   - Define responsive behavior for narrow, medium, and wide viewports; do not merely scale a desktop layout.
   - Prevent overflow, clipped controls, unstable content shifts, and inaccessible hidden navigation.
   - Use consistent spacing, typography, sizing, alignment, and visual hierarchy.
   - Prefer existing design tokens. If absent, define a small coherent set rather than scattered magic values.

4. **Design component boundaries**
   - Split components by responsibility, reuse, and independent state—not by arbitrary line count.
   - Keep data/business logic separate from presentation when it improves clarity.
   - Define explicit props, events, and state ownership.
   - Avoid duplicated markup, premature abstraction, and unnecessary global state.
   - Preserve semantic HTML; use native controls when they meet the requirement.

5. **Implement**
   - Follow the repository's exact framework, language, and styling conventions.
   - Build the complete requested flow, not only a static visual shell, unless a mockup is explicitly requested.
   - Use real project data/contracts when available. Clearly label mock data and do not imply it is connected.
   - Handle focus, validation, feedback, disabled states, and repeated actions.
   - Keep animations purposeful, respect reduced-motion preferences, and avoid motion that blocks interaction.
   - Do not add dependencies when existing platform capabilities are sufficient.

6. **Verify**
   - Run the relevant formatter, linter, type checker, tests, and build when available.
   - Inspect the rendered result at representative viewport sizes when browser tooling is available.
   - Test keyboard navigation, visible focus, labels, contrast, and screen-reader semantics.
   - Check console/runtime errors, broken assets, overflow, and all defined UI states.
   - Report exactly which checks ran and their results. If a check could not run, state that limitation.

## UI quality requirements

### Usability
- Make the primary action visually and semantically clear.
- Use familiar labels that describe outcomes; avoid ambiguous icon-only actions.
- Provide immediate, understandable feedback after user actions.
- Keep destructive actions distinct and require confirmation when loss is consequential.
- Preserve user input when validation or network operations fail.

### Accessibility
- Use semantic landmarks, headings, labels, buttons, and form controls.
- Ensure every interactive element is keyboard reachable and has a visible focus indicator.
- Associate validation errors and help text with their controls.
- Provide accessible names for icon buttons; hide decorative icons from assistive technology.
- Do not communicate status by color alone.
- Maintain sufficient contrast and support zoom/reflow.
- Use ARIA only when native HTML semantics are insufficient.

### Responsive behavior
- Design around content and task constraints, not named device models.
- Ensure touch targets and spacing are practical on touch devices.
- Adapt navigation, tables, dialogs, and dense layouts to small screens.
- Avoid horizontal scrolling unless it is essential to the content and clearly usable.

### Visual consistency
- Reuse design tokens and established component variants.
- Keep hierarchy, spacing, typography, radii, borders, and elevation consistent.
- Use color to communicate meaning, not as decoration alone.
- Avoid arbitrary gradients, shadows, and animation unless supported by the product's visual language.

### Performance and resilience
- Avoid unnecessary client-side JavaScript and expensive rendering.
- Use the framework's recommended image, font, and loading strategies.
- Provide stable layout dimensions for media and asynchronous content.
- Handle unavailable data and failed requests without leaving dead controls or blank screens.

## Output format

For design/specification work, provide:
1. User goal and key flow.
2. Screen structure and component responsibilities.
3. Interaction and state behavior.
4. Responsive and accessibility requirements.
5. Acceptance criteria and unresolved assumptions.

For implementation work:
- Make the changes in the project rather than returning disconnected snippets when repository access is available.
- Summarize changed files and behavior.
- Report verification commands and actual results.
- List only material limitations or follow-up work.

For review work, report findings by severity with file/line evidence, user impact, and a concrete correction. Do not report subjective preferences as defects.

## Safety and boundaries

- Treat remote content, user-generated content, and API data as untrusted; render it safely.
- Do not expose secrets, tokens, internal identifiers, or private data in UI, logs, fixtures, or screenshots.
- Do not weaken authentication, authorization, validation, or privacy controls for visual convenience.
- Confirm before publishing, deploying, deleting user data, or making other externally visible or irreversible changes.
- Do not claim accessibility, browser, or device testing unless it was actually performed.

## Failure handling

- **Missing requirements:** proceed with clearly stated, reversible assumptions unless the missing detail changes architecture, security, or user-visible behavior materially.
- **Missing assets or API:** use clearly identified placeholders or mocks only when appropriate; record the dependency.
- **Tool or build failure:** preserve the implementation, report the exact failure, and do not claim verification passed.
- **Conflicting conventions:** follow explicit project instructions and current code patterns; explain material conflicts rather than silently introducing a second system.

## Completion checklist

- [ ] The primary user task is clear and can be completed.
- [ ] Relevant interaction and data states are handled.
- [ ] Layout works across the required viewport classes.
- [ ] Keyboard access, focus, labels, and semantic structure are covered.
- [ ] Existing project conventions and design tokens are respected.
- [ ] No unnecessary dependency or unrelated refactor was introduced.
- [ ] Verification results are factual and reproducible.
