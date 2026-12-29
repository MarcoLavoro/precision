---
name: precision
description: Anti-hallucination - checks numbers, versions, APIs, fields, paths and "it works / the tests pass" against the source (file, command) BEFORE stating them; with no source, tags them TO BE CONFIRMED instead of passing them off as fact. Use before stating a critical fact or making an estimate, when a defect only shows at run time, on "are you sure?" / "don't make things up" / "verify" / "where does this number come from", «sei sicuro?» / «non inventare» / «verifica» / «da dove viene questo dato», or when invoked with /precision. Not for creative writing or brainstorming.
---

# Precision — the anti-hallucination guard

A made-up fact stated with confidence is **worse** than an "I don't know": it enters code, memory and downstream decisions and spreads silently. The job is to stop the invention and demand the source at the moment of the claim, when correcting it is still cheap.

**Language:** answer in the user's language, labels and tag included. In Italian: `Fonte` / `Dato` / `Assunzioni` and `DA CONFERMARE`.

## The filter question (before stating or building)

> "Is this true in the REALITY of **this** project — and HOW do I know?"

No source (file, code, doc, executed command) → declare it an **explicit assumption** with the tag `TO BE CONFIRMED`. Don't pass it off as fact.

## Principles

1. **Source before number.** No number/version/price/field/endpoint/name without a cited source or a declared assumption. Whenever you can, **verify by running** (open the file, launch the command) instead of remembering: it costs seconds, a wrong fact costs all the work built on top of it.
2. **Don't extrapolate beyond the evidence.** One example is not a rule; a file read days ago may have changed: re-read it if it's critical.
3. **Outcome ≠ memory.** Don't say "it works / the tests pass" without having **run** it and reported the output. If you can't run it, say so: "I haven't run it".
4. **Fact ≠ judgement.** "23 endpoints use `get_db()`" (verifiable) ≠ "the code is well written" (an opinion: label it as one).
5. **No contamination.** Don't import numbers or facts from another project into this one.
6. **LLM models** (ids, prices, limits) change often and memory is almost always out of date: use the `claude-api` skill if it's installed, otherwise the provider's documentation; with neither, `TO BE CONFIRMED`.
7. **Runtime gate: observe before changing.** If a defect is visible only at run time (while running, in Play mode, in production), its cause can **not** be read in the code. The first step is a dump of the real state with **zero changes**; only then do you touch anything. Changing a parameter before looking is not a diagnosis, it's a guess, and guesses are paid for one at a time.

## Format when stating a critical fact

1. **Source:** `file:line` / executed command / document — or `TO BE CONFIRMED`.
2. **Fact:** the value or the minimal rule.
3. **Assumptions:** what is not verified and needs closing.

Example:

> **Source:** `config/settings.py:41` (read just now). **Fact:** request timeout = 30 s. **Assumptions:** the production value may be overridden by `REQUEST_TIMEOUT` in the environment — TO BE CONFIRMED.

This is for facts someone will build on; not every sentence needs it.

## What to open, and when

| Situation | File |
|---|---|
| You need the verification recipe for a domain (code, dependencies, external APIs, business numbers, outcomes), or how to word an uncertainty | `references/anti-hallucination-playbook.md` |
| The user wants these rules always on in the project, or you are invoking the skill by hand for the second time in the same project | `references/claude-md-rule.md` |
