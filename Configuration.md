# 系統設定

系統設定存在 `data/config.yaml`。檔案不存在時會在第一次啟動時以預設值建立。

修改方式有兩種：

- 直接編輯 `data/config.yaml`
- 以 **root** 帳號登入，到「管理 → 設置」頁面修改（對應 API `PUT /api/admin/config`）

**兩種方式都要重啟後端才會生效。** 管理頁面上有「關閉伺服器」按鈕（`POST /api/admin/stop`），在 compose 中搭配 `restart: on-failure`/`always` 即可達到重啟效果。

## 設定項目

### `smtp`：SMTP 設定

| 欄位 | 預設值 | 說明 |
|---|---|---|
| `host` | `smtp.gmail.com` | SMTP 伺服器 |
| `port` | `587` | SMTP 連接埠（使用 STARTTLS） |
| `user` | `user@gmail.com` | SMTP 使用者名稱（寄件 email） |
| `password` | `password` | SMTP 密碼（Gmail 請用應用程式密碼） |
| `enabled` | `false` | 是否啟用。啟用後註冊需 email 驗證碼，也才能使用「忘記密碼」 |
| `limit` | `1 per 20 second` | 寄送驗證碼的頻率限制 |

### `server`：伺服器設定

| 欄位 | 預設值 | 說明 |
|---|---|---|
| `port` | `8080` | 後端監聽的連接埠 |
| `workers` | `4` | gunicorn worker 數量 |
| `threads` | `16` | 每個 worker 的執行緒數（gthread）；每條 SSE 串流佔一條 |
| `timeout` | `120` | gunicorn 逾時秒數 |
| `limits` | `["30 per 30 second", "3 per 1 second"]` | 全域請求頻率限制（每個 IP） |
| `file_limit` | `30 per 5 second` | 檔案下載頻率限制 |
| `admin_fast` | `false` | 管理員是否無視請求頻率限制 |
| `login_limit` | `10 per minute` | 密碼登入的頻率限制（每個 IP，登入頁與 `/api/login` 共用） |
| `max_request_size` | `512` | 單次請求大小上限（MB），超過回 413；重啟後生效 |
| `max_unzipped_size` | `2048` | 上傳 zip（測資、題目匯入、Polygon 匯入）解壓後的總大小上限（MB） |
| `server_name` | `OrangeJudge` | 伺服器名稱（顯示於頁面） |

### `judge`：評測系統設定

| 欄位 | 預設值 | 說明 |
|---|---|---|
| `workers` | `1` | 同時評測的提交數 |
| `period` | `3` | 佇列空閒時的掃描週期（秒） |
| `limit` | `1 per 10 second` | 提交頻率限制 |
| `pending_limit` | `1` | 每位使用者同時可以有幾筆「尚未評測完成」的提交 |
| `file_size` | `100` | 原始碼大小上限（KB） |
| `save_period` | `3` | 每完成幾筆測資更新一次評測狀態 |
| `test_langs` | `true` | 啟動時是否以 `base_*` 程式量測各語言的基本時間/記憶體（評測時會扣除，見 [語言管理](Languages)） |

### `debug`：除錯設定

| 欄位 | 預設值 | 說明 |
|---|---|---|
| `disable_csrf` | `true` | 關閉 CSRF 保護（新版前端走 API，需保持關閉或改送 `x-csrf-token` header） |
| `single_secret` | `false` | 使用寫死在程式中的 SECRET_KEY（**僅限開發**，正式環境請用 `FLASK_SECRET_KEY` 環境變數） |

### `account`：帳號系統設定

| 欄位 | 預設值 | 說明 |
|---|---|---|
| `signup` | `true` | 是否開放自行註冊 |

## 頻率限制格式

`limit` 類欄位使用 [Flask-Limiter](https://flask-limiter.readthedocs.io/) 的字串格式，例如 `10 per minute`、`3 per 1 second`、`100/day`。`limits` 是此類字串的列表。

## 範例

```yaml
account:
  signup: false
debug:
  disable_csrf: true
  single_secret: false
judge:
  file_size: 100
  limit: 1 per 10 second
  pending_limit: 1
  period: 3
  save_period: 3
  test_langs: true
  workers: 2
server:
  admin_fast: true
  file_limit: 30 per 5 second
  limits:
  - 30 per 30 second
  - 3 per 1 second
  port: 8080
  server_name: MyJudge
  timeout: 120
  workers: 4
smtp:
  enabled: false
  host: smtp.gmail.com
  limit: 1 per 20 second
  password: password
  port: 587
  user: user@gmail.com
```
