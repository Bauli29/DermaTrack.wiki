# FR-003: Profile Management

## 1. Introduction

### 1.1 Purpose
The purpose of this Use-Case Realization Specification is to document the implementation details, flows, and requirements for the profile management functionality in the DermaTrack application.

### 1.2 Scope
This Use-Case Realization Specification covers the FR-003 Profile Management use case from the DermaTrack Use Case Model. It affects user data management, account security features, GDPR compliance mechanisms, and data retention policies.

### 1.3 Definitions, Acronyms, and Abbreviations
- **GDPR**: General Data Protection Regulation

### 1.4 References
- [3. Specific Requirements](3-Specific-Requirements)
- [FR-001: User Registration](FR-001-User-Registration)
- [FR-002: User Authentication](FR-002-User-Authentication)
- DermaTrack Data Retention Policy
- GDPR Compliance Documentation
- DermaTrack UI Mockups (Appendix C)

### 1.5 Overview
The system shall allow users to manage their personal information, passwords, and account deletion. This document is organized into three main sections: Introduction (current section), Flow (section 2) describing the profile management process flows and diagrams, and Derived Requirements (section 3) covering functional, non-functional, data privacy, and UI/UX requirements.

## 2. Flow

### 2.1 Basic Flow - Update Profile
1. User navigates to profile settings
2. System displays current profile information
3. User modifies desired fields
4. User clicks "Save Changes"
5. System validates input
6. System updates database
7. System displays success message
8. Profile is updated

### 2.2 Alternative Flows

#### Change Password
1. User navigates to profile settings
2. User clicks "Change Password"
3. User enters current password
4. User enters new password (twice)
5. System validates current password
6. System validates new password complexity
7. System updates password
8. System displays success message
9. System sends confirmation email

#### Delete Account
1. User navigates to profile settings
2. User clicks "Delete Account"
3. System displays confirmation dialog with data retention information
4. User confirms deletion by entering password
5. System validates password
6. System marks account for deletion
7. System applies data retention policies
8. User is logged out and redirected

#### Validation Error
System displays specific error and prompts correction

#### Incorrect Current Password
System rejects password change attempt

#### Email Already in Use
System notifies user if trying to change to existing email

### 2.3 Sequence Diagram
<img width="2732" height="2482" alt="FR003SequenceDiagramm" src="https://github.com/user-attachments/assets/a4028387-9004-4325-86c5-6d7e43106436" />

<img width="2788" height="2462" alt="FR003SequenceDiagramm" src="Images/FR003SequenceDiagramm.png" />

### 2.4 Preconditions
- User is logged in
- User has an active account
- Profile settings page is accessible

### 2.5 Postconditions
- Profile information is updated in database
- User receives confirmation of changes
- For account deletion: user is logged out and account is marked as deleted

## 3. Derived Requirements

### 3.1 Functional Requirements
- Email changes must be confirmed via email verification
- Password must meet complexity requirements (minimum 8 characters, mixed case, numbers, special characters)
- Account deletion must comply with GDPR and data retention policies

### 3.2 Non-Functional Requirements
- Profile updates must be processed within 2 seconds
- Account deletion must complete within 24 hours
- Confirmation emails must be sent within 1 minute
- Database transactions must be atomic (all-or-nothing)

### 3.3 Data Privacy Requirements
- Personal data export capability (GDPR compliance)
- Clear communication of data retention policies
- Secure deletion of Personally Information from all systems

### 3.4 UI/UX Requirements
- Clear indication of required vs. optional fields
- Real-time validation feedback
- Confirmation dialogs for destructive actions
- Accessible form design
- Mobile-responsive layout

## Mockup

<img width="720" height="512" alt="FR003MockUp" src="Images/FR003MockUp.png" />

## Story Points
5

## Related Use Cases
- [FR-001: User Registration](FR-001-User-Registration)
- [FR-002: User Authentication](FR-002-User-Authentication)

## Back to
[3. Specific Requirements](3-Specific-Requirements)
