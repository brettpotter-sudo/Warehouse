# Feature: Company Management

**Feature ID:** 2

**Branch pattern:** `feature/2-company-management`

**Status:** Draft

**Created:** 2026-12-14

**Input:** The manager keeps the company's name, address and phone up to date.

**Depends on:** Feature 1 - User Authentication

---  


## User Stories

### US-2.1: Update company information

**As a** manager

**I want to** edit the companies information

**So that** placed orders show the right company details

**Priority:** P1

---



## Requirements

### Functional Requirements

- **FR-001**: System MUST store company information.

- **FR-002**: Only managers MUST be able to make changes to company information.

- **FR-003**: Company name MUST NOT be left empty.

---



## Key Entities

- **Company**: the business who runs there warehouse

---

## Initial Data Model

### `companies` table

| Field | Type | Rules |
|-------|------|-------|
| `id` | INTEGER PK | Auto-increment |
| `name` | STRING | Required |
| `address` | STRING | Full address |
| `phone` | STRING | |

---


## Acceptance Criteria

### US-2.1 - Update company information

#### Scenario: Manager updates the company information

* **Given** a manager signs in

* **When** the manager changes the company information and saves

* **Then** the new information is saved

#### Scenario: Worker cannot update company information

* **Given** a worker signs in

* **When** the worker attempts to edit the company's name

* **Then** the system rejects it
