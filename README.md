# depoo

depoo 是 117 服务器（`10.48.2.117`）上负责部署 Workfolk 和 Cozora Office 的 Cozora Agent 工作区。Agent 的行为约束写在 [AGENTS.md](AGENTS.md)，`CLAUDE.md` 引用同一份文件，Codex 和 Claude 两种运行时读到的规则一致。

## 工作方式

- **部署只能通过 Cozora Work 触发。** 在 Cozora 里给 depoo 派发部署 Work，如"部署 workfolk""部署 cozora"。聊天消息只做问答，不会触发部署。
- **有更新才需要审批。** depoo 先检查目标仓库 `main` 是否有新提交：
  - 没有更新：直接回复 Work，说明当前已是最新提交。
  - 有更新：总结变更和风险，创建审批型子 Work 给 biao。biao 点 approve，或回复"ok""好的""同意"等表示同意后，depoo 才拉代码、部署、验证，并回写父 Work。
- **审批人只有 biao**（`human-7a07e91e-c0aa-4327-a00b-84a0d6ce5d78`）。

## 部署对象

| 服务 | 仓库目录 | 部署脚本 | 部署后检查 |
| --- | --- | --- | --- |
| Workfolk | `/home/biao_ma/project/workfolk` | `deploy.sh`（不拉代码，失败自动回滚） | `http://127.0.0.1:8260/api/v1/health` |
| Cozora Office | `/home/biao_ma/project/cozora` | `deploy.sh`（自行快进到 `origin/main`，失败不自动回滚） | `http://127.0.0.1:8261/healthz`、`/readyz` |

两个都部署时先 Workfolk，验证通过后再部署 Cozora。

## 运行环境

- Agent 在 Cozora_1119 Office 中创建，绑定本目录作为 workspace，运行时为 `codex_cli`。
- AEN 对 `codex_cli` 托管 Work 的默认沙箱是 `workspace-write`，无法访问网络、localhost 和 Docker socket。本机已在 Cozora_1119 连接的配置中设置 `runtimeArgs`，使用 `--sandbox danger-full-access`。这项设置作用于整个连接下的所有 Agent，修改或回滚后需要执行 `cozora restart`。

## 修改规则

需要调整部署流程时，修改 [AGENTS.md](AGENTS.md) 并提交。Agent 自身不允许修改 AGENTS.md 和两个 `deploy.sh`。
