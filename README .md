# FinFlow — Finance Dashboard

A clean, interactive, single-file finance dashboard built with vanilla HTML, CSS, and JavaScript + Chart.js.

---

## 🚀 Setup

No build tools or dependencies needed.

```bash
# Option 1 — Just open the file
open index.html

# Option 2 — Serve locally (avoids CORS on some browsers)
npx serve .
# or
python3 -m http.server 8080
```

Then open `http://localhost:8080` in your browser.

---

## ✨ Features

### Dashboard Overview
- **4 Summary Cards**: Total Balance, Income, Expenses, Net Savings — with % delta vs previous month
- **Balance Trend Chart**: Bar + line combo chart showing Income, Expenses, and running Balance over 1M / 3M / 6M views
- **Spending Donut Chart**: Category breakdown for current month with live legend
- **Recent Transactions**: Quick-view of latest 5 transactions

### Transactions Section
- Full paginated table (10 per page)
- **Search** by description or category
- **Filter** by type (Income / Expense) and category
- **Sort** by date (newest/oldest) or amount (high/low)
- **Edit** and **Delete** actions (Admin only)
- **Export CSV** of filtered results

### Role-Based UI
- Toggle between **Admin** and **Viewer** in the sidebar
- **Admin**: Can add, edit, delete transactions; sees all action buttons
- **Viewer**: Read-only; action buttons hidden; toast shown on restricted action

### Insights Section
- Highest spending category with % share
- Month-over-month expense change (with contextual message)
- Savings rate with health indicator
- Income source count
- Monthly comparison table (Income / Expenses / Net)
- All-time category expense bars

### State Management
- All state stored in a single `state` object
- Transactions array is the single source of truth
- Filters derived on demand — no duplication
- **localStorage** persistence for transactions, theme, and role across sessions

---

## 🎨 Design Decisions

- **Dark/Light mode** toggle — defaults to dark; persists in localStorage
- **Responsive**: 3-column grid on desktop, 2-col on tablet, 1-col on mobile
- **Sidebar collapses** to a hamburger menu on small screens
- **Toast notifications** for all user actions
- **Empty states** handled gracefully throughout
- Color-coded categories consistent across all charts and tables
- Typography: **Syne** (display) + **DM Sans** (body) for a distinctive financial feel

---

## 📦 Tech Stack

| Tool | Purpose |
|------|---------|
| Vanilla JS | All logic, state, DOM |
| Chart.js 4 | Line/bar + doughnut charts |
| Google Fonts | Syne + DM Sans |
| localStorage | Data persistence |

No framework, no bundler, no backend.

---

## 📁 File Structure

```
finance-dashboard/
└── index.html   ← entire app (HTML + CSS + JS, ~700 lines)
```

---

## 🔖 Sample Data

Includes 40 pre-seeded transactions across 6 months (Nov 2025 – Mar 2026) covering categories: Salary, Freelance, Food, Transport, Bills, Shopping, Entertainment, Healthcare, Investment.

---

## 📋 Assumptions

- "Current month" is determined by the system clock
- Balance is cumulative across all transactions
- Savings Rate = (Income − Expenses) / Income × 100
- Role switching is frontend-only (no auth)
