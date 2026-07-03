# API Integration Plan

> Based on: docs/02-prd-analysis.md
> Generated: 2026-07-03

## Base Configuration

```typescript
// lib/api/client.ts
const API_BASE = '/api/v1';

const apiClient = {
  baseUrl: API_BASE,
  headers: {
    'Content-Type': 'application/json',
  },
};
```

## Wallets API

### GET /wallets
Fetch all wallets for current user.

**Request:** None

**Response:**
```typescript
interface WalletsResponse {
  data: Wallet[];
}

interface Wallet {
  id: string;
  user_id: string;
  name: string;
  type: 'cash' | 'bank' | 'e-wallet';
  initial_balance: number;
  current_balance: number;
  created_at: string;
  updated_at: string;
  deleted_at: string | null;
}
```

**TanStack Query:**
```typescript
const { data } = useQuery({
  queryKey: queryKeys.wallets,
  queryFn: () => fetch('/wallets').then(r => r.json()),
});
```

**Error Handling:** Show toast "Gagal memuat wallet"

### POST /wallets
Create new wallet.

**Request:**
```typescript
interface CreateWalletDTO {
  name: string;
  type: 'cash' | 'bank' | 'e-wallet';
  initial_balance: number;
}
```

**Response:** `Wallet` object

**Error Handling:**
| Error | Message |
|-------|---------|
| Validation error | Show field-specific errors |
| Server error | Toast "Gagal membuat wallet" |

### PATCH /wallets/:id
Update wallet (soft update, track history).

**Request:**
```typescript
interface UpdateWalletDTO {
  name?: string;
  // Other fields as needed
}
```

**Response:** Updated `Wallet` object

### DELETE /wallets/:id
Soft delete wallet.

**Request:** None

**Response:** `{ success: true }`

**Error Handling:** Show warning if wallet has transactions

## Categories API

### GET /categories
Fetch all categories for current user.

**Request Query:** `?type=income|expense` (optional)

**Response:**
```typescript
interface CategoriesResponse {
  data: Category[];
}

interface Category {
  id: string;
  user_id: string;
  name: string;
  type: 'income' | 'expense';
  is_default: boolean;
  created_at: string;
  updated_at: string;
  deleted_at: string | null;
}
```

### POST /categories
Create custom category.

**Request:**
```typescript
interface CreateCategoryDTO {
  name: string;
  type: 'income' | 'expense';
}
```

**Response:** `Category` object

### PATCH /categories/:id
Update category name only.

**Request:**
```typescript
interface UpdateCategoryDTO {
  name: string;
}
```

**Response:** Updated `Category` object

### DELETE /categories/:id
Soft delete category with warning check.

**Request:** None

**Response:** `{ success: true }`

**Error Handling:** Show warning dialog if category is in use by transactions

## Transactions API

### GET /transactions
Fetch transactions with filters.

**Request Query:**
```typescript
interface TransactionFilters {
  page?: number;
  limit?: number;
  date_from?: string;       // YYYY-MM-DD
  date_to?: string;         // YYYY-MM-DD
  type?: 'income' | 'expense';
  wallet_id?: string;
  category_id?: string;
  keyword?: string;
}
```

**Response:**
```typescript
interface TransactionsResponse {
  data: Transaction[];
  meta: {
    page: number;
    limit: number;
    total: number;
    total_pages: number;
  };
}

interface Transaction {
  id: string;
  user_id: string;
  wallet_id: string;
  category_id: string;
  type: 'income' | 'expense';
  amount: number;
  transaction_date: string;
  note: string | null;
  created_at: string;
  updated_at: string;
  deleted_at: string | null;
  // Joined data
  wallet?: Wallet;
  category?: Category;
}
```

### GET /transactions/:id
Fetch single transaction detail.

**Response:** `Transaction` with wallet and category objects

### POST /transactions
Create transaction.

**Request:**
```typescript
interface CreateTransactionDTO {
  wallet_id: string;
  category_id: string;
  type: 'income' | 'expense';
  amount: number;
  transaction_date: string;  // YYYY-MM-DD
  note?: string;
}
```

**Response:** `Transaction` with updated wallet balance

**Error Handling:**
| Error | Message |
|-------|---------|
| Insufficient balance (expense) | Toast "Saldo tidak cukup" |
| Invalid category type | Toast "Kategori tidak sesuai tipe transaksi" |
| Future date | Toast "Tanggal tidak boleh lebih dari hari ini" |

### PATCH /transactions/:id
Update transaction.

**Request:** Partial `CreateTransactionDTO`

**Response:** Updated `Transaction` with affected wallet balances

**Error Handling:** Same as create, plus balance validation

### DELETE /transactions/:id
Soft delete transaction.

**Request:** None

**Response:** `{ success: true }`

**Side Effect:** Wallet balance restored

## Summary API

### GET /summary
Fetch monthly summary.

**Request Query:**
```typescript
{
  month: number;  // 1-12
  year: number;   // e.g., 2026
}
```

**Response:**
```typescript
interface SummaryResponse {
  data: {
    month: number;
    year: number;
    total_income: number;
    total_expense: number;
    net_balance: number;
    transaction_count: number;
    income_breakdown: {
      category_id: string;
      category_name: string;
      amount: number;
    }[];
    expense_breakdown: {
      category_id: string;
      category_name: string;
      amount: number;
    }[];
  };
}
```

## Error Response Format

```typescript
interface ApiError {
  error: {
    code: string;      // e.g., 'VALIDATION_ERROR'
    message: string;   // Human readable
    details?: {         // Field-specific errors
      field: string;
      message: string;
    }[];
  };
}
```

## HTTP Status Codes

| Status | Meaning | Frontend Action |
|--------|---------|-----------------|
| 200 | Success | Process response |
| 201 | Created | Process response, show success |
| 400 | Validation error | Show field errors |
| 404 | Not found | Show "Data tidak ditemukan" |
| 500 | Server error | Show "Terjadi kesalahan sistem" |

## Fetch Wrapper Implementation

```typescript
// lib/api/fetch.ts
async function fetchApi<T>(
  endpoint: string,
  options?: RequestInit
): Promise<T> {
  const response = await fetch(`${apiClient.baseUrl}${endpoint}`, {
    ...options,
    headers: {
      ...apiClient.headers,
      ...options?.headers,
    },
  });

  if (!response.ok) {
    const error = await response.json().catch(() => ({}));
    throw new ApiError(error);
  }

  return response.json();
}
```
