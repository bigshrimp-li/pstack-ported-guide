# agent-loop-core 移植版 pstack 全景交互详解

- **在线地址**：https://bigshrimp-li.github.io/pstack-ported-guide/
- **同步基线**：Cursor `pstack v0.15.51` + `pstack-claude v0.9.177`（全中文定制 + `X-TEST-01` + T3 Code 14 角色路由 + P0/P1 + 形式化验证三件套与 `go-runtime` 首例 `EffectUnknownRecovery.tla`）
- **内容覆盖**：9 份 Playbook（步骤 × 完整提示词双向高亮）、28 个 Skill（27 移植 + 1 项目级形式化验证首例）、25 项脚本与增量校验裁剪生成器、T3 路由矩阵与 24 条中文工程原则。
