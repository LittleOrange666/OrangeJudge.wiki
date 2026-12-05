# 出題指南

需要 `make_problems`（出題者）或 `admin` 權限。

## 基本概念

- **題目 ID（pid）**：題目的唯一識別，格式 `^[A-Za-z0-9_]{1,20}$`。建立時可留空，系統會自動分配數字 ID（從 1000 起）。
- **編輯中版本與發佈版本**：所有修改都作用在「編輯中」的副本（`data/preparing_problems/<pid>`）。只有在「發布更新」建立新版本時，才會編譯 checker 等程式、產生測資，並複製成正式版本（`data/problems/<pid>`）。**評測永遠使用最新的發佈版本**，所以改完記得發布。
- **擁有者**：建立者會成為題目擁有者，擁有者與管理者可以管理該題。
- **背景工作**：發布版本、產生測資、匯入 Polygon 會在背景執行；執行期間無法再做其他修改（API 回傳 503），頁面上會顯示背景工作的 log。

## 建立題目

前往「題目管理」（新版前端路徑 `/admin/problem`），輸入題目名稱（以及選填的 pid）後建立。建立時也可直接上傳一個以本系統格式匯出的 zip（見 [匯出與匯入](#匯出與匯入)），系統會匯入並自動發布「Initial version」。

建立後進入題目管理頁，共有以下分頁：

| 分頁 | 用途 |
|---|---|
| 基本訊息 | 標題、時間/記憶體限制、公開設定 |
| 語言 | 允許的語言、時間倍率 |
| 題敘 | 題目敘述與範例 |
| 題敘預覽 | 預覽渲染結果 |
| 檔案 | 公開檔案與題目程式檔 |
| 裁判 | checker、interactor、runner、codechecker、library、預設程式碼 |
| 測資 | 測資、子任務（群組）、生成器 |
| 發布更新 | 建立新版本、版本歷史 |
| 匯出與匯入 | 匯出/匯入本系統格式、匯入 Polygon |

## 基本訊息

| 欄位 | 說明 |
|---|---|
| 標題 | 題目名稱 |
| 時間限制 | 毫秒，250–20000 |
| 記憶體限制 | MB，4–2048 |
| AC 資訊（ac_info） | 通過時顯示給使用者的訊息 |
| 公開測資 | 是否讓解題者在提交結果中看到非範例測資的輸入/輸出/答案（比賽中的提交一律不公開） |
| 公開 checker 訊息 | 是否讓解題者看到 checker 的回饋訊息 |
| 公開題目 | 公開後題目會出現在題目列表。**至少要有一個發佈版本才能公開** |

## 語言

列出所有已安裝的語言（見 [語言管理](Languages)），可以：

- 勾選是否允許此語言提交
- 設定時間限制倍率（1–100 的整數），實際時限 = 時間限制 × 倍率

> 若啟用了 Runner，只有設定了 Runner 檔的語言可以提交。

## 題敘

題敘可以分段填寫：題目敘述、輸入說明、輸出說明、互動說明、配分、Note；也可以直接填「完整題敘」，此時會忽略分段內容。

- 類型可選 **Markdown**（預設）或 **LaTeX**。
  - Markdown 支援表格、fenced code、`$...$` / `$$...$$` 數學式等。
  - LaTeX 會透過 `htxelatex` 轉成 HTML（後端需安裝 TeX 環境）。
- 渲染後會自動組成「題目敘述 / 輸入說明 / 輸出說明 / 互動說明 / 配分 / Note」各節。
- **引用公開檔案**：在題敘中直接用檔名（不含 `/`），例如 `![](figure.png)` 或 `[附件](data.zip)`，會自動指向該題的公開檔案；以 `.pdf` 結尾的圖片會以 PDF 嵌入。
- **範例**：可以在題敘頁手動新增範例輸入/輸出（manual samples），也可以在「測資」中把測資標記為範例。

## 檔案

分為兩類：

- **公開檔案（public_file）**：任何能看題目的人都可以下載，用於題敘中的圖片、附件等。
- **題目檔案（file）**：checker、interactor、生成器、解答、runner、library 等程式檔，僅擁有者可見。
  - 可上傳或直接建立空檔後在線上編輯。
  - 每個檔案要指定語言（上傳時依副檔名自動判斷，否則預設 C++17）。編譯 checker 等程式時會用這個語言。
  - 檔名上限 100 字元。

## 裁判

### Checker

比對使用者輸出與答案的程式，必須設定。

- **預設 checker**：使用 [testlib](https://github.com/MikeMirzayanov/testlib) 內建的 checker（預設為 `lcmp.cpp`，逐行逐 token 比對）。常用的有：

  | checker | 說明 |
  |---|---|
  | `lcmp` | 逐行比對 token（預設） |
  | `wcmp` | 比對 token 序列 |
  | `fcmp` | 逐行完全比對 |
  | `ncmp` / `icmp` | 比對整數序列 / 單一整數 |
  | `rcmp4` / `rcmp6` / `rcmp9` | 浮點數比對（誤差 1e-4 / 1e-6 / 1e-9） |
  | `yesno` / `nyesno` | YES/NO 判斷 |

- **自訂 checker**：從題目檔案中選擇。以 testlib 撰寫時，呼叫方式為 `checker <input> <output> <answer>`（testlib.h 會自動放進編譯環境）。

Checker 的結束碼決定結果：

| 結束碼 | 結果 |
|---|---|
| 0 | OK（滿分） |
| 1 | WA |
| 2 | PE |
| 3 | FAIL（checker 本身判定失敗） |
| 4 | DIRT |
| 7 | POINTS：分數取 stderr 中 `points <分數>` 的數值 |

另外，若 checker 的 stderr 以 `partially correct` 開頭，則以**結束碼作為分數**。分數以「滿分 100」為基準計算（見 [子任務與計分](#子任務群組與計分)）。

### 題目類型

參考 [CMS 的 task types](https://cms.readthedocs.io/en/latest/Task%20types.html)，題目有三種類型（在「裁判」分頁的「題目類型」設定）：

| 類型 | 說明 |
|---|---|
| 一般（Batch） | 使用者程式讀 stdin、寫 stdout，再交給 checker 判定 |
| 互動（Communication） | 使用者程式與 interactor（CMS 的 manager）溝通，可設定同時執行 N 個使用者程式 |
| 只提交輸出（Output Only） | 選手下載所有輸入檔，自行產生輸出後上傳，以 checker 判定 |

### Interactor（互動題，CMS Communication）

選擇 interactor 檔案並將題目類型設為「互動」後，題目變成互動題。interactor 以 `interactor <輸入檔> <輸出檔> ...` 執行，輸出檔之後再交給 checker 判定。結果依下列順序決定：

1. 評測伺服器回報 interactor JE → JE。
2. 使用者程式 TLE / MLE / OLE / RF → 以使用者程式的結果為準（程式被終止後 interactor 通常只是讀到 EOF 而失敗，不應蓋掉真正的原因）。
3. interactor 逾時 → TLE（interactor 在等使用者程式，代表使用者程式不再回應）。
4. interactor 以非 0 結束碼結束 → WA，以 interactor 的 stderr 作為訊息（使用者程式其他的失敗，例如 RE、broken pipe，通常是 interactor 先結束造成的，所以以 interactor 為準）。
5. interactor 因 broken pipe（signal 13）結束 → WA（使用者程式太早結束）；因其他 signal 結束 → JE。
6. 以上皆否 → 依使用者程式的執行結果判定，正常結束再交給 checker。

**N = 1（預設）**：與以往相同（testlib 的 `registerInteraction` 可直接使用），使用者程式的 stdin/stdout 與 interactor 的 stdout/stdin 相連。

**N > 1**：同時執行 N 份使用者程式，對第 i 個程式（0-based）建立一對 FIFO：
- interactor 以 `interactor <輸入檔> <輸出檔> from_0 to_0 from_1 to_1 ... from_{N-1} to_{N-1}` 執行，stdin/stdout 為 `/dev/null`。`from_i` 是由使用者程式送往 interactor 的管線，`to_i` 是由 interactor 送往使用者程式的管線。
- interactor **必須對每一對依序先開啟 `from_i`（讀）、再開啟 `to_i`（寫）**，否則會卡死直到逾時。
- 第 i 個使用者程式以 `<執行指令> i` 執行（多一個參數為自己的編號），透過 stdin/stdout 與 interactor 溝通。
- 時間限制套用在**所有使用者程式 CPU 時間的總和**（與 CMS 相同）；每個程式各自也受時間/記憶體限制。顯示的記憶體用量是所有使用者程式的總和（同 CMS），但記憶體限制只檢查單一程式。
- 若使用 testlib，請呼叫 `registerInteraction(3, argv)`（只把前兩個參數交給 testlib），再自行以 `argv[3]` 起開啟 FIFO。

範例（C++，N 個程式各回傳一個數字，interactor 加總）：

```cpp
int main(int argc, char* argv[]) {
    registerInteraction(3, argv);
    int n = (argc - 3) / 2;
    std::vector<FILE*> fin(n), fout(n);
    for (int i = 0; i < n; i++) {
        fin[i] = fopen(argv[3 + 2 * i], "r");   // from_i：先開
        fout[i] = fopen(argv[4 + 2 * i], "w");  // to_i：後開
    }
    // ... 與各程式溝通，最後將結果寫入 tout 並以 quitf 結束
}
```

範例（Python，N 個程式串成一條鏈：輸入交給第 0 個，第 i 個的回答交給第 i+1 個，最後一個的回答寫入輸出檔）：

```python
import sys
# 注意：Python 的 sys.argv[0] 是程式本身，參數從 sys.argv[1] 開始
fin = open(sys.argv[1])            # 測資輸入
fout = open(sys.argv[2], "w")      # 輸出檔（之後交給 checker）
n = (len(sys.argv) - 3) // 2
frm, to = [], []
for i in range(n):
    frm.append(open(sys.argv[3 + 2 * i]))          # from_i：先開
    to.append(open(sys.argv[4 + 2 * i], "w"))      # to_i：後開
x = fin.readline().strip()
for i in range(n):
    to[i].write(x + "\n")
    to[i].flush()                  # 一定要 flush，否則對方讀不到而互相等待（TLE）
    x = frm[i].readline().strip()
fout.write(x + "\n")
```

N = 1 時 interactor **不會**收到 FIFO 參數，而是直接用 stdin/stdout 與使用者程式溝通（`sys.argv[1]`、`sys.argv[2]` 仍是輸入檔與輸出檔），同樣記得 `print(..., flush=True)`。

### Output Only（CMS OutputOnly）

將題目類型設為「只提交輸出」後：
- 所有測資（手動 + 生成，依群組排序）以 1 開始編號 k；建立版本時會把輸入打包成 `input_<k>.txt` 的 zip，選手可在題目頁面下載（`GET /api/problem/<pid>/inputs`）。
- 選手上傳 `output_<k>.txt`（可多選），或包含這些檔案的 zip。**沒有上傳的測資會沿用同一使用者在同一題（同一比賽）上一次提交的輸出**（與 CMS 相同）；都沒有則該筆判 WA。
- 每筆以 `checker <in> <out> <ans>` 判定，不計時間與記憶體；語言設定、Runner、codechecker 不適用。
- 單次提交的輸出檔總大小上限為 64 MB。

### Runner（grader）

啟用後，使用者的程式會與該語言對應的 Runner 檔一起編譯（Runner 原始檔會被命名為 `Runner` + 副檔名），常用於「實作函式」型題目。每個語言要分別指定 Runner 檔；沒有指定 Runner 的語言、或語言設定沒有 `compile_runner_cmd` 的語言都無法提交。

### Codechecker

在評測前檢查**原始碼**本身的程式（例如禁止使用某些函式）。呼叫方式為 `codechecker <原始碼路徑> <語言名稱>`，回傳規則與 checker 相同，結果會作為倍率乘到每筆測資的分數上；若 codechecker 判為 0 分，原本 OK 的測資也會變成 codechecker 的結果；若只給部分分數，原本 OK 的測資會變成 PARTIAL（提交結果顯示為 `PARTIAL <分數>%` 而不是 AC）。

模式：

- `disabled`：停用
- `public`：codechecker 的 stdout 會顯示給提交者
- `private`：只有擁有者/管理者看得到

### 自訂 summary

在「裁判」分頁選擇一個題目檔案作為 summary 程式（作法參考 TIOJ）。建立版本時會編譯它，評測時在所有測資跑完後執行一次，由它決定最終的結果與分數。只執行預測測試（pretest）或編譯錯誤的提交不會執行 summary。

呼叫方式為 `summary <meta.json>`，以 judge 使用者執行，最多 10 秒。`meta.json` 的內容：

```json
{
  "problem": "1001", "submission_id": 42, "username": "alice", "language": "C++17",
  "source_file": "/sandbox/.../a.cpp",
  "top_score": 100, "default_verdict": "WA", "default_score": 40.0,
  "testcases": [
    {"index": 1, "group": "sub1", "verdict": "OK", "score": 100, "time": 12, "memory": 3, "message": "ok", "sample": true},
    {"index": 2, "group": "sub2", "verdict": "SKIP", "score": 0, "time": 0, "memory": 0, "message": "Skipped", "sample": false}
  ],
  "groups": {"sub1": {"score": 40, "rule": "min", "dependency": [], "verdict": "OK", "gained_score": 40.0}}
}
```

- `default_verdict` / `default_score`：不使用 summary 時的結果（依一般子任務規則計算）。
- 每筆測資的 `score` 以 `top_score`（滿分 100）為基準，`time` 是毫秒、`memory` 是 KB，`verdict` 為 OK、WA、TLE、SKIP 等。
- `source_file` 是選手原始碼在沙盒內的路徑，judge 使用者可讀。

summary 要在 stdout 輸出一個 JSON 物件，三個欄位都可省略，省略時沿用預設值：

| 欄位 | 說明 |
|---|---|
| `verdict` | 最終結果：OK、PARTIAL、WA、TLE、MLE、RE、RF、PE、OLE。OK 但分數未滿分時改為 PARTIAL，PARTIAL 但滿分時改為 OK |
| `score` | 最終分數，以滿分 100 為基準，超出 0～100 的值會被截斷 |
| `message` | 顯示在提交結果頁的訊息（最多 10000 字元） |

summary 結束碼不為 0、逾時、輸出不是 JSON，或欄位格式不對時，提交會判為 Judge Error（錯誤原因寫在錯誤紀錄裡，管理者可在提交頁打開），修好 summary 並發布新版本後重新評測即可。summary 編譯錯誤時，建立版本會失敗。

### Library

選擇題目檔案中的檔案作為 library，評測時會被放進使用者程式的編譯目錄（例如提供標頭檔給使用者 `#include`）。

### 預設程式碼

為每個語言指定一個題目檔案作為使用者送出前的預設程式碼。

## 測資

### 加入測資

- **上傳 zip**：指定輸入與輸出副檔名（如 `.in` / `.out`），系統會配對同名檔案。檔名包含 `sample` 的測資自動標記為範例，包含 `pretest` 的自動標記為預測試。
- **手動新增**：輸入檔名與內容。
- 可刪除單筆或全部測資。

### 測資屬性

每筆測資可以設定：

- **範例（sample）**：會顯示在題目頁，提交結果中也一律可看到內容。
- **預測試（pretest）**：比賽啟用 pretest 時，比賽進行中只評這些測資（見 [比賽](Contests#pretest預測試)）。
- **群組**：所屬子任務。

修改後按儲存（測資順序也可以拖曳調整）。

### 子任務（群組）與計分

預設有一個 `default` 群組。可新增/刪除群組，並設定：

| 屬性 | 說明 |
|---|---|
| 分數 | 這個群組的配分 |
| 規則 `min` | 取群組內最低的測資分數（任一筆非滿分即失分）；一旦有測資 0 分，後續測資直接跳過（SKIP） |
| 規則 `avg` | 取群組內測資分數的平均 |
| 依賴 | 依賴的群組若得 0 分，本群組也標記為 SKIP。依賴不可成環 |

計分方式：每筆測資的分數以 100 為滿分；群組得分 = 群組（min 或 avg）分數 × 群組配分 / 100；總分為各群組得分加總。**所以各群組配分加總應為 100**。

### 生成器（generator groups）

可以用程式產生測資，在發布版本時自動執行：

- **生成器檔案（file1）**：輸出測資輸入到 stdout。
- **第二個檔案（file2）與類型**：
  - `sol`：以解答程式讀取輸入，產生答案（互動題會搭配 interactor 執行）
  - `gen`：以答案生成器（同樣的參數）產生答案
- **群組**：產生的測資所屬群組
- **指令**：每行一組參數（傳給生成器的命令列參數），每行產生一筆測資。建立時可指定「倍數」，指令中的 `{index}` 會被替換為 1…倍數，指令會重複對應次數。

產生的測資存在 `testcases_gen`，會接在手動測資之後評測。各生成器群組的狀態（成功/生成器 TLE/RE/官解錯誤等）會顯示在頁面上。也可以按「產生測資」手動觸發。

## 發布更新（版本）

輸入版本說明後建立版本。背景工作會依序：

1. 編譯 checker（以及 interactor、codechecker、summary）
2. 若有生成器，產生測資
3. 驗證 checker：把每筆測資的答案檔當成選手輸出，以 `checker <in> <ans> <ans>` 執行（同 Polygon）。只要有一筆不是滿分 OK（WA、PE、部分分、FAIL、逾時，或缺少輸入/答案檔），版本就建立失敗，log 會列出被拒絕的測資與 checker 訊息。互動題（非 output-only）的 checker 讀的是 interactor 的輸出，因此略過這一步。
4. 把編輯中的題目完整複製成正式版本

失敗時（例如 checker 編譯錯誤、檔案不存在、checker 不接受答案），可以在頁面上的 log 看到原因，「背景操作紀錄」分頁保留每次的完整 log。版本歷史會列出所有發佈過的版本。

## 匯出與匯入

### 本系統格式

「匯出」會下載一個 zip，內容：

```
info.json        # 題目所有設定（ProblemInfo）
statement.md
statement.html
file/            # 題目檔案
public_file/     # 公開檔案
testcases/       # 測資
```

「匯入」會讀取同樣格式的 zip，覆蓋題目設定與檔案（保留擁有者與「公開測資」設定）。可用於搬移題目或複製題目。

### Polygon

可匯入 Codeforces Polygon 的 package（zip，需含 `problem.xml`）。會匯入：名稱、時間/記憶體限制、群組與依賴、手動測資、checker、interactor、solutions、生成器等 executables，並以 main solution 建立對應的生成器群組。

> 限制：題敘不會匯入（需手動填寫）、附加檔案未匯入、匯入後的檔案語言預設為 C++17，可能需要手動調整。

### 從 QingdaoU OnlineJudge 匯入

OrangeJudge repo 中的 `import_tools/QingdaoUOnlineJudge.py` 可以登入一個 QDUOJ 站台，把題目下載並轉換成本系統格式的 zip（含題敘、範例、測資與子任務），再用「匯入」或「建立題目時上傳 zip」匯入。

## 自測

任何登入使用者都可以到「測試」頁（`/test`）選語言、輸入程式碼與 stdin 直接執行，時間上限 10 秒、記憶體上限 1GB，用於確認程式行為。
