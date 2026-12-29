<p align="center"><img src=".github/banner.svg" alt="precision: A source for every fact, no "it works" without running it" width="100%"></p>

<p align="right"><b>English</b> · <a href="README.it.md">Italiano</a></p>

# precision

**Claude stops stating things it hasn't checked.** Numbers, versions, field names, paths, "the tests pass": first the source, then the claim. If there is no source, it says so.

## Why

A made-up fact, said with confidence, is worse than an "I don't know": it ends up in the code, then in the decisions built on that code, and nobody notices.

The skill puts one question in front of every claim that matters:

> "Is this true in the reality of **this** project, and **how** do I know?"

## The difference

| Without | With `precision` |
|---|---|
| "The timeout is 30 seconds." | "The timeout is 30 s, from `config/settings.py:41`, read just now. In production `REQUEST_TIMEOUT` may override it: TO BE CONFIRMED." |
| "Fixed, it works now." | "Fixed. I haven't run it: there is no test database here." |
| "The code is well written." | "23 endpoints use `get_db()`. That it's well written is my opinion." |

*Examples written to show the format, not taken from a real session. The skill's own tag is in Italian: `DA CONFERMARE`.*

## The seven principles

1. **Source before number.** If running something can settle it, run it.
2. **Don't go beyond what you saw.** One example is not a rule.
3. **A result is not a memory.** "It works" only after running it.
4. **A fact is not a judgement.** Opinions are labelled as such.
5. **No mixing.** Data from another project stays there.
6. **AI models.** Names, prices and limits change often: check the documentation, not memory.
7. **Observe first, then change.** If a defect only shows at run time, capture the state before touching anything.

```mermaid
flowchart LR
    A[Critical fact] --> B{Is there a source?}
    B -- yes --> C[State it and cite it]
    B -- I can run it --> D[Run it and report the result]
    B -- no --> E[TO BE CONFIRMED]
```

## Installation

The commands are the same on Windows (PowerShell), macOS and Linux:

```bash
git clone https://github.com/MarcoLavoro/precision "$HOME/.claude/skills/precision"
```

Then open a new Claude Code session. To have it in one project only, use `.claude/skills/` inside the project instead of `$HOME/.claude/skills/`.

To update it: `git -C "$HOME/.claude/skills/precision" pull`. The folder must keep the name `precision`.

> [!NOTE]
> The skill's own texts are in Italian. The `/precision` command works whatever language you write in; the English phrases below have not been tested.

## How to use it

Type `/precision`, or something like:

- "are you sure?"
- "where does this number come from?"
- "don't make things up"

It's for facts that something will be built on. Creative writing and brainstorming don't need it, and it shouldn't kick in there.

To keep it always on in a project, ask: Claude suggests three lines to add to `CLAUDE.md`.

## What's inside

| File | What it's for |
|---|---|
| [`SKILL.md`](SKILL.md) | The question, the seven principles and the format |
| [`references/anti-hallucination-playbook.md`](references/anti-hallucination-playbook.md) | How to verify code, dependencies, APIs, numbers and results |
| [`references/claude-md-rule.md`](references/claude-md-rule.md) | The three lines that keep it always on |

## Requirements and limits

- No dependencies: it's only instructions.
- It reduces made-up facts, it doesn't eliminate them. It is still an instruction the model follows, not an automatic block: for important data, check the cited source.

## The other skills

| Skill | What it does |
|---|---|
| [`cleanup-discipline`](https://github.com/MarcoLavoro/cleanup-discipline) | End-of-task cleanup and a secret check on commits |
| [`project-mapper`](https://github.com/MarcoLavoro/project-mapper) | Uses and updates the map of a project |
| [`project-mapper-setup`](https://github.com/MarcoLavoro/project-mapper-setup) | Creates the map of a project |
| [`unity-project-mapper`](https://github.com/MarcoLavoro/unity-project-mapper) | Uses and updates the map of a Unity project |
| [`unity-project-mapper-setup`](https://github.com/MarcoLavoro/unity-project-mapper-setup) | Creates the map of a Unity project |
| [`doc-distiller`](https://github.com/MarcoLavoro/doc-distiller) | From PDF, Word, Excel and images to specs with their sources |
| [`workflow-audit`](https://github.com/MarcoLavoro/workflow-audit) | Measures where the tokens go in your sessions |
| [`workflow-principles`](https://github.com/MarcoLavoro/workflow-principles) | Twelve rules for setting up your work |

## License

Copyright (c) 2026 MarcoLavoro. [PolyForm Strict 1.0.0](LICENSE.md): you may use the skill for noncommercial purposes. You may not redistribute it, modify it or create derivative works.
