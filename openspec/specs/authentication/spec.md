## Purpose

Define authentication and account entry behavior for API and dashboard access.

## Requirements

### Requirement: Token-based login

The system SHALL authenticate valid user credentials and issue a bearer access token.

#### Scenario: Login succeeds with valid credentials

- **WHEN** a user submits a valid email and password
- **THEN** the API returns an access token and token type

#### Scenario: Login fails with invalid credentials

- **WHEN** a user submits an invalid email or password
- **THEN** the API returns an authentication error and no token

### Requirement: Self-service sign-up

The system SHALL allow unauthenticated users to create new accounts.

#### Scenario: Sign-up creates a new account

- **WHEN** a non-existing email is submitted with valid account details
- **THEN** the system creates a user account that can log in

### Requirement: Password recovery and reset

The system SHALL support password recovery initiation and token-based password reset.

#### Scenario: Password recovery request accepted

- **WHEN** a user requests password recovery with an email address
- **THEN** the system accepts the request and initiates recovery workflow

#### Scenario: Password reset with valid token

- **WHEN** a user submits a valid reset token and a valid new password
- **THEN** the account password is updated and the old password is no longer valid
