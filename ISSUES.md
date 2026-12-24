# RetryDeck contribution board

Choose a proposal and check for an existing pull request before starting. Each section can be copied into a GitHub issue.

## 01 · Filter by subject

**Beginner** · Start in `retrydeck.py`.

Allow repeated --subject options.

**Acceptance test**

Chemistry alone returns C1 with the full budget on December 23.

## 02 · Show remaining minutes

**Beginner** · Start in `retrydeck.py`.

Print unallocated time beneath the plan.

**Acceptance test**

A 20-minute budget and a 17-minute plan leave three minutes.

## 03 · Show upcoming reviews

**Beginner** · Start in `retrydeck.py`.

List items due tomorrow in a separate section.

**Acceptance test**

P1 appears on December 23 without using today's budget.

## 04 · Limit question count

**Beginner** · Start in `retrydeck.py`.

Support --count alongside the time budget.

**Acceptance test**

A cap of one selects only M1 with the example settings.

## 05 · Explain review order

**Beginner** · Start in `retrydeck.py`.

Add --explain with overdue days and streaks.

**Acceptance test**

M1 shows three overdue days on December 23. Preserve default output.

## 06 · Export Markdown

**Beginner** · Start in `retrydeck.py`.

Create a printable checklist grouped by subject.

**Acceptance test**

Check that each selected ID appears once and skipped questions are excluded.

## 07 · Summarize the backlog

**Beginner** · Start in `retrydeck.py`.

Report total time needed for all due questions.

**Acceptance test**

The example has 27 minutes due on December 23 regardless of budget.

## 08 · Locate invalid rows

**Intermediate** · Start in `retrydeck.py`.

Attach CSV record numbers to parsing failures.

**Acceptance test**

A bad date in the second record identifies that record and column.

## 09 · Add custom spacing

**Intermediate** · Start in `retrydeck.py`.

Allow an increasing sequence of positive day intervals.

**Acceptance test**

With 2,5 the interval stays five after the first success. Reject descending values.

## 10 · Support tagged decks

**Intermediate** · Start in `retrydeck.py`.

Load a separate ID-to-tags file for multi-topic practice.

**Acceptance test**

Matching two tags selects a question only once. Reject unknown IDs.

## 11 · Record outcomes

**Intermediate** · Start in `retrydeck.py`.

Save a new CSV after marking attempts correct or missed.

**Acceptance test**

A miss resets streak to zero and a success increments it. Keep the original untouched.

## 12 · Add breaks

**Intermediate** · Start in `retrydeck.py`.

Schedule a break after a configurable period of work.

**Acceptance test**

Two 10-minute tasks plus a five-minute break fit 25 minutes. No trailing break.

## 13 · Create hint mode

**Intermediate** · Start in `retrydeck.py`.

Read hints from a companion CSV during interactive review.

**Acceptance test**

Keep hints hidden until requested and handle absent hints gracefully.

## 14 · Import flashcards

**Intermediate** · Start in `retrydeck.py`.

Convert two-column tab-separated flashcards into a deck and answer file.

**Acceptance test**

Preserve Unicode and quoted tabs. Keep answers out of the question file.

## 15 · Flag repeated prompts

**Intermediate** · Start in `retrydeck.py`.

Detect normalized duplicates within a subject.

**Acceptance test**

Case and repeated spaces are ignored. Identical prompts across subjects remain separate.

## 16 · Preview a week

**Intermediate** · Start in `retrydeck.py`.

Group pending cards by their next due day without simulating outcomes.

**Acceptance test**

Overdue cards appear on day one. Each card appears at most once.

## 17 · Balance subjects

**Advanced** · Start in `retrydeck.py`.

Offer round-robin scheduling across subjects while preserving within-subject priority.

**Acceptance test**

With equal costs and two nonempty subjects the first two picks differ in subject.

## 18 · Fit a deadline

**Advanced** · Start in `retrydeck.py`.

Distribute one pass over all cards before a chosen exam date.

**Acceptance test**

Respect each daily budget and list cards that cannot fit. Exclude exam day.

## 19 · Optimize use of time

**Advanced** · Start in `retrydeck.py`.

Add a mode that maximizes the number reviewed then total overdue days.

**Acceptance test**

A ten-minute budget chooses two five-minute cards over one eight-minute card. Verify on tiny exhaustive cases.

## 20 · Resume interrupted sessions

**Advanced** · Start in `retrydeck.py`.

Save progress locally and validate the deck on resume.

**Acceptance test**

An interrupted plan skips completed cards and warns if a prompt changed.
