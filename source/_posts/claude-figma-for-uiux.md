---
title: 給 UI/UX 的 Claude × Figma 入門：從沒開過終端機開始
author: Alan Liu
tags:
  - Claude Code
  - AI
  - Figma
  - MCP
  - Design
categories:
  - Tool
date: 2026-12-11 10:00:00
---

在公司教 Claude 進階應用時，我最想拉進來的其實是 UI/UX 同仁。理由很簡單：指揮 Claude 最需要的兩件事 ——**把需求描述清楚、判斷做得好不好**—— 正好是設計師的本業。這篇帶完全沒碰過終端機的設計師，裝好環境、接上 Figma，然後用「說的」改設計稿。

<!-- more -->

> 這是「Claude 進階應用」系列的 UI/UX 篇。想看實際成果，可以先跳到 {% post_link claude-figma-case-study '實戰紀錄：5 句話把官網搬進 Figma' %}。

---

## 先講清楚：你負責判斷，它負責動手

透過 **Figma MCP**（讓 Claude 能登入並操作 Figma 的連接器），Claude Code 可以直接讀寫你的 Figma 檔案：建變數、做元件、排版面、加 hover。

| 適合交給 Claude | 還是要靠你 |
| --- | --- |
| 把網站或截圖轉成可編輯圖層 | 判斷版面好不好看 |
| 批次建立 Tokens、文字樣式、元件 | 品牌調性與細節手感 |
| 一句話改整份檔案（換主色、補 Mobile 版） | 決定什麼該改、什麼不該動 |

不用會寫程式，但**設計基本功一樣重要** —— 你說不清楚、看不出問題，它也做不好。

---

## Step 1：三步驟準備環境（只要做一次）

**打開終端機**：Windows 在開始選單搜尋「Terminal」；Mac 用 Spotlight 搜尋「終端機」。以下指令整行複製貼上，按 Enter。

**① 安裝 Claude Code**

```bash
# Windows（PowerShell）
irm https://claude.ai/install.ps1 | iex

# Mac
curl -fsSL https://claude.ai/install.sh | bash
```

**② 加入 Figma MCP**

```bash
claude mcp add --scope user --transport http figma https://mcp.figma.com/mcp
```

`--scope user` 不要漏掉：沒加的話，MCP 只在你當下所在的資料夾有效，換個資料夾就找不到 Figma。

**③ 建立工作資料夾、啟動並登入**

```bash
mkdir figma-lab
cd figma-lab
claude
```

第一次啟動會開瀏覽器登入 Claude（需要付費方案帳號）。進去之後輸入 `/mcp`，選 **figma** → 登入你的 Figma 帳號，看到 **connected** 就完成了。

---

## Step 2：看懂「它會先問你」

Claude 要修改東西之前，一定會停下來問你，畫面大概長這樣：

```text
● figma - use_figma（修改 Button 元件）
  Do you want to proceed?
  ❯ 1. Yes
    2. Yes, and don't ask again
    3. No, and tell Claude what to do differently
```

- **1**：這一次允許。
- **2**：同類動作之後都允許，熟悉後再用。
- **3 或按 Esc**：拒絕，並告訴它要怎麼改。看不懂它要做什麼時，選這個就對了，不會有任何損失。

---

## Step 3：三種用法，由淺入深

### ① 給網址：把網站搬進 Figma

```text
在我的 Figma 草稿建立新檔案，把 https://example.com 的首頁搬進去。
```

Claude 會擷取整個頁面，轉成可編輯的圖層。**請用自家網站或有授權的頁面**，別人的網站有版權問題。

### ② 給素材：截圖、Logo、文案

把圖片檔拖進終端機視窗，或貼上 Figma 連結：

```text
照 ref/landing.png 的排版，在這個 Figma 檔做一個版面，
用檔案裡現有的元件，文字先用假文。
```

### ③ 用說的：直接改設計

```text
把 color/brand/primary 變數改成 #2F6FB5，告訴我哪些元件跟著變了。
```

注意這裡改的是**變數**，不是直接改色碼。改變數，整份檔案會一起更新；直接換色碼，就失去設計系統的意義了。

---

## Step 4：好指令 = 目標 + 範圍 + 規格 + 限制

跟寫設計需求單一樣：

| 模糊 | 清楚 |
| --- | --- |
| 「幫我把首頁改好看一點」 | 「首頁 Hero 標題放大到 48px、改品牌紫；按鈕改成膠囊形。**其他區塊不要動。**」 |

最後那句「其他不要動」很重要，可以避免它順手改到別的地方。幾個小技巧：

- **指名對象**：在 Figma 對 Frame 按右鍵「複製連結」貼給它，比說「上面那塊」精準。
- **給數字**：「大一點」不如「48px」。
- **先問再改**：「先不要改，說說你打算怎麼做」，確認方向再動手。

---

## 改壞了怎麼辦？

- **Figma 版本歷史**：檔案 → 顯示版本歷史，回到改之前的版本。
- **先在練習檔上試**，不要一開始就拿正式稿或客戶稿。
- 它能改**你有權限改的所有檔案**，所以登入帳號的權限範圍要心裡有數。

---

## 新手必記的 8 個指令

| 輸入 | 用途 |
| --- | --- |
| `cd 資料夾名稱` | 進入資料夾 |
| `cd ..` | 回到上一層 |
| `dir`（Mac：`ls`） | 看資料夾裡有什麼 |
| `claude` | 啟動 Claude Code |
| `/mcp` | 查看、登入 MCP |
| `/clear` | 清空對話，換新任務 |
| `Esc` | 中斷 Claude 目前的動作 |
| `Shift + Tab` | 切換模式（先規劃、不動手） |

更多指令可以參考 {% post_link claude-code-commands 'Claude Code 常用指令教學' %}；想用 Claude 做 Illustrator 圖示，可以看 {% post_link claude-code-for-designers '給美編的 Claude Code 教學' %}。

---

## 結語

第一次打開終端機一定會怕，但真正要學的只有三步驟和八個指令。剩下的時間，你做的都是設計師最擅長的事：描述畫面、挑出問題、做出判斷。畫元件、建變數、補 Mobile 版這些「手很忙」的事，就交給 Claude。
