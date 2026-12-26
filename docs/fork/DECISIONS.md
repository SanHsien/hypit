# Fork 決策紀錄 (DECISIONS.md)

本文件記錄本 fork 相對於上游的所有架構決策、取捨與已審核變更。

## 2026-09-19: Fork 建立與 Windows 開發環境初始化

- **背景**：Fork `hypit-ai/hypit`，建立 Windows-first 治理與自動化驗證機制。
- **基準版本**：`v0.2.7` (Commit: `a45224c32da6e25bd641e403920ab17d48838417`)。
- **治理決策**：
  1. 對外只打維護者的 repo（`SanHsien/hypit`），嚴禁自動向上游開 PR 或 push。
  2. 建立 `tools/dev_check.ps1`，包含 TypeScript 型別檢查、單元測試套件與上游更新查驗。
  3. 發現 Node.js v26 環境下 `NODE_NO_WARNINGS=1` 可避免 `module.register()` 的 stderr deprecation warning 干擾子程序 stderr 嚴格斷言。
  4. 建立每週自動執行的 `upstream-check.yml`，對齊 `paulsha-cortex` 與 `cangjie-skill` 的上游查驗水位線架構。


## 2026-09-19: 合併 upstream v0.2.8 release

- **版本與 Commit**：`v0.2.8` (`168c537c4f48e48e1919beb8661cfa4d2b13336f`)。
- **改動重點**：`fix(seedance): require visual reference classification for 0.2.8`。更新 Seedance 參考圖類型分類與文檔範例。
- **審核決策**：乾淨合併至本 fork main。更新 upstream_baseline.json 水位線為 v0.2.8。


## 2026-09-19: 語系繁體化與上游 PR/Issue 評估

### 1. 繁體中文與語系重整
- **README 重構**：
  - `README.md` 改以繁體中文（台灣習慣用詞）為主，翻譯自原簡體中文版。
  - 保留英文版為 `README.en.md`，並於頂部語言切換連結雙向對齊。
  - 刪除簡體中文版 `README.zh-CN.md` 與 `CONTRIBUTING.zh-CN.md`。
  - `package.json` 與 `scripts/pack-distribution.mjs` 移除對 `README.zh-CN.md` 的打包依賴。
- **去除上游行銷與外部服務宣傳**：
  - 移除 Trendshift 等第三方非開源徽章。
  - 移除上游 Discord、Telegram、X/Twitter 官方帳號、微信群 QR 碼、Launch 夥伴商業合作牆、Star History 與 Contrib.rocks。
  - 保留完整 Fork Credit 與來源致敬（`hypit-ai/hypit`，MIT License）。
- **文件繁體化**：
  - 將 `docs/zh/`、`skills/hypit/`、`examples/` 等所有繁中與文件說明全面轉為標準繁體中文。
  - 核心測試套件維持原始斷言與國際化相容性。

### 2. 上游待合併分支 (codex/*) 評估處理
- **已合併分支確認**：
  - `codex/credential-management-portability`, `codex/local-render-browser`, `codex/publish-september-production-20260919`, `codex/release-0.2.7`, `codex/script-display-0.2` 已由上游正式合併進 main。
- **未合併/歷史分支評估**：
  - `codex/diagnose-windows-replace`：為 v0.2.2 期間的上游 Windows 測試診斷實驗分支，包含針對已被重構模組之測試，不宜直接合併至目前已是 v0.2.8 的 main 分支。已自 origin 清理，只保留 main。
  - `codex/repair-request-and-local-io`, `codex/issue-bot-gh-aw`, `codex/fix-analysis-runner-context`：在上游已透過 Squash/Rebase 方式納入主線（PR #278, #273, #279）。
  - **結論**：本 fork 嚴格遵循只保留 `main`、最新 Release 與 Tag `v0.2.8` 之原則，清理所有冗餘遠端分支。

### 3. 上游 Open PR 與 Issue 審核
- **PR #318 (fix: preserve still frame domains across frame rates)** 與 **Issue #316**：
  - 評估：修復 `executeRenderStillVideo` 在特定幀率下的 timebase 設定，為合理 bugfix，但目前 upstream CI 仍在評審討論階段，待上游發布 v0.2.9 時再隨 Release 基準統一納入。
- **PR #317 (fix: preserve AAC tail for non-integer frame rates)** 與 **Issue #315**：
  - 評估：移除 final mux 時的 `-frames:v` 限制以防 ffmpeg 丟棄末尾 AAC 音訊封包。暫緩引入，留待上游 release 週期。
- **PR #312, #313, #314 (WSL 與路徑邊界修復)** 與 **Issue #309, #310, #311**：
  - 評估：修復 WSL 環境下的 OAuth 與本機路徑限制，目前本 fork 主要在 Windows 原生 PowerShell 環境下驗收與運作，暫時不對核心程式碼打入未經上游測試認可的補丁，避免脫離上游主流維護線。


## 2026-09-21: 上游 v0.2.9–v0.2.12 release 與 PR/Issue 追加審核（僅 triage，不合併程式碼）

- **背景**：本次任務範圍明確要求不對上游做任何合併／寫入動作，僅完成逐筆 triage 記錄與水位線推進。因此本輪與先前「2026-09-19：合併 upstream v0.2.8 release」的處理方式不同——**19 個 commit（v0.2.9–v0.2.12）本次不執行 `git merge`**，改為記錄審核決策，待維護者在後續對話明確同意後再實際合併。
- **上游最新 release**：`v0.2.12`（`5a568f4be485ab5e735fe95533cd5f77a85c66ee`）。

### Release commits（v0.2.9–v0.2.12，19 筆）

| Commit | 主題 | 決策 |
| --- | --- | --- |
| `62da67d` | fix(media-execution): preserve AAC tail for non-integer frame rates (#317) | 暫不採用，待維護者決定。延續 2026-09-19 決策「待上游發布 v0.2.9 時再隨 Release 基準統一納入」；upstream 已發布，但本次任務範圍不合併程式碼，待維護者授權後合併。 |
| `5d52f8d` | fix: treat snapshot HTML URLs like capture and reject invalid --studio bases (#323) | 暫不採用，待維護者決定。Windows CLI 路徑/URL 解析 bugfix，未涉及本 fork 專屬骨架，待授權後合併。 |
| `247fdad` | fix(media-execution): preserve still frame domains across frame rates (#318) | 暫不採用，待維護者決定。延續 2026-09-19 決策，同 `62da67d`。 |
| `8f1b91a` | feat(pixverse): add the C1 model and reference modes, and serve PixVerse on HypiHub (#326) | 暫不採用，待維護者決定。新 Provider 功能擴充，非缺陷修復，需維護者評估是否引入。 |
| `0336a6f` | chore(release): prepare @hypit/hypit 0.2.9 (#328) | 不適用。上游 release 版務 commit，非功能變更。 |
| `deb799b` | fix(studio): serve composition material in the ranges a media element asks for (#329) | 暫不採用，待維護者決定。修正 Studio HTTP Range 支援缺陷，對應 issue #327，未涉及本 fork 專屬骨架。 |
| `9489535` | docs: add BeatAPI to the launch partners | 不適用。上游行銷/合作夥伴文件異動，本 fork 已移除第三方行銷連結區塊，不隨上游文件同步。 |
| `a2d13d5` | feat(beatapi): serve the installed video and image models on BeatAPI (#331) | 暫不採用，待維護者決定。新 Provider 功能擴充，需維護者評估。 |
| `e7a886c` | docs(providers): drop the portrait-material paragraph from the Monid and HiAPI READMEs | 不適用。上游 Provider README 文字異動，非功能變更。 |
| `46b882d` | chore(release): prepare @hypit/hypit 0.2.10 | 不適用。上游 release 版務 commit。 |
| `b85a707` | docs(zh): refresh WeChat group QR code | 不適用。上游社群行銷素材，本 fork 已移除微信群 QR 碼區塊，不同步。 |
| `1af179d` | docs: point the Watcha launch-partner links to the referral URL | 不適用。上游合作夥伴推廣連結，本 fork 不採用第三方行銷區塊。 |
| `56057fd` | fix(pixverse): render at 540p or 720p | 暫不採用，待維護者決定。PixVerse Provider 輸出解析度修正，需維護者評估是否引入。 |
| `d24583e` | docs: arrange Trendshift badges and add TypeScript weekly badge | 不適用。上游 README 徽章排版，本 fork 已移除 Trendshift 等第三方徽章。 |
| `802ecb4` | docs: point the BeatAPI launch-partner links to the referral sign-up URL | 不適用。上游合作夥伴推廣連結，同 `1af179d`。 |
| `636270f` | fix(providers): keep async jobs pending when a progress poll hits a transport error (#336) | 已移植（`4eeb814f`，2026-10-25）。跨多個 Provider 的輪詢錯誤處理修正，具通用可靠性價值，待授權後評估合併。 |
| `5d257c5` | chore(release): prepare @hypit/hypit 0.2.11 | 不適用。上游 release 版務 commit。 |
| `ec6f208` | fix(endpoint-kit): share the poll error decision across asynchronous Providers (#337) | 已移植（`134d4a97`，2026-10-25）。`636270f` 的後續一般化重構，同一輪詢錯誤處理修正系列。 |
| `5a568f4` | chore(release): prepare @hypit/hypit 0.2.12 | 不適用。上游 release 版務 commit。 |

共 19 筆 commit，全數 triage 完畢；本次不執行 `git merge`。

### Pull Requests（逐筆，`reviewed_pr_through` 推進至 `#337`）

| PR | 決策 | 理由 |
| --- | --- | --- |
| [#322](https://github.com/hypit-ai/hypit/pull/322) | 暫不採用，待維護者決定 | 對應 issue #319，修正 HyperFrames 在 Windows 下透過 PATHEXT 解析 ffmpeg cmd/bat shim 的問題——**Windows 相容性直接相關**，建議下次授權移植時優先評估。 |
| [#323](https://github.com/hypit-ai/hypit/pull/323) | 暫不採用，待維護者決定 | 對應 issue #320，已隨 v0.2.9 併入 commit `5d52f8d`，見上表。 |
| [#324](https://github.com/hypit-ai/hypit/pull/324) | 暫不採用，待維護者決定 | 對應 issue #321，修正 HyperFrames capture 在 work 目錄內以 `startsWith(work+sep)` 誤判暫存來源的問題，屬路徑處理缺陷修復，未涉及本 fork 專屬骨架。 |
| [#325](https://github.com/hypit-ai/hypit/pull/325) | 暫不採用，待維護者決定 | Studio 播放改用共用 transport clock 取樣，一般性可靠性修正，需維護者評估後合併。 |
| [#326](https://github.com/hypit-ai/hypit/pull/326) | 暫不採用，待維護者決定 | 對應 commit `8f1b91a`，新 Provider 功能擴充，見上表。 |
| [#328](https://github.com/hypit-ai/hypit/pull/328) | 不適用 | Release 版務 PR，對應 commit `0336a6f`。 |
| [#329](https://github.com/hypit-ai/hypit/pull/329) | 暫不採用，待維護者決定 | 對應 issue #327 與 commit `deb799b`，見上表。 |
| [#331](https://github.com/hypit-ai/hypit/pull/331) | 暫不採用，待維護者決定 | 對應 commit `a2d13d5`，新 Provider 功能擴充，見上表。 |
| [#334](https://github.com/hypit-ai/hypit/pull/334) | 暫不採用，待維護者決定 | 對應 issue #333，新增 Higgsfield Provider（Seedance 2.0/2.5），新功能提案，需維護者評估是否引入。 |
| [#335](https://github.com/hypit-ai/hypit/pull/335) | 不適用 | 僅新增「reproducible renderer bug reporting」文件指引，不影響程式碼行為。 |
| [#336](https://github.com/hypit-ai/hypit/pull/336) | 已移植（2026-10-25） | 對應 commit `636270f`，見上表。 |
| [#337](https://github.com/hypit-ai/hypit/pull/337) | 已移植（2026-10-25） | 對應 commit `ec6f208`，見上表。 |

共 12 筆 PR，全數 triage 完畢。

### Issues（逐筆，`reviewed_issue_through` 推進至 `#333`）

| Issue | 決策 | 理由 |
| --- | --- | --- |
| [#319](https://github.com/hypit-ai/hypit/issues/319) | 暫不採用，待維護者決定 | HyperFrames ffmpeg 查找忽略 Windows PATHEXT，導致 cmd/bat shim 無法被找到——**Windows 相容性直接相關**，本 fork Windows-first 維護宗旨下建議優先評估；對應 PR #322 已有修正，待維護者授權後移植。 |
| [#320](https://github.com/hypit-ai/hypit/issues/320) | 暫不採用，待維護者決定 | `hypit snapshot` 誤將 HTTPS:// HTML 判斷為本機路徑，且 `--studio` 缺 scheme 時拋出 TypeError；對應 PR #323／commit `5d52f8d`，已記錄於上表。 |
| [#321](https://github.com/hypit-ai/hypit/issues/321) | 暫不採用，待維護者決定 | HyperFrames capture 的 `startsWith(work+sep)` 誤拒暫存於 work 根目錄內的來源檔案；對應 PR #324，待維護者授權後移植。 |
| [#327](https://github.com/hypit-ai/hypit/issues/327) | 暫不採用，待維護者決定 | Studio 素材路由宣告支援 byte range 卻回傳完整資源；對應 PR #329／commit `deb799b`，已記錄於上表。 |
| [#330](https://github.com/hypit-ai/hypit/issues/330) | 監控（monitor） | Render 加入圖片軌後導致跨 cue 字幕污染；目前上游尚無對應 PR 或已驗證修正，待上游釋出修正或維護者授權獨立調查後再評估。 |
| [#333](https://github.com/hypit-ai/hypit/issues/333) | 暫不採用，待維護者決定 | 請求新增 Higgsfield API Provider（Seedance 2.0/2.5）；對應 PR #334，新功能提案，需維護者評估是否引入。 |

共 6 筆 issue，全數 triage 完畢。

- **水位推進**：`tools/upstream_baseline.json` 更新為 `reviewed_through=5a568f4be485ab5e735fe95533cd5f77a85c66ee`（`v0.2.12`）、`reviewed_pr_through=337`、`reviewed_issue_through=333`、`reviewed_date=2026-09-21`。**Git 工作樹本身未合併任何 v0.2.9–v0.2.12 上游程式碼**；下次由維護者明確同意後，可依本輪逐筆決策執行實際合併。


## 2026-09-30: 上游 v0.2.16 審查（v0.2.13–v0.2.16）

範圍：`5a568f4`（v0.2.12）→ `557497b`（tag `v0.2.16`）共 19 commit；PR `#339`–`#373`（20 筆）；issue `#338`–`#374`（17 筆）。release 軌，不審查 tag 之後的 commit。

**採納方式**：本 fork 是 clean-init 歷史，與上游沒有共同祖先，`git merge` 不可行，一律以 `git cherry-pick -x` 逐筆移植（保留原作者與來源 SHA）。只採納「明確的缺陷修復、有單元測試、可乾淨套用、本機 Windows 閘門全綠」者；其餘記為 adoption pending。Baseline 代表已審查，不代表全部已合併。

### Commit（19 筆）

| 決策 | Commit | 說明 |
| --- | --- | --- |
| adopt（4） | `ecf69e4` -> `c19a09a9`（#347）、`7e03b01` -> `164c09de`（#345）、`59d5e29` -> `d29f941a`（#339）、`32baae6` -> `8ead4d76`（#361） | 專輯封面誤判為影片、vocabulary 缺漏內建 package、NTSC 混音時長取整、`packages status` 解析；各自附測試、互不相依 |
| adoption pending（6） | `465bef7`（#342）、`66a3529`／`78d7436`（#349）、`9ac471d`（#353）、`089c39a`、`c80e513` | `465bef7` 改變輸出色彩空間，需實際 render 驗證；OAuth 兩筆需真實 HypiHub 登入驗證；`9ac471d` 是 Studio 新功能；`089c39a` 為 79 檔效能重構、`c80e513` 是其測試相依（動 `package.json`／lockfile）；併同 v0.2.9–v0.2.12 待決項一次評估 |
| not-applicable（9） | `238fe97` `2acc41c` `8a3af4f` `557497b`（版號）、`9c9918d` `33fb1a1` `2c32005`（微信群 QR）、`2c7fefd`（README 圖例）、`453be6c`（上游文件站連結） | 版務與上游社群／行銷素材；本 fork 已移除 QR 與第三方推廣區塊 |

### Pull requests（20 筆）

| 決策 | PR | 說明 |
| --- | --- | --- |
| adopt（4） | #339 #345 #347 #361 | 見上表 |
| adoption pending（3） | #342 #349 #353 | 上游已合併；理由見上表 |
| follow-upstream（8） | #348 #355 #363 #370 #371 #373（open 的修復）、#358 #364（新 Provider） | 上游尚未合併；待其合併或隨 release 帶入。#358／#364 為新功能，非缺陷 |
| not-applicable（5） | #341（文件連結）、#351（已關閉未合併）、#356（合作夥伴 RevShare）、#357（Manim 範例）、#362（上游 CI pin） | 行銷、範例或上游專屬 CI |

### Issues（17 筆）

| 決策 | Issue | 說明 |
| --- | --- | --- |
| resolved by adopted fix（3） | #338 #344 #346 | 分別由 #339、#345、#347 修復 |
| follow-upstream（7） | #343 #354（無修復／對應 open PR #355）、#366 #367 #368 #369 #374 | `-autorotate` 與 ffmpeg 6.x、Timeline 精確幀預檢；HypiHub 402／目錄不可達屬託管服務行為，對應修復 #370／#371 尚未合併 |
| monitor（2） | #360 #372 | 回報版本 0.2.15（0.2.13 正常）的 Caption／frame animation 回歸；本 fork 未取 `089c39a`，未受影響，取該重構前須先確認 |
| not-applicable（5） | #340 #350 #352 #359 #365 | 文件連結、MuAPI Provider 請求（已關閉）、使用問答、訂閱服務、社群群組詢問 |

**水位**：`reviewed_release=v0.2.16`、`reviewed_through=557497b32a6658067c11bf924c7511e61c61df4e`、`reviewed_pr_through=373`、`reviewed_issue_through=374`、`reviewed_date=2026-09-30`。


## 2026-09-30: 依賴安全升級（Dependabot）

範圍：前端 `pnpm-lock.yaml` 與 `services/whisperx/uv.lock`。原則同前：只在依賴方要求的主版內升級，`overrides` 一律用 `^` 限主版。

**已升級**

- `hono` 4.12.32 -> 4.13.12：`@hyperframes/*` 把它固定為 4.12.32，修補版是 4.12.34／4.13.5，因此在 `pnpm-workspace.yaml` 以 `overrides` 鎖 `^4.13.5`。
- `vite`（vitepress 用的那份）5.4.21 -> 6.4.3：vitepress 1.6.4 要求 `vite ^5.4.14`，5.x 沒有修補版，以 `overrides` 的 `vitepress>vite: ^6.4.3` 換到 6.x 的修補版。`pnpm docs:build` 通過。直接依賴的 `vite` 8.2.2 不受影響。
- `esbuild`：0.21.5（隨 vite 5 移除）與 0.27.7 -> 0.28.2。0.27.7 由 `tsx` 4.21.0（`esbuild ~0.27.0`）帶入，故 `tsx` 升到 4.23.15（同為 4.x，`esbuild ~0.28.0`）；`packages/provider-hyperframes-local` 同步。0.25.12 不在影響範圍。
- `urllib3` 2.7.0 -> 2.8.0（`uv lock --upgrade-package`，同主版，只動這一個套件）。
- `lightning`／`pytorch-lightning` 2.6.5 -> 2.6.6（`uv lock --upgrade-package`），只動這兩個套件；`pnpm test:whisperx-service` 18 項通過。Dependabot PR #1 同時降級 `onnxruntime` 並新增 `coloredlogs`／`humanfriendly`，未合併，由本次提交取代後關閉。

**延後**

| 套件 | 現在 | 修補版 | 延後原因 | 觸發條件 |
| --- | --- | --- | --- | --- |
| `torch` | 2.8.0 | 2.9.1／2.10.0／2.13.0 | `whisperx 3.8.6` 要求 `torch ~=2.8.0`、`torchaudio ~=2.8.0`、`torchvision ~=0.23.0`、`torchcodec <0.8`，任何修補版都會與之衝突 | 上游 `whisperx` 放寬 torch 上限 |
| `transformers` | 4.57.6 | 5.x（4.x 無修補版） | 5.x 需要 `huggingface-hub >=1.5`，`whisperx 3.8.6` 要求 `huggingface-hub <1.0`，`uv lock` 無解；且是主版升級，需實跑對齊模型才能驗 | 上游 `whisperx` 放寬 `huggingface-hub`，且能在本機實跑對齊 |

`nltk` 可達性：弱點在 `TransitionParser`、`AveragedPerceptron`、`PerceptronTagger.save_to_json`、`save_maxent_params` 的模型讀寫，且僅在啟用 `pathsec` 時才構成沙箱繞過。`whisperx` 只用 `nltk.data.load('tokenizers/punkt_tab/...')` 載入斷句器，本服務只設定 `nltk.data.path`，兩者都不呼叫上述 API。


## 2026-10-24: 依賴安全升級（Dependabot 91 筆開啟警示）

範圍：`package.json`／`packages/*/package.json`／`pnpm-lock.yaml`、`services/whisperx/uv.lock`、`services/yt-dlp/uv.lock`。作法同 2026-09-30：同主版、`overrides` 用 `^`、每個 Python 套件單獨 `uv lock --upgrade-package <pkg>==<最小修補版>`，鎖檔一律由工具重生；`pnpm install --ignore-scripts`。

**已升級**

- `sharp` 0.35.4 -> 0.35.5（`package.json`、`packages/browser-capture`、`packages/video-cli`，三處皆為精確版本）。
- `vite` 8.2.2 -> 8.2.4（`package.json`、`packages/studio`）。vitepress 用的那份由 `overrides` 的 `vitepress>vite: ^6.4.4` 解析為 6.4.5（6.4.4 是首個修補版，^ 取得範圍內最新）。
- `@vue/server-renderer`／`postcss-selector-parser`／`source-map-js`：僅出現在 `pnpm-lock.yaml`（vitepress、`@hyperframes/*` 的間接依賴），以 `pnpm update -r --depth Infinity --lockfile-only vue "@vue/*" postcss-selector-parser source-map-js` 在原範圍內升級。vue 家族一起到 3.5.44（`@vue/server-renderer` 對 `vue` 是精確相依，無法單獨取 3.5.42）、`postcss-selector-parser` 7.1.7、`source-map-js` 1.2.2。
- whisperx 鎖：`aiohttp` 3.14.4（`yarl` 1.25.1 隨之）、`certifi` 2026.10.19、`mako` 1.4.2、`multidict` 6.9.1、`opentelemetry-api` 1.45.1（整個 OpenTelemetry 家族升到 1.45.1／0.66b1，新增 `opentelemetry-exporter-http-transport`、`opentelemetry-exporter-otlp-common` 兩個同專案套件）、`pillow` 13.0.0。
- yt-dlp 鎖：`certifi` 2026.10.19。
- `nanoid` 3.3.16 -> 3.3.20（`pnpm audit` 的 high，GHSA-2v37-7h3g-55p8，範圍 `<3.3.18`；當時沒有對應的 Dependabot 警示）：`@hyperframes/core` 的 `postcss` 8.5.25 帶入，以 `overrides` 的 `nanoid: ^3.3.18` 限在 3.x。
- `nltk` 3.10.3 -> 3.10.4（GHSA-8mgp-746c-j5xp，警示範圍 `<= 3.10.3` 但 advisory 沒填 first_patched_version；3.10.4 於 2026-10-21 發行，三個修補 PR #3757／#3759／#3813 皆為其祖先 commit）。3.10.4 對缺少的 Punkt 檔案改丟 `LookupError`（3.10.3 是 `OSError`），`assert_sentence_data` 原本只攔 `(OSError, ValueError)`，缺資料時不會轉成 `UnpreparedResourceError`。已在 `except` 加入 `LookupError`，並新增 `test_a_lookup_error_from_nltk_for_missing_sentence_data_means_unprepared`（還原修正後該測試會失敗）；`pnpm test:whisperx-service` 19 項通過。

**Python 下限提到 3.11（`services/whisperx`）**

`pillow` 的 39 筆警示（4 critical、23 high、12 medium）唯一的修補版是 13.0.0，而它要求 `Python>=3.11`；`requires-python = ">=3.10,<3.14"` 讓 uv 為 3.10 分支留下 12.3.0，警示因此關不掉。有修補版的 high／critical 不能延後，所以把 `services/whisperx/pyproject.toml` 提到 `>=3.11,<3.14`。理由：`.github/workflows` 沒有任何一處測 Python 3.10（只有 3.12），checked-in 鎖選的是 3.13，等於降低的支援範圍從未被驗證過。重生後鎖內沒有 pillow 12.x，另外移除只給 3.10 分支用的 `async-timeout`、`tomli`、`numpy` 2.2.6、`pandas` 2.3.3、`scipy` 1.15.3、`scikit-learn` 1.7.2 等；沒有任何套件被升級或新增。同步改為一致：`services/whisperx/README.md`、`check.py` 的執行期檢查、`CONTRIBUTING*.md`、`docs/guide/develop.md`、`docs/zh/guide/develop.md`（Python 3.11–3.13）。`services/yt-dlp` 不用 pillow，維持 `>=3.10`。

觸發條件：若日後要恢復支援 Python 3.10，必須等 Pillow 釋出給 3.10 使用的修補版（13.x 以後的 3.10 相容發行或 12.x 的回補）。

**延後**

| 套件 | 現在 | 修補版 | 延後原因 | 觸發條件 |
| --- | --- | --- | --- | --- |
| `torch` | 2.8.0 | 2.9.1／2.10.0／2.13.0 | `uv lock --upgrade-package torch==2.9.1` 回報 `whisperx==3.8.6 depends on torch>=2.8.0,<2.9.dev0`；`whisperx 3.8.7rc1` 仍是 `torch~=2.8.0` | 穩定版 `whisperx` 放寬 torch 上限 |
| `transformers` | 4.57.6 | 5.10.0 以上（4.x 無修補版；5.10.0 已被 PyPI yanked，實際要取未被 yank 的 5.10 以上版本，目前最新為 5.20.2） | `transformers 5.x` 要求 `huggingface-hub>=1.5`，`whisperx 3.8.6` 要求 `huggingface-hub<1.0`，`uv lock` 無解。`whisperx 3.8.7rc1`（預發行）已放寬為 `huggingface-hub>=0.28.1`，在暫存目錄實測可解出 transformers 5.10.0／huggingface-hub 1.33.0，但那是預發行版、需改 `pyproject.toml` 的釘版，且 4.x -> 5.x 是主版升級，需實跑對齊模型才能驗 | `whisperx` 3.8.7 穩定版釋出，且能在本機實跑對齊 |
| `zod`（`pnpm audit` 的 high，GHSA-mrhx-c7xc-m3w5，範圍 `<4.6.6`；沒有對應的 Dependabot 警示） | 3.25.76 | 4.6.6 | 唯一修補版是 4.x，而 `chromium-bidi 17.0.2` 要求 `zod ^3.24.1`，它由 `puppeteer 25.5.0`（`@hyperframes/engine` 精確釘住）與 `puppeteer-core 25.10.0` 精確釘住。實測用 `chromium-bidi>zod: ^4.6.6` 覆寫後，`parseObject` 的錯誤分支用了 zod 3 才有的 `error.errors`，輸入不合法時丟 `TypeError: Cannot read properties of undefined (reading 'map')`，而不是 `InvalidArgumentException`（合法輸入仍正常）。本 repo 的 `browser-capture` 與 hyperframes 走預設 CDP，沒有啟用 WebDriver BiDi，但覆寫會留下潛在的相容問題，故不採用。`chromium-bidi` 最新版（158.0.8120-0）已改用 `zod ^4.6.5`，不過 `puppeteer-core` 25.10.0 與 `puppeteer` 25.5.0 都精確釘住 17.0.2 | `@hyperframes/*` 更新 `puppeteer`，且 `puppeteer-core` 升到引用 zod 4 版 `chromium-bidi` 的版本（25.16.0 引用 `chromium-bidi 157.0.8090-0`），並以實跑驗證 `browser-capture` |

重新檢查：每次 Dependabot 警示清單變動，或上述任一觸發條件成立時，重跑 `gh api repos/SanHsien/hypit/dependabot/alerts?state=open`。

**Dependabot PR 的處置**

| PR | 內容 | 與本批的關係 |
| --- | --- | --- |
| #3 | aiohttp 3.14.3 -> 3.14.4（whisperx 鎖） | 本批已包含，合併後即過時 |
| #4 | vite 8.2.2 -> 8.2.4（根） | 本批已包含，合併後即過時；#4 另外帶入 rolldown／postcss 等間接依賴更新，本批只取修補所需 |
| #5 | vite 8.2.2 -> 8.2.4（`packages/studio`） | 本批已包含，合併後即過時 |
| #6 | certifi -> 2026.10.19（yt-dlp 鎖） | 本批已包含，合併後即過時；#6 把 `uv.lock` 的 `revision` 從 3 改成 5，本批保持 3 |
| #7 | opentelemetry-api 1.44.0 -> 1.45.1（whisperx 鎖） | 本批已包含，合併後即過時；#7 同時降級 `onnxruntime` 並新增 `coloredlogs`／`humanfriendly`（與先前 PR #1 同型），**不要單獨合併** |

**`package` job（npm-package.yml）：`README Examples section could not be located`**

原因：fork 把 `README.md` 改成繁體中文（2026-09-19，標題變成 `## 示例`、`## 使用 Hypit skill`、`## 只安裝一次`），英文版另存 `README.en.md`；上游的 `scripts/pack-distribution.mjs` 仍以英文標題 `## Examples`、`## Use the Hypit skill`、`## Install once` 當錨點，所以每個 PR 的兩個 `package` job 都失敗（Dependabot PR #3 到 #7 同樣失敗）。與依賴升級無關。

取捨：這支腳本產生的是 npm 套件頁的 README，錨點、插入的 `Install the Hypit CLI (Node.js 22.15 or newer)` 段落與 `Watch the complete video examples on GitHub` 連結全是英文。
- 讓腳本也認得中文標題：要在三個錨點加中文別名，還要決定插入的是中文還是英文文字，npm 頁會變成中英混雜，之後每次改標題都要同步。
- 把 `README.md` 的標題改回英文：中文文件配英文標題，等於撤回 2026-09-19 的繁體化，且仍然是兩份 README 靠標題字面值綁在一起。
- 採用：腳本改讀 `README.en.md`。它的標題與上游相同，npm 頁維持英文，繁中 `README.md` 不受影響，錨點檢查（找不到章節就丟錯）保持原樣、沒有被跳過或放寬。

驗證：本機 `npm run pack:distribution` 成功，產出的 `dist/release/README.md` 有 `Install the Hypit CLI` 段落與 `Watch the complete video examples` 連結。接著的 `npm run check:distribution` 在本機走過安裝、`--version`、`studio --help`、`check`、`runtime up`、`doctor`，最後在清理暫存目錄時遇到 Windows 的 `EPERM`（chrome-headless-shell 仍占用檔案），本機未能看到結尾結果，以 CI 的結果為準。

## 2026-10-24：brotli／brotlicffi／setuptools 安全修補（Dependabot #110、#111、#112）

| 警示 | 套件 | 鎖檔 | 版本 |
| --- | --- | --- | --- |
| #111（critical） | brotli | `services/yt-dlp/uv.lock` | 1.2.0 -> 1.2.1 |
| #112（critical） | brotlicffi | `services/yt-dlp/uv.lock` | 1.2.0.2 -> 1.2.1.0 |
| #110（low） | setuptools | `services/whisperx/uv.lock` | 83.0.0 -> 84.1.0 |

做法：每個套件各跑一次 `uv lock --upgrade-package <套件>==<修補版>`，取最小修補版；只動鎖檔，`pyproject.toml` 的下限不需調整。鎖檔差異只含這三個套件的版本與 `files.pythonhosted.org` 的檔案網址／雜湊，沒有新增套件。

驗證：`pnpm test:whisperx-service` 19 個測試全過。yt-dlp 服務沒有測試腳本，只以 `uv run --project services/yt-dlp --frozen` 確認環境可安裝並能匯入 `brotli` 與 `yt_dlp`。

刻意不處理：#109（zod high）。chromium-bidi 17.0.2 要求 `zod ^3`，升到修補版會破壞相依，維持既有延後決定。

## 2026-10-24：修正兩個 CodeQL 判定為真的問題（js/redos、js/double-escaping）

背景：同日對 open 的 CodeQL alert 做唯讀判讀，兩個確認為真且修法明確，本次只修這兩個；其餘多為測試碼或誤報，維持不處理。兩者都是上游程式碼的缺陷，依 FORK.md 回貢判準屬於可送回上游的修正，回貢與否待維護者另行決定。

| CodeQL 規則 | 位置 | Alert 編號 |
| --- | --- | --- |
| `js/redos`（指數級回溯） | `packages/markup/src/syntax.ts:14`（`REFERENCE`） | #12 |
| `js/double-escaping` | `packages/provider-hyperframes-local/src/sampling.ts:25`（`videoSlots` 的屬性解碼） | #14 |

Alert 編號的來源：雲端工作環境查詢時回 `403 Resource not accessible by integration`，表中編號於合併前由本機維護帳號以 `gh api repos/SanHsien/hypit/code-scanning/alerts?state=open` 查得補上。

### 1. `REFERENCE` 正則的 ReDoS

- **問題**：原式 `/^[A-Za-z_][A-Za-z0-9_.:-]*(?:\.[A-Za-z_][A-Za-z0-9_.:-]*)*$/u` 的字元類 `[A-Za-z0-9_.:-]` 已含 `.`，`X*(\.X*)*` 對同一段字串有指數多種切法。輸入 `"A.".repeat(30) + "!"`（61 字元）在本次測試環境要約 13 秒才判定不合法。
- **修正**：改為 `/^[A-Za-z_][A-Za-z0-9_.:-]*$/u`。
- **等價性**：後面的群組每個字元都落在前段字元類內，所以原式能接受的字串新式都接受；新式就是原式群組重複 0 次的情形，所以反過來也成立。另以字母表 `A z _ 0 9 . : - !` 窮舉所有長度 ≤6 的字串（597,871 個）比對新舊兩式，結果 0 筆不一致。
- **測試**：`packages/markup/test/reference.test.ts`，以原式所接受的語言（不用正則的逐字元判斷）為對照，經 `parseOpeningTag` 檢查合法／不合法參考的結果不變（含長度 ≤4 的窮舉），並要求病態輸入在 50ms 內被拒絕。

### 2. HTML 實體重複還原

- **問題**：`&amp;` 先於 `&quot;`、`&lt;`、`&gt;` 還原，`&amp;lt;` 會先變成 `&lt;` 再變成 `<`，被解碼兩次。
- **修正**：`&amp;` 改為最後還原，每個實體只解碼一次。
- **測試**：`packages/provider-hyperframes-local/test/sampling.test.ts`，`&amp;lt;` 得 `&lt;`、`&amp;amp;` 得 `&amp;`，一般實體照常還原。

驗證：兩項修正各自還原後，對應測試都會失敗；`pnpm check`、`pnpm test` 前後比對沒有新增失敗。


## 2026-10-25: 依賴下限刷新、zod 警示 #109 關閉、程式碼掃描分流

- **依賴下限**：`@puppeteer/browsers` 3.2.6、`puppeteer-core` 25.16.0、`koffi` 3.3.4、`cjs-module-lexer` 2.3.0、`rollup` 4.65.0、`vite` 8.3.5（根與各套件同步）；Actions 依 SHA 重新釘選（download-artifact v8.0.2、setup-node／setup-python v7.1.0、upload-artifact v7.0.2、codeql-action v4.39.1）。已到最新的 deferral 條目移除，`@types/node` 刷到 26.6.5，`rollup-plugin-dts` 改寫真實延後原因。
- **zod #109 關閉**：先前「zod 延後」的出口條件（puppeteer-core 升到 25.16.0）已成立。`@hyperframes/engine` 實際要求的是 `puppeteer ^25.2.1`（舊鎖檔只是解析成 25.5.0，並非精確釘住），新增 `overrides` 的 `puppeteer@<25.16.0: ^25.16.0` 後，`chromium-bidi` 157 帶入 `zod` 4.6.7，鎖檔不再含 zod 3。這取代上面 2026-10-24 表格中 `zod` 一列的延後。
- **Dependabot #111／#112（brotli／brotlicffi）**：`services/yt-dlp/uv.lock` 在 main 已是 1.2.1／1.2.1.0，Dependabot 未重掃，以 inaccurate 駁回。
- **程式碼掃描 24 筆**：逐筆讀碼與實測後全數駁回，無需改碼。10 筆為測試或獨立 mkdtemp 目錄、`.github/automation` 受 `github.repository == 'hypit-ai/hypit'` 限制不在 fork 執行、其餘為本機 CLI 對自己文件／設定的多項式回溯或同使用者 stat 後讀取（需 10^4 以上病態字元才有可測延遲，無安全後果）。
- **刻意延後**：torch 3、transformers 5 仍等穩定版 `whisperx` 3.8.7（PyPI 目前只有 3.8.7rc1）。


## 2026-10-25：上游 v0.2.16 → v0.3.1 審查（移植 0.2.x 修復，暫不升 0.3）

- **審查範圍**：release 軌 63 個 commit、PR #375–#437、issue #380–#435；水位推到 `v0.3.1`（`8efbac03`）、PR 437、issue 435。
- **fork 實際程式碼基底**是 v0.2.8 加少數 cherry-pick 與自己的安全修復，`v0.2.16` 只是「已審視」水位。模擬合併：v0.2.18 只有 4 個衝突檔；v0.3.1 有 50 個（`docs/zh` 20、workflows 4、package.json／lock、examples 等），且 0.3 重寫套件結構與語法。
- **決策：現在不升 0.3。** 等 0.3.2 以上穩定；上游 issue #388（內建範例重放失敗，Windows）與 #433（caption 相鄰 Cue 回歸）仍 open，另有約 40 個修復 PR 未合併。升級前須先有完整的 render 實測。fork 的 markup 正則 ReDoS 修復在 0.3.1 仍需保留（同一個正則），HTML 實體重複還原的修復在 0.3 已不適用。
- **已移植（`git cherry-pick -x`，各自獨立 commit）**：#383 alpha Normalize 加速、#384 yt-dlp 加 curl_cffi（`uv lock --check` 通過）、#363 still-video 的 BT.709、#348 plan 回報無請求的 Producer 失敗、#355 Timeline 精確幀預檢、#377 SVS 允許 sheet 結尾文字、#336→#337→#376 poll／transport 錯誤鏈（`provider-beatapi` 在 fork 已不存在，衝突以刪除解決）。
- **略過**：#373（修的是 fork 沒取的 `089c39a` 回歸）、`5885c00`（0.3 基底）、#378 與所有微信 QR／合作夥伴行銷 commit、版號 commit、簡中文件與遷移指南、新功能 #387／#389／#390。
- **待上游合併後移植**：#394+#399（text replace 字面化，issue #393）、#395 或其後繼 #438（script 逗號數字，issue #391；10-25 複查 #438 diff 乾淨，無隱藏內容，兩者仍 open 未合併，fork 的 `lexical.ts` 有同一缺陷）、#416（Runtime Profile 解析錯誤訊息）；手工評估：#426（issue #425）、#406（簽名 URL 不入錯誤訊息）、issue #392（svs 引號值還原，疑似同源未驗證）。其餘 PR 目標套件只在 0.3 存在，隨 0.3 處理。
- **#437**（html-local GPU 影片匯出，上游標 DO NOT MERGE 的 0.3 新功能）：略過。
- **issue**：#381、#382 由上述移植解決；#380、#386、#432、#435 與 fork 無關；#388、#433 僅升 0.3 才相關。


## 2026-10-26：WhisperX 釘版警示複查（Dependabot #14–#20、#26）——無可相容修補，維持延後

沒有改任何依賴。對照 2026-10-24／10-25 的延後表，逐筆複查結果：

| 警示 | 套件／嚴重度 | 修補版 | 對應延後列 |
| --- | --- | --- | --- |
| #15、#16、#19 | `torch` medium／low／low | 2.9.1、2.10.0、2.13.0（#19 的 2.13.0 一次涵蓋三筆） | `torch` |
| #14、#17、#18、#20 | `transformers` medium／high／high／high | 5.0.0rc3、5.3.0、5.5.0、5.10.0 | `transformers` |
| #26 | `transformers` high（GHSA-x9r9-c232-4q39，範圍 `>= 4.49.0, <= 5.8.1`） | 無 `first_patched_version` | `transformers`，見下 |

**#26 之前沒有被明寫**：這筆沒有修補版，4.x 內無解（鎖檔 4.57.6 在範圍內，PyPI 上 4.57.x 最新就是 4.57.6）。
只有離開 5.8.1 以下（5.9 以上，取未被 yank 的版本）才脫離範圍，所以出口條件與 #14／#17／#18／#20 相同，
不另設一條，也不能靠版本號以外的方式宣稱已修。

**2026-10-26 複查事實**（PyPI JSON 實查）：
- `whisperx` 最新穩定版仍是 3.8.6（`torch~=2.8.0`、`huggingface-hub<1.0.0`）；預發行 3.8.7rc1 放寬了 `huggingface-hub>=0.28.1`，但仍是 `torch~=2.8.0`。
- `torch` 沒有 2.8.x 的修補發行（2.8.0 之後的穩定版是 2.9 以上）；`transformers` 4.x 沒有修補發行，最新穩定 5.20.x。
- 因此沒有任何與 `whisperx 3.8.6` 相容的修補版；不強制升級、不 override、不 dismiss、不移除 WhisperX 對齊功能。

**觸發條件（比 10-25 的「等 3.8.7」更精確）**：10-25 寫「等穩定版 `whisperx` 3.8.7」，但對 `torch` 而言 3.8.7rc1 仍卡在 2.8。
重新檢查要同時成立：(1) 穩定版 `whisperx` 的相依圖允許實際修補版的 `torch`（至少 2.13.0）與 `transformers`（5.10 以上、未被 yank）及其要求的 `huggingface-hub>=1.5`，`uv lock` 可解；
(2) `pnpm test:whisperx-service` 與本機實跑對齊模型通過。只是版本號變成 3.8.7，或只有預發行，都不算成立。
重跑：`gh api repos/SanHsien/hypit/dependabot/alerts?state=open`，並對 `https://pypi.org/pypi/whisperx/json` 查最新穩定版的 `requires_dist`。

這些警示的程式碼可達性沒有逐筆驗證，因此不主張「不受影響」，只主張「沒有相容修補可套」。

## 2026-10-27：深度掃描——fork 自有程式的缺陷修正（8 個 commit）

範圍：只看 fork 自己加的程式——`tools/`（兩支 Python 檢查腳本）、`hypit.cmd`、`.github/workflows/` 中 fork 加的與被 fork 改過的、`scripts/pack-distribution.mjs`、`services/whisperx` 的 NLTK 修補，以及 cherry-pick 的整合點（#336／#337／#376 輪詢錯誤鏈、#361 `packages status`、#345 vocabulary、#339 mux、#347 media probe）。上游原有程式不改。依賴不動：WhisperX 釘版造成的 torch／transformers 延後維持原決定，沒有升級、override 或 dismiss。

`tools/` 以前完全沒有測試。新增 `tools/tests/`（stdlib `unittest`，不連網：`gh`、registry 都以替身取代，git 只在暫存的本機 repo 跑），並由 `test/fork-tools.test.ts` 掛進 `pnpm test`，CI 的 Windows job 因此會跑。

| # | commit | 位置 | 什麼輸入出錯、錯成什麼 | 重現測試（修前失敗） |
| --- | --- | --- | --- | --- |
| 1 | `62c6f925` | `tools/check_dependency_freshness.py` `parse_workflow_actions` | `uses: owner/repo@<40 位 SHA>` 沒有版本註解時，SHA 開頭的十進位數字被當成版本（`3d3c42e…` → 下限 `3`），對任何較新 major 報 REVIEW UPDATE；字母開頭的 SHA 卻是 NO FLOOR，行為不一致 | `test_check_dependency_freshness.py::test_a_pinned_sha_without_a_version_comment_has_no_floor`（`'3' != ''`） |
| 2 | `78021b10` | 同檔 `_get_json` | 回應中途被切斷，`response.read()` 丟 `http.client.IncompleteRead`（`HTTPException`，不是 `OSError`），整支腳本帶 traceback 結束、不產報告；其他連線失敗都會變成 CHECK FAILED 並照常寫報告與 workflow output | `test_a_response_cut_off_mid_body_reads_as_unavailable_not_as_a_crash`（`IncompleteRead`） |
| 3 | `9b7a9efd` | `tools/check_upstream_updates.py` `collect_new_tickets` | `gh … list --limit 50` 只回最新 50 筆。兩次審查之間超過 50 筆新 PR／issue 時，較舊的未審項目被靜默丟掉，報告寫「N 筆」而 N 偏小，之後推進水位更把它們標成已 triage。上一輪（v0.2.16→v0.3.1）就是 63 個 commit、#375–#437 | `test_a_listing_cut_off_above_the_watermark_is_reported_as_not_checked`（4900 筆新項目只回 50 筆且當成全部）。現在上限 1000，填滿且全部仍高於水位就回 `None`（未檢查、exit 2） |
| 4 | `0c186058` | 同檔 `collect_new_commits` | `str.splitlines()` 也會在 U+2028／U+2029／U+0085／換頁／垂直定位處斷行；commit 標題含其一，一筆紀錄被切兩段，`line.split("\x1f", 2)` 丟 `ValueError`（不是 `UpstreamCheckError`），每週檢查帶 traceback 結束 | `test_a_subject_with_a_unicode_line_separator_is_one_commit`（五種分隔字元皆 `ValueError`） |
| 5 | `fd58ac7e` | 同檔 `fork_status` | 本 fork 是 clean-init 歷史，與 upstream 沒有共同祖先，`reviewed..HEAD` 就是整個 fork 歷史：報告寫「共同 baseline … baseline 之後 ahead 30」，數字隨每個 fork commit 增加，說的是假事實。現在先 `git merge-base HEAD <reviewed>`，沒有共同祖先時 `ahead` 為 `None`、報告明說；從 upstream 分出的 fork 行為不變 | `test_a_fork_with_its_own_history_has_no_ahead_count`（`3 is not None`），其兄弟測試釘住分支型 fork 的舊行為 |
| 6 | `7c70e8bc` | `tools/check_dependency_freshness.py` `_USES_RE` | YAML 允許 `uses: "owner/repo@v6"`、`uses: 'owner/repo@<sha>' # v7.0.1`；只認裸值的樣式整行不匹配，那個 Action 連 NO FLOOR 都不會出現，報告裡沒有任何一列 | `test_a_quoted_uses_value_is_read_like_an_unquoted_one`（三種寫法皆 `0 != 1`） |
| 7 | `8954e41b` | `.github/workflows/automation-check.yml`、`repository-analysis.yml` | 兩處 `actions/checkout` 釘在 `d23441a`（v6.1.0）且沒有版本註解，所以被讀成 NO FLOOR，比其他七個 workflow（v7.0.1）落後一個 major，月報從未顯示；10-25 的重新釘選也因此漏掉。改釘 `3d3c42e…`（v7.0.1，與其餘一致） | `test_every_action_pinned_in_this_repository_has_a_floor_the_check_can_compare`（修前列出 `actions/checkout@d23441a48e51`）。這兩個 workflow 無法在本機執行，推送後以 `Check repository analysis` 的 CI 結果為準 |
| 8 | `1f8331e4` | `hypit.cmd` | 「依賴未安裝」訊息在 `if not exist (...)` 區塊內、未加引號地印 `%LAUNCHER_DIR%`。cmd 在解析區塊時就展開變數（不管條件真假），安裝目錄如 `C:\Program Files (x86)\hypit\` 的 `)` 提早結束區塊：`\hypit\ was unexpected at this time`，exit 255，依賴全裝好也到不了 `node`；路徑含 `&` 時（`Tom & Jerry`）缺依賴的訊息同樣壞掉。現在路徑加引號 | `test/hypit-cmd.test.ts`（隱藏的 console 子行程，替身 `bin/hypit.mjs`；`plain`、`Program Files (x86)`、`Tom & Jerry` 三個目錄。修前 `(x86)` 兩項與 `&` 缺依賴一項失敗） |

### 刻意不修

- **`upstream-review-report.md` 被追蹤進 git**：`check_upstream_updates.py` 預設把報告寫到 repo 根目錄，每次 `dev_check.ps1` 都會改動這個被追蹤的檔，內容（HEAD、數字）永遠過期，也讓「保持乾淨工作目錄」做不到。正解是 `git rm --cached` 並加進 `.gitignore`，但那是從 repo 移除檔案，需要維護者決定；沒有動它。（**已由 2026-11-10 的決定推翻**，見文末該節。）
- **`check_dependency_freshness.py` 只讀根目錄 `package.json`**：`packages/*/package.json` 的 registry 相依（`@hyperframes/engine`、`@hyperframes/producer`、`@aws-sdk/*`、約 100 個 `@fontsource*`）完全不在月報裡。補上會一次出現大量新紅燈，其中字型套件是刻意精確釘版，需要先決定哪些要 hold／deferral，不是機械修正；留給維護者。（**已由 2026-10-30 的改動補上**：檢查器現在讀所有 workspace manifest，見文末「2026-10-30」一節。）
- **`publish-npm.yml` 未限定在上游 repo**：fork 若發 release 會嘗試走 npm trusted publishing；該信任綁在 `hypit-ai/hypit`，在 fork 只會失敗而不會發出去。要不要像 `sync-hypihub-docs.yml` 一樣加 `if: github.repository == 'hypit-ai/hypit'` 取決於 fork 是否可能自行發佈，未改。（**已由 2026-11-07 的決定處理**。）
- **`packages/markup/test/reference.test.ts` 的 50ms 牆鐘上限**：病態輸入修前要約 13 秒，50ms 在極重負載下理論上會誤報，但這次整套測試並行跑時穩定通過，沒有可重現的失敗，不動。
- **整套測試中兩個偶發失敗**（`credential-store-os/test/windows.test.ts`、`runtime-local/test/programs.test.ts`）：整套並行時一次逾時、一次 `EBUSY` 清理暫存目錄；單獨重跑都通過，判定為負載造成，與本批無關。

### 上游程式觀察清單（不改，記錄）

- `packages/package-loader-node/src/location.ts` 的 `distributionPackageDeclaring`（#361）對每個 `packages/*/package.json` 與 `services/*/package.json` 直接 `JSON.parse`、沒有 try/catch：任何一個 manifest 格式錯誤，`hypit packages status` 會以原始 `SyntaxError` 結束，而不是報告是哪個檔案。
- `services/whisperx/src/hypit_whisperx_service/resources.py` 的 `prepare_punkt_tab` 只檢查 `tokenizers/punkt_tab` 目錄存在就視為已完成，不檢查各語言檔；目錄在、語言檔缺時 `prepare` 直接返回，`assert_sentence_data` 之後才失敗。`assert_punkt_tab` 還會改寫全域 `nltk.data.path`。
- `packages/provider-hyperframes-local/src/sampling.ts` 的 `videoSlots` 只還原 `&quot; &lt; &gt; &amp;`，不認 `&#39;`／`&apos;`／數字實體；目前編譯器不會輸出這些，編譯器若改變轉義方式需同步。

### 驗證

- `tools/tests`：14 個測試通過（`python -I -m unittest discover -s tools/tests -t tools/tests`），並經 `test/fork-tools.test.ts` 由 Node 執行；每個重現測試都在修前先確認失敗。
- `test/hypit-cmd.test.ts`：6 個測試通過。
- `pnpm check` exit 0；單元測試 202 個檔案（排除 3 個會啟動 headless Chrome 的檔案）：第二次完整執行 1065 項，通過 1042、略過 23、失敗 0；第一次完整執行有上述 2 個偶發失敗，單獨重跑皆通過。
- 未執行：WhisperX 服務測試（需安裝 torch 等重型相依）、啟動瀏覽器的 3 個測試、需要 GPU 或真實模型的測試。

## 2026-10-28：依賴新鮮度（rollup）與上游 PR #439–#455、issue #447–#456 分流

**新鮮度**：月檢查只有 `rollup` 4.65.0 → 4.65.1（修補版，10-26 發佈）不是 OK 或已延後。直接升級（`266615ca`），鎖檔只動 rollup 與 26 個平台套件的雜湊，用指定的 pnpm 10.33.0 重產。`@types/node`、`rollup-plugin-dts`、`typescript` 的既有延後維持不變。上次紅燈另一個來源是當時開著的 Dependabot PR，現在 open PR 為 0。

**上游**：release 軌沒有新版（仍 `v0.3.1`）。PR #439–#446 是同一位作者（Wenjix）的安全強化，各對應 issue #447–#454。fork 基底是 v0.2.8 加移植，**8 筆 diff 都套不上**，所以照判準四移植做法，並先實查缺陷在 fork 是否存在。隱藏內容掃描（空白夾內容、超長行、`eval`／`new Function(`／`globalThis`／長 base64）8 筆皆無命中。

**提前移植**（fork 現在就有、且可由外部輸入觸發）：

| PR | head | fork 實況 | commit |
|---|---|---|---|
| #444（issue #452） | `d137a532af` | `packages/yt-dlp/src/download.ts` 把連結直接放在最後一個參數、沒有 `--`；`--plugin-dirs=<dir>` 形式的「連結」會被當選項，可從指定目錄執行 Python。新測試修前 2 筆失敗（選項形式的連結一路走到環境檢查） | `5dc763c0` |
| #443（issue #451） | `926502ed1a` | `packages/runtime-local/src/programs.ts:187` 只跳脫 ASCII 引號（U+2018–U+201B 也會結束字面值）、`$env:` 名稱未驗證、`:258` 與 `packages/credential-store-os/src/windows.ts:34` 以裸名稱 `powershell.exe` 啟動（會先找工作目錄）。測試 mock 掉 spawn／execFile，不會啟動 PowerShell；修前 4 筆失敗 | `541ab592` |
| #442（issue #450） | `3e2399d1a3` | 跨磁碟機或 UNC 目標讓 `relative()` 回絕對路徑，`build-result/src/store.ts`（兩處）、`cli/src/result-export.ts:38`、`runtime-local/src/config.ts:994` 的包含檢查都放行；build id `d:build` 是磁碟機相對路徑。build id 測試與兩個 Windows 專用的包含測試（`FileBuildResultRepository.openFile`、`exportBuildResultOutput`，路徑 `Z:foo`）修前都失敗（前者直接讀到根目錄外、回傳 `undefined`）；產生的 build id 格式 `bld_<數字>T<數字>Z_<nonce>` 不含冒號 | `d5afdfeb` |

**不提前移植（附證據與重看條件）**

| 項目 | fork 實況 | 重看條件 |
|---|---|---|
| PR #439（issue #447）markup 參照名稱 ReDoS | 已不存在：fork 的 `packages/markup/src/syntax.ts:14` 是線性的 `/^[A-Za-z_][A-Za-z0-9_.:-]*$/u`（2026-10-24 已修） | 無 |
| PR #440（issue #448）style 值跳脫 | 目標檔 `packages/composition/src/visual.ts` 只在 0.3 存在 | 升 0.3 時 |
| PR #441（issue #449）保留 `data-hypit-*` 屬性 | 缺陷存在：`packages/composition/src/track.ts:565` 允許所有 `data-*`。需要作者在自己的專案裡寫入該屬性才觸發，不是外部輸入 | 上游合併，或 fork 開始載入他人提供的專案 |
| PR #445（issue #453）三個二次方正則 | `recipe`、`text-fine` 套件 fork 沒有；`studio/src/parameters.ts` 沒有同一個正則 | 升 0.3 時 |
| PR #446（issue #454）樣板菱形展開 | 缺陷存在：`packages/text/src/program.ts:291` 同樣遞迴展開；只在作者寫出菱形呼叫圖時變慢，對自己的輸入 | 上游合併，或實際遇到 render 卡住 |
| PR #455 產品導覽錄影範例（+2102） | 0.3 新功能與範例 | 升 0.3 時 |
| issue #456 HypiHub provider 下載網址未限制 | 缺陷可能存在：fork 有 `packages/provider-hypihub`；要能影響已設定服務的回應才觸發；上游尚無 PR | 上游出修正 PR |

**順帶發現（2026-10-30 已修）**：`packages/credential-store-os/test/windows.test.ts` 的「Windows locker replaces credentials…」會真的啟動 PowerShell 並寫入 Windows 認證管理員，現在預設 skip，只有設 `HYPIT_LIVE_WINDOWS_CREDENTIALS=1` 才跑。CI 刻意不設這個變數：認證管理員在 hosted runner 上的行為不在本 fork 的支援範圍，同檔另外兩條 mock 測試已涵蓋命令組裝。手動驗證：在可丟棄的 Windows 帳號設 `HYPIT_LIVE_WINDOWS_CREDENTIALS=1` 後跑該測試檔。

**水位**：release `v0.3.1`（不變）、PR #455、issue #456、日期 2026-10-28。

## 2026-10-30：依賴新鮮度涵蓋 `packages/*`、`examples/*/packages/*`

**補上**：`tools/check_dependency_freshness.py` 的 `find_npm_manifests` 依 `pnpm-workspace.yaml` 的 `packages:` 讀所有 workspace manifest（沒有該檔時退回 `packages/*`）。`!` 開頭的 pattern 從結果扣除；`packages:` 存在但讀不到任何納入的 pattern（空區塊、只有註解、`{}`、只有排除）時丟 `DependencyCheckError`，不再靜默退回只掃根目錄。`packages:  # 註解` 與 `packages: [a, b]` 都能解析。`dependency-freshness.yml` 的 push `paths` 加上 `pnpm-workspace.yaml` 與 `packages/*/package.json`。這取代上面 2026-10-27「刻意不修」的第二條。

**第一次跑出的紅燈**：
- `koffi` 3.3.4 → 3.3.5、`rollup` 4.65.1 → 4.66.0：修補／次要版，直接升級（沿用 rollup 4.65.1 的前例 `266615ca`），`pnpm install` 後 `file-io-node`、`runtime-local` 相關測試與 `build:public-types` 通過，不 defer。
- 其餘寫進 `.github/dependency-deferrals.json`，**名單待維護者核可**（ROADMAP 對應列保留到核可）：`@aws-sdk/*`、13 個 `@fontsource*`、`@hyperframes/engine`／`producer`。三組都做了試升並還原：測試沒有失敗，保留 deferral 的理由分別是沒有連真實 AWS 的驗證、字型資料本身改變且未做渲染比對、未跑真實渲染。`@hyperframes/*` 的 0.8.0 看來只是重新編號（發佈於 0.7.111 約 2.5 小時後，相依清單與大小幾乎相同），實際差異寫在該筆 deferral；`deferredLatest: 0.8.221` 每天可能變動，registry 超過後該筆自動失效，月報轉紅即重審。
- `typescript`、`rollup-plugin-dts` 的 deferral 本次未動；`@types/node` 只把 `deferredLatest` 從 26.6.5 推到 26.6.6（同一 major，理由不變）。

## 2026-10-30：上游 PR #457 分流

**裁決：略過，不移植，沒有本線對應缺陷，ROADMAP 不留列。** #457（rponeawa，「resolve 0.4 media and rendering audit findings」，40 個檔、+873／-614）已合併，但合併目標是上游的審查分支 `codex/0.4-review`，不是上游 `main`；fork 基底是 v0.2.8 加移植，release 軌仍停在 `v0.3.1`，所以它不在 fork 的來源範圍內。

證據（對照 `gh pr diff 457 --repo hypit-ai/hypit` 與本 fork 的 `packages/`）：

| #457 動到的位置 | fork 實況 |
|---|---|
| `html-document`、`html-playback`、`html-program`、`media-local`、`media-operations`、`provider-html-local`（約 30 個檔，含 Electron 生命週期、行程樹清理、GPU 擷取、Mediabunny 內建 bundle） | 這六個套件在 fork 都不存在（0.3 重寫後才有；fork 用 `provider-hyperframes-local`），沒有對應程式可修 |
| `packages/media/src/prepared.ts`（`preparedVisualExtent`、`frameIndex`）、`packages/temporal/src/map.ts`（逆向取樣邊界方向） | fork 的 `packages/media/src` 沒有 `prepared.ts`，`packages/temporal/src` 沒有 `map.ts`，這些函式不存在，缺陷不在本線；`frameIndex` 是新功能不是修復 |
| `test/run.mjs` 用 `path.sep` 選環境測試 | fork 的 `test/run.mjs` 沒有 `/test/environment/` 篩選，同一缺陷不存在 |
| `packages/cli/test/composition/build-programs.test.ts` | 只改該測試的固定資料，與 fork 的 CLI 行為無關 |

PR 內容裡沒有本線也存在的安全或資料遺失問題，所以不另開 ROADMAP 列。重看條件：升 0.3／0.4 線時，這批 audit 修復要整批連同 0.4 重寫一起評估。`reviewed_pr_through` 推到 457。

## 2026-10-31：依賴 deferral 的決定（維護者授權派工方判斷）

維護者授權派工方決定 2026-10-30 那批 deferral 的去留，決定如下，取代 2026-10-30 一節「名單待維護者核可」的說法。

- **直接升級**：`@aws-sdk/client-lambda`、`@aws-sdk/client-s3`（3.1103.0 → 3.1161.0）、13 個 `@fontsource*`（`noto-emoji` 5.3.2，其餘 5.3.1）、`rollup-plugin-dts`（6.2.3 → 6.5.1）。升級後 `fonts-open`、三個 S3／Lambda 套件的測試（26 項）、`pnpm build:public-types`、`pnpm check` 都通過，對應 deferral 已移除。**已知限度**：字型升級帶來新的字型資料，可能改變渲染出的字形，且沒有做算圖比對；S3／Lambda 沒有連真實 AWS 測過（Lambda 的測試不經本機 HTTP 端點）。
- **留著**：`@hyperframes/engine`／`producer`（0.7.101 → 0.8.221，相依有變、未實際算圖）、`typescript`（5.9.3 → 7.0.2，試升在 `packages/studio/src/ui/main.ts` 出現 TS2882，要補 CSS side-effect import 的型別宣告）。兩組是待辦的升級驗證，不是待核可名單，理由與缺少的驗證寫在 deferral 內，ROADMAP 對應列已改寫。`_comment` 補上「尚未驗證的大版本也可暫列，須寫明缺的驗證」。
- **`@types/node`**：不能升。專案支援 Node 22/24 runtime，26.x 型別會描述 runtime 沒有的 API，維持 deferral（理由不變）。
- `dependency-freshness.yml` 的 push `paths` 再加 `services/*/package.json`、`examples/*/packages/*/package.json`（審查建議），與 `pnpm-workspace.yaml` 的納入範圍一致。
- **2026-10-31 當天 registry 又前進**：`koffi` 3.3.5 → 3.3.6、`rollup` 4.66.0 → 4.67.2 同樣直接升級（`file-io-node`／`runtime-local` 測試 22 項、`build:public-types`、`pnpm check` 通過）；`@hyperframes/*` 的 `deferredLatest` 推到 0.8.223（試升仍是 0.8.221 的結果，理由不變）。

## 2026-11-02：上游 PR #458／#459 分流

兩筆都是 OPEN。已取 PR 現行 head 全 diff 掃描隱藏內容（判準八：行內長空白、`eval(`、`new Function(`、`globalThis`、200 字元以上 base64、120 字元以上 hex、超過 600 字元單行），
命中只有 `typeof globalThis.fetch` 型別引用與 #459 一行中文文件長行，無隱藏內容。

**#458（head `dbabd8c3fe7d30d44461830ace9fe8627ff3d4ae`，4 個檔 +248／-6）：條件式，釘到 monitored，ROADMAP 中期表已列。** 缺陷在本 fork 存在：
`packages/provider-hypihub/src/provider.ts:174-186` 的 `download(url)` 對服務回傳的資產 URL 直接 `this.fetcher(url, { signal })`，沒有主機檢查、沒有 `redirect: "manual"`，
第 417 行對 `asset.url` 逐筆呼叫（請求不帶 bearer token，所以只有 SSRF／導向風險，沒有 token 外洩）。但上游修法預設只信任服務 origin 與 `*.amazonaws.com`，並新增 `assetHosts` 設定；
這會改變下載主流程（走其他 CDN 的部署會直接被拒），且 PR 未合併、內容可能再改。不在此輪移植；觸發條件：上游合併 #458，或本 fork 開始連接非自管的 HypiHub 服務。
移植時依判準四：fork 的 `download` 是單行風格且帶重試，要在每次重試與每個 redirect 都驗證，不能照抄 diff。

**#459（head `ea83a97d3cb60d84146bda7d1f5e9f22e9d64ce9`，5 個檔 +68／-22）：不採用。** 內容是說明 `20260914` 封存檔無法被 0.3 Result schema 開啟，並把範例改指向釘住 0.2.18 的 checkout。
本 fork 的實際基底是 v0.2.8（`package.json` version），沒有 0.3 的 `source.id`／`frameDomain`，該不相容不發生；`examples/complex-explainer` 存在但屬 0.2 線。
重看條件：升到上游 0.3（ROADMAP 中期表「升到上游 0.3」，其觸發條件已含 issue #388）時一併評估。

`reviewed_pr_through` 推到 459；commit／release 水位不動（無新 release）。

## 2026-11-04：Dependabot #116 `@hono/node-server`

間接依賴（`@hyperframes/engine`、`@hyperframes/producer` 宣告 `^2.0.5`，舊鎖檔解析成 2.0.12），受影響範圍 `>= 1.19.10, < 2.1.3`，修補版 2.1.3。
`pnpm-workspace.yaml` 的 `overrides` 新增 `"@hono/node-server": ^2.1.3`，鎖檔解析到 2.1.6，仍在 2.x 內，peer `hono ^4.13.5` 由 4.13.12 滿足。

維持延後不動：torch 3、transformers 5（whisperx 3.8.6 綁 `torch<2.9`、`huggingface-hub<1.0`）；PyPI 上 whisperx 仍只有預發行 `3.8.7rc1`，重看條件照上方 2026-10-26 節的觸發條件。

**2026-11-04 補記**：新增 #117（`torch` high，範圍 `< 2.10.0`，修補版 2.10.0，11-04 建立）。出口條件與 #15、#16、#19 相同（whisperx 允許 `torch>=2.13`），併入 `torch` 延後列，不另設條件。
`Dependency freshness` 的 `Mark maintenance as required` 與兩個 `Dependabot Updates`（uv `No solution found`，whisperx 綁 `torch~=2.8.0`）失敗，都來自這批既有延後，與 `@hono/node-server` override 無關；延後解除前會持續紅燈。

## 2026-11-05：Hyperframes 限版延後

- `@hyperframes/engine`／`producer` 保留 0.7.101，`deferredLatest` 為 0.9.16。新版需要 Node >=22、puppeteer ~25.11.0，producer 精確釘住同版內部套件；與 0.9.15 相比，engines 與外部依賴不變，只有內部版本前進。
- 解除條件仍為 ROADMAP 既有驗收：Chromium 完整算圖（含先前略過的 13 項測試）及完整 Windows 閘門通過。0.8.221 的舊試升不能證明 0.9.16 相容；registry 前進時重新審查。

## 2026-11-06：一般依賴精確釘版升級

- AWS Lambda／S3 3.1161.0 → 3.1162.0、koffi 3.3.6 → 3.3.7、rollup 4.67.2 → 4.67.5、vite 8.3.5 → 8.3.6；同步所有直接宣告與 pnpm lockfile。
- 移除上述五個套件及已更新的 CodeQL init／analyze 4.39.3、pnpm/action-setup 6.1.1 的 deferral；保留 Hyperframes、Node 型別與 TypeScript 的既有技術理由。

## 2026-11-07：fork 不自行發佈 npm

**決定**：本 fork 不發佈 `@hypit/hypit` 到 npm；npm 版本由上游 `hypit-ai/hypit` 發佈，fork 追隨上游而不是另立發佈線。理由：npm trusted publishing 的信任綁在 `hypit-ai/hypit` 的 `publish-npm.yml`，在 fork 發 release 只會讓 `publish` job 失敗；fork 的交付是 Windows 維護線與原始碼（`FORK.md`），不是套件。

**實作**：`.github/workflows/publish-npm.yml` 的 `version` 與 `publish` 兩個 job 加 `github.repository == 'hypit-ai/hypit' &&`，與原條件以括號合併（檔內標 `Fork patch`，與 `sync-hypihub-docs.yml`、`repository-analysis.yml` 既有的同款閘門一致）。`checks`、`package` 靠 `needs: version` 連帶 skipped，`release-assets` 靠 `needs: [package, publish]` 連帶 skipped；在 fork 觸發或發 release 時五個 job 全部 skipped。`FORK.md` 差異表已列出。

**重看條件**：維護者決定由 fork 發佈自己的 npm 套件（需改套件 scope／名稱、在 npm 設定指向 `SanHsien/hypit` 的 trusted publisher），或上游改變發佈方式（例如不再用 trusted publishing）。到時移除或改寫這個閘門。

**驗證**：YAML 解析後各 job 的 `if` 與上述一致；閘門的實際效果（fork 上五個 job 全 skipped）只能在 GitHub 上觸發 workflow 才看得到，本機未驗證。

## 2026-11-07：Hyperframes 升到 0.9.20；TypeScript 7 試升失敗，維持延後

**上游**：`hypit-ai/hypit` `main`（`2d31e887`）仍是 `typescript` 5.9.3，沒有可跟的版本；上游沒有 `@hyperframes/*` 相依，是因為它在 `589062ef`（"own HTML programs and local frame rasterization"，2026-10-07，已在審核基線 `8efbac03` 內）整個刪掉了 `packages/provider-hyperframes-local`，改由自有的 `html-program` 等套件處理。本 fork 的基底仍是 v0.2.8 加移植，保留並升級這個套件，所以 `@hyperframes/*` 是本 fork 自己的相依。

**`@hyperframes/engine`／`producer` 0.7.101 → 0.9.20（已升，deferral 已移除）**：ROADMAP 寫 0.9.16，但 registry 在 11-07 已是 0.9.20，deferral 的 `deferredLatest`（0.9.16）因此失效，月報會對 0.9.20 轉紅，所以直接升到當天最新。兩者精確釘版，鎖檔重產（pnpm 10.33.0）。Node 要求 >=22，與 `engines` `>=22.15.0` 相容。
- 驗收（同一台機器、同一個受管 Chrome Headless Shell 152.0.7928.2、`HYPIT_BROWSER_TESTS=1`、`--test-concurrency=1`、`packages/provider-hyperframes-local/test/*.test.ts` 全部）：升級前基線 53 項、通過 49、失敗 0、略過 4；升級後 53 項、通過 49、失敗 0、略過 4。略過的 4 項是 Windows 專屬 skip（`process.platform === "win32"`），不是瀏覽器閘門；ROADMAP 說的「13 項略過」是未設 `HYPIT_BROWSER_TESTS` 時的狀態，現在都有實跑，含 `local HyperFrames Provider really renders a silent frame-exact MP4 with parallel workers` 與 `explicit browser renders without installing a managed replacement`。`pnpm check` exit 0。
- 已知限度：沒有逐幀比對 0.7.101 與 0.9.20 的像素輸出，驗收是測試自身的斷言（幀數、時間軸、取樣）。

**`typescript` 5.9.3 → 7.0.2（試升失敗，已還原，deferral 改寫）**：全部釘版（根、`packages/cli`、`packages/package-loader-node`、`examples/*/packages/*`）升 7.0.2 後 `pnpm check` 失敗：
```
packages/package-loader-node/src/module-scope.ts(8,10): error TS2305: Module '"typescript"' has no exported member 'transpileModule'.
packages/package-loader-node/src/module-scope.ts(8,27): error TS2305: ... no exported member 'ModuleKind'.
packages/package-loader-node/src/module-scope.ts(8,39): error TS2305: ... no exported member 'ScriptTarget'.
packages/package-loader-node/src/module-scope.ts(8,53): error TS2305: ... no exported member 'JsxEmit'.
packages/studio/src/ui/main.ts(19,8): error TS2882: Cannot find module or type declarations for side-effect import of '../style.css'.
```
10-31 的判斷（只缺 CSS 宣告）不完整：TS2305 是真的相容性問題，不是型別宣告。`typescript@7.0.2` 的 `exports["."]` 是 `lib/version.cjs`，只匯出 `version`／`versionMajorMinor`；編譯器 API 在 `unstable/*` 子路徑。`package-loader-node` 在執行期用 `transpileModule` 轉譯專案套件的 `.ts`／`.tsx`，這是 `typescript` 在本 repo 唯一的 API 使用處（`grep` 全 repo），所以升級會讓載入器壞掉，不只是型別檢查。只升型別檢查用的根 devDependency 不可行：根 `typescript` 在 `dependencies` 內、也是載入器的執行期相依。
**重看條件**：`typescript` 發佈穩定（非 `unstable/`）的 transpile API，或維護者決定讓 `package-loader-node` 改用別的轉譯器（屬行為變更，不在依賴升級範圍）。條件成立才補 CSS 宣告並一起升所有釘版。

## 2026-11-07：上游 PR #463–#475、issue #460–#474 分流

**範圍與結果**：release 軌沒有新版（`v0.3.1` 之後 `upstream/main` 是 `2d31e887`，領先 21 個 commit，沒有 `v0.3.2` tag）。PR #463–#472、#475 全部 OPEN、沒有一筆已合併，所以**沒有可 cherry-pick 的項目，採納 0**；先查缺陷在 fork 是否存在，再分流。PR 11 筆：延後 5、不適用 6；issue 5 筆：延後 1、不適用 4。已取 11 個 PR 現行 head 的全 diff 掃描隱藏內容（判準八：行內長空白、`eval(`、`new Function(`、`globalThis`、200 字元以上 base64、120 字元以上 hex、超過 600 字元單行），命中只有 #475 日文 README 的 5 行長行，無隱藏內容。

**commit（21 個，release 軌不逐筆審）**：`8efbac03..2d31e887` 全是 0.3.2 線的內容：Bach model package 與 HypiHub provider（#390）、可嵌入 HTML 文件輸出（#387）、`media-local` 影格重用效能（#389）、0.3.2 發版準備、遷移指南與 README、微信 QR／合作夥伴行銷、發佈與範例相依（`7a0952ae`、`8a9c0538`、`a3824065`）。沒有針對 v0.2.8 基底可套用的安全、CI 壞掉或 Windows 修正，也沒有已合併的 PR 可提前取；等上游打 `v0.3.2` tag 再整批審，併入「升到上游 0.3」。

**PR #464 的 npm 釘版**：不適用。`publish-npm.yml` 的 `version`、`publish` 兩個 job 在 fork 已被 `b641cce1` 限定 `github.repository == 'hypit-ai/hypit'`（檔內第 29、78 行），fork 上這兩個 job 永遠 skipped，`npm install --global npm@11`（第 90 行）不會執行；釘版屬上游發佈線，fork 不跟。同一 PR 的另一半（`persist-credentials: false`）對 fork 成立，見下表。

### PR

「缺陷在 fork 存在」指讀 fork 原始碼確認同一路徑存在，未在 fork 上實機重現上游的重現步驟。

| PR | head | 裁決 | 一行理由（fork 實況） |
|---|---|---|---|
| #463 yt-dlp 執行期相依安全更新 | `24234b27` | 不適用 | 只改 `uv.lock`；fork 的 `services/yt-dlp/uv.lock` 已是 brotli 1.2.1、brotlicffi 1.2.1.0、certifi 2026.10.19（修補版 2026.10.18） |
| #464 移除 checkout 持久 token、釘 npm | `cb3d7657` | **延後**（已釘 monitored） | `ci.yml:25`、`sync-hypihub-docs.yml:20` 的 `actions/checkout` 沒有 `persist-credentials: false`，縱深防禦、無已知利用；npm 釘版部分不適用（見上）。觸發：上游合併，或下次動這兩個 workflow |
| #465 vite、sharp、puppeteer-core、tsx 安全更新 | `9742c989` | 不適用 | fork 鎖檔已在或超過修補版：sharp 0.35.5、vite 8.3.6／docs 用 6.4.5、puppeteer-core 25.16.0、tsx 4.23.15、zod 4.6.7、esbuild 0.28.2／0.25.12、source-map-js 1.2.2；fork 的 Dependabot open alert 沒有這些套件。其套件版本號 0.2.1 的調整屬上游發佈線 |
| #466 Pollo 不帶 API key 跟隨轉址 | `1e8102c1` | **延後**（已釘 monitored） | 缺陷在 fork 存在：`packages/provider-pollo/src/provider.ts:67` 以 `x-api-key` 呼叫 `fetch`，沒有 `redirect` 選項，預設跟隨轉址，自訂標頭會帶往轉址目標（依 PR 說明，undici 只丟 `authorization`／`cookie`）。需要設定的 Pollo origin 回 3xx 才觸發；影響是計費憑證外洩。觸發：上游合併，或 fork 設了非官方 `baseUrl`。移植時 diff 路徑不同（fork 單檔 `provider.ts`），要補修前失敗的測試 |
| #467 Result 檔案讀取不經 symlink 離開 Result | `e0468cec` | **延後**（已釘 monitored） | 缺陷在 fork 存在：`packages/build-result/src/store.ts:275`、`:542` 只做字面包含檢查（`containedResultPath`），沒有 `realpath`，symlink 或被連結的 Build 目錄會讀到 Result 外。需要使用者解壓他人提供的 Result 封存才觸發。上游 diff 檔案在 `packages/result/src/node/store.ts`，路徑不同，要依判準四移植。觸發：上游合併，或 fork 開始匯入他人的 Result 封存 |
| #468 範例鎖檔安全更新 | `97f7b62f` | 不適用 | 只動 `examples/*/package-lock.json`；fork 範例走 pnpm workspace，只有 `examples/complex-explainer/package-lock.json` 一個鎖檔，且其中沒有 esbuild、zod 條目 |
| #469 移除多項多項式回溯 | `907758ce` | **延後**（已釘 monitored） | 11 個告警逐筆對照：fork 存在的只有兩處且輸入都是自己寫的／設定的。`packages/comment-sticker/src/surface.ts:64` 的 `/\n\s*$/u` 為二次方（實測 20000 個換行後接字元 192 ms、40000 個 768 ms）；`packages/provider-hypihub/src/provider.ts:86`、`upload.ts:47` 的 `/\/+$/u` 為設定的 base URL。其餘 fork 沒有（`visual-track`、`text-fine`、`runtime-local/src/node.ts` 不存在）或已修（markup `REFERENCE` 為線性，2026-10-24）。觸發：上游合併，或實際遇到 sticker 文字／base URL 卡住 |
| #470 WhisperX 執行期相依安全更新 | `d46a4363` | 不適用 | 路徑是 `packages/provider-whisperx-local/runtime`，fork 在 `services/whisperx`：鎖檔已有 pillow 13.0.0、urllib3 2.8.0、nltk 3.10.4、certifi 2026.10.19、lightning 2.6.6，`requires-python` 已是 `>=3.11,<3.14`，`resources.py:58` 已處理 `LookupError`；fork 在該檔案的 open alert 只剩 torch、transformers，正是 PR 自己「刻意不修」的那一組。aiohttp 3.14.4、mako 1.4.2、setuptools 84.1.0 比 PR 略舊但沒有對應 open alert |
| #471 Studio 以沙箱文件提供素材與 Result | `fc696ccc` | **延後**（已釘 monitored） | 缺陷在 fork 存在：`packages/studio/src/server.ts:717-760` 的 `/__studio/material/*`、`/__studio/artifact` 以檔案自帶的 media type 回應（含 `image/svg+xml`），沒有 CSP sandbox 或 `nosniff`；`packages/studio/start.ts:155` 的 `fs.allow` 含工作區。在 Studio 來源開啟惡意 SVG 即可執行腳本並打 `/__studio/source` 等修改端點，需使用者以文件開啟素材網址、來源是他人提供的素材。本機 Studio，非遠端可達。觸發：上游合併，或 fork 開始載入他人提供的專案／素材。移植要含 `/@fs` 中介層與測試 |
| #472 html-local 只回應自己的 loopback host | `494cd0dd` | 不適用 | `packages/provider-html-local` 在 fork 不存在（0.3 才有，fork 用 `provider-hyperframes-local`）；該套件的本機伺服器在 `@hyperframes/producer` 內，不是這份程式 |
| #475 日文 README | `f10188ec` | 不適用 | 新增 `README.ja.md` 並改 `README.md`／`README.zh-CN.md` 的語言切換列；fork 的 README 是繁中主檔加 `README.en.md`、已刪簡中版，語言列結構不同，不引入 |

### Issue

| Issue | 狀態 | 裁決 | 一行理由 |
|---|---|---|---|
| #460 inline `visual:Pose` 編譯失敗 | open | 不適用 | `@hypit/visual-track` 是 0.3 套件，fork 沒有（`packages/` 無 `visual-track`） |
| #461 提案：Skill 版本與相容性唯讀 preflight | open | 不適用 | 設計提案，沒有修正；其觀察的 `@hypit/html-video@1`、`@hypit/markup/run@1` 是 0.3 識別字 |
| #462 重用 whisper.cpp 做 Apple Silicon Metal 轉錄 | open | 不適用 | 新功能，目標平台是 macOS／Metal；fork 是 Windows 專屬 |
| #473 含付費影片組件的已完成工程 Studio projection unresolved | open | **延後** | fork 有同一段程式（`packages/studio/src/execute.ts`、`programme.ts:162`）與 `minimax-h3` 套件，缺陷可能存在，但報告基於 0.3.1、需要付費生成才能重現，fork 未重現，上游也沒有修正 PR。觸發：上游出修正 PR，或 fork 使用者遇到 |
| #474 #473 的簡中版 | closed（重複，已指向 #473） | 不適用 | 重複 |

### 水位與後續

`reviewed_pr_through` 推到 475、`reviewed_issue_through` 推到 474、`reviewed_date` 2026-11-07；`reviewed_through`／`reviewed_release` 不動（無新 release）。延後的 5 個 PR（#464、#466、#467、#469、#471）釘進 `tools/upstream_baseline.json` 的 `monitored`（head 與 state=open），上游合併或改動時 `Upstream check` 會再提醒；#473 沒有 PR，只列在 ROADMAP。重看條件寫在上表，後續工作列在 ROADMAP 中期表「移植等上游合併的修正」。
**判斷備註**：#466、#467、#471 都符合 ROADMAP「能由外部輸入觸發的安全修正可在上游合併前先移植」，本輪的範圍是分流與水位，沒有提前移植；是否提前由維護者決定。

## 2026-11-07：上游尚未合併的修正，先行移植（外部輸入可觸發）

依 ROADMAP「能由外部輸入觸發的安全修正可在上游合併前先移植」，維護者派工方指示移植 #466、#467、#471、#469。每一筆都標 **ported before upstream merge (external-input reachable)**，上游 PR 仍是 OPEN；**重看條件：上游合併該 PR 後，改用上游版本取代本移植**（`monitored` 的釘選保留，PR 一合併或改動 `Upstream check` 就會提醒）。上方同日分流表中這幾筆的「延後」裁決，以本節為準。

### #466（Pollo 轉址不帶 API key）

- **上游**：PR #466，head `1e8102c1c3c6cd4411d5a1657344f1de7e0c0a7c`，OPEN。
- **移植**：`packages/provider-pollo/src/provider.ts` 的 `PolloClient.json()` 加 `redirect: "manual"`；3xx 走既有 `PolloHttpError` 路徑（`POLLO_HTTP_ERROR`，不重試），`packages/provider-pollo/src/errors.ts` 新增只報轉址目標 origin（不含路徑與查詢，避免簽名網址外洩）的說明。與上游 diff 的差異：fork 的 `PolloHttpError(status, bodyText, request)` 沒有 `response` 參數，改由呼叫端把 `Location` 放進 `request.location`；`download()` 不帶憑證，不動。
- **測試**：`packages/provider-pollo/test/redirect.test.ts` 取自上游（輪詢與送出各一筆，兩個 loopback 伺服器，第二個記錄收到的 `x-api-key`）。修前 2 筆失敗（轉址目標收到 `POLLO_SECRET_KEY`），修後 `packages/provider-pollo/test/*.test.ts` 5 筆全過。

### #467（Result 檔案讀取不經 symlink 離開 Result）

- **上游**：PR #467，head `e0468cec7493604c040b0867415c73eb6559fbf5`，OPEN。上游只處理 `build-file`；`external-file` 的 `file:` URI 仍可讀任意本機檔，上游自己標為另案，**本移植同樣不處理**。
- **移植**：`packages/build-result/src/store.ts`（上游檔案是 `packages/result/src/node/store.ts`）新增 `physicalResultPath`，以 `realpath` 比對實體路徑是否仍在「Result 根的實體路徑＋Build 相對位置」之內；只對 Result 根做實體解析，所以根本身是連結（例如指向別的磁碟）仍可用。`openFile` 與 `resolveBuildResultOutput` 讀 value 文件兩處改用它；不存在（`ENOENT`／`ENOTDIR`／`ELOOP`）回 `undefined`。
- **測試**：上游 3 個測試移到 `packages/build-result/test/result.test.ts`。修前 2 筆失敗（讀到 Result 外的檔案），修後該檔 13 筆全過。**調整**：目錄連結在 Windows 改用 junction（不需特權）；檔案符號連結需要開發人員模式或提升權限，這台機器 `EPERM`，測試偵測到就略過檔案連結的斷言並以 `t.diagnostic` 說明，其餘（連結的子目錄、被連結的 Build／日期目錄、根為連結）都有實跑。**已知限度**：檔案符號連結的情況在本機沒有實跑，只靠 junction 目錄情況與同一份 `realpath` 比對邏輯；在有權限的環境（Linux CI、開發人員模式）才會跑到。

### #471（Studio 以沙箱文件提供素材與 Result）

- **上游**：PR #471，head `fc696ccce02f54e4c59bdcd8964921e528f1f183`，OPEN。
- **移植**：`packages/studio/src/server.ts` 新增 `inertMedia()`（`Content-Security-Policy: sandbox allow-downloads` 加 `X-Content-Type-Options: nosniff`），套在 `/__studio/material/*`、`/__studio/artifact`、`/__studio/surface-preview`、`/__studio/storyboard/*` 四條回應；新增 `inertWorkspaceFile()` 與一個在 Vite 內建中介層之前註冊的中介層，讓 `/@fs`、`/@id` 對工作區內（不含 `node_modules`）檔案的回應同樣帶這兩個標頭，Studio 自己的模組不受影響。`packages/studio/start.ts` 只改註解（`fs.allow` 不變）。與上游 diff 的差異：fork 的 `configureServer` 沒有 `sourceWatch`，插入點相鄰但不同；fork 的素材路由沒有 Range 處理，所以沒有對應的 206 分支。
- **測試**：`packages/studio/test/inert-media.test.ts`。上游整合測試要編譯 0.3 專案（`visual-track`、`film`），fork 沒有對應夾具，所以改成 stub 的 Studio 網域，實測 `/__studio/artifact`（200、206、HEAD）、`/__studio/surface-preview`、`/@fs` 的 SVG 與 HTML、以及 Studio 自己的 `/src/ui/main.ts` 不帶 CSP；另有上游的 `inertWorkspaceFile` 單元測試。已驗證兩個破壞版本都會失敗：移除 CSP 標頭後 Result 的斷言失敗；只移除 `/@fs` 中介層後 `/@fs/logo.svg` 以 200 且無 CSP 回應而失敗。修後 `packages/studio/test` 全部 60 筆通過、`pnpm check` exit 0。**已知限度**：`/__studio/material` 與 `/__studio/storyboard` 需要編譯過的 session 才能走到，沒有被測試實際呼叫；它們與已測的路由呼叫同一個 `inertMedia()`，只靠讀碼確認。

### #469（多項式回溯，只取 fork 存在的兩處）

- **上游**：PR #469，head `907758ce8742b5e2864eb9fc0b5dedf7bc42102f`，OPEN。11 個告警中 fork 有的只有兩處，其餘不適用的理由見上方同日分流表；這次只移植這兩處（程式小、行為等價、有測試）。上游同 PR 的測試清理（`ranking.test.ts` 的恆等 replace、`upload.test.ts` 的 S3 路由尾端斜線）是上游測試檔自己的整理，fork 不引入。
- **移植**：`packages/comment-sticker/src/surface.ts` 的 `dedent` 把 `/\n\s*$/u` 改成由尾端往前掃的 `trimTrailingBlankLines`（結果與原正則相同：從尾端空白串中第一個換行處切掉）；`packages/provider-hypihub/src/upload.ts` 新增並匯出 `trimTrailingSlashes`，`upload.ts` 與 `provider.ts` 兩個 `apiBaseUrl` 都改用它取代 `/\/+$/u`。
- **測試**：`packages/comment-sticker/test/comment-sticker.test.ts` 新增兩段縮排案例與 200000 個換行後接字元的線性時間案例（門檻 1 秒，原版 21.8 秒、斷言失敗；移植後 0.6 秒內整個檔案跑完）；上游把換行數放 50000，在這台機器舊版約 1 秒仍低於其 2 秒門檻，所以加大。`packages/provider-hypihub/test/upload.test.ts` 新增 `trimTrailingSlashes` 與帶尾端斜線 base URL 的請求網址案例。`packages/comment-sticker` 與 `packages/provider-hypihub` 全部 71 筆通過，`pnpm check` exit 0。

## 2026-11-07：`undici` Dependabot 告警（alert #118–#146，29 筆）

**來源**：`@hyperframes/engine@0.9.20` 以**精確版本** `undici: 7.25.0` 宣告相依（producer 與 `provider-hyperframes-local` 經它引入，`pnpm why undici` 只有這一條路徑），所以宣告範圍到不了 7.28.0 以後的修補版，`pnpm update` 解不開；這是準則允許用 override 的情形（範圍不可達）。未修補版本範圍中最高的修補版是 7.30.1（14 筆 medium、10 筆 high、5 筆 low）。

**處理**：`pnpm-workspace.yaml` 的 `overrides` 加 `undici: ^7.30.1`（留在 7.x 主版內，與 `hono`、`@hono/node-server` 的前例一致），鎖檔以 pnpm 10.33.0 重產，解到 `undici@7.30.2`，鎖檔只動這一個套件三行；`pnpm install --frozen-lockfile` 通過。

**驗證**：`HYPIT_BROWSER_TESTS=1`、`--test-concurrency=1` 跑 `packages/provider-hyperframes-local/test/*.test.ts`（真實受管 Chrome）：53 項、通過 49、失敗 0、略過 4，與 2026-11-07 Hyperframes 升級時的基線相同。**限度**：告警要推送後 GitHub 重掃才會轉 fixed，本機只能確認鎖檔解到 7.30.2（高於所有告警列的修補版 7.28.0／7.29.0／7.29.1／7.30.1）；`@hyperframes/engine` 自己用 undici 的路徑（下載、HTTP 請求）沒有專屬測試，只靠上述算圖測試涵蓋。**重看條件**：`@hyperframes/engine` 改成範圍宣告或不再相依 undici 時移除此 override。

## 2026-11-10：上游 PR #485–#486、issue #476–#484 分流

**範圍與結果**：release 軌沒有新版（`v0.3.1` 之後仍無 `v0.3.2` tag，`git ls-remote --tags upstream` 最新為 `v0.3.1`）；`upstream/main` 由 `2d31e887` 前進到 `3e49a974`，領先 `8efbac03` 共 23 個 commit，多出的兩個是 #485（`2ca4e5d2`）與 #486（`3e49a974`），均已於 2026-11-09 合併。PR 2 筆：延後 1、不適用 1；issue 9 筆：全部不適用或已由前輪裁決涵蓋（#476–#478、#480、#481、#482 對應前輪已分流的 PR，#479、#483、#484 不適用）。**採納 0、無程式碼改動。**

**隱藏內容掃描**：取 #485（head `877a7a19`，+909/-0，15 檔）與 #486（head `6fb828a4`，+22/-0，4 檔）的全 diff，掃描 `eval(`、`new Function(`、`globalThis`、200 字元以上 base64、120 字元以上 hex、超過 600 字元單行、行內 40 字元以上空白。命中只有 #485 三行 `globalThis.fetch`（型別與預設 fetcher，無動態執行）；其餘無命中。

### PR

| PR | head | 狀態 | 裁決 | 一行理由（fork 實況） |
|---|---|---|---|---|
| #485 Sume 提供者（`@hypit/provider-sume`） | `877a7a19` | MERGED（`2ca4e5d2`） | **延後**（併入「升到上游 0.3」） | 新增第三方服務的提供者套件，不是安全或壞掉修正，release 軌不逐筆審。移植不可行：它建在 0.3 的端點 API（`@hypit/hypit/endpoint`、`@hypit/hypit/endpoint/http`、`defineEndpoint`、`credentialRef`），fork 現行套件（`provider-tokendance`、`provider-pollo`、`provider-hiapi`）用的是 `@hypit/endpoint-kit`，兩者不相容；另需 `scripts/check-independent-runtime-packages.mjs`（fork 沒有此檔）。觸發：上游打 `v0.3.2` 以上並升 0.3 時一併取得，屆時再決定是否保留 |
| #486 README 加 Sume 為發行夥伴 | `6fb828a4` | MERGED（`3e49a974`） | 不適用 | 只改 `README.md`、`README.zh-CN.md` 的夥伴表並加兩張 logo 圖；fork 的 README 是繁中主檔加 `README.en.md`、已刪簡中版，夥伴行銷屬上游，不引入（同 #475 的處理） |

### Issue

| Issue | 狀態 | 裁決 | 一行理由 |
|---|---|---|---|
| #476 Pollo API key 隨 3xx 轉址外送 | open | 已涵蓋 | 就是 #466 的缺陷；fork 已於 2026-11-07 移植（`redirect: "manual"`）。#466 仍 OPEN、`monitored` 保留 |
| #477 Result 內 symlink 讀到 Result 外 | open | 已涵蓋 | 就是 #467 的缺陷；fork 已於 2026-11-07 移植（`physicalResultPath`）。同一 issue 提到的 `external-file` 另案，fork 沿用 #467 不處理的範圍 |
| #478 Studio 提供的 SVG 在 Studio 來源執行腳本 | open | 已涵蓋 | 就是 #471 的缺陷；fork 已於 2026-11-07 移植（`inertMedia()`、`/@fs` 中介層） |
| #479 本機算圖伺服器接受任意 Host（DNS rebinding） | open | 不適用 | 缺陷在 `packages/provider-html-local/src/server.ts`；該套件在 fork 不存在（`packages/` 無 `provider-html-local`），與 #472 的裁決相同 |
| #480 Dependabot 告警（npm、yt-dlp、WhisperX 鎖檔） | open | 已涵蓋 | 總覽 issue，指向 #463、#465、#468、#470，四筆已於 2026-11-07 裁決「不適用」（fork 鎖檔已在或超過修補版）；fork 的 torch、transformers 告警維持延後（見 2026-10-26 條目，不以 override、dismiss 或移除 WhisperX 處理） |
| #481 CodeQL 告警分流 | open | 已涵蓋 | 指向 #469，fork 已移植存在的兩處（`dedent`、`apiBaseUrl`）；visual-track、runtime-local 的條目 fork 沒有；#445 與 #439 是 markup、text-fine 的既有修正 |
| #482 CI 移除持久 checkout token、釘 npm | open | 已涵蓋（延後） | 就是 #464；`ci.yml:25`、`sync-hypihub-docs.yml:20` 的 `actions/checkout` 仍沒有 `persist-credentials: false`（`grep persist-credentials .github/workflows` 其餘 7 個 workflow 都有），縱深防禦、無已知利用；觸發條件不變：#464 上游合併，或下次動這兩個 workflow。npm 釘版不適用（`publish-npm.yml` 在 fork 永遠 skipped） |
| #483 服務夥伴提案：Sidera | open | 不適用 | 向上游提的夥伴與提供者收錄提案，沒有缺陷、沒有修正；提供者是作者自己的 npm 套件，不屬 fork。fork 不收錄新的第三方服務夥伴 |
| #484 `[Bug]` 標題空白 | open | 不適用 | 內文是一份 3D 動畫影片腳本 JSON 與越南語分鏡表，沒有重現步驟、版本、日誌，也沒有描述任何程式缺陷 |

### 水位與後續

`reviewed_pr_through` 推到 486、`reviewed_issue_through` 推到 484、`reviewed_date` 2026-11-10；`reviewed_through`／`reviewed_release` 不動（無新 release）。`monitored` 六筆（#458、#464、#466、#467、#469、#471）head 與 state 逐筆重查，皆仍 OPEN、head 未變，不動。#485 的後續併入 ROADMAP 中期表「升到上游 0.3」。

## 2026-11-10：`upstream-review-report.md` 改為不追蹤

決定：`git rm --cached upstream-review-report.md` 並加進 `.gitignore`。推翻 2026-10-27「刻意不修」的理由是當時只卡在「移除檔案需要維護者決定」；現由規劃長決定。

- 為什麼：檢查器每次跑都改寫這個檔，內容（HEAD、數字）永遠過期，也讓工作目錄無法保持乾淨。
- 為什麼安全：內容可隨時用 `python tools/check_upstream_updates.py` 重產，git 歷史保留舊版。
- 相依檢查：全 repo grep，只有 `upstream-check.yml` 的 `Publish report` 步驟（同一個 job 先跑檢查器寫出報告再 cat，不依賴追蹤）、`docs/fork/UPSTREAM.md` 的說明文字與檢查器的預設輸出路徑引用它，沒有檔案連結指向它。該步驟加上檔案存在判斷，檢查器在寫報告前就失敗時不會讓步驟多報一個錯。

## 2026-11-13：`hono` override 下限 ^4.13.5 → ^4.13.18、`@hono/node-server` ^2.1.3 → ^2.1.6

決定：提高 `pnpm-workspace.yaml` 兩個安全 override 的下限，鎖檔解析為 `hono` 4.13.18、`@hono/node-server` 2.1.6。

- 為什麼：Hono 在 2026-11-12 發了一批通報，影響 <4.13.16，包括 GHSA-4m76-xfj5-7975（`mount()` 轉送的路徑可繞過 mount 前綴內的 middleware）、GHSA-46wx-v44x-9hh2、GHSA-4h7h-rv7c-7m2v、GHSA-h7mg-cq63-vhpq、GHSA-3gg2-335m-rxc6。原本的鎖檔是 4.13.12。`@hono/node-server` 2.1.6 修了 GHSA-qv5m-9pm6-hqp3 與 GHSA-jpvv-r467-5p4w；鎖檔原本已經是 2.1.6，這次只把下限對齊，避免日後退回。
- 範圍：兩者都在原 major 內，鎖檔只動 `hono` 的版本與 integrity 兩處。
- 證據：`pnpm install --lockfile-only` 完成；`pnpm audit --prod` 結果為 No known vulnerabilities found。`tools/dev_check.ps1` 全套 1070 pass、1 fail：`file-credentials` 的 CLI 登入測試在同機另有大型檢查並行時，子程序 55 秒逾時被砍，沒有任何輸出。單獨重跑兩次都通過（約 18 秒），與 hono 無關。

## 2026-11-15：依賴新鮮度與 OpenTelemetry 修補版

- 升級：`@puppeteer/browsers` 3.2.6 → 3.2.7、`puppeteer-core` 25.16.0 → 25.17.0，所有直接宣告同步；`koffi` 3.3.7 → 3.3.8、`rollup` 4.68.0 → 4.68.3、`vite` 8.3.6 → 8.3.8。維持各自的 major，並以 pnpm 10.33.0 重產鎖檔。Puppeteer 要求 Node >=22.12，Vite 要求 Node ^20.19 或 >=22.12，均符合本 fork 的 Node >=22.15。
- 升級理由：Puppeteer browsers 修正 Firefox 版本比較、重新導向錯誤傳遞與已安裝版本別名；puppeteer-core 25.17 增加事件與回應串流 API；Koffi 降低同步／非同步呼叫準備與釋放的開銷、延後回收暫時 trampoline、在 x86 32 位元平台強制 16 位元組堆疊對齊，並改用 MSVC v143 工具組；Rollup 修正非 ESM 輸出與陣列長度賦值的最佳化，並拒絕以 Windows 磁碟機相對路徑寫到輸出目錄外的檔名（4.68.2）；Vite 8.3.7 更新 Rolldown，8.3.8 修正 inline worker 引用的資產、`build.cssCodeSplit: false` 下的 CSS 進入點與設定載入檢查，並延後 Windows UNC 路徑的 `net use` 查詢（同版列出的 build `magicString` 修正已在同版還原）。
- AWS：`@aws-sdk/client-lambda`（`packages/transport-aws-lambda`）、`@aws-sdk/client-s3`（`packages/build-result-s3`、`packages/resource-store-s3`）3.1164.0 → 3.1169.0，照 2026-10-31、11-06 的前例直接升級，不記延後。兩版之間的相依差異只有 `@smithy/*`、`@aws-sdk/*` 間接相依的 caret 下限小幅前進，engines 仍是 Node >=20。初稿曾以「缺少真實 AWS 驗證」記延後，與前例及 `dependency-deferrals.json` 的 `_comment` 不符，而且 AWS SDK 每個工作日發版（11-09 到 11-13 連五天），`deferredLatest` 隔一個工作日就失效，所以改為升級。**已知限度不變**：沒有連真實 AWS 測過 Lambda 呼叫與 S3 上傳／下載。
- HyperFrames：engine／producer 成對 0.9.20 → 0.9.47，不記延後。相依變更：`puppeteer` `~25.11.0` → `~25.13.0`（仍由 `puppeteer@<25.16.0: ^25.16.0` override 提到 25.16.0）、`puppeteer-core` `^25.11.0` → `^25.13.0`、`undici` 精確釘 7.25.0 → 7.30.1（`undici: ^7.30.1` override 仍解到 7.30.2）、`hono` `^4.6.0` → `^4.13.16`、`@hono/node-server` `^2.0.5` → `^2.1.6`；engines 仍是 Node >=22。初稿記的延後所缺的驗證（Windows 真實瀏覽器 MP4 渲染）在本機跑得動，實跑通過（見下方驗證），所以直接升級。這不替代 ROADMAP 的套件去留決定。**已知限度**：與 2026-11-07 相同，沒有逐幀比對 0.9.20 與 0.9.47 的像素輸出，驗收是測試自身的斷言（幀數、時間軸、取樣、平行 worker）。
- `undici` override 的現況：engine 0.9.47 自己釘的 7.30.1 已是 2026-11-07 那批告警的最高修補版，override 現在只是把它再提到 7.30.2；engine 仍是精確釘版，2026-11-07 寫的移除條件（改成範圍宣告或不再相依 undici）尚未成立，override 的值（`^7.30.1`）沒有動；`pnpm-workspace.yaml` 的註解本次改寫為「2026-11-07 加入時 engine 0.9.20 釘 7.25.0、engine 0.9.47 自己釘 7.30.1，override 留作下限」。
- rolldown 1.2.19 新列出選用相依 `@rolldown/binding-wasm32-wasi`，鎖檔因此多了 `@emnapi/core`、`@emnapi/runtime`（2.0.0-beta.2，由該 binding 精確釘住的預發佈版）、`@emnapi/wasi-threads`、`@napi-rs/wasm-runtime`、`@tybys/wasm-util`；它們是選用相依，win32-x64 不會安裝使用。
- 發布時間只作審查資訊，不新增固定天數的冷卻規則（repo 內沒有 `minimumReleaseAge` 或 Dependabot cooldown 設定）。本批最新的是 `@hyperframes/*` 0.9.47（2026-11-14 發佈）與 `koffi` 3.3.8、`rollup` 4.68.3、AWS 3.1169.0（皆 2026-11-13 發佈）。
- [Dependabot #16](https://github.com/SanHsien/hypit/pull/16)：採用其 `1e42d90b9199087a56081ad3cbf534bc9ef2eb3a` 的鎖檔變更，只升 `opentelemetry-api`／`opentelemetry-sdk` 1.45.1 → 1.45.2 與 `opentelemetry-semantic-conventions` 0.66b1 → 0.66b2。此版限制 traceparent 標頭長度為 512 字元；該 PR 沒有先前 #7 的 onnxruntime 降級。不更動 torch、transformers、WhisperX 釘版與既有延後條件。

**驗證**（2026-11-15，Windows 11、Node 26.12.1、pnpm 10.33.0、uv 0.12.17；除另外註明者，都在全部升級到位後的最終狀態跑）：

| 指令 | exit | 結果 |
| --- | --- | --- |
| `pnpm install --frozen-lockfile` | 0 | 鎖檔與所有 manifest 一致 |
| `pnpm check` | 0 | 型別檢查通過 |
| `node test/run.mjs` | 0 | 1103 項、通過 1071、失敗 0、略過 32 |
| `HYPIT_BROWSER_TESTS=1`、`HYPIT_CAPTURE_TEST_BROWSER=<本機 Chrome 157.0.8103.79>`、`node --import tsx --test --test-concurrency=1 packages/provider-hyperframes-local/test/*.test.ts packages/browser-capture/test/*.test.ts` | 0 | 57 項、通過 53、失敗 0、略過 4。`provider-hyperframes-local` 49 過／4 略過（Windows 專屬 skip），與 2026-11-07 的基線相同；`browser-capture` 4 項全過（不設 `HYPIT_CAPTURE_TEST_BROWSER` 時其中 3 項因快取沒有受管 Chrome 而略過） |
| `node --import tsx --test` 跑 `packages/build-result-s3`、`packages/resource-store-s3`、`packages/transport-aws-lambda` 的測試 | 0 | 20 項全過（AWS 升級後、HyperFrames 升級前跑；之後的完整測試也含這三個檔） |
| `python tools/check_dependency_freshness.py --strict` | 0 | 只剩 `@types/node`、`typescript` 兩筆既有延後，其餘 OK |
| `pnpm audit --prod` | 0 | No known vulnerabilities found |
| `uv lock --check`（`services/whisperx`） | 0 | Resolved 123 packages |
| `pnpm test:whisperx-service` | 0 | 19 項全過；venv 實裝 `opentelemetry-api`／`sdk` 1.45.2、`semantic-conventions` 0.66b2、`torch` 2.8.0、`transformers` 4.57.6、`whisperx` 3.8.6（AWS 與 HyperFrames 升級前跑；之後 `uv.lock` 沒有再變） |
| `pnpm build:public-types` | 0 | rollup 4.68.3 產出型別包（AWS 與 HyperFrames 升級前跑；之後 `rollup` 沒有再變） |
| `gh pr diff 16 -R SanHsien/hypit` 對照本機 `uv.lock` 差異 | 0 | 增刪行逐行相同（+9／-9，只有三個 OpenTelemetry 套件） |

沒跑、或紅燈與本批無關的：
- `tools/dev_check.ps1` 整體 exit 1：型別檢查與完整測試都通過，紅在最後的 `check_upstream_updates.py --strict`（上游發了 v0.3.2，另有新 PR／issue 未分流）。上游分流另案處理，本節不涵蓋。
- 沒有連真實 AWS；沒有實跑 WhisperX 對齊模型或任何需要 GPU 的測試；沒有跑 `pnpm docs:build`（vitepress 用的 vite 6.x 本批未動）；沒有逐幀比對算圖輸出。

## 2026-11-15：上游 v0.3.2 審查（commit 25 筆、PR #487–#496、issue #489–#490）

**範圍與結果**：上游打了 `v0.3.2`（`25454bed40bbb09eaf675e217ed9901fa8ef4f2a`）。release 軌 `8efbac03..25454bed` 共 25 個 commit；新 PR 8 筆（#487、#488、#491–#496）、新 issue 2 筆（#489、#490）。**採納 0、無程式碼改動**：commit 延後 9、不適用 16；PR 延後 1、不適用 6、不採用 1（#492）；issue 延後 2。tag 之後 `upstream/main` 另有 2 個 commit（`47bfe6e9` 微信 QR、`6bacce09` #495），release 軌不審。

**為什麼沒有可採納的**：25 筆裡 21 筆在 2026-11-07 已看過（當時結論是「全是 0.3.2 線的內容，等打 tag 再整批審，併入升到上游 0.3」），這次逐筆對照 fork 的檔案確認結論不變；新增的 4 筆是 #485、#486（2026-11-10 已裁決）與 #487、#488。fork 的程式基底是 v0.2.8 加移植，這 25 筆動到的若不是 fork 沒有的套件／腳本，就是上游發佈線、行銷與 0.3 遷移文件。

**「升到上游 0.3」的觸發條件**（ROADMAP 中期表）：兩項中「上游出 0.3.2 以上」已成立；「issue #388、#433 已修」未成立（2026-11-15 `gh issue view` 兩筆仍 OPEN）。所以這輪仍不升 0.3。

**隱藏內容掃描**：對 `git diff 8efbac03..v0.3.2`（117 檔、+23765／-523）與 8 個 PR 現行 head 的全 diff，掃新增行的 `eval(`、`new Function(`、`globalThis`、200 字元以上 base64、120 字元以上 hex、超過 600 字元單行、行內 40 字元以上空白、零寬與雙向控制字元（U+200B–200F、U+202A–202E、U+2060–2064、U+FEFF、U+E0000–E007F）。命中只有：`globalThis.fetch`（range 3 行在 `provider-sume`，#491 4 行、#493／#494 各 1 行，都是預設 fetcher 或型別）、#494 一行 772 字元的 Markdown 表格列、#495 兩個 SVG 各 7 行約 1253 字元的 path 資料（該 diff 內沒有 `<script`、事件屬性或 `javascript:`）。零寬／雙向字元、`eval`、長 base64、長 hex 皆無命中。range 內 5 個二進位檔（`agentsky-*.png`、`sume-*.png`、`wechat_group.jpg`）無法以文字掃描，全屬不引入的行銷素材。

### Commit（25 筆）

「延後」一律併入 ROADMAP「升到上游 0.3」，重審條件即該列的觸發條件；「不適用」不重審。

| Commit | 主題 | 裁決 | 理由（fork 實況） |
| --- | --- | --- | --- |
| `8a9c0538` | fix(release): load build tooling only when packing | 不適用 | 改 `scripts/release-candidate.mjs` 與其測試；fork 的 `scripts/` 沒有這支腳本，也不自行發佈（2026-11-07） |
| `7a0952ae` | ci: publish tested artifacts without rebuilding | 不適用 | 上游發佈線：`publish-npm.yml` 在 fork 永遠 skipped，`select-release-run.mjs` 是發佈用。fork 有的兩支腳本只各動一處（`check-distribution.mjs` 可沿用 npm 快取、`pack-distribution.mjs` 加 `--types-built`），是配合新發佈流程的選項，不是缺陷修正 |
| `03dc6a5e` | docs: add the 0.3 project migration guide | 延後 | 0.3 遷移指南；fork 還在 0.2 線，升 0.3 時才用得到（簡中版不引入） |
| `62c372d6` | docs: move migration links to README help tables | 不適用 | 只改上游 `README.md`／`README.zh-CN.md`；fork 的 README 是繁中主檔加 `README.en.md` |
| `56826802` | docs: add Chinese migration guides and README links | 不適用 | 簡中遷移指南與簡中 README；ROADMAP「刻意不做」 |
| `847f43c5` | docs: link both migration guides from English README | 不適用 | 只改上游 README 連結 |
| `4400f336` | chore(packages): record initial ecosystem releases | 不適用 | 把 9 個套件的版號由 `0.0.0-dev` 改成 `0.1.0` 並在 README 加 npm 安裝說明；上游發佈線，fork 的對應套件維持 `0.0.0-dev`（其中 `provider-beatapi`、`depth-stack` 在 fork 不存在） |
| `a3824065` | fix(examples): install published ecosystem dependencies | 延後 | 讓範例改裝已發佈的 `^0.1.0`／`^0.3.1` 套件並加入 6 個 `package-lock.json`（+20516 行）；前提是上游已發佈的 0.3 套件，fork 範例走 pnpm workspace |
| `6c9e274b` | Merge remote-tracking branch 'origin/main' | 不適用 | 合併 commit，沒有自己的內容 |
| `8260cdc1` | docs: clarify optional component and partner provider installation | 延後 | 0.3 的選用套件安裝說明與遷移指南 |
| `85e01c76` | docs: show optional package installation commands | 延後 | 同上 |
| `7f22f0e3` | docs: add AgentSky as a launch partner | 不適用 | 合作夥伴行銷；ROADMAP「刻意不做」 |
| `398ce9c6` | feat: add embeddable HTML document output (#387) | 延後 | 新套件 `html-document`，0.3 新功能（2026-10-25 已略過 #387） |
| `ee423df5` `0d36de9a` `e26d9142` `0762c6be` `67c15455` | docs: update WeChat group QR code（5 筆） | 不適用 | 微信群 QR；fork 已移除該區塊 |
| `dc2b7a8f` | perf(media-local): reuse video frames that meet normalization requirements (#389) | 延後 | 改 `packages/media-local`；fork 沒有這個套件（fork 是 `provider-media-local`），效能改善不是缺陷修正 |
| `9b7a9772` | feat(bach): add model package and HypiHub provider support (#390) | 延後 | 新模型套件 `bach`；fork 沒有 |
| `2d31e887` | chore(release): prepare 0.3.2 with Bach as a default dependency | 不適用 | 版號 commit |
| `2ca4e5d2` | feat(sume): serve the installed video and image models on Sume (#485) | 延後 | 2026-11-10 已裁決，結論不變 |
| `3e49a974` | docs: add Sume to the launch partners (#486) | 不適用 | 2026-11-10 已裁決，結論不變 |
| `0294a9fb` | fix(hypihub): map PixVerse V6 and Bach fields the service accepts (#487) | 延後 | 見下方 PR #487 |
| `25454bed` | chore(release): include PixVerse 0.2.1 in 0.3.2 (#488) | 不適用 | 版號 commit |

### Pull requests（8 筆，`reviewed_pr_through` 推到 496）

| PR | head | 狀態 | 裁決 | 理由（fork 實況） |
| --- | --- | --- | --- | --- |
| #487 fix(hypihub): map PixVerse V6 and Bach fields | `1046e507` | MERGED（`0294a9fb`） | 延後（併入升 0.3） | 四項改動在 fork 都沒有對應的程式：(1) HypiHub 的 PixVerse 對應加 `seed`、`multi_clip`——fork 的 `packages/provider-hypihub/src/mapping.ts` 沒有任何 PixVerse 對應；(2) `aspect-ratio="auto"` 需要 reference video、`multiClip` 不可與 reference video 並用——fork 的 `packages/pixverse/src/index.ts` 沒有 `referenceVideo` port，長寬比列舉也沒有 `auto`，`validation.ts` 不存在；(3)(4) Bach 的 reference video 與 `start_time`——fork 沒有 `bach` 套件。同一缺陷在 fork 不存在 |
| #488 chore(release): include PixVerse 0.2.1 in 0.3.2 | `612111dc` | MERGED（`25454bed`） | 不適用 | 版號 |
| #491 feat(contrib): Meta Model API Providers | `d8956b78` | OPEN | 不適用 | 新增 `contrib/providers/meta-model-api`（+822），第三方服務的新 Provider，不是修正；fork 不收錄新的第三方服務 |
| #492 chore: enable esbuild and koffi build scripts via onlyBuiltDependencies | `da7e792b` | OPEN | **不採用** | 見下方 |
| #493 feat(sam-cutout) | `0c6816f8` | OPEN | 不適用 | 新套件 `sam-cutout` 與 contrib provider（+2488），新功能 |
| #494 feat(media): subject-layer composite and z-band occlusion passes | `b16ce03b` | OPEN | 不適用 | 改 `html-program`、`html-video`、`media-local`、`media-operations`、`sam-cutout`（+4148），這些套件在 fork 都不存在，且是新功能 |
| #495 docs: add Video Rebirth launch partner | `cfc3c902` | MERGED（`6bacce09`，tag 之後） | 不適用 | 合作夥伴行銷 |
| #496 docs: serve README assets via free-imgbed CDN | `5bb7e689` | OPEN | 不適用 | 把上游 `README.md`／`README.zh-CN.md` 的圖片改指向第三方圖床並刪一份範例 README；fork 的 README 結構不同，也不把素材改掛第三方主機 |

**#492 為什麼不採用**：它在 `pnpm-workspace.yaml` 加 `onlyBuiltDependencies: [esbuild, koffi]`，說明寫「本機安裝所需」。在 fork 不成立：pnpm 10 預設不跑相依套件的 build script，本 fork 每次 `pnpm install` 都印出 `Ignored build scripts: esbuild, koffi, puppeteer`，而在這個狀態下 `koffi` 3.3.8 可載入（`require('koffi').version`）、`esbuild` 0.28.2 可轉譯（`transformSync`），完整測試 1071 項通過（含用 koffi 的 `file-io-node`、`runtime-local`）。兩者的原生檔來自各自的平台選用套件（`@koromix/koffi-win32-x64`、`@esbuild/win32-x64`），不需要 install script。開啟它只會讓第三方套件在安裝時多一個執行程式的機會，與本 fork 2026-10-24 起用 `--ignore-scripts` 重產鎖檔的做法相反。重審條件：某個 `koffi` 或 `esbuild` 版本不再附 Windows x64 預編譯檔，以致不跑 build script 就無法載入。

### Issues（2 筆，`reviewed_issue_through` 推到 490）

| Issue | 狀態 | 裁決 | 理由 |
| --- | --- | --- | --- |
| #489 `runtime up` on Windows：受管程式起不來，`program.log` 被占用 | open | 延後（ROADMAP 中期表） | 見下方 |
| #490 `typo:Flow` `wrap="word"` 在字中斷行 | open | 延後（ROADMAP 中期表） | 見下方 |

**#489**：回報的程式在 fork 一模一樣——`packages/runtime-local/src/programs.ts:383` 以 `open(logPath, "a")` 開著 `program.log`，第 400 行在 Windows 走 `startWithOwnConsole`，把同一路徑交給 `Start-Process -RedirectStandardOutput`；Windows 分支確實不用 `log.fd`。但**在本機不重現**：`packages/runtime-local/test/programs.test.ts` 的「up preserves installation logs through service startup and down stops it」沒有 mock，會真的經這條路徑以 `Start-Process` 起一個 node 行程，2026-11-15 單獨重跑通過（1 項、通過 1），完整測試也通過。環境是 Windows 11 10.0.26300、Windows PowerShell 5.1.26100.9711；回報者是 Windows 10 Pro 19045、PowerShell 5.1。兩邊差在作業系統與 PowerShell 的組建，是否因此不同**未查證**。回報者建議的改法（Windows 不開那個 handle）看起來無害，但 fork 寫不出修前會紅的測試，上游也還沒有修正 PR，所以這輪不改。重審條件：上游出修正 PR，或在任何一台 Windows（尤其 Windows 10）重現。

**#490**：缺陷在 fork 存在。上游指的是 `packages/html-program/src/text.ts` 的 `renderDocument`；fork 的對應檔是 `packages/hyperframes/src/text.ts`，結構相同：每個字位是 `display:inline-grid` 的 span（第 527 行），字的外層 span 只有 `position:relative`（第 548–552 行），Flow 設 `white-space:pre-wrap; overflow-wrap:break-word`（第 431–432 行）。以同樣的標記結構在真實 Chrome 157.0.8103.79 量測（300px 寬、64px Arial、`SIGNS YOU'RE AN OVERTHINKER`）：`YOU'RE` 寬 240px、放得進一行，卻被拆成 2 行；`OVERTHINKER` 拆成 3 行。回報者建議在字的 span 加 `white-space:nowrap`，同一量測下 `YOU'RE` 回到 1 行，但 `OVERTHINKER`（462px，比容器寬）改成整個溢出、不再斷行——也就是把「比 Frame 寬的字仍會斷」這個 `break-word` 行為換掉了，回報者自己也註明字級／字位級 `Sequence` 動畫未測。上游沒有修正 PR，正確的修法需要取捨與算圖驗證，不屬於本輪「採納上游修正」的範圍，所以不改。**限度**：量測用的是手寫的同結構 HTML，沒有經 fork 的完整算圖管線重現。重審條件：上游出修正 PR（移植時對應到 `packages/hyperframes/src/text.ts`），或 fork 使用者遇到；維護者也可以決定由 fork 自行修。

### 水位與後續

`tools/upstream_baseline.json`：`reviewed_through` → `25454bed40bbb09eaf675e217ed9901fa8ef4f2a`、`reviewed_release` → `v0.3.2`、`reviewed_pr_through` → 496、`reviewed_issue_through` → 490、`reviewed_date` → 2026-11-15。`monitored` 六筆（#458、#464、#466、#467、#469、#471）檢查器回報 head 與 state 都沒變，不動；這輪沒有新增釘選（延後的 PR 只有已合併的 #487，#489、#490 是 issue，`monitored` 只收 PR）。#489、#490 加進 ROADMAP 中期表「移植等上游合併的修正」；「升到上游 0.3」一列補上觸發條件現況與 v0.3.2 帶入的項目。

### 驗證

- `python tools/check_upstream_updates.py --strict`：exit 0（commit 無待審、PR 審到 #496、issue 審到 #490、`monitored` 無變動）。
- `pwsh -NoProfile -File tools/dev_check.ps1`：exit 0，`WINDOWS DEV CHECK GREEN`；其中完整測試 1103 項、通過 1071、失敗 0、略過 32。
- 另外單獨跑 `node test/run.mjs` 兩次：第一次 exit 1（1070 通過、1 失敗），失敗的是 `packages/credential-store-os/test/windows.test.ts` 的「an oversized bridge response terminates the child and keeps secret output out of the error」（第 33 行 `child.killed` 為 `false`）；該檔單獨重跑 5 次都通過，第二次完整執行 exit 0（1071 通過、0 失敗）。這一輪沒有動到該套件；2026-10-27 已記過同一個測試檔在整套並行時偶發失敗。這次沒有查出根因，只能說是偶發，不能說與負載有關已被證實。
- `python tools/check_dependency_freshness.py --strict`：不帶 token 時因匿名 `api.github.com` 每小時 60 次的額度用完，8 個 GitHub Actions 列全部 CHECK FAILED、exit 1（同一天反覆執行造成，與依賴無關）；設 `GH_TOKEN` 後 exit 0。

## 2026-11-16：typescript 7.x 維持延後，不換轉譯器

主人授權小瑪裁決。`package-loader-node` 不改用其他轉譯器，`typescript` 維持釘 5.9.3；等 7.x 發佈穩定（非 `unstable/*`）的 transpile API 再升，屆時一併補 CSS side-effect import 的 ambient 宣告。理由：換轉譯器會改變執行期轉譯行為，收益只是提早升版。`.github/dependency-deferrals.json` 的這組 deferral 保留。

## 2026-11-19: `packages/provider-hyperframes-local` 續留到升上游 0.3

- **決定**：續留，不在現在跟進上游 `589062ef` 的刪除。等到 ROADMAP 中期列「升到上游 0.3」執行時，再一起移除這個套件，以及 `@hyperframes/*` 相依。（維護者已授權規劃長代決；由艦隊規劃長 6 代決定。）
- **理由**：
  - 上游刪掉這個套件後，改用 `html-program`、`provider-html-local` 等自有套件算圖。但那些套件是 0.3 重寫後才有的，本 fork 的基底是 v0.2.8 加逐筆移植，裡面沒有這些套件。
  - 現在跟進刪除，就等於拿掉 fork 唯一能用的本機算圖路線，又沒有替代品。
  - 要換成上游路線，本身就是 0.3 升級的工作內容。單獨先做，只會把同一份移植工作拆成兩次。
- **續留期間的升級驗證方式**：每次升 `@hyperframes/*`，都用受管 Chrome 跑 `HYPIT_BROWSER_TESTS=1 node --import tsx --test --test-concurrency=1 packages/provider-hyperframes-local/test/*.test.ts`。結果要與基線相同：53 項、通過 49、失敗 0、略過 4（Windows 專屬 skip）。結果記在該次 DECISIONS 條目。
- **重審條件**：
  - 「升到上游 0.3」的觸發條件成立（#388、#433 修好）。
  - 或者 `@hyperframes/*` 有一次升級，讓上述驗證無法回到基線，修補成本又高於提前升 0.3。


## 2026-11-19：上游 v0.3.3 審查（commit 3 筆、PR #497–#528、issue #498–#513）

**範圍與結果**：上游打了 `v0.3.3`（`9a6f688c39829857d50dc596fa1218565585a9da`）。release 軌 `25454bed..9a6f688c` 共 3 個 commit；新 PR 27 筆、新 issue 5 筆。**採納 0、無程式碼改動**；fork 實測確認有缺陷且待修的 1 筆（issue #498）記為採納待辦、進 ROADMAP 近期表。fork 的程式基底是 v0.2.8 加移植，`bach`、`nle-studio`、`visual-track`、`html-program` 等 0.3 套件在 fork 都不存在。

### Commit（3 筆）

| Commit | 主題 | 裁決 | 理由（fork 實況） |
| --- | --- | --- | --- |
| `47bfe6e9` | docs: update WeChat group QR code | 不適用 | 微信群 QR；fork 已移除該區塊 |
| `6bacce09` | docs: add Video Rebirth launch partner (#495) | 不適用 | 合作夥伴行銷；2026-11-15 已裁決 |
| `9a6f688c` | fix: restrict Bach to 1080p and prepare 0.3.3 release (#499) | 延後 | 動 `packages/bach`（fork 沒有）、`provider-hypihub` 的 Bach 路由（fork 的 `routes.ts` 沒有 Bach）與版號；併入升 0.3，同 2026-11-15 的 #390、#487 |

### Pull requests（27 筆，`reviewed_pr_through` 推到 528）

| PR | 狀態 | 裁決 | 理由（fork 實況） |
| --- | --- | --- | --- |
| #497 fix(visual-track): declare VisualClipMotion as a Track Surface output | OPEN | 不適用 | `packages/visual-track` 在 fork 不存在 |
| #499 fix: restrict Bach to 1080p and prepare 0.3.3 release | MERGED（`9a6f688c`） | 延後 | 見上，併入升 0.3 |
| #503 test(caption-fine): keep the joined-background fixture visible across its seeks | OPEN | 不適用 | 只改 `packages/caption-fine/test/layout.browser.test.ts` 的固定樣本，對應 issue #500；fork 的同一測試在 Windows 實跑通過（見 #500），無失敗可修 |
| #504 test: run capture-browser tests as an explicit serial suite | OPEN | 不適用 | 把 browser-capture、caption-fine、studio 的瀏覽器測試拆成序列套件，並改 `test/run.mjs` 與測試文件；對應 issue #501（macOS 並行逾時）。fork 的 `test/run.mjs` 結構不同，完整測試在本機穩定通過，沒有該問題 |
| #505–#512、#515–#527（共 20 筆）NLE Studio 介面調整：編輯流程、軌道高度、時間軸尾端、預覽陰影、拖放高亮、接縫、播放頭等 | 全部 MERGED | 延後 | 全部只動 `packages/nle-studio`（#521 另動 `packages/nle`），這兩個套件在 fork 不存在，且都是介面功能與樣式，不是缺陷修正；併入升 0.3 |
| #514 fix(runtime-local): launch the Windows Worker from a .ps1 file, not -EncodedCommand | OPEN（head `bc0b8bd5`） | 延後（釘 `monitored`） | 見 issue #513 |
| #528 feat(studio): add stage drag and resize handles for spatial frames | OPEN | 不適用 | 新功能（+ `frame-edit.ts` 等），fork 的 `packages/studio/src` 沒有 `frame-edit.ts`，不是缺陷修正 |

### Issues（5 筆，`reviewed_issue_through` 推到 513）

| Issue | 狀態 | 裁決 | 理由 |
| --- | --- | --- | --- |
| #498 Script：西班牙文開頭標點 `¿` `¡` 黏到前一個字 | open | **採納待辦**（ROADMAP 近期表） | 見下方 |
| #500 caption-fine：joined active-box 背景沒畫（SVG 量到 0×0） | open | 延後 | 見下方 |
| #501 瀏覽器測試在整套並行下撞 30 秒逾時 | open | 不適用 | 回報環境 macOS M1，10 核並行啟動多個 Chrome；fork 的完整測試在 Windows 穩定通過（2026-11-15 完整測試 1071 通過、0 失敗）。對應修正 PR #504 同樣不適用 |
| #502 execution-process 測試讀到寫到一半的標記檔 | open | 延後 | 見下方 |
| #513 Windows：Worker 用 `-EncodedCommand` 啟動後 8–19 秒死亡 | open | 延後（釘 PR #514） | 見下方 |

**#498**：缺陷在 fork 存在，且本機重現。`packages/script/src/lexical.ts` 的 `openingAt`（第 20 行）只把 Unicode `Ps`／`Pi`／`Sc` 當開頭標點，`¿` `¡` 屬 `Po`。實跑 `analyzeProse("Antes. ¿Cuál tienes tú?")` 的 `surfaces` 得 `["Antes. ¿","Cuál","tienes","tú?"]`，`"Antes. ¡Mira esto!"` 得 `["Antes. ¡","Mira","esto!"]`；預期是 `¿` `¡` 跟著後面的字。影響字幕 Cue 把 `¿` 顯示在前一個 Cue。回報者的修法（把 `¿¡` 明確視為開頭標點）看起來直接，上游尚無修正 PR。本輪依分流範圍不改程式碼；列入 ROADMAP 近期表，驗收要有修前紅的測試（含 Dual Text 邊界與手寫空白後）。

**#498 已採納（2026-11-19，commit `b1bedfdf`）**：`openingAt` 明確把 `¿`（U+00BF）`¡`（U+00A1）視為開頭標點，其他標點行為不變。測試在 `packages/script/test/prose-boundaries.test.ts`（基本、`¡`、Dual Text 邊界後、手寫空白後共 4 項，修前全紅、修後全綠）。上游日後出修正 PR 時改用上游版本。

**#500**：fork 有同一測試（`packages/caption-fine/test/layout.browser.test.ts`）。2026-11-19 用本機已有的 Chrome 154.0.8037.57（`HYPIT_CAPTURE_TEST_BROWSER` 指定）在 Windows 11 跑：2 項全過、0 失敗。回報環境是 macOS、Chrome for Testing 153.0.8010.12（arm64），失敗是否與平台或瀏覽器版本有關**未查證**。因此不重現、不改；重審條件是 fork 在 Windows 的瀏覽器測試開始失敗，或上游修正的根因是 `packages/caption-fine/src` 的算圖而非測試樣本。

**#502**：fork 的 `packages/runtime-local/test/execution-process.test.ts` 第 82、70 行以非原子的 `writeFile`／`appendFile` 寫標記檔，第 133、155 行 `exists()` 後 `JSON.parse`，與回報完全相同的寫法，所以同一個競態在 fork 理論上存在。但這只在測試，runtime 無缺陷；fork 完整測試在本機沒有觀察到它失敗。不改；重審條件是 fork 看到該測試出現 `Unexpected end of JSON input`（屆時用回報者的兩個修法之一，擇一即可）。

**#513**：fork 有同一條路徑——`packages/runtime-local/src/programs.ts` 的 `startWithOwnConsole`（第 250 行）以 `powershell.exe -NoProfile -NonInteractive -EncodedCommand` 啟動，`worker-process.ts` 第 219 行的 Worker 也走這裡。**實測不重現**：2026-11-19 在本機以 fork 的 `startWithOwnConsole` 起一個 `node -e "setInterval(()=>{},1000)"`，每 5 秒探測一次，40 秒內都存活（8 次探測全為 alive）。環境是 Windows 11 10.0.26300、Windows PowerShell 5.1.26100；回報者環境未寫明版本，差異**未查證**。回報者建議的改法（寫 `<log>.start.ps1` 用 `-File`）在 `Restricted` 執行原則下會失敗，是取捨，不是無害替換；同一路徑上游另有 PR #443（強化啟動，仍用 `-EncodedCommand`），尚未合併。不改；PR #514 釘進 `monitored`。重審條件：上游合併 #514 或 #443，或在任何一台 Windows 重現 Worker 在啟動後數秒到十數秒死亡。

### 水位與後續

`tools/upstream_baseline.json`：`reviewed_through` → `9a6f688c39829857d50dc596fa1218565585a9da`、`reviewed_release` → `v0.3.3`、`reviewed_pr_through` → 528、`reviewed_issue_through` → 513、`reviewed_date` → 2026-11-19；`monitored` 新增 `pr#514`（head `bc0b8bd5a5b92b37b43dc825eb1bea163bf6e318`、open）。ROADMAP 近期表新增 #498 一列；中期表「移植等上游合併的修正」補 #513／PR #514、#500、#502；「升到上游 0.3」一列補 v0.3.3 帶入的 Bach 1080p 限制（#499）與 `nle-studio` 介面調整。

## 2026-11-20：上游 PR #534–#537、issue #529–#533 分流（無新 release）

**範圍與結果**：上游沒有新 release（仍是 `v0.3.3`）；新 PR 4 筆（#534–#537）、新 issue 5 筆（#529–#533），全部 OPEN。**採納 0、無程式碼改動**。分析由 Antigravity 在獨立 clone 做（只讀），Claude 逐筆抽查行號與上游狀態後寫入。5 個 issue 描述的缺陷在 fork 都存在（fork 用 0.2 的套件名），但修正 PR 都還沒合併或根本還沒有 PR，依本檔慣例不提前移植 open PR。

| 項目 | 狀態 | 裁決 | 理由（fork 實況） |
| --- | --- | --- | --- |
| issue #529＋PR #534 typography 多段落無 id 時報 `repeats run-1` | OPEN（PR head `1b1a9eca`） | 延後（釘 `monitored`） | fork 的 `packages/typography-track/src/surface.ts:570` 把 `inlineIndex` 宣告在段落內，`program.ts:61` 以全文件共用的 id 集合檢查，同一缺陷。移植要手工改到 `typography-track`（上游已改名 `text-fine`） |
| issue #530＋PR #535 Script 語法錯誤只報字元偏移 | OPEN（PR head `64459a3c`） | 延後（釘 `monitored`） | `packages/script/src/error.ts:7` 只格式化 `(${sourceName}:${offset})`。移植時要連 fork 獨有的 `packages/script-studio/src/index.ts` 一起改（上游已併成 `packages/script/src/studio.ts`） |
| issue #530＋PR #536 Recipe（fork 為 SVS）語法錯誤只報字元偏移 | OPEN（PR head `957e846c`） | 延後（釘 `monitored`） | `packages/svs/src/parser.ts:20` 格式化 `${sourceName}:${offset}`。單檔實跑 `parseSvs` 把第 3 行第 3 欄報成 `:59`（Antigravity 實跑，未在完整依賴環境複驗） |
| issue #531 `hypit check` 遇到第一個錯誤就停 | open，無 PR | 延後 | fork 的 `compiler-node`、`elaborator`、`markup` 一路直接 `throw`，同一結構限制；跨多層的錯誤回復管線，上游未定案前不自行分岔 |
| issue #532 `audio:Clip` 接受 `audio="none"` 正規化的媒體，到 Build 才報錯 | open，無 PR | 延後 | `packages/audio-track/src/program.ts:83` 的執行期斷言與上游錯誤訊息逐字相同；編譯期只檢查 `synchronized` 型別。跨套件型別合約，等上游 |
| issue #533 Producer 失敗訊息沒帶 authoring 元素與屬性 | open，無 PR | 延後 | `packages/driver-node/src/driver.ts:494` 只包 Producer 名稱；provenance 在編譯期有算，但 protocol 的 `InvokeProducerCommand` 不帶。要改 protocol 契約，等上游 |
| PR #537 nle-studio UI 翻新 | OPEN，base `codex/reconstituted-core` | 不適用 | `packages/nle-studio` 在 fork 不存在；是 UI 新功能原型，不是缺陷修正；併入升 0.3 時再看 |

**重審條件**：PR #534／#535／#536 任一合併進 upstream/main（`monitored` 會變紅），或 fork 實際踩到該缺陷；#531–#533 等上游出對應 PR。

**未驗證**：#529、#531–#533 沒有在裝好依賴的環境實跑重現，只讀程式碼比對；#530 只單檔實跑。

### 水位

`tools/upstream_baseline.json`：`reviewed_pr_through` → 537、`reviewed_issue_through` → 533、`reviewed_date` → 2026-11-20；`monitored` 新增 `pr#534`、`pr#535`、`pr#536`。ROADMAP 中期表「移植等上游合併的修正」補這三筆。

## 2026-11-22：WhisperX 服務加 Host／Origin 檢查（DNS rebinding），先於上游移植

- **背景**：艦隊稽核發現 `services/whisperx/src/hypit_whisperx_service/server.py` 綁 `127.0.0.1:8765`，但 `do_GET`／`do_POST` 不看 `Host`，也不看 `Origin`。任何網頁經 DNS rebinding 能對本機的 `/transcribe` 發請求（可指定允許根目錄內的音檔路徑）。
- **決定**：在 `WhisperXRequestHandler` 對所有方法先檢查：`Host` 必須是 `127.0.0.1:<port>`、`localhost:<port>` 或 `[::1]:<port>`（port 取自 listener 實際埠）；有送 `Origin` 時必須是 `http://` 加上述其中一個。不符回 403 `FORBIDDEN_HOST`。沒有 `Origin` 的請求（本機 Node provider、curl）不受影響；provider 的 `baseUrl` 本來就限定這三個主機名。
- **與上游的分岔**：這是 fork 獨有的修補，上游尚未有同等檢查（未查到對應 PR）；依本檔慣例「能由外部輸入觸發的安全修正可在上游合併前先移植」，上游若自己補了就改用上游版本。已登記在 `FORK.md`「與上游的差異」。
- **驗證**：`test_service.py` 的 `HostGuardTests` 起真實 `WhisperXHttpServer`（port 0），壞 Host／壞 Origin／POST 壞 Host 皆 403，`127.0.0.1`、`localhost` Host 回 200；`pnpm test:whisperx-service` 20 項通過。

## 2026-11-22：GitHub 在 fork 上暫停 Actions，削減用量

- **背景**：Actions 頁出現「Workflows are not currently being run on this fork due to the scale of GitHub Actions usage」；API 的 `actions/permissions` 仍是 `enabled:true`、所有 workflow `active`，最後一次成功的 run 是 2026-11-21 05:20Z。做法與 SkillSpector、Skill_Seekers（`f24d7cb`）相同：量測 → 去掉 fork 用不到的 → 縮 push 觸發 → 必要檢查不加路徑過濾。
- **量測**（`gh api repos/SanHsien/hypit/actions/runs?created=>=2026-10-23` 加每個 run 的 `/jobs`；計費分鐘＝job 時長進位到整分；加權 Linux ×1、Windows ×2、macOS ×10；10-23～11-21，約 4.2 週）：

  | workflow | run 數（事件） | 加權分鐘 | runner |
  | --- | --- | --- | --- |
  | `CI`（必要檢查 `Windows CI`） | 55（push 37／PR 18） | 414 | Windows，單 job 約 3.8 分 |
  | `npm package execution` | 19（PR 18／dispatch 1） | 219 | Windows 89 分 ×2＋Linux 41 |
  | `CodeQL` | 62（push 40／PR 18／排程 4） | 177 | Linux |
  | `Upstream check` | 26（push 22／排程 4） | 26 | Linux |
  | `Dependency freshness` | 13 | 13 | Linux |
  | Dependabot（dynamic，uv／npm 安全更新為主，多數因 torch／transformers 解不出而失敗） | 約 40 | 約 45 | Linux |
  | `Notify HypiHub…`（上游專用，job 有 `github.repository` guard） | 25（全 skipped） | 0 | — |
  | **合計** | **239** | **≈896（≈215／週）** | macOS 0 |

  10-23、10-24 兩天（維護者的 PR 分支連推）占 486；扣掉後穩定期約 105／週。37 次 push CI 裡約 15 次只改 `ROADMAP.md`、`AGENTS.md`、`FORK.md`、`NOTICE.md`、`upstream-review-report.md`、`tools/upstream_baseline.json` 等 fork 紀錄；40 次 push CodeQL 只有約 6 次動到 JS／TS。用量本來就小、沒有 macOS 與排程重型 job，所以停用很可能不只看算力（同 claude-skill-social-post 的觀察），這次只能盡量縮，不能保證不再被停。
- **必要檢查**：`branches/main/protection` 只要求 `Windows CI`；rulesets 為空。`ci.yml` 原本的 `pull_request` 帶 `paths-ignore: docs/**`，只改文件的 PR 會讓必要檢查永遠停在 Expected——這次一併拿掉。
- **改動**：
  1. `ci.yml`：push 的 `paths-ignore` 加 `skills/**`、`design/**` 與上列 fork 紀錄檔、`.github/dependabot.yml`；`tools/**`、`.github/workflows/**`、`.github/dependency-deferrals.json` 刻意**不**排除（`test/fork-tools.test.ts` 會跑 `tools/tests`，後者讀真實的 workflow 釘選與 npm manifest）。`pull_request` 不再過濾。checkout 加 `persist-credentials: false`（上游 PR #464 的那一處，DECISIONS 寫的觸發條件「下次動這個 workflow」成立）。
  2. `codeql.yml`：push 只在 JS／TS／HTML 原始檔或本檔變動時跑；PR 與每週一排程不過濾，所以任何改動最遲一週內仍會被掃到。
  3. `npm-package.yml`（非必要檢查，只在 PR）：`paths-ignore` 加 `tools/**`、fork 紀錄檔、Dependabot／deferral 設定與 fork 自己的四支 workflow。
  4. 刪除 `sync-hypihub-docs.yml`：需要上游專用的 `HYPIHUB_SYNC_TOKEN`，在 fork 永遠 skipped，卻每次 docs push 產生一個 run（30 天 25 個）。這也解掉 #464 的另一處 `persist-credentials`。`repository-analysis.yml` 只有 `workflow_dispatch`、不產生 run，保留。
  5. `dependabot.yml`：npm 加 `applies-to: security-updates` 的群組，安全更新合成一個 PR，不再一則 advisory 一個 PR（每個 PR 都會跑 CI、CodeQL、npm package）。
  - 沒動：`upstream-check.yml`、`dependency-freshness.yml`（fork 自己的 gate，合計約 9／週）、`automation-check.yml`（只在 automation 路徑變動時跑）、`publish-npm.yml`（已有 fork guard）。所有 workflow 原本都有 `concurrency` cancel-in-progress（`publish-npm` 刻意 false），`uses:` 仍全部釘 40 位 SHA。
- **預估**：push CI 少約 15 次（−113）、push CodeQL 少約 34 次（−97）、HypiHub 少 25 個 skipped run；npm package 與 Dependabot 依 PR 組成而定，未計入。合計約 896 → 686 加權分鐘／30 天（≈215 → 165／週，−23%），run 數 239 → 約 155（−35%）。穩定期（扣 10-23／24）約 105 → 60／週。
- **怎麼還原**：`git revert <本 commit>`；只想恢復某一項就把對應 workflow 的 `paths`／`paths-ignore` 段刪掉、或 `git checkout <本 commit>~1 -- .github/workflows/sync-hypihub-docs.yml`。上游若改 `sync-hypihub-docs.yml`，合併時的 modify/delete 衝突一律保持刪除。
- **重新啟用與觀察**：推送後由維護者在 `https://github.com/SanHsien/hypit/actions` 按啟用；之後兩週每天看 `gh run list -R SanHsien/hypit -L 1` 的最新時間（API 的 `active` 不能當健康訊號）。
- **驗證**：本機 YAML 解析 8 支 workflow 與 `dependabot.yml` 成功、`uses:` 全為 SHA；`tools/dev_check.ps1` 綠。Actions 暫停中，GitHub 上沒有實跑。

## 2026-12-25：domutils 告警修補，torch／transformers 維持延後

- `pnpm-workspace.yaml` 的覆寫把 `domutils` 統一到 4.1.2（GHSA-67qx-9g9r-35qr、GHSA-42h4-gpjh-8xhf 等）。這裡沒有 `cheerio`；`css-select` 7 本來就用 4.x，`htmlparser2` 10 只用到 `getFeed()` 與整包轉出，換版相容。
- 驗證：`npm run check` 通過；完整測試 1107 項為 1075 通過、32 略過、0 失敗。`tools\dev_check.ps1` 內第二次跑同一套測試時，「abrupt capture exit-zero」一項在滿載下逾時（18 秒），與本次無關。
- `services/whisperx` 的 `torch`、`transformers`：PyPI 上 `whisperx` 穩定版仍是 3.8.6（`torch~=2.8.0`、`huggingface-hub<1.0.0`），條件不變，維持延後。

## 2026-12-25：上游 v0.3.4–v0.3.8（13 筆 commit）、PR #538–#797、issue #538–#776

本 fork 的程式基底仍是 v0.2.8 加移植，升 0.3 的條件不變。

| 項目 | 判定 | 理由 |
| --- | --- | --- |
| `noiz-audio`、`happywan` 兩個新模型套件與 HypiHub 路由（#545–#558、#568） | 延後 | 接在 0.3 的 `provider-hypihub` 上；併入升 0.3 |
| #570 教學影片改由 `assets.hypit.ai` 提供 | 不適用 | 對應的是 0.3 的快速入門 |
| 併入 `next`、`codex/nle-integrated` 的 216 筆 PR | 延後 | 0.4 的 NLE／WebGPU 重寫，`picture-program`、`nle-studio`、`render-local` 在本 fork 不存在 |
| issue #776：Windows 憑證寫入在 PowerShell 冷啟動時超過 10 秒而失敗 | **採用** | `credential-store-os/src/windows.ts` 有同一個上限；改為 30 秒 |
| issue #559：鎖檔相依弱點清單 | 已處理 | 本 fork 由 Dependabot 追蹤，見下一段 |
| issue #603–#609、open PR #538、#539、#591、#592、#594、#600、#616、#667、#795 | 延後 | 上游尚未合併；觸發條件是合併進 `main` 或本 fork 重現 |
| issue #550、#585、#727 | 不適用 | 功能要求或無內容 |

**相依安全更新**：`hono` 4.13.28、`css-what` 8.1.0、`postcss-selector-parser` 7.2.1、`semver` 7.8.6。`services/whisperx` 的 `pillow`（GHSA-rr9w-vmjp-9cg9）沒有修正版，只影響 `ImageMath`，本 repo 沒有使用；有修正版時由 Dependabot 帶入。CodeQL action 升到 4.39.7。

## 2026-12-25：相依套件整批更新

- 升級同主版本的更新：`@fontsource-variable/*`、`@fontsource/*` 字型、AWS SDK 3.1197.0、`koffi` 3.5.1、`sharp` 0.35.6、`tsx` 4.23.16、`vite` 8.4.6、`@puppeteer/browsers` 3.3.3、`actions/setup-node` 7.2.0。
- 延後跨主版本的更新：字型套件 `@fontsource*` 6.0（2026-12-26 才發布）、`puppeteer-core` 26、`rollup` 5、`typescript` 7、`@types/node` 26、`@hyperframes/*` 0.10。各自缺什麼驗證寫在 `.github/dependency-deferrals.json`，登錄版本更新後會自動失效。

## 2026-12-26：`torch`、`transformers` 警示修正（取代先前的延後）

`services/whisperx` 用 `override-dependencies` 把 `torch` 升到 2.16.0、`transformers` 5.27.1、`huggingface-hub` 2.8.0，連同 `torchaudio` 2.11.1、`torchvision` 0.29.2、`torchcodec` 1.0.0。`whisperx` 3.8.6 的版本限制比較舊，但實測可用。

- 實測：同一段合成英文語音，用新舊兩套環境跑「準備模型 → 轉錄 → 對齊」，15 個字的起訖時間完全相同；`transformers` 那條對齊路徑（`facebook/wav2vec2-base-960h`）結果也相同。服務測試 20 項通過。
- 沒有測：GPU。Windows 上 PyPI 的 `torch` 只有 CPU 版，不受影響；Linux 的 `torch` 改帶 CUDA 13 函式庫，`ctranslate2` 若需要 CUDA 12 要自行安裝。也沒有逐一測英文以外的對齊模型。
- `pillow`（GHSA-rr9w-vmjp-9cg9）沒有修正版，只影響 `ImageMath` 的除法與取餘數；本 repo 沒有使用 `ImageMath`，以「不受影響」關閉警示。
- 什麼時候移除：穩定版 `whisperx` 自己允許這些版本。

## 2026-12-26：CI 只在 Windows 跑

維護者只使用 Windows（2026-12-22 決定不維護 macOS 與 Linux）。`automation-check.yml` 的單元測試改在 Windows 跑。

**重審條件**：要在 Linux 或 macOS 上實際使用時。

## 2026-12-26：上游 PR #798、issue #799

- **#798（等上游）**：`hypit vocabulary` 增加 `--project`。是新選項，不是修錯；在專案資料夾內執行即可，等合併後隨版本同步。
- **#799（不處理）**：沒有可重現的步驟，看不出是哪一段程式的問題。
