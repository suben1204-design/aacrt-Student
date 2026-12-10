# 交接檔（handoff.md）

> 任何 Agent、任何電腦接手前**必讀**；收工時**必更新**。本檔只放交接必需的精簡資訊，詳細脈絡放 Obsidian（若有 L3）。

## ⏯️ 目前做到哪
1. **調整首頁會費減免附註位置（`index.html`）**：將「`※ 適用醫學影像相關學系在學學生志工`」移至「4. 學會專屬會費減免」同一行後方，維持原字級（`text-xs`）與強調色（`text-amber-700`）。
2. **完成報名異常排查（2026-12-10 上午）**：實測送出 `[測試] 系統檢查` 資料於 5 秒內成功寫入並回傳成功彈窗，確認網站前端與 Google Apps Script 第 7 版後端運作正常；個案失敗主因為手機 LINE 內建瀏覽器或機構內網阻擋 `script.google.com`。

## 🚦 目前狀態
- **本地雲端硬碟檔案已更新**（`index.html` 已修改完成）。
- **GitHub Pages 線上網站尚未更新**：因本次對話綁定舊工作區路徑，無法執行 `git` 指令，變更尚待 commit 與 push。

## ➡️ 下一步
1. 以正確專案路徑 `G:\我的雲端硬碟\100、AI\02、projects\AACRT-志工招募暨培訓(含學生)` 開新對話（或本機 PowerShell），執行 `git add index.html handoff.md`、`git commit` 與 `git push`，將 `index.html` 修改推上 GitHub Pages。
2. （可選）依昨日（12/09）整理之排班方案對照表決定是否調整方案選項，或為 `register.html` 加上 LINE / FB 內建瀏覽器提示。

## ⚠️ 注意事項
- 本專案 GitHub repo 為 **PUBLIC**，本地 `產出-成果層/`、`assets/images/deck_plates/`、`rdq/` 均未納入 Git 版控，僅於 Google 雲端硬碟同步保存。

## 🕐 最後更新
- 時間：2026-12-10 16:37
- 更新者：Antigravity
- Git push：❌ 未推（本次對話綁定舊工作區路徑，請於新對話執行 `git commit + push`）
