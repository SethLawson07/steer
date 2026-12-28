# Ship

Goal: put the feature in the user's hands, then find out whether it brought the promised value.

## Deliver

1. Update the documentation the change affects.
2. Fill the "Value" section: each success criterion of the What, how it will be measured, and a check date agreed with the human. Observed: "not measured yet".
3. If anything the security agent reported is not fixed, whatever it is called (blocking, minor or a simple observation), warn the human before anything is committed: give the detail in the chat and ask whether to go back to Build or ship anyway. Log the decision without the detail. If they ship anyway:
   - in the feature file, replace every description of the problem with a neutral line, for example "1 open security problem, to be handled privately": no location, no attack;
   - keep the detail out of the commit message and the pull request description too;
   - suggest a private place to keep it, since it will no longer be in the file;
   - if the detail is already in an earlier commit, say so: editing the file does not remove it from the history.
4. Prepare the commit message and the pull request description.
5. Show them and ask before any commit, push or pull request, unless the project's rules say the human runs git: then give the commands, in order.
6. Once the human agrees, set the status to `Shipped` just before the commit, so that the feature file is part of it.
7. Never merge, tag or publish.
8. Give the check date and say that `/steer:go` will bring the feature back.

## Value check

When a `Shipped` feature is resumed. If the check date is not reached, say so and let the human choose to check now or wait.

Two messages are enough: one to ask, one to decide.

1. In one message, recall the promised value (for whom, which problem, each criterion in plain words and how to measure it), then ask both questions and say that the answers are used to decide what comes next:
   - "Did it solve the problem? What did you observe?" A measure, user feedback or "not measured" are all valid answers. You may gather a measure yourself if the project gives access to it.
   - "What would you do differently next time?" "Nothing" is a valid answer: do not insist.
2. Write the answers under "Observed", with their source, and under "Learned". Never deduce value from the tests, the code or the fact that it shipped.
3. In a second message, recommend a verdict and what comes next, with the reason, and let the human decide both:
   - verdict: `confirmed`, `partial` or `absent`. If nothing was observed: a new date, or `closed without measure`;
   - next: close it (status `Done`), improve it (go back to Build or How), or wrong problem (go back to What).
4. Log the decision.
5. If the backlog has subjects, review it with the human in the light of what was learned:
   - propose a new order only if something learned justifies it, with the reason. Otherwise say that the order still holds;
   - weigh the value for the user first, then the risk (test early what could change everything), then the size (at equal value, the smallest first). No score;
   - point out the subjects that no longer make sense, and propose to remove them;
   - change the file only once the human has decided.

New ideas go to the backlog as new features, not additions to this one.
