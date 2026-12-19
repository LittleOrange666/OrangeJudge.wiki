# 語言管理

OrangeJudge 支援的程式語言完全由 `langs/` 資料夾決定。這個資料夾以唯讀方式掛進 `judge_backend` 與 `judge_server`，後端啟動時讀取其中所有 `*.json`，每個 json 內的每個 branch 就是一個可選的語言（例如 `C++17`）。

**新增或修改語言後需重啟服務。**

## 使用 OrangeJudgeLangs 安裝語言

[OrangeJudgeLangs](https://github.com/LittleOrange666/OrangeJudgeLangs) 提供：

- `langs/`：預設語言設定（C99/C11/C17/C23/C2y、C++11/14/17/20/23/26、PlainText），使用評測伺服器映像檔內建的 gcc/g++（judge_server 1.7.0 起為 ubuntu:26.04 的 GCC 15）。C2y、C++26 標準尚未定案，在關於頁面標示為實驗性
- 安裝腳本：在 `littleorange666/builder` 容器內下載並編譯語言環境，輸出到 `./langs/<語言>/`，並產生對應的 json

| 腳本 | 語言 | 來源 |
|---|---|---|
| `python.py` | CPython 3.x（可選多個版本） | python.org 原始碼編譯 |
| `pypy.py` | PyPy | pypy.org |
| `java.py` | Java（多版本） | 預編譯 JDK |
| `rust.py` | Rust | 官方發行版 |
| `go.py` | Go（多版本） | go.dev 預編譯版 |
| `javascript.py` | JavaScript（Node.js，多版本） | nodejs.org 預編譯版 |
| `typescript.py` | TypeScript（多版本） | npm 上的 typescript + @types/node，以已安裝的 Node.js 執行 |

在部署資料夾（有 `langs/` 的位置）執行，例如：

```bash
python3 OrangeJudgeLangs/python.py
```

腳本會列出偵測到的版本，輸入要安裝的版本（逗號分隔）即可；重複執行會保留先前安裝的版本。一鍵安裝的 `install.py` 選單中也可以直接選擇 `install <語言>`。腳本需要 `requests`、`beautifulsoup4`、`tqdm`，`python.py` 與 `rust.py` 另外需要 docker。

- 輸入也可以用管線餵入（例如 `printf '1\n' | python3 OrangeJudgeLangs/go.py`），builder 容器內的指令不需要 TTY；任何一步失敗都會直接中止，不會寫出指向不存在執行檔的 json。
- `python.py` 會略過 python.org 上還沒有原始碼發行版的版本（只有 pre-release 的資料夾），並以 `make -j` 平行編譯。`littleorange666/builder` 內含 zlib / bz2 / lzma / sqlite3 的標頭檔，編出來的 CPython 才有這些模組（2026-12 前的 builder 映像沒有，用舊映像裝的 Python 需要重新安裝）。
- 環境變數 `ORANGEJUDGE_BUILDER_IMAGE` 可改用其他 builder 映像（例如本機測試建置的版本）。
- `python.py` 與 `rust.py` 在容器內以 root 建置，`langs/python`、`langs/rust` 的檔案屬於 root。
- `rust.py` 安裝的每個版本都有 `Rust<版本>`（2021 edition）；1.85 以上另外有 `Rust<版本>-2024`（2024 edition）。舊版安裝的 branch 會自動補上 `"edition": "2021"`。
- judge_server 1.7.0 起以 ubuntu:26.04 為基底（glibc 2.43）。langs 要用同一版的 `littleorange666/builder`（OrangeJudgeLangs 的 `Dockerfile`）重新安裝；用 22.04 builder 裝的語言多半還能跑，但不保證。

## 語言設定檔格式

以 `langs/cpp.json` 為例：

```json
{
    "name": "C++",
    "require_compile": true,
    "source_ext": ".cpp",
    "exec_name": "{0}",
    "compile_cmd": ["g++", "-O2", "-w", "-fmax-errors=3", "-lm", "{arg}", "{0}", "-o", "{1}"],
    "compile_runner_cmd": ["g++", "-O2", "-w", "-fmax-errors=3", "-lm", "{arg}", "{0}", "{2}", "-o", "{3}"],
    "exec_cmd": ["{0}"],
    "branches": {
        "C++11": {"arg": "-std=c++11"},
        "C++17": {"arg": "-std=c++17"}
    },
    "default_branch": "C++17",
    "seccomp_rule": "c_cpp"
}
```

| 欄位 | 必填 | 說明 |
|---|---|---|
| `name` | ✓ | 語言名稱 |
| `require_compile` | ✓ | 是否需要編譯 |
| `source_ext` | ✓ | 原始碼副檔名（提交的檔案會命名為 `Main` + 副檔名） |
| `exec_name` | 編譯型 | 編譯產物檔名樣板，`{0}` 為原始碼主檔名 |
| `compile_cmd` | 編譯型 | 編譯指令，`{0}` 原始碼路徑、`{1}` 產物路徑 |
| `compile_runner_cmd` | 選填 | 與 Runner（grader）一起編譯的指令：`{0}` 使用者原始碼、`{1}` 使用者產物、`{2}` Runner 原始碼、`{3}` Runner 產物。沒有此欄位的語言無法用在啟用 Runner 的題目 |
| `exec_cmd` | ✓ | 執行指令，`{0}` 產物路徑、`{1}` 產物主檔名、`{folder}` 產物所在資料夾 |
| `branches` | ✓ | 各版本；物件內的鍵值可在所有指令樣板中以 `{鍵}` 引用（如 `{arg}`） |
| `default_branch` | ✓ | 預設版本 |
| `seccomp_rule` | 選填 | `c_cpp`、`c_cpp_file_io`、`general`（預設）、`golang`、`node`、`runtime`、`none`。`runtime` 允許多執行緒，但建立子程序、執行其他程式、socket、寫檔、對其他程序送 signal 都會回傳錯誤，OrangeJudgeLangs 安裝的語言都使用它；`golang`、`node` 擋不住經由 `clone3` 建立的子程序，不建議再使用 |
| `base_name` | 選填 | 量測基準用程式的檔名樣板，預設為 `base_<json 檔名>` |
| `executables` | 選填 | 此語言用到的執行檔路徑（供評測伺服器使用） |
| `info` | 選填 | 關於頁面「工具鏈資訊」顯示的靜態資訊，`{"鍵": "值"}`；branch 內也可以放 `info` 覆蓋或補充。值可以用 branch 參數（如 `{arg}`）。前端會翻譯已知的鍵：`compiler`、`stdlib`、`implementation`、`vendor`、`runtime`、`build`、`edition`、`status`、`jvm_flags`、`tsc_flags`；值為 `experimental` 時顯示為「實驗性」 |
| `version_cmd` | 選填 | 印出工具鏈版本的指令（可用 branch 參數）。後端啟動時在 judge_server 以 root 執行一次（相同指令的 branch 共用結果，逾時 10 秒），stdout（空的話取 stderr）的第一行是版本、全部輸出是完整版本資訊，由 `/api/judge_info` 的 `version`、`version_detail` 回傳 |
| `memory_limit_check_only` | 選填 | 設為 `true` 時不以 `RLIMIT_AS`（2 × 記憶體限制）限制位址空間，改為比較實際使用量（RSS），位址空間上限放寬為 2 × 記憶體限制 + 4GB。Go、Node.js、JVM 等啟動時會預留大量虛擬記憶體的執行環境需要開啟 |

## 基準資源量測

若 `judge.test_langs` 為 `true`，後端啟動時會對每個語言 branch 編譯並執行 `langs/<json 檔名>/<base_name><source_ext>`（通常是空程式），記錄其 CPU 時間（取 90%）與記憶體。之後評測時回報的時間與記憶體會**扣除這個基準值**，讓直譯式語言的啟動成本不會算到使用者頭上。若基準檔不存在則不扣除。

## 題目層級的語言限制

出題者可以在題目的「語言」分頁中：

- 勾選允許使用的語言（未設定時預設允許）
- 為每個語言設定時間限制倍率（1–100 的整數）

詳見 [出題指南](Problem-Setting#語言)。
