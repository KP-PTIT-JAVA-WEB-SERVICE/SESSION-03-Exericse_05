# BÀI TẬP 5: THIẾT KẾ API QUẢN LÝ THƯ VIỆN

**Giả định Base URL của hệ thống là:** `{{mock_url}}/api`

---

## 1. THIẾT KẾ CÁC ENDPOINT (LÝ THUYẾT)

### 1.1. Lấy danh sách tất cả sách

- **Đường dẫn (URL):** `/api/books`
- **HTTP Method:** `GET`
- **Mã trạng thái thành công dự kiến:** `200 OK`  
  (Trả về mảng JSON chứa danh sách các sách)

**Mã trạng thái lỗi có thể xảy ra:**

- `500 Internal Server Error`: Lỗi kết nối cơ sở dữ liệu, máy chủ không thể truy xuất dữ liệu.
- `429 Too Many Requests`: Client gửi yêu cầu quá nhiều lần trong thời gian ngắn.

---

### 1.2. Lấy chi tiết một sách theo ID

- **Đường dẫn (URL):** `/api/books/{id}`  
  Ví dụ: `/api/books/1`
- **HTTP Method:** `GET`
- **Mã trạng thái thành công dự kiến:** `200 OK`  
  (Trả về đối tượng JSON chứa thông tin chi tiết của sách)

**Mã trạng thái lỗi có thể xảy ra:**

- `404 Not Found`: Không tìm thấy sách có `id` tương ứng.
- `400 Bad Request`: `id` không đúng định dạng.

---

### 1.3. Thêm một sách mới

- **Đường dẫn (URL):** `/api/books`
- **HTTP Method:** `POST`
- **Mã trạng thái thành công dự kiến:** `201 Created`  
  (Tạo mới thành công, trả về dữ liệu sách kèm `id`)

**Mã trạng thái lỗi có thể xảy ra:**

- `400 Bad Request`: Thiếu dữ liệu bắt buộc.
- `409 Conflict`: Sách đã tồn tại trong thư viện.

---

### 1.4. Cập nhật toàn bộ thông tin sách theo ID

- **Đường dẫn (URL):** `/api/books/{id}`
- **HTTP Method:** `PUT`
- **Mã trạng thái thành công dự kiến:**
  - `200 OK`: Có trả dữ liệu sau khi cập nhật.
  - `204 No Content`: Không trả dữ liệu.

**Mã trạng thái lỗi có thể xảy ra:**

- `404 Not Found`: Không tồn tại sách cần cập nhật.
- `400 Bad Request`: Body thiếu dữ liệu bắt buộc.

---

### 1.5. Xóa một sách theo ID

- **Đường dẫn (URL):** `/api/books/{id}`
- **HTTP Method:** `DELETE`
- **Mã trạng thái thành công dự kiến:**
  - `200 OK`
  - `204 No Content`

**Mã trạng thái lỗi có thể xảy ra:**

- `404 Not Found`: Không tìm thấy sách.
- `403 Forbidden`: Không đủ quyền để xóa.

---

### 1.6. Tìm sách theo tác giả (Query Parameter)

- **Đường dẫn (URL):** `/api/books?author={ten_tac_gia}`  
  Ví dụ: `/api/books?author=Nam+Cao`
- **HTTP Method:** `GET`
- **Mã trạng thái thành công dự kiến:** `200 OK`

> Nếu không có dữ liệu vẫn trả về `200 OK` + `[]`

**Mã trạng thái lỗi có thể xảy ra:**

- `400 Bad Request`: Tham số `author` không hợp lệ.
- `500 Internal Server Error`: Lỗi truy vấn dữ liệu.

---

# 2. VÍ DỤ REQUEST / RESPONSE JSON

## 2.1. Thêm một sách mới thành công

### Request

**Method:** `POST /api/books`

**Headers**

```json
Content-Type: application/json
```

**Body**

```json
{
  "title": "Nhà Giả Kim",
  "author": "Paulo Coelho",
  "year": 1988,
  "available": true
}
```

### Response

**HTTP Status:** `201 Created`

```json
{
  "message": "Thêm sách mới thành công",
  "data": {
    "id": 101,
    "title": "Nhà Giả Kim",
    "author": "Paulo Coelho",
    "year": 1988,
    "available": true
  }
}
```

---

## 2.2. Tìm sách theo tác giả không có kết quả

### Request

**Method:** `GET /api/books?author=UnknownAuthor`

> GET không cần body

### Response

**HTTP Status:** `200 OK`

```json
{
  "message": "Không tìm thấy sách của tác giả này",
  "data": []
}
```

> Khi tìm kiếm không có kết quả vẫn là xử lý thành công → trả về `200 OK`.

---

# 3. CÂU HỎI LÝ THUYẾT (PUT VS PATCH)

## Câu 1: Sự khác nhau giữa PUT và PATCH là gì?

### PUT – cập nhật toàn bộ (Replace)

Dùng để thay thế toàn bộ tài nguyên trên server.

Client phải gửi đầy đủ dữ liệu.

Ví dụ:

```json
{
  "title": "Nhà Giả Kim",
  "author": "Paulo Coelho",
  "year": 1988,
  "available": true
}
```

Nếu thiếu một field thì field đó có thể bị `null` hoặc bị ghi đè.

---

### PATCH – cập nhật một phần (Partial Update)

Chỉ cập nhật field cần thay đổi.

Ví dụ chỉ đổi trạng thái:

```json
{
  "available": false
}
```

Các field khác giữ nguyên.

---

## Câu 2: Trong bài tập cập nhật sách nên dùng PUT hay PATCH? Vì sao?

**Trả lời:** Nên dùng **PUT**.

**Lý do:**

Đề bài yêu cầu:

> **“Cập nhật toàn bộ thông tin sách theo id”**

Theo RESTful API:

- **PUT** → cập nhật toàn bộ đối tượng
- **PATCH** → cập nhật một phần

Vì vậy trong bài này dùng **PUT** là đúng chuẩn.

Ví dụ:

```http
PUT /api/books/101
```

Nếu yêu cầu chỉ sửa:

- tên sách
- trạng thái available

thì mới dùng:

```http
PATCH /api/books/101
```