# Strunk: a clear-writing skill for Claude Code and other coding agents

Strunk is a skill that makes an AI coding agent write replies you can read
once. The answer comes first, technical things are explained in plain English,
and replies are shorter.

It is for anyone who works with a coding agent and loses the thread in long,
technical replies. That includes people with ADHD or a short attention span,
and people who do not write code.

The name comes from William Strunk Jr., whose best-known rule for writers was
"Omit needless words."

## 1. What it changes

- **Answer first:** the first sentence is the answer, the result or the
  request.
- **Plain words:** a technical thing is described by what it does, with no
  function names and no figures of speech.
- **Easy to scan:** each topic starts with a short bold label, and a list has
  at most five points.
- **Short:** a reply aims for under 150 words, and a report for under 250.

An example. The agent's notes say:

> Applied the migration but the schema cache was stale, so writes with the new
> column 404'd until I reloaded it.

With the skill, the agent writes:

> I broke saving a booking on the test site for seven minutes today.
>
> - **Cause:** I added a field to bookings in the database. The server keeps
>   a list of every field a booking has. It was still using the list from
>   before my change, so it refused each booking that had the new field.
> - **Now:** I told the server to read the list again, and saving works.
> - **You decide:** shall I add that step to every database change, so this
>   cannot happen again?

## 2. Install

Claude Code:

```
/plugin marketplace add suspect-47/strunk
/plugin install strunk@strunk
```

Other agents that read skills:

```
npx skills add suspect-47/strunk
```

## 3. Turn it on for every reply

An agent loads a skill only when it judges that the skill fits, and it rarely
judges that for an ordinary reply. Add this line to your `CLAUDE.md` or
`AGENTS.md`:

```
Before you write a reply, load the clear-writing skill with the Skill tool, then follow it.
```

In the test below, the agent loaded the skill in 18 of 18 runs with this line. With
a softer line ("Follow the clear-writing skill for everything a person
reads") it loaded the skill in 2 of 12 runs.

## 4. How well it works

The test gave Claude Sonnet six writing tasks, three times each, with the
skill and without it. Each task is a set of raw engineering notes and a question from a
reader who does not write code.

| Measure | Without the skill | With the skill |
| --- | --- | --- |
| Average length of a reply | 300 words | 199 words |
| Replies with no function or file names | 6 of 18 | 17 of 18 |
| Replies with none of 20 jargon words, such as "cron" or "merged" | 7 of 18 | 13 of 18 |
| Replies that end with the reader's next step | 6 of 12 | 10 of 12 |

What it does not do yet:

- **Length:** replies got a third shorter, but 7 of 18 still ran past the
  limit the skill sets.
- **Lost facts:** 2 of 18 replies left out one fact the test asked for, the
  total number of problems found. No reply without the skill left a fact out.
- **Other models:** the test used Claude Sonnet only.

## 5. Run the test yourself

The test cases are in `evals/`. From this folder:

```
claude plugin eval . --model sonnet --no-publish
```

One run writes 36 replies and costs about 1.40 US dollars. Two of the
checks use a second model as a judge, and that judge sometimes fails a good
reply. The other checks are exact.

## Licence

MIT.
