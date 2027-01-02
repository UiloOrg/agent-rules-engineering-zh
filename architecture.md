---
name: engineering-architecture
description: '在改包结构、子仓边界、Launcher/子应用运行时边界、安装与更新链路、新增依赖/脚本/构建/发布/文档生成能力、调整规则挂载方式，或新增规则/修改功能后同步文档时使用。'
---

# 架构与仓库

## 适用

新增/移动包、调整仓库拓扑、修改宿主程序（Launcher）或子应用边界时先读。

## 关键结论

运行时只装一份；子应用 = 原生壳 + resources；一期只支持 isolated。

## 技术栈与基础约束

- 全仓 TypeScript 5.x，源码不写 JS；工具脚本可用 `.mjs`。
- HTTP、IPC、环境变量、manifest 边界统一用 Zod 显式校验。
- per-user 安装：Windows `%LOCALAPPDATA%\Programs`，macOS `~/Applications`。
- 根与全部子仓统一 Node LTS 版本：`engines.node`、`.nvmrc`、CI 与本地一致。

## 仓库拓扑

```text
<project>/
├── <runtime>/<host>/                # @scope/host         宿主运行时（private）
├── <runtime>/<shell>/               # @scope/shell        子应用原生壳
├── <platform>/<i18n>/               # @scope/i18n         语言包与 CLI
├── <platform>/<sdk>/                # @scope/sdk          子应用统一入口（publish）
├── <platform>/<bridge>/             # @scope/bridge       跨进程 RPC 客户端与协议类型（publish）
├── <platform>/<tracker>/            # @scope/tracker      上报队列（publish）
├── <platform>/<shared>/             # @scope/shared       跨端共享类型/常量/错误码（publish）
├── <server>/<api>/                  # @scope/server       服务端（private）
├── <server>/<admin>/                # @scope/admin        管理后台（private）
├── <frontend>/                      # @scope/ui           聚合导出 + 组件文档站
├── <frontend>/<category>/<name>/    # @scope/ui-<name>    按分类的独立子库（submodule）
├── <tooling>/                       # @scope/cli          工具链聚合
├── <tooling>/<pkg>/                 # @scope/<tool>       独立工具子仓（submodule）
└── <rules>/                         # 规则父仓
```

- 目录名不带 npm scope；包名写在各自 `package.json`。
- 叶子二级仓内部不再嵌套；聚合二级仓内部的三级子仓全部独立 Git 仓，各自挂载规则、提供规则校验与独立锁文件。
- 子仓独立 Git，默认分支 `main`；子模块数量以各仓 `.gitmodules` 为准，新增/移除后同步更新架构文档。
- 测试工具、共享配置与 AGENTS.md Builder CLI 属工具链，挂载在工具链子仓下，不得回流到平台层。

## 包职责（按角色）

| 角色             | 职责                                                                                     |
| ---------------- | ---------------------------------------------------------------------------------------- |
| 宿主运行时       | 市场、安装/卸载/更新、注册表、isolated 调度、登录会话、socket 服务端、遥测转发            |
| 服务端 API       | 应用/版本/国家/多语言元数据、resources 与宿主分发、账号、遥测、发布任务                   |
| 管理后台         | 应用与版本管理、发布审核、多语言与国家配置、报错大盘                                      |
| SDK              | 子应用统一入口：上下文、登录、更新、订阅、遥测                                            |
| Bridge           | socket JSON-RPC 客户端与协议类型                                                          |
| Tracker          | 错误/事件队列与上报（依赖 Node 落盘）                                                     |
| Shared           | 元数据类型、路径推导、locale/region 常量、错误码                                          |
| 语言包           | 服务端语言包、错误文案与 CLI；前端运行时在组件库侧                                        |
| 测试工具         | 共享测试工具：隔离目录、等待/重试、脱敏、截图高亮、HTML 报告                              |
| 前端聚合         | 前端库聚合导出与组件文档站；不承载组件实现                                                |
| 前端子库         | 按分类组织的前端组件/功能子仓                                                             |
| design tokens    | design tokens 与主题变量                                                                  |
| 样式基础         | 初始化样式：tokens、全局 reset 与基础排版                                                 |
| 组件运行时配置   | 全局配置、locale、size 与组件尺寸                                                         |
| 浮层核心         | 通用命令式挂载、浮层容器、锚点与关闭行为                                                  |
| 导航核心         | 导航核心：push/replace、插件管道、跳转策略与透传参数                                      |
| 前端 i18n        | 前端运行时多语言：对象访问、ICU 格式化、框架集成                                          |
| CLI 聚合         | create / dev / build / validate / publish 编排                                            |
| 文档引擎         | 通用文档引擎：组件 / 库 / CLI / 指南四类文档、README、站点与 manifest、增量翻译           |
| 文档插件         | 官方文档插件：changelog、reports、playground                                              |
| 文档主题         | 共享站点主题与通用文档组件                                                                |
| 配置包           | 工程配置唯一入口：构建/测试、lint、规则与文档配置、`composeConfig`；不含 CI 与 AGENTS.md Builder CLI    |
| CI CLI           | CI 编排：按顺序执行子仓已有检查脚本                                                       |
| AGENTS.md Builder CLI         | AGENTS.md Builder：默认生成规则文档，显式校验；不复制配置正文                                |

- 命令式挂载是通用能力，统一命名 `createImperative` / `openImperative`；浮层核心只用于浮层容器与遮罩，不再承载命令式入口。

每个子仓都必须保持可完整运行并通过对应层级的规范测试，完整要求与类型矩阵见测试框架专题的“子仓完整运行与测试要求”。

## 前端子库形态（强制）

- 分类固定：组件七类（`basic` / `form` / `feedback` / `layout` / `navigation` / `overlay` / `data`）+ `commons` / `hooks` / `functions`；不得新增其他顶层分类。
- 分类定义：**前端库** = 可在浏览器/渲染端独立安装，不依赖 Node/宿主特权 API；含 UI 组件、hooks、浏览器函数与前端类库；**平台层** = 宿主与跨端（Node/Electron/服务端能力或跨端协议）；**工具链** = 构建/发布/文档/规则/共享配置。
- 前端库一律进前端子库：`location`、`i18n`（core/vue）与 clipboard/canvas/script/env 同列 `functions`；不得因基础框架归类把它们放进宿主 SDK。
- 一库一仓一包：每个子库 = 独立 Git 仓 + 独立 npm 包 + submodule + lockfile + 独立 CI；禁止把多个子库合并为一个包或单包多子路径，禁止把 commons / hooks / functions 放回聚合包。
- 聚合包只做聚合导出与组件文档站；包名 `@scope/ui-<name>`，仓库 `<org>/ui-<name>`。
- 归属边界：前端子库 = 前端能力；SDK = 子应用宿主能力（登录 / 更新 / 遥测 / context / API）；shared = 跨端无 DOM 类型 / 常量 / 协议；tracker = 依赖 Node 的上报队列；业务数据 / 平台渠道归业务。
- 变更流程：新增 / 移动 / 合并子库前先读架构文档与迁移文档；先更新文档再改代码；完成后跑规则校验与仓库检查。
- 校验：规则检查校验 `.gitmodules` 白名单与子库形态；未通过视为未完成。

## 子仓独立开发与内部包

目标：只 clone 一个子仓也能安装、构建、测试、生成产物并读取规则。

**新增能力必须下沉（强制）**：新增依赖、脚本、构建、发布、文档生成或其它可复用能力时，必须落到每个受影响的叶子子仓（`package.json` 的 `devDependencies` + `scripts`）；禁止只装在父仓（聚合根 / 根仓）、禁止依赖父仓 git 历史或私有路径。

- 反例：changelog 工具只装到聚合根、由父仓脚本读各子仓 git 历史生成——子仓独立 clone 后无法产出，违规。
- 反例：只给父仓加构建/发布脚本，子仓 `package.json` 无对应命令，或命令依赖父仓目录。
- 内部包（shared/bridge/tracker/sdk/前端子库/config/test-utils）发布到私有 registry（可先本地私有源，后续迁其它私有 registry），包名保持 `@scope/*`。
- 子仓依赖用 semver 范围（如 `^0.1.0`），禁止把 `workspace:*` 作为唯一解析方式；根 workspace 在版本匹配时自动链接本地包。
- 每个子仓在**发布前**必须提交自己的 `pnpm-lock.yaml`；拆仓验证期可暂缺，发布门禁负责检查。根仓锁文件不覆盖子仓。
- **锁文件只由真实安装生成**：`pnpm-lock.yaml` 只能由真实包管理器的 `pnpm install` 生成，禁止手改或用脚本篡改；安装与发布必须使用真实包管理器与真实源（本地私有源或远程 registry），本地源未就绪先启动（见本机规则），不得跳过源或用伪造锁文件绕过。验收：子仓临时 clone 后 `pnpm install --frozen-lockfile` 通过。
- 子仓 CI：`install --frozen-lockfile` → `build` → `test` → `typecheck` → `lint`；registry token 走 secret。
- 子仓规则按「规则挂载（submodule 注册 + 父仓软链优化）」一节挂载，规则文档保留 L0 规则索引与入口指路。
- 子仓必须能独立运行规则校验（CI 只读，不写入；规则测试直接执行；可组合规则/文档检查与默认构建）；AGENTS.md Builder CLI 为 devDependency 提供命令，配置包提供规则域配置；无 Node 的仓只保留规则索引与规则 submodule。

### 改动面与验证

| 改动                                             | 先读 | 必须跑                                                                 |
| ------------------------------------------------ | ---- | ---------------------------------------------------------------------- |
| 给子仓加依赖 / 脚本 / 构建 / 发布 / 文档生成能力 | 本节 | 临时目录独立 clone 后 `pnpm install --frozen-lockfile && pnpm <cmd>` 连续两次成功 |

- 独立 clone 冒烟：`git clone --recurse-submodules <repo> <tmp-dir> && cd <tmp-dir> && pnpm install --frozen-lockfile && pnpm <cmd>`；验收后删除临时目录。
- 验收：空目录只 clone 子仓（递归）后按 README 执行，连续两次通过；规则读取、索引校验、产物生成均不引用父仓路径（生成物仅写本仓的本地绝对基准目录，源与配置保持相对）。

## 安装初始化（postinstall）

- 子仓 `postinstall` 运行规则文档构建，按默认与配置生成自身规则文档（含 inline 正文、规则按需索引与非规则生成索引，非规则区分共享与本机），独立安装即可读取完整规则。
- 根仓/父仓通过保留的初始化脚本显式执行子仓库/submodule 初始化与规则构建；`postinstall` 不再自动链接规则或执行重初始化副作用。
- 规则入口 `AGENTS.md` 由最小受跟踪引导指向 `BOOTSTRAP.md`；构建后覆盖为完整规则但不提交生成版，`pre-commit` 校验最小模板。

## 规则挂载（原生 submodule + 权限控制）

公开规则在 `.gitmodules` 以 HTTPS 注册为正常 checkout；私有/定制规则允许在 `.gitmodules` 登记 URL/gitlink，但必须设置 `update = none`，由通用 `uilo-subrepo` 按当前 Git 用户权限同步；禁止规则软链与 `.rulesmodules`。

- **根仓/父仓开发**：根仓是完整 workspace 唯一规则源；使用 `uilo-subrepo sync --recursive` 同步规则与代码子仓，并排除代码子仓内规则路径；子仓在母仓内不初始化规则工作树。
- **独立 clone 子仓**：按仓库 `BOOTSTRAP.md` 执行安装与 `pnpm subrepo:sync`，`uilo-subrepo` 按权限逐项初始化公开/私有规则子仓。
- **子仓提交**：只提交 `.gitmodules`/gitlink 真实指针变更；所有 gitlink 指针更新统一走 PR（PR 仅含 `160000` 变更），不直接推送 `main`；仅 `OrganizationAdmin` 紧急绕过且必须留痕审计，自动化不得使用 admin 绕过；禁止提交软链。
- **权限与告警**：未设置 `update = none` 的非公开子仓库由 `uilo-subrepo` 检测并告警；无权限私有/定制条目跳过，网络异常不缓存为无权限。
- **父仓专属主题**：仅按权限挂载到根仓、聚合子仓等使用方，叶子子仓不默认挂载；新增规则仓先登记 `.gitmodules` 与 gitlink，再同步使用方。
- **注册完整性**：每个公开规则主题 submodule 必须对应注册 `docs/agents.custom/<theme>` 与 `docs/agents.custom/private`（`update = none`）；workspace 母仓必须包含所有子仓依赖的公共与定制规则主题，由规则校验阻断缺失。

## 父仓统合与去重

父仓是聚合管理层，不是实现层。

- 父仓只做：聚合导出、聚合文档站、聚合命令（build/test/docs/e2e 的调用编排）、基础包；不承载子仓的测试、文档源、CI 实现与配置副本。
- 子仓自治：源码、示例、单测、组件级 E2E、README 生成、CI、规则 submodule 全部在子仓内。
- 同一内容禁止跨仓复制；通用能力抽到共享配置、工具 CLI、测试工具等共享包。
- 独立仓必要的入口文件（`eslint.config.mjs`、`tsconfig.json`、`vite.config.ts` 等）只保留一行 re-export 或最小声明；生成物中站点页面、sidebar、报告不入库，`README.md`（英文）/ `README.zh-CN.md`（中文）例外：必须由 Uilo Press 的 readme 命令生成后提交入库，供仓库首页与 npm 页面展示。
- **所有 README 必须由 Uilo Press 生成，禁止手写**：仓库根与每个包（组件、函数库、CLI、宿主/平台层、工具包）都一样；没有文档源时先补 `project.config.ts` 与 `content/zh-CN.md`（及英文产物），再生成并提交，生成物禁止手改。
- **功能与规则变更同步文档源**：新增规则或修改功能/配置后同步更新对应文档与示例；由 Uilo Press 产出的项目只改内容源/元数据，再运行生成命令并提交生成物；不手改生成后的 README/站点产物，重复执行生成命令应无新增差异。
- 验证：`grep` 检查重复脚本/配置；父仓 `scripts` 只允许聚合调用；子仓 `ci` 统一为 CI 编排 CLI；`git status` 不出现生成物。

## 路径规则

- `resourcesPath`：macOS 为 `appPath/Contents/Resources`，其余为 `appPath/resources`。
- `asarPath`、`asarUnpackedPath` 由 resources 派生。
- `userData`、`cache` 放宿主全局目录，与安装目录解耦。
- `registry.json` 只存 `appPath` 与运行管控字段。

## submodule 初始化与更新

```bash
pnpm install
pnpm subrepo:sync
pnpm exec uilo-agents-md build
```

- 根仓记录二级子模块；聚合子仓记录三级子模块；规则初始化通过父仓保留初始化脚本或 `uilo-subrepo sync --recursive`，公开规则正常 checkout，私有/定制 `update = none` 按权限逐项初始化。
- 子模块初始化后 HEAD 为 detached：进入子仓修改前先 `git checkout main`；`.gitmodules` 已为每个子模块配置 `branch = main`。
- 新增或更新子仓后，先提交并推送子仓，再在父仓通过 PR 更新指针（PR 仅含 `160000` gitlink 变更）；不直接推送 `main`。
- 禁止规则软链；母仓内子仓不初始化规则工作树，独立 clone 才按权限同步自身规则子仓。
- 仓库内文件软链（非规则挂载）必须使用相对路径并指向仓库内目标，禁止绝对路径与指向仓库外；软链目标必须存在、跨平台可解析且在打包/发布产物中保持正确，不能依赖本机临时目录。
- 默认不执行 `git submodule update --remote`，避免无意升级子仓；需要跟随时单独确认。

## 进程边界

- 一期只实现 isolated：宿主 spawn 自带 Electron 二进制，子应用独立主进程与渲染进程。
- shared 字段保留，但宿主运行时与 CLI 校验都必须拒绝。
- 子应用渲染进程不直连宿主，只能经主进程 → socket。
