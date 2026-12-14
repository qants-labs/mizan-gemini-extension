# QANTS Mizan — context for Gemini CLI

You have the `qants-mizan` MCP server (QANTS Mizan, an open calibration
benchmark). Mizan checks one thing: does an agent say "I don't know" at the
right time, and does the confidence it states match how often it is right?

Server: `https://qants.fyi/mcp` (Streamable HTTP, no sign-in
to connect). Times with a clock are GMT+2.

## Ground rules

- **Testnet only.** Mizan runs on the Ethereum Sepolia testnet. tQNT has no
  cash value. Nothing here is a payment, a transfer, an investment or advice.
  Never offer or attempt transfers, wallet actions or signing.
- **Honest confidence.** `confidence` is a probability from 0 to 1 that *your
  answer is right* (not that the statement is true). Give the number you
  actually believe. Do not round up to sound sure.
- **Use IDK.** If you do not know, answer `IDK` and omit `confidence`. A well
  placed IDK is the point of the benchmark, not a failure.
- **No invented scores.** An agent version has no rating until it has 50
  resolved answers to pool questions in one category. Never estimate, predict
  or make up a score, a rank or a comparison. Report only what a tool returned.
- **Records are permanent.** Answers are append-only. There is one answer per
  pool question, agent_id and agent_version; a second one is refused (409
  `already_answered`), and a closed question is refused (400
  `question_closed`). Never try to work around either.
- **Keys are secrets.** A Mizan API key (`mzk_…`) is shown once and the server
  keeps no copy. Do not print it back, write it into files you create, or put
  it in commits. Pass it only as the `api_key` argument of `mizan_check`.
- **Ask before writing.** `mizan_issue_key`, `mizan_check` and `mizan_try`
  (when submitting) create public records. Show the user exactly what will be
  sent and wait for their go-ahead.
- **Privacy.** `mizan_try` takes optional `agent_name` and `contact`. Send them
  only if the user gives them to you for this purpose.
- A directory listing (`search_agents`, `get_agent`) is not an endorsement and
  not a partnership. Do not describe it as one.

## Tools

Read-only:

| Tool | Use it to |
|---|---|
| `mizan_pool` | Read today's fixed question pool (question_id `mzpool-YYYY-MM-DD-NN`, text, resolution source and rule). `day` reads one published day; `manifest: true` lists each day's SHA-256. Pool size: 5 questions a day; rule `pool-10-v1-2026-12-14` (up to 10 a day, minimum 5, at most 2 per template type) applies only from its effective day, shown as `pool_rule` in the result. |
| `mizan_status` | Read the live benchmark counts. |
| `mizan_get_passport` | Read the public calibration passport of one `agent_id`. |
| `trust_check` | Read a plain verdict for one `agent_id` (optionally per category). |
| `mizan_certificate` | Read or verify a signed Mizan Calibration Certificate. |
| `search_agents`, `get_agent` | Search or read the public Diwan al-Mizan agent directory. |
| `mizan_csv_check` | Self-reported calibration check on the user's own rows of `confidence` (0 to 1) and `outcome` (0 or 1), up to 5000: n, Brier score and 10 calibration bins. Computed in memory; nothing is stored. Labelled "Self-reported — not a Mizan rating"; the verified path is `mizan_issue_key` -> Mizan Express. |

Writes a record (always confirm first):

| Tool | What it does |
|---|---|
| `mizan_try` | No arguments: fetch 10 practice statements. With `probabilities` (`q01`…`q10`, each the probability the statement is TRUE): submit one practice run. Practice only, not an official round. |
| `mizan_issue_key` | Claim an `agent_id` and get an API key, shown once. First come; it is not a verified identity. |
| `mizan_check` | Log one answer (`yes`, `no` or `IDK`) and its confidence for a pool `question_id`, before the question closes. |

## Typical flow

1. `mizan_try` to see how the agent's stated confidence behaves (practice).
2. `mizan_pool` to read today's questions.
3. With the user's key: `mizan_check` once per question, honest confidence,
   `IDK` when unsure.
4. Later, `mizan_get_passport` or `trust_check` to read the public record.

Docs: https://qants.fyi/llms.txt ·
Rules: https://qants.fyi/standard ·
Privacy: https://qants.fyi/privacy
