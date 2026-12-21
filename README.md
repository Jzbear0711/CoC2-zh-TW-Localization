# Corruption of Champions II — 台灣繁體中文補丁 (`zh-TW` / `v0.9.16`)

> **⚠ 正版聲明 / Official Game Required**
> 本專案**僅提供純文字翻譯補丁與雙語詞表**，**不包含**遊戲主程式、圖片、音效或任何玩法 MOD。
> 請務必透過 [Steam](https://store.steampowered.com/app/1292690/Corruption_of_Champions_II/) 或 [Fenoxo 官網](https://www.fenoxo.com/) 取得正版遊戲並支持原作者。
>
> *This repository contains **translation patches and localization tables only** — NO game executable, assets, media, or gameplay mods are included. Please purchase and support the official game by Fenoxo.*

---

## 版本與特色

- **對應版本**：`v0.9.16`（Steam）
- **語言**：台灣繁體中文（`zh-TW`）
- **翻譯範圍**：全遊戲 30 個劇情區域、外貌描述、技能、專長與遊戲介面。
- **純淨無 MOD**：只改文字，不動遊戲數值、平衡、成就與存檔，隨時都能還原英文版。

---

## 下載與安裝（給玩家）

請從右側 **Releases** 下載 **`CoC2_0.9.16_zh-TW_Patch.zip`** 並完整解壓縮：

### 方法一：一鍵自動備份安裝（推薦）
1. 先完全關閉遊戲，雙擊解壓後的 **`安裝繁中.bat`**。
2. 腳本會自動找 Steam 遊戲路徑（找不到時把遊戲資料夾拖進視窗即可）、確認版本為 `v0.9.16`、自動備份原版英文，再套用補丁。
3. 想還原英文版時，雙擊 **`還原英文.bat`**（或在 Steam 驗證遊戲檔案完整性）即可。

> *註：Windows 第一次執行網路下載的 `.bat` 可能會跳出提醒，點「其他資訊 → 仍要執行」即可；或改用下方手動覆蓋。*

### 方法二：手動覆蓋
1. 先備份 `Corruption of Champions II\resources\app\` 內原本的 `.js` 檔。
2. 把解壓後 `patch\` 資料夾裡的檔案全部複製覆蓋進 `resources\app\` 即可。

---

## 翻譯進度與完檢標準

本專案的 `TW XX%` 進度代表「嚴格完檢」比例：每一區都必須走完 **英繁逐條對讀 → 抽區檢查 → 多輪清掃 → 整區複核** 才算達標。

- **首輪中文化**：全遊戲 30 個劇情區與常用介面皆已完成，並統一常見譯名與台灣用字。
- **一般劇情潤飾**：任務日誌與 7 個主要區域（同伴、山麓、冬城、森林、山谷、狐狸洞、荒廢驛堡）的一般劇情已完成潤飾。
- **嚴格完檢進度**：目前 **`TW 15%`**（已完成介面按鈕、外貌、`Hawkethorne 3/6`、`Companions 3/5`，其餘區域持續推進中）。
- **問題回報與協作**：若遊玩時遇到異常、錯字或想一起參與校對，歡迎到 **Issues** 回報 Bug，或至 **Discussions** 討論與認領校對區域。

### 近期更新紀錄
- **2026-12-21**：修復睡覺後升級無法加點問題；統一性轉角色與跨區角色／地名譯名（如布林特／布琳妮、貝爾溫／溫妮、阿斯蓋爾／阿斯雅、凱絲、凱希婭、柯蘇克／柯茜、嘉西蘭、帆葬群島、霍恩高地、犬脊農場等）；清理 27 個區域路人與魔物劇情的簡體引號、異體字、兒化音與舊譯；修正外貌頁面生硬詞句並重譯山麓丘陵 17 段長場景。
- **2026-12-20**：修復公開包開機卡讀取問題，補回介面與外貌漏掉的中文顯示；潤飾任務日誌與 7 個主要區域的一般劇情；補齊驛堡狀態面板殘英並統一常用譯名與台灣用字。

---

## 給開發者參考（For Developers / Fenoxo）

**Releases** 另提供 **`CoC2_0.9.16_zh-TW_i18n_for_dev.zip`**，內含各模組的 `EN -> zh-TW` 對照 JSON 與詞表 `glossary_zh-TW.json`，供官方未來若導入多語系架構時參考。

---

## 致謝 / Credits

- **原作**：Fenoxo & the *Corruption of Champions II* development team.
- **簡中底稿來源**：基於 [SeaP1 的簡中漢化](https://github.com/SeaP1/Corruption-of-Champions-II-Chinese-Localization) 進行台灣用語在地化、誤譯修正、譯名統一與 `v0.9.16` 補譯。
- **繁中整理**：天竺鼠殯儀車車（以 AI 輔助審修補譯）。
