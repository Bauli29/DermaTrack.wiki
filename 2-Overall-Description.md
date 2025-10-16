# 2. Overall Description

## 2.1 Product Perspective

DermaTrack is a new, self-contained web-based application designed to help users monitor and track their skin health over time. The system operates as a comprehensive platform consisting of:

### System Architecture
- **Frontend Application:** Next.js web application providing user interface
- **Backend API Services:** Spring Boot REST API handling business logic
- **Database Layer:** PostgreSQL database for persistent data storage
- **Image Storage:** Secure storage system for skin condition photographs
- **Authentication System:** User management and security layer

### System Context

**UML Diagramm einfügen**


## 2.2 Product Functions

DermaTrack provides the following major functions:

### 2.2.1 User Management
- User registration and profile creation
- Secure authentication and authorization
- Personal health data management
- Privacy and data protection controls

### 2.2.2 Skin Tracking & Documentation
- Photograph capture and upload functionality
- Skin condition categorization and tagging
- Body area mapping and organization
- Chronological tracking of skin changes

### 2.2.3 Analysis & Monitoring
- Visual comparison of skin conditions over time
- Progress tracking and trend analysis
- Automated change detection (future enhancement)
- Timeline view of skin health journey

### 2.2.4 Data Management
- Secure data storage and retrieval
- Data export functionality (PDF reports)
- Data backup and synchronization
- GDPR-compliant data handling

### 2.2.5 Reporting & Insights
- Progress reports and summaries
- Visual charts and graphs
- Historical data visualization
- Exportable documentation for healthcare providers

## 2.3 User Classes and Characteristics

### 2.3.1 Primary Users (End Users)
**Characteristics:**
- Age range: 18-70 years
- Technology comfort: Basic to intermediate
- Health awareness: High (motivated to track skin health)
- Device usage: Primarily smartphone and desktop web browsers
- Privacy concerns: High (dealing with personal health data)

**Needs:**
- Simple, intuitive interface
- Secure data handling
- Reliable photo capture and storage
- Clear progress visualization

### 2.3.2 Healthcare Professionals (Secondary Users)
**Characteristics:**
- Medical background in dermatology or general practice
- Technology comfort: Intermediate to advanced
- Time constraints: Limited time for complex systems
- Accuracy requirements: High precision needed

**Needs:**
- Access to patient data (with consent)
- Professional reporting formats
- Integration capabilities with medical systems
- Compliance with medical standards

### 2.3.3 System Administrators
**Characteristics:**
- Technical expertise: Advanced
- Responsibility: System maintenance and user support
- Security focus: High emphasis on data protection

**Needs:**
- System monitoring and maintenance tools
- User management capabilities
- Security and backup controls
- Performance monitoring

## 2.4 Operating Environment

### 2.4.1 Client Environment
- **Web Browsers:** Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- **Mobile Devices:** iOS 14+, Android 10+
- **Screen Resolutions:** Responsive design supporting 320px to 4K displays
- **Internet Connection:** Broadband recommended for image uploads

### 2.4.2 Server Environment
- **Application Server:** Java 25 Runtime Environment
- **Web Framework:** Spring Boot 3.5+
- **Database:** PostgreSQL 13+
- **Operating System:** Linux (Ubuntu 20.04+ recommended)
- **Cloud Platform:** Deployable on AWS, Azure, or Google Cloud
- **Container Support:** Docker containerization

### 2.4.3 Development Environment
- **Frontend:** Node.js 18+, Next.js 15, React 19
- **Backend:** Java 25, Spring Boot 3.5, Maven 3.9
- **Database:** PostgreSQL with Hibernate ORM
- **Version Control:** Git with GitHub
- **IDE:** IntelliJ IDEA, VS Code

## 2.5 Design and Implementation Constraints

### 2.5.1 Regulatory Constraints
- **Data Protection:** Must comply with GDPR (EU) and applicable privacy laws
- **Healthcare Standards:** Consider HIPAA guidelines for health data
- **Accessibility:** Must meet WCAG 2.1 AA standards

### 2.5.2 Technical Constraints
- **Browser Compatibility:** Support for modern web browsers only
- **Image Formats:** Support for JPEG, PNG formats
- **File Size Limits:** Maximum 10MB per image upload
- **Response Time:** Page load times under 3 seconds
- **Concurrent Users:** Support for 1000+ concurrent users

### 2.5.3 Security Constraints
- **Authentication:** Multi-factor authentication support
- **Data Encryption:** End-to-end encryption for sensitive data
- **HTTPS:** All communications must use secure protocols
- **Password Policy:** Strong password requirements

## 2.6 Assumptions and Dependencies

### 2.6.1 Assumptions
- Users have access to devices with camera capabilities
- Users have stable internet connection for uploads
- Users are willing to provide consent for data storage
- Healthcare integration will be implemented in future versions

### 2.6.2 Dependencies
- **External Libraries:** React, Spring Boot, PostgreSQL drivers
- **Cloud Services:** Image storage and CDN services
- **Third-party Components:** Authentication providers (potential)
- **Browser APIs:** Camera API for photo capture
- **SSL Certificates:** Valid certificates for HTTPS

## 2.7 Apportioning of Requirements

### Phase 1 (MVP - Current Scope)
- Basic user registration and authentication
- Photo upload and basic organization
- Simple tracking and timeline view
- Basic reporting functionality

### Phase 2 (Future Enhancements)
- Advanced image analysis
- Healthcare provider integration
- Mobile application development
- AI-powered change detection

### Phase 3 (Extended Features)
- Telemedicine integration
- Advanced analytics and insights
- Multi-language support
- API for third-party integrations