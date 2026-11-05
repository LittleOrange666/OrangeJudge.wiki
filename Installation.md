# 安裝與部署

OrangeJudge 以 Docker 映像檔發佈，建議透過 docker compose 部署。本頁說明一鍵安裝、手動安裝、各服務與連接埠、環境變數、HTTPS 與更新方式。

> 本系統仍在開發中，只保證在 **x86_64 / AMD64** 的 Linux 主機上運行。後端啟動時會檢查平台，非 Linux 會直接拒絕啟動。

## 系統組成

一套完整的 OrangeJudge 由以下容器組成（詳見 [系統架構](Architecture)）：

| 服務 | 映像檔 | 說明 | 預設對外連接埠 |
|---|---|---|---|
| `judge_frontend` | `littleorange666/judge_frontend` | Vue 前端 + nginx，並把 `/api/`、`/swaggerui/` 反向代理到後端 | `8080 → 80` |
| `judge_backend` | `littleorange666/orange_judge` | Flask 後端（gunicorn），提供 API 與舊版網頁 | `8080`（有前端時通常映射為 `8081`） |
| `judge_server` | `littleorange666/judge_server` | 沙盒評測伺服器（[OrangeJudge_Judger](https://github.com/LittleOrange666/OrangeJudge_Judger)） | `9132 → 8000`（測試用，可關閉） |
| `judge_mariadb` | `mariadb:11.8` | 資料庫 | `3306`（管理用，可關閉） |
| `judge_redis` | `redis:8.8-alpine` | Session、頻率限制、提交進度推播 | 不對外 |

沙盒目錄 `sandbox` 以 named volume 在 `judge_backend` 與 `judge_server` 間共用；語言環境資料夾 `./langs` 以唯讀方式同時掛進兩者。

## 前置需求

- Docker 與 docker compose（`docker-compose` 或 `docker compose` 皆可）
- Python 3（僅一鍵安裝腳本需要，並需 `PyYAML`、`requests`）
- git（一鍵安裝會 clone [OrangeJudgeLangs](https://github.com/LittleOrange666/OrangeJudgeLangs)）

## 方法一：一鍵安裝（推薦）

使用 [OrangeJudgeDeployNew](https://github.com/LittleOrange666/OrangeJudgeDeployNew)。它使用新版的 [OrangeJudgeFrontend](https://github.com/LittleOrange666/OrangeJudgeFrontend) 取代後端內建的舊網頁。

```bash
git clone https://github.com/LittleOrange666/OrangeJudgeDeployNew.git
```

```bash
cd OrangeJudgeDeployNew
```

```bash
pip3 install -r requirements.txt
```

```bash
python3 install.py
```

`install.py` 會做以下事情：

1. 若當前目錄沒有 `docker-compose.yml`，從 OrangeJudgeFrontend repo 下載，並自動產生隨機的資料庫密碼、`FLASK_SECRET_KEY` 與評測伺服器 token 寫入其中。
2. 若沒有 `OrangeJudgeLangs` 資料夾，clone 下來並把其中的 `langs/`（預設含 C、C++、純文字）複製到 `./langs`。
3. 進入互動選單：
   - `start judge`：執行 `docker-compose up -d` 啟動整套服務
   - `security tools`：
     - 移除除了前端以外所有服務的對外連接埠
     - 加入 Cloudflare Tunnel 代理（手動輸入 tunnel token，或自動登入 Cloudflare 建立 tunnel 並綁定 DNS）
   - `install <語言>`：執行 OrangeJudgeLangs 內對應的腳本（python / pypy / java / rust），詳見 [語言管理](Languages)

安裝完成後，瀏覽器開啟 `http://<主機>:8080` 即可使用。

### 更新版本

```bash
python3 update.py
```

`update.py` 會向 Docker Hub 查詢 `orange_judge`、`judge_server`、`judge_frontend` 三個映像檔的最新 tag，若與 `docker-compose.yml` 不同就更新 image 與 `ORANGEJUDGE_VERSION` 環境變數，然後執行 `docker compose up -d`。

> `install.py` 下載的是 repo 內的 `docker-compose.yml`，版本可能不是最新，安裝後可以再跑一次 `update.py`。

> **Redis 版本**：`update.py` 只會更新 OrangeJudge 自己的三個映像檔。舊的 compose 檔若還是 `redis:4.0-alpine`，搭配新版後端（redis-py 8 以上預設使用 RESP3）會出現 `unknown command 'HELLO'` 錯誤，請手動把 `judge_redis` 的 image 改成 `redis:8.8-alpine`（或 7.2 以上的版本）。新版 Redis 可以直接讀取舊的 `data/redis` 資料。

## 方法二：手動安裝

1. 安裝 docker 與 docker compose。
2. 下載 compose 檔：
   - 含新版前端：<https://raw.githubusercontent.com/LittleOrange666/OrangeJudgeFrontend/refs/heads/main/docker-compose.yml>
   - 僅後端（使用舊版內建網頁）：<https://raw.githubusercontent.com/LittleOrange666/OrangeJudge/refs/heads/main/docker-compose.yml>
3. 準備 `./langs` 資料夾（可直接 clone OrangeJudgeLangs 後複製其 `langs/`）。
4. **修改 compose 檔中的預設密碼**（`MYSQL_PASSWORD`、`MYSQL_ROOT_PASSWORD`，`judge_backend` 的 `MYSQL_PASSWORD` 要一致），並設定固定的 token 與 secret（見下方）。
5. 啟動：

```bash
docker-compose up -d
```

## 環境變數

### judge_backend

| 變數 | 說明 |
|---|---|
| `ORANGEJUDGE_VERSION` | 顯示在頁面上的版本號 |
| `JUDGER_URL` | 評測伺服器位址，預設 `http://localhost:9132`，compose 內為 `http://judge_server:8000` |
| `REDIS_HOST` | Redis 主機，預設 `localhost`（若連不到 6379 埠，後端會嘗試自己啟動 `redis-server`） |
| `MYSQL_DB` / `MYSQL_USER` / `MYSQL_PASSWORD` / `MYSQL_HOST` | 四個都設定時使用 MySQL/MariaDB（`MYSQL_HOST` 格式為 `host:port`） |
| `POSTGRES_DB` / `POSTGRES_USER` / `POSTGRES_PASSWORD` / `POSTGRES_HOST` | 四個都設定且沒有設定 MySQL 時使用 PostgreSQL |
| （都沒設定） | 使用 SQLite：`data/data.sqlite` |
| `FLASK_SECRET_KEY` | 保護登入 session 的 secret。未設定時每次啟動隨機產生，**重啟後所有人都會被登出** |
| `JUDGE_SERVER_TOKEN` | 與評測伺服器溝通用的 token，未設定時自動產生並存在 `data/TOKEN`。也接受 `JUDGE_TOKEN` 作為別名 |

### judge_frontend

| 變數 | 說明 |
|---|---|
| `VUE_APP_TITLE` | 網站標題 |
| `BACKEND_LINK` | 後端位址（給 nginx upstream），預設 `http://judge_backend:8080` |
| `WORKER_PROCESSES` | nginx worker 數量，預設 4 |

### 固定 TOKEN 與 SECRET

評測伺服器的 token 預設是自動生成的：後端啟動時會先嘗試用新 token 初始化評測伺服器，若評測伺服器已經初始化過，則改用 `data/TOKEN` 中的舊 token 驗證，兩者都失敗就無法啟動。為了穩定，建議在 `judge_backend` 的 environment 裡固定設定：

```yaml
- JUDGE_SERVER_TOKEN=your_token
- FLASK_SECRET_KEY=your_secret
```

> OrangeJudgeDeployNew 的 `install.py` 寫入的變數名是 `JUDGE_TOKEN`，後端同樣接受（`JUDGE_SERVER_TOKEN` 優先）。

## 首次登入

第一次啟動時會建立一個帳號與密碼都是 `root` 的最高管理者帳號，**請立刻登入並到「設定」頁修改密碼**。詳見 [帳號與權限管理](Accounts)。

## 資料存放

所有持久資料都在執行 compose 的資料夾下的 `./data`：

```
data/
├── config.yaml          # 系統設定（見「系統設定」頁）
├── TOKEN                # 自動產生的評測伺服器 token
├── mariadb/             # 資料庫檔案
├── redis/               # Redis 資料
├── problems/            # 已發佈版本的題目
├── preparing_problems/  # 編輯中的題目
├── contests/            # 比賽資料
├── submissions/         # 每筆提交的原始碼與測資輸出
└── logs/                # 錯誤 log（500 錯誤會顯示 log id）
```

備份時把整個 `data/`（以及 `langs/`、`docker-compose.yml`）打包即可。資料結構細節見 [資料模型與儲存](Data-Model)。

## HTTPS

後端與前端本身只提供 HTTP。建議：

- 使用一鍵安裝的 `security tools` 加入 Cloudflare Tunnel；或
- 自行在前面放一層反向代理（nginx、Caddy 等）處理 TLS。

對外開放前，也建議移除 `judge_server`（9132）與 `judge_mariadb`（3306）的 `ports` 設定。

## 其他 compose 檔（開發用）

OrangeJudge repo 中另有：

- `docker-compose-nobackend.yml`：只起 Redis、MariaDB（3307）與評測伺服器，後端在本機以原始碼執行
- `docker-compose-judgeronly.yml`：只起評測伺服器

用法見 [開發指引](Development-Guide)。
