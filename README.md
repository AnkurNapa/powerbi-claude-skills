<div align="center">

<img src="assets/logo.svg" alt="Power BI Claude Skills" width="100%" />

# ⚡ Power BI Claude Skills

### *Expert Power BI development for Claude Code — DAX patterns, PBIR schemas, and pixel-perfect dashboard design.*

<br/>

[![License: MIT](https://img.shields.io/badge/License-MIT-D97706?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude-Code-D97706?style=for-the-badge&logo=anthropic)](https://claude.ai/code)
[![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?style=for-the-badge&logo=powerbi)](https://powerbi.microsoft.com/)
[![SQLBI](https://img.shields.io/badge/SQLBI-Methodology-8B4513?style=for-the-badge)](https://www.sqlbi.com/)

**[Install](#-installation) • [Usage](#-usage) • [Skills](#-whats-inside) • [Design Rules](#-design-system) • [Edge Cases](#%EF%B8%8F-documented-edge-cases) • [Contribute](#-contributing)**

</div>

---

## 🎯 What this does

Turns Claude Code into a **senior Power BI developer** who:

- ✅ Writes DAX using **Marco Russo & Alberto Ferrari's SQLBI patterns** (context transition, time intelligence, customer analytics)
- ✅ Knows every **PBIP/PBIR/TMDL edge case** that breaks dashboards (learned from hours of real debugging)
- ✅ Designs dashboards following **Reid Havens, Bas Daans, Kurt Buhler & IBCS** pixel-level specs
- ✅ Orchestrates the **full agentic toolkit** — `pbir-cli`, `pbi-cli`, Microsoft's Power BI MCP, Tabular Editor, data-goblin plugins

Claude activates this skill automatically when you mention DAX, Power BI, TMDL, PBIP, dashboards, or visuals.

<br/>

## 💡 Why this exists

I built a 5-page brewery dashboard through Claude Code over an entire day. I hit every wall:

- The PBIP visual schema is **undocumented** — `projections` under `visual` crashes Power BI with a cryptic error
- **Donut charts use `Values`** instead of `Y` (unlike every other chart) — silently fails validation
- Measures created via `pbi-cli` **vanish on PBI restart** unless you also add them to TMDL
- Power BI Desktop **silently overwrites** your TMDL edits if it's running when you save
- Data source path changes break **all 23 tables at once** with no error, just "missing references"

This skill bundles every trap so the next person doesn't lose a day to them. **Read it once, let Claude handle it forever.**

<br/>

## ⚡ Installation

### Prerequisites

| Tool | Version | Purpose |
|---|---|---|
| [Claude Code](https://claude.ai/code) | Latest | The agent that uses the skill |
| [Power BI Desktop](https://powerbi.microsoft.com/) | 2.152+ | With **Developer Mode** enabled for PBIP |
| [Python](https://python.org) | 3.10+ | For `pbir-cli` and `pbi-cli` |
| [Node.js](https://nodejs.org) | 18+ | For Microsoft PBI MCP server (optional) |

<br/>

### 1️⃣ Clone the repo

```bash
git clone https://github.com/AnkurNapa/powerbi-claude-skills.git
cd powerbi-claude-skills
```

### 2️⃣ Install the skill

<details open>
<summary><b>🪟 Windows</b></summary>

```powershell
# PowerShell
New-Item -ItemType Directory -Force -Path "$env:USERPROFILE\.claude\plugins\user-skills"
Copy-Item -Recurse skills\sqlbi-powerbi-guide "$env:USERPROFILE\.claude\plugins\user-skills\"
```

```bash
# Git Bash / WSL
mkdir -p "$USERPROFILE/.claude/plugins/user-skills"
cp -r skills/sqlbi-powerbi-guide "$USERPROFILE/.claude/plugins/user-skills/"
```
</details>

<details>
<summary><b>🍎 macOS / 🐧 Linux</b></summary>

```bash
mkdir -p ~/.claude/plugins/user-skills
cp -r skills/sqlbi-powerbi-guide ~/.claude/plugins/user-skills/
```
</details>

### 3️⃣ Install the agentic toolkit (recommended)

The skill **orchestrates** these tools. Install them for the complete workflow:

```bash
# Create/modify PBIP report visuals, pages, themes
pip install pbir-cli

# Live Analysis Services connection to running Power BI Desktop
pip install pbi-cli-tool
pbi-cli skills install
```

<details>
<summary><b>Optional but highly recommended</b></summary>

```bash
# Microsoft's official Power BI MCP server
npm install -g @microsoft/powerbi-modeling-mcp

# Add to Claude Code config (~/.claude.json)
{
  "mcpServers": {
    "powerbi-modeling-mcp": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@microsoft/powerbi-modeling-mcp@latest", "--start", "--readwrite"]
    }
  }
}

# data-goblin marketplace (6 specialized Power BI plugins)
claude plugin marketplace add data-goblin/power-bi-agentic-development
claude plugin install reports@power-bi-agentic-development
claude plugin install semantic-models@power-bi-agentic-development
claude plugin install pbip@power-bi-agentic-development
claude plugin install pbi-desktop@power-bi-agentic-development
claude plugin install tabular-editor@power-bi-agentic-development
```

</details>

### 4️⃣ Reload Claude Code

```bash
/reload-plugins
/skills    # Should show: sqlbi-powerbi-guide
```

✅ **You're done.** Claude now has Power BI superpowers.

<br/>

## 🚀 Usage

Just **talk to Claude normally** — the skill auto-activates on these triggers:

| Topic | Keywords | Claude Does |
|---|---|---|
| 📊 **DAX Authoring** | `DAX`, `measure`, `CALCULATE`, `SUMX`, `time intelligence`, `YoY`, `YTD` | Writes SQLBI-pattern DAX with proper context handling |
| 🏗️ **Data Modeling** | `star schema`, `relationship`, `dimension`, `fact table` | Applies SQLBI modeling methodology |
| 📁 **PBIP/PBIR/TMDL** | `PBIP`, `PBIR`, `TMDL`, `semantic model`, `.pbip file` | Uses correct schemas, avoids undocumented traps |
| 🎨 **Dashboard Design** | `dashboard`, `visual`, `report`, `theme`, `color scheme` | Follows pixel-level rules from top designers |
| 🔧 **Toolkit Commands** | `pbir-cli`, `pbi-cli`, `Tabular Editor`, `Power BI MCP` | Orchestrates the right tool for each task |

### Example prompts

```
💬 "Create a YoY growth % measure with proper blank handling for prior year"

💬 "Build a 5-page monochromatic dark-theme dashboard for my sales fact table"

💬 "My PBIP won't open — Power BI says 'projections not defined'. Fix it."

💬 "Audit my dashboard against Reid Havens best practices and recommend fixes"

💬 "The visuals show blank after refresh. Diagnose the root cause."

💬 "Generate a star schema from this flat CSV and create the TMDL files"
```

<br/>

## 📦 What's inside

```
powerbi-claude-skills/
├── 📄 README.md                             ← You are here
├── 📄 LICENSE                                ← MIT
├── 🎨 assets/
│   └── logo.svg                             ← 8-bit brewery logo
└── 🧠 skills/
    └── sqlbi-powerbi-guide/
        ├── SKILL.md                         ← Main skill (11KB, 30+ triggers)
        └── design-rules.md                  ← Pixel-level design specs (17KB)
```

### 📘 `SKILL.md` — the brain

| Section | Contents |
|---|---|
| 🚨 **Edge Cases & Failure Modes** | 10 documented traps with cause + fix |
| 🔄 **Correct Workflow** | Proven sequence to avoid all known issues |
| 🛠️ **Tool References** | PBIR-CLI + pbi-cli command reference |
| 📝 **TMDL Syntax** | Measure blocks with `formatString` + `lineageTag` |
| 📊 **DAX Patterns** | Time intelligence, ranking, customer analytics, financial |
| 🏛️ **Modeling Rules** | Star schema, relationships, measure organization |

### 🎨 `design-rules.md` — the aesthetic

| Topic | Specs |
|---|---|
| **Canvas & Grid** | 1280×720, 24px margins, 8px grid, 16px gaps |
| **Typography** | Segoe UI, 27pt KPI values, 14pt titles, 9pt axes |
| **Color** | 6 tested dark themes with hex codes + contrast ratios |
| **KPI Cards** | Exact dimensions per card count (3/4/5 cards) |
| **IBCS Standards** | Semantic color rules for variance analysis |
| **Chart Selection** | Decision matrix for line/bar/scatter/donut |
| **Anti-patterns** | 30+ common mistakes to avoid |

<br/>

## 🎨 Design System

The skill teaches Claude to apply **this design system** to every dashboard:

### Warm Cocoa Dark Theme

```
┌──────────────────────────────────────────────────────┐
│  Canvas        #1A0F0A  ░░░  Deep cocoa background   │
│  Card Surface  #2D1B11  ▓▓▓  5-10% lighter than bg   │
│  Border        #3D2B1A  ═══  Subtle warm divider     │
│  Accent        #D97706  ███  Amber / copper          │
│  Accent Light  #F59E0B  ░░░  Highlights / hover      │
│  Text Primary  #FFFFFF  ███  Values & headings       │
│  Text Muted    #A89280  ░░░  Labels & categories     │
│  Axis          #7A6B5D  ░░░  Dim chart text          │
└──────────────────────────────────────────────────────┘
```

### Layout Zones (1280 × 720)

```
┌─ 24px margin ──────────────────────────────────────────┐
│                                                        │
│  ┌─ Header Bar ─────────────── 1232 × 48px ──────────┐ │
│  │ Dashboard Title                                   │ │
│  └───────────────────────────────────────────────────┘ │
│                       ↕ 16px                           │
│  ┌─ KPI Strip ──────────────── 1232 × 96px ──────────┐ │
│  │ [KPI 1]  [KPI 2]  [KPI 3]  [KPI 4]  [KPI 5]       │ │
│  └───────────────────────────────────────────────────┘ │
│                       ↕ 16px                           │
│  ┌─ Content Grid ─────────── 1232 × 472px ───────────┐ │
│  │                                                   │ │
│  │  [Chart 1]    [Chart 2]    [Chart 3]              │ │
│  │    ↕ 16px       ↕ 16px       ↕ 16px               │ │
│  │  [Chart 4]    [Chart 5]    [Chart 6]              │ │
│  │                                                   │ │
│  └───────────────────────────────────────────────────┘ │
│                                                        │
└─ 24px margin ──────────────────────────────────────────┘
```

<br/>

## ⚠️ Documented edge cases

These are the traps that cost me hours. Claude now knows all of them:

<details>
<summary><b>1. TMDL vs Live Model Desync</b> — measures disappear on restart</summary>

`pbi measure create` writes to the live Analysis Services model in memory only. When Power BI Desktop closes and reopens, it reads from TMDL files on disk. Measures not in TMDL vanish silently.

**Fix:** Always edit the `.tmdl` file directly OR close PBI first, then use `pbi-cli`.
</details>

<details>
<summary><b>2. PBI Desktop Overwrites TMDL</b> — your edits disappear</summary>

If Power BI Desktop is running and you edit a `.tmdl` file, PBI overwrites your changes on next save/close. The file on disk is NOT the source of truth while PBI is open.

**Fix:** Close Power BI Desktop BEFORE editing any TMDL file.
</details>

<details>
<summary><b>3. Donut/Pie Charts Use "Values" Not "Y"</b> — silent validation fail</summary>

Most charts (lineChart, barChart, clusteredColumnChart) use `Category` + `Y`. But `donutChart`, `pieChart`, `treemap`, and `funnel` use `Category` + **`Values`**. Using `Y` produces a "missing required role" warning and a blank visual.

**Fix:** Always check the visual type's role names before binding.
</details>

<details>
<summary><b>4. Data Source Path Changes</b> — 23 tables break at once</summary>

Excel/CSV data sources use absolute paths in TMDL. If the source file moves, ALL tables break with no error — just empty visuals and "missing references".

**Fix:** Grep all `.tmdl` files for the old path, replace with the new one (use Python, `sed` fails on Windows backslashes).
</details>

<details>
<summary><b>5. PBIR Visual Schema Strictness</b> — unknown properties crash PBI</summary>

PBIR schema v2.7.0 rejects unknown properties with hard errors. Putting `projections` directly under `visual` (old PBIX format) crashes PBI with "Property 'projections' has not been defined".

**Fix:** Data bindings go inside `visual.query.queryState.{RoleName}.projections` — never directly under `visual`.
</details>

<details>
<summary><b>6. Duplicate Bindings</b> — pbi-cli appends, doesn't replace</summary>

`pbi visual bind` APPENDS to existing bindings instead of replacing them. Calling it twice creates two bindings on the same role, which breaks the visual.

**Fix:** Delete the visual and recreate it, or bind only once per role.
</details>

<details>
<summary><b>7. PYTHONIOENCODING Required on Windows</b> — pbir-cli crashes</summary>

pbir-cli outputs Unicode characters (✓, ═, ┌) that crash on Windows cp1252 encoding.

**Fix:** Always prefix with `PYTHONIOENCODING=utf-8`.
</details>

<details>
<summary><b>8. Measures Need lineageTag</b> — missing GUID breaks model</summary>

TMDL measures without a `lineageTag` GUID cause validation errors or model corruption on save.

**Fix:** Generate a unique GUID for every measure and column.
</details>

<details>
<summary><b>9. formatString Syntax</b> — currency needs escaping</summary>

Currency format strings must escape the dollar sign: `\$#,##0`. Missing the backslash causes "invalid format" errors.

**Fix:** Use `\$#,##0` for currency, `0.0%` for percentage, `#,##0` for integers.
</details>

<details>
<summary><b>10. Page Schema Version Mismatch</b> — mixed schemas fail validation</summary>

If existing pages use schema v2.1.0 and you create new pages with v2.3.0, validation fails with "schema was expected".

**Fix:** Match the schema version of existing pages in the same report.
</details>

<br/>

## 🧪 Real-world project

This skill was **forged** building the **Copper Kettle Brewery dashboard**:
- 📊 5 pages (Executive, Sales, POS & Customer, Production, Inventory)
- 📈 61 visuals bound to live data
- 🧮 20 DAX measures across 5 fact tables
- 🏛️ 24-table star schema (brewery data warehouse)
- 🎨 Warm Cocoa monochrome theme with copper accent
- ⚡ Built entirely through Claude Code + PBIR-CLI + pbi-cli

<br/>

## 🤝 Contributing

Found a new edge case? Got a better DAX pattern? PRs welcome!

1. **Fork** this repo
2. **Add** to `SKILL.md` under the appropriate section with a clear description
3. **Test** that Claude picks it up correctly
4. **Submit PR** with what you learned

Star ⭐ the repo if this saved you debugging time.

<br/>

## 🙏 Credits

Standing on the shoulders of giants:

| Source | Contribution |
|---|---|
| **[Marco Russo & Alberto Ferrari](https://www.sqlbi.com/)** | SQLBI DAX methodology, data modeling patterns |
| **[Kurt Buhler](https://github.com/data-goblin) & [Maxim Anatsko](https://github.com/maxanatsko)** | PBIR-CLI, data-goblin Claude Code marketplace |
| **[MinaSaad1](https://github.com/MinaSaad1/pbi-cli)** | pbi-cli-tool for live Analysis Services connection |
| **[Microsoft](https://github.com/microsoft/powerbi-modeling-mcp)** | Official Power BI MCP server |
| **Reid Havens, Bas Daans** | Power BI design frameworks, layout grid systems |
| **[IBCS Association](https://www.ibcs.com/)** | International Business Communication Standards |
| **[Anthropic](https://anthropic.com)** | Claude Code — made this whole workflow possible |

<br/>

## 📜 License

**MIT** — use it, fork it, ship it. Just don't blame me when your dashboard breaks. (Or do, and I'll add it to the edge cases list.)

<br/>

---

<div align="center">

### Built with Claude Code ⚡ Powered by SQLBI patterns 📊 Styled like a brewery 🍺

<br/>

<kbd>#1A0F0A</kbd> → <kbd>#2D1B11</kbd> → <kbd>#D97706</kbd> → <kbd>#F5E6D3</kbd>

<br/>

**[⬆ Back to top](#-power-bi-claude-skills)**

</div>
