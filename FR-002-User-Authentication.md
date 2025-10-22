# FR-002: User Authentication

## 1. Introduction

### 1.1 Purpose
The purpose of this Use-Case Realization Specification is to document the implementation details, flows, and requirements for the user authentication functionality in the DermaTrack application.

### 1.2 Scope
This Use-Case Realization Specification covers the FR-002 User Authentication use case from the DermaTrack Use Case Model. It affects the authentication system, session management, password recovery features, and overall security infrastructure of the application.

### 1.3 Definitions, Acronyms, and Abbreviations


### 1.4 References
- [3. Specific Requirements](3-Specific-Requirements)
- [FR-001: User Registration](FR-001-User-Registration)
- [FR-004: Logout](FR-004-Logout)
- DermaTrack Security Architecture Document
- DermaTrack UI Mockups (Appendix C)

### 1.5 Overview
The system shall authenticate users via email/password with session management and password reset functionality. This document is organized into three main sections: Introduction (current section), Flow (section 2) describing the authentication process flows and diagrams, and Derived Requirements (section 3) covering functional, non-functional, security, and UI/UX requirements.

## 2. Flow

### 2.1 Basic Flow - Login
1. User navigates to login page
2. User enters email address
3. User enters password
4. User optionally checks "Remember Me"
5. User submits login form
6. System validates credentials
7. System creates session token
8. System redirects user to dashboard
9. User is logged in

### 2.2 Alternative Flows

#### Password Reset
1. User clicks "Forgot Password" link
2. User enters email address
3. System sends password reset email
4. User clicks reset link in email
5. User enters new password (twice)
6. System validates new password
7. System updates password
8. User is redirected to login page

#### Invalid Credentials
System displays error message, user can retry

#### Account Not Activated
System notifies user to confirm email first

#### Reset Link Expired
System prompts user to request new reset link

### 2.3 Sequence Diagram

<img width="3122" height="2246" alt="FR002SequenceDiagramm" src="https://github.com/user-attachments/assets/2fe36e50-4b29-4b52-8035-8801de34982a" />


### 2.4 Preconditions
- User has a registered and activated account
- Login page is accessible
- For password reset: User has access to registered email

### 2.5 Postconditions
- User is authenticated and has valid session token
- User can access protected pages
- Session is logged for security audit

## 3. Derived Requirements

### 3.1 Functional Requirements
- Session timeout: 24 hours 
- Password reset links must expire after 1 hour

### 3.2 Non-Functional Requirements
- Login process must complete within 1 second
- System must support 1000 concurrent authentication requests
- Password reset email must be sent within 30 seconds

### 3.3 Security Requirements
- All authentication endpoints must use HTTPS
- Protection against brute force attacks

### 3.4 UI/UX Requirements
- Clear feedback for authentication errors (without revealing account existence)
- Password visibility toggle
- Accessible form design

## Mockup

<img width="720" height="512" alt="FR002MockUp" src="https://github.com/user-attachments/assets/d6bc4f07-5d36-4326-82b8-acb570b03031" />

## Story Points
8

## Related Use Cases
- [FR-001: User Registration](FR-001-User-Registration)
- [FR-004: Logout](FR-004-Logout)

## Back to
[3. Specific Requirements](3-Specific-Requirements)
