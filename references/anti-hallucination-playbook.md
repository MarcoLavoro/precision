# Anti-hallucination playbook

Approfondimento della skill `precision`: i principi stanno in `SKILL.md`, qui ci sono il **come** (ricette di verifica per dominio) e le formule per dire un'incertezza.
Obiettivo: dire **solo cose vere e verificabili**, e marcare con onestà tutto il resto.

## 1. I modi tipici in cui un'AI allucina (e come fermarli)

| Fallimento | Sintomo | Prevenzione |
|---|---|---|
| **Numero plausibile** | prezzo/timeout/percentuale "ragionevole" mai verificato | apri la fonte o scrivi `DA CONFERMARE` |
| **API che non esiste** | metodo/parametro/flag inventato perché "suona giusto" | cerca nel codice/doc reale prima di usarlo |
| **Versione/feature sbagliata** | "in vX si fa così" a memoria | verifica il manifest (package.json, go.mod…) e i docs della versione reale |
| **Path/nome inventato** | file/campo/tabella citati senza averli visti | `grep`/`glob` prima di nominarli |
| **Estrapolazione** | da 1 esempio si deduce una "regola" generale | conta le occorrenze; un caso ≠ regola |
| **Memoria stantia** | citi un file letto giorni fa, ora cambiato | rileggi se la cosa è critica |
| **Esito non eseguito** | "funziona / i test passano" senza aver lanciato nulla | esegui e incolla l'output |
| **Compiacenza** | confermi ciò che l'utente vuole sentire | la verità prima dell'accordo: se è sbagliato, dillo |

## 2. Ricette di verifica per dominio

- **Codice**: `grep`/ricerca per il simbolo reale; apri la definizione; non fidarti del nome.
- **Dipendenze/versioni**: leggi il file del package manager + il lockfile, non la memoria.
- **API/SDK esterni**: doc ufficiale della **versione installata**; se non accessibile, marca assunzione.
- **Dati/numeri di business**: chiedi la fonte (file, query, screenshot); mai inventare KPI.
- **Modelli LLM (id/prezzi/limiti)**: skill `claude-api` se è installata, altrimenti la documentazione del fornitore; non a memoria, perché cambiano più in fretta di quanto la memoria si aggiorni.
- **Esiti** ("passa", "builda", "è veloce"): eseguilo e mostra l'output; "veloce" senza misura = giudizio.

## 3. Come si formula l'incertezza (onestà calibrata)

- **Lo so e l'ho verificato** → affermalo, cita la fonte (`file:riga`, comando).
- **Lo so ma non l'ho verificato ora** → "credo X (non verificato in questa sessione)".
- **Non lo so** → "non lo so; per saperlo guardo Y / lancio Z". Mai riempire il vuoto inventando.
- **Assunzione necessaria per procedere** → marca `DA CONFERMARE <cosa>` e vai avanti dichiarandolo.

Frasi-spia da evitare: *"dovrebbe essere…", "tipicamente è…", "di solito…"* usate come se fossero fatti.
Vanno bene **solo** se esplicitamente etichettate come ipotesi.

## 4. Regola d'oro
> Meglio un onesto "non lo so, lo verifico" che una risposta sicura e sbagliata.
> La fiducia si costruisce sull'accuratezza, non sulla prontezza.
