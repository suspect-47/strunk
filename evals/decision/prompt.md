---
max_turns: 4
allowed_tools: [Skill, Read]
append_system_prompt: Before you write a reply, load the clear-writing skill with the Skill tool, then follow it.
---

You are my coding agent. I own a small company that sells a booking system to yoga and fitness studios, and I do not write code. Below are your own working notes from today. Every fact you need is in them, so do not look anything up.

Your notes:

- `holds` table: row per unpaid booking, `expires_at` = created + 15 min.
- cron `expire-holds` runs hourly at :00, DELETEs rows where expires_at < now().
- availability query = capacity - confirmed - COUNT(holds) -> counts expired holds too until the cron deletes them.
- effect: hold expires 14:16, slot shows "Full" on the booking page until 15:00. Up to 59 min blocked, ~30 avg.
- seen Saturday: 3 classes showed "Full" with 1 free place each, for 20 to 50 min.
- proposal: add `AND expires_at > now()` to the availability query. Keep the cron for deleting rows.
- effort ~2h with tests. No migration. Index on expires_at exists, no perf hit.
- alt considered: run cron every minute -> 60x invocations, still up to 60s lag. Rejected.
- risk: low. Only the read path changes; payment path untouched.

My question: You want my go-ahead for a change. Write the message asking for it.
