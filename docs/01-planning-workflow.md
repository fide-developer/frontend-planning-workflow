# Planning Workflow

> A systematic approach to transform Product Requirement Documents (PRD) into executable frontend tasks using specialized AI agents.

## Overview

This workflow uses **3 specialized agents** that chain together to analyze a PRD and generate a complete frontend implementation plan with atomic tasks.

```
PRD (PDF/DOCX/Markdown)
    ↓
┌─────────────────────┐
│ 1. PRD Analysis      │
│ Agent                │
└─────────────────────┘
    ↓
┌─────────────────────┐
│ 2. Frontend         │
│ Architect Agent      │
└─────────────────────┘
    ↓
┌─────────────────────┐
│ 3. PM Agent         │
│ (Epic & Task        │
│  Breakdown)         │
└─────────────────────┘
    ↓
Atomic Task List
```

---

## Stage 1: PRD Analysis Agent

**Purpose**: Extract and structure all information from the PRD with zero hallucination.

### Input
- PRD document (file path or URL)
- Supported formats: Markdown, text, DOCX, PDF, Google Docs link

### Output
`docs/02-prd-analysis.md`

### What It Extracts
- **Features**: Each distinct feature/capability
- **User Stories**: As a [role] I want [goal] so that [benefit]
- **Requirements**: Functional requirements from PRD
- **Specifications**: Technical, UI/UX, performance specs
- **Acceptance Criteria**: Explicit success conditions with codes (AC-001, AC-002, etc.)
- **Edge Cases**: Explicitly mentioned scenarios
- **Dependencies**: External systems, APIs, internal modules
- **Data Structures**: Input/output entities and fields
- **Unclear Items**: Ambiguous statements flagged for resolution

### Anti-Hallucination Rules
| MUST DO | NEVER DO |
|---------|----------|
| Cite source for every extracted item | Never assume behavior not in PRD |
| Flag ambiguity with `[NEEDS CLARIFICATION]` | Never infer user intent or workflow |
| Quote directly from PRD when possible | Never invent requirements |
| Preserve original feature numbering | Never fabricate edge cases |

---

## Stage 2: Frontend Architect Agent

**Purpose**: Map PRD requirements to frontend architecture decisions.

### Input
- `docs/02-prd-analysis.md`
- User-provided technology stack preferences

### Output
Six technical planning documents:

| Document | Purpose |
|----------|---------|
| `03-frontend-requirement-mapping.md` | Technology stack decisions, feature-to-component mapping |
| `04-screen-route-mapping.md` | Screens, routes, drawers, navigation pattern |
| `05-state-data-flow-plan.md` | TanStack Query setup, Zustand stores, data flow |
| `06-component-and-ui-plan.md` | Atomic design hierarchy (atoms → organisms → templates) |
| `07-api-integration-plan.md` | API endpoints, DTOs, error handling |
| `08-validation-and-edge-case-plan.md` | Yup validation schemas, edge case handling |

### Technology Stack Decisions

| Category | Decision | Rationale |
|----------|----------|-----------|
| Framework | React | Mature ecosystem, extensive community support |
| State Management | Zustand | Lightweight, minimal boilerplate |
| Data Fetching | TanStack Query | Powerful caching, invalidation, optimistic updates |
| Routing | React Router v6 | Standard React routing solution |
| Styling | SCSS Modules | Scoped styles, no runtime overhead |
| API Client | Fetch | Native browser API, no extra dependency |
| Validation | React Hook Form + Yup | Type-safe forms with Yup schemas |
| Charts | Chart.js + react-chartjs-2 | Industry standard |
| Animations | Framer Motion | Declarative animations |

### Key Resolved Assumptions

These decisions are explicitly resolved and NOT asked again:

| Decision | Resolution | Source |
|----------|------------|--------|
| Navigation Pattern | Main pages = separate screens, actions = drawers | Assumptions Made |
| Responsive Strategy | Mobile-first + desktop support | Assumptions Made |
| Auth | Skipped (user always logged in) | Unclear Items (RESOLVED) |
| Wallet Update | Track history, soft delete only | Unclear Items (RESOLVED) |
| Category Delete | Soft delete with warning if in use | Unclear Items (RESOLVED) |
| Backdate Limit | No limit | Unclear Items (RESOLVED) |
| Summary Strategy | Snapshot from API, revalidate on change | Unclear Items (RESOLVED) |

---

## Stage 3: PM Agent (Epic & Task Breakdown)

**Purpose**: Break down features into small atomic tasks that are actionable and estimable.

### Input
All documents from Stage 2:
- `docs/02-prd-analysis.md`
- `docs/03-frontend-requirement-mapping.md`
- `docs/04-screen-route-mapping.md`
- `docs/05-state-data-flow-plan.md`
- `docs/06-component-and-ui-plan.md`
- `docs/07-api-integration-plan.md`
- `docs/08-validation-and-edge-case-plan.md`

### Output
`docs/09-atomic-task-breakdown.md`

### Epic Structure

| Epic | Name | Priority | PRD Basis |
|------|------|----------|-----------|
| 1 | Core Infrastructure | P0 | Tech stack setup, shared components |
| 2 | Wallet Management | P0 | Feature 1 (FR-001, AC-001) |
| 3 | Category Management | P0 | Feature 2 (FR-002, AC-002) |
| 4 | Transaction Management | P0 | Features 3-6 (FR-003 to FR-006) |
| 5 | Summary & Dashboard | P1 | Feature 7 (FR-007, AC-007) |
| 6 | Polish & Edge Cases | P2 | Edge cases from all features |
| 7 | Advanced Features | P3 | Future scope |

### Task Size Classification

| Size | Hours | Criteria |
|------|-------|----------|
| XS | <1 | Config, simple component, single form field |
| S | 1-2 | Simple component, basic mutation, single API call |
| M | 2-4 | Feature slice, multiple components, state logic |
| L | 4-8 | Complex feature, multiple screens, integration |
| XL | >8 | Epic-level, full feature, cross-cutting concern |

### Atomic Task Definition

A task is ATOMIC when:
- **Single responsibility**: Does ONE thing
- **Testable**: Has clear acceptance criteria
- **Estimatable**: Can estimate within 1-2 hours
- **Independent**: Minimal dependencies

### Reference Linking

Every task MUST cite sources:

```markdown
#### Task 2.2.1: Create WalletForm component
**References**:
  - PRD: Feature 1, AC-001, edge case: empty wallet name
  - Components: WalletForm, WalletCard (06-component-and-ui-plan.md)
  - API: POST /wallets, GET /wallets (07-api-integration-plan.md)
  - Validation: walletSchema (08-validation-and-edge-case-plan.md)
```

---

## How to Execute

### Step 1: Prepare PRD
Place the PRD document in the project root:
```
docs/Product Requirement Document.pdf
```

### Step 2: Run PRD Analysis Agent
Provide the PRD to the agent with these instructions:
```
Analyze the PRD at docs/Product Requirement Document.pdf
Output to docs/02-prd-analysis.md
```

### Step 3: Run Frontend Architect Agent
Provide the PRD Analysis to the agent with these instructions:
```
Based on docs/02-prd-analysis.md, generate:
- Technology stack decisions
- Screen/route mapping
- State/data flow plan
- Component hierarchy
- API integration plan
- Validation schemas

Output to docs/03-frontend-requirement-mapping.md through docs/08-validation-and-edge-case-plan.md
```

### Step 4: Run PM Agent
Provide all planning documents to the agent with these instructions:
```
Break down into epics and atomic tasks.
Output to docs/09-atomic-task-breakdown.md
```

---

## Document Output Structure

```
docs/
├── 01-planning-workflow.md       ← This file
├── 02-prd-analysis.md            ← Stage 1 output
├── 03-frontend-requirement-mapping.md  ← Stage 2 output
├── 04-screen-route-mapping.md    ← Stage 2 output
├── 05-state-data-flow-plan.md     ← Stage 2 output
├── 06-component-and-ui-plan.md   ← Stage 2 output
├── 07-api-integration-plan.md    ← Stage 2 output
├── 08-validation-and-edge-case-plan.md  ← Stage 2 output
├── 09-atomic-task-breakdown.md   ← Stage 3 output
└── Product Requirement Document.pdf

prompts/
└── agents/
    ├── prd-analysis-agent.md     ← Agent prompt
    ├── frontend-architect.md      ← Agent prompt
    └── pm-agent.md               ← Agent prompt
```

---

## Key Principles

### 1. Zero Hallucination
Every extracted item must cite the source. Never assume, infer, or invent behavior not explicitly stated in the PRD.

### 2. Explicit Decision Tracking
All ambiguous PRD items are flagged and resolved explicitly. Resolved decisions are documented and NOT re-asked.

### 3. Reference Integrity
Every task links back to:
- PRD acceptance criteria (AC codes)
- Components (from atomic design)
- API endpoints (from integration plan)
- Validation schemas (from edge case plan)

### 4. Traceability
```
PRD Feature → User Story → Requirements → AC → Component → Task → Sprint
```

### 5. Atomic by Design
Tasks are broken down until they can be estimated within 1-2 hours with clear acceptance criteria.

---

## Anti-Patterns to Avoid

| Bad Practice | Correct Practice |
|--------------|-------------------|
| "Task includes anything similar to X" | "Task includes X exactly as specified in AC" |
| "Handle edge cases appropriately" | "Handle edge case Y as specified in PRD" |
| "Use a modern state solution" | "Use TanStack Query as specified in 05-state-data-flow-plan.md" |
| "Create reusable components" | "Create WalletCard as specified in 06-component-and-ui-plan.md" |
