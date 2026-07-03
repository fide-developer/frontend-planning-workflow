# Screen & Route Mapping

> Based on: docs/02-prd-analysis.md
> Generated: 2026-07-03

## Route Structure

| Path | Screen | Component | Purpose |
|------|--------|-----------|---------|
| `/` | Dashboard | DashboardPage | Monthly summary overview |
| `/wallets` | Wallets | WalletsPage | Wallet list + management |
| `/categories` | Categories | CategoriesPage | Category list + management |
| `/transactions` | Transactions | TransactionsPage | Transaction history + filters |
| `/transactions/:id` | TransactionDetail | TransactionDetailPage | Single transaction view |
| `/summary` | Summary | SummaryPage | Detailed monthly breakdown |

## Screen List

### Dashboard (Home)
- **Route**: `/` (index)
- **Parent**: None
- **Layout**: Main screen with bottom nav
- **Features**:
  - Quick summary card (income, expense, net)
  - Recent transactions list (last 5)
  - Quick action buttons (add income, add expense)
  - Month/year selector

### Wallets
- **Route**: `/wallets`
- **Parent**: None
- **Layout**: Main screen with FAB
- **Features**:
  - Wallet cards grid
  - Total balance summary
  - Create wallet drawer (action drawer)
  - Edit wallet drawer (action drawer)
  - Delete wallet with confirmation

### Categories
- **Route**: `/categories`
- **Parent**: None
- **Layout**: Main screen with tabs
- **Features**:
  - Tab switcher (Income / Expense)
  - Category list grouped by type
  - Create category drawer (action drawer)
  - Edit category drawer (action drawer)
  - Delete category with warning if in use

### Transactions
- **Route**: `/transactions`
- **Parent**: None
- **Layout**: Main screen with filter bar
- **Features**:
  - Filter bar (date range, type, wallet, category, search)
  - Transaction list with pagination
  - Create transaction drawer (action drawer)
  - Edit transaction drawer (action drawer)
  - Delete transaction with confirmation
  - Tap to view detail

### Transaction Detail
- **Route**: `/transactions/:id`
- **Parent**: Transactions (`/transactions`)
- **Layout**: Main screen with action buttons
- **Features**:
  - Full transaction details
  - Edit button → edit drawer
  - Delete button → confirmation dialog
  - Back navigation

### Summary
- **Route**: `/summary`
- **Parent**: None
- **Layout**: Main screen with month selector
- **Features**:
  - Month/year picker
  - Summary cards (income, expense, net, count)
  - Expense breakdown chart (by category)
  - Income breakdown chart (by category)

## Drawer Actions

| Drawer | Trigger | Purpose |
|--------|---------|---------|
| CreateWalletDrawer | FAB on Wallets | Create new wallet |
| EditWalletDrawer | Edit icon on WalletCard | Edit wallet details |
| CreateTransactionDrawer | FAB / Quick action | Create income/expense |
| EditTransactionDrawer | Edit button on Detail | Edit transaction |
| CreateCategoryDrawer | FAB on Categories | Create custom category |
| EditCategoryDrawer | Edit icon on CategoryItem | Edit category name |

## Navigation Pattern (from PRD)

- **Main pages** → Separate screens with bottom navigation
- **Actions** → Drawer overlays
- **Responsive**: Mobile-first with desktop support

## Bottom Navigation

```
┌─────────────────────────────────────┐
│  [Dashboard] [Wallets] [+] [Categories] [Summary]  │
└─────────────────────────────────────┘
         Home      Wallet  Add  Category  Summary
```

## Responsive Behavior

| Breakpoint | Layout Adaptation |
|------------|-------------------|
| Mobile (<768px) | Single column, bottom nav, drawers |
| Tablet (768-1024px) | 2-column grids, side nav option |
| Desktop (>1024px) | Sidebar nav, larger drawers, multi-column |
