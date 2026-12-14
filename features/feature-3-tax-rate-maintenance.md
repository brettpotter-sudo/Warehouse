# Feature: Tax Rate Maintenance

**Feature ID:** 3
**Branch pattern:** `feature/3-tax-rate-maintenance`
**Status:** Ready
**Created:** 2026-07-25
**Input:** Maintain sales tax rates by tax category and effective date (SRD FR-2, Use Cases Add/Update/Delete Tax Rate).
**Depends on:** [Feature 1 — User Authorization](feature-1-user-authorization.md)
**Related:** SRD Functional Requirement 2, [ADR-0001](../docs/adr/0001-object-oriented-java.md), [ADR-0004](../docs/adr/0004-java-swing-ui.md), [ADR-0005](../docs/adr/0005-junit.md), [tax-category-selection.png](../docs/ui/feature-3-tax-rate-maintenance/tax-category-selection.png), [tax-rate-update.png](../docs/ui/feature-3-tax-rate-maintenance/tax-rate-update.png)

---

## User Stories

### US-3.1: Add tax rate
**As a** manager
**I want to** add a tax rate for a tax category and effective date
**So that** sales tax can be calculated correctly for items in that category

**Priority:** P1
**Independent test:** Manager calls `TaxRateService.add`; `TaxRateService.list` returns it; duplicate category+date throws `DuplicateException`
**Acceptance scenarios:** see ### US-3.1 under Acceptance Criteria

### US-3.2: Update tax rate
**As a** manager
**I want to** correct an existing tax rate
**So that** erroneous rate data can be fixed before it takes effect (per rules)

**Priority:** P1
**Independent test:** Manager calls `TaxRateService.update`; `TaxRateService.get` shows new rate
**Acceptance scenarios:** see ### US-3.2 under Acceptance Criteria

### US-3.3: Delete tax rate
**As a** manager
**I want to** delete a tax rate entered in error
**So that** invalid rates are removed when still allowed

**Priority:** P1
**Independent test:** Manager calls `TaxRateService.delete` on a future tax rate succeeds; past effective date throws `ValidationException`
**Acceptance scenarios:** see ### US-3.3 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST allow an authorized manager to add, update, and delete Tax Rates.
- **FR-002**: A Tax Rate MUST include tax category (name), effective date, and rate.
- **FR-003**: Tax category, effective date, and rate are required to save.
- **FR-004**: System MUST NOT add a tax rate if the tax category and effective date combination already exists.
- **FR-005**: System MUST NOT update a row in a way that creates a duplicate tax category + effective date combination.
- **FR-006**: System MUST NOT delete a tax rate if its effective date has already passed (is on or before today).
- **FR-007**: For a given tax category and date D, the applicable rate is the rate with the latest `effectiveDate <= D`.
- **FR-008**: Each item belongs to one tax category (enforced when items are maintained in Feature 4); tax on a sale uses FR-007 for that category.
- **FR-009**: Only managers may maintain tax rates.

---

## Assumptions

- Feature 1 on `dev`.
- Rate is a decimal fraction or percent consistently stored (e.g. `0.0825` for 8.25%); document choice in behavior reference on implement — prefer percent points stored as decimal fraction.
- Feature 4 depends on tax categories existing; ship Feature 3 before Feature 4, or seed categories in tests.

---

## Edge Cases

- Duplicate category + effective date → `DuplicateException`
- Delete when effective date ≤ today → `ValidationException`
- Negative rate → `ValidationException`
- Non-manager → `NotAuthorizedException`
- Unknown id → `NotFoundException`

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated JUnit test before merge
- **SC-002**: Manager can add a tax rate and retrieve the applicable rate for a category on a date via `TaxRateService.getCurrentRate`
- **SC-003**: Duplicate category+date throws `DuplicateException`
- **SC-004**: Tax rate with past effective date cannot be deleted (`ValidationException`)

---

## Data Ownership & Isolation

- Tax rates are store-wide; only managers mutate them.

---

## Key Entities

- **Tax Rate**: rate charged for a tax category starting on an effective date
- **Tax Category**: named classification of items for tax (e.g. grocery, prepared food)

---

## Service Requirements

| Service | Method | Auth | Role | Notes |
|---------|--------|------|------|-------|
| `TaxRateService` | `list() → List<TaxRateView>` | required | MANAGER | All tax rates |
| `TaxRateService` | `get(id) → TaxRateView` | required | MANAGER | Single tax rate |
| `TaxRateService` | `getCurrentRate(category, date) → BigDecimal` | required | MANAGER / CASHIER | Applicable rate per FR-007 |
| `TaxRateService` | `add(taxCategory, effectiveDate, rate) → TaxRateView` | required | MANAGER | Rejects duplicate category+date |
| `TaxRateService` | `update(id, taxCategory, effectiveDate, rate) → TaxRateView` | required | MANAGER | Rejects duplicate category+date |
| `TaxRateService` | `delete(id)` | required | MANAGER | Blocked when effective date ≤ today |

**`TaxRateView`:** `id`, `taxCategory`, `effectiveDate`, `rate`.

**Errors:** throw `ValidationException`, `DuplicateException`, `NotFoundException`, `NotAuthenticatedException`, or `NotAuthorizedException` with a human-readable message.

---

## Screen Requirements

| Component | Access |
|-----------|--------|
| `TaxRateListPanel` | manager |
| `TaxRateEditDialog` | manager |

- List tax rates in a table; Add, Edit, and Delete buttons.
- Edit dialog: tax category, effective date, and rate fields; Save and Cancel buttons.
- Require tax category, effective date, and rate before save.
- Disable or show error on delete when effective date has passed.

**UI diagrams** (from System Design Document):

| Screen | Wireframe |
|--------|-----------|
| Tax Category Selection | ![Tax Category Selection](../docs/ui/feature-3-tax-rate-maintenance/tax-category-selection.png) — [tax-category-selection.png](../docs/ui/feature-3-tax-rate-maintenance/tax-category-selection.png) |
| Tax Category Update | ![Tax Category Update](../docs/ui/feature-3-tax-rate-maintenance/tax-category-update.png) — [tax-category-update.png](../docs/ui/feature-3-tax-rate-maintenance/tax-category-update.png) |
| Tax Rate Update | ![Tax Rate Update](../docs/ui/feature-3-tax-rate-maintenance/tax-rate-update.png) — [tax-rate-update.png](../docs/ui/feature-3-tax-rate-maintenance/tax-rate-update.png) |

---

## Data Model Requirements

### tax_rates

| Column | Notes |
|--------|-------|
| id | PK |
| taxCategory | required |
| effectiveDate | required |
| rate | decimal, required |
| unique | (taxCategory, effectiveDate) |

---

## Acceptance Criteria (Gherkin)

### US-3.1 — Add tax rate

#### Scenario: Manager adds a new tax rate
* **Given** a manager is authorized
* **When** the manager enters tax category, effective date, and rate and saves via `TaxRateService.add`
* **Then** the tax rate is added to the system

#### Scenario: Manager cannot add duplicate tax category and effective date
* **Given** a tax rate exists for category "General" and effective date "2026-01-01"
* **When** the manager attempts to add another with the same category and effective date
* **Then** the system throws `DuplicateException`

### US-3.2 — Update tax rate

#### Scenario: Manager updates an existing tax rate
* **Given** a manager is authorized and a tax rate exists
* **When** the manager changes the rate and saves via `TaxRateService.update`
* **Then** the tax rate is updated in the system

### US-3.3 — Delete tax rate

#### Scenario: Manager deletes a future tax rate
* **Given** a tax rate with effective date after today
* **When** the manager deletes that tax rate via `TaxRateService.delete`
* **Then** the tax rate is removed from the system

#### Scenario: Manager cannot delete a tax rate after effective date has passed
* **Given** a tax rate with effective date on or before today
* **When** the manager attempts to delete that tax rate
* **Then** the system throws `ValidationException`

---

## Test Coverage Map

| Story | Scenario | Test class | Display name |
|-------|----------|------------|--------------|
| US-3.1 | Manager adds a new tax rate | `app/src/test/java/edu/oc/pos/service/TaxRateServiceTest.java` | `@DisplayName("Manager adds a new tax rate")` |
| US-3.1 | Manager cannot add duplicate tax category and effective date | `app/src/test/java/edu/oc/pos/service/TaxRateServiceTest.java` | `@DisplayName("Manager cannot add duplicate tax category and effective date")` |
| US-3.2 | Manager updates an existing tax rate | `app/src/test/java/edu/oc/pos/service/TaxRateServiceTest.java` | `@DisplayName("Manager updates an existing tax rate")` |
| US-3.3 | Manager deletes a future tax rate | `app/src/test/java/edu/oc/pos/service/TaxRateServiceTest.java` | `@DisplayName("Manager deletes a future tax rate")` |
| US-3.3 | Manager cannot delete a tax rate after effective date has passed | `app/src/test/java/edu/oc/pos/service/TaxRateServiceTest.java` | `@DisplayName("Manager cannot delete a tax rate after effective date has passed")` |

---

## Agent implementation request

Copy when asking Cursor to implement this feature (`@` this file):

```text
Implement Feature 3 from @features/feature-3-tax-rate-maintenance.md on branch `feature/3-tax-rate-maintenance`.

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

*   Item assignment to tax category — Feature 4
*   Tax calculation on a sale — Feature 8
*   Multi-jurisdiction / compound tax tables
*   HTTP/REST API
