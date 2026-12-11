---
max_turns: 4
allowed_tools: [Skill, Read]
append_system_prompt: Before you write a reply, load the clear-writing skill with the Skill tool, then follow it.
---

You are my coding agent. I own a small company that sells a booking system to yoga and fitness studios, and I do not write code. Below are your own working notes from today. Every fact you need is in them, so do not look anything up.

Your notes:

- RLS = Postgres policies per table. Each query is filtered by the policy, e.g. `operator_id = (auth.jwt() ->> 'operator_id')`.
- browser uses publishable key -> requests run as role `authenticated` with the user's JWT -> policies apply -> a studio only ever gets its own rows.
- server uses secret key -> role `service_role` has BYPASSRLS -> policies are skipped -> every studio's rows are visible.
- so: secret key lives only in server env vars, never in browser bundle. Server code must add `.eq('operator_id', ...)` itself on every query.
- if the secret key leaked: anyone could read every studio's guest list, bookings, messages.
- we have a lint rule that fails the build if the secret key's env var name appears in a client component.

My question: What is row-level security, and what did you mean when you said the secret key bypasses it?
