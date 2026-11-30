# API Authentication (Xác thực trong API)

## 1. Giới thiệu

- **Authentication (Xác thực)**: Xác minh danh tính người dùng hoặc ứng dụng ("Bạn là ai?").
- **Authorization (Phân quyền / Ủy quyền)**: Xác định phạm vi hành động mà chủ thể đã xác thực được phép thực hiện ("Bạn được làm gì?").
- Trong mô hình **Token-based Authentication**, người dùng chỉ cần cung cấp thông tin đăng nhập (email/username + mật khẩu) một lần để nhận **Access Token**. Ở các yêu cầu tiếp theo, Client gửi kèm token này để truy cập tài nguyên mà không phải truyền lại mật khẩu.

---

## 2. Các phương pháp xác thực phổ biến

### 2.1 HTTP Basic Authentication

- **Cơ chế**: Client ghép chuỗi `username:password`, mã hóa **Base64** rồi gửi trong header của **mọi request**:
  ```http
  Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=
  ```
- **Ưu điểm**: Rất đơn giản, được hầu hết trình duyệt và công cụ HTTP hỗ trợ sẵn.
- **Nhược điểm**:
  - Base64 **không phải mã hóa bảo mật** (ai chặn được cũng giải mã ngược dễ dàng) — bắt buộc phải chạy trên HTTPS.
  - Phải gửi thông tin đăng nhập ở mỗi request, không có cơ chế tự hết hạn hay thu hồi linh hoạt.

---

### 2.2 Session và Cookie (Stateful Authentication)

- **Cơ chế**:
  - **Session**: Lưu trạng thái đăng nhập trên Server (RAM, Database hoặc Redis).
  - **Cookie**: Lưu `session_id` ở phía trình duyệt Client.
- **Quy trình hoạt động**:
  1. Client gửi `username` và `password` lên Server.
  2. Server đối chiếu với Database. Nếu hợp lệ, Server tạo một `session_id` duy nhất, lưu thông tin người dùng gắn với `session_id` đó.
  3. Server trả về header `Set-Cookie: session_id=...; HttpOnly; Secure; SameSite=Lax`.
  4. Ở các request sau, trình duyệt tự động đính kèm header `Cookie`. Server tra cứu `session_id` để nhận diện người dùng.
- **Ưu điểm**:
  - Dễ triển khai cho ứng dụng web truyền thống.
  - Dễ dàng thu hồi (revoke) phiên đăng nhập ngay lập tức bằng cách xóa session trên Server.
- **Nhược điểm**:
  - **Tốn tài nguyên Server**: Server phải lưu trữ và tra cứu session cho mỗi request.
  - **Khó mở rộng ngang (Horizontal Scaling)**: Khi có nhiều server backend, cần kho lưu session tập trung (như Redis) hoặc cấu hình sticky session.
  - **Kém thuận tiện cho Mobile App / API đa nền tảng**: Cookie gắn chặt với cơ chế trình duyệt và dễ gặp rủi ro CSRF nếu cấu hình không cẩn thận.

---

### 2.3 JSON Web Token — JWT (Stateless Token Authentication)

**JWT** là chuẩn mở (**RFC 7519**) định nghĩa định dạng dữ liệu nhỏ gọn và tự chứa (compact & self-contained) giúp truyền thông tin an toàn giữa các bên dưới dạng đối tượng JSON. JWT thường được ký số theo chuẩn **JWS (RFC 7515)** hoặc mã hóa toàn bộ theo **JWE (RFC 7516)**.

#### Luồng hoạt động

```text
1. Client  ── POST /api/users/login (email, password) ──►  Auth Server
2. Client  ◄── 200 OK { token: "<JWT>" } ────────────────  Auth Server
3. Client  ── GET /api/user (Authorization: Bearer/Token <JWT>) ──►  API Server
4. API Server tự xác minh chữ ký & hạn dùng (exp) của JWT ──►  200 OK { data }
```

#### Cấu trúc của JWT

JWT gồm 3 phần được mã hóa Base64URL và nối với nhau bằng dấu chấm (`.`):

```text
HEADER.PAYLOAD.SIGNATURE
```

1. **Header**: Khai báo loại token và thuật toán ký.
   ```json
   {
     "alg": "HS256",
     "typ": "JWT"
   }
   ```
2. **Payload**: Chứa các **claims** (thông tin khẳng định về người dùng và token), chia làm 3 loại:
   - *Registered claims*: Các trường chuẩn hóa như `iss` (issuer), `sub` (subject - thường là user ID), `exp` (expiration time), `iat` (issued at), `jti` (JWT ID duy nhất).
   - *Public claims*: Các trường được định nghĩa công khai, tránh trùng lặp tên.
   - *Private claims*: Các trường tùy chỉnh thỏa thuận giữa các bên trong hệ thống.
   ```json
   {
     "sub": "user-uuid-123",
     "jti": "token-uuid-456",
     "role": "user",
     "exp": 1796025600
   }
   ```
3. **Signature (Chữ ký)**: Đảm bảo nội dung `Header` và `Payload` không bị chỉnh sửa trái phép trên đường truyền.
   ```text
   HMACSHA256(
     base64UrlEncode(header) + "." + base64UrlEncode(payload),
     secret_key
   )
   ```

#### Ưu điểm của JWT
- **Khả năng mở rộng tốt (Scalability)**: Phi trạng thái (stateless), mọi instance backend dùng chung secret/public key đều tự xác thực được token.
- **Đa nền tảng (Portability)**: Hoạt động nhất quán trên Web, Mobile App, Microservices.
- **Hiệu năng cao**: Giảm lượt truy vấn session từ database ở mỗi request.
- **Toàn vẹn dữ liệu**: Chữ ký số ngăn chặn sửa đổi payload từ phía client.

#### Nhược điểm & Lưu ý bảo mật
- **Kích thước lớn hơn Session ID**: Phải gửi kèm qua header ở mỗi request.
- **Không lưu dữ liệu nhạy cảm trong Payload**: Payload chỉ được mã hóa Base64URL (ai cũng đọc được), tuyệt đối không đặt mật khẩu hay thông tin bí mật vào đây.
- **Khó thu hồi trước khi hết hạn**: Vì stateless, khi người dùng đăng xuất (logout), token vẫn hợp lệ cho tới mốc `exp`. Giải pháp thực tế là đặt thời hạn ngắn kết hợp **Redis Blacklist** lưu `jti` với TTL bằng thời gian sống còn lại của token.
- **Rủi ro lưu trữ phía Client**: Lưu ở `localStorage` dễ bị đánh cắp qua **XSS**; lưu ở Cookie cần cấu hình `HttpOnly`, `Secure`, `SameSite` để chống **XSS/CSRF**.

---

## 3. OAuth (Open Authorization)

**OAuth** là giao thức ủy quyền chuẩn mở cho phép người dùng cấp quyền để một ứng dụng bên thứ ba truy cập tài nguyên của mình trên một dịch vụ khác mà **không cần chia sẻ mật khẩu** (ví dụ: "Đăng nhập bằng Google / GitHub").

### 3.1 OAuth 1.0 (RFC 5849)

- **Các thành phần chính**:
  - **User**: Chủ sở hữu tài nguyên.
  - **Consumer**: Ứng dụng muốn truy cập tài nguyên thay mặt User.
  - **Service Provider**: Hệ thống chứa tài nguyên và hỗ trợ OAuth.
  - **Protected Resources**: Dữ liệu được bảo vệ.
- **Các loại token**:
  - `Request Token`: Token tạm dùng để xin User xác nhận ủy quyền.
  - `Access Token`: Token chính thức dùng để truy xuất tài nguyên sau khi User đồng ý.
- **Đặc điểm**: Bắt buộc ký từng request bằng chữ ký mật mã phức tạp, quy trình triển khai cồng kềnh nên hiện nay gần như đã được thay thế bởi OAuth 2.0.

---

### 3.2 OAuth 2.0 (RFC 6749)

OAuth 2.0 được thiết kế lại hoàn toàn đơn giản và linh hoạt hơn, dựa trên bảo mật đường truyền **HTTPS/TLS** và **không tương thích ngược với OAuth 1.0**.

#### 4 vai trò cốt lõi (Roles)
1. **Resource Owner**: Chủ sở hữu dữ liệu (thường là người dùng cuối).
2. **Client**: Ứng dụng muốn truy cập tài nguyên thay mặt Resource Owner.
3. **Authorization Server**: Máy chủ xác thực Resource Owner và cấp phát Access Token / Refresh Token.
4. **Resource Server**: Máy chủ lưu trữ tài nguyên được bảo vệ và kiểm tra Access Token khi Client gọi API.

#### Luồng hoạt động tổng quát (Authorization Code Flow)
1. Client chuyển hướng Resource Owner đến Authorization Server để xin cấp quyền (*Authorization Request*).
2. Resource Owner đăng nhập và xác nhận đồng ý → Authorization Server trả về *Authorization Grant* (ví dụ `authorization_code`).
3. Client gửi *Authorization Grant* (kèm thông tin định danh Client) tới Authorization Server để đổi token.
4. Authorization Server xác minh hợp lệ và cấp **Access Token** (có thể kèm **Refresh Token**).
5. Client gửi **Access Token** tới Resource Server để lấy dữ liệu được bảo vệ.

#### Cơ chế Refresh Token
- **Access Token** thường có thời hạn ngắn (ví dụ 15–60 phút) nhằm giảm thiệt hại nếu bị lộ.
- Khi Access Token hết hạn, thay vì bắt người dùng đăng nhập lại, Client gửi **Refresh Token** (thời hạn dài hơn, lưu trữ an toàn) tới Authorization Server để xin cấp cặp Access Token mới.
- Nếu Refresh Token bị nghi ngờ rò rỉ hoặc người dùng đăng xuất, Authorization Server có thể thu hồi ngay lập tức.

---

## 4. Bảng so sánh nhanh

| Tiêu chí | Session & Cookie | JWT | OAuth 2.0 |
| :--- | :--- | :--- | :--- |
| **Mục đích chính** | Xác thực phiên (Stateful) | Xác thực phi trạng thái (Stateless) | Ủy quyền truy cập bên thứ ba |
| **Nơi lưu trạng thái** | Server (RAM / DB / Redis) | Client (tự chứa trong token) | Authorization Server quản lý grant/refresh token |
| **Mở rộng nhiều server** | Cần đồng bộ session store | Rất dễ dàng | Rất tốt (tách biệt Auth Server & Resource Server) |
| **Thu hồi phiên ngay lập tức** | Rất dễ (xóa session) | Cần blacklist (ví dụ Redis `jti`) | Thu hồi qua Authorization Server |
| **Phù hợp nhất cho** | Web App truyền thống (SSR) | REST API, SPA, Mobile, Microservices | Tích hợp đăng nhập/ủy quyền bên thứ ba (SSO, Social Login) |
