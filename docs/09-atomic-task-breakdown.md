# Atomic Task Breakdown

> Based on: docs/02-prd-analysis.md through docs/08-validation-and-edge-case-plan.md
> Generated: 2026-07-03

---

## Epic 1: Core Infrastructure
**Priority**: P0 — Tech stack setup, shared components, routing foundation
**Dependencies**: N/A

### Feature 1.1: Project Setup
**Priority**: P0 — Foundation for all features
**Feature Dependencies**: N/A

#### Task 1.1.1: Initialize React project with TypeScript
- **Type**: setup
- **Size**: M
- **Priority**: P0
- **References**:
  - PRD: Project foundation (03-frontend-requirement-mapping.md)
  - Components: Base setup (03-frontend-requirement-mapping.md)
- **Inputs**: Node.js, package manager
- **Outputs**: `package.json`, `tsconfig.json`, project structure
- **Acceptance Criteria**:
  - React app with TypeScript compiles without errors
  - Project structure follows atomic design pattern
- **Dependencies**: N/A

#### Task 1.1.2: Configure SCSS modules and global styles
- **Type**: setup
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Styling approach (03-frontend-requirement-mapping.md)
  - Components: SCSS Module Structure (06-component-and-ui-plan.md)
- **Inputs**: `_variables.scss`, `_mixins.scss`, `_typography.scss`
- **Outputs**: `src/styles/` directory with foundation files
- **Acceptance Criteria**:
  - Global SCSS variables available (colors, breakpoints, spacing)
  - Mixins for responsive design working
- **Dependencies**: Task 1.1.1

#### Task 1.1.3: Set up React Router with route structure
- **Type**: setup
- **Size**: M
- **Priority**: P0
- **References**:
  - PRD: Routing (03-frontend-requirement-mapping.md)
  - Components: Routes (04-screen-route-mapping.md)
- **Inputs**: React Router v6, route definitions
- **Outputs**: `src/App.tsx`, route configuration
- **Acceptance Criteria**:
  - Routes match defined paths: `/`, `/wallets`, `/categories`, `/transactions`, `/transactions/:id`, `/summary`
- **Dependencies**: Task 1.1.1

#### Task 1.1.4: Configure TanStack Query client
- **Type**: setup
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Data fetching (03-frontend-requirement-mapping.md)
  - API: Query keys factory (05-state-data-flow-plan.md)
- **Inputs**: TanStack Query package
- **Outputs**: `src/lib/query/` client configuration
- **Acceptance Criteria**:
  - Query client with default stale times configured
  - Query keys factory exported
- **Dependencies**: Task 1.1.1

#### Task 1.1.5: Set up Zustand stores (UI Store, Date Store)
- **Type**: setup
- **Size**: M
- **Priority**: P0
- **References**:
  - PRD: State management (03-frontend-requirement-mapping.md)
  - Components: Stores (05-state-data-flow-plan.md)
- **Inputs**: Zustand package
- **Outputs**: `src/stores/uiStore.ts`, `src/stores/dateStore.ts`
- **Acceptance Criteria**:
  - UIStore with drawer state management
  - DateStore with month/year selection
- **Dependencies**: Task 1.1.1

#### Task 1.1.6: Implement API fetch client wrapper
- **Type**: setup
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: API Client (03-frontend-requirement-mapping.md)
  - API: Fetch wrapper (07-api-integration-plan.md)
- **Inputs**: Native fetch API
- **Outputs**: `src/lib/api/fetch.ts`, `src/lib/api/client.ts`
- **Acceptance Criteria**:
  - Base URL configured to `/api/v1`
  - Error handling with ApiError format
- **Dependencies**: Task 1.1.1

### Feature 1.2: Shared UI Components (Atoms)
**Priority**: P0 — Foundation for all UI
**Feature Dependencies**: Task 1.1.2

#### Task 1.2.1: Implement Button atom
- **Type**: component
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Base components (03-frontend-requirement-mapping.md)
  - Components: Button (06-component-and-ui-plan.md)
- **Inputs**: Button base component
- **Outputs**: `src/components/atoms/Button/Button.tsx`, `Button.module.scss`
- **Acceptance Criteria**:
  - Variants: primary, secondary, danger, ghost
  - Sizes: sm, md, lg
  - Loading and disabled states
- **Dependencies**: Task 1.1.2

#### Task 1.2.2: Implement Input atom
- **Type**: component
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Form components (03-frontend-requirement-mapping.md)
  - Components: Input (06-component-and-ui-plan.md)
- **Inputs**: Input base component
- **Outputs**: `src/components/atoms/Input/Input.tsx`, `Input.module.scss`
- **Acceptance Criteria**:
  - Text, number, and search types
  - Error state display
  - Label and helper text support
- **Dependencies**: Task 1.1.2

#### Task 1.2.3: Implement Select atom
- **Type**: component
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Form components (03-frontend-requirement-mapping.md)
  - Components: Select (06-component-and-ui-plan.md)
- **Inputs**: Select base component
- **Outputs**: `src/components/atoms/Select/Select.tsx`, `Select.module.scss`
- **Acceptance Criteria**:
  - Options array support
  - Selected value binding
  - Error state display
- **Dependencies**: Task 1.1.2

#### Task 1.2.4: Implement DatePicker atom
- **Type**: component
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Form components (03-frontend-requirement-mapping.md)
  - Components: DatePicker (06-component-and-ui-plan.md)
- **Inputs**: DatePicker base component
- **Outputs**: `src/components/atoms/DatePicker/DatePicker.tsx`, `DatePicker.module.scss`
- **Acceptance Criteria**:
  - maxDate constraint support (for transaction date ≤ today)
  - Value and onChange handlers
- **Dependencies**: Task 1.1.2

#### Task 1.2.5: Implement Card, Badge, Icon, Text, EmptyState, LoadingSpinner, Toast atoms
- **Type**: component
- **Size**: M
- **Priority**: P0
- **References**:
  - PRD: Base components (03-frontend-requirement-mapping.md)
  - Components: Atoms list (06-component-and-ui-plan.md)
- **Inputs**: Atomic design base components
- **Outputs**: `src/components/atoms/` directory with all atoms
- **Acceptance Criteria**:
  - All atoms with proper styling
  - Ready for molecule composition
- **Dependencies**: Task 1.1.2, Task 1.2.1

#### Task 1.2.6: Implement Skeleton atom
- **Type**: component
- **Size**: XS
- **Priority**: P0
- **References**:
  - PRD: Loading states (03-frontend-requirement-mapping.md)
  - Components: Skeleton (06-component-and-ui-plan.md)
- **Inputs**: Skeleton base component
- **Outputs**: `src/components/atoms/Skeleton/Skeleton.tsx`
- **Acceptance Criteria**:
  - Variants: text, circular, rectangular
  - Animation support
  - Configurable width/height
- **Dependencies**: Task 1.1.2

### Feature 1.3: Shared UI Components (Molecules)
**Priority**: P0 — Composable components
**Feature Dependencies**: Feature 1.2

#### Task 1.3.1: Implement FormField molecule
- **Type**: component
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Form components (03-frontend-requirement-mapping.md)
  - Components: FormField (06-component-and-ui-plan.md)
- **Inputs**: Label, Input/Select/DatePicker, Error atoms
- **Outputs**: `src/components/molecules/FormField/FormField.tsx`
- **Acceptance Criteria**:
  - Label + input + error message composition
  - Reusable across all forms
- **Dependencies**: Task 1.2.1, Task 1.2.2, Task 1.2.3, Task 1.2.4

#### Task 1.3.2: Implement AmountDisplay molecule
- **Type**: component
- **Size**: XS
- **Priority**: P0
- **References**:
  - PRD: Currency display (03-frontend-requirement-mapping.md)
  - Components: AmountDisplay (06-component-and-ui-plan.md)
- **Inputs**: Text atom, color variant
- **Outputs**: `src/components/molecules/AmountDisplay/AmountDisplay.tsx`
- **Acceptance Criteria**:
  - Formatted currency display (IDR)
  - Color variants for income/expense
- **Dependencies**: Task 1.2.5

#### Task 1.3.3: Implement Pagination, SearchInput, FilterChip, DateRangePicker molecules
- **Type**: component
- **Size**: M
- **Priority**: P0
- **References**:
  - PRD: Filter components (03-frontend-requirement-mapping.md)
  - Components: Pagination, SearchInput, FilterChip, DateRangePicker (06-component-and-ui-plan.md)
- **Inputs**: Basic atoms composition
- **Outputs**: `src/components/molecules/` directory
- **Acceptance Criteria**:
  - SearchInput with clear button
  - DateRangePicker with from/to dates
  - Pagination with prev/next
  - FilterChip with remove capability
- **Dependencies**: Task 1.2.5

### Feature 1.4: Layout & Navigation
**Priority**: P0 — App shell
**Feature Dependencies**: Feature 1.3

#### Task 1.4.1: Implement MainLayout template
- **Type**: component
- **Size**: M
- **Priority**: P0
- **References**:
  - PRD: App shell (03-frontend-requirement-mapping.md)
  - Components: MainLayout (06-component-and-ui-plan.md)
  - Navigation: Bottom nav (04-screen-route-mapping.md)
- **Inputs**: Header, BottomNav, Outlet
- **Outputs**: `src/components/templates/MainLayout/MainLayout.tsx`
- **Acceptance Criteria**:
  - Header with logo and profile
  - Bottom navigation with 5 tabs
  - Content outlet
- **Dependencies**: Task 1.3.1

#### Task 1.4.2: Implement DrawerLayout template
- **Type**: component
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Drawer pattern (03-frontend-requirement-mapping.md)
  - Components: DrawerLayout (06-component-and-ui-plan.md)
- **Inputs**: Drawer overlay component
- **Outputs**: `src/components/templates/DrawerLayout/DrawerLayout.tsx`
- **Acceptance Criteria**:
  - Slide-in drawer from right
  - Overlay backdrop
  - Close on outside click
- **Dependencies**: Task 1.3.1

#### Task 1.4.3: Implement PageContainer and ListPage templates
- **Type**: component
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Page layouts (03-frontend-requirement-mapping.md)
  - Components: PageContainer, ListPage (06-component-and-ui-plan.md)
- **Inputs**: Basic container components
- **Outputs**: `src/components/templates/` directory
- **Acceptance Criteria**:
  - PageContainer with header slot
  - ListPage with FAB slot
- **Dependencies**: Task 1.4.1

### Feature 1.5: Validation Schemas
**Priority**: P0 — Form validation foundation
**Feature Dependencies**: N/A

#### Task 1.5.1: Implement WalletForm validation schema
- **Type**: config
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Wallet fields validation (02-prd-analysis.md, Feature 1)
  - Validation: walletSchema (08-validation-and-edge-case-plan.md)
  - API: CreateWalletDTO (07-api-integration-plan.md)
- **Inputs**: Yup package
- **Outputs**: `src/lib/validation/walletSchema.ts`
- **Acceptance Criteria**:
  - name: required, 1-50 chars
  - type: required, oneOf ['cash', 'bank', 'e-wallet']
  - initial_balance: required, >= 0, integer
- **Dependencies**: Task 1.1.1

#### Task 1.5.2: Implement CategoryForm validation schema
- **Type**: config
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Category fields validation (02-prd-analysis.md, Feature 2)
  - Validation: categorySchema (08-validation-and-edge-case-plan.md)
  - API: CreateCategoryDTO (07-api-integration-plan.md)
- **Inputs**: Yup package
- **Outputs**: `src/lib/validation/categorySchema.ts`
- **Acceptance Criteria**:
  - name: required, 1-50 chars
  - type: required, oneOf ['income', 'expense']
- **Dependencies**: Task 1.5.1

#### Task 1.5.3: Implement TransactionForm validation schema
- **Type**: config
- **Size**: M
- **Priority**: P0
- **References**:
  - PRD: Transaction fields validation (02-prd-analysis.md, Feature 3)
  - Validation: transactionSchema (08-validation-and-edge-case-plan.md)
  - API: CreateTransactionDTO (07-api-integration-plan.md)
- **Inputs**: Yup package
- **Outputs**: `src/lib/validation/transactionSchema.ts`
- **Acceptance Criteria**:
  - type: required, oneOf ['income', 'expense']
  - wallet_id: required, string
  - category_id: required, string
  - amount: required, > 0, integer
  - transaction_date: required, max = today
  - note: optional, max 500 chars
- **Dependencies**: Task 1.5.2

---

## Epic 2: Wallet Management
**Priority**: P0 — Core MVP feature (FR-001, AC-001)
**Dependencies**: Epic 1 (Core Infrastructure)

### Feature 2.1: Wallet List Screen
**Priority**: P0 — Primary view for wallets
**Feature Dependencies**: N/A

#### Task 2.1.1: Create WalletCard molecule
- **Type**: component
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Wallet card display (02-prd-analysis.md, Feature 1)
  - Components: WalletCard (06-component-and-ui-plan.md)
  - API: GET /wallets response (07-api-integration-plan.md)
- **Inputs**: WalletCard design
- **Outputs**: `src/features/wallets/components/WalletCard/WalletCard.tsx`
- **Acceptance Criteria**:
  - Display wallet name, type badge, current balance
  - Edit and delete action buttons
- **Dependencies**: Task 1.3.2

#### Task 2.1.2: Implement fetchWallets query hook
- **Type**: feature
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: View wallets (02-prd-analysis.md, AC-001)
  - API: GET /wallets (07-api-integration-plan.md)
  - State: wallets query (05-state-data-flow-plan.md)
- **Inputs**: Query keys, API client
- **Outputs**: `src/features/wallets/api/fetchWallets.ts`
- **Acceptance Criteria**:
  - Returns wallet[]
  - Uses query key ['wallets']
- **Dependencies**: Task 1.1.4, Task 1.1.6

#### Task 2.1.3: Create WalletList organism
- **Type**: component
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Wallet list view (02-prd-analysis.md, Feature 1)
  - Components: WalletList (06-component-and-ui-plan.md)
- **Inputs**: WalletCard, EmptyState, LoadingSpinner
- **Outputs**: `src/features/wallets/components/WalletList/WalletList.tsx`
- **Acceptance Criteria**:
  - Grid of wallet cards
  - Loading skeleton state
  - Empty state when no wallets
- **Dependencies**: Task 2.1.1, Task 2.1.2

#### Task 2.1.4: Create WalletsPage with TanStack Query integration
- **Type**: feature
- **Size**: M
- **Priority**: P0
- **References**:
  - PRD: View own wallets only (02-prd-analysis.md, AC-001)
  - Screen: /wallets route (04-screen-route-mapping.md)
  - Component: WalletsPage (04-screen-route-mapping.md)
- **Inputs**: WalletList, page layout
- **Outputs**: `src/pages/WalletsPage/WalletsPage.tsx`
- **Acceptance Criteria**:
  - Fetches and displays user wallets
  - Shows loading state
  - Handles empty state
- **Dependencies**: Task 2.1.3, Task 1.4.3

### Feature 2.2: Create Wallet
**Priority**: P0 — AC-001
**Feature Dependencies**: Feature 2.1

#### Task 2.2.1: Create WalletForm molecule (create mode)
- **Type**: component
- **Size**: M
- **Priority**: P0
- **References**:
  - PRD: Create wallet requirements (02-prd-analysis.md, Feature 1)
  - Components: WalletForm (06-component-and-ui-plan.md)
  - Validation: walletSchema (08-validation-and-edge-case-plan.md)
- **Inputs**: FormField atoms, WalletFormValues
- **Outputs**: `src/features/wallets/components/WalletForm/WalletForm.tsx`
- **Acceptance Criteria**:
  - Fields: name, type, initial_balance
  - React Hook Form integration
  - Yup validation
- **Dependencies**: Task 1.3.1, Task 1.5.1

#### Task 2.2.2: Implement createWallet mutation
- **Type**: feature
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Create wallet (02-prd-analysis.md, AC-001)
  - API: POST /wallets (07-api-integration-plan.md)
  - State: create mutation (05-state-data-flow-plan.md)
- **Inputs**: CreateWalletDTO
- **Outputs**: `src/features/wallets/api/createWallet.ts`
- **Acceptance Criteria**:
  - POST to /wallets
  - Return created wallet
  - Handle validation errors
- **Dependencies**: Task 1.1.6, Task 1.5.1

#### Task 2.2.3: Create CreateWalletDrawer with form integration
- **Type**: component
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Drawer pattern (03-frontend-requirement-mapping.md)
  - Drawer: CreateWalletDrawer (04-screen-route-mapping.md)
  - UI: DrawerLayout (06-component-and-ui-plan.md)
- **Inputs**: WalletForm, mutation, drawer
- **Outputs**: `src/features/wallets/components/CreateWalletDrawer/CreateWalletDrawer.tsx`
- **Acceptance Criteria**:
  - Opens from FAB click
  - Form submission triggers mutation
  - Invalidates ['wallets'] on success
  - Close drawer on success
- **Dependencies**: Task 2.2.1, Task 2.2.2, Task 1.4.2

### Feature 2.3: Edit Wallet
**Priority**: P0 — AC-001 (soft update)
**Feature Dependencies**: Feature 2.2

#### Task 2.3.1: Implement updateWallet mutation
- **Type**: feature
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Wallet update (02-prd-analysis.md, Unclear Items RESOLVED)
  - API: PATCH /wallets/:id (07-api-integration-plan.md)
- **Inputs**: walletId, UpdateWalletDTO
- **Outputs**: `src/features/wallets/api/updateWallet.ts`
- **Acceptance Criteria**:
  - PATCH to /wallets/:id
  - Track history (soft update)
  - Return updated wallet
- **Dependencies**: Task 2.2.2

#### Task 2.3.2: Update WalletForm for edit mode
- **Type**: component
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Edit wallet (02-prd-analysis.md, Feature 1)
  - Components: WalletForm edit mode (06-component-and-ui-plan.md)
- **Inputs**: WalletForm, initialValues prop
- **Outputs**: `src/features/wallets/components/WalletForm/WalletForm.tsx` (updated)
- **Acceptance Criteria**:
  - mode: 'create' | 'edit' prop
  - Pre-fill form with existing wallet data
- **Dependencies**: Task 2.2.1, Task 2.3.1

#### Task 2.3.3: Create EditWalletDrawer
- **Type**: component
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Drawer pattern (03-frontend-requirement-mapping.md)
  - Drawer: EditWalletDrawer (04-screen-route-mapping.md)
- **Inputs**: WalletForm edit mode, mutation
- **Outputs**: `src/features/wallets/components/EditWalletDrawer/EditWalletDrawer.tsx`
- **Acceptance Criteria**:
  - Opens from wallet card edit button
  - Receives wallet data via drawerData
  - Updates wallet on submit
- **Dependencies**: Task 2.3.1, Task 2.3.2, Task 1.4.2

### Feature 2.4: Delete Wallet
**Priority**: P0 — Soft delete
**Feature Dependencies**: Feature 2.3

#### Task 2.4.1: Implement deleteWallet mutation
- **Type**: feature
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Soft delete (02-prd-analysis.md, Unclear Items RESOLVED)
  - API: DELETE /wallets/:id (07-api-integration-plan.md)
  - Edge case: Wallet with transactions (08-validation-and-edge-case-plan.md)
- **Inputs**: walletId
- **Outputs**: `src/features/wallets/api/deleteWallet.ts`
- **Acceptance Criteria**:
  - Soft delete (deleted_at set)
  - Warning if wallet has transactions
  - Return success
- **Dependencies**: Task 2.3.1

#### Task 2.4.2: Create DeleteConfirmDialog molecule
- **Type**: component
- **Size**: XS
- **Priority**: P0
- **References**:
  - PRD: Confirmation for delete (02-prd-analysis.md, Feature 6)
  - Components: DeleteConfirmDialog (06-component-and-ui-plan.md)
- **Inputs**: Dialog overlay, confirm/cancel buttons
- **Outputs**: `src/components/molecules/DeleteConfirmDialog/DeleteConfirmDialog.tsx`
- **Acceptance Criteria**:
  - Title, message, confirm, cancel buttons
  - Danger variant for confirm button
- **Dependencies**: Task 1.2.1

#### Task 2.4.3: Integrate delete with confirmation
- **Type**: feature
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Delete wallet (02-prd-analysis.md, Feature 1)
  - UI: Delete confirmation (04-screen-route-mapping.md)
- **Inputs**: WalletCard, DeleteConfirmDialog, mutation
- **Outputs**: `src/features/wallets/components/WalletCard/WalletCard.tsx` (updated)
- **Acceptance Criteria**:
  - Click delete shows confirmation
  - Confirm triggers soft delete
  - Invalidates queries on success
- **Dependencies**: Task 2.1.1, Task 2.4.1, Task 2.4.2

---

## Epic 3: Category Management
**Priority**: P0 — Core MVP feature (FR-002, AC-002)
**Dependencies**: Epic 1 (Core Infrastructure)

### Feature 3.1: Category List Screen
**Priority**: P0 — View and manage categories
**Feature Dependencies**: N/A

#### Task 3.1.1: Create CategoryItem molecule
- **Type**: component
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Category display (02-prd-analysis.md, Feature 2)
  - Components: CategoryItem (06-component-and-ui-plan.md)
  - API: GET /categories response (07-api-integration-plan.md)
- **Inputs**: CategoryItem design
- **Outputs**: `src/features/categories/components/CategoryItem/CategoryItem.tsx`
- **Acceptance Criteria**:
  - Display category name, type badge
  - Edit and delete action buttons
  - is_default indicator
- **Dependencies**: Task 1.3.2

#### Task 3.1.2: Implement fetchCategories query hook
- **Type**: feature
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: View categories (02-prd-analysis.md, AC-002)
  - API: GET /categories (07-api-integration-plan.md)
  - State: categories query (05-state-data-flow-plan.md)
- **Inputs**: Query keys, API client, type filter
- **Outputs**: `src/features/categories/api/fetchCategories.ts`
- **Acceptance Criteria**:
  - Returns category[]
  - Optional type filter (income/expense)
  - Query key ['categories'] or ['categories', type]
- **Dependencies**: Task 1.1.4, Task 1.1.6

#### Task 3.1.3: Create CategoryList organism
- **Type**: component
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Category list view (02-prd-analysis.md, Feature 2)
  - Components: CategoryList (06-component-and-ui-plan.md)
- **Inputs**: CategoryItem, EmptyState, Tab
- **Outputs**: `src/features/categories/components/CategoryList/CategoryList.tsx`
- **Acceptance Criteria**:
  - Grouped by type (income/expense tabs)
  - Loading skeleton state
  - Empty state for each tab
- **Dependencies**: Task 3.1.1, Task 3.1.2

#### Task 3.1.4: Create CategoriesPage with tabs
- **Type**: feature
- **Size**: M
- **Priority**: P0
- **References**:
  - PRD: View categories (02-prd-analysis.md, AC-002)
  - Screen: /categories route (04-screen-route-mapping.md)
  - Component: CategoriesPage (04-screen-route-mapping.md)
- **Inputs**: CategoryList, page layout, tabs
- **Outputs**: `src/pages/CategoriesPage/CategoriesPage.tsx`
- **Acceptance Criteria**:
  - Tab switcher for income/expense
  - Fetches categories by type
  - Shows loading and empty states
- **Dependencies**: Task 3.1.3, Task 1.4.3

### Feature 3.2: Create Category
**Priority**: P0 — AC-002
**Feature Dependencies**: Feature 3.1

#### Task 3.2.1: Create CategoryForm molecule
- **Type**: component
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Create category (02-prd-analysis.md, Feature 2)
  - Components: CategoryForm (06-component-and-ui-plan.md)
  - Validation: categorySchema (08-validation-and-edge-case-plan.md)
- **Inputs**: FormField atoms, CategoryFormValues
- **Outputs**: `src/features/categories/components/CategoryForm/CategoryForm.tsx`
- **Acceptance Criteria**:
  - Field: name only
  - Type fixed from current tab
  - React Hook Form integration
- **Dependencies**: Task 1.3.1, Task 1.5.2

#### Task 3.2.2: Implement createCategory mutation
- **Type**: feature
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Create category (02-prd-analysis.md, AC-002)
  - API: POST /categories (07-api-integration-plan.md)
  - State: create mutation (05-state-data-flow-plan.md)
- **Inputs**: CreateCategoryDTO
- **Outputs**: `src/features/categories/api/createCategory.ts`
- **Acceptance Criteria**:
  - POST to /categories
  - Return created category
- **Dependencies**: Task 1.1.6, Task 1.5.2

#### Task 3.2.3: Create CreateCategoryDrawer
- **Type**: component
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Drawer pattern (03-frontend-requirement-mapping.md)
  - Drawer: CreateCategoryDrawer (04-screen-route-mapping.md)
- **Inputs**: CategoryForm, mutation, drawer
- **Outputs**: `src/features/categories/components/CreateCategoryDrawer/CreateCategoryDrawer.tsx`
- **Acceptance Criteria**:
  - Opens from FAB click
  - Type fixed from current tab
  - Invalidates ['categories'] on success
- **Dependencies**: Task 3.2.1, Task 3.2.2, Task 1.4.2

### Feature 3.3: Edit Category
**Priority**: P0 — Update name only
**Feature Dependencies**: Feature 3.2

#### Task 3.3.1: Implement updateCategory mutation
- **Type**: feature
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Update category (02-prd-analysis.md, Unclear Items RESOLVED)
  - API: PATCH /categories/:id (07-api-integration-plan.md)
- **Inputs**: categoryId, UpdateCategoryDTO (name only)
- **Outputs**: `src/features/categories/api/updateCategory.ts`
- **Acceptance Criteria**:
  - PATCH to /categories/:id
  - Only name field updateable
  - Return updated category
- **Dependencies**: Task 3.2.2

#### Task 3.3.2: Create EditCategoryDrawer
- **Type**: component
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Edit category (02-prd-analysis.md, Feature 2)
  - Drawer: EditCategoryDrawer (04-screen-route-mapping.md)
- **Inputs**: CategoryForm, mutation
- **Outputs**: `src/features/categories/components/EditCategoryDrawer/EditCategoryDrawer.tsx`
- **Acceptance Criteria**:
  - Opens from category edit button
  - Pre-fill name only
  - Update on submit
- **Dependencies**: Task 3.2.1, Task 3.3.1, Task 1.4.2

### Feature 3.4: Delete Category
**Priority**: P0 — Soft delete with warning
**Feature Dependencies**: Feature 3.3

#### Task 3.4.1: Implement deleteCategory mutation
- **Type**: feature
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Soft delete with warning (02-prd-analysis.md, Unclear Items RESOLVED)
  - API: DELETE /categories/:id (07-api-integration-plan.md)
  - Edge case: Category in use (08-validation-and-edge-case-plan.md)
- **Inputs**: categoryId
- **Outputs**: `src/features/categories/api/deleteCategory.ts`
- **Acceptance Criteria**:
  - Soft delete (deleted_at set)
  - Warning if category is in use
  - Return success
- **Dependencies**: Task 3.3.1

#### Task 3.4.2: Integrate delete with warning
- **Type**: feature
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Delete category (02-prd-analysis.md, Feature 2)
  - Edge case: Warning if in use (08-validation-and-edge-case-plan.md)
- **Inputs**: CategoryItem, DeleteConfirmDialog, mutation
- **Outputs**: `src/features/categories/components/CategoryItem/CategoryItem.tsx` (updated)
- **Acceptance Criteria**:
  - Show warning if category has transactions
  - Confirm or cancel options
  - Invalidates queries on success
- **Dependencies**: Task 3.1.1, Task 3.4.1, Task 2.4.2

---

## Epic 4: Transaction Management
**Priority**: P0 — Core MVP feature (FR-003 to FR-006, AC-003 to AC-006)
**Dependencies**: Epic 2 (Wallet), Epic 3 (Category)

### Feature 4.1: Transaction List Screen
**Priority**: P0 — View transaction history
**Feature Dependencies**: N/A

#### Task 4.1.1: Create TransactionItem molecule
- **Type**: component
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Transaction display (02-prd-analysis.md, Feature 4)
  - Components: TransactionItem (06-component-and-ui-plan.md)
  - API: GET /transactions response (07-api-integration-plan.md)
- **Inputs**: TransactionItem design
- **Outputs**: `src/features/transactions/components/TransactionItem/TransactionItem.tsx`
- **Acceptance Criteria**:
  - Display amount, date, note, category
  - Income (green) / Expense (red) color
  - Tap to view detail
- **Dependencies**: Task 1.3.2

#### Task 4.1.2: Implement FilterBar organism
- **Type**: component
- **Size**: M
- **Priority**: P0
- **References**:
  - PRD: Filter transactions (02-prd-analysis.md, AC-004)
  - Components: FilterBar (06-component-and-ui-plan.md)
  - UI: Filter controls (04-screen-route-mapping.md)
- **Inputs**: DateRangePicker, Select, SearchInput
- **Outputs**: `src/features/transactions/components/FilterBar/FilterBar.tsx`
- **Acceptance Criteria**:
  - Date range filter
  - Type filter (all/income/expense)
  - Wallet filter
  - Category filter
  - Note keyword search
- **Dependencies**: Task 1.3.3, Task 3.1.2

#### Task 4.1.3: Implement fetchTransactions query hook
- **Type**: feature
- **Size**: M
- **Priority**: P0
- **References**:
  - PRD: View transactions (02-prd-analysis.md, AC-004)
  - API: GET /transactions (07-api-integration-plan.md)
  - State: transactions query (05-state-data-flow-plan.md)
- **Inputs**: TransactionFilters, pagination
- **Outputs**: `src/features/transactions/api/fetchTransactions.ts`
- **Acceptance Criteria**:
  - Filter params: date_from, date_to, type, wallet_id, category_id, keyword
  - Pagination: page, limit
  - Query key ['transactions', filters]
- **Dependencies**: Task 1.1.4, Task 1.1.6

#### Task 4.1.4: Create TransactionList organism
- **Type**: component
- **Size**: M
- **Priority**: P0
- **References**:
  - PRD: Transaction list view (02-prd-analysis.md, Feature 4)
  - Components: TransactionList (06-component-and-ui-plan.md)
- **Inputs**: TransactionItem, EmptyState, Pagination
- **Outputs**: `src/features/transactions/components/TransactionList/TransactionList.tsx`
- **Acceptance Criteria**:
  - Paginated list
  - Filter chips display active filters
  - Loading skeleton
  - Empty state
- **Dependencies**: Task 4.1.1, Task 4.1.2, Task 4.1.3

#### Task 4.1.5: Create TransactionsPage
- **Type**: feature
- **Size**: M
- **Priority**: P0
- **References**:
  - PRD: View transaction history (02-prd-analysis.md, AC-004)
  - Screen: /transactions route (04-screen-route-mapping.md)
  - Component: TransactionsPage (04-screen-route-mapping.md)
- **Inputs**: FilterBar, TransactionList, page layout
- **Outputs**: `src/pages/TransactionsPage/TransactionsPage.tsx`
- **Acceptance Criteria**:
  - Filter bar at top
  - Transaction list below
  - FAB for create
  - URL sync for filters
- **Dependencies**: Task 4.1.4, Task 1.4.3, Task 1.1.5

### Feature 4.2: Create Transaction
**Priority**: P0 — AC-003
**Feature Dependencies**: Feature 4.1

#### Task 4.2.1: Create TransactionForm molecule
- **Type**: component
- **Size**: L
- **Priority**: P0
- **References**:
  - PRD: Create transaction (02-prd-analysis.md, Feature 3)
  - Components: TransactionForm (06-component-and-ui-plan.md)
  - Validation: transactionSchema (08-validation-and-edge-case-plan.md)
- **Inputs**: FormField atoms, TransactionFormValues
- **Outputs**: `src/features/transactions/components/TransactionForm/TransactionForm.tsx`
- **Acceptance Criteria**:
  - Fields: type toggle, wallet_id, category_id, amount, date, note
  - Category filtered by type
  - Balance check for expense
  - React Hook Form + Yup
- **Dependencies**: Task 1.3.1, Task 1.5.3, Task 2.1.2, Task 3.1.2

#### Task 4.2.2: Create BalanceCheckBanner molecule
- **Type**: component
- **Size**: XS
- **Priority**: P0
- **References**:
  - PRD: Insufficient balance (02-prd-analysis.md, AC-003, edge case)
  - Components: BalanceCheckBanner (06-component-and-ui-plan.md)
- **Inputs**: Current balance, expense amount
- **Outputs**: `src/components/molecules/BalanceCheckBanner/BalanceCheckBanner.tsx`
- **Acceptance Criteria**:
  - Show warning if expense > balance
  - Show error if would cause negative balance
- **Dependencies**: Task 1.2.5

#### Task 4.2.3: Implement createTransaction mutation
- **Type**: feature
- **Size**: M
- **Priority**: P0
- **References**:
  - PRD: Create transaction (02-prd-analysis.md, AC-003)
  - API: POST /transactions (07-api-integration-plan.md)
  - State: create mutation (05-state-data-flow-plan.md)
- **Inputs**: CreateTransactionDTO
- **Outputs**: `src/features/transactions/api/createTransaction.ts`
- **Acceptance Criteria**:
  - POST to /transactions
  - Return transaction with updated wallet balance
  - Handle: insufficient balance, category mismatch, future date
- **Dependencies**: Task 1.1.6, Task 1.5.3

#### Task 4.2.4: Create CreateTransactionDrawer
- **Type**: component
- **Size**: M
- **Priority**: P0
- **References**:
  - PRD: Drawer pattern (03-frontend-requirement-mapping.md)
  - Drawer: CreateTransactionDrawer (04-screen-route-mapping.md)
  - Quick action: Dashboard buttons (04-screen-route-mapping.md)
- **Inputs**: TransactionForm, BalanceCheckBanner, mutation
- **Outputs**: `src/features/transactions/components/CreateTransactionDrawer/CreateTransactionDrawer.tsx`
- **Acceptance Criteria**:
  - Opens from FAB or dashboard quick action
  - Type toggle (income/expense)
  - Invalidates ['transactions'], ['wallets'], ['summary'] on success
- **Dependencies**: Task 4.2.1, Task 4.2.2, Task 4.2.3, Task 1.4.2

### Feature 4.3: Transaction Detail
**Priority**: P0 — View single transaction
**Feature Dependencies**: Feature 4.1

#### Task 4.3.1: Implement fetchTransactionDetail query hook
- **Type**: feature
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: View detail (02-prd-analysis.md, Gaps Summary)
  - API: GET /transactions/:id (07-api-integration-plan.md)
  - State: transaction-detail query (05-state-data-flow-plan.md)
- **Inputs**: transactionId
- **Outputs**: `src/features/transactions/api/fetchTransactionDetail.ts`
- **Acceptance Criteria**:
  - Query key ['transaction-detail', id]
  - Returns transaction with wallet and category
- **Dependencies**: Task 1.1.4, Task 1.1.6

#### Task 4.3.2: Create TransactionDetailPage
- **Type**: feature
- **Size**: M
- **Priority**: P0
- **References**:
  - PRD: View transaction detail (02-prd-analysis.md, Feature 4)
  - Screen: /transactions/:id route (04-screen-route-mapping.md)
  - Component: TransactionDetailPage (04-screen-route-mapping.md)
- **Inputs**: Detail view layout, fetchTransactionDetail
- **Outputs**: `src/pages/TransactionDetailPage/TransactionDetailPage.tsx`
- **Acceptance Criteria**:
  - Display all transaction fields
  - Edit and delete action buttons
  - Back navigation
- **Dependencies**: Task 4.3.1, Task 1.4.3

### Feature 4.4: Update Transaction
**Priority**: P0 — AC-005
**Feature Dependencies**: Feature 4.3

#### Task 4.4.1: Implement updateTransaction mutation
- **Type**: feature
- **Size**: M
- **Priority**: P0
- **References**:
  - PRD: Update transaction (02-prd-analysis.md, AC-005)
  - API: PATCH /transactions/:id (07-api-integration-plan.md)
  - State: update mutation (05-state-data-flow-plan.md)
  - Edge cases (08-validation-and-edge-case-plan.md)
- **Inputs**: transactionId, updated fields
- **Outputs**: `src/features/transactions/api/updateTransaction.ts`
- **Acceptance Criteria**:
  - PATCH to /transactions/:id
  - Validate new balance if wallet/amount changes
  - Return updated transaction with affected wallet balances
- **Dependencies**: Task 4.2.3

#### Task 4.4.2: Update TransactionForm for edit mode
- **Type**: component
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Edit transaction (02-prd-analysis.md, Feature 5)
  - Components: TransactionForm edit mode (06-component-and-ui-plan.md)
- **Inputs**: TransactionForm, initialValues prop
- **Outputs**: `src/features/transactions/components/TransactionForm/TransactionForm.tsx` (updated)
- **Acceptance Criteria**:
  - Pre-fill form with existing data
  - Show balance preview on amount/ wallet change
- **Dependencies**: Task 4.2.1, Task 4.4.1

#### Task 4.4.3: Create EditTransactionDrawer
- **Type**: component
- **Size**: M
- **Priority**: P0
- **References**:
  - PRD: Drawer pattern (03-frontend-requirement-mapping.md)
  - Drawer: EditTransactionDrawer (04-screen-route-mapping.md)
- **Inputs**: TransactionForm edit mode, mutation
- **Outputs**: `src/features/transactions/components/EditTransactionDrawer/EditTransactionDrawer.tsx`
- **Acceptance Criteria**:
  - Opens from transaction detail or list
  - Pre-fill all fields
  - Invalidates related queries on success
- **Dependencies**: Task 4.4.1, Task 4.4.2, Task 1.4.2

### Feature 4.5: Delete Transaction
**Priority**: P0 — AC-006, soft delete
**Feature Dependencies**: Feature 4.4

#### Task 4.5.1: Implement deleteTransaction mutation
- **Type**: feature
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Delete transaction (02-prd-analysis.md, AC-006)
  - API: DELETE /transactions/:id (07-api-integration-plan.md)
  - State: delete mutation (05-state-data-flow-plan.md)
  - Edge cases (08-validation-and-edge-case-plan.md)
- **Inputs**: transactionId
- **Outputs**: `src/features/transactions/api/deleteTransaction.ts`
- **Acceptance Criteria**:
  - Soft delete (deleted_at set)
  - Restore wallet balance
  - Return success
- **Dependencies**: Task 4.4.1

#### Task 4.5.2: Integrate delete in TransactionDetailPage
- **Type**: feature
- **Size**: S
- **Priority**: P0
- **References**:
  - PRD: Delete transaction (02-prd-analysis.md, Feature 6)
  - UI: Delete button on detail (04-screen-route-mapping.md)
- **Inputs**: DeleteConfirmDialog, deleteTransaction mutation
- **Outputs**: `src/pages/TransactionDetailPage/TransactionDetailPage.tsx` (updated)
- **Acceptance Criteria**:
  - Delete button with confirmation
  - Navigate back on success
  - Invalidates ['transactions'], ['wallets'], ['summary']
- **Dependencies**: Task 4.3.2, Task 4.5.1, Task 2.4.2

---

## Epic 5: Summary & Dashboard
**Priority**: P1 — Complete MVP (FR-007, AC-007)
**Dependencies**: Epic 4 (Transaction Management)

### Feature 5.1: Dashboard (Home)
**Priority**: P1 — Quick overview
**Feature Dependencies**: N/A

#### Task 5.1.1: Create SummaryCards molecule
- **Type**: component
- **Size**: M
- **Priority**: P1
- **References**:
  - PRD: Summary display (02-prd-analysis.md, Feature 7)
  - Components: SummaryCards (06-component-and-ui-plan.md)
  - API: GET /summary response (07-api-integration-plan.md)
- **Inputs**: AmountDisplay, Card atoms
- **Outputs**: `src/features/summary/components/SummaryCards/SummaryCards.tsx`
- **Acceptance Criteria**:
  - Income card (green)
  - Expense card (red)
  - Net balance card
  - Transaction count badge
- **Dependencies**: Task 1.3.2

#### Task 5.1.2: Implement fetchSummary query hook
- **Type**: feature
- **Size**: S
- **Priority**: P1
- **References**:
  - PRD: View summary (02-prd-analysis.md, AC-007)
  - API: GET /summary (07-api-integration-plan.md)
  - State: summary query (05-state-data-flow-plan.md)
- **Inputs**: month, year
- **Outputs**: `src/features/summary/api/fetchSummary.ts`
- **Acceptance Criteria**:
  - Query key ['summary', month, year]
  - Returns summary with breakdowns
  - Snapshot, revalidate on change (resolved assumption)
- **Dependencies**: Task 1.1.4, Task 1.1.6

#### Task 5.1.3: Create DashboardPage
- **Type**: feature
- **Size**: M
- **Priority**: P1
- **References**:
  - PRD: Dashboard overview (02-prd-analysis.md, Feature 7)
  - Screen: / route (04-screen-route-mapping.md)
  - Component: DashboardPage (04-screen-route-mapping.md)
  - Quick actions: Add income/expense (04-screen-route-mapping.md)
- **Inputs**: SummaryCards, recent transactions, quick actions
- **Outputs**: `src/pages/DashboardPage/DashboardPage.tsx`
- **Acceptance Criteria**:
  - Summary cards at top
  - Recent 5 transactions
  - Quick action buttons (add income, add expense)
  - Month/year selector
- **Dependencies**: Task 5.1.1, Task 5.1.2, Task 4.1.1, Task 1.4.3

### Feature 5.2: Monthly Summary Screen
**Priority**: P1 — Detailed breakdown
**Feature Dependencies**: Feature 5.1

#### Task 5.2.1: Create ExpenseBreakdownChart organism
- **Type**: component
- **Size**: M
- **Priority**: P1
- **References**:
  - PRD: Expense breakdown (02-prd-analysis.md, AC-007)
  - Components: ExpenseBreakdown (06-component-and-ui-plan.md)
  - API: expense_breakdown from GET /summary
- **Inputs**: Chart component, breakdown data
- **Outputs**: `src/features/summary/components/ExpenseBreakdown/ExpenseBreakdown.tsx`
- **Acceptance Criteria**:
  - Pie or bar chart by category
  - Legend with category names
  - Empty state if no data
- **Dependencies**: Task 5.1.2

#### Task 5.2.2: Create IncomeBreakdownChart organism
- **Type**: component
- **Size**: M
- **Priority**: P1
- **References**:
  - PRD: Income breakdown (02-prd-analysis.md, AC-007)
  - Components: IncomeBreakdown (06-component-and-ui-plan.md)
  - API: income_breakdown from GET /summary
- **Inputs**: Chart component, breakdown data
- **Outputs**: `src/features/summary/components/IncomeBreakdown/IncomeBreakdown.tsx`
- **Acceptance Criteria**:
  - Pie or bar chart by category
  - Legend with category names
  - Empty state if no data
- **Dependencies**: Task 5.1.2

#### Task 5.2.3: Create SummaryPage
- **Type**: feature
- **Size**: L
- **Priority**: P1
- **References**:
  - PRD: Monthly summary (02-prd-analysis.md, Feature 7, AC-007)
  - Screen: /summary route (04-screen-route-mapping.md)
  - Component: SummaryPage (04-screen-route-mapping.md)
- **Inputs**: MonthSelector, SummaryCards, breakdowns
- **Outputs**: `src/pages/SummaryPage/SummaryPage.tsx`
- **Acceptance Criteria**:
  - Month/year picker
  - Summary cards
  - Expense breakdown chart
  - Income breakdown chart
  - Exclude deleted transactions
- **Dependencies**: Task 5.2.1, Task 5.2.2, Task 1.4.3

---

## Epic 6: Polish & Edge Cases
**Priority**: P2 — Enhanced UX
**Dependencies**: Epic 4 (Transaction Management), Epic 5 (Summary)

### Feature 6.1: Empty States
**Priority**: P2 — User guidance
**Feature Dependencies**: N/A

#### Task 6.1.1: Implement all empty states
- **Type**: component
- **Size**: S
- **Priority**: P2
- **References**:
  - PRD: Empty state handling (02-prd-analysis.md, Feature 4 edge case)
  - Validation: Empty states (08-validation-and-edge-case-plan.md)
  - Components: EmptyState (06-component-and-ui-plan.md)
- **Inputs**: EmptyState atom
- **Outputs**: Update all list components with proper empty states
- **Acceptance Criteria**:
  - Wallets empty: "Belum ada wallet"
  - Categories empty: "Belum ada kategori"
  - Transactions empty: "Tidak ada transaksi"
  - Summary empty: "Tidak ada data untuk bulan ini"
- **Dependencies**: Task 1.2.5

### Feature 6.2: Error Handling
**Priority**: P2 — Robust UX
**Feature Dependencies**: N/A

#### Task 6.2.1: Implement global error handling
- **Type**: feature
- **Size**: M
- **Priority**: P2
- **References**:
  - PRD: Error scenarios (02-prd-analysis.md)
  - Validation: Error handling (08-validation-and-edge-case-plan.md)
  - Components: Toast (06-component-and-ui-plan.md)
- **Inputs**: Toast component, Zustand store
- **Outputs**: Global error boundary and toast system
- **Acceptance Criteria**:
  - Network error toast
  - 500 error toast
  - 404 navigation
  - Retry functionality
- **Dependencies**: Task 1.1.5, Task 1.2.5

#### Task 6.2.2: Implement form error display
- **Type**: feature
- **Size**: S
- **Priority**: P2
- **References**:
  - PRD: Validation errors (02-prd-analysis.md)
  - Validation: Error messages (08-validation-and-edge-case-plan.md)
  - Components: FormField (06-component-and-ui-plan.md)
- **Inputs**: Yup errors, FormField
- **Outputs**: All forms with proper error display
- **Acceptance Criteria**:
  - Field-specific errors shown
  - Form-level errors shown
  - Error messages in Indonesian
- **Dependencies**: Task 1.3.1, Task 1.5.1, Task 1.5.2, Task 1.5.3

### Feature 6.3: Loading States
**Priority**: P2 — Perceived performance
**Feature Dependencies**: N/A

#### Task 6.3.1: Implement skeleton loaders for list components
- **Type**: component
- **Size**: S
- **Priority**: P2
- **References**:
  - PRD: Loading states (02-prd-analysis.md)
  - Validation: Loading states (08-validation-and-edge-case-plan.md)
  - Components: Skeleton (06-component-and-ui-plan.md)
  - Pattern: Skeleton & Loading State Handling (pm-agent.md)
- **Inputs**: Skeleton atom (Task 1.2.6)
- **Outputs**: Updated WalletList, CategoryList, TransactionList, SummaryCards
- **Acceptance Criteria**:
  - Every list organism shows skeleton while isLoading = true
  - WalletList: 3-5 skeleton cards
  - CategoryList: skeleton items (8-10 rows)
  - TransactionList: 5-10 skeleton rows
  - Summary: skeleton cards (4 cards)
  - Pattern: isLoading → empty state / skeleton → actual content
- **Dependencies**: Task 1.2.6

### Feature 6.4: Filter Edge Cases
**Priority**: P2 — Filter UX
**Feature Dependencies**: Feature 4.1

#### Task 6.4.1: Handle invalid date range
- **Type**: bugfix
- **Size**: XS
- **Priority**: P2
- **References**:
  - PRD: Date filter (02-prd-analysis.md, Feature 4)
  - Validation: Date validation (08-validation-and-edge-case-plan.md)
- **Inputs**: DateRangePicker validation
- **Outputs**: Error message for invalid range
- **Acceptance Criteria**:
  - Error if from date > to date
  - Show "Tanggal mulai tidak boleh lebih dari tanggal selesai"
- **Dependencies**: Task 4.1.2

---

## Epic 7: Advanced Features
**Priority**: P3 — Future scope
**Dependencies**: Epic 5 (Summary)

### Feature 7.1: Export Functionality
**Priority**: P3 — Data export
**Feature Dependencies**: N/A

#### Task 7.1.1: Export transactions to CSV
- **Type**: feature
- **Size**: L
- **Priority**: P3
- **References**:
  - PRD: Not in PRD, future enhancement
- **Inputs**: Transaction data
- **Outputs**: CSV download
- **Acceptance Criteria**:
  - Export filtered transactions
  - Include all fields
  - Filename with date range
- **Dependencies**: Task 4.1.5

### Feature 7.2: Advanced Charts
**Priority**: P3 — Visual analytics
**Feature Dependencies**: Feature 5.2

#### Task 7.2.1: Trend line chart for summary
- **Type**: feature
- **Size**: L
- **Priority**: P3
- **References**:
  - PRD: Not in PRD, future enhancement
- **Inputs**: Historical summary data
- **Outputs**: Line chart component
- **Acceptance Criteria**:
  - Income/expense trend over months
  - Interactive tooltips
- **Dependencies**: Task 5.2.3

---

## Dependency Graph

```
Epic 1: Core Infrastructure (P0)
├── Epic 2: Wallet Management (P0)
│   ├── Epic 3: Category Management (P0)
│   └── Epic 4: Transaction Management (P0)
│       └── Epic 5: Summary & Dashboard (P1)
│           ├── Epic 6: Polish & Edge Cases (P2)
│           └── Epic 7: Advanced Features (P3)
```

---

## Task Summary

### By Priority

| Priority | Count | Epic |
|----------|-------|------|
| P0 | 42 | Epic 1 (Core Infrastructure), Epic 2 (Wallet), Epic 3 (Category), Epic 4 (Transaction) |
| P1 | 6 | Epic 5 (Summary & Dashboard) |
| P2 | 5 | Epic 6 (Polish & Edge Cases) |
| P3 | 2 | Epic 7 (Advanced Features) |

### By Size

| Size | Count | Description |
|------|-------|-------------|
| XS | 6 | < 1 hour: Config files, simple components |
| S | 20 | 1-2 hours: Basic components, mutations |
| M | 21 | 2-4 hours: Feature screens, state logic |
| L | 8 | 4-8 hours: Complex features, drawers |
| XL | 1 | > 8 hours: Full feature integration |

**Total Tasks**: 56

**Total Estimated Hours**: 108-140 hours (assuming averages: XS=0.5h, S=1.5h, M=3h, L=6h, XL=12h)
- XS: 5 × 0.5 = 2.5 hours
- S: 20 × 1.5 = 30 hours
- M: 21 × 3 = 63 hours
- L: 8 × 6 = 48 hours
- XL: 1 × 12 = 12 hours

**Total**: ~156 hours

### Sprint Planning (2-week sprint, ~80 hours capacity)

| Sprint | Tasks | Epics | Hours Est. |
|--------|-------|-------|------------|
| Sprint 1 | 1.1.1 - 1.5.3 | Epic 1: Core Infrastructure | 24h |
| Sprint 2 | 2.1.1 - 2.4.3 | Epic 2: Wallet Management | 20h |
| Sprint 3 | 3.1.1 - 3.4.2 | Epic 3: Category Management | 16h |
| Sprint 4 | 4.1.1 - 4.2.4 | Epic 4: Transaction (List, Create) | 24h |
| Sprint 5 | 4.3.1 - 4.5.2 | Epic 4: Transaction (Detail, Update, Delete) | 16h |
| Sprint 6 | 5.1.1 - 5.2.3 | Epic 5: Summary & Dashboard | 20h |
| Sprint 7 | 6.1.1 - 6.4.1 | Epic 6: Polish & Edge Cases | 16h |
| Sprint 8 | 7.1.1 - 7.2.1 | Epic 7: Advanced Features | 20h |

**Total**: 8 sprints (~4 months)
