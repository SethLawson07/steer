# Steer - We ship with AI

**A product engineering framework for building products with AI, without losing sight of user needs and value.**

[🇫🇷 Version française](README.fr.md)

![Steer framework](assets/Steer_EN.png)

> AI knows how to build. But who listens to the user, decides, and takes responsibility? **We do.**

---

## Why Steer?

AI agents can now write code faster than ever. Building has stopped being the bottleneck. The hard part is building **the right thing**.

Steer keeps the human at the helm. AI provides the engine; we hold the course.

It is based on two proven approaches:

- **Lean Startup**: start from the problem, test hypotheses, learn fast.
- **Spec-Driven Development (SDD)**: write the spec before the code, and let it guide the AI agents.

## The 5 blocks

| Block | Question | What happens |
|---|---|---|
| **What** | What problem, for whom? | Define the user problem and the value to create. |
| **How** | How will we solve it? | Write the spec before any line of code. |
| **Build** | Let's build it. | Build with AI agents, guided by the spec. |
| **Evaluation** | Does it really work? | Measure against the spec and against user value. |
| **Ship** | What did we learn? | Release, learn from real usage, and keep discovering (continuous discovery). |

Steer is a loop, not a line. Depending on what you learn, you go back to **Build**, **How**, or **What**.

## Getting started

1. Read the article [Introducing Steer](https://sethlawson.fr/2026/12/03/introducing-steer-we-ship-together-with-ai/).
2. Start your next feature with the **What**: write down the problem and who it is for, before opening your editor.
3. Write the spec (**How**), then hand it to your AI agent (**Build**).
4. Evaluate, ship, learn, loop.

## Use it with Claude Code

Steer comes as a plugin. In Claude Code, install it once:

```
/plugin install steer --marketplace SethLawson07/steer
```

Then, in your project:

```
/steer:go <your idea>
```

Ideas to try:

```
/steer:go I pay for subscriptions I no longer use
```

```
/steer:go our customers keep asking support the same questions
```

Six agents share the work: one proposes the solution, another writes the functional tests before the code, another codes with TDD, then others review, check security when it is sensitive, and try the result. Added or changed code aims for 100% coverage.

If your request is too big, such as a whole application, Steer splits it into small features and keeps the rest in `.steer/backlog.md`.

**You decide** at What, How and Evaluation: nothing moves on without your approval. Each feature keeps its decisions in `.steer/01_<name>.md`, and `/steer:go` alone shows where each feature stands and resumes where you left off.

Shipping is not enough: after Ship, `/steer:go` comes back to ask what real use has shown. A feature is done only once its value has been checked, or closed without a measure if you decide so.

**In a team:** each developer has their own feature and their own branch. Avoid working on the same feature at the same time: teammates review each other's work on the pull request.

These approvals are instructions given to the agent, not a technical lock: keep your main branch protected.

## Contributing

Steer is an evolving framework. Feedback, use cases and ideas are welcome: open an issue or a pull request.

## Author

Created by **Seth Lawson** · [sethlawson.fr](https://sethlawson.fr)

## License

[![CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Steer is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).

You are free to share and adapt it, including for commercial use, as long as you give credit:

> Steer, by Seth Lawson - https://sethlawson.fr
