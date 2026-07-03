# Validation & Edge Case Plan

> Based on: docs/02-prd-analysis.md
> Generated: 2026-07-03

## Form Validations (Yup Schemas)

### Wallet Form Schema

```typescript
// lib/validation/walletSchema.ts
import * as yup from 'yup';

export const walletSchema = yup.object({
  name: yup
    .string()
    .required('Nama wallet wajib diisi')
    .min(1, 'Nama wallet minimal 1 karakter')
    .max(50, 'Nama wallet maksimal 50 karakter'),
  
  type: yup
    .string()
    .required('Tipe wallet wajib dipilih')
    .oneOf(['cash', 'bank', 'e-wallet'], 'Tipe wallet tidak valid'),
  
  initial_balance: yup
    .number()
    .required('Saldo awal wajib diisi')
    .min(0, 'Saldo awal tidak boleh kurang dari 0')
    .integer('Saldo awal harus bilangan bulat'),
});

export type WalletFormValues = yup.InferType<typeof walletSchema>;
```

### Category Form Schema

```typescript
// lib/validation/categorySchema.ts
import * as yup from 'yup';

export const categorySchema = yup.object({
  name: yup
    .string()
    .required('Nama kategori wajib diisi')
    .min(1, 'Nama kategori minimal 1 karakter')
    .max(50, 'Nama kategori maksimal 50 karakter'),
  
  type: yup
    .string()
    .required('Tipe kategori wajib dipilih')
    .oneOf(['income', 'expense'], 'Tipe kategori tidak valid'),
});

export type CategoryFormValues = yup.InferType<typeof categorySchema>;
```

### Transaction Form Schema

```typescript
// lib/validation/transactionSchema.ts
import * as yup from 'yup';

export const transactionSchema = yup.object({
  type: yup
    .string()
    .required('Tipe transaksi wajib dipilih')
    .oneOf(['income', 'expense'], 'Tipe transaksi tidak valid'),
  
  wallet_id: yup
    .string()
    .required('Wallet wajib dipilih'),
  
  category_id: yup
    .string()
    .required('Kategori wajib dipilih'),
  
  amount: yup
    .number()
    .required('Jumlah wajib diisi')
    .moreThan(0, 'Jumlah harus lebih dari 0')
    .integer('Jumlah harus bilangan bulat'),
  
  transaction_date: yup
    .date()
    .required('Tanggal transaksi wajib diisi')
    .max(new Date(), 'Tanggal tidak boleh lebih dari hari ini'),
  
  note: yup
    .string()
    .max(500, 'Catatan maksimal 500 karakter')
    .nullable()
    .transform((value) => value || null),
});

export type TransactionFormValues = yup.InferType<typeof transactionSchema>;
```

## Edge Case Handling

### Feature 1: Wallet Management

| Scenario | User Action | System Response |
|----------|-------------|-----------------|
| Empty wallet name | Submit form | Show "Nama wallet wajib diisi" error |
| Invalid wallet type | Submit form | Show "Tipe wallet tidak valid" error |
| Negative initial balance | Submit form | Show "Saldo awal tidak boleh kurang dari 0" error |
| Duplicate wallet name | Submit form | **Warning: No validation defined in PRD** - Allow for now, show warning if backend rejects |
| Delete wallet with transactions | Click delete | Show warning "Wallet memiliki transaksi. Hapus juga transaksi?" with Cancel/Force Delete |
| Access other user's wallet | Navigate to URL | Show "Wallet tidak ditemukan" (404) |

### Feature 2: Category Management

| Scenario | User Action | System Response |
|----------|-------------|-----------------|
| Empty category name | Submit form | Show "Nama kategori wajib diisi" error |
| Duplicate category name | Submit form | **Warning: No validation defined in PRD** - Allow for now |
| Delete category in use | Click delete | Show warning "Kategori digunakan oleh X transaksi. Hapus juga transaksi?" with Cancel/Force Delete |
| Delete default category | Click delete | Allow soft delete, show warning |
| Access other user's category | Navigate to URL | Show "Kategori tidak ditemukan" (404) |

### Feature 3: Transaction Management (Create)

| Scenario | User Action | System Response |
|----------|-------------|-----------------|
| Amount = 0 | Submit form | Show "Jumlah harus lebih dari 0" error |
| Amount < 0 | Submit form | Show "Jumlah harus lebih dari 0" error |
| Future date | Select date | Show "Tanggal tidak boleh lebih dari hari ini" error |
| Empty required fields | Submit form | Show field-specific required errors |
| Expense > wallet balance | Submit form | Show toast "Saldo wallet tidak cukup untuk expense ini" |
| Category type mismatch | Select category | Show toast "Kategori tidak sesuai dengan tipe transaksi" |
| Invalid wallet | Select wallet | Show "Wallet tidak valid" error |
| Invalid category | Select category | Show "Kategori tidak valid" error |
| Note > 500 chars | Type note | Show "Catatan maksimal 500 karakter" error |

### Feature 4: Transaction History

| Scenario | User Action | System Response |
|----------|-------------|-----------------|
| No transactions in range | Apply filter | Show empty state with illustration |
| Invalid date range (from > to) | Apply filter | Show "Tanggal mulai tidak boleh lebih dari tanggal selesai" error |
| All transactions deleted | View history | Show empty state "Tidak ada transaksi" |
| Access deleted transaction | Navigate to URL | Show "Transaksi tidak ditemukan" |

### Feature 5: Update Transaction

| Scenario | User Action | System Response |
|----------|-------------|-----------------|
| Edit deleted transaction | Click edit | Show "Transaksi tidak ditemukan" error |
| Update causes insufficient balance | Change amount | Show "Saldo tidak cukup" error preview |
| Update wallet + change type | Change type + wallet | Validate category matches new type |
| Concurrent edit conflict | Submit edit | **Warning: No race condition handling defined in PRD** - Show "Data sudah diubah. Refresh dan coba lagi." |

### Feature 6: Delete Transaction

| Scenario | User Action | System Response |
|----------|-------------|-----------------|
| Delete income | Click delete | Confirm "Hapus transaksi income X?", restore balance on confirm |
| Delete expense | Click delete | Confirm "Hapus transaksi expense X?", restore balance on confirm |
| Delete fails | Click delete | Show error "Gagal menghapus transaksi. Silakan coba lagi." |
| Double delete | Click delete twice | Ignore second click, show loading state |

### Feature 7: Monthly Summary

| Scenario | User Action | System Response |
|----------|-------------|-----------------|
| No transactions in month | View summary | Show zeros: Income 0, Expense 0, Net 0 |
| Month with deleted transactions | View summary | Exclude deleted transactions (handled server-side) |
| Invalid month/year | Select date | Prevent selection of future dates |

## Global Error Handling

| Error Type | User Message | Recovery Action |
|------------|--------------|-----------------|
| Network error | "Tidak dapat terhubung ke server. Periksa koneksi internet Anda." | Retry button |
| 500 Server error | "Terjadi kesalahan sistem. Silakan coba beberapa saat lagi." | Retry button |
| 404 Not found | "Data tidak ditemukan." | Navigate back |
| 401 Unauthorized | N/A (skipped auth) | - |
| 403 Forbidden | "Anda tidak memiliki akses ke data ini." | Navigate back |
| Timeout | "Request timeout. Silakan coba lagi." | Auto-retry once |

## Loading States

| Component | Loading State |
|-----------|---------------|
| WalletList | Skeleton cards (3-5) |
| CategoryList | Skeleton items |
| TransactionList | Skeleton rows (5-10) |
| Summary | Skeleton cards |
| Form submission | Button disabled + spinner |

## Empty States

| Screen | Empty State Message | Action |
|--------|---------------------|--------|
| Wallets | "Belum ada wallet. Tambahkan wallet pertama Anda!" | CTA button → Create wallet |
| Categories | "Belum ada kategori. Buat kategori kustom pertama Anda!" | CTA button → Create category |
| Transactions | "Tidak ada transaksi. Mulai catat keuangan Anda!" | CTA button → Create transaction |
| Summary (no data) | "Tidak ada data untuk bulan ini." | None |
