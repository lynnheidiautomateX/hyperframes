# Stop Collecting, Start Connecting

A 20 minute worksheet for seeing the big picture and acting on it.

## Why this exists

More information does not produce better decisions. Most people who feel stuck already have enough inputs. What they lack is a way to shrink those inputs, see how they connect, and commit to one move they can test.

This worksheet forces three things people skip:

1. Saying what would change their mind
2. Admitting which inputs are guesses
3. Writing a prediction they can be wrong about

## The six steps

| Step          | What you write                                                           | Time  |
| ------------- | ------------------------------------------------------------------------ | ----- |
| 1. Decision   | "I am deciding [what] by [date]. I would change my mind if [condition]." | 2 min |
| 2. Compress   | One line per input: claim, evidence, tag                                 | 5 min |
| 3. Map        | 5 to 7 boxes with arrows, plus conflicts and gaps                        | 5 min |
| 4. Constraint | The one limit, and a 7 day test that could prove you wrong               | 4 min |
| 5. Transfer   | One other place the same pattern applies                                 | 2 min |
| 6. Log        | A prediction and a check date                                            | 2 min |

### 1. Decision

Write: "I am deciding [what] by [date]. I would change my mind if [condition]."

A topic is not a decision. "Retention" is a topic. "Whether to rebuild onboarding by Friday" is a decision. If you cannot finish the last blank, you have already decided, and the rest of the worksheet will only decorate that choice.

### 2. Compress

For each input (an article, a call, a report, a hunch), write one line with a claim, the evidence, and a tag:

- **measured**: you saw the number or behavior yourself
- **told**: someone said it
- **guess**: you believe it without evidence

Guesses are fine. Guesses that pass as facts are what break decisions. Keep it to 3 to 8 lines. If you have more, you are probably working on two decisions at once.

### 3. Map

Draw 5 to 7 boxes and connect them with arrows showing what causes what. Then mark:

- **Conflicts**: where two inputs disagree
- **Gaps**: boxes with nothing behind them

If you cannot draw it, you do not understand it yet. The conflicts and gaps tell you where to look next.

### 4. Constraint

In any system, one bottleneck sets the result. Ask: "If I could fix only one thing, which one moves the number?"

Then name the cheapest test that could prove you wrong within 7 days. A test that can only confirm what you believe teaches you nothing.

### 5. Transfer

Ask: "Where else in my business does this same pattern show up?" If the pattern only fits the original case, you learned a fact. If it fits somewhere else, you learned a principle you can reuse.

### 6. Log

Write: "I predict [outcome]. Check on [date]."

Make the prediction scoreable with a number, a threshold, or a clear yes or no. "Retention improves" cannot be wrong, so it teaches nothing.

When the date arrives, score it: right, wrong, or unclear. If wrong, find the step that failed: a bad tag in step 2, a missed conflict in step 3, or the wrong constraint in step 4. The log is the only evidence that your thinking is getting better.

## Worked example

The numbers and details below are made up for illustration.

1. **Decision:** "I am deciding whether to rebuild app onboarding by Friday. I would change my mind if most drop-off happens after week 2."
2. **Compress:**

   | Claim                             | Evidence     | Tag      |
   | --------------------------------- | ------------ | -------- |
   | Users quit in the first 3 days    | Analytics    | measured |
   | The app feels like one more chore | 4 interviews | told     |
   | The price is too high             | None         | guess    |

3. **Map:** signup -> first task -> first win -> day 3 return -> week 2 habit
   - Conflict: interviews blame overwhelm, the guess blames price
   - Gap: no data on who reaches a first win
4. **Constraint:** time to first win. Test: for the next 4 days, new signups get a one task onboarding. Compare their day 3 return to last week's.
5. **Transfer:** the course may have the same problem, with too many steps before a student ships anything.
6. **Log:** "I predict day 3 return rises by at least 5 points. Check in 7 days."

## Common mistakes

| Mistake                           | What it looks like                       | Fix                                                             |
| --------------------------------- | ---------------------------------------- | --------------------------------------------------------------- |
| Collecting instead of compressing | Reading one more article before starting | Start with the inputs you have. Gaps will show in step 3.       |
| Generous tagging                  | A guess labeled "measured"               | Ask "where is the number?" for every measured tag.              |
| Three constraints                 | "It's onboarding, price, and marketing"  | Force a single pick. The other two wait.                        |
| A test that cannot fail           | "I'll see if people like it"             | State the result that would prove you wrong.                    |
| Vague prediction                  | "Things get better"                      | Add a number, a threshold, or a yes or no.                      |
| Skipping the log                  | No prediction, no check date             | No log means no feedback, and no feedback means no improvement. |

## Limits

- You grade your own inputs. Have someone, or Claude, challenge every tag before you act.
- A worksheet does not replace repetitions. Skill comes from running it on real decisions and scoring the log.
- Not worth it for small or easily reversed choices. If being wrong costs less than 20 minutes, pick and move on.

## Using it with Claude

Install the `decision-worksheet` skill, then describe a decision you are facing or paste your notes. Claude walks the six steps with you, challenges your tags, and returns a one page worksheet with the weakest input and your next action. Come back on the check date to score the prediction.

## Copy this worksheet

A blank version to paste into your notes. Replace each bracket with your own words. One page, 20 minutes.

```text
# Decision Worksheet

**Date:**

## 1. Decision

I am deciding [what] by [date].
I would change my mind if [condition].

## 2. Compress

| Claim | Evidence | Tag (measured / told / guess) |
| ----- | -------- | ----------------------------- |
|       |          |                               |
|       |          |                               |
|       |          |                               |

## 3. Map

Chain: [box 1] -> [box 2] -> [box 3] -> [box 4] -> [box 5]

- Conflicts:
- Gaps:

## 4. Constraint

The one thing limiting the result: [constraint]
Cheapest test that could prove me wrong within 7 days: [test]

## 5. Transfer

The same pattern shows up in: [where]

## 6. Log

I predict [outcome as a number, threshold, or yes/no].
Check on [date].
Result (fill in on the check date): right / wrong / unclear. Lesson: [one sentence]

---

**Weakest input:**
**Next action:**
```
