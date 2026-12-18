<p align="center">
  <img src="https://raw.githubusercontent.com/dimitrimonteiro/finanZas-frontend/main/public/finanzas_logo.svg" alt="FinanZas logo" width="140">
</p>

# FinanZas

**Personal finance management with a web dashboard and a WhatsApp bot.**
Register expenses by typing a sentence — on the web or in WhatsApp — and see
where the money went: categories, budgets with alerts, savings goals,
recurring transactions and a monthly insights summary with a safe-to-spend
figure.

The product UI is in PT-BR and amounts are in BRL (built for Brazilian users);
this hub and the module READMEs are in English.

**Live backend:** the API runs on Render at
[finanzas-backend-rmik.onrender.com](https://finanzas-backend-rmik.onrender.com)
(free tier, so the first request after idle can take a while to wake up; it
requires authentication). The frontend and the WhatsApp bot point at it by
default.

## Repositories

| Module | Repository | Stack | Role |
|---|---|---|---|
| **Frontend** | [finanZas-frontend](https://github.com/dimitrimonteiro/finanZas-frontend) | React 18, Chakra UI, Firebase Auth | Web dashboard: quick add, insights, income/expenses, goals, budgets, recurrences, reports |
| **Backend (API)** | [finanZas-backend](https://github.com/dimitrimonteiro/finanZas-backend) | Java 17, Spring Boot 3.5, PostgreSQL | REST API, business rules, WhatsApp linking codes, quick-add parsing, insights |
| **WhatsApp Bot** | [finanZas-bot-whatsapp](https://github.com/dimitrimonteiro/finanZas-bot-whatsapp) | Node.js, whatsapp-web.js | Chat interface: natural-language transactions, month summary, statement, undo |

## Features

- **Frictionless capture** — quick add in natural language on the dashboard
  (`gastei 50 no mercado`, with a parsed preview before confirming) and the
  same experience in WhatsApp; automatic category inference and
  fixed/variable detection.
- **Monthly insights** — income/expense totals, month-over-month change,
  spending by category, budget usage with ok/warning/exceeded alerts and
  "how much can I still spend this month".
- **Budgets** — monthly limit per category, alerts at 80% and 100% (web and
  WhatsApp).
- **Savings goals** — goals with deposits (aportes) and progress tracking.
- **Recurring transactions** — monthly recurrences generated automatically.
- **Reports & export** — comparisons, fixed vs. variable, savings rate, PDF
  report, JSON export from Settings and CSV export/import via the API
  (data portability).
- **Secure account linking** — the WhatsApp number is linked with a
  single-use, short-lived code generated in Settings; no user ID is pasted
  into the chat. Web auth is Firebase Auth (e-mail/password and Google); the
  API verifies the Firebase ID token, and the bot authenticates with a
  shared secret scoped to bot routes.

## Architecture

```mermaid
flowchart LR
    User([User]) -->|browser| FE[React frontend<br/>Chakra UI]
    User -->|WhatsApp chat| Bot[WhatsApp bot<br/>Node.js + whatsapp-web.js]
    FE -->|Firebase Auth<br/>e-mail/Google| FB[(Firebase Auth)]
    FE -->|REST + Bearer ID token| API[Spring Boot API<br/>Java 17]
    Bot -->|REST + X-Bot-Key + X-Whatsapp-Id| API
    API -->|verify ID token| FB
    API --> DB[(PostgreSQL)]
    API -.->|deployed on| Render[Render<br/>free tier]
```

- The **frontend** is a single-page app; an axios interceptor attaches the
  Firebase ID token only to API requests.
- The **backend** owns all business rules and persistence: income/expenses,
  goals and deposits, budgets, recurrences, WhatsApp link codes, the
  natural-language quick-add endpoint (`POST /api/lancamentos/rapido`) and
  monthly insights (`GET /api/insights/resumo`).
- The **bot** is a thin chat adapter: it parses PT-BR messages locally,
  forwards them to the API with its bot key plus the sender's WhatsApp ID,
  and replies with confirmations, budget warnings and summaries. Note that
  whatsapp-web.js is an unofficial WhatsApp Web automation library — see the
  caveat in the bot README.

## Running locally

Each module has its own README with prerequisites and environment variables,
and each repository runs CI on GitHub Actions (backend tests, frontend
build/tests, bot parser tests). In short:

1. **Backend** — PostgreSQL + Spring Boot on port `8080`
   ([finanZas-backend](https://github.com/dimitrimonteiro/finanZas-backend)).
2. **Frontend** — `npm ci && npm start` on port `3000`, pointing
   `REACT_APP_API_URL` at the backend
   ([finanZas-frontend](https://github.com/dimitrimonteiro/finanZas-frontend)).
3. **Bot** — `npm ci`, set `BOT_API_KEY` (matching the backend), `npm start`
   and scan the QR code
   ([finanZas-bot-whatsapp](https://github.com/dimitrimonteiro/finanZas-bot-whatsapp)).

## Roadmap

- Credit-card invoices and installments
- Natural-language queries in the bot ("quanto gastei com mercado?")
- Receipt photo capture (NFC-e QR code / OCR) and voice notes
- Migration from Create React App to Vite; official WhatsApp Cloud API

---

Built by [Dimitri Monteiro](https://github.com/dimitrimonteiro) — full-stack
developer (Java/Spring Boot, Angular/React, PostgreSQL), Brasília, Brazil.
