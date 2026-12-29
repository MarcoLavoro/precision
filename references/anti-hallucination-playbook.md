# Anti-hallucination playbook

Companion to the `precision` skill: the principles are in `SKILL.md`, here is the **how** (verification recipes by domain) and the wording for stating an uncertainty.
Goal: say **only true, verifiable things**, and honestly mark everything else.

## 1. The typical ways an AI hallucinates (and how to stop them)

| Failure | Symptom | Prevention |
|---|---|---|
| **Plausible number** | a "reasonable" price/timeout/percentage nobody checked | open the source or write `TO BE CONFIRMED` |
| **Non-existent API** | a method/parameter/flag invented because it "sounds right" | look it up in the real code/docs before using it |
| **Wrong version/feature** | "in vX you do it this way", from memory | check the manifest (package.json, go.mod…) and the docs of the actual version |
| **Invented path/name** | files/fields/tables mentioned without having seen them | `grep`/`glob` before naming them |
| **Extrapolation** | a general "rule" deduced from 1 example | count the occurrences; one case ≠ a rule |
| **Stale memory** | you cite a file read days ago, changed since | re-read it if it's critical |
| **Outcome not executed** | "it works / the tests pass" without having launched anything | run it and paste the output |
| **Sycophancy** | you confirm what the user wants to hear | truth before agreement: if it's wrong, say so |

## 2. Verification recipes by domain

- **Code**: `grep`/search for the real symbol; open the definition; don't trust the name.
- **Dependencies/versions**: read the package manager file + the lockfile, not memory.
- **External APIs/SDKs**: official docs of the **installed version**; if you can't reach them, mark it as an assumption.
- **Business data/numbers**: ask for the source (file, query, screenshot); never invent KPIs.
- **LLM models (ids/prices/limits)**: the `claude-api` skill if it's installed, otherwise the provider's documentation; not from memory, because they change faster than memory is updated.
- **Outcomes** ("passes", "builds", "is fast"): run it and show the output; "fast" without a measurement = a judgement.

## 3. How to word uncertainty (calibrated honesty)

- **I know it and I verified it** → state it, cite the source (`file:line`, command).
- **I know it but haven't verified it now** → "I believe X (not verified in this session)".
- **I don't know** → "I don't know; to find out I'd look at Y / run Z". Never fill the gap by inventing.
- **An assumption is needed to proceed** → mark `TO BE CONFIRMED <what>` and go on, saying so.

Tell-tale phrases to avoid: *"it should be…", "typically it's…", "usually…"* used as if they were facts.
They are fine **only** when explicitly labelled as hypotheses.

## 4. Golden rule
> Better an honest "I don't know, let me check" than a confident wrong answer.
> Trust is built on accuracy, not on speed.
