# 資料模型與儲存

OrangeJudge 的資料分成三處：

1. **關聯式資料庫**：使用者、提交、題目、比賽等的索引資料，以及大量以 JSON 欄位存放的設定。
2. **檔案系統 `data/`**：原始碼、測資、題目檔案、題敘、log。
3. **Redis**：登入 session（`session:` 前綴）、頻率限制（`limiter:` 前綴）、評測進度 pub/sub。

## 資料庫選擇

`modules/datas.py` 依環境變數決定：

1. `MYSQL_DB`、`MYSQL_USER`、`MYSQL_PASSWORD`、`MYSQL_HOST` 都存在 → `mysql+pymysql://...`
2. 否則 `POSTGRES_*` 都存在 → `postgresql+psycopg2://...`
3. 否則 SQLite `data/data.sqlite`

啟動時 `db.create_all()` 會建立缺少的表；欄位變更需用 migration（見 [開發指引](Development-Guide#資料庫遷移)）。

## 資料表

### `users`（`datas.User`）

| 欄位 | 說明 |
|---|---|
| `id` | PK |
| `username` | 唯一，小寫 |
| `display_name` | 顯示名稱 |
| `email` | 唯一 |
| `password_sha256_hex` | 舊版未加鹽的密碼 SHA-256；改用 `password_hash` 後清空 |
| `password_hash` | 加鹽的密碼雜湊（werkzeug 格式，scrypt）；舊帳號在下次登入時自動升級 |
| `permissions` | `;` 分隔的權限代號（`root`、`admin`、`make_problems`） |
| `api_key` | API key 的 SHA-256（可為空） |
| `owner_id` | 保留欄位 |

### `problems`（`datas.Problem`）

| 欄位 | 說明 |
|---|---|
| `id` | PK |
| `pid` | 題目 ID，唯一 |
| `name` | 名稱 |
| `data` | JSON，**發佈版本**的 `ProblemInfo` |
| `new_data` | JSON，**編輯中**的 `ProblemInfo` |
| `is_public` | 是否公開 |
| `user_id` | 建立者 |
| `editing` / `edit_time` | 是否有重要編輯進行中 / 最後編輯時間 |

`pid="test"` 的題目是系統建立的自測用佔位題。

### `submissions`（`datas.Submission`）

| 欄位 | 說明 |
|---|---|
| `id` | PK，也是 `data/submissions/<id>/` 的資料夾名 |
| `source` | 原始碼檔名（`Main.<ext>`） |
| `time` | 提交時間 |
| `user_id` / `problem_id` / `pid` | 提交者 / 題目 |
| `contest_id` / `period_id` | 所屬比賽 / 時段（`period_id` 只有在時段進行中才會設定） |
| `language` | 語言 branch 名稱 |
| `completed` / `running` | 評測狀態 |
| `just_pretest` | 是否只跑 pretest |
| `result` | JSON，`SubmissionResult` |
| `data` | JSON，`SubmissionData`（自測輸入輸出檔名、JE 旗標與 log uuid） |
| `ce_msg` | 編譯訊息 |
| `simple_result` / `simple_result_flag` | 顯示用的簡要結果 / 結果代碼（供篩選） |
| `queue_position` | 佇列序號 |

### `contests`（`datas.Contest`）

| 欄位 | 說明 |
|---|---|
| `id` / `cid` | PK / 比賽 ID（數字字串） |
| `name` | 名稱 |
| `data` | JSON，`ContestData` |
| `main_period_id` | 正式比賽的時段 |
| `hidden` | 是否隱藏 |
| `user_id` | 建立者 |

### `periods`（`datas.Period`）

比賽的時段。正式比賽一個，每個虛擬參賽的開始時間各一個（`is_virtual=True`，同一開始時間的虛擬參賽者共用）。欄位：`start_time`、`end_time`、`running`、`ended`、`judging`、`is_virtual`、`contest_id`。

### `announcements`（`datas.Announcement`）

比賽公告與提問：`title`、`content`、`time`、`user_id`、`contest_id`、`question`（是否為提問）、`reply`、`reply_name`、`public`。

### `problem_sets`（`datas.ProblemSet`）

管理者建立的題單：`name`、`description`（Text）、`problems`（JSON，依顯示順序的 pid 清單）。加入時只接受公開題目；之後被刪除或改成不公開的題目仍留在清單裡，但讀取時會被濾掉（`routers/api/problem_sets.public_problems()`）。

## JSON 欄位的資料類別（`modules/objs.py`）

所有 JSON 欄位都對應一個 `@my_dataclass` + `metaclass=DataMeta` 的類別。`DataMeta` 會自動產生 `__post_init__`，把 dict/list/str 轉回巢狀 dataclass 與 Enum；`my_dataclass` 會忽略未知的鍵（方便新增/刪除欄位而不破壞舊資料）。存回時用 `objs.as_dict()`（Enum 轉成 value）。ORM 模型以 property 包裝（例如 `Problem.datas` / `Problem.new_datas`、`Submission.results`），setter 會呼叫 `flag_modified` 確保 SQLAlchemy 偵測到變更。

> 修改 JSON 物件後必須**重新賦值**（`pdat.datas = info`）才會寫回資料庫，直接改 `pdat.datas.xxx` 不會生效（每次存取 property 都會建新物件）。

### `ProblemInfo`

主要欄位：`name`、`timelimit`（ms，字串）、`memorylimit`（MB，字串）、`testcases` / `testcases_gen`（`Testcase` 列表）、`users`（擁有者）、`statement`（`Statement`）、`files`（`ProgramFile`：檔名+語言）、`checker_source`（`ProgramPtr`：`my`/`default` + 檔名）、`checker`（`ExecPtr`：編譯後檔名+語言）、`is_interact` / `interact_num`（互動程式數量 N）/ `interactor_source` / `interactor`、`output_only`（Output Only 題）、`codechecker_source` / `codechecker` / `codechecker_mode`、`groups`（`TestcaseGroup`：score、rule、dependency）、`manual_samples`、`languages`、`language_multipliers`、`public_testcase`、`public_checker`、`gen_groups`（`GenGroup`）、`runner_enabled` / `runner_source`、`library`、`default_code`、`versions`（`ProblemVersion`）、`top_score`（固定 100）、`ac_info`、`summary_source` / `summary`（自訂 summary 程式，空字串表示預設計分）。

### `ContestData`

`name`、`users`（擁有者）、`problems`（`{"A": ContestProblem(pid, name), ...}`）、`start`（timestamp）、`elapsed`（分鐘）、`type`（icpc/ioi）、`can_register`、`standing`（public、start_freeze、end_freeze）、`pretest`、`practice`、`participants`、`virtual_participants`（`{username: period_id}`）、`penalty`。

### `SubmissionResult`

`results`（每筆 `TestcaseResult`：result、info、time、mem、score、has_output、sample…）、`group_results`（`GroupResult`）、`CE`、`total_score`、`protected`、`codechecker_msg`、`summary_msg`（自訂 summary 的訊息）。

## 檔案系統配置

```
data/
├── config.yaml
├── TOKEN
├── problems/<pid>/                 # 發佈版本（建立版本時整份從 preparing_problems 複製）
├── preparing_problems/<pid>/       # 編輯中版本
│   ├── file/                       # 題目程式檔
│   ├── public_file/                # 公開檔案
│   ├── testcases/                  # 手動測資
│   ├── testcases_gen/              # 生成測資
│   ├── statement.md / statement.html
│   ├── <編譯後的 checker/interactor/codechecker>
│   ├── actions/<idx>.json|.log     # 背景工作狀態與 log
│   └── background_action_cnt
├── submissions/<id>/
│   ├── Main.<ext>                  # 原始碼
│   ├── info.yml
│   ├── in.txt / out.txt / stderr.txt   # 自測
│   ├── codechecker_result.txt
│   └── testcases/<i>.in|.out|.ans  # 截斷後的測資與輸出
├── contests/<cid>/standings.json
├── logs/<uid>.log                  # 500 錯誤與 JE 的 traceback
├── mariadb/  redis/                # 容器資料
└── data.sqlite                     # 使用 SQLite 時
```

`tmp/`（容器內為 tmpfs）放暫存檔，例如匯出 zip。
