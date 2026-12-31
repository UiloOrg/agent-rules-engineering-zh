---
name: engineering-config-system
description: '在新增或修改工程配置 / docs 配置、配置复用与后处理（composeConfig/customize）、ESLint、Stylelint、Prettier、tsconfig、Vite、Vitest、lint-staged、规则配置，或调整配置包结构时使用。'
---

# 配置体系

## 关键结论

工程配置唯一入口是 `@scope/config`；所有配置按类型分目录、按域导出；用户定制统一走 `composeConfig`。CI 编排 CLI 与规则文档构建 CLI 属于独立 CLI 包，只读取使用侧配置，不承载配置正文；`@scope/config` 不提供这两个 CLI。不再存在独立的 lint、构建或规则配置包。

## 包边界

| 包                  | 定位                                                                                                                                                                              |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `@scope/config`     | 唯一工程配置包：构建/测试、lint、规则域（`always` / `outputs` / `sources`）、`composeConfig`；不含 CI 与 AGENTS.md Builder CLI                                                                  |
| `@scope/cli-ci`     | CI 编排 CLI：按顺序执行子仓已有检查脚本                                                                                                                                           |
| `@scope/cli-agents-md`  | AGENTS.md Builder CLI：默认 `build` 按配置的 `sources` 生成规则文档（inline 正文 + 分组按需索引 + 绝对基准目录），显式 `check` 校验；不复制配置正文                              |
| `@scope/ui-config`  | 运行时组件默认值，不是工程配置                                                                                                                                                    |

已删除的旧 lint 配置包、旧 CLI 配置包与 `@scope/cli-agents-md/config` 不得恢复或作为别名保留；规则构建 CLI 仅保留 CLI 实现。

## 目录

```text
<config-pkg>/
├── src/
│   ├── index.ts                 # 构建/测试配置入口
│   ├── compose/                 # composeConfig、指令、类型
│   ├── rules/                   # 规则域对象、类型（不含 CLI）
│   ├── lint/                    # ESLint / Stylelint / Prettier / tsconfig
│   ├── lint-staged/
│   ├── build/
│   ├── test/
│   └── domains/                 # 按域汇总各类型
└── tests/

<rules-cli>/
└── src/
    ├── cli.mjs                  # 规则文档构建命令入口（默认 build）
    ├── agents.mjs               # 规则文档构建与子库同步
    ├── index.mjs                # sources 扫描、分组绝对基准、inline 与多目标构建
    ├── rules-check.mjs          # 规则文件与 submodule 校验
    ├── i18n.mjs                 # 组件国际化校验
    └── sub-components.mjs       # 复合组件透传校验
```

## 类型与域

类型固定为：`rules`、`lint`（eslint/stylelint）、`lint-staged`、`prettier`、`tsconfig`、`build`、`test`。

域固定为：`root`、`component`、`functions`、`cli`、`server`、`shell`、`platform`、`aggregator`。

| 类型             | component          | functions      | cli        | server     | shell        | platform     | root     |
| ---------------- | ------------------ | -------------- | ---------- | ---------- | ------------ | ------------ | -------- |
| `rules`          | 组件规范、样式规范 | 函数拆分、版本 | 发布、必测 | 身份、安全 | 安全、桌面壳 | 版本、隐私   | 文档体系 |
| `lint.eslint`    | ui                 | base           | base       | base       | base         | base         | base     |
| `lint.stylelint` | component          | base           | -          | -          | -            | -            | -        |
| `lint-staged`    | component          | frontend       | base       | base       | base         | base         | base     |
| `tsconfig`       | component          | library        | node       | node       | node         | node         | base     |
| `build`          | vite component     | vite library   | node       | node       | electron     | vite library | -        |
| `test`           | vitest browser     | vitest browser | node       | node       | e2e          | node/browser | -        |

## 文档站配置

VitePress 站点统一用 `@scope/docs-theme/config` 的 `defineDocsSiteConfig`（内部委托 `@scope/config/docs-site`）：`base`、locales、站点切换器、`srcExclude`、默认 `themeConfig` 以及表格/链接 Markdown 插件由共享入口生成；站点只写 `siteId`、`title`、`description`、`nav`、`sidebar`、`themeConfig`，禁止逐站复制 `docsSites`、base、站点切换器或手写 Markdown 插件。

## 子仓使用

```js
// eslint.config.mjs
export { default } from '@scope/config/lint/eslint';
```

```js
// eslint.config.mjs（命令行 / Node 工具包）
export { default } from '@scope/config/lint/eslint/cli';
```

```js
// stylelint.config.mjs
export { default } from '@scope/config/lint/stylelint';
```

```js
// lint-staged.config.mjs
export { default } from '@scope/config/lint-staged';
```

```ts
// vite.config.ts
import { defineComponentConfig } from '@scope/config';
export default defineComponentConfig();
```

```ts
// project.config.ts
import { defineProjectConfig } from '@scope/config/docs';
import { component } from '@scope/config/rules';
export default defineProjectConfig({ rules: component });
```

自定义规则配置用 `defineRulesConfig({ always, outputs?, sources?, limit?, totalLimit?, indexLimit?, purity?, minimalBootstrap?, locale?, selectorAliases?, pathAliases? })`：`sources` 每项为 `{ name, desc?, glob, exclude?, inline?, custom?, optional?, index?, relatedRules? }`（`inline` 支持布尔或由 ID／路径／glob 组成的选择器数组；命中 inline/always 的规则自动从按需索引排除；`custom` 支持布尔值或 `{ target?: string }`，`true` 默认对应 `公共规则`，与 `inline` 互斥；target 可含 inline 选择器，同 ID 定制自动同步内联，整组 inline 源不作为 custom target；`glob` / `exclude` 支持仓库根相对或仓库内绝对模式，禁止 `..` 与越界；`inline !== true` 的源 glob 需含通配符且多个 glob 共享基准目录）。`kind` 已移除，由 source 是否配置 `index` 判定外置索引文档；外置索引源必须提供 `desc` 与仓库内 `.md` 相对路径 `index`，不支持 `inline` / `custom`，不进入规则索引、不参与 `always`、不能作为 `custom` target；其文档只使用 Agent Skills frontmatter 字段，通过 `metadata.relatedRules` 或 source 级 `relatedRules` 关联已存在规则 ID，可选 `metadata.updated` / `source` / `verify`；构建器在匹配规则索引条目下生成关联指针并写入独立按需索引；所有配置的 `index` 路径自动排除出扫描，生成索引不手写、不提交。省略 `sources` 使用内置默认源，仅按 `inline` 控制整组或部分内联、其余规则进入按需索引；`optional` 源内联选择器未命中跳过，非 `optional` 源未命中报错。默认源覆盖项目说明、公共规则（默认 `inline` 选择器包含 `core/task-execution`、`core/knowledge-capture`）、项目定制、私有规则、项目规则、项目规则定制、本地说明与本地规则，以及共享非规则源（项目参考 `docs/reference/**/*.md` → `docs/reference/index.md`、操作手册 `docs/runbooks/**/*.md` → `docs/runbooks/index.md`、项目记录 `docs/records/**/*.md` → `docs/records/index.md`、归档 `docs/archive/**/*.md` → `docs/archive/index.md`）与本机非规则源（本地参考、本地手册、本地记录，路径同名前缀加 `.local`，索引为对应目录下 `index.md`）；均可缺失，本机非规则源不提交。定制层文件与目标规则同 ID，`description` 为 `项目差异：` + 目标 `description`；目标规则被 inline 时同 ID 定制自动同步内联，非 inline 定制条目存在时在按需索引下生成「custom 源 ↔ target 源」强制绑定文本。`limit` / `totalLimit` / `indexLimit` 默认 `16384` / `32768` / `120` 字节/条，`purity` 默认为 `false`，`minimalBootstrap` 默认为 `true`（控制构建前最小引导 `skip-worktree` 自动设置与最小引导提交保护，关闭时清除已有标记）；内置 `defaultRules` 携带同一组默认源与默认值，`defaultRulesRepo` 仅为规则源仓库默认源。默认选择器使用英文规范 ID/path/glob；可选 `locale`、`selectorAliases`、`pathAliases` 用于跨语言适配：先匹配规范英文选择器，未命中再展开别名与内置旧中文 ID 兼容映射；`pathAliases` 同时作用于 source 的 `glob`/`exclude`/`index`、`always`/`inline` 与 `relatedRules`；`locale` 仅声明，不隐式扫描其他语言目录。

```json
// tsconfig.json
{ "extends": "@scope/config/tsconfig" }
```

`package.json` 的 Prettier 字段统一为 `"prettier": "@scope/config/prettier"`。

## 组合与定制

`defineConfig` 只做类型辅助并原样返回；`composeConfig` 负责合并与删改。

```ts
import { composeConfig, ops, append, remove, replace } from '@scope/config';

export default composeConfig(lintEsLintComponent, {
  ignores: ops(remove('coverage/**'), append('tests/artifacts/**')),
  rules: { 'no-console': 'off' },
});
```

语义：

- plain object 深合并；标量后者覆盖；`undefined` 跳过；`null` 覆盖为 `null`。
- 数组：普通数组默认追加；`ops(...)` 按顺序执行 `append` / `prepend` / `replace` / `remove` / `filter` / `map` / `unique`。
- 嵌套函数视为值替换；需要改写用 `customize(fn)`。
- 插件实例、类实例、RegExp、Date、Map、Set、循环引用一律原子替换，不深合并、不克隆。
- `remove(value)` 按引用删除；插件按字段删除用 `removeBy('name', ...)` 或 `filter`。

## 新增或修改配置

1. 先判断属于哪个类型、哪个域；只加在该类型与该域，不复制到其他域。
2. 在 `src/<type>/` 增加实现，在 `src/domains/<domain>.ts` 汇总。
3. 更新 `package.json` 的 `exports` 与 `files`，保持子路径稳定。
4. 增加测试：类型片段、域输出、合并行为、使用方加载。
5. 迁移使用方后删除旧入口；不保留兼容别名。
6. 运行配置包测试、AGENTS.md Builder CLI 测试与规则校验命令（`<command>`）。

## 禁止

- 在子仓直接依赖或导入已删除的旧 lint 配置包、旧 CLI 配置包。
- 把规则命令或规则文档构建 / 规则校验逻辑放回 `@scope/config`；CLI 与配置必须分包。
- 在域配置里复制其他域内容；域差异只通过本域配置表达。
- 用深合并处理插件实例、函数、RegExp、Map、Set。
- 新增配置类型却只加在某个子仓，不进入 `@scope/config`。
- 保留旧包名、旧子路径或双入口。
- 在 `@scope/config` 之外（包含文档引擎、站点配置与 CLI 包）另造配置合并器、`presets` 字段或 `modify` 钩子；配置复用与后处理只允许走 `composeConfig` / `customize`（含 `docs.site`、`docs.package` 配置）。
- 参考外部工具设计新配置前，不先核对 `@scope/config` 已有能力与 `composeConfig` 语义，就新增重复配置层。

## 校验

```bash
pnpm --filter <config-pkg> test
pnpm --filter <config-pkg> typecheck
pnpm --filter <rules-cli-pkg> test
<rules-test-command>
```
