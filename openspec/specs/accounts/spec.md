# accounts Specification

## Purpose

Sign-up and sign-in to a self-hosted recipe server.

## Requirements

### Requirement: Registration

The server SHALL create an account from a valid email address and a password of at least 8 characters, store only a bcrypt hash and return a token.

#### Scenario: Known address

- **WHEN** the email address is already registered
- **THEN** the answer is 409

#### Scenario: Invalid input

- **WHEN** the address is malformed or the password too short
- **THEN** the answer is 400

### Requirement: Sign-in

The server SHALL return a token for the right credentials and MUST NOT reveal whether the address or the password was wrong.

#### Scenario: Wrong password

- **WHEN** the address exists but the password is wrong
- **THEN** the answer is 401 with the same message as for an unknown address

### Requirement: Startup safety

The server SHALL refuse to start without a JWT secret, and without a list of allowed web origins unless development mode is on.

#### Scenario: No origins in production

- **WHEN** allowed origins are not configured and development mode is off
- **THEN** the server fails to start with an explanation
