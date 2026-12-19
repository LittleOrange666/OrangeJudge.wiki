# API 使用說明

OrangeJudge 後端提供以 [Flask-RESTX](https://flask-restx.readthedocs.io/) 實作的 REST API，新版前端所有功能都是透過這組 API 完成，你也可以用它寫腳本自動化出題、提交或管理比賽。

- **Base URL**：`http://<主機>/api`
- **互動式文件（Swagger UI）**：`http://<主機>/api/api-docs`（列出所有端點、參數與回傳格式，可直接試打）

## 驗證方式

API 依序以下列方式辨識使用者：

1. **Session cookie**：已經透過網頁或 `POST /api/login` 登入（cookie 名稱 `OrangeJudgeSession`）。
2. **API key**：在 header 或 form 欄位帶 `api-key`。

產生 API key：登入後到「設定 → API」產生，或呼叫 `POST /api/accounts/gen_key`。**每次產生都會讓舊的 key 失效**，key 只會在產生時顯示一次。

```bash
curl -H "api-key: <你的 key>" http://localhost:8080/api/accounts/settings
```

部分端點允許匿名存取（例如公開題目列表），此時不帶 key 也可以。

> 錯誤回應一律是 JSON：`{"status": "error", "error_code": <HTTP 狀態碼>, "description": "..."}`（500 另有 `log_uid`）。

## 請求與回應格式

- 參數：GET 用 query string；POST/PUT/DELETE 用 **form-data**（`multipart/form-data` 或 `application/x-www-form-urlencoded`），上傳檔案用 multipart。
- 成功：

```json
{"status": "success", "data": { ... }}
```

- 失敗：

```json
{"status": "error", "error_code": 403, "description": "Login required"}
```

  缺少參數時會額外帶 `missing` 欄位；500 錯誤的 `description` 固定是 `500 Internal Server Error`（不含例外內容），另帶 `log_uid`，traceback 寫在 `data/logs/<log_uid>.log`，管理者可用 `GET /api/admin/log/<log_uid>` 查看，前端會把這個編號附在錯誤訊息後面。

- 分頁端點接受 `page`（預設 1）與 `page_size`（預設 12，最大 30），回傳 `page`、`page_count`、`show_pages`、`data`。
- 請求頻率受 `server.limits` 限制，超過回傳 429。

## 端點總覽

### 一般（`/api`）

| 方法 | 路徑 | 說明 | 權限 |
|---|---|---|---|
| GET | `/login` | 查詢登入狀態 | — |
| POST | `/login` | 登入（`username`+`password`，或 `api-key`），建立 session | — |
| DELETE | `/login` | 登出 | 登入 |
| POST | `/submission` | 提交：`lang`、`code`、`pid`，選填 `cid`。`pid=test` 為自測，另帶 `input`。Output Only 題改為上傳 `outputs`（可重複，`output_<k>.txt` 或其 zip），不需 `lang`/`code` | 登入 |
| GET | `/submission?submission_id=` | 提交詳細結果；`je` 表示評測系統出錯（Judge Error），此時管理者另外會拿到 `log_uid` | 本人/管理者 |
| GET | `/submission/wait?submission_id=` | SSE 串流，評測有進度時推送 `progress`，完成時推送 `completed`；閒置時每 5 秒送出 `: ping` 註解行；60 秒內未完成會送出 `info: timeout` 後結束（需重新連線）。每位使用者同時最多 3 條，超過回 429 | 本人/管理者 |
| GET | `/status` | 解題動態，可篩選 `user`、`pid`、`result`、`lang`，分頁 | — |
| POST | `/rejudge` | 重測：`idx`，比賽提交需帶 `cid` | 題目擁有者/比賽管理者/管理者 |
| POST | `/rejudge_all` | 批次重測：`pid`，選填 `cid`、`result`、`lang`、`user` | 同上 |
| GET | `/judge_info` | 可用語言、範例編譯/執行指令、工具鏈資訊（`language`、`version`、`version_detail`、`toolchain`） | — |
| GET | `/server_info` | 站名、版本、是否需要 email 驗證 | — |

### 帳號（`/api/accounts`）

| 方法 | 路徑 | 說明 |
|---|---|---|
| POST | `/signup` | 註冊：`email`、`user_id`、`password`、`password_again`，啟用 SMTP 時需 `verify` |
| POST | `/get_code` | 寄送 email 驗證碼：`email` |
| GET | `/settings` | 目前使用者的資料與權限 |
| PUT | `/settings/profile` | 修改顯示名稱：`display_name` |
| PUT | `/settings/password` | 修改密碼：`old_password`、`new_password` |
| POST | `/gen_key` | 產生新的 API key（回傳 `api_key`） |
| POST | `/forget_password` | 重設密碼：`email`、`verify`、`password` |
| GET | `/user/<username>` | 使用者公開資訊 |

### 題目（`/api/problem`）

| 方法 | 路徑 | 說明 | 權限 |
|---|---|---|---|
| GET | `` | 題目列表；`manageable=true` 列出可管理的題目 | — |
| POST | `` | 建立題目：`name`，選填 `pid`、`zip_file`（本系統格式，會自動匯入並發布） | 出題者 |
| GET | `/<pid>` | 題目內容（題敘、限制、可用語言等） | — |
| GET | `/<pid>/file/<filename>` | 下載公開檔案，比賽中帶 `cid` | — |
| GET | `/<pid>/inputs` | Output Only 題：下載所有輸入（`input_<k>.txt` 的 zip），比賽中帶 `cid` | — |
| GET | `/<pid>/manage` | 題目完整管理資訊 | 擁有者/管理者 |
| GET | `/<pid>/manage/preview?type=&name=` | 預覽/下載：`type` 為 `statement`、`public_file`、`file`、`testcases`、`testcases_gen` | 擁有者/管理者 |
| GET | `/<pid>/actions` | 背景工作紀錄（新到舊）：`actions` 為 `{idx, action, completed, success}` 的清單 | 擁有者/管理者 |
| GET | `/<pid>/actions/<idx>` | 單一背景工作與完整 `log`；失敗時 log 最後一行是 `failed: <原因>`，非預期例外只寫 `internal error (log id: ...)`，traceback 在錯誤紀錄裡；不存在回 404 | 擁有者/管理者 |

### 題目管理（`/api/problem/<pid>/manage`）

全部需要題目擁有者或管理者權限。有背景工作進行中時回傳 503。成功回傳的 `view_hint` 指出前端應重新整理的分頁。

| 方法 | 路徑 | 說明（form 欄位） |
|---|---|---|
| PUT | `/general` | 基本訊息：`title`、`ac_info`、`timelimit`、`memorylimit`、`show_testcase`(yes/no)、`show_checker`(yes/no) |
| PUT | `/public` | 公開/取消公開：`public`(on/off) |
| PUT | `/language` | 語言：`lang_check_<語言>`(on/off)、`lang_mul_<語言>`(整數) |
| PUT | `/statement` | 題敘：`samples`(JSON，`[[輸入,輸出],...]`)、`statement_full` 或 `statement_main`/`_input`/`_output`/`_interaction`/`_scoring`/`_note`、`statement_type`(md/latex) |
| POST / DELETE | `/file/public` | 上傳公開檔案 `files` / 刪除 `filename` |
| POST | `/file/private` | 上傳題目檔案 `files`，或以 `filename` 建立空檔 |
| PUT / DELETE | `/file/private` | 儲存檔案內容 `filename`、`content`、`type`(語言) / 刪除 `filename` |
| PUT | `/checker` | `checker_type`(my/default)、`my_checker` 或 `default_checker` |
| PUT | `/problem_type` | 題目類型 `problem_type`(batch/communication/output_only)，選填 `interact_num` |
| PUT | `/interactor` | `my_interactor`、`enable_interactor`(on/off)，選填 `interact_num`（互動程式數量 N，1–64） |
| PUT | `/codechecker` | `my_codechecker`、`codechecker_mode`(disabled/public/private) |
| PUT | `/runner` | `enable_runner`(on/off)、`my_runner_<語言>` |
| PUT | `/sample` | 預設程式碼：`my_sample_<語言>` |
| POST / DELETE | `/library` | 加入 `library` / 移除 `name` |
| POST / DELETE | `/testcase` | 新增單筆：`input_name`、`output_name`、`input_content`、`output_content` / 刪除：`idx` |
| POST | `/testcases` | 上傳 zip：`zip_file`、`input_ext`、`output_ext` |
| PUT | `/testcases` | 修改屬性與順序：`modify`（JSON，`[[原索引, sample, pretest, 群組], ...]`，需涵蓋所有測資） |
| DELETE | `/testcases` | 刪除全部測資 |
| POST / DELETE | `/group` | 新增 / 刪除群組：`name` |
| PUT | `/group` | 儲存群組：`score_<群組>`、`rule_<群組>`(min/avg)、`dependency_<i>_<j>`（第 i 個群組依賴第 j 個） |
| POST | `/generate` | 立即產生測資（背景） |
| POST | `/generate/group` | 新增生成器群組：`file1`、`file2`、`group`、`type`(sol/gen)、`mul`、`cmds`（換行分隔） |
| PUT / DELETE | `/generate/group` | 修改（加 `idx`） / 刪除生成器群組：`idx` |
| PUT | `/summary` | 自訂 summary：`my_summary`（題目檔案名稱，空字串表示使用預設計分；檔案不存在回 404） |
| POST | `/version` | 發布新版本：`description`（背景） |
| PUT | `/import/polygon` | 匯入 Polygon package：`zip_file`（背景） |
| PUT | `/import/standard` | 匯入本系統格式：`zip_file` |
| GET | `/export/standard` | 匯出本系統格式 zip |

### 題單（`/api/problem_set`）

題單由管理者建立，把公開題目分類；所有人（包括未登入）都可以瀏覽。題目清單只顯示目前仍公開的題目。

| 方法 | 路徑 | 說明 | 權限 |
|---|---|---|---|
| GET | `` | 所有題單：`data` 為 `{id, name, description, problem_count}` 的清單 | 任何人 |
| POST | `` | 建立題單：`name`（1～120 字）、`description`（最多 5000 字）、`problems`（題目 ID，以空白、逗號或換行分隔，依顯示順序，最多 500 題，重複的只保留第一個）；回傳 `id` | 管理者 |
| GET | `/<id>` | 題單內容：`problems` 為公開題目 `{pid, name}`；管理者另外拿到 `pids`（存著的完整清單，包括已不公開的題目） | 任何人 |
| PUT | `/<id>` | 以同樣的欄位整個取代題單 | 管理者 |
| DELETE | `/<id>` | 刪除題單（題目本身不受影響） | 管理者 |

`problems` 裡有不存在或未公開的題目時回傳 400（`Not public problems: ...`）。

### 比賽（`/api/contest`）

| 方法 | 路徑 | 說明 | 權限 |
|---|---|---|---|
| GET | `` | 比賽列表（分頁） | — |
| POST | `` | 建立比賽：`contest_name`（回傳 `contest_id`） | 出題者 |
| GET | `/<cid>` | 比賽資訊、題目、公告、目前狀態 | 依比賽存取規則 |
| GET | `/<cid>/status` | 比賽解題動態，可篩選 `user`、`pid`、`result`、`lang` | 同上 |
| POST | `/<cid>/register` / `/<cid>/unregister` | 報名 / 取消報名 | 登入 |
| GET | `/<cid>/participants` | 參賽者列表 | — |
| POST | `/<cid>/virtual` | 虛擬參賽：`start_time`（`YYYY-MM-DD HH:MM`） | 登入 |
| GET | `/<cid>/standing` | 記分板原始資料 | 依設定 |
| POST | `/<cid>/questions` | 提問：`title`、`content` | 登入 |
| POST | `/<cid>/submissions/<sub_id>/reject` | 拒絕某筆提交 | 比賽管理者 |
| GET | `/<cid>/problem/<pid>` | 比賽中的題目（`pid` 為 A、B…） | 依比賽存取規則 |

### 比賽管理（`/api/contest/<cid>/manage`）

需要比賽擁有者或管理者。

| 方法 | 路徑 | 說明（form 欄位） |
|---|---|---|
| GET | `/settings` | 取得設定 |
| PUT | `/settings` | `contest_title`、`start_time`、`elapsed_time`、`rule_type`(icpc/ioi)、`pretest_type`(all/last/no)、`practice_type`(no/private/public)、`register_type`(yes/no)、`show_standing`(yes/no)、`show_contest`(yes/no)、`freeze_time`、`unfreeze_time`、`penalty` |
| POST | `/problem` | 加入題目：`pid` |
| DELETE | `/problem` | 移除題目：`idx`（A、B…） |
| PUT | `/problem` | 調整順序：`order`（逗號分隔的索引） |
| POST | `/participant` | 加入參賽者：`username`，或上傳 `file`（csv/xlsx） |
| DELETE | `/participant` | 移除參賽者：`username` |
| POST | `/announcement` | 發佈公告：`title`、`content` |
| DELETE | `/announcement` | 刪除公告：`id` |
| PUT | `/announcement` | 回覆提問：`id`、`content`、`public`(yes/no) |

### 管理（`/api/admin`）

| 方法 | 路徑 | 說明 | 權限 |
|---|---|---|---|
| GET | `/config` | 取得系統設定（含欄位說明與型別） | root |
| PUT | `/config` | 儲存系統設定：`config`（JSON），重啟後生效 | root |
| POST | `/stop` | 關閉伺服器 | root |
| GET | `/users` | 使用者列表，可用 `username` 模糊搜尋，分頁 | root |
| PUT | `/users` | 修改使用者：`username`、`display_name`，選填 `password`（空字串為不修改）、`permissions`（`;` 分隔，只套用 `admin`、`make_problems`） | root |
| POST | `/users/parse` | 解析 `file`（csv/xlsx），回傳可建立的 `users` 與已存在的 `existed`，不會建立帳號 | root |
| POST | `/users` | 批次建立：`users`（JSON，`[[username, password, email?, display_name?], ...]`），回傳 `created` 數量 | root |
| GET | `/log/<log_id>` | 查看錯誤 log | admin |

## 範例：用腳本提交並等待結果

```python
import requests

BASE = "http://localhost:8080/api"
HEADERS = {"api-key": "<你的 key>"}

code = open("a.cpp").read()
r = requests.post(f"{BASE}/submission", headers=HEADERS,
                  data={"lang": "C++17", "pid": "1000", "code": code})
sid = r.json()["data"]["submission_id"]

# 等待評測完成（SSE）
with requests.get(f"{BASE}/submission/wait", headers=HEADERS,
                  params={"submission_id": sid}, stream=True) as s:
    for line in s.iter_lines(decode_unicode=True):
        if line.startswith("data:") and "completed" in line:
            break

res = requests.get(f"{BASE}/submission", headers=HEADERS,
                   params={"submission_id": sid}).json()["data"]
print(res["simple_result"], res["result"].get("total_score"))
```

## 範例：建立題目並上傳測資

```bash
curl -H "api-key: $KEY" -F name="A+B Problem" -F pid=aplusb http://localhost:8080/api/problem
```

```bash
curl -X POST -H "api-key: $KEY" -F zip_file=@tests.zip -F input_ext=.in -F output_ext=.out http://localhost:8080/api/problem/aplusb/manage/testcases
```

```bash
curl -X POST -H "api-key: $KEY" -F description="first version" http://localhost:8080/api/problem/aplusb/manage/version
```

> 一個題目同時只能有一個背景工作，建立版本後需等它完成才能再做其他修改。
