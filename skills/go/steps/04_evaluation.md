# Evaluation

Goal: the human judges the result with evidence.

1. Run the `steer:evaluator` agent. Give it the path of the feature file and the base branch, not your own opinion of the result.
2. Present its table, results unchanged: criterion (in plain words, no `AC-n` code), evidence (test, command output, observation), result (`proven`, `failed` or `to check by you`). Do not turn a `failed` or an unchecked criterion into a success.
3. Say what is known about the success criteria of the What, and any surprise it reported.
4. Give the exact steps to try the feature by hand.
5. Give the coverage measured by the reviewer for the added or changed code, and each excluded line with its reason. Below 100%, or not measured, say so plainly.
6. List what the reviewer and the security agent reported and was not fixed, and what the security agent could not check. If the feature is sensitive and had no security review, say so.

Then stop at the Evaluation gate defined in `SKILL.md`.
