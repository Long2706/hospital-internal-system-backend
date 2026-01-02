# Hospital Internal Management System (Backend)

This repository documents a **production-level backend system** developed for internal operations of a general hospital.

The source code is intentionally kept private due to security, data privacy, and real-world healthcare production requirements.

---

## Overview

The system supports daily hospital operations across multiple departments, including HR, administration, finance, medical services, and customer support.

It is actively used by hospital staff, management, and patients, with strict role-based access control and secure data handling.

---

## Core Functionalities

### Employee & Organization Management
- Create and manage employee profiles
- Department and division-based structure
- Role-based access control enforced at database and API levels
- Separate database tables and schemas per domain
- Strict permission mapping aligned with real hospital workflows

### Secure Document Storage (PDF)
- Upload and manage employee and operational documents
- Integrated with Google Cloud Storage APIs
- Automatic PDF compression before cloud upload to reduce storage usage
- Secure access control for viewing and downloading documents

### Patient Portal
- Patient user accounts
- Secure online access to medical test results
- Controlled visibility of personal medical records
- Real-time status updates synced with internal systems

### HR & Payroll Management
- Employee user accounts for viewing payroll and salary slips
- Internal payroll access control
- Support for tax code lookup to assist HR operations
- Managers and directors can:
  - Assign tasks
  - Create internal work plans
  - Manage employee responsibilities

### Real-time Internal Communication
- Real-time internal chat system for hospital staff
- Used for coordination between departments
- Low-latency communication via WebSocket-based architecture

### Automated PDF Generation & QR Codes
- Batch generation of PDF files for customer and internal records
- Encrypted QR codes embedded into generated PDFs
- QR codes link securely to internal verification endpoints
- Optimized for bulk printing and document distribution workflows

### Customer Support Integration (Zalo OA)
- Integrated Zalo Official Account APIs
- Centralized dashboard to:
  - Receive customer messages
  - Reply and manage conversations
  - Track customer interaction history
- Customer support workflows fully integrated into the internal dashboard

### Banking & Payment Integration
- Integrated banking APIs for QR payment generation
- Automatic payment confirmation
- Real-time payment notifications upon successful transactions
- Linked with medical examination software to confirm payment status automatically

### Appointment Registration System
- Public appointment registration links for patients
- Real-time dashboard displaying incoming registrations
- Live updates to support patient flow management

### Recruitment & Candidate Management
- Public recruitment portal for job applicants
- Candidate submission of:
  - Application forms
  - CV files
  - Identification images (CCCD)
- Internal HR dashboard to review and manage applications

### Corporate Email Management
- Integrated Google Workspace (Gmail API)
- Centralized management of corporate email accounts
- Access for executives and management to monitor and manage company communications

---

## Technology Stack

- Backend: Node.js
- Database: PostgreSQL
- ORM: Prisma
- Authentication & Authorization: JWT, Role-Based Access Control (RBAC)
- Real-time Communication: WebSocket
- Cloud Services: Google Cloud Storage APIs
- External Integrations:
  - Zalo Official Account API
  - Banking QR Payment APIs
  - Google Workspace (Gmail API)
- Deployment Environment: Linux servers

---

## My Role

- Backend Developer
- System architecture design
- Database schema design and optimization
- API development and third-party integrations
- Security, access control, and data protection
- Maintenance and performance optimization of production systems

---

## Notes

This system is actively used in a real hospital environment.

Due to confidentiality, security policies, and healthcare data protection requirements, the source code is not publicly available.

This repository is intended to provide architectural and functional context for recruiters and technical reviewers.

For further technical discussion or system walkthroughs, feel free to reach out.
