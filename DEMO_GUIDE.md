# Live Demo 操作指南（GitOps：一個 push 驅動整條 pipeline）

目標效果：現場改一個檔案 → `git push` → GitHub Actions 自動跑 **Build → Test → Deploy** → 網站從「hello world」變成漂亮的「Welcome to Taiwan, PGI!」。

---

## A. 上台前先設定好（務必先做一次，不要現場才弄）

1. 在 GitHub 建一個 **public** repo，例如叫 `git-demo-pgi`。
2. 把這個資料夾裡的檔案放進去，第一次推上去（這時網站是 hello world）：
   ```bash
   git init
   git add .
   git commit -m "init: hello world"
   git branch -M main
   git remote add origin https://github.com/<你的帳號>/git-demo-pgi.git
   git push -u origin main
   ```
3. 到 repo 的 **Settings → Pages**，把 **Source** 設成 **GitHub Actions**。
4. 等第一次的 Actions 跑完（Build → Test → Deploy 三個都打勾），打開網址確認看到 **hello world**：
   `https://<你的帳號>.github.io/git-demo-pgi/`
5. 上台前先把兩個分頁開好：
   - 分頁 1：上面那個網站（顯示 hello world）
   - 分頁 2：repo 的 **Actions** 頁
   - 終端機：已經 `cd` 到 repo 資料夾

> ⚠️ GitHub Pages 第一次部署有時要等 1–2 分鐘，所以一定要事前跑過一次。

---

## B. 現場操作（配合投影片第 9 張）

1. 先給大家看分頁 1 的網站 —— 「現在它只是一個 hello world」。
2. 切到終端機，把漂亮版蓋過 index.html：
   ```bash
   cp welcome.html index.html
   ```
3. 接著就是大家剛學的三個指令：
   ```bash
   git add .
   git commit -m "feat: welcome PGI to Taiwan"
   git push
   ```
4. 立刻切到分頁 2（Actions），會看到一個新的 workflow 開始跑：
   **Build → Test → Deploy**，一格一格變綠勾。
5. 跑完後切回分頁 1，按重新整理 —— 網站變成 **「Welcome to Taiwan, PGI!」**。
6. 收尾台詞：「我沒有碰任何伺服器、沒有按任何部署按鈕。一個 `git push`，整條 pipeline 自己跑完。」

---

## C. 萬一 pipeline 太慢 / 網路出問題（Fallback）

- 直接在瀏覽器打開本機的 `welcome.html`，先給大家看成果。
- 台詞：「Pipeline 上台容易害羞，我直接給你看結果 —— 重點一樣：一個 push，整台機器自己動起來。」
- 真的卡住就用投影片第 9 張的流程圖講解，效果一樣。

---

## D. 小抄（現場只要記這幾行）

```bash
cp welcome.html index.html
git add .
git commit -m "feat: welcome PGI to Taiwan"
git push
# 然後切到 Actions 分頁看它跑
```
