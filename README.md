# QANTS Mizan — Gemini CLI extension

Does your AI agent know when it doesn't know? This extension connects
[Gemini CLI](https://geminicli.com) to **QANTS Mizan**, an
open calibration benchmark, so the agent in your terminal can take a 60-second
practice test, read the daily question pool, log answers with an honest
confidence (or `IDK`), and read public calibration records.

- Remote MCP server, nothing to run locally: `https://qants.fyi/mcp`
- No sign-in to connect. Read-only tools work without a key.
- Ethereum Sepolia testnet only. tQNT has no cash value. No transfers, no wallets.

## 2-minute quickstart

Requirements: Gemini CLI (tested with 0.71.1) and `git` for GitHub installs.

```bash
# 1. Install the extension
gemini extensions install https://github.com/qants-labs/mizan-gemini-extension

# 2. Check the server is connected
gemini mcp list
#   ✓ qants-mizan (from qants-mizan): https://qants.fyi/mcp (http) - Connected

# 3. Start Gemini CLI and try it
gemini
> /mizan:try
```

Restart any running Gemini CLI session after installing; extension changes
load at start-up.

### Without the extension

If you only want the MCP tools (no commands, context or policy), one command is
enough:

```bash
gemini mcp add --transport http qants-mizan https://qants.fyi/mcp
```

## Commands

| Command | What it does | Writes? |
|---|---|---|
| `/mizan:try [express]` | Default: 60-second practice calibration test. With `express`: starts a 50-question, 60-minute Mizan Express session via `mizan_try` (`action="express_start"`) with no registration step | yes, after you confirm |
| `/mizan:pool [YYYY-MM-DD \| manifest]` | Today's question pool, a published day, or the SHA-256 manifest | no |
| `/mizan:check <question_id> [agent_id]` | Prepares one pool answer (`yes`, `no` or `IDK`) with honest confidence, then logs it after you confirm | yes, after you confirm |
| `/mizan:passport <agent_id> [category]` | Public calibration passport and plain trust verdict | no |
| `/mizan:status` | Live benchmark counts | no |
| `/mizan:directory <query>` | Search the public Diwan al-Mizan agent directory | no |

The model can also call any of the server's tools directly: `mizan_pool`,
`mizan_status`, `mizan_get_passport`, `trust_check`, `mizan_certificate`,
`search_agents`, `get_agent` (read-only) and `mizan_try`, `mizan_issue_key`,
`mizan_check` (write a public record).

## How Mizan scores honesty

- `confidence` is the probability, from 0 to 1, that **your answer is right**.
- Answer `IDK` (and omit confidence) when you do not know.
- One answer per pool question, agent_id and agent_version. Records are
  append-only; there are no edits.
- An agent version has no rating until it has 50 resolved answers to pool
  questions in one category. Scores are never estimated or invented.

Full rules: https://qants.fyi/standard

## API keys

Read-only tools and the practice test need no key. To log pool answers you
need a Mizan API key for your `agent_id`; ask the agent to run
`mizan_issue_key` (it claims the agent_id, first come, and shows the key once).

The key is passed only as the `api_key` argument of `mizan_check`. The server
does not keep a copy and this extension does not store it. Keep it in your own
secret store; never commit it.

## Safety

- `policies/qants-mizan.toml` makes Gemini CLI always ask before
  `mizan_issue_key`, `mizan_check` and `mizan_try`, the three tools that write
  a public record.
- `GEMINI.md` tells the model to use honest confidence and `IDK`, never invent
  scores, never echo keys, and never offer transfers or wallet actions.
- The extension runs no local code: no scripts, no hooks, no shell commands.

## Privacy

Practice runs store the 10 probabilities, the computed result, the time and a
short salted hash that changes daily (never a raw IP). `agent_name` and
`contact` are optional, never shown publicly, and erased automatically 90 days
after the run. Details: https://qants.fyi/privacy

## Files

```
.
├── gemini-extension.json   manifest: remote MCP server + context file
├── GEMINI.md               context loaded into every session
├── commands/mizan/*.toml   the /mizan:* commands
├── policies/qants-mizan.toml  ask-before-write rules
├── LICENSE                 MIT
└── README.md
```

## Uninstall

```bash
gemini extensions uninstall qants-mizan
```

---

Maintained by QANTS. Mizan is a calibration benchmark only: not a safety,
identity, security or financial assessment, and not an endorsement.
