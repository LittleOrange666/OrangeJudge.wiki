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

## 測試

測試使用 pytest，只能在 Linux / WSL 執行。目錄在 `tests/`，已知但還沒修的問題以 `@pytest.mark.xfail(strict=True)` 標記，修好後要拿掉 xfail。

### 單元與整合測試

```bash
tools/run_tests.sh
```

參數會轉給 pytest，例如 `tools/run_tests.sh tests/test_scoring.py -k dependency`。Windows 上：`wsl.exe -d Ubuntu -- bash /mnt/c/.../OrangeJudge/tools/run_tests.sh`。

- venv 預設在 `~/.venvs/orangejudge`，缺套件時自動安裝 `tools/requirements-dev.txt`（不要把 venv 放在 repo 內）。
- 不需要 Redis、judge_server 或網路：`tests/conftest.py` 在 session 開始時切到暫存工作目錄（modules 在 import 時就會讀寫 `data/`、`langs/`、`testlib/`），把 Redis 換成 fakeredis、SMTP 換成 stub，資料庫用 SQLite。
- fixture：`app`、`users`（root / admin / maker / maker2 / user，各有 API key）、`api`（自動帶 `api-key` header 的 test client）、`unique`（產生不衝突的名稱）。rate limiter 在測試中關閉。
- 比賽時間相關的測試用 `tests/test_contest_access.py` 的 `clock` fixture 凍結 `datas.datetime.now()`。
- `tests/test_datas.py` 會檢查 migration 與模型一致（upgrade 後比對 metadata），改模型後記得建立 migration。
- 改計分或結果判定時，一併修改 `modules/scoring.py` 與 `tests/test_scoring.py`。

### 端對端測試（E2E）

```bash
tools/run_e2e.sh
```

需要 docker，約 2～3 分鐘；只跑 E2E 用 `tools/run_e2e.sh tests/e2e`。

- 啟動 `docker-compose-e2e.yml`（compose 專案 `orangejudge-e2e`，不對外開 port，跑完會 `down -v`），裡面有一個全新的 judge_server，以及一個以 root 執行 pytest 的測試容器，兩者共用 sandbox volume。後端必須以 root 執行（沙盒靠 chown / chmod 隔離），所以 E2E 不直接在 WSL 用一般使用者跑。
- 測試映像以 `orange_judge` 映像為底（`tests/e2e/Dockerfile` 的 `BASE_IMAGE`），只提供依賴套件，程式碼以唯讀方式掛進容器；`tools/requirements.txt` 有改時要換成新的底層映像。judge_server 的版本用 `JUDGE_SERVER_VERSION` 指定，預設值要和 `docker-compose.yml` 一致。
- 題目透過 API 建立（`make_problem(testcases, general=..., files=..., setup=...)`：`files` 上傳私有檔，`setup` 依序送出 `/problem/<pid>/manage` 底下的設定請求），建立版本由真的背景 action runner 執行；提交用 `judge_code`（output-only 用 `judge_outputs`）送出後同步評測。
- 涵蓋：各種結果（AC / WA / TLE / MLE / RE / RF / CE）、special checker、codechecker、runner、library、子任務、output-only、互動題（N = 1 與 communication）。
- 測 CPU 時間的程式要用不經過系統呼叫的忙迴圈（例如輪詢 `CLOCK_MONOTONIC`），不要用 `clock()`：judge_server 只計 user time。

**其他語言**（`tests/e2e/test_languages.py`，沒安裝時略過）：先以 OrangeJudgeLangs 把每個語言的最新版裝到 OneDrive 等同步資料夾以外的地方（約 3GB），再指定 `E2E_LANGS_DIR` 執行，judge_server 與測試容器都會掛這個資料夾到 `/langs`：

```bash
tools/setup_e2e_langs.sh
```

```bash
E2E_LANGS_DIR=~/.cache/orangejudge-e2e/langs tools/run_e2e.sh
```

每個語言測 AC、CE、RE、TLE、MLE、建立子程序與寫檔（`runtime` seccomp 讓這些呼叫失敗，判為 RE），支援 runner 的語言（Go、Java）另測 runner。`setup_e2e_langs.sh` 可只裝部分語言，例如 `tools/setup_e2e_langs.sh go rust`；Python / Rust 的檔案屬於 root，刪除要透過容器（指令見腳本開頭註解）。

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
3. 需要在背景執行的工作：寫一個 `@background_actions.bind` 的函式（透過全域 `problem` 操作、用 `log()`/`end()` 回報），在 action 中以 `add_background_action({"action": "...", "pid": dat.pid, ...})` 排入。函式裡用 `server.custom_abort(code, msg)` 拒絕時，`msg` 會成為紀錄的失敗原因；其他例外由 `run_background_action()` 存成錯誤紀錄（`tools.save_error_log()`），紀錄裡只寫 log id。出題者在題目管理的「背景操作紀錄」分頁看得到每次工作的完整 log。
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

`orange_judge` 映像包含 `migrations/`，`main.py` 啟動時會先呼叫 `datas.upgrade_schema()` 把資料庫升級到最新 migration，再執行 `db.create_all()`：

- 空資料庫：依序套用全部 migration。
- 沒有 `alembic_version` 表的舊資料庫（以前只靠 `create_all()` 建立）：先 stamp 成 `datas.LEGACY_BASELINE_REVISION`（自動升級機制加入前的最後一個 revision），再往後升級；如果已經有最新的欄位，就直接 stamp 成 head。

新增 migration 後不需要手動處理正式環境，但 migration 必須在 SQLite 與 MariaDB 都能執行。`tests/test_datas.py` 的升級測試預設只跑 SQLite；設定 `ORANGEJUDGE_TEST_MYSQL_URL`（指向一個可清空的測試資料庫，例如 `mysql+pymysql://root:pw@localhost:3399/migtest`）時，也會在 MariaDB 上跑。

### 撰寫與資料庫互動的背景程式

非 request context（背景執行緒、Process）中必須使用 `with datas.SessionContext():`，它會建立 session、結束時 commit（例外時 rollback）。`datas.add()` / `datas.delete()` 只能在 `SessionContext` 中使用。巢狀的 `SessionContext` 會共用同一個 session。

## 發佈流程

1. 更新版本號：commit 訊息慣例為 `v<x.y.z> <說明>`。
2. 後端：

   ```bash
   ./build_release.ps1 <version>
   ```

   會建置一次映像並推送 `littleorange666/orange_judge:<version>`，再把同一個映像標為 `latest` 推送（兩個 tag 指向同一個 digest），任何一步失敗就中止。
3. 前端：更新 `package.json` 的 version，執行 `./build_release.sh <version>`。
4. 更新各 repo 的 `docker-compose.yml`（image tag 與 `ORANGEJUDGE_VERSION`，judge_server 的 tag 也一起），一鍵安裝的使用者可用 `update.py` 更新。
5. 發佈前建議跑一次 `tools/run_tests.sh` 與 `tools/run_e2e.sh`（見 [測試](#測試)）。

## 已知問題與注意事項

以下整理自 `dev_note.md` 與閱讀程式碼時發現的問題，修改相關功能時請留意：

**功能與正確性**

- 許多 Internal Server Error 沒有反饋給前端。
- 建立版本時沒有檢查 checker 能否正確檢查測資。
- 互動題的時間與空間計算：E2E 已涵蓋 TLE、MLE 與 communication 的 CPU 時間總和，但記憶體只取各程式的最大值，尚未與 CMS 的行為詳細比對。
- judge_server 的 `cpu_time` 只計 user time，大量系統呼叫的程式 CPU 時間會被低估（上游 QingdaoU Judger 的行為）。

**安全性**

- 出題者可能可以進行 XSS（題敘 HTML 過濾不完整）。
- 缺乏 DoS 防護（重要）。
- 各項操作應限制時限；帳號、名稱、出題檔名已有長度限制（`constants.py`），其他輸入（題敘、程式碼以外的文字欄位）只受請求大小上限約束。

**尚未實作**

- problem set、exam
- 更好的編輯器（自動縮排）
- Polygon 匯入的題敘與附加檔案
- 標準化計時
- Two-steps 題型、自訂 summary
