# 🚀 Sprint 2: Assembly & Feature Expansion

**Project:** Document Management System (The Archive)  
**Sprint:** Sprint 2  
**Duration:** 3 hours (Planning, Execution & Review)  
**Date:** Week 2, April 22-24, 2026  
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
9. [Frontend-Backend Integration Points](#frontend-backend-integration-points)
10. [Dependencies & Risks](#dependencies--risks)
11. [Sprint Review](#sprint-review)
12. [Sprint Retrospective](#sprint-retrospective)
13. [Resources & Timeline](#resources--timeline)

---

## 📊 Sprint Overview

### Sprint Information

```
Sprint ID:              SPRINT-2
Sprint Name:            Assembly & Feature Expansion
Duration:              3 hours
Type:                  Integration & Feature Sprint
Previous Sprint:       Sprint 1 - Foundation Building
Start Date:            April 22, 2026
End Date:              April 24, 2026
Number of Teams:       4
Number of Stories:     4 (All Standard)
Story Points:          21 points
Velocity Target:       21 points (same as Sprint 1)
```

### Vision & Goal

**Primary Goal:** Teams connect Frontend with Backend; files must be successfully uploaded and viewable.

**Key Outcomes:**
✅ End-to-end file upload and viewing workflow  
✅ Download functionality working  
✅ Soft delete implemented (data integrity)  
✅ Search and filter capabilities working  
✅ Admin dashboard with statistics  
✅ All features integrated and tested  
✅ Ready for production testing  

---

## 🎯 Sprint Goals

### Goal 1: Frontend-Backend Integration
- All APIs from Sprint 1 connected to Frontend
- Data flows between layers correctly
- Error handling working end-to-end

### Goal 2: File Lifecycle Management
- Upload → View → Download → Delete workflow
- Soft delete implemented (data safety)
- No data loss during deletion

### Goal 3: Search & Discovery
- Users can find files by name
- Users can filter by category
- Performance optimized for large datasets

### Goal 4: Admin Visibility
- Admin dashboard shows system health
- Real-time statistics (file count, upload count)
- User-friendly visualization

---

## 👥 Team Structure & Assignments (Same Teams as Sprint 1)

### Team Distribution

```
┌─────────────────────────────────────────────────────────┐
│         Sprint 2: 4 Teams, 4 Stories                   │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  TEAM 1: Core & List              │  TEAM 2: Storage   │
│  ├─ Backend: 1-2 devs             │  ├─ Backend: 1-2dev│
│  ├─ Frontend: 1 dev               │  ├─ Frontend: 1 dev│
│  └─ Story 5: Document List        │  └─ Story 6: Soft  │
│     & Download (13 points)         │     Delete (13 pt) │
│                                    │                    │
├────────────────────────────────────┼────────────────────┤
│                                    │                    │
│  TEAM 3: Search & Filter           │  TEAM 4: Dashboard │
│  ├─ Backend: 1-2 devs             │  ├─ Backend: 1 dev │
│  ├─ Frontend: 1 dev               │  ├─ Frontend: 1 dev│
│  └─ Story 7: Search & Filter      │  └─ Story 8: Admin │
│     (13 points)                    │     Dashboard      │
│                                    │     (13 points)    │
│                                    │                    │
└────────────────────────────────────┴────────────────────┘
```

### Team Roles & Focus Areas

#### 👨‍💼 Team 1: Core & List Display
```
Focus: Document listing, retrieval, downloading

Members:
  • Backend Lead: List & Download APIs (2 devs)
  • Frontend Lead: Document List UI (1 dev)
  • QA: Integration Testing

Key Deliverables:
  ✓ GET /api/documents endpoint (with JOIN to categories)
  ✓ GET /api/documents/{id}/download endpoint
  ✓ Document list component
  ✓ Download button functionality
  ✓ File display with metadata

Dependencies:
  → Needs Sprint 1: User Auth, Document Upload
  → Needs Sprint 1: Category Management
```

#### 📦 Team 2: Storage & Soft Delete
```
Focus: Data deletion, soft delete implementation

Members:
  • Backend Lead: Soft Delete Logic (2 devs)
  • Frontend Lead: Delete UI (1 dev)
  • QA: Data Integrity Testing

Key Deliverables:
  ✓ DELETE /api/documents/{id} endpoint
  ✓ Soft delete with is_deleted flag
  ✓ Query filters for deleted items
  ✓ Delete confirmation dialog (UI)
  ✓ Data integrity verification

Dependencies:
  → Needs Sprint 1: Document Upload, User Auth
```

#### 🔍 Team 3: Search & Filter
```
Focus: Search functionality, filtering by category

Members:
  • Backend Lead: Search & Filter Logic (2 devs)
  • Frontend Lead: Search UI Components (1 dev)
  • QA: Search Accuracy Testing

Key Deliverables:
  ✓ Enhanced GET /api/documents with search
  ✓ SQL LIKE queries for search
  ✓ Category filter implementation
  ✓ Search input component
  ✓ Filter dropdown component

Dependencies:
  → Needs Sprint 1: Document Upload, Categories
  → Needs Team 1: Document List endpoint
```

#### 📊 Team 4: Dashboard & Statistics
```
Focus: Admin dashboard, system statistics

Members:
  • Backend Lead: Statistics Queries (1 dev)
  • Frontend Lead: Dashboard UI (1 dev)
  • QA: Data Accuracy Testing

Key Deliverables:
  ✓ GET /api/admin/statistics endpoint
  ✓ Statistics calculation logic
  ✓ Dashboard cards component
  ✓ Real-time data display
  ✓ Admin-only access control

Dependencies:
  → Needs Sprint 1: User Auth, Audit Logs
  → Needs All Teams: Document/Category data
```

---

## 📦 Product Backlog

### Backlog Items (Prioritized)

| Priority | Epic | Story | Points | Team | Depends On | Status |
|----------|------|-------|--------|------|-----------|--------|
| P1 | Feature | S5: Document List & Download | 13 | Team 1 | S1,S2,S3 | Backlog |
| P1 | Feature | S6: Soft Delete | 13 | Team 2 | S1,S2 | Backlog |
| P1 | Feature | S7: Search & Filter | 13 | Team 3 | S1,S2,S3,S5 | Backlog |
| P1 | Feature | S8: Admin Dashboard | 13 | Team 4 | S1,S4 | Backlog |
| P2 | Feature | S9: Document Sharing | - | TBD | S5 | Future |
| P2 | Feature | S10: User Management UI | - | TBD | S1 | Future |
| P2 | Feature | S11: Notifications | - | TBD | S5,S6 | Future |
| P3 | Feature | S12: Advanced Analytics | - | TBD | S8 | Future |

---

## 🎬 Sprint Backlog

### Selected Stories for Sprint 2

```
SPRINT GOAL: Assembly & Feature Expansion
Connect Frontend with Backend; files uploadable and viewable

┌─────────────────────────────────────────────────────┐
│ Story 5: Document List & Download (Team 1)         │
│ Points: 13                                          │
├─────────────────────────────────────────────────────┤
│ Subtasks:                                          │
│  • Design LIST API response structure              │
│  • Implement GET /api/documents (paginated)        │
│  • Join with Category table in query               │
│  • Implement GET /api/documents/{id}/download      │
│  • Test file download functionality                │
│  • Create document list component                  │
│  • Add download button                             │
│  • Display file metadata (size, date, author)      │
│  • Handle empty list state                         │
│  • Test pagination                                 │
│  • Integration testing                             │
│  • API documentation update                        │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│ Story 6: Soft Delete (Team 2)                       │
│ Points: 13                                          │
├─────────────────────────────────────────────────────┤
│ Subtasks:                                          │
│  • Add is_deleted column to Document table         │
│  • Update all SELECT queries to filter deleted     │
│  • Implement DELETE /api/documents/{id} endpoint   │
│  • Soft delete: update is_deleted = true           │
│  • Add restore functionality (optional)            │
│  • Create delete confirmation dialog               │
│  • Test data integrity (no data loss)              │
│  • Verify deleted files not shown to users         │
│  • Check soft delete works with search             │
│  • Test with audit logging                         │
│  • Integration testing                             │
│  • API documentation update                        │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│ Story 7: Search & Filter (Team 3)                   │
│ Points: 13                                          │
├─────────────────────────────────────────────────────┤
│ Subtasks:                                          │
│  • Extend GET /api/documents with search param     │
│  • Implement SQL LIKE for filename search          │
│  • Implement category filter (WHERE category_id)   │
│  • Test search performance                         │
│  • Support combined filters                        │
│  • Create search input component                   │
│  • Create category filter dropdown                 │
│  • Add search icon and button                      │
│  • Handle no search results                        │
│  • Test search with pagination                     │
│  • Integration testing                             │
│  • API documentation update                        │
└─────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────┐
│ Story 8: Admin Dashboard (Team 4)                   │
│ Points: 13                                          │
├─────────────────────────────────────────────────────┤
│ Subtasks:                                          │
│  • Design statistics queries                       │
│  • Implement GET /api/admin/statistics             │
│  • Query: Count total files                        │
│  • Query: Count total categories (folders)         │
│  • Query: Count files uploaded today               │
│  • Query: Total storage used                       │
│  • Query: Active users today                       │
│  • Create dashboard cards component                │
│  • Add icon and label to each card                 │
│  • Make dashboard admin-only (auth check)          │
│  • Auto-refresh statistics (every 5 min)           │
│  • Test statistics accuracy                        │
│  • Integration testing                             │
│  • API documentation update                        │
└─────────────────────────────────────────────────────┘
```

---

## 📋 Sprint Planning

### Sprint Planning Meeting

**Date:** April 22, 2026 (Start of Sprint)  
**Duration:** 45 minutes  
**Attendees:** All team leads, Product Owner, Scrum Master, Tech Lead

### Planning Agenda

1. **Sprint 1 Review & Lessons Learned** (10 min)
   - What went well?
   - What could be improved?
   - Carry-forward items?

2. **Sprint 2 Goal Review** (5 min)
   - Integration focus
   - Feature expansion
   - End-to-end workflows

3. **Story Walkthrough** (15 min)
   - Story 5: Document List & Download
   - Story 6: Soft Delete
   - Story 7: Search & Filter
   - Story 8: Admin Dashboard

4. **Integration Points Discussion** (10 min)
   - How Team 1 & Team 2 depend on Sprint 1
   - API contracts clarity
   - Shared utilities (soft delete affects all)

5. **Task Breakdown & Estimation** (10 min)
   - Team 1: 12+ tasks
   - Team 2: 12+ tasks
   - Team 3: 12+ tasks
   - Team 4: 13+ tasks

6. **Dependencies & Risk Mitigation** (5 min)
   - Review blockers
   - Plan contingencies

---

## 👤 User Stories & Acceptance Criteria

### 📖 Story 5: Document List & Download

```markdown
## User Story 5: Document List & Download

### Title
As a User, I want to view the list of files and download them to my machine.

### Story Points: 13

### Team: Team 1 (Core & List)

### Description
Users need to see all their uploaded documents in a list with details
(filename, size, upload date, category). They can then download any file
to their local machine.

### Acceptance Criteria

□ AC 5.1: Backend List API
  - Endpoint: GET /api/documents?page=0&size=10&sort=createdAt,desc
  - Requires authentication
  - Returns paginated list of documents
  - JOIN with Category table
  - Includes: id, name, fileName, fileSize, uploadedAt, category
  - Excludes deleted documents (is_deleted = false)
  - Returns 200 with array
  - API documented & tested

□ AC 5.2: Query Optimization
  - SQL query with proper JOINs (efficient)
  - Uses indexes on userId, createdAt
  - Pagination prevents loading all records
  - Response time < 200ms for 1000 records
  - No N+1 query issues

□ AC 5.3: Download API Endpoint
  - Endpoint: GET /api/documents/{id}/download
  - Requires authentication
  - Validates user has access to document
  - Returns actual file (binary)
  - Sets Content-Disposition header
  - Returns original filename
  - Returns 200 with file
  - Returns 404 if not found
  - Returns 403 if unauthorized

□ AC 5.4: Frontend Document List
  - Displays table of documents
  - Columns: File Name, Size, Category, Upload Date, Actions
  - Shows file count
  - Pagination controls (previous/next, go to page)
  - Loading state while fetching
  - Empty state message if no documents

□ AC 5.5: Download Functionality
  - Download button in each row
  - Click triggers file download
  - Browser downloads with original filename
  - No UI blocking during download
  - Show download success message
  - Handle download errors gracefully

□ AC 5.6: File Information Display
  - File size formatted (KB, MB, GB)
  - Date formatted (human readable)
  - Category name displayed
  - Author/uploaded by shown
  - View details link (optional)

□ AC 5.7: Error Handling
  - File not found → 404, show error
  - Unauthorized access → 403, show error
  - Network error → retry option
  - Clear, user-friendly messages

□ AC 5.8: Performance
  - List loads in < 2 seconds
  - Download starts < 1 second after click
  - Pagination works smoothly
  - No memory leaks on navigation

### Definition of Done
- Code reviewed (2+ developers)
- Unit tests (>80% coverage)
- Integration tests (API + UI)
- Manual testing with various file types
- Performance tested
- API documented
- No critical bugs
- Code merged to develop branch

### Risk & Mitigation
Risk: Large file download could timeout
Mitigation: Streaming download, timeout configuration

Risk: Memory issue with large pagination
Mitigation: Limit page size, implement cursor-based pagination

### Dependencies
- Sprint 1: User Authentication
- Sprint 1: Document Upload
- Sprint 1: Category Management
- Database schema from Sprint 1
```

---

### 📖 Story 6: Soft Delete

```markdown
## User Story 6: Soft Delete (Delete with Data Integrity)

### Title
As an Admin/File Creator, I want to delete the files I have uploaded.

### Story Points: 13

### Team: Team 2 (Storage)

### Description
Instead of immediately deleting files from the hard drive (risky), implement
soft delete by marking documents as deleted in the database. Files remain
in storage for recovery purposes. Users cannot see deleted files.

### Acceptance Criteria

□ AC 6.1: Database Schema Update
  - Add column to documents table: is_deleted (BOOLEAN, DEFAULT false)
  - Add column: deletedAt (TIMESTAMP, nullable)
  - Add column: deletedBy (FK to users, nullable)
  - Create index on is_deleted for query performance
  - Migration script created and tested

□ AC 6.2: Backend Delete API
  - Endpoint: DELETE /api/documents/{id}
  - Requires authentication
  - Only document owner or admin can delete
  - Marks document as deleted:
    - is_deleted = true
    - deletedAt = NOW()
    - deletedBy = current_user_id
  - Physical file NOT removed (stored for recovery)
  - Returns 204 on success
  - Returns 404 if not found
  - Returns 403 if unauthorized
  - API documented & tested

□ AC 6.3: Query Filtering
  - All SELECT queries automatically filter: is_deleted = false
  - Affects:
    - GET /api/documents (user's list)
    - GET /api/documents/{id} (single document)
    - GET /api/explore (public documents)
    - Search results
    - Category listings
  - Deleted documents invisible to regular users

□ AC 6.4: Admin Visibility (Optional)
  - Admins can optionally view deleted documents
  - GET /api/admin/documents?includeSoft=true
  - Shows deletion metadata (deletedAt, deletedBy)
  - Allows recovery/restore (optional for Sprint 2)

□ AC 6.5: Frontend Delete Functionality
  - Delete button in document actions
  - Confirmation dialog before deletion
  - Message: "This cannot be undone"
  - Require reason/comment (optional)
  - Show loading state during deletion
  - Show success message after deletion
  - Remove deleted document from list immediately

□ AC 6.6: Data Integrity
  - Soft delete cannot cause cascade errors
  - Foreign key constraints respected
  - Audit log records deletion
  - Deleted files not counted in statistics
  - User can still see deleted count (admin only)

□ AC 6.7: File System Safety
  - Physical files NOT deleted from /uploads/
  - Files safe for recovery
  - Storage cleanup schedule defined (30-day retention)
  - Cleanup script created but not auto-running

□ AC 6.8: Integration with Other Features
  - Search doesn't return deleted files
  - Category filtering excludes deleted
  - Download prevents accessing deleted files
  - Audit logs show deletion event
  - Statistics exclude deleted files

### Definition of Done
- Database migration script written & tested
- Code reviewed (2+ developers)
- Unit tests (>80% coverage)
- Integration tests (verify filtering works)
- Manual testing (deletion, querying, recovery)
- Data integrity verified (no orphans)
- Audit logging verified
- API documented
- No critical bugs
- Code merged to develop branch

### Risk & Mitigation
Risk: Accidental deletion cannot be undone by users
Mitigation: Confirmation dialog, consider admin restore feature

Risk: Storage bloat from old deleted files
Mitigation: Define retention policy, cleanup script

Risk: Query performance with is_deleted check
Mitigation: Index on is_deleted, use partition (future)

### Dependencies
- Sprint 1: User Authentication
- Sprint 1: Document Upload
- Team 4: Audit Logging (log deletion)
```

---

### 📖 Story 7: Search & Filter

```markdown
## User Story 7: Search & Filter

### Title
As a User, I want to search for files by name or filter them by Category.

### Story Points: 13

### Team: Team 3 (Metadata)

### Description
Users need to quickly find files in a large library. Search by filename
and filter by category for efficient document discovery.

### Acceptance Criteria

□ AC 7.1: Backend Search API
  - Endpoint: GET /api/documents?search=keyword&category=cat-id
  - Search parameter: searches filename AND description (LIKE)
  - Case-insensitive search
  - Returns all matching documents (paginated)
  - Returns 200 with array
  - Returns empty array if no matches
  - API documented & tested

□ AC 7.2: SQL Search Implementation
  - Query: WHERE name LIKE '%keyword%' OR description LIKE '%keyword%'
  - Query is efficient (uses indexes)
  - Wildcards properly handled
  - SQL injection prevented (parameterized queries)
  - Performance < 200ms for 10,000 records

□ AC 7.3: Backend Category Filter API
  - Endpoint: GET /api/documents?category=category-id
  - Filter parameter: category_id = ?
  - Returns documents in specific category
  - Can combine with search (AND operation)
  - Returns 200 with array
  - Returns empty if no matches
  - API documented & tested

□ AC 7.4: Combined Search & Filter
  - GET /api/documents?search=contract&category=legal
  - WHERE (name LIKE OR description LIKE) AND category_id = ?
  - Supports multiple categories (OR operation, optional)
  - Pagination works with search/filter
  - Sorting works with search/filter

□ AC 7.5: Frontend Search Input
  - Text input field: "Search documents..."
  - Real-time search (on change or on enter)
  - Clear button to reset search
  - Search icon indicator
  - Debounce API calls (300ms delay)
  - Show "X results found"

□ AC 7.6: Frontend Category Filter
  - Dropdown with all categories
  - Default: "All Categories"
  - Can select multiple (checkbox, optional)
  - Show count of files per category
  - Clear filter button

□ AC 7.7: Search Results Display
  - Results update immediately on search
  - Highlight matching keywords (optional)
  - Show "No results" message if empty
  - Sort results by relevance (optional)
  - Still show pagination for large result sets

□ AC 7.8: Filter Results Display
  - Show current filters applied
  - Display: "Showing X documents in [Category]"
  - Easy way to clear individual filters
  - Category filter shows file count

□ AC 7.9: Persistence (Optional)
  - Remember last search/filter in session
  - URL includes search params (?search=X&category=Y)
  - Can share search link with others

□ AC 7.10: Performance
  - Search response < 200ms
  - Filter response < 200ms
  - No blocking UI
  - Pagination still works

### Definition of Done
- Backend search/filter logic implemented
- Code reviewed (2+ developers)
- Unit tests (>80% coverage)
- Integration tests (search, filter, combined)
- Frontend components created
- Manual testing (various search terms)
- Performance tested
- SQL queries optimized
- API documented
- No critical bugs
- Code merged to develop branch

### Risk & Mitigation
Risk: Search performance degrades with large datasets
Mitigation: Index on name/description, limit result set, pagination

Risk: SQL injection via search
Mitigation: Parameterized queries, input validation

Risk: Users expect too-advanced search
Mitigation: Document basic search capability, plan full-text search for future

### Dependencies
- Sprint 1: Document Upload
- Sprint 1: Category Management
- Team 1: Document List endpoint
- Database from Sprint 1
```

---

### 📖 Story 8: Admin Dashboard

```markdown
## User Story 8: Admin Dashboard (Statistical Dashboard)

### Title
As an Admin, I want to see a summary of the system status immediately upon logging in.

### Story Points: 13

### Team: Team 4 (Dashboard)

### Description
Administrators need a quick overview of the system health and activity.
Show key statistics as cards on the dashboard: total files, total categories,
files uploaded today, and more.

### Acceptance Criteria

□ AC 8.1: Backend Statistics API
  - Endpoint: GET /api/admin/statistics
  - Requires admin role (authorization check)
  - Returns JSON with statistics
  - Response time < 500ms
  - Returns 200 on success
  - Returns 403 if not admin
  - API documented & tested

□ AC 8.2: Total Files Count
  - Query: SELECT COUNT(*) FROM documents WHERE is_deleted = false
  - Includes all active documents
  - Excludes deleted documents
  - Accurate count
  - Efficient query (no loops)

□ AC 8.3: Total Categories Count
  - Query: SELECT COUNT(*) FROM categories
  - Count all categories
  - Used as "Total Folders" display
  - Efficient query

□ AC 8.4: Files Uploaded Today Count
  - Query: SELECT COUNT(*) FROM documents
           WHERE DATE(uploadedAt) = TODAY() AND is_deleted = false
  - Counts today's uploads only
  - Uses server timezone
  - Efficient query
  - Real-time accuracy

□ AC 8.5: Total Storage Used
  - Query: SELECT SUM(fileSize) FROM documents WHERE is_deleted = false
  - Sum of all file sizes in bytes
  - Convert to human-readable (GB, MB, etc)
  - Efficient query
  - Accurate calculation

□ AC 8.6: Active Users Today (Bonus)
  - Query: SELECT COUNT(DISTINCT userId) FROM audit_logs
           WHERE DATE(timestamp) = TODAY()
  - Count unique users who performed actions today
  - Optional metric
  - Bonus complexity

□ AC 8.7: Dashboard Card Component
  - Create StatCard component (reusable)
  - Props: title, value, icon, color
  - Display: Icon + Title + Large Value
  - Clean, modern design
  - Responsive (mobile-friendly)

□ AC 8.8: Statistics Display
  - Card 1: "Total Files" - shows count
  - Card 2: "Total Categories" - shows count
  - Card 3: "Uploaded Today" - shows count (badge if > 0)
  - Card 4: "Storage Used" - shows formatted size
  - (Optional) Card 5: "Active Users Today"

□ AC 8.9: Dashboard Layout
  - 2x2 or 1x4 grid layout
  - Centered on page
  - Responsive: 1 column on mobile
  - Cards have hover effect (optional)
  - Icons clear and relevant

□ AC 8.10: Auto-Refresh (Optional)
  - Statistics auto-update every 5 minutes
  - Manual refresh button
  - Show "Last updated at HH:MM"
  - Loading state while fetching
  - Error state if API fails

□ AC 8.11: Admin-Only Access
  - Dashboard only shown to admins
  - Regular users get different view
  - Check authorization on frontend & backend
  - Redirect to access denied if not admin
  - Clear message if unauthorized

□ AC 8.12: Error Handling
  - Show loading skeleton while fetching
  - Show error message if API fails
  - Retry button if error
  - Graceful degradation (show available stats)

□ AC 8.13: Metrics Accuracy
  - Statistics match database reality
  - No stale data
  - Consistent across refreshes
  - Handle edge cases (no data, large numbers)

### Definition of Done
- Statistics queries written & tested
- Backend API implemented
- Code reviewed (2+ developers)
- Unit tests (>80% coverage)
- Dashboard component created
- Frontend responsive
- Admin authorization verified
- Manual testing (verify accuracy)
- Performance tested
- API documented
- No critical bugs
- Code merged to develop branch

### Risk & Mitigation
Risk: Statistics queries slow down system
Mitigation: Cache results, scheduled jobs, materialized views

Risk: Users see stale statistics
Mitigation: Define refresh interval, real-time WebSocket (future)

Risk: Admin dashboard visible to regular users
Mitigation: Verify authorization on frontend & backend

### Dependencies
- Sprint 1: User Authentication
- Sprint 1: User Roles (Admin verification)
- Sprint 1: Document Upload
- Sprint 1: Category Management
- Sprint 1: Audit Logging
- Team 1: Document List (validates uploads)
```

---

## 📊 Team Tasks & Deliverables

### Team 1: Core & List - Detailed Tasks

```
TEAM 1 DELIVERABLES
└── Story 5: Document List & Download (13 points)
    ├── Task 5.1: Design API Response
    │   ├─ Subtask: Define response DTO
    │   ├─ Subtask: Plan JOINs with Category
    │   ├─ Subtask: Document pagination structure
    │   └─ Status: [ ] Not Started
    │
    ├── Task 5.2: Implement List API
    │   ├─ Subtask: Create DocumentController.getAll()
    │   ├─ Subtask: Implement pagination (page, size)
    │   ├─ Subtask: Add sorting options
    │   ├─ Subtask: Filter is_deleted = false
    │   ├─ Subtask: Test with various page sizes
    │   └─ Status: [ ] Not Started
    │
    ├── Task 5.3: Database Query Optimization
    │   ├─ Subtask: Write JOIN query (documents + categories)
    │   ├─ Subtask: Create indexes (userId, createdAt)
    │   ├─ Subtask: Test query performance
    │   ├─ Subtask: Verify N+1 issues resolved
    │   └─ Status: [ ] Not Started
    │
    ├── Task 5.4: Implement Download Endpoint
    │   ├─ Subtask: Create DocumentController.download()
    │   ├─ Subtask: Validate file existence
    │   ├─ Subtask: Check user authorization
    │   ├─ Subtask: Stream file to client
    │   ├─ Subtask: Set Content-Disposition header
    │   ├─ Subtask: Test file download
    │   └─ Status: [ ] Not Started
    │
    ├── Task 5.5: Frontend Document List Component
    │   ├─ Subtask: Create DocumentList component
    │   ├─ Subtask: Create table with columns
    │   ├─ Subtask: Display file information
    │   ├─ Subtask: Add empty state message
    │   ├─ Subtask: Handle loading state
    │   └─ Status: [ ] Not Started
    │
    ├── Task 5.6: Pagination Controls
    │   ├─ Subtask: Add pagination UI
    │   ├─ Subtask: Previous/Next buttons
    │   ├─ Subtask: Page number input
    │   ├─ Subtask: Page size selector
    │   ├─ Subtask: Test pagination navigation
    │   └─ Status: [ ] Not Started
    │
    ├── Task 5.7: Download Button Implementation
    │   ├─ Subtask: Add download button to each row
    │   ├─ Subtask: Call download API on click
    │   ├─ Subtask: Show loading state
    │   ├─ Subtask: Handle download errors
    │   ├─ Subtask: Show success message
    │   └─ Status: [ ] Not Started
    │
    ├── Task 5.8: File Information Display
    │   ├─ Subtask: Format file size (KB, MB, GB)
    │   ├─ Subtask: Format upload date
    │   ├─ Subtask: Display category name
    │   ├─ Subtask: Show author/uploader
    │   └─ Status: [ ] Not Started
    │
    ├── Task 5.9: Error Handling & Validation
    │   ├─ Subtask: Handle file not found
    │   ├─ Subtask: Handle unauthorized access
    │   ├─ Subtask: Handle network errors
    │   ├─ Subtask: Show user-friendly messages
    │   └─ Status: [ ] Not Started
    │
    ├── Task 5.10: Performance Testing
    │   ├─ Subtask: Test response time < 200ms
    │   ├─ Subtask: Test with 1000+ records
    │   ├─ Subtask: Test pagination smoothness
    │   ├─ Subtask: Check memory usage
    │   └─ Status: [ ] Not Started
    │
    ├── Task 5.11: Unit & Integration Testing
    │   ├─ Subtask: Write controller tests
    │   ├─ Subtask: Write service tests
    │   ├─ Subtask: Write component tests
    │   ├─ Subtask: E2E testing (upload → list → download)
    │   ├─ Subtask: Aim for >80% coverage
    │   └─ Status: [ ] Not Started
    │
    └── Task 5.12: Documentation & Code Review
        ├─ Subtask: Document API endpoints
        ├─ Subtask: Add Swagger annotations
        ├─ Subtask: Code review (2+ devs)
        └─ Status: [ ] Not Started
```

### Team 2: Storage & Soft Delete - Detailed Tasks

```
TEAM 2 DELIVERABLES
└── Story 6: Soft Delete (13 points)
    ├── Task 6.1: Database Schema Update
    │   ├─ Subtask: Create migration script
    │   ├─ Subtask: Add is_deleted column
    │   ├─ Subtask: Add deletedAt column
    │   ├─ Subtask: Add deletedBy FK
    │   ├─ Subtask: Create index on is_deleted
    │   ├─ Subtask: Test migration
    │   └─ Status: [ ] Not Started
    │
    ├── Task 6.2: Backend Delete API
    │   ├─ Subtask: Create DeleteController.delete()
    │   ├─ Subtask: Validate authorization
    │   ├─ Subtask: Implement soft delete logic
    │   ├─ Subtask: Set timestamps correctly
    │   ├─ Subtask: Test delete endpoint
    │   └─ Status: [ ] Not Started
    │
    ├── Task 6.3: Query Filter Implementation
    │   ├─ Subtask: Update all SELECT queries
    │   ├─ Subtask: Add WHERE is_deleted = false
    │   ├─ Subtask: Test user list doesn't show deleted
    │   ├─ Subtask: Test search excludes deleted
    │   ├─ Subtask: Test category filtering excludes deleted
    │   └─ Status: [ ] Not Started
    │
    ├── Task 6.4: Admin View (Optional)
    │   ├─ Subtask: Create admin view with soft deleted
    │   ├─ Subtask: Add GET /api/admin/documents?includeSoft
    │   ├─ Subtask: Show deletion metadata
    │   ├─ Subtask: Add restore functionality (optional)
    │   └─ Status: [ ] Not Started
    │
    ├── Task 6.5: Frontend Delete Dialog
    │   ├─ Subtask: Create DeleteConfirmation component
    │   ├─ Subtask: Show warning message
    │   ├─ Subtask: Add cancel & confirm buttons
    │   ├─ Subtask: Require user confirmation
    │   └─ Status: [ ] Not Started
    │
    ├── Task 6.6: Delete Button Integration
    │   ├─ Subtask: Add delete button to document list
    │   ├─ Subtask: Call delete API on confirm
    │   ├─ Subtask: Remove from list on success
    │   ├─ Subtask: Show success message
    │   ├─ Subtask: Handle delete errors
    │   └─ Status: [ ] Not Started
    │
    ├── Task 6.7: Data Integrity Verification
    │   ├─ Subtask: Verify no cascade errors
    │   ├─ Subtask: Check FK constraints work
    │   ├─ Subtask: Verify deleted files accessible for recovery
    │   ├─ Subtask: Test rollback scenarios
    │   └─ Status: [ ] Not Started
    │
    ├── Task 6.8: Audit Log Integration
    │   ├─ Subtask: Log deletion events
    │   ├─ Subtask: Record user & timestamp
    │   ├─ Subtask: Test audit trail
    │   └─ Status: [ ] Not Started
    │
    ├── Task 6.9: Storage Cleanup Script
    │   ├─ Subtask: Create cleanup script
    │   ├─ Subtask: Delete files > 30 days old
    │   ├─ Subtask: Test script safely
    │   ├─ Subtask: Document retention policy
    │   └─ Status: [ ] Not Started
    │
    ├── Task 6.10: Statistics Integration
    │   ├─ Subtask: Verify deleted files not in count
    │   ├─ Subtask: Verify storage calculation excludes deleted
    │   ├─ Subtask: Test all statistics filters
    │   └─ Status: [ ] Not Started
    │
    ├── Task 6.11: Unit & Integration Testing
    │   ├─ Subtask: Test soft delete logic
    │   ├─ Subtask: Test query filtering
    │   ├─ Subtask: Test data integrity
    │   ├─ Subtask: Aim for >80% coverage
    │   └─ Status: [ ] Not Started
    │
    └── Task 6.12: Documentation & Code Review
        ├─ Subtask: Document migration script
        ├─ Subtask: Document API changes
        ├─ Subtask: Code review (2+ devs)
        └─ Status: [ ] Not Started
```

### Team 3: Search & Filter - Detailed Tasks

```
TEAM 3 DELIVERABLES
└── Story 7: Search & Filter (13 points)
    ├── Task 7.1: Backend Search Parameter
    │   ├─ Subtask: Extend GET /api/documents endpoint
    │   ├─ Subtask: Add search query parameter
    │   ├─ Subtask: Implement LIKE search
    │   ├─ Subtask: Test search accuracy
    │   └─ Status: [ ] Not Started
    │
    ├── Task 7.2: SQL Search Query
    │   ├─ Subtask: Write WHERE name LIKE OR description LIKE
    │   ├─ Subtask: Use parameterized queries
    │   ├─ Subtask: Handle wildcards properly
    │   ├─ Subtask: Test SQL injection prevention
    │   └─ Status: [ ] Not Started
    │
    ├── Task 7.3: Backend Category Filter
    │   ├─ Subtask: Add category query parameter
    │   ├─ Subtask: Implement WHERE category_id = ?
    │   ├─ Subtask: Support multiple categories (optional)
    │   ├─ Subtask: Test filter accuracy
    │   └─ Status: [ ] Not Started
    │
    ├── Task 7.4: Combined Search & Filter
    │   ├─ Subtask: Support search + filter together
    │   ├─ Subtask: Implement AND logic
    │   ├─ Subtask: Test complex queries
    │   └─ Status: [ ] Not Started
    │
    ├── Task 7.5: Search Performance
    │   ├─ Subtask: Create index on name, description
    │   ├─ Subtask: Test query performance < 200ms
    │   ├─ Subtask: Test with large datasets (10K+ records)
    │   ├─ Subtask: Optimize queries as needed
    │   └─ Status: [ ] Not Started
    │
    ├── Task 7.6: Frontend Search Input
    │   ├─ Subtask: Create search input component
    │   ├─ Subtask: Add placeholder text
    │   ├─ Subtask: Add search icon
    │   ├─ Subtask: Debounce API calls (300ms)
    │   ├─ Subtask: Show result count
    │   └─ Status: [ ] Not Started
    │
    ├── Task 7.7: Frontend Filter Dropdown
    │   ├─ Subtask: Create category filter dropdown
    │   ├─ Subtask: Load categories from API
    │   ├─ Subtask: Add "All Categories" option
    │   ├─ Subtask: Show file count per category
    │   ├─ Subtask: Support single/multiple select
    │   └─ Status: [ ] Not Started
    │
    ├── Task 7.8: Search Results Update
    │   ├─ Subtask: Update document list on search
    │   ├─ Subtask: Show "No results" if empty
    │   ├─ Subtask: Update pagination on search
    │   ├─ Subtask: Keep previous filters when searching
    │   └─ Status: [ ] Not Started
    │
    ├── Task 7.9: Clear Filters
    │   ├─ Subtask: Add clear button (search)
    │   ├─ Subtask: Add clear button (category)
    │   ├─ Subtask: Reset to default on clear
    │   ├─ Subtask: Reload list on clear
    │   └─ Status: [ ] Not Started
    │
    ├── Task 7.10: Search Persistence (Optional)
    │   ├─ Subtask: Add search params to URL
    │   ├─ Subtask: Load search from URL on page load
    │   ├─ Subtask: Allow sharing search links
    │   └─ Status: [ ] Not Started
    │
    ├── Task 7.11: Unit & Integration Testing
    │   ├─ Subtask: Test search with various keywords
    │   ├─ Subtask: Test filter accuracy
    │   ├─ Subtask: Test combined search + filter
    │   ├─ Subtask: Test edge cases (special chars, empty)
    │   ├─ Subtask: Aim for >80% coverage
    │   └─ Status: [ ] Not Started
    │
    └── Task 7.12: Documentation & Code Review
        ├─ Subtask: Document search API
        ├─ Subtask: Document filter API
        ├─ Subtask: Add Swagger annotations
        ├─ Subtask: Code review (2+ devs)
        └─ Status: [ ] Not Started
```

### Team 4: Dashboard & Statistics - Detailed Tasks

```
TEAM 4 DELIVERABLES
└── Story 8: Admin Dashboard (13 points)
    ├── Task 8.1: Statistics Query Design
    │   ├─ Subtask: Design total files query
    │   ├─ Subtask: Design categories query
    │   ├─ Subtask: Design daily upload query
    │   ├─ Subtask: Design storage used query
    │   ├─ Subtask: Design active users query
    │   └─ Status: [ ] Not Started
    │
    ├── Task 8.2: Backend Statistics API
    │   ├─ Subtask: Create StatisticsController
    │   ├─ Subtask: Create GET /api/admin/statistics
    │   ├─ Subtask: Implement authorization check (admin only)
    │   ├─ Subtask: Gather all statistics
    │   ├─ Subtask: Return JSON response
    │   ├─ Subtask: Test endpoint
    │   └─ Status: [ ] Not Started
    │
    ├── Task 8.3: Total Files Count Query
    │   ├─ Subtask: Write SQL COUNT query
    │   ├─ Subtask: Filter is_deleted = false
    │   ├─ Subtask: Test query accuracy
    │   └─ Status: [ ] Not Started
    │
    ├── Task 8.4: Total Categories Query
    │   ├─ Subtask: Write SQL COUNT query
    │   ├─ Subtask: Count all categories
    │   ├─ Subtask: Test query accuracy
    │   └─ Status: [ ] Not Started
    │
    ├── Task 8.5: Daily Uploads Query
    │   ├─ Subtask: Write SQL COUNT with DATE filter
    │   ├─ Subtask: Use server timezone correctly
    │   ├─ Subtask: Filter is_deleted = false
    │   ├─ Subtask: Test query (use system date)
    │   └─ Status: [ ] Not Started
    │
    ├── Task 8.6: Total Storage Query
    │   ├─ Subtask: Write SQL SUM query
    │   ├─ Subtask: Calculate total fileSize
    │   ├─ Subtask: Filter is_deleted = false
    │   ├─ Subtask: Return bytes value
    │   ├─ Subtask: Test query accuracy
    │   └─ Status: [ ] Not Started
    │
    ├── Task 8.7: Active Users Query (Bonus)
    │   ├─ Subtask: Write SQL COUNT DISTINCT query
    │   ├─ Subtask: Count unique users from audit_logs
    │   ├─ Subtask: Filter by today's date
    │   ├─ Subtask: Test query accuracy
    │   └─ Status: [ ] Not Started
    │
    ├── Task 8.8: StatCard Component
    │   ├─ Subtask: Create reusable StatCard component
    │   ├─ Subtask: Accept title, value, icon props
    │   ├─ Subtask: Design clean UI
    │   ├─ Subtask: Add hover effects
    │   └─ Status: [ ] Not Started
    │
    ├── Task 8.9: Dashboard Layout
    │   ├─ Subtask: Create Dashboard component
    │   ├─ Subtask: Arrange cards in grid
    │   ├─ Subtask: 2x2 on desktop, 1 column on mobile
    │   ├─ Subtask: Center content
    │   └─ Status: [ ] Not Started
    │
    ├── Task 8.10: Statistics Display
    │   ├─ Subtask: Display total files card
    │   ├─ Subtask: Display total categories card
    │   ├─ Subtask: Display daily uploads card
    │   ├─ Subtask: Display storage used card (formatted)
    │   ├─ Subtask: Add relevant icons to each
    │   └─ Status: [ ] Not Started
    │
    ├── Task 8.11: Admin Authorization
    │   ├─ Subtask: Check user role in controller
    │   ├─ Subtask: Return 403 if not admin
    │   ├─ Subtask: Check role on frontend
    │   ├─ Subtask: Redirect if not admin
    │   ├─ Subtask: Show access denied message
    │   └─ Status: [ ] Not Started
    │
    ├── Task 8.12: Loading & Error States
    │   ├─ Subtask: Show skeleton loader while fetching
    │   ├─ Subtask: Handle API errors gracefully
    │   ├─ Subtask: Show error message
    │   ├─ Subtask: Add retry button
    │   └─ Status: [ ] Not Started
    │
    ├── Task 8.13: Optional: Auto-Refresh
    │   ├─ Subtask: Implement auto-refresh (5 min interval)
    │   ├─ Subtask: Add manual refresh button
    │   ├─ Subtask: Show "Last updated" timestamp
    │   ├─ Subtask: Handle background refresh errors
    │   └─ Status: [ ] Not Started
    │
    ├── Task 8.14: Performance & Optimization
    │   ├─ Subtask: Query performance < 500ms
    │   ├─ Subtask: API response < 1s
    │   ├─ Subtask: No N+1 queries
    │   ├─ Subtask: Consider caching (optional)
    │   └─ Status: [ ] Not Started
    │
    ├── Task 8.15: Unit & Integration Testing
    │   ├─ Subtask: Test statistics accuracy
    │   ├─ Subtask: Test authorization
    │   ├─ Subtask: Test edge cases (no data)
    │   ├─ Subtask: Test component rendering
    │   ├─ Subtask: Aim for >80% coverage
    │   └─ Status: [ ] Not Started
    │
    └── Task 8.16: Documentation & Code Review
        ├─ Subtask: Document statistics API
        ├─ Subtask: Add Swagger annotations
        ├─ Subtask: Code review (2+ devs)
        └─ Status: [ ] Not Started
```

---

## 🔗 Frontend-Backend Integration Points

### API Contracts & Data Flow

```
┌─────────────────────────────────────────────────┐
│ STORY 5: Document List & Download              │
├─────────────────────────────────────────────────┤
│ Frontend → Backend Flow:                        │
│  1. User clicks "My Documents"                  │
│  2. Frontend calls GET /api/documents?page=0    │
│  3. Backend queries DB (JOIN with categories)   │
│  4. Returns paginated list with metadata        │
│  5. Frontend displays table                     │
│                                                 │
│ Download Flow:                                  │
│  1. User clicks download button                 │
│  2. Frontend calls GET /api/documents/{id}/download
│  3. Backend verifies auth & returns file binary │
│  4. Browser downloads file                      │
│                                                 │
│ Response Structure:                             │
│  {                                              │
│    "success": true,                             │
│    "data": {                                    │
│      "content": [                               │
│        {                                        │
│          "id": "doc-1",                         │
│          "name": "Contract.pdf",                │
│          "fileSize": 2048576,                   │
│          "uploadedAt": "2026-04-18T10:30:00Z",  │
│          "category": {                          │
│            "id": "cat-1",                       │
│            "name": "Legal"                      │
│          },                                     │
│          "uploadedBy": "John Doe"               │
│        }                                        │
│      ],                                         │
│      "totalElements": 50,                       │
│      "totalPages": 5,                           │
│      "currentPage": 0,                          │
│      "pageSize": 10                             │
│    }                                            │
│  }                                              │
└─────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────┐
│ STORY 6: Soft Delete                            │
├─────────────────────────────────────────────────┤
│ Frontend → Backend Flow:                        │
│  1. User clicks delete button                   │
│  2. Confirmation dialog shown                   │
│  3. Frontend calls DELETE /api/documents/{id}   │
│  4. Backend marks is_deleted = true             │
│  5. Frontend removes item from list             │
│                                                 │
│ Database Change:                                │
│  - is_deleted: false → true                     │
│  - deletedAt: NULL → NOW()                      │
│  - deletedBy: NULL → current_user_id            │
│                                                 │
│ All Subsequent Queries:                         │
│  - WHERE is_deleted = false (automatic filter)  │
│  - Deleted files never shown in lists           │
└─────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────┐
│ STORY 7: Search & Filter                        │
├─────────────────────────────────────────────────┤
│ Search Flow:                                    │
│  1. User types in search box                    │
│  2. Frontend debounces (300ms) then calls:      │
│     GET /api/documents?search=keyword           │
│  3. Backend queries:                            │
│     WHERE (name LIKE OR description LIKE)       │
│     AND is_deleted = false                      │
│  4. Returns matching documents                  │
│  5. Frontend updates list                       │
│                                                 │
│ Filter Flow:                                    │
│  1. User selects category from dropdown         │
│  2. Frontend calls:                             │
│     GET /api/documents?category=cat-id          │
│  3. Backend queries:                            │
│     WHERE category_id = ? AND is_deleted = false│
│  4. Returns filtered documents                  │
│  5. Frontend updates list                       │
│                                                 │
│ Combined Query:                                 │
│  GET /api/documents?search=contract&category=legal
│  WHERE (name LIKE OR description LIKE)         │
│    AND category_id = ? AND is_deleted = false  │
└─────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────┐
│ STORY 8: Admin Dashboard                        │
├─────────────────────────────────────────────────┤
│ Dashboard Load Flow:                            │
│  1. Admin logs in                               │
│  2. Routed to Dashboard page                    │
│  3. Frontend checks if admin (from token)       │
│  4. Calls GET /api/admin/statistics             │
│  5. Backend verifies admin role (403 if not)    │
│  6. Queries database for statistics:            │
│     - SELECT COUNT(*) FROM documents            │
│     - SELECT COUNT(*) FROM categories           │
│     - SELECT COUNT(*) for today's uploads       │
│     - SELECT SUM(fileSize) for storage          │
│  7. Returns JSON with all statistics            │
│  8. Frontend displays cards                     │
│                                                 │
│ Response Structure:                             │
│  {                                              │
│    "success": true,                             │
│    "data": {                                    │
│      "totalFiles": 150,                         │
│      "totalCategories": 8,                      │
│      "uploadedToday": 12,                       │
│      "storageUsed": "2.3 GB",                   │
│      "activeUsersToday": 5                      │
│    }                                            │
│  }                                              │
└─────────────────────────────────────────────────┘
```

### Error Handling & Edge Cases

```
Common Errors & Responses:

1. File Not Found (Download)
   → 404: "Document not found"
   → Frontend shows error message

2. Unauthorized (Download, Delete, Dashboard)
   → 403: "Access denied"
   → Frontend redirects to access denied page

3. Invalid Search Query
   → 400: "Invalid search parameters"
   → Frontend shows validation error

4. Database Connection Error
   → 500: "Server error"
   → Frontend shows retry button

5. File Already Deleted
   → 404: "Document not found" (soft delete makes it invisible)
   → User can't access or delete again

6. No Admin Role for Dashboard
   → 403: "Admin access required"
   → Frontend redirects to dashboard (not admin dashboard)
```

---

## 🚧 Dependencies & Risks

### Internal Dependencies

```
Story Dependencies (Sprint 2):
├── Story 5 (List & Download)
│   └─ Depends on: Story 1 (Auth), Story 2 (Upload), Story 3 (Categories)
├── Story 6 (Soft Delete)
│   └─ Depends on: Story 1 (Auth), Story 2 (Upload)
├── Story 7 (Search & Filter)
│   └─ Depends on: Story 5 (List API), Story 3 (Categories)
└── Story 8 (Admin Dashboard)
    └─ Depends on: Story 1 (Auth, Admin role), Story 4 (Audit logs)

Cross-Team Dependencies:
├── All teams depend on Team 1's List API (Story 5)
│   → Team 3 needs it for search functionality
│   → Team 4 needs it for statistics accuracy
├── Teams need Team 2's filtering for soft delete
│   → All SELECT queries must exclude deleted
├── Team 4 needs accurate data from other teams
│   → Statistics must reflect current system state
```

### External Dependencies

```
Technology Stack (from Sprint 1):
├── Spring Boot 4.0.5 (functioning from Sprint 1)
├── Java 21 (available)
├── Database (PostgreSQL/H2 with Sprint 1 schema)
├── React 19 (setup complete)
├── Node.js 18+ (running)
├── Maven (building)
├── Git (versioning)
```

### Risks & Mitigation

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|-----------|
| Soft delete query overhead | Medium | Medium | Index on is_deleted, test performance |
| Search performance issues | Medium | High | Index on name/description, pagination |
| Admin dashboard statistics stale | Low | Low | Define refresh interval, cache results |
| Authorization bypass | Low | Critical | Test auth on all endpoints |
| File integrity on soft delete | Low | High | Test soft delete doesn't affect files |
| Integration bugs (Teams out of sync) | High | High | Early API contract agreement, test together |
| Frontend-Backend API mismatch | High | High | Define contracts in Sprint Planning |
| Time management (still 3 hours) | High | Medium | Focus on MVP, defer nice-to-haves |

### Blockers & Mitigation

```
Potential Blockers:
□ Sprint 1 code incomplete/buggy
  → Mitigation: Code review, fix before Sprint 2 starts

□ Database migration fails
  → Mitigation: Test migrations pre-sprint, rollback plan

□ API contracts not agreed
  → Mitigation: Define in planning meeting, document

□ Performance issues discovered
  → Mitigation: Profile early, optimize iteratively

□ Authorization not working
  → Mitigation: Test authorization on first endpoint

□ File system permissions issues
  → Mitigation: Pre-configure file storage, test

Mitigation Strategy:
- Pre-sprint validation checklist
- Daily standups to catch blockers early
- Pair programming for complex integrations
- Test early (don't save integration testing for end)
```

---

## ✅ Sprint Review (End of Sprint)

### Sprint Review Meeting

**Date:** April 24, 2026 (End of Sprint)  
**Duration:** 45 minutes  
**Attendees:** All teams, Product Owner, Stakeholders

### Review Agenda

1. **Sprint Goal Achievement** (5 min)
   - Did we connect frontend & backend?
   - Are files uploadable and viewable?
   - Are all features working together?

2. **Team 1 Demo: List & Download** (10 min)
   - Live demo: List documents
   - Show pagination
   - Download a file
   - Show database JOIN with categories
   - Q&A

3. **Team 2 Demo: Soft Delete** (10 min)
   - Live demo: Delete document
   - Show confirmation dialog
   - Verify document disappears from list
   - Show database: is_deleted = true
   - Verify physical file still exists (optional admin view)
   - Q&A

4. **Team 3 Demo: Search & Filter** (10 min)
   - Live demo: Search by filename
   - Live demo: Filter by category
   - Show combined search + filter
   - Show performance (fast results)
   - Q&A

5. **Team 4 Demo: Admin Dashboard** (10 min)
   - Live demo: Admin login → dashboard
   - Show statistics cards
   - Verify accuracy (compare to DB)
   - Verify regular users can't access
   - Q&A

6. **Metrics & Q&A** (5 min)
   - Code coverage results
   - Integration test results
   - Performance metrics
   - Stakeholder feedback

### Sprint Review Checklist

```
Story 5: Document List & Download
□ GET /api/documents working (paginated)
□ JOIN with categories working
□ Download API working (files download correctly)
□ Frontend list component complete
□ Pagination controls working
□ File metadata displayed correctly
□ Error handling working
□ >80% test coverage
□ API documented
□ No critical bugs
□ Ready for production? YES / NO

Story 6: Soft Delete
□ is_deleted column added to database
□ DELETE endpoint working
□ Soft delete logic correct (not physical delete)
□ All queries filter is_deleted = false
□ Deleted files not visible to users
□ Deleted files not in statistics
□ Audit log records deletion
□ >80% test coverage
□ API documented
□ No critical bugs
□ Ready for production? YES / NO

Story 7: Search & Filter
□ Search API working (LIKE queries)
□ Category filter working (WHERE category_id)
□ Combined search + filter working
□ Search performance < 200ms
□ Search excludes deleted files
□ Filter dropdown populated
□ Frontend search component complete
□ Results update in real-time
□ >80% test coverage
□ API documented
□ No critical bugs
□ Ready for production? YES / NO

Story 8: Admin Dashboard
□ Statistics API working
□ All statistics queries accurate
□ Admin authorization working
□ Regular users can't access dashboard
□ Dashboard cards displaying
□ Cards showing correct values
□ Storage formatting correct
□ >80% test coverage
□ API documented
□ No critical bugs
□ Ready for production? YES / NO
```

---

## 🔄 Sprint Retrospective

### Retrospective Meeting

**Date:** April 24, 2026 (End of Sprint)  
**Duration:** 30 minutes  
**Attendees:** All team members, Scrum Master (Facilitated)

### Retrospective Format: "Stop, Start, Continue"

#### 1. What did we do WELL? (Continue) - 10 min

```
Possible positive aspects:
□ Smooth frontend-backend integration
□ Good test coverage achieved
□ APIs worked as designed
□ Quick problem resolution
□ Good pair programming on complex tasks
□ Clear documentation helped
□ Daily standups caught issues early
□ Code reviews were thorough
□ No production blockers
□ Performance met targets
```

#### 2. What did we struggle with? (Stop) - 10 min

```
Possible challenges:
□ Database migration complexity
□ Authorization testing took time
□ Search performance required optimization
□ Time pressure (3 hours is tight)
□ Soft delete affected multiple teams
□ Frontend-backend mismatch (initial)
□ Large file download issues
□ Admin dashboard accuracy edge cases
□ Database connection issues
□ Testing all edge cases
```

#### 3. What should we try NEXT? (Start) - 10 min

```
Possible improvements for Sprint 3:
□ API contracts signed off before coding
□ Database migrations tested separately
□ Pair programming on integrations
□ More frequent integration testing
□ Performance testing from the start
□ Better error message documentation
□ Shared test data/fixtures
□ Automated integration tests
□ Pre-sprint technical spike for risky areas
□ Time boxing for tasks (strict)
```

---

## 📅 Resources & Timeline

### Sprint Timeline (3 hours total)

```
DAY 1 (April 22): Sprint Planning & Kickoff
├─ 09:00-09:45: Sprint Planning Meeting (45 min)
│   └─ Review Sprint 1, plan Sprint 2
├─ 09:45-10:15: Integration Planning (30 min)
│   └─ Discuss API contracts, dependencies
├─ 10:15-17:00: Development Work (6.75 hours)
└─ 17:00-17:15: EOD Standup (15 min)

DAY 2 (April 23): Development & Integration
├─ 09:00-09:15: Daily Standup (15 min)
├─ 09:15-12:00: Development Work (2.75 hours)
├─ 12:00-12:30: Mid-sprint Check-in (30 min)
│   └─ Integration progress, blockers
├─ 12:30-17:00: Development Work (4.5 hours)
└─ 17:00-17:15: EOD Standup (15 min)

DAY 3 (April 24): Testing, Review & Retro
├─ 09:00-09:15: Daily Standup (15 min)
├─ 09:15-11:30: Final Development & Testing (2.25 hours)
├─ 11:30-12:00: Demo Preparation (30 min)
├─ 12:30-13:15: Sprint Review/Demo (45 min)
├─ 13:15-13:45: Retrospective (30 min)
└─ 13:45-14:15: Next Sprint Planning Preview (30 min)
```

### Resource Allocation (Same as Sprint 1)

```
Team 1: List & Download
├─ Backend Developers: 2 devs (full-time)
├─ Frontend Developer: 1 dev (full-time)
├─ QA/Tester: 0.5 dev (part-time)
└─ Total: 3.5 FTE

Team 2: Soft Delete
├─ Backend Developers: 2 devs (full-time)
├─ Frontend Developer: 1 dev (full-time)
├─ QA/Tester: 0.5 dev (part-time)
└─ Total: 3.5 FTE

Team 3: Search & Filter
├─ Backend Developers: 2 devs (full-time)
├─ Frontend Developer: 1 dev (full-time)
├─ QA/Tester: 0.5 dev (part-time)
└─ Total: 3.5 FTE

Team 4: Admin Dashboard
├─ Backend Developer: 1 dev (full-time)
├─ Frontend Developer: 1 dev (full-time)
├─ QA/Tester: 0.5 dev (part-time)
└─ Total: 2.5 FTE

Total Project Team: ~13.5 FTE
Plus Product Owner & Scrum Master (shared)
```

### Tools & Environment (Continuing from Sprint 1)

```
Development Tools:
├─ IDE: IntelliJ IDEA / VS Code
├─ Build: Maven 3.8+
├─ VCS: Git (GitHub/GitLab)
├─ API Testing: Postman / Insomnia
├─ Database: PostgreSQL 12+ with Spring 1 schema
├─ Frontend Runtime: Node.js 18+
└─ Database Migration: Flyway / Liquibase

Additional Tools for Sprint 2:
├─ Load Testing: JMeter (for search/list performance)
├─ API Mock: Mockito (for testing integrations)
├─ Integration Testing: Spring Boot Test, Testcontainers
└─ E2E Testing: Selenium or Playwright (optional)

Collaboration Tools:
├─ Communication: Slack / Teams
├─ Project Management: Jira / Trello
├─ Code Review: GitHub Pull Requests
├─ Integration Testing: CI/CD pipeline
└─ Meetings: Zoom / Google Meet
```

---

## 📈 Success Criteria

### Definition of Done for Sprint 2

A story is considered DONE when:

```
Code Quality:
✓ Code written following team standards
✓ Code reviewed by 2+ developers
✓ No critical or major issues
✓ Merged to develop branch

Testing:
✓ Unit tests written (>80% coverage)
✓ Integration tests passing (frontend + backend)
✓ E2E testing passed (if applicable)
✓ Manual testing completed
✓ No critical bugs

Performance:
✓ API response time < 200ms (Story 5, 7)
✓ API response time < 500ms (Story 8)
✓ Page loads < 2 seconds
✓ Downloads start within 1 second

Data Integrity:
✓ Soft delete working correctly (Story 6)
✓ Deleted files not visible to users
✓ Database consistency verified
✓ No orphaned data

Documentation:
✓ API documented (Swagger/README)
✓ Code comments for complex logic
✓ Database schema changes documented
✓ Acceptance criteria verified

Integration:
✓ Frontend-Backend integration complete
✓ All APIs working with frontend
✓ Authentication working on all endpoints
✓ Authorization properly enforced
✓ Error handling consistent
```

### Sprint Success Metrics

| Metric | Target | Actual |
|--------|--------|--------|
| Stories Completed | 4/4 | TBD |
| Story Points Completed | 21 | TBD |
| Code Coverage | >80% | TBD |
| Critical Bugs | 0 | TBD |
| Integration Issues | 0 | TBD |
| Team Satisfaction | >4/5 | TBD |
| Performance Targets Met | 100% | TBD |
| Velocity | 21 points | TBD |

---

## 📞 Communication & Escalation

### Daily Standup

**Time:** 09:00 AM (15 minutes)  
**Format:** Each team answers:
1. What integration work did I complete?
2. What am I doing today?
3. Are there any integration blockers?

**Focus Areas:**
- API compatibility
- Frontend-backend alignment
- Soft delete impact on other teams
- Performance issues

### Integration Sync (Daily)

**Time:** 12:00 PM (30 minutes)  
**Duration:** 30 minutes  
**Format:** Demo partial integration progress
**Attendees:** One rep from each team

**Agenda:**
- Show work-in-progress integrations
- Identify misaligned APIs early
- Solve integration issues together

### Escalation Path

```
Issue Level → Owner → Escalate To
─────────────────────────────────────────
Integration Issue → Team Lead → Tech Lead
API Contract Mismatch → Tech Lead → Scrum Master
Performance Problem → Dev → Tech Lead
Authorization Issue → Dev → Security Lead
Database Problem → Dev → Database Admin
```

### Communication Channels

- **Slack #sprint-2** - Daily updates & announcements
- **Slack #team-X** - Team-specific discussions
- **Slack #integration** - Integration issues & solutions
- **Jira/Trello** - Task tracking & updates
- **GitHub** - Code reviews & PRs
- **Zoom** - Meetings & pair programming

---

## 🎉 Next Steps (After Sprint 2)

### What Happens After Sprint 2?

1. **Sprint 2 Completion**
   - All 4 stories integrated & working
   - End-to-end workflows functioning
   - System ready for user testing
   - Code merged to main/production

2. **Validation & Testing**
   - User acceptance testing
   - Performance testing at scale
   - Security review
   - Bug fixing from UAT

3. **Sprint 3 Planning** (Immediate)
   - Plan Story 9: Document Sharing
   - Plan Story 10: User Management UI
   - Plan Story 11: Notifications
   - Incorporate Sprint 2 learnings

4. **Production Deployment** (If UAT passes)
   - Deploy to staging environment
   - Smoke testing
   - Deploy to production
   - Monitor for issues

---

## 📝 Appendix

### A. Database Schema Updates for Sprint 2

#### Documents Table (Updated for Soft Delete)

```sql
-- Add soft delete columns
ALTER TABLE documents ADD COLUMN is_deleted BOOLEAN DEFAULT false;
ALTER TABLE documents ADD COLUMN deletedAt TIMESTAMP NULL;
ALTER TABLE documents ADD COLUMN deletedBy UUID REFERENCES users(id) NULL;

-- Create index for soft delete
CREATE INDEX idx_documents_is_deleted ON documents(is_deleted);

-- Create index for search performance
CREATE INDEX idx_documents_name ON documents(name);
CREATE INDEX idx_documents_description ON documents(description);

-- Sample query for list (with soft delete filter)
SELECT d.*, c.name as category_name
FROM documents d
LEFT JOIN categories c ON d.category_id = c.id
WHERE d.uploadedBy = ? AND d.is_deleted = false
ORDER BY d.createdAt DESC
LIMIT 10 OFFSET 0;

-- Sample query for search
SELECT d.*, c.name as category_name
FROM documents d
LEFT JOIN categories c ON d.category_id = c.id
WHERE d.uploadedBy = ? 
  AND d.is_deleted = false
  AND (d.name LIKE ? OR d.description LIKE ?)
ORDER BY d.createdAt DESC;

-- Sample query for filter
SELECT d.*, c.name as category_name
FROM documents d
LEFT JOIN categories c ON d.category_id = c.id
WHERE d.uploadedBy = ? 
  AND d.is_deleted = false
  AND d.category_id = ?
ORDER BY d.createdAt DESC;

-- Sample query for statistics
SELECT COUNT(*) as totalFiles FROM documents WHERE is_deleted = false;
SELECT COUNT(*) as uploadedToday FROM documents 
  WHERE DATE(uploadedAt) = CURRENT_DATE AND is_deleted = false;
SELECT SUM(fileSize) as storageUsed FROM documents WHERE is_deleted = false;
```

### B. API Response Examples

#### Story 5: Document List Response

```json
{
  "success": true,
  "message": "Documents retrieved successfully",
  "data": {
    "content": [
      {
        "id": "doc-123",
        "name": "Q1_Report.pdf",
        "fileName": "q1_report_2026.pdf",
        "fileSize": "2.5 MB",
        "fileType": "application/pdf",
        "uploadedAt": "2026-04-18T10:30:00Z",
        "uploadedBy": "John Doe",
        "category": {
          "id": "cat-1",
          "name": "Financial"
        },
        "downloadUrl": "/api/documents/doc-123/download"
      }
    ],
    "pagination": {
      "currentPage": 0,
      "pageSize": 10,
      "totalElements": 50,
      "totalPages": 5,
      "isFirst": true,
      "isLast": false
    }
  },
  "timestamp": "2026-04-22T09:00:00Z"
}
```

#### Story 7: Search & Filter Response

```json
{
  "success": true,
  "message": "Search results",
  "data": {
    "content": [
      {
        "id": "doc-456",
        "name": "Contract_2026.docx",
        "fileSize": "1.2 MB",
        "category": "Legal",
        "uploadedAt": "2026-04-20T14:20:00Z"
      }
    ],
    "searchTerm": "contract",
    "categoryFilter": "Legal",
    "resultsCount": 1
  }
}
```

#### Story 8: Admin Statistics Response

```json
{
  "success": true,
  "data": {
    "totalFiles": 156,
    "totalCategories": 8,
    "uploadedToday": 12,
    "storageUsed": "2.3 GB",
    "activeUsersToday": 5,
    "lastUpdated": "2026-04-22T09:15:00Z"
  }
}
```

---

**Sprint 2 Document Version:** 1.0  
**Last Updated:** April 22, 2026  
**Document Owner:** Scrum Master & Product Owner  
**Status:** Ready for Sprint Execution 🚀
