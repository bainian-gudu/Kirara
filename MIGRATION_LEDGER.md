# 迁移台账：refactor/v0.5.2 → upstream/main@05a1410

记录把本仓库旧分支 `refactor/v0.5.2`（上游 `0.5.1` 快照 + 1–18 项本地改动）迁移到
上游最新架构（`upstream/main@05a1410`）的进度与证据。编号沿用旧分支的
`LOCAL_PATCHES.md`。

| 项目 | 值 |
| --- | --- |
| 迁移基线 | `upstream/main` `05a14107fc024645e1ad350fd3b4dffa62ae1368`（2026-09-25） |
| 旧分支 | `refactor/v0.5.2` `18f95534fba82c1d0d3a41c028af9c23b1a25d1c`（远端分支与 tag 均已清理） |
| 迁移分支 | `main`（迁移期间名 `codex/migrate-upstream-main`，完成后改名并设为默认分支） |
| 共同祖先 | 无（按行为逐项移植，不做 merge / cherry-pick） |

## 2026-11-22 同步 upstream/main `f2a5184`

迁移完成后 `main` 与上游已有共同祖先，后续同步改为**普通合并**。本次把上游
`05a1410` → `f2a5184`（51 个提交）合并进来；逐文件处置与决策依据见
[`docs/upstream-sync-plan-2026-11-22.md`](docs/upstream-sync-plan-2026-11-22.md)。

| 项目 | 值 |
| --- | --- |
| 上游增量 | 51 个提交、132 文件：新增 `kachina-sfx` 便携运行器、写后回读与共享写管线、8.3 短名归一、H3/msquic 稳定性修复、遥测管道死代码清理、笔记与测试矩阵重组 |
| 冲突 | 40 处（34 内容 + 6 改删），约 85 个冲突块；集中在锁文件、`native/session/{run,state}.rs`、`native/ipc/mod.rs` |
| 决策 D1 | H3 保留本地 quinn + rustls（上游是 msquic）：`native/capabilities/h3.rs` 取本地，`native/utils/net_failure.rs` 按 quinn 错误类型重写 QUIC 分类，上游 3 个 msquic 专属修复按 quinn 语义核对 |
| 决策 D2 | 前端单测跟随上游删除：删 `web/__tests__`、`vitest`/`jsdom`/`@testing-library` 依赖与 `"test": "vitest run"`；`tools/devcheck` 的 `front` 层与自检用例同步去掉 vitest |
| 上游吸收 | 第 16 项 `mslnk` → Shell Link API（上游 `6c866bc` 用 `IShellLinkW` 实现；本地 `installer/lnk.rs` 取上游 + `utils/shell_link.rs`）；第 7 项的 envelope 管道、GitHub JS 插件、图片 base64 往返（上游 `c4aff58`/`fec120b` 已删） |
| 本地保留 | 遥测移除（上游仍有 Sentry 与 `Breadcrumb`）、改名兼容、标准构建目标、zip 去 fork、H3 quinn、左栏图与图标配置化、界面复刻、交付形态、devcheck、P6 重演 |
| 台账 | 现行本地补丁清单改由 [`LOCAL_PATCHES.md`](LOCAL_PATCHES.md) 维护，本文件只留迁移期证据与退役记录 |


## 状态说明

- **完成**：改动已落地并有证据。
- **部分**：只完成了一部分，剩余点已列出。
- **待办**：尚未开始。
- **不适用**：新架构已有等价实现，或该改动在新架构下无意义（需写明依据）。

## 阶段状态

| 阶段 | 状态 | 说明 |
| --- | --- | --- |
| P0 冻结基线与建立隔离分支 | 完成 | 分支起自 `05a1410`，完成后改名 `main` 并设为默认分支 |
| P1 标准目标 + 构建入口 + 产物接口 | 完成 | 目标、构建入口与产物接口已改；CI `Build` 在迁移后的 `main` 上真编并跑 13 组行为测试与单测（run `37923294286`，15 个 job 全绿），本机 WSL 只到类型检查 |
| P2 配置、打包与升级兼容 | 完成 | 协议内联（第 2 项）、改名兼容（第 12 项）、打包器修复（第 17 项，上游等价）、未识别字段检测均已落地 |
| P3 卸载、提权与事务性安全 | 完成 | 卸载侧安全阀与扩展清理（第 1/1b/1c/8 项）、提权管道 ACL、重解析点拦截、下载后执行验签（第 3/9 项）均已落地 |
| P4 前端体验与隐私 | 完成 | 遥测移除（第 7 项）、协议内联 / 安全渲染 / 接受门槛（第 2 项）、弹窗 footer 布局（第 5 项）均已落地；左栏默认图与图片 / 图标自定义见下「界面资源：默认左栏图与图片 / 图标自定义」，进度页在固定窗口内收敛见下「界面回归：进度页不再撑高窗口」 |
| P5 依赖、文档与 CI 门禁 | 完成 | 依赖替换与许可证（第 4/14/15/16 项）、CI 关闭 release PDB、README / 来源说明 / 台账均已收尾；快速检查门禁已按新根 Cargo 与 Preact 路径重做（`tools/devcheck` + `.github/workflows/devcheck.yml`，含 17 个注入用例的自检） |
| P6 端到端兼容、发布与回退 | 完成 | 隔离打包与旧包新装 / 升级 / 卸载重演已跑通（run `37920859476`，26 项断言全绿）；`v1.0.0` 与 `v1.0.1` 的 tag 与 Release 均已发布（run `38031416210` / `38034979390`，各 16 个 job 全绿，见下「发布 v1.0.0」「发布 v1.0.1」）；**桌面交互路径（WebView2 界面、UAC 弹窗、OneDrive 重定向目录、真实游戏进程占用）仍需在目标机器手跑** |

## 逐项处置

| 旧补丁 | 状态 | 落点 / 证据 |
| --- | --- | --- |
| 1 / 1b / 1c 卸载注册表、快捷方式、计划任务扩展 | 完成 | 见下「P3 已落地改动与证据」 |
| 2 协议文件、格式、标题、弹窗 | 完成 | 见下「P2 / P4 已落地改动与证据」 |
| 3 删除范围与提权面安全阀 | 完成 | 卸载侧四类判定、清单路径越界拦截、下载后执行验签均已落地；提权管道 ACL 在 2026-11-22 同步时改用上游更严格的形式（仅 `SY` + `BA`，f2a5184 `e29a11a`）；宿主侧 `UninstallLauncher` / `ResolveDotNetCli` 不在本仓库（见下） |
| 4 vendored rcedit 兼容 | 完成 | `vendor/rcedit-rs/` 副本 + `rescle.cc` 的 `std::locale::classic()`；根 `Cargo.toml` 改 path 依赖（见下） |
| 5 弹窗 footer | 完成 | `.dialog` 改纵向 flex、footer 回文档流；见下 |
| 6 多用户与临时残留清理 | 完成 | `%VAR%` 展开、跨用户重放、`%TEMP%` 白名单、卸载前结束进程，见下 |
| 7 物理移除遥测 | 完成 | 见下「P4 已落地改动与证据」 |
| 8 卸载收尾、路径比较、提权状态、ARP 静默入口 | 完成 | ARP 加引号 + 静默入口 + 卸载时清 Mirror酱 CDK 凭据已落地；收尾顺序与路径比较由上游 `normalize_full` / 错误收集覆盖；提权状态由上游等价实现覆盖 |
| 9 安全临时文件、下载验签、提权管道 | 完成 | 清单越界、提权管道 ACL、日志/暂存重解析点、下载后执行验签与 `get_userprofile` 修复均已落地（见下） |
| 10 DFS 拆分/注释 | 不适用 | 旧 `src/dfs/session.ts` 的 DFS2 会话创建、挑战重试与会话清理在新架构里是 `native/session/source.rs` + `native/dfs.rs` 的 Rust 实现，行为逐条对上（见下） |
| 11 编译告警治理 | 完成 | 上游 `05a1410` 已吸收：`libs/*/src/lib.rs` 有 `#![allow(suspicious_runtime_symbol_definitions)]`，`native/cli/arg.rs` 的 builder 侧类型有 `#[allow(dead_code)]`；本机 `cargo check --all-targets` 0 warning |
| 12 改名后的升级兼容 | 完成 | `legacyExeNames` / `legacyProgramFilesPaths` / `legacyUninstallNames`，见下 |
| 13 Windows 10/11 标准目标 | 完成 | 目标、`-Z build-std`、`rust-src`、`ctor` patch、`STATIC_VCRUNTIME` 已处理（见下）；CI 的 `CARGO_PROFILE_RELEASE_DEBUG: "false"` 已落地（`bb7510b`），Build 工作流全绿 |
| 14 zip 去 fork 与中文名解码 | 完成 | 改用 crates.io `zip 8.6`；`native/thirdparty/mirrorc.rs` 按 `name_raw()` 自己解条目名（见下） |
| 15 H3 改 `quinn`/`rustls` | 完成 | `native/capabilities/h3.rs` 整份换成 quinn + rustls + h3-quinn；`[patch.crates-io]` 的 msquic fork 删除（见下） |
| 16 旧依赖替换与许可证 | 完成（已上游化） | `nt_version` → ntdll、`libs/` 许可证补齐仍在本地；`mslnk` → Shell Link API 已由上游 `6c866bc`（`IShellLinkW`）等价实现，2026-11-22 起不再算本地补丁 |
| 17 打包器修复 | 完成 | 上游 `05a1410` 已含等价实现，逐条核对见下；额外去掉 `chksum-md5` 的 `async-runtime-tokio` feature |
| 18 安装行为测试与单测 | 完成 | 上游行为矩阵保留且 `userdata-ignore` / `builder-extract-replace` 场景断言在位；`dump-offline-install` 由 `unit-test` job 用 debug 产物执行（见下） |

## P1 已落地改动与证据

| 改动 | 文件 | 证据 |
| --- | --- | --- |
| 目标改为 `x86_64-pc-windows-msvc`，去掉 `-Z build-std` | `package.json`、`scripts/merge-release-bundle.mjs`、`tests/prepare.mjs`、`tests/builder-extract-replace.mjs` | `node --check` 通过；`rg x86_64-win7-windows-msvc` 在代码/CI 中无残留 |
| 去掉 `rust-src` 组件 | `rust-toolchain.toml`、`.github/workflows/build.yml` | — |
| 移除 win7 专用 `ctor` git patch | `Cargo.toml`、`Cargo.lock` | `cargo metadata` 成功；lock 中 `ctor` 回到 crates.io 0.6.3 |
| 去掉 `STATIC_VCRUNTIME` 兜底 | `.cargo/config.toml` | 标准目标自带 crt-static 特性 |
| 新增构建入口 | `build.ps1` | `pwsh` 解析通过；取拼接体并校验体积大于 cargo builder |
| 产物/发布资产改名 `kirara-builder.exe` | `.github/workflows/build.yml` | YAML 解析通过 |

## P4 已落地改动与证据（第 7 项：物理移除遥测）

两条外发通道（Sentry 错误上报、`77.cocogoat.cn` 使用统计）连依赖一起删除，
不是运行时关开关。

| 改动 | 落点 |
| --- | --- |
| 删除手写 Sentry 客户端 | `native/utils/sentry.rs`（整份删除），`native/utils/mod.rs` 去掉 `pub mod sentry;` 与 `get_device_id()` |
| 时间格式化独立 | 新增 `native/utils/time.rs`（`rfc3339`），`log.rs` / `taskdialog.rs` 改用它 |
| 崩溃收尾去遥测 | 新增 `native/utils/crash.rs`（panic hook 写 stderr + 日志 + 拉起 `crash-dialog`，不再上报、不再带事件号） |
| 错误对话框去掉事件号 | `native/utils/taskdialog.rs` 的 `ErrorDialog.event_id` 字段、footer 行与复制内容里的 `event:` 行 |
| 码表去掉上报判定 | `native/utils/code.rs` 删除 `Coded.event_id`、`should_report` / `should_report_error` |
| 错误类型去掉上报入口 | `native/utils/error.rs` 删除 `report_if_needed()` |
| IPC 去掉遥测通道 | `native/ipc/mod.rs` 删除 `PipeMsg::Envelope` / `PipeMsg::Breadcrumb`；`native/ipc/manager.rs` 删除 envelope/breadcrumb 分支与 outbox |
| 会话不再发事务与计数 | `native/session/run.rs` 删除 `Transaction`（含 5 处 `timed` / 4 处 `set_measurement`）、`emit_insight` / `insight_base` / `prepare_event` / `source_id` / `txn_status`；失败分类改为本地 `tracing::warn!` |
| 使用统计函数删除 | `native/session/ui.rs` 删除 `send_ev_insight` 与 `encode_uri` |
| 安装配置不再上报 | `native/installer/config.rs` 的 `set_context` 换成一条本地 `tracing::info!` |
| CLI 去掉事件号参数 | `native/cli/arg.rs`、`native/cli/mod.rs`：`Command::CrashDialog` 变单元变体 |
| 前端契约去掉事件号 | `web/state.ts`、`web/__tests__/fixtures.ts` |
| 文案去掉事件号 | `locales/{en-US,zh-CN}.tsv`：`dialog.crash` 去掉 `{event_id}`，删除 `dialog.event_id` / `dialog.unknown_event` |
| 构建期依赖删除 | `package.json` 去掉 `@sentry/cli`；`pnpm-workspace.yaml` 去掉白名单项；`pnpm-lock.yaml` 用 `pnpm install --lockfile-only` 重新生成（净减 165 行，无版本顺带升级） |
| CI 去掉上传步骤 | `.github/workflows/build.yml` 删除 Release job 的 "Sentry upload" |
| `whoami` 降为 dev-dependency | `Cargo.toml`（`get_device_id()` 删除后只剩 `session::state` 测试用） |

验证证据（本机 WSL，非 Windows 运行验证）：

- `cargo check --target x86_64-pc-windows-msvc --all-targets` 通过，**0 warning / 0 error**
  （含 `--force-warn=unused_crate_dependencies` 与全部单测目标）。
  本机没有 MSVC/CMake，native 依赖的 build script 用一次性假工具链（`cl.exe` / `lib.exe` / `cmake`，
  仅存在于 `/tmp`）绕过；不产生可链接产物，也不写入仓库。
- `pnpm exec tsc --noEmit` 通过；`pnpm test`（vitest）3 个文件 30 个用例全绿。
- `rg -n "sentry|77\.cocogoat|capture_anyhow|report_if_needed|event_id"` 在源码、配置、
  工作流与两个锁文件中均无残留（`docs/notes/` 里的历史设计文档除外）。

## P2 / P3 已落地改动与证据（第 1 / 1b / 1c / 8 / 12 项）

上游新架构把「卸载要删什么」集中在 `native/installer/uninstall.rs`，调用点在
`native/session/run.rs`（不再是 Vue 前端拼 IPC 参数），所以旧分支改前端的部分
在新架构里对应到 Rust 侧。

| 改动 | 落点 | 说明 |
| --- | --- | --- |
| 配置字段 | `native/session/types.rs` 的 `ProjectConfig` | 新增 `legacyExeNames` / `legacyUninstallNames` / `legacyProgramFilesPaths` / `extraUninstallLnkNames` / `extraUninstallRegistry` / `extraUninstallScheduledTasks`，全部 `#[serde(default)]`；配置 JSON 原样内嵌，键名与旧分支一致 |
| 旧主程序名识别 | `native/installer/config.rs`、`native/installer/mod.rs` | `CURRENT_DIR` / `PARENT_DIR` / `REG` / `REG_FOLDED` / `DEFAULT` 探测都接受旧名；注册表缺失时按 `legacyProgramFilesPaths` 兜底并给出新的 `DEFAULT_LEGACY` 来源 |
| 旧卸载器识别 | `native/installer/config.rs` | 自身文件名命中 `uninstallName` 或 `legacyUninstallNames` 即按卸载流程走 |
| 旧进程结束 | `native/session/run.rs` 的 `prepare_process` | 当前名 + 历史名一起枚举，只结束安装目录内的实例 |
| 旧文件清理 | `native/session/run.rs` 的 `legacy_delete_names` | 更新时把旧 exe / 旧卸载器名并入 `deletes`（只接受纯文件名，含分隔符的一律丢弃） |
| 快捷方式 | `native/session/run.rs` 的 `create_shortcuts` | 开始菜单项在更新时也重建；桌面图标更新时只重建**已存在**的（含历史命名），不给没勾选的用户补建 |
| 扩展清理参数 | `native/installer/uninstall.rs` 的 `RunUninstallArgs` | 新增 `extra_uninstall_shortcuts` / `extra_uninstall_registry` / `extra_uninstall_scheduled_tasks` / `reg_name`，全部 `#[serde(default)]` |
| 注册表清理 | `native/installer/uninstall.rs` | `clean_extra_registry`：`HKCU` 时额外遍历 `HKEY_USERS` 下已加载的用户配置单元（跳过 `*_Classes` / `.DEFAULT` / `S-1-5-18`），错误只记日志。整棵删（不带 `value`）只放行键路径里含 `regName` 整段的产品键，共享容器只能删值且值名须以 `regName` 开头 —— 卸载器以管理员身份运行，配置写错一个键名就是整棵键树 |
| 计划任务清理 | `native/installer/uninstall.rs` | `is_safe_task_name`（必须以 `regName` 开头、字符白名单、≤100）+ `clean_extra_scheduled_tasks`（`schtasks.exe` 参数数组、无 shell） |
| 删除范围安全阀 | `native/installer/uninstall.rs` | 文件清单过 `is_safe_rel`；`userDataPath` / `extraUninstallPath` 过 `is_safe_delete_root`（绝对、无 `..`、非重解析点、不在 `%SystemRoot%`、至少两级、非受保护位置本身）；快捷方式过 `is_safe_shortcut_path`（`.lnk` 且与 `is_safe_delete_root` 同一条） |
| 清单越界拦截 | `native/session/plan.rs`、`native/fs/commit.rs` | 网络元数据里的文件名 / 残留清单先过 `is_safe_member`（非空 + `is_safe_rel`）；提交单元再做一次，越界的 `rel` 会让 `join_rel` 退化成安装目录本身，所以直接以 `FILE_IO_FAILED` 拒绝 |
| ARP 卸载入口 | `native/installer/registry.rs` | `UninstallString` 整体加引号；新增 `QuietUninstallString`（`-U -S -I` 短选项，长名会被 clap 拒绝）；`tests/utils.mjs` / `tests/registry.mjs` 同步断言 |
| 提权管道存活 | `native/ipc/manager.rs` | 不适用：上游已用 `fail_all_pending` 让在途请求立刻报错，`run()` 在发送失败时也提前返回 `IPC_ERR`；且 `ManagedElevate` 按会话创建，重试即新起 helper，不存在「永远转圈」 |
| 环境变量展开（第 6 项） | `native/installer/uninstall.rs` 的 `expand_env_vars` / `expand_path_list` | 在**卸载器进程内**展开 `%VAR%`（提权后 `%LOCALAPPDATA%` 是执行账户的），未知变量原样保留、`%%` 是字面 `%`；展开发生在安全阀之前 |
| 跨用户清理（第 6 项） | `native/installer/uninstall.rs` 的 `profile_relative_tail` / `loaded_profile_roots` / `collect_all_users_cleanup_targets` / `clean_per_user_leftovers` | 从 `ProfileList\<SID>\ProfileImagePath` 枚举已加载用户，把「相对用户目录的尾巴」重放到每个用户；只放行 `AppData` / `Documents` / `Desktop` 下的产品目录，`Desktop` 只认 `.lnk`，叶子命中 Shell 容器黑名单即拒绝；勾选语义自动跟随（没勾就没有 `userDataPath`） |
| `%TEMP%` 白名单（第 6 项） | `native/installer/uninstall.rs` 的 `is_installer_temp_artifact` / `clean_installer_temp_files` | 只认固定形状：WebView2 引导器、协议查看临时文件；只删文件不递归。运行时安装包与卸载器副本已由 staging 目录回收，不再单列。`KachinaInstaller.log` **不删**：它是本次会话的诊断记录，行为测试也要在进程退出后读它（见下「CI 回归」） |
| 卸载前结束进程（第 6 项） | `native/session/run.rs` 的 `prepare_process` / `run_uninstall_inner` | 安装、更新与卸载都按当前名与历史名找安装目录内的实例并直接结束（先按配置的 `elevate`，失败再按提权重试），失败挂 `PROCESS_KILL_FAILED`；卸载结束后等 1s 让 WebView2 缓存释放。询问式提示与 `SessionResult::uninstall_cancelled` 已移除，见 `docs/notes/implemented/2026-10-10-silent-process-exit.md` |

验证证据（本机 WSL，非 Windows 运行验证）：

- `cargo check --target x86_64-pc-windows-msvc --all-targets` 通过，**0 warning / 0 error**
  （假工具链同第 7 项，仅存在于 `/tmp`）。
- `pnpm exec tsc --noEmit` 通过；`pnpm test` 30 个用例全绿。
- 新增单测 `legacy_exe_name_counts_as_an_existing_install`（旧名目录算可升级）、
  `scheduled_task_names_must_belong_to_this_product`（通配符 / 目录形式 / 别人的任务名 /
  空名 / 超长名 / 命令行注入全部拒绝）。
- 真机行为（旧目录原地升级、卸载后 ARP 与计划任务残留消失）需 Windows + CI 行为测试确认。

## P2 / P4 已落地改动与证据（第 2 / 5 项：用户协议与弹窗布局）

新架构的确认界面有两套：装了 WebView2 时是 Preact 的 `Ready` 页（`gui_entry` 直接进
`prepare_gui`），没装 WebView2 时是原生 TaskDialog 的 ready 页（`native_entry`）。两套
都要有协议合同，正文一律在**打包期**内联进配置，离线包 / 更新器 / 卸载器共用同一份。

| 改动 | 落点 | 说明 |
| --- | --- | --- |
| 协议内联 | `native/builder/pack.rs` 的 `resolve_agreement` | 读 `agreementFile`（相对配置文件目录）、`agreementFormat`、`agreementTitle`，生成 `agreement: {title, format, content}` 并删掉三个源字段；BOM 去掉、CRLF 归一；读不到只警告，链接退化为纯文字 |
| 配置字段 | `native/session/types.rs` 的 `AgreementConfig` | `ProjectConfig.agreement`，`#[serde(default)]` |
| 渲染契约 | `native/session/state.rs` 的 `ProjectView.agreement` | 随 `UiState` 推给 WebView；原生路径直接用同一份 |
| Web 净化渲染 | `web/agreement.ts`（新增） | 纯文本转义 + 极简 Markdown + HTML 统一过白名单净化：删 `script`/`style`/表单控件/`iframe`/`object`/`svg` 等，剥 `on*` 与 `style`/`srcdoc`，URI 只放行 `http(s)` / `mailto` / `#` |
| Web 协议弹窗 | `web/panels/AgreementPanel.tsx`（新增）、`web/screens/Ready.tsx` | 链接打开弹窗看全文；正文可滚动、可选中；正文里的链接交给系统浏览器打开，不在窗口里导航；「我已阅读并同意」顺带勾选 |
| 接受门槛 | `web/screens/Ready.tsx` | 有正文时默认**不勾选**，安装按钮禁用；没正文时保持上游的默认勾选 |
| 原生路径合同 | `native/host/native.rs`、`native/utils/taskdialog.rs` | 新装且有正文时，第一遍弹窗的勾选项是「我已阅读并同意」，勾选后第二遍才显示常规选项；「查看协议」把正文写到 `%TEMP%\kachina-agreement.txt`（先拒重解析点）再交给系统默认文本查看器，长文可滚动 |
| 弹窗 footer | `web/layout.css` | `.dialog` 纵向 flex + `overflow:hidden`；`.dialog-body` 吃剩余高度；`.dialog-footer` 回文档流；footer 里的 `.btn-install` 覆盖为 `position: static` 的 28px 小按钮，按钮与正文不再重叠 |

验证证据（本机 WSL，非 Windows 运行验证）：

- `cargo check --target x86_64-pc-windows-msvc --all-targets` 通过，**0 warning / 0 error**。
- `pnpm exec tsc --noEmit` 通过；`pnpm test` 4 个文件 37 个用例全绿。
- 新增单测：`agreement_inlines_the_file_and_drops_the_source_keys`（BOM/CRLF、缺文件、
  未配置三种情形）、`web/__tests__/agreement.test.ts`（5 个：纯文本转义、Markdown 子集、
  净化负例、注释剥离）、`render.test.tsx` 的接受门槛用例（默认禁用 → 打开弹窗 → 接受后可用）。
- `pnpm exec rsbuild build` 通过，PurgeCSS 未误删 `.agreement-body` / `.dialog-footer .btn-install`。
- 真机观感（窄窗、高 DPI、暗亮主题、原生弹窗两遍流程）需 Windows 上确认。

## P3 已落地改动与证据（第 9 项：提权管道 ACL 与重解析点拦截）

提权 helper 是通过命名管道 `\\.\pipe\Kachina-Elevate-<uuid>` 驱动的，管道服务端由
中等完整性的 UI 进程创建，提权子进程作为客户端连上来。UAC 弹窗期间（可能几十秒）管道
空着等人，这段窗口就是攻击面。同一类问题也出现在「以管理员身份写固定路径文件」上：
普通权限进程预置符号链接 / junction，就能把提权进程的写入重定向到受保护文件。

| 改动 | 落点 | 说明 |
| --- | --- | --- |
| 管道 ACL 收紧 | `native/utils/acl.rs` 的 `create_security_attributes` | SDDL 由 `D:(A;;GA;;;AC)(A;;GA;;;RC)(A;;GA;;;SY)(A;;GA;;;BA)(A;;GA;;;BU)S:(ML;;NW;;;LW)` 改为 `D:(A;;GA;;;CO)(A;;GA;;;SY)(A;;GA;;;BA)S:(ML;;NW;;;ME)`：去掉 `BU`（所有本地用户）/ `AC`（AppContainer）/ `RC`（远程会话），改为只放行创建者（`CO`，解析成创建者 SID，UI 与提权子进程同一用户）与 `SY` / `BA`；完整性级别由 Low 提到 Medium，低完整性进程无法写入（no-write-up）。`reject_remote_clients` / `first_pipe_instance` 上游已开 |
| 重解析点判定复用 | `native/fs/staging.rs` 的 `has_reparse_point` | 从 `uninstall.rs` 提升为公共函数，供日志 / 暂存 / 卸载三处共用；沿父级逐层检查符号链接与 junction，`NotFound` 跳过继续看父级（首次写日志时文件本就不存在），其它读取错误按「是」处理 |
| 暂存文件拒写 | `native/fs.rs` 的 `create_staged_file` | 写入前先判定重解析点，命中即以 `FILE_IO_FAILED` 拒绝并附路径。staging 根可能在用户可写的 `%TEMP%`，且由提权 helper 写入，预置链接即可重定向 |
| 日志文件拒写 | `native/utils/log.rs` 的 `init` | 日志文件名固定，命中重解析点时只写控制台（stderr 提示），不打开文件 |

验证证据（本机 WSL，非 Windows 运行验证）：

- `cargo check --target x86_64-pc-windows-msvc --all-targets` 通过，**0 warning / 0 error**。
- SDDL 合法性由 `ConvertStringSecurityDescriptorToSecurityDescriptorW` 在真机运行时校验，
  `CO` / `ML;;NW;;;ME` 是标准 SDDL 记号；真机提权安装 / 卸载流程需 Windows 上确认。

## P3 已落地改动与证据（第 3 / 9 项：下载后执行链路的落地与验签）

「下载一个可执行文件、然后运行它」这条链路在新架构里有三处（.NET 运行时、VC++ 运行库、
WebView2 引导器）。上游的写法是 `%TEMP%` 里的固定文件名 + `CREATE_ALWAYS` 写入（会跟随
符号链接）+ 下完不验签直接运行，普通权限进程可以在「写完 → 启动」之间把文件换成自己的
exe，下载源被劫持时也照样执行。这里统一收口到 `native/utils/secure_temp.rs`。

| 改动 | 落点 | 说明 |
| --- | --- | --- |
| 新增落地 / 验签模块 | `native/utils/secure_temp.rs` | `package_dir`（优先 `%SystemRoot%\Temp`，退回 `%TEMP%`）、`package_path`（UUID 文件名）、`create_exclusive_file`（`create_new`，不跟随已存在链接）、`is_trusted_microsoft_signature`（纯函数）、`verify_microsoft_signed`（走 PowerShell `Get-AuthenticodeSignature`，失败删文件并报错） |
| WebView2 引导器 | `native/module/wv2.rs` | 由 `%TEMP%` 固定名 + `tokio::fs::write` 改为 `package_path` + 独占创建 + 写入 + 执行前验签，失败删文件并走原有错误对话框 |
| 运行时安装包验签 | `native/installer/runtimes.rs` | .NET 与 VC++ 两处在 `progressed_copy` 之后、`process::spawn` 之前调用 `verify_microsoft_signed`；落地目录仍是 staging `dl\`（提权时在安装目录旁、由提权进程写入，且 `create_staged_file` 已拒重解析点） |
| profile 目录解析 | `native/utils/dir.rs` | `get_userprofile` 由 `GetUserProfileDirectoryW(HANDLE::default(), …)` 改为 `FOLDERID_Profile`：前者需要有效用户令牌句柄，传空句柄会以 `ERROR_INVALID_HANDLE` 失败并让私有目录判定失效。新增 `path_is_equal_or_child`（统一分隔符、忽略大小写、整段比较）替换 `Path::starts_with` |
| Mirrorc ZIP 条目 | `native/thirdparty/mirrorc.rs` | 条目路径已过 `is_safe_rel`（绝对 / `..` / 系统目录），新增重解析点拦截；条目遍历用 `archive.len()`，不漏最后一项（上游已如此） |
| 卸载器镜像落盘 | `native/installer/uninstall.rs` 的 `stage_self_image` | 名字已过 `is_safe_rel`，新增重解析点拦截，避免提权进程跟随预置链接写到 staging 之外 |
| 卸载清 CDK 凭据 | `native/session/run.rs` 的 `run_uninstall_inner` | 卸载收尾时删除 Windows 凭据管理器里的 `KachinaInstaller_MirrorChyanCDK_<app>`；凭据不是注册表也不是文件，卸载器脚本覆盖不到 |

不在本仓库：旧 `LOCAL_PATCHES.md` 第 3 节列的 `UninstallLauncher.IsTrustworthyUninstaller`
与 `RuntimePrerequisite.ResolveDotNetCli` 属于**已安装产品**的宿主（`src/Host/`），两个分支
的安装器仓库里都没有这份代码，迁移不涉及。

验证证据（本机 WSL，非 Windows 运行验证）：

- `cargo check --target x86_64-pc-windows-msvc --all-targets` 通过，**0 warning / 0 error**
  （检查管道已用注入的编译错误验证过会真的失败）。
- 新增单测：`secure_temp` 的 4 个验签判定用例（有效微软签名 / 他人签名 / 冒名 Subject /
  非 Valid 状态）、`dir` 的 `private_folder_matching_ignores_case_and_separators`。
- 真机需确认两点：`Get-AuthenticodeSignature` 的证书 Subject 布局（不匹配时 fail-closed，
  错误信息带实际 status 与 subject）、`%SystemRoot%\Temp` 在标准用户下的可写性。

## P5 已落地改动与证据（第 4 / 16 项：依赖替换与许可证）

共同点：**只换实现，不换行为**；锁文件重新解析后没有顺带升级任何版本。

| 改动 | 落点 | 说明 |
| --- | --- | --- |
| rcedit 改为仓库内副本（第 4 项） | `vendor/rcedit-rs/`（12 个文件）、根 `Cargo.toml` | 上游 `Devolutions/rcedit-rs@1bfa3ee6` 的 `rescle.cc` 用了 MSVC 非标准扩展 `std::locale::empty()`，MSVC 14.51 起从 `<xlocale>` 移除（microsoft/STL#5834），`windows-latest` 已是 VS 2026 / MSVC 14.51，CI 必然失败。副本改 `std::locale::classic()`（基准 locale 不影响 `codecvt_utf8` 的转换结果，且不受 `locale::global()` 影响），并删掉上游 `[dev-dependencies] tempfile`（`tests/` 未纳入副本）。两份 LICENSE 原样保留，差异与升级步骤见 `vendor/rcedit-rs/LOCAL_PATCHES.md` |
| `.lnk` 改系统 API（第 16a 项） | `native/installer/lnk.rs` | `mslnk 0.1`（2022 年停更，自带约 1300 行手写 .lnk 序列化）换成 `IShellLinkW` + `IPersistFile::Save`；COM 初始化整段放进 `spawn_blocking`，`RPC_E_CHANGED_MODE` 视为可用但不配对 `CoUninitialize`；工作目录填目标文件所在目录。同时补回旧分支的路径校验（绝对路径、无 `..`、必须以 `.lnk` 结尾、目标过 `is_safe_delete_root`、`lnk` 非重解析点） |
| 版本号改 ntdll（第 16b 项） | `native/utils/os_version.rs`、`native/host/window.rs`、`native/capabilities/mod.rs` | `nt_version 0.1` 换成自己声明 `#[link(name = "ntdll")] RtlGetNtVersionNumbers`；`build` 的高 16 位标志位统一在 `get()` 里裁掉，两处调用点不再各自 `& 0xffff`。H3 的 Win11 门槛（`10.0` 且 build ≥ 22000）未放宽 |
| `libs/` 许可证（第 16c 项） | `libs/hdiff-sys/LICENSE`、`libs/hpatch-sys/LICENSE`、`libs/THIRDPARTY.md` | 补齐 HDiffPatch（MIT，Copyright (c) 2012-2023 housisong）与 libdivsufsort（MIT，Copyright (c) 2003-2008 Yuta Mori）的许可文本，并记录上游地址、快照版本 `v4.8.0`、本地四类差异（include 路径、`extern "C"` 出口、hpatch 具体错误码、注释中文化）与升级步骤 |
| 依赖删除 | 根 `Cargo.toml`、`Cargo.lock` | 去掉 `nt_version`、`mslnk`；`rcedit` / `rcedit-sys` 去掉 `source = "git+…"`。锁文件净减 27 行，只少了 `mslnk`、`nt_version` 与仅供 `mslnk` 使用的 `bitflags 1.3.2`，无版本变动 |
| zip 去 fork（第 14 项） | 根 `Cargo.toml`、`native/thirdparty/mirrorc.rs` | 上游的 `xytoki/zip2` fork 相对上游只把 `read.rs` 的 UTF-8 判定写死成 `true`（部分打包工具写中文名时不置该标志位，按标志位解码会退回 CP437 得到乱码，MirrorChyan 下发的包正属于这类）。改用 crates.io `zip 8.6` 后复刻同一语义：新增 `decode_entry_name`（`String::from_utf8_lossy`，与 fork 分支逐字一致），条目清单由 `file_names()`（按标志位解码）改为逐个 `by_index(i)` 取 `name_raw()` 再解码，前缀计算与路径安全判定都建立在这份名字上。`by_name()` 保留：zip 8.x 的名字索引按原始字节建表（`index_for_name` 用 `name.as_bytes()`），UTF-8 名字查得到。feature 保持与原 fork 相同的解压能力（`deflate-flate2-zlib-rs` / `deflate64` / `zstd`），flate2 走纯 Rust 的 zlib-rs 后端，不引入新的 C 依赖 |
| H3 换传输层（第 15 项） | `native/capabilities/h3.rs`（整份替换）、`native/capabilities/mod.rs`、根 `Cargo.toml` | 上游走 `h3-msquic-async` + `xytoki/msquic-async-rs` fork + 静态 `seera-msquic`（还要在 `[patch.crates-io]` 里重定向两个 git 源，构建时编上千个 C 文件）。换成 `quinn 0.11` + `rustls 0.23`（显式 ring 提供者）+ `h3-quinn 0.0.10` + `rustls-platform-verifier 0.7`，`[patch.crates-io]` 与 `h3-msquic-async` 依赖一并删除。对外行为逐条保持：连接池按 `(host, port, pin)` 复用、上限 32、空闲与死亡连接清扫；`PinningMode::Force` / `Add` 的判定顺序不变（`Add` 下系统信任即放行）；`PinTarget::Spki` 改为在证书 DER 上直接定位 SubjectPublicKeyInfo，字节与上游 `CryptEncodeObjectEx(X509_PUBLIC_KEY_INFO)` 一致，`openssl x509 -pubkey … | sha256sum` 的结果仍可直接当固定值；`http3://` 拦截、失败即 `disable_h3()`、UA 的 `h3/enabled`、`discover()` 接受任意证书并回传哈希都照旧；Win11+ 启用门槛保留（那是上游为 msquic + Schannel 定的，H3 的启用范围属于对外行为，不跟着依赖替换变） |
| 启动探测改为 QUIC 配置 | `native/capabilities/mod.rs` 的 `probe_h3_support` | 第三步由「建 msquic Registration 验证 DLL + Schannel」改为 `h3::probe()`：只建一次完整 QUIC 客户端配置，验证加密提供者、系统证书验证器与 QUIC 参数就绪，不开 socket |
| 删除 cmake 环境变量 | `build.ps1` | msquic 是唯一用 cmake 编 C 源码的依赖，替换后依赖图里已没有 `cmake` crate，`CMAKE_BUILD_PARALLEL_LEVEL` 的设置成为死代码 |

验证证据（本机 WSL，非 Windows 运行验证）：

- `cargo metadata` 重新解析锁文件成功；`cargo check --target x86_64-pc-windows-msvc --all-targets`
  通过，**0 warning / 0 error**，日志里能看到 `Compiling rcedit-sys v0.1.0 (…/vendor/rcedit-rs/rcedit-sys)`
  —— 副本的 `build.rs` 与 `rescle.cc` 真被编了一遍（本机用 `/tmp` 的一次性假 `cl.exe`，
  只验证构建脚本与源码能被接受，不产出可链接产物）。
- `rg -n "nt_version|mslnk" native/ Cargo.toml` 无残留；`vendor/rcedit-rs/rcedit-sys/src/rescle.cc`
  里没有 `locale::empty(`。
- H3 替换后：`Cargo.lock` 里 `msquic` 出现 0 次，`quinn` / `quinn-proto` / `quinn-udp` /
  `rustls` / `rustls-platform-verifier` / `h3-quinn` 均已入图；`cargo metadata` 的包集合里
  不再有 `cmake`、`c-types`、`rangemap`、`ctor` / `dtor`（都只被 msquic 依赖链引入）。
  依赖侧有一条 future-incompat 提示（`quinn-udp v0.5.16`），不是本仓库代码的告警。
- 行为验证的两点缺口（真机才能确认）：H3 真实连接只能在 Windows 上跑，靠 CI 的 Build
  与安装 / 更新测试兜底；`packaging.config.json` 目前只有 `https://` 地址，`http3://`
  在正式安装流程里默认不会被走到。
- 快捷方式的**行为**只能实机验证：装一次看桌面 / 开始菜单的快捷方式能启动、工作目录正确，
  再卸载确认被清干净。

## P5 已落地改动与证据（快速检查门禁：`tools/devcheck`）

旧分支 `refactor/v0.5.2` 的 `tools/devcheck` 是按 Tauri + Vue 架构写的：`rust` 层把
`src-tauri/src/` 的几个文件塞进一个最小 crate 做 msvc 类型检查，`front` 层自带一份最小
TS 工程（`@vue/compiler-sfc` + `front/node_modules`），`native` 层单独用 MSVC 编
vendored `rcedit-sys` 的 C++，`ci` 层验证 `tools/ci/Import-DevCmd.ps1` 的 MSVC 注入链路。
迁移后仓库根就是 Rust crate、前端就是一份 Preact + TS 源码、也没有那个注入脚本，所以
四层都按新路径重做（保留原语义与故障注入自检），而不是照搬。

| 层 | 新落点 | 与旧分支的差异 |
| --- | --- | --- |
| `vendor` | `lib/Layers.ps1` 的 `Test-VendoredSource` | 十项断言照旧，路径改为根 `Cargo.toml` / `Cargo.lock` / `native/**`；git 依赖改指 `russh`；ARP 选项改从 `native/cli/mod.rs` 的 `OPTS` 表解析；`whoami` 不再算遥测依赖（现在是 `session::state` 的 icacls 测试用的 dev-dependency），只盯 `sentry` 系；新增「放行规则匹配不上就报错」的兜底 |
| `ps1` | 同上 `Test-Ps1Syntax` | 不变（`build.ps1` + devcheck 自身共 8 个文件） |
| `gen` | `lib/Generate.ps1` 的 `New-LogicGen` | 只生成 logic 层的抽取物（不再有 typecheck 层的整文件拼接）；抽取清单按 `native/` 的真实路径重写，11 个源文件 |
| `rust` | `Test-RustTypecheck` | 由「最小 crate 的整文件类型检查」改为**根 crate 的** `cargo check --target x86_64-pc-windows-msvc --all-targets`。native 依赖（`libs/hdiff-sys`、`libs/hpatch-sys`、`vendor/rcedit-rs`）带 C++，只能靠 MSVC 的 `cl.exe` 编，因此这一层只在 Windows 上跑，其它平台 SKIP |
| `logic` | `rust/logic/`（`src/main.rs` + 生成的 `src/gen/extracted.rs`） | 断言对象换成新架构的安全阀与纯逻辑：路径越界、删目录 / 删快捷方式 / 删计划任务 / 环境变量展开 / 跨用户重放 / `%TEMP%` 白名单、安装计划归一化与模板展开、未识别配置键点名与协议内联、包体 PE 识别、嵌入名规则、解包路径越界、zip 条目名解码、微软签名判定、H3 证书固定（SPKI 的 DER 与哈希用 openssl 交叉验证），共 160 条 |
| `front` | `Test-Frontend` | 不再自带最小 TS 工程：直接跑仓库自己的 `pnpm exec tsc --noEmit`（`web/` 全量 strict）、`pnpm test`（vitest）与协议渲染文件的 prettier。根 `tsconfig.json` 才是构建真正用的那份，第二份最小工程只会与它漂移 |
| `native` | — | 删除：`cargo check --all-targets` 已经会跑 `rcedit-sys` 的 `build.rs` 并用 `cl.exe` 编 `rescle.cc`，单独一层是重复 |
| `ci` | `lib/CiScripts.ps1` 的 `Test-CiScripts` | 不再验证 `Import-DevCmd.ps1`（迁移后不存在）；改为断言工作流 action 版本不低于登记下限、`all` 集合的每一层都在 `devcheck.yml` 上真跑过、`build.ps1` / `build.yml` / `p6-e2e.yml` 三处的「拼接体 > 裸 builder → 以 `kirara-builder.exe` 交付」一致、`package.json` 的 `build` 脚本三步齐全 |

其它随迁移落地的东西：`.github/workflows/devcheck.yml`（ubuntu + windows 双 runner，
依次跑 `-Layer vendor` → `all` → `-SelfTest`）、`.gitattributes`（`* text=auto eol=lf`，
自检按内容做字符串替换，CRLF 会变成假失败）、`.gitignore` 补生成物与自检的锁 / 备份目录、
`tools/devcheck/README.md` 按新仓库重写。

本机证据（WSL，Linux）：

- `pwsh tools/devcheck/devcheck.ps1` → `vendor` / `ps1` / `gen` / `logic` / `front` / `ci`
  全通过，`rust` SKIP（缺 MSVC），整套 ~9 秒；`logic` 160 条断言 0 失败。
- `pwsh tools/devcheck/devcheck.ps1 -SelfTest` → 17 个注入用例里 16 个被抓到，1 个
  （`rust` 层）因缺 MSVC 跳过；自检结束后 `git status` 与 8 个被注入文件的 md5 与自检前
  逐字节一致，`.repo-lock` 与 `.selftest-backup` 都已清掉。
- `rust` 层的命令形状在 Linux 上用一次性假 `cl.exe` 验证过（`cargo check --target
  x86_64-pc-windows-msvc --all-targets --message-format short` 退出码 0）。

缺口：`rust` 层与它的自检用例只有在 Windows（有 `cl.exe`）上才会真跑，本机只能验证
命令形状；CI 的 windows runner 是这条路径的实际证据。

## P2 已落地改动与证据（未识别字段检测）

旧/新字段对照：旧分支 `refactor/v0.5.2` 的键名原样保留，`agreement*`、
`extraUninstall*`、`legacy*`、`userDataPath`、`ignoreFolderPath` 五组键在新架构里同名
同义（落点见上表）。唯一对不上的是上游 `05a1410` 移除了旧 Vue 的 `shortcutName`
（旧 `src/App.vue:1740` 用 `shortcutName || appName` 命名快捷方式，新架构一律用
`appName`）；下游 `packaging/packaging.config.json` 里该键与 `appName` 同值，行为不变。

| 改动 | 文件 | 说明 |
| --- | --- | --- |
| 配置键清单 | `native/utils/config_keys.rs` | `PROJECT_CONFIG_KEYS` 列出 `ProjectConfig` 的 25 个 serde 字段；builder 经 `native/builder/utils/mod.rs` 的 `#[path]` 共用同一份 |
| 打包期点名 | `native/builder/pack.rs` 的 `unknown_config_keys` | 既不是安装器字段、也不是 builder 自己的 `agreementFile` / `agreementFormat` / `agreementTitle` 的顶层键，按名字排序逐个 `Warning: unrecognized config key "x" (ignored)`。只警告不中断：下游配置可能带着别的工具留下的键，包本身仍然能打 |
| 清单不漂移 | `native/session/types.rs` 的 `config_keys_match_the_struct` | 把 `ProjectConfig` 序列化后的键集合与清单逐字比对，结构体加了字段而清单没跟就失败 |
| 检测会触发 | `native/builder/pack.rs` 的 `unrecognized_config_keys_are_reported` | 认识的键（含 `legacy*` 与 `extraUninstall*` 各键、三个 `agreement*` 键）不报；拼错的 `legacyExeName` 与上游已移除的 `shortcutName` 都报；非对象配置不误报 |

本机证据：`cargo check --target x86_64-pc-windows-msvc --all-targets` 0 warning；两个
单测由 CI 的 `unit-test` job 执行。下游真实配置的静态比对：`shortcutName` 不在清单里，
打包时会打印一条警告。

## P2 已落地改动与证据（第 17 项：打包器修复逐条核对）

旧分支第 17 节把上游 `a52a4c66` 之后重写前的那批打包器修复单独搬了过来。新底座
`05a1410` 就在那次重写之后，这批修复已在上游树里，逐条核对如下（都能指出落点与反例测试）。

| 旧补丁 | 新架构落点 | 证据 |
| --- | --- | --- |
| 17a 只认真正的 PE 映像（不再按 `MZ\x90\x00` 扫） | `native/builder/local.rs` 的 `pe_image_starts` / `is_pe_at` | 校验 `MZ` + `e_lfanew` 落在 `0x40..=0x1000` 且指向 `PE\0\0`；单测 `pe_at_requires_pe_signature`、`bundle_uses_last_real_pe_not_last_mz90`（体内埋 `MZ\x90\x00` 的反例） |
| 17b 嵌入名写入端与读取端同一套规则 | `native/embedded_name.rs`、`native/builder/local.rs`（读取端 `is_embedded_name`）、`native/builder/append.rs`（写入端 `check_tlv_name`） | 读取端先判名称长度 / UTF-8 / 内容长度越界再读；单测 `allows_win32_file_names` 覆盖空名、含 `\0`、超长与非法字符 |
| 17c `--extract` 不许写到输出根之外 | `native/builder/extract.rs` 的 `relative_under_root` / `verify_within_root` | 只允许 Normal 组件，再逐组件 canonicalize 确认解析符号链接后仍在根内，且先规划完所有路径再落盘；单测覆盖 `..` 与绝对路径负例 |
| 17d 打包临时文件与摘要 | `native/builder/pack.rs`、`native/utils/hash.rs` | 临时文件名带进程号 + UUID、交给 rcedit 前 `sync_all()`、加载失败打印大小；`hash_file` 的 md5 与 xxh 走同一条 1 MB 顺序读循环并带 `FILE_FLAG_SEQUENTIAL_SCAN`，整段在 `spawn_blocking` 里 |
| 17d 去掉 `chksum-md5` 的 async feature | 根 `Cargo.toml` | 代码只用同步的 `hash()` / `MD5::update`，异步包装由 `utils/hash.rs` 的 `spawn_blocking` 提供。去掉 `async-runtime-tokio` 后 `cargo metadata` 的包集合里 `chksum-reader` / `chksum-writer` 消失，无新增包 |

`get_reader_for_bundle` 失败在新架构里以 `Result` 上抛，由 CLI 主流程映射成非零退出码
（旧分支那次 `return` → `exit(1)` 的修复针对的是 Tauri command，没有对应落点）。

## 第 10 / 11 / 18 项的核对结论

**第 10 项（DFS）——不机械移植。** 旧分支把 `src/dfs.ts` 拆成 `src/dfs/session.ts`，
是把 DFS2 会话创建、挑战重试与会话清理从 Vue 侧挪进独立模块。新架构把这段整个搬到了
Rust：`native/session/source.rs` 的 `create_dfs2_session_with_challenge` 用
`[200, 600, 1000]` 毫秒退避重试 3 次网络错误，`create_dfs2_session_once` 做 3 次挑战
尝试（`web` 挑战返回 `SOURCE_NEEDS_VERIFICATION` 交给前端），`native/dfs.rs` 的
`solve_dfs2_challenge` 支持 md5 / sha256 / web。与旧 `session.ts` 的判定顺序、次数、
退避一致，没有缺失行为可迁；前端模块拆分本身在 Preact 架构下没有对应落点。

**第 11 项（告警）——上游已吸收。** `libs/hdiff-sys/src/lib.rs` 与
`libs/hpatch-sys/src/lib.rs` 都在 crate 根关掉了 `suspicious_runtime_symbol_definitions`
（bindgen 生成的 MSVC CRT extern 声明），`native/cli/arg.rs` 在 builder 侧类型上带
`#[allow(dead_code)]`。本机 `cargo check --target x86_64-pc-windows-msvc --all-targets`
0 warning，说明旧分支那两处收敛没有遗漏的落点。

**第 18 项（测试）——保留并扩充。** 上游矩阵已含 `userdata-ignore`
（`userDataPath` 保留用户改过的文件、`ignoreFolderPath` 整目录不动）与
`builder-extract-replace`（`extract --list` / `--all` 与 `replace-bin` 端到端），
夹具里也有 `User/settings.json`、`cache/keep.dat` 与三处路径配置，与旧分支的场景断言
等价。`dump-offline-install` 原来只有脚本、既不在 `test:all` 也不在 CI，现在由
`unit-test` job 用 debug 产物执行，dump 落在 gitignore 覆盖的 `tests/plan-dumps/`，
紧随其后的 `compare_offline_install_dump_if_present` 直接拿它做 plan 对比
（见下「CI 回归：dump 用例跑在 release 产物上」）。

## CI 回归：卸载时删日志文件

第 6 项的 `%TEMP%` 白名单第一版把 `KachinaInstaller.log` 也列进了回收范围，行为测试
`test (uninstall registry)` 随即失败（run `37910792940`）：

```
Test failed: Helper uninstall removes the HKLM record:
  - elevation helper: operations did not go through the helper process
Log file not found at: ...\Temp\KachinaInstaller.log
```

`tests/registry.mjs` 的 `expectHelperUsed` 在卸载进程退出后读 `%TEMP%\KachinaInstaller.log`
断言提权助手确实被拉起；卸载时删掉日志等于把刚结束的会话现场一起销毁。日志是会话的
诊断产物（下一次运行继续追加），不是需要回收的残留，已从白名单移除并补断言
（`temp_artifact_whitelist_is_shape_based`）。其余 15 个测试 job 在该 run 中全绿，
说明失败点只有这一处。

另有一次与改动无关的偶发：zip 去 fork 那次 run（`37912788686`）的 `test (plugin-stub)`
以 `PLUGIN_HOST_FAILED` 失败——`native/host/mod.rs` 的插件宿主在 10 秒内没收到
`plugin_host_ready`（runner 上 WebView2 初始化慢）。同一个 zip 改动随后的两次 run
（`37913270971`、`37913652820`）该 job 都通过，同一提交上重复执行结果不一致，按偶发
处理，未改代码。

## CI 回归：dump 用例跑在 release 产物上

第 18 项第一版把 `dump-offline-install` 加进了跑 release 产物的 `test` job 矩阵，
run `37913652820` 上该 job 失败（其余 13 个 job 与 `build` / `unit-test` 全绿）：

```
=== Dump offline install plan ===
Test failed: missing dump 01-settings.json
```

失败点是构建配置而不是脚本：`native/session/dump.rs` 的 `session_dump!` 与
`InstallPlan` 等类型的 `Serialize` 都在 `cfg(debug_assertions)` 后面（
`docs/notes/implemented/2026-08-28-ipc-external-tagging.md` 也把 session dump 记为
debug 构建的产物），而 `test` 矩阵下载的是 `build` job 的 release 产物——安装本身
成功退出（`assertExitOk` 通过），只是二进制里没有写 dump 的代码。

按「用例存在但不执行」的风险口径，没有把它退回成 dev-only 脚本，而是挪到本来就做
debug 编译的 `unit-test` job：`cargo test` 之后 `cargo build` 建出 debug 二进制（复用
同一次 debug 依赖编译），`DEV=1 npm run test:prepare` 用它们打夹具，再跑
`test:dump-offline-install`，最后 `cargo test compare_offline_install_dump_if_present`
让 plan 对比单测读到刚写出的 dump（此前它因 dump 不存在而直接 return）。

`tests/dump-offline-install.mjs` 同时固定用 `-S`：dump 由会话直接写出，静默会话足够，
而 `-I` 在 debug 构建下会拉起指向 rsbuild dev server 的 UI 窗口（`native/host/mod.rs`
里 debug 的起始地址是 `http://localhost:1420`），跑 debug 产物的 CI 环境没有 dev
server。`test:all` 保持上游的 release 口径，不含该脚本。

改完后的 run `37914992871` 全绿（`build` 5m9s、`unit-test` 6m23s、13 组 release 行为
测试），`unit-test` 里能看到这条链路真的跑完：

```
Build debug binaries      Finished `dev` profile ... in 26.98s
Record offline install plan dump
  ✓ Dumps written to D:\a\Kirara\Kirara\tests\plan-dumps\offline-install
Compare recorded dump with planner
  test session::plan::tests::compare_offline_install_dump_if_present ... ok
  test result: ok. 1 passed; 0 failed; ... 189 filtered out
```

对比单测这次不是「0 tests / 提前 return」而是真跑到了 1 个用例，说明 dump 确实被写出
并被 plan 对比消费。

## 分支收尾

- 旧内容分支 `main`（`18f9553`）与对应 tag 均已从远端删除，远端不再保留该历史。
- 迁移分支改名 `main` 并设为默认分支，远端现在只剩这一个分支。
- 两边没有共同祖先，GitHub 拒绝 `codex/migrate-upstream-main` → `main` 的 PR
  （`no history in common`），曾用一个树拷贝的桥接提交开 PR #2 供审查；改名后该 PR
  已关闭、桥接分支已删除，审查记录留在 PR #2 与本文档。

## P6 准备：冻结产物与结构校验

执行方案（作用、步骤、命令、回退）在仓库外
`~/workspace/Kirara-p6-e2e-runbook.md`。冻结产物放在 WSL `~/workspace/kirara-p6/`，
不进仓库；下载与校验都已完成：

| 角色 | 来源 | 大小 | SHA256 |
| --- | --- | --- | --- |
| 旧 builder | Kirara Release `v0.5.2` | 13080576 | `512fed838cdba9e699053a21f36d841a3da05e83871c3ca6d4515f8aa54d1e01` |
| 冻结旧安装包 | HoYoEnhance Release `v1.0.0` 的 `HoYoEnhance.Install.1.0.0.exe` | 16069024 | `d02fe92671b796c1f8e4cbe7e716ca967eeeff2b74d341fbed4856bd7bdc015a` |
| 新 builder（迁移后 `main` 的 CI 产物） | run `37917876572` artifact 的 `kachina-builder.exe`（= bundle） | 7019520 | `95d812c867ddf56c8d6cedf70ee9117cb9040c660a41ef1f265d3fca8605ad53` |
| 同上，未拼接 builder | 同一 artifact 的 `kachina-builder-standalone.exe` | 2908160 | `4c284eff0fcb00a0044d52a60106f7f62b14ee058c663b6620adf1984d7a33aa` |
| 同上，安装器映像 | 同一 artifact 的 `kachina-installer.exe` | 4111360 | `0552ca33cf1ed4aa13450c8c8503da1189c80ab10643ec2fbecd99bc31b685d4` |

WSL 内可做的校验已做完（不需要 Windows）：

- 旧包完整性：HoYoEnhance 发布自带的 `SHA256SUMS.txt` 三个资产全部 `OK`。
- 拼接不变量：`bundle == standalone ++ installer`（逐字节比对），且
  `2908160 + 4111360 = 7019520`，说明交付的 `kachina-builder.exe` 确实是拼接体而不是
  cargo 的裸 builder。
- 旧包结构：按 TLV 解析出 33 个条目（`\0CONFIG` 6768B、`\0INDEX`、`\0META` 与 30 个载荷），
  内嵌配置含 `extraUninstallRegistry` / `extraUninstallScheduledTasks` /
  `extraUninstallLnkNames` / `userDataPath` / `runtimes` 与内联 `agreement`，与下游
  `packaging.config.json` 同形，可以直接作为升级重演的输入。

**已执行**：`.github/workflows/p6-e2e.yml`（手动触发）在 windows-2022 runner 上用
本提交构建的 builder 跑完整条链路，run `37920859476` 全绿（26 项断言，`failures: []`）。
本机 WSL 无 MSVC、无 WebView2，重演与打包都跑 Windows PE，因此执行放在 runner 上，
现场（新包、载荷、安装器日志、`p6-summary.json`）下载到
`~/workspace/kirara-p6/evidence/run-37920859476/`。

关键证据：

```
=== 隔离打包：extract → pack → gen → pack ===   （下游 bainian-gudu/HoYoEnhance@b049be6d）
  ✓ 载荷按真实路径落盘   ✓ 隔离目录里产出新安装包   ✓ 新包载荷清单含索引与主程序
=== 旧包装入 ===
  ✓ 旧包装出 HoYoEnhance.exe / .uninst.exe / .update.exe / FpsUnlockerStub.dll /
    StarRailStub.dll / ui/index.html      ✓ 旧包写下 ARP 卸载记录
  旧包装出快捷方式：C:\Users\Public\Desktop\HoYoEnhance.lnk,
    C:\ProgramData\Microsoft\Windows\Start Menu\Programs\HoYoEnhance[\HoYoEnhance.lnk]
  ✓ 自启项已布置   ✓ 计划任务已布置
=== 升级到新包 ===
  ✓ ARP 记录版本被升级改写   ✓ 安装目录里的更新器换成了新 builder 的产物   ✓ 升级不动用户数据
=== 卸载 ===
  ✓ 安装目录被删除   ✓ ARP 记录被删除   ✓ 安装期快捷方式被删除   ✓ 自启项被回收
  ✓ 计划任务被回收   ✓ 未勾选时用户数据保留   ✓ 暂存目录已回收   ✓ %TEMP% 里安装期临时文件已回收
```

本轮固定产物：builder（commit `dd679e5`）`6d04bbc666e2e18cb9d173c8c4699c93fccb29a134ad8b43dbbf7d2a56577496`；
隔离打包产出的 `HoYoEnhance.Install.1.0.1.exe` `63b2ebfcfd1c076f433161bab06bf321e4ebf6623af795cadc6cef4cce31b419`；
旧包仍是冻结值 `d02fe926…`。builder 是同一提交现编的产物，跨构建不可复现（链接时间戳与
路径进镜像），所以「固定 SHA」以运行记录里的 SHA256 为准，而不是拿它当可复现构建校验。

**仍未覆盖**：Windows 10/11 桌面交互路径——WebView2 界面、UAC 弹窗、OneDrive 重定向过的
用户目录（卸载器的跨用户重放对重定向目录只命中当前进程用户那一份）、真实游戏进程占用下的
卸载。这些要在目标桌面机器上按 runbook 的路线 B 手跑。

## 发布 v1.0.0

在 `main` 的 `1ab5399` 上打注解 tag `v1.0.0` 触发流水线 run `38031416210`，16 个
job 全绿（`build`、`unit-test`、13 组 release 行为测试、`release`）。Release 已标为
最新版本，交付两个资产：

| 资产 | 大小 | SHA256 |
| --- | --- | --- |
| `kirara-builder.exe` | 7022080 | `4a4400c6421a2a60617c8972c80d174b0677b95881d9c52db798828085045746` |
| `SHA256SUMS.txt` | 85 | — |

资产下载回 WSL 后 `sha256sum -c SHA256SUMS.txt` 通过。Release 正文里的构建版本为
`1.0.0-r342.1ab5399+2610101435`：`Update Meta` 用 `git describe --tags --abbrev=0`
取 tag 并剥掉 `v` 前缀，再拼提交计数、短 SHA 与 CST 时间戳，所以 tag 名带不带 `v`
都不影响版本串。

`release` job 必须显式声明 job 级 `permissions: contents: write`：仓库默认的
workflow 权限是只读，缺这条会在建 Release 那一步 403。该权限与随包交付的
`SHA256SUMS.txt` 由 `1ab5399` 加入。

## 界面资源：默认左栏图与图片 / 图标自定义

上游 0.5.1 的界面在包内没有内联图片时渲染仓库自带的 `src/left.webp`；上游改成 Preact
后换成内联的 `WizardArt` 线稿。本仓库保留原来的图：`web/left.webp`（与旧分支同一
blob，SHA256 `c4da85669a84ff34155c225ba0670c42aea64577fc791ba452da424a3c59cd60`，
399×454 WebP），`web/App.tsx` 在内联图片缺失时渲染它，`WizardArt` 与 `.image-default`
样式删除。`rsbuild.config.ts` 的 `dataUriLimit` 是 `Number.MAX_SAFE_INTEGER`，图片以
base64 data URI 内联进 `dist/index.html`——宿主 `assets.rs` 只服务 `index.html` /
`i18n.tsv` / `theme.webp` / `theme.css` 四个路径，独立资源文件送不出去。

打包侧新增两个 pack-only 键（`native/builder/pack.rs` 的 `PACK_ONLY_KEYS`），取出后从
包内配置里删掉，所以 `ProjectConfig` 不需要认识它们：

| 键 | 作用 | 缺省 |
| --- | --- | --- |
| `imageFile` | 内联左栏图片（`\0IMAGE` 段） | 内置 `web/left.webp` |
| `iconFile` | 输出 exe 的图标（rcedit 写入） | 内置 `resources/icons/icon.ico` |

两个键都按 `config_relative_path` 相对配置文件所在目录解析，`pack` 的 `--image` /
`--icon` 优先；点名了文件却读不到时打包失败，不再静默回退。卸载器不单独打包，安装期
由安装器（更新时由更新器）的映像复制而来，因此三个 exe 的图标来自同一份配置。

证据：`devcheck` 的 logic 层新增 9 条断言（`take_pack_file` / `config_relative_path`，
以及 `unknown_config_keys` 认得这两个键），172 → 181 条全绿；front 层 tsc + vitest
通过（渲染用例改断言 `img` 的 `src`：无内联图片时等于打包进来的内置图，有内联图片时
是 `/theme.webp`）；`pnpm rsbuild build` 产出的 `dist/index.html` 只有一份
`data:image/webp;base64` 内联，解出的 21,750 字节与 `web/left.webp` 逐字节一致，
`dist/` 没有独立资源文件。本机没有 Windows 工具链，`pack` 的真机路径由 CI 覆盖：
run `38034103145` 15 个 job 全绿。

两项改动随 `v1.0.1` 发布，见下「发布 v1.0.1」。

## 发布 v1.0.1

在 `main` 的 `3dae0c4` 上打注解 tag `v1.0.1` 触发流水线 run `38034979390`，16 个 job
全绿（`build`、`unit-test`、13 组 release 行为测试、`release`）。Release 标为最新版本：

| 资产 | 大小 | SHA256 |
| --- | --- | --- |
| `kirara-builder.exe` | 7043584 | `8a27ef7f7e3256ec07b47bdc0e38a0326de3babca4919d2b666d0ddcdf761f0e` |
| `SHA256SUMS.txt` | 85 | — |

构建版本 `1.0.1-r345.3dae0c4+2610101536`。下载资产后 `sha256sum -c SHA256SUMS.txt` 通过。

各 Release 的 builder 里都能按 zstd 魔数 `28 B5 2F FD` 找到内嵌界面的帧（帧头紧跟
`index.html` / `i18n.tsv` 键），解出来就是 `index.html`：

| 版本 | `index.html` | 内联左栏图 | `image-default` 线稿 |
| --- | --- | --- | --- |
| `v1.0.0` | 62374 | 无 | 有 |
| `v1.0.1` | 90051 | 21750 字节，与 `web/left.webp` 逐字节一致 | 无 |
| `v1.0.2` | 90717 | 21750 字节，与 `web/left.webp` 逐字节一致 | 无 |

## 界面回归：进度页不再撑高窗口

真机上看到的现象是安装过程中窗口像被撑大又恢复、检验信息把窗口向下顶开。原因在
`web/layout.css`：`.main` / `.content` 用 `min-height: 100vh`，而进度页的内容比
520×250 客户区高 70~130px 时整行被撑高，左栏插画跟着被拉伸，绝对定位在 `.right`
底部的取消按钮被推出窗口，进度条压住内容最后一行。

| 改动 | 落点 | 说明 |
| --- | --- | --- |
| 窗口尺寸 | `native/host/mod.rs` | 客户区 520×250 → 520×280；尺寸只此一处，安装器 / 更新器 / 卸载器（安装器映像的副本）共用，三者必然一致 |
| 主容器收敛 | `web/layout.css` | `.main` / `.content` 固定 `height: 100vh; max-height: 100vh; overflow: hidden`，窗口高度不随内容变化 |
| 进度块 | `web/layout.css` 的 `.progress` | `flex: 1 1 auto; min-height: 0; overflow-y: auto`，不显示滚动条；下内边距 44px 等于浮动取消按钮占用的条带 |
| 类型错误 | `web/App.tsx` | `overlay` 在 `ui` 空值判断之前取值，devcheck front 层 `tsc --noEmit` 报 TS18047；这是 CI run `38039212824` 里 `Devcheck` 失败的唯一原因 |

证据（本机 WSL，非 Windows 运行验证）：`dist/index.html` 由 rsbuild 1.5.10 production
构建产出，在 chrome-headless 155.0.8059.79 中加载，WebView2 宿主桥与 i18n 表以脚本
注入，界面状态经 `ui-state` 事件推送。全部夹具下
`document.documentElement.scrollHeight` 与 `.content` 高度都等于视口高度（未收敛前
同一条件下量到 271 与 380.7）；插画容器恒为 168×226；进度条恒在 276..280。`pnpm test`
41 用例全绿，`tools/devcheck/devcheck.ps1` 七层通过（rust 层因缺 MSVC 跳过），
`cargo check --target x86_64-pc-windows-msvc --all-targets` 退出码 0（假工具链仅存在于
`/tmp`）。

细节、落选方案与真机待确认项见
`docs/notes/implemented/2026-10-10-progress-page-fits-window.md`。

这两项改动与静默结束进程随 `v1.0.2` 发布，见下「发布 v1.0.2」。

## 发布 v1.0.2

在 `main` 的 `40017cd` 上打注解 tag `v1.0.2` 触发流水线 run `38042284050`，16 个 job
全绿（`build`、`unit-test`、13 组 release 行为测试、`release`）。Release 标为最新版本：

| 资产 | 大小 | SHA256 |
| --- | --- | --- |
| `kirara-builder.exe` | 7043584 | `6a8806934bf26a02dbc3499308564f93a6a0ce82f29853140bd0218d1d594ef9` |
| `SHA256SUMS.txt` | 85 | — |

构建版本 `1.0.2-r349.40017cd+2610101742`。下载资产后 `sha256sum -c SHA256SUMS.txt` 通过。
exe 与 `v1.0.1` 同为 7043584 字节（内嵌资产帧随 PE 节按 4096 对齐，几百字节的帧变化不改变
节大小），SHA256 不同。

内嵌 `index.html` 帧压缩 42489、解出 90717，与本机 rsbuild 1.5.10 production 构建的
`dist/index.html` 逐字节一致（SHA256
`4f60d04b61e616483600fadb691e964f09725ec4409ce0c35f0a0e212af15c6b`）；`i18n.tsv` 帧
压缩 4870、解出 12822，已无 `prompt.process_running.*` 键。解帧用 `libzstd` 的流式接口：
这两个帧都没写 content size，`ZSTD_decompress` 需要事先知道解出大小。

## 界面回退到 refactor/v0.5.2 样式

用户要求界面完全换成旧版样式，进度页不再显示逐文件检验明细、只留 `12.0MB / 40.0MB
(3.0MB/s)` 与进度条，明细记录到日志。外观取值逐条对齐 `refactor/v0.5.2` 的
`src/index.css` / `src/App.vue` / `src/Dialog.vue`。

| 改动 | 落点 | 说明 |
| --- | --- | --- |
| 步骤表与状态 | `web/layout.css` 的 `.step-desc` / `.substep` / `.current-status` | 回到竖排 14px / 8px 间距 / 16px 图标；状态行单行省略（全文进 `title`），统计行 `12.0MB / 40.0MB (3.0MB/s)` |
| 进度块 | `web/layout.css` 的 `.progress` | 保留 `flex: 1 1 auto; min-height: 0; overflow-y: auto` 与隐藏滚动条，新增 44px 下内边距给浮动取消按钮留位 |
| 取消按钮 | `web/layout.css` | 去掉 32px 特例，回到 `.btn-install` 的 40px / 距底 20px |
| 弹窗与协议 | `web/layout.css` 的 `.dialog` / `.dialog-footer` / `.agreement-body` | 弹窗去掉自身内边距，footer `6px 8px 10px`；协议正文回到带边框与浅底的卡片，标题字号 13.5px/600，行高 1.8，引用块 3px 品牌色左边框，新增 `hr` 分隔线 |
| 协议说明行 | `web/panels/AgreementPanel.tsx`、`locales/*.tsv` | 新增 `dialog.agreement_hint`，标题下显示「请在使用 {title} 前完整阅读以下条款。」 |
| 确认页 | `web/layout.css` 的 `.read` / `.lnk` / `.more` / `.cdk-input` | 去掉换行与截断，CDK 输入框回到 `30px 10px / 48px` 外边距 |
| 逐文件明细 | `native/session/state.rs`、`web/state.ts` | 删除 `Progress.files`、`FileProgress`、`ByteProgress`；`FileAction` 保留（执行侧 IPC 快照与日志行仍用） |
| 明细落日志 | `native/session/run.rs` 的 `ProgressHandle::callback` | 动作切换与任务完成各记一行 INFO，字节后缀由 `byte_suffix` 格式化 |
| native 路径 | `native/host/native.rs` 的 `progress_current` | 同步去掉明细行，两个渲染器语义一致 |
| 文案键 | `locales/*.tsv` | 新增 `dialog.agreement_hint`，删除 6 个 `file_action.*`（界面不再渲染动作名）；两个文件各 155 行，键集一致 |

证据（本机 WSL，非 Windows 运行验证）：`dist/index.html` 由 rsbuild 1.5.10 production
构建产出（90,280 字节），在 chrome-headless 155.0.8059.79 中按 520×280 与 520×250 加载。
520×280 下 `running`、`runningStep3`、`runningLongStatus` 三种夹具的文本行与取消按钮
重叠数均为 0，`.progress` 的 `scrollHeight` 与 `clientHeight` 同为 195，进度条恒在
276..280；520×250 下后两种夹具各量到 8 处重叠，确认窗口高度不能回到 250。协议弹窗
`.dialog` 4..280 / 16..504、正文卡片 75..232 带边框与浅底。`pnpm exec tsc --noEmit` 无
输出，`pnpm test` 41 用例全绿，`tools/devcheck/devcheck.ps1` 七层通过（rust 层因缺 MSVC
跳过），`cargo check --target x86_64-pc-windows-msvc --all-targets` 退出码 0。

细节、落选方案与真机待确认项见
`docs/notes/implemented/2026-10-15-ui-matches-v052.md`。

## 未验证项（阻塞）

- **本机没有 Windows 运行环境**：开发机是 WSL，无 MSVC 工具链与 WebView2。本机证据
  只到「`cargo check --target x86_64-pc-windows-msvc --all-targets` 0 warning / 0 error」
  与前端 `tsc` + `vitest`；`pnpm build`、CLI 冒烟、二次拼接、以及所有真机行为
  （快捷方式、H3 真实连接、运行时验签、卸载残留）都要靠 CI 与目标 Windows 机器。
- **CI 已覆盖的部分**：`build`（Windows 真编 + 拼接）、`unit-test`（含 debug 产物的
  dump 记录与 plan 对比）、13 组 release 行为测试（含 `machine-acl`、
  `uninstall registry`、`builder-extract-replace`、`userdata-ignore`）。这些是
  「移植完成」的证据来源。
- **仍需 Windows 人工确认的部分**：提权管道 ACL 收紧后 UAC 流程能连通（失败时把
  `native/utils/acl.rs` 的 SDDL 改回上游那串即可回退）、`Get-AuthenticodeSignature`
  的证书 Subject 布局（不匹配时 fail-closed，错误信息带实际 status 与 subject）、
  `%SystemRoot%\Temp` 在标准用户下的可写性、旧版本安装包的原地升级、H3 真实连接。
- **未做的事**：桌面交互路径（WebView2 界面、UAC 弹窗、OneDrive 重定向目录）要在
  目标 Windows 机器上按 runbook 路线 B 手跑；`docs/notes/` 里少数上游笔记仍把
  `msquic` 列为 C 依赖示例，属于上游文档，未改动。

## 上游 8225490 同步（2026-12-06）

- 合并 `upstream/main 8225490`（20 个提交）到 `sync/upstream-8225490`；14 个未合并路径、34 个冲突块。
- 上游把 builder 拆成 workspace member（`native/builder` → `builder/src`），并改用 editpe 取代 rcedit；`vendor/rcedit-rs` 从构建链退役（目录暂留）。
- L2 / L8 / L13 迁到 `builder/src/pack.rs`；L11 的 devcheck 路径与 rcedit 检查同步更新。
- 按 D1–D4 取本地：L1 遥测移除、L9 外观与单行进度、L10 仅 Windows 交付、L8 图标 fail-fast。
- 静态门禁：`cargo xwin check --all-targets` 0 error、builder 51 个单测通过、`tsc --noEmit`、`rsbuild build`、devcheck（rust 层因缺 MSVC 跳过）通过。
