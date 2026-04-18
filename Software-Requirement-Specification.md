# 📄 Document Management System - SRS (Software Requirements Specification)

**Project Name:** The Archive - Document Management Platform  
**Version:** 1.0  
**Last Updated:** April 18, 2026  
**Status:** In Development 🚀

---

## 📑 Quick Navigation

- [📌 Executive Summary](#executive-summary)
- [🎯 Mục Tiêu Dự Án](#mục-tiêu-dự-án)
- [👥 Các Bên Liên Quan](#các-bên-liên-quan)
- [🔑 Yêu Cầu Chức Năng](#yêu-cầu-chức-năng)
- [⚙️ Yêu Cầu Phi Chức Năng](#yêu-cầu-phi-chức-năng)
- [🛠️ Tech Stack](#tech-stack)
- [📚 API Documentation](#api-documentation)
- [🗺️ Roadmap](#roadmap)

---

## 📌 Executive Summary

**The Archive** là một nền tảng quản lý tài liệu toàn diện cho phép người dùng:

- 📤 Tải lên và lưu trữ tài liệu an toàn
- 🔍 Tìm kiếm và sắp xếp tài liệu dễ dàng
- 👥 Chia sẻ tài liệu với quyền kiểm soát
- 📊 Theo dõi hoạt động thông qua audit logs
- 🔐 Đảm bảo bảo mật dữ liệu cao

Hệ thống này được xây dựng dưới dạng **full-stack application** với:

- **Backend:** Spring Boot 4.0.5 + Java 21 + REST API
- **Frontend:** React 19 + TypeScript + Vite
- **Database:** H2 (dev) / PostgreSQL (production)

---

## 🎯 Mục Tiêu Dự Án

### Mục Tiêu Chính (Primary Goals)

| #   | Mục Tiêu                                    | Mô Tả                                                                         |
| --- | ------------------------------------------- | ----------------------------------------------------------------------------- |
| 1️⃣  | **Tạo nền tảng quản lý tài liệu tập trung** | Cho phép người dùng lưu trữ và quản lý tài liệu từ một điểm truy cập duy nhất |
| 2️⃣  | **Tăng cường bảo mật**                      | Đảm bảo quyền truy cập được kiểm soát và giám sát hoàn toàn                   |
| 3️⃣  | **Cải thiện cộng tác**                      | Cho phép người dùng chia sẻ và cộng tác trên tài liệu                         |
| 4️⃣  | **Theo dõi và kiểm toán**                   | Ghi lại tất cả hoạt động với tài liệu để tuân thủ                             |
| 5️⃣  | **Tăng hiệu suất làm việc**                 | Giảm thời gian tìm kiếm và truy cập tài liệu                                  |

### Mục Tiêu Phụ (Secondary Goals)

- ✨ Cung cấp giao diện người dùng trực quan và dễ sử dụng
- 🔎 Hỗ trợ tìm kiếm nâng cao (full-text search, filters)
- 🏢 Tích hợp với hệ thống tổ chức hiện có
- 📈 Đảm bảo khả năng mở rộng cho tương lai
- 📱 Hỗ trợ đa nền tảng (Desktop, Tablet, Mobile)

---

## 👥 Các Bên Liên Quan (Stakeholders)

### 1. Người Dùng Cuối (End Users)

#### 👤 Regular User (Người Dùng Thường)

```
Mô Tả: Nhân viên hoặc cá nhân sử dụng hệ thống
Quyền Hạn:
  ✓ Tạo/tải lên tài liệu
  ✓ Tìm kiếm tài liệu của mình
  ✓ Chia sẻ tài liệu
  ✓ Xem tài liệu được chia sẻ
  ✓ Quản lý hồ sơ cá nhân
```

#### 👔 Organization Admin (Quản Trị Viên Tổ Chức)

```
Mô Tả: Quản trị viên cấp tổ chức
Quyền Hạn:
  ✓ Quản lý người dùng trong tổ chức
  ✓ Quản lý thẻ và danh mục
  ✓ Kiểm duyệt tài liệu
  ✓ Xem báo cáo tổ chức
  ✓ Cấu hình cài đặt tổ chức
```

#### 🛡️ System Admin (Quản Trị Viên Hệ Thống)

```
Mô Tả: Quản trị viên toàn hệ thống
Quyền Hạn:
  ✓ Quản lý tất cả tổ chức
  ✓ Quản lý tất cả người dùng
  ✓ Xem tất cả tài liệu
  ✓ Quản lý cài đặt hệ thống
  ✓ Giám sát logs
  ✓ Quản lý storage
```

#### 👁️ Guest User (Người Dùng Khách)

```
Mô Tả: Người dùng có quyền chỉ xem
Quyền Hạn:
  ✓ Xem tài liệu được chia sẻ công khai
  ✓ Tải xuống tài liệu
```

### 2. Các Bên Khác

| Bên                    | Vai Trò                                 |
| ---------------------- | --------------------------------------- |
| 👨‍💻 **Nhóm Phát Triển** | Xây dựng và duy trì hệ thống            |
| 🧪 **Nhóm QA**         | Kiểm tra chất lượng, automation testing |
| 📋 **Quản Lý Dự Án**   | Giám sát tiến độ, planning              |
| 🔒 **Nhóm Bảo Mật**    | Đảm bảo bảo mật, penetration testing    |
| 📊 **Nhóm Ops**        | Deployment, monitoring, infrastructure  |

---

## 🔑 Yêu Cầu Chức Năng

### Module 1️⃣: Authentication & Authorization

#### RF-001: Đăng Ký Tài Khoản

```
📌 Tính Năng: Người dùng mới có thể tạo tài khoản
✅ Tiêu Chí Chấp Nhận:
   • Nhập email, mật khẩu, tên đầy đủ, số điện thoại
   • Xác nhận mật khẩu
   • Mật khẩu tối thiểu 8 ký tự
   • Kiểm tra email chưa tồn tại
   • Tạo tài khoản thành công
   • Gửi email xác nhận (optional)

🔗 API: POST /api/auth/register
```

#### RF-002: Đăng Nhập

```
📌 Tính Năng: Xác thực người dùng
✅ Tiêu Chí Chấp Nhận:
   • Nhập email và mật khẩu
   • Xác minh thông tin đăng nhập
   • Trả về JWT token (24h expiry)
   • Lưu token vào localStorage
   • Chuyển hướng đến dashboard
   • Thông báo lỗi nếu sai thông tin

🔗 API: POST /api/auth/login
```

#### RF-003: Đăng Xuất

```
📌 Tính Năng: Kết thúc phiên làm việc
✅ Tiêu Chí Chấp Nhận:
   • Xóa token từ localStorage
   • Xóa thông tin người dùng
   • Chuyển hướng tới trang login
   • Invalidate session trên server

🔗 API: POST /api/auth/logout
```

#### RF-004: Quên Mật Khẩu

```
📌 Tính Năng: Đặt lại mật khẩu
✅ Tiêu Chí Chấp Nhận:
   • Nhập email
   • Gửi link reset mật khẩu
   • Tạo reset token (30 min expiry)
   • Cho phép đặt lại mật khẩu

🔗 API: POST /api/auth/forgot-password
```

---

### Module 2️⃣: Document Management (Quản Lý Tài Liệu)

#### RF-005: Tạo/Tải Lên Tài Liệu

```
📌 Tính Năng: Tải lên tài liệu mới
✅ Tiêu Chí Chấp Nhận:
   • Chọn file (tối đa 500MB)
   • Nhập tên, mô tả
   • Chọn danh mục, thẻ
   • Tải lên thành công
   • Hiển thị thông báo
   • Lưu metadata (size, type, upload time)

🔗 API: POST /api/documents
📊 Supported formats: PDF, DOCX, XLSX, PPTX, TXT, etc.
```

#### RF-006: Xem Danh Sách Tài Liệu

```
📌 Tính Năng: Liệt kê tài liệu
✅ Tiêu Chí Chấp Nhận:
   • Hiển thị danh sách của người dùng
   • Hỗ trợ phân trang (10 items/page)
   • Tìm kiếm theo tên, mô tả
   • Lọc theo thẻ, danh mục, ngày
   • Sắp xếp (tên, ngày, kích thước)

🔗 API: GET /api/documents?page=0&size=10&search=keyword&sort=createdAt,desc
```

#### RF-007: Xem Chi Tiết Tài Liệu

```
📌 Tính Năng: Hiển thị thông tin đầy đủ
✅ Tiêu Chí Chấp Nhận:
   • Hiển thị tên, mô tả, tác giả
   • Hiển thị kích thước, định dạng
   • Hiển thị ngày tải lên/cập nhật
   • Danh sách người chia sẻ
   • Nhật ký hoạt động
   • View count, download count

🔗 API: GET /api/documents/{id}
```

#### RF-008: Cập Nhật Tài Liệu

```
📌 Tính Năng: Chỉnh sửa thông tin
✅ Tiêu Chí Chấp Nhận:
   • Cập nhật tên, mô tả
   • Thêm/xóa thẻ
   • Thay đổi danh mục
   • Chỉ chủ sở hữu có thể cập nhật
   • Ghi lại timestamp cập nhật

🔗 API: PUT /api/documents/{id}
```

#### RF-009: Xóa Tài Liệu

```
📌 Tính Năng: Xóa vĩnh viễn
✅ Tiêu Chí Chấp Nhận:
   • Chỉ chủ sở hữu hoặc admin
   • Xác nhận trước xóa
   • Xóa file vật lý
   • Xóa từ database
   • Ghi lại audit log

🔗 API: DELETE /api/documents/{id}
```

#### RF-010: Tải Xuống Tài Liệu

```
📌 Tính Năng: Tải về file
✅ Tiêu Chí Chấp Nhận:
   • Kiểm tra quyền truy cập
   • Tải file gốc
   • Ghi lại hoạt động
   • Hiển thị tên file đúng

🔗 API: GET /api/documents/{id}/download
```

#### RF-011: Chia Sẻ Tài Liệu

```
📌 Tính Năng: Chia sẻ với người dùng khác
✅ Tiêu Chí Chấp Nhận:
   • Chọn người dùng
   • Chọn quyền (VIEW, EDIT, DELETE)
   • Gửi thông báo
   • Có thể thu hồi quyền
   • Lưu lịch sử chia sẻ

🔗 API: POST /api/documents/{id}/share
Permissions: VIEW, EDIT, DELETE, OWNER
```

#### RF-012: Chia Sẻ Công Khai

```
📌 Tính Năng: Tài liệu công khai
✅ Tiêu Chí Chấp Nhận:
   • Chuyển thành công khai
   • Tạo shareable link
   • Có thể tìm trong Explore
   • Người khác có thể xem

🔗 API: PUT /api/documents/{id}/visibility
```

---

### Module 3️⃣: Category Management (Quản Lý Danh Mục)

#### RF-013: Tạo Danh Mục

```
📌 Tính Năng: Tạo danh mục mới
✅ Tiêu Chí Chấp Nhận:
   • Nhập tên, mô tả
   • Danh mục độc nhất
   • Lưu metadata
   • Ghi lại người tạo

🔗 API: POST /api/categories
```

#### RF-014: Quản Lý Danh Mục

```
📌 Tính Năng: CRUD danh mục
✅ Tiêu Chí Chấp Nhận:
   • Xem danh sách danh mục
   • Cập nhật thông tin
   • Xóa danh mục rỗng
   • Gán tài liệu vào danh mục

🔗 API:
   GET /api/categories
   PUT /api/categories/{id}
   DELETE /api/categories/{id}
```

---

### Module 4️⃣: User Management (Quản Lý Người Dùng)

#### RF-015: Quản Lý Người Dùng

```
📌 Tính Năng: Quản lý user (Admin only)
✅ Tiêu Chí Chấp Nhận:
   • Xem danh sách người dùng
   • Xem chi tiết profile
   • Tạo người dùng mới
   • Cập nhật thông tin
   • Xóa người dùng
   • Gán vai trò

🔗 API:
   GET /api/users
   POST /api/users
   GET /api/users/{id}
   PUT /api/users/{id}
   DELETE /api/users/{id}
   PUT /api/users/{id}/role
```

#### RF-016: Quản Lý Hồ Sơ Cá Nhân

```
📌 Tính Năng: Người dùng quản lý hồ sơ
✅ Tiêu Chí Chấp Nhận:
   • Xem thông tin cá nhân
   • Cập nhật thông tin
   • Thay đổi mật khẩu
   • Xem tài liệu của mình
   • Xem thống kê cá nhân

🔗 API:
   GET /api/profile
   PUT /api/profile
   PUT /api/profile/password
```

---

### Module 5️⃣: Organization Management (Quản Lý Tổ Chức)

#### RF-017: Quản Lý Tổ Chức

```
📌 Tính Năng: Quản lý tổ chức
✅ Tiêu Chí Chấp Nhận:
   • Tạo tổ chức mới
   • Xem danh sách tổ chức
   • Xem chi tiết
   • Cập nhật thông tin
   • Xóa tổ chức

🔗 API:
   POST /api/organizations
   GET /api/organizations
   GET /api/organizations/{id}
   PUT /api/organizations/{id}
   DELETE /api/organizations/{id}
```

#### RF-018: Quản Lý Thành Viên Tổ Chức

```
📌 Tính Năng: Quản lý thành viên
✅ Tiêu Chí Chấp Nhận:
   • Thêm thành viên
   • Xóa thành viên
   • Gán vai trò (Admin, Member)
   • Xem danh sách thành viên

🔗 API:
   POST /api/organizations/{id}/members
   DELETE /api/organizations/{id}/members/{userId}
```

---

### Module 6️⃣: Notification System (Hệ Thống Thông Báo)

#### RF-019: Quản Lý Thông Báo

```
📌 Tính Năng: Hệ thống thông báo
✅ Tiêu Chí Chấp Nhận:
   • Xem danh sách thông báo
   • Xem thông báo chưa đọc
   • Đánh dấu đã đọc
   • Xóa thông báo
   • Real-time notifications (WebSocket)

Loại thông báo:
   • DOCUMENT_SHARED: Tài liệu được chia sẻ
   • DOCUMENT_UPDATED: Tài liệu được cập nhật
   • USER_ADDED: Người dùng được thêm
   • SYSTEM_ALERT: Cảnh báo hệ thống

🔗 API:
   GET /api/notifications
   PUT /api/notifications/{id}/read
   DELETE /api/notifications/{id}
```

---

### Module 7️⃣: Audit Logging (Nhật Ký Kiểm Toán)

#### RF-020: Audit Logging

```
📌 Tính Năng: Ghi lại tất cả hoạt động
✅ Tiêu Chí Chấp Nhận:
   • Ghi lại tất cả hành động
   • Lưu user, action, entity, timestamp
   • Xem audit logs (Admin only)
   • Xem lịch sử tài liệu
   • Export audit reports

Hành động được ghi:
   • CREATE, READ, UPDATE, DELETE
   • SHARE, DOWNLOAD, UPLOAD
   • LOGIN, LOGOUT

🔗 API:
   GET /api/audit-logs
   GET /api/documents/{id}/history
```

---

### Module 8️⃣: Explore (Duyệt Tài Liệu Công Khai)

#### RF-021: Explore

```
📌 Tính Năng: Duyệt tài liệu công khai
✅ Tiêu Chí Chấp Nhận:
   • Xem tài liệu được chia sẻ công khai
   • Tìm kiếm
   • Lọc theo thẻ, tác giả
   • Xem chi tiết
   • Tải xuống (nếu có quyền)

🔗 API: GET /api/explore
```

---

### Module 9️⃣: Admin Dashboard

#### RF-022: Admin Dashboard

```
📌 Tính Năng: Bảng điều khiển admin
✅ Tiêu Chí Chấp Nhận:
   • Thống kê hệ thống (users, documents, storage)
   • Quản lý tất cả tài liệu
   • Xem audit logs
   • Quản lý tổ chức
   • Quản lý người dùng

🔗 API: GET /api/admin/statistics
```

---

## ⚙️ Yêu Cầu Phi Chức Năng

### 1️⃣ Hiệu Năng (Performance)

```
🚀 Performance Requirements:

Metric                          Target
──────────────────────────────────────────
API Response Time               < 200ms (95th percentile)
Page Load Time                  < 2 seconds
Database Query Time             < 100ms
Search Query Time               < 500ms
File Upload Speed               > 1MB/s
Concurrent Users Support        ≥ 1,000
Throughput                      ≥ 100 req/sec

Optimization Strategies:
  ✓ Database indexing
  ✓ Redis caching
  ✓ CDN for static assets
  ✓ API pagination
  ✓ Lazy loading
  ✓ Gzip compression
```

### 2️⃣ Bảo Mật (Security)

```
🔒 Security Requirements:

Requirement                     Implementation
──────────────────────────────────────────
Authentication                 JWT Token (24h expiry)
Password Encryption             BCrypt (10+ rounds)
Transport Security              HTTPS/TLS 1.2+
Authorization                  Role-based (RBAC)
SQL Injection Prevention         Parameterized Queries
XSS Protection                  Input Sanitization, CSP
CSRF Protection                 CSRF Token
Rate Limiting                   1000 req/hour (user)
File Upload Security            Type checking, size limit
Session Management              Secure cookie flags
API Key Security                API key rotation

Standards:
  ✓ OWASP Top 10
  ✓ NIST Cybersecurity Framework
  ✓ PCI DSS (if handling payments)
```

### 3️⃣ Khả Dụng (Availability)

```
📊 Availability Requirements:

Target Uptime                   99.9%
Maximum Acceptable Downtime     8.64 hours/month
SLA                             99.9%
Backup Strategy                 Daily snapshots (30-day retention)
Backup Recovery Time (RTO)      4 hours
Backup Recovery Point (RPO)     1 hour
Health Check Interval           Every 60 seconds
Auto-failover                   Yes
```

### 4️⃣ Khả Mở Rộng (Scalability)

```
📈 Scalability Requirements:

Component                       Scaling Strategy
──────────────────────────────────────────
API Servers                     Horizontal (load balanced)
Database                        Read replicas, sharding
Cache Layer                     Redis cluster
File Storage                    Cloud object storage (S3)
Message Queue                   RabbitMQ / Kafka (for async)

Capacity Planning:
  • Year 1: 1,000 users, 100K documents
  • Year 2: 10,000 users, 1M documents
  • Year 3: 100,000 users, 10M documents
```

### 5️⃣ Khả Bảo Trì (Maintainability)

```
🔧 Maintainability Requirements:

Metric                          Target
──────────────────────────────────────────
Code Coverage                   > 80%
Cyclomatic Complexity           < 10 per method
Code Duplication                < 5%
Technical Debt                  Minimal
Documentation                   100% of APIs
Log Level                       Debug/Info/Warn/Error

Tools & Practices:
  ✓ SonarQube analysis
  ✓ Spotbugs static analysis
  ✓ JUnit 5 + Mockito
  ✓ Javadoc for all public APIs
  ✓ Git branching strategy
  ✓ Code review process
```

### 6️⃣ Tương Thích (Compatibility)

```
🌐 Compatibility Requirements:

Browser Support:
  ✓ Chrome (latest 2 versions)
  ✓ Firefox (latest 2 versions)
  ✓ Safari (latest 2 versions)
  ✓ Edge (latest 2 versions)

Device Support:
  ✓ Desktop (1920x1080 minimum)
  ✓ Tablet (768x1024)
  ✓ Mobile (320x568)
  ✓ Responsive Design

Database:
  ✓ H2 (Development)
  ✓ PostgreSQL 12+
  ✓ MySQL 8+

Java Version:
  ✓ Java 21+
```

### 7️⃣ Tính Hợp Pháp (Compliance)

```
⚖️ Compliance Requirements:

Regulation                      Implementation
──────────────────────────────────────────
GDPR                            Data retention, right to delete
Data Privacy                    End-to-end encryption option
Audit Trail                     2-year log retention
Accessibility                   WCAG 2.1 AA compliance
Data Residency                  Region-specific storage
```

---

## 🛠️ Tech Stack

### Backend Architecture

```
┌─────────────────────────────────────────────────┐
│          API Gateway / Load Balancer             │
├─────────────────────────────────────────────────┤
│          Spring Boot REST API (Java 21)         │
│                                                  │
│  ┌──────────────────────────────────────────┐  │
│  │  Controllers (REST Endpoints)             │  │
│  │  • AuthController                         │  │
│  │  • DocumentController                     │  │
│  │  • UserController                         │  │
│  │  • OrganizationController                 │  │
│  │  • CategoryController                     │  │
│  │  • NotificationController                 │  │
│  │  • AuditLogController                     │  │
│  └──────────────────────────────────────────┘  │
│                        ↓                        │
│  ┌──────────────────────────────────────────┐  │
│  │  Service Layer (Business Logic)          │  │
│  │  • AuthService                           │  │
│  │  • DocumentService                       │  │
│  │  • UserService                           │  │
│  │  • OrganizationService                   │  │
│  │  • CategoryService                       │  │
│  │  • NotificationService                   │  │
│  │  • AuditLogService                       │  │
│  └──────────────────────────────────────────┘  │
│                        ↓                        │
│  ┌──────────────────────────────────────────┐  │
│  │  Data Access Layer (Repositories/JPA)    │  │
│  │  • UserRepository                        │  │
│  │  • DocumentRepository                    │  │
│  │  • OrganizationRepository                │  │
│  │  • CategoryRepository                    │  │
│  │  • NotificationRepository                │  │
│  │  • AuditLogRepository                    │  │
│  └──────────────────────────────────────────┘  │
├─────────────────────────────────────────────────┤
│  Cache Layer (Redis)                            │
├─────────────────────────────────────────────────┤
│  Database (PostgreSQL / MySQL / H2)             │
└─────────────────────────────────────────────────┘
```

### Dependencies

**Backend:**

```xml
• Spring Boot 4.0.5
• Spring Data JPA
• Spring Security
• Spring Web
• Lombok
• JUnit 5
• Mockito
• SLF4J + Logback
• Jackson (JSON)
• Validation (Javax)
• JWT (jjwt)
```

**Frontend:**

```json
• React 19
• TypeScript 6.0
• React Router DOM 7.14
• Axios 1.15
• Vite 8.0
• Lucide React (Icons)
• ESLint
```

**Database:**

- H2 (Development)
- PostgreSQL 12+ (Production)
- MySQL 8+ (Alternative)

**Tools:**

- Maven (Build & Dependency Management)
- Vite (Frontend Build)
- Git (Version Control)
- Docker (Containerization)

---

## 📚 API Documentation

### Base URL

```
Development:  http://localhost:8080
Production:   https://api-ltnc.thaily.id.vn
```

### Authentication

```
All endpoints (except /api/auth/* and /api/explore) require JWT token:

Header: Authorization: Bearer {token}
Token Expiration: 24 hours
```

### Response Format

```json
{
  "success": true,
  "message": "Operation successful",
  "data": {},
  "error": null,
  "timestamp": "2024-04-18T10:30:00Z"
}
```

### Core Endpoints Summary

#### 🔐 Auth Endpoints

```
POST   /api/auth/register          - Register new user
POST   /api/auth/login             - Login user
POST   /api/auth/logout            - Logout user
POST   /api/auth/refresh           - Refresh token
POST   /api/auth/forgot-password   - Reset password
```

#### 📄 Document Endpoints

```
GET    /api/documents              - List documents
POST   /api/documents              - Create document
GET    /api/documents/{id}         - Get document details
PUT    /api/documents/{id}         - Update document
DELETE /api/documents/{id}         - Delete document
GET    /api/documents/{id}/download - Download file
POST   /api/documents/{id}/share   - Share document
PUT    /api/documents/{id}/visibility - Change visibility
GET    /api/documents/{id}/history - View history
```

#### 👥 User Endpoints

```
GET    /api/users                  - List users (admin)
POST   /api/users                  - Create user (admin)
GET    /api/users/{id}             - Get user details
PUT    /api/users/{id}             - Update user
DELETE /api/users/{id}             - Delete user (admin)
PUT    /api/users/{id}/role        - Assign role (admin)
GET    /api/profile                - Get current user profile
PUT    /api/profile                - Update profile
PUT    /api/profile/password       - Change password
```

#### 🏢 Organization Endpoints

```
GET    /api/organizations          - List organizations
POST   /api/organizations          - Create organization
GET    /api/organizations/{id}     - Get organization
PUT    /api/organizations/{id}     - Update organization
DELETE /api/organizations/{id}     - Delete organization (admin)
POST   /api/organizations/{id}/members    - Add member
DELETE /api/organizations/{id}/members/{uid} - Remove member
```

#### 🏷️ Category Endpoints

```
GET    /api/categories             - List categories
POST   /api/categories             - Create category
GET    /api/categories/{id}        - Get category
PUT    /api/categories/{id}        - Update category
DELETE /api/categories/{id}        - Delete category
```

#### 🔔 Notification Endpoints

```
GET    /api/notifications          - List notifications
GET    /api/notifications/unread   - Count unread
PUT    /api/notifications/{id}/read - Mark as read
DELETE /api/notifications/{id}     - Delete notification
DELETE /api/notifications/all      - Delete all
```

#### 📊 Audit Log Endpoints

```
GET    /api/audit-logs             - View audit logs (admin)
GET    /api/documents/{id}/history - View document history
```

#### 🔍 Explore Endpoints

```
GET    /api/explore                - Browse public documents
GET    /api/explore/{id}           - Get public document details
```

#### 👨‍💼 Admin Endpoints

```
GET    /api/admin/statistics       - System statistics
GET    /api/admin/documents        - All documents
GET    /api/admin/users            - All users
```

### Example Request/Response

#### Login

```bash
POST /api/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}

Response (200):
{
  "success": true,
  "message": "Login successful",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "type": "Bearer",
    "id": "user-123",
    "email": "user@example.com",
    "fullName": "John Doe",
    "role": "USER"
  },
  "timestamp": "2024-04-18T10:30:00Z"
}
```

#### Upload Document

```bash
POST /api/documents
Authorization: Bearer {token}
Content-Type: multipart/form-data

name: "My Document"
description: "Document description"
categoryId: "cat-1"
file: @document.pdf

Response (201):
{
  "success": true,
  "data": {
    "id": "doc-456",
    "name": "My Document",
    "fileName": "document.pdf",
    "fileSize": 2048576,
    "uploadedBy": "user-123",
    "uploadedAt": "2024-04-18T10:30:00Z"
  }
}
```

---

## 🗺️ Roadmap

### 🔴 Phase 1: MVP (Current - Apr 2026)

- ✅ Authentication (Register/Login/Logout)
- ✅ Basic Document Management (CRUD)
- ✅ User Management
- ✅ Category Management
- ✅ Document Sharing (Basic)
- ✅ Notification System
- ✅ Audit Logging
- ✅ User Profile Management
- ✅ Admin Dashboard (Basic)

### 🟡 Phase 2: Enhancement (May-Jun 2026)

- [ ] Full-text Search (Elasticsearch)
- [ ] Advanced Permissions (Granular ACL)
- [ ] Document Versioning
- [ ] Document Preview (PDF, Images, Office)
- [ ] Batch Operations (Bulk upload, delete)
- [ ] Export/Import Documents
- [ ] Advanced Analytics
- [ ] Email Notifications
- [ ] Comments & Annotations
- [ ] Share Expiry & Passwords

### 🟠 Phase 3: Integration (Jul-Aug 2026)

- [ ] OAuth2 / SAML Authentication
- [ ] Webhook Support
- [ ] API Client SDKs (Python, JavaScript)
- [ ] Mobile App (iOS/Android)
- [ ] Desktop Client (Electron)
- [ ] Third-party Integrations
- [ ] SSO (Single Sign-On)
- [ ] Two-Factor Authentication (2FA)

### 🟢 Phase 4: Enterprise (Sep-Dec 2026)

- [ ] DLP (Data Loss Prevention)
- [ ] Advanced Encryption (End-to-End)
- [ ] Compliance Reporting
- [ ] Multi-tenancy
- [ ] Custom Workflows
- [ ] Integration with Office 365/Google Workspace
- [ ] Advanced Audit & Compliance
- [ ] AI-powered Features (Auto-tagging, Recommendations)

---

## 📊 Database Schema (Overview)

```sql
-- Core Tables
Users
  ├── id (PK)
  ├── email (UNIQUE)
  ├── password (hashed)
  ├── fullName
  ├── phone
  ├── role (USER, ADMIN, ORG_ADMIN)
  ├── organization_id (FK)
  ├── createdAt
  └── lastLogin

Documents
  ├── id (PK)
  ├── name
  ├── description
  ├── fileName
  ├── fileSize
  ├── fileType
  ├── uploadedBy_id (FK to Users)
  ├── organization_id (FK)
  ├── category_id (FK)
  ├── isPublic
  ├── viewCount
  ├── downloadCount
  ├── createdAt
  └── updatedAt

DocumentShares
  ├── id (PK)
  ├── document_id (FK)
  ├── sharedWith_id (FK to Users)
  ├── permission (VIEW, EDIT, DELETE)
  ├── sharedAt
  └── expiresAt

Categories
  ├── id (PK)
  ├── name (UNIQUE per org)
  ├── description
  ├── organization_id (FK)
  ├── createdBy_id (FK)
  └── createdAt

Organizations
  ├── id (PK)
  ├── name
  ├── description
  ├── email
  ├── phone
  ├── createdBy_id (FK)
  ├── createdAt
  └── updatedAt

Notifications
  ├── id (PK)
  ├── recipient_id (FK to Users)
  ├── type (DOCUMENT_SHARED, etc)
  ├── title
  ├── message
  ├── relatedDocument_id (FK)
  ├── relatedUser_id (FK)
  ├── isRead
  └── createdAt

AuditLogs
  ├── id (PK)
  ├── userId (FK)
  ├── action (CREATE, UPDATE, DELETE, etc)
  ├── entityType (DOCUMENT, USER, etc)
  ├── entityId
  ├── entityName
  ├── details
  ├── timestamp
  └── ipAddress
```

---

## 🚀 Getting Started

### Backend Setup

```bash
# Clone repository
git clone <repo-url>
cd DM_BE

# Build with Maven
mvn clean install

# Run application
mvn spring-boot:run

# API will be available at http://localhost:8080
```

### Frontend Setup

```bash
# Navigate to frontend
cd DM_FE_1/DM_FE

# Install dependencies
npm install

# Start development server
npm run dev

# Frontend will be available at http://localhost:5173
```

### Database Setup

```bash
# For development (H2 - embedded)
# No setup needed, automatic

# For production (PostgreSQL)
createdb document_management
psql document_management < schema.sql
```

---

## 📝 Key Metrics & KPIs

```
Performance Metrics:
  • API Response Time: < 200ms
  • Page Load Time: < 2s
  • Uptime: 99.9%
  • Database Performance: < 100ms

User Metrics:
  • User Engagement: > 70%
  • Session Duration: > 10 mins
  • Feature Adoption: > 80%
  • User Satisfaction: > 4.5/5

System Metrics:
  • Error Rate: < 0.1%
  • Cache Hit Ratio: > 80%
  • CPU Usage: < 70%
  • Memory Usage: < 80%
  • Disk Usage: < 85%
```

---

## 🤝 Contributing

See CONTRIBUTING.md for guidelines.

## 📄 License

MIT License - See LICENSE file

## 📧 Contact & Support

- **Issues:** GitHub Issues
- **Discussions:** GitHub Discussions
- **Email:** support@example.com
- **Documentation:** https://docs.example.com

---

**Last Updated:** April 18, 2026  
**Maintained by:** Development Team  
**Status:** 🔄 In Active Development
