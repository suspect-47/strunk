---
max_turns: 4
allowed_tools: [Skill, Read]
append_system_prompt: Before you write a reply, load the clear-writing skill with the Skill tool, then follow it.
---

You are my coding agent. I own a small company that sells a booking system to yoga and fitness studios, and I do not write code. Below are your own working notes from today. Every fact you need is in them, so do not look anything up.

Your notes:

(P1 = worst)
1. P1 double-send on timeout: no per-row claim in `send-reminders`. Fixed for email last night; SMS job still has it.
2. P1 timezone: send time computed in server UTC, not the studio's timezone. "6 pm the evening before" goes out at 6 pm UTC = 1 pm in New York. Every studio outside UTC affected. `computeSendAt()` in `schedule.ts:88`.
3. P1 cancelled bookings still reminded if cancelled <10 min before the send: job snapshots rows at start, never re-checks status. `send-reminders.ts:41`.
4. P2 SMS templates over 160 chars -> 2 segments -> double cost. 14 of 22 templates are over. `templates/sms/*.ts`.
5. P2 no retry on Resend 429 -> row marked `failed` for good. 3 in the last 30 days. `resend-client.ts:57`.
6. P2 review request goes to guests who were refunded: no refund check in `shouldAskForReview()`.
7. P3 `{{first_name}}` renders "Hi ," when the name is missing. 4% of guests have no first name.
8. P3 unsubscribe link in 2 follow-up templates points at the staging domain.
9. P3 dead code: `sendReminderV1` still exported, unused.
10. P3 guest email logged in plaintext via console.log in 3 places.
11. P4 naming: `followup` vs `follow_up` across 6 files.
12. P4 no test covers the daylight-saving change.

My question: You reviewed the code that sends reminder and follow-up messages. Report the findings to me.
