# Build

No gate: work until it is done or blocked. You coordinate, the agents write and review. The tests come first, and the agent that writes the functional tests is not the one that writes the code.

1. Work on a dedicated branch that follows the project's conventions. If there are unrelated uncommitted changes, stop and ask.
2. Run the `steer:tester` agent. Give it the path of the feature file and the base branch. Skip it only if no criterion is to be proved by a functional test. If it reports that the How is unclear, stop and go back to the How.
3. Write under "Build" in the feature file the functional test files and their fingerprints (`git hash-object <file>`).
4. Run the `steer:builder` agent. Give it the path of the feature file, the base branch and the list of functional test files.
   - If it reports that the How is wrong, stop and go back to the How. Do not improvise another solution.
   - If it disputes a functional test, give its reason to the tester, who decides from the How. If the How does not settle it, ask the human. Then run the builder again.
   - If it is blocked for another reason, present the problem to the human.
5. Compare the fingerprints. If the builder changed a functional test, have the tester restore it, then run the builder again. Update the fingerprints each time the tester changes a test.
6. Run the `steer:reviewer` agent. Give it the path of the feature file and the base branch, not the builder's opinion of the code nor your own.
7. Run the `steer:security` agent if the How says `sensitive`, or if the reviewer says a security review is needed. Give it the path of the feature file, the base branch and the reason. If the How said `not sensitive`, tell the human why it runs anyway.
8. Write each report under "Build" in the feature file, with the round number: verdict, blocking and minor problems, tests, coverage with its exclusions, and what was not checked.
9. If one of them reports blocking problems, start a new round: send those about the functional tests to the tester, then the others to the builder, copied as they are, then run the same reviews again.

Two rounds at most, those done before a resume included. The same limit applies to disputed or changed tests. After that, stop and present what remains.
