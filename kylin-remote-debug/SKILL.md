---
name: kylin-remote-debug
description: 执行本项目 Windows 到麒麟的现场调试：同步当前改动、Linux Debug 编译、在 RustDesk 物理桌面启动/GDB 调试并跟踪日志。用于明确要求“调试”“同步麒麟并调试”且意图执行的请求；仅咨询或普通代码编辑不触发执行。
---

# 麒麟远程调试工作流

## 本机接手入口

调用本技能时，先读取项目相对路径 `.codex/field-handoff/PROJECT_CONTEXT.md` 和存在时的 `.codex/field-handoff/PROJECT_MAP.md`，再读取存在时的 `.codex/field-handoff/SETUP_REPORT.md` 和 `.codex/field-handoff/LOCAL_MACHINE.md`，了解业务约束、真实源码调用链、实际本机工具链、执行证据和最新授权。导航只是索引，以当前源码和已确认决策为准。本机用户尚未到现场：准备入口不授权现在连接、同步、启动或 attach。以用户后续明确指令为准；原电脑路径及历史 Linux 配置必须现场核实。下方保留原完整调试流程，不能将其视为本轮已执行或已获联机许可。

先读 `docs/architecture/kylin_remote_debug.md` 的当前操作入口。SSH、构建、GDB、桌面运行统一使用 `kylin`，源码目录为 `/home/kylin/hw-idbs`；`idbsdebug` 账户及家目录已删除，历史记录中的旧路径只用于追溯，不可作为操作入口。用户只问方法时不自动执行同步、构建或启动。

## 执行顺序

1. 明确要求执行调试即授权同步和 Debug 编译。启动可能连接设备并同步参数，用户已确认本轮允许联机时，同轮所需启动和重启不再重复询问；用户撤销授权或设备操作范围改变时再确认。未允许联机时先完成构建和静态检查，不启动程序，也不操作设备控制按钮。
2. 检查 `git status --short`，保留用户修改。用 `ssh -o BatchMode=yes idbs-kylin 'id -un'` 确认返回 `kylin`；核对远端目录和空闲空间。Windows SSH 别名应使用 `User kylin`。不要把密钥、密码、数据库和构建目录打进源码同步包。
3. 正常关闭已有程序。在 Windows Git Bash 中先运行 `bash scripts/sync_linux.sh --dry-run`，核对覆盖和删除范围，再运行 `bash scripts/sync_linux.sh`。脚本保护远端 `build/`、本地 AI/编辑器目录和根运行数据目录，旧源码备份在 `/home/kylin/hw-idbs-sync-backups/`。出现不属于源码镜像的文件时停止受影响的同步，先核实。
4. 在 `kylin` 的 `/home/kylin/hw-idbs` 下运行：
   ```bash
   CC=gcc-10 CXX=g++-10 IDBS_QT_ROOT=/opt/Qt/6.10.3 \
   IDBS_QT_ADDONS_ROOT=$HOME/tools/qt-addons-6.10.3 \
   IDBS_CMAKE=$HOME/tools/cmake-3.31.8/bin/cmake \
   bash scripts/build_linux.sh --configuration Debug --target App
   ```
   失败时检查环境和首个构建错误，不静默修改业务代码。验证新产物 `build/linux-debug/HW_IDBS` 的 `file`、动态库和调试符号。
5. 联机允许后，使用同账户物理桌面 `DISPLAY=:0 XAUTHORITY=$HOME/.Xauthority`，无需跨账户 `xhost` 授权。不要读取其他账户凭据或执行 `xhost +`。普通启动使用桌面“衡望动平衡系统”，调试使用 `bash scripts/debug_linux.sh --gdb --log-output`，同时设置上一步的 Qt 和补充模块环境变量。RustDesk（如现场继续使用）只负责观察程序，不显示 SSH/GDB 终端；编译、调试和日志操作本身统一在 `kylin` SSH 终端完成。
6. Agent 启动 GDB 时保留可交互 SSH 和终端记录：先 `cd ~/hw-idbs`，运行 `gdb_log=$(mktemp build/linux-debug/gdb-session.XXXXXX.log)`，告知用户完整路径，再在上述环境下用 `script -q -f -e -c 'bash scripts/debug_linux.sh --gdb --log-output' "$gdb_log"` 启动。在 Windows 优先由 Git Bash 调用 SSH，并让执行工具保持 stdin/TTY 可写；只读管道会导致无法发送 GDB 命令。用户可在 MobaXterm 用 `tail -n 80 -F <实际路径>` 看输出，但不能通过该观看终端给 Agent 的 GDB 输入命令。若用户要亲自控制 GDB，由用户启动该会话。
7. 另开 `kylin` SSH 会话，按启动输出 `Logging output file:` 找实际业务日志。默认在 `~/.local/state/hengwang/HW_IDBS/logs/Console_*.log`，用 `tail -n 80 -F <实际文件>` 跟踪。不要再默认查找旧的 `build/linux-debug/data/logs`。需要复制时使用桌面“HW_IDBS日志/运行日志”或程序“运行日志 → 导出运行日志”；导出仍受应用账号的 `log.export` 权限控制，不改权限绕过。
8. 汇报同步及备份位置、构建结果、PID、GUI、GDB 记录、实际日志和首个实质异常。进程退出时先区分正常退出与崩溃，崩溃取回溯后停止，不盲目重启。设备动作、数据迁移和业务缺陷按用户授权范围处理。日志、数据库、截图和会话记录只保留本地，不提交或公开。

## 当前约束

- 默认 GCC 9 缺少项目所需的 C++20 `<span>`，使用 GCC 10。
- CMake 为 `$HOME/tools/cmake-3.31.8/bin/cmake`；Qt 系统目录为 `/opt/Qt/6.10.3`，VirtualKeyboard 补充模块为 `$HOME/tools/qt-addons-6.10.3`。
- 迁移时只复用已验证的可执行文件和数据，不迁移旧 CMake 缓存。复用文件的调试符号仍含旧源码路径时，使用 `set substitute-path /home/idbsdebug/idbs-debug /home/kylin/hw-idbs`；新目录重建后按新符号路径调试。
- 源码由 Windows 镜像同步；`idbsdebug` 已删除，不能再作为第二账户或回退入口。不要在常规调试任务中删除系统账户或旧数据；若用户明确提出账户清理，必须另行完成目标校验、备份和删除后验证。
