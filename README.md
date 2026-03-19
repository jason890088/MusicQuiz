# MusicQuiz

一個音樂問答遊戲專案。

---

## 如何上傳專案到 GitHub

### 前置條件

- 已安裝 [Git](https://git-scm.com/)
- 已有 [GitHub](https://github.com) 帳號

---

### 方法一：上傳全新專案（從零開始）

#### 步驟 1：在 GitHub 建立新倉庫

1. 登入 GitHub，點擊右上角 **「+」** → **「New repository」**
2. 填寫倉庫名稱（例如：`MusicQuiz`）
3. 選擇公開（Public）或私人（Private）
4. **不要** 勾選初始化 README（因為本地已有專案）
5. 點擊 **「Create repository」**

#### 步驟 2：在本地初始化 Git

```bash
cd 你的專案資料夾

# 初始化 Git
git init

# 新增所有檔案到暫存區
git add .

# 提交變更
git commit -m "first commit"
```

#### 步驟 3：連結遠端倉庫並推送

```bash
# 將本地倉庫連結到 GitHub 倉庫
git remote add origin https://github.com/你的帳號/MusicQuiz.git

# 重新命名主分支為 main
git branch -M main

# 推送到 GitHub
git push -u origin main
```

---

### 方法二：上傳到現有倉庫（已有遠端倉庫）

```bash
# 查看目前遠端連結
git remote -v

# 新增或修改遠端連結
git remote add origin https://github.com/你的帳號/MusicQuiz.git
# 或修改現有連結
git remote set-url origin https://github.com/你的帳號/MusicQuiz.git

# 新增檔案、提交、推送
git add .
git commit -m "更新內容描述"
git push -u origin main
```

---

### 方法三：使用 GitHub Desktop（圖形介面）

1. 下載並安裝 [GitHub Desktop](https://desktop.github.com/)
2. 登入 GitHub 帳號
3. 點擊 **「Add an Existing Repository from your Hard Drive」**
4. 選擇你的專案資料夾
5. 點擊 **「Publish repository」** 上傳到 GitHub

---

### 常用 Git 指令速查

| 指令 | 說明 |
|------|------|
| `git status` | 查看目前狀態 |
| `git add .` | 新增所有變更到暫存區 |
| `git add <檔案名>` | 新增特定檔案 |
| `git commit -m "訊息"` | 提交變更 |
| `git push` | 推送到遠端 |
| `git pull` | 從遠端拉取最新版本 |
| `git log` | 查看提交歷史 |
| `git branch` | 查看分支列表 |
| `git checkout -b <分支名>` | 建立並切換到新分支 |

---

### 常見問題

**Q：推送時出現「Authentication failed」？**
- 確認使用 Personal Access Token（PAT）而非密碼
- 至 GitHub → Settings → Developer settings → Personal access tokens 建立 Token

**Q：推送時出現「rejected」？**
- 先執行 `git pull origin main` 拉取最新版本，解決衝突後再推送

**Q：不小心推送了敏感資料（密碼、金鑰）？**
- 立即撤銷相關金鑰/密碼
- 使用 `git filter-branch` 或 BFG Repo Cleaner 清除歷史記錄
