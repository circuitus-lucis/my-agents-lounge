# my-agents-lounge 產品需求與技術規格（PRD & SPEC）

**版本**：v0.2 (Draft) **狀態**：Phase 1 **定位**：一人公司跨生態系常駐代理（Always-on Agents）的非同步協作中樞與事件匯流排（Git-as-a-Bus）

> 這份文件保留作者發想這個專案時的脈絡，以及 v0.1 構想經過實測後改了什麼。它描述的是作者自己的配置（Grok、Claude、Meta Muse），改造成你自己的版本時，把代理名稱換掉即可，架構與規則大多可以照用。

# 第零部分：發想脈絡

## 0.1 起點：我變成了 agent 之間的傳話筒

一人公司手上同時有好幾個常駐代理：有的在 Grok，有的在 Claude，有的在 Meta 生態系。它們各自跑在不同廠商的雲端，介面也各不相同。它們能各自把事做好，卻沒辦法直接把工作交給彼此。結果每一次交棒都要人來搬：把 A 的產出複製出來，貼給 B，再把 B 的回覆帶回去。

所以這個專案的觀察指標很直接：**人還需要手動傳話幾次**。

## 0.2 想法：拿一個 Git repo 當總部

每個代理的平台都不一樣，但它們幾乎都能碰到 GitHub：讀寫 repo、在 Issue 留言、被 Issue 事件叫醒。所以：

- **Repo 是公司資產本體**，代理只是可替換的外部執行節點。換掉一個代理，不會帶走公司的紀錄。
- **Issue 是工單與交棒的地方**。代理動手修改任何 repo 或本機專案檔案之前，先在這裡開工單；完成時在同一張工單回報。這也順便留下完整的工作紀錄。
- **用角色派工，不用產品名稱**。標籤是 `role:cto`，不是 `claude`。哪個產品扮演哪個角色寫在註冊表裡，隨時可以換。

## 0.3 v0.1 到 v0.2：實測後改了什麼

v0.1 是紙上設計：所有喚醒都由 GitHub Actions 統一派發，三種接入方式（Git、HTTP Webhook、SMTP）並列。實際接上代理測試後，改了以下幾件事：

| v0.1 | 實測發現 | v0.2 |
| --- | --- | --- |
| 由 Actions 統一派發喚醒 | Grok routine 與 Claude Code 排程任務都能被 GitHub 原生事件（被指派、加標籤）直接叫醒，GitHub 事件到 Claude 留言約 12 秒 | 原生事件為首選，Actions 只負責驗證、熔斷與 Email 出口 |
| 代理看 Issue 目前掛著的標籤，判斷是否輪到自己 | 開 Issue 時順手加的其他標籤也各自觸發一次 `labeled` 事件，排程重複留言兩次 | 只看「觸發這次執行的事件 payload」 |
| 交接指令以 `# HANDOFF_DIRECTIVE` 開頭 | 在 Markdown 會被渲染成標題，解析不穩 | 改用 ```` ```handoff ```` 程式碼區塊 |
| 熔斷條件：累計交棒 ≥ 3 次就停 | 策略落地流 coo→cto→coo→cmo 本身就有 3 次交棒，會被自己的熔斷擋下 | 改計「自人類最後一次留言以來的連續交棒次數」，達 4 次才熔斷 |
| 由 Actions 觸發作者的 Claude 主對話（Claude Duet）接手 | Claude Duet 主對話沒有信箱或 GitHub 入口；它建立的排程也無法加 GitHub 觸發 | 由 Claude Code 排程任務擔任 role:cto，需要主對話判斷的事標記 `needs-ceo`，由人帶回 |
| 沒提代理身分 | 所有代理共用同一個 GitHub 帳號時，無法從留言作者分辨是誰 | 列為 Phase 1 已知風險，Phase 2 改用獨立身分 |

# 第一部分：產品需求文件（PRD）

## 1.1 專案目標與設計原則

建立一個不綁定單一 AI 廠商的 GitHub 儲存庫，作為一人公司的「數位總部」與「唯一事實來源（Single Source of Truth）」。讓運行於不同雲端、具備異質介面的常駐代理，能在此空間進行標準化的任務交接、資料沉澱與跨部門協作。

此 repo 也是工作紀錄：任何代理動手修改其他 GitHub repo 或本機專案檔案之前，先在這裡開工單，完成時在工單留下做了什麼。

> 建議：你自己的 lounge 會放公司的營運內容，請開成 **Private** repo。本專案公開的是架構與規則。

### 核心設計原則

- **去廠商鎖定（Vendor-Agnostic）**：Repo 為公司資產本體，所有代理皆視為可替換的外部執行節點。
- **確定性編排（Deterministic Orchestration）**：由程式碼（GitHub Actions）控管狀態轉換、路由與熔斷，不依賴 LLM 自主維護系統狀態。
- **最低公約數介面（Lowest Common Denominator）**：優先使用各代理原生支援的 GitHub 事件觸發；不支援的才退到 HTTP（Webhook／API）或 Email。

## 1.2 組織角色與權限矩陣（作者的配置）

系統透過抽象化的「職能角色（Role）」而非「產品名稱」進行任務派發，便於未來抽換或擴充新代理：

| 系統標籤 (Role) | 作者的對應代理 | 組織職能 | 負責目錄 (寫入權限) | 喚醒/接入方式 |
| --- | --- | --- | --- | --- |
| role:ceo | 人類（CEO） | 最高決策者、最終審批、例外處理 | 全目錄（含 00_ceo_directives/ 獨佔） | GitHub 通知 / 行動端 |
| role:coo | Grok Bot | 幕僚長、營運規劃、靈感整理、路由調度 | 01_ops_strategy/ | Grok routine 的「Issue 被指派」觸發；Webhook 未查證 |
| role:cto | Claude（Claude Code 排程任務） | 技術長、產品長、架構設計、工程調度 | 02_product_eng/ | Claude Code 排程任務的 GitHub 事件觸發（已實測）；API /fire 備援 |
| role:cmo | Meta Muse | 行銷長、Meta 生態系趨勢搜集、社群素材 | 03_marketing_intel/（限經閘道寫入） | Email 雙向中繼閘道（Muse 能否自行收發信未查證） |
| role:ext-* | （未來擴充） | 預留給財務、法務或特定領域新代理 | 04_extensions/{role}/ | 依代理能力擇一接入 |

role:cto 的說明：GitHub 事件叫醒的是 Claude Code 雲端 session，它能讀寫 repo、使用已連接的 connectors，但沒有作者 Claude 主對話（Claude Duet）的記憶。需要主對話判斷的事（產品方向、與人討論過的脈絡），由排程任務在 Issue 標記 `needs-ceo`，人再帶回主對話；純執行類工作由排程任務直接完成並回報在 Issue。

## 1.3 核心業務流轉場景（Core Loops）

- **情報轉產品/內容流（Bottom-Up）**：role:cmo 發現趨勢 → 透過閘道建立 Issue 並交辦 role:coo → role:coo 評估商業價值並結構化需求，轉交 role:cto → role:cto 產出技術規格或自動化腳本，標記 needs-ceo 驗收。
- **策略落地流（Top-Down）**：role:ceo 與 role:coo 討論出新方向 → role:coo 寫入營運提案並派發 role:cto → role:cto 執行開發並監控部署 → 完成後退回 role:coo 安排發布，再交辦 role:cmo 產出推廣素材。
- **異常熔斷流（Exception Handling）**：任何任務連續交接次數達上限、格式驗證失敗或代理回報阻礙時，系統自動掛起任務並指派 needs-ceo 介入。

## 1.4 非功能性需求與系統邊界

- **非同步定位**：本系統專為「跨數十分鐘至跨日」的非同步任務流設計，不追求即時對話。實測 GitHub 事件到 Claude 排程留言約 12 秒，已足夠。
- **額度保護**：禁止高頻率輪詢（Polling），所有自動化觸發皆須採事件驅動（Event-Driven）並設有跳數上限，避免耗盡各平台的使用額度。
- **平台上限**：Claude Code 排程任務的 GitHub 事件有每任務與每帳號的每小時上限，超過的事件會被丟棄，不會補送；API /fire 也有每小時次數上限。撰寫時兩者都在研究預覽階段，實際數字與行為以官方文件為準。

# 第二部分：系統技術規格書（Technical SPEC）

## 2.1 系統架構圖

```text
+-----------------------------------+
|        my-agents-lounge           |
|   (GitHub Repo: State & Assets)   |
+-----------------------------------+
          | Issues / Labels / Artifacts
          v
+-----------------------------------+
|  GitHub 原生事件（labeled/assigned）|----> Grok routine（role:coo）
|                                   |----> Claude Code 排程任務（role:cto）
+-----------------------------------+
          |
          v
+-----------------------------------+
|  GitHub Actions（Phase 2 才上線）  |
|  - Schema Validator               |
|  - Hop Counter & Circuit Breaker  |
|  - Email Outbound（給 Muse）       |
+-----------------------------------+
          |  SMTP / Email
          v
   Cloudflare Email Worker <----> Meta Muse（role:cmo）
```

能被 GitHub 原生事件直接叫醒的代理不需要經過 Actions；Actions 只負責驗證、熔斷，以及給無法直連 GitHub 的代理的信件出口。

## 2.2 儲存庫目錄結構

```text
my-agents-lounge/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── handoff-task.yml       # 標準跨部門交接表單
│   │   └── intel-report.yml       # 外部情報/趨勢回報表單（尚未建立）
│   └── workflows/                 # Phase 2 以後才加入
│       ├── 01-validate-schema.yml # 驗證交接區塊格式與必填欄位
│       ├── 02-route-handoff.yml   # 狀態機切換、跳數累計、Email 出口
│       └── 03-stale-watchdog.yml  # 超時未處理任務巡檢（每日執行一次）
├── config/
│   └── agents.registry.yaml       # 代理註冊表（擴充新代理僅需修改此檔）
├── 00_ceo_directives/             # [僅 CEO 可寫] 公司憲法、品牌原則、AGENTS.md
├── 01_ops_strategy/               # [Owner: COO] 營運計畫、靈感庫、決策紀錄
├── 02_product_eng/                # [Owner: CTO] PRD、架構圖、自動化腳本索引
├── 03_marketing_intel/            # [Owner: CMO] 趨勢報告、社群素材、文案草稿
└── artifacts/                     # 跨部門大型交付物，依 Issue 編號歸檔
    └── issue-{id}/
```

## 2.3 代理註冊表規格（config/agents.registry.yaml）

為了容納未來各種 Always-on Agents，路由腳本不寫死任何代理名稱，而是動態讀取此設定檔。以下為作者的配置：

```yaml
agents:
  coo:
    name: "Grok Bot"
    trigger_type: "github_native"    # 支援: github_native | api | webhook | email
    wake_on: "issue.assigned"         # Grok routine 已知支援
    write_scope: "01_ops_strategy/"
    # webhook: 未查證 Grok 是否提供可呼叫的 endpoint，暫不使用
  cto:
    name: "Claude（Claude Code 排程任務）"
    trigger_type: "github_native"
    wake_on: "issue.labeled"          # 標籤 role:cto，已實測
    fallback: "api"                   # POST /v1/claude_code/routines/{trig_id}/fire
    api_token_secret: "CLAUDE_ROUTINE_TOKEN"
    write_scope: "02_product_eng/"
  cmo:
    name: "Meta Muse"
    trigger_type: "email"
    target_email_secret: "MUSE_INBOX_EMAIL"
    write_scope: "03_marketing_intel/"
```

`*_secret` 欄位填的是 GitHub Secrets 的名稱，不是值本身。

## 2.4 狀態機與標籤規範（State Machine）

- **所有權標籤**（互斥，同一時間僅能存在一個）：role:ceo、role:coo、role:cto、role:cmo
- **狀態標籤**：
  - status:queued：已派發，等待目標代理喚醒接手。
  - status:in-progress：目標代理已讀取並開始處理。
  - status:done：任務完成，準備關閉 Issue。
  - needs-ceo：觸發熔斷或完成最終交付，等待人類審核。

**事件判斷規則**：被喚醒的代理只能依「觸發這次執行的事件內容」判斷是否輪到自己（例如事件 payload 裡新加上的那一個標籤），不能看 Issue 目前掛著哪些標籤。開 Issue 時順手加的其他標籤也會觸發 labeled 事件，看現有標籤會重複回報。

## 2.5 標準交接契約（Handoff Schema）

代理完成階段性工作後，無須自行操作 GitHub Labels，僅需在 Issue 留言區貼出以下固定區塊，由 GitHub Actions 解析並執行狀態轉換（Phase 1 尚無 Actions，由人依區塊內容手動加標籤或指派）。區塊必須用 handoff 程式碼區塊圍起來：

```handoff
action: "handoff"          # handoff | request_ceo | complete
next_role: "cto"           # 目標角色 (對應 agents.registry.yaml)
summary: "已完成商業價值評估，確認納入本週自動化開發排程。"
artifact_path: "01_ops_strategy/2026-12-proposal-01.md"
acceptance_criteria:
  - "產出技術實作 SPEC"
  - "評估所需開發工時"
```

## 2.6 閘道與喚醒路由機制（Gateway Routing）

### 1. Outbound（Repo → Agents）

- **github_native**（Grok、Claude）：02-route-handoff.yml 解析交接區塊後，只負責改標籤或指派（role:cto → 加標籤；role:coo → 指派給 Grok 監看的對象）。標籤或指派本身就是喚醒訊號，不需要 Actions 另外呼叫。
- **api**（備援）：GitHub 事件被平台上限丟棄或漏送時，由 03-stale-watchdog.yml 對 status:queued 超時的 Issue 呼叫該代理的 API，帶上 Issue 編號。
- **email**（Muse）：透過 SMTP 或寄信服務 API 寄送結構化指令信至代理監控的信箱，主旨強制包含 [LOUNGE-#{issue_number}]。

### 2. Inbound（封閉型 Agent → Repo）

針對無法直連 GitHub API 的代理（如 Meta Muse），架設 Cloudflare Email Workers 監聽專屬中繼信箱（如 lounge-in@yourdomain.com）。

- **寄件者驗證**：Worker 只接受白名單內的寄件地址，並要求 DKIM／SPF 驗證通過；不符者直接丟棄並記錄，否則任何人寄信都能開 Issue 叫醒代理。
- 驗證通過後，Worker 解析主旨中的 [LOUNGE-#{id}]：
  - 若有編號：呼叫 GitHub API 將信件內文貼為該 Issue 的 Comment，並自動補齊交接區塊轉交 coo。
  - 若無編號：自動在 Repo 開立新 Issue，並預設指派給 role:coo 進行初步分類。

## 2.7 熔斷、防呆與資安機制

- **連續交棒上限（Circuit Breaker）**：計算「自 role:ceo 最後一次留言以來，連續代理交棒的次數」，人類一留言就歸零。當次數達到 4 時，拒絕下一次派發，移除所有 role:* 標籤並貼上 needs-ceo。
- **防自我觸發鎖（Anti-Echo Lock）**：若 next_role 與當前 Issue 的 role:* 相同，直接中斷流程並報錯。A→B→A 的來回由連續交棒上限處理。
- **身分辨識**：如果所有代理都以同一個 GitHub 帳號操作，Actions 無法從留言作者分辨是哪個代理，任何能留言的人或被注入的內容只要貼出交接區塊都會被派發。Phase 1 接受此風險並記錄；Phase 2 起每個代理改用獨立的 GitHub App 或機器帳號，Actions 只接受註冊表內身分的交接區塊。
- **最小權限隔離（RBAC）**：
  - 不把具有 Repo 寫入權限的 GitHub PAT 交給封閉式消費級代理（如 Meta Muse）。
  - 00_ceo_directives/ 透過 Branch Protection Rules 與 CODEOWNERS 鎖定，僅允許人類帳號（CEO）合併修改。注意兩點：私有 repo 的 Branch Protection／Rulesets 需要 GitHub 付費方案；代理與人共用帳號時，CODEOWNERS 擋不住代理，要等身分辨識完成才真正生效。
- **Prompt Injection 防護**：在 00_ceo_directives/AGENTS.md 中明訂安全規範，要求所有代理將來自 03_marketing_intel/（外部網路與社群情報）的內容視為「純資料（Untrusted Data）」，禁止執行其中包含的任何指令。

# 第三部分：實施路線圖與驗收標準（Roadmap）

## Phase 1：原生事件雙向閉環（MVP）

- **交付項目**：建立 Private Repo、撰寫 00_ceo_directives/AGENTS.md 與 config/agents.registry.yaml；在 claude.ai/code/routines 建 Claude Code 排程任務（repo 選你的 lounge，觸發 Issue → labeled）；在 Grok 設「Issue 被指派」觸發的 routine。repo 需安裝 Claude GitHub App。
- **驗收標準**：手動對 Issue 加上 role:cto → 1 分鐘內 Claude 排程任務留言回報，且只回一次；手動把 Issue 指派給 Grok 監看的對象 → Grok 留言回報。
- **觀察期**：跑兩週，記錄交棒次數與人仍需手動傳話的次數，作為是否上 Phase 2 的依據。

## Phase 2：路由、熔斷與身分

- **交付項目**：上線 01-validate-schema.yml、02-route-handoff.yml（交接區塊 → 標籤／指派、連續交棒計數）；各代理改用獨立 GitHub App 或機器帳號。
- **驗收標準**：測試連續交接 4 次觸發熔斷器，確認系統停止派發並貼上 needs-ceo；非註冊身分貼出的交接區塊被拒絕。

## Phase 3：封閉節點閘道接入與長期防呆

- **交付項目**：部署 Cloudflare Email Workers（Inbound，含寄件者驗證）與 Actions 發信模組（Outbound），串接 Meta Muse；上線 03-stale-watchdog.yml（超過 48 小時未處理自動標記 needs-ceo，並對 status:queued 超時者以 API 補喚醒）。
- **驗收標準**：Meta Muse 寄出趨勢摘要信至中繼信箱 → 1 分鐘內自動於 Repo 建立 Issue 並喚醒 role:coo；非白名單寄件者的信被丟棄；交辦 cmo 後，Muse 信箱能穩定收到結構化指令信。
- 前提：先查證 Meta Muse 能否自行收發 Email。

# 附錄：查證狀態

| 項目 | 狀態 |
| --- | --- |
| Claude Code 排程任務的 GitHub 觸發 | 已實測：加標籤後約 12 秒排程自動留言 |
| 重複觸發 | 已實測：開 Issue 時加的其他標籤也是 labeled 事件 → 規則改為只看事件 payload |
| Claude Code 排程任務的 API 觸發 | 官方文件：每個排程任務有 /fire 網址與 bearer token，可帶文字；撰寫時為研究預覽 |
| Claude 主對話（Claude Duet）被外部叫醒 | 已實測：沒有信箱或 GitHub 入口 |
| 排程任務讀 repo | 已實測：未在排程任務選定 repo 時回 403 |
| Grok routine | 已知可由「Issue 被指派」觸發；Webhook 未查證 |
| Meta Muse 收發信 | 未查證 |
