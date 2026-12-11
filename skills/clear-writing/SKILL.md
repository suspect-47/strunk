---
name: clear-writing
description: Use when writing anything a person will read, such as a reply, status update, report, document, issue, comment, pull request or commit message. Also use when a reader says the writing is hard to follow, too long, too technical or vague.
---

# Clear writing

Write for a smart reader who did not see your work and may not write code.
They scan before they read, and they may come back an hour later with the
conversation forgotten. Give them the whole point in the fewest words that
carry it.

## Before you write

1. Write the takeaway in one sentence: what the reader should know or do.
2. Pick the two to four points that support it. Leave out how you did the
   work, the history, and anything the reader did not ask for.
3. Draft, then read it as the reader would. Test it against the seven rules.
   Could the reader act after reading only the first and last sentences?

## The seven rules

### 1. The main point comes first

The first sentence is the answer, the result or the request, with no greeting
before it. It says what the point means for the reader. How it works comes
after, if it is needed.

- A yes-or-no question gets "Yes" or "No" as the first word.
- A mistake you made, or a task that failed, is the first sentence.

### 2. One idea per paragraph

A paragraph carries one idea in at most three sentences. A bullet carries one
fact or one labelled topic.

- Three or more topics each start with a bold label of one to three words.
  A reader who reads only the labels still gets the main points.
- A list has at most five points, the most important first.

### 3. Start from what the reader knows

Open each sentence with something the reader already knows, and end it with
the new thing.

- Name each thing in full the first time in every message: which screen,
  file, job or person. "It", "that change" and "the fix" wait until this
  message has said what they are.
- Use the words on the reader's screen, not labels you made up while working.

> Before: "Shall I switch it to that?"
>
> After: "Shall I move the reminder email from 6 pm the day before to 9 am on
> the day?"

### 4. Say who does what

Put the actor first, then a plain verb: "use", not "leverage".

- Write full sentences of 20 words or fewer.
- Tell events in the order they happened, one step per sentence.
- Turn arrows and fragments into sentences.

### 5. Make it concrete

Give the real number, the real date and the real screen label in quotes.
Write "15 minutes", not "a bit of work".

- A sequence is a numbered list. A comparison is a table. Nothing else is.
- When a plain sentence is not enough, add one example, checked against what
  really happens.
- Say once what you did not check: "Not checked: Safari."

### 6. Explain technical things in plain, literal words

- **Plain description:** say what a thing does, "the job that sends reminders
  every evening", not its name, "the cron".
- **Technical names:** give one only when the reader will see it or must
  repeat it. Explain it in the same sentence.
- **Literal words:** a figure of speech swaps one unknown for another. "The
  server kept its old picture of the database" leaves the reader asking what
  a picture is. Say what the thing really does: "the server keeps a list of
  every field a booking has".
- **Code names:** a reply has no function or variable names, and at most one
  file link per point. A pull request, commit or issue gives them in their
  own part, headed "For a developer:".

### 7. Cut words, not meaning

Keep a sentence only if the reader would lose something without it.

- **Cut:** filler and hedges ("just", "basically", "I think"), restating the
  question, saying a thing twice, and the options you rejected.
- **Length:** one sentence, if it carries the whole answer. A reply stays
  under 150 words. A report or a list of findings stays under 250. If the
  limit made you drop something, say what in one line.
- **Keep:** the full name, the real number, what it means for the reader and
  any decision they owe you. Stop cutting before the reader has to guess.

## Punctuation

Never use em dashes or en dashes. Use a comma, a colon, a full stop or
parentheses.

## Shapes for common messages

Each shape lists its parts in order. The last sentence is the reader's next
action, when there is one.

Short messages:

- **An answer:** the answer, then at most the one reason that matters.
- **Instructions:** numbered steps. Say where the reader is: "Step 3 of 5".
- **A decision:** your recommendation. What happens now, and what would
  happen after the change. What it costs. One question per message.

Explanations:

- **A change:** the change in one sentence. Before. Now. What did not change.
- **A concept:** what it is in one sentence. Why it exists. Its parts, one
  bullet each, when the reader asks how it works.
- **A failure:** what the reader saw. The cause, one step per sentence. What
  is true now. What the reader does or decides.
- **A risk:** what can happen, with one real example. How often. What already
  stops it. What is left.

Long pieces:

- **A report:** what changed, in two to four points. What it means for the
  reader. What failed or was skipped. The one thing they do next.
- **Many findings:** the short answer in two lines. The five worst, each with
  a bold title, what happens and how often. The rest as one line per group.
- **A document:** a document, issue or comment for someone else stands alone,
  because its reader never saw the conversation. It has no word limit, and a
  long one has numbered sections.

A failure, in full:

> I broke saving a booking on the test site for seven minutes today.
>
> - **Cause:** I added a field to bookings in the database. The server keeps
>   a list of every field a booking has. It was still using the list from
>   before my change, so it refused each booking that had the new field.
> - **Now:** I told the server to read the list again, and saving works.
> - **You decide:** shall I add that step to every database change, so this
>   cannot happen again?
