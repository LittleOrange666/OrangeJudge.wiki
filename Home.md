# OrangeJudge Wiki

OrangeJudge 是一套自製的程式解題評測系統（Online Judge），支援題目管理、子任務計分、自訂 checker / interactor / runner、ICPC 與 IOI 比賽、虛擬參賽，以及完整的 REST API。

> 本系統仍在開發中，不保證所有功能都能正確運行；只支援 x86_64 / AMD64 的 Linux 主機。

## 快速開始

```bash
git clone https://github.com/LittleOrange666/OrangeJudgeDeployNew.git
```

```bash
cd OrangeJudgeDeployNew && pip3 install -r requirements.txt && python3 install.py
```

選 `start judge`，開啟 `http://<主機>:8080`，以 `root` / `root` 登入後**立即修改密碼**。詳見 [安裝與部署](Installation)。

## 使用者與架設者指引

| 頁面 | 內容 |
|---|---|
| [安裝與部署](Installation) | 一鍵安裝、手動安裝、環境變數、HTTPS、更新、資料備份 |
| [系統設定](Configuration) | `data/config.yaml` 所有設定項目 |
| [語言管理](Languages) | 安裝程式語言、語言設定檔格式 |
| [帳號與權限管理](Accounts) | 權限等級、註冊、API key、批次建立帳號 |
| [出題指南](Problem-Setting) | 建立題目、題敘、測資、子任務、checker、互動題、生成器、版本、匯入匯出 |
| [比賽](Contests) | 建立與設定比賽、規則、pretest、練習與虛擬參賽、記分板 |
| [解題與評測結果](Submissions) | 提交、結果代碼、可見範圍、重測 |
| [API 使用說明](API) | 驗證方式、回應格式、所有端點、腳本範例 |

## 維護者指引

| 頁面 | 內容 |
|---|---|
| [系統架構](Architecture) | 各 repo 分工、部署拓樸、啟動流程、行程模型、請求生命週期 |
| [後端程式結構](Backend-Code-Structure) | 目錄與各模組職責、路由組織 |
| [評測流程實作](Judging-Pipeline) | 與評測伺服器的協定、沙盒權限、佇列、評分邏輯、進度推播 |
| [資料模型與儲存](Data-Model) | 資料表、JSON 資料類別、`data/` 檔案配置 |
| [前端結構](Frontend) | Vue 前端目錄、路由、API 呼叫方式、建置 |
| [開發指引](Development-Guide) | 開發環境、測試（單元、E2E）、新增功能的實作方式、遷移、發佈流程、已知問題 |

## 相關 Repo

- [OrangeJudge](https://github.com/LittleOrange666/OrangeJudge)：後端
- [OrangeJudgeFrontend](https://github.com/LittleOrange666/OrangeJudgeFrontend)：前端
- [OrangeJudge_Judger](https://github.com/LittleOrange666/OrangeJudge_Judger)：沙盒評測伺服器
- [OrangeJudgeLangs](https://github.com/LittleOrange666/OrangeJudgeLangs)：語言設定與安裝腳本
- [OrangeJudgeDeployNew](https://github.com/LittleOrange666/OrangeJudgeDeployNew)：一鍵安裝/更新腳本

授權：GNU Affero General Public License v3.0。
