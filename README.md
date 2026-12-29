<p align="center"><img src=".github/banner.svg" alt="precision: Una fonte per ogni dato, niente «funziona» senza averlo eseguito" width="100%"></p>

# precision

**Claude smette di dare per certo quello che non ha controllato.** Numeri, versioni, nomi di campi, percorsi, «i test passano»: prima la fonte, poi l'affermazione. Se la fonte manca, lo dice.

> **In English:** an anti-hallucination skill for Claude Code. Every critical number, version, API or "it works" needs a cited source or an executed command, otherwise it is tagged as unconfirmed. The skill is written in Italian.

## Perché

Un dato inventato, detto con sicurezza, è peggio di un «non lo so»: finisce nel codice, poi nelle decisioni prese sopra quel codice, e nessuno se ne accorge.

La skill mette una domanda davanti a ogni affermazione che conta:

> «Questo è vero nella realtà di **questo** progetto, e da **dove** lo so?»

## La differenza

| Senza | Con `precision` |
|---|---|
| «Il timeout è 30 secondi.» | «Il timeout è 30 s, da `config/settings.py:41`, letto ora. In produzione può cambiarlo `REQUEST_TIMEOUT`: DA CONFERMARE.» |
| «Ho corretto, ora funziona.» | «Ho corretto. Non l'ho eseguito: qui manca il database di test.» |
| «Il codice è ben fatto.» | «23 endpoint usano `get_db()`. Che sia ben fatto è un mio giudizio.» |

*Esempi scritti per mostrare il formato, non presi da una sessione reale.*

## I sette principi

1. **Fonte prima del numero.** Se si può controllare eseguendo, si esegue.
2. **Non andare oltre quello che si è visto.** Un esempio non è una regola.
3. **L'esito non è un ricordo.** «Funziona» solo dopo averlo eseguito.
4. **Un fatto non è un giudizio.** Le opinioni si dichiarano.
5. **Niente mescolanze.** I dati di un altro progetto restano là.
6. **Modelli AI.** Nomi, prezzi e limiti cambiano spesso: si guarda la documentazione, non la memoria.
7. **Prima osservare, poi modificare.** Se un difetto si vede solo in esecuzione, prima si fotografa lo stato, senza cambiare nulla.

```mermaid
flowchart LR
    A[Dato critico] --> B{C'è una fonte?}
    B -- sì --> C[Lo dico e la cito]
    B -- posso eseguire --> D[Eseguo e riporto l'esito]
    B -- no --> E[DA CONFERMARE]
```

## Installazione

I comandi sono gli stessi su Windows (PowerShell), macOS e Linux:

```bash
git clone https://github.com/MarcoLavoro/precision "$HOME/.claude/skills/precision"
```

Poi apri una sessione nuova di Claude Code. Per averla in un solo progetto, usa `.claude/skills/` dentro il progetto al posto di `$HOME/.claude/skills/`.

Per aggiornarla: `git -C "$HOME/.claude/skills/precision" pull`. Il nome della cartella deve restare `precision`.

## Come si usa

Scrivi `/precision`, oppure una frase come:

- «sei sicuro?»
- «da dove viene questo dato?»
- «non inventare»

Vale per i dati su cui si costruirà qualcosa. Non serve per scrivere testi creativi o raccogliere idee, e lì non deve partire.

Per averla sempre attiva in un progetto, chiedilo: Claude propone tre righe da aggiungere al `CLAUDE.md`.

## Cosa c'è dentro

| File | A cosa serve |
|---|---|
| [`SKILL.md`](SKILL.md) | La domanda, i sette principi e il formato |
| [`references/anti-hallucination-playbook.md`](references/anti-hallucination-playbook.md) | Come verificare codice, dipendenze, API, numeri ed esiti |
| [`references/claude-md-rule.md`](references/claude-md-rule.md) | Le tre righe per averla sempre attiva |

## Requisiti e limiti

- Nessuna dipendenza: sono solo istruzioni.
- Riduce le invenzioni, non le azzera. Resta un'istruzione che il modello segue, non un blocco automatico: sui dati importanti controlla la fonte citata.

## Le altre skill

| Skill | Cosa fa |
|---|---|
| [`cleanup-discipline`](https://github.com/MarcoLavoro/cleanup-discipline) | Pulizia di fine lavoro e controllo dei segreti nei commit |
| [`project-mapper`](https://github.com/MarcoLavoro/project-mapper) | Usa e aggiorna la mappa di un progetto |
| [`project-mapper-setup`](https://github.com/MarcoLavoro/project-mapper-setup) | Crea la mappa di un progetto |
| [`unity-project-mapper`](https://github.com/MarcoLavoro/unity-project-mapper) | Usa e aggiorna la mappa di un progetto Unity |
| [`unity-project-mapper-setup`](https://github.com/MarcoLavoro/unity-project-mapper-setup) | Crea la mappa di un progetto Unity |
| [`doc-distiller`](https://github.com/MarcoLavoro/doc-distiller) | Da PDF, Word, Excel e immagini a specifiche con le fonti |
| [`workflow-audit`](https://github.com/MarcoLavoro/workflow-audit) | Misura dove finiscono i token nelle sessioni |
| [`workflow-principles`](https://github.com/MarcoLavoro/workflow-principles) | Dodici regole per impostare il lavoro |

## Licenza

Copyright (c) 2026 MarcoLavoro. [PolyForm Strict 1.0.0](LICENSE.md): puoi usare la skill per scopi non commerciali. Non puoi ridistribuirla, modificarla né crearne opere derivate.
