# 参与 Kirara

Kirara 是通用安装程序与打包工具链，仓库基于 [YuehaiTeam/kachina-installer](https://github.com/YuehaiTeam/kachina-installer) 的源码快照加本地修改。欢迎通过 Issue 反馈问题和建议，也欢迎提交 Pull Request。

## 反馈问题

- 通过 [Issue 表单](https://github.com/bainian-gudu/Kirara/issues/new/choose) 提交，并按模板填写版本、环境、复现步骤和日志。
- 提交前先搜索已有 Issue，并确认使用的是[最新版本](https://github.com/bainian-gudu/Kirara/releases/latest)。
- 请勿在 Issue、日志或 PR 中粘贴密码、令牌、CDK、私钥、签名文件内容或完整凭据。
- 安全问题不要公开披露，请按 [SECURITY.md](SECURITY.md) 报告。

## 提交 PR

1. 从 `main` 创建分支，一个 PR 只做一件事。
2. 先阅读 [UPSTREAM.md](UPSTREAM.md) 和 [LOCAL_PATCHES.md](LOCAL_PATCHES.md)。仓库不是上游的纯净快照，上游同步与本地修改需要区分清楚。
3. 运行快速体检：`pwsh tools/devcheck/devcheck.ps1`。完整构建与测试见 [README](README.md) 和 [docs/README.md](docs/README.md)。
4. 在 PR 模板中写清行为变化、验证结果和实际限制。

### 上游同步

- 上游同步使用普通合并：`git fetch upstream && git merge upstream/main`。
- 冲突处理与本地修改清单记录在 [LOCAL_PATCHES.md](LOCAL_PATCHES.md) 和 `docs/upstream-sync-plan-*.md`；同步后要更新 `LOCAL_PATCHES.md`。
- 上游项目名、链接与来源说明保持不变，见 [UPSTREAM.md](UPSTREAM.md)。

### 本地修改

- 本地修改必须登记在 [LOCAL_PATCHES.md](LOCAL_PATCHES.md)。
- 保持「无遥测」：不得恢复 Sentry 或使用统计等上游遥测代码。
- 已发布版本的配置字段、协议、注册表值、卸载数据等变化要考虑兼容，并在 PR 中说明影响。

### 文档

仓库文档遵循 [docs/AGENTS.md](docs/AGENTS.md) 的文档标准：全库使用简体中文，写现状不写历史，一个事实一个家。

### 提交信息

提交标题使用中文，准确概括本次修改的主要目的；提交正文必填，每条说明单独成行并以 `-` 开头，说明行为变化、验证结果和实际限制（没有实际限制时省略）。

可以在本地设置提交模板：

```powershell
git config commit.template .gitmessage
```

之后 `git commit` 会自动带出模板。提交信息中不得写入密码、令牌、私钥、签名文件内容或完整凭据。

## 许可

本仓库自己维护的部分按 [LICENSE](LICENSE) 的 MIT 授权；来自上游的源码快照版权归原作者，上游仓库未声明许可证，按原样保存并注明出处（见 [UPSTREAM.md](UPSTREAM.md)）。
