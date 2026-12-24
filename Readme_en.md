<a href="https://github.com/michelecampofredano/PocketLedgerDB/blob/main/README.md">
  <img src="https://img.shields.io/badge/LANG-IT-87CEEB" alt="Leggi in Italiano">
</a>

# Personal Finance — Local SQLite Dashboard & Database

A **single-file** web application (HTML5, CSS3, Vanilla JavaScript) designed to track, analyze, and manage your personal finances completely **locally and privately**, with no backend servers, cloud accounts, or installations required.

It runs directly in the browser on both **Desktop** (console layout with fixed sidebar and bento grid) and **Smartphone** (responsive interface optimized for quick entry).

**Try it live online:** <https://michelecampofredano.github.io/PocketLedgerDB/> <br>

---

## Key Features

### 1. Local-First Architecture & Dual Persistence
* **Built-in IndexedDB:** Every transaction is saved instantly in the browser's local storage (`FinanzePersonaliLocalV4`), ensuring persistence even offline or after closing the tab.
* **Direct SQLite File Link (`finanze_personali.db`):** On browsers supporting the *File System Access API* (Chrome, Edge, Brave on Desktop and Android), you can directly link or create a `finanze_personali.db` file in your local folder. Every insert, edit, or deletion automatically updates the `.db` file on disk in real time.
* **SQLite WebAssembly Engine (`sql.js`):** Loaded asynchronously and non-blockingly to read and export real binary `.db` relational databases that can also be queried with Python (`sqlite3`, `pandas`), R, or *DB Browser for SQLite*.

### 2. Accounting Logic & Quick Entry
* **Sign Convention:**
  * **Negative amounts (`< 0`):** accounted for and displayed in green as **Income** (e.g., `-1850` for salary).
  * **Positive amounts (`> 0`):** accounted for and displayed in red as **Expenses** (e.g., `45.50` for groceries).
  * **Net Balance:** automatically calculated as $\text{Income} - \text{Expenses}$.
* **Smart Pre-filling & Automatic Sign:** On startup and after each save, the form automatically sets the **current year**, **today's date** (freely editable), and **`spesa` (groceries)** as the default category. When selecting an income category (*stipendio / salary*, *rendimenti investimenti / investment returns*, *rimborsi vari / reimbursements*), the amount field is automatically pre-filled with a minus sign (`-`).
* **Quick `+/−` Toggle Button:** Allows you to easily flip the sign of the amount on smartphones even when the numeric keypad hides the `-` key.
* **Standard + Custom Categories:** Includes *spesa* (groceries), *affitto* (rent), *ristorante* (restaurant), *mezzi di trasporto* (public transport), *stipendio* (salary), *rendimenti investimenti* (investment returns), *rimborsi vari* (reimbursements), and the **`altre spese` (other expenses)** option, which enables a free-text input to create new custom categories.

### 3. Exclusive Tab Navigation, Language Switch & Theme
* **Dedicated Tabs:**
  1. **New / Edit** *(default startup screen)*
  2. **Overview** *(net balance with sparkline, category donut chart, recent entries, and 4 KPIs)*
  3. **Transactions** *(sortable table across all columns, global search, filters by flow/category/year, configurable pagination for 20, 50, 100 records or full view, multi-select with floating action bar for editing and deletion)*
  4. **Chart & Average** *(interactive visual analysis)*
  5. **Database & Export** *(management of `.db`, `.csv`, and `.json` files)*
  6. **SQL Console** *(visible when enabling the **Advanced Mode** switch)*
  7. **Show All** *(toggle to display all sections simultaneously)*
* **Bilingual Language Selector (`IT` / `EN`):** Quick switch located in both the sidebar and top bar to instantly translate the entire interface, labels, messages, and categories between Italian and English.
* **Dark / Light Mode:** Default Dark Navy theme with instant toggle to Light mode.

### 4. Interactive Graphical Analysis
* **Multi-Series Line Chart:** Displays the timeline trend of **Income** (green), **Expenses** (red), and the **Average Line** (dashed light blue).
* **Pie Chart (Income vs Expenses):** Shows the percentage and Euro breakdown of totals for the filtered period.
* **Combinable Filters:**
  * Time filter: *All data*, *By Year*, *Single date*, or *Date range (From - To)*.
  * Multi-select filter on the **Category** column via interactive chips (active on all categories by default).

### 5. Advanced SQLite Console (Advanced Mode)
* **Interactive SQL Query Editor:** Activated via the **Advanced** switch, allowing you to run SQL queries directly (`SELECT`, `COUNT`, `DISTINCT`, `WHERE`, `GROUP BY & HAVING`, `ORDER BY & LIMIT`, `INSERT`, `UPDATE`, `CREATE VIEW`, `CREATE TABLE`, `ALTER TABLE`) on the `movimenti` table, with automatic synchronization of changes back to IndexedDB and the linked `.db` file.
* **Preset Queries & CSV Export:** Quick buttons to insert ready-to-use query templates and direct export of query results to `.csv`.
* **Secondary Database Attachment (`ATTACH DATABASE` / `JOIN`):** Ability to attach a second external SQLite file (`altro_db`) to perform cross-database `JOIN` queries between two different databases.

### 6. Multi-Format Import & Export
* **SQLite (`.db`):** Export dated snapshot backups formatted as `finanze_personali_backup_yyyymmdd.db` and backward-compatible import from any `.db` / `.sqlite` file.
* **CSV (`.csv`):** Excel/Calc-compatible export (`;` delimiter with UTF-8 BOM) and smart import from CSV files with automatic detection of delimiter (`,` or `;`), headers, and date formats (`dd-mm-yyyy` or `yyyy-mm-dd`).
* **JSON (`.json`):** Full backup and quick restore of the archive.

---

## SQLite Database Structure

When exporting or syncing the `finanze_personali.db` file, the `movimenti` table uses the following relational schema:

| Column | SQLite Type | Description |
| :--- | :--- | :--- |
| `id` | `INTEGER PRIMARY KEY` | Auto-incrementing unique identifier |
| `anno` | `INTEGER` | Reference year of the transaction (e.g., `2026`) |
| `data` | `TEXT` | Date formatted in Italian style (`dd-mm-yyyy`) |
| `dataISO` | `TEXT` | Normalized ISO 8601 date (`yyyy-mm-dd`) for sorting and filtering |
| `tipo` | `TEXT` | Expense or income category (standard or custom) |
| `descrizione` | `TEXT` | Text description entered by the user |
| `importo` | `REAL` | Numeric value (`< 0` for income, `> 0` for expenses) |

---

## Installation & Usage

### Option A: Direct Local Usage (PC or Smartphone)
1. Download the `index.html` (or `finanze.html`) file into a folder on your device (e.g., `Documents/Finance/`).
2. Double-click the file to open it in your favorite browser (Chrome, Edge, Safari, Firefox).
3. *(Recommended on Desktop/Android Chrome)* Click **Create `finanze_personali.db`** (or **Open `finanze_personali.db`** if you already have one) to enable automatic syncing to a local file.

### Option B: Publishing on GitHub Pages
You can host the interface for free on GitHub Pages to access it conveniently from any device via URL:
1. Upload `index.html`, `README.md`, and `README_EN.md` to a GitHub repository.
2. Go to **Settings** → **Pages** in your repository.
3. Under **Build and deployment**, select the `main` branch and the `/ (root)` folder, then save.
4. *Privacy note:* Even when hosted on GitHub Pages, **no data is ever sent over the network**. All transactions reside exclusively in your browser's local storage and in the `.db` files saved on your device.

---

## Technologies Used

* **HTML5 & CSS3 Custom Properties** (Zero external CSS frameworks for instant startup even offline)
* **Vanilla JavaScript (ES2022+)**
* **HTML5 Canvas API** (Native high-DPI rendering for line and pie charts)
* **IndexedDB API** & **File System Access API**
* **[sql.js](https://github.com/sql-js/sql.js)** (SQLite compiled to WebAssembly for client-side `.db` file reading/writing)

---

## License

This project is distributed under the MIT license and created by **Michele C.**. You are free to modify, customize, and adapt it to your needs.

## 👤 Author & Repository

**Designed and developed by:** Michele C.

**GitHub Repository:** <https://github.com/michelecampofredano/PocketLedgerDB>

**Live Demo:** <https://michelecampofredano.github.io/PocketLedgerDB/>

**Author's Portfolio:** <https://michelecampofredano.github.io/michele.campofredano/>
