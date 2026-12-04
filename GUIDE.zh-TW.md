# Antigravity Claude 外掛完整清單與實戰使用手冊

本手冊收錄你目前安裝在 Antigravity 中的 **3 個主題外掛（Plugins）**，涵蓋 **12 個開源模組、161 個 Skills、9 個 Agents**。你可以直接把這份文件當成「功用查詢字典」與「指令範例庫」使用。

- **原始整理來源**：[Claude 42 個外掛安裝清單｜傑森所長](https://jasonxtsai.github.io/pages/jason/claude-42-plugins.html)
- **GitHub 專案位置**：https://github.com/m0058/antigravity-claude-plugins

---

## 目錄

1. [三大外掛一覽表](#1-三大外掛一覽表)
2. [在 Antigravity 中怎麼使用？](#2-在-antigravity-中怎麼使用)
3. [三大 Plugin × 12 大模組深度指南（功用＋用法＋舉例）](#3-三大-plugin--12-大模組深度指南)
   - [Plugin 1：`claude-dev-workflows`（開發與工作流）](#plugin-1claude-dev-workflows開發與工作流)
   - [Plugin 2：`claude-design-animation`（設計與動畫）](#plugin-2claude-design-animation設計與動畫)
   - [Plugin 3：`claude-research-writing`（研究與寫作）](#plugin-3claude-research-writing研究與寫作)
4. [4 套熱門跨外掛實戰組合技](#4-4-套熱門跨外掛實戰組合技)
5. [完整 161 個 Skills ＋ 9 個 Agents 速查清冊（可 `Ctrl+F` 搜尋）](#5-完整-161-個-skills--9-個-agents-速查清冊)

---

## 1. 三大外掛一覽表

| Plugin 資料夾名稱 | 中文定位 | Skills 數 | Agents 數 | 收錄的開源模組 |
| :--- | :--- | ---: | ---: | :--- |
| `claude-dev-workflows` | 開發流程、計畫審查、QA、省 Token | 100 | 3 | `obra/superpowers`、`garrytan/gstack`、`JuliusBrussee/caveman`、`vercel-labs/skills` |
| `claude-design-animation` | UI/UX 設計、去罐頭感、微互動動畫、影片生成 | 59 | 6 | `nextlevelbuilder/ui-ux-pro-max-skill`、`pbakaus/impeccable`、`Leonxlnx/taste-skill`、`emilkowalski/skills`、`heygen-com/hyperframes`、`remotion-dev/skills` |
| `claude-research-writing` | 近 30 天熱點調查、去 AI 味自然寫作 | 2 | 0 | `mvanhorn/last30days-skill`、`blader/humanizer` |
| **合計** | **3 個獨立開關的 Antigravity Plugin** | **161** | **9** | **12 個開源 GitHub 專案** |

---

## 2. 在 Antigravity 中怎麼使用？

這 3 個外掛安裝在 `~/.gemini/config/plugins/`，Antigravity 會自動載入，你平常可以用以下三種方式呼叫：

### 方式 A：自然語言自動觸發（最輕鬆）
不用背名稱，直接說你想做的事，Antigravity 會自動挑選對應的 Skill：
> 「幫我先把這段文字改得像真人寫的，去掉 AI 味」 → 自動載入 `humanizer`  
> 「動手寫碼前先幫我腦力激盪並寫一份實作計畫」 → 自動載入 `brainstorming` / `writing-plans`

### 方式 B：直接點名 Skill 名稱（最精準）
在指令中寫出 Skill 名稱，強制套用該套方法論：
> 「用 **caveman mode** 跟我討論這段程式」  
> 「套用 **ui-ux-pro-max** 和 **taste-skill** 設計一個 SaaS 首頁」  
> 「用 **systematic-debugging** 幫我查這個 500 錯誤」

### 方式 C：指派專屬 Subagent（背景專才分工）
針對需要獨立背景審查或精準調查的工作，直接點名 Agent 名稱：
> 「派 **cavecrew-reviewer** 幫我審查目前這份 git diff」  
> 「派 **design-review** 打開本機網頁做一次完整 UI 視覺審查」

### 如何單獨關閉某個外掛？
若某段時間只寫文章、不需要開發外掛，只要在 Antigravity 的 **Customizations（自訂功能）** 頁面把 `claude-dev-workflows` 或 `claude-design-animation` 的開關關掉即可，不影響其他外掛，也不需要重開軟體。

---

## 3. 三大 Plugin × 12 大模組深度指南

---

### Plugin 1：`claude-dev-workflows`（開發與工作流）

涵蓋從「構想 → 寫規格 → 寫測試 → 寫程式 → 審查 → QA → 上線」的完整工程方法論，外加超實用的省 Token 回覆模式。

#### 1. `obra/superpowers`（15 個 Skills）— 嚴謹工程開發流程
- **核心功用**：強迫 AI 先思考再動手，依序落實腦力激盪、寫實作計畫、TDD（測試驅動開發）、系統化除錯與完成前驗證，大幅降低 AI 亂改程式碼的機率。
- **核心代表技能**：`brainstorming`、`writing-plans`、`test-driven-development`、`systematic-debugging`、`verification-before-completion`、`finishing-a-development-branch`。
- **實戰舉例**：
  - 「我要做一個會員積分系統，先別寫碼，用 **brainstorming** 跟我確認需求，再用 **writing-plans** 寫計畫。」
  - 「這個結帳計算偶爾少算一元，用 **systematic-debugging** 找根因，再用 **test-driven-development** 補測試並修復。」

#### 2. `garrytan/gstack`（62 個 Skills）— 全能創業工程師工作站
- **核心功用**：由 Y Combinator 總裁 Garry Tan 團隊打造的完整開發工具箱，內含 CEO／設計／工程計畫審查、自動化瀏覽器 QA、上線發布（`ship`）、安全護欄（`careful` / `freeze` / `guard`）、Markdown 一鍵轉 PDF（`make-pdf`）與 Excalidraw 畫圖（`diagram`）。
- **核心代表技能**：`office-hours`、`autoplan`、`plan-ceo-review`、`plan-eng-review`、`review`、`qa`、`ship`、`careful`、`freeze`、`make-pdf`、`diagram`。
- **實戰舉例**：
  - 「先用 **office-hours** 幫我評估這個點子值不值得做，再跑 **autoplan** 做完整審查。」
  - 「開啟 **guard** 安全模式，把修改鎖在 `src/` 裡，執行任何刪除指令前都要先問我。」
  - 「用 **make-pdf** 把這份 `report.md` 轉成排版好看的 PDF。」
  - 「用 **diagram** 把我們的登入驗證流程畫成 `.excalidraw` 和 PNG 圖。」

#### 3. `JuliusBrussee/caveman`（22 個 Skills ＋ 3 個 Agents）— 極簡回覆省 Token 與精準修補
- **核心功用**：開啟「穴居人模式」直接砍掉所有客套話與廢話、保留 100% 技術事實（大幅節省 Token 消耗與閱讀時間）；也提供極簡 Code Review、極簡 Commit 訊息、文言文模式（`megacave`）與小範圍精準修補（`surgical-patch` / `safe-refactor`）。
- **核心代表技能與代理**：`caveman`、`ultracave`、`megacave`、`caveman-review`、`caveman-commit`、`surgical-patch`、`safe-refactor`、`cavecrew-investigator`、`cavecrew-builder`、`cavecrew-reviewer`。
- **實戰舉例**：
  - 「開啟 **caveman** 模式，接下來回答一律結論先行、省去客套話。」
  - 「用 **caveman-review** 審查目前的修改，每個問題一行講完。」
  - 「用 **caveman-commit** 幫我寫這批 staged 檔案的 commit message。」
  - 「用 **surgical-patch** 只修這個空指標錯誤，不要順手重構別的地方。」

#### 4. `vercel-labs/skills`（1 個 Skill）— 技能探索器
- **核心功用**：當你不確定有沒有現成的開源 Skill 可以解決某個任務時，幫你搜尋並推薦對應的社群技能。
- **實戰舉例**：
  - 「用 **find-skills** 幫我查有沒有適合做 SEO 稽核的開源 Skill。」

---

### Plugin 2：`claude-design-animation`（設計與動畫）

專治「AI 做出來的網頁很醜、很像罐頭模板、動畫很生硬」的問題，並提供用程式碼直接做出產品發表影片的能力。

#### 5. `nextlevelbuilder/ui-ux-pro-max-skill`（7 個 Skills ＋ 1 個 Agent）— 專業 UI/UX 與簡報系統
- **核心功用**：提供跨網頁／行動端／桌面的 UI/UX 設計智慧，包含三層 Design Token（顏色、字體、間距）、shadcn/ui + Tailwind 元件實作、Banner 設計、品牌規範與互動式 HTML 簡報（`slides`）。
- **核心代表技能與代理**：`ui-ux-pro-max`、`design-system`、`ui-styling`、`banner-design`、`brand`、`slides`、`design-review`（Agent）。
- **實戰舉例**：
  - 「用 **ui-ux-pro-max** 幫我重新設計這個後台儀表板，改善字級層次與留白。」
  - 「用 **slides** 幫我把這份季報做成 8 頁含 Chart.js 圖表的互動式 HTML 簡報。」
  - 「派 **design-review** 打開我的本機頁面，以 Stripe 等級標準抓出視覺瑕疵。」

#### 6. `pbakaus/impeccable`（1 個 Skill ＋ 5 個 Agents）— 全站質感拋光與驗收團隊
- **核心功用**：確保整個產品從頭到尾視覺一致，並內建 5 位專業子代理負責素材產出、動態審查、文案套用、最終驗收與反向生成 `DESIGN.md`。
- **核心代表技能與代理**：`impeccable`、`impeccable-finish-reviewer`、`impeccable-motion-reviewer`、`impeccable-documenter`、`impeccable-asset-producer`、`impeccable-manual-edit-applier`。
- **實戰舉例**：
  - 「用 **impeccable** 幫我全面審視並拋光這個產品官網。」
  - 「頁面做好了，派 **impeccable-documenter** 幫我反推出一份 `DESIGN.md` 設計系統文件。」

#### 7. `Leonxlnx/taste-skill`（1 個 Skill）— 去除 AI 罐頭美感
- **核心功用**：專攻「反 AI 味（anti-slop）」，避免千篇一律的紫藍漸層、假光暈與生硬卡片，做出有設計品味與記憶點的專業網站。
- **實戰舉例**：
  - 「套用 **taste-skill** 幫我重做這個公司首頁，要有設計事務所質感、不要有 AI 模板味。」

#### 8. `emilkowalski/skills`（21 個 Skills）— 微互動與動畫工程大師
- **核心功用**：由知名設計工程師 Emil Kowalski（Sonner / Vaul 作者）整理的 21 套介面細節心法，涵蓋動畫物理曲線、效能優化、手勢拖曳、消除畫面跳動（CLS）、極端資料破版測試（`break-ui`）與移除多餘動畫（`remove-animations`）。
- **核心代表技能**：`emil-design-eng`、`animate`、`choreograph`、`gestures`、`animation-performance`、`fix-layout-shift`、`break-ui`、`prototype`、`apple-design`、`mobile-native`。
- **實戰舉例**：
  - 「用 **emil-design-eng** 優化這個按鈕按壓、Popover 展開方向與 Tooltip 延遲細節。」
  - 「用 **break-ui** 塞超長名字與多國語系文字測試這張卡片會不會破版。」
  - 「用 **prototype** 幫這個搜尋框做出 3 種不同互動版本，並附上切換按鈕讓我直接試玩。」

#### 9. `heygen-com/hyperframes`（15 個 Skills）— 用 HTML/CSS/GSAP 做動畫影片
- **核心功用**：直接用 HTML/CSS 與 GSAP 撰寫並算繪成高品質 MP4 影片，內含 450+ 現成動畫積木（`hyperframes-registry`）、產品更新短片（`changelog-video`）、放大版游標操作秀（`oversized-cursor`）、甚至能把別人的影片逆向復刻成可編輯專案（`reverse-any-video`）。
- **核心代表技能**：`hyperframes`、`motion-doctrine`、`hyperframes-registry`、`changelog-video`、`captions-overlay`、`style-sampling`、`reverse-any-video`、`slideshow`。
- **實戰舉例**：
  - 「用 **hyperframes** 搭配 **oversized-cursor** 做一支 30 秒的產品介面操作發表影片。」
  - 「用 **changelog-video** 把這週的更新紀錄做成 1080×1080 方形社群短片。」
  - 「用 **style-sampling** 的財經解說風格，幫這個主題做一集 45 秒影片。」

#### 10. `remotion-dev/skills`（14 個 Skills）— 用 React 程式碼做影片
- **核心功用**：完整的 React 程式化影片開發指南，涵蓋建專案、動態字幕、地圖路徑動畫、現成元件安裝、Remotion Studio 預覽與算繪輸出（MP4 / 縮圖 / OpenTimelineIO）。
- **核心代表技能**：`remotion-best-practices`、`remotion-create`、`remotion-captions`、`remotion-maps`、`remotion-elements`、`remotion-render`。
- **實戰舉例**：
  - 「用 **remotion-create** 建一個直式短影音專案，加上 **remotion-captions** 動態高亮字幕。」
  - 「用 **remotion-maps** 做一段從台北飛往東京的 10 秒航線動畫，再用 **remotion-render** 輸出 MP4。」

---

### Plugin 3：`claude-research-writing`（研究與寫作）

#### 11. `mvanhorn/last30days-skill`（1 個 Skill）— 近 30 天社群與網路趨勢調查
- **核心功用**：跨平台蒐集最近 30 天內大家在 Reddit、X、YouTube、新聞與社群對某個主題的真實討論、正反評價與最新動態（不靠過時記憶）。
- **實戰舉例**：
  - 「用 **last30days** 調查最近 30 天開發者對 Cursor、Claude Code 與 Antigravity 的真實討論重點。」
  - 「用 **last30days** 整理這 30 天 AI 影片生成工具最新爆紅的玩法與吐槽點。」

#### 12. `blader/humanizer`（1 個 Skill）— 去 AI 味、自然人味改寫
- **核心功用**：精準揪出並消除常見的 AI 寫作套路（如「這不僅是 X，更是 Y」、濫用破折號、強迫三段式排比、空洞的總結金句、過多粗體小標），在不改變原意的前提下改寫成自然、像真人執筆的文字。
- **實戰舉例**：
  - 「用 **humanizer** 幫我把這篇產品介紹稿改寫得自然一點，去掉所有 AI 味跟官腔。」
  - 「先幫我檢查這篇文章有哪些明顯的 AI 寫作破綻，再用 **humanizer** 逐段重寫。」

---

## 4. 4 套熱門跨外掛實戰組合技

你可以直接複製以下組合指令，一次串起多個外掛的威力：

### 組合技 1：開發新功能一條龍（穩、省 Token、不翻車）
> 「開啟 **caveman** 模式省字數。先用 **brainstorming** 跟我確認需求，接著用 **writing-plans** 寫步驟計畫；確認後用 **test-driven-development** 實作，最後用 **caveman-review** 與 **verification-before-completion** 驗證收尾。」

### 組合技 2：打造無 AI 味的高質感產品官網
> 「幫我做一個 SaaS 產品首頁：版面與元件參考 **ui-ux-pro-max**，風格遵循 **taste-skill** 避免罐頭感，互動細節套用 **emil-design-eng**，完成後用 **break-ui** 測破版並派 **design-review** 做視覺驗收。」

### 組合技 3：追熱點寫爆款文章（有根據又像真人寫）
> 「先用 **last30days** 查最近 30 天大家對『AI Agent 工作流』討論最多的痛點與案例，整理成一篇 1200 字觀點文章，最後全程過一遍 **humanizer** 去掉 AI 腔調。」

### 組合技 4：把更新日誌變成社群宣傳短片
> 「把這份 `CHANGELOG.md` 的重點用 **humanizer** 改成口語旁白腳本，再用 **changelog-video**（HyperFrames）搭配 **captions-overlay** 產出一支 1080×1080 的 45 秒更新短片。」

---

## 5. 完整 161 個 Skills ＋ 9 個 Agents 速查清冊

點擊下方各區塊即可展開完整清單，支援直接用 `Ctrl+F` 搜尋關鍵字或技能名稱。

<details>
<summary><strong>展開 Plugin 1：<code>claude-dev-workflows</code> 完整清單（100 Skills ＋ 3 Agents）</strong></summary>

### Skills（100）

| Skill 名稱 | 來源專案 | 功用說明 | 使用範例 |
| :--- | :--- | :--- | :--- |
| `autoplan` | `garrytan/gstack` | 自動審查流水線：依序執行 CEO、設計、工程與 DX 審查並自動決策 | 「用 autoplan 幫我把這份產品計畫從頭到尾跑一次完整審查」 |
| `benchmark` | `garrytan/gstack` | 網站效能回歸檢測，檢查頁面載入速度與瓶頸 | 「用 benchmark 幫我測一下這個頁面的載入效能」 |
| `benchmark-models` | `garrytan/gstack` | 跨模型（Claude / GPT / Gemini）對比測試 gstack 技能表現 | 「用 benchmark-models 比較不同模型在這組任務上的表現」 |
| `brainstorming` | `obra/superpowers` | 動手寫程式前的腦力激盪，釐清需求、邊界與架構選項 | 「用 brainstorming 幫我拆解這個新功能的設計與風險」 |
| `browse` | `garrytan/gstack` | 驅動真實瀏覽器開網頁、點流程、截圖與查 Console | 「用 browse 打開這個網站並測一遍註冊流程」 |
| `build-check` | `garrytan/gstack` | 撰寫程式碼時持續執行檢查與測試直到全數通過（全綠） | 「用 build-check 跑完所有檢查並修到測試全過」 |
| `canary` | `garrytan/gstack` | 上線後金絲雀監控，確認正式環境沒有異常 | 「剛部署完，用 canary 幫我做上線後監控檢查」 |
| `captain` | `garrytan/gstack` | 指揮多組開發代理（/crew），協調合併佇列並修復不穩定測試 | 「用 captain 協調多條開發線的合併進度」 |
| `careful` | `garrytan/gstack` | 安全護欄模式：執行刪除、強制覆寫等破壞性指令前先警告確認 | 「開啟 careful 模式，執行危險指令前務必先問我」 |
| `cavecrew` | `JuliusBrussee/caveman` | 決定何時分派給精簡輸出子代理（investigator / builder / reviewer）以省 context | 「用 cavecrew 分派子代理去查這個專案的驗證流程」 |
| `caveman` | `JuliusBrussee/caveman` | 切換極簡「穴居人模式」：先給結論、刪廢話、保留所有技術事實（省 Token） | 「開啟 caveman mode，接下來用最精簡方式回答我」 |
| `caveman-commit` | `JuliusBrussee/caveman` | 產出只保留核心意圖的極簡 Conventional Commits 訊息 | 「幫我用 caveman-commit 寫這次改動的 commit message」 |
| `caveman-compress` | `JuliusBrussee/caveman` | 把長篇記憶檔（如 CLAUDE.md、待辦清單）壓縮成極簡格式省輸入 Token | 「用 caveman-compress 幫我精簡這份專案規則檔」 |
| `caveman-discover` | `JuliusBrussee/caveman` | 掃描專案內所有 LLM 工作流並標記分類，便於追蹤花費 | 「用 caveman-discover 找出這個 repo 裡所有呼叫 LLM 的流程」 |
| `caveman-evidence-review` | `JuliusBrussee/caveman` | 唯讀檢視 Caveman Cloud 的成本、延遲、錯誤與省流報告 | 「用 caveman-evidence-review 幫我分析目前 LLM 花費在哪裡」 |
| `caveman-explore` | `JuliusBrussee/caveman` | 唯讀快速探索程式碼庫，只回傳 `檔案:行號` 精準定位，不佔主對話空間 | 「用 caveman-explore 幫我找出專案裡處理登入驗證的檔案」 |
| `caveman-help` | `JuliusBrussee/caveman` | 顯示 Caveman 系列外掛與指令的快速對照卡 | 「給我 caveman-help 速查卡」 |
| `caveman-learn` | `JuliusBrussee/caveman` | 檢視 Token 消耗排行榜並套用降本優化建議 | 「用 caveman-learn 幫我找出最耗 Token 的地方並優化」 |
| `caveman-manage` | `JuliusBrussee/caveman` | 管理 Caveman Cloud 實驗生命週期並攔截不安全操作 | 「用 caveman-manage 檢查目前的優化實驗狀態」 |
| `caveman-optimize` | `JuliusBrussee/caveman` | 將優化觀察轉為對照組實驗候選方案（需人工核准） | 「用 caveman-optimize 幫我評估這份優化報告」 |
| `caveman-review` | `JuliusBrussee/caveman` | 壓縮版 Code Review：每條問題只用一行寫出位置、問題與解法 | 「用 caveman-review 審查我目前的 git diff」 |
| `caveman-setup` | `JuliusBrussee/caveman` | 在不改變行為的前提下，將專案接上 Caveman Cloud 觀測閘道 | 「用 caveman-setup 幫這個專案加上 LLM 花費觀測」 |
| `caveman-stats` | `JuliusBrussee/caveman` | 檢視目前對話的 Token 使用量與快取命中統計 | 「用 caveman-stats 看一下這個專案的 Token 使用狀況」 |
| `codex` | `garrytan/gstack` | 呼叫 OpenAI Codex CLI 取得外部第二意見與交叉審查 | 「用 codex 幫我對這段程式碼給第二意見」 |
| `context-restore` | `garrytan/gstack` | 還原先前透過 context-save 儲存的工作進度與脈絡 | 「用 context-restore 恢復我上次做到一半的進度」 |
| `context-save` | `garrytan/gstack` | 將目前的工作進度、決策與狀態存檔，方便下次無縫接續 | 「先告一段落，用 context-save 幫我把目前進度存起來」 |
| `design-consultation` | `garrytan/gstack` | 設計顧問：研究競品領域、提出完整設計系統並預覽字體與配色 | 「用 design-consultation 幫我的 SaaS 產品規劃整套視覺系統」 |
| `design-html` | `garrytan/gstack` | 設計定稿落地：產出正式上線等級的 HTML/CSS 程式碼 | 「用 design-html 把這個設計稿轉成正式可用的 HTML/CSS」 |
| `design-motion` | `garrytan/gstack` | 為 UI 元件加上動態效果，或將核准的設計輸出為循環 MP4/GIF | 「用 design-motion 幫這個卡片加上流暢的進場動畫」 |
| `design-review` | `garrytan/gstack` | 設計師視角 QA：找出並修正視覺、間距、排版層次問題 | 「用 design-review 幫我檢查這個頁面的間距與視覺層次」 |
| `design-shotgun` | `garrytan/gstack` | 一次產生多組 AI 設計變體並開啟比較看板，收集回饋迭代 | 「用 design-shotgun 幫這個首頁做 3 種不同風格的變體讓我挑」 |
| `deslop-shared-libs` | `garrytan/gstack` | 從近期程式碼中找出值得抽取成共用函式庫的重複邏輯 | 「用 deslop-shared-libs 檢查最近寫的程式有哪些可以抽成共用」 |
| `devex-review` | `garrytan/gstack` | 開發者體驗（DX）實測稽核，檢查安裝、文件與 API 好不好用 | 「用 devex-review 實測這個 CLI 工具的新手上手體驗」 |
| `diagnosing-superpowers` | `obra/superpowers` | 診斷 superpowers 工作流執行異常、重工或偏題的原因 | 「用 diagnosing-superpowers 檢查剛才流程為什麼卡住」 |
| `diagram` | `garrytan/gstack` | 將文字或 Mermaid 轉為三合一圖表：原始碼、可編輯 `.excalidraw` 與 SVG/PNG | 「用 diagram 把這個系統架構畫成 Excalidraw 與 PNG 圖」 |
| `digital-twin` | `garrytan/gstack` | 不需真實金鑰即可模擬與測試外部 API、Webhook、OAuth 與金流 | 「用 digital-twin 建立模擬環境來測我們的 Stripe Webhook」 |
| `dispatching-parallel-agents` | `obra/superpowers` | 將 2 個以上無相依性的獨立任務分派給多個子代理平行處理 | 「這三個模組彼此獨立，用 dispatching-parallel-agents 平行處理」 |
| `document-generate` | `garrytan/gstack` | 為缺少文件的功能、模組或整個專案從零產出完整技術文件 | 「用 document-generate 幫這個模組寫一份完整的使用文件」 |
| `document-release` | `garrytan/gstack` | 發布後文件稽核，檢查並更新因本次上線而過時的文件 | 「剛發完新版，用 document-release 更新過時的 README 與文件」 |
| `eval-plan` | `garrytan/gstack` | 預先設計付費 AI 評測計畫、零成本乾跑與小規模試跑預算表 | 「用 eval-plan 幫我規劃這套 Prompt 的自動化評測方案」 |
| `executing-plans` | `obra/superpowers` | 在當前對話中逐步執行已確認的實作計畫 | 「照這份計畫，用 executing-plans 一步步實作」 |
| `find-skills` | `vercel-labs/skills` | 搜尋並發現適合特定需求的新開源 Agent Skill | 「用 find-skills 幫我找有沒有處理 PDF 表格的現成 Skill」 |
| `finishing-a-development-branch` | `obra/superpowers` | 功能完成且測試通過後，協助整理分支、合併或開 PR | 「功能都測過了，用 finishing-a-development-branch 收尾合併」 |
| `freeze` | `garrytan/gstack` | 將檔案編輯權限鎖定在指定目錄內，避免誤改其他區域 | 「用 freeze 把本次修改範圍鎖定在 `src/components/` 裡」 |
| `gstack-upgrade` | `garrytan/gstack` | 將 gstack 工具組升級至最新版本 | 「用 gstack-upgrade 檢查並更新 gstack 版本」 |
| `guard` | `garrytan/gstack` | 完整安全模式：同時啟用破壞性指令警告與目錄編輯範圍鎖定 | 「開啟 guard 完整安全模式，避免誤刪或誤改其他目錄」 |
| `health` | `garrytan/gstack` | 程式碼健康度儀表板，全面掃描品質、技術債與測試狀態 | 「用 health 幫這個專案做一次程式碼健康檢查」 |
| `investigate-first` | `JuliusBrussee/caveman` | 面對不明原因、偶發 Bug 或效能退化時，先建立證據排序假說再修改 | 「這個頁偶爾變慢，用 investigate-first 先查清楚原因再改」 |
| `ios-clean` | `garrytan/gstack` | 移除 iOS App 裡的 DebugBridge 套件與 `#if DEBUG` 除錯接線 | 「準備送審，用 ios-clean 清掉 DebugBridge 與除錯程式碼」 |
| `ios-design-review` | `garrytan/gstack` | 在實機上進行 iOS App 視覺設計稽核 | 「用 ios-design-review 檢查這個 iPhone App 的畫面細節」 |
| `ios-fix` | `garrytan/gstack` | 自主排查並修補 iOS / SwiftUI App 的 Bug | 「用 ios-fix 幫我修掉這個 iOS 頁面的閃退問題」 |
| `ios-qa` | `garrytan/gstack` | 針對 SwiftUI App 進行實機互動 QA 測試 | 「用 ios-qa 測試這支 iPhone App 的登入與結帳流程」 |
| `ios-sync` | `garrytan/gstack` | 將 iOS DebugBridge 同步更新至最新上游範本 | 「用 ios-sync 重新同步 iOS 除錯橋接程式碼」 |
| `land-and-deploy` | `garrytan/gstack` | 合併分支並執行正式環境部署的一條龍流程 | 「用 land-and-deploy 把這個 PR 合併並部署到正式站」 |
| `landing-report` | `garrytan/gstack` | 唯讀檢視目前的工作區合併與發布佇列狀態儀表板 | 「用 landing-report 看一下現在有哪些版本排隊等上線」 |
| `lean-build` | `JuliusBrussee/caveman` | 在容易過度設計的新功能開發中，強制複用既有程式並設下明確停止條件 | 「用 lean-build 幫我用最小改動加上這個匯出功能」 |
| `learn` | `garrytan/gstack` | 記錄與管理專案偏好與個人開發品味，讓 AI 越用越懂你 | 「用 learn 記住我喜歡用 Tailwind v4 且不加多餘註解」 |
| `make-pdf` | `garrytan/gstack` | 一行指令將 Markdown 轉成排版精美的 PDF（不需寫 ReportLab） | 「用 make-pdf 把這份 Markdown 報告轉成漂亮 PDF」 |
| `megacave` | `JuliusBrussee/caveman` | 文言文極簡模式：以極少字數回答並保留英文技術術語（極致省 Token） | 「用 megacave 模式回答我這個架構問題」 |
| `migration` | `JuliusBrussee/caveman` | 實作可回滾、相容安全的資料庫／API／設定遷移流程 | 「用 migration 幫我設計這個資料庫欄位改名的安全遷移方案」 |
| `modernize` | `garrytan/gstack` | 評估陳舊 PR 並將其更新至最新主分支，決定要升級、重做或關閉 | 「這個 PR 放太久了，用 modernize 評估要 rebase 還是重做」 |
| `office-hours` | `garrytan/gstack` | YC 創業諮詢模式：用創辦人思維檢驗這個點子值不值得做 | 「用 office-hours 幫我評估這個產品點子有沒有市場價值」 |
| `open-gstack-browser` | `garrytan/gstack` | 啟動內建側邊欄擴充功能的 AI 控管 Chromium 瀏覽器 | 「用 open-gstack-browser 開啟測試瀏覽器」 |
| `pair-agent` | `garrytan/gstack` | 將遠端 AI 代理與你的瀏覽器配對連線 | 「用 pair-agent 把遠端代理連到我的瀏覽器」 |
| `plan-ceo-review` | `garrytan/gstack` | CEO／創辦人視角計畫審查：拉高格局、檢查商業價值與策略方向 | 「用 plan-ceo-review 從創辦人角度審查這份產品規劃」 |
| `plan-design-review` | `garrytan/gstack` | 設計師視角互動式計畫審查，在開發前把關 UX 體驗 | 「用 plan-design-review 在動工前先審查這份 UX 流程」 |
| `plan-devex-review` | `garrytan/gstack` | 開發者體驗視角互動式計畫審查，優化 API 與開發流程設計 | 「用 plan-devex-review 審查這套 SDK 的介面設計」 |
| `plan-eng-review` | `garrytan/gstack` | 工程架構視角計畫審查：鎖定資料流、邊界條件與測試策略 | 「用 plan-eng-review 幫我把關這份架構設計的邊界條件」 |
| `plan-tune` | `garrytan/gstack` | 微調審查提問的敏感度與風格，減少重複或無關的詢問 | 「用 plan-tune 調整一下審查時的提問頻率」 |
| `qa` | `garrytan/gstack` | 實測網站、API 或 CLI，找出 Bug 並直接修復 | 「用 qa 測試我的本機網站並直接修掉找到的 Bug」 |
| `qa-only` | `garrytan/gstack` | 只測試並產出完整 Bug 報告，不主動修改程式碼 | 「用 qa-only 測完這個 API 並給我錯誤清單就好，先別改碼」 |
| `receiving-code-review` | `obra/superpowers` | 收到 Code Review 意見時先驗證技術合理性，再決定是否修改 | 「這是我收到的 PR 審查意見，用 receiving-code-review 逐項評估」 |
| `requesting-code-review` | `obra/superpowers` | 在完成任務或合併前，主動發起嚴謹的程式碼審查 | 「合併前用 requesting-code-review 幫我全面檢查這批改動」 |
| `retro` | `garrytan/gstack` | 每週工程回顧：整理本週交付成果、指標與改進項目 | 「用 retro 幫我產出這週的工程週報與回顧」 |
| `review` | `garrytan/gstack` | 合併前審查本機變更、分支或 PR 的 Diff，揪出潛在問題 | 「用 review 幫我仔細檢查目前這批程式碼改動」 |
| `runaway-stopper` | `garrytan/gstack` | 偵測並安全中止失控的平行代理或執行緒，避免浪費資源 | 「用 runaway-stopper 檢查有沒有卡住或失控的背景代理」 |
| `safe-refactor` | `JuliusBrussee/caveman` | 在行為完全不變的前提下進行重構，並以測試前後驗證 | 「用 safe-refactor 幫我把這段重複邏輯抽成共用模組」 |
| `scrape` | `garrytan/gstack` | 透過已登入的瀏覽器工作階段安全擷取網頁資料 | 「用 scrape 把這個已登入頁面上的表格資料抓出來」 |
| `setup-browser-cookies` | `garrytan/gstack` | 將你本機 Chromium 的登入 Cookie 匯入無頭測試瀏覽器 | 「用 setup-browser-cookies 匯入登入狀態方便後續測試」 |
| `setup-deploy` | `garrytan/gstack` | 設定 `/land-and-deploy` 所需的部署目標與指令參數 | 「用 setup-deploy 幫這個專案設定自動部署參數」 |
| `setup-gbrain` | `garrytan/gstack` | 安裝並初始化 gbrain 知識庫（PGLite / Supabase）與 MCP 連線 | 「用 setup-gbrain 幫我建立專案的知識庫索引」 |
| `ship` | `garrytan/gstack` | 一鍵出貨流程：合併主分支、跑測試、審 Diff、升版號、更新 Changelog 並開 PR | 「功能做好了，用 ship 幫我測試、升版號並開 PR」 |
| `skillify` | `garrytan/gstack` | 把剛成功執行過的網頁擷取流程固化成可重複使用的瀏覽器 Skill | 「用 skillify 把剛剛抓資料的步驟存成永久技能」 |
| `spec` | `garrytan/gstack` | 透過五階段訪談把模糊想法轉成精準、可執行的規格書 | 「我只有大概想法，用 spec 幫我一步步寫出完整規格書」 |
| `subagent-driven-development` | `obra/superpowers` | 將多步驟實作計畫拆給子代理分工開發並回收驗證 | 「用 subagent-driven-development 分派子代理實作這份計畫」 |
| `surgical-patch` | `JuliusBrussee/caveman` | 在最小影響層級進行外科手術式修補，保留周圍行為並附回歸驗證 | 「用 surgical-patch 修掉這個表單驗證 Bug，不要動到其他邏輯」 |
| `sync-gbrain` | `garrytan/gstack` | 同步更新 gbrain 專案索引並刷新 CLAUDE.md / AGENTS.md 搜尋指引 | 「用 sync-gbrain 重新索引這個專案的最新程式碼」 |
| `systematic-debugging` | `obra/superpowers` | 遇到 Bug 或測試失敗時，依證據系統化排查根因，不盲改 | 「這個 API 偶爾回 500，用 systematic-debugging 幫我找根因」 |
| `test-audit` | `garrytan/gstack` | 稽核測試套件，揪出低價值、重複的測試與只為測試存在的廢碼 | 「用 test-audit 幫我清理重複又沒價值的單元測試」 |
| `test-driven-development` | `obra/superpowers` | 實作功能或修 Bug 前先寫失敗測試，落實 TDD 開發循環 | 「用 test-driven-development 先寫測試再實作折扣計算邏輯」 |
| `ubicloud` | `garrytan/gstack` | 在臨時 16-vCPU Ubicloud 雲端主機上跑大型測試或建置 | 「這套測試太重了，用 ubicloud 丟到雲端 VM 上跑」 |
| `ultracave` | `JuliusBrussee/caveman` | 極限壓縮穴居人模式：去冠詞與贅字，能用一字絕不用兩字 | 「切換成 ultracave 模式跟我討論這段程式」 |
| `unfreeze` | `garrytan/gstack` | 解除 `/freeze` 設定的目錄編輯鎖定，恢復全專案可編輯 | 「用 unfreeze 解除剛才的目錄鎖定」 |
| `using-git-worktrees` | `obra/superpowers` | 使用 Git Worktree 建立隔離開發環境，不干擾主分支 | 「用 using-git-worktrees 幫我開一個隔離分支環境做重構」 |
| `using-superpowers` | `obra/superpowers` | 建立對話初期的技能檢索與呼叫習慣，確保先查技能再動手 | 「這次開發全程套用 using-superpowers 規範」 |
| `verification-before-completion` | `obra/superpowers` | 宣稱完成或修復前，強制跑完驗證指令並以實際輸出為證 | 「提交前用 verification-before-completion 確認測試與建置全過」 |
| `verify-and-stop` | `JuliusBrussee/caveman` | 純驗證任務：證明現有實作符合驗收條件即停止，不擴大範圍 | 「用 verify-and-stop 幫我確認這個 PR 是否符合所有驗收條件」 |
| `write-skill` | `garrytan/gstack` | 精簡撰寫或瘦身 Agent Skill，避免冗長膨脹 | 「用 write-skill 幫我瘦身這份太長的 SKILL.md」 |
| `writing-plans` | `obra/superpowers` | 在寫程式碼前，把需求拆解成可執行的詳細步驟計畫 | 「先別寫碼，用 writing-plans 寫一份實作計畫」 |
| `writing-skills` | `obra/superpowers` | 撰寫、修改或驗證新的 Agent Skill（SKILL.md） | 「用 writing-skills 幫我把這個部署流程打包成新 Skill」 |

### Agents（3）

| Agent 名稱 | 來源專案 | 功用說明 | 使用範例 |
| :--- | :--- | :--- | :--- |
| `cavecrew-builder` | `JuliusBrussee/caveman` | 極簡穴居人風格的實作子代理：負責 1～2 個檔案的精準修改，省 Token 不廢話 | 「派 cavecrew-builder 去修 `utils.ts` 裡的日期解析問題」 |
| `cavecrew-investigator` | `JuliusBrussee/caveman` | 極簡風格的程式碼偵查子代理：快速定位檔案與符號，結論先行 | 「派 cavecrew-investigator 查一下專案裡所有用到 Redis 的地方」 |
| `cavecrew-reviewer` | `JuliusBrussee/caveman` | 極簡風格的 Diff 審查子代理：只列問題與改法，不講客套話 | 「派 cavecrew-reviewer 幫我快速掃一遍這份 PR 的潛在風險」 |

</details>

<details>
<summary><strong>展開 Plugin 2：<code>claude-design-animation</code> 完整清單（59 Skills ＋ 6 Agents）</strong></summary>

### Skills（59）

| Skill 名稱 | 來源專案 | 功用說明 | 使用範例 |
| :--- | :--- | :--- | :--- |
| `animate` | `emilkowalski/skills` | 從零設計網頁動畫，依正確優先順序決定時長、曲線與物理感 | 「用 animate 幫這個彈出視窗設計自然俐落的進出場動畫」 |
| `animate-expo` | `emilkowalski/skills` | 專為 React Native 與 Expo 打造的流暢原生感動畫 | 「用 animate-expo 幫我的 Expo App 列表加上滑動動畫」 |
| `animation-performance` | `emilkowalski/skills` | 確保網頁動畫維持 60/120fps，只動合成層屬性、不阻塞主執行緒 | 「用 animation-performance 檢查這段動畫為什麼會掉幀」 |
| `animation-vocabulary` | `emilkowalski/skills` | 動畫術語反查字典：把模糊的動態描述轉成精準的專有名詞與實作法 | 「用 animation-vocabulary 幫我查『像果凍彈一下』對應的參數」 |
| `apple-design` | `emilkowalski/skills` | 將 Apple 的介面哲學與流體物理動態轉譯到 Web 介面設計 | 「用 apple-design 風格重新打磨這個工具列的互動手感」 |
| `ask-emil` | `emilkowalski/skills` | Emil 設計技能路由器：不確定該用哪個動畫／UI 技能時先問它 | 「用 ask-emil 推薦最適合優化這個表單互動的技能」 |
| `ask-sonner` | `emilkowalski/skills` | React Toast 套件 Sonner 完整指南：安裝、Promise 狀態與進階用法 | 「用 ask-sonner 幫我串好檔案上傳的 loading／成功通知」 |
| `banner-design` | `nextlevelbuilder/ui-ux-pro-max-skill` | 設計社群媒體、廣告、網站 Hero 與印刷用的高質感 Banner | 「用 banner-design 幫我設計一張產品發表會的 Hero Banner」 |
| `brand` | `nextlevelbuilder/ui-ux-pro-max-skill` | 制定品牌語氣、視覺識別、訊息框架與風格規範 | 「用 brand 幫我的新品牌建立視覺識別與文案語調指南」 |
| `break-ui` | `emilkowalski/skills` | 用極端資料（超長名字、無換行 Email、空值、多語系）壓力測試 UI 破版 | 「用 break-ui 測試這張會員卡片在極端字數下會不會跑版」 |
| `captions-overlay` | `heygen-com/hyperframes` | HyperFrames 影片字幕疊加規範（drop / rail / embed 樣式與排版法則） | 「用 captions-overlay 幫這支 HyperFrames 影片加上俐落動態字幕」 |
| `changelog-video` | `heygen-com/hyperframes` | 把每週更新日誌（Markdown）一鍵做成 1080×1080 品牌更新短片 | 「用 changelog-video 把這份 CHANGELOG.md 做成 60 秒產品更新影片」 |
| `choreograph` | `emilkowalski/skills` | 編排多元素聯動動畫的先後順序、重疊時間與節奏感 | 「用 choreograph 編排首頁標題、圖片與按鈕的進場節奏」 |
| `cut-the-curve` | `heygen-com/hyperframes` | HyperFrames 五大速度匹配轉場技法（zoom-through、cut-the-curve 等） | 「用 cut-the-curve 讓這兩個場景的切換更有速度感」 |
| `design` | `nextlevelbuilder/ui-ux-pro-max-skill` | 全能設計技能：整合品牌、Design Tokens、UI 樣式與多風格 Logo 設計 | 「用 design 幫我規劃整個產品的視覺方向與元件樣式」 |
| `design-system` | `nextlevelbuilder/ui-ux-pro-max-skill` | 建立三層 Design Token 架構（primitive→semantic→component）與元件規格 | 「用 design-system 幫我建一套 CSS 變數與間距／字體系統」 |
| `emil-design-eng` | `emilkowalski/skills` | Emil Kowalski 設計工程哲學：按壓回饋、Popover 展開點、Tooltip 延遲等細節 | 「用 emil-design-eng 拋光這個下拉選單與按鈕的互動手感」 |
| `figma` | `heygen-com/hyperframes` | 將 Figma 設計稿、品牌 Token 與分鏡圖轉入 HyperFrames 動態影片 | 「用 figma 把這個 Figma 分鏡轉成 HyperFrames 動畫專案」 |
| `find-animation-opportunities` | `emilkowalski/skills` | 掃描程式碼找出「該加動畫」與「不該亂加動畫」的地方（唯讀提案） | 「用 find-animation-opportunities 評估這個頁面哪裡值得加動畫」 |
| `fix-layout-shift` | `emilkowalski/skills` | 找出並修復 App 中所有畫面跳動（CLS），如字體、圖片與資料載入位移 | 「用 fix-layout-shift 解決這個頁面載入時按鈕跳動的問題」 |
| `gestures` | `emilkowalski/skills` | 打造跟手（1:1 追蹤手指）且可隨時中斷的拖曳、滑動與抽屜手勢 | 「用 gestures 實作一個像 iOS 一樣跟手的底部滑動抽屜」 |
| `hyperframes` | `heygen-com/hyperframes` | HyperFrames 主入口：用 HTML/CSS/GSAP 製作、編輯並算繪各類動畫影片 | 「用 hyperframes 幫我做一支 30 秒的產品功能介紹動畫影片」 |
| `hyperframes-cli` | `heygen-com/hyperframes` | HyperFrames CLI 操作指南：開專案、查影格、修時間軸、預覽與算繪 | 「用 hyperframes-cli 幫我預覽並輸出這支影片成 MP4」 |
| `hyperframes-registry` | `heygen-com/hyperframes` | 從 450+ 現成 HyperFrames 積木元件中挑選轉場、字幕、圖表與特效 | 「用 hyperframes-registry 找一個適合的片頭標題與 CRT 特效元件」 |
| `impeccable` | `pbakaus/impeccable` | 前端高質感設計、改版、評論、稽核、拋光與動態打磨全流程 | 「用 impeccable 全面檢查並拋光這個 Landing Page 的視覺細節」 |
| `improve-animations` | `emilkowalski/skills` | 以資深動態設計顧問視角盤點專案現有動畫並提出優先改善清單 | 「用 improve-animations 幫我全面體檢這個專案的動畫程式碼」 |
| `learn-taste` | `emilkowalski/skills` | 把對話中修正過的設計偏好沉澱為 `DESIGN.md` 規則或 Lint 檢查 | 「用 learn-taste 把我們剛剛定好的間距與配色原則寫進 DESIGN.md」 |
| `media-use` | `heygen-com/hyperframes` | 取得或製作影片素材（配樂、音效、旁白、去背、調色與混音） | 「用 media-use 幫這支影片補上背景音樂與轉場音效並混音」 |
| `mobile-native` | `emilkowalski/skills` | 透過細膩 CSS 與 Meta 設定，讓網頁在手機上擁有如原生 App 的體驗 | 「用 mobile-native 優化這個網頁在 iPhone Safari 上的手感」 |
| `motion-doctrine` | `heygen-com/hyperframes` | HyperFrames 動態總綱（製作任何動畫前先讀的核心動態原則） | 「先套用 motion-doctrine 規劃這支發表影片的整體動態語言」 |
| `oversized-cursor` | `heygen-com/hyperframes` | 產品發表影片常用的放大版 macOS 游標互動演出技法 | 「用 oversized-cursor 幫這個操作示範場景加上放大游標點擊動畫」 |
| `pick-ui-library` | `emilkowalski/skills` | 從精選清單中為前端需求挑出最合適的 UI 元件庫（Toast、抽屜、指令列等） | 「用 pick-ui-library 幫我挑最適合的 React Command Menu 套件」 |
| `prototype` | `emilkowalski/skills` | 為同一個 UI 需求做出多個截然不同的互動原型，附視覺切換器方便比較 | 「用 prototype 幫這個定價卡片做 3 個互動版本讓我直接點選比較」 |
| `remotion-best-practices` | `remotion-dev/skills` | Remotion 技能總路由，自動引導至最適合的 Remotion 子技能 | 「我想用 React 做影片，先用 remotion-best-practices 帶我規劃」 |
| `remotion-captions` | `remotion-dev/skills` | 在 Remotion 中轉錄、顯示並製作動態字幕效果 | 「用 remotion-captions 幫這支影片加上逐字高亮字幕」 |
| `remotion-create` | `remotion-dev/skills` | 從零建立新的 Remotion 影片專案與合成架構 | 「用 remotion-create 幫我建立一個新的直式短影音專案」 |
| `remotion-docs` | `remotion-dev/skills` | 查詢 Remotion 官方文件與最新 API 用法 | 「用 remotion-docs 查一下 Remotion 的 `<Sequence>` 最新參數」 |
| `remotion-elements` | `remotion-dev/skills` | 安裝現成的 Remotion Elements 影片元件（標題、背景、圖表、字幕樣式） | 「用 remotion-elements 幫專案加入一個動態數據圖表元件」 |
| `remotion-interactivity` | `remotion-dev/skills` | 結構化 Remotion 程式碼，讓圖層、時間軸與樣式可在 Studio 中即時編輯 | 「用 remotion-interactivity 讓這個影片範本的文字可在 Studio 調整」 |
| `remotion-license` | `remotion-dev/skills` | 查詢 Remotion 授權條款、常見問題與商業授權購買方式 | 「用 remotion-license 確認我們團隊規模是否需要買商業授權」 |
| `remotion-maps` | `remotion-dev/skills` | 在 Remotion 影片中製作互動感十足的地圖路徑與縮放動畫 | 「用 remotion-maps 做一段台北飛往東京的航線地圖動畫」 |
| `remotion-markup` | `remotion-dev/skills` | Remotion 內容排版、動畫與特效撰寫最佳實務 | 「用 remotion-markup 優化這個影片元件的動畫寫法」 |
| `remotion-multimedia` | `remotion-dev/skills` | 使用 Mediabunny 在 Remotion 中處理音訊、視訊等多媒體素材 | 「用 remotion-multimedia 讀取並裁切這段 MP4 素材」 |
| `remotion-render` | `remotion-dev/skills` | 將 Remotion 專案輸出為 MP4 影片、靜態縮圖或 OpenTimelineIO 時間軸 | 「用 remotion-render 把這個合成輸出成 1080p MP4 與封面圖」 |
| `remotion-saas` | `remotion-dev/skills` | 整合 Remotion 打造可讓用戶線上生成影片的 SaaS 應用程式 | 「用 remotion-saas 幫我規劃線上影片生成器的前後端架構」 |
| `remotion-studio` | `remotion-dev/skills` | 啟動與操作 Remotion Studio 進行即時影片預覽與調試 | 「用 remotion-studio 開啟預覽畫面檢查時間軸」 |
| `remotion-to-hyperframes` | `heygen-com/hyperframes` | 將既有的 Remotion、Lottie、After Effects 等影片移植到 HyperFrames 並逐格比對 | 「用 remotion-to-hyperframes 把這個 Remotion 動畫轉成 HyperFrames」 |
| `remotion-upgrade` | `remotion-dev/skills` | 安全升級專案中的 Remotion 與相關套件版本 | 「用 remotion-upgrade 幫這個專案升級到最新版 Remotion」 |
| `remove-animations` | `emilkowalski/skills` | 揪出並移除拖慢操作的多餘動畫（如鍵盤快捷鍵、高頻操作介面） | 「用 remove-animations 幫我刪掉這個後台裡多餘干擾的動畫」 |
| `reverse-any-video` | `heygen-com/hyperframes` | 將任何現成影片檔逆向重建成可編輯的 HyperFrames 專案並逐格校驗 | 「用 reverse-any-video 幫我照著這支參考影片復刻成可編輯專案」 |
| `review-animations` | `emilkowalski/skills` | 用高標準審查動態程式碼的曲線、時長與 reduced-motion 支援 | 「用 review-animations 審查我剛寫完的 Modal 動畫程式碼」 |
| `seam-craft` | `heygen-com/hyperframes` | 確保 HyperFrames 場景與場景接縫處完美算繪無破綻的工程規範 | 「用 seam-craft 檢查這兩個場景切換時為什麼有一格閃爍」 |
| `slides` | `nextlevelbuilder/ui-ux-pro-max-skill` | 產出含 Chart.js 圖表、響應式版面與說服文案的策略型 HTML 簡報 | 「用 slides 幫我做一份 10 頁的產品提案互動式 HTML 簡報」 |
| `slideshow` | `heygen-com/hyperframes` | 製作可現場簡報的 HyperFrames 互動式投影片（含演講者備忘錄與熱點） | 「用 slideshow 幫我做一份可現場切換的產品發表簡報」 |
| `style-sampling` | `heygen-com/hyperframes` | 套用五種經過驗證的爆款影片風格（拼貼科普、財經解說、3D 品牌等）做新一集 | 「用 style-sampling 的財經解說風格，針對這個主題做一集短片」 |
| `taste-skill` | `Leonxlnx/taste-skill` | 「反 AI 罐頭感」前端設計指南，打造媲美 Figma／Linear 等級的專業官網 | 「套用 taste-skill 做這個官網，絕對不要有廉價 AI 模板感」 |
| `ui-styling` | `nextlevelbuilder/ui-ux-pro-max-skill` | 使用 shadcn/ui（Radix UI + Tailwind）打造美觀且具無障礙規範的介面 | 「用 ui-styling 幫我寫一個支援深色模式的設定頁面」 |
| `ui-ux-pro-max` | `nextlevelbuilder/ui-ux-pro-max-skill` | 跨 Web／行動端／桌面的全方位 UI/UX 設計智慧，優化版面、間距與層次 | 「用 ui-ux-pro-max 重新設計這個儀表板的版面與資訊層次」 |
| `write-swift` | `emilkowalski/skills` | 撰寫現代高品質 Swift 程式碼（值型別建模、Swift 6 併發安全） | 「用 write-swift 幫我重構這段 Swift 6 非同步資料層」 |

### Agents（6）

| Agent 名稱 | 來源專案 | 功用說明 | 使用範例 |
| :--- | :--- | :--- | :--- |
| `design-review` | `nextlevelbuilder/ui-ux-pro-max-skill` | 資深產品設計審查子代理：以 Stripe／Linear／Airbnb 等級實地檢視瀏覽器畫面並提出改進 | 「派 design-review 打開本機網頁做一次全面視覺與 UX 審查」 |
| `impeccable-asset-producer` | `pbakaus/impeccable` | 依核准的設計方向產出乾淨可複用的點陣圖視覺素材，不擅自改設計 | 「派 impeccable-asset-producer 依這份設計稿補齊背景與插圖素材」 |
| `impeccable-documenter` | `pbakaus/impeccable` | 從已完成的前端成品反向整理出 `DESIGN.md` 設計系統文件 | 「派 impeccable-documenter 根據目前完成的頁面產出 `DESIGN.md`」 |
| `impeccable-finish-reviewer` | `pbakaus/impeccable` | 對完工的前端成品進行最終品質驗收，產出依優先度排序的修正清單 | 「派 impeccable-finish-reviewer 對照設計稿做上線前最後驗收」 |
| `impeccable-manual-edit-applier` | `pbakaus/impeccable` | 將批次人工文案修改精準套用回原始碼並回報套用結果 | 「派 impeccable-manual-edit-applier 把這批文案微調套用到頁面程式」 |
| `impeccable-motion-reviewer` | `pbakaus/impeccable` | 審查已錄製的前端動態表現，檢查連貫性、節奏感與 reduced-motion 規範 | 「派 impeccable-motion-reviewer 審查這段互動錄影的動態質感」 |

</details>

<details>
<summary><strong>展開 Plugin 3：<code>claude-research-writing</code> 完整清單（2 Skills）</strong></summary>

### Skills（2）

| Skill 名稱 | 來源專案 | 功用說明 | 使用範例 |
| :--- | :--- | :--- | :--- |
| `humanizer` | `blader/humanizer` | 消除 AI 寫作痕跡（如「不是 X 而是 Y」、過度破折號、空洞總結與宣傳詞），改寫得像真人執筆 | 「用 humanizer 幫我把這篇草稿改寫得自然有溫度，去掉 AI 味」 |
| `last30days` | `mvanhorn/last30days-skill` | 研究近 30 天網路與社群（Reddit / X / YouTube / 新聞等）對特定主題的最新討論與趨勢 | 「用 last30days 幫我查最近 30 天大家對 Claude Code 與 Antigravity 的真實評價」 |

</details>
