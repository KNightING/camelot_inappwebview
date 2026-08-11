# Tasks: 套件改名 zikzak_* → camelot_*

> plan.md 的 Open Questions Q1–Q5 全數已確認，可進 Phase 3。
> 範圍鐵則：`website/` 與 `scripts/` 完全排除（Q5），其餘一律改（Q4）。

## Phase A — 已知良好基準
- [ ] A1. 改名前先建置 `zikzak_inappwebview/example`（Android），確認目前可建置可執行
- [ ] A2. 記錄基準結果；若本來就不可建置，先停下回報，不得在壞掉的基準上改名

## Phase B — 套件目錄與 pubspec
- [ ] B1. `git mv` 9 個套件目錄（保留 git 歷史）
- [ ] B2. 各 `pubspec.yaml` 的 `name:` 與互相依賴宣告
- [ ] B3. example 專案的 pubspec 與 `import`
- [ ] B4. `flutter pub get` 全套件通過

## Phase C — 各平台原生層
- [ ] C1. Android：`build.gradle` 的 `namespace`
- [ ] C2. Android：Java package 宣告、import 與實體目錄搬移（依 Q2 決議的目標命名空間）
- [ ] C3. iOS / macOS：podspec 名稱與 plugin 註冊類別
- [ ] C4. Windows / Linux / Web：實作入口與註冊名稱

## Phase D — JS 全域物件名
- [ ] D1. 依 Q1 決議調整 `JAVASCRIPT_BRIDGE_NAME`：Android Java、iOS Swift、macOS Swift **三處各自宣告**皆需改（macOS 的宣告在 `FindInteractionJS.swift`，不在 `JavaScriptBridgeJS.swift`）
- [ ] D2. 確認 Dart 端與各平台端使用的名稱一致（不一致會靜默斷掉橋接）

## Phase D2 — 大小寫變體（依 Q4 決議）
- [ ] D3. `ZikZakSecurityManager` 類別名、檔名與 `InAppWebViewClient.java` 的 `import`／呼叫處
- [ ] D4. `ZikZakWebView.Security` logcat 標籤，並同步 `website/docs/security-features.md:250` 的除錯指令
- [ ] D5. 其餘 `ZikZak` / `Zikzak` / `ZIKZAK` 文案（**排除 `website/`、`scripts/`**）
- [ ] D6. 移除 `README.md:19-23` 的 ZikZak AI 贊助段落與 `assets/zikzak-ai.png`（不改名，見 Q4 執行細節）

## Phase E — 驗證
- [ ] E1. 全 repo 掃描確認無殘留 `zikzak`／`ZikZak`／`Zikzak`／`ZIKZAK`。**白名單**：`website/`、`scripts/`（Q5 排除）、`.kn-project/` 中指涉上游來源的 References
- [ ] E2. 重建 example 並與 A1 的基準比對
- [ ] E3. 實機執行 example，驗證 JS 橋接（`callHandler`）可用
- [ ] E4. `.kn-project/project.md` 的套件表與 JS 橋接名稱段落同步更新

## Phase F — 收尾
- [ ] F1. README / 文件內的套件名稱與安裝說明
- [ ] F2. 確認 `git log --follow` 在搬移後仍可追溯關鍵檔案歷史
