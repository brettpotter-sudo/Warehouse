# Feature: Warehouse Worker Management



**Feature ID:** 7

**Branch pattern:** `feature/7-warehouse-worker-management`

**Status:** Draft

**Created:** 2026-12-14

**Input:** Manager keeps track of warehouse staff.

**Depends on:** Feature 1 - User Authentication

---  


## User Stories

### US-7.1: Add a worker

**As a** manager

**I want to** add a new worker with their name and role.

**So that** they can sign in and know where to go.

**Priority:** P1

### US-7.2: Update a worker

**As a** manager

**I want to** update information about our workers

**So that** worker details are up to date

**Priority:** P1

### US-7.3: Deactivate a worker

**As a** manager

**I want to** define a specific worker as not active 

**So that** they can no longer sign in but their work record is still saved.

**Priority:** P2

---



## Requirements

### Functional Requirements

- **FR-001**: System MUST give managers the ability to add, update, and deactivate workers.

- **FR-002**: System MUST NOT to be a worker with multiple roles.

- **FR-003**: System MUST NOT allow deactivated workers to sign in.

---



## Key Entities

- **worker**: A paid member who does tasks according to their role at the warehouse.
---

## Initial Data Model

### `workers` table

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `name` | STRING | Required |
| `role` | STRING | One role per worker |
| `active` | BOOLEAN | Default true; false = deactivated |
---



## Acceptance Criteria

### US-7.1 - Add a worker

#### Scenario: New worker gets added by manager

* **Given** the manager signs in

* **When** the manager adds a new worker with their name and role then saves

* **Then** the worker gets added to the system


### US-7.2 - Update a workers

#### Scenario: Manager updates a worker's information

* **Given** a worker is selected

* **When** the manager changes the information of the worker and saves

* **Then** the newly changed information is saved

### US-7.3 - Deactivate a worker

#### Scenario: worker gets deactivated by a manager

* **Given** an current worker is selected

* **When** the worker is deactivated by the manager

* **Then** the worker is no longer able to sign in

