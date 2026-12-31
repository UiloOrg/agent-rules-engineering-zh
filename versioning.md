---
name: engineering-versioning
description: "在改 API 版本、弃用或兼容策略时使用。"
---

# 版本与兼容

## 适用

改服务端 API、宿主程序/子应用版本协商、弃用接口时先读。

## 关键结论

服务端 API 用 `/v1` 且只增不改；弃用至少 6 个月；三方版本偏斜以兼容矩阵判定；渠道/灰度与版本解耦。

## 版本语义

- 服务端 API：`/v1`；破坏性变更升 `/v2`，v1 保留弃用窗口。
- 宿主程序（launcher）、子应用、服务端各自独立 semver（MAJOR.MINOR.PATCH）。
- 构建号/渠道不是 semver 的一部分；渠道用 `stable | beta | internal`。

## 兼容矩阵

- 版本发布记录声明最低宿主版本：低于该版本的宿主不下发。
- 版本发布记录声明最低服务端版本：客户端调用时由服务端校验。
- 服务端返回兼容信息对象，包含最低宿主版本、最低服务端版本与弃用标记。
- 子应用只保证在其声明的宿主 major 上运行；跨 major 需回归。
- 服务端支持 N/N-1 两个宿主 major 的 API 调用。

## 客户端标识与版本判定

- 所有请求带客户端类型头 `<Client-Type-Header>: launcher | app | web | cli | server`，详见 API 文档（`<path>`）。
- 宿主 UA：`<LauncherName>/<version>`；子应用 UA：`<AppName>/<appId>/<appVersion> <LauncherName>/<hostVersion>`。
- 版本偏斜只对 launcher/app 判定：低于最低宿主版本拒绝并提示升级；浏览器不做 app 版本约束。
- UA 与类型头可伪造，只用于兼容与统计，不作为鉴权依据。
- 新增客户端类型时同步扩展枚举、服务端解析与测试。

## 弃用

- 响应头：`Deprecation`、`Sunset`；文档标注替代接口。
- 弃用窗口 ≥ 6 个月；窗口内继续工作并记录调用量。
- 移除前必须确认活跃客户端占比低于阈值并通知开发者。

## 内部包版本与发布顺序

- 内部包独立 semver；应用依赖用 `^`；破坏性变更升 major，并至少保留一个旧 major 供旧子仓安装。
- 发布顺序：共享包 → 配置/bridge/tracker → sdk/前端子库 → 宿主/服务端管理/cli。
- 子仓独立安装与根 workspace 允许版本偏斜；发布前跑兼容矩阵与子仓安装冒烟。
- 测试工具包若公开，走公共 registry，不依赖私有 registry。

## 渠道与灰度

- 渠道：`stable` / `beta` / `internal`；国家/地区控制版本级可下载范围。
- 灰度：allowlist 或百分比；灰度不改变 semver。
- 回滚：重新指向旧版本清单即可；客户端本地保留上一版本 resources 作为第二层。

## 验收

- OpenAPI 契约测试；旧版本客户端调用新 API 的回归用例。
- 弃用接口有告警与调用统计。
- 低于最低版本的客户端被明确拒绝并提示升级。
