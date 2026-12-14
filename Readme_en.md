# Personal Finances — Local Dashboard & SQLite Database

**Single-file** web application (HTML5, CSS3, Vanilla JavaScript) designed to track, analyze, and manage your personal finances completely **locally and privately**, with no need for backend servers, cloud accounts, or installations.

It runs directly in the browser on both **Desktop** (console layout with fixed sidebar and bento grid) and **Smartphone** (responsive interface optimized for quick entry).

**Try it live now:** <https://michelecampofredano.github.io/PocketLedgerDB/> <br>

---

## Key Features

### 1. Local-First Architecture & Dual Persistence
* **Built-in IndexedDB:** Every transaction is saved instantaneously in the browser's local memory (`FinanzePersonaliLocalV4`), ensuring persistence even offline or when closing the tab.
* **Direct SQLite file link (`finanze_personali.db`):** On browsers that support the *File System Access API* (Chrome, Edge, Brave on Desktop and Android), you can link or directly create a `finanze_personali.db` file in your local folder. Every addition, edit, or deletion automatically updates the `.db` file on disk in real time.
* **WebAssembly SQLite engine (`sql.js`):** Loaded asynchronously and non-blockingly to read and export true relational binary `.db` databases that can also be queried with Python (`sqlite3`, `pandas`), R, or *DB Browser for SQLite*.

### 2. Accounting Logic and Quick Entry
* **Sign convention:**
  * **Negative amounts (`< 0`):** accounted for and displayed in green as **Income** (e.g., `-1850` for salary).
  * **Positive amounts (`> 0`):** accounted for and displayed in red as **Expenses** (e.g., `45,50` for groceries).
  * **Net Balance:** calculated automatically as $\text{Income} - \text{Expenses}$.
* **Smart pre-filling:** On open and after every save, the form automatically sets the **current year**, **today's date** (freely editable), and **`spesa`** (groceries/expense) as the default type.
* **Quick `+/−` button:** Lets you easily flip the sign of the amount on smartphones even when the numeric keypad hides the `-` key.
* **Standard + Custom categories:** Includes *spesa* (groceries), *affitto* (rent), *ristorante* (restaurant), *mezzi di trasporto* (transport), *stipendio* (salary), *rendimenti investimenti* (investment returns), *rimborsi vari* (misc. reimbursements), and the **`altre spese`** (other expenses) option, which unlocks a free-text field to create new custom categories.

### 3. Exclusive Tab Navigation and Theme
* **Dedicated tabs:**
  1. **New / Edit** *(default home screen)*
  2. **Overview** *(net balance with sparkline, category donut chart, latest entries, and 4 KPIs)*
  3. **Transactions** *(sortable table across all columns, global search, filters by flow/category/year, multi-select with floating bar for editing and deleting)*
  4. **Chart & Average** *(interactive visual analysis)*
  5. **Database & Export** *(`.db`, `.csv`, and `.json` file management)*
  6. **Show All** *(toggle to view all sections at once)*
* **Dark / Light Mode:** Default Dark Navy theme with instant switch to Light mode.

### 4. Interactive Chart Analysis
* **Multi-Series Line Chart:** Displays the trend over time for **Income** (green), **Expenses** (red), and the **Average Line** (light-blue dashed line).
* **Pie Chart (Income vs. Expenses):** Shows the percentage and euro breakdown of totals for the filtered period.
* **Combinable filters:**
  * Time filter: *All data*, *By Year*, *Single date*, or *Range (From - To)*.
  * Multi-select filter on the **Type** column via interactive chips (active on all categories by default).

### 5. Multi-Format Import and Export
* **SQLite (`.db`):** Export dated snapshot backups formatted as `finanze_personali_backup_aaaammgg.db` and backward-compatible import from any `.db` / `.sqlite` file.
* **CSV (`.csv`):** Excel/Calc-compatible export (`;` separator with UTF-8 BOM) and smart CSV import with automatic detection of separator (`,` or `;`), headers, and date formats (`gg-mm-aaaa` or `aaaa-mm-gg`).
* **JSON (`.json`):** Full backup and quick restore of the archive.

---

## SQLite Database Structure

When the `finanze_personali.db` file is exported or synced, the `movimenti` table uses the following relational schema:

| Column | SQLite Type | Description |
| :--- | :--- | :--- |
| `id` | `INTEGER PRIMARY KEY` | Unique auto-incrementing identifier |
| `anno` | `INTEGER` | Reference year of the transaction (e.g., `2026`) |
| `data` | `TEXT` | Date formatted in Italian style (`gg-mm-aaaa`) |
| `dataISO` | `TEXT` | Normalized ISO 8601 date (`aaaa-mm-gg`) for sorting and filtering |
| `tipo` | `TEXT` | Expense or income category (standard or custom) |
| `descrizione` | `TEXT` | Text description entered by the user |
| `importo` | `REAL` | Numeric value (`< 0` for income, `> 0` for expenses) |

---

## Installation and Usage

### Option A: Direct Local Use (PC or Smartphone)
1. Download the `finanze.html` file into a folder on your device (e.g., `Documents/Finanze/`).
2. Double-click `finanze.html` to open it with your preferred browser (Chrome, Edge, Safari, Firefox).
3. *(Recommended on Desktop/Android Chrome)* Click **Crea `finanze_personali.db`** (or **Apri `finanze_personali.db`** if you already have one) to enable automatic sync to a local file.

### Option B: Publishing on GitHub Pages
You can host the interface for free on GitHub Pages to reach it conveniently from any device via URL:
1. Upload `finanze.html` (optionally renaming it to `index.html`) and this `README.md` to a GitHub repository.
2. Go to **Settings** → **Pages** in your repository.
3. Under **Build and deployment**, select the `main` branch and the `/ (root)` folder, then save.
4. *Privacy note:* Even when hosted on GitHub Pages, **no data is ever sent over the network**. All transactions reside exclusively in your browser's local memory and in the `.db` files saved on your device.

---

## Technologies Used

* **HTML5 & CSS3 Custom Properties** (Zero external CSS frameworks for instant startup even offline)
* **Vanilla JavaScript (ES2022+)**
* **HTML5 Canvas API** (Native high-DPI rendering for line and pie charts)
* **IndexedDB API** & **File System Access API**
* **[sql.js](https://github.com/sql-js/sql.js)** (SQLite compiled to WebAssembly for client-side `.db` file reading/writing)

---

## License

This project is distributed under the **Michele C.** license. You are free to modify, customize, and adapt it to your needs.

## 👤 Author and Repository

**Conceived and developed by:** Michele C.

**GitHub Repository:** <https://github.com/michelecampofredano/PocketLedgerDB>

**Live Demo:** <https://michelecampofredano.github.io/PocketLedgerDB/>

**Author's Portfolio:** <https://michelecampofredano.github.io/michele.campofredano/>
