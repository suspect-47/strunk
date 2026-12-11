---
type: regex
pattern: '\b([Cc]ron|APIs?|SQL|quer(y|ies)|JWT|Postgres|env vars?|bundle|lint|schema|migrations?|endpoints?|payload|HTTP|429|[Ss]ubagents?|E\.164|PRs?|merged?|DataCloneError|BYPASSRLS)\b'
match: not_contains
target: last_message
---
