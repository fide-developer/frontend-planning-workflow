# Summary: Assumptions & Decisions

> Project: Pocket — Personal Finance Lite
> Generated: 2026-07-03

---

## Assumptions Made (from PRD)

### Navigation & UX
| Assumption | Decision |
|------------|----------|
| Navigation Pattern | Main pages = separate screens, actions = drawer |
| Responsive Strategy | Mobile-first + desktop support |
| Transaction Detail | Assume need detail view |

### Authentication
| Assumption | Decision |
|------------|----------|
| Auth Integration | Skipped (user always logged in) |
| Data Isolation Response | 404 returned (not 403) |

### Wallet Management
| Assumption | Decision |
|------------|----------|
| Wallet Update | Track history, soft delete only |
| Delete with Transactions | Warning + force delete option |
| Initial Balance Edit | Not resolved (Open Question #6) |

### Category Management
| Assumption | Decision |
|------------|----------|
| Default Category Edit | Can update name only |
| Category Delete | Soft delete with warning if in use |
| Delete Default Category | Allow soft delete with warning |

### Transaction Management
| Assumption | Decision |
|------------|----------|
| Backdate Limit | No limit |
| Summary Strategy | Snapshot from API, revalidate on change |
| Race Condition Handling | Not defined in PRD |
| System Failure Recovery | Not defined in PRD |

---

## Technology Stack Decisions

| Category | Decision | Rationale |
|----------|----------|-----------|
| Framework | React | Mature ecosystem, extensive community support |
| Language | TypeScript | Type safety |
| State Management | Zustand | Lightweight, minimal boilerplate |
| Data Fetching | TanStack Query | Powerful caching, invalidation, optimistic updates |
| Routing | React Router v6 | Standard React routing solution |
| Styling | SCSS Modules | Scoped styles, no runtime overhead |
| API Client | Fetch | Native browser API, no extra dependency |
| Validation | React Hook Form + Yup | Type-safe forms with Yup schemas |
| Charts | Chart.js + react-chartjs-2 | Industry standard |
| Animations | Framer Motion | Declarative animations, gesture support |
| Date Picker | react-day-picker | Accessible, customizable date selection |

---

## Architecture Decisions

### Project Structure
- Feature-based folder structure under `src/features/`
- Atomic design hierarchy: atoms → molecules → organisms → templates
- Shared components in `src/components/`
- API client, validation schemas, query setup in `src/lib/`

### State Management
- **Server State**: TanStack Query with query keys factory
- **UI State**: Zustand stores (UIStore, DateStore)
- **Filters**: Persisted in URL params

### API Design
- Base URL: `/api/v1`
- RESTful endpoints
- Error format: `{ error: { code, message, details? } }`
- Soft delete via `deleted_at` timestamp

### Component Patterns
- Forms: React Hook Form + Yup validation
- Mutations: API-first, then cache update
- Drawers: Action overlays (create/edit)
- Dialogs: Confirmation (delete)

### Stale Time Configuration
| Entity | Stale Time |
|--------|------------|
| Wallets | 5 minutes |
| Categories | 10 minutes |
| Transactions | 1 minute |
| Summary | 30 seconds |

---

## Open Questions (Not Resolved)

| Question | Status |
|----------|--------|
| Duplicate wallet name validation | No validation defined in PRD |
| Duplicate category name validation | No validation defined in PRD |
| Race condition handling | No mechanism defined in PRD |
| System failure recovery | No strategy defined in PRD |
| Initial balance edit after transactions | Open Question #6 |

---

## Missing from PRD

### Acceptance Criteria
- Wallet update/delete AC
- Category update/delete AC
- Transaction detail view AC

### Edge Cases
- Edit deleted transaction handling
- Concurrent edit conflicts
- Duplicate name validation

---

## Epic Priorities

| Epic | Priority | Description |
|------|----------|-------------|
| 1. Core Infrastructure | P0 | Tech stack, shared components |
| 2. Wallet Management | P0 | FR-001, AC-001 |
| 3. Category Management | P0 | FR-002, AC-002 |
| 4. Transaction Management | P0 | FR-003 to FR-006 |
| 5. Summary & Dashboard | P1 | FR-007, AC-007 |
| 6. Polish & Edge Cases | P2 | Edge cases from all features |
| 7. Advanced Features | P3 | Future scope |
