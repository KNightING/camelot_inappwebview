<!-- SPECKIT START -->
For additional context about technologies to be used, project structure,
shell commands, and other important information, read the current plan
<!-- SPECKIT END -->

## Governance

本 repo 的所有程式碼變更（含一行改動、純註解、純格式）一律走
`kn:project:precision-workflow-manager` 技能的 Precision Workflow（Phase 0–5），
治理文件位於 `.kn-project/`：

- `.kn-project/project.md` — 架構總覽與保留鐵則
- `.kn-project/plans/` — 進行中的計畫（`- Status:` 為生命週期單一正本）
- `.kn-project/archive/` — 已歸檔計畫
- `.kn-project/wiki/` — 由 `kn:project:wikification` 技能維護

程式碼撰寫另需遵守 `kn:project:code-style` 技能。

**本 repo 不發佈至 pub.dev**，使用端一律以 `git:` + `path:` 依賴引用。
