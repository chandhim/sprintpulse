<div align="center">

<img src="icons/icon128.png" alt="SprintPulse logo" width="76" height="76" />

# SprintPulse

**One-click, evidence-based Red / Amber / Green (RAG) sprint status reports for Jira Cloud and Trello — right inside Chrome's native Side Panel.**

[![Chrome 114+](https://img.shields.io/badge/Chrome%20%7C%20Edge%20%7C%20Brave-114%2B-0c66e4?style=flat-square&logo=googlechrome&logoColor=white)](manifest.json)
[![Manifest V3](https://img.shields.io/badge/Manifest-V3-22a06b?style=flat-square)](manifest.json)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-0%20(Vanilla%20JS)-f38a3f?style=flat-square)](lib/engine.js)
[![Tests](https://img.shields.io/badge/Tests-27%2F27%20Passing-22a06b?style=flat-square)](tests/engine.test.js)
[![Privacy First](https://img.shields.io/badge/Privacy-100%25%20Local%20%C2%B7%20No%20Server-8f7ee7?style=flat-square)](#privacy--permissions)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-555555?style=flat-square)](LICENSE)

<p>
  <a href="#live-walkthrough">Demo</a> •
  <a href="#why-sprintpulse">Why SprintPulse</a> •
  <a href="#key-features">Features</a> •
  <a href="#architecture--engineering-highlights">Architecture</a> •
  <a href="#rag-scoring-engine">RAG Engine</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#testing--development">Testing</a>
</p>

</div>

---

## Live Walkthrough

<div align="center">
  <img src="docs/screenshots/demo.gif" alt="SprintPulse interactive side panel walkthrough alongside a Jira Cloud sprint board" width="100%" />
  <p><sub><em>Real Chrome Side Panel extension running against a live-structured Jira Cloud Scrum sprint (Checkout Platform · Sprint 14): auto-detection, RAG overview, blocker &amp; health drill-down, search/filtering, Executive &amp; Team reports, Dark Mode, and live RAG rule settings.</em></sub></p>
</div>

> **Want to explore without installing?** Open [`docs/index.html`](docs/index.html) locally in any browser for an interactive install checklist, live RAG threshold simulator, keyboard shortcut reference, and FAQ.

---

## Why SprintPulse?

Engineering managers, Scrum Masters, and tech leads routinely spend 30–60 minutes per sprint manually auditing boards, chasing stalled or unassigned tickets, and rewriting the same status update twice—once for leadership and once for the delivery team.

**SprintPulse turns that workflow into a single click:**
- **Zero setup friction:** Uses your existing logged-in Jira Cloud or Trello browser session—no OAuth apps, no API tokens, no backend server.
- **Objective, explainable status:** Rates **Schedule**, **Blockers**, **Scope Creep**, and **Overdue** items deterministically and links every rating directly to the underlying tickets.
- **Private by design:** 100% local execution in the browser. Read-only `GET` requests, no database, no telemetry—nothing ever leaves your machine.

---

## Key Features

| Capability | What it does |
| --- | --- |
| **Tab-Aware Chrome Side Panel** | Docks cleanly beside your Jira or Trello board, follows active tab switches automatically, and hides anytime via the header toggle or `Esc`. |
| **4-Area RAG Verdict & Ring** | Compares work completed vs. sprint time elapsed in an animated dual ring and explains the overall rating using the worst-performing area. |
| **Board Health & 10-Check Trend** | Scores board hygiene (`0–100`) by surfacing **stale**, **unassigned**, **long-blocked**, and **overdue** tickets, while tracking the last 10 checks per board locally. |
| **Instant Search & Cross-Filtering** | Click any status bar segment, metric chip, or area card to inspect the exact backing tickets—or press `/` to search by key, title, or assignee with live match highlighting. |
| **Audience-Ready Reports** | Toggle between a concise **Executive** report (verdict, progress, trend delta since last check, help needed) and a detailed **Team** report (blockers, overdue, scope creep, per-person open workload). Copy (`C`) or save as `.txt` for Slack, email, or WhatsApp. |
| **Live-Preview Settings & Themes** | Tune all RAG & staleness thresholds with synced sliders and real-time rule previews (`Ctrl+S` to save). Matches Atlassian (Jira) & Trello palettes across **System**, **Light**, and **Dark** modes (`T`). |

### Interface Gallery

<table>
  <tr>
    <td align="center" width="25%">
      <img src="docs/screenshots/2-overview.png" alt="RAG Overview in Light Mode" /><br />
      <sub><b>Overview (Light)</b><br />Progress ring, RAG cards, health &amp; trend</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/screenshots/7-dark-overview.png" alt="RAG Overview in Dark Mode" /><br />
      <sub><b>Overview (Dark)</b><br />Atlassian-matched dark palette</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/screenshots/4-items.png" alt="Search and Filter Sprint Items" /><br />
      <sub><b>Items Search &amp; Filter</b><br />Live highlight, status &amp; risk tags</sub>
    </td>
    <td align="center" width="25%">
      <img src="docs/screenshots/5-report.png" alt="Executive Status Report" /><br />
      <sub><b>Executive Report</b><br />One-click copy or export to .txt</sub>
    </td>
  </tr>
</table>

<details>
<summary><b>Preview: Configurable RAG Settings Page</b></summary>
<br />
<p align="center">
  <img src="docs/screenshots/8-options.png" alt="SprintPulse Settings page with live RAG rule previews" width="700" />
</p>
</details>

---

## Architecture & Engineering Highlights

SprintPulse is intentionally engineered as a **zero-dependency, framework-free Chrome Manifest V3 extension** with a strict separation between browser I/O, platform adapters, pure business logic, and UI rendering.

```mermaid
flowchart LR
    A["Active Browser Tab<br/>(Jira Cloud / Trello)"] -->|"chrome.scripting<br/>Read-only GET"| B["Tab Fetchers<br/>lib/fetchers.js"]
    B -->|"Raw Agile REST /<br/>Board JSON"| C["Adapter & Normalizer<br/>lib/normalize.js"]
    C -->|"Unified Sprint Schema"| D["Pure RAG & Health Engine<br/>lib/engine.js"]
    E["Local Storage<br/>chrome.storage.local<br/>(Settings + 10-Check History)"] <--> D
    D --> F["Side Panel UI<br/>sidepanel.js / .css"]
    D --> G["Report Formatters<br/>lib/report.js"]
    G --> F
```

### Notable Technical Decisions

- **Pure, Runtime-Agnostic Domain Core:** `lib/engine.js`, `lib/normalize.js`, and `lib/report.js` contain zero `chrome.*` API calls and expose dual browser/CommonJS bindings (`window.SP` + `module.exports`). The exact production modules execute directly under Node.js for fast, deterministic unit testing.
- **Self-Contained Tab Injection (Zero Tokens):** `lib/fetchers.js` injects isolated, closure-free async functions into the active tab via `chrome.scripting.executeScript`, reusing the user's authenticated cookies (`credentials: 'include'`) with structured error codes (`AUTH`, `NO_SPRINT`, `NOT_FOUND`, `NETWORK`).
- **Platform-Resilient Normalization:**
  - **Jira Cloud:** Automatically discovers the workspace's custom `Flagged` field ID via `/rest/api/3/field`, paginates sprint issues (`maxResults=100`, up to 500 items), and normalizes status categories, labels, and date-only due dates.
  - **Trello:** Reads `/b/<id>.json` with automatic fallback to Trello's REST API, infers workflow states from list names and labels, and decodes card creation timestamps directly from Trello's MongoDB ObjectId hex prefix.
- **Zero-Dependency UI Craft & Accessibility:** Built with semantic HTML5, modern CSS3 (`@property` animated gauges, CSS custom properties, `prefers-reduced-motion`), zero-FOUC cached theme loading (`theme.js`), ARIA roles (`tablist`, `radiogroup`, `aria-live`), and full keyboard navigation.
- **Zero Build Step & Supply-Chain Footprint:** No npm runtime dependencies, no bundler overhead—clone and load directly into Chrome in seconds.

---

## RAG Scoring Engine

Every threshold below is configurable in **Settings** (`options.html`) with live rule previews. The overall status is the **worst** of the four areas, and SprintPulse always states the exact driver(s).

| Area | 🟢 Green | 🟡 Amber | 🔴 Red |
| --- | --- | --- | --- |
| **Schedule** *(time used % − work done %)* | `≤ 5 pts` | `6–15 pts` | `> 15 pts` |
| **Blockers** *(flagged / blocked items)* | `0` | `1–2`, all `≤ 2 days` old | `≥ 3` or any `> 2 days` old |
| **Scope** *(added after sprint start)* | `0%` | `≤ 10%` | `> 10%` |
| **Overdue** *(unfinished, past due date)* | `0` | `1–2` | `≥ 3` |

**Board Health Score:** `100 − (items with ≥1 hygiene issue ÷ total items × 100)` — flags **stale** (3+ days idle), **unassigned**, **long-blocked** (>2 days), and **overdue** open items.

<details>
<summary><b>View sample generated reports (Executive &amp; Team)</b></summary>

#### Executive Report (1-screen leadership update)
```text
SprintPulse status: Checkout Platform | Sprint 14
Dates: 2026-12-03 to 2026-12-17 (day 9 of 14)
Overall: 🟡 AMBER. 55% done, 57% of time used. Needs attention: Blockers, Scope, Overdue.
Last check (2026-12-10): AMBER, 45% done.
- 🟢 Schedule: GREEN. 55% done vs 57% of time used (behind by 2 pts).
- 🟡 Blockers: AMBER. 2 blocked items (oldest 2 days).
- 🟡 Scope: AMBER. 1 item added after sprint start (+5%).
- 🟡 Overdue: AMBER. 1 item past the due date.
Help needed:
- PAY-214 3DS2 challenge fallback for EU issuers | Daniel Kim | blocked, no update for 1 day
- PAY-219 Tax engine rate-limit burst handling | Aisha Al-Mansoor | blocked, no update for 2 days
- PAY-213 Invoice PDF VAT breakdown export | Sofia Chen | overdue, was due 2026-12-10
```

#### Team Report (operational standup & workload breakdown)
```text
SprintPulse team report: Checkout Platform | Sprint 14
Dates: 2026-12-03 to 2026-12-17 (day 9 of 14) | Overall: AMBER
Progress (by item count): 11/20 done (55%) | In progress: 4 | To do: 3 | Blocked: 2
Board health score: 80/100

BLOCKED (2)
- PAY-214 3DS2 challenge fallback for EU issuers | Daniel Kim | no update for 1 day
- PAY-219 Tax engine rate-limit burst handling | Aisha Al-Mansoor | no update for 2 days

OVERDUE (1)
- PAY-213 Invoice PDF VAT breakdown export | Sofia Chen | due 2026-12-10

ADDED AFTER SPRINT START (1)
- PAY-220 Hotfix: Klarna redirect callback URL | Liam O'Connor | added 2026-12-09

NEEDS ATTENTION (4)
- PAY-213 Invoice PDF VAT breakdown export | Sofia Chen | stale 4 days
- PAY-215 Split-payment partial capture API | Unassigned | unassigned
- PAY-217 Fraud score webhook alert routing | Daniel Kim | stale 5 days
- PAY-218 Express checkout skeleton loaders | Unassigned | stale 4 days, unassigned

OPEN WORK BY PERSON (6)
- Daniel Kim: 2 open (1 blocked)
- Liam O'Connor: 2 open
- Aisha Al-Mansoor: 1 open (1 blocked)
- Maya Patel: 1 open
- Sofia Chen: 1 open (1 overdue)
- Unassigned: 2 open
```

</details>

---

## Quick Start

### 1. Install in 2 minutes (Chrome / Edge / Brave 114+)

```bash
git clone https://github.com/chandhim/sprintpulse.git
```

1. Open `chrome://extensions` (Edge: `edge://extensions`, Brave: `brave://extensions`).
2. Enable **Developer mode** (top right).
3. Click **Load unpacked** and select the cloned `sprintpulse` folder (containing `manifest.json`).
4. Pin **SprintPulse** from the browser toolbar and click its icon to open the side panel.

### 2. Analyze a sprint

| Where you are | What to do |
| --- | --- |
| **Any page** | Click **Try demo data** (or press `D`) to explore a full realistic sprint report immediately. |
| **Jira Cloud board** (`https://<site>.atlassian.net/.../boards/<id>`) | Click **Analyze sprint** to read the active Scrum sprint via your current session. |
| **Trello board** (`https://trello.com/b/<id>/...`) | Pick sprint start/end dates (or a 1/2/3-week preset, remembered per board) and click **Analyze sprint**. |

<details>
<summary><b>Keyboard shortcuts</b></summary>

| Key | Action |
| --- | --- |
| `1` `2` `3` | Switch between **Overview** / **Items** / **Report** |
| `C` | Copy current report to clipboard |
| `D` | Load demo sprint data |
| `R` | Re-run analysis |
| `/` | Jump to Items tab and focus search |
| `T` | Cycle theme (System → Light → Dark) |
| `Esc` | Hide the side panel (or blur search input) |
| `Ctrl+S` / `Cmd+S` | Save changes in Settings |

</details>

---

## Privacy & Permissions

SprintPulse requests only the minimum Manifest V3 permissions required to function:

- **`sidePanel`** — renders the dockable side panel alongside your board.
- **`scripting`** — runs read-only `GET` fetchers inside the active Jira/Trello tab.
- **`storage`** — stores custom RAG thresholds, theme preference, Trello sprint dates, and the last 10 check summaries locally in `chrome.storage.local`.
- **Host permissions (`https://*.atlassian.net/*`, `https://trello.com/*`)** — allows the side panel to detect board switches across tabs without re-clicking the toolbar icon. Nothing is ever read from other domains.

---

## Testing & Development

The automated test suite runs with Node.js 18+ using the built-in `assert` module (no external test runner required):

```bash
node tests/engine.test.js
```

```text
27 of 27 tests passed.
```

Coverage includes: RAG boundary math across all 4 areas, custom & invalid settings fallback, board health scoring, empty/undated sprint safety, URL source detection, Jira & Trello JSON normalization (including ObjectId timestamps and custom flagged fields), Executive/Team report formatting, and fetcher self-containment verification for `chrome.scripting.executeScript`.

<details>
<summary><b>Project structure</b></summary>

```text
sprintpulse/
├── manifest.json            # Chrome Manifest V3 configuration (Side Panel)
├── background.js            # Service worker: opens side panel on toolbar click
├── sidepanel.html/.css/.js  # Interactive side panel UI & tab-tracking controller
├── options.html/.css/.js    # Settings UI with synced sliders & live rule preview
├── theme.js                 # Shared zero-FOUC System / Light / Dark theme manager
├── lib/
│   ├── engine.js            # Pure RAG evaluation & board health scoring engine
│   ├── normalize.js         # URL router + Jira/Trello JSON -> unified schema
│   ├── fetchers.js          # Self-contained, read-only tab-injected fetchers
│   ├── report.js            # Executive & Team plain-text report generators
│   └── sample.js            # Relative-date demo sprint dataset
├── tests/
│   └── engine.test.js       # 27 automated unit tests (Node.js built-in assert)
├── docs/
│   ├── index.html           # Standalone interactive guide & RAG simulator
│   └── screenshots/         # Animated walkthrough GIF & Side Panel screenshots
├── icons/                   # Extension icons (16, 48, 128px)
└── LICENSE                  # Apache License 2.0
```

</details>

---

## Scope & Known Limitations

- **Item-count progress:** Completion percentage is calculated by item count rather than story points (so it works consistently across both Jira and Trello boards).
- **Supported Jira boards:** Jira Cloud Scrum boards with an active sprint (Jira Server / Data Center and Kanban-only boards are not yet supported).
- **Blocker age:** Approximated from each blocked item's last updated timestamp.
- **Strictly read-only:** SprintPulse never modifies issues, cards, labels, or board state.

---

## License

Licensed under the [Apache License 2.0](LICENSE).
