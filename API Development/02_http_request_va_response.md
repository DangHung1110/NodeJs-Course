# HTTP Request & Response

## 1. HTTP Methods (Phương thức HTTP)

HTTP Method xác định loại thao tác mà Client yêu cầu Server thực hiện lên tài nguyên đích.

| HTTP Method | Chức năng | Có Request Body? | Ví dụ sử dụng |
| :--- | :--- | :---: | :--- |
| **GET** | Truy xuất dữ liệu tài nguyên | Không | Lấy danh sách hoặc thông tin 1 bản ghi |
| **POST** | Tạo mới tài nguyên hoặc kích hoạt xử lý | Có | Đăng ký tài khoản, tạo bài viết |
| **PUT** | Thay thế toàn bộ tài nguyên hiện có | Có | Cập nhật đầy đủ toàn bộ thông tin hồ sơ |
| **PATCH** | Cập nhật một phần tài nguyên | Có | Chỉ đổi mật khẩu hoặc cập nhật ảnh đại diện |
| **DELETE** | Xóa tài nguyên được chỉ định | Thường không | Xóa bình luận hoặc bài viết |
| **HEAD** | Giống `GET` nhưng chỉ lấy phần headers | Không | Kiểm tra tài nguyên tồn tại / dung lượng |
| **OPTIONS** | Mô tả các phương thức được phép trên tài nguyên | Không | CORS preflight request từ trình duyệt |

> **Lưu ý**: Nếu Client gửi một phương thức HTTP mà endpoint không hỗ trợ, Server cần trả về mã **`405 Method Not Allowed`** (kèm header `Allow` liệt kê các method hợp lệ).

---

## 2. Đặt tên tài nguyên và cấu trúc URL

Các API làm việc trên cùng một nhóm đối tượng nên dùng chung một **Resource Name** (danh từ số nhiều, viết thường, phân tách từ bằng dấu gạch ngang `-` nếu cần).

| HTTP Method | URL | Ý nghĩa |
| :--- | :--- | :--- |
| `GET` | `/api/articles` | Lấy danh sách bài viết (hỗ trợ filter/pagination qua query string) |
| `GET` | `/api/articles/{id}` | Lấy chi tiết một bài viết theo `id` |
| `POST` | `/api/articles` | Tạo mới một bài viết |
| `PUT` | `/api/articles/{id}` | Thay thế toàn bộ thông tin bài viết `{id}` |
| `PATCH` | `/api/articles/{id}` | Cập nhật một số trường của bài viết `{id}` |
| `DELETE` | `/api/articles/{id}` | Xóa bài viết `{id}` |

---

## 3. Cấu trúc HTTP Request

### Khuôn mẫu tổng quát

```http
<HTTP-Method> <Request-Target> <HTTP-Version>
<Header-Name>: <Header-Value>
<Header-Name>: <Header-Value>

<Request-Body (tùy chọn)>
```

*(Giữa phần Headers và Body luôn có đúng **một dòng trống** để phân tách.)*

### Chi tiết từng thành phần

1. **Request-Line (Dòng yêu cầu)**
   - `HTTP-Method`: Phương thức yêu cầu (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`...).
   - `Request-Target`: Đường dẫn tài nguyên và query string (ví dụ `/api/users?page=1&limit=20`). Với một số lệnh như `OPTIONS *`, target có thể là `*`.
   - `HTTP-Version`: Phiên bản giao thức (`HTTP/1.1`, `HTTP/2`...).

2. **Request Headers (Tiêu đề yêu cầu)**
   - Cung cấp siêu dữ liệu (metadata) giúp Server xác thực, giải mã nội dung và chọn định dạng phản hồi.
   - **Tên header không phân biệt chữ hoa/thường** (`content-type` tương đương `Content-Type`).
   - Các header phổ biến:
     - `Host`: Tên miền (và cổng) của server đích.
     - `Accept`: Định dạng dữ liệu Client mong muốn nhận (ví dụ `application/json`).
     - `Accept-Encoding`: Thuật toán nén hỗ trợ (`gzip`, `deflate`, `br`).
     - `Accept-Language`: Ngôn ngữ ưu tiên (`vi`, `en-US`).
     - `Authorization`: Thông tin xác thực (`Bearer <token>`, `Token <jwt>`, `Basic <base64>`).
     - `Content-Type`: Định dạng dữ liệu của request body (`application/json`, `multipart/form-data`...).
     - `Content-Length`: Kích thước tính theo byte của request body.
     - `Cookie`: Dữ liệu cookie trình duyệt gửi kèm lên server.

3. **Request Body (Thân yêu cầu)**
   - Thường đi kèm với `POST`, `PUT`, `PATCH` để truyền dữ liệu nghiệp vụ.
   - **Tên khóa và giá trị trong JSON/XML có phân biệt chữ hoa/thường (case-sensitive)**.

### Ví dụ HTTP Request

```http
POST /api/users/login HTTP/1.1
Host: api.example.com
Accept: application/json
Content-Type: application/json
Content-Length: 68

{
  "user": {
    "email": "hung@example.com",
    "password": "secretPassword123"
  }
}
```

---

## 4. Cấu trúc HTTP Response

### Khuôn mẫu tổng quát

```http
<HTTP-Version> <Status-Code> <Reason-Phrase>
<Header-Name>: <Header-Value>
<Header-Name>: <Header-Value>

<Response-Body (tùy chọn)>
```

### Chi tiết từng thành phần

1. **Status-Line (Dòng trạng thái)**
   - `HTTP-Version`: Phiên bản HTTP (ví dụ `HTTP/1.1`).
   - `Status-Code`: Mã trạng thái 3 chữ số biểu thị kết quả xử lý.
   - `Reason-Phrase`: Cụm từ mô tả ngắn gọn (ví dụ `OK`, `Created`, `Not Found`).

2. **Response Headers (Tiêu đề phản hồi)**
   - `Content-Type`: Định dạng nội dung trả về (ví dụ `application/json; charset=utf-8`).
   - `Content-Length`: Độ dài phần thân phản hồi (byte).
   - `Cache-Control`: Chính sách lưu cache (ví dụ `no-store`, `public, max-age=3600`).
   - `Set-Cookie`: Yêu cầu Client lưu cookie cho các request kế tiếp.
   - `Date`: Thời điểm Server tạo phản hồi (theo chuẩn UTC).
   - `Location`: URL của tài nguyên vừa tạo mới (thường dùng với `201 Created`) hoặc URL chuyển hướng (`3xx`).

3. **Response Body (Thân phản hồi)**
   - Chứa dữ liệu kết quả hoặc thông tin chi tiết lỗi (thường ở định dạng JSON).

### Ví dụ HTTP Response

```http
HTTP/1.1 200 OK
Date: Mon, 30 Nov 2026 07:30:00 GMT
Content-Type: application/json; charset=utf-8
Cache-Control: no-store

{
  "user": {
    "username": "danghung",
    "email": "hung@example.com",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  }
}
```

---

## 5. Các nhóm HTTP Status Code thường gặp

| Nhóm | Ý nghĩa | Các mã tiêu biểu |
| :--- | :--- | :--- |
| **1xx** | Thông tin (Informational) | `100 Continue`, `101 Switching Protocols` |
| **2xx** | Thành công (Success) | `200 OK`, `201 Created`, `204 No Content` |
| **3xx** | Chuyển hướng (Redirection) | `301 Moved Permanently`, `302 Found`, `304 Not Modified` |
| **4xx** | Lỗi phía Client (Client Error) | `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `405 Method Not Allowed`, `409 Conflict`, `422 Unprocessable Entity`, `429 Too Many Requests` |
| **5xx** | Lỗi phía Server (Server Error) | `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout` |

---

## 6. Content-Type và các kiểu mã hóa dữ liệu

Header `Content-Type` chỉ định **MIME type** (Media Type) của phần body để bên nhận biết cách phân tích (parse) chính xác:
- Trong **Request**: Cho Server biết định dạng dữ liệu Client gửi lên.
- Trong **Response**: Cho Client biết cách đọc dữ liệu Server trả về.

### Các MIME Type phổ biến trong Web API

1. **`application/json`**
   - Định dạng chuẩn và phổ biến nhất cho RESTful API hiện đại.
   - Dễ đọc, gọn nhẹ, hỗ trợ cấu trúc lồng nhau (object, array).

2. **`application/x-www-form-urlencoded`**
   - Định dạng mặc định của thẻ `<form>` trong HTML khi không chỉ định `enctype`.
   - Dữ liệu được mã hóa thành chuỗi các cặp `key=value` nối nhau bởi dấu `&` (ví dụ: `username=hung&role=intern`).

3. **`multipart/form-data`**
   - Bắt buộc dùng khi cần **upload tệp tin (file/ảnh nhị phân)** kết hợp với các trường văn bản.
   - Sử dụng chuỗi phân cách **`boundary`** để tách biệt từng phần dữ liệu trong body.

4. **`text/plain`**
   - Gửi văn bản thuần túy, không mã hóa cấu trúc, **không phù hợp để truyền dữ liệu nhị phân**.

5. **`application/xml`**
   - Định dạng trao đổi dữ liệu dạng thẻ đánh dấu, thường gặp trong các hệ thống cũ hoặc chuẩn SOAP.
