# 規格搜尋與業務指派平台（specfind）

依現有產品規格做多面向篩選，快速找到符合規格的產品（標籤機、PDA、條碼掃描器、RFID、WMS／軟體等），並把需求直接指派給指定業務處理與追蹤。

## 主要功能

- **兩段式搜尋**：第一層用類別與規格欄位篩選歸納，第二層做進階條件與關鍵字搜尋。
- **關鍵字歸納字典**：不同說法（標籤機／label printer／標籤打印機、PDA／盤點機／mobile computer）指向同一產品分類或系列。
- **口語情境推薦**：輸入如「倉庫要行動盤點、沒有條碼、只有手寫標籤」，自動推薦軟硬體整合方案，並提出分階段對策（硬體 → 條碼貼標 → WMS／倉儲系統串接）。
- **業務指派與追蹤**：把搜尋結果或需求轉派給業務，記錄處理狀態與歷程。
- **維護頁**：產品、類別、規格欄位、使用者與關鍵字字典的增修。

內建資料以 Honeywell／Brady APAC 價格表為例（6 類別、135 產品家族，含 SKU 別名）。

## 登入方式

登入方式由環境變數 `AUTH_MODE` 決定，預設為自動判斷（偵測到 Manus 平台變數就用 Manus 帳號，否則用自架登入）。

| 模式 | 說明 |
| --- | --- |
| `manus` | 使用 Manus 帳號登入，平台部署時自動啟用 |
| `local` | Email／密碼（scrypt 雜湊）與 Google OAuth，登入頁會依設定顯示表單與 Google 按鈕 |

自架模式的規則：

- 第一個註冊的帳號自動成為管理員；`ADMIN_EMAILS` 內的信箱一律是管理員。
- 之後預設關閉註冊，由管理員在「系統維護 → 使用者」調整角色；`ALLOW_SIGNUP=true` 可開放自行註冊，`ALLOWED_EMAILS` 可限定只有指定信箱能登入。
- 同一信箱的 Google 登入會自動綁定到既有帳號。
- 登入有次數限制（同一 IP＋信箱 15 分鐘 10 次），密碼至少 8 個字元，登入頁可自行變更密碼。
- 登入狀態用 `specfind_session` Cookie（簽章 JWT），也接受 `Authorization: Bearer <token>`。

## 技術架構

| 層 | 技術 |
| --- | --- |
| 前端 | React 19、Tailwind CSS 4、shadcn/ui、wouter |
| 後端 | Node.js 22、Express、tRPC 11 |
| 資料庫 | MySQL、Drizzle ORM |
| 登入 | Manus OAuth（平台部署）或 Email／密碼＋Google OAuth（自行架設），管理頁需管理員權限 |

## 本機開發

```bash
corepack enable
pnpm install
cp .env.example .env                  # 填入 DATABASE_URL 等環境變數
pnpm db:migrate                       # 建立資料表
pnpm tsx scripts/seed.ts              # 首次匯入產品目錄（僅在類別為空時執行）
pnpm tsx scripts/import_glossary.ts   # 匯入內建同義詞字典（也可在「關鍵字」頁按鈕匯入）
pnpm dev                              # 開發伺服器，預設 http://localhost:3000
```

常用指令：

```bash
pnpm check        # TypeScript 型別檢查
pnpm test         # 單元與整合測試（vitest）
pnpm build        # 產生 dist/（前端 dist/public + 伺服器 dist/index.js）
pnpm start        # 正式模式啟動 dist/index.js
pnpm db:push      # 修改 drizzle/schema.ts 後產生並套用遷移
```

健康檢查端點：`GET /api/health`，回傳 `{"status":"ok"}`。

## 資料目錄

| 路徑 | 說明 |
| --- | --- |
| `seed/catalog.json` | 產品目錄種子資料（由 `scripts/parse_pricebook.py` 產生） |
| `shared/glossary.ts` | 關鍵字字典（由 `scripts/build_glossary.py` 產生） |
| `drizzle/` | 資料庫遷移檔 |
| `bench/` | 關鍵字召回／精準度實測語料與報告（`bench/REPORT.md`） |

## 部署

### 方式一：Manus 平台發布（建議）

在 Manus 專案 Dashboard 按 **Publish**。平台會依 `Dockerfile` 建置並提供 HTTPS 網址，資料庫與登入沿用平台服務，不需要另外設定環境變數。第一次發布預設為私人，可在發布結果中改為公開。

### 方式二：Docker 自行架設

專案根目錄的 `Dockerfile` 可直接用於任何支援容器的平台（VPS、Render、Railway、Fly.io、Zeabur 等）：

```bash
docker build -t specfind .
docker run -p 3000:3000 --env-file .env specfind   # 啟動時會先執行 drizzle-kit migrate（可設 RUN_MIGRATIONS=false 關閉）
```

自行架設步驟：

1. 建立 **MySQL 8 資料庫**，設定 `DATABASE_URL`，執行 `pnpm db:migrate`（或容器啟動時以同一個指令套用）。
2. 設定 `AUTH_MODE=local` 與 `SESSION_SECRET`（例如 `openssl rand -base64 48`），網站即改用 Email／密碼登入。
3. 開站後註冊第一個帳號，會自動成為管理員。
4. （選填）到 Google Cloud Console 建立 OAuth 用戶端，重新導向 URI 填 `https://你的網域/api/auth/google/callback`，設定 `GOOGLE_CLIENT_ID`、`GOOGLE_CLIENT_SECRET`，建議同時設定 `PUBLIC_URL`。
5. 設定 `ADMIN_EMAILS`／`ALLOWED_EMAILS`／`ALLOW_SIGNUP` 控制誰能登入。
6. **AI 推薦潤飾**：`MANUS_API_URL`／`MANUS_API_KEY` 留空時，系統會自動改用規則式推薦，功能不受影響。
7. **反向代理與 HTTPS**（例如 Caddy 或 Nginx），請保留 `X-Forwarded-Proto`、`X-Forwarded-Host` 標頭。

## 授權

MIT
