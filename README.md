# 分隊任務助手 Squadronista（繁體中文伺服器 / Dalamud API 13）

在分隊任務視窗旁顯示建議編隊：選好任務後，插件會計算哪四位成員、需要多少次訓練，才能達到任務要求的能力值。

任務名稱、訓練名稱與成員名稱直接讀取遊戲資料，會跟隨繁體中文用戶端顯示；插件介面文字亦為繁體中文。

## 下載

- 發行頁：<https://github.com/pollyhaei-ai/reSquadronista/releases>
- 請下載最新版本的 `Squadronista-api13-tw-*.zip`。

## 安裝

1. 下載並解壓縮插件壓縮檔。
2. 將解壓後的 `Squadronista` 資料夾放入開發插件資料夾：
   - 共用設定：`%AppData%\FFXIVSimpleLauncher\Dalamud\Config\devPlugins\`
   - 使用帳號專屬設定檔時：`%AppData%\FFXIVSimpleLauncher\Profiles\<設定檔 ID>\Dalamud\devPlugins\`
3. 進入遊戲，在開發插件清單中啟用「分隊任務助手 Squadronista」。
4. 輸入 `/squad` 或 `/squadronista` 可手動開啟或關閉視窗。

## 使用方法

1. 先開啟分隊成員名單，讓插件讀取成員與能力值。
2. 再開啟分隊任務視窗並選擇任務。
3. 建議編隊會顯示在任務視窗旁，包括預估成功率、建議成員、所需訓練與最終能力值。

## 注意事項

- 本版本只適用於繁體中文伺服器的 Dalamud API 13，請勿安裝到國際服的官方 Dalamud API 14。
- 成功率為插件依能力值差距作出的估算，派出前請核對畫面上的任務名稱與能力值，再決定是否採用建議編隊。
- 若開發插件檢查出現 OpenMainUi 相關警告，可以忽略；本插件以 `/squad` 指令開啟視窗。

## 來源

基於 Liza 的 [VeraNala/Squadronista](https://github.com/VeraNala/Squadronista)，本版本調整為繁體中文伺服器使用的 Dalamud API 13 / .NET 9，並將介面改為繁體中文。任務求解方式維持上游設計。

上游專案未附 LICENSE，本倉庫不另外添加或宣稱任何授權。
