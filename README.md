# Dati, sistemi informativi e database — spiegati semplici

> Non è roba da imparare a memoria. Se capisci **la storia** qui sotto, le definizioni del libro le sai ricostruire da solo.
> Useremo sempre lo stesso esempio: **la pizzeria di Mario**, che cresce fino a diventare una catena.

**Indice:** [1. Perché un'azienda ha bisogno di dati](#1-perché-unazienda-ha-bisogno-di-dati) · [2. Dato vs informazione](#2-dato-vs-informazione) · [3. Chi decide cosa (la piramide)](#3-chi-decide-cosa-la-piramide) · [4. Push e pull](#4-push-e-pull) · [5. Sistema informativo vs informatico](#5-sistema-informativo-vs-informatico) · [6. Gli strumenti ICT](#6-gli-strumenti-ict) · [7. Intranet, extranet, firewall](#7-intranet-extranet-firewall) · [8. I file](#8-i-file) · [9. Read, write e buffer](#9-read-write-e-buffer) · [10. Database e DBMS](#10-database-e-dbms) · [11. Progettare: il modello E/R](#11-progettare-il-modello-er) · [12. Le associazioni](#12-le-associazioni) · [Mettiti alla prova](#mettiti-alla-prova)

---

## 1. Perché un'azienda ha bisogno di dati

Mario apre una pizzeria. All'inizio si ricorda tutto a mente: chi è cliente fisso, quale farina compra, quanto incassa.
Poi apre altre 10 pizzerie in tutta Italia. Adesso **non può più ricordarsi niente**: deve scrivere, organizzare e ritrovare le informazioni.

Tutto quello che la sua azienda "sa fare" (ricette, fornitori, trucchi, procedure) si chiama **know-how**. Oggi vale quanto i forni e i soldi in cassa, ma è sparso tra fogli, numeri, foto, tabelle… difficile da tenere in ordine. Per questo si usano i computer.

> 💡 **L'idea chiave:** un'azienda raccoglie informazioni per **prendere decisioni migliori**. Tutto il resto del capitolo è "come".

---

## 2. Dato vs informazione

| | Cos'è | Esempio |
|---|---|---|
| **Dato** | Un pezzo grezzo, da solo non dice niente | `1,50` · `Pane` · `25/09/2026` |
| **Informazione** | Dati messi insieme e interpretati, che ti fanno capire qualcosa | "Il 25 settembre hai speso 1,50 € per il pane" |

Pensa ai dati come agli **ingredienti** e all'informazione come alla **pizza**: gli ingredienti servono, ma è la pizza che mangi.

Nella pizzeria: "320 margherite vendute a dicembre" è un dato. "Quest'anno a dicembre abbiamo venduto meno della pizzeria concorrente, l'anno scorso eravamo primi" è un'informazione, e porta a una **decisione** (es. lanciare una pizza nuova).

Due cose in più che il libro dice:
- I dati possono venire da **dentro** l'azienda (le vendite di Mario) o da **fuori** (le vendite dei concorrenti).
- I dati **durano più dei programmi**: l'elenco clienti resta uguale per anni, il software per gestirlo cambia spesso. Per questo i dati sono un tesoro da proteggere.

---

## 3. Chi decide cosa (la piramide)

Nella catena di Mario lavorano tre tipi di persone, e ognuno prende decisioni diverse:

```mermaid
flowchart TB
    S["👔 IN ALTO — Mario e i dirigenti<br/>Decisioni STRATEGICHE<br/>'Apriamo a Milano?' · anni"]
    T["🧑‍💼 IN MEZZO — i responsabili di zona<br/>Decisioni TATTICHE<br/>'Quanti pizzaioli servono a Natale?' · mesi"]
    O["👨‍🍳 IN BASSO — pizzaioli e camerieri<br/>Decisioni OPERATIVE<br/>'Questa pizza è pronta, la porto al tavolo 4' · oggi"]
    S --- T --- O
```

Questa è la **piramide di Anthony**. Il trucco per capirla:

- Le **informazioni salgono** e si **riassumono**: il cameriere sa ogni singolo scontrino; il responsabile di zona vede il totale per pizzeria; Mario vede solo il totale per regione. A Mario non serve sapere che il tavolo 4 ha preso una diavola.
- Le **decisioni scendono** e diventano **più dettagliate**: Mario decide "spingiamo le vendite al Sud", il responsabile decide "facciamo lo sconto del martedì", il cameriere applica lo sconto.

| Livello | Chi | Quanto lontano guarda | Che informazioni gli servono |
|---|---|---|---|
| Strategico | Dirigenti | Lungo termine | Poche, riassunte |
| Tattico | Quadri intermedi | Medio termine | Riassunte a metà |
| Operativo | Personale esecutivo | Breve termine | Tante, precise, dettagliate |

---

## 4. Push e pull

Come arrivano le informazioni alle persone? Due modi:

- **Push (spingere):** te le mandano loro. → La notifica sul telefono "il tuo ordine è pronto".
- **Pull (tirare):** stanno in un posto e vai tu a prenderle quando vuoi. → Il menù sul sito, il registro elettronico.

Analogia del libro: a una riunione l'oratore ti **dà in mano** le fotocopie (push) oppure ti dice "se vi interessa, scaricatele da questo link" (pull).

---

## 5. Sistema informativo vs informatico

Questi due nomi si confondono sempre. Semplice:

- **Sistema informativo** = *tutto il modo* in cui l'azienda raccoglie, conserva e usa le informazioni: **persone + strumenti + regole**. Esiste anche senza computer (il quaderno degli ordini di Mario è già un sistema informativo).
- **Sistema informatico** = solo la **parte fatta col computer** (hardware + software) dentro il sistema informativo.

```mermaid
flowchart LR
    subgraph A["Azienda"]
      subgraph B["Sistema organizzativo"]
        subgraph C["Sistema informativo (persone + regole + strumenti)"]
          D["Sistema informatico (computer + programmi)"]
        end
      end
    end
```

Il sistema informativo serve a tutti quelli interessati all'azienda, che si chiamano **stakeholder**: clienti, fornitori, dipendenti, banche, lo Stato.
Ha due parti: quella **contabile** (soldi: entrate, uscite) e quella **non contabile** (tutto il resto: mercato, clienti, qualità).

Perché mettere il computer? Gestisce tantissimi dati, sbaglia meno di una persona e fa arrivare le informazioni subito dove servono (fatture, buste paga, bilanci).

---

## 6. Gli strumenti ICT

**ICT** = tecnologie per gestire e far girare le informazioni. Ogni livello della piramide ha i suoi strumenti. Non imparare le sigle a caso: abbinale a **chi le usa**.

| Sigla | Pensala così | Chi la usa |
|---|---|---|
| **EDP** | Il programma per i lavori ripetitivi di tutti i giorni: battere gli scontrini, fare le fatture | 👨‍🍳 Operativo |
| **MIS** | I riepiloghi per chi organizza: "quante pizze ha fatto ogni locale questo mese?" | 🧑‍💼 Tattico |
| **EIS** | Il "cruscotto" per il capo: pochi indicatori chiari, a colpo d'occhio | 👔 Strategico |
| **DSS** | Il simulatore: "se apro a Milano o a Torino, cosa succede?" Confronta alternativa A e B usando i dati passati | 👔 Strategico |
| **ERP** | Un unico programma che fa tutto il gestionale insieme (magazzino, ordini, personale) | fa parte del MIS |
| **Data warehouse** | Il "magazzino" dove si raccolgono tutti i dati di tutte le pizzerie, già ordinati per poterli analizzare | alimenta DSS ed EIS |

```mermaid
flowchart LR
    DB[(Database delle pizzerie)] --> DW[(Data warehouse)]
    DB --> EDP[EDP → operativo]
    DW --> MIS[MIS → tattico]
    DW --> DSS[DSS / EIS → strategico]
```

> Più sali, più i dati sono **riassunti**. È la stessa logica della piramide.

---

## 7. Intranet, extranet, firewall

- **Intranet:** una "Internet privata" dell'azienda. Funziona come Internet ma **entrano solo i dipendenti**. Es.: il sito interno dove i pizzaioli vedono i turni.
- **Extranet:** come la intranet, ma fai entrare anche **qualcuno da fuori** che autorizzi tu: il fornitore di farina che controlla gli ordini. Serve ancora più sicurezza.
- **Firewall:** il **buttafuori** all'ingresso: controlla chi entra e lascia passare solo chi ha il permesso.

Tutto questo fa parte dell'**e-business**: usare Internet per cambiare il modo in cui l'azienda lavora con clienti, fornitori e partner.

---

## 8. I file

Per non perdere i dati quando spegni il computer, li salvi in **file** sulla **memoria di massa** (disco).

- **File di testo:** caratteri leggibili, riga per riga (come un `.txt`).
- **File binario:** byte "grezzi" che possono essere qualsiasi cosa (una foto, un programma).
- **File strutturato:** organizzato come una **tabella**. Ogni riga è un **record** (una cosa: un cliente), ogni colonna è un **campo** (una caratteristica: il nome, il telefono).

| cognome | nome | telefono | ← questi sono i **campi** |
|---|---|---|---|
| Rossi | Mario | 011-3234242 | ← questo è un **record** |
| Verdi | Giorgio | 06-323232 | ← un altro record |

### Come trovo un record?

- **Accesso sequenziale:** devi passare da tutti quelli prima. → Come una **playlist senza "salta"**: per sentire la canzone 8 ascolti dalla 1 alla 7.
- **Accesso diretto:** vai subito dove ti serve usando una **chiave** (un valore unico, es. il codice fiscale). → Come l'**indice di un libro**: cerchi la parola e salti alla pagina.

---

## 9. Read, write e buffer

Il computer non lavora direttamente sul disco: prima deve copiare i dati nella **RAM** (memoria centrale), che è molto più veloce.

- `read` = copia **dal disco alla RAM**
- `write` = copia **dalla RAM al disco**

Il problema: andare sul disco è **lento**. Allora si fa un trucco.

**Analogia del frigo.** Devi cucinare. Invece di andare al supermercato (il disco) per ogni singolo uovo, compri **una confezione da 3** e la metti in **frigo** (il buffer). La prossima volta che ti serve un uovo, lo prendi dal frigo: niente viaggio.

- Quello che *tu* chiedi (un uovo) = **record logico** → lo decide il programmatore.
- Quello che *davvero* viene trasportato (la confezione intera) = **record fisico** (o blocco) → lo decide l'hardware.
- Il frigo = **buffer**, una zona della RAM.

```mermaid
flowchart LR
    D["💽 Disco<br/>[R1 R2 R3] [R4 R5 R6]"] -- "read R1: R1 non c'è nel buffer<br/>→ porto TUTTO il blocco" --> B["🧊 Buffer (RAM)<br/>R1 R2 R3"]
    B -- "read R2: c'è già!<br/>→ niente disco" --> W["Area di lavoro del programma"]
```

Regole:
- **read** va sul disco **solo se** il record non è già nel buffer.
- **write** scrive sul disco **solo quando il buffer è pieno** (come aspettare di avere il sacco pieno prima di buttare la spazzatura).

---

## 10. Database e DBMS

### Il problema dei file separati

La pizzeria salva i clienti in tre file diversi: uno per le consegne, uno per la tessera fedeltà, uno per le fatture. Il signor Rossi cambia casa e lo aggiornano **solo** nel file consegne. Risultato:

- l'indirizzo è scritto **tre volte** → **ridondanza** (dato ripetuto inutilmente);
- adesso Rossi ha **due indirizzi diversi** → **inconsistenza** (la stessa informazione con valori diversi). Dove la mando la pizza?

### La soluzione

- **Database** = **un unico posto** con tutti i dati, ordinati, senza doppioni, che tutti i programmi usano.
- **DBMS** = il **programma** che gestisce il database (es. MySQL). È come il **bibliotecario**: tu non entri nel magazzino, chiedi a lui e lui cerca, aggiunge, modifica, cancella.

```mermaid
flowchart LR
    P1[Programma consegne] --> DBMS
    P2[Programma fedeltà] --> DBMS
    P3[Programma fatture] --> DBMS
    DBMS[DBMS<br/>il bibliotecario] --> DB[(Database)]
```

> **Database = i dati. DBMS = il software che li gestisce.** Sono due cose diverse.

### Cosa ci guadagni

1. **Meno ridondanze:** l'indirizzo è scritto una volta sola.
   - Eccezione: a volte un doppione è **utile**. Salvare "numero di studenti della classe" è ridondante (basta contarli), ma se lo chiedi mille volte al giorno ti conviene averlo pronto. Paghi un po' di spazio, guadagni velocità.
2. **Niente inconsistenze:** cambi l'indirizzo in un posto e tutti vedono subito quello nuovo.
3. **Integrità:** il DBMS impedisce di fare cose senza senso. In una biblioteca **non puoi cancellare un autore** se ci sono ancora suoi libri, e **non puoi inserire un libro** di un autore che non esiste.

---

## 11. Progettare: il modello E/R

Prima di costruire un database bisogna **progettarlo**, come una casa prima dei mattoni. Si fa un **modello**: una versione semplificata della realtà, dove tieni **solo quello che ti serve**. (Alla pizzeria interessa il telefono del cliente, non il suo colore preferito.)

Decidere cosa tenere è il lavoro del progettista, il **DBA** (DataBase Administrator).

- **Modello concettuale:** il disegno "per umani", facile da capire. Il più usato è lo **schema E/R** (Entità/Relazioni).
- **Modello logico:** la traduzione in un formato che il DBMS sa gestire.

Lo schema E/R ha solo **tre pezzi**:

| Pezzo | Disegno | Cos'è | Pizzeria |
|---|---|---|---|
| **Entità** | ▭ rettangolo | Un "tipo di cosa" che ci interessa | Cliente, Pizza, Ordine |
| **Attributo** | ○ pallino | Una caratteristica | nome, telefono, prezzo |
| **Associazione** | ◇ rombo | Un legame tra entità (si usa un verbo) | Cliente **ordina** Pizza |

### Entità vs istanza (il tuo "da capire!")

- L'**entità** è lo **stampo**: "Cliente, con nome e città". È come il modulo vuoto da compilare.
- L'**istanza** è **un modulo compilato**: "Rossi, Milano". È un cliente vero.

Nel database finale: l'entità diventa una **tabella**, gli attributi le **colonne**, ogni istanza una **riga** (record, o *tupla*).

> Il signor Rossi di Milano è un'**istanza** dell'entità **Persona**. Come Fido è un'istanza di "cane".

### Tipi di attributi

- **Semplice:** un valore solo. → `nome = "Mario"`
- **Composto:** si può spezzare in pezzi. → `indirizzo` = via + numero + città; `data_nascita` = giorno + mese + anno
- **Multiplo:** può avere **più valori**. → i numeri di telefono di una persona, i voti in tutte le classi frequentate. Nello schema ha una **N** sulla linea.

E ancora:
- **Obbligatorio:** deve esserci (la data di nascita).
- **Opzionale:** può restare vuoto (il telefono di casa).

---

## 12. Le associazioni

L'associazione dice **come sono collegate** due entità. La domanda da farti è sempre: *"uno di questi, con quanti di quelli può stare?"* — e poi **al contrario**.

| Tipo | Domanda | Esempio |
|---|---|---|
| **1:1** | Uno ↔ uno solo | Una persona ha **una** carta d'identità, una carta è di **una** persona |
| **1:N** | Uno → tanti, ma non al contrario | Una classe ha **tanti** studenti, uno studente sta in **una** classe |
| **M:N** | Tanti ↔ tanti | Un film ha **tanti** attori, un attore fa **tanti** film |

### La cardinalità (min, max)

Va un passo più in là: dice il **minimo** e il **massimo**.

```mermaid
flowchart LR
    S[Squadra] ---|"(1,1)"| G{Gioca} ---|"(5,N)"| P[Giocatore]
```

Si legge così:
- **(5,N)** → una squadra ha **almeno 5** giocatori (altrimenti non gioca) e **al massimo quanti vuole**.
- **(1,1)** → un giocatore gioca in **almeno 1** e **al massimo 1** squadra: esattamente una.

Trucco: il primo numero risponde a *"può essere zero?"* (0 = facoltativo), il secondo a *"può essere più di uno?"* (N = sì).

---

## Mettiti alla prova

Prova a rispondere **con parole tue**, poi apri la soluzione. Se sai spiegarlo a un amico, l'hai capito.

<details><summary>1. "18°C" è un dato o un'informazione? E "Domani a Roma ci saranno 18°C, porta una giacca leggera"?</summary>

Il primo è un **dato** (un numero senza contesto). Il secondo è un'**informazione**: dati collegati e interpretati che ti aiutano a decidere.
</details>

<details><summary>2. Chi decide se aprire una nuova sede: personale esecutivo, quadri o dirigenti? Che tipo di informazioni gli servono?</summary>

I **dirigenti** (decisione **strategica**, lungo termine). Gli servono informazioni **riassunte**, non ogni singolo scontrino.
</details>

<details><summary>3. Il registro elettronico è push o pull? E la notifica WhatsApp?</summary>

Registro elettronico = **pull** (ci vai tu quando vuoi). Notifica = **push** (ti arriva da sola).
</details>

<details><summary>4. Una scuola che segna le assenze su un registro di carta ha un sistema informativo? E un sistema informatico?</summary>

Ha un **sistema informativo** (persone + regole + registro), ma **non** un sistema informatico, perché non c'è il computer.
</details>

<details><summary>5. Che differenza c'è tra intranet ed extranet?</summary>

La tecnologia è la stessa. Nella intranet entrano solo i dipendenti; nell'extranet anche esterni autorizzati (clienti, fornitori).
</details>

<details><summary>6. Ogni "read" va a leggere sul disco?</summary>

No. Solo se il record non è già nel **buffer**. Come l'uovo: se è in frigo non vai al supermercato.
</details>

<details><summary>7. Che chiave useresti per trovare subito un dipendente in un file ad accesso diretto?</summary>

Qualcosa di **unico** per ognuno: la **matricola** o il **codice fiscale**. Non il nome, perché due persone possono chiamarsi uguale.
</details>

<details><summary>8. Fai un esempio di accesso sequenziale nella vita di tutti i giorni.</summary>

Una videocassetta o una vecchia audiocassetta: per arrivare a metà devi mandare avanti il nastro. O una fila: per arrivare all'ultimo passi davanti a tutti.
</details>

<details><summary>9. Il cliente ha due indirizzi diversi in due file. Ridondanza o inconsistenza?</summary>

**Inconsistenza**: la stessa informazione ha valori diversi. (Il fatto che sia scritto in due file è la ridondanza che l'ha causata.)
</details>

<details><summary>10. Database e DBMS sono la stessa cosa?</summary>

No. Il **database** sono i dati. Il **DBMS** è il programma che li gestisce (il bibliotecario).
</details>

<details><summary>11. Quando una ridondanza può essere utile?</summary>

Quando un dato calcolabile viene chiesto molto spesso: tenerlo già pronto costa un po' di spazio ma rende tutto più veloce (es. il numero di studenti della classe).
</details>

<details><summary>12. Quando un inserimento viola l'integrità dei dati?</summary>

Quando rende il database incoerente: es. inserire un libro di un autore che non esiste, o un ordine di un cliente mai registrato.
</details>

<details><summary>13. Cosa vuol dire privatezza di un database? Esempio.</summary>

Ognuno vede e modifica **solo** i dati che gli spettano. In ospedale il medico vede le diagnosi dei suoi pazienti, l'impiegato all'accettazione solo nome e indirizzo.
</details>

<details><summary>14. "Studente" e "Luca Bianchi, 5G": quale è l'entità e quale l'istanza?</summary>

**Studente** = entità (lo stampo). **Luca Bianchi, 5G** = istanza (un caso concreto, una riga della tabella).
</details>

<details><summary>15. "Indirizzo" è un attributo semplice, composto o multiplo?</summary>

**Composto**: si spezza in via, numero e città. Se una persona potesse avere più indirizzi, sarebbe anche multiplo.
</details>

<details><summary>16. Medico e paziente: che tipo di associazione è?</summary>

Dipende dalla realtà che modelli! Se ogni paziente ha un solo medico di base e un medico ha tanti pazienti → **1:N**. Se in ospedale un paziente vede più medici → **M:N**. Per questo il progettista deve prima capire la realtà.
</details>

<details><summary>17. Cosa significa (0,N) vicino a un'entità?</summary>

Che può partecipare all'associazione **zero volte** (è facoltativo) oppure **quante volte vuole**. Es.: un cliente può aver fatto 0 ordini oppure tanti.
</details>

---

<sub>Basato sulle pagine del libro di testo (Unità 1 "Le basi di dati" e Unità 2 "Progettare una base di dati") e sui tuoi appunti a margine. Le risposte alle domande sono proposte da Claude, non prese dal libro.</sub>
