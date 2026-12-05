# 系統架構

本頁給維護者，說明 OrangeJudge 的整體組成、各 repo 的分工與執行期的行程/執行緒模型。

## 相關 repo

| Repo | 內容 | 發佈的映像檔 |
|---|---|---|
| [OrangeJudge](https://github.com/LittleOrange666/OrangeJudge) | 後端（Flask），含 API、舊版 Jinja 網頁、評測排程、出題與比賽邏輯 | `littleorange666/orange_judge` |
| [OrangeJudgeFrontend](https://github.com/LittleOrange666/OrangeJudgeFrontend) | 新版前端（Vue 3 + TypeScript + Bootstrap），以 nginx 提供並反向代理 API | `littleorange666/judge_frontend` |
| [OrangeJudge_Judger](https://github.com/LittleOrange666/OrangeJudge_Judger) | 沙盒評測伺服器，提供 HTTP 介面執行指令/程式 | `littleorange666/judge_server` |
| [OrangeJudgeLangs](https://github.com/LittleOrange666/OrangeJudgeLangs) | 語言設定檔與語言安裝腳本 | `littleorange666/builder`（編譯語言用） |
| [OrangeJudgeDeployNew](https://github.com/LittleOrange666/OrangeJudgeDeployNew) | 一鍵安裝/更新腳本 | — |

## 部署拓樸

```
             瀏覽器 / API 腳本
                    │ HTTP :8080
                    ▼
        ┌──────────────────────────┐
        │ judge_frontend (nginx)   │  靜態檔 + SPA fallback
        │  /api/, /swaggerui/ ──────┼──┐
        └──────────────────────────┘  │
                                      ▼
        ┌──────────────────────────────────────────┐
        │ judge_backend (gunicorn + Flask)          │
        │  ├ API / 舊網頁 (gunicorn workers)         │
        │  ├ 評測佇列執行緒 + ThreadPoolExecutor     │──HTTP──▶ judge_server :8000
        │  ├ 出題背景工作 (獨立 Process)             │         (沙盒，執行使用者程式)
        │  └ 比賽狀態 worker (獨立 Process)          │
        └──────┬──────────────┬───────────────┬─────┘
               │              │               │
          MariaDB/PG/      Redis          ./data (檔案)
          SQLite        (session、       題目、提交、比賽、log
                        rate limit、
                        pub/sub)
                 共用 volume：sandbox（backend 與 judge_server 都掛在 /sandbox）
                 共用唯讀：./langs
```

重點：

- **後端不直接執行使用者程式**。所有編譯/執行都透過 HTTP 呼叫 `judge_server`（`/call`、`/judge`、`/interact_judge`），兩者透過共用的 `sandbox` volume 交換檔案。
- 後端與 judge_server 之間以 token 驗證（啟動時 `/init`，見 [評測流程實作](Judging-Pipeline#與評測伺服器的通訊)）。
- 檔案型資料（測資、原始碼、題敘）放在 `data/` 下，結構化資料放資料庫，見 [資料模型與儲存](Data-Model)。

## 後端啟動流程（`main.py`）

1. 檢查平台必須是 Linux。
2. `judge.init()`：與評測伺服器交換 token，並把 sandbox 根目錄設為 777。
3. `executing.init()`：（`import` 時已載入 `langs/*.json`）量測各語言基準時間/記憶體。
4. `constants.init()`：建立 `data/` 下所需資料夾。
5. 若連不到 Redis（`REDIS_HOST:6379`）則嘗試自行啟動 `redis-server`。
6. 在 app context 中：
   - `datas.init()`：`db.create_all()`
   - `login.init()`：連線 SMTP（若啟用），建立 `root` 帳號與自測用的 `test` 題目
   - `tasks.init()`：把上次未完成（running）的提交放回佇列，啟動佇列接收執行緒
   - `contests.init()`：啟動比賽狀態 worker（`multiprocessing.Process`）
   - `problemsetting.init()`：啟動出題背景工作 worker（`multiprocessing.Process`）
7. 以 gunicorn `StandaloneApplication` 啟動（`main.gunicorn_options()`），綁定 `[::]:<server.port>`，使用 gthread worker：`server.workers` 個行程，每個 `server.threads` 條執行緒。SSE 等長時間請求只佔一條執行緒。

> 注意：評測佇列執行緒、比賽 worker、出題 worker 都是在 gunicorn fork worker **之前**於主行程啟動的，因此它們各只有一份；而 HTTP 請求則由多個 gunicorn worker（fork 出來的子行程）處理。跨行程共享的狀態只能透過：
> - 資料庫、Redis、檔案系統；或
> - 在 fork 前就建立好的 `multiprocessing` 物件（例如 `problemsetting.worker_queue` 是 `multiprocessing.Queue`，`tasks.queue_position` 是以 `multiprocessing.Value` 實作的 `locks.Counter`，email 驗證碼存在 `locks.manager.dict()`）。
>
> 一般模組層級的 dict/list 在各 worker 間**不共享**，新增功能時要特別注意。

## 一次提交的生命週期

1. 前端 `POST /api/submission` → `submitting.submit()`：檢查限制、寫入原始碼到 `data/submissions/<id>/`、建立 `Submission`（`completed=False, running=False`），取得佇列位置。
2. `tasks.queue_receiver()` 執行緒定期撈出一筆未完成且未執行的提交，標記 `running=True`，丟給 `ThreadPoolExecutor`（`judge.workers` 個）。
3. `tasks.runner()` → `run_problem()`：建立沙盒 `Environment`，編譯、逐筆測資執行、跑 checker、依群組計分；每 `judge.save_period` 筆存一次進度並在 Redis 發佈 `submission_info:<id>`。
4. 前端以 `GET /api/submission/wait`（SSE）訂閱 Redis 頻道，收到 `progress` 就重新拉取 `GET /api/submission`，收到 `completed` 結束。

細節見 [評測流程實作](Judging-Pipeline)。

## 一次出題修改的生命週期

1. 前端呼叫 `/api/problem/<pid>/manage/...` → `actions.do_action()`：檢查權限、檢查是否有背景工作進行中。
2. 以 `problemsetting.Problem(pid)` context manager 載入 `new_data`（編輯中設定），呼叫對應的 action 函式修改它，離開時寫回資料庫。
3. 需要長時間的動作（建立版本、產生測資、匯入 Polygon）由 `add_background_action()` 放進背景佇列，log 寫到 `preparing_problems/<pid>/actions/<idx>.log`。
4. 建立版本時把 `preparing_problems/<pid>` 整個複製到 `problems/<pid>`，並把 `new_data` 存回 `data`。

細節見 [後端程式結構](Backend-Code-Structure#problemsettingpy)。
