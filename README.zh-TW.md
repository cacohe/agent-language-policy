# Agent Language Policy

[English](README.md) | [简体中文](README.zh-CN.md) | 繁體中文 | [한국어](README.ko-KR.md)

讓編碼 Agent 使用開發者能真正審閱的語言說明設計、計畫、風險與結論，同時保留程式碼、指令、路徑、API、識別碼、日誌和原始錯誤。

## 支援範圍

- 語言：簡體中文（`zh-CN`）、繁體中文（`zh-TW`）和韓文（`ko-KR`），預設為 `zh-CN`。
- Agent：Codex、Claude Code、Cursor、Gemini CLI 和 GitHub Copilot。
- 交付形式：可攜式 Agent Skill、專案或使用者層級常駐指令、CLI 和 Markdown 驗證器。
- 執行環境：Node.js 20 或更新版本，沒有執行階段相依套件。

## 公開發佈狀態

| 平台 | 發佈或收錄方式 | 狀態 |
| --- | --- | --- |
| [npm Registry](https://www.npmjs.com/package/agent-language-policy) | 由維護者主動發佈 | `agent-language-policy@0.1.0` 已公開發佈 |
| [GitHub Releases](https://github.com/cacohe/agent-language-policy/releases/tag/v0.1.0) | 由維護者主動發佈 | `v0.1.0` 已公開發佈 |
| [skills.sh](https://www.skills.sh/cacohe/agent-language-policy/human-decision-language) | 從公開儲存庫自動索引 | `human-decision-language` 已收錄 |
| [Agent Plugins Directory](https://agent-plugins.directory/cacohe/agent-language-policy) | 從公開儲存庫自動索引 | 外掛 `v0.1.0` 已收錄 |
| [Agensi](https://www.agensi.io/skills/human-decision-language) | 由建立者 `caco` 發佈 | `human-decision-language` 已免費公開上架 |
| MCP Market | 已連接或匯入至擁有者工作區 | `human-decision-language` 尚未發佈 |

維護者已主動向 Cursor Marketplace 提交專案，但目前尚未公開上架，也沒有可見的審核結果。Gemini CLI Gallery 採用自動發現機制：GitHub manifest 已完成索引，但公開 Gallery feed 仍處於停更狀態。OpenAI 與 Claude 公開目錄從未提交。在 MCP Market 中，已連接或已匯入不代表已發佈；截至 2026-12-09，`human-decision-language` 仍未發佈。能夠從 GitHub 直接安裝不代表已進入對應 Agent 的官方市場。

## 安裝 portable Skill

可以使用社群 `skills` CLI 將 `human-decision-language` 安裝到支援的 Agent：

```bash
npx skills add cacohe/agent-language-policy --skill human-decision-language
```

此指令只安裝 portable Skill，不安裝常駐指令、不建立設定，也不提供 Markdown 驗證器。如需這些能力，請透過 npm 或原始碼另外使用策略 CLI。

## 從 npm 使用策略 CLI

無需全域安裝即可執行已發佈的 CLI：

```bash
npx --yes --package agent-language-policy@latest -- agent-language-policy doctor
npx --yes --package agent-language-policy@latest -- agent-language-policy install --agent codex --scope project --language zh-TW --dry-run
npx --yes --package agent-language-policy@latest -- agent-language-policy install --agent codex --scope project --language zh-TW
```

請在需要寫入常駐規則的目標專案中執行指令。可將 `codex` 和 `zh-TW` 替換為其他支援的 Agent 與語言。

## 策略邊界

- 設計、計畫、審查、進度、風險與核准請求等人類決策內容使用目標語言。
- 技術字面值保留英文或原文。
- README、產品文件、UI 文案、程式碼註解、commit message、PR、changelog 和公開 API 文件遵循儲存庫及目標讀者慣例。
- 自然語言指令無法保證模型完全遵循；驗證器可額外檢查寫入儲存庫的 Markdown 方案文件。

## 從原始碼安裝

```bash
git clone https://github.com/cacohe/agent-language-policy.git /path/to/agent-language-policy
cd /path/to/agent-language-policy
npm test
cd /path/to/your-project
node /path/to/agent-language-policy/bin/agent-language-policy.mjs doctor
node /path/to/agent-language-policy/bin/agent-language-policy.mjs install --agent codex --scope project --language zh-TW --dry-run
node /path/to/agent-language-policy/bin/agent-language-policy.mjs install --agent codex --scope project --language zh-TW
```

可將 `codex` 替換為 `claude-code`、`cursor`、`gemini-cli` 或 `github-copilot`，目標語言也可改成 `zh-CN` 或 `ko-KR`。Cursor 使用者規則需依 CLI 提示手動設定。

## 儲存庫目錄

| 路徑 | 職責 |
| --- | --- |
| `skills/` | 可攜式 Agent Skills 及其自包含參考資料 |
| `policy/` | CLI 使用的規範語言資料 |
| `src/cli/` | 指令解析與編排 |
| `src/configuration/` | 設定解析、語言設定載入和策略產生 |
| `src/installation/` | Agent 介面卡和受管理區塊生命週期 |
| `src/validation/` | Markdown 本文擷取和語言驗證 |
| `bin/` | 可執行進入點 |
| `scripts/` | 靜態驗證和套件發佈驗證 |
| `test/` | 單元、整合、結構和套件測試 |
| `.github/workflows/` | 跨平台持續整合 |

## 狀態、驗證與解除安裝

```bash
node /path/to/agent-language-policy/bin/agent-language-policy.mjs status --agent codex --scope project
node /path/to/agent-language-policy/bin/agent-language-policy.mjs validate docs/plans/feature.md --language zh-TW
node /path/to/agent-language-policy/bin/agent-language-policy.mjs uninstall --agent codex --scope project --dry-run
node /path/to/agent-language-policy/bin/agent-language-policy.mjs uninstall --agent codex --scope project
```

解除安裝只會刪除工具管理的區塊。安裝器修改既有檔案前會建立備份，Skill 也不會預先授權工具或 shell 權限。五種 Agent 的檔案對應均有自動化測試。已核實的公開發佈與目錄收錄狀態請參閱[公開發佈狀態](#公開發佈狀態)。

設計、專案政策與歷史請參閱[架構說明](docs/architecture.md)、[SECURITY.md](SECURITY.md) 和 [CHANGELOG.md](CHANGELOG.md)。一般問題請提交至 [GitHub Issues](https://github.com/cacohe/agent-language-policy/issues)，安全漏洞請依 `SECURITY.md` 的私密流程回報。

## 開發

```bash
npm test
npm run verify
```
