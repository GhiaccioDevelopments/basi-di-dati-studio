# Basi di dati: dai dati in azienda al modello E/R

Presentazione interattiva di Informatica sulle basi di dati, con la stessa struttura del progetto VLAN. Ogni concetto è spiegato con un solo esempio, la pizzeria di Mario che diventa una catena, per capire il ragionamento invece di imparare a memoria.

**Sito:** https://ghiacciodevelopments.github.io/basi-di-dati-studio/ (funziona solo dopo aver attivato GitHub Pages)

## Moduli

| # | Argomento | Slide |
|---|-----------|-------|
| 1 | I dati in azienda | [slide](https://ghiacciodevelopments.github.io/basi-di-dati-studio/modulo-1-dati-in-azienda/slide.html) |
| 2 | Sistema informativo e strumenti ICT | [slide](https://ghiacciodevelopments.github.io/basi-di-dati-studio/modulo-2-sistema-informativo/slide.html) |
| 3 | Memorizzare i dati: i file | [slide](https://ghiacciodevelopments.github.io/basi-di-dati-studio/modulo-3-file/slide.html) |
| 4 | Database e DBMS | [slide](https://ghiacciodevelopments.github.io/basi-di-dati-studio/modulo-4-database/slide.html) |
| 5 | Progettare: il modello E/R | [slide](https://ghiacciodevelopments.github.io/basi-di-dati-studio/modulo-5-modello-er/slide.html) |

## Attività

- [Allenatore](https://ghiacciodevelopments.github.io/basi-di-dati-studio/allenamento/allenatore.html): quattro sfide a carte (dato o informazione, chi decide, quale strumento ICT, che tipo di associazione).
- [Verifica e applica](https://ghiacciodevelopments.github.io/basi-di-dati-studio/allenamento/verifica-e-applica.html): tutte le domande del libro con una traccia di risposta da scoprire. Stampabile.
- [Quiz](https://ghiacciodevelopments.github.io/basi-di-dati-studio/quiz/quiz.html): dieci domande per modulo e una verifica finale.
- [Dispensa](https://ghiacciodevelopments.github.io/basi-di-dati-studio/dispensa/riassunto.html): tutto l'argomento in una pagina, con parole semplici. Stampabile.

## Simulazioni dentro le slide

- Modulo 1: dato o informazione, piramide di Anthony cliccabile, push e pull.
- Modulo 2: sistema informativo e informatico a cerchi, strumenti ICT sulla piramide, un DSS che confronta due alternative, intranet ed extranet con il firewall.
- Modulo 3: rubrica con record e campi, read e write con il buffer, accesso sequenziale e diretto.
- Modulo 4: il trasloco del signor Rossi (ridondanza e inconsistenza), la biblioteca che protegge l'integrità.
- Modulo 5: i tre pezzi dello schema E/R, entità e istanze, tipi di attributi, associazioni 1:1, 1:N, M:N, cardinalità della squadra di basket.

## Comandi delle slide

Frecce o spazio per avanzare · Home/End · **N** appunti · **I** elenco delle slide · **F** schermo intero.

## Come è fatto

Pagine HTML autonome, senza build: React, ReactDOM e Babel arrivano da jsDelivr con versioni fisse.
Le parti in comune stanno in `assets/`: `deck.js` è il guscio delle slide con i componenti, `style.css` lo stile, `print.css` il tema chiaro per le pagine stampabili. Sono gli stessi file del progetto VLAN, con piccoli adattamenti.

Per provarlo in locale:

```bash
python -m http.server 8000
```

## Fonti

- Libro di testo di Informatica: Unità 1 «Le basi di dati» (lezioni 1–3) e Unità 2 «Progettare una base di dati» (lezioni 1–3), con gli appunti a margine.
- Le tracce di risposta alle domande e gli esempi della pizzeria sono scritti per lo studio, non sono presi dal libro.
