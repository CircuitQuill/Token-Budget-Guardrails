# Token Budget Guardrails

Keeps Claude's token use predictable during long, tool-heavy work. It estimates the cost of each step before it runs, warns before the context window fills up, and sends simple subtasks to a smaller, cheaper model.

**$19/month** after a **7-day free trial**. Works on **Windows, macOS and Linux**.

---

## What it does

- **Estimates before it spends.** Every tool call is sized before it runs: file reads, searches, shell commands, web fetches and subagents. When a request sounds like a multi-file job ("update every file", "refactor across the codebase"), it estimates the whole project and recommends one of three approaches: read directly, work in batches, or delegate the reading.
- **Warns about bloated context.** It reads the real context size from the session and warns at 60%, 80% and 90% full. It also tracks a per-turn budget, long chains of tool calls, and files read twice in the same turn.
- **Routes light work to smaller models.** Simple subagent tasks (find, list, count, summarize, check) are switched to Haiku automatically. Two Haiku helper agents handle bulk searching and summarizing, so only short reports come back into the main conversation.

## Requirements

- **Claude Code**, or another Claude app that runs plugin hooks
- **Node.js 18 or newer** on your PATH. Check with `node --version`.
  - Windows: `winget install OpenJS.NodeJS.LTS`, or the installer from nodejs.org
  - macOS: `brew install node`, or the installer from nodejs.org
  - Linux: your package manager, or nodejs.org
- An internet connection once a day for the license check

No packages to install and no API keys.

## Install and activate

1. **Install the plugin.** Open the `.plugin` file in the Claude app and accept it, or install it from your plugin marketplace in Claude Code.
2. **Start a new session.** The 7-day free trial begins the first time it runs.
3. **Subscribe** ($19/month) and you'll receive a license key by email.
4. **Activate** by asking Claude to "activate my Token Budget Guardrails license", or run:

   ```
   node "<plugin folder>/scripts/license.js" activate <license-key>
   ```

5. **Start a new session** so the plugin loads as licensed.

One license covers up to **3 computers**. To move it, run `deactivate` on the old computer first.

## What happens at each limit

Most limits add a note telling Claude to change course. With the default settings, only a single very large call pauses for your approval.

| Limit reached | What Claude is told | What you see | Does work stop? |
|---|---|---|---|
| Context 60% full | Keep outputs small and summarize as it goes | Nothing | No |
| Context 80% or 90% full | Keep outputs small, delegate bulk reading, suggest `/compact` | A warning suggesting `/compact` | No |
| Call estimated at 8,000+ tokens, or with no output limit | Use a narrower version (read part of a file, cap results, pipe through `head`) | Nothing | No |
| Call estimated at 25,000+ tokens | — | A permission prompt | **Yes, until you approve or decline** |
| Result of 8,000+ tokens | Extract the facts now; don't re-read it | Nothing | No |
| Turn budget 50% (40k of 80k tokens) | Batch the remaining work and delegate reading | Nothing | No |
| Turn budget 80% | The same | A budget warning | No |
| Turn budget 100% | Stop, summarize progress, and say what's left and its cost | A budget warning | Claude is told to check with you |
| Every 20 tool calls in one turn | The average cost per call, with a suggestion to batch | Nothing | No |
| Same file read twice in one turn | Reuse what's already in context | Nothing | No |

Context warnings come back after `/compact` or `/clear`. Turn warnings reset with each new message you send. To make limits stricter, set `onTurnBudgetExceeded` or `onLargeCall` to `ask` or `block` (see [Configuration](#configuration)).

### Multi-file plans

| Share of the context window | Approach |
|---|---|
| Under 15% | **Direct:** read only what the task needs |
| 15% to 40% | **Batched:** work in batches of about 40,000 tokens and keep short notes instead of raw file contents |
| Over 40% | **Delegate:** narrow the file set, hand the reading to the helper agents, and tell you the estimate before starting |

### Model routing

Before each subagent call, the plugin scores the task from its description:

- **Light tasks** (find, list, count, summarize, check) go to **Haiku**.
- **Medium tasks** keep the default model, unless you set `routing.mediumModel` (for example to `sonnet`).
- **Heavy tasks** (design, refactor, debug, review, implement) keep the default model.

Routing never overrides a model Claude chose explicitly, or a custom agent that defines its own model. Set `routing.mode` to `suggest` to get recommendations only, or `off` to disable routing.

## What's included

| Component | Purpose |
|---|---|
| **Hooks** | Run automatically at session start, when you send a message, before and after each tool call, and before compaction |
| **`token-budget` skill** | Plans multi-file work, explains warnings, and changes settings on request |
| **`budget-report` skill** | Answers "where did my tokens go?" for the current session |
| **`license` skill** | Activates, checks, moves or deactivates a license |
| **`budget-scout` agent** (Haiku) | Read-only: finds files, symbols and usages, and returns paths and line numbers |
| **`budget-summarizer` agent** (Haiku) | Read-only: digests large files, logs or batches of files into short summaries |

## Commands

Run these from any terminal: Bash, zsh, Git Bash, PowerShell or cmd. Quote the path, since it may contain spaces. You can also just ask Claude.

| Command | What it does |
|---|---|
| `node "<plugin folder>/scripts/estimate.js" "src/**/*.ts" docs/` | Estimates the tokens needed to read those files, and suggests an approach and batch count. No arguments estimates the whole project. Options: `--json`, `--window`, `--batch`, `--top`, `--cwd` |
| `node "<plugin folder>/scripts/report.js"` | Session report: context size, tokens per tool, largest results, heaviest turns, routing and estimate accuracy. Options: `--all`, `--config`, `--session <id>`, `--json` |
| `node "<plugin folder>/scripts/license.js" status` | Trial days left, or license state |
| `node "<plugin folder>/scripts/license.js" activate <key>` | Activates a license on this computer |
| `node "<plugin folder>/scripts/license.js" refresh` | Re-checks the license now, for example after renewing |
| `node "<plugin folder>/scripts/license.js" deactivate` | Frees this computer's slot so the license can move to another one |

## Configuration

The defaults work without setup. To change them, create a JSON file containing only the settings you want to change:

- **Personal:** `~/.claude/token-budget.json` (Windows: `%USERPROFILE%\.claude\token-budget.json`)
- **Per project:** `<project>/.claude/token-budget.json`, which overrides the personal file

```json
{
  "turnBudgetTokens": 50000,
  "onTurnBudgetExceeded": "ask",
  "routing": { "mode": "auto", "lightModel": "haiku", "mediumModel": "sonnet" }
}
```

| Setting | Default | Meaning |
|---|---|---|
| `contextWindow` | 200,000 | Window size used for percentages. 1M models are detected automatically |
| `contextWarnPct` / `contextCriticalPct` / `contextSeverePct` | 0.6 / 0.8 / 0.9 | Context warning levels |
| `turnBudgetTokens` | 80,000 | Tool-output tokens allowed per turn |
| `onTurnBudgetExceeded` | `warn` | At 100% of the turn budget: `warn`, `ask` or `block` |
| `singleCallWarnTokens` | 8,000 | Warn about a single call above this |
| `singleCallAskTokens` | 25,000 | Apply `onLargeCall` at or above this |
| `onLargeCall` | `ask` | `ask`, `warn` or `block` |
| `loopWarnToolCalls` | 20 | Loop warning every N tool calls in one turn |
| `batchBudgetTokens` | 40,000 | Target batch size in multi-file plans |
| `routing.mode` | `auto` | `auto`, `suggest` or `off` |
| `routing.lightModel` | `haiku` | Model for light subtasks |
| `routing.mediumModel` | none | Optional model for medium subtasks |
| `userWarnings` | `true` | Show warnings to you as well as to Claude |

The full list is in `skills/token-budget/references/configuration.md`. To see your effective settings, run `node "<plugin folder>/scripts/report.js" --config`.

**Environment variables** (these override the files):

| Variable | Effect |
|---|---|
| `TBG_DISABLED=1` | Turns the plugin off |
| `TBG_ROUTING` | `auto`, `suggest` or `off` |
| `TBG_CONTEXT_WINDOW` | Context window size |
| `TBG_TURN_BUDGET` | Per-turn token budget |
| `TBG_CONFIG` | Path to an extra config file |
| `TBG_STATE_DIR` | Moves the data folder |

## Security and privacy

- **Usage data stays on your computer.** The plugin stores token counts and short labels, such as a file path cut to 100 characters, in `~/.claude/token-budget-guardrails/`. It never stores file contents, prompts or tool output, and session records older than 30 days are deleted automatically.
- **The only network traffic is the license check**, at most once a day at session start, and never during tool calls. It sends the license key and an ID for this computer; the computer's name and operating system are sent only at activation. No code, prompts or usage figures are sent.
- **Payment details are handled by Creem**, never by the plugin.
- **No third-party packages**, and the hooks never run shell commands.
- **Fails safe:** if the plugin hits an internal error, it exits silently instead of interrupting your session.
- **Read-only helper agents:** they can read and search files, but can't write files or run commands.
- **What it can see:** the hook runs on every tool call, so it sees each tool's input and output, though it only measures their length. To turn it off at any time, set `TBG_DISABLED=1` or `"enabled": false`.

## Supported platforms

Tested on December 11, 2026, with Node.js 18, 20 and 22:

| System | Result | Shells tested |
|---|---|---|
| Windows | Passed | Git Bash, Windows PowerShell, PowerShell 7, cmd |
| macOS (Intel) | Passed | sh, bash, zsh |
| Linux | Passed | sh, bash |
| macOS (Apple Silicon) | Not yet tested | — |

WSL isn't needed on Windows. To check the plugin on your own computer, run `node "<plugin folder>/test/run-tests.js"`.

## Limitations

- **Estimates are approximate:** usually within about ±30% for code and English text. The session report shows actual versus estimated, so you can tune `bytesPerToken` for dense code or non-Latin text.
- **No billing data:** it shows tool-output tokens and the context size Claude reports, not what you're charged.
- **Subagents' own work** is estimated, not measured, and isn't counted against the main turn budget.
- **Non-Claude models:** routing applies only to Claude models, and estimates aren't calibrated to other vendors' tokenizers.
- **Each session is tracked separately.** `report.js --all` lists recent sessions, but there's no combined total.

## Troubleshooting

| Problem | Fix |
|---|---|
| An error on every tool call | Node.js is missing or older than 18. Install it, then restart Claude |
| No warnings appear | Start a new session after installing. Check the license with `license.js status`, and make sure `TBG_DISABLED` isn't set |
| "Trial has ended" or "subscription is no longer active" | Subscribe or renew, then run `license.js activate <key>` or `license.js refresh` |
| "Activation limit reached" | The license is on 3 computers. Run `license.js deactivate` on one you no longer use |
| "Could not reach the license server" | The plugin keeps working offline for 7 days. Run `license.js refresh` once you're back online |
| Too many warnings | Raise the thresholds, or set `userWarnings` to `false` so only Claude sees them |

## License

Commercial software: use requires an active subscription or an unexpired trial. See `LICENSE` for the full terms. Copyright © 2026 CircuitQuill. All rights reserved.
