# 開發指引

給要修改 OrangeJudge 程式的維護者。先讀 [系統架構](Architecture) 與 [後端程式結構](Backend-Code-Structure)。

## 後端開發環境

後端只能在 Linux 上執行（Windows 可用 WSL）。評測伺服器、資料庫、Redis 用 docker 起，後端在本機用原始碼跑：

```bash
git clone --recursive https://github.com/LittleOrange666/OrangeJudge.git
```

```bash
cd OrangeJudge && pip3 install -r tools/requirements.txt
```

```bash
mkdir -p sandbox && docker-compose -f docker-compose-nobackend.yml up -d
```

```bash
MYSQL_DB=orangejudge MYSQL_USER=orangejudgeuser MYSQL_PASSWORD=orangejudgepassword MYSQL_HOST=localhost:3307 python3 main.py
```

或直接使用 `tools/server_runner.py`（需 root/sudo，會先重啟 `docker-compose-nobackend.yml`、殺掉占用 8080 的行程，再啟動 `main.py` 並提供 kill/restart 選單，crash 時自動重啟；Windows 上可用 `server_runner.bat` 經由 WSL 執行）。

注意事項：

- `testlib` 是 git submodule，記得 `--recursive` 或 `git submodule update --init`。
- `docker-compose-nobackend.yml` 把本機的 `./sandbox` 掛進評測伺服器，後端在本機也使用 `./sandbox`，兩者路徑才會對得上。
- 不設定 MySQL 環境變數時會用 SQLite（`data/data.sqlite`），適合快速測試。
- 開發時可在 `data/config.yaml` 把 `debug.single_secret` 設為 `true`，重啟後不用重新登入（**正式環境不要開**）。
- 只需要評測伺服器時可用 `tools/prepare_judger.sh`（建置 OrangeJudge_Judger 並啟動 `docker-compose-judgeronly.yml`）。

## 前端開發

```bash
cd orange-judge-frontend && npm install
```

```bash
npm run serve -- --port 8090
```

`vue.config.js` 的 devServer 會把 `/api`、`/swaggerui` 代理到 `http://localhost:8781`，請讓後端跑在這個連接埠（修改 `data/config.yaml` 的 `server.port`），或修改 proxy 目標。程式碼檢查：`npm run lint`。

## 實作指引

### 新增 API 端點

1. 在 `modules/routers/api/` 對應的檔案（或新檔案，並加到 `api/__init__.py` 的 import）取得 namespace `ns`。
2. 用 `request_parser(Form(...), Args(...), File(...))` 定義參數（會自動加上 `api-key`，Swagger 文件也會帶出）。
3. 用 `ns.model(...)` 定義回傳 `data` 的格式，搭配 `@marshal_with(ns, model)` 會自動包成 `{"status": "success", "data": ...}` 並登記錯誤回應格式。
4. 在 Resource 方法內：
   - `args = parser.parse_args()`
   - `user = get_api_user(args, required=Permission.xxx, require_login=...)` 取得使用者並檢查權限
   - 錯誤一律用 `server.custom_abort(code, "description")`
   - 回傳 `api_response({...})`
5. 寫入資料庫時包在 `with datas.SessionContext():` 中。

```python
my_input = request_parser(Form("name", "Name of something", required=True))
my_output = ns.model("MyOutput", {"message": fields.String()})

@ns.route("/something")
class Something(Resource):
    @ns.doc("do_something")
    @ns.expect(my_input)
    @marshal_with(ns, my_output)
    def post(self):
        """Do something."""
        args = my_input.parse_args()
        user = get_api_user(args, objs.Permission.make_problems)
        ...
        return api_response({"message": "OK"})
```

### 新增出題功能（problem action）

1. 在 `modules/problemsetting.py` 加一個函式並用 `@actions.bind` 註冊（函式名即 action 名）：

   ```python
   @actions.bind
   def my_action(form: ImmutableMultiDict[str, str], dat: Problem) -> str | Response:
       ...           # 修改 dat（ProblemInfo 欄位），離開時自動存到 new_data
       return "tests"  # 前端該重新整理的分頁
   ```

   會長時間佔用題目的 action 再加上 `@make_important`。
2. 在 `modules/routers/api/actions.py` 加一個 Resource，呼叫 `do_action(pid, "my_action", parser)`（會處理權限與背景工作檢查）。
3. 需要在背景執行的工作：寫一個 `@background_actions.bind` 的函式（透過全域 `problem` 操作、用 `log()`/`end()` 回報），在 action 中以 `add_background_action({"action": "...", "pid": dat.pid, ...})` 排入。
4. 前端在 `components/problem/` 對應分頁加入介面。

### 新增比賽功能（contest action）

同上，在 `modules/contests.py` 以 `@actions.bind` 註冊 `(form, cdat, dat) -> str`，再於 `routers/api/contest_actions.py` 以 `do_action(cid, ...)` 暴露。修改 `dat`（`ContestData`）後由 `do_action` 統一寫回。

### 新增題目/比賽/提交的欄位

- 存在 JSON 欄位中的資料：直接在 `objs.py` 對應的 dataclass 加欄位並給預設值即可，舊資料讀取時會自動補預設值，**不需要 migration**。
- 新的資料庫欄位：修改 `datas.py` 模型後建立 migration（見下方）。

### 新增系統設定

在 `config.py` 對應的類別加一個 `ConfigProperty("顯示名稱", 型別, 預設值[, "limit"/"limits"])`，管理頁面會自動產生表單。新類別要加進 `Config` 並匯出。若型別是頻率限制（`limit`/`limits`），儲存時（`routers/admin.py` 的 `update_config()`，API 也呼叫它）會驗證格式。

### 新增語言

只需要提供 `langs/<name>.json`（格式見 [語言管理](Languages)）以及評測伺服器內可用的編譯器/直譯器。若要可重複安裝，建議在 OrangeJudgeLangs 加一個安裝腳本（參考 `python.py`：用 `tools.Builder` 在 `littleorange666/builder` 容器內編譯到 `/langs/<name>/`，並寫出 json 與 base 檔）。

### 資料庫遷移

使用 Flask-Migrate（Alembic），遷移檔在 `migrations/versions/`。設定好資料庫環境變數後：

```bash
export FLASK_APP=main:app
```

```bash
flask db migrate -m "describe change"
```

```bash
flask db upgrade
```

（`tools/set_env.sh` 可設定開發用 MySQL 的環境變數並開一個 shell。）

### 撰寫與資料庫互動的背景程式

非 request context（背景執行緒、Process）中必須使用 `with datas.SessionContext():`，它會建立 session、結束時 commit（例外時 rollback）。`datas.add()` / `datas.delete()` 只能在 `SessionContext` 中使用。巢狀的 `SessionContext` 會共用同一個 session。

## 發佈流程

1. 更新版本號：commit 訊息慣例為 `v<x.y.z> <說明>`。
2. 後端：

   ```bash
   ./build_release.ps1 <version>
   ```

   會建置並推送 `littleorange666/orange_judge:<version>` 與 `latest`。
3. 前端：更新 `package.json` 的 version，執行 `./build_release.sh <version>`。
4. 更新各 repo 的 `docker-compose.yml`（image tag 與 `ORANGEJUDGE_VERSION`），一鍵安裝的使用者可用 `update.py` 更新。

## 已知問題與注意事項

以下整理自 `dev_note.md` 與閱讀程式碼時發現的問題，修改相關功能時請留意：

**功能與正確性**

- 許多 Internal Server Error 沒有反饋給前端。
- 建立版本時沒有檢查 checker 能否正確檢查測資。
- 互動題的時間與空間計算未經充分驗證。
- 驗題時會在解題動態洩漏題目名稱；比賽結束後仍可提問。
- 生成器群組類型為 `gen`（答案生成器）時，`generate_testcase()` 把答案生成器的輸出寫到了輸入檔（`in_file`）而非答案檔，`gen` 模式目前無法正確產生答案。
- 比賽批次加入參賽者 `add_participants()` 以 `ext == ".xlsx"` 判斷副檔名，但 `ext` 不含點，`.xlsx` 會被當成 CSV 解析而失敗（舊版 `/admin` 的批次建帳號沒有這個問題）。
- `GET /api/contest/<cid>/status` 的篩選參數定義為 form 欄位，以 GET 呼叫時無法使用。
- OrangeJudgeDeployNew 的 `install.py` 寫入 `JUDGE_TOKEN`，後端讀取的是 `JUDGE_SERVER_TOKEN`。
- 新版前端的「建立使用者」分頁尚未實作，修改使用者權限也只能使用舊版 `/admin`。

**安全性**

- 出題者可能可以進行 XSS（題敘 HTML 過濾不完整）。
- 缺乏 DoS 防護（重要）。
- 許多輸入缺乏長度限制（檔名、檔案大小、各種名稱、密碼…），各項操作也應限制時限。
- 密碼以未加鹽的 SHA-256 儲存。

**尚未實作**

- problem set、exam
- 完整的背景動作 log、judge error log
- 更好的編輯器（自動縮排）
- Polygon 匯入的題敘與附加檔案
- 標準化計時
- Two-steps、Output-only 題型、自訂 summary
