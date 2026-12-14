# Feature: Make a Sale

**Feature ID:** 8
**Branch pattern:** `feature/8-make-sale`
**Status:** Ready
**Created:** 2026-07-25
**Input:** Record a sale — look up price by UPC, calculate tax and totals, accept cash/check/card payments, cancel/back out, and print receipt (SRD FR-6, Use Case Make a Sale and sub-flows).
**Depends on:** [Feature 2 — Store Maintenance](feature-2-store-maintenance.md), [Feature 3 — Tax Rate Maintenance](feature-3-tax-rate-maintenance.md), [Feature 4 — Item Maintenance](feature-4-item-maintenance.md), [Feature 7 — Sales Session](feature-7-sales-session.md)
**Related:** SRD Functional Requirement 6, [ADR-0001](../docs/adr/0001-object-oriented-java.md), [ADR-0004](../docs/adr/0004-java-swing-ui.md), [ADR-0005](../docs/adr/0005-junit.md), [sale-entry.png](../docs/ui/feature-8-make-sale/sale-entry.png), [payment-entry.png](../docs/ui/feature-8-make-sale/payment-entry.png)

---

## User Stories

### US-8.1: Add and remove sale line items
**As a** cashier
**I want to** add items by UPC/item number and quantity and remove unwanted lines
**So that** the sale reflects what the customer is purchasing at the correct price

**Priority:** P1
**Independent test:** In an active session, call `SaleService.addItem` with known UPC; price and subtotal update; `SaleService.removeItem` updates totals
**Acceptance scenarios:** see ### US-8.1 under Acceptance Criteria

### US-8.2: Calculate sale totals and tax
**As a** cashier
**I want** the system to calculate subtotal, tax, and total
**So that** tax and totals are accurate without manual lookup sheets

**Priority:** P1
**Independent test:** Sale with taxed items returns tax from applicable rate via `SaleService.getCurrent`; `SaleService.setTaxFree(true)` yields zero tax
**Acceptance scenarios:** see ### US-8.2 under Acceptance Criteria

### US-8.3: Add and delete payments
**As a** cashier
**I want to** take cash, check, and card payments (including mixed) and reverse a payment if needed
**So that** the customer can pay and mistakes can be corrected before the sale ends

**Priority:** P1
**Independent test:** Call `SaleService.addPayment` for cash; remaining due and change display on `SaleView`; `SaleService.removePayment` removes coverage
**Acceptance scenarios:** see ### US-8.3 under Acceptance Criteria

### US-8.4: Cancel or end sale
**As a** cashier
**I want to** cancel an incomplete sale or end a fully paid sale and print a receipt
**So that** abandoned carts leave no record and completed sales are saved

**Priority:** P1
**Independent test:** `SaleService.cancel` removes in-progress sale; `SaleService.end` requires payments ≥ total and returns `ReceiptView` with receipt data
**Acceptance scenarios:** see ### US-8.4 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST record a sale transaction with sales date/time, tax-free flag, cashier, register, line items, and payments.
- **FR-002**: A sale MAY only be started when the cashier has an active sales session (Feature 7).
- **FR-003**: Adding a line MUST look up the item (by UPC or item number), resolve price for the current date per Feature 4 price rules, and record item, quantity, unit price, and line total.
- **FR-004**: System MUST reject add when the item/UPC is not in the system.
- **FR-005**: Deleting a line MUST remove it from the sale and recalculate subtotal, tax, and total; item must already be on the sale.
- **FR-006**: System MUST calculate tax using the item’s tax category and the applicable tax rate for the sale date (Feature 3), unless the sale is marked tax-free.
- **FR-007**: System MUST calculate sale total = sum of line totals + tax (0 if tax-free).
- **FR-008**: System MUST accept payments of type cash, check, and card with the data elements below.
- **FR-009**: Cash payment: amount. Check: amount, routing number, account number, authorization code. Card: amount, authorization code, type, number, expire date.
- **FR-010**: After payment entry, system MUST show amount still due or change to give when tender ≥ total.
- **FR-011**: Deleting a payment MUST reverse that payment (record reversal or remove unpaid tender) so totals due update.
- **FR-012**: Cancel sale MUST remove the in-progress sale as if it did not happen (no completed sale record).
- **FR-013**: End sale MUST require sum of payments ≥ sale total; then persist the sale, associate it with the session, and print (or render) a receipt including store name/number (Feature 2), lines, tax, total, payments, and change.
- **FR-014**: All sale operations MUST support cancel/back-out of the current operation where applicable; entry fields MUST validate required data.
- **FR-015**: Third-party credit/check authorization may be stubbed: accept an authorization code entered by the cashier (full vendor integration is NFR / later).
- **FR-016**: Card number and sensitive payment fields MUST NOT be logged in plain text; store only what is required for the sale record (prefer last4 for card number in persistence if full PAN not required for lab scope — document in behavior.md).

**Payment data elements:**

| Type | Fields |
|------|--------|
| Cash | amount |
| Check | amount, routingNumber, accountNumber, authorizationCode |
| Card | amount, authorizationCode, type, number, expireDate |

---

## Assumptions

- Features 2, 3, 4, and 7 on `dev`.
- One in-progress sale per active session.
- Receipt “print” is a `ReceiptView` shown in a print dialog or printable Swing panel ([ADR-0004](../docs/adr/0004-java-swing-ui.md)).
- External payment gateway is stubbed via cashier-entered authorization codes.

---

## Edge Cases

- Add unknown UPC → `ValidationException` or `NotFoundException`
- Remove line not on sale → `ValidationException`
- End sale with payments < total → `ValidationException`
- Payment with missing type-specific fields → `ValidationException`
- No active session → `ValidationException` or `NotAuthorizedException`
- No `AuthSession` → `NotAuthenticatedException`
- Non-cashier role → `NotAuthorizedException`
- Cancel when no in-progress sale → `ValidationException`
- Quantity ≤ 0 → `ValidationException`

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated JUnit test before merge
- **SC-002**: Adding a known item applies the correct price for today and updates subtotal
- **SC-003**: Tax matches category rate unless tax-free
- **SC-004**: Mixed payments can cover a sale; change is correct for over-tender cash
- **SC-005**: Cancel leaves no completed sale; end persists sale only when paid in full

---

## Data Ownership & Isolation

- Sales belong to the cashier and register of the active session.
- Cashiers must not mutate another cashier’s in-progress sale.

---

## Key Entities

- **Sale**: transaction of items for payment; belongs to session, cashier, register
- **Sale Line Item**: item, quantity, unit price, line total
- **Payment**: cash, check, or card tender (or reversal) applied to a sale
- **Receipt**: printed representation of a completed sale

---

## Service Requirements

| Service | Method | Auth | Role | Notes |
|---------|--------|------|------|-------|
| `SaleService` | `startSale() → SaleView` | required | `CASHIER` | Starts in-progress sale for active session. |
| `SaleService` | `getCurrent() → SaleView` | required | `CASHIER` | In-progress sale with lines, totals, payments. Throws `NotFoundException` when none. |
| `SaleService` | `addItem(upc \| itemNumber, quantity) → SaleView` | required | `CASHIER` | Adds line; resolves price for current date. |
| `SaleService` | `removeItem(lineId) → SaleView` | required | `CASHIER` | Removes line and recalculates totals. |
| `SaleService` | `setTaxFree(taxFree) → SaleView` | required | `CASHIER` | Sets tax-free flag on current sale. |
| `SaleService` | `addPayment(payment) → SaleView` | required | `CASHIER` | Adds cash, check, or card payment. |
| `SaleService` | `removePayment(paymentId) → SaleView` | required | `CASHIER` | Reverses or removes payment. |
| `SaleService` | `cancel()` | required | `CASHIER` | Discards in-progress sale. |
| `SaleService` | `end() → ReceiptView` | required | `CASHIER` | Completes sale when paid in full; returns receipt payload. |

**`SaleView` MUST include:** `subtotal`, `tax`, `total`, `amountDue`, `change`, `lines[]`, `payments[]`, `taxFree`.  
**`ReceiptView` MUST include:** store name/number, lines, tax, total, payments, change.

**Errors:** throw `ValidationException`, `NotFoundException`, `NotAuthenticatedException`, or `NotAuthorizedException` with a human-readable message.

---

## Screen Requirements

| Component | Access |
|-----------|--------|
| `SalePanel` | cashier with active session (shown in `MainFrame` register home) |

- Primary checkout UI: scan/enter UPC or item number, quantity, line list, running subtotal/tax/total.
- Tax-free toggle (calls `SaleService.setTaxFree`).
- Remove line action; Cancel Sale; tender panel for cash/check/card; remove payment; End Sale when paid.
- Show amount due / change from `SaleView`.
- After end: show `ReceiptView` in a print dialog or printable panel with store identity, then ready for next sale.
- Validate required payment fields per type before calling `addPayment`.

**UI diagrams** (from System Design Document):

| Screen | Wireframe |
|--------|-----------|
| Sale Entry | ![Sale Entry](../docs/ui/feature-8-make-sale/sale-entry.png) — [sale-entry.png](../docs/ui/feature-8-make-sale/sale-entry.png) |
| Payment Entry | ![Payment Entry](../docs/ui/feature-8-make-sale/payment-entry.png) — [payment-entry.png](../docs/ui/feature-8-make-sale/payment-entry.png) |
| Cash Payment | ![Cash Payment](../docs/ui/feature-8-make-sale/cash-payment-entry.png) — [cash-payment-entry.png](../docs/ui/feature-8-make-sale/cash-payment-entry.png) |
| Check Payment | ![Check Payment](../docs/ui/feature-8-make-sale/check-payment-entry.png) — [check-payment-entry.png](../docs/ui/feature-8-make-sale/check-payment-entry.png) |
| Credit Payment | ![Credit Payment](../docs/ui/feature-8-make-sale/credit-payment-entry.png) — [credit-payment-entry.png](../docs/ui/feature-8-make-sale/credit-payment-entry.png) |

---

## Data Model Requirements

### sales

| Column | Notes |
|--------|-------|
| id | PK |
| sessionId | FK |
| cashierId | FK |
| registerId | FK |
| saleDateTime | required |
| taxFree | boolean, default false |
| subtotal, tax, total | decimals |
| status | `in_progress` \| `completed` \| `cancelled` |

### sale_line_items

| Column | Notes |
|--------|-------|
| id | PK |
| saleId | FK |
| itemId | FK |
| quantity | required |
| unitPrice | required |
| lineTotal | required |

### sale_payments

| Column | Notes |
|--------|-------|
| id | PK |
| saleId | FK |
| type | cash \| check \| card |
| amount | required |
| routingNumber, accountNumber | check |
| authorizationCode | check/card |
| cardType, cardNumber, expireDate | card |
| isReversal | boolean optional |

---

## Acceptance Criteria (Gherkin)

### US-8.1 — Add and remove sale line items

#### Scenario: Cashier adds an item to a sale
* **Given** a cashier is in an active session
* **And** an item with UPC "012345678905" exists with a price for today
* **When** the cashier enters that UPC and quantity
* **Then** the system displays the price for today
* **And** the system displays the updated subtotal for the sale

#### Scenario: Cashier cannot add an unknown item
* **Given** a cashier is making a sale
* **When** the cashier enters a UPC that is not in the system
* **Then** the system does not add a line item
* **And** the system throws `ValidationException` or `NotFoundException`

#### Scenario: Cashier deletes an item from the sale
* **Given** a sale has a line item
* **When** the cashier removes that line item
* **Then** the item is removed from the sale
* **And** the system displays the updated subtotal, tax, and total

### US-8.2 — Calculate sale totals and tax

#### Scenario: System calculates tax and total for a sale
* **Given** a sale has line items in a taxed category with a known rate for today
* **When** totals are calculated
* **Then** tax equals the taxable subtotal times the applicable rate
* **And** total equals subtotal plus tax

#### Scenario: Tax-free sale has zero tax
* **Given** a sale is marked tax-free
* **When** totals are calculated
* **Then** tax is 0
* **And** total equals subtotal

### US-8.3 — Add and delete payments

#### Scenario: Cashier adds a cash payment and sees change
* **Given** a sale total of 10.00
* **When** the cashier adds a cash payment of 20.00
* **Then** the system shows change of 10.00

#### Scenario: Cashier adds a check payment
* **Given** a cashier is making a sale
* **When** the cashier enters check amount, routing number, account number, and authorization code
* **Then** the payment is added to the sale

#### Scenario: Cashier adds a card payment
* **Given** a cashier is making a sale
* **When** the cashier enters card amount, authorization code, type, number, and expire date
* **Then** the payment is added to the sale

#### Scenario: Cashier deletes a payment
* **Given** a sale has a payment
* **When** the cashier deletes that payment
* **Then** the payment no longer covers the sale
* **And** amount due is updated

### US-8.4 — Cancel or end sale

#### Scenario: Cashier cancels a sale
* **Given** a cashier is making a sale
* **When** the cashier cancels the sale
* **Then** the sale is removed as if it did not happen

#### Scenario: Cashier ends a fully paid sale
* **Given** a sale has payments greater than or equal to the sale total
* **When** the cashier ends the sale
* **Then** the system saves the sale transaction
* **And** the system provides a receipt including store information

#### Scenario: Cashier cannot end sale when underpaid
* **Given** payments are less than the sale total
* **When** the cashier attempts to end the sale
* **Then** the system does not complete the sale
* **And** the system throws `ValidationException`

---

## Test Coverage Map

| Story | Scenario | Test class | Display name |
|-------|----------|------------|--------------|
| US-8.1 | Cashier adds an item to a sale | `app/src/test/java/edu/oc/pos/service/SaleServiceTest.java` | `@DisplayName("Cashier adds an item to a sale")` |
| US-8.1 | Cashier cannot add an unknown item | `app/src/test/java/edu/oc/pos/service/SaleServiceTest.java` | `@DisplayName("Cashier cannot add an unknown item")` |
| US-8.1 | Cashier deletes an item from the sale | `app/src/test/java/edu/oc/pos/service/SaleServiceTest.java` | `@DisplayName("Cashier deletes an item from the sale")` |
| US-8.2 | System calculates tax and total for a sale | `app/src/test/java/edu/oc/pos/service/SaleServiceTest.java` | `@DisplayName("System calculates tax and total for a sale")` |
| US-8.2 | Tax-free sale has zero tax | `app/src/test/java/edu/oc/pos/service/SaleServiceTest.java` | `@DisplayName("Tax-free sale has zero tax")` |
| US-8.3 | Cashier adds a cash payment and sees change | `app/src/test/java/edu/oc/pos/service/SaleServiceTest.java` | `@DisplayName("Cashier adds a cash payment and sees change")` |
| US-8.3 | Cashier adds a check payment | `app/src/test/java/edu/oc/pos/service/SaleServiceTest.java` | `@DisplayName("Cashier adds a check payment")` |
| US-8.3 | Cashier adds a card payment | `app/src/test/java/edu/oc/pos/service/SaleServiceTest.java` | `@DisplayName("Cashier adds a card payment")` |
| US-8.3 | Cashier deletes a payment | `app/src/test/java/edu/oc/pos/service/SaleServiceTest.java` | `@DisplayName("Cashier deletes a payment")` |
| US-8.4 | Cashier cancels a sale | `app/src/test/java/edu/oc/pos/service/SaleServiceTest.java` | `@DisplayName("Cashier cancels a sale")` |
| US-8.4 | Cashier ends a fully paid sale | `app/src/test/java/edu/oc/pos/service/SaleServiceTest.java` | `@DisplayName("Cashier ends a fully paid sale")` |
| US-8.4 | Cashier cannot end sale when underpaid | `app/src/test/java/edu/oc/pos/service/SaleServiceTest.java` | `@DisplayName("Cashier cannot end sale when underpaid")` |

---

## Agent implementation request

Copy when asking Cursor to implement this feature (`@` this file):

```text
Implement Feature 8 from @features/feature-8-make-sale.md on branch `feature/8-make-sale`.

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

*   Live credit/check authorization vendor integration (stub authorization codes only)
*   PCI DSS certification / tokenization service
*   Training mode that does not log transactions (NFR)
*   Sales / cashier / item reports — Features 9–11
*   Returns / voids after sale is completed
*   HTTP/REST API or JWT Bearer tokens
