# Design review loop: deviations and parked decisions

Every change from the approved build plan, and every question parked instead of asked. Each row says what the plan said, what was done, why, and how to undo it. aj reviews this on the QA page.

## Choices

| # | Step | Choice made | Assumption | Why | How to undo |
|---|---|---|---|---|---|
| K1 | 3 | merge into com.tacotechnologies.toolbox, no new dependency | free options weighed: keep two packages (open source, MIT) or merge; no paid option; only existing MIT packages inputsystem and ugui | owner decision; free and open source MIT, Unity packages unchanged | git revert the refactor commit |

## Deviations

| # | Step | The plan said | What was done | Why | How to undo |
|---|---|---|---|---|---|

## Parked decisions

| # | Step | Question | Default taken for now | What it affects | How to answer |
|---|---|---|---|---|---|
