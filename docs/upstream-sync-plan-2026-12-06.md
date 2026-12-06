# 上游同步方案：upstream/main f2a5184 → 8225490

> 状态：**阶段 0–3 已执行（本地 sync 分支，未推送、未合并）**
> 生成时间：2026-12-06 ｜ 依据：本地 main 4a5a057（tag v1.1.0）、upstream/main 8225490
> 上一次同步方案：[upstream-sync-plan-2026-11-22.md](./upstream-sync-plan-2026-11-22.md)

## 0. 结论摘要

| 项 | 结论 |
| --- | --- |
| 同步方式 | **正向合并**（sync 分支上 git merge --no-ff upstream/main），不 rebase、不重演迁移 |
| 上游新增 | 20 个提交、80 个文件，+7,586 / −4,433；上游自 0.5.1 后仍未发新 tag |
| 冲突规模 | 实测 14 个未合并路径、34 个冲突块（11 个内容冲突 + 1 个 add/add + 2 个 modify/delete） |
| 冲突集中处 | web/layout.css(8)、Cargo.lock(5)、web/App.tsx(4)、.github/workflows/build.yml(4)、native/session/run.rs(3) |
| 结构大事 | 上游把 builder 拆成独立 workspace member（native/builder → builder/），并用 editpe 取代 rcedit；本地 194 行 pack.rs 补丁必须整体迁到 builder/src/pack.rs |
| 需要拍板 | 4 个：① 前端外观主线；② Running 页是否恢复逐文件进度；③ 交付/CI 是否跟上游引入 linux + sfx；④ 图标缺失是否保持本地 fail-fast |
| 建议版本 | 合并后发 v1.2.0（含动态切片、下载重写、builder 独立 crate）；最终以发版口径为准 |

## 1. 现状事实（已实测）

### 1.1 仓库与基线

| 项 | 值 |
| --- | --- |
| 仓库 | /home/tushanhonghong/workspace/Kirara |
| origin | git@github.com:bainian-gudu/Kirara.git（默认分支 main） |
| upstream | https://github.com/YuehaiTeam/kachina-installer.git |
| 本地 main | 4a5a057bece7abfad2a0b54742ee7036300ea914（tag v1.1.0，与 origin/main 一致） |
| upstream/main | 822549016b51c2ceccba8e62902231bfff3b1e09（2026-12-01） |
| merge-base | f2a5184773094a7d11e0a00177969a7839e98401（上次同步点） |
| 分叉计数 | git rev-list --left-right --count main...upstream/main → 46 20（左侧包含上次合并历史） |
| 上游最新 tag | 仍是 0.5.1（ae461aa9）；本次 20 个提交均为未发版 main 头 |
| 当前工作区 | clean；当前检出 sync/upstream-f2a5184（c4ede80），与 main 无差异，执行时先切回 main |

### 1.2 环境约束

- WSL 不能直连 GitHub（curl 超时）；必须按命令注入代理三件套：
  export https_proxy=http://127.0.0.1:7897 http_proxy=http://127.0.0.1:7897 all_proxy=http://127.0.0.1:7897
  实测代理下 github.com 返回 200。不要把代理写进 git config。
- WSL 可跑 builder 的 Linux 单测与前端构建；Windows 目标 cargo check 仍走 cargo-xwin，Windows 安装/升级行为矩阵只能交给 CI。
- workspace-write 在本机 9P 工作区不可用，本会话使用 danger-full-access。

### 1.3 冲突试算方法（已执行）

~~~
git fetch upstream --tags --prune
git merge-tree --write-tree --messages main upstream/main
# 另在 /tmp 的临时 worktree 里实跑 git merge --no-ff --no-commit upstream/main
# 统计 git diff --name-only --diff-filter=U 与冲突标记块
~~~

试算结果：14 个未合并路径、34 个冲突块；临时 worktree 已清理，仓库未留下改动。

## 2. 上游这 20 个提交做了什么（按主题归并）

| 主题 | 代表提交 | 内容 | 与本地补丁的关系 |
| --- | --- | --- | --- |
| A. 动态切片与 builder 拆分 | afd6ad5、d904a05、37c71bb、8225490 | dfs2 #range、data_split_hint、builder split/extent sources；builder 拆成独立 crate 以便 Linux 构建；pack/split 校验 installer head 一致性；editpe 取代 rcedit | **直接撞 L2/L8/L13**：native/builder/pack.rs 的协议内联、图片/图标配置、未识别键点名要迁到 builder/src/pack.rs；vendor/rcedit-rs 可退役 |
| B. 下载/安装引擎重写 | 4904ca8、5a8a47b、09b8868、b0b9ae0、e9e8163、403dbbb、139dbb5、12f1344、f911bd8 | wait-for-network 慢速截止、1+N 分片重试、dfs2 delete 状态、删 DecodeFailure/StreamHealth/FailedChunk、hybrid base 进度、EOF stall、patch 短包重试、测试精简 | 与 L4/L9 在 native/session/run.rs、native/fs.rs 有语义交叉；下载核心文件本身本地未改，但回归面最大 |
| C. UI / Mica / 主题 | 8cee226、8565aed、e7b8538、4f32630 | 合并下载进度流式展示、Mica 布局、SVG currentColor、Win11 无边框阴影、文本主题自动 zstd 压缩 | **直接撞 L9**：web/App.tsx、web/layout.css、web/screens/Running.tsx；决定 D1/D2 |
| D. 插件与 userDataPath | 753431c | 非 GitHub 主机强制 plugin-github；更新时不再跳过 userDataPath 文件 | 与 L3 的旧名兼容、session/plugin.rs、source.rs 相关，需逐条核对 |
| E. CI / Linux / sfx | 49456a | Release 增加 kachina-sfx.exe 与 kachina-builder-linux；新增 linux-test job 与 linux-smoke | **直接撞 L5/L10**：本地只交付 kirara-builder.exe + SHA256SUMS.txt；决定 D3 |
| F. 文档与测试 | f911bd8、f683fd6、12f1344、139dbb5 | 文档/注释清理、dfs2 sliced E2E 断言、测试复用 custom_range_server | tests/dfs2.mjs、tests/server.mjs、tests/prepare.mjs 取上游，本地 p6/dump 用例保留 |

## 3. 本地补丁影响矩阵（L1–L13）

| 编号 | 本地改动 | 本次上游撞点 | 处置 |
| --- | --- | --- | --- |
| L1 遥测移除 | 删 Sentry / Breadcrumb / 77.cocogoat 使用统计 | native/session/run.rs 新增 txn.timed；native/session/ui.rs 的 send_ev_insight；build.yml 的 Sentry upload | 保持删除：txn 拆成平铺调用；ui.rs 保留本地 PromptHub、删 send_ev_insight；CI 不恢复 Sentry |
| L2 用户协议内联 | agreementFile/Format/Title 打包期内联、安全渲染、接受门槛 | native/builder/pack.rs 被拆到 builder/src/pack.rs | **整体迁移** resolve_agreement/take_pack_file/config_relative_path 及两个单测到新 pack.rs，并适配新 PackConfig |
| L3 改名兼容 | legacyExeNames/legacyUninstallNames/legacyProgramFilesPaths/extraUninstall* | native/session/run.rs 的 prepare_process 改为带 ui/version 参数；host/native.rs 导入表 | 保留本地旧名扫描与静默结束；给 prepare_process 补 ui/_version 参数保持调用兼容；导入表保留 ID_AGREEMENT |
| L4 安全阀 | 卸载清单越界、%TEMP% 白名单、跨用户重放、重解析点拦截、下载后验签、静默结束占用进程 | native/fs.rs 大改（网络流重写）；session/run.rs 进程处理改写 | 逐条核对：fs.rs 的 has_reparse_point 守卫仍在 create_staged_file 路径上；run.rs 保留本地静默结束语义 |
| L5 标准构建目标 | x86_64-pc-windows-msvc、去 -Z build-std/rust-src/win7 ctor patch | Cargo.toml 新增 workspace、build.yml 新增 linux job | 保留本地目标与依赖选择；Cargo.toml 采纳 workspace 结构；linux job 是否引入见 D3 |
| L6 H3 = quinn + rustls | 替换 msquic 为 quinn/rustls/h3-quinn | 本次上游未改 h3.rs；Cargo.toml 的 msquic patch 段会因 workspace 冲突再次出现 | 保留本地 quinn；合并 Cargo.toml 时不要恢复 [patch.crates-io] |
| L7 zip 去 fork | crates.io zip 9 + name_raw() | Cargo.toml workspace 与 builder 依赖拆分 | 保留 zip 9；确认 builder 不使用 zip |
| L8 左栏图与图标配置化 | imageFile/iconFile、内置 left.webp | native/builder/pack.rs → builder/src/pack.rs；上游图标缺失改为警告继续 | 迁移 take_pack_file/PACK_ONLY_KEYS 到新 pack.rs；是否保留 fail-fast 见 D4 |
| L9 界面与进度页 | 复刻 v0.5.2 外观、固定 520×250、进度页只显示总体字节量与速度 | web/App.tsx、layout.css、Running.tsx 大面积上游重排 | 见 D1/D2；以上游新结构为骨架，重贴本地协议/左栏图/固定尺寸/单行进度 |
| L10 交付形态 | kirara-builder.exe + SHA256SUMS.txt，Release contents:write，无 Sentry | build.yml 增加 kachina-builder-linux、kachina-sfx.exe、linux-test | 保留本地交付；是否跟随上游资产见 D3 |
| L11 devcheck 快速门禁 | 七层体检 + 17 个自检用例 | builder 路径迁移；rcedit vendor 检查失效 | 同步改 Common/Layers/Generate/SelfTest/README：native/builder/* → builder/src/*；删除/替换 rcedit 相关检查与自检用例 |
| L12 P6 端到端重演 | p6-e2e、dump-offline-install | tests/prepare.mjs 新增 split 步骤；runInstaller 签名已在上次修好 | 保留本地用例；tests/prepare 取上游并保留本地路径；P6 在 CI 跑 |
| L13 未识别配置键点名 | native/utils/config_keys.rs + pack.rs 的 unknown_config_keys | builder/src/utils/mod.rs 需重新挂 config_keys 路径；builder/src/pack.rs 不存在该函数 | 在 builder/src/utils/mod.rs 增加 #[path = "../../../native/utils/config_keys.rs"]；迁移 PACK_ONLY_KEYS/unknown_config_keys 及单测 |

**退役项**

- vendor/rcedit-rs：上游 builder 改用 editpe，rcedit 在本地只被 native/builder/{pack,replace_bin}.rs 使用，迁移后不再需要；从 Cargo.toml、devcheck 与 LOCAL_PATCHES/MIGRATION_LEDGER 中注销（目录可保留一个版本周期再删）。
- native/builder/ 目录：除待迁移的两个冲突文件外，其余文件已在上游改名为 builder/src/*；合并后必须删除 orphan，避免两份实现并存。

**上游带来的新能力（本次应保留）**

- dfs2 动态切片（#range=、data_split_hint、extent sources）与 builder split 子命令。
- 下载器慢速截止、1+N 分片重试、hybrid base 进度等稳定性改进。
- 文本主题自动 zstd 压缩（pack 侧）与 Mica/主题加载修复。

## 4. 需要你拍板的决策

### D1 · 前端外观主线：保留本地 L9 外观，还是全量跟随上游 Mica？

| | 方案 A（建议）保留本地 L9 外观 | 方案 B 跟随上游 Mica |
| --- | --- | --- |
| 冲突处理 | 以本地 App/layout.css 为骨架，只吸收上游 themeCssReady 与新增功能元素 | 以上游 App/layout.css 为骨架，重做本地协议弹窗/左栏图/固定尺寸 |
| 风险 | 上游新的 Mica 视觉细节（阴影、布局间距）不会全部体现 | 本地已交付外观回归，520×250 固定窗口可能被上游布局撑破 |
| 工作量 | 中（layout.css 8 个冲突块） | 大（等同重做本地外观层） |

**建议 A**：本地外观是既有产品决策（L9），不应为了同步把已交付视觉推倒重来。

### D2 · Running 页逐文件进度：保留单行总体，还是采纳上游 active-files？

- 方案 A（建议）：保留本地“只显示总体字节量与速度”，忽略上游 progress.files；固定窗口最稳。
- 方案 B：采纳上游 displayFileName/statusLines/active-files 两行明细，需同时改 Running.tsx 与 layout.css 的进度区高度，并重新验收 520×250。

**建议 A**，理由与 D1 相同：本地进度页的“不撑高窗口”是专门修过的行为（L9）。

### D3 · 交付与 CI 范围：只出 Windows builder，还是跟上游出 linux + sfx？

- 方案 A（建议）：只保留 kirara-builder.exe + SHA256SUMS.txt；build.yml 不引入 zig/cargo-zigbuild/linux-test/kachina-sfx.exe，减少 CI 与供应链面。
- 方案 B：跟上游引入 kachina-builder-linux 与 kachina-sfx.exe（需改名 kirara-sfx.exe 并按本地发版口径验证），CI 增加 Linux 交叉编译与 smoke。
- 说明：builder crate 的 Linux 兼容代码仍会随合并进入源码，只是不发布、不跑 Linux job。

**建议 A**：下游 HoYoEnhance 只取 kirara-builder.exe，新增资产没有消费方。

### D4 · 图标文件缺失：本地 fail-fast，还是上游警告继续？

- 方案 A（建议）：保留 L8 的 fail-fast（--icon/iconFile 指向不存在文件直接报错）。
- 方案 B：跟随上游 warning 并沿用 base 图标（打包不失败）。

**建议 A**：下游配置里点名图标却静默不生效比打包失败更难排查，本地已有明确契约。

## 5. 执行步骤（分阶段，每阶段有门禁）

> 全程在 WSL 内执行；联网命令先注入代理三件套。阶段 0–3 只在 sync 分支上做，不推送、不动 main。

### 阶段 0 · 准备（可回退）

~~~
cd /home/tushanhonghong/workspace/Kirara
export https_proxy=http://127.0.0.1:7897 http_proxy=http://127.0.0.1:7897 all_proxy=http://127.0.0.1:7897

git switch main
git status -sb
git bundle create ../Kirara-before-upstream-sync-20261206.bundle --all
git tag -a pre-upstream-sync-20261206 -m "同步上游 8225490 之前的本地 main 快照" main
git switch -c sync/upstream-8225490 main
git rev-parse upstream/main
~~~

**门禁**：工作区干净；bundle 存在且大于 3 MB；tag 指向 main；当前分支为 sync/upstream-8225490。

### 阶段 1 · 先合并、后修（一次性产生冲突清单）

~~~
git merge --no-ff --no-commit upstream/main
git status --short | grep -E '^(UU|AA|DU|UD|AU|UA|DD)' | wc -l   # 期望 14
~~~

**门禁**：未合并路径 = 14；若数量变化，说明 upstream/main 又动了，重跑第 1.3 节的试算并更新本方案。

### 阶段 2 · 按“低风险 → 高风险”顺序收冲突

1. **.gitattributes**：取本地 * text=auto eol=lf，追加上游 *.sh text eol=lf（并集）。
2. **锁文件**：Cargo.lock 不动手工合并；等 Cargo.toml 与 builder/Cargo.toml 定稿后重新生成（cargo metadata / cargo generate-lockfile），再提交。
3. **Cargo.toml**：采纳上游 [workspace] members = ["builder"]、[workspace.package] version、version.workspace = true；保留本地依赖选择（zip 9、quinn/rustls、chksum-md5、vendor 规则除外）；删除 rcedit path 依赖；删除 [[bin]] kachina-builder；合入上游 [dev-dependencies]（clap/hdiff-sys/tokio test-util）。
4. **builder 拆分**：把 native/builder/* 的本地改动迁到 builder/src/*：
   - builder/src/pack.rs：迁 resolve_agreement、take_pack_file、config_relative_path、PACK_ONLY_KEYS、unknown_config_keys 及两个单测；适配新 PackConfig 与 prepare_theme_bytes（配置里的 imageFile 也要走同一压缩逻辑）。
   - builder/src/utils/mod.rs：增加 #[path = "../../../native/utils/config_keys.rs"] pub mod config_keys;
   - builder/src/cli/mod.rs：保留 image/icon 参数注释；
   - 删除 native/builder/pack.rs 与 native/builder/utils/mod.rs 两个 orphan；
   - 更新 build.ps1、scripts/merge-release-bundle.mjs、tools/devcheck 的路径假设。
5. **package.json**：保留本地 test:dump-offline-install / test:p6-e2e 与 build 脚本；合入上游 test:online-install-dfs2-split-hint / test:online-install-extent；test:all 两边的并集。
6. **build.yml**：保留本地 target x86_64-pc-windows-msvc、kirara-builder.exe 改名、Checksums、去 Sentry；按 D3 决定是否吸收 linux-test/zig 与 sfx 资产；补上游的 installer-log artifact 步骤（无冲突且便于排障）。
7. **README.md**：以本地品牌与 windowTitle 示例为准，合入上游新增的 theme/图标说明（zstd 文本主题、可选图标/左栏图）。
8. **native/session/run.rs**：三处冲突按以下规则：
   - scan_local 保留本地多传 project 的签名，去掉 txn.timed 包装；
   - install_files 去掉 txn.timed，但采纳上游 Dfs2SessionStatus 与 cleanup_dfs2(source_ctx, status)；
   - prepare_process 保留本地“按当前名+历史名、只结束安装目录内实例、不询问”的语义，补上上游新增的 ui / _version 参数，调用点按新签名调整。
9. **native/session/ui.rs**：保留本地 PromptHub（协议/确认框），删除上游 send_ev_insight 与 77.cocogoat 上报。
10. **native/host/native.rs**：导入表保留本地 ID_AGREEMENT，其余取上游。
11. **web/**：按 D1/D2 收 App.tsx、layout.css、Running.tsx；优先合入上游 themeCssReady（CSS 主题加载完成再显示）与必要的 status-line 结构，再贴本地协议弹窗、leftArt、固定尺寸。
12. **docs/locales**：上游 docs/notes 取上游；本地协议相关 locale 键保留；README 之外的品牌字样全文搜索一遍。
13. **全库搜索 native/builder**：build.ps1、scripts、tools/devcheck、LOCAL_PATCHES、MIGRATION_LEDGER、vendor/rcedit-rs 全部改到 builder/src 或注销。

**门禁**：git diff --name-only --diff-filter=U 为空；git diff --check 无冲突标记；grep -R '^<<<<<<<' 为空。

### 阶段 3 · 静态门禁（WSL 内）

~~~
cargo metadata --format-version 1 > /dev/null
cargo fmt --all -- --check            # 仓库历来有格式差异，非阻断，记录即可
cargo check --all-targets --target x86_64-pc-windows-msvc
cargo test -p kachina-builder         # 上游已支持 Linux，WSL 可直接跑
pnpm i --frozen-lockfile
pnpm build                            # rsbuild + cargo build + merge-release-bundle
pwsh -File tools/devcheck/devcheck.ps1 -Layer vendor,gen,rust,logic,front,ci
~~~

**门禁**：cargo check 0 error；builder 单测通过；pnpm build 产出 kirara-builder.exe 且拼接体大于裸 builder；devcheck 全绿；tsc 无新增错误。

### 阶段 4 · 提交与 CI 全绿

1. 分主题提交（建议 8–12 个）：chore(sync) 锁文件 / refactor(builder) workspace 迁移 / feat(dfs2) 动态切片 / refactor(download) 引擎重写 / fix(security) 安全阀重贴 / chore(web) 外观 / docs(sync) 台账。
2. 推送 sync/upstream-8225490 → 开 PR（**需要你明确说“推”**）。
3. 等 Build（Windows 矩阵）、Devcheck、P6 E2E 全绿；若引入 linux-test 再等 Linux smoke。
4. 手工验收：WebView2 渲染、UAC 提权、OneDrive 重定向、占用进程静默结束、协议弹窗与手动勾选、左栏图/图标、520×250 固定窗口不撑高、split 包安装。

### 阶段 5 · 合并与发布

~~~
# PR 以 --merge 合并，保留上游 20 个提交历史（不 squash）
# 更新 UPSTREAM.md：最后同步 = 8225490（2026-12-01），2026-12-06 合并
# 更新 LOCAL_PATCHES.md：L2/L8/L13 落点改 builder/src/pack.rs；L11 路径更新；rcedit 注销
# 更新 MIGRATION_LEDGER.md：新增“上游 8225490 同步”小节与 rcedit 退役记录
~~~

发布口径：版本号按仓库现行规则；建议 tag v1.2.0，Release 资产仍为 kirara-builder.exe + SHA256SUMS.txt（若 D3 选 B 再加 kirara-sfx.exe / linux）。发布后在下游 HoYoEnhance 跑一次真实构建（自动取 latest Release 的 builder）验收。

### 阶段 6 · 回退

| 场景 | 回退动作 |
| --- | --- |
| 阶段 2 中途放弃 | git merge --abort（或 git reset --hard pre-upstream-sync-20261206） |
| 已提交但 CI 不过 | git switch main && git branch -D sync/upstream-8225490 |
| 已发布后发现问题 | 从 pre-upstream-sync-20261206 重发补丁版 tag |

## 6. 逐文件冲突处置表（14 条）

| 路径 | 冲突类型 | 冲突块 | 取值 |
| --- | --- | --- | --- |
| web/layout.css | 内容 | 8 | 本地 L9 外观为骨架，吸收上游新增元素样式 |
| Cargo.lock | 内容 | 5 | 重新生成 |
| web/App.tsx | 内容 | 4 | 上游 themeCssReady + 本地协议/leftArt/固定尺寸 |
| .github/workflows/build.yml | 内容 | 4 | 本地品牌/目标/交付 + 上游无冲突排障步骤（D3 决定 linux） |
| native/session/run.rs | 内容 | 3 | 本地静默结束/旧名 + 上游 dfs2 状态与签名 |
| web/screens/Running.tsx | 内容 | 2 | 按 D2 决策 |
| README.md | 内容 | 2 | 本地品牌 + 上游新功能说明 |
| Cargo.toml | 内容 | 2 | workspace 结构 + 本地依赖选择，删 rcedit |
| package.json | 内容 | 1 | 本地脚本 + 上游新 dfs2 脚本 |
| native/session/ui.rs | 内容 | 1 | 保留 PromptHub，删 send_ev_insight |
| native/host/native.rs | 内容 | 1 | 保留 ID_AGREEMENT 导入 |
| .gitattributes | add/add | 1 | 并集 |
| native/builder/pack.rs | modify/delete | 0 | 迁移到 builder/src/pack.rs 后删除旧文件 |
| native/builder/utils/mod.rs | modify/delete | 0 | 迁移 config_keys 挂载后删除旧文件 |

## 7. 自动合并但必须复核的文件

| 文件 | 原因 | 复核点 |
| --- | --- | --- |
| native/fs.rs | 本地 8 行重解析点守卫；上游重写网络流与 staged file | has_reparse_point 仍在 create_staged_file 路径上 |
| native/session/commands.rs、plan.rs、state.rs | L3/L4/L9 语义散落；上游下载/安装重构 | 旧名清理、越界拦截、进度状态不退化 |
| native/ipc/mod.rs、native/utils/code.rs、native/utils/error.rs、native/main.rs | L1 删除 Sentry/Breadcrumb/event id | 不出现 sentry 模块与 Breadcrumb 枚举 |
| native/host/bridge.rs、mod.rs、window.rs | 本地 TaskDialog/协议；上游 Mica 窗口改动 | 协议按钮、窗口尺寸、主题加载 |
| tests/prepare.mjs | 上游新增 split 步骤；本地 builder 路径 | builderPath 指向 tools/kirara-builder.exe，split 可执行 |
| web/state.ts、web/screens/Ready.tsx | 本地 agreement/leftArt | 协议勾选门槛与左栏图仍生效 |
| native/ipc/download.rs、native/ipc/install_file.rs、native/session/download_plan.rs、native/session/source.rs | 上游核心重写，本地未改 | 依赖 CI 行为矩阵 + P6 E2E + dfs2 用例覆盖 |

## 8. 风险登记

| 风险 | 影响 | 缓解 |
| --- | --- | --- |
| builder 拆分时漏迁 L2/L8/L13 | 打包出的安装器没有协议正文、左栏图或图标，且拼错键静默失效 | devcheck gen 层按函数名抽取；pack 单测随代码迁入 builder crate；p6 E2E 验收 |
| 前端外观冲突处理不当 | 520×250 窗口被撑高、按钮重叠、协议弹窗透底 | D1/D2 先定；按本地固定尺寸验收清单逐项点 |
| 下载引擎重写引入行为回归 | 在线安装/更新/断网重试路径不稳定 | 上游 20 个提交自带测试重构；CI 15 项矩阵 + dfs2 sliced + P6 E2E 全绿才算过 |
| Sentry/统计回潮 | 隐私契约破裂 | devcheck vendor 层自动扫描；合并后 grep sentry/77.cocogoat 为空 |
| build.yml 与本地目标冲突 | CI 找不到产物或把 linux 路径当 Windows 路径 | 按 D3 选择；保留 target x86_64-pc-windows-msvc 的路径引用 |
| rcedit vendor 退役不彻底 | devcheck 仍要求 vendor 依赖，CI 直接红 | 阶段 2 第 13 步统一注销，devcheck 自检同步删 |
| WSL 网络/代理 | cargo 拉 editpe git 依赖、pnpm 安装失败 | 代理三件套按命令注入；Cargo.lock 已生成后尽量离线 |
| 锁文件冲突手工合并 | 依赖树不一致、构建漂移 | 只重生成，不手工编辑 Cargo.lock |

## 9. 需要你确认的事项

1. **执行范围**：只要这份方案，还是让我开始跑阶段 0–3（本地合并 + 静态门禁，全部在 sync/upstream-8225490 分支上，不推送、不动 main）？
2. **D1**：前端外观保留本地 L9（建议），还是全量跟随上游 Mica？
3. **D2**：Running 页保留单行总体（建议），还是采纳上游 active-files 两行明细？
4. **D3**：交付只保留 Windows kirara-builder.exe（建议），还是跟上游增加 linux builder / kirara-sfx.exe？
5. **D4**：图标缺失保留本地 fail-fast（建议），还是跟随上游 warning 继续？
6. **推送与 PR**：阶段 4 的推送/开 PR 需要你单独一句“推”。

## 10. 执行记录（待执行）

| 阶段 | 结果 |
| --- | --- |
| 0 准备 | 已完成：bundle 4.8 MB、tag `pre-upstream-sync-20261206`、分支 `sync/upstream-8225490` |
| 1 合并 | 已完成：14 个未合并路径、34 个冲突块，与试算一致 |
| 2 收冲突 | 已完成：builder 拆 workspace、L2/L8/L13 迁到 `builder/src/pack.rs`、L1/L3/L4/L9 语义重贴、devcheck 路径与 rcedit 检查更新 |
| 3 静态门禁 | 已完成：`cargo xwin check --all-targets` 0 error；builder 51 个单测通过；`tsc --noEmit` 与 `rsbuild build` 通过；devcheck vendor/gen/logic/front/ci 通过、rust 因缺 MSVC 跳过；release 构建并拼接出 6.5 MB bundle |
| 4 CI / PR | 未执行（等待明确推送指令） |
| 5 合并 / 发布 | 未执行 |
