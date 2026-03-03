# Allen Wong 個人網站

## 🚀 完整部署教學（零基礎友善版）

---

## 第一步：安裝必要工具

### 1. 安裝 Node.js
- 前往 https://nodejs.org/
- 下載「LTS」版本（綠色按鈕）
- 一路點「Next」安裝完成

### 2. 安裝 Git
- 前往 https://git-scm.com/
- 下載安裝（Windows 使用者一路按 Next 即可）

---

## 第二步：把網站放到 GitHub

### 1. 建立 GitHub 帳號
- 前往 https://github.com/
- 點「Sign up」免費註冊

### 2. 建立新 Repository
- 登入後點右上角「+」→「New repository」
- Repository name 輸入：`allen-portfolio`
- 選「Public」
- 點「Create repository」

### 3. 上傳你的網站檔案
打開終端機（Terminal / 命令提示字元），輸入以下指令：

```bash
# 進入你解壓縮的資料夾
cd allen-portfolio

# 初始化 git
git init

# 加入所有檔案
git add .

# 第一次提交
git commit -m "Initial commit"

# 連結你的 GitHub（把 YOUR_USERNAME 換成你的 GitHub 帳號名稱）
git remote add origin https://github.com/YOUR_USERNAME/allen-portfolio.git

# 推送上去
git push -u origin main
```

---

## 第三步：部署到 Vercel（免費）

### 1. 建立 Vercel 帳號
- 前往 https://vercel.com/
- 點「Sign Up」→ 選「Continue with GitHub」（用 GitHub 帳號登入最方便）

### 2. 匯入你的專案
- 登入後點「Add New...」→「Project」
- 找到你的 `allen-portfolio` repository，點「Import」
- Framework Preset 選「Astro」
- 其他設定保持預設
- 點「Deploy」

### 3. 等待 1-2 分鐘
Vercel 會自動幫你建置並部署，完成後會給你一個網址，例如：
`https://allen-portfolio.vercel.app`

🎉 **大功告成！你的個人網站已經上線了！**

---

## 第四步：日後更新網站

每次你修改檔案後，只要執行：
```bash
git add .
git commit -m "更新內容"
git push
```

Vercel 會自動偵測並重新部署！

---

## 自訂網域（選擇性）

如果你想要使用自己的網域（例如 `allenwong.com`）：
1. 在 Vercel 的 Project Settings → Domains，輸入你的網域
2. 按照指示修改 DNS 設定

---

## 新增文章

文章頁面目前是靜態的。要新增文章，編輯這個檔案：
`src/pages/blog/index.astro`

找到 `const posts = [...]` 這段，複製其中一個物件格式，加入你的新文章資訊。

---

## 常見問題

**Q: 安裝後如何在本地預覽？**
```bash
npm install
npm run dev
```
然後開啟瀏覽器到 `http://localhost:4321`

**Q: 如何修改個人資訊？**
- 首頁：編輯 `src/pages/index.astro`
- 經歷：編輯 `src/pages/experience.astro`
- 聯繫：編輯 `src/pages/contact.astro`
