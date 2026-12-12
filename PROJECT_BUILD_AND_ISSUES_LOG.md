# SpendWise AI — Step-by-Step Build Journey, Issues Faced & Solutions

> [!NOTE]
> This document records how **SpendWise AI** was built from scratch—stage by stage—and every real technical, UX, and deployment issue encountered along the way, along with its root cause and verified fix.

---

## Part 1: Step-by-Step Project Build (From Scratch)

### Phase 1 — Environment Discovery & Core ReAct Agent Prototype
1. Checked the workspace (`Python 3.14.10`, `uv`, `ssh.exe`, zero external packages pre-installed, no local `node`/`ollama`, no API keys in env).
2. Designed a **zero-external-dependency** Python architecture inside `expense_agent/` so it starts instantly without compiler/wheel issues:
   - [db.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/db.py): SQLite persistence (`expenses`, `budgets`, `agent_runs`) + 6 initial tools (`add_expense`, `list_expenses`, `get_spending_summary`, `set_budget`, `get_budget_status`, `delete_expense`).
   - [agent.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/agent.py): ReAct tool-calling loop (`Thought -> Tool Call -> Observation -> Grounded Response`) supporting both **Google Gemini REST `functionDeclarations`** and a **Zero-Key Local Smart Agent** fallback.
   - [app.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/app.py): Multi-threaded `ThreadingHTTPServer`, `.env` loader, static file host, and REST APIs.
   - [test_agent.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/test_agent.py): Automated integration test suite.

### Phase 2 — Live Public Showcase & Mobile WhatsApp-Style PWA
1. Opened a live public tunnel for team demoing and verified endpoints via `browser` subagent.
2. Converted the UI into an installable **Progressive Web App (PWA)**:
   - Added [manifest.webmanifest](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/static/manifest.webmanifest), [sw.js](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/static/sw.js), [icon.svg](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/static/icon.svg), and pure-Python generated `icon-192.png` / `icon-512.png`.
   - Designed a WhatsApp-style dark mobile chat view with bottom navigation (`Chat`, `Dashboard`, `Trace`).

### Phase 3 — 24/7 Free Lifetime Cloud Hosting (PythonAnywhere)
1. Verified PythonAnywhere's free **Beginner** plan (`$0` forever, no credit card, `512 MB` persistent disk for `expenses.db`, monthly 1-click renewal, outbound allowlist for external APIs).
2. Built [wsgi.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/wsgi.py) (`application(environ, start_response)`), [render.yaml](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/render.yaml), [PYTHONANYWHERE_SETUP.md](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/PYTHONANYWHERE_SETUP.md), and the uploadable bundle [expense_agent_pythonanywhere.zip](file:///c:/Users/gowth/Downloads/Langchain/expense_agent_pythonanywhere.zip).

### Phase 4 — Modular Personal Finance Expansion
1. Split backend domains into `expense_agent/services/`:
   - [timezone_utils.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/services/timezone_utils.py) (`Asia/Kolkata` IST timestamps + Indian comma formatting `format_inr`).
   - [ocr.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/services/ocr.py) (JPG, PNG, and PDF receipt parsing + Gemini Vision + SHA-256 & signature duplicate detection).
   - [nlu.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/services/nlu.py) (English, Tamil Unicode, and Tanglish parser + grounded financial Q&A).
   - [analytics.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/services/analytics.py) (Income vs Expenses, 14-day & 6-month SVG data, month-end prediction, anomaly & recurring pattern detection, AI insights).
   - [reports.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/services/reports.py) (Zero-dependency PDF generator + printable HTML summary).
2. Added Income tracking, 19 default categories + custom categories, configurable meal grouping (`Breakfast/Lunch/Dinner` separate vs grouped under `Food & Dining`), Subscriptions/EMIs, Budgets (80%/100% alerts), Notifications, Excel-ready UTF-8 BOM CSV exports, JSON Backup & Restore, and Light/Dark theme.

### Phase 5 — WhatsApp-Style Unified Chat Redesign
1. Replaced the 4-tab `Add Expense` view with one unified **WhatsApp-style SpendWise AI Assistant** (`#view-chat`).
2. Built the fixed bottom composer `[ + ] [ Type a message... ] [ 📷 ] [ 🎤 ]` with auto-expanding `<textarea>` (`Enter` sends, `Shift+Enter` newline), editable voice dictation in the composer, camera/PDF uploads, Clear/History header actions, and structured chat cards (Expense, Receipt, Summary, Analytics, Budget).

### Phase 6 — Memory, Learning, Splits/IOUs, Goals & Multi-Page PDF
1. Added multi-turn clarification memory (`pending_clarification` in SQLite), pronoun follow-ups (`"Change it to 180"`, `"Delete it"`), and **Merchant Auto-Learning** (`merchant_rules` table).
2. Added **Split Expenses & IOUs** (`ious` table), **Savings Goals** (`savings_goals` table), **Multi-Page PDF pagination** (`Page X of Y`), and **IndexedDB** offline queueing (supporting offline receipt photos/PDFs).
3. Captured live snapshots of all 8 views and compiled [TEAM_WALKTHROUGH.md](file:///C:/Users/gowth/.gemini/antigravity/brain/f9490398-aace-4239-86e4-ee2a345f38a2/TEAM_WALKTHROUGH.md).

---

## Part 2: Real Issues Faced & How We Solved Them

| # | Issue Encountered | Root Cause | Solution Implemented |
| :--- | :--- | :--- | :--- |
| **1** | **Python 3.14 & Package Install Friction** | Environment ran Python `3.14.10` with zero pre-installed AI/web libraries; heavy frameworks risk wheel/build failures and slow cold starts on free hosting. | Built the entire backend and PDF/OCR/chart stack using **100% Python stdlib + vanilla HTML/CSS/SVG/JS**—zero `pip install` needed, `<100 KB` zip footprint. |
| **2** | **`"Set Transport budget to 500"` mapped to `"Overall"`** | `_infer_category` checked aliases (`cab`, `uber`) but didn't check canonical category names (`transport`) first. | Updated category inference to match all canonical category names before keyword aliases ([db.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/db.py)). |
| **3** | **Public Tunnel Throttling & Mobile SSL "Privacy Mode" Warning** | `localhost.run` rotated subdomains (`*.app.lhr.life`) mid-session and throttled free traffic by 60s, causing mobile browser SSL warnings. | Switched local tunnel to **Cloudflare Tunnel (`cloudflared`)** (`*.trycloudflare.com` trusted SSL), and added [wsgi.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/wsgi.py) + zip bundle for permanent **24/7 PythonAnywhere** hosting. |
| **4** | **PWA `manifest.webmanifest` MIME Type on Windows** | Windows `mimetypes.guess_type()` did not map `.webmanifest` to `application/manifest+json`. | Added explicit MIME overrides in `_serve_static` ([app.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/app.py)) for `.webmanifest`, `.svg`, and `.js`, verified in automated tests. |
| **5** | **Stale PWA Service Worker Cache (`"No changes happened in UI"`)** | Browser/mobile PWA kept serving old cached HTML/CSS/JS from `sw.js` `v1` even after server updates. | Added versioned asset URLs (`?v=...`), bumped `CACHE_NAME` in [sw.js](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/static/sw.js), and added one-time `controllerchange` auto-reload in [app.js](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/static/app.js). |
| **6** | **Sample Expenses Re-Appearing on Reload** | `init_db(seed=True)` auto-inserted 8 sample expenses whenever `expenses` had 0 rows—so clearing data or reloading PythonAnywhere WSGI brought back demo rows. | Changed default to `init_db(seed=False)` across [db.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/db.py), [app.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/app.py), and [wsgi.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/wsgi.py); replaced `Reset Demo` with `Clear All` (`POST /api/data/clear`). |
| **7** | **Bytes Regex `SyntaxError` in PDF Fallback** | `rb"[A-Za-z0-9₹...]"` in [services/ocr.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/services/ocr.py) failed import because Python `bytes` literals require ASCII characters. | Changed fallback regex to ASCII-safe `rb"[A-Za-z0-9Rs.,:/\-&\s]{5,}"`. |
| **8** | **Backup Restore Changed Transaction IDs (`404` on Delete)** | `restore_backup_json` omitted the `id` column during `INSERT`, causing SQLite autoincrement to assign new IDs after restore. | Preserved original `id` values during `restore_backup_json` ([db.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/db.py)) so IDs and `receipt_id` links stay intact. |
| **9** | **Floating `+` Overlap & Mobile Chat Outer Page Scrolling** | Browser verification showed the floating `+` button overlapped `➤` Send in Chat, and on `390×844` mobile `<main>` expanded to `1514px` so header/composer scrolled off-screen. | Hid `.fab-btn` inside `data-view="chat"` and locked `body[data-view="chat"]` to `100dvh; overflow: hidden;` with `flex: 1; min-height: 0;` ([styles.css](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/static/styles.css)) so only the message list scrolls. |
| **10** | **Multi-Turn Context Swallowing Follow-Up Questions** | After `"Spent 250 yesterday."` set `pending_clarification`, asking `"Which category has the highest spending?"` was misread as a clarification reply (`"Other"`). | Added `is_question_or_command` detection (`?`, digits, question/command words, word count `<= 5`) in [services/nlu.py](file:///c:/Users/gowth/Downloads/Langchain/expense_agent/services/nlu.py) so unrelated questions clear pending context cleanly; verified all **6/6 tests pass**. |
