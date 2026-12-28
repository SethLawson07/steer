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

Steer is a plugin for [Claude Code](https://code.claude.com/docs/en/overview). Install it once, from the terminal or from VS Code: it is then available in both.

### In the terminal

1. Open a terminal in your project folder and start Claude Code:

   ```
   claude
   ```

2. Install Steer (first time only):

   ```
   /plugin install steer --marketplace SethLawson07/steer
   ```

3. Run it with your idea:

   ```
   /steer:go <your idea>
   ```

### In VS Code

1. Install the **Claude Code** extension, open your project, then click the Claude icon at the top right of the editor.
2. Type `/plugins`. In the **Marketplaces** tab, add `SethLawson07/steer`, then install **steer** from the **Plugins** tab.
3. Type `/steer:go <your idea>` in the message box.

### What happens next?

Steer asks a few questions about the problem, then stops to ask for your approval. Answer in the chat, in your own words: "ok", "change this", "drop it". To resume later, type `/steer:go` alone.

Ideas to try:

```
/steer:go I pay for subscriptions I no longer use
```

```
/steer:go our customers keep asking support the same questions
```

### Update

In a terminal, from your project folder, then restart Claude Code:

```
claude plugin marketplace update steer
claude plugin update steer@steer
```

The terminal and VS Code share the plugin: one update is enough.

Your feature files stay in place. If they come from version 0.2.0 (`.claude/steer/` folder), `/steer:go` copies them to `.steer/` by itself and leaves the old folder untouched.

### How it works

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
