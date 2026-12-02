# nexus-finance

Personal finance and expense tracker with a FastAPI backend and a React frontend. It tracks expenses, groceries and habits, with a built-in list of common Bangladeshi daily-life items.

## What it does

- Expenses: create and list expenses (`POST /expenses/`, `GET /expenses/`).
- Groceries: log grocery purchases, which are also recorded as expenses (`POST /groceries/`).
- Habits: track habits with streaks, including a "No Spend Day" habit that blocks new expenses while active (`POST /habits/toggle/{habit_id}`).
- Dashboard stats: total expenses, grocery total and active habit count (`GET /stats/`).
- Common items: a preset list of Bangladeshi daily-life products and bills (`GET /products/`).

## Tech stack

- Backend: Python, FastAPI, SQLModel, SQLite (`nexus_finance.db`)
- Frontend: React 18, Vite, Tailwind CSS, Chart.js, PWA support (`vite-plugin-pwa`)

## Structure

```
nexus-finance/
├── backend/
│   ├── main.py           # FastAPI app: Expense, Grocery and Habit models + API
│   └── requirements.txt
└── frontend/
    ├── package.json      # scripts: dev, build, preview
    └── src/              # React app (App.jsx, components)
```

## How to run

Backend (from `backend/`):

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

Frontend (from `frontend/`):

```bash
npm install
npm run dev
```

Build the frontend for production with `npm run build` (preview with `npm run preview`).
