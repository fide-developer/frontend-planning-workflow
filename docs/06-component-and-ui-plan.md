# Component & UI Plan

> Based on: docs/02-prd-analysis.md
> Generated: 2026-07-03

## Atomic Design Layers

### Atoms (Building Blocks)

| Component | Props | Purpose |
|-----------|-------|---------|
| Button | variant, size, disabled, loading | Reusable button with variants |
| Input | name, value, error, type | Form input field |
| Select | name, value, options, error | Dropdown selection |
| DatePicker | value, maxDate, onChange | Date selection (react-day-picker) |
| Badge | variant, children | Status/count indicator |
| Icon | name, size, color | SVG icon wrapper |
| Text | variant, children | Typography wrapper |
| Card | padding, shadow, children | Container card |
| EmptyState | icon, title, description | Empty data placeholder |
| LoadingSpinner | size | Loading indicator |
| Toast | type, message | Notification popup |
| Skeleton | variant, width, height | Loading placeholder |

### Molecules (Composites)

| Component | Atoms Used | Purpose |
|-----------|------------|---------|
| FormField | Label, Input/Select/DatePicker, Error | Form field with label |
| WalletCard | Card, Text, Badge, Icon | Display single wallet |
| CategoryItem | Card, Text, Icon, Button | Display single category |
| TransactionItem | Card, Text, Amount, Date, Badge | Display transaction row |
| FilterChip | Badge, Icon, Button | Active filter indicator |
| AmountDisplay | Text, color variant | Formatted currency display |
| DateRangePicker | DatePicker (x2), Text | Date range selection |
| SearchInput | Input, Icon, Button | Search with clear |
| Pagination | Button (x2), Text | Page navigation |

### Organisms (Features)

| Component | Molecules/Atoms Used | Purpose |
|-----------|---------------------|---------|
| WalletList | WalletCard, EmptyState, LoadingSpinner | Grid of wallets |
| WalletForm | FormField (x3), Button | Create/edit wallet form |
| CategoryList | CategoryItem, EmptyState, Tab | List with tabs |
| CategoryForm | FormField (x2), Button | Create/edit category form |
| TransactionList | TransactionItem, EmptyState, Pagination, FilterChip | Paginated list |
| TransactionForm | FormField (x5), Button, BalanceCheck | Create/edit transaction |
| FilterBar | DateRangePicker, Select (x3), SearchInput, Button | Filter controls |
| SummaryCards | Card (x4), AmountDisplay | Summary overview |
| ExpenseBreakdown | Card, Chart, Legend | Pie/bar chart |
| IncomeBreakdown | Card, Chart, Legend | Pie/bar chart |
| DeleteConfirmDialog | Text, Button (x2) | Confirmation modal |

### Templates (Layouts)

| Template | Organisms/Components | Layout |
|---------|---------------------|--------|
| MainLayout | Header, BottomNav, Outlet | App shell with navigation |
| PageContainer | Header (optional), children | Single page wrapper |
| DrawerLayout | Drawer, children | Side drawer container |
| ListPage | PageContainer, FilterBar, List, FAB | List with filters + FAB |
| DetailPage | PageContainer, DetailCard, Actions | Detail view with actions |

## Component Hierarchy

```
App
└── MainLayout
    ├── Header (Logo, Month selector, Profile)
    ├── BottomNav (Home, Wallets, Add, Categories, Summary)
    └── Outlet
        ├── DashboardPage
        │   └── PageContainer
        │       ├── SummaryCards
        │       └── TransactionList (recent)
        ├── WalletsPage
        │   └── ListPage
        │       ├── WalletList
        │       └── FAB → CreateWalletDrawer
        ├── CategoriesPage
        │   └── ListPage
        │       ├── Tab (Income/Expense)
        │       ├── CategoryList
        │       └── FAB → CreateCategoryDrawer
        ├── TransactionsPage
        │   └── ListPage
        │       ├── FilterBar
        │       ├── TransactionList
        │       └── FAB → CreateTransactionDrawer
        ├── TransactionDetailPage
        │   └── DetailPage
        │       ├── TransactionDetail
        │       └── Actions (Edit, Delete)
        └── SummaryPage
            └── PageContainer
                ├── MonthSelector
                ├── SummaryCards
                ├── ExpenseBreakdown
                └── IncomeBreakdown

Drawers (overlays)
├── CreateWalletDrawer
│   └── WalletForm
├── EditWalletDrawer
│   └── WalletForm
├── CreateTransactionDrawer
│   └── TransactionForm
├── EditTransactionDrawer
│   └── TransactionForm
├── CreateCategoryDrawer
│   └── CategoryForm
├── EditCategoryDrawer
│   └── CategoryForm
└── DeleteConfirmDialog
```

## Key Component Specifications

### TransactionForm

```typescript
interface TransactionFormProps {
  mode: 'create' | 'edit';
  initialValues?: Partial<Transaction>;
  onSubmit: (values: TransactionFormValues) => void;
  onCancel: () => void;
}

// Fields
- type: 'income' | 'expense' (toggle, required)
- wallet_id: Select (required, filtered by user's wallets)
- category_id: Select (required, filtered by type)
- amount: Input number (required, > 0)
- transaction_date: DatePicker (required, max = today)
- note: Input text (optional, max 500 chars)
```

### WalletForm

```typescript
interface WalletFormProps {
  mode: 'create' | 'edit';
  initialValues?: Partial<Wallet>;
  onSubmit: (values: WalletFormValues) => void;
  onCancel: () => void;
}

// Fields
- name: Input text (required, max 50 chars)
- type: Select (required, options: cash/bank/e-wallet)
- initial_balance: Input number (required, >= 0)
```

### CategoryForm

```typescript
interface CategoryFormProps {
  mode: 'create' | 'edit';
  initialValues?: Partial<Category>;
  type: 'income' | 'expense'; // Fixed based on current tab
  onSubmit: (values: CategoryFormValues) => void;
  onCancel: () => void;
}

// Fields
- name: Input text (required, max 50 chars)
```

## SCSS Module Structure

```
styles/
├── _variables.scss      # Colors, breakpoints, spacing
├── _mixins.scss         # Reusable mixins (responsive, etc)
├── _typography.scss     # Font styles
├── _animations.scss    # Transitions, keyframes
└── globals.scss         # Reset, base styles

[Component].module.scss  # Scoped styles per component
```

## Responsive Breakpoints

| Breakpoint | Width | Layout Changes |
|------------|-------|----------------|
| Mobile | <768px | Single column, bottom nav, full-width cards |
| Tablet | 768-1024px | 2-column grids, collapsible filters |
| Desktop | >1024px | Sidebar nav, 3-column grids, larger spacing |
