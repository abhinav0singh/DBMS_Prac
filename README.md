# DBMS & Oracle SQL Practice Hub

A minimalist learning website for practicing Database Management Systems (DBMS) and SQL (Oracle), built for IT 2212 / IT 2254 at MIT Bengaluru.

## Features

- **Theory (Chapters 1–5)** — DBMS intro, data models, ER model, relational model, SQL basics
- **SQL Practice** — DDL, DML, Joins, Constraints, Aggregate functions with examples
- **Lab Exercises** — 5 labs from the official IT 2254 lab manual with schemas and queries
- **SQL Playground** — Live browser-based SQL editor using SQLite WebAssembly (sql.js)
- **Cheat Sheet** — Quick reference for SQL syntax, functions, and exam questions

## File Structure

```
/dbms-learning-site
├── index.html                  ← Home page
├── README.md
│
├── /theory
│   ├── chapter1.html           ← Introduction to DBMS
│   ├── chapter2.html           ← Data Models
│   ├── chapter3.html           ← ER Model
│   ├── chapter4.html           ← Relational Model
│   └── chapter5.html           ← Introduction to SQL
│
├── /practice
│   └── sql-practice.html       ← SQL Topics & Examples
│
├── /labs
│   └── lab-exercises.html      ← Lab 1–5 from manual
│
├── /playground
│   └── sql-playground.html     ← Live SQL (sql.js)
│
├── /revision
│   └── cheat-sheet.html        ← SQL & DBMS Cheat Sheet
│
├── /css
│   └── styles.css              ← All styles
│
└── /js
    └── script.js               ← Navigation, copy buttons, collapsibles
```

## Running Locally

### Option 1: Simple HTTP Server (Python)
```bash
cd dbms-learning-site
python3 -m http.server 8080
# Open: http://localhost:8080
```

### Option 2: Node.js
```bash
cd dbms-learning-site
npx serve .
# Open: http://localhost:3000
```

### Option 3: VS Code
Install the **Live Server** extension, right-click `index.html` → "Open with Live Server".

> ⚠️ The SQL Playground loads sql.js from a CDN. You need an internet connection, or host the sql.js files locally (see below).

## Hosting sql.js Locally (Offline Support)

If you want the playground to work offline:

1. Download sql.js files:
   - https://cdnjs.cloudflare.com/ajax/libs/sql.js/1.10.2/sql-wasm.js
   - https://cdnjs.cloudflare.com/ajax/libs/sql.js/1.10.2/sql-wasm.wasm

2. Place them in `/playground/`

3. Update `sql-playground.html` — replace the CDN script tag:
```html
<script src="https://cdnjs.cloudflare.com/ajax/libs/sql.js/1.10.2/sql-wasm.js"></script>
```
with:
```html
<script src="sql-wasm.js"></script>
```

4. Update `locateFile`:
```js
SQL = await initSqlJs({
  locateFile: file => `./${file}`
});
```

## Deploying to GitHub Pages

1. Create a new GitHub repository
2. Upload all files maintaining the folder structure
3. Go to **Settings → Pages**
4. Set Source to `main` branch, `/ (root)` folder
5. Click Save — your site will be at `https://yourusername.github.io/repo-name/`

### Using GitHub CLI
```bash
git init
git add .
git commit -m "Initial commit - DBMS Learning Hub"
git branch -M main
git remote add origin https://github.com/yourusername/dbms-learning-hub.git
git push -u origin main
# Then enable Pages in repository Settings
```

## Technologies Used

- **HTML5** — Semantic markup
- **CSS3** — Custom properties, Grid, Flexbox
- **Vanilla JavaScript** — No frameworks
- **sql.js** — SQLite compiled to WebAssembly for the playground
- **IBM Plex Sans + Mono** — Typography via Google Fonts

## Content Sources

- **Theory (Ch. 1–5)** — Based on standard DBMS curriculum (Silberschatz, Korth & Sudarshan)
- **Lab Exercises** — IT 2254 Database Systems Lab Manual, MIT Bengaluru (2024–25)
