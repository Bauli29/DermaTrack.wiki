# FR-002: User Authentication

## Overview
The system shall authenticate users via email/password with session management and password reset functionality.

## Process
Users log in by entering their email and password. The system authenticates the credentials, creates a secure session token, and grants access to the application. Users can optionally select "Remember Me" for persistent sessions or request a password reset if needed.

## Mockup

<img width="720" height="512" alt="FR002MockUp" src="https://github.com/user-attachments/assets/d6bc4f07-5d36-4326-82b8-acb570b03031" />

## Flow of Events

### Basic Flow - Login
1. User navigates to login page
2. User enters email address
3. User enters password
4. User optionally checks "Remember Me"
5. User submits login form
6. System validates credentials
7. System creates session token
8. System redirects user to dashboard
9. User is logged in

### Alternative Flow - Password Reset
1. User clicks "Forgot Password" link
2. User enters email address
3. System sends password reset email
4. User clicks reset link in email
5. User enters new password (twice)
6. System validates new password
7. System updates password
8. User is redirected to login page

### Alternative Flows
- **Invalid Credentials**: System displays error message, user can retry
- **Account Not Activated**: System notifies user to confirm email first
- **Reset Link Expired**: System prompts user to request new reset link

### Sequence Diagram

<img width="3420" height="2384" alt="FR002SequenceDiagramm" src="https://github.com/user-attachments/assets/e02ac562-3a7a-43e7-b00d-8dc792fa267f" />

## Special Requirements
- Session tokens must use JWT with secure signing
- Session timeout: 24 hours (or 30 days with "Remember Me")
- Password reset links must expire after 1 hour
- Maximum 5 failed login attempts before temporary lockout (15 minutes)

## Preconditions
- User has a registered and activated account
- Login page is accessible
- For password reset: User has access to registered email

## Postconditions
- User is authenticated and has valid session token
- User can access protected pages
- Session is logged for security audit

## Story Points
[8, to be estimated by development team]

## Related Use Cases
- [FR-001: User Registration](FR-001-User-Registration)
- [FR-004: Logout](FR-004-Logout)

## Back to
[3. Specific Requirements](3-Specific-Requirements)
