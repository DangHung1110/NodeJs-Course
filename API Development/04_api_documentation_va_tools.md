# API Documentation & Tools

## 1. API Documentation là gì?

**API Documentation** (Tài liệu API) là tài liệu kỹ thuật hướng dẫn chi tiết cách tích hợp, gọi và xử lý dữ liệu từ một hệ thống API. Tài liệu đóng vai trò là **hợp đồng giao tiếp (API Contract)** giữa đội ngũ Backend, Frontend, Mobile, QA và các đối tác bên ngoài.

### Các thành phần bắt buộc trong tài liệu của mỗi Endpoint

1. **URL / Endpoint**: Đường dẫn đầy đủ hoặc đường dẫn tương đối kèm path/query parameters (ví dụ `GET /api/articles/:slug`).
2. **HTTP Method**: Phương thức tương ứng (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`).
3. **Authentication & Authorization**: Cách thức gửi thông tin xác thực (ví dụ `Authorization: Token <jwt>`) và quyền hạn yêu cầu.
4. **Request Headers**: Các header cần thiết (`Content-Type`, `Accept-Language`...).
5. **Request Parameters & Body**: Danh sách tham số (path, query, body), kiểu dữ liệu, bắt buộc/tùy chọn, quy tắc validate và ví dụ minh họa.
6. **Response Examples & Status Codes**: Cấu trúc JSON trả về cho cả trường hợp thành công (`200`, `201`, `204`) và các kịch bản lỗi (`400`, `401`, `403`, `404`, `422`, `500`).

---

## 2. Tại sao cần viết tài liệu API?

Việc duy trì tài liệu API rõ ràng và cập nhật mang lại 4 lợi ích trực tiếp cho dự án:

1. **Tăng tốc độ tích hợp (Improved Adoption)**: Frontend, Mobile hoặc khách hàng nắm bắt nhanh cách dùng mà không cần đọc mã nguồn Backend.
2. **Mở rộng mức độ phổ biến (Increased Awareness)**: Với sản phẩm API công khai, tài liệu chất lượng giúp cộng đồng lập trình viên dễ trải nghiệm và lan tỏa dịch vụ.
3. **Giảm thời gian và chi phí hỗ trợ (Saves Support Time & Costs)**: Hạn chế các câu hỏi lặp đi lặp lại về định dạng trường dữ liệu, mã lỗi hay kiểu xác thực.
4. **Bảo trì và mở rộng dễ dàng hơn (Easier Maintenance)**: Đội ngũ nội bộ có nguồn tham chiếu thống nhất khi nâng cấp tính năng, sửa lỗi hoặc đón thành viên mới (onboarding).

---

## 3. Mẫu tài liệu thiết kế API (API Design Template)

Trong nhiều dự án phần mềm (bao gồm quy trình đào tạo và dự án tại Sun*), bên cạnh công cụ sinh tài liệu tự động, đội ngũ vẫn sử dụng mẫu tài liệu **API Design** (dạng bảng tính hoặc tài liệu thiết kế) với quy ước đặt tên rõ ràng gồm mã dự án và tên dự án (ví dụ: `[123] RealWorld System - API Design`).

### Cấu trúc tiêu chuẩn của một tài liệu API Design

| Mục | Nội dung chính |
| :--- | :--- |
| **1. History of Changes** | Ghi lại lịch sử cập nhật tài liệu (phiên bản, ngày sửa, người sửa, nội dung thay đổi). |
| **2. Common Conventions** | Quy ước chung toàn dự án: base URL, định dạng ngày giờ (ISO 8601), phân trang, format lỗi, quy tắc đặt tên. |
| **3. Status Codes** | Danh mục toàn bộ HTTP Status Code và mã lỗi nghiệp vụ sử dụng trong hệ thống. |
| **4. API List** | Bảng tổng hợp danh sách tất cả API (ID, nhóm chức năng, Method, URL, trạng thái triển khai). |
| **5. API Detail** | Mô tả chi tiết từng API (Input params, validation rules, luồng xử lý, mẫu Request/Response cho từng mã trạng thái). |
| **6. Appendix (Phụ lục)** | Bảng phân quyền (roles/permissions), danh sách hằng số (enum), kiểu dữ liệu dùng chung. |

---

## 4. Các công cụ hỗ trợ làm việc với API

### 4.1 Postman

**Postman** là nền tảng toàn diện hỗ trợ phát triển, kiểm thử và tài liệu hóa API.

#### Các tính năng cốt lõi
- **Gửi và kiểm thử Request**: Hỗ trợ đầy đủ HTTP methods, headers, auth, body (`JSON`, `form-data`, `x-www-form-urlencoded`, file upload).
- **Quản lý Collection & Environment**: Nhóm các API theo module và tách biến môi trường (`baseUrl`, `token`) cho `local`, `staging`, `production`.
- **Viết Test Script tự động**: Kiểm tra status code, schema response và tự động lưu token sau khi đăng nhập vào biến môi trường.
- **Xuất bản và cộng tác tài liệu**: Tạo tài liệu web trực tiếp từ Collection, tự động đồng bộ khi chỉnh sửa và chia sẻ nhanh cho thành viên nhóm (kèm nút *Run in Postman*).

#### Quy trình gửi một Request cơ bản trên Postman
1. Tạo tab request mới (`+`) trong Collection.
2. Chọn **HTTP Method** (`GET`, `POST`, `PUT`, `DELETE`...).
3. Nhập **URL** (ví dụ `{{baseUrl}}/api/users/login`).
4. Cấu hình tab **Authorization**, **Headers** và nhập dữ liệu ở tab **Body** (nếu cần).
5. Nhấn **Send** và kiểm tra kết quả: **Status Code**, thời gian phản hồi (**Time**), kích thước (**Size**) và **Response Body**.

---

### 4.2 Swagger & OpenAPI Specification

#### OpenAPI Specification (OAS)
- **OpenAPI Specification** (trước đây gọi là *Swagger Specification*) là chuẩn mở dùng file **YAML** hoặc **JSON** để mô tả toàn bộ RESTful API một cách thống nhất, giúp cả con người và máy tính đều đọc hiểu được.
- Một file đặc tả OpenAPI mô tả đầy đủ:
  - Danh sách endpoints và operations (`GET /users`, `POST /users`...).
  - Tham số đầu vào, schema dữ liệu đầu vào/đầu ra.
  - Cơ chế bảo mật (`Bearer`, `apiKey`, `OAuth2`...).
  - Thông tin phiên bản, máy chủ (servers), giấy phép và liên hệ.

#### Ví dụ ngắn một đoạn đặc tả OpenAPI (YAML)

```yaml
openapi: 3.0.3
info:
  title: RealWorld NestJS API
  version: 1.0.0
paths:
  /api/user:
    get:
      summary: Get current authenticated user
      security:
        - TokenAuth: []
      responses:
        '200':
          description: Current user profile
        '401':
          description: Unauthorized or revoked token
```

#### Hệ sinh thái công cụ chính của Swagger
1. **Swagger Editor**: Công cụ soạn thảo tài liệu OpenAPI (YAML/JSON) trên trình duyệt, tự động kiểm tra lỗi cú pháp và xem trước theo thời gian thực.
2. **Swagger UI**: Hiển thị file OpenAPI thành giao diện web trực quan, hỗ trợ nhấn **"Try it out"** để gọi thử API trực tiếp ngay trên trình duyệt (trong NestJS thường tích hợp qua `@nestjs/swagger` tại `/api/docs`).
3. **Swagger Codegen**: Tự động sinh mã nguồn khung phía server (*server stubs*) và thư viện gọi API phía client (*client SDKs*) cho nhiều ngôn ngữ lập trình từ file OpenAPI.
