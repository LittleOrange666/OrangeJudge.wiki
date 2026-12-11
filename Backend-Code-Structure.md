# 後端程式結構

後端位於 [OrangeJudge](https://github.com/LittleOrange666/OrangeJudge) repo，Python 3.12，主要依賴 Flask、Flask-SQLAlchemy、Flask-Migrate、Flask-Login、Flask-Session（Redis）、Flask-Limiter、Flask-RESTX、gunicorn、loguru、pyzipper、markdown/mistune、openpyxl。

## 目錄

```
OrangeJudge/
├── main.py                  # 進入點：初始化各模組並啟動 gunicorn
├── modules/                 # 後端主程式
│   ├── routers/             # HTTP 路由
│   │   └── api/             # REST API（Flask-RESTX，前綴 /api）；後端只提供 API，介面是 Vue 前端
│   └── *.py                 # 核心邏輯
├── langs/                   # 預設語言設定（Docker 映像檔內建；部署時會被 ./langs 掛載覆蓋）
├── judge/                   # 舊的各語言 base 檔（歷史遺留）
├── testlib/                 # git submodule：MikeMirzayanov/testlib（checker、testlib.h）
├── migrations/              # Alembic 資料庫遷移（Flask-Migrate）
├── import_tools/            # 從其他 OJ 匯入題目的工具
├── tools/                   # 開發/部署輔助腳本與 requirements.txt
├── Dockerfile               # 後端映像檔
├── build_release.ps1        # 建置並推送映像檔
└── docker-compose*.yml      # 部署與開發用 compose
```

## modules/ 核心模組

模組之間的大致依賴方向（上層依賴下層）：

```
routers/api/*  ──▶  submitting / problemsetting / contests / login
                     │
                     ▼
               tasks（評測排程）
                     │
                     ▼
               executing（Environment、Language）
                     │
                     ▼
               judge（與 judge_server 的 HTTP 協定）
                     
  共用：datas（ORM）、objs（資料類別）、config、constants、tools、locks、pubs、server（Flask app）
```

| 模組 | 職責 |
|---|---|
| `server.py` | 建立 Flask `app`；設定 SECRET_KEY、Redis session、Limiter；`GET /` 健康檢查；錯誤處理器（一律回 JSON `{status, error_code, description}`，500 會把 traceback 寫到 `data/logs/<uid>.log` 並回傳 `log_uid`）；`custom_abort()` |
| `config.py` | 讀寫 `data/config.yaml`。以 dataclass 定義設定項目（`ConfigProperty` 帶中文名稱與型別資訊供管理頁面產生表單），並匯出 `config.smtp` / `server` / `judge` / `debug` / `account` |
| `constants.py` | 路徑常數（`data/`、`problems/` 等）、結果代碼表、checker 結束碼對應、正規表達式、`judger_url` |
| `objs.py` | 所有存放在 JSON 欄位中的資料類別（`ProblemInfo`、`ContestData`、`SubmissionResult`…）與 Enum（`TaskResult`、`Permission`…）。`DataMeta` metaclass 讓 dataclass 能從 dict 自動還原巢狀物件與 Enum |
| `datas.py` | SQLAlchemy 模型（`User`、`Submission`、`Problem`、`Contest`、`Period`、`Announcement`）、資料庫連線選擇（MySQL / PostgreSQL / SQLite）、`SessionContext` 與查詢輔助函式 |
| `login.py` | Flask-Login 的 `User` 類別、權限判斷 `has()`、密碼雜湊（SHA-256）、API key、寄信、建立 root 帳號 |
| `judge.py` | 與 judge_server 的通訊：`call`（執行一般指令）、`run`（受限執行）、`interact_run`；`SandboxPath`、`SandboxUser`、`SeccompRule`；token 初始化 |
| `executing.py` | `Environment`（一次評測用的沙盒資料夾）與 `Language`（讀取 `langs/*.json`、編譯、產生執行指令、基準量測）。全域 `langs: dict[branch, Language]` |
| `tasks.py` | 評測佇列與評測主邏輯：`queue_receiver`、`runner`、`run_problem`、`run_test`、`rejudge` |
| `scoring.py` | 結果判定與計分的純函式：checker / codechecker 結束碼換算、執行結果分類、互動題判定、子任務群組（依賴、跳過、`min`/`avg`）與總分 |
| `submitting.py` | 建立提交（`submit`、`test_submit`） |
| `problemsetting.py` | 出題：`Problem` context manager、所有出題 action、背景工作（建立版本、產生測資、匯入 Polygon）、題敘渲染、匯入匯出 |
| `contests.py` | 比賽：建立、管理 action、存取權限檢查、狀態判斷、記分板資料、比賽時段 worker |
| `createhtml.py` | 題敘 Markdown → HTML（python-markdown + mdx_math），LaTeX → HTML（`htxelatex`），並過濾危險屬性、改寫相對路徑 |
| `createhtml2.py` | 另一套以 mistune 實作的渲染器（目前未被使用） |
| `pubs.py` | Redis pub/sub：評測進度推播與 SSE 產生器 |
| `locks.py` | 跨行程計數器 `Counter`（`multiprocessing.Value`）與檔案鎖 `Locker` |
| `tools.py` | 檔案讀寫、`Switcher`（字串 → 函式的分派表）、`TempFile`、分頁、截斷大檔案（`create_truncated`）等 |

### problemsetting.py

- `actions = tools.Switcher()`：一般 action，簽名為 `(form, dat: Problem) -> str | Response`，回傳字串時代表前端該重新整理的分頁（`view_hint`）。
- `background_actions = tools.Switcher()`：背景 action，在獨立 Process 中執行，簽名為 `(pid, **kwargs)`，透過全域變數 `problem` 存取題目。用 `log()` 寫 log、`end(success)` 結束（會拋出 `StopActionException`）。
- `@make_important`：標記會長時間佔用題目的 action（例如上傳 zip），執行期間把 `Problem.editing` 設為 True。
- `Problem(pid)`：繼承 `ProblemInfo` 的 context manager，進入時從 `new_data` 載入、離開時寫回 `new_data`；`save()` 會同時把 `new_data` 複製到 `data`（即「發佈」）。

### contests.py

- `actions`：比賽管理 action，簽名 `(form, cdat: datas.Contest, dat: ContestData) -> str`。
- `check_access` / `check_super_access` / `check_status` / `check_period`：決定使用者能否看比賽、目前狀態（`ContestStatus`）、提交屬於哪個時段。
- `get_standing(cid)`：組出記分板原始資料（以 `cachetools.TTLCache` 快取 10 秒），實際排名計算在前端（`orange-judge-frontend/src/utils/standing.ts`）。
- `contest_worker()`：輪詢 `Period`，處理開始/結束/system test。

## routers/

### routers/api/（新版 API）

| 檔案 | Namespace | 路徑前綴 |
|---|---|---|
| `base.py` | — | 建立 `Blueprint("api", url_prefix="/api")` 與 `Api`；錯誤處理；`get_api_user()`；`api_response()`；`marshal_with()`；參數描述類別 `Form` / `Args` / `File`；`request_parser()`；`paging()` / `pagination()` |
| `general.py` | `general` | `/api/`（login、submission、status、rejudge、judge_info、server_info） |
| `accounts.py` | `accounts` | `/api/accounts` |
| `problem.py` | `problem` | `/api/problem` |
| `actions.py` | `problem_manage` | `/api/problem/<pid>/manage`（全部轉呼叫 `problemsetting.actions`） |
| `problem_sets.py` | `problem_set` | `/api/problem_set`（題單，直接讀寫 `datas.ProblemSet`） |
| `contests.py` | `contests` | `/api/contest` |
| `contest_actions.py` | `contest_manage` | `/api/contest/<cid>/manage`（全部轉呼叫 `contests.actions`） |
| `admin.py` | `admin` | `/api/admin` |

端點一覽見 [API 使用說明](API)。

### 沒有內建網頁

v1.16 起移除了舊版 Jinja 網頁（`routers/*.py`、`templates/`、`static/`），後端只提供 `/api`，介面一律由 [OrangeJudgeFrontend](https://github.com/LittleOrange666/OrangeJudgeFrontend)（Vue）提供。`/api` 以外的路徑除了 `GET /`（健康檢查，舊安裝的 compose healthcheck 會打它）都回 JSON 404。管理功能的邏輯在 `modules/admin.py`。題敘中的圖片與附件連結指向 `/api/problem/<pid>/file/<name>`；v1.16 前產生的題敘仍是 `/problem_file/<pid>/<name>`，由前端在顯示時改寫。

## 其他資料夾

- `import_tools/QingdaoUOnlineJudge.py`：登入 QDUOJ 後台，下載題目與測資並打包成本系統格式 zip。
- `tools/`：
  - `requirements.txt`：Python 依賴
  - `server_runner.py`：開發用，啟動 `docker-compose-nobackend.yml` 後在本機跑 `main.py`，並提供 kill/restart 選單與 crash 自動重啟
  - `set_env.sh`：設定開發用的 MySQL 環境變數
  - `prepare_judger.sh`：clone 並建置 OrangeJudge_Judger，再以 `docker-compose-judgeronly.yml` 啟動
  - `autoinit.sh`：舊的在 Ubuntu 上直接安裝依賴的腳本
- `migrations/`：Flask-Migrate/Alembic，見 [開發指引](Development-Guide#資料庫遷移)。
