---
name: engineering-cli-script-execution
description: '执行命令与脚本、管理后台服务、清理进程或编写 Windows 脚本时使用。'
---

# 命令行与脚本执行

- 非交互执行：预判安装、分页、编辑器、密码、覆盖、提交等交互，使用 `-y` / `--yes` / `--non-interactive` / `--no-pager` / `--force`、`CI=1`、`PAGER=cat`、`GIT_EDITOR=true` 等；无法非交互时使用 `yes | cmd`、`printf 'y\n' | cmd` 或 `</dev/null`，不把交互式前台命令留给用户。
- 所有命令设超时：使用工具超时、`timeout` / `gtimeout` 或后台进程监控；禁止无限等待的命令。
- 常驻服务脱离调用方进程组：使用 `setsid` 或等价方式启动，启动后通过端口/健康检查确认脚本退出后仍存活，不能只看就绪日志。
- 精确清理自己启动的进程：优先向 `spawn(detached)` 的子进程组发信号，必要时再强杀；按名字查找必须叠加项目路径或自身 PID 校验；禁止用通用进程名（`node`、`electron`、`vite` 等）执行 `pkill -f`，禁止无条件按端口 kill。
- 仅清理命令/脚本产生的自有临时文件；清理用户文件/磁盘前先给建议并征得确认。
- Windows 下脚本一律使用 PowerShell，禁止 `.cmd`；使用 `powershell -NoProfile -ExecutionPolicy Bypass -Command` 传参，启动前校验目标可执行文件存在，不盲启动。
