# 評測流程實作

本頁說明後端如何把一筆提交變成結果，相關程式在 `modules/judge.py`、`modules/executing.py`、`modules/tasks.py`。結果判定與計分規則集中在 `modules/scoring.py`（純函式，不碰沙盒、資料庫與 Flask），由 `tasks.run_problem()` 呼叫，單元測試在 `tests/test_scoring.py`。

## 與評測伺服器的通訊

`judge_server`（[OrangeJudge_Judger](https://github.com/LittleOrange666/OrangeJudge_Judger)）是一個 HTTP 服務，後端以 `JUDGER_URL` 連線，每個請求的 header 都帶 `token`。

| 端點 | 後端函式 | 用途 |
|---|---|---|
| `POST /init` | `judge.init()` | 啟動時設定 token：`{"token", "op": "init"}`，若伺服器已初始化則以 `data/TOKEN` 中的舊 token `op: "check"` 驗證 |
| `POST /call` | `judge.call()` | 以指定使用者執行一般指令（編譯、checker、generator、chmod…），回傳 `[stdout, stderr, return_code]`；逾時時回傳碼為 `777777` 且 stdout/stderr 為 `TLE` |
| `POST /judge` | `judge.run()` | 在資源限制與 seccomp 下執行受測程式，回傳 `Result`（cpu_time、real_time、memory、signal、exit_code、result…） |
| `POST /interact_judge` | `judge.interact_run()` | 同時執行受測程式與 interactor 並接通管線，回傳 `InteractResult` |
| `POST /communicate_judge` | `judge.communicate_run()` | 互動題 N > 1：建立 N 對 FIFO，同時執行 interactor 與 N 份受測程式（第 i 份帶參數 `i`），回傳 `CommunicateResult`（`results` 列表 + `interact_result`） |
| `GET /health_check` | — | compose healthcheck 用 |

### Lazy 指令

`chmod`/`chgrp`/`chown` 等權限調整不會各自發一次請求，而是透過 `judge.lazy_call()` 放進 `ContextVar` 中的佇列，在下一次 `call`/`run`/`interact_run` 時以 `cmds` 欄位一起送出、在執行前先套用。所以在 `tasks.runner()` 開頭會先為該執行緒建立新的佇列。

## 沙盒檔案與權限

後端與 judge_server 共用 `sandbox` volume（後端在 `/app/sandbox`，judge_server 在 `/sandbox`）。`SandboxPath` 同時提供：

- `.full`：後端看到的實際路徑
- `.sandbox`：judge_server 看到的路徑（`/sandbox/<dirname>/<path>`）
- `.inner`：相對於該 Environment 的路徑

每次評測建立一個 `executing.Environment()`：一個隨機名稱的資料夾，物件被回收時（`__del__`）整個刪除。

沙盒內使用不同的 Linux 使用者隔離權限（`SandboxUser`）：

| 使用者 | uid | 用途 |
|---|---|---|
| `root` | 0 | 檔案管理 |
| `judge` | 1500 | checker、interactor、generator、codechecker |
| `compile` | 1600 | 編譯使用者程式 |
| `running` | 1700 | 執行使用者程式 |
| `nobody` | 65534 | 預設 |

`Environment.send_file()` 把檔案複製進沙盒，預設權限 700（只有 root 可讀），再依需要用 `SandboxUser.xxx.readable/writeable/executable()` 或 `Environment.readable/...()` 開放。例如測資輸入檔只給 `running` 群組讀，答案檔只在跑 checker 時開放給 `judge`，跑完再 `protected()` 收回。

### Seccomp

每個語言可指定 `seccomp_rule`（`c_cpp`、`general`、`golang`、`node`、`none`…），執行受測程式時傳給 judge_server。違規時程式會收到 signal 31（SIGSYS），結果判為 `RF`；若主機有 `/var/log/dmesg`，自測時會嘗試從 dmesg 擷取違規的 syscall 暫存器資訊。

## 佇列

- `tasks.queue_receiver()`：主行程中的 daemon 執行緒，迴圈從資料庫取出 `completed=False, running=False` 的第一筆提交，設為 `running=True` 後交給 `ThreadPoolExecutor(max_workers=judge.workers)`；沒有工作時睡 `judge.period` 秒。
- `tasks.enqueue()` / `queue_position`：以跨行程計數器給每筆提交一個佇列序號，`get_queue_position()` = 序號 − 已開始評測的數量，用於顯示「前面還有幾筆」。
- 啟動時 `tasks.init()` 會把上次還在 running 的提交重設並重新排隊。
- `tasks.rejudge()`：把提交改回未完成並重新排隊（重測、system test 都用它）。

## run_problem() 流程

1. **準備**：讀取提交與題目（使用發佈版本 `data/problems/<pid>`），判斷結果是否需要保護（非公開測資或比賽提交）。在沙盒內寫一份 `info.yml`（原始碼檔名、語言、題目、使用者）給 codechecker 等程式參考。
2. **library**：把題目的 library 檔放進沙盒。
3. **編譯**：若啟用 Runner，把對應語言的 Runner 檔改名為 `Runner<ext>` 後用 `compile_runner_cmd` 一起編譯，否則用 `compile_cmd`。編譯錯誤直接存為 CE 結束。
4. **時限**：`timelimit × language_multipliers[lang]`；記憶體限制為 `memorylimit` MB。
5. **interactor / codechecker**：若有則送進沙盒。codechecker 立即以 `codechecker <原始碼> <語言>` 執行一次，得到 `codechecker_score`（規則同 checker），stdout 存成 `codechecker_result.txt`。
6. **checker**：送進沙盒並取得執行指令。
7. **整理測資**：手動測資 + 生成測資（`gen=True`），依群組排序；為每個群組建立 `RunningTestcaseGroup`（`min` 規則的初始分數為滿分，`avg` 為 0）。
8. **逐筆執行**：
   - 依賴群組得 0 分 → 本群組標記 SKIP；`min` 群組已經 0 分 → 跳過此筆。
   - `just_pretest` 且此筆非 pretest → 記為 PASS 並給滿分（不執行）。
   - Output Only 題：不執行程式，直接取提交的 `outputs/output_<k>.txt`（k = 序號 + 1）交給 checker；沒有該檔則判 WA。
   - 執行受測程式（互動題用 `Environment.communicate_run`：N = 1 時走 `interact_run`，N > 1 時走 `communicate_run` 並合併結果：與 CMS 的 `merge_execution_stats` 相同，時間與記憶體都取所有程式的總和；CPU 時間總和超過時限判 TLE，記憶體總和只用來顯示，記憶體限制仍是每個程式各自套用），依結果判 JE / TLE / MLE / OLE（exit 153 或 signal 25） / RF（signal 31）/ RE（`scoring.run_verdict()`）。
   - 互動題先以 `scoring.interactive_verdict()` 綜合使用者程式與 interactor 的結果：使用者程式的 TLE / MLE / OLE / RF 優先於 interactor 的判定，interactor 逾時判 TLE，其餘失敗以 interactor 為準（完整順序見 [出題指南](Problem-Setting#interactor互動題cms-communication)）。
   - 正常結束時：時間 = `cpu_time − base_time`、記憶體 = `memory − base_memory`（KB），然後以 `judge` 身分執行 `checker <in> <out> <ans>`，依結束碼與 stderr 換算結果與分數（見 [出題指南](Problem-Setting#checker)）。judge_server 回報的 `cpu_time` 只包含 user time，不含 system time，大量系統呼叫的程式只會被 real time 上限擋下。
   - 若 codechecker 分數未滿，測資分數按比例縮放（`scoring.apply_codechecker()`）；0 分時原本 OK 的測資改為 codechecker 的結果，部分分數時改為 PARTIAL。
   - 每筆的輸入、輸出、答案以截斷後的版本存到 `data/submissions/<id>/testcases/<i>.in/.out/.ans` 供結果頁顯示。
   - 每 `judge.save_period` 筆呼叫一次 `save_result(False)`：寫回資料庫並在 Redis 發佈進度。
9. **計分**：`avg` 群組取平均；每個群組 `gained_score × group.score / top_score` 加總為 `total_score`。`simple_result`：全部 OK 則 `AC`（或 `pretest passed`），否則為出現過的結果代碼以 `/` 串接 + 分數百分比。
10. **自訂 summary**（題目有設定、且不是只跑 pretest 時）：`scoring.summary_meta()` 把各測資與群組的結果寫成 `summary_meta.json`，`tasks.run_summary()` 以 judge 使用者執行 summary（10 秒上限），`scoring.summary_verdict()` 解析它在 stdout 輸出的 JSON，取代 `total_score` 與 `simple_result`（`scoring.summary_simple_result()`），訊息存進 `SubmissionResult.summary_msg`。summary 失敗時丟出 `scoring.SummaryError`，由 `runner()` 判為 JE。格式見 [出題指南](Problem-Setting#自訂-summary)。
10. `save_result(True)`，`runner()` 再發佈 `completed`。

任何未處理的例外都會被 `runner()` 捕捉：提交標記為已完成的 `JE`（`simple_result` 也是 JE，狀態頁看得到），traceback 寫到 `data/logs/<log_uuid>.log`，並推送 `completed` 讓等待中的前端停止等待。`GET /api/submission` 回傳 `je: true`，管理者另外拿到 `log_uid`，前端提交頁會顯示 Judge Error 提示與錯誤紀錄連結。

## run_test()（自測）

`pid == "test"` 的提交走 `run_test()`：編譯後以固定 10 秒、1GB 的限制執行一次，輸出存成 `out.txt`、stderr 存成 `stderr.txt`，`simple_result` 為 `OK: <time>ms, <mem>B` 或錯誤描述。

## 即時進度推播

`pubs.py` 使用 Redis pub/sub，頻道為 `submission_info:<id>`：

- 評測端：`pub_submission_info(id, "progress" | "completed")`
- API 端：`GET /api/submission/wait` 回傳 `text/event-stream`，先送 `info: connected`，之後轉發每則訊息為 `data: <payload>`，收到 `completed` 或 60 秒後（cleaner timer）結束。提交若已完成則直接送 `completed`。
