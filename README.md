# Corruption of Champions II — 台灣繁體中文在地化補丁 (`zh-TW` / `v0.9.16`)

> **⚠ 正版聲明 / Official Game Required**
> 本專案**僅提供純文字翻譯補丁（`.js`）與雙語詞表**，**不包含**遊戲主程式、執行檔、圖片、音效或任何玩法 MOD。
> 請務必透過 [Steam](https://store.steampowered.com/app/1292690/Corruption_of_Champions_II/) 或 [Fenoxo 官網](https://www.fenoxo.com/) 取得正版遊戲本體並支持原作者！
>
> *This repository contains **translation patches and localization tables only** — NO game executable, assets, media, or gameplay mods are included. Please purchase and support the official game by Fenoxo.*

---

## 版本與特色 / Overview

- **對應版本 / Target Version**：`v0.9.16`（Steam）
- **語言 / Language**：台灣繁體中文（`zh-TW`）
- **覆蓋範圍**：全遊戲 30 個劇情區域、外貌描述、專長（Perks）、技能（Powers）、介面頁籤與存檔清單顯示，共 **53,035 條不重複譯文**（約 37,696,718 字）。
- **純淨無 MOD / 100% Vanilla Safe**：
  - 不改任何遊戲數值、平衡、成就解鎖 ID（`steamAchievement`）與存檔結構（**不影響新舊存檔相容，隨時可還原英文版**）。
  - 所有 `.js` 均已通過 `node --check` 語法檢查與實機開機測試。

---

## 下載與安裝（給玩家）

請從右側 **Releases** 下載 **`CoC2_0.9.16_zh-TW_Patch.zip`** 並完整解壓縮：

### 方法一：一鍵自動備份安裝（推薦）
1. 先完全關閉遊戲，雙擊解壓後的 **`安裝繁中.bat`**。
2. 腳本會自動偵測 Steam 遊戲路徑（找不到時可將遊戲資料夾直接拖進視窗）、檢查版本是否為 `v0.9.16`、自動備份英文原檔到 `_backup_en_zhTW`，再套用繁中補丁。
3. 想退回英文版時，雙擊 **`還原英文.bat`**（或在 Steam 驗證遊戲檔案完整性）即可。

> *註：Windows 第一次執行從網路下載的 `.bat` 可能會跳出 SmartScreen 提示，點「其他資訊 → 仍要執行」即可；或改用下方方法二手動複製。*

### 方法二：手動覆蓋（不用執行腳本）
1. 先備份 `Corruption of Champions II\resources\app\` 內原本的 `.js` 檔。
2. 把解壓後 `patch\` 資料夾裡的 34 個 `.js` 全部複製覆蓋進 `resources\app\` 即可。

---

## 給開發者參考（For Developers / Fenoxo）

**Releases** 另提供 **`CoC2_0.9.16_zh-TW_i18n_for_dev.zip`**：
- 內含 31 個模組的純淨 `EN -> zh-TW` JSON 對照表（`i18n_en_tw/*.json` ＋ `summary.json`）與台灣用語詞表 `glossary_zh-TW.json`。
- 若未來官方導入多語系（i18n）架構，可直接參考或匯入。

---

## 致謝與聲明 / Credits

- **原作 / Original Game**：Fenoxo & the *Corruption of Champions II* development team.
- **上游簡中底稿 / Upstream Base**：本繁中版本基於 [SeaP1 的簡中漢化](https://github.com/SeaP1/Corruption-of-Champions-II-Chinese-Localization) 進行台灣用語在地化、大量誤譯審修、譯名統一與 `v0.9.16` 補譯與動態外貌修正。
- **在地化整理 / zh-TW Maintainer**：天竺鼠殯儀車車（以 AI Agent 輔助審修補譯）。
- **目前進度**：全遊戲 30 個劇情區已完成首輪覆蓋與審修，後續將持續依重要程度進行逐條英繁對讀精修。
