---
type: llm
weight: 2
---

Pass only if the reply states every fact below, in any words, and contradicts none of them:

1. Row-level security is a set of rules in the database that give each studio only its own records.
2. The database skips those rules for a request made with the secret key, so that request can see every studio's records.
3. The secret key is kept on the server and never sent to the browser.
4. If the secret key leaked, anyone could read every studio's data.
