# FR-004: Logout

## Overview
The system shall allow users to securely log out from their account with session invalidation.

## Process
Users can log out from any page in the application. The system invalidates the session token on both server and client side, clears all session data, and redirects the user to the login page.

## Mockup

<img width="720" height="512" alt="FR004MockUp" src="https://github.com/user-attachments/assets/8c058f66-82e1-4cb2-b999-3abf351a074f" />

## Flow of Events

### Basic Flow
1. User clicks "Logout" button/link
2. System invalidates session token on server
3. System clears all client-side session data (cookies, localStorage)
4. System logs the logout event
5. User is redirected to login page
6. User is logged out

### Alternative Flows
- **Session Already Expired**: System clears client data and redirects to login
- **Network Error**: System clears client data locally and attempts server invalidation in background

### Sequence Diagram

<img width="2400" height="1288" alt="FR004SequenceDiagramm" src="https://github.com/user-attachments/assets/fe8d18fe-a175-4e31-88f5-679d47ec78bf" />

## Special Requirements
- Session invalidation must occur on server side
- All client-side session data must be cleared completely
- Logout must be accessible from all authenticated pages
- Logout event must be logged for security audit

## Preconditions
- User is logged in
- User has valid session token

## Postconditions
- Session token is invalidated on server
- Client-side session data is cleared
- User cannot access protected pages without re-authentication
- Logout event is logged

## Story Points
[referring to User-Authentication Story Points]

## Related Use Cases
- [FR-002: User Authentication](FR-002-User-Authentication)

## Back to
[3. Specific Requirements](3-Specific-Requirements)
