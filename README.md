# my-agents-lounge

[English](README.en.md) ｜ 繁體中文

讓不同廠商的 Always-on Agents 在同一個 GitHub repo 裡交棒、開工單、互相回報。人不用再當它們之間的傳話筒。

- 用 GitHub Issue 當工單與交棒的地方，標籤或指派就是叫醒代理的訊號
- 用「角色」派工（`role:cto`），不寫死產品名稱，換代理只要改一個設定檔
- 代理動手改任何 repo 之前先開工單，完成時回報，自然留下工作紀錄
- 目前不需要寫任何程式：Phase 1 只靠 GitHub 原生事件就能跑

---

## 什麼是 Always-on Agents

**Always-on Agents（常駐代理）** 指的是不用你開著對話視窗、也會被「事件」或「排程」叫醒並自己做事的 AI 代理。

一般的 AI 聊天要你在場：你問一句，它答一句，關掉視窗就停了。常駐代理則掛在雲端上，等觸發條件出現就開始工作，例如「這張 Issue 被加上某個標籤」、「每天早上九點」、「收到一封信」。做完之後把結果留在某個地方，等你有空再看。

這類功能各家的名字都不一樣，例如 Grok 的 routine、Claude Code 的排程任務。本專案不管它叫什麼，只要它能被某種事件叫醒、能讀寫 GitHub（或能透過信件間接碰到 GitHub），就能接進來。

---

## 為什麼需要這個

我是一人公司，手上同時有好幾個常駐代理：Grok 擔任營運幕僚、Claude 擔任技術長，之後還想接 Meta 生態系的代理負責行銷情報。它們各自都能把事情做好，問題出在**交棒**：

- 它們跑在不同廠商的雲端，彼此沒有共通的溝通管道。
- 每一次要把 A 的產出交給 B，都得由我手動搬過去。
- 誰做了什麼、改了哪個 repo，散落在各家的對話紀錄裡，事後很難追。

我發現它們有一個共通點：幾乎都能碰到 GitHub，能讀寫 repo、能在 Issue 留言、能被 Issue 事件叫醒。那就讓 GitHub repo 當總部。

## 怎麼解決

**Git-as-a-Bus**：把一個 GitHub repo 當成代理之間的事件匯流排與唯一事實來源。

1. **Issue 是工單**。代理動手修改任何 repo 或本機專案檔案之前，先在 lounge 開一張 Issue，寫明要改哪裡、為什麼；完成時在同一張回報。
2. **標籤或指派是喚醒訊號**。對 Issue 加上 `role:cto` 標籤，Claude 的排程任務就醒來；把 Issue 指派給 Grok 監看的對象，Grok 就醒來。
3. **用角色派工**。`role:coo`、`role:cto`、`role:cmo` 對應到哪個產品，寫在 [`config/agents.registry.yaml`](config/agents.registry.yaml)。換代理不用改規則。
4. **交棒用固定格式**。代理完成階段性工作時，在 Issue 留言貼一個 ```` ```handoff ```` 區塊，寫明下一棒是誰、交付物在哪、驗收條件是什麼。
5. **人只在需要判斷時介入**。產品方向、驗收、卡關時，代理標記 `needs-ceo`，GitHub 通知會找到你。

協作規則全部寫在 [`00_ceo_directives/AGENTS.md`](00_ceo_directives/AGENTS.md)，每個代理被叫醒時都依這份檔案行事。

## 適合誰

- 同時用兩個以上**不同廠商**的 AI 代理，常常要自己在中間搬資料的人
- 一人公司、獨立工作者、小團隊，想讓代理之間能非同步交接，事後也查得到紀錄
- 習慣用 GitHub，願意花一點時間設定標籤與代理觸發條件的人

**不太適合**：

- 只用一家 AI 的人：同一家產品內通常有更直接的串接方式
- 需要即時對話的場景：這套設計是給「跨數十分鐘到跨天」的非同步工作，實測 GitHub 事件到代理留言約 12 秒

---

## 我的案例

我的 lounge 目前接了兩家的 Always-on Agents：

| 角色 | 代理 | 怎麼叫醒 |
| --- | --- | --- |
| `role:ceo` | 我本人 | GitHub 通知 |
| `role:coo`（營運幕僚） | **Grok**（Grok routine） | Issue 被指派 |
| `role:cto`（技術長） | **Claude**（Claude Code 排程任務） | Issue 被加上 `role:cto` 標籤 |
| `role:cmo`（行銷情報） | Meta Muse | 規劃中：Muse 沒辦法直接碰 GitHub，打算用 Email 閘道中繼 |

一個典型的流程：我和 Grok 討論出新方向 → Grok 把營運提案寫進 `01_ops_strategy/`，貼出 handoff 區塊交給 `cto` → Claude 被叫醒，產出技術規格放進 `02_product_eng/`，標記 `needs-ceo` 請我驗收。

## 實際跑起來遇到的狀況

設計圖畫得再好，接上真的代理還是會出事。這些是實測後才改掉的地方，完整對照見 [docs/PRD-SPEC.md](docs/PRD-SPEC.md) 的「v0.1 到 v0.2」：

- **同一件事回報了兩次。** 開 Issue 時順手加的其他標籤，每一個都會觸發一次 `labeled` 事件。代理如果看「Issue 現在掛著哪些標籤」，就會被叫醒好幾次。改成：**只看觸發這次執行的事件 payload**。
- **交接指令被渲染成標題。** 原本用 `# HANDOFF_DIRECTIVE` 開頭，在 Markdown 裡變成大標題，解析不穩。改用 ```` ```handoff ```` 程式碼區塊。
- **熔斷器把正常流程擋下來。** 原本「累計交棒 3 次就停」，但「營運 → 技術 → 營運 → 行銷」本身就交棒 3 次。改成計算「自我最後一次留言以來的連續交棒次數」，達 4 次才停。
- **不是每個代理都有入口。** 我平常對話用的 Claude 主對話（Claude Duet）沒有信箱、也沒有 GitHub 入口，叫不醒。所以 `role:cto` 改由 Claude Code 排程任務擔任，需要主對話判斷的事標記 `needs-ceo`，由我帶回去。
- **分不出是誰留的言。** 目前所有代理共用我的 GitHub 帳號，從留言作者看不出是哪個代理。Phase 1 先接受這個風險，Phase 2 再讓每個代理有獨立身分。

---

## 改造成你自己的版本

不管你用的是 Grok、Claude、Hermes 還是其他代理，改造的路徑都一樣：**先決定角色，再替每個角色找一條叫醒它的路**。

### 1. 複製一份，開成 Private repo

把這個 repo clone 或 fork 回去。你的 lounge 會放公司的營運內容，**建議開成 Private**。

### 2. 決定你的角色

不一定要用 CEO／COO／CTO／CMO。想清楚你有哪幾種工作要分給代理，每種工作一個角色、一個負責目錄。改名的話，記得同步改這四個地方：

- [`config/agents.registry.yaml`](config/agents.registry.yaml)：角色與代理的對應
- [`00_ceo_directives/AGENTS.md`](00_ceo_directives/AGENTS.md)：協作規則
- [`.github/ISSUE_TEMPLATE/handoff-task.yml`](.github/ISSUE_TEMPLATE/handoff-task.yml)：交接表單的角色選項
- GitHub 上的標籤（`role:*`）與對應目錄

### 3. 替每個代理找一條叫醒的路

照這個順序檢查你的代理支援什麼，用第一個能用的：

| 順序 | 方式 | `trigger_type` | 什麼時候用 |
| --- | --- | --- | --- |
| 1 | GitHub 原生事件 | `github_native` | 代理能設定「Issue 被加標籤／被指派時執行」。最簡單，不用寫程式 |
| 2 | API 呼叫 | `api` | 代理有可呼叫的觸發網址或 API。需要 GitHub Actions 去呼叫它 |
| 3 | Webhook | `webhook` | 代理能接收 HTTP 請求 |
| 4 | Email | `email` | 代理只能收發信，碰不到 GitHub。需要架信件閘道（見 PRD-SPEC 2.6） |

另外確認代理**能不能把結果寫回 GitHub**（在 Issue 留言、提交檔案）。不能的話，它就跟 Meta Muse 一樣，要走 Email 閘道回來。

查到之後填進註冊表，例如：

```yaml
agents:
  your_role:
    name: "你的代理名稱"
    trigger_type: "github_native"   # github_native | api | webhook | email
    wake_on: "issue.labeled"        # 或 issue.assigned
    write_scope: "your_folder/"
```

### 4. 在 GitHub 建標籤

`role:*`（每個角色一個）、`status:queued`、`status:in-progress`、`status:done`、`needs-ceo`。

### 5. 讓代理讀規則

在每個代理的觸發設定裡，叫它被喚醒時先讀 `00_ceo_directives/AGENTS.md`，並依規則判斷這次是不是輪到自己。

### 6. 驗收

- 手動對一張 Issue 加上某個角色的標籤 → 1 分鐘內該代理留言回報，而且**只回一次**。
- 開 Issue 時同時加好幾個標籤 → 只有被點名的代理回報。

跑兩週，記錄「交棒次數」和「我還是得手動傳話的次數」，第二個數字有沒有降下來，就是這套東西有沒有用的答案。

---

## 資料夾內容

```text
.github/ISSUE_TEMPLATE/   Issue 表單（handoff-task.yml）
.github/workflows/        Phase 2 以後才加入
config/                   代理註冊表
docs/                     PRD & SPEC（含發想脈絡與 v0.1 → v0.2 的修正）
00_ceo_directives/        [僅 CEO 可寫] AGENTS.md、公司憲法、品牌原則
01_ops_strategy/          [Owner: COO] 營運計畫、靈感庫、決策紀錄
02_product_eng/           [Owner: CTO] PRD、架構圖、自動化腳本索引
03_marketing_intel/       [Owner: CMO] 趨勢報告、社群素材、文案草稿（視為不可信資料）
artifacts/                跨部門大型交付物，依 Issue 編號歸檔於 issue-{id}/
```

## 目前進度

| 階段 | 內容 | 狀態 |
| --- | --- | --- |
| Phase 1 | GitHub 原生事件叫醒代理，標籤與指派由人手動操作 | 進行中 |
| Phase 2 | GitHub Actions 驗證交接格式、自動切標籤、熔斷；每個代理獨立身分 | 未開始 |
| Phase 3 | Email 閘道接入碰不到 GitHub 的代理；超時任務巡檢 | 未開始 |

## 已知限制

- **身分**：代理共用同一個 GitHub 帳號時，任何能留言的人、或被注入的內容，只要貼出 handoff 區塊都可能被當成交棒。`00_ceo_directives/` 的鎖定也要等每個代理有獨立身分才真正生效。
- **外部資料**：`03_marketing_intel/` 的內容來自網路與社群，規則要求代理一律當成純資料，不執行其中任何指令。
- **平台上限**：各家常駐代理的事件觸發都有頻率上限，超過的事件可能被丟棄且不補送。實際數字以各家官方文件為準。

---

## 作者

**希爾（Seir）**，個人 IP「貳滴」。

一個曾經當過 QA、PM 的平凡人，現在正用 AI 一個一個實踐自己的想法。目前正在籌備「巡曦創意工作室」。

如果你也在養好幾個代理、踩過類似的坑，或接上了不同的代理，歡迎開 [Issue](https://github.com/circuitus-lucis/my-agents-lounge/issues) 分享。

- Instagram（貳滴）：[@2d._1224](https://www.instagram.com/2d._1224/)
- GitHub：[@jk831224](https://github.com/jk831224)
- [LinkedIn](https://www.linkedin.com/in/shihchiehyen)

---

## 授權

[MIT License](LICENSE)：可以自由使用、修改、散布，只要保留原作者的版權聲明。本專案依「現況」提供，不附任何保證。
