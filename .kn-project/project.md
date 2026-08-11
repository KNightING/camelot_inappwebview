<!-- REMINDER: Relative Paths Only! No file:///c:/... -->
# camelot_inappwebview

> [!WARNING]
> **本 repo 已於 2026-08-11 停止作為開發基底。** 後續工作移至 `KNightING/flutter_inappwebview`
> ——該 repo 與 `pichillilorenzo/flutter_inappwebview` 上游 master 零分歧（`17527cae5`），
> 平台基準更新（AGP 8.13.1 vs 本 repo 8.5.2）、保留 CocoaPods podspec（本 repo 已移除）、
> 且 JS 橋接名為執行期可設定。套件名維持 `flutter_inappwebview_*`，使用端零遷移。
>
> 本 repo 獨有而需移植過去的：Windows virtual host mappings、`ZikZakSecurityManager`、
> macOS popup window 修正。終止經過見
> `.kn-project/plans/2608111525-rename-packages-to-camelot/plan.md`。

`flutter_inappwebview` 的 fork（上游為社群維護的 `zikzak_inappwebview`），供 KNightING 自有專案以 **git 依賴**方式使用，**不發佈至 pub.dev**。

fork 的目的不是追隨上游功能，而是**把使用端反覆重造的原生行為收進套件**——最先處理的是軟鍵盤避讓：那件事需要同時掌握「鍵盤高度」與「WebView 的原生視圖」，兩者都只有套件層拿得到，放在模板或 App 層必然重複實作且互相打架。

## Architecture

Federated plugin，一份 app-facing 套件 + 各平台實作 + 共用介面：

| 套件 | 職責 |
| :--- | :--- |
| `zikzak_inappwebview` | app-facing 入口，使用端只依賴這一個 |
| `zikzak_inappwebview_platform_interface` | 平台無關的介面與設定物件（`InAppWebViewSettings` 等） |
| `zikzak_inappwebview_android` | Android 實作（Java，命名空間 `wtf.zikzak.zikzak_inappwebview_android`） |
| `zikzak_inappwebview_ios` / `_macos` / `_windows` / `_linux` / `_web` | 其餘平台實作 |
| `zikzak_inappwebview_internal_annotations` | 程式碼產生用註記 |

新增一個跨平台設定的路徑固定為：`platform_interface` 宣告 → 各平台實作解析 → app-facing 套件透傳。

### Android 的 WebView 層次

`FlutterWebView`（PlatformView）→ `InAppWebView`（`final class`）→ `InputAwareWebView` → `android.webkit.WebView`。

### JS 橋接名稱

注入於網頁的全域物件名由 `JavaScriptBridgeJS.JAVASCRIPT_BRIDGE_NAME` 決定，現值為 `zikzak_inappwebview`（**非** `flutter_inappwebview`）。使用端的 `window.<name>.callHandler(...)` 必須跟著這個值。

## 保留鐵則

- **不發佈 pub.dev**：使用端一律以 `git:` + `path:` 依賴引用。
- **上游同步成本**：任何大範圍的機械式改名（套件名、命名空間）都會讓日後與上游對齊變成大規模衝突，需個別評估而非順手為之。
