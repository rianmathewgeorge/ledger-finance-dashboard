# Ledger — Finance Dashboard

A clean, interactive personal finance dashboard built with vanilla HTML, CSS, and JavaScript. Zero dependencies. Zero build step. Open and go.

**[Live Demo]** → Open `finance-dashboard.html` in any modern browser.

---

## Setup Instructions

```bash
# No installation required. Just clone/download and open:
open finance-dashboard.html
# or drag the file into any browser window
```

Alternatively, serve it locally:

```bash
npx serve .
# then visit http://localhost:3000
```

---

## Overview & Approach

### Design Philosophy
The dashboard adopts a **refined dark-mode editorial** aesthetic — dense information presented with typographic precision. Inspired by Bloomberg Terminal's information density but with modern fintech polish (think Revolut, Linear). The goal: every pixel earns its place.

Key aesthetic choices:
- **DM Mono** (monospace) for all financial figures — visually separates data from labels
- **Syne** (display) for headings — characterful without being distracting
- **Amber/gold accent** (`#f0a84a`) against dark charcoal — high contrast, financially appropriate
- Micro-interactions: hover states on every table row, card border lifts, bar tooltips

### Architecture
This is a single-file application — intentional for this context. All state lives in a plain JS object, persisted to `localStorage`. A real implementation would lift this into React Context or Zustand, but the patterns are identical.

```
finance-dashboard.html
├── CSS (CSS custom properties for theming, responsive breakpoints)
├── Seed Data (36 transactions across 6 months)
├── State (transactions array, role, theme)
└── Render functions (pure: data → DOM)
```

---

## Features

### 1. Dashboard Overview
- **4 Summary Cards**: Total Balance, Total Income, Total Expenses, Transaction Count
- **Bar Chart**: Side-by-side income vs expense visualization for the last 6 months (pure CSS + JS, no library)
- **Donut Chart**: SVG-drawn spending breakdown by category, with percentage labels
- **Recent Activity**: Last 5 transactions inline on the overview page

### 2. Transactions Section
- Full sortable transaction table (Date ↑↓, Amount ↑↓)
- **Search**: Live filter by description or category name
- **Filter by Type**: Income / Expense / All
- **Filter by Category**: Dropdown of all 9 categories
- Date, description, category badge, type chip, and formatted amount columns

### 3. Role-Based UI (RBAC)
Roles are toggled via the sidebar dropdown and persisted in `localStorage`.

| Feature | Viewer | Admin |
|---|---|---|
| View all data | ✅ | ✅ |
| Add transactions | ❌ | ✅ |
| Delete transactions | ❌ | ✅ |
| Export CSV | ✅ | ✅ |

- **Viewer**: Full read access, no mutation controls shown
- **Admin**: "Add Transaction" panel appears above the table; Delete buttons appear per row
- Attempting to call write operations as Viewer shows a toast error — UI and logic both enforce the role

### 4. Insights Section
- **Top Spending Category** — highest cumulative category with % of total
- **Savings Rate** — (Income − Expenses) / Income × 100, with contextual feedback
- **Average Monthly Expense** — across active months in the dataset
- **Month-over-Month Change** — last month vs previous month expenses (%)
- **Monthly Breakdown Table** — 6-month view with animated savings rate progress bars
- **Category Spend Bars** — all categories ranked with animated fill bars

### 5. State Management
All state is managed via plain JS module scope with explicit save/load:
- `transactions[]` — source of truth for all financial data
- `role` — drives UI branching throughout all render functions
- `themeIsDark` — drives CSS custom property swap on `<html>`
- Every mutation calls `saveData()` → `localStorage` → survives page refresh
- Render functions are pure (data in, DOM out) and called together via `renderAll()`

### 6. Optional Enhancements Implemented
- ✅ **Dark / Light Mode** — full CSS variable swap, toggle in sidebar, persisted
- ✅ **Data Persistence** — all transactions and role saved to `localStorage`
- ✅ **Export CSV** — downloads `ledger-transactions.csv` with all transaction data
- ✅ **Animations** — page transitions (fadeIn), bar chart, progress bar fills, toast notifications
- ✅ **Responsive Design** — sidebar collapses to hamburger on mobile, grid adapts to 1-column on small screens, table columns hide gracefully

---

## Assumptions Made

1. **Currency**: SGD (Singapore Dollar) — appropriate for the regional context
2. **Date range**: Seed data spans Jan–Jun 2025, providing 6 months of meaningful chart data
3. **Categories**: 9 categories cover typical personal finance (Food, Transport, Shopping, Entertainment, Health, Utilities, Salary, Freelance, Investment)
4. **No backend**: All data is mock/seeded. LocalStorage provides persistence within a single browser.
5. **Role persistence**: The selected role is saved — in a real app this would be server-side auth

---

## Edge Cases Handled

- Empty search results → "No transactions match your filters" empty state with icon
- Zero income → Savings rate displays 0% without division error
- Missing month data → Bar chart renders 0-height bars, doesn't break
- Admin adding invalid data → Validation with toast error, no partial state mutation
- Single-month dataset → Month-over-month shows 0% cleanly
- Theme flicker on load → Theme applied synchronously from localStorage before first paint

---

## Technical Quality Notes

- Zero external JS dependencies — charts are pure SVG + CSS
- CSS custom properties enable instant theme switching with zero JS class juggling
- Render functions are intentionally idempotent — safe to call multiple times
- Event delegation minimal — direct handlers on stable elements
- `localStorage` writes are batched through `saveData()`, not scattered

---

## If I Were to Scale This

With more time, the natural next steps would be:
1. **React + Vite** for component modularity and proper state (Zustand)
2. **Recharts or Nivo** for accessible, animated charts
3. **Backend integration** (Supabase or Firebase) for real persistence
4. **Date range picker** for custom time window filtering
5. **Budget goals** feature — set monthly limits per category
