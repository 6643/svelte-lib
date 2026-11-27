# 组件文件级变体重构设计

## 意图

当前多个组件族把不同形态集中在一个 `mode` 分发器中, 同时部分内部组件位于 `src/input/` 和 `src/tab/` 子目录。目标是让每个可使用的组件形态都有清晰的文件名, 并让同一组件族在 `src/` 根目录按文件名连续排列。

## 目标

- 将组件变体命名为组件族前缀加 PascalCase 变体, 例如 `ButtonIcon.svelte`、`InputTextarea.svelte`、`ModalBottom.svelte`、`TabNav.svelte`。
- 所有 `.svelte` 组件文件放在 `src/` 根目录, 以文件名完成族内归类。
- 为 Button、Input、Modal、Tab 提供独立变体组件入口。
- 保留现有 `<Button mode="icon">`、`<Input mode="text">`、`<Modal mode="bottom">`、`<Tab mode="nav">` 入口及其行为, 作为兼容分发器。
- 保留现有 `src/index.ts` 的导出名称和现有导入路径可用性; 新增变体从公共入口导出。
- 同步源码引用、测试 fixture、测试导入和 README 的目录说明。

## 非目标

- 不改变组件的运行时行为、CSS 视觉效果、绑定方式、事件名称或默认值。
- 不改变 `hooks/`、`utils/`、路由状态机和主题状态模块的职责。
- 不把纯辅助模块强行改成组件文件; `tab` 的指标计算和验证码纯函数仍属于辅助代码, 但不再承载 `.svelte` 组件。

## 约束

- 组件文件统一放置在 `src/` 根目录。
- 文件名规则为 `组件族 + 变体`, 使用 PascalCase, 不使用连字符: `ButtonIcon.svelte`。
- 共享行为可以保留在 `ButtonBase.svelte`、`ModalBase.svelte`、`TabPanel.svelte` 等基础文件中, 但基础文件也必须位于 `src/` 根目录。
- 旧分发器继续负责联合类型收窄和按 mode 选择变体, 不复制业务逻辑。
- 当前工作区已有未提交修改必须保留, 不覆盖无关文件。

## 方案

### 方案 A: 只重命名现有文件

把 `TextField.svelte` 等文件改成带族前缀的名称, 仍由原来的单文件 mode 分支负责渲染。改动风险最低, 但 Button、Modal、Tab 的形态仍然集中, 无法获得真正的文件级组件入口。

### 方案 B: 变体组件加兼容分发器

为每个形态建立独立组件文件, 抽取必要的共享基础实现, 旧的 `Button`、`Input`、`Modal`、`Tab` 保留为薄分发器。公共 API 向后兼容, 新 API 可以直接按文件级组件使用, 同时避免每个变体复制生命周期和校验逻辑。

### 方案 C: 只保留独立变体并删除 mode API

组件职责最清晰, 但会破坏当前调用方和现有测试, 需要一次破坏性迁移, 与本次仅整理文件级结构的目标不符。

采用方案 B。它满足文件排序和独立入口的需求, 也把行为风险限制在导入路径和组件组合层。

## 文件与接口设计

### Button

新增 `ButtonIcon`、`ButtonText`、`ButtonFilled`、`ButtonOutlined` 和共享 `ButtonBase`。`Button` 保留 `mode` 分发, 旧的 `ButtonProps` 继续有效; 新变体复用同一点击、Promise 忙碌态、焦点回收和可访问属性逻辑。

### Input

将现有 `src/input/*.svelte` 扁平化为 `InputTextField`、`InputNumberField`、`InputRangeField`、`InputCheckField`、`InputCaptchaField` 等内部实现, 并提供 `InputText`、`InputTextarea`、`InputPassword`、`InputEmail`、`InputTel`、`InputNumber`、`InputRange`、`InputCheckbox`、`InputRadio`、`InputCaptcha` 文件级入口。`Input` 保留 mode 分发和三类 bindable 值的收窄。

### Modal

抽取 `ModalBase`, 新增 `ModalBottom`、`ModalTop`、`ModalLeft`、`ModalRight`; `Modal` 继续按 mode 分发。动画、dialog 生命周期、Esc 和点击遮罩关闭逻辑只保留一份。

### Tab

将原 `Tab` 的五种渲染形态拆为 `TabBottom`、`TabTop`、`TabLeft`、`TabMenu`、`TabNav`, 公共面板和滚动记忆辅助文件扁平化为 `TabPanel` 等名称。`Tab` 保留旧 mode 分发, 每个变体拥有自己的布局模板和专属状态, 公共索引记忆、面板渲染和导航项语义复用共享模块。

### 其他组件

已有单一职责的组件保留原名, 例如 `Card.svelte`、`AvatarImage.svelte`、`Carousel.svelte`。`Box.svelte` 继续作为 `Block` 的实现文件, 避免无关的公共名称变化。纯逻辑目录 `hooks/`、`utils/` 保持目录结构。

## 验收

- `src/` 根目录不存在组件子目录中的 `.svelte` 文件; 变体文件按族名前缀排列。
- `src/index.ts` 同时导出旧入口和新增变体, 类型检查无路径错误。
- 原有测试全部通过, 并新增至少一组公共 API 测试验证变体导出和旧 mode 分发仍可用。
- `svelte-check`、测试、库打包和 `publint` 均通过。
