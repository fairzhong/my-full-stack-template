## Purpose

Define user profile and user administration behavior across normal-user and superuser roles.

## Requirements

### Requirement: Authenticated users can access their own profile

The system SHALL provide authenticated users with access to their own profile data.

#### Scenario: Read own profile

- **WHEN** an authenticated user requests their profile
- **THEN** the system returns that user's profile information

#### Scenario: Update own profile

- **WHEN** an authenticated user submits valid profile updates
- **THEN** the system persists the changes to that user's profile

### Requirement: Authenticated users can change their own password

The system SHALL allow authenticated users to change password by providing current and new passwords.

#### Scenario: Password change succeeds

- **WHEN** a user submits the correct current password and a valid new password
- **THEN** the system updates the password for that user

### Requirement: Superusers can manage users

The system SHALL restrict user management operations (list/create/update/delete other users) to superusers.

#### Scenario: Superuser lists users

- **WHEN** a superuser requests the users collection
- **THEN** the system returns paginated user records

#### Scenario: Non-superuser denied admin action

- **WHEN** a non-superuser attempts a superuser-only user management action
- **THEN** the system returns a permission error
