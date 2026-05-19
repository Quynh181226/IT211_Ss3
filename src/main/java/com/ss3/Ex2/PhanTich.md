Dưới đây là phần trả lời cho bài tập về HTTP Request/Response và các thành phần của chúng.

---

### Câu 1: Thành phần trong HTTP Request

**Request:**
```
POST /api/sanpham HTTP/1.1
Host: example.com
Content-Type: application/json
Authorization: Bearer abc123
Content-Length: 48

{
  "ten": "Laptop",
  "gia": 15000000,
  "tonkho": 10
}
```

#### Các thành phần:

1. **Method**: `POST`
    - Phương thức HTTP được sử dụng để gửi dữ liệu đến server để tạo một tài nguyên mới.

2. **URL**: `/api/sanpham`
    - Đường dẫn đến tài nguyên mà client muốn truy cập hoặc thao tác.

3. **Headers**:
    - **Host**: `example.com`
        - Chỉ định tên miền của server mà yêu cầu đang được gửi đến.
    - **Content-Type**: `application/json`
        - Chỉ định loại nội dung của dữ liệu được gửi trong body, cho biết dữ liệu là định dạng JSON.
    - **Authorization**: `Bearer abc123`
        - Cung cấp thông tin xác thực (token) cho phép client truy cập vào tài nguyên bảo vệ.
    - **Content-Length**: `48`
        - Chỉ định độ dài (số byte) của body trong yêu cầu.

4. **Body**:
   ```json
   {
     "ten": "Laptop",
     "gia": 15000000,
     "tonkho": 10
   }
   ```
    - Nội dung dữ liệu được gửi đến server, chứa thông tin về sản phẩm.

---

### Câu 2: Thành phần trong HTTP Response

**Response:**
```
HTTP/1.1 201 Created
Date: Mon, 10 Apr 2025 07:30:00 GMT
Content-Type: application/json
Location: /api/sanpham/101

{
  "id": 101,
  "ten": "Laptop",
  "gia": 15000000,
  "tonkho": 10
}
```

#### Các thành phần:

1. **Status Line**: `HTTP/1.1 201 Created`
    - Phiên bản HTTP và mã trạng thái của phản hồi.

2. **Headers**:
    - **Date**: `Mon, 10 Apr 2025 07:30:00 GMT`
        - Thời gian mà server đã gửi phản hồi.
    - **Content-Type**: `application/json`
        - Chỉ định loại nội dung của dữ liệu trong body phản hồi, cho biết dữ liệu là định dạng JSON.
    - **Location**: `/api/sanpham/101`
        - Đường dẫn đến tài nguyên mới được tạo, thường được sử dụng trong phản hồi của các yêu cầu tạo mới (POST).

3. **Body**:
   ```json
   {
     "id": 101,
     "ten": "Laptop",
     "gia": 15000000,
     "tonkho": 10
   }
   ```
    - Nội dung dữ liệu phản hồi từ server, chứa thông tin về sản phẩm vừa được tạo.

#### Mã trạng thái 201 Created thuộc nhóm nào?
- Mã trạng thái `201 Created` thuộc nhóm **2xx**, cho biết yêu cầu đã thành công và một tài nguyên mới đã được tạo ra.

---

### Câu 3: Mã trạng thái HTTP khi sản phẩm không tồn tại

Nếu client gửi request `GET /api/sanpham/999` nhưng sản phẩm không tồn tại, mã trạng thái HTTP sẽ được trả về là **404 Not Found**.

#### Giải thích:
- Mã trạng thái **404 Not Found** cho biết rằng server không thể tìm thấy tài nguyên mà client yêu cầu. Điều này thường xảy ra khi đường dẫn không đúng hoặc tài nguyên không tồn tại trên server.

---

### Câu 4: Mã trạng thái 5xx khi server gặp lỗi xử lý không xác định

Khi server gặp lỗi xử lý không xác định, mã trạng thái thường được sử dụng là **500 Internal Server Error**.

#### Giải thích:
- Mã trạng thái **500 Internal Server Error** cho biết rằng đã xảy ra một lỗi không xác định trên server trong quá trình xử lý yêu cầu. Đây là mã trạng thái chung cho các lỗi mà server không thể xử lý hoặc không thể xác định nguyên nhân cụ thể.

---