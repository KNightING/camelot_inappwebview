<!-- REMINDER: Relative Paths Only! No file:///c:/... -->
# Plan: 2608111504 - WebView 軟鍵盤避讓內建化

- Created: 2026-08-11
- Issue: N/A（未建立）
- Branch: 未建立
- Status: Cancelled（已移轉至他 repo）
- Completed: 2026-08-11 — 於本 repo 終止

> [!IMPORTANT]
> **本計畫已移轉至 `KNightING/flutter_inappwebview`。** 基底改為與 `pichillilorenzo` 上游零分歧的
> mirror，不再以本 zikzak fork 為基礎。
>
> 下方的 `## Architecture` 一節（兩個執行者互打、Chromium `ScrollFocusedEditableIntoView` 的實測位移量）
> **與基底無關，仍然有效**，已蒸餾移轉至新 repo 的計畫，不需重新調查。
>
> `## Impact Files` 的路徑與 `## Open Questions` 的 Q5（改名）**已失效**：新基底的命名空間為
> `com.pichillilorenzo.flutter_inappwebview_android`，且不改名。新 repo 的 `InputAwareWebView`
> 是 `public class`（非 final），掛 insets 監聽比本 fork 更直接。

## Goals

把「軟鍵盤彈出時讓焦點輸入框露出」這件事收進套件，使用端（模板／App）不再需要自行處理。

具體要消滅的是使用端目前被迫做的四件事：宣告 `Scaffold.resizeToAvoidBottomInset: false`、自行平移 WebView widget、以 viewport meta 壓抑瀏覽器行為、以及自建一條 JS→原生的焦點位置回報橋接。

## Architecture

### 問題的本質（實測結論，非推論）

WebView 內的軟鍵盤避讓有**兩個互相打架的執行者**：

1. **Flutter 層**——`Scaffold` 依 `viewInsets` 縮小 WebView。縮小會讓 WebView 逐幀重排整頁，是掉幀主因。
2. **Chromium 層**——WebView 收到 IME 插邊後自行執行 `ScrollFocusedEditableIntoView`，平移 visual viewport。

使用端關掉第 1 項後，第 2 項仍在，且**它平移的量幾乎正好等於使用端自行平移 widget 的量**（實測兩組：位移 64.6 → 平移 57；位移 120.6 → 平移 113，固定差 7.6），造成位移加倍後再歸零的抖動。`interactive-widget=overlays-content` 只擋掉 Chromium 縮 layout viewport，擋不掉這條平移。

Chromium 那段實作在 Android System WebView 內，無法修改；但**它的觸發前提是 WebView 這個 View 收得到 IME 插邊**——那是套件層可以攔截的。

### 方案

在 Android 的 WebView 上攔截 window insets，把 IME 那一段消耗掉，Chromium 即不會自行避讓；讓位改由套件以已知的鍵盤高度完成，成為單一執行者。

避讓量需要「焦點元素位置」，該資訊只有 DOM 有，故套件需自備一段注入腳本回報，不再由使用端各自搭橋。

新增的跨平台設定沿既有路徑：`platform_interface` 宣告 → `_android` 解析 → app-facing 透傳。

## Cross-Repo Scope

| Repo | 職責 | 相依順序 |
| :--- | :--- | :--- |
| `camelot_inappwebview`（本 repo） | 提供避讓能力與設定項；契約提供方 | **先**——設定項與行為可被驗證後，使用端才能接 |
| `sld-digital-lwd/upcc-middle-app` | 換用本套件、移除使用端自建的避讓機制 | 後 |

對應計畫：App 端的歸屬（P8 迭代 或 新計畫）尚待決議，見 Open Questions Q1。

## Impact Files

### 既有

- `zikzak_inappwebview_android/android/src/main/java/wtf/zikzak/zikzak_inappwebview_android/webview/in_app_webview/InputAwareWebView.java:25` — `extends WebView`，是掛 insets 監聽最自然的位置（`InAppWebView` 為 `final`，不宜再往下塞）。
- `zikzak_inappwebview_android/android/src/main/java/wtf/zikzak/zikzak_inappwebview_android/webview/in_app_webview/InAppWebView.java:124` — `final class InAppWebView`，設定套用與注入腳本的掛載點。
- `zikzak_inappwebview_android/android/src/main/java/wtf/zikzak/zikzak_inappwebview_android/webview/in_app_webview/InAppWebViewSettings.java:24` — Android 端設定解析，新設定項在此落地。
- `zikzak_inappwebview_android/android/src/main/java/wtf/zikzak/zikzak_inappwebview_android/webview/in_app_webview/FlutterWebView.java:31` — `implements PlatformWebView`，若避讓需在 PlatformView 層平移則動此處。
- `zikzak_inappwebview_platform_interface/lib/src/in_app_webview/in_app_webview_settings.dart` — 跨平台設定宣告處（另有同名 `.g.dart` 產生檔需一併更新）。

### 新增

- `zikzak_inappwebview_android/.../plugin_scripts_js/`（檔名待定）`(new)` — 回報焦點元素位置的注入腳本；套件既有的注入腳本皆放於此目錄。

### 佐證備註

全 repo **不存在**任何 `onApplyWindowInsets` / `setOnApplyWindowInsetsListener` 處理（唯一的 `WindowInsets` 使用在 `zikzak_inappwebview_android/.../Util.java:280`，用途是取顯示尺寸）。IME 插邊目前是直接穿透到 WebView 的——這是本計畫要填的缺口。

## Open Questions / 待確認事項

### Q1. App 端的計畫歸屬 — 影響：跨 repo 命名對齊
App 端要移除的東西（`_KeyboardShift`、`keyboardFocus` 橋接、`overlays-content`）**只存在於 P8 分支**，不在 `main`。

- [ ] A. 視為 P8 的迭代四（建議）：留在 `fix/2608061146-p8-portrait-ux` 疊加。代價是兩 repo 的計畫 ID 與分支名不一致，偏離 Rule 19 的共用命名慣例（本計畫已於 Cross-Repo Scope 揭露）。
- [ ] B. 先把 P8 合併進 main 再開新計畫：命名可對齊，但 P8 尚有 5 項未完成任務（D3/D4 實機、F17b/F18b、F10），現在歸檔並不適當。

狀態：⏳ 待確認

### Q2. 避讓的執行位置 — 影響：架構與 API 形狀
攔下 IME 插邊之後，實際的位移由誰做？

- [ ] A. 套件內部完成整套（建議）：套件自行平移 PlatformView 或內部捲動，使用端零程式碼。符合本計畫「使用端不再負責」的目標。
- [ ] B. 套件只攔插邊並把鍵盤高度暴露給使用端，位移仍由使用端做。範圍小，但沒有真正解決「使用端要重造」的問題。

狀態：⏳ 待確認

### Q3. 新設定項的名稱與預設值 — 影響：使用端 API
- [ ] A. `keyboardAvoidance`，預設**開啟**（建議）：內建行為即為期望行為，使用端不必知道它存在。
- [ ] B. 預設**關閉**：對既有使用者零行為變更，但每個專案都要自己打開。

狀態：⏳ 待確認

### Q4. 平台範圍 — 影響：工作量
- [ ] A. 本次只做 Android（建議）：問題與證據皆來自 Android；iOS 的 WKWebView 行為不同，需另行調查。
- [ ] B. Android + iOS 一起做。

狀態：⏳ 待確認

### Q5. 套件改名 `zikzak_*` → `camelot_*` — 影響：全 repo
狀態：✅ 已確認——拆為獨立計畫且**排在本計畫之前**執行，見
`.kn-project/plans/2608111525-rename-packages-to-camelot/`。本計畫的所有路徑與識別字
屆時皆以改名後的名稱為準。

## Key Decisions

- **改名拆為獨立計畫並先行**（來源：Q5）。理由：使用端換用本 fork 時必須同步改依賴、
  import 與 JS 全域名，改名若排在後面就得遷移兩次；且機械式大範圍改名與行為變更混在
  同一份計畫會讓驗證無法歸因。
- **本計畫暫緩啟動**，待 `2608111525-rename-packages-to-camelot` 完成後再進 Phase 3。

## Git Completion Policy

Commit 前逐項請示（Rule 17）。任務完成前將以 `git rebase main` 後 `git push --force-with-lease --force-if-includes` 更新遠端工作分支——此動作會**重寫遠端歷史**。

## References

- 上游 fork 來源：`https://github.com/arrrrny/zikzak_inappwebview`
- 使用端的實測紀錄：`sld-digital-lwd/upcc-middle-app` 的 `.kn-project/plans/2608061146-p8-portrait-ux/plan.md`「迭代三」
