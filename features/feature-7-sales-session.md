# Feature: Sales Session

**Feature ID:** 7
**Branch pattern:** `feature/7-sales-session`
**Status:** Ready
**Created:** 2026-07-25
**Input:** Cashier start and end session on a register, including starting/ending cash and over/short (SRD FR-7, FR-8, Use Cases Start/End a Sales Session).
**Depends on:** [Feature 1 — User Authorization](feature-1-user-authorization.md), [Feature 5 — Cashier Maintenance](feature-5-cashier-maintenance.md), [Feature 6 — Register Maintenance](feature-6-register-maintenance.md)
**Related:** SRD Functional Requirements 7 and 8, [ADR-0001](../docs/adr/0001-object-oriented-java.md), [ADR-0004](../docs/adr/0004-java-swing-ui.md), [ADR-0005](../docs/adr/0005-junit.md), [start-session.png](../docs/ui/feature-7-sales-session/start-session.png), [end-session.png](../docs/ui/feature-7-sales-session/end-session.png)

---

## User Stories

### US-7.1: Start a sales session
**As a** cashier
**I want to** start a session on a register with a starting cash count
**So that** my sales and cash drawer activity are tracked for that period

**Priority:** P1
**Independent test:** Authenticated cashier calls `SessionService.start(registerId, startingCash)` with valid register and starting cash > 0; session becomes active
**Acceptance scenarios:** see ### US-7.1 under Acceptance Criteria

### US-7.2: End a sales session
**As a** cashier
**I want to** end my session by entering ending cash and seeing over/short
**So that** cash accountability for the session is recorded

**Priority:** P1
**Independent test:** Active session ends via `SessionService.end(endingCash)`; returned `SessionView` includes over/short
**Acceptance scenarios:** see ### US-7.2 under Acceptance Criteria

---

## Requirements

### Functional Requirements

- **FR-001**: System MUST create a Session when a cashier starts using a register.
- **FR-002**: A Session MUST record: cashier, register, start date/time, end date/time (when ended), starting cash, ending cash (when ended), and associated sales transactions (Feature 8).
- **FR-003**: Starting a session MUST require an existing register number and starting cash greater than 0.
- **FR-004**: The cashier MUST be authenticated (Feature 1) and linked to a Cashier record (Feature 5).
- **FR-005**: System MUST reject start if the register is not in the system or starting cash is not greater than 0.
- **FR-006**: Ending a session MUST require an active session and an ending cash count.
- **FR-007**: On end, system MUST display (return) over/short amount: `endingCash - (startingCash + net cash from session sales payments)`.
- **FR-008**: A cashier MUST have at most one active session at a time; a register MUST have at most one active session at a time.
- **FR-009**: Only cashiers (role `cashier`) may start/end their own session; managers may view session results for reporting (Feature 10) but session start/end UI is cashier-facing.

**Over/short calculation (minimal for this feature):**

- Until Feature 8 ships, expected drawer = starting cash (no sales); over/short = endingCash − startingCash.
- After Feature 8: expected drawer = startingCash + sum of cash payment amounts − cash change given on completed sales in the session (document exact formula in `behavior.md` when sale payments exist).

---

## Assumptions

- Features 1, 5, and 6 on `dev`.
- Auth login already established an `AuthSession` in `AppContext`; start session does not re-prompt for password.
- Stand-alone desktop client: one cashier session per running JVM ([ADR-0004](../docs/adr/0004-java-swing-ui.md)).
- Training mode (NFR) is out of scope for this feature.

---

## Edge Cases

- Starting cash ≤ 0 → `ValidationException`
- Unknown register → `ValidationException` or `NotFoundException`
- Register already has active session → `DuplicateException` or `ValidationException`
- Cashier already has active session → `DuplicateException` or `ValidationException`
- End with no active session → `ValidationException`
- Non-cashier role attempting start/end → `NotAuthorizedException`
- No `AuthSession` → `NotAuthenticatedException`
- Negative ending cash → `ValidationException`

---

## Success Criteria

- **SC-001**: Every Gherkin scenario has at least one automated JUnit test before merge
- **SC-002**: Cashier can start a session with valid register and starting cash > 0
- **SC-003**: Invalid register or non-positive starting cash is rejected
- **SC-004**: Ending session returns over/short relative to starting cash (and sales when present)

---

## Data Ownership & Isolation

- A cashier may only start/end sessions for their own Cashier identity.
- Managers do not impersonate cashier sessions in this feature.

---

## Key Entities

- **Sales Session**: period a cashier uses a register; holds starting/ending cash and links to sales
- **Cashier**: employee on the session
- **Register**: device for the session

---

## Service Requirements

| Service | Method | Auth | Role | Notes |
|---------|--------|------|------|-------|
| `SessionService` | `getCurrent() → SessionView` | required | `CASHIER` | Returns active session for the authenticated cashier. Throws `NotFoundException` when none is active. |
| `SessionService` | `start(registerId, startingCash) → SessionView` | required | `CASHIER` | Creates session for authenticated cashier and register. `startingCash` must be > 0. |
| `SessionService` | `end(endingCash) → SessionView` | required | `CASHIER` | Ends active session; `SessionView` includes `overShort`. |

**Start parameters:** `registerId` (long), `startingCash` (decimal).  
**End parameters:** `endingCash` (decimal).  
**`SessionView` includes:** session id, cashier, register, start/end date-time, starting/ending cash, `overShort` (on end).

**Errors:** throw `ValidationException`, `DuplicateException`, `NotFoundException`, `NotAuthenticatedException`, or `NotAuthorizedException` with a human-readable message.

---

## Screen Requirements

| Component | Access |
|-----------|--------|
| `SessionPanel` | cashier (shown in `MainFrame` register home) |

- Start: select/enter register, enter starting cash, Start Session button.
- End: enter ending cash count, End Session button; prominently show over/short result from `SessionView`.
- Block `SalePanel` (Feature 8) until an active session exists.

**UI diagrams** (from System Design Document):

| Screen | Wireframe |
|--------|-----------|
| Start Session | ![Start Session](../docs/ui/feature-7-sales-session/start-session.png) — [start-session.png](../docs/ui/feature-7-sales-session/start-session.png) |
| End Session | ![End Session](../docs/ui/feature-7-sales-session/end-session.png) — [end-session.png](../docs/ui/feature-7-sales-session/end-session.png) |
| POS Menu | ![POS Menu](../docs/ui/menus/pos-menu.png) — [pos-menu.png](../docs/ui/menus/pos-menu.png) |

---

## Data Model Requirements

### sales_sessions

| Column | Notes |
|--------|-------|
| id | PK |
| cashierId | FK, required |
| registerId | FK, required |
| startDateTime | required |
| endDateTime | null while active |
| startingCash | decimal, required, > 0 |
| endingCash | decimal, null while active |
| overShort | decimal, set on end (optional cached) |

---

## Acceptance Criteria (Gherkin)

### US-7.1 — Start a sales session

#### Scenario: Cashier starts a session on a register
* **Given** a cashier is authorized
* **And** register "1" exists
* **When** the cashier selects register "1" and enters starting cash greater than 0
* **Then** the system starts a session for that cashier and register with the opening cash

#### Scenario: Cashier cannot start session with invalid register or cash
* **Given** a cashier is authorized
* **When** the cashier attempts to start with an unknown register or starting cash not greater than 0
* **Then** the system does not start the session
* **And** the system throws `ValidationException` or `NotFoundException`

### US-7.2 — End a sales session

#### Scenario: Cashier ends a session and sees over and short
* **Given** a cashier is in an active session with starting cash 100.00
* **When** the cashier enters ending cash 105.00 and ends the session
* **Then** the session is ended
* **And** the system displays over/short of 5.00 (with no sales yet)

#### Scenario: Cashier cannot end session when none is active
* **Given** a cashier has no active session
* **When** the cashier attempts to end a session
* **Then** the system throws `ValidationException`

---

## Test Coverage Map

| Story | Scenario | Test class | Display name |
|-------|----------|------------|--------------|
| US-7.1 | Cashier starts a session on a register | `app/src/test/java/edu/oc/pos/service/SessionServiceTest.java` | `@DisplayName("Cashier starts a session on a register")` |
| US-7.1 | Cashier cannot start session with invalid register or cash | `app/src/test/java/edu/oc/pos/service/SessionServiceTest.java` | `@DisplayName("Cashier cannot start session with invalid register or cash")` |
| US-7.2 | Cashier ends a session and sees over and short | `app/src/test/java/edu/oc/pos/service/SessionServiceTest.java` | `@DisplayName("Cashier ends a session and sees over and short")` |
| US-7.2 | Cashier cannot end session when none is active | `app/src/test/java/edu/oc/pos/service/SessionServiceTest.java` | `@DisplayName("Cashier cannot end session when none is active")` |

---

## Agent implementation request

Copy when asking Cursor to implement this feature (`@` this file):

```text
Implement Feature 7 from @features/feature-7-sales-session.md on branch `feature/7-sales-session`.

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

*   Making sales within the session — Feature 8
*   Cashier over/short reports by day/month — Feature 10
*   Training mode sessions (NFR)
*   HTTP/REST API or JWT Bearer tokens
