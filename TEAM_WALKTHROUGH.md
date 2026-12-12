# SpendWise AI — End-to-End Team Walkthrough & Technical Documentation

> [!NOTE]
> **SpendWise AI** is a zero-dependency, mobile-first Personal Finance & Daily Expense AI Agent built with **Python 3 + SQLite + Progressive Web App (PWA)**, supporting dual inference engines (**Google Gemini Live + Vision** and a **Zero-Key English/Tamil/Tanglish NLU Engine**).

---

## 1. Executive Summary & Live Demo Script

SpendWise AI eliminates manual spreadsheet friction by letting users **type**, **speak**, or **upload a bill (JPG/PNG/PDF)** in a single WhatsApp-style chat interface—automatically classifying transactions, checking budgets, learning merchant preferences, splitting shared bills, tracking savings goals, and generating Excel-compatible CSVs & multi-page PDF reports.

### 5-Minute Live Team Demo Flow
1. **Start on Dashboard (`Dashboard`):** Show the 5 Financial Overview KPIs (Income, Expenses, Balance, Savings, Budget Remaining), 14-day trend SVG, Category Donut, and Smart AI Insights.
2. **Switch to WhatsApp Chat (`Add Expense (Chat)`):**
   - Type **`Breakfast 16`** → show instant confirmation card (`Category: Breakfast`, `Amount: ₹16`).
   - Type **`Spent 250 yesterday.`** → show smart clarification prompt → reply **`Groceries`** → show multi-turn context resolution.
   - Type **`Dinner 1200 split with Ravi and Karthik`** → show 3-way split (`₹400` your expense + `₹800` IOUs tracked).
   - Type **`Create goal Laptop 60000`** then **`Save 5000 for Laptop`** → show live Savings Goal progress card.
   - Test Tanglish/Tamil: **`Kaalai tiffin 60`** or **`காலை டிபன் 50`**.
   - Click **`🎤 Voice`** to demonstrate editable speech-to-text, or **`📷 Camera`** to upload a JPG/PNG/PDF bill.
3. **Show Learning (`Settings` & `Transactions`):** Edit any transaction's category to demonstrate automatic **Merchant Rule Learning**, then show how future entries classify automatically.
4. **Show Reports (`Reports & Backup`):** Download **Monthly CSV**, **Multi-Page Monthly PDF**, **Printable Summary**, or **JSON Backup**.

---

## 2. System Architecture

```mermaid
flowchart TD
    UI["Mobile PWA / Desktop Web UI<br/>(index.html, styles.css, app.js, sw.js + IndexedDB)"]
    HTTP["HTTP / WSGI Layer<br/>(app.py / wsgi.py)"]
    AGENT["ReAct AI Agent (agent.py)<br/>22 Registered Tools"]
    GEMINI["Google Gemini Live + Vision<br/>(Optional GEMINI_API_KEY)"]
    NLU["Multilingual Local NLU<br/>(services/nlu.py: EN / Tamil / Tanglish)"]
    OCR["OCR & Duplicate Guard<br/>(services/ocr.py: JPG/PNG/PDF + SHA-256)"]
    ANA["Analytics & Insights<br/>(services/analytics.py)"]
    REP["Reports Engine<br/>(services/reports.py: CSV + Multi-Page PDF)"]
    DB["SQLite 3 (db.py -> expenses.db)<br/>Asia/Kolkata (IST) Timestamps"]

    UI -->|"REST JSON / CSV / PDF"| HTTP
    HTTP --> AGENT
    HTTP --> OCR
    HTTP --> ANA
    HTTP --> REP
    AGENT --> GEMINI
    AGENT --> NLU
    AGENT --> DB
    OCR --> DB
    ANA --> DB
    REP --> DB
```

---

## 3. Codebase & Module Breakdown

| File | Responsibility |
| :--- | :--- |
| [app.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/app.py) | Multi-threaded `ThreadingHTTPServer`, `.env` loader, static PWA host (with explicit `.webmanifest`/`.svg`/`.js` MIME types), and REST API router. |
| [wsgi.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/wsgi.py) | Standard WSGI bridge (`application`) supporting `GET`, `POST`, `PATCH`, and `DELETE` for PythonAnywhere and Gunicorn. |
| [agent.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/agent.py) | ReAct tool-calling orchestrator (`run_agent_turn`), Gemini native `functionDeclarations` loop, receipt chat handler, and 22-tool registry. |
| [db.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/db.py) | SQLite schema, non-destructive `ALTER TABLE` auto-migrations, CRUD tools, learned merchant rules, IOUs, savings goals, notifications, and JSON backup/restore. |
| [services/timezone_utils.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/services/timezone_utils.py) | `Asia/Kolkata` (`IST`) date/time resolution and Indian comma currency formatting (`format_inr`). |
| [services/ocr.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/services/ocr.py) | JPG, PNG, and PDF receipt scanner (Gemini Vision + pure-Python `FlateDecode` PDF/PNG parser) with SHA-256 & signature duplicate detection. |
| [services/nlu.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/services/nlu.py) | Multilingual English/Tamil/Tanglish parser, multi-turn clarification memory, pronoun edit/delete references, split/goal/report intent handlers. |
| [services/analytics.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/services/analytics.py) | Financial overview, 14-day & 6-month trends, month-end prediction, anomaly detection (`>= 2.2x` avg), recurring pattern detection, and AI insights. |
| [services/reports.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/services/reports.py) | Pure-Python multi-page `%PDF-1.4` generator (`Page X of Y`) and printable HTML summary. |
| [static/](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/static/index.html) | Mobile-first Light/Dark PWA (`index.html`, `styles.css`, `app.js`, `sw.js`, `manifest.webmanifest`) with IndexedDB offline queue & auto-sync. |

---

## 4. Database Schema (`expenses.db`)

| Table | Purpose |
| :--- | :--- |
| `expenses` | Persistent expense ledger (`tx_uid`, `amount`, `category`, `description`, `expense_date`, `expense_time`, `payment_method`, `merchant`, `gst_amount`, `items_json`, `notes`, `input_source`, `receipt_id`). |
| `incomes` | Income entries (`Monthly Salary`, `Freelance Income`, `Business Income`, `Other Income`). |
| `budgets` | Monthly spending caps per category or `Overall` (triggers 80% warning and 100% alert). |
| `recurring_bills` | Scheduled Subscriptions, EMIs, Rent, and Utility Bills (`monthly` / `weekly`, auto-logged when due without duplicates). |
| `custom_categories` | User-created categories alongside the 19 built-in categories. |
| `merchant_rules` | Auto-learned and user-taught `keyword → category` classification rules. |
| `ious` | Shared/split expense receivables (`person_name`, `amount`, `direction`, `status`: `open`/`settled`). |
| `savings_goals` | Goal buckets (`name`, `target_amount`, `saved_amount`, `deadline`). |
| `receipts` | Receipt history with `file_hash` (SHA-256), preview thumbnail, extracted items/GST/total, and confidence status. |
| `notifications` | Budget alerts, daily/weekly target alerts, high-spend anomaly alerts, and duplicate warnings. |
| `app_settings` | Persistent configuration (`group_meal_categories`, `daily_target`, `weekly_limit`, `notifications_enabled`, `pending_clarification`). |
| `agent_runs` | Audit log of every AI conversation turn (`engine_mode`, `trace_json`, `duration_ms`). |

---

## 5. REST API Reference

| Method & Path | Description |
| :--- | :--- |
| `GET /api/health` | Server health, `Asia/Kolkata` today date, and `.env` Gemini key status (boolean only; key never exposed). |
| `GET /api/dashboard` | Full snapshot supporting `?q=`, `category`, `payment_method`, `start_date`, `end_date`, `sort_by`. |
| `POST /api/chat` | Unified AI chat turn supporting text, voice-edited input, and optional `image_base64` / PDF receipt. |
| `POST /api/receipts/scan` | Single or multi-file JPG/PNG/PDF OCR scan with duplicate detection. |
| `POST /api/expenses` · `PATCH /api/expenses/<id>` · `DELETE /api/expenses/<id>` | Create (with 409 duplicate check), edit (with merchant auto-learning), and delete transactions. |
| `POST /api/incomes` · `DELETE /api/incomes/<id>` | Manage income records. |
| `POST /api/budgets` | Set category or `Overall` monthly budgets. |
| `POST /api/recurring` · `POST /api/recurring/process` · `DELETE /api/recurring/<id>` | Manage and auto-process due subscriptions, rent, and EMIs. |
| `POST /api/ious` · `POST /api/ious/<id>/settle` | Split bills and settle open IOUs. |
| `POST /api/goals` · `POST /api/goals/<id>/contribute` · `DELETE /api/goals/<id>` | Create, contribute to, and delete savings goals. |
| `POST /api/categories` · `POST /api/rules` · `DELETE /api/rules/<keyword>` | Custom categories and learned merchant rules. |
| `POST /api/settings` · `POST /api/notifications/read` | Update preferences and mark alerts read. |
| `GET /api/expenses/export.csv` | Excel-compatible UTF-8 BOM CSV (`Daily`, `Weekly`, `Monthly`, `Yearly`, `Custom`, `Category`). |
| `GET /api/reports/monthly.pdf` · `GET /api/reports/print` | Multi-page Monthly PDF download and printable HTML summary. |
| `GET /api/backup` · `POST /api/restore` · `POST /api/data/clear` | Full JSON backup download, restore, and clean wipe (`0` rows; no random auto-seeding). |

---

## 6. Environment Variables, Running & Mobile Hosting

### `.env` Configuration (Optional)
```env
GEMINI_API_KEY=
GEMINI_MODEL=gemini-2.5-flash
PORT=8090
HOST=0.0.0.0
```
- **Local Run:** `python expense_agent/app.py` → open `http://127.0.0.1:8090`
- **24/7 Free Mobile Hosting (PythonAnywhere):** Upload [expense_agent_pythonanywhere.zip](file:///c:/Users/gowth/Downloads/Langchain/expense_agent_pythonanywhere.zip), unzip into `~/expense_agent`, point WSGI to `wsgi.application`, click **Reload**, and tap **Add to Home Screen** on your phone.

---

## 7. Automated QA Test Report

Ran `python -m unittest discover -s expense_agent -p "test_*.py" -v` — **6/6 tests passed**:

| Test Case | Coverage Verified | Result |
| :--- | :--- | :--- |
| `test_01_clean_startup_and_no_random_reload_data` | `0` rows on fresh init and across server reloads (`seed=False`). | **PASS** |
| `test_02_text_voice_tamil_tanglish_and_clarification` | `Breakfast 16`, `Dinner 120 rupees`, `Petrol 500`, `Kaalai tiffin 60`, `காலை டிபன் 50`, ambiguous input clarification, monthly report, Q&A, undo. | **PASS** |
| `test_03_receipt_pdf_scan_and_duplicate_detection` | PDF extraction (`ABC Restaurant`, GST `₹16`, Total `₹196`) and duplicate bill flagging. | **PASS** |
| `test_04_income_budgets_grouping_crud_csv_pdf_backup_restore` | Income, 80% budget warning, meal grouping, `409` duplicate guard, `PATCH`, 10-column CSV, PDF, print HTML, JSON backup/restore, `DELETE`. | **PASS** |
| `test_05_wsgi_and_pwa_assets` | WSGI bridge (`Asia/Kolkata` health) and `/manifest.webmanifest` MIME (`application/manifest+json`). | **PASS** |
| `test_06_memory_merchant_learning_splits_goals_and_multipage_pdf` | Multi-turn clarification, pronoun edit + auto-learned `Murugan Shop → Groceries`, explicit `Zoho Books` rule, 3-way split + settle, savings goals, and 2-page PDF (`Page 2 of 2`). | **PASS** |

---

## 8. Page-by-Page Visual Walkthrough (Live Snapshots)

### Page 1 — Financial Overview Dashboard
Displays monthly Income, Expenses, Available Balance, Savings %, Budget Remaining, Today/Week/Month/Year totals, 14-day Daily Trend SVG, Category Donut, Smart AI Insights, and Recent Transactions.
![SpendWise AI Financial Overview Dashboard](C:/Users/gowth/.gemini/antigravity/brain/f9490398-aace-4239-86e4-ee2a345f38a2/screenshots/01_dashboard.png)

### Page 2 — Transaction Management
Full search, category/payment/date-range filters, sorting, `↩ Undo Last`, and inline Edit (`✎`) / Delete (`✕`) controls showing each transaction's input source (`text`, `voice`, `receipt`, `split`, `manual`, `recurring`).
![SpendWise AI Transaction Management](C:/Users/gowth/.gemini/antigravity/brain/f9490398-aace-4239-86e4-ee2a345f38a2/screenshots/02_transactions.png)

### Page 3 — WhatsApp-Style Add Expense & AI Chat (Desktop)
Unified conversational entry with `[ + ]`, expandable composer (`Enter` sends, `Shift+Enter` new line), `[ 📷 ]` Camera/PDF OCR, `[ 🎤 ]` editable Voice input, History drawer, and structured Expense, Split/IOU, and Savings Goal cards.
![SpendWise AI WhatsApp Chat Desktop](C:/Users/gowth/.gemini/antigravity/brain/f9490398-aace-4239-86e4-ee2a345f38a2/screenshots/03_chat_desktop.png)

### Page 4 — Mobile WhatsApp PWA Mode (`390×844`)
Mobile-first standalone PWA layout with locked top assistant header, independently scrolling chat wallpaper, structured confirmation card, fixed bottom composer, and bottom tab bar.
![SpendWise AI WhatsApp Chat Mobile PWA](C:/Users/gowth/.gemini/antigravity/brain/f9490398-aace-4239-86e4-ee2a345f38a2/screenshots/04_chat_mobile_pwa.png)

### Page 5 — Budgets, Income, Subscriptions, Savings Goals & Split IOUs
Manage Income sources, category/overall budgets, daily/weekly targets, recurring bills/EMIs, Savings Goals progress bars, and Split Expense IOUs with 1-click **Settle**.
![SpendWise AI Budgets, Goals and Split IOUs](C:/Users/gowth/.gemini/antigravity/brain/f9490398-aace-4239-86e4-ee2a345f38a2/screenshots/05_budgets_income_goals_ious.png)

### Page 6 — Visual Analytics & Predictions
6-month Income vs Expenses comparison SVG chart, Category Donut, Multi-Wallet breakdown, Spending Anomalies, and Auto-Detected Recurring patterns.
![SpendWise AI Visual Analytics](C:/Users/gowth/.gemini/antigravity/brain/f9490398-aace-4239-86e4-ee2a345f38a2/screenshots/06_analytics.png)

### Page 7 — Reports, Receipt History & Backup
Excel-compatible Daily/Weekly/Monthly/Yearly/Custom CSV downloads, Multi-Page Monthly PDF, Printable Summary, Receipt History gallery, and JSON Backup/Restore.
![SpendWise AI Reports and Backup](C:/Users/gowth/.gemini/antigravity/brain/f9490398-aace-4239-86e4-ee2a345f38a2/screenshots/07_reports_backup.png)

### Page 8 — Settings, Learned Merchant Rules & AI Engine
Configure meal category grouping, notifications, custom categories, Learned Merchant Rules (`swiggy → Food & Dining`), optional session Gemini key, and data reset controls.
![SpendWise AI Settings and Learned Rules](C:/Users/gowth/.gemini/antigravity/brain/f9490398-aace-4239-86e4-ee2a345f38a2/screenshots/08_settings.png)
