# Component File Variants Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 将组件变体按 `组件族 + PascalCase` 拆成独立文件并全部放在 `src/` 根目录, 同时保持现有 mode API 和运行时行为。

**Architecture:** 共享生命周期、校验和动画逻辑保留在 `*Base.svelte` 或现有公共模块中; 文件级变体负责各自的公开 props 和渲染入口; 原 `Button`、`Input`、`Modal`、`Tab` 保留为兼容分发器。所有组件文件、变体类型和组件级辅助文件扁平放入 `src/`, `hooks/` 与 `utils/` 继续保存框架逻辑和纯函数。

**Tech Stack:** Svelte 5 runes, TypeScript, Vite+, `@testing-library/svelte`, happy-dom, svelte-check, svelte-package, publint.

**Spec:** `docs/superpowers/specs/2026-11-27-component-file-variants-design.md`

## Global Constraints

- 组件文件统一放置在 `src/` 根目录。
- 文件名使用组件族前缀加 PascalCase 变体, 不使用连字符, 例如 `ButtonIcon.svelte`。
- 保留旧的 `Button/Input/Modal/Tab` mode API、绑定、事件、默认值和视觉行为。
- 新变体从 `src/index.ts` 导出, 现有导出名称继续可用。
- 保留当前工作区已有未提交修改, 不修改无关文件。
- `hooks/`、`utils/`、路由状态机和主题状态模块不迁移为组件目录。

## Review Focus

- 旧 mode 分发是否仍然正确选择对应变体, 且联合绑定值没有被改变。
- 直接使用新变体时, 可访问属性、事件和默认值是否与原 mode 分支一致。
- 共享基础组件是否只保留一套动画、Promise 忙碌态、校验和生命周期逻辑。
- 所有相对导入、测试 fixture 和 package 子路径是否在扁平化后仍可解析。
- 组件目录中是否还残留不符合前缀规则的 `.svelte` 文件。

### Task 1: 扁平化现有组件内部文件

**Files:**

- Move: `src/input/TextField.svelte` -> `src/InputTextField.svelte`
- Move: `src/input/NumberField.svelte` -> `src/InputNumberField.svelte`
- Move: `src/input/RangeField.svelte` -> `src/InputRangeField.svelte`
- Move: `src/input/CheckField.svelte` -> `src/InputCheckField.svelte`
- Move: `src/input/CaptchaField.svelte` -> `src/InputCaptchaField.svelte`
- Move: `src/tab/Panel.svelte` -> `src/TabPanel.svelte`
- Move: `src/tab/navMetrics.ts` -> `src/tabNavMetrics.ts`
- Move: `src/input/captcha.ts` -> `src/inputCaptcha.ts`
- Modify: all imports in `src/`, `test/`, and `demo/` that reference moved files
- Test: existing form, tabs, captcha, layout, list, and overlay suites

**Interfaces:**

- Produces flat internal component paths used by later tasks.

- [ ] **Step 1: Add path assertions to the public structure test**
      Extend `src/public-api.test.ts` with a filesystem assertion that the moved `.svelte` files exist at the flat paths and the old `src/input/` and `src/tab/Panel.svelte` paths do not.
- [ ] **Step 2: Run the structure test and verify it fails**
      Run `pnpm exec vite-plus test src/public-api.test.ts`; expected failure names at least one missing flat path.
- [ ] **Step 3: Move files and update imports**
      Use `mv` and update relative imports while preserving source text and behavior. Keep pure helper tests next to their flat helper files.
- [ ] **Step 4: Run the affected suites**
      Run `pnpm exec vite-plus test src/public-api.test.ts src/form.test.ts src/tabs.test.ts src/input/captcha.test.ts`; expected all pass.
- [ ] **Step 5: Commit**
      Commit with `refactor: flatten component implementation files`.

### Task 2: Split Button and Input variants

**Files:**

- Create: `src/ButtonBase.svelte`, `src/ButtonIcon.svelte`, `src/ButtonText.svelte`, `src/ButtonFilled.svelte`, `src/ButtonOutlined.svelte`
- Modify: `src/Button.svelte`, `src/buttonTypes.ts`, `src/Button.test.ts`, `src/public-api.test.ts`
- Create: `src/InputText.svelte`, `src/InputTextarea.svelte`, `src/InputPassword.svelte`, `src/InputEmail.svelte`, `src/InputTel.svelte`, `src/InputNumber.svelte`, `src/InputRange.svelte`, `src/InputCheckbox.svelte`, `src/InputRadio.svelte`, `src/InputCaptcha.svelte`
- Modify: `src/Input.svelte`, `src/inputTypes.ts`, `src/form.test.ts`, `test/fixtures/ControlledField.svelte`
- Modify: `src/index.ts`

**Interfaces:**

- Consumes flat `Input*Field` files from Task 1.
- Produces file-level component exports with existing mode-specific props.

- [ ] **Step 1: Add failing export and direct-render tests**
      Assert that `ButtonIcon`, `ButtonFilled`, `InputText`, `InputTextarea`, `InputNumber`, `InputCheckbox`, and `InputCaptcha` are exported and that direct rendering preserves the existing DOM contract.
- [ ] **Step 2: Run the focused tests and verify they fail**
      Run `pnpm exec vite-plus test src/Button.test.ts src/form.test.ts src/public-api.test.ts`; expected failures are missing exports/components.
- [ ] **Step 3: Implement `ButtonBase` and four Button variants**
      Move common click handling, busy state, focus restoration, icon rendering and aria props into `ButtonBase`; each variant supplies its mode and forwards the existing style props. Make `Button.svelte` a thin mode switch.
- [ ] **Step 4: Implement ten Input variant wrappers and update the dispatcher**
      Give each `Input*` component the corresponding discriminated props and bindable value; reuse the flat field implementations. Keep `Input.svelte` responsible only for mode selection and value-type adaptation.
- [ ] **Step 5: Run focused and complete component tests**
      Run `pnpm exec vite-plus test src/Button.test.ts src/form.test.ts src/public-api.test.ts`; expected all pass.
- [ ] **Step 6: Commit**
      Commit with `refactor: add file-level button and input variants`.

### Task 3: Split Modal variants

**Files:**

- Create: `src/ModalBase.svelte`, `src/ModalBottom.svelte`, `src/ModalTop.svelte`, `src/ModalLeft.svelte`, `src/ModalRight.svelte`
- Modify: `src/Modal.svelte`, `src/modalTypes.ts`, `src/overlay.test.ts`, `src/public-api.test.ts`, `src/index.ts`

**Interfaces:**

- Consumes existing `ModalProps` and preserves `bind:open`.
- Produces four direct modal components whose props are `Omit<ModalProps, 'mode'>` plus fixed mode semantics.

- [ ] **Step 1: Add failing direct modal tests**
      Render `ModalBottom` and `ModalRight`, assert dialog classes, close-on-Escape, and `open` writeback match the corresponding mode tests.
- [ ] **Step 2: Run modal tests and verify they fail**
      Run `pnpm exec vite-plus test src/overlay.test.ts src/public-api.test.ts`; expected missing exports/components.
- [ ] **Step 3: Extract shared modal lifecycle into `ModalBase`**
      Move the existing mounted/Tween/dialog close logic unchanged; accept a fixed `mode` and render the existing content slots.
- [ ] **Step 4: Add four fixed-mode wrappers and reduce `Modal.svelte` to dispatch**
      Each wrapper renders `ModalBase` with its fixed mode; the legacy component selects a wrapper from `mode`.
- [ ] **Step 5: Run overlay and public API tests**
      Run `pnpm exec vite-plus test src/overlay.test.ts src/public-api.test.ts`; expected all pass.
- [ ] **Step 6: Commit**
      Commit with `refactor: add file-level modal variants`.

### Task 4: Split Tab variants

**Files:**

- Create: `src/TabBottom.svelte`, `src/TabTop.svelte`, `src/TabLeft.svelte`, `src/TabMenu.svelte`, `src/TabNav.svelte`
- Create or modify: `src/TabBase.svelte`, `src/TabTypes.ts` only if needed for shared props
- Modify: `src/Tab.svelte`, `src/tabs.test.ts`, `test/fixtures/TabHost.svelte`, `src/public-api.test.ts`, `src/index.ts`

**Interfaces:**

- Consumes `TabItem`, `TabDirection`, tab storage helpers, `TabPanel`, `tabNavMetrics`, and existing snippet prop shape.
- Produces five direct components with the same `items`, `panel`, `storageKey`, and `onchange` props, each fixing one `TabMode`.

- [ ] **Step 1: Add failing direct tab tests**
      Render `TabBottom`, `TabMenu`, and `TabNav` directly and assert their root `data-mode`, active item, panel rendering, and index persistence.
- [ ] **Step 2: Run tab tests and verify they fail**
      Run `pnpm exec vite-plus test src/tabs.test.ts src/public-api.test.ts`; expected missing exports/components.
- [ ] **Step 3: Extract shared tab state and panel helpers**
      Move index persistence, reduced-motion panel progress, common navigation item rendering, and cleanup into `TabBase` or shared plain helpers without changing event timing.
- [ ] **Step 4: Implement five fixed-mode components**
      Move each mode's layout, measurements, scroll handling, indicators, and CSS into its own file; retain the existing `TabPanel` contract.
- [ ] **Step 5: Reduce `Tab.svelte` to mode dispatch and run tab tests**
      Run `pnpm exec vite-plus test src/tabs.test.ts src/public-api.test.ts`; expected all pass.
- [ ] **Step 6: Commit**
      Commit with `refactor: add file-level tab variants`.

### Task 5: Public API, documentation, and release verification

**Files:**

- Modify: `src/index.ts`, `src/public-api.test.ts`, `README.md`, `src/route.ts` if flat component paths require it
- Delete: empty `src/input/` and `src/tab/` directories after confirming no tracked files remain

**Interfaces:**

- Consumes all flat component files from Tasks 1-4.
- Produces the final package API and documented naming convention.

- [ ] **Step 1: Add final export inventory assertions**
      Extend `src/public-api.test.ts` with every new file-level component name and assert the old mode components remain exported.
- [ ] **Step 2: Update index exports and README**
      Export all direct variants, document the `组件族 + PascalCase` convention and the compatibility mode API, and update the directory tree.
- [ ] **Step 3: Run the full test suite**
      Run `pnpm exec vite-plus test`; expected zero failures.
- [ ] **Step 4: Run type, package, and formatting checks**
      Run `pnpm run check`, `pnpm run package`, and `pnpm run fmt`; expected zero type/package errors and no formatting changes required.
- [ ] **Step 5: Commit**
      Commit with `refactor: organize components by file-level variants`.
