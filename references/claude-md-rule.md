# Regole di precisione nel CLAUDE.md del progetto

La parte preventiva rende di più come abitudine **sempre attiva** nel CLAUDE.md che come skill da ricordarsi di invocare: tre righe, costo di contesto quasi nullo.

0. `Grep` della sentinella `<!-- precision-rules:start -->` in `<ProjectRoot>/CLAUDE.md`. Presente → le regole ci sono già: fermati qui.
1. Il CLAUDE.md target è **sempre quello del progetto corrente**: `<ProjectRoot>/CLAUDE.md`. Non scrivere nel CLAUDE.md globale dell'utente (`~/.claude/CLAUDE.md`): la regola varrebbe per ogni progetto senza che nessuno l'abbia deciso.
2. Se il file non esiste, proponi di crearlo (se il progetto usa i template di questo repo, parti da `templates/GENERIC/CLAUDE.md` o `templates/UNITY/CLAUDE.md`).
3. Chiedi: *«Aggiungo le regole di precisione al CLAUDE.md così restano sempre attive?»* Se sì, **appendi** in fondo questo blocco esatto (sentinelle incluse):

```markdown
<!-- precision-rules:start -->
## Precisione (skill `precision`)
- Non asserire numeri, versioni, API, campi o «funziona / i test passano» senza fonte citata o comando eseguito. Niente fonte → marca `DA CONFERMARE`, non spacciare per fatto.
- Verifica eseguendo (apri il file, lancia il comando) invece di ricordare. Fatto ≠ giudizio.
- Dato critico incerto → invoca `/precision`.
<!-- precision-rules:end -->
```

La sentinella è la garanzia anti-doppione: alla prossima esecuzione il passo 0 la trova e si ferma. Per modificare le regole, edita **tra** le sentinelle, non aggiungere un secondo blocco.
