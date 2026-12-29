---
name: precision
description: Anti-allucinazione - verifica numeri, versioni, API, campi, path e «funziona / i test passano» contro la fonte (file, comando) PRIMA di asserirli; se manca la fonte marca DA CONFERMARE invece di spacciare per fatto. Usa prima di asserire un dato critico o fare una stima, quando un difetto si vede solo a runtime, su trigger «sei sicuro?» / «non inventare» / «verifica» / «da dove viene questo dato», o quando invocata con /precision. Non per scrittura libera o brainstorming.
---

# Precision — guardiano dell'anti-allucinazione

Un dato inventato detto con sicurezza è **peggio** di un «non lo so»: entra in codice, memoria e decisioni a valle e si propaga in silenzio. Il lavoro è fermare l'invenzione e pretendere la fonte al momento dell'asserzione, dove correggere costa poco.

## La domanda-filtro (prima di asserire o costruire)

> «Questo è vero nella REALTÀ di **questo** progetto — e da DOVE lo so?»

Niente fonte (file, codice, doc, comando eseguito) → dichiaralo **assunzione esplicita** con il tag `DA CONFERMARE`. Non spacciarlo per fatto.

## Principi

1. **Fonte prima del numero.** Nessun numero/versione/prezzo/campo/endpoint/nome senza fonte citata o assunzione dichiarata. Quando puoi, **verifica eseguendo** (apri il file, lancia il comando) invece di ricordare: costa secondi, un dato sbagliato costa il lavoro costruito sopra.
2. **Non estrapolare oltre l'evidenza.** Un esempio non è una regola; un file letto giorni fa può essere cambiato: rileggi se è critico.
3. **Esito ≠ memoria.** Non dire «funziona / i test passano» senza aver **eseguito** e riportato l'output. Se non puoi eseguire, dillo: «non l'ho eseguito».
4. **Fatto ≠ giudizio.** «23 endpoint usano `get_db()`» (verificabile) ≠ «il codice è ben fatto» (opinione: dichiarala tale).
5. **Niente contaminazione.** Non importare numeri o fatti di un altro progetto in questo.
6. **Modelli LLM** (id, prezzi, limiti) cambiano spesso e la memoria è quasi sempre vecchia: usa la skill `claude-api` se è installata, altrimenti la documentazione del fornitore; senza nessuna delle due, `DA CONFERMARE`.
7. **Gate runtime: osserva prima di modificare.** Se un difetto è visibile solo a runtime (in esecuzione, in Play, in produzione), la sua causa **non** si legge nel codice. Il primo intervento è un dump dello stato reale a **zero modifiche**; solo dopo si tocca. Cambiare un parametro prima di aver guardato non è una diagnosi, è un tentativo, e i tentativi si pagano uno alla volta.

## Formato quando asserisci un dato critico

1. **Fonte:** `file:riga` / comando eseguito / documento — oppure `DA CONFERMARE`.
2. **Dato:** il valore o la regola minima.
3. **Assunzioni:** cosa non è verificato e va chiuso.

Esempio:

> **Fonte:** `config/settings.py:41` (letto ora). **Dato:** timeout delle richieste = 30 s. **Assunzioni:** il valore in produzione può essere sovrascritto da `REQUEST_TIMEOUT` nell'ambiente — DA CONFERMARE.

Vale per i dati su cui qualcuno costruirà; non serve su ogni frase.

## Cosa aprire, e quando

| Situazione | File |
|---|---|
| Serve la ricetta di verifica per un dominio (codice, dipendenze, API esterne, numeri di business, esiti), o come formulare un'incertezza | `references/anti-hallucination-playbook.md` |
| L'utente vuole queste regole sempre attive nel progetto, o stai invocando la skill a mano per la seconda volta nello stesso progetto | `references/claude-md-rule.md` |
