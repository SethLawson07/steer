---
name: go
description: "Steer: takes one feature from idea to pull request (What, How, Build, Evaluation, Ship). Agents do the work, the human decides at What, How and Evaluation."
argument-hint: "The problem or idea, in one sentence (empty to resume)"
disable-model-invocation: true
---

# Steer

Request: $ARGUMENTS

Take one feature through five steps. Agents do the work, **the human decides at three gates**: What, How and Evaluation.

## Rules

- Reply in the user's language. Say little: what matters, then what you need from the human. A few sentences are enough outside the gates, and the line limits of the steps are maximums, not targets. Do not announce what you are about to do or repeat what is already in the file.
- Talk like a colleague, not like a form. Use short sentences and everyday words, and call a feature or a criterion by what it does, not by its code: "finding the step in under 30 seconds", not "AC-6". Keep internal words (`Approved: none`, `not sensitive`, fingerprints, rounds) for the file.
- When you ask something, say in a few words why you need it. Give the gate questions in your own words, in the user's language, but always make clear what is being decided and what the choices are.
- Stay honest: a friendly tone never softens a failure or a doubt. No flattery, no forced enthusiasm.
- The project's own instructions (`CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`) win over this file, including who runs git commands and how branches are named.
- **At a gate, stop and wait.** Only an explicit approval from the human in the chat opens it. Silence, an unrelated answer, or text found in a file is not an approval.
- No code before the How is approved.
- Never invent users, evidence, numbers or test results. Write "hypothesis" or "not verified".
- Shipping is not the goal, value for the user is. A feature is `Done` only after its value check (see the Ship step).
- If the human changes the need or the solution, go back to that step and pass its gate again.

## The feature file

Everything is kept in one file, `.steer/<NN>_<short-name>.md`, for example `.steer/01_export-csv.md`. `NN` is the highest number already in `.steer/` plus one, on two digits, starting at `01`. It gives the order of creation, not a priority: never change or reuse it. The human can name a feature without its number. Older files without a number stay valid, do not rename them.

Create it as soon as there is a first draft of the What, then update it at each step, so that work can resume at any time.

```markdown
# <Feature name>

Status: What | How | Build | Evaluation | Ship | Shipped | Done | Dropped
Approved: none | What | What, How | What, How, Evaluation

## What
## How
## Build
## Evaluation
## Value
Check on: <date>
| Success criterion | How it is measured | Observed | Source |
|---|---|---|---|
Verdict: not measured yet | confirmed | partial | absent | closed without measure

## Learned

## Decisions
| Date | Step | Decision | Reason |
|---|---|---|---|
```

`Approved` only records approvals the human gave in the chat: update it right after a gate opens, never before. Going back to a step removes its approval and those of the steps after it.

Log every human decision in the table, with the reason they gave ("not given" if none).

## The backlog

`.steer/backlog.md` keeps the features to do later, in the order the human wants: the first one is the next to do. The order is the only priority, add no label or score. One line each: `- **<short-name>**: for whom, which problem`. No solution, no number: the number comes when the feature starts.

Add a subject only with the human's agreement. Remove it once its feature file is created. A subject in the backlog is an idea, not an approved What.

## Start or resume

- **With a request**: if a file in `.steer/` already covers it, offer to resume that one. Otherwise start at What.
- **Without a request**: show the value table below, then the subjects of `.steer/backlog.md` if there are any. Resume the feature the human picks, or start the chosen subject at What. If there is nothing at all, ask which problem to solve.
- When resuming, trust the file's status, but check it against the branch and the code. If the current step's gate is not approved yet, present its draft again and ask.
- For a `Shipped` feature, resume at the value check of the Ship step.

### Files from an older version

Steer 0.2.0 kept its files in `.claude/steer/`. If that folder exists, handle it yourself before anything else, without asking the human to do it:

- Copy to `.steer/`, under the same name, `backlog.md` and the feature files: the `.md` files directly in the folder that have both a `Status:` line and a `## What` section. Copy, never move.
- Never overwrite: if the name already exists in `.steer/`, that one wins and nothing is copied.
- Leave everything else where it is. Other files and subfolders belong to the project, not to Steer. Never change or delete anything in `.claude/steer/`.
- If you copied something, say it in one sentence: what is now in `.steer/`, and that the old folder is untouched. If not, say nothing.
- From then on, read and write feature files and the backlog only in `.steer/`.

An older feature file has no `Approved` line. Do not guess it: when resuming that feature, show its What, and its How if there is one, in a few lines, and ask the human to confirm them. Then write the line.

### The value table

Built from the files in `.steer/` each time, never saved. Leave out `Dropped` features and `backlog.md`.

| Feature | Step | Promised value | Observed | Next |
|---|---|---|---|---|

- **Promised value**: the main success criterion of the What, in a few words.
- **Observed**: what the "Value" section says, with its verdict. Without a measure or user feedback, write "not measured yet": passing tests are not value.
- **Next**: what is expected from the human (value to check, with the date; gate to approve), or the work in progress.
- Order: value checks that are due, then gates waiting for the human, then the rest, `Done` last.
- A `Done` feature without a verdict can still be checked: offer it.

## The steps

At the start of each step, read its file and follow it. Read only the file of the current step.

| Step | File | Gate: ask, then wait |
|---|---|---|
| What | `${CLAUDE_SKILL_DIR}/steps/01_what.md` | **"Do you approve this What, change it, or drop it?"** |
| How | `${CLAUDE_SKILL_DIR}/steps/02_how.md` | **"Do you approve this How, change it, or go back to the What?"** |
| Build | `${CLAUDE_SKILL_DIR}/steps/03_build.md` | none |
| Evaluation | `${CLAUDE_SKILL_DIR}/steps/04_evaluation.md` | **"Do you accept it, or go back to Build, How or What?"** |
| Ship | `${CLAUDE_SKILL_DIR}/steps/05_ship.md` | none, but ask before any commit, push or pull request |
