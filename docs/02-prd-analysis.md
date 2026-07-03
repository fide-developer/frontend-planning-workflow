# PRD Analysis: Pocket — Personal Finance Lite

> Source: docs/Product Requirement DocumentPocket — Personal Finance LiteLa.pdf
> Analyzed: 2026-07-03

---

## Feature 1: Wallet Management

### User Story
- As a user, I want to create wallet so that I can group my personal money sources

### Requirements
- Sistem menyediakan kemampuan untuk membuat dan melihat wallet milik user (FR-001)
- Wallet memiliki informasi dasar: nama wallet, tipe wallet, saldo awal, saldo saat ini
- Wallet type: cash, bank, e-wallet

### Specifications
- Wallet fields: id, user_id, name, type, initial_balance, current_balance, created_at, updated_at, deleted_at
- Tipe wallet: cash, bank, e-wallet
- Currency default: IDR
- Amount disimpan dalam bentuk integer

### Acceptance Criteria
- [AC-001] User dapat membuat wallet dengan nama, tipe, dan saldo awal
- [AC-001] Nama wallet wajib diisi
- [AC-001] Tipe wallet harus salah satu dari cash, bank, atau e-wallet
- [AC-001] Saldo awal tidak boleh kurang dari 0
- [AC-001] User hanya dapat melihat wallet miliknya sendiri

### Edge Cases
- User membuat wallet dengan nama kosong → Sistem menolak request dan mengembalikan validation error (G-002)
- Wallet yang memiliki transaksi tidak boleh hard delete (BR-012)
- User mengakses data milik user lain → Sistem menolak akses atau mengembalikan data tidak ditemukan

### Dependencies
- Internal: user authentication (user sudah dianggap login - Assumption)
- Data isolation based on user_id

### Data Used
- Input: name, type, initial_balance
- Output: wallet object with id, user_id, name, type, initial_balance, current_balance, timestamps

---

## Feature 2: Category Management

### User Story
- As a user, I want to use transaction categories so that my income and expenses are organized

### Requirements
- Sistem menyediakan kategori transaksi untuk income dan expense (FR-002)
- Kategori dapat berupa: default category atau custom category milik user
- Kategori income hanya dapat digunakan untuk transaksi income
- Kategori expense hanya dapat digunakan untuk transaksi expense

### Specifications
- Category fields: id, user_id, name, type, is_default, created_at, updated_at, deleted_at
- Category type: income atau expense
- Default category tersedia saat user pertama kali menggunakan aplikasi (BR-014)

### Acceptance Criteria
- [AC-002] User dapat melihat daftar kategori income dan expense
- [AC-002] User dapat membuat custom category
- [AC-002] Nama category wajib diisi
- [AC-002] Category type harus income atau expense
- [AC-002] Category expense tidak dapat digunakan untuk transaksi income
- [AC-002] Category income tidak dapat digunakan untuk transaksi expense

### Edge Cases
- User menggunakan category yang sudah dihapus → Request ditolak
- Category tidak ditemukan → Sistem mengembalikan error data tidak ditemukan

### Dependencies
- Default category provided by system
- User can create custom category (BR-015)

### Data Used
- Input: name, type
- Output: category object with id, user_id, name, type, is_default, timestamps
- Default Income Categories: Salary, Bonus, Gift, Other Income
- Default Expense Categories: Food, Transport, Shopping, Bills, Health, Entertainment, Education, Other Expense

---

## Feature 3: Transaction Management (Create)

### User Story
- As a user, I want to record income/expense transactions so that my finances are tracked

### Requirements
- User dapat membuat transaksi income atau expense (FR-003)
- Transaksi harus terhubung ke wallet dan category
- Saat transaksi income dibuat, saldo wallet bertambah
- Saat transaksi expense dibuat, saldo wallet berkurang
- Expense tidak boleh diproses jika saldo wallet tidak cukup

### Specifications
- Transaction fields: id, user_id, wallet_id, category_id, type, amount, transaction_date, note, created_at, updated_at, deleted_at
- Transaction type: income atau expense
- Amount harus lebih besar dari 0 (BR-005)
- Transaction date tidak boleh lebih dari tanggal hari ini (BR-009)

### Acceptance Criteria
- [AC-003] User dapat membuat transaksi income
- [AC-003] User dapat membuat transaksi expense
- [AC-003] Amount wajib lebih besar dari 0
- [AC-003] Wallet wajib valid dan milik user
- [AC-003] Category wajib valid dan sesuai dengan transaction type
- [AC-003] Transaction date tidak boleh lebih dari hari ini
- [AC-003] Income menambah saldo wallet
- [AC-003] Expense mengurangi saldo wallet
- [AC-003] Expense ditolak jika saldo wallet tidak cukup
- [AC-003] Response transaksi menampilkan data transaksi yang berhasil dibuat

### Edge Cases
- User membuat expense lebih besar dari saldo wallet → Request ditolak (G-005)
- User membuat transaksi dengan amount 0 → Request ditolak
- User membuat transaksi dengan tanggal masa depan → Request ditolak (G-015)
- User memilih category income saat membuat transaksi expense → Request ditolak karena category tidak sesuai type transaksi (G-006)

### Dependencies
- Wallet entity (must exist and belong to user)
- Category entity (must be valid and type must match transaction type)
- Transaction affects wallet balance (BR-007, BR-008)

### Data Used
- Input: wallet_id, category_id, type, amount, transaction_date, note (optional)
- Output: transaction object with all fields, updated wallet balance

---

## Feature 4: Transaction History & Filter

### User Story
- As a user, I want to view transaction history so that I can review my financial records

### Requirements
- User dapat melihat daftar transaksi miliknya (FR-004)
- Riwayat transaksi dapat difilter berdasarkan: date range, transaction type, wallet, category, keyword pada note

### Specifications
- Default sorting: transaction_date descending, created_at descending sebagai secondary sorting
- Soft delete: transaksi yang dihapus tidak muncul pada riwayat transaksi (BR-011)
- Pagination: page, limit parameters

### Acceptance Criteria
- [AC-004] User dapat melihat daftar transaksi aktif
- [AC-004] Transaksi yang sudah dihapus tidak muncul
- [AC-004] User dapat memfilter transaksi berdasarkan date range
- [AC-004] User dapat memfilter transaksi berdasarkan type
- [AC-004] User dapat memfilter transaksi berdasarkan wallet
- [AC-004] User dapat memfilter transaksi berdasarkan category
- [AC-004] User dapat mencari transaksi berdasarkan note
- [AC-004] Hasil transaksi diurutkan dari tanggal terbaru

### Edge Cases
- User filter tanggal tanpa transaksi → Sistem menampilkan empty state transaksi
- User mencoba membaca transaksi milik user lain → Sistem menolak akses atau mengembalikan data tidak ditemukan (G-014)

### Dependencies
- Transaction entity with soft delete support
- Filter parameters: date_range, type, wallet_id, category_id, keyword

### Data Used
- Input: filters (date range, type, wallet, category, keyword), pagination (page, limit)
- Output: list of transactions, pagination metadata

---

## Feature 5: Update Transaction

### User Story
- As a user, I want to edit transactions so that I can correct wrong data

### Requirements
- User dapat mengubah transaksi aktif (FR-005)
- Perubahan transaksi harus memperbarui saldo wallet secara konsisten
- Jika perubahan menyebabkan saldo wallet tidak valid, sistem harus menolak perubahan tersebut

### Specifications
- User dapat mengubah transaksi aktif selama masih aktif (BR-010)
- Update dapat meliputi: amount, wallet, category, transaction_date, note

### Acceptance Criteria
- [AC-005] User dapat mengubah transaksi aktif
- [AC-005] Update amount memengaruhi saldo wallet
- [AC-005] Update wallet memindahkan efek transaksi ke wallet baru
- [AC-005] Update category harus tetap sesuai dengan transaction type
- [AC-005] Update ditolak jika menyebabkan saldo wallet tidak valid
- [AC-005] User tidak dapat mengubah transaksi milik user lain

### Edge Cases
- User update income menjadi expense → Sistem memvalidasi ulang category dan saldo
- User update wallet pada transaksi lama → Saldo wallet lama dan baru harus disesuaikan
- Update ditolak jika menyebabkan saldo wallet tidak valid

### Dependencies
- Transaction must be active (not soft deleted)
- Wallet and category validation on update
- Balance recalculation

### Data Used
- Input: transaction_id, updated fields (amount, wallet_id, category_id, transaction_date, note)
- Output: updated transaction object, affected wallet balances

---

## Feature 6: Delete Transaction

### User Story
- As a user, I want to delete transactions so that invalid data no longer appears

### Requirements
- User dapat menghapus transaksi aktif (FR-006)
- Delete menggunakan soft delete
- Transaksi yang dihapus tidak muncul pada riwayat transaksi dan tidak dihitung pada summary
- Saldo wallet harus dikembalikan sesuai efek transaksi yang dihapus

### Specifications
- Soft delete: deleted_at timestamp set, data not permanently removed
- Balance restoration on delete

### Acceptance Criteria
- [AC-006] User dapat menghapus transaksi aktif
- [AC-006] Delete transaksi bersifat soft delete
- [AC-006] Saldo wallet disesuaikan setelah transaksi dihapus
- [AC-006] Transaksi yang dihapus tidak muncul pada history
- [AC-006] Transaksi yang dihapus tidak dihitung pada summary

### Edge Cases
- User delete transaksi income → Saldo wallet dikurangi sesuai amount income yang dihapus
- User delete transaksi expense → Saldo wallet dikembalikan sesuai amount expense yang dihapus
- Jika delete transaksi gagal → Transaksi tetap aktif

### Dependencies
- Transaction must be active
- Wallet balance recalculation
- Transaction and summary recalculation

### Data Used
- Input: transaction_id
- Output: soft-deleted transaction, restored wallet balance

---

## Feature 7: Monthly Financial Summary

### User Story
- As a user, I want to view monthly summary so that I know total income, expense, and net balance

### Requirements
- User dapat melihat summary keuangan per bulan (FR-007)
- Summary menampilkan: total income, total expense, net balance, total transaction count, expense breakdown by category, income breakdown by category

### Specifications
- Summary dihitung berdasarkan bulan dan tahun transaksi (BR-013)
- Summary dihitung dari transaksi aktif ( Assumption)
- Transaksi yang dihapus tidak dihitung pada summary (BR-011)
- Filter: bulan dan tahun

### Acceptance Criteria
- [AC-007] User dapat melihat summary berdasarkan bulan dan tahun
- [AC-007] Summary menampilkan total income
- [AC-007] Summary menampilkan total expense
- [AC-007] Summary menampilkan net balance
- [AC-007] Summary menampilkan jumlah transaksi aktif
- [AC-007] Summary menampilkan breakdown income by category
- [AC-007] Summary menampilkan breakdown expense by category
- [AC-007] Summary tidak menghitung transaksi yang sudah dihapus

### Edge Cases
- User membuka monthly summary dengan transaksi yang sudah dihapus → Sistem tidak menghitung transaksi yang sudah dihapus (G-013)
- Summary tidak memiliki data → Sistem menampilkan nilai 0 untuk income, expense, dan net balance

### Dependencies
- Transaction aggregation
- Category grouping
- Date filtering (month/year)

### Data Used
- Input: month, year
- Output: summary object with total_income, total_expense, net_balance, transaction_count, income_breakdown (by category), expense_breakdown (by category)

---

## Unclear Items (RESOLVED)

- [RESOLVED] Apakah wallet perlu mendukung update dan delete pada MVP? → Low priority. For wallet update, will track history. Only soft deletes.
- [RESOLVED] Apakah category default dapat diubah oleh user atau hanya dibaca? → Can update name only. Delete uses soft delete with warning if category is in use.
- [RESOLVED] Apakah transaction date boleh backdate tanpa batas? → Assume no limit for now.
- [RESOLVED] Apakah summary perlu disimpan sebagai snapshot atau dihitung secara real-time? → Snapshot from API, revalidate after any transaction change.
- [RESOLVED] Apakah not found untuk data user lain harus dibedakan dari forbidden? → Skip authentication for now, assume user always logged in.
- [NEEDS CLARIFICATION: Apakah saldo awal wallet boleh diubah setelah wallet memiliki transaksi?] - Open Question #6
- [RESOLVED] Apakah default category dapat dihapus? → Soft delete with warning if in use.
- [RESOLVED] Apakah user perlu melihat detail transaksi? → Assume yes, need transaction detail view.

## Assumptions Made (Frontend Decisions)

- **Navigation Pattern**: Main pages use separate screens, action pages use drawer
- **Responsive Strategy**: Mobile-first with desktop support
- **Auth**: No auth integration for now, assume user always logged in

## Gaps Summary

### Missing Acceptance Criteria
- Wallet Management: Tidak ada AC untuk update/delete wallet
- Category Management: Tidak ada AC untuk delete category
- Category Management: Tidak ada AC untuk update category
- Transaction Management: Tidak ada AC untuk view transaction detail

### Undefined Edge Cases
- User mencoba mengedit transaksi yang sudah dihapus → Tidak ada handling yang didefinisikan
- User mencoba membuat wallet dengan nama yang sudah ada → Tidak ada validasi duplikat yang didefinisikan
- User mencoba membuat category dengan nama yang sudah ada → Tidak ada validasi duplikat yang didefinisikan
- System failure saat create/update/delete transaction → Tidak ada recovery strategy yang didefinisikan
- Race condition saat concurrent transaction → Tidak ada locking mechanism yang didefinisikan

### Ambiguous Specifications
- "Transaction date tidak boleh lebih dari tanggal hari ini" - tidak ada batasan untuk backdate (Open Question #3)
- BR-008 "Expense tidak boleh membuat wallet balance menjadi negatif" - tidak ada detail apakah ini real-time check atau batch
- Summary calculation - tidak ada info apakah snapshot atau real-time (Open Question #4)
- Data isolation response - tidak ada info apakah 403 Forbidden atau 404 Not Found (Open Question #5)
