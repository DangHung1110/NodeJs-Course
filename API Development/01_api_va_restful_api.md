# API & RESTful API

## 1. API là gì?

**API** (**Application Programming Interface** — Giao diện lập trình ứng dụng) là tập hợp các quy tắc, giao thức và định nghĩa cho phép các hệ thống hoặc thành phần phần mềm giao tiếp và trao đổi dữ liệu với nhau mà không cần biết chi tiết cài đặt bên trong của đối phương.

### Luồng hoạt động cơ bản của Web API

```text
Client (Browser / Mobile App)
   │  1. Gửi HTTP Request qua mạng
   ▼
Web API (Endpoint / Router)
   │  2. Tiếp nhận, kiểm tra xác thực & chuyển cho tầng xử lý nghiệp vụ
   ▼
Web Server / Application Logic  ◄──►  Database
   │  3. Trả kết quả dưới dạng JSON / XML
   ▼
Client nhận HTTP Response và hiển thị dữ liệu
```

- **Tách biệt trách nhiệm**: Client tập trung vào giao diện và trải nghiệm người dùng; Server tập trung vào nghiệp vụ, bảo mật và lưu trữ dữ liệu.
- **Tái sử dụng**: Một bộ API có thể phục vụ đồng thời nhiều nền tảng (Web, Android, iOS, Desktop, dịch vụ bên thứ ba).

---

## 2. REST và RESTful API là gì?

- **REST** (**REpresentational State Transfer**) là một phong cách kiến trúc phần mềm (architectural style) được Roy Fielding đề xuất năm 2000, định nghĩa các nguyên tắc và ràng buộc để xây dựng hệ thống phân tán và dịch vụ web (Web Services).
- **RESTful API** (hay REST API) là các API được thiết kế tuân thủ theo các ràng buộc kiến trúc của REST, thường hoạt động trên giao thức HTTP.
- Trong REST, mọi dữ liệu hay thực thể (người dùng, bài viết, đơn hàng...) đều được xem là **tài nguyên (Resource)**, định danh duy nhất bằng **URI/URL**, và được biểu diễn qua các định dạng như **JSON** (phổ biến nhất) hoặc **XML**.

---

## 3. Cách hoạt động của RESTful API

Client tương tác với tài nguyên trên Server bằng cách kết hợp **HTTP Method (động từ)** với **Resource URL (danh từ)**:

| HTTP Method | Mục đích | Ví dụ URL chuẩn REST | Tính chất |
| :--- | :--- | :--- | :--- |
| `GET` | Lấy danh sách hoặc chi tiết tài nguyên | `GET /api/users`, `GET /api/users/42` | Safe, Idempotent |
| `POST` | Tạo mới một tài nguyên | `POST /api/users` | Không idempotent |
| `PUT` | Thay thế toàn bộ tài nguyên đã tồn tại | `PUT /api/users/42` | Idempotent |
| `PATCH` | Cập nhật một phần thuộc tính của tài nguyên | `PATCH /api/users/42` | Tùy thiết kế |
| `DELETE` | Xóa tài nguyên | `DELETE /api/users/42` | Idempotent |

> **Lưu ý thiết kế URL**: Trong RESTful API, URL nên dùng **danh từ số nhiều** để biểu diễn tài nguyên (ví dụ `/users`, `/articles`) thay vì đặt động từ trong URL (tránh dùng `/getUsers`, `/createUser`, `/updateUser`). Hành động đã được thể hiện qua chính HTTP Method.

### Quy trình xử lý một yêu cầu

1. Client gửi HTTP Request kèm method, URL, headers và body (nếu có).
2. Server định tuyến request tới controller/handler tương ứng, kiểm tra dữ liệu đầu vào và quyền truy cập.
3. Server truy vấn hoặc cập nhật cơ sở dữ liệu.
4. Server đóng gói kết quả (thường là JSON) kèm HTTP Status Code phù hợp và gửi Response về cho Client.

---

## 4. Các ràng buộc kiến trúc của REST (REST Constraints)

Một hệ thống được xem là tuân thủ REST khi đáp ứng 5 ràng buộc cốt lõi (và 1 ràng buộc tùy chọn):

1. **Client-Server (Tách biệt Client và Server)**
   - Client chịu trách nhiệm về giao diện và trạng thái hiển thị; Server chịu trách nhiệm lưu trữ và xử lý dữ liệu.
   - Hai phía có thể phát triển, nâng cấp và triển khai độc lập miễn là giữ nguyên giao ước API.

2. **Stateless (Phi trạng thái)**
   - Server không lưu giữ trạng thái phiên (session state) của Client giữa các request.
   - Mỗi request từ Client phải chứa đầy đủ thông tin cần thiết để Server hiểu và xử lý (ví dụ: token xác thực, tham số phân trang, ngôn ngữ).

3. **Cacheable (Khả năng lưu bộ nhớ đệm)**
   - Response cần khai báo rõ dữ liệu có được phép lưu cache hay không và trong bao lâu (thông qua header như `Cache-Control: public, max-age=3600` hoặc `no-store`).
   - Giúp giảm tải cho Server và tăng tốc độ phản hồi phía Client.

4. **Layered System (Hệ thống phân tầng)**
   - Client không cần biết mình đang kết nối trực tiếp tới Server cuối hay thông qua các lớp trung gian như Load Balancer, API Gateway, Proxy, CDN.
   - Cho phép dễ dàng mở rộng quy mô (scaling), cân bằng tải và bổ sung lớp bảo mật.

5. **Uniform Interface (Giao diện đồng nhất)**
   - Chuẩn hóa cách giao tiếp giữa Client và Server dựa trên 4 nguyên tắc nhỏ:
     - **Resource identification in requests**: Mỗi tài nguyên được định danh rõ ràng qua URI (ví dụ `/api/users/42`).
     - **Resource manipulation through representations**: Client thao tác tài nguyên thông qua bản biểu diễn (JSON/XML) kèm metadata.
     - **Self-descriptive messages**: Mỗi thông điệp request/response chứa đủ thông tin để bên nhận biết cách xử lý (ví dụ `Content-Type`, HTTP method, status code).
     - **HATEOAS** (*Hypermedia as the Engine of Application State*): Response có thể đính kèm các liên kết (links) chỉ dẫn những hành động tiếp theo mà Client có thể thực hiện.

6. **Code on Demand *(tùy chọn)***
   - Server có thể tạm thời mở rộng chức năng phía Client bằng cách gửi mã thực thi (ví dụ JavaScript). Đây là ràng buộc không bắt buộc trong REST.

---

## 5. Ưu điểm và Nhược điểm của RESTful API

### Ưu điểm

- **Hiệu năng tốt (Performance)**: Dữ liệu JSON gọn nhẹ, kết hợp tốt với cơ chế HTTP caching.
- **Khả năng mở rộng cao (Scalability)**: Do đặc tính phi trạng thái (stateless), dễ dàng nhân bản nhiều instance server sau Load Balancer.
- **Đơn giản, dễ học và dễ bảo trì (Simplicity & Modifiability)**: Tận dụng trực tiếp chuẩn HTTP quen thuộc, tách biệt rõ Client và Server.
- **Tính khả chuyển (Portability)**: Không phụ thuộc ngôn ngữ lập trình hay nền tảng cụ thể; bất kỳ client nào hỗ trợ HTTP đều gọi được API.
- **Tính trực quan (Visibility)**: Cấu trúc request/response tường minh, dễ theo dõi, gỡ lỗi và kiểm thử.

### Nhược điểm

- **Không có cơ chế bảo mật tích hợp sẵn ở tầng giao thức như SOAP (WS-Security)**: Cần chủ động thiết kế bảo mật qua HTTPS/TLS, xác thực token (JWT, OAuth 2.0), kiểm soát quyền (RBAC/ABAC) và giới hạn tần suất gọi (rate limiting).
- **Over-fetching / Under-fetching**: Response cố định theo endpoint nên đôi khi Client nhận thừa trường không dùng hoặc phải gọi nhiều endpoint liên tiếp để gom đủ dữ liệu liên quan.
- **Khó quản lý trạng thái phức tạp**: Vì stateless nên mọi ngữ cảnh cần thiết phải được gửi kèm theo mỗi request hoặc quản lý tập trung qua kho ngoài (như Redis).
