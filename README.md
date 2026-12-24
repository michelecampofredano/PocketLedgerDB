<a href="https://github.com/michelecampofredano/michele.campofredano/blob/main/README.en.md">
  <img src="https://img.shields.io/badge/LANG-EN-orange" alt="Read in English">
</a>

# Finanze Personali — Dashboard & Database SQLite Locale

Applicazione web **single-file** (HTML5, CSS3, Vanilla JavaScript) progettata per tracciare, analizzare e gestire le proprie finanze personali in modo completamente **locale e privato**, senza bisogno di server backend, account cloud o installazioni.

Funziona direttamente nel browser sia su **Desktop** (layout a console con sidebar fissa e griglia bento) che su **Smartphone** (interfaccia responsive ottimizzata per l'inserimento rapido).

**Provalo subito online:** <https://michelecampofredano.github.io/PocketLedgerDB/> <br>

---

## Caratteristiche Principali

### 1. Architettura Local-First & Persistenza Doppia
* **IndexedDB integrato:** Ogni movimento viene salvato istantaneamente nella memoria locale del browser (`FinanzePersonaliLocalV4`), garantendo persistenza anche offline o chiudendo la scheda.
* **Collegamento diretto a file SQLite (`finanze_personali.db`):** Sui browser che supportano la *File System Access API* (Chrome, Edge, Brave su Desktop e Android), è possibile collegare o creare direttamente un file `finanze_personali.db` nella propria cartella locale. Ogni inserimento, modifica o eliminazione aggiorna automaticamente il file `.db` su disco in tempo reale.
* **Motore SQLite WebAssembly (`sql.js`):** Caricato in modo asincrono e non bloccante per leggere ed esportare veri database relazionali binari `.db` interrogabili anche con Python (`sqlite3`, `pandas`), R o *DB Browser for SQLite*.

### 2. Logica Contabile e Inserimento Rapido
* **Convenzione dei segni:**
  * **Importi negativi (`< 0`):** contabilizzati e visualizzati in verde come **Entrate** (es. `-1850` per stipendio).
  * **Importi positivi (`> 0`):** contabilizzati e visualizzati in rosso come **Uscite** (es. `45,50` per spesa).
  * **Saldo Netto:** calcolato automaticamente come $\text{Entrate} - \text{Uscite}$.
* **Precompilazione intelligente e segno automatico:** All'apertura e dopo ogni salvataggio, il modulo imposta automaticamente l'**anno corrente**, la **data odierna** (liberamente modificabile) e **`spesa`** come tipologia predefinita. Selezionando una categoria di entrata (*stipendio*, *rendimenti investimenti*, *rimborsi vari*), l'importo viene preimpostato automaticamente con il segno negativo (`-`).
* **Tasto rapido `+/−`:** Consente di invertire facilmente il segno dell'importo su smartphone anche quando il tastierino numerico nasconde il tasto `-`.
* **Categorie standard + Personalizzate:** Include *spesa*, *affitto*, *ristorante*, *mezzi di trasporto*, *stipendio*, *rendimenti investimenti*, *rimborsi vari* e l'opzione **`altre spese`**, che attiva un campo di testo libero per creare nuove categorie personalizzate.

### 3. Navigazione a Schede Esclusive, Lingua e Tema
* **Schede dedicate:**
  1. **Nuovo / Modifica** *(schermata iniziale predefinita)*
  2. **Panoramica** *(saldo netto con sparkline, grafico a ciambella delle categorie, ultime voci e 4 KPI)*
  3. **Movimenti** *(tabella ordinabile su tutte le colonne, ricerca globale, filtri per flusso/categoria/anno, paginazione configurabile da 20, 50, 100 record o vista completa, selezione multipla con barra flottante per modifica ed eliminazione)*
  4. **Grafico & Media** *(analisi visuale interattiva)*
  5. **Database & Export** *(gestione file `.db`, `.csv` e `.json`)*
  6. **Console SQL** *(visibile attivando lo switch **Modalità Avanzata**)*
  7. **Mostra Tutto** *(toggle per visualizzare tutte le sezioni contemporaneamente)*
* **Selettore Lingua Bilingue (`IT` / `EN`):** Switch rapido posizionato nella sidebar e nella barra superiore per tradurre istantaneamente l'intera interfaccia, le etichette, i messaggi e le categorie tra Italiano e Inglese.
* **Modalità Scura / Chiara:** Tema Dark Navy predefinito con switch istantaneo alla modalità Light.

### 4. Analisi Grafica Interattiva
* **Grafico a Linee Multi-Serie:** Visualizza l'andamento temporale di **Entrate** (verde), **Uscite** (rosso) e la **Linea della Media** (tratteggiata azzurra).
* **Grafico a Torta (Entrate vs Uscite):** Mostra la ripartizione percentuale e in euro dei totali del periodo filtrato.
* **Filtri combinabili:**
  * Filtro temporale: *Tutti i dati*, *Per Anno*, *Data singola* o *Intervallo (Da - A)*.
  * Filtro multiselezione sulla colonna **Tipo** tramite chip interattivi (attivi su tutte le categorie per impostazione predefinita).

### 5. Console SQLite Avanzata (Modalità Avanzata)
* **Editor Query SQL Interattivo:** Attivabile tramite lo switch **Avanzata**, permette di eseguire direttamente query SQL (`SELECT`, `COUNT`, `DISTINCT`, `WHERE`, `GROUP BY & HAVING`, `ORDER BY & LIMIT`, `INSERT`, `UPDATE`, `CREATE VIEW`, `CREATE TABLE`, `ALTER TABLE`) sulla tabella `movimenti`, con sincronizzazione automatica delle modifiche verso IndexedDB e il file `.db` collegato.
* **Query Precompilate & Export CSV:** Pulsanti rapidi per inserire modelli di query pronti all'uso ed esportazione diretta dei risultati in `.csv`.
* **Collegamento Secondario (`ATTACH DATABASE` / `JOIN`):** Possibilità di allegare un secondo file SQLite esterno (`altro_db`) per eseguire query incrociate (`JOIN`) tra due database diversi.

### 6. Importazione ed Esportazione Multi-Formato
* **SQLite (`.db`):** Esportazione di backup snapshot datati con formato `finanze_personali_backup_aaaammgg.db` e importazione retro-compatibile da qualsiasi file `.db` / `.sqlite`.
* **CSV (`.csv`):** Esportazione compatibile con Excel/Calc (separatore `;` con BOM UTF-8) e importazione intelligente da file CSV con rilevamento automatico di separatore (`,` o `;`), intestazioni e formati data (`gg-mm-aaaa` o `aaaa-mm-gg`).
* **JSON (`.json`):** Backup completo e ripristino rapido dell'archivio.

---

## Struttura del Database SQLite

Quando viene esportato o sincronizzato il file `finanze_personali.db`, la tabella `movimenti` utilizza il seguente schema relazionale:

| Colonna | Tipo SQLite | Descrizione |
| :--- | :--- | :--- |
| `id` | `INTEGER PRIMARY KEY` | Identificativo univoco autoincrementale |
| `anno` | `INTEGER` | Anno di riferimento del movimento (es. `2026`) |
| `data` | `TEXT` | Data formattata in stile italiano (`gg-mm-aaaa`) |
| `dataISO` | `TEXT` | Data normalizzata ISO 8601 (`aaaa-mm-gg`) per ordinamenti e filtri |
| `tipo` | `TEXT` | Categoria di spesa o entrata (standard o personalizzata) |
| `descrizione` | `TEXT` | Descrizione testuale inserita dall'utente |
| `importo` | `REAL` | Valore numerico (`< 0` per entrate, `> 0` per uscite) |

---

## Installazione e Utilizzo

### Opzione A: Utilizzo Locale Diretto (PC o Smartphone)
1. Scarica il file `finanze.html` in una cartella sul tuo dispositivo (es. `Documenti/Finanze/`).
2. Fai doppio clic su `finanze.html` per aprirlo con il tuo browser preferito (Chrome, Edge, Safari, Firefox).
3. *(Consigliato su Desktop/Android Chrome)* Clicca su **Crea `finanze_personali.db`** (o **Apri `finanze_personali.db`** se ne hai già uno) per attivare la sincronizzazione automatica su file locale.

### Opzione B: Pubblicazione su GitHub Pages
Puoi ospitare l'interfaccia gratuitamente su GitHub Pages per raggiungerla comodamente da qualsiasi dispositivo tramite URL:
1. Carica `finanze.html` (rinominandolo eventualmente in `index.html`) e questo `README.md` in un repository GitHub.
2. Vai su **Settings** → **Pages** nel tuo repository.
3. Sotto **Build and deployment**, seleziona il branch `main` e la cartella `/ (root)`, quindi salva.
4. *Nota sulla privacy:* Anche se ospitato su GitHub Pages, **nessun dato viene mai inviato in rete**. Tutti i movimenti risiedono esclusivamente nella memoria locale del tuo browser e nei file `.db` salvati sul tuo dispositivo.

---

## Tecnologie Utilizzate

* **HTML5 & CSS3 Custom Properties** (Zero framework CSS esterni per avvio istantaneo anche offline)
* **Vanilla JavaScript (ES2022+)**
* **HTML5 Canvas API** (Rendering nativo ad alta densità DPI per grafici a linee e a torta)
* **IndexedDB API** & **File System Access API**
* **[sql.js](https://github.com/sql-js/sql.js)** (SQLite compilato in WebAssembly per lettura/scrittura file `.db` client-side)

---

## Licenza

Questo progetto è distribuito sotto licenza MIT e realizzato da **Michele C.**. Sei libero di modificarlo, personalizzarlo e adattarlo alle tue esigenze.

## 👤 Autore e Repository

**Ideato e sviluppato da:** Michele C.

**Repository GitHub:** <https://github.com/michelecampofredano/PocketLedgerDB>

**Demo Live:** <https://michelecampofredano.github.io/PocketLedgerDB/>

**Portfolio dell'autore:** <https://michelecampofredano.github.io/michele.campofredano/>
