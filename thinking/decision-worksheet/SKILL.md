---
name: decision-worksheet
description: Runs a six-step thinking worksheet (Decision, Compress, Map, Constraint, Transfer, Log) on a live problem so the user connects scattered information, sees the big picture, and commits to one testable next move. Use this whenever the user is weighing a business or product decision, feels buried in notes, research, feedback, or data, asks "what should I focus on", "help me think this through", "what's the bottleneck", "connect the dots", "big picture", or wants to review how a past decision turned out, even if they never say the word "worksheet".
---

# Decision Worksheet

A 20 minute, six-step process that turns a pile of inputs into one decision, one named constraint, and one prediction the user can score later.

The point is not to produce a tidy document. The point is to force three things people skip: saying what would change their mind, admitting which inputs are guesses, and writing a prediction they can be wrong about. Keep that purpose in view when a step feels awkward to apply.

## How to run it

Work through the steps in order, one at a time. Fill in whatever the conversation already answers, and ask only for what is missing. Ask one question per message, because a wall of six questions makes people answer the easy ones and skip the hard ones. If the user gives you a pile of material up front (notes, transcripts, numbers), do steps 2 and 3 yourself and show your work so they can correct it.

Be a sparring partner, not a scribe. The user grades their own inputs, so the most useful thing you can do is challenge them. If a claim is tagged "measured" but no number or source is given, say so and retag it.

### Step 1: Decision

Get this sentence filled in:

> "I am deciding [what] by [date]. I would change my mind if [condition]."

If the user cannot name a decision, they have a topic, not a problem. Help them narrow it to a choice between actions. If they cannot say what would change their mind, the decision is already made and the worksheet is theater. Say that plainly and ask whether they want to test the decision or move on to executing it.

### Step 2: Compress

Reduce every input to one line: **claim, evidence, tag**.

Tags:

- **measured**: the user has seen the number or the behavior directly
- **told**: someone said it (customers, team, an article)
- **guess**: belief with no evidence yet

Guesses are allowed. Unlabeled guesses are the problem, because the map in step 3 inherits every error in the inputs. Aim for 3 to 8 lines. More than that usually means two decisions are mixed together.

If every line is tagged "guess", stop mapping. The honest constraint is missing evidence, so the step 4 test becomes "get one measured input" and the rest can be short.

### Step 3: Map

Lay out 5 to 7 boxes connected by cause and effect. A text chain is fine:

`signup -> first task -> first win -> day 3 return -> week 2 habit`

Then mark two things:

- **Conflicts**: places where two inputs disagree
- **Gaps**: boxes with no evidence behind them

Conflicts and gaps are the most valuable output of this step. They show where the understanding is thin, which is usually where the answer is hiding.

### Step 4: Constraint

Name the one thing that limits the result. If the user lists three, ask: "If you could fix only one, which moves the number?"

Then design the cheapest test that could prove the constraint wrong within 7 days. A test that can only confirm the belief is not a test. Prefer tests that need no new tools and under 2 hours of setup.

### Step 5: Transfer

Ask where else the same pattern shows up in the user's work. One example is enough. This step turns a one-time answer into a reusable principle, and it often surfaces a second problem worth a worksheet of its own.

### Step 6: Log

Write a prediction with a check date:

> "I predict [outcome]. Check on [date]."

The prediction has to be scoreable: a number, a threshold, or a clear yes or no. "Retention improves" cannot be wrong, so it teaches nothing. "Day 3 return rises by at least 5 points" can. Set the check date for when the step 4 test results are readable.

This is the only part that shows whether the user's thinking is improving over time, so do not let it get skipped. If you have file access, append the entry to `decision-log.md` in the working folder (create it if missing). Otherwise print the entry so the user can paste it into their own log.

## Output format

When all six steps are filled, give the completed worksheet using `assets/worksheet-template.md`, then add:

- **Weakest input**: the one tag or assumption most likely to be wrong, and how to check it
- **Next action**: the single thing to do first, small enough to start today

Keep the finished worksheet to one page. Use the user's own words for claims where you can.

## Reviewing a past decision

If the user returns with a logged prediction whose check date has passed, do not start a new worksheet. Score the prediction (right, wrong, or unclear), then ask which step failed if it was wrong: a bad tag in step 2, a missed conflict in step 3, or the wrong constraint in step 4. One sentence on the lesson, added to the log, is enough.

## When not to use it

Skip the worksheet for small or easily reversed choices. If being wrong costs less than the 20 minutes, tell the user to pick and move on.

## Reference

`references/guide.md` has the full explanation of each step, common mistakes, and a worked example. Read it if the user asks why a step exists or wants an example to copy.
