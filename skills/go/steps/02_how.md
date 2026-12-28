# How

Goal: the simplest solution that solves the What.

1. Run the `steer:architect` agent. Give it the path of the feature file.
2. If it has questions, ask them to the human, then run it again with its proposal and the answers. If it reports a problem in the What, present it and go back to the What if the human agrees.
3. If it reports that the feature is too big, go back to the What to split it.
4. Present its proposal in 25 lines at most, diagram not included, in plain words and without the `AC-n` codes, which stay in the file:
   - the solution, and the main alternative rejected, with the reason;
   - the diagram if there is one, with the sentence that sums it up: a terminal shows its code, not the drawing;
   - the files to change;
   - acceptance criteria `AC-1`, `AC-2`…, each one with its proof (`functional test` or `observation`);
   - the tasks, in order;
   - the risks, and any conflict with the project's rules;
   - security: `sensitive` or `not sensitive`, and why. If sensitive, the `steer:security` agent will review the Build.
5. If the human asks for a change, run the architect again with its proposal and that change.

Then stop at the How gate defined in `SKILL.md`. Once approved, write the complete How in the feature file: all the agents work from it.
