# Frontend Requirement Mapping

> Based on: docs/02-prd-analysis.md
> Generated: 2026-07-03

## Technology Stack

| Category | Decision | Rationale |
|----------|----------|-----------|
| Framework | React | Mature ecosystem, extensive community support |
| State Management | Zustand | Lightweight, minimal boilerplate |
| Data Fetching | TanStack Query | Powerful caching, invalidation, optimistic updates |
| Routing | React Router v6 | Standard React routing solution |
| Styling | SCSS Modules | Scoped styles, no runtime overhead |
| API Client | Fetch | Native browser API, no extra dependency |
| Validation | React Hook Form + Yup | Type-safe forms with Yup schemas |
| Charts | Chart.js + react-chartjs-2 | Industry standard, good React integration |
| Animations | Framer Motion | Declarative animations, gesture support |
| Date Picker | react-day-picker | Accessible, customizable date selection |

## Resolved Assumptions (from PRD)

| Decision | Resolution | Source |
|----------|------------|--------|
| Navigation Pattern | Main pages = separate screens, actions = drawer | Assumptions Made |
| Responsive Strategy | Mobile-first + desktop support | Assumptions Made |
| Auth | Skipped (user always logged in) | Unclear Items (RESOLVED) |
| Wallet update | Track history, soft delete only | Unclear Items (RESOLVED) |
| Category delete | Soft delete with warning if in use | Unclear Items (RESOLVED) |
| Backdate limit | No limit | Unclear Items (RESOLVED) |
| Summary strategy | Snapshot from API, revalidate on change | Unclear Items (RESOLVED) |

## Feature Mapping

### Feature 1: Wallet Management

| PRD Requirement | Frontend Component | Implementation Note |
|-----------------|---------------------|---------------------|
| Create wallet (AC-001) | WalletForm, WalletCreateDrawer | React Hook Form + Yup validation |
| View wallets (AC-001) | WalletList, WalletCard | TanStack Query with cache |
| Wallet fields: name, type, initial_balance | WalletForm | Required validation on all fields |
| Wallet type validation (AC-001) | WalletTypeSelect | Options: cash, bank, e-wallet |
| Initial balance ≥ 0 (AC-001) | WalletForm | Yup number().min(0) |
| View own wallets only (AC-001) | API filter by user_id | Handled server-side |

### Feature 2: Category Management

| PRD Requirement | Frontend Component | Implementation Note |
|-----------------|---------------------|---------------------|
| View categories (AC-002) | CategoryList | Split by income/expense type |
| Create custom category (AC-002) | CategoryForm, CategoryCreateDrawer | React Hook Form + Yup |
| Category name required (AC-002) | CategoryForm | Yup string().required() |
| Category type validation (AC-002) | CategoryForm | Options: income, expense |
| Type-specific category (AC-002) | CategoryFilterSelect | Filter by type when selecting |

### Feature 3: Transaction Management (Create)

| PRD Requirement | Frontend Component | Implementation Note |
|-----------------|---------------------|---------------------|
| Create income/expense (AC-003) | TransactionForm, TransactionCreateDrawer | Combined form for both types |
| Amount > 0 (AC-003) | TransactionForm | Yup number().min(0.01) |
| Wallet required & valid (AC-003) | WalletSelect | Filter user's active wallets only |
| Category required & valid (AC-003) | CategorySelect | Filter by transaction type |
| Date ≤ today (AC-003) | DatePicker | maxDate = today |
| Income adds to balance (AC-003) | API side effect | Optimistic update on wallet |
| Expense deducts from balance (AC-003) | API side effect | Show current balance warning |
| Reject if insufficient (AC-003) | BalanceCheckBanner | Show error if expense > balance |

### Feature 4: Transaction History & Filter

| PRD Requirement | Frontend Component | Implementation Note |
|-----------------|---------------------|---------------------|
| View transaction list (AC-004) | TransactionList | TanStack Query with filters |
| Exclude soft-deleted (AC-004) | API filter | Server handles deleted_at filter |
| Filter by date range (AC-004) | DateRangePicker | Default: current month |
| Filter by type (AC-004) | TypeFilter | Options: all, income, expense |
| Filter by wallet (AC-004) | WalletFilterSelect | Single or multi-select |
| Filter by category (AC-004) | CategoryFilterSelect | Single or multi-select |
| Search by note (AC-004) | SearchInput | Debounced search |
| Sort by date desc (AC-004) | Default query param | transaction_date DESC |
| Empty state (Edge) | EmptyState | Show when no transactions |

### Feature 5: Update Transaction

| PRD Requirement | Frontend Component | Implementation Note |
|-----------------|---------------------|---------------------|
| Edit active transaction (AC-005) | TransactionEditDrawer | Opens from detail or list |
| Update amount affects balance (AC-005) | API side effect | Show new balance preview |
| Update wallet moves transaction (AC-005) | WalletSelect | Both wallets recalculated |
| Update category validation (AC-005) | CategorySelect | Must match transaction type |
| Reject if balance invalid (AC-005) | BalanceCheckBanner | Show error before submit |
| Cannot edit others' transactions (AC-005) | API permission | 404 returned |

### Feature 6: Delete Transaction

| PRD Requirement | Frontend Component | Implementation Note |
|-----------------|---------------------|---------------------|
| Delete active transaction (AC-006) | DeleteConfirmDialog | Confirmation required |
| Soft delete (AC-006) | API mutation | deleted_at set, not removed |
| Remove from history (AC-006) | Query invalidation | Refetch transaction list |
| Restore wallet balance (AC-006) | API side effect | Balance recalculated |

### Feature 7: Monthly Financial Summary

| PRD Requirement | Frontend Component | Implementation Note |
|-----------------|---------------------|---------------------|
| View monthly summary (AC-007) | SummaryDashboard, SummaryScreen | Snapshot from API |
| Show total income (AC-007) | SummaryIncomeCard | Display formatted amount |
| Show total expense (AC-007) | SummaryExpenseCard | Display formatted amount |
| Show net balance (AC-007) | SummaryNetCard | income - expense |
| Show transaction count (AC-007) | SummaryCountBadge | Active transactions only |
| Expense breakdown by category (AC-007) | ExpenseBreakdownChart | Pie or bar chart |
| Income breakdown by category (AC-007) | IncomeBreakdownChart | Pie or bar chart |
| Exclude deleted transactions (AC-007) | API filter | Server handles filter |
| Empty month (Edge) | EmptySummaryState | Show zeros |

## Project Structure

```
src/
├── components/
│   ├── atoms/          # Button, Input, Badge, Icon
│   ├── molecules/      # FormField, Select, Card
│   ├── organisms/      # TransactionList, WalletCard, CategoryList
│   └── templates/      # MainLayout, DrawerLayout
├── features/
│   ├── wallets/
│   │   ├── components/
│   │   ├── hooks/
│   │   └── api/
│   ├── categories/
│   ├── transactions/
│   └── summary/
├── hooks/              # Shared hooks
├── stores/             # Zustand stores
├── lib/
│   ├── api/            # Fetch wrapper
│   ├── query/          # TanStack Query setup
│   └── validation/     # Yup schemas
├── pages/              # Route components
└── styles/             # Global SCSS, variables
```
