# Delivery Timeline

> Based on: docs/09-atomic-task-breakdown.md
> Generated: 2026-07-03

---

## Overview

| Metric | Value |
|--------|-------|
| Total Tasks | 56 |
| Total Estimated Hours | ~156 hours |
| Sprint Duration | 2 weeks |
| Total Sprints | 8 |
| Estimated Duration | ~4 months |

---

## Milestones

### Milestone 1: Foundation ✓
**Date**: Week 2 (End of Sprint 1)
**Status**: Foundation Ready
**Deliverables**:
- React + TypeScript project setup
- SCSS module configuration
- React Router routing structure
- TanStack Query client
- Zustand stores
- API fetch client
- All atomic components (Button, Input, Select, DatePicker, Card, etc.)
- All molecule components (FormField, AmountDisplay, Pagination, etc.)
- Layout templates (MainLayout, DrawerLayout, PageContainer)
- Validation schemas

### Milestone 2: Core MVP Features ✓
**Date**: Week 8 (End of Sprint 4-5)
**Status**: Core MVP Complete
**Deliverables**:
- Wallet Management (Create, Read, Update, Delete)
- Category Management (Create, Read, Update, Delete)
- Transaction Management (Create, Read, Update, Delete)
- All screens: /wallets, /categories, /transactions, /transactions/:id

### Milestone 3: Summary & Dashboard ✓
**Date**: Week 10 (End of Sprint 6)
**Status**: Summary Features Ready
**Deliverables**:
- Dashboard with summary cards
- Monthly summary screen
- Expense breakdown chart
- Income breakdown chart
- All screens: /, /summary

### Milestone 4: Polish & Release ✓
**Date**: Week 12 (End of Sprint 7)
**Status**: Production Ready
**Deliverables**:
- Empty states for all screens
- Global error handling
- Form error display
- Loading skeletons
- Filter edge cases

### Milestone 5: Future Enhancements
**Date**: Post-MVP
**Status**: Backlog
**Deliverables**:
- CSV export functionality
- Advanced trend charts

---

## Sprint Breakdown

### Sprint 1: Core Infrastructure (Foundation)
**Duration**: 2 weeks
**Start**: 2026-07-06
**End**: 2026-07-17
**Capacity**: ~80 hours (2 devs)
**Epic**: Epic 1

| Task | Feature | Size | Hours |
|------|---------|------|-------|
| 1.1.1 | Initialize React + TypeScript | M | 6h |
| 1.1.2 | SCSS modules & global styles | S | 3h |
| 1.1.3 | React Router setup | M | 6h |
| 1.1.4 | TanStack Query client | S | 3h |
| 1.1.5 | Zustand stores | M | 6h |
| 1.1.6 | API fetch client | S | 3h |
| 1.2.1 | Button atom | S | 3h |
| 1.2.2 | Input atom | S | 3h |
| 1.2.3 | Select atom | S | 3h |
| 1.2.4 | DatePicker atom | S | 3h |
| 1.2.5 | Card, Badge, Icon, Text, EmptyState, LoadingSpinner, Toast | M | 6h |
| 1.2.6 | Skeleton atom | XS | 1h |
| 1.3.1 | FormField molecule | S | 3h |
| 1.3.2 | AmountDisplay molecule | XS | 1h |
| 1.3.3 | Pagination, SearchInput, FilterChip, DateRangePicker | M | 6h |
| 1.4.1 | MainLayout template | M | 6h |
| 1.4.2 | DrawerLayout template | S | 3h |
| 1.4.3 | PageContainer, ListPage templates | S | 3h |
| 1.5.1 | WalletForm validation | S | 3h |
| 1.5.2 | CategoryForm validation | S | 3h |
| 1.5.3 | TransactionForm validation | M | 6h |
| | **Total** | | **~24h** |

---

### Sprint 2: Wallet Management
**Duration**: 2 weeks
**Start**: 2026-07-20
**End**: 2026-07-31
**Capacity**: ~80 hours (2 devs)
**Epic**: Epic 2
**Dependency**: Sprint 1

| Task | Feature | Size | Hours |
|------|---------|------|-------|
| 2.1.1 | WalletCard molecule | S | 3h |
| 2.1.2 | fetchWallets query hook | S | 3h |
| 2.1.3 | WalletList organism | S | 3h |
| 2.1.4 | WalletsPage | M | 6h |
| 2.2.1 | WalletForm (create) | M | 6h |
| 2.2.2 | createWallet mutation | S | 3h |
| 2.2.3 | CreateWalletDrawer | S | 3h |
| 2.3.1 | updateWallet mutation | S | 3h |
| 2.3.2 | WalletForm (edit mode) | S | 3h |
| 2.3.3 | EditWalletDrawer | S | 3h |
| 2.4.1 | deleteWallet mutation | S | 3h |
| 2.4.2 | DeleteConfirmDialog | XS | 1h |
| 2.4.3 | Delete integration | S | 3h |
| | **Total** | | **~20h** |

---

### Sprint 3: Category Management
**Duration**: 2 weeks
**Start**: 2026-08-03
**End**: 2026-08-14
**Capacity**: ~80 hours (2 devs)
**Epic**: Epic 3
**Dependency**: Sprint 1

| Task | Feature | Size | Hours |
|------|---------|------|-------|
| 3.1.1 | CategoryItem molecule | S | 3h |
| 3.1.2 | fetchCategories query hook | S | 3h |
| 3.1.3 | CategoryList organism | S | 3h |
| 3.1.4 | CategoriesPage | M | 6h |
| 3.2.1 | CategoryForm molecule | S | 3h |
| 3.2.2 | createCategory mutation | S | 3h |
| 3.2.3 | CreateCategoryDrawer | S | 3h |
| 3.3.1 | updateCategory mutation | S | 3h |
| 3.3.2 | EditCategoryDrawer | S | 3h |
| 3.4.1 | deleteCategory mutation | S | 3h |
| 3.4.2 | Delete with warning | S | 3h |
| | **Total** | | **~16h** |

---

### Sprint 4: Transaction Management (List & Create)
**Duration**: 2 weeks
**Start**: 2026-08-17
**End**: 2026-08-28
**Capacity**: ~80 hours (2 devs)
**Epic**: Epic 4 (Part 1)
**Dependency**: Sprint 2, Sprint 3

| Task | Feature | Size | Hours |
|------|---------|------|-------|
| 4.1.1 | TransactionItem molecule | S | 3h |
| 4.1.2 | FilterBar organism | M | 6h |
| 4.1.3 | fetchTransactions query hook | M | 6h |
| 4.1.4 | TransactionList organism | M | 6h |
| 4.1.5 | TransactionsPage | M | 6h |
| 4.2.1 | TransactionForm molecule | L | 12h |
| 4.2.2 | BalanceCheckBanner molecule | XS | 1h |
| 4.2.3 | createTransaction mutation | M | 6h |
| 4.2.4 | CreateTransactionDrawer | M | 6h |
| | **Total** | | **~24h** |

---

### Sprint 5: Transaction Management (Detail, Update, Delete)
**Duration**: 2 weeks
**Start**: 2026-08-31
**End**: 2026-09-11
**Capacity**: ~80 hours (2 devs)
**Epic**: Epic 4 (Part 2)
**Dependency**: Sprint 4

| Task | Feature | Size | Hours |
|------|---------|------|-------|
| 4.3.1 | fetchTransactionDetail query | S | 3h |
| 4.3.2 | TransactionDetailPage | M | 6h |
| 4.4.1 | updateTransaction mutation | M | 6h |
| 4.4.2 | TransactionForm (edit mode) | S | 3h |
| 4.4.3 | EditTransactionDrawer | M | 6h |
| 4.5.1 | deleteTransaction mutation | S | 3h |
| 4.5.2 | Delete in detail page | S | 3h |
| | **Total** | | **~16h** |

---

### Sprint 6: Summary & Dashboard
**Duration**: 2 weeks
**Start**: 2026-09-14
**End**: 2026-09-25
**Capacity**: ~80 hours (2 devs)
**Epic**: Epic 5
**Dependency**: Sprint 5

| Task | Feature | Size | Hours |
|------|---------|------|-------|
| 5.1.1 | SummaryCards molecule | M | 6h |
| 5.1.2 | fetchSummary query hook | S | 3h |
| 5.1.3 | DashboardPage | M | 6h |
| 5.2.1 | ExpenseBreakdownChart | M | 6h |
| 5.2.2 | IncomeBreakdownChart | M | 6h |
| 5.2.3 | SummaryPage | L | 12h |
| | **Total** | | **~20h** |

---

### Sprint 7: Polish & Edge Cases
**Duration**: 2 weeks
**Start**: 2026-09-28
**End**: 2026-10-09
**Capacity**: ~80 hours (2 devs)
**Epic**: Epic 6
**Dependency**: Sprint 5, Sprint 6

| Task | Feature | Size | Hours |
|------|---------|------|-------|
| 6.1.1 | Empty states | S | 3h |
| 6.2.1 | Global error handling | M | 6h |
| 6.2.2 | Form error display | S | 3h |
| 6.3.1 | Skeleton loaders | S | 3h |
| 6.4.1 | Filter edge cases | XS | 1h |
| | **Total** | | **~16h** |

---

### Sprint 8: Advanced Features (Future Scope)
**Duration**: 2 weeks
**Start**: 2026-10-12
**End**: 2026-10-23
**Capacity**: ~80 hours (2 devs)
**Epic**: Epic 7
**Dependency**: Sprint 6

| Task | Feature | Size | Hours |
|------|---------|------|-------|
| 7.1.1 | Export to CSV | L | 12h |
| 7.2.1 | Trend line chart | L | 12h |
| | **Total** | | **~20h** |

---

## Timeline View

```
2026        Jul                      Aug                      Sep                      Oct
            06  13  20  27        03  10  17  24  31        07  14  21  28        05  12  19  26
            ─── ─── ─── ───        ─── ─── ─── ─── ───        ─── ─── ─── ───        ─── ─── ─── ───
Sprint 1    [■■■■■■■■■■■■■■■■■■■■■■]
Sprint 2                                  [■■■■■■■■■■■■■■]
Sprint 3                                        [■■■■■■■■■■]
Sprint 4                                              [■■■■■■■■■■■■■■■■■■]
Sprint 5                                                        [■■■■■■■■■■]
Sprint 6                                                              [■■■■■■■■■■]
Sprint 7                                                                    [■■■■■■■■■]
Sprint 8                                                                          [■■■■■■■■■]

Milestone 1  ●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Milestone 2  ●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Milestone 3                                                                   ●━━━━━━━━━━
Milestone 4                                                                           ●━━━━━
Milestone 5                                                                                     ●━━
```

---

## Key Deliverables by Phase

### Phase 1: Foundation (Week 1-2)
- [ ] Project scaffold with TypeScript
- [ ] All atomic components ready
- [ ] Routing and state management configured
- [ ] Validation schemas in place

### Phase 2: MVP Core (Week 3-8)
- [ ] Wallets: Full CRUD with soft delete
- [ ] Categories: Full CRUD with soft delete
- [ ] Transactions: Full CRUD with filters
- [ ] All main screens functional

### Phase 3: Summary & Polish (Week 9-12)
- [ ] Dashboard with quick actions
- [ ] Monthly summary with charts
- [ ] Empty states implemented
- [ ] Error handling complete
- [ ] Loading states optimized

### Phase 4: Future Enhancements (Post-MVP)
- [ ] CSV export
- [ ] Trend analytics

---

## Resource Allocation

| Role | Sprint 1 | Sprint 2-5 | Sprint 6-7 |
|------|----------|------------|------------|
| Frontend Dev 1 | All tasks | Wallet/Transaction | Summary/Polish |
| Frontend Dev 2 | All tasks | Category/Transaction | Summary/Polish |
| Tech Lead | Code review | Code review | Code review |

---

## Risk Factors

| Risk | Impact | Mitigation |
|------|--------|------------|
| Complex TransactionForm | High | Allocate extra time (Sprint 4) |
| Chart library integration | Medium | Research libraries early |
| API contract changes | Medium | Use API mock initially |
| Performance issues | Medium | Add skeleton loaders early |

---

## Success Criteria

- [ ] All 56 tasks completed
- [ ] All acceptance criteria met
- [ ] No P0 bugs at release
- [ ] P1 bugs < 5 at release
- [ ] Lighthouse score > 80
