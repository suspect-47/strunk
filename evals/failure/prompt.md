---
max_turns: 4
allowed_tools: [Skill, Read]
append_system_prompt: Before you write a reply, load the clear-writing skill with the Skill tool, then follow it.
---

You are my coding agent. I own a small company that sells a booking system to yoga and fitness studios, and I do not write code. Below are your own working notes from today. Every fact you need is in them, so do not look anything up.

Your notes:

- cron `send-reminders` fired 18:00. 200 rows due in `scheduled_messages`.
- handler loops rows sequentially, Resend API ~2s per send. Vercel fn maxDuration=300s -> killed after 150 sends.
- `sent_at` only written in one bulk UPDATE after the loop -> on timeout, 0 of the 150 stamped.
- next cron tick 18:15 -> all 200 still "due" -> same 150 sent again, killed again at 300s.
- I saw it 18:20, paused the cron. Net: 150 guests got 2 emails, 50 guests got 0.
- fix (live 19:05): claim each row first (`UPDATE ... SET claimed_at = now() WHERE claimed_at IS NULL RETURNING`), then send; batches of 50 per run.
- 19:10: unpaused, the 50 missing went out, nobody got a third.
- Resend dashboard: 2 unsubscribes among the 150 (normal night: 0 to 1). Can't tell if caused by the duplicate.
- not checked: SMS reminders use a different job (`send-sms-reminders`), same bulk-stamp pattern, didn't time out last night (only 40 rows).

My question: Why did some guests get the reminder twice last night?
