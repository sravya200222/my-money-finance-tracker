# My Money — Personal Finance Tracker

A browser-only personal finance workspace built with HTML, CSS and vanilla JavaScript. It uses Chart.js, PapaParse and jsPDF from public CDNs and is suitable for GitHub Pages.

## Run locally
1. Download and extract the project.
2. Open `index.html` in a modern browser. If your browser restricts local file behaviour, run a static server from this folder:
   - Python: `python -m http.server 8000`
   - Visit `http://localhost:8000`
3. On first visit choose fictional demo data, a clean workspace, or import a CSV statement.

Internet access is needed for the CDN libraries (Chart.js, PapaParse, jsPDF). Core manual tracking, calculations, local Q&A and localStorage do not require an AI API key.

## GitHub Pages
1. Create a GitHub repository and upload `index.html`, `styles.css`, `app.js`, `README.md`, `sample-transactions.csv`, and `tests/`.
2. In repository **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
3. Wait for the Pages deployment and open the published URL. No build step or credentials are required.

## Features
- Income, expenses and transfers; transfers are excluded from income/expense/savings calculations.
- Date-period dashboard, interactive monthly chart and category breakdown.
- Transaction create/edit/delete, search and filters.
- CSV import with column mapping, debit/credit handling, validation, duplicate checks and pre-import review.
- CSV export, JSON backup/restore, monthly TXT/PDF reports.
- Category budgets, category trends, recurring-payment heuristics and unusual-spending flags.
- Local financial Q&A; optional OpenAI, xAI and Gemini direct browser integrations.
- Five themes and editable currency, country, accounts and categories.

## CSV import notes
Map date and description, then either debit/credit columns or a signed amount column. Dates in ISO `YYYY-MM-DD`, `YYYY/MM/DD`, `DD/MM/YYYY` and `DD-MM-YYYY` formats are supported. Amounts must be positive after debit/credit interpretation. Ambiguous statement types are treated as expenses by default; review imported rows and reclassify where needed. Potential duplicates use date + amount + lowercased description. Balance and reference values are not treated as transaction amounts.

## Privacy and limitations
- Records and preferences live in this browser's `localStorage`; they are not encrypted and do not sync across devices.
- There is no bank connection, real authentication, secure multi-user database or server-side backup.
- JSON backups are unencrypted; keep them private.
- API keys for optional direct AI calls are kept only in in-memory JavaScript variables for the active tab and are not saved in localStorage. Direct browser calls expose the key to the active browser environment and provider endpoints. Provider charges and provider privacy policies apply.
- When optional AI is enabled, the app sends only the question plus aggregate income, expenses, net cash flow, savings rate, category totals and budget summaries. It does not send raw transaction rows or merchant names. For stronger credential protection, build a separately hosted authenticated backend/proxy.
- AI integrations depend on provider CORS support, model availability and current provider API requirements. Local Q&A remains available if remote calls fail.
- Recurring and unusual-spending features are heuristics, not confirmed subscriptions, fraud detection or proof of wrongdoing.
- Credit-card transactions should be entered as purchases; paying the card from a bank account should be represented as a transfer to avoid counting the same spending twice.

## Defaults
India / INR, Sage theme, salary income, Bank account / UPI / Cash / Credit card accounts and example budgets. The four initial budgets are illustrative suggestions and can be edited or removed in Budgets and Settings.

## Reference behaviour
The supplied reference repository was reviewed at `aman482006-beep/AI-Personal-Finance-Manager`. Its README and `app.js` describe a local-first Moneta dashboard with CSV mapping, rule-based categorisation, transfer-aware totals, budgets, recurring-payment heuristics, unusual-spend flags, local Q&A and optional aggregate-only AI requests. This implementation follows those core behaviours while applying the requested INR defaults and multi-account setup. It intentionally stays in the requested vanilla-JS/static-GitHub-Pages architecture rather than reproducing the reference's implementation line-for-line.

## Automated checks
Run `node --test tests/*.test.js` from the project directory. These tests cover the financial formula and key application/privacy invariants. They are not a substitute for exercising the UI in your target browser; the checklist in `tests/README.md` covers those manual acceptance checks.
