# Carbon Direction & Astra Detail Kit

A **Tier 1 (pure-content)** [Kettu](https://www.kettu.sh/) plugin — zero scripts, zero extra permissions — bundling **3 personality-tuned Agent Roles** and a **7-step cross-agent Workflow** designed around the complementary strengths and blind spots of **Google Antigravity (Gemini 4 Carbon)** and **Codex (GPT-6.3 Astra)**.

- **Gemini 4 Carbon (High)** owns architecture, scope boundaries, and final judgment — with guardrails against hand-waving unverified repo details.
- **GPT-6.3 Astra (Max)** owns surgical, read-only `file:line` auditing in both planning and code review — with guardrails against redesigning architecture or spiraling into rabbit holes.
- **GPT-6.3 Astra (Medium)** owns clean, minimal implementation and focused automated verification — with guardrails against collateral refactors and test-weakening.

---

## Workflow Architecture

```mermaid
flowchart LR
  subgraph S1["Stage 1 · Read-Only Planning"]
    direction LR
    P1["01 Plan Draft<br/>Carbon Architect (once)"] --> P2["02 Plan Audit<br/>Astra Detail Auditor"]
    P2 --> P3{"03 Plan Approval<br/>Human Gate"}
    P3 -- "Revise plan" --> P3b["03b Plan Revise<br/>Carbon Architect"]
    P3b --> P2
  end

  subgraph S2["Stage 2 · Build & Two-Lens Review (Auto ≤ 5 Loops)"]
    direction LR
    B1["04 Build<br/>Astra Builder"] --> R1["05a Detail Audit<br/>Astra Detail Auditor"]
    R1 --> R2{"05b Final Review<br/>Carbon Architect"}
    R2 -- "Approved" --> DONE(["Done"])
    R2 -. "Changes needed (≤ 5)" .-> B1
  end

  P3 == "Approve & start build (one-way)" ==> B1
```

### Stage 1 · Read-Only Planning
1. **`01 Plan Draft`** (`plan-draft`, `document`, `read-only`) — Runs **once** via `Carbon Architect`. Produces a compact 4-section spec: *Goal, Non-Goals & Direction*, *Edge Cases & Guardrails*, *Entry Points & Red Lines + Open Details for Audit*, and *Verification*.
2. **`02 Plan Audit`** (`plan-audit`, `note`, `read-only`, `review_of: [plan-draft, plan-revise]`) — Fact-checks every cited path, symbol signature, caller contract, and test command via `Astra Detail Auditor` without derailing Carbon's design. Always hands off to `03 Plan Approval`.
3. **`03 Plan Approval`** (`plan-gate`, `mode: input`) — Human decision point showing Carbon's spec alongside Astra Max's audit note:
   - **Approve & start build** → one-way handoff into Stage 2.
   - **Revise plan** → triggers `03b Plan Revise` with optional user instructions.
4. **`03b Plan Revise`** (`plan-revise`, `document`, `read-only`) — Standalone Carbon revision step that prioritizes user feedback, absorbs Astra's verified `file:line` fixes, and explicitly rejects over-engineering before looping back to `02 Plan Audit`.

### Stage 2 · One-Way Build & Sequential Two-Lens Review (Auto ≤ 5 Loops)
5. **`04 Build`** (`implement`, `note`) — `Astra Builder` implements the approved spec cleanly, respects **Non-Goals** and **Do NOT Touch** red lines, adds focused tests, and runs every verification command until green.
6. **`05a Detail Audit`** (`detail-audit`, `note`, `read-only`) — `Astra Detail Auditor` inspects the **entire cumulative diff** line-by-line for real bugs (logic/boundary flaws, broken callers/types, concurrency races, security leaks, swallowed errors, weakened tests) and passes falsifiable `file:line` evidence to `05b`. Cannot unilaterally send work back.
7. **`05b Final Review`** (`final-review`, `note`, `read-only`, `review_of: [implement]`) — `Carbon Architect` independently inspects the **entire cumulative diff**, verifies alignment with the approved spec, and rules explicitly **KEEP / DROP** on each Astra finding to filter out pedantic rabbit holes. Auto-loops up to **5** send-backs (`limits.send_back: 5`) before pausing for human input.

---

## Bundled Agent Roles

All 3 roles live in [`sh.kettu/roles/`](sh.kettu/roles/) and can be used both inside the workflow and standalone from **New session › Agent menu › Roles**:

| Role | Reference | Suggested Harness / Model / Effort | Personality & Anti-Bias Focus |
| --- | --- | --- | --- |
| **Carbon Architect** | `carbon-astra-kit:carbon-architect` | `antigravity` / `gemini-4-carbon` / `high` | Owns architecture, scope boundaries, and KEEP/DROP judgment; forbids hand-waving unverified repo details or approving from summaries. |
| **Astra Detail Auditor** | `carbon-astra-kit:astra-detail-auditor` | `codex` / `gpt-6.3-astra` / `max` | Strictly read-only `file:line` verification; forbids architectural redesigns, speculative "what-if" hardening, and low-signal nitpicks. |
| **Astra Builder** | `carbon-astra-kit:astra-builder` | `codex` / `gpt-6.3-astra` / `medium` | Minimal clean implementation + honest verification; forbids drive-by refactors, test-weakening, and destructive Git commands. |

---

## Installation

### Option 1: Install directly from GitHub (Recommended)
1. Open **Marketplace** in Kettu's left sidebar.
2. Click **`+ Add`** in the top bar and paste this repository URL:
   ```text
   https://github.com/wpv-chan/kettu-carbon-astra-kit
   ```
3. Review the install confirmation card (**3 Roles + 1 Workflow, 0 permissions**) and click **Install**.
4. Open **Marketplace › Installed › Workflows**, enable **Carbon Direction & Astra Detail Flow**, and approve it before your first task.

### Option 2: Install from a Release `.zip` archive
1. Download **Source code (zip)** from the [Releases](https://github.com/wpv-chan/kettu-carbon-astra-kit/releases) page (Kettu automatically strips the archive's top-level folder on import).
2. In Kettu, open **Marketplace › `+ Add` › From a folder or file…** and select the downloaded `.zip` archive.
3. Confirm the install card and enable/approve the workflow under **Marketplace › Installed › Workflows**.

### Option 3: Local development folder
1. Clone this repository locally.
2. Open **Marketplace › `+ Add` › From a folder or file…** and select the cloned folder.
3. After editing any file under `sh.kettu/`, open the plugin's page in **Marketplace › Installed › Plugins** and click **Reload**.

---

## Configuration Notes

- **Why `05a Detail Audit` intentionally omits `review_of: [implement]`**: In Kettu's Auto routing, `review_of` excludes any `(agent, model)` pair that ran the reviewed step regardless of `effort`. Because `04 Build` runs on `codex / gpt-6.3-astra (medium)` and `05a Detail Audit` is designed to run on `codex / gpt-6.3-astra (max)`, omitting `review_of` on `05a` prevents Auto from rejecting Astra Max. Cross-model enforcement remains active on `02 Plan Audit` (`review_of: [plan-draft, plan-revise]`) and `05b Final Review` (`review_of: [implement]`).
- **Optional Step Pins**: In Kettu Workflows, a Role's `agent`/`model`/`effort` acts as a strong hint (`RoleHint`) rather than a hard lock. For 100% deterministic model selection, pin `05a Detail Audit` to `Codex / GPT-6.3 Astra (Max)` in Workflow Settings. To conserve Carbon quota on routine tasks, you can also pin `05b Final Review` to `Antigravity / Gemini 4 Neon (xHigh)`.
- **Adding Skills or MCP Servers**: Shipped roles intentionally omit `skills:` and `mcp:` because Kettu blocks session startup if declared items are missing or disabled. To attach your own, add `skills: [...]` or `mcp: [...]` (using the exact names shown in **Marketplace › Installed › Skills / MCP**) to any role's YAML frontmatter and click **Reload**.

---

## Repository Layout

```text
kettu-carbon-astra-kit/
├── plugin.json
├── LICENSE
├── README.md
└── sh.kettu/
    ├── roles/
    │   ├── carbon-architect.md
    │   ├── astra-detail-auditor.md
    │   └── astra-builder.md
    └── workflows/
        └── carbon-astra-flow.yaml
```

## License

[MIT](LICENSE)
