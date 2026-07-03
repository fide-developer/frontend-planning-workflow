# State & Data Flow Plan

> Based on: docs/02-prd-analysis.md
> Generated: 2026-07-03

## Server State (TanStack Query)

### Wallet Queries

| Query Key | Fetch Function | Invalidation Strategy |
|-----------|----------------|----------------------|
| `['wallets']` | `fetchWallets()` | On create/update/delete |
| `['wallet', walletId]` | `fetchWallet(walletId)` | On update |

### Category Queries

| Query Key | Fetch Function | Invalidation Strategy |
|-----------|----------------|----------------------|
| `['categories']` | `fetchCategories()` | On create/update/delete |
| `['categories', type]` | `fetchCategoriesByType(type)` | On create/update/delete |

### Transaction Queries

| Query Key | Fetch Function | Invalidation Strategy |
|-----------|----------------|----------------------|
| `['transactions', filters]` | `fetchTransactions(filters)` | On create/update/delete |
| `['transaction', id]` | `fetchTransaction(id)` | On update/delete |
| `['transaction-detail', id]` | `fetchTransactionDetail(id)` | On update |

### Summary Queries

| Query Key | Fetch Function | Invalidation Strategy |
|-----------|----------------|----------------------|
| `['summary', month, year]` | `fetchSummary(month, year)` | On any transaction change (revalidate) |

## UI State (Zustand)

### Global UI Store

```typescript
interface UIStore {
  // Drawer state
  activeDrawer: DrawerType | null;
  drawerData: Record<string, unknown>;
  
  // Filters (persistent in URL)
  transactionFilters: TransactionFilters;
  
  // Actions
  openDrawer: (drawer: DrawerType, data?: Record<string, unknown>) => void;
  closeDrawer: () => void;
  setTransactionFilters: (filters: Partial<TransactionFilters>) => void;
  resetTransactionFilters: () => void;
}

type DrawerType = 
  | 'createWallet'
  | 'editWallet'
  | 'createTransaction'
  | 'editTransaction'
  | 'createCategory'
  | 'editCategory'
  | 'deleteConfirm';
```

### Date Context Store

```typescript
interface DateStore {
  selectedMonth: number; // 1-12
  selectedYear: number;
  
  setMonth: (month: number) => void;
  setYear: (year: number) => void;
  goToPreviousMonth: () => void;
  goToNextMonth: () => void;
  goToCurrentMonth: () => void;
}
```

## Mutation Flow

### Create Transaction Flow

```
[User fills form]
    ↓
[React Hook Form validation]
    ↓
[Submit handler]
    ↓
[useMutation - createTransaction]
    ↓
[API POST /api/transactions]
    ↓
[On success: Update query cache with response data]
    ↓
[Invalidate ['transactions'] and ['summary']]
    ↓
[Close drawer, show success toast]
```

### Delete Transaction Flow

```
[User confirms delete]
    ↓
[useMutation - deleteTransaction]
    ↓
[API DELETE /api/transactions/:id]
    ↓
[On success: Update query cache, remove from lists]
    ↓
[Invalidate ['wallets'], ['summary']]
    ↓
[Close dialog, show success toast]
```

### Update Transaction Flow

```
[User submits edit]
    ↓
[React Hook Form validation]
    ↓
[useMutation - updateTransaction]
    ↓
[API PATCH /api/transactions/:id]
    ↓
[On success: Update query cache with response]
    ↓
[Invalidate ['transactions'], ['summary']]
    ↓
[Navigate back, show success toast]
```

## Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           USER ACTION                                        │
└─────────────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────────────┐
│                         REACT HOOK FORM                                      │
│                    (Client-side validation)                                  │
└─────────────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────────────┐
│                      TANSTACK QUERY MUTATION                                 │
│              (API call first, then cache update)                             │
└─────────────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────────────┐
│                         FETCH API CLIENT                                     │
│                    (Native fetch wrapper)                                   │
└─────────────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────────────┐
│                         SERVER RESPONSE                                      │
│                     (Success / Error)                                        │
└─────────────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────────────┐
│                      ON SUCCESS HANDLER                                      │
│         (Update query cache, invalidate related queries)                    │
└─────────────────────────────────────────────────────────────────────────────┘
                                    ↓
┌─────────────────────────────────────────────────────────────────────────────┐
│                         UI RE-RENDER                                         │
│           (React re-renders with updated cache data)                        │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Query Keys Factory

```typescript
// lib/query/keys.ts
export const queryKeys = {
  wallets: ['wallets'] as const,
  wallet: (id: string) => ['wallet', id] as const,
  
  categories: ['categories'] as const,
  categoriesByType: (type: 'income' | 'expense') => ['categories', type] as const,
  
  transactions: (filters?: TransactionFilters) => ['transactions', filters] as const,
  transaction: (id: string) => ['transaction', id] as const,
  
  summary: (month: number, year: number) => ['summary', month, year] as const,
};
```

## Stale Time Configuration

| Entity | Stale Time | Rationale |
|--------|------------|-----------|
| Wallets | 5 minutes | User-initiated changes only |
| Categories | 10 minutes | Rarely changes |
| Transactions | 1 minute | Frequent updates |
| Summary | 30 seconds | Real-time reflection needed |

## Error Handling Flow

```
[API Error Response]
        ↓
[TanStack Query onError callback]
        ↓
[Zustand store: setError(error)]
        ↓
[Error boundary renders error toast]
        ↓
[User acknowledges]
        ↓
[Store: clearError()]
```

## Mutation Hook Pattern

```typescript
// Example: Create Transaction
const useCreateTransaction = () => {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: createTransaction,
    onSuccess: (data) => {
      // Update cache with server response
      queryClient.setQueryData(['transaction', data.id], data);
      
      // Invalidate related queries
      queryClient.invalidateQueries({ queryKey: ['transactions'] });
      queryClient.invalidateQueries({ queryKey: ['wallets'] });
      queryClient.invalidateQueries({ queryKey: ['summary'] });
    },
    onError: (error) => {
      // Handle error (toast, logging, etc)
    },
  });
};
```
