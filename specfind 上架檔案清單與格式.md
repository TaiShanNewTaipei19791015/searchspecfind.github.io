# specfind 上架檔案清單與格式

版本：checkpoint `9e3dc1c`（含自架登入）（2026-12-17）

## 一、Manus 平台發布（建議）

不需要上傳任何檔案。平台直接讀取專案，會使用下列檔案自動建置，網址與資料庫都由平台提供。

| 檔案 | 格式 | 用途 |
| --- | --- | --- |
| `Dockerfile` | Dockerfile 文字 | 容器建置：Node 22 + pnpm 10.18.0，`pnpm build` 後執行 `node dist/index.js`，監聽 3000 埠 |
| `.dockerignore` | 純文字 | 排除 `node_modules`、`dist`、`.git`、`.env` 等，不進容器 |
| `package.json` | JSON | 套件相依與指令（dev／build／start／check／test／db:migrate） |
| `pnpm-lock.yaml` | YAML | 鎖定套件版本，確保建置結果一致 |
| `pnpm-workspace.yaml` | YAML | pnpm 工作區設定 |
| `patches/` | 資料夾（.patch） | 套件修補檔 |
| `drizzle/0000～0006_*.sql` + `meta/` | SQL | 資料庫遷移檔，建立全部資料表（0006 為自架登入欄位） |
| `scripts/docker-entrypoint.sh` | Shell | 容器啟動時先套用資料庫遷移，再啟動伺服器 |
| `app.config.ts` | TypeScript | 網站名稱與圖示設定 |
| `assets/images/icon.png` | PNG（512×512） | 網站圖示 |
| `client/public/manus-routes.json` | JSON | 頁面路由清單（SPA 路由） |
| `seed/catalog.json` | JSON | 產品目錄種子資料 |

## 二、另外附上的補充檔案

| 檔案 | 格式 | 用途 |
| --- | --- | --- |
| `.env.example` | 純文字 | 環境變數範本（不含真實值） |
| `README.md` | Markdown | 功能說明、本機開發、部署步驟 |
| `specfind-9e3dc1c.zip` | ZIP | 完整原始碼，可直接匯入 GitHub 或其他主機 |

## 三、自行架設到其他主機（Render／Railway／Zeabur／VPS）時另需準備

| 項目 | 格式／內容 |
| --- | --- |
| 資料庫 | MySQL 8，取得連線字串 `DATABASE_URL`（格式 `mysql://帳號:密碼@主機:3306/資料庫`） |
| 環境變數 | 依 `.env.example` 設定，其中 `AUTH_MODE=local`、`SESSION_SECRET` 為必填 |
| 登入機制 | 已內建 Email／密碼與 Google OAuth（Google 憑證可選） |
| 網域與 HTTPS | 主機平台通常自動提供；VPS 需自備 Nginx 或 Caddy 憑證 |

## 四、不需要的檔案格式

GitHub Pages 用不上本專案，因為網站需要伺服器、MySQL 資料庫與登入驗證，靜態 HTML 無法運作。也不需要另外準備 APK／IPA 手機安裝檔，網站可直接用手機瀏覽器開啟。
