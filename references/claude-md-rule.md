# Precision rules in the project's CLAUDE.md

The preventive part pays off more as an **always-on** habit in CLAUDE.md than as a skill someone has to remember to invoke: three lines, almost no context cost.

0. `Grep` for the sentinel `<!-- precision-rules:start -->` in `<ProjectRoot>/CLAUDE.md`. Found → the rules are already there, in whatever language: stop here.
1. The target CLAUDE.md is **always the current project's**: `<ProjectRoot>/CLAUDE.md`. Don't write to the user's global CLAUDE.md (`~/.claude/CLAUDE.md`): the rule would apply to every project without anyone having decided it.
2. If the file doesn't exist, offer to create it (if the project uses this repo's templates, start from `templates/GENERIC/CLAUDE.md` or `templates/UNITY/CLAUDE.md`).
3. Ask, in the user's language: *"Shall I add the precision rules to CLAUDE.md so they're always on?"* If yes, **append** at the end the block in the language CLAUDE.md is written in (sentinels always identical). For a language other than these two, translate the English one.

English:

```markdown
<!-- precision-rules:start -->
## Precision (`precision` skill)
- Don't state numbers, versions, APIs, fields or "it works / the tests pass" without a cited source or an executed command. No source → mark it `TO BE CONFIRMED`, don't pass it off as fact.
- Verify by running (open the file, launch the command) instead of remembering. Fact ≠ judgement.
- Uncertain critical fact → invoke `/precision`.
<!-- precision-rules:end -->
```

Italian:

```markdown
<!-- precision-rules:start -->
## Precisione (skill `precision`)
- Non asserire numeri, versioni, API, campi o «funziona / i test passano» senza fonte citata o comando eseguito. Niente fonte → marca `DA CONFERMARE`, non spacciare per fatto.
- Verifica eseguendo (apri il file, lancia il comando) invece di ricordare. Fatto ≠ giudizio.
- Dato critico incerto → invoca `/precision`.
<!-- precision-rules:end -->
```

The sentinel prevents duplicates: on the next run step 0 finds it and stops. To change the rules, edit **between** the sentinels, don't add a second block.
