# 🚀 Sprint 1: Foundation Building & Territory Division

**Project:** Document Management System (The Archive)  
**Sprint:** Sprint 1  
**Duration:** 3 hours (Planning, Execution & Review)  
**Date:** Week 1, April 18-20, 2026  
**Status:** 🔄 In Planning

---

## 📑 Table of Contents

1. [Sprint Overview](#sprint-overview)
2. [Sprint Goals](#sprint-goals)
3. [Team Structure & Assignments](#team-structure--assignments)
4. [Product Backlog](#product-backlog)
5. [Sprint Backlog](#sprint-backlog)
6. [Sprint Planning](#sprint-planning)
7. [User Stories & Acceptance Criteria](#user-stories--acceptance-criteria)
8. [Team Tasks & Deliverables](#team-tasks--deliverables)
9. [Dependencies & Risks](#dependencies--risks)
10. [Sprint Review](#sprint-review)
11. [Sprint Retrospective](#sprint-retrospective)
12. [Resources & Timeline](#resources--timeline)

---

## 📊 Sprint Overview

### Sprint Information

```
Sprint ID:              SPRINT-1
Sprint Name:            Foundation Building & Territory Division
Duration:              3 hours
Type:                  Foundation/Setup Sprint
Start Date:            April 11, 2026
End Date:              April 11, 2026
Number of Teams:       4
Number of Stories:     4 (+ 1 Bonus)
Story Points:          21 points (13 + 8 bonus)
```

### Vision & Goal

**Primary Goal:** All 4 teams successfully set up their respective parts and can run them **independently**.

**Key Outcomes:**
✅ Each team has a functional, independent module  
✅ Backend & Frontend can communicate via APIs  
✅ Database schemas are implemented  
✅ All teams understand the architecture & their responsibilities  
✅ Foundation laid for future sprints

---

## 🎯 Sprint Goals

### Goal 1: Independent Team Setup

- Each team works on their isolated module
- Minimal interdependencies in Sprint 1
- Teams can develop and test independently

### Goal 2: Core Infrastructure

- Database tables created
- Basic API endpoints functional
- Frontend forms & UI setup

### Goal 3: Integration Points Defined

- Clear API contracts defined
- Teams know how to call each other
- Shared utilities (logging, error handling) prepared

### Goal 4: Technical Foundation

- Project structure established
- Build & deployment pipeline working
- Development environment ready for all teams

---

## 👥 Team Structure & Assignments

### Team Distribution

```
┌─────────────────────────────────────────────────────────┐
│         Sprint 1: 4 Teams, 4 Stories + 1 Bonus        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  TEAM 1: Core & Auth          │  TEAM 2: Storage      │
│  ├─ Backend: 1-2 devs         │  ├─ Backend: 1-2 devs│
│  ├─ Frontend: 1 dev           │  ├─ Frontend: 1 dev  │
│  └─ Story 1: Login & Auth     │  └─ Story 2: Upload  │
│     (13 points)               │     (13 points)      │
│                               │                      │
├───────────────────────────────┼──────────────────────┤
│                               │                      │
│  TEAM 3: Metadata             │  TEAM 4: Log         │
│  ├─ Backend: 1-2 devs         │  ├─ Backend: 1 dev   │
│  ├─ Frontend: 1 dev           │  ├─ Frontend: 1 dev  │
│  └─ Story 3: Categories       │  └─ Story 4: Audit   │
│     (13 points)               │     (8 points BONUS) │
│                               │                      │
└─────────────────────────────────────────────────────────┘
```

### Team Roles & Responsibilities

#### 👨‍💼 Team 1: Core & Authentication Team

```
Focus: Authentication, Authorization & Login

Members:
  • Backend Lead: Full Auth Logic (2 devs)
  • Frontend Lead: Login UI (1 dev)
  • QA: Auth Flow Testing

Deliverables:
  ✓ Login API endpoint
  ✓ User Role system (Admin/User)
  ✓ JWT token generation & validation
  ✓ Login Form with token storage
  ✓ Sample users in database
  ✓ API Documentation

Technology Stack:
  • Backend: Spring Security, JWT, BCrypt
  • Frontend: React Form, localStorage
  • Database: User table with roles
```

#### 📦 Team 2: Storage & Document Upload Team

```
Focus: File handling, storage & upload management

Members:
  • Backend Lead: File Processing (2 devs)
  • Frontend Lead: Upload UI (1 dev)
  • QA: Upload Flow Testing

Deliverables:
  ✓ File upload API endpoint
  ✓ Local file storage logic
  ✓ File path management
  ✓ Upload UI with file selector
  ✓ Progress bar (fake/real)
  ✓ File validation logic
  ✓ API Documentation

Technology Stack:
  • Backend: Spring Web, MultipartFile, File I/O
  • Frontend: HTML5 File Input, fetch/axios
  • Storage: Local filesystem or Cloud (S3)
```

#### 🏷️ Team 3: Metadata & Categorization Team

```
Focus: Category/Tag management & metadata

Members:
  • Backend Lead: CRUD Operations (2 devs)
  • Frontend Lead: Category UI (1 dev)
  • QA: CRUD Testing

Deliverables:
  ✓ Category table (Create, Read, Update, Delete)
  ✓ Category API endpoints (CRUD)
  ✓ Category management UI
  ✓ Validation logic
  ✓ API Documentation

Technology Stack:
  • Backend: Spring Data JPA, Repository Pattern
  • Frontend: React CRUD components
  • Database: Category table
```

#### 📝 Team 4: Logging & Audit Team

```
Focus: Audit logging, activity tracking

Members:
  • Backend Lead: Log Logic & Helper (1-2 devs)
  • Frontend Lead: Log Display UI (1 dev)
  • QA: Logging Testing

Deliverables:
  ✓ AuditLog table design
  ✓ Logging helper function (shared)
  ✓ AuditLog API endpoints (READ)
  ✓ Log listing UI with table
  ✓ Timestamp & user tracking
  ✓ API Documentation

Technology Stack:
  • Backend: Spring Data, Logger, Aspects
  • Frontend: React Table, Data display
  • Database: AuditLog table
```

---

## 📦 Product Backlog

### Backlog Items (Prioritized)

| Priority | Epic     | Story                     | Points | Team   | Status  |
| -------- | -------- | ------------------------- | ------ | ------ | ------- |
| P1       | Auth     | S1: Login & Authorization | 13     | Team 1 | Backlog |
| P1       | Storage  | S2: Document Upload       | 13     | Team 2 | Backlog |
| P1       | Metadata | S3: Categorization        | 13     | Team 3 | Backlog |
| P2       | Logging  | S4: Audit Log             | 8      | Team 4 | Backlog |
| P3       | Future   | S5: Document Listing      | -      | TBD    | Future  |
| P3       | Future   | S6: Document Sharing      | -      | TBD    | Future  |
| P3       | Future   | S7: Search & Filter       | -      | TBD    | Future  |
| P3       | Future   | S8: User Management       | -      | TBD    | Future  |

---

## 🎬 Sprint Backlog

### Selected Stories for Sprint 1

```
SPRINT GOAL: Setup & Territory Division
All 4 teams independently build their assigned modules

┌─────────────────────────────────────────────────────┐
│ Story 1: Login & Authorization (Team 1)             │
│ Points: 13                                          │
├─────────────────────────────────────────────────────┤
│ Subtasks:                                          │
│  • Design User table schema                        │
│  • Implement Login API (POST /api/auth/login)      │
│  • Implement JWT token generation                  │
│  • Create role-based authorization                 │
│  • Create Login form UI                            │
│  • Integrate token storage (localStorage)          │
│  • Seed sample users in database                   │
│  • Write API documentation                         │
│  • Write unit tests                                │
│  • Manual testing & bug fixes                      │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│ Story 2: File Upload (Team 2)                       │
│ Points: 13                                          │
├─────────────────────────────────────────────────────┤
│ Subtasks:                                          │
│  • Design Document table schema                    │
│  • Implement file upload API                       │
│  • Create file validation logic                    │
│  • Configure file storage directory                │
│  • Build file upload form UI                       │
│  • Add progress bar (visual feedback)              │
│  • Implement file listing endpoint                 │
│  • Handle file types (PDF, DOCX, etc)             │
│  • Write API documentation                         │
│  • Write unit tests                                │
│  • Manual testing & bug fixes                      │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│ Story 3: Categorization (Team 3)                    │
│ Points: 13                                          │
├─────────────────────────────────────────────────────┤
│ Subtasks:                                          │
│  • Design Category table schema                    │
│  • Implement CREATE category API                   │
│  • Implement READ categories API                   │
│  • Implement UPDATE category API                   │
│  • Implement DELETE category API                   │
│  • Build category form UI                          │
│  • Build category list UI                          │
│  • Implement validation logic                      │
│  • Write API documentation                         │
│  • Write unit tests                                │
│  • Manual testing & bug fixes                      │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│ Story 4: Audit Logging [BONUS] (Team 4)             │
│ Points: 8                                           │
├─────────────────────────────────────────────────────┤
│ Subtasks:                                          │
│  • Design AuditLog table schema                    │
│  • Create logging helper function                  │
│  • Implement log creation API                      │
│  • Implement log retrieval API                     │
│  • Build log table UI                              │
│  • Add timestamp & user tracking                   │
│  • Implement filtering options                     │
│  • Write API documentation                         │
│  • Write unit tests                                │
│  • Manual testing & bug fixes                      │
└─────────────────────────────────────────────────────┘
```

---

## 📋 Sprint Planning

### Sprint Planning Meeting

**Date:** April 18, 2026 (Start of Sprint)  
**Duration:** 30 minutes  
**Attendees:** All team leads, Product Owner, Scrum Master

### Planning Agenda

1. **Sprint Goal Review** (5 min)
   - Each team understands the goal
   - Territory is clearly divided
   - No overlap between teams

2. **User Story Walkthrough** (15 min)
   - Story 1: Login & Auth
   - Story 2: File Upload
   - Story 3: Categories
   - Story 4: Audit Log

3. **Acceptance Criteria Review** (5 min)
   - Each AC clearly understood
   - Definition of Done confirmed

4. **Task Breakdown & Estimation** (10 min)
   - Team 1: 10+ tasks
   - Team 2: 10+ tasks
   - Team 3: 10+ tasks
   - Team 4: 8+ tasks

5. **Dependencies & Risks** (5 min)
   - Identify blockers
   - Plan mitigation

6. **Q&A & Clarifications** (5 min)

---

## 👤 User Stories & Acceptance Criteria

### 📖 Story 1: Authorization and Login

```markdown
## User Story 1: Authorization and Login

### Title

As a System, I need to support 2 Roles (Admin and User) for secure login.

### Story Points: 13

### Team: Team 1 (Core & Auth)

### Description

The system must have a secure login mechanism with two distinct roles:

- Admin: Full system access, can manage users and settings
- User: Standard access, can manage own documents

### Acceptance Criteria

□ AC 1.1: Backend Login API

- Endpoint: POST /api/auth/login
- Input: { email, password }
- Output: { token, userId, role, email }
- Validates email & password
- Returns JWT token (24h expiry)
- Handles invalid credentials gracefully
- API documented & tested

□ AC 1.2: User Role System

- User table has 'role' field (ENUM: ADMIN, USER)
- Role determines access level
- Authorization middleware checks role
- Different endpoints accessible by different roles

□ AC 1.3: Secure Password Handling

- Passwords hashed with BCrypt (10+ rounds)
- Raw passwords never stored
- Password validation on login

□ AC 1.4: JWT Token Management

- Token generated on successful login
- Token contains user ID & role
- Token validation on protected endpoints
- Token expiration handling
- Refresh token logic (optional)

□ AC 1.5: Sample Users in Database

- Admin user: admin@example.com / admin123
- Regular user: user@example.com / user123
- Both users can login successfully
- Roles properly assigned

□ AC 1.6: Frontend Login Form

- Form has email & password inputs
- Form validation (email format, password length)
- Form submission to API
- Success: Token saved to localStorage, redirect to dashboard
- Error: Display error message
- Loading state while submitting

□ AC 1.7: Token Storage & Management

- Token saved to localStorage after login
- Token used in Authorization header for API calls
- Token removed from localStorage on logout
- Token validated before each API call

□ AC 1.8: Error Handling

- Invalid email/password → 401 error
- Missing email/password → 400 error
- Server error → 500 error
- User-friendly error messages

### Definition of Done

- Code written & reviewed (2+ reviewers)
- Unit tests written (>80% coverage)
- Integration tests passing
- API documented (Swagger/Postman)
- Manual testing passed
- No critical bugs
- Code merged to develop branch

### Risk & Mitigation

Risk: Security vulnerability in auth flow
Mitigation: Security review by senior dev, use proven JWT library

### Dependencies

- Spring Security available
- JWT library (jjwt) installed
- Database connection ready
```

---

### 📖 Story 2: Document Upload & Physical Storage

```markdown
## User Story 2: Document Upload & Physical Storage

### Title

As a User, I want to upload files (PDF, Word) to the system.

### Story Points: 13

### Team: Team 2 (Storage)

### Description

Users must be able to upload documents to the system. The system receives
files and stores them on a local server directory. The upload process includes
file validation, storage, and progress tracking.

### Acceptance Criteria

□ AC 2.1: Backend File Upload API

- Endpoint: POST /api/documents/upload
- Accepts multipart/form-data
- Input: file, filename, description (optional)
- Output: { fileId, filePath, fileName, fileSize, uploadedAt }
- Returns 201 on success
- Returns 400 for invalid file
- Returns 413 for file too large (>500MB)
- API documented & tested

□ AC 2.2: File Validation

- Only allowed formats: PDF, DOCX, DOC, XLSX, PPTX, TXT
- File size limit: 500MB
- Filename sanitization (remove special chars)
- Virus scanning (optional, phase 2)
- Clear error messages for validation failures

□ AC 2.3: Physical Storage

- Files stored in configured directory: /uploads/documents/
- Directory created if doesn't exist
- File naming: UUID + original extension
- Original filename stored in database
- File path returned to user
- Backup strategy defined

□ AC 2.4: Document Metadata

- Document table created with columns:
  - id (PK)
  - originalFileName
  - storagePath
  - fileSize
  - fileType
  - uploadedBy (FK to User)
  - uploadedAt
  - description
- Metadata stored in database
- Can be retrieved later

□ AC 2.5: Frontend Upload Form

- File input button with accept filter (PDF, Word)
- Show selected filename
- Submit button to upload
- Clear error messages
- File type validation on frontend

□ AC 2.6: Progress Bar

- Visual progress bar during upload
- Shows upload percentage (0-100%)
- Updates in real-time
- Can be fake progress initially
- Disappears on completion

□ AC 2.7: Success/Error Handling

- Success: Show confirmation message, clear form
- Error: Show error message with reason
- Network error: Retry option
- Upload timeout after 30 seconds

□ AC 2.8: Integration with Auth

- Only authenticated users can upload
- Requires valid JWT token
- User ID captured from token
- Audit log created for upload

### Definition of Done

- Code written & reviewed (2+ reviewers)
- Unit tests written (>80% coverage)
- File I/O tested
- API documented (Swagger/Postman)
- Manual testing with various file types
- No critical bugs
- Code merged to develop branch

### Risk & Mitigation

Risk: Disk space exhaustion
Mitigation: Set storage quota per user, implement cleanup policy

Risk: Malicious file upload
Mitigation: File type validation, filename sanitization, virus scanning

### Dependencies

- File system accessible
- File storage directory configured
- Authentication system working (Story 1)
- Database with Document table
```

---

### 📖 Story 3: Document Categorization

```markdown
## User Story 3: Document Categorization

### Title

As a User, I want to create categories so that I can organize files.

### Story Points: 13

### Team: Team 3 (Metadata)

### Description

Users must be able to create, view, update, and delete categories to organize
their documents. This is an independent module with full CRUD functionality.

### Acceptance Criteria

□ AC 3.1: Category Table Design

- Table: categories
- Columns:
  - id (PK, UUID)
  - name (VARCHAR, UNIQUE)
  - description (TEXT, nullable)
  - createdBy (FK to users)
  - createdAt (TIMESTAMP)
  - updatedAt (TIMESTAMP)
- Indexes on id, name
- Foreign key constraint on createdBy

□ AC 3.2: CREATE Category API

- Endpoint: POST /api/categories
- Input: { name, description }
- Output: { id, name, description, createdBy, createdAt }
- Validates name not empty
- Validates name uniqueness
- Returns 201 on success
- Returns 400 for validation error
- Returns 409 for duplicate name
- API documented & tested

□ AC 3.3: READ Categories API

- Endpoint: GET /api/categories
- Returns all categories
- Optional filter by createdBy
- Pagination support (page, size)
- Sorted by name (ascending)
- Returns 200 with array of categories
- API documented & tested

□ AC 3.4: READ Single Category API

- Endpoint: GET /api/categories/{id}
- Returns category details
- Returns 200 if exists
- Returns 404 if not found
- API documented & tested

□ AC 3.5: UPDATE Category API

- Endpoint: PUT /api/categories/{id}
- Input: { name, description }
- Only creator can update
- Validates new name uniqueness
- Returns 200 on success
- Returns 404 if not found
- Returns 403 if unauthorized
- API documented & tested

□ AC 3.6: DELETE Category API

- Endpoint: DELETE /api/categories/{id}
- Only creator can delete
- Returns 204 on success
- Returns 404 if not found
- Returns 403 if unauthorized
- Cascade delete or prevent if documents exist
- API documented & tested

□ AC 3.7: Frontend Category List

- Table/list view of all categories
- Columns: Name, Description, Created By, Actions
- Action buttons: Edit, Delete
- Pagination if >10 categories
- Search/filter by name (optional)

□ AC 3.8: Frontend Create Category

- Form with name & description inputs
- Submit button
- Validation on frontend
- Show success/error message
- Clear form after success

□ AC 3.9: Frontend Update Category

- Pre-fill form with category data
- Edit name & description
- Submit button
- Show success/error message

□ AC 3.10: Frontend Delete Category

- Confirm dialog before delete
- Show success/error message
- Refresh list after delete

□ AC 3.11: Input Validation

- Name: 1-100 characters
- Name: No special characters
- Description: 0-500 characters
- Both fields on frontend & backend

### Definition of Done

- All CRUD operations implemented
- Code written & reviewed (2+ reviewers)
- Unit tests written (>80% coverage)
- Database schema created & tested
- API documented (Swagger/Postman)
- Frontend UI complete & tested
- Manual testing passed
- No critical bugs
- Code merged to develop branch

### Risk & Mitigation

Risk: Data consistency issues
Mitigation: Use database transactions, implement constraints

### Dependencies

- Authentication system working (Story 1)
- Database connection ready
- ORM (Hibernate/JPA) configured
```

---

### 📖 Story 4: Audit Log (Activity History) [BONUS]

```markdown
## User Story 4: Audit Log (Activity History)

### Title

As an Admin, I want to see who did what and when for compliance & debugging.

### Story Points: 8

### Team: Team 4 (Logging)

### Description

The system must track all user actions for audit purposes. Actions include
login, upload, create category, etc. All teams will use a shared logging
helper function.

### Acceptance Criteria

□ AC 4.1: AuditLog Table Design

- Table: audit_logs
- Columns:
  - id (PK, UUID)
  - userId (FK to users, nullable)
  - action (VARCHAR: LOGIN, LOGOUT, UPLOAD, CREATE, UPDATE, DELETE)
  - entityType (VARCHAR: USER, DOCUMENT, CATEGORY)
  - entityId (VARCHAR, nullable)
  - entityName (VARCHAR, nullable)
  - details (TEXT, nullable)
  - timestamp (TIMESTAMP)
  - ipAddress (VARCHAR, nullable)
- Index on userId, timestamp
- Index on action, entityType

□ AC 4.2: Logging Helper Function

- Function: AuditLogHelper.log()
- Parameters: userId, action, entityType, entityId, entityName, details
- Saves to database asynchronously (non-blocking)
- Handles errors gracefully
- Available for all teams to use
- Documented with examples

□ AC 4.3: Backend Logging Integration

- All teams call AuditLogHelper.log() on action
- Team 1: Log on login/logout
- Team 2: Log on file upload
- Team 3: Log on category CRUD
- Team 4: Log itself (creating logs)
- No performance impact on main request

□ AC 4.4: AuditLog Retrieval API

- Endpoint: GET /api/admin/audit-logs
- Admin only access
- Parameters: page, size, userId, action, startDate, endDate
- Returns paginated list
- Sorted by timestamp (descending)
- Returns 200 with array
- Returns 403 if not admin
- API documented & tested

□ AC 4.5: AuditLog Filtering API

- Filter by userId
- Filter by action (enum)
- Filter by entityType (enum)
- Filter by date range
- Combined filters supported

□ AC 4.6: Frontend AuditLog Table

- Table view of all audit logs
- Columns: User, Action, Entity, Details, Timestamp
- Admin only view
- Pagination (20 items/page)
- Sortable columns
- Search/filter options

□ AC 4.7: Log Details Display

- Show full details on log click
- Formatted timestamp (human readable)
- IP address (if available)
- Original entity values (if applicable)

□ AC 4.8: Log Retention Policy

- Keep logs for 2 years (configurable)
- Auto-delete logs older than 2 years
- Archive logs before deletion (optional)

### Definition of Done

- AuditLog table created
- Logging helper function implemented
- API endpoints implemented
- Frontend table complete
- Integration tests with other teams
- Code reviewed & tested
- API documented
- No critical bugs
- Code merged to develop branch

### Risk & Mitigation

Risk: Database bloat from too many logs
Mitigation: Implement log rotation, archival, cleanup policy

Risk: Performance impact from logging
Mitigation: Async logging, batch inserts, separate log database

### Dependencies

- Authentication system working (Story 1)
- Database connection ready
- ORM (Hibernate/JPA) configured
```

---

## 📊 Team Tasks & Deliverables

### Team 1: Core & Auth - Detailed Tasks

```
TEAM 1 DELIVERABLES
└── Story 1: Authorization and Login (13 points)
    ├── Task 1.1: Design User Table
    │   ├─ Subtask: Write database schema (CREATE TABLE)
    │   ├─ Subtask: Set up table relationships
    │   └─ Status: [ ] Not Started
    │
    ├── Task 1.2: Implement Login API
    │   ├─ Subtask: Create LoginRequest/LoginResponse DTOs
    │   ├─ Subtask: Implement AuthService.login()
    │   ├─ Subtask: Create AuthController.login() endpoint
    │   ├─ Subtask: Add validation logic
    │   └─ Status: [ ] Not Started
    │
    ├── Task 1.3: Setup JWT Token Generation
    │   ├─ Subtask: Add JWT library dependency (jjwt)
    │   ├─ Subtask: Create JwtTokenProvider class
    │   ├─ Subtask: Implement generateToken() method
    │   ├─ Subtask: Implement validateToken() method
    │   └─ Status: [ ] Not Started
    │
    ├── Task 1.4: Implement Role-Based Authorization
    │   ├─ Subtask: Create Role enum (ADMIN, USER)
    │   ├─ Subtask: Add role column to User table
    │   ├─ Subtask: Create SecurityConfig for Spring Security
    │   ├─ Subtask: Add @PreAuthorize annotations
    │   └─ Status: [ ] Not Started
    │
    ├── Task 1.5: Seed Sample Users
    │   ├─ Subtask: Create admin user (admin@example.com)
    │   ├─ Subtask: Create regular user (user@example.com)
    │   ├─ Subtask: Hash passwords with BCrypt
    │   ├─ Subtask: Insert into database via data.sql
    │   └─ Status: [ ] Not Started
    │
    ├── Task 1.6: Create Login Form Frontend
    │   ├─ Subtask: Build LoginForm component
    │   ├─ Subtask: Add email & password input fields
    │   ├─ Subtask: Add form validation
    │   ├─ Subtask: Add submit button with loading state
    │   └─ Status: [ ] Not Started
    │
    ├── Task 1.7: Implement Token Storage
    │   ├─ Subtask: Save token to localStorage on login
    │   ├─ Subtask: Create token retrieval function
    │   ├─ Subtask: Add token to API request headers
    │   ├─ Subtask: Clear token on logout
    │   └─ Status: [ ] Not Started
    │
    ├── Task 1.8: Error Handling
    │   ├─ Subtask: Create error response DTO
    │   ├─ Subtask: Add exception handlers
    │   ├─ Subtask: Display error messages on frontend
    │   └─ Status: [ ] Not Started
    │
    ├── Task 1.9: Unit Testing
    │   ├─ Subtask: Write AuthService tests
    │   ├─ Subtask: Write LoginController tests
    │   ├─ Subtask: Write JWT provider tests
    │   ├─ Subtask: Aim for >80% coverage
    │   └─ Status: [ ] Not Started
    │
    ├── Task 1.10: API Documentation
    │   ├─ Subtask: Document login endpoint
    │   ├─ Subtask: Add Swagger annotations
    │   ├─ Subtask: Create postman collection
    │   └─ Status: [ ] Not Started
    │
    └── Task 1.11: Code Review & QA
        ├─ Subtask: Code review by 2+ developers
        ├─ Subtask: Manual testing
        ├─ Subtask: Security review
        └─ Status: [ ] Not Started
```

### Team 2: Storage - Detailed Tasks

```
TEAM 2 DELIVERABLES
└── Story 2: Document Upload & Physical Storage (13 points)
    ├── Task 2.1: Design Document Table
    │   ├─ Subtask: Write database schema
    │   ├─ Subtask: Set up relationships (FK to User)
    │   └─ Status: [ ] Not Started
    │
    ├── Task 2.2: Setup File Upload Endpoint
    │   ├─ Subtask: Create DocumentController.upload()
    │   ├─ Subtask: Configure multipart form handling
    │   ├─ Subtask: Add request/response DTOs
    │   └─ Status: [ ] Not Started
    │
    ├── Task 2.3: File Validation Logic
    │   ├─ Subtask: Validate file type (whitelist: PDF, DOCX, etc)
    │   ├─ Subtask: Validate file size (<500MB)
    │   ├─ Subtask: Sanitize filename
    │   ├─ Subtask: Return appropriate error messages
    │   └─ Status: [ ] Not Started
    │
    ├── Task 2.4: File Storage Configuration
    │   ├─ Subtask: Create uploads directory
    │   ├─ Subtask: Generate unique filename (UUID)
    │   ├─ Subtask: Save file to disk
    │   ├─ Subtask: Handle storage exceptions
    │   └─ Status: [ ] Not Started
    │
    ├── Task 2.5: Document Metadata Storage
    │   ├─ Subtask: Create DocumentService.save()
    │   ├─ Subtask: Save metadata to database
    │   ├─ Subtask: Return file path to frontend
    │   └─ Status: [ ] Not Started
    │
    ├── Task 2.6: Frontend Upload Form
    │   ├─ Subtask: Create UploadForm component
    │   ├─ Subtask: Add file input with accept filter
    │   ├─ Subtask: Add filename display
    │   ├─ Subtask: Add submit button
    │   └─ Status: [ ] Not Started
    │
    ├── Task 2.7: Progress Bar Implementation
    │   ├─ Subtask: Add progress bar UI
    │   ├─ Subtask: Track upload percentage
    │   ├─ Subtask: Show real-time progress
    │   ├─ Subtask: Hide on completion
    │   └─ Status: [ ] Not Started
    │
    ├── Task 2.8: Success/Error Handling
    │   ├─ Subtask: Show success message on upload
    │   ├─ Subtask: Show error message on failure
    │   ├─ Subtask: Add retry option
    │   ├─ Subtask: Clear form after success
    │   └─ Status: [ ] Not Started
    │
    ├── Task 2.9: Integration with Auth
    │   ├─ Subtask: Require valid JWT token
    │   ├─ Subtask: Extract userId from token
    │   ├─ Subtask: Validate authorization
    │   └─ Status: [ ] Not Started
    │
    ├── Task 2.10: Unit Testing
    │   ├─ Subtask: Write DocumentController tests
    │   ├─ Subtask: Write file validation tests
    │   ├─ Subtask: Write storage logic tests
    │   ├─ Subtask: Aim for >80% coverage
    │   └─ Status: [ ] Not Started
    │
    └── Task 2.11: API Documentation
        ├─ Subtask: Document upload endpoint
        ├─ Subtask: Add Swagger annotations
        └─ Status: [ ] Not Started
```

### Team 3: Metadata - Detailed Tasks

```
TEAM 3 DELIVERABLES
└── Story 3: Document Categorization (13 points)
    ├── Task 3.1: Design Category Table
    │   ├─ Subtask: Write database schema
    │   ├─ Subtask: Create unique constraint on name
    │   ├─ Subtask: Set up FK to User
    │   └─ Status: [ ] Not Started
    │
    ├── Task 3.2: Implement CREATE Category
    │   ├─ Subtask: Create CategoryController.create()
    │   ├─ Subtask: Create CategoryService.create()
    │   ├─ Subtask: Add validation (name uniqueness)
    │   ├─ Subtask: Return 201 on success
    │   └─ Status: [ ] Not Started
    │
    ├── Task 3.3: Implement READ Categories
    │   ├─ Subtask: Create CategoryController.getAll()
    │   ├─ Subtask: Implement pagination
    │   ├─ Subtask: Add sorting
    │   ├─ Subtask: Return 200 with array
    │   └─ Status: [ ] Not Started
    │
    ├── Task 3.4: Implement READ Single Category
    │   ├─ Subtask: Create CategoryController.getById()
    │   ├─ Subtask: Handle not found (404)
    │   └─ Status: [ ] Not Started
    │
    ├── Task 3.5: Implement UPDATE Category
    │   ├─ Subtask: Create CategoryController.update()
    │   ├─ Subtask: Validate authorization (creator only)
    │   ├─ Subtask: Validate name uniqueness
    │   ├─ Subtask: Return 200 on success
    │   └─ Status: [ ] Not Started
    │
    ├── Task 3.6: Implement DELETE Category
    │   ├─ Subtask: Create CategoryController.delete()
    │   ├─ Subtask: Validate authorization
    │   ├─ Subtask: Handle cascade or check documents
    │   ├─ Subtask: Return 204 on success
    │   └─ Status: [ ] Not Started
    │
    ├── Task 3.7: Frontend Category List
    │   ├─ Subtask: Create CategoryList component
    │   ├─ Subtask: Display categories in table
    │   ├─ Subtask: Add edit/delete buttons
    │   ├─ Subtask: Add pagination
    │   └─ Status: [ ] Not Started
    │
    ├── Task 3.8: Frontend Create Category Form
    │   ├─ Subtask: Create CreateCategory component
    │   ├─ Subtask: Add form inputs (name, description)
    │   ├─ Subtask: Add validation
    │   ├─ Subtask: Submit to API
    │   └─ Status: [ ] Not Started
    │
    ├── Task 3.9: Frontend Update Category Form
    │   ├─ Subtask: Create UpdateCategory component
    │   ├─ Subtask: Pre-fill form with category data
    │   ├─ Subtask: Submit to API
    │   └─ Status: [ ] Not Started
    │
    ├── Task 3.10: Frontend Delete Category
    │   ├─ Subtask: Add delete confirmation dialog
    │   ├─ Subtask: Call delete API
    │   ├─ Subtask: Refresh list
    │   └─ Status: [ ] Not Started
    │
    ├── Task 3.11: Input Validation
    │   ├─ Subtask: Validate on frontend
    │   ├─ Subtask: Validate on backend
    │   ├─ Subtask: Clear error messages
    │   └─ Status: [ ] Not Started
    │
    ├── Task 3.12: Unit Testing
    │   ├─ Subtask: Write CategoryController tests
    │   ├─ Subtask: Write CategoryService tests
    │   ├─ Subtask: Aim for >80% coverage
    │   └─ Status: [ ] Not Started
    │
    └── Task 3.13: API Documentation
        ├─ Subtask: Document all endpoints
        ├─ Subtask: Add Swagger annotations
        └─ Status: [ ] Not Started
```

### Team 4: Logging - Detailed Tasks

```
TEAM 4 DELIVERABLES
└── Story 4: Audit Log (Activity History) (8 points)
    ├── Task 4.1: Design AuditLog Table
    │   ├─ Subtask: Write database schema
    │   ├─ Subtask: Create indexes (userId, timestamp)
    │   └─ Status: [ ] Not Started
    │
    ├── Task 4.2: Create Logging Helper Function
    │   ├─ Subtask: Create AuditLogHelper class
    │   ├─ Subtask: Implement log() method
    │   ├─ Subtask: Make it async (non-blocking)
    │   ├─ Subtask: Handle exceptions gracefully
    │   ├─ Subtask: Document with examples
    │   └─ Status: [ ] Not Started
    │
    ├── Task 4.3: Implement Log Retrieval API
    │   ├─ Subtask: Create AuditLogController.getAll()
    │   ├─ Subtask: Add filtering (userId, action, date)
    │   ├─ Subtask: Add pagination
    │   ├─ Subtask: Add sorting (by timestamp)
    │   ├─ Subtask: Restrict to admin only
    │   └─ Status: [ ] Not Started
    │
    ├── Task 4.4: Frontend AuditLog Table
    │   ├─ Subtask: Create AuditLogTable component
    │   ├─ Subtask: Display logs in table format
    │   ├─ Subtask: Add columns: User, Action, Entity, Time
    │   ├─ Subtask: Add pagination
    │   ├─ Subtask: Make admin only (check role)
    │   └─ Status: [ ] Not Started
    │
    ├── Task 4.5: Frontend Filter/Search
    │   ├─ Subtask: Add filter by action
    │   ├─ Subtask: Add filter by date range
    │   ├─ Subtask: Add search by user
    │   └─ Status: [ ] Not Started
    │
    ├── Task 4.6: Unit Testing
    │   ├─ Subtask: Write AuditLogService tests
    │   ├─ Subtask: Write helper function tests
    │   ├─ Subtask: Aim for >80% coverage
    │   └─ Status: [ ] Not Started
    │
    └── Task 4.7: API Documentation
        ├─ Subtask: Document endpoints
        ├─ Subtask: Add Swagger annotations
        └─ Status: [ ] Not Started
```

---

## 🚧 Dependencies & Risks

### Internal Dependencies

```
Story Dependencies:
├── Story 1 (Auth) - Independent
├── Story 2 (Upload) - Depends on Story 1 (needs auth)
├── Story 3 (Categories) - Depends on Story 1 (needs auth)
└── Story 4 (Logging) - No direct dependency, can log others' actions

Team Dependencies:
├── Team 1 completes Story 1 → Teams 2,3,4 can use auth
├── Team 2 completes Story 2 → Team 4 can log uploads
├── Team 3 completes Story 3 → Team 4 can log category changes
└── Team 4 completes Story 4 → All teams can use logging
```

### External Dependencies

```
Technology Dependencies:
├── Spring Boot 4.0.5 installed
├── Java 21+ available
├── PostgreSQL/H2 configured
├── Maven build system working
├── Node.js & npm for frontend
├── React 19 setup complete
└── Git repository ready

Infrastructure Dependencies:
├── Development servers (API, Frontend) running
├── File storage directory accessible
├── Database service running
└── Network connectivity available
```

### Risks & Mitigation

| Risk                            | Probability | Impact | Mitigation                       |
| ------------------------------- | ----------- | ------ | -------------------------------- |
| Team 1 delayed → blocks others  | High        | High   | Daily standup, early alerts      |
| Database schema issues          | Medium      | High   | Code review, test DDL scripts    |
| File permission/storage issues  | Medium      | Medium | Pre-configure directories, test  |
| JWT token complexity            | Medium      | Medium | Use proven library (jjwt)        |
| Frontend-Backend API mismatch   | Medium      | High   | Define contracts early, test     |
| Time management (3 hours tight) | High        | Medium | Focus on MVP, defer extras       |
| Team communication gaps         | Medium      | Medium | Daily sync, shared Slack channel |

### Blockers

```
No critical blockers identified at sprint start.

Potential Blockers:
□ Database not accessible
□ Build tools not working
□ Development environment setup issues
□ Team member unavailable
□ Network connectivity issues

Mitigation: Setup pre-sprint checks, have backup tools ready
```

---

## ✅ Sprint Review (End of Sprint)

### Sprint Review Meeting

**Date:** April 20, 2026 (End of Sprint)  
**Duration:** 30 minutes  
**Attendees:** All teams, Product Owner, Stakeholders

### Review Agenda

1. **Sprint Recap** (5 min)
   - Sprint goal achievement
   - Stories completed vs planned
   - Velocity measurement

2. **Team 1 Demo** (7 min)
   - Live login demo
   - Show sample users
   - Show token in localStorage
   - Q&A

3. **Team 2 Demo** (7 min)
   - Live file upload demo
   - Show progress bar
   - Show uploaded files
   - Q&A

4. **Team 3 Demo** (7 min)
   - Live category CRUD demo
   - Show database records
   - Show error handling
   - Q&A

5. **Team 4 Demo** (7 min)
   - Show audit log table
   - Show filtering options
   - Show shared logging utility
   - Q&A

6. **Metrics & Feedback** (5 min)
   - Code coverage results
   - Performance metrics
   - Stakeholder feedback

### Sprint Review Checklist

```
Story 1: Authorization and Login
□ Login API working (POST /api/auth/login)
□ JWT token generation working
□ 2 sample users created in database
□ Frontend login form complete
□ Token saved in localStorage
□ At least 80% test coverage
□ API documented
□ No critical bugs
□ Ready for next sprint? YES / NO

Story 2: Document Upload
□ Upload API working (POST /api/documents/upload)
□ File validation working
□ Files stored to disk successfully
□ Progress bar showing
□ Frontend upload form complete
□ At least 80% test coverage
□ API documented
□ No critical bugs
□ Ready for next sprint? YES / NO

Story 3: Categorization
□ All CRUD endpoints working
□ Frontend category UI complete
□ Input validation working
□ At least 80% test coverage
□ API documented
□ No critical bugs
□ Ready for next sprint? YES / NO

Story 4: Audit Logging [BONUS]
□ AuditLog table created
□ Logging helper function working
□ All teams using helper
□ Admin log view complete
□ At least 80% test coverage
□ API documented
□ No critical bugs
□ Ready for next sprint? YES / NO
```

---

## 🔄 Sprint Retrospective

### Retrospective Meeting

**Date:** April 20, 2026 (End of Sprint)  
**Duration:** 30 minutes  
**Attendees:** All team members, Scrum Master (Facilitated)

### Retrospective Format: "Stop, Start, Continue"

#### 1. What did we do WELL? (Continue) - 10 min

Team members share positive aspects:

```
Possible topics:
□ Good communication between teams
□ Clear story requirements
□ Independent work allowed parallel progress
□ Shared logging utility reusable
□ Quick problem resolution
□ Good use of standup meetings
□ Strong code review culture
□ Good documentation practices
```

**Facilitator collects:** Highlight these in next sprint

#### 2. What did we struggle with? (Stop) - 10 min

Team members identify pain points:

```
Possible topics:
□ Time constraint (3 hours too tight?)
□ Unclear acceptance criteria
□ Dependency issues with Team 1
□ Database setup delays
□ Frontend-backend API mismatch
□ Testing challenges
□ Communication gaps
□ Tool/environment issues
```

**Facilitator collects:** Create improvement items

#### 3. What should we try NEXT? (Start) - 10 min

Team members suggest improvements:

```
Possible improvements:
□ Daily standup at fixed time
□ Pre-sprint setup/verification
□ Pair programming for complex tasks
□ API contracts defined first
□ Better testing framework
□ Shared code templates
□ More frequent demos
□ Better documentation
□ Code review checklist
□ Time boxing for tasks
```

**Facilitator collects:** Plan action items for Sprint 2

---

## 📅 Resources & Timeline

### Sprint Timeline (3 hours total)

```
DAY 1 (April 18): Sprint Planning & Kickoff
├─ 09:00-09:30: Sprint Planning Meeting (30 min)
├─ 09:30-10:00: Team Sync & Territory Division (30 min)
├─ 10:00-17:00: Development Work (7 hours - across teams)
└─ 17:00-17:15: EOD Standup & Status Check (15 min)

DAY 2 (April 19): Development & Integration
├─ 09:00-09:15: Daily Standup (15 min)
├─ 09:15-17:00: Development Work (7.75 hours)
├─ 15:00-15:30: Mid-sprint Check-in (30 min)
└─ 17:00-17:15: EOD Standup (15 min)

DAY 3 (April 20): Testing, Review & Retro
├─ 09:00-09:15: Daily Standup (15 min)
├─ 09:15-12:00: Final Development & Testing (2.75 hours)
├─ 12:00-12:30: Demo Preparation (30 min)
├─ 13:00-13:30: Sprint Review/Demo (30 min)
├─ 13:30-14:00: Retrospective (30 min)
└─ 14:00-14:30: Next Sprint Planning Preview (30 min)
```

### Resource Allocation

```
Team 1: Core & Auth
├─ Backend Developers: 2 devs (full-time)
├─ Frontend Developer: 1 dev (full-time)
├─ QA/Tester: 0.5 dev (part-time)
└─ Total: 3.5 FTE

Team 2: Storage
├─ Backend Developers: 2 devs (full-time)
├─ Frontend Developer: 1 dev (full-time)
├─ QA/Tester: 0.5 dev (part-time)
└─ Total: 3.5 FTE

Team 3: Metadata
├─ Backend Developers: 2 devs (full-time)
├─ Frontend Developer: 1 dev (full-time)
├─ QA/Tester: 0.5 dev (part-time)
└─ Total: 3.5 FTE

Team 4: Logging
├─ Backend Developer: 1 dev (full-time)
├─ Frontend Developer: 1 dev (full-time)
├─ QA/Tester: 0.5 dev (part-time)
└─ Total: 2.5 FTE

Total Project Team: ~13.5 FTE
```

### Tools & Environment

```
Development Tools:
├─ IDE: IntelliJ IDEA / VS Code
├─ Build: Maven 3.8+
├─ VCS: Git (GitHub/GitLab)
├─ API Testing: Postman / Insomnia
├─ Database: PostgreSQL 12+ or H2
├─ Frontend Runtime: Node.js 18+

Collaboration Tools:
├─ Communication: Slack / Teams
├─ Project Management: Jira / Trello
├─ Code Review: GitHub Pull Requests
├─ Documentation: Confluence / Wiki
└─ Meetings: Zoom / Google Meet

Testing Tools:
├─ Backend: JUnit 5, Mockito, Postman
├─ Frontend: Jest, React Testing Library
├─ Code Quality: SonarQube, SpotBugs
└─ Performance: JMeter (optional)
```

---

## 📈 Success Criteria

### Definition of Done for Sprint

A story is considered DONE when:

```
Code Quality:
✓ Code written following team standards
✓ Code reviewed by 2+ developers
✓ No critical issues found
✓ Merged to develop branch

Testing:
✓ Unit tests written (>80% coverage)
✓ Integration tests passing
✓ Manual testing completed
✓ No critical bugs

Documentation:
✓ API documented (Swagger/README)
✓ Code comments for complex logic
✓ Acceptance criteria verified

Deployment:
✓ Code builds successfully
✓ Can run independently
✓ Can integrate with other modules
✓ Deployment tested
```

### Sprint Success Metrics

| Metric                 | Target    | Actual |
| ---------------------- | --------- | ------ |
| Stories Completed      | 4/4       | TBD    |
| Story Points Completed | 21        | TBD    |
| Code Coverage          | >80%      | TBD    |
| Critical Bugs          | 0         | TBD    |
| Team Satisfaction      | >4/5      | TBD    |
| Velocity               | 21 points | TBD    |

---

## 📞 Communication & Escalation

### Daily Standup

**Time:** 09:00 AM (15 minutes)  
**Format:** Each team answers:

1. What did I complete yesterday?
2. What will I do today?
3. Are there any blockers?

### Team Sync

**Time:** Mid-sprint (April 19, 3 PM)  
**Duration:** 30 minutes  
**Topics:**

- Integration progress
- Any dependency issues
- Blockers & solutions

### Escalation Path

```
Issue Level → Owner → Escalate To
─────────────────────────────────
Task Blocker → Team Lead → Scrum Master
Sprint Risk → Scrum Master → Product Owner
Technical Issue → Tech Lead → Engineering Manager
```

### Communication Channels

- **Slack #sprint-1** - Daily updates
- **Slack #team-X** - Team-specific discussions
- **Jira/Trello** - Task tracking
- **GitHub** - Code reviews
- **Zoom** - Meetings & pair programming

---

## 🎉 Next Steps (After Sprint 1)

### What Happens Next?

1. **Sprint 1 Completion**
   - All 4 teams have independent modules
   - Code merged to develop branch
   - Documentation complete

2. **Sprint 2 Planning** (Immediate)
   - Plan integration of modules
   - Plan Story 5: Document Listing
   - Plan Story 6: Document Sharing
   - Plan Story 7: Search & Filter

3. **Integration Phase** (Sprint 2+)
   - Team 2 documents use Team 3 categories
   - All actions logged by Team 4
   - Frontend shows all data together

4. **Feature Expansion** (Sprint 3+)
   - User profile management
   - Organization management
   - Advanced search
   - Notifications system

---

## 📝 Appendix

### A. API Contract Examples

#### Story 1: Login API

```
POST /api/auth/login
Request: { email: string, password: string }
Response: { token: string, userId: string, role: string }
```

#### Story 2: Upload API

```
POST /api/documents/upload
Request: multipart/form-data { file, filename, description }
Response: { fileId: string, filePath: string, fileSize: number }
```

#### Story 3: Category CRUD

```
POST /api/categories
GET /api/categories
GET /api/categories/{id}
PUT /api/categories/{id}
DELETE /api/categories/{id}
```

#### Story 4: Audit Log

```
GET /api/admin/audit-logs?page=0&size=20&userId=X&action=UPLOAD
Response: { logs: array, total: number, pages: number }
```

### B. Database Schemas

#### User Table

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    fullName VARCHAR(255),
    role ENUM('ADMIN', 'USER') DEFAULT 'USER',
    createdAt TIMESTAMP DEFAULT NOW(),
    updatedAt TIMESTAMP DEFAULT NOW()
);
```

#### Document Table

```sql
CREATE TABLE documents (
    id UUID PRIMARY KEY,
    originalFileName VARCHAR(255) NOT NULL,
    storagePath VARCHAR(500) NOT NULL,
    fileSize BIGINT NOT NULL,
    fileType VARCHAR(50),
    uploadedBy UUID NOT NULL REFERENCES users(id),
    uploadedAt TIMESTAMP DEFAULT NOW(),
    description TEXT,
    createdAt TIMESTAMP DEFAULT NOW()
);
```

#### Category Table

```sql
CREATE TABLE categories (
    id UUID PRIMARY KEY,
    name VARCHAR(100) UNIQUE NOT NULL,
    description TEXT,
    createdBy UUID NOT NULL REFERENCES users(id),
    createdAt TIMESTAMP DEFAULT NOW(),
    updatedAt TIMESTAMP DEFAULT NOW()
);
```

#### AuditLog Table

```sql
CREATE TABLE audit_logs (
    id UUID PRIMARY KEY,
    userId UUID REFERENCES users(id),
    action VARCHAR(50) NOT NULL,
    entityType VARCHAR(50),
    entityId VARCHAR(255),
    entityName VARCHAR(255),
    details TEXT,
    timestamp TIMESTAMP DEFAULT NOW(),
    ipAddress VARCHAR(50)
);
```

---

**Sprint 1 Document Version:** 1.0  
**Last Updated:** April 18, 2026  
**Document Owner:** Scrum Master & Product Owner  
**Status:** Ready for Sprint Execution 🚀
