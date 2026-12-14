# Feature: Customer Management



**Feature ID:** 6

**Branch pattern:** `feature/6-customer-management`

**Status:** Draft

**Created:** 2026-12-14

**Input:** Helps company keep track of customers.

**Depends on:** Feature 1 - User Authentication

---  



---



## User Stories

### US-6.1: Add a customer

**As a** manager

**I want to** add a new customer store with its number, name, address, phone, contact and terms

**So that** orders can be taken and shipped to that store

**Priority:** P1

### US-6.2: Update a customer

**As a** manager

**I want to** update information on about our customers

**So that** customer details are up to date

**Priority:** P1

### US-6.3: Deactivate a customer

**As a** manager

**I want to** define a specific customer as not active 

**So that** new orders aren't made for them but their order history is still saved

**Priority:** P2

---



## Requirements

### Functional Requirements

- **FR-001**: System MUST give managers the ability to add, update, and deactivate customers.

- **FR-002**: System MUST NOT allow there to be two customers with the same id.

- **FR-003**: System MUST NOT allow deactivated customers to make new orders.

---


## Key Entities



## Key Entities

- **Customer**: a store that requests shipments from the warehouse

---

## Initial Data Model

### `customers` table

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `number` | STRING | Unique |
| `name` | STRING | |
| `address` | STRING | |
| `phone` | STRING | |
| `contact Name` | STRING | |
| `terms` | STRING | |
| `active` | BOOLEAN | Default true; false = deactivated |

---



## Acceptance Criteria

### US-6.1 - Add a customer

#### Scenario: New customer gets added by manager

* **Given** the manager signs in

* **When** the manager adds a new customer with their number, name and address and saves

* **Then** the customer gets added to the system

#### Scenario: Customer with existing number cannot be added by manager

* **Given** customer number already exists

* **When** the manager tries to add another customer with that number

* **Then** the system does not add the customer and shows an error

### US-6.2 - Update a customers information

#### Scenario: Manager updates a customer's information

* **Given** a customer is selected

* **When** the manager changes the information of the customer and saves

* **Then** the newly changed information is saved

### US-6.3 - Deactivate a customer

#### Scenario: Customer gets deactivated by a manager

* **Given** an current customer is selected

* **When** the customer is deactivated by the manager

* **Then** the customer is no longer selectable for new orders

