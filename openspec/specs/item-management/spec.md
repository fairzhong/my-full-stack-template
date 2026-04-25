## Purpose

Define behavior for CRUD management of user-owned items in the dashboard and API.

## Requirements

### Requirement: Authenticated users can manage their own items

The system SHALL allow authenticated users to create, read, update, and delete their own items.

#### Scenario: Create item

- **WHEN** an authenticated user submits valid item data
- **THEN** the system creates an item owned by that user

#### Scenario: Read own item

- **WHEN** an authenticated user requests an item they own
- **THEN** the system returns that item

#### Scenario: Update own item

- **WHEN** an authenticated user submits valid updates for an item they own
- **THEN** the system updates that item

#### Scenario: Delete own item

- **WHEN** an authenticated user deletes an item they own
- **THEN** the system removes that item

### Requirement: Item access control

The system SHALL prevent users from accessing items they do not own unless they are superusers.

#### Scenario: Non-owner cannot access foreign item

- **WHEN** a non-superuser requests an item owned by another user
- **THEN** the system returns a not-found or permission error response

#### Scenario: Superuser can access any item

- **WHEN** a superuser requests any existing item
- **THEN** the system returns the requested item
