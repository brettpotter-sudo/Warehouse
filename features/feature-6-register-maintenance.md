# Feature: Register Maintenance

**Feature ID:** 6
**Branch pattern:** `feature/6-register-maintenance`
**Status:** Ready
**Created:** 2026-07-25
**Input:** Maintain registers used for sales — add and delete (SRD FR-5, Use Cases Add/Delete Register).
**Depends on:** [Feature 1 — User Authorization](feature-1-user-authorization.md)
**Related:** SRD Functional Requirement 5, [ADR-0001](../docs/adr/0001-object-oriented-java.md), [ADR-0004](../docs/adr/0004-java-swing-ui.md), [ADR-0005](../docs/adr/0005-junit.md), [register-selection.png](../docs/ui/feature-6-register-maintenance/register-selection.png), [register-update.png](../docs/ui/feature-6-register-maintenance/register-update.png)

---

## User Stories

### US-6.1: Add register
**As a** manager
**I want to** add a register by register number
**So that** cashiers can start sessions and sales can be tracked by register

**Priority:** P1
**Independent test:** Manager calls `RegisterService.add`; duplicate number throws `DuplicateException`
**Acceptance scenarios:** see ### US-6.1 under Acceptance Criteria

### US-6.2: Delete register
**As a** manager
**I want to** delete a register entered in error
**So that** invalid registers are removed when no sales have been made on them

**Priority:** P1
**Independent test:** `RegisterService.delete` succeeds with no sales; blocked when sales exist
**Acceptance scenarios:** see ### US-6.2 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST allow an authorized manager to add and delete Registers.
- **FR-002**: A Register MUST have a register number (required).
- **FR-003**: System MUST NOT add a register if the register number already exists.
- **FR-004**: System MUST NOT delete a register if sales have been made on that register (once Feature 8 exists).
- **FR-005**: Register identity is required to track which register a sale occurred on and cash drawer association (Features 7–8).
- **FR-006**: Only managers may maintain registers.
- **FR-007**: Update of register number is out of scope for this feature (SRD lists add/delete; recreate if wrong number).

---

## Assumptions

- Feature 1 on `dev`.
- Physical device identity is represented solely by register number in software.
- SRD description mentions “add, update, and delete” once, but use cases only cover Add and Delete — this feature follows the use cases (no update).

---

## Edge Cases

- Duplicate register number → `DuplicateException`
- Delete register with sales → `ValidationException`
- Missing register number → `ValidationException`
- Non-manager → `NotAuthorizedException`
- Unknown id → `NotFoundException`

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated JUnit test before merge
- **SC-002**: Manager can add a register and list it via `RegisterService.list`
- **SC-003**: Duplicate register number throws `DuplicateException`
- **SC-004**: Register with sales cannot be deleted when sale data exists (`ValidationException`)

---

## Data Ownership & Isolation

- Registers are store-wide; only managers mutate them.

---

## Key Entities

- **Register**: device used by a cashier to execute sales; identified by register number

---

## Service Requirements

| Service | Method | Auth | Role | Notes |
|---------|--------|------|------|-------|
| `RegisterService` | `list() → List<RegisterView>` | required | MANAGER / CASHIER | For session selection |
| `RegisterService` | `get(id) → RegisterView` | required | MANAGER | |
| `RegisterService` | `add(registerNumber) → RegisterView` | required | MANAGER | Rejects duplicate number |
| `RegisterService` | `delete(id)` | required | MANAGER | Blocked when register has sales |

**`RegisterView`:** `id`, `registerNumber`.

**Errors:** throw `ValidationException`, `DuplicateException`, `NotFoundException`, `NotAuthenticatedException`, or `NotAuthorizedException` with a human-readable message.

---

## Screen Requirements

| Component | Access |
|-----------|--------|
| `RegisterListPanel` | manager |
| `RegisterAddDialog` | manager |

- List registers in a table; Add and Delete buttons.
- Add dialog: register number field; Save and Cancel buttons.
- Confirm before delete; show error dialog when delete blocked due to sales.

**UI diagrams** (from System Design Document):

| Screen | Wireframe |
|--------|-----------|
| Register Selection | ![Register Selection](../docs/ui/feature-6-register-maintenance/register-selection.png) — [register-selection.png](../docs/ui/feature-6-register-maintenance/register-selection.png) |
| Register Update | ![Register Update](../docs/ui/feature-6-register-maintenance/register-update.png) — [register-update.png](../docs/ui/feature-6-register-maintenance/register-update.png) |

---

## Data Model Requirements

### registers

| Column | Notes |
|--------|-------|
| id | PK |
| registerNumber | unique, required |

---

## Acceptance Criteria (Gherkin)

### US-6.1 — Add register

#### Scenario: Manager adds a new register
* **Given** a manager is authorized
* **When** the manager enters a register number and saves via `RegisterService.add`
* **Then** the register is added to the system

#### Scenario: Manager cannot add register with existing number
* **Given** a register with number "1" exists
* **When** the manager attempts to add another register with number "1"
* **Then** the system throws `DuplicateException`

### US-6.2 — Delete register

#### Scenario: Manager deletes a register with no sales
* **Given** a register exists with no sales made on it
* **When** the manager deletes the register via `RegisterService.delete`
* **Then** the register is removed from the system

#### Scenario: Manager cannot delete a register that has sales
* **Given** sales have been made on a register
* **When** the manager attempts to delete that register
* **Then** the system throws `ValidationException`

---

## Test Coverage Map

| Story | Scenario | Test class | Display name |
|-------|----------|------------|--------------|
| US-6.1 | Manager adds a new register | `app/src/test/java/edu/oc/pos/service/RegisterServiceTest.java` | `@DisplayName("Manager adds a new register")` |
| US-6.1 | Manager cannot add register with existing number | `app/src/test/java/edu/oc/pos/service/RegisterServiceTest.java` | `@DisplayName("Manager cannot add register with existing number")` |
| US-6.2 | Manager deletes a register with no sales | `app/src/test/java/edu/oc/pos/service/RegisterServiceTest.java` | `@DisplayName("Manager deletes a register with no sales")` |
| US-6.2 | Manager cannot delete a register that has sales | `app/src/test/java/edu/oc/pos/service/RegisterServiceTest.java` | `@DisplayName("Manager cannot delete a register that has sales")` |

---

## Agent implementation request

Copy when asking Cursor to implement this feature (`@` this file):

```text
Implement Feature 6 from @features/feature-6-register-maintenance.md on branch `feature/6-register-maintenance`.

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

*   Starting/ending sales sessions — Feature 7
*   Cash drawer hardware integration
*   Updating register number in place (delete and re-add)
*   HTTP/REST API
