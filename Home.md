# SPECIFICATION TÀI LIỆU YÊU CẦU (SRS)

## HỆ THỐNG QUẢN LÝ TÀI LIỆU - DOCUMENT MANAGEMENT

**Phiên bản:** 1.0  
**Ngày cập nhật:** Tháng 4 năm 2026  
**Trạng thái:** Trong Phát Triển (In Development)

---

## MỤC LỤC

1. [Giới Thiệu](#giới-thiệu)
2. [Mục Tiêu Dự Án](#mục-tiêu-dự-án)
3. [Các Bên Liên Quan](#các-bên-liên-quan)
4. [Mô Tả Tổng Quát Sản Phẩm](#mô-tả-tổng-quát-sản-phẩm)
5. [Yêu Cầu Chức Năng](#yêu-cầu-chức-năng)
6. [Yêu Cầu Phi Chức Năng](#yêu-cầu-phi-chức-năng)
7. [Tài Liệu API](#tài-liệu-api)
8. [Giả Định và Ràng Buộc](#giả-định-và-ràng-buộc)

---

## 1. GIỚI THIỆU

### 1.1 Mục Đích Tài Liệu

Tài liệu này cung cấp đặc tả chi tiết cho hệ thống **Document Management (The Archive)** - một nền tảng quản lý tài liệu toàn diện cho phép người dùng lưu trữ, sắp xếp, chia sẻ và quản lý các tài liệu an toàn.

### 1.2 Phạm Vi Hệ Thống

Hệ thống bao gồm:

- **Backend:** API REST xây dựng bằng Spring Boot 4.0.5, Java 21
- **Frontend:** Web application sử dụng React 19, TypeScript, Vite
- **Database:** H2 (phát triển), có thể mở rộng với PostgreSQL/MySQL
- **Authentication:** Token-based (JWT)

### 1.3 Tài Liệu Tham Khảo

- Spring Boot Documentation: https://spring.io/projects/spring-boot
- React Documentation: https://react.dev
- REST API Best Practices

---

## 2. MỤC TIÊU DỰ ÁN

### 2.1 Mục Tiêu Chính

1. **Tạo nền tảng quản lý tài liệu tập trung:** Cho phép người dùng lưu trữ và quản lý tài liệu từ một điểm truy cập duy nhất
2. **Tăng cường bảo mật:** Đảm bảo quyền truy cập được kiểm soát và giám sát
3. **Cải thiện cộng tác:** Cho phép người dùng chia sẻ và cộng tác trên tài liệu
4. **Theo dõi và kiểm toán:** Ghi lại tất cả các hoạt động với tài liệu
5. **Tăng hiệu suất làm việc:** Giảm thời gian tìm kiếm và truy cập tài liệu

### 2.2 Mục Tiêu Phụ

- Cung cấp giao diện người dùng trực quan
- Hỗ trợ tìm kiếm nâng cao
- Tích hợp với hệ thống tổ chức hiện có
- Đảm bảo khả năng mở rộng cho tương lai

---

## 3. CÁC BÊN LIÊN QUAN

### 3.1 Người Dùng Cuối (End Users)

| Vai Trò                                   | Mô Tả                                                                      | Nhiệm Vụ Chính                                           |
| ----------------------------------------- | -------------------------------------------------------------------------- | -------------------------------------------------------- |
| **Người Dùng Thường (Regular User)**      | Các nhân viên hoặc cá nhân sử dụng hệ thống để lưu trữ và quản lý tài liệu | Tải lên, tải xuống, xem, tìm kiếm tài liệu               |
| **Quản Trị Tổ Chức (Organization Admin)** | Quản trị viên cấp tổ chức                                                  | Quản lý người dùng, thẻ, quyền truy cập tài liệu         |
| **Quản Trị Viên Hệ Thống (System Admin)** | Quản trị viên toàn hệ thống                                                | Quản lý tổ chức, người dùng, cấu hình hệ thống, giám sát |
| **Người Dùng Khách (Guest User)**         | Người dùng có quyền chỉ xem                                                | Xem tài liệu được chia sẻ công khai                      |

### 3.2 Các Bên Khác

- **Nhóm Phát Triển:** Xây dựng và duy trì hệ thống
- **Nhóm QA:** Kiểm tra và đảm bảo chất lượng
- **Quản Lý Dự Án:** Giám sát tiến độ dự án
- **Nhóm Bảo Mật:** Đảm bảo bảo mật hệ thống

---

## 4. MÔ TẢ TỔNG QUÁT SẢN PHẨM

### 4.1 Tính Năng Chính

Hệ thống Document Management cung cấp một giải pháp hoàn chỉnh cho quản lý tài liệu với các tính năng:

#### 4.1.1 Quản Lý Xác Thực (Authentication Management)

- Đăng ký tài khoản người dùng mới
- Đăng nhập với email và mật khẩu
- Quên mật khẩu (nếu hỗ trợ)
- Quản lý token JWT
- Đăng xuất an toàn

#### 4.1.2 Quản Lý Tài Liệu (Document Management)

- **Tạo/Tải lên:** Tải lên tài liệu mới lên hệ thống
- **Xem:** Xem chi tiết tài liệu và nội dung
- **Cập nhật:** Chỉnh sửa thông tin tài liệu (tên, mô tả, thẻ)
- **Xóa:** Xóa tài liệu khỏi hệ thống
- **Tìm kiếm:** Tìm kiếm tài liệu theo tên, mô tả, hoặc thẻ
- **Lọc:** Lọc tài liệu theo thẻ, ngày, người dùng, tổ chức
- **Sắp xếp:** Sắp xếp theo ngày tạo, cập nhật, tên, kích thước

#### 4.1.3 Quản Lý Tài Liệu Công Khai (Explore)

- Duyệt tài liệu được chia sẻ công khai
- Xem tài liệu từ những người dùng khác
- Tìm kiếm tài liệu trong kho chung

#### 4.1.4 Quản Lý Thẻ/Danh Mục (Categories/Tags Management)

- Tạo thẻ mới cho tài liệu
- Phân loại tài liệu bằng thẻ
- Quản lý danh mục tài liệu
- Xóa thẻ không sử dụng

#### 4.1.5 Quản Lý Quyền Truy Cập (Access Control)

- Chia sẻ tài liệu với người dùng khác
- Cấp quyền (Xem, Chỉnh sửa, Xóa)
- Quản lý danh sách người dùng được chia sẻ
- Thu hồi quyền truy cập
- Chia sẻ công khai

#### 4.1.6 Quản Lý Người Dùng (User Management)

- Xem danh sách người dùng
- Xem thông tin chi tiết người dùng
- Tạo người dùng mới
- Cập nhật thông tin người dùng
- Xóa người dùng
- Gán vai trò cho người dùng

#### 4.1.7 Quản Lý Tổ Chức (Organization Management)

- Tạo tổ chức mới
- Xem danh sách tổ chức
- Xem chi tiết tổ chức
- Cập nhật thông tin tổ chức
- Xóa tổ chức
- Quản lý thành viên tổ chức

#### 4.1.8 Quản Lý Thông Báo (Notification Management)

- Nhận thông báo về chia sẻ tài liệu
- Nhận thông báo về hoạt động hệ thống
- Xem lịch sử thông báo
- Đánh dấu thông báo đã đọc
- Xóa thông báo

#### 4.1.9 Nhật Ký Kiểm Toán (Audit Logs)

- Ghi lại tất cả các hoạt động người dùng
- Xem lịch sử chỉnh sửa tài liệu
- Theo dõi ai đã truy cập tài liệu nào
- Xem thời gian và chi tiết hoạt động
- Xuất báo cáo audit

#### 4.1.10 Hồ Sơ Người Dùng (User Profile)

- Xem thông tin hồ sơ cá nhân
- Cập nhật thông tin cá nhân
- Thay đổi mật khẩu
- Quản lý các tài liệu của bạn

#### 4.1.11 Bảng Điều Khiển Quản Trị (Admin Dashboard)

- Quản lý tất cả tài liệu hệ thống
- Xem thống kê sử dụng
- Quản lý người dùng
- Quản lý tổ chức
- Xem nhật ký kiểm toán

### 4.2 Kiến Trúc Hệ Thống

```
┌─────────────────────────────────────────────────────────────┐
│                     Frontend Layer                          │
│  (React 19 + TypeScript + Vite)                            │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │   Sign In    │  │  Sign Up     │  │  Layout/Nav      │  │
│  │   Component  │  │  Component   │  │                  │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │  Documents   │  │ Organizations│  │   Categories     │  │
│  │   Page       │  │    Page      │  │     Page         │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
│                                                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐  │
│  │    Users     │  │  Audit Logs  │  │  Notifications   │  │
│  │    Page      │  │    Page      │  │     Page         │  │
│  └──────────────┘  └──────────────┘  └──────────────────┘  │
└────────────────────────┬───────────────────────────────────┘
                         │ HTTP/REST
                    API Client (axios)
                    + JWT Authentication
                         │
┌────────────────────────┴───────────────────────────────────┐
│                    Backend Layer                           │
│  (Spring Boot 4.0.5 + Java 21)                            │
│                                                             │
│  ┌────────────────────────────────────────────────────┐   │
│  │              REST API Controllers                 │   │
│  │  - AuthController                                 │   │
│  │  - DocumentController                             │   │
│  │  - UserController                                 │   │
│  │  - OrganizationController                          │   │
│  │  - CategoryController                             │   │
│  │  - NotificationController                         │   │
│  │  - AuditLogController                             │   │
│  │  - ProxyController                                │   │
│  └────────────────────────────────────────────────────┘   │
│                         ▼                                   │
│  ┌────────────────────────────────────────────────────┐   │
│  │              Service Layer                        │   │
│  │  - AuthService                                    │   │
│  │  - DocumentService                                │   │
│  │  - UserService                                    │   │
│  │  - OrganizationService                             │   │
│  │  - CategoryService                                │   │
│  │  - NotificationService                            │   │
│  │  - AuditLogService                                │   │
│  └────────────────────────────────────────────────────┘   │
│                         ▼                                   │
│  ┌────────────────────────────────────────────────────┐   │
│  │              Data Access Layer (JPA)              │   │
│  │  - UserRepository                                 │   │
│  │  - DocumentRepository                             │   │
│  │  - OrganizationRepository                          │   │
│  │  - CategoryRepository                             │   │
│  │  - NotificationRepository                         │   │
│  │  - AuditLogRepository                             │   │
│  └────────────────────────────────────────────────────┘   │
│                         ▼                                   │
│  ┌────────────────────────────────────────────────────┐   │
│  │          Database (H2 / PostgreSQL)               │   │
│  │  - Users Table                                    │   │
│  │  - Documents Table                                │   │
│  │  - Organizations Table                             │   │
│  │  - Categories Table                               │   │
│  │  - Notifications Table                            │   │
│  │  - Audit Logs Table                               │   │
│  └────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────┘
```

---

## 5. YÊU CẦU CHỨC NĂNG

### 5.1 RF-001: Xác Thực và Đăng Nhập

#### RF-001.1 Đăng Nhập

**Tính Năng:** Xác thực người dùng  
**Mô Tả:** Người dùng có thể đăng nhập vào hệ thống bằng email và mật khẩu

**Tiêu Chí Chấp Nhận:**

- Người dùng cung cấp email và mật khẩu hợp lệ
- Hệ thống xác minh thông tin đăng nhập
- Nếu hợp lệ, trả về JWT token
- Lưu token vào localStorage
- Chuyển hướng đến dashboard
- Nếu không hợp lệ, hiển thị lỗi

**API Endpoint:**

```
POST /api/auth/login
Content-Type: application/json

{
  "email": "user@example.com",
  "password": "password123"
}

Response:
{
  "success": true,
  "message": "Login successful",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "type": "Bearer",
    "id": "user-id",
    "email": "user@example.com",
    "fullName": "User Name",
    "role": "USER"
  }
}
```

#### RF-001.2 Đăng Ký

**Tính Năng:** Tạo tài khoản người dùng mới  
**Mô Tả:** Người dùng mới có thể đăng ký tài khoản

**Tiêu Chí Chấp Nhận:**

- Form yêu cầu: email, mật khẩu, tên đầy đủ, số điện thoại
- Xác nhận mật khẩu
- Kiểm tra email chưa tồn tại
- Mật khẩu phải có độ dài tối thiểu 8 ký tự
- Tạo tài khoản mới
- Gửi thông báo hoặc yêu cầu xác nhận email (nếu cần)

**API Endpoint:**

```
POST /api/auth/register
Content-Type: application/json

{
  "email": "newuser@example.com",
  "password": "password123",
  "fullName": "New User",
  "phone": "+84912345678"
}

Response:
{
  "success": true,
  "message": "Registration successful",
  "data": {
    "token": "...",
    "type": "Bearer",
    "id": "user-id",
    "email": "newuser@example.com",
    "fullName": "New User",
    "role": "USER"
  }
}
```

#### RF-001.3 Đăng Xuất

**Tính Năng:** Kết thúc phiên làm việc  
**Mô Tả:** Người dùng có thể đăng xuất khỏi hệ thống

**Tiêu Chí Chấp Nhận:**

- Xóa token từ localStorage
- Xóa thông tin người dùng từ localStorage
- Chuyển hướng đến trang đăng nhập
- Phiên làm việc kết thúc

**API Endpoint:**

```
POST /api/auth/logout

Response:
{
  "success": true,
  "message": "Logout successful"
}
```

---

### 5.2 RF-002: Quản Lý Tài Liệu

#### RF-002.1 Tạo/Tải Lên Tài Liệu

**Tính Năng:** Tải lên tài liệu mới  
**Mô Tả:** Người dùng có thể tải lên tài liệu mới

**Tiêu Chí Chấp Nhận:**

- Chọn file từ thiết bị
- Nhập tên tài liệu
- Nhập mô tả (không bắt buộc)
- Chọn thẻ/danh mục
- Tải lên thành công
- Hiển thị thông báo thành công
- Tài liệu xuất hiện trong danh sách

**API Endpoint:**

```
POST /api/documents
Content-Type: multipart/form-data

Params:
- file: File
- name: string
- description: string (optional)
- categoryId: string (optional)
- tags: string[] (optional)

Response:
{
  "success": true,
  "message": "Document uploaded successfully",
  "data": {
    "id": "doc-id",
    "name": "Document Name",
    "description": "Description",
    "fileName": "filename.pdf",
    "fileSize": 1024000,
    "uploadedBy": "user-id",
    "uploadedAt": "2024-04-18T10:30:00Z",
    "categories": ["cat-1"],
    "tags": ["tag-1", "tag-2"]
  }
}
```

#### RF-002.2 Xem Danh Sách Tài Liệu

**Tính Năng:** Liệt kê tài liệu của người dùng  
**Mô Tả:** Hiển thị danh sách tài liệu với phân trang, lọc, tìm kiếm

**Tiêu Chí Chấp Nhận:**

- Hiển thị danh sách tài liệu của người dùng
- Hỗ trợ phân trang
- Hỗ trợ tìm kiếm theo tên, mô tả
- Hỗ trợ lọc theo thẻ, ngày
- Hỗ trợ sắp xếp theo tên, ngày, kích thước

**API Endpoint:**

```
GET /api/documents?page=0&size=10&search=keyword&tags=tag1,tag2&sort=createdAt,desc

Response:
{
  "success": true,
  "message": "Documents retrieved successfully",
  "data": {
    "content": [
      {
        "id": "doc-1",
        "name": "Document 1",
        "description": "Description",
        "fileName": "file.pdf",
        "fileSize": 1024000,
        "uploadedBy": "user-1",
        "uploadedAt": "2024-04-18T10:30:00Z",
        "updatedAt": "2024-04-18T11:00:00Z",
        "categories": [],
        "tags": ["tag-1"],
        "isPublic": false,
        "ownerId": "user-1"
      }
    ],
    "totalElements": 50,
    "totalPages": 5,
    "currentPage": 0,
    "pageSize": 10
  }
}
```

#### RF-002.3 Xem Chi Tiết Tài Liệu

**Tính Năng:** Hiển thị thông tin chi tiết tài liệu  
**Mô Tả:** Xem thông tin đầy đủ của một tài liệu

**Tiêu Chí Chấp Nhận:**

- Hiển thị tên, mô tả, tác giả
- Hiển thị kích thước, định dạng, ngày tải lên
- Hiển thị danh sách người chia sẻ
- Hiển thị nhật ký hoạt động
- Hiển thị thẻ và danh mục

**API Endpoint:**

```
GET /api/documents/{id}

Response:
{
  "success": true,
  "data": {
    "id": "doc-1",
    "name": "Document Name",
    "description": "Document Description",
    "fileName": "document.pdf",
    "fileSize": 1024000,
    "fileType": "application/pdf",
    "uploadedBy": "user-1",
    "uploadedAt": "2024-04-18T10:30:00Z",
    "updatedAt": "2024-04-18T11:00:00Z",
    "updatedBy": "user-1",
    "categories": ["cat-1"],
    "tags": ["tag-1", "tag-2"],
    "isPublic": false,
    "sharedWith": [
      {
        "userId": "user-2",
        "userName": "User 2",
        "permission": "VIEW",
        "sharedAt": "2024-04-18T10:45:00Z"
      }
    ],
    "viewCount": 5,
    "downloadCount": 2
  }
}
```

#### RF-002.4 Cập Nhật Tài Liệu

**Tính Năng:** Chỉnh sửa thông tin tài liệu  
**Mô Tả:** Cập nhật tên, mô tả, thẻ của tài liệu

**Tiêu Chí Chấp Nhận:**

- Cho phép cập nhật tên, mô tả
- Cho phép thêm/xóa thẻ
- Cho phép thay đổi danh mục
- Chỉ chủ sở hữu có thể cập nhật
- Ghi lại thời gian cập nhật

**API Endpoint:**

```
PUT /api/documents/{id}
Content-Type: application/json

{
  "name": "Updated Name",
  "description": "Updated Description",
  "categoryId": "cat-2",
  "tags": ["tag-3", "tag-4"]
}

Response:
{
  "success": true,
  "message": "Document updated successfully",
  "data": {
    "id": "doc-1",
    "name": "Updated Name",
    ...
  }
}
```

#### RF-002.5 Xóa Tài Liệu

**Tính Năng:** Xóa tài liệu khỏi hệ thống  
**Mô Tả:** Xóa tài liệu vĩnh viễn

**Tiêu Chí Chấp Nhận:**

- Chỉ chủ sở hữu hoặc admin có thể xóa
- Xác nhận trước khi xóa
- Xóa file vật lý
- Xóa từ database
- Ghi lại nhật ký xóa

**API Endpoint:**

```
DELETE /api/documents/{id}

Response:
{
  "success": true,
  "message": "Document deleted successfully"
}
```

#### RF-002.6 Tải Xuống Tài Liệu

**Tính Năng:** Tải xuống file tài liệu  
**Mô Tả:** Cho phép người dùng tải xuống file tài liệu

**Tiêu Chí Chấp Nhận:**

- Kiểm tra quyền truy cập
- Tải xuống file gốc
- Ghi lại hoạt động tải xuống
- Hiển thị tên file đúng

**API Endpoint:**

```
GET /api/documents/{id}/download

Response:
File download (binary)
```

#### RF-002.7 Chia Sẻ Tài Liệu

**Tính Năng:** Chia sẻ tài liệu với người dùng khác  
**Mô Tả:** Cho phép chủ sở hữu chia sẻ tài liệu

**Tiêu Chí Chấp Nhận:**

- Chọn người dùng để chia sẻ
- Chọn quyền truy cập (VIEW, EDIT, DELETE)
- Thêm người dùng vào danh sách chia sẻ
- Người dùng nhận được thông báo
- Có thể thu hồi quyền truy cập

**API Endpoint:**

```
POST /api/documents/{id}/share
Content-Type: application/json

{
  "userId": "user-2",
  "permission": "VIEW"
}

Response:
{
  "success": true,
  "message": "Document shared successfully"
}
```

#### RF-002.8 Chia Sẻ Công Khai

**Tính Năng:** Chia sẻ tài liệu công khai  
**Mô Tả:** Cho phép tài liệu được xem công khai

**Tiêu Chí Chấp Nhận:**

- Có thể chuyển tài liệu thành công khai
- Người dùng khác có thể tìm thấy trong mục Explore
- Có thể tạo link chia sẻ công khai

**API Endpoint:**

```
PUT /api/documents/{id}/visibility
Content-Type: application/json

{
  "isPublic": true
}

Response:
{
  "success": true,
  "message": "Document visibility updated"
}
```

---

### 5.3 RF-003: Quản Lý Danh Mục/Thẻ

#### RF-003.1 Tạo Danh Mục

**Tính Năng:** Tạo danh mục mới  
**Mô Tả:** Tạo danh mục để phân loại tài liệu

**API Endpoint:**

```
POST /api/categories
Content-Type: application/json

{
  "name": "Legal Documents",
  "description": "Legal and compliance documents"
}

Response:
{
  "success": true,
  "data": {
    "id": "cat-1",
    "name": "Legal Documents",
    "description": "Legal and compliance documents",
    "createdBy": "user-1",
    "createdAt": "2024-04-18T10:30:00Z"
  }
}
```

#### RF-003.2 Xem Danh Sách Danh Mục

**Tính Năng:** Liệt kê tất cả danh mục  
**API Endpoint:**

```
GET /api/categories

Response:
{
  "success": true,
  "data": [
    {
      "id": "cat-1",
      "name": "Legal Documents",
      "description": "...",
      "documentCount": 10,
      "createdAt": "2024-04-18T10:30:00Z"
    }
  ]
}
```

#### RF-003.3 Cập Nhật Danh Mục

**API Endpoint:**

```
PUT /api/categories/{id}
```

#### RF-003.4 Xóa Danh Mục

**API Endpoint:**

```
DELETE /api/categories/{id}
```

---

### 5.4 RF-004: Quản Lý Người Dùng

#### RF-004.1 Xem Danh Sách Người Dùng

**Tính Năng:** Liệt kê tất cả người dùng (Admin)  
**API Endpoint:**

```
GET /api/users?page=0&size=10&search=keyword

Response:
{
  "success": true,
  "data": {
    "content": [
      {
        "id": "user-1",
        "email": "user@example.com",
        "fullName": "User Name",
        "phone": "+84912345678",
        "role": "USER",
        "organization": "org-1",
        "createdAt": "2024-04-18T10:30:00Z",
        "lastLogin": "2024-04-18T14:00:00Z",
        "isActive": true
      }
    ],
    "totalElements": 100,
    "totalPages": 10,
    "currentPage": 0
  }
}
```

#### RF-004.2 Xem Chi Tiết Người Dùng

**API Endpoint:**

```
GET /api/users/{id}

Response:
{
  "success": true,
  "data": {
    "id": "user-1",
    "email": "user@example.com",
    "fullName": "User Name",
    "phone": "+84912345678",
    "role": "USER",
    "organization": "org-1",
    "createdAt": "2024-04-18T10:30:00Z",
    "lastLogin": "2024-04-18T14:00:00Z",
    "isActive": true,
    "documentCount": 15,
    "sharedDocuments": 5
  }
}
```

#### RF-004.3 Cập Nhật Thông Tin Người Dùng

**API Endpoint:**

```
PUT /api/users/{id}
Content-Type: application/json

{
  "fullName": "Updated Name",
  "phone": "+84987654321"
}
```

#### RF-004.4 Xóa Người Dùng

**API Endpoint:**

```
DELETE /api/users/{id}

Response:
{
  "success": true,
  "message": "User deleted successfully"
}
```

#### RF-004.5 Thay Đổi Mật Khẩu

**API Endpoint:**

```
PUT /api/users/{id}/password
Content-Type: application/json

{
  "currentPassword": "old_password",
  "newPassword": "new_password"
}
```

#### RF-004.6 Gán Vai Trò

**API Endpoint:**

```
PUT /api/users/{id}/role
Content-Type: application/json

{
  "role": "ADMIN"
}

Roles: USER, ADMIN, ORG_ADMIN
```

---

### 5.5 RF-005: Quản Lý Tổ Chức

#### RF-005.1 Tạo Tổ Chức

**API Endpoint:**

```
POST /api/organizations
Content-Type: application/json

{
  "name": "Company Name",
  "description": "Company Description",
  "email": "company@example.com",
  "phone": "+84912345678"
}
```

#### RF-005.2 Xem Danh Sách Tổ Chức

**API Endpoint:**

```
GET /api/organizations?page=0&size=10

Response:
{
  "success": true,
  "data": {
    "content": [
      {
        "id": "org-1",
        "name": "Organization Name",
        "description": "...",
        "email": "org@example.com",
        "phone": "+84912345678",
        "createdAt": "2024-04-18T10:30:00Z",
        "memberCount": 25,
        "documentCount": 150
      }
    ],
    "totalElements": 50,
    "totalPages": 5,
    "currentPage": 0
  }
}
```

#### RF-005.3 Xem Chi Tiết Tổ Chức

**API Endpoint:**

```
GET /api/organizations/{id}

Response:
{
  "success": true,
  "data": {
    "id": "org-1",
    "name": "Organization Name",
    "description": "...",
    "email": "org@example.com",
    "phone": "+84912345678",
    "createdAt": "2024-04-18T10:30:00Z",
    "createdBy": "user-1",
    "members": [
      {
        "userId": "user-1",
        "userName": "User Name",
        "email": "user@example.com",
        "role": "ADMIN",
        "joinedAt": "2024-04-18T10:30:00Z"
      }
    ],
    "memberCount": 25,
    "documentCount": 150
  }
}
```

#### RF-005.4 Cập Nhật Tổ Chức

**API Endpoint:**

```
PUT /api/organizations/{id}
Content-Type: application/json

{
  "name": "Updated Name",
  "description": "Updated Description",
  "email": "newemail@example.com"
}
```

#### RF-005.5 Xóa Tổ Chức

**API Endpoint:**

```
DELETE /api/organizations/{id}
```

#### RF-005.6 Quản Lý Thành Viên Tổ Chức

**Thêm Thành Viên:**

```
POST /api/organizations/{id}/members
Content-Type: application/json

{
  "userId": "user-2"
}
```

**Xóa Thành Viên:**

```
DELETE /api/organizations/{id}/members/{userId}
```

---

### 5.6 RF-006: Quản Lý Thông Báo

#### RF-006.1 Xem Danh Sách Thông Báo

**API Endpoint:**

```
GET /api/notifications?page=0&size=10

Response:
{
  "success": true,
  "data": {
    "content": [
      {
        "id": "notif-1",
        "type": "DOCUMENT_SHARED",
        "title": "Document Shared with You",
        "message": "User Name shared 'Document Name' with you",
        "relatedDocument": "doc-1",
        "relatedUser": "user-2",
        "isRead": false,
        "createdAt": "2024-04-18T10:30:00Z"
      }
    ],
    "totalElements": 25,
    "totalPages": 3,
    "currentPage": 0,
    "unreadCount": 5
  }
}
```

#### RF-006.2 Đánh Dấu Thông Báo Đã Đọc

**API Endpoint:**

```
PUT /api/notifications/{id}/read
```

#### RF-006.3 Xóa Thông Báo

**API Endpoint:**

```
DELETE /api/notifications/{id}
```

#### RF-006.4 Xóa Tất Cả Thông Báo

**API Endpoint:**

```
DELETE /api/notifications/all
```

---

### 5.7 RF-007: Nhật Ký Kiểm Toán

#### RF-007.1 Xem Nhật Ký Kiểm Toán

**API Endpoint:**

```
GET /api/audit-logs?page=0&size=10&action=CREATE&entityType=DOCUMENT

Response:
{
  "success": true,
  "data": {
    "content": [
      {
        "id": "log-1",
        "userId": "user-1",
        "userName": "User Name",
        "action": "CREATE",
        "entityType": "DOCUMENT",
        "entityId": "doc-1",
        "entityName": "Document Name",
        "details": "Document created",
        "timestamp": "2024-04-18T10:30:00Z",
        "ipAddress": "192.168.1.1"
      }
    ],
    "totalElements": 1000,
    "totalPages": 100,
    "currentPage": 0
  }
}
```

#### RF-007.2 Xem Lịch Sử Tài Liệu

**API Endpoint:**

```
GET /api/documents/{id}/history

Response:
{
  "success": true,
  "data": [
    {
      "timestamp": "2024-04-18T11:00:00Z",
      "action": "UPDATE",
      "changedBy": "user-1",
      "changes": {
        "name": {
          "oldValue": "Old Name",
          "newValue": "New Name"
        }
      }
    }
  ]
}
```

---

### 5.8 RF-008: Hồ Sơ Người Dùng

#### RF-008.1 Xem Hồ Sơ Cá Nhân

**API Endpoint:**

```
GET /api/profile

Response:
{
  "success": true,
  "data": {
    "id": "user-1",
    "email": "user@example.com",
    "fullName": "User Name",
    "phone": "+84912345678",
    "role": "USER",
    "organization": "org-1",
    "createdAt": "2024-04-18T10:30:00Z",
    "lastLogin": "2024-04-18T14:00:00Z",
    "statistics": {
      "totalDocuments": 15,
      "totalSharedDocuments": 5,
      "totalReceivedShares": 8
    }
  }
}
```

#### RF-008.2 Cập Nhật Hồ Sơ

**API Endpoint:**

```
PUT /api/profile
Content-Type: application/json

{
  "fullName": "Updated Name",
  "phone": "+84987654321"
}
```

---

### 5.9 RF-009: Duyệt Tài Liệu Công Khai (Explore)

#### RF-009.1 Xem Tài Liệu Công Khai

**API Endpoint:**

```
GET /api/explore?page=0&size=10&search=keyword&sort=createdAt,desc

Response:
{
  "success": true,
  "data": {
    "content": [
      {
        "id": "doc-1",
        "name": "Public Document",
        "description": "...",
        "uploadedBy": "user-1",
        "uploadedByName": "User Name",
        "uploadedAt": "2024-04-18T10:30:00Z",
        "viewCount": 50,
        "downloadCount": 20,
        "tags": ["tag-1", "tag-2"]
      }
    ],
    "totalElements": 500,
    "totalPages": 50,
    "currentPage": 0
  }
}
```

---

### 5.10 RF-010: Bảng Điều Khiển Quản Trị (Admin Dashboard)

#### RF-010.1 Xem Thống Kê Hệ Thống

**API Endpoint:**

```
GET /api/admin/statistics

Response:
{
  "success": true,
  "data": {
    "totalUsers": 150,
    "activeUsers": 120,
    "totalDocuments": 5000,
    "totalOrganizations": 25,
    "totalStorage": "500GB",
    "usedStorage": "350GB",
    "documentsLastMonth": 450,
    "usersLastMonth": 20
  }
}
```

#### RF-010.2 Quản Lý Tất Cả Tài Liệu

**API Endpoint:**

```
GET /api/admin/documents?page=0&size=10

Response:
{
  "success": true,
  "data": {
    "content": [
      {
        "id": "doc-1",
        "name": "Document Name",
        "owner": "user-1",
        "ownerName": "User Name",
        "organization": "org-1",
        "uploadedAt": "2024-04-18T10:30:00Z",
        "fileSize": 1024000,
        "isPublic": false
      }
    ]
  }
}
```

---

## 6. YÊU CẦU PHI CHỨC NĂNG

### 6.1 Hiệu Năng (Performance)

| Yêu Cầu                    | Tiêu Chí                                  |
| -------------------------- | ----------------------------------------- |
| **Thời gian phản hồi API** | < 200ms cho 95% các yêu cầu               |
| **Tải trang**              | < 2 giây cho trang chính                  |
| **Phân trang**             | Hỗ trợ tối thiểu 10,000 bản ghi           |
| **Đồng thời**              | Hỗ trợ ít nhất 1,000 người dùng đồng thời |
| **Tối ưu hóa**             | Sử dụng cache (Redis), indexing database  |

### 6.2 Bảo Mật (Security)

| Yêu Cầu             | Tiêu Chí                          |
| ------------------- | --------------------------------- |
| **Xác thực**        | JWT token-based authentication    |
| **Mã hóa mật khẩu** | BCrypt với salt tối thiểu 10 vòng |
| **HTTPS**           | Tất cả giao tiếp phải qua HTTPS   |
| **CORS**            | Cấu hình CORS chặt chẽ            |
| **SQL Injection**   | Sử dụng parameterized queries     |
| **XSS Protection**  | Sanitize input, CSP headers       |
| **Rate Limiting**   | Giới hạn yêu cầu từ IP/user       |
| **Audit Logging**   | Ghi lại tất cả hoạt động nhạy cảm |
| **File Upload**     | Kiểm tra loại file, kích thước    |

### 6.3 Khả Dụng (Availability)

| Yêu Cầu               | Tiêu Chí                            |
| --------------------- | ----------------------------------- |
| **Uptime**            | 99.9% uptime (9 giờ downtime/tháng) |
| **Backup**            | Sao lưu hàng ngày, keep 30 ngày     |
| **Disaster Recovery** | RTO < 4 giờ, RPO < 1 giờ            |
| **Health Monitoring** | Giám sát 24/7                       |

### 6.4 Khả Mở Rộng (Scalability)

| Yêu Cầu              | Tiêu Chí                                   |
| -------------------- | ------------------------------------------ |
| **Database Scaling** | Hỗ trợ horizontal scaling                  |
| **API Scaling**      | Stateless API cho dễ scaling               |
| **Storage**          | Hỗ trợ lưu trữ trên cloud (S3, Azure Blob) |
| **Caching**          | Redis cho cache layer                      |

### 6.5 Khả Bảo Trì (Maintainability)

| Yêu Cầu                | Tiêu Chí                             |
| ---------------------- | ------------------------------------ |
| **Code Quality**       | SonarQube score > 80%                |
| **Unit Test Coverage** | > 80% coverage                       |
| **Documentation**      | Javadoc, API documentation           |
| **Logging**            | Structured logging (SLF4J + Logback) |

### 6.6 Khả Tương Thích (Compatibility)

| Yêu Cầu         | Tiêu Chí                                             |
| --------------- | ---------------------------------------------------- |
| **Trình duyệt** | Chrome, Firefox, Safari, Edge (2 phiên bản gần nhất) |
| **Thiết bị**    | Desktop, Tablet, Mobile                              |
| **Database**    | H2, PostgreSQL, MySQL                                |

### 6.7 Tính Hợp Pháp (Compliance)

| Yêu Cầu          | Tiêu Chí                 |
| ---------------- | ------------------------ |
| **GDPR**         | Hỗ trợ quyền xóa dữ liệu |
| **Data Privacy** | Mã hóa dữ liệu nhạy cảm  |
| **Audit Trail**  | Giữ lịch sử thay đổi     |

---

## 7. TÀI LIỆU API

### 7.1 Thông Tin Chung API

**Base URL:** `https://api-ltnc.thaily.id.vn`  
**Version:** v1  
**Format Response:** JSON  
**Authentication:** Bearer Token (JWT)

### 7.2 Cấu Trúc Response

Tất cả API response tuân theo cấu trúc sau:

```json
{
  "success": boolean,
  "message": string,
  "data": object | null,
  "error": object | null (if failed),
  "timestamp": string (ISO 8601)
}
```

**Ví dụ Response Thành Công:**

```json
{
  "success": true,
  "message": "Operation successful",
  "data": {
    "id": "123",
    "name": "Example"
  },
  "error": null,
  "timestamp": "2024-04-18T10:30:00Z"
}
```

**Ví dụ Response Thất Bại:**

```json
{
  "success": false,
  "message": "Operation failed",
  "data": null,
  "error": {
    "code": "INVALID_INPUT",
    "description": "Email is invalid",
    "details": {
      "field": "email"
    }
  },
  "timestamp": "2024-04-18T10:30:00Z"
}
```

### 7.3 Mã Lỗi HTTP

| Mã  | Ý Nghĩa                                      |
| --- | -------------------------------------------- |
| 200 | OK - Thành công                              |
| 201 | Created - Tạo thành công                     |
| 204 | No Content - Không có dữ liệu                |
| 400 | Bad Request - Dữ liệu không hợp lệ           |
| 401 | Unauthorized - Không được xác thực           |
| 403 | Forbidden - Không có quyền                   |
| 404 | Not Found - Không tìm thấy                   |
| 409 | Conflict - Xung đột dữ liệu                  |
| 422 | Unprocessable Entity - Không thể xử lý       |
| 429 | Too Many Requests - Quá nhiều yêu cầu        |
| 500 | Internal Server Error - Lỗi server           |
| 503 | Service Unavailable - Dịch vụ không sẵn sàng |

### 7.4 Xác Thực (Authentication)

**Headers:**

```
Authorization: Bearer {token}
Content-Type: application/json
```

**Token Format:**

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiJ1c2VyLWlkIiwiaWF0IjoxNzEzNDEwMjAwLCJleHAiOjE3MTM0OTY2MDB9.signature
```

**Token Expiration:** 24 giờ

### 7.5 Danh Sách Endpoint Chi Tiết

#### Authentication Endpoints

| Method | Endpoint                    | Mô Tả             |
| ------ | --------------------------- | ----------------- |
| POST   | `/api/auth/register`        | Đăng ký tài khoản |
| POST   | `/api/auth/login`           | Đăng nhập         |
| POST   | `/api/auth/logout`          | Đăng xuất         |
| POST   | `/api/auth/refresh`         | Làm mới token     |
| POST   | `/api/auth/forgot-password` | Quên mật khẩu     |
| POST   | `/api/auth/reset-password`  | Đặt lại mật khẩu  |

#### Document Endpoints

| Method | Endpoint                         | Mô Tả              | Auth |
| ------ | -------------------------------- | ------------------ | ---- |
| GET    | `/api/documents`                 | Danh sách tài liệu | Yes  |
| POST   | `/api/documents`                 | Tạo tài liệu       | Yes  |
| GET    | `/api/documents/{id}`            | Chi tiết tài liệu  | Yes  |
| PUT    | `/api/documents/{id}`            | Cập nhật tài liệu  | Yes  |
| DELETE | `/api/documents/{id}`            | Xóa tài liệu       | Yes  |
| GET    | `/api/documents/{id}/download`   | Tải xuống          | Yes  |
| POST   | `/api/documents/{id}/share`      | Chia sẻ            | Yes  |
| PUT    | `/api/documents/{id}/visibility` | Thay đổi công khai | Yes  |
| GET    | `/api/documents/{id}/history`    | Lịch sử            | Yes  |

#### Category Endpoints

| Method | Endpoint               | Mô Tả              | Auth |
| ------ | ---------------------- | ------------------ | ---- |
| GET    | `/api/categories`      | Danh sách danh mục | Yes  |
| POST   | `/api/categories`      | Tạo danh mục       | Yes  |
| GET    | `/api/categories/{id}` | Chi tiết danh mục  | Yes  |
| PUT    | `/api/categories/{id}` | Cập nhật danh mục  | Yes  |
| DELETE | `/api/categories/{id}` | Xóa danh mục       | Yes  |

#### User Endpoints

| Method | Endpoint                   | Mô Tả                | Auth        |
| ------ | -------------------------- | -------------------- | ----------- |
| GET    | `/api/users`               | Danh sách người dùng | Yes (Admin) |
| POST   | `/api/users`               | Tạo người dùng       | Yes (Admin) |
| GET    | `/api/users/{id}`          | Chi tiết người dùng  | Yes         |
| PUT    | `/api/users/{id}`          | Cập nhật người dùng  | Yes         |
| DELETE | `/api/users/{id}`          | Xóa người dùng       | Yes (Admin) |
| PUT    | `/api/users/{id}/password` | Thay đổi mật khẩu    | Yes         |
| PUT    | `/api/users/{id}/role`     | Gán vai trò          | Yes (Admin) |
| GET    | `/api/profile`             | Hồ sơ cá nhân        | Yes         |
| PUT    | `/api/profile`             | Cập nhật hồ sơ       | Yes         |

#### Organization Endpoints

| Method | Endpoint                                   | Mô Tả             | Auth        |
| ------ | ------------------------------------------ | ----------------- | ----------- |
| GET    | `/api/organizations`                       | Danh sách tổ chức | Yes         |
| POST   | `/api/organizations`                       | Tạo tổ chức       | Yes         |
| GET    | `/api/organizations/{id}`                  | Chi tiết tổ chức  | Yes         |
| PUT    | `/api/organizations/{id}`                  | Cập nhật tổ chức  | Yes         |
| DELETE | `/api/organizations/{id}`                  | Xóa tổ chức       | Yes (Admin) |
| POST   | `/api/organizations/{id}/members`          | Thêm thành viên   | Yes         |
| DELETE | `/api/organizations/{id}/members/{userId}` | Xóa thành viên    | Yes         |

#### Notification Endpoints

| Method | Endpoint                       | Mô Tả               | Auth |
| ------ | ------------------------------ | ------------------- | ---- |
| GET    | `/api/notifications`           | Danh sách thông báo | Yes  |
| GET    | `/api/notifications/unread`    | Thông báo chưa đọc  | Yes  |
| PUT    | `/api/notifications/{id}/read` | Đánh dấu đã đọc     | Yes  |
| DELETE | `/api/notifications/{id}`      | Xóa thông báo       | Yes  |
| DELETE | `/api/notifications/all`       | Xóa tất cả          | Yes  |

#### Audit Log Endpoints

| Method | Endpoint                      | Mô Tả                | Auth        |
| ------ | ----------------------------- | -------------------- | ----------- |
| GET    | `/api/audit-logs`             | Danh sách audit logs | Yes (Admin) |
| GET    | `/api/documents/{id}/history` | Lịch sử tài liệu     | Yes         |

#### Explore Endpoints

| Method | Endpoint            | Mô Tả                       | Auth |
| ------ | ------------------- | --------------------------- | ---- |
| GET    | `/api/explore`      | Tài liệu công khai          | No   |
| GET    | `/api/explore/{id}` | Chi tiết tài liệu công khai | No   |

#### Admin Endpoints

| Method | Endpoint                | Mô Tả             | Auth        |
| ------ | ----------------------- | ----------------- | ----------- |
| GET    | `/api/admin/statistics` | Thống kê hệ thống | Yes (Admin) |
| GET    | `/api/admin/documents`  | Tất cả tài liệu   | Yes (Admin) |
| GET    | `/api/admin/users`      | Tất cả người dùng | Yes (Admin) |

### 7.6 Ví Dụ Request/Response Chi Tiết

#### Login API

**Request:**

```bash
curl -X POST https://api-ltnc.thaily.id.vn/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "password123"
  }'
```

**Response (200):**

```json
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
  "error": null,
  "timestamp": "2024-04-18T10:30:00Z"
}
```

#### Upload Document API

**Request:**

```bash
curl -X POST https://api-ltnc.thaily.id.vn/api/documents \
  -H "Authorization: Bearer {token}" \
  -F "file=@document.pdf" \
  -F "name=My Document" \
  -F "description=Document Description" \
  -F "categoryId=cat-1"
```

**Response (201):**

```json
{
  "success": true,
  "message": "Document uploaded successfully",
  "data": {
    "id": "doc-456",
    "name": "My Document",
    "description": "Document Description",
    "fileName": "document.pdf",
    "fileSize": 2048576,
    "uploadedBy": "user-123",
    "uploadedAt": "2024-04-18T10:30:00Z",
    "categories": ["cat-1"],
    "tags": [],
    "isPublic": false,
    "ownerId": "user-123"
  },
  "error": null,
  "timestamp": "2024-04-18T10:30:00Z"
}
```

#### Get Documents List API

**Request:**

```bash
curl -X GET "https://api-ltnc.thaily.id.vn/api/documents?page=0&size=10&search=contract&tags=legal,important" \
  -H "Authorization: Bearer {token}"
```

**Response (200):**

```json
{
  "success": true,
  "message": "Documents retrieved successfully",
  "data": {
    "content": [
      {
        "id": "doc-1",
        "name": "Contract Document",
        "description": "Important contract",
        "fileName": "contract.pdf",
        "fileSize": 1024000,
        "uploadedBy": "user-1",
        "uploadedAt": "2024-04-18T10:30:00Z",
        "updatedAt": "2024-04-18T11:00:00Z",
        "categories": ["cat-1"],
        "tags": ["legal", "important"],
        "isPublic": false,
        "ownerId": "user-1"
      }
    ],
    "pageNumber": 0,
    "pageSize": 10,
    "totalElements": 25,
    "totalPages": 3,
    "isFirst": true,
    "isLast": false
  },
  "error": null,
  "timestamp": "2024-04-18T10:30:00Z"
}
```

### 7.7 Pagination

Tất cả endpoint list hỗ trợ pagination với các params:

```
GET /api/documents?page=0&size=10&sort=createdAt,desc

Parameters:
- page: Số trang (0-indexed)
- size: Số bản ghi trên trang (default: 10, max: 100)
- sort: Sắp xếp (field,asc/desc)
```

### 7.8 Search và Filter

```
GET /api/documents?search=keyword&tags=tag1,tag2&category=cat-1&dateFrom=2024-01-01&dateTo=2024-04-18

Parameters:
- search: Tìm kiếm toàn văn
- tags: Lọc theo thẻ (cách nhau bằng dấu phẩy)
- category: Lọc theo danh mục
- dateFrom: Từ ngày
- dateTo: Đến ngày
```

### 7.9 Rate Limiting

```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1713496200

Limit:
- Anonymous: 100 requests/hour
- Authenticated: 1000 requests/hour
- Admin: 10000 requests/hour
```

---

## 8. GIẢ ĐỊNH VÀ RÀNG BUỘC

### 8.1 Giả Định

1. **Kết nối Internet:** Người dùng có kết nối internet ổn định
2. **Browser:** Người dùng sử dụng trình duyệt hiện đại
3. **JavaScript:** JavaScript được bật trên client
4. **Database:** PostgreSQL hoặc MySQL có sẵn để production
5. **Storage:** Cloud storage (S3, Azure Blob) cho lưu trữ file

### 8.2 Ràng Buộc

1. **File Size:** Tối đa 500 MB/file
2. **Total Storage:** Tối đa 100 GB/user
3. **API Rate Limit:** 1000 requests/hour cho authenticated users
4. **Concurrent Users:** Hỗ trợ tối thiểu 1000 người dùng đồng thời
5. **Token Expiration:** 24 giờ
6. **Retention:** Audit logs giữ 2 năm
7. **Backup:** Sao lưu hàng ngày

### 8.3 Dependencies

**Backend:**

- Spring Boot 4.0.5
- Java 21
- Spring Data JPA
- Spring Security
- Lombok
- JUnit 5

**Frontend:**

- React 19
- TypeScript
- React Router DOM v7
- Axios
- Lucide React Icons

**Database:**

- H2 (Development)
- PostgreSQL/MySQL (Production)

**Tools:**

- Maven (Build)
- Vite (Frontend Build)
- Node.js 18+

---

## 9. ROADMAP PHÁT TRIỂN

### Phase 1: MVP (Current)

- ✅ Authentication (Login/Register)
- ✅ Basic Document Management
- ✅ User Management
- ✅ Category Management
- ✅ Document Sharing
- ✅ Notification System
- ✅ Audit Logging

### Phase 2: Enhancement

- [ ] Full-text Search
- [ ] Advanced Permissions (Granular ACL)
- [ ] Document Versioning
- [ ] Document Preview
- [ ] Batch Operations
- [ ] Export/Import Documents
- [ ] Advanced Analytics

### Phase 3: Integration

- [ ] Third-party Authentication (OAuth2, SAML)
- [ ] Email Notifications
- [ ] Webhook Support
- [ ] API Client Libraries
- [ ] Mobile App (iOS/Android)

### Phase 4: Enterprise

- [ ] DLP (Data Loss Prevention)
- [ ] Advanced Encryption
- [ ] Compliance Reporting
- [ ] Multi-tenancy
- [ ] Custom Workflows
- [ ] Integration with Office 365/Google Workspace

---

## 10. TÀI LIỆU THAM KHẢO

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [React Documentation](https://react.dev)
- [RESTful API Best Practices](https://restfulapi.net)
- [JWT.io](https://jwt.io)
- [OWASP Security Guidelines](https://owasp.org)

---

**Document Version:** 1.0  
**Last Updated:** April 18, 2026  
**Status:** In Development  
**Maintained By:** Development Team
