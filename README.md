# pi-extensions（YMS-QC 私有）

精简为纯粹的 **pi 运行时扩展装载仓**（源码来源见 [SOURCES.md](./SOURCES.md)）。
跨 Harness 通用行为宪章、Skills、Personas 与模型档位已抽离至 L4 [`YMS-QC/agent-brain`](https://github.com/YMS-QC/agent-brain)；原 `memory/` 快照因混含 L3 客户项目记忆已于 2026-12-06 移出（本机运行态 `~/.pi/agent/pi-hermes-memory/` 不受影响）。

## 结构

```
packages/stack/     收纳的第三方扩展（已打补丁，pi 直接装载本区）
  pi-hermes-memory/
packages/           pi 专属自有扩展（agents / config / model-config）
```

settings.json 唯一 git pin：`git:github.com/YMS-QC/pi-extensions@main`（root package.json
的 pi manifest 只列 stack 区入口，源码直载零构建）。

## 日常操作

| 操作 | 命令 |
|---|---|
| 同步上游（subtree pull，无需 fork 仓） | `./update-vendors.sh` → `pi update --extensions` |
| 给收纳包打补丁 | 直接改 `packages/stack/<pkg>/`，提交推送，`pi update --extensions` |
| 部署自有资产 | `./deploy.sh` |
| 新收纳一个第三方包 | `git subtree add --prefix=packages/stack/<pkg> <上游URL> <分支>`，并在 SOURCES.md 登记 |
