# FR-001: User Registration

## Overview
The system shall allow users to create accounts using email and password with validation and confirmation.

## Process
Users register by providing their email address and a secure password. The system validates the email format, enforces password complexity requirements, and sends a confirmation email. Upon clicking the confirmation link, the user's account is activated.

## Mockup

<img width="1440" height="1024" alt="FR001MockUp" src="https://github.com/user-attachments/assets/8f4f6c77-00ae-4c96-8822-4f4142489c30" />

## Flow of Events

### Basic Flow
1. User navigates to registration page
2. User enters email address
3. User enters password (twice for confirmation)
4. System validates email format
5. System validates password complexity
6. User submits registration form
7. System creates user account (inactive status)
8. System sends confirmation email
9. User receives email and clicks confirmation link
10. System activates user account
11. User is redirected to login page

### Alternative Flows
- **Invalid Email**: System displays error message and prompts user to correct email
- **Weak Password**: System displays password requirements and prompts user to create stronger password
- **Passwords Don't Match**: System displays error and prompts user to re-enter passwords
- **Email Already Exists**: System notifies user that email is already registered

### Sequence Diagram
<img width="3048" height="1310" alt="FR001SequenceDiagramm" src="https://github.com/user-attachments/assets/d9293dc1-9926-41c6-a66e-36abd7944509" />


## Special Requirements
- Email validation must follow RFC 5322 standard
- Password must contain minimum 8 characters, mixed case, numbers, and special characters
- Confirmation email must be sent within 1 minute of registration
- Confirmation link must expire after 24 hours

## Preconditions
- User is not currently logged in
- User has a valid email address
- Registration page is accessible

## Postconditions
- User account is created in the system
- User can log in after email registeration

## Story Points
[7, to be estimated by development team] 

## Related Use Cases
- [FR-002: User Authentication](FR-002-User-Authentication)
- [FR-003: Profile Management](FR-003-Profile-Management)

## Back to
[3. Specific Requirements](3-Specific-Requirements)
