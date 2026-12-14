# Feature: Store Maintenance

**Feature ID:** 2
**Branch pattern:** `feature/2-store-maintenance`
**Status:** Ready
**Created:** 2026-07-25
**Input:** Allow a manager to update store number and name for receipts (SRD FR-4, Use Case Update Store).
**Depends on:** [Feature 1 — User Authorization](feature-1-user-authorization.md)
**Related:** SRD Functional Requirement 4, [ADR-0001](../docs/adr/0001-object-oriented-java.md), [ADR-0004](../docs/adr/0004-java-swing-ui.md), [ADR-0005](../docs/adr/0005-junit.md), [store-maintenance.png](../docs/ui/feature-2-store-maintenance/store-maintenance.png)

---

## User Stories

### US-2.1: Update store information
**As a** manager
**I want to** update the store number and store name
**So that** the correct store identity prints on receipts

**Priority:** P1
**Independent test:** Manager `AuthSession` calls `StoreService.update`; subsequent `StoreService.get` returns updated values
**Acceptance scenarios:** see ### US-2.1 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST provide a way for an authorized manager to update store information.
- **FR-002**: Store MUST have a store number and store name; both are required to save.
- **FR-003**: System MUST persist exactly one store record for this application (single-store POS).
- **FR-004**: Unauthenticated or non-manager users MUST NOT update store information.
- **FR-005**: Updated store number and name MUST be available for receipt printing (Feature 8).

---

## Assumptions

- Feature 1 auth and manager role checks are on `dev`.
- One retail outlet per deployment; no multi-store selector.
- Store may be seeded with placeholder values on first run if none exists.
- Stand-alone desktop client: services run in-process; no HTTP API ([ADR-0004](../docs/adr/0004-java-swing-ui.md)).

---

## Edge Cases

- Missing store number or name → `ValidationException`
- Non-manager → `NotAuthorizedException`
- No `AuthSession` in `AppContext` → `NotAuthenticatedException`
- `StoreService.get` when no store row exists yet → create-on-read with defaults or `NotFoundException` with message prompting update (prefer seed so get always succeeds after bootstrap)

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated JUnit test before merge
- **SC-002**: Manager can change store number and name and see them on subsequent `StoreService.get`
- **SC-003**: Cashier `AuthSession` calling `StoreService.update` throws `NotAuthorizedException`

---

## Data Ownership & Isolation

- Store is global to the deployment; only managers may change it.

---

## Key Entities

- **Store**: the retail outlet; has store number and store name; owns items and employs cashiers (conceptually)

---

## Service Requirements

| Service | Method | Auth | Role | Notes |
|---------|--------|------|------|-------|
| `StoreService` | `get() → StoreView` | required | MANAGER / CASHIER | Read store for receipt context |
| `StoreService` | `update(storeNumber, storeName) → StoreView` | required | MANAGER | Both fields required; persists the single store row |

**`StoreView`:** `storeNumber`, `storeName`.

**Errors:** throw `ValidationException`, `NotAuthenticatedException`, or `NotAuthorizedException` with a human-readable message.

---

## Screen Requirements

| Component | Access |
|-----------|--------|
| `StoreEditPanel` | manager |

- Form fields: Store Number, Store Name; Save button; success/error feedback via dialog or inline label.
- Require store number and name before save (client validation matching service rules).

**UI diagrams** (from System Design Document):

| Screen | Wireframe |
|--------|-----------|
| Store Maintenance | ![Store Maintenance](../docs/ui/feature-2-store-maintenance/store-maintenance.png) — [store-maintenance.png](../docs/ui/feature-2-store-maintenance/store-maintenance.png) |
| Maintenance Menu | ![Maintenance Menu](../docs/ui/menus/maintenance-menu.png) — [maintenance-menu.png](../docs/ui/menus/maintenance-menu.png) |

---

## Data Model Requirements

### stores

| Column | Notes |
|--------|-------|
| id | PK (single row expected) |
| storeNumber | required |
| storeName | required |

---

## Acceptance Criteria (Gherkin)

### US-2.1 — Update store information

#### Scenario: Manager updates store information
* **Given** a manager is authorized
* **When** the manager enters store number and store name and saves
* **Then** the store is updated in the system
* **And** a subsequent `StoreService.get` returns the new number and name

#### Scenario: Manager cannot save store without required fields
* **Given** a manager is authorized
* **When** the manager attempts to save without a store number or without a store name
* **Then** the system rejects the save with `ValidationException`

#### Scenario: Cashier cannot update store information
* **Given** a cashier is authorized
* **When** the cashier attempts to update the store via `StoreService.update`
* **Then** the system throws `NotAuthorizedException`

---

## Test Coverage Map

| Story | Scenario | Test class | Display name |
|-------|----------|------------|--------------|
| US-2.1 | Manager updates store information | `app/src/test/java/edu/oc/pos/service/StoreServiceTest.java` | `@DisplayName("Manager updates store information")` |
| US-2.1 | Manager cannot save store without required fields | `app/src/test/java/edu/oc/pos/service/StoreServiceTest.java` | `@DisplayName("Manager cannot save store without required fields")` |
| US-2.1 | Cashier cannot update store information | `app/src/test/java/edu/oc/pos/service/StoreServiceTest.java` | `@DisplayName("Cashier cannot update store information")` |

---

## Agent implementation request

Copy when asking Cursor to implement this feature (`@` this file):

```text
Implement Feature 2 from @features/feature-2-store-maintenance.md on branch `feature/2-store-maintenance`.

Follow layer order in @features/framework.md (domain → repository → service → JUnit tests → Swing UI).
Map every Gherkin scenario in the Test Coverage Map; run `mvn test` before finishing.
If service contracts, schema, or product rules changed per this spec, update @features/reference/services.md, @features/reference/data-model.md, and/or @features/reference/behavior.md in the same PR to match shipped code.
Complete Definition of Done and the merge checklist in @features/framework.md.
Do not implement behavior not in this spec.
```

**Reference updates for this feature:** `services.md`, `data-model.md`, `behavior.md`

---

## Definition of Done

*   [ ] Domain, services, and Swing UI implemented per this spec (**FR-00N** satisfied)
*   [ ] **Success Criteria (SC-00N)** met
*   [ ] All mapped tests pass (`mvn test`)
*   [ ] Test Coverage Map complete
*   [ ] `features/reference/data-model.md` updated (if schema changed)
*   [ ] `features/reference/services.md` updated (if service contracts changed)
*   [ ] `features/reference/behavior.md` updated (if product rules changed)

---

## Out of Scope

*   Item, tax, cashier, register maintenance — Features 3–6
*   Printing receipts — Feature 8 (consumes store data)
*   Bulk CSV bootstrap — [Feature 12](feature-12-csv-initial-import.md)
*   Multi-store / add / delete store
*   HTTP/REST API
