<!-- REMINDER: Relative Paths Only! No file:///c:/... -->
# Plan: 2608111525 - 套件改名 zikzak_* → camelot_*

- Created: 2026-08-11
- Issue: KNightING/camelot_inappwebview#1（已以 not planned 關閉）
- Branch: `feature/2608111525-rename-packages-to-camelot`（已刪除，未含任何程式碼變更）
- Status: Cancelled（不執行）
- Completed: 2026-08-11 — 未執行而終止

> [!IMPORTANT]
> **本計畫不執行。** 基底已改為 `KNightING/flutter_inappwebview`（與 `pichillilorenzo/flutter_inappwebview`
> 上游 master 零分歧，同為 `17527cae5`），套件名維持 `flutter_inappwebview_*`，使用端的
> `import` 與 JS 全域名皆無需變更——改名的整個論證前提（避免使用端遷移兩次）因此消失。
> 詳細比對見下方「終止理由」。
>
> 註：`Cancelled` 不在治理規範的 Status 列舉（`Planning` / `In Progress` / `Awaiting Archive`）
> 之內。此處刻意使用它，因為「未執行而終止」與「已完成待歸檔」是不同的事實，用後者表述會失真。

## 終止理由（2026-08-11 實測比對）

以本 fork 在左、`flutter_inappwebview` 在右：

| 項目 | camelot（zikzak fork） | flutter_inappwebview |
| :--- | :--- | :--- |
| 與上游分歧 | 大幅改寫 | **零分歧** |
| AGP | 8.5.2 | 8.13.1 |
| `compileSdk` | 硬寫 36 | `flutter.compileSdkVersion` |
| CocoaPods | **無 podspec** | podspec 與 `Package.swift` 並存 |
| `JAVASCRIPT_BRIDGE_NAME` | 寫死 `final`，macOS 宣告誤置於 `FindInteractionJS.swift` | 執行期可設定，三平台位置一致 |

本計畫 Phase 0 查出的「三處分散、macOS 容易漏改」問題，是 zikzak fork 自己造成的迴歸，上游沒有。
軟鍵盤避讓所需的 `InputAwareWebView` / `InAppWebView` / `InAppWebViewSettings` 錨點在上游完全相同，
工作可直接移植，無任何損失。

## Goals

把 fork 內 9 個套件的名稱、命名空間與識別字由 `zikzak_*` 改為 `camelot_*`，與同組織的 `camelot-nuxt-layer` 命名一致。

排在功能開發之前的理由是**避免使用端遷移兩次**：使用端換用本 fork 時必須同步改動依賴宣告、`import`，以及注入於網頁的全域物件名；若改名排在後面，這些遷移會做第二遍。

本計畫**只做改名，不夾帶任何行為變更**——混在一起會讓「壞掉是誰造成的」無法分辨。

## Architecture

改名的作用面有四層，逐層都需處理：

1. **套件目錄與 pubspec 名稱**——9 個套件目錄 + 各自的 `pubspec.yaml` `name:` 與彼此的相依宣告。
2. **Java 命名空間與目錄結構**——`wtf.zikzak.zikzak_inappwebview_android` 的 package 宣告、`import`，以及對應的實體目錄 `android/src/main/java/wtf/zikzak/...`；另有 `build.gradle` 的 `namespace`。
3. **各平台的 plugin 註冊與 channel 名稱**——iOS/macOS 的 podspec 與 Swift/ObjC 類別、Windows/Linux/Web 的實作入口。
4. **注入網頁的 JS 全域物件名**——由 `JAVASCRIPT_BRIDGE_NAME` 決定，現值 `zikzak_inappwebview`。這一層直接決定使用端網頁程式碼要不要改，見 Open Questions Q1。

此外還有**第五層：大小寫變體**（`ZikZak` / `Zikzak` / `ZIKZAK`）。這一層不是文件用字而已——`ZikZakSecurityManager` 是真實的 Java 類別與檔名，見 Impact Files。只做小寫替換會留下這一批，見 Open Questions Q4。

執行方式為**腳本化批次替換 + 逐層驗證**，不逐檔手改：規模為 1238 個路徑、749 個檔案內含 `zikzak`，小寫出現 3841 處、大小寫變體另有 88 處（`ZikZak` 49 / `Zikzak` 25 / `ZIKZAK` 14）。手改必然遺漏。驗證以「套件自帶 example 專案可建置並執行」為準，且**改名前先跑一次建置取得已知良好基準**——否則無法分辨失敗來自改名還是本來就壞。

### Phase 0 實測基準（2026-08-11）

- `main` 與 `origin/main` 同步（分歧 0/0），最新 commit `a792da5`。
- Flutter 3.44.8 stable / Dart 3.12.2、Java 22.0.2、實機 `M4AIB763K212ZBA` 已連線 — A1 基準建置的環境齊備。
- Java 22 對 AGP 的相容性未驗證；若 A1 建置因此失敗，屬「基準本來就壞」，依 A2 停下回報，不得在此基礎上改名。

### 已知代價（不是待決項，是要記住的事實）

改名後與上游 `arrrrny/zikzak_inappwebview` 的任何同步都會變成大規模衝突。這是採用本方案的既定成本，`project.md` 的保留鐵則已記載。

## Cross-Repo Scope

| Repo | 職責 | 相依順序 |
| :--- | :--- | :--- |
| `camelot_inappwebview`（本 repo） | 完成改名並保持可建置 | **先** |
| `sld-digital-lwd/upcc-middle-app` | 換用改名後的套件（依賴宣告、import、JS 全域名） | 後——且**不在本計畫範圍**，另行規劃 |

本計畫不含使用端的任何改動；使用端的換用與軟鍵盤避讓另有計畫（見 References）。

## Impact Files

規模使逐檔列舉失去意義（1238 個路徑、3929 處內容）。以下按**類別**列出，每類附實際錨點作為佐證：

### 既有 — 套件目錄與相依宣告
- `zikzak_inappwebview/pubspec.yaml`、`zikzak_inappwebview_android/pubspec.yaml`、`zikzak_inappwebview_platform_interface/pubspec.yaml`、`zikzak_inappwebview_ios/pubspec.yaml`、`zikzak_inappwebview_macos/pubspec.yaml`、`zikzak_inappwebview_windows/pubspec.yaml`、`zikzak_inappwebview_linux/pubspec.yaml`、`zikzak_inappwebview_web/pubspec.yaml`、`zikzak_inappwebview_internal_annotations/pubspec.yaml` — 套件名稱與互相依賴（共 9 個，另有 example 專案的 pubspec）。

### 既有 — Java 命名空間
- `zikzak_inappwebview_android/android/build.gradle` — Android `namespace`。
- `zikzak_inappwebview_android/android/src/main/java/wtf/zikzak/zikzak_inappwebview_android/webview/JavaScriptBridgeInterface.java:1` — `package wtf.zikzak.zikzak_inappwebview_android.webview;`，代表整棵目錄樹的 package 宣告與 import 皆需改。

### 既有 — JS 全域物件名（**三處各自宣告**，非單一處）
- `zikzak_inappwebview_android/android/src/main/java/wtf/zikzak/zikzak_inappwebview_android/plugin_scripts_js/JavaScriptBridgeJS.java:7` — `JAVASCRIPT_BRIDGE_NAME = "zikzak_inappwebview"`，另有 10 個以上檔案引用該常數（`ContentBlockerHandler`、`InterceptAjaxRequestJS`、`PluginScriptsUtil` 等）。
- `zikzak_inappwebview_ios/ios/zikzak_inappwebview_ios/Sources/zikzak_inappwebview_ios/PluginScriptsJS/JavaScriptBridgeJS.swift:10` — iOS 自帶一份 `let JAVASCRIPT_BRIDGE_NAME`，被 `InAppWebView.swift`、`FindInteractionController.swift`、`WebMessageListener.swift`、多支 `PluginScriptsJS/*.swift` 引用。
- `zikzak_inappwebview_macos/macos/zikzak_inappwebview_macos/Sources/zikzak_inappwebview_macos/FindInteractionJS.swift:3` — macOS 的宣告落在 `FindInteractionJS.swift`（**不是** `JavaScriptBridgeJS.swift`），批次替換若只掃檔名會漏掉。

三份宣告彼此獨立，任一漏改都會讓該平台的 `window.<name>` 與其他平台不一致——這正是 D2 要擋的「靜默斷掉橋接」。

### 既有 — 大小寫變體（Q4 的佐證）
- `zikzak_inappwebview_android/.../security/ZikZakSecurityManager.java:29` — `public class ZikZakSecurityManager`，檔名亦同；由 `webview/in_app_webview/InAppWebViewClient.java:53` `import`、`:126`／`:1109` 呼叫。**這是類別名，不是文案**，小寫替換碰不到它。
- `zikzak_inappwebview_android/.../SecurityLogger.java:19` — `TAG = "ZikZakWebView.Security"`，logcat 標籤，`website/docs/security-features.md:250` 的除錯指令依賴此字串。
- `scripts/push_to_master.sh:17`、`scripts/revert_publish_changes.sh:13` — `ZIKZAK` 全大寫，僅為 echo 文案。
- `website/docusaurus.config.ts:6`、`README.md:3` — 站台標題與品牌敘述，另含上游贊助方 `ZikZak AI`（`README.md:19-23`）與 `assets/zikzak-ai.png`，屬**第三方品牌**，見 Q4 選項。

### 既有 — 治理文件
- `.kn-project/project.md` — 套件表與 JS 橋接名稱段落需同步更新。

### 新增
- 無（本計畫不新增功能檔案）。

## Open Questions / 待確認事項

### Q1. 注入網頁的 JS 全域物件名要用什麼 — 影響：所有使用端的網頁程式碼
`JAVASCRIPT_BRIDGE_NAME` 與 Dart 套件名**互相獨立**，可各自決定。使用端網頁讀的是 `window.<這個名字>.callHandler(...)`。

- [x] A. `camelot_inappwebview`：與套件名一致，對外識別清楚。代價是使用端網頁必須改，且未來每個新使用端都要知道這件事。
- [ ] B. 維持 `zikzak_inappwebview`：改名不完整，名稱與套件不一致，日後容易誤判。
- [ ] C. 改回 `flutter_inappwebview`：使用端網頁零改動，但與套件名不一致，且與真正的 `flutter_inappwebview` 同名時會衝突。

狀態：✅ 已確認

### Q2. Java 命名空間的目標名稱 — 影響：Android 目錄結構
現值 `wtf.zikzak.zikzak_inappwebview_android`。

- [x] A. `github.knighting.camelot_inappwebview_android`：反映實際維護者。目錄結構整棵重置為 `android/src/main/java/github/knighting/camelot_inappwebview_android/`。
- [ ] B. `wtf.zikzak.camelot_inappwebview_android`：只改後段，搬移量較小但前段仍是上游識別。

狀態：✅ 已確認

### Q3. 是否同時改 repo 名稱 — 影響：使用端的 git 依賴 URL
repo 現名已是 `camelot_inappwebview`，與目標一致。

- [x] A. 不改
- [ ] B. 一併調整

狀態：✅ 已確認

### Q4. 大小寫變體與第三方品牌怎麼處理 — 影響：替換腳本的正確性
Phase 0 掃出 88 處大小寫變體，且其中**含真實識別字**（`ZikZakSecurityManager` 類別與檔名、`ZikZakWebView.Security` logcat 標籤），非純文案。同時 `README.md:19-23` 與 `assets/zikzak-ai.png` 指的是上游**贊助方 ZikZak AI**，那是第三方品牌，不是本套件名稱。

- [ ] A. 識別字改、第三方品牌留：`ZikZakSecurityManager` → `CamelotSecurityManager`（含檔名與 `import`）、`ZikZakWebView.Security` → `CamelotWebView.Security`、`ZIKZAK` 腳本文案 → `CAMELOT`；`README.md` 的 ZikZak AI 贊助段落與 `zikzak-ai.png` **原樣保留**（改掉等於竄改他人品牌歸屬）。代價：E1 的「無殘留 zikzak」掃描需明列此白名單。
- [x] B. 全部改掉，包含贊助方敘述。掃描乾淨，但抹除上游贊助歸屬。
- [ ] C. 只改識別字，所有文案（含 `website/`、`scripts/` 的 echo）都不動。工作量最小，但 UI 與文件仍顯示 ZikZak。

狀態：✅ 已確認

**執行細節（B 的落地方式）**：`README.md:19-23` 的贊助段落與 `assets/zikzak-ai.png` 採**移除**而非改名。理由：本 fork 並無名為 Camelot AI 的贊助方，把「Sponsored by ZikZak AI」改寫成 Camelot 會產生一句不實陳述；移除同樣達成「repo 內無 ZikZak」且不捏造歸屬。其餘識別字（`ZikZakSecurityManager`、`ZikZakWebView.Security`）照 A 選項所述改名。

### Q5. `website/` 與 `scripts/` 是否納入本次範圍 — 影響：工作量與驗證邊界
`website/` 是上游的 Docusaurus 文件站，`scripts/` 是上游的 pub.dev 發佈輔助腳本（本 repo 依保留鐵則**不發佈 pub.dev**）。兩者都不影響套件可建置性。

- [ ] A. 本次只改 `website/` 與 `scripts/` 中會誤導的套件名稱，不重寫內容：維持 E1 掃描可通過，又不把文件重寫混進改名計畫。
- [x] B. 完全排除，列入 E1 白名單，另開計畫處理。
- [ ] C. 一併重寫為 camelot 的文件站。範圍明顯超出「只做改名」。

狀態：✅ 已確認

**與 Q4 的交集（排除優先）**：Q4 選了「全部改掉」、Q5 選了「website/ 與 scripts/ 完全排除」，兩者在這兩個目錄上衝突。**以 Q5 的排除為準**——`website/` 與 `scripts/` 內的所有 `zikzak` 字樣一律不動並列入 E1 白名單；Q4 的「全部改掉」只作用於這兩個目錄**以外**的範圍（含根目錄 `README.md` 與 `assets/`）。

**已知技術債（不在本計畫修）**：`website/docs/security-features.md:250` 的除錯指令引用 `adb logcat -s ZikZakWebView.Security`；D4 改掉該 logcat 標籤後，這行文件會過期。因 `website/` 已排除，本次不動，留待文件站的後續計畫一併處理。

## Key Decisions

- **改名排在功能開發之前**（來源：使用者於 Phase 2 指定 Q5 為優先）。理由：使用端換用本 fork 時必須同步改依賴、import 與 JS 全域名；改名若排在後面，這些遷移會做第二遍。
- **改名與功能拆為兩份計畫**（來源：Phase 2 討論）。理由：機械式大範圍改名與行為變更混在同一份計畫，會讓驗證無法歸因。
- **JS 全域物件名改為 `camelot_inappwebview`**（來源：Q1）。理由：與套件名一致、對外識別清楚；承擔使用端網頁需同步修改的成本。
- **Java 命名空間改為 `github.knighting.camelot_inappwebview_*`**（來源：Q2）。理由：反映實際維護者；Android 目錄樹整棵重置為 `java/github/knighting/...`。
- **repo 名稱不變**（來源：Q3）。現名已是 `camelot_inappwebview`，使用端的 git 依賴 URL 不受影響。
- **大小寫變體全部改掉**（來源：Q4）。理由：`ZikZakSecurityManager` 是真實類別與檔名、`ZikZakWebView.Security` 是 logcat 標籤，留著會讓 E1 的「無殘留」判準失去意義。贊助方段落採**移除**而非改名，避免捏造不存在的贊助關係。
- **`website/` 與 `scripts/` 完全排除**（來源：Q5）。理由：兩者皆不影響套件可建置性（本 repo 依保留鐵則不發佈 pub.dev，`scripts/` 的發佈輔助本就用不到），納入只會讓改名的 diff 混入文件重寫而難以歸因。與 Q4 衝突時以此排除為準。
- **Phase 0 佐證修正**（來源：本次 Code Evidence Scan）。原計畫記載的「2872 處內容」與「`JAVASCRIPT_BRIDGE_NAME` 單一宣告」皆與實際不符，已更正為 3929 處、三份獨立宣告（Android/iOS/macOS）。macOS 那份位於 `FindInteractionJS.swift` 而非 `JavaScriptBridgeJS.swift`，是批次替換最容易漏掉的一處。

## Git Completion Policy

Commit 前逐項請示（Rule 17）。任務完成前將以 `git rebase main` 後 `git push --force-with-lease --force-if-includes` 更新遠端工作分支——此動作會**重寫遠端歷史**。

## References

- 後續計畫：`.kn-project/plans/2608111504-webview-keyboard-avoidance/`（軟鍵盤避讓內建化，待本計畫完成後執行）
- 上游來源：`https://github.com/arrrrny/zikzak_inappwebview`
