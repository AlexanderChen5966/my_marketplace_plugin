# alexanderchen5966-marketplace

個人開發流程的 Claude Code plugin。一個角色＝一個資料夾啟用哪幾包，不需要另外的啟動器。

## 有哪些包

| 包 | 版本 | 內容 | 依賴 |
|---|---|---|---|
| `core` | 1.0.0 | multiagent-handoff、cross-platform-archive-agent、grilling、grill-me、retro、writing-for-agents | 無 |
| `dev` | 1.0.0 | requirements、stack-review、doc-update、doubt-check、tdd、diagnosing-bugs、pr、project-documentation、ai-pair；agent `code-reviewer` | `core` |
| `dev-app` | 1.0.0 | figma-to-requirements（App 專案） | `dev` |
| `dev-web` | 1.0.0 | flutter-ui-compare（網頁與 Flutter Web 並排比對） | `dev` |
| `design` | 0.1.0 | anti-ai-look、design-review、design-md-init | `core` |
| `research` | 0.1.0 | NotebookLM 研究知識庫（14 個 skill），見 `plugins/research/README.md` | `core` |
| `teaching` | 0.1.0 | NotebookLM 備課知識庫（19 個 skill），見 `plugins/teaching/README.md` | `core` |

0.1.0 的包還沒在實際工作中用過。

**Matt Pocock 的 skill 已經包在裡面**：`core` 收了 grilling、grill-me、retro、writing-for-agents，`dev` 收了 tdd、diagnosing-bugs、pr，不用另外裝 Matt 的 plugin。來源版本與本機修改見各包的 `MATTPOCOCK-SOURCE.md`，授權見 `LICENSE-mattpocock`（MIT）。上游更新不會自動跟上。

## 安裝

### 1. 加入 marketplace

```bash
claude plugin marketplace add AlexanderChen5966/my_marketplace_plugin
# 或用本機 clone：claude plugin marketplace add ~/.agents/marketplace
```

### 2. user 層裝 `core`（每台電腦一次）

```bash
claude plugin install core@alexanderchen5966-marketplace
```

**一定要先裝 `core`。** 包的依賴只寫在說明裡，`plugin.json` 沒有宣告，裝 `dev` 不會自動帶上 `core`；少了 `core`，requirements 遇到模糊需求時叫不到 `core:grilling`。

### 3. 依角色在各資料夾加裝（`--scope local`）

在要用的資料夾（git repo 請在根目錄）執行：

| 角色 | 要裝的包 |
|---|---|
| App 工程師 | `dev`、`dev-app` |
| 網頁前端 | `dev`、`dev-web` |
| App＋網頁（同一個 repo） | `dev`、`dev-app`、`dev-web` |
| 個人專案寫程式 | `dev` |
| UI/UX 設計 | `design` |
| 教授做研究／備課 | `research`／`teaching`（先用工具包的 `setup.sh` 建知識庫資料夾） |

```bash
cd <資料夾>
claude plugin install dev@alexanderchen5966-marketplace --scope local
claude plugin install dev-web@alexanderchen5966-marketplace --scope local
```

- 一律用 `--scope local`：設定寫進 `.claude/settings.local.json`，不會進公司 repo 的版控；`project` scope 會改到團隊共用的 `.claude/settings.json`
- 公司 repo 另外啟用公司的 `slc-core`＋該系統的 `slc-*`；個人資料夾不要裝公司的包
- 設定只對該 repo 生效：上層資料夾（例如 `~/GitLab`）寫一份不會套用到底下的 repo；repo 根目錄啟用後，子資料夾都吃得到，但子資料夾關不掉根目錄已啟用的包

### 4. 確認

開一個新 session，skill 清單應出現帶前綴的名稱（例：`dev:requirements`、`core:grilling`），而且同一個 skill 只有一份。若同時看到 `requirements` 和 `dev:requirements`，代表 `~/.claude/skills/` 還有舊的 symlink，要拿掉。

### headless 使用（`claude -p`）

非互動 session 預設讀不到 plugin 內的 `references/*.md`，要在 `~/.claude/settings.json` 的 `permissions.allow` 加上 marketplace 所在路徑，例如：

```json
"Read(~/.agents/marketplace/**)"
```

## 維護

- skill 本體不在這個 repo：共用的在 `~/.agents/skills/`，Claude 專屬的（ai-pair、flutter-ui-compare、code-reviewer）在 `~/.agents/claude-only/`。改本體後跑 `scripts/sync-plugins.sh sync`，再用 `check` 確認一致
- `research`、`teaching` 的本體是 NotebookLM 工具包，用 `scripts/sync-kits.sh`
- 本機目錄型 marketplace 直接讀這個資料夾，改檔後開新 session 就生效，不靠 `plugin.json` 的版本號
