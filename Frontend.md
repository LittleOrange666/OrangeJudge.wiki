# 前端結構

新版前端位於 [OrangeJudgeFrontend](https://github.com/LittleOrange666/OrangeJudgeFrontend)，使用 Vue 3（Composition API、`<script setup lang="ts">`）+ TypeScript + Vue Router + Pinia + Bootstrap 5，以 Vue CLI（webpack）建置。

## 目錄

```
src/
├── main.ts              # 建立 app、註冊 Pinia/Router/自訂指令，載入 server/judge 資訊
├── App.vue              # 版面（NavBar + router-view）
├── router/
│   ├── index.ts
│   └── routes.ts        # 所有頁面路由
├── views/               # 頁面（每個路由一個）
├── components/          # 子元件，依功能分資料夾
│   ├── admin/           # 管理頁分頁：UsersTab、ConfigTab、MakeUsersTab
│   ├── contest/         # 比賽頁分頁：IndexTab、StatusTab、StandingTab、EditTab、ParticipantTab
│   ├── problem/         # 題目管理分頁：GeneralInfo、Languages、Statement、StatementPreview、Files、Judge、Tests、Versions、Import
│   ├── settings/        # 個人設定分頁：Profile、Password、Api
│   ├── submission/      # 提交結果：ProblemResult、TestResult
│   ├── modals/          # 對話框
│   ├── CodeSubmit.vue   # 程式碼編輯與送出（CodeMirror）
│   ├── NavBar.vue
│   └── PageBar.vue      # 分頁列
├── stores/              # Pinia：auth（登入狀態）、serverInfo、judgeInfo（語言列表）、clientState
├── utils/
│   ├── tools.ts         # `api` 物件（axios 包裝）、錯誤處理、時間格式
│   ├── page.ts          # usePage()：分頁列表資料的 composable
│   ├── tab.ts           # useTab()：Bootstrap 分頁 + URL hash 同步、延遲載入
│   ├── standing.ts      # 記分板計算（ICPC/IOI、封榜）
│   ├── datatypes.ts     # 後端回傳資料的型別定義
│   ├── accounts.ts      # 權限判斷 computed
│   ├── modal.ts         # show_modal / double_check
│   └── constants.ts
└── directives/          # v-highlight（程式碼高亮）、v-math（呼叫 MathJax 3 排版數學式，MathJax 於 public/index.html 由 CDN 載入）、v-cancopy、v-my-click、v-my-submit
```

## 路由

| 路徑 | View | 說明 |
|---|---|---|
| `/` | IndexView | 首頁 |
| `/about` | AboutView | 評測環境說明（語言、編譯指令） |
| `/login`、`/signup` | LoginView、SignupView | |
| `/forget_password` | ForgetPasswordView | 以 email 驗證碼重設密碼（需啟用 SMTP） |
| `/user/:username` | UserView | 使用者頁面 |
| `/test` | TestView | 自測 |
| `/status` | StatusView | 解題動態 |
| `/problems`、`/problem/:pid` | ProblemsView、ProblemView | 題目列表與題目 |
| `/problem_sets`、`/problem_set/:set_id` | ProblemSetsView、ProblemSetView | 題單列表與題單（管理者可在頁面上新增、編輯、刪除，表單是 `components/ProblemSetForm.vue`） |
| `/submission/:sub_id` | SubmissionView | 提交結果（SSE 更新） |
| `/contests`、`/contest/:cid` | ContestsView、ContestView | 比賽 |
| `/virtual_register/:cid` | VirtualRegisterView | 模擬競賽報名（選開始時間） |
| `/contest/:cid/problem/:pid` | ContestProblemView | 比賽題目 |
| `/settings`、`/preferences` | SettingsView、PreferencesView | 帳號設定、偏好設定 |
| `/admin` | AdminView | 管理（root） |
| `/admin/problem`、`/admin/problem/:pid` | ProblemsManageView、ProblemManageView | 題目管理 |
| `/log/:log_id` | LogView | 錯誤 log |

## 呼叫 API

統一使用 `utils/tools.ts` 的 `api`：

```ts
import {api} from "@/utils/tools";

const data = await api.get("/problem/" + pid);              // GET，參數放 query
await api.put("/problem/" + pid + "/manage/general", {...}); // 自動轉成 FormData
```

- Base URL 固定為 `/api`，由 nginx（正式）或 devServer proxy（開發）轉到後端。
- 成功時回傳 `response.data.data`；失敗時拋出 `ApiError`（含後端的 `description`）。
- 需要原始回應（例如下載檔案、預覽 HTML）時直接用 `axios`。
- 題敘 HTML 一律經過 `utils/sanitize.ts` 的 `sanitizeStatement(html, cid?)`：DOMPurify 清理、保留 MathJax 的 `<script type="math/tex">`，並把題目檔案連結（`/api/problem/<pid>/file/<name>`，以及 v1.16 前題敘中的舊 `/problem_file/<pid>/<name>`）統一成 API 路徑，比賽中再加上 `?cid=`。
- 分頁列表用 `usePage<T>(path, args)`，回傳 `contents`、`loading`、`refresh` 等。

## 建置與部署

- `Dockerfile`：第一階段 `node:lts-alpine` 執行 `npm run build`，第二階段 `nginx:stable-alpine` 提供 `dist/`。
- `tools/entrypoint.sh`：啟動時以 `envsubst` 把 `BACKEND_LINK`、`WORKER_PROCESSES` 代入 `tools/default.conf`、`tools/nginx.conf`。
- nginx：`/api/`、`/swaggerui/` 代理到後端，其餘路徑 `try_files ... /index.html`（SPA）。
- `build_release.sh <version>`：建置並推送 `littleorange666/judge_frontend:<version>` 與 `latest`。

開發方式見 [開發指引](Development-Guide#前端開發)。
