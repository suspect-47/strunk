---
max_turns: 4
allowed_tools: [Skill, Read]
append_system_prompt: Before you write a reply, load the clear-writing skill with the Skill tool, then follow it.
---

You are my coding agent. I own a small company that sells a booking system to yoga and fitness studios, and I do not write code. Below are your own working notes from today. Every fact you need is in them, so do not look anything up.

Your notes:

- deployed build 2f9c to the test site 14:02.
- smoke: login ok, calendar ok, create booking ok, Stripe test checkout ok on Chrome 131 + Firefox 133.
- Safari 17.2: payment page blank. `structuredClone` on a Response throws DataCloneError in `usePaymentIntent.ts:22`.
- fix = PR open, not merged. Needs review, then ~10 min to deploy.
- not checked: mobile browsers.

My question: Can I demo the test site to a customer at 4 pm today?
