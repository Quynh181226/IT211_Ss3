Dưới đây là hướng dẫn chi tiết để bạn thực hiện bài tập thiết kế API cho hệ thống quản lý sách trong thư viện và sử dụng Mock Server của Postman.

---

## Bài Tập 5: Thiết kế API quản lý thư viện (lý thuyết + mock server)

### 1. Thiết kế các endpoint

#### a. Danh sách các endpoint

| Chức năng                          | HTTP Method | Đường dẫn (URL)                  | Mã trạng thái thành công | Mã trạng thái lỗi  |
|------------------------------------|-------------|----------------------------------|--------------------------|---------------------|
| Lấy danh sách tất cả sách         | GET         | /books                           | 200 OK                   | 500 Internal Server Error (lỗi server) <br> 404 Not Found (nếu không tìm thấy) |
| Lấy chi tiết một sách theo id     | GET         | /books/{id}                     | 200 OK                   | 404 Not Found (sách không tồn tại) <br> 400 Bad Request (id không hợp lệ) |
| Thêm một sách mới                 | POST        | /books                           | 201 Created              | 400 Bad Request (dữ liệu không hợp lệ) <br> 500 Internal Server Error (lỗi server) |
| Cập nhật toàn bộ thông tin sách   | PUT         | /books/{id}                     | 200 OK                   | 404 Not Found (sách không tồn tại) <br> 400 Bad Request (dữ liệu không hợp lệ) |
| Xóa một sách theo id              | DELETE      | /books/{id}                     | 204 No Content           | 404 Not Found (sách không tồn tại) <br> 500 Internal Server Error (lỗi server) |
| Tìm sách theo tác giả             | GET         | /books?author={author}         | 200 OK                   | 404 Not Found (không tìm thấy sách) <br> 400 Bad Request (tác giả không hợp lệ) |

### 2. Ví dụ cụ thể cho 2 request/response

#### a. Thêm một sách mới thành công

**Request:**
```http
POST /books
Content-Type: application/json

{
  "title": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "year": 1925,
  "available": true
}
```

**Response:**
```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": 1,
  "title": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "year": 1925,
  "available": true
}
```

#### b. Tìm sách theo tác giả không có kết quả

**Request:**
```http
GET /books?author=Unknown Author
```

**Response:**
```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "message": "No books found for the specified author."
}
```

### 3. Thực hành trên Postman Mock Server

#### a. Tạo một Mock Server trong Postman

1. Mở Postman và chọn "Mock Server".
2. Chọn "Create a new mock server" và làm theo hướng dẫn để tạo một mock server mới.

#### b. Định nghĩa các endpoint

1. **Lấy danh sách tất cả sách**:
    - **Method**: GET
    - **URL**: `/books`
    - **Response**:
   ```json
   [
     {
       "id": 1,
       "title": "The Great Gatsby",
       "author": "F. Scott Fitzgerald",
       "year": 1925,
       "available": true
     },
     {
       "id": 2,
       "title": "1984",
       "author": "George Orwell",
       "year": 1949,
       "available": false
     }
   ]
   ```

2. **Lấy chi tiết một sách theo id**:
    - **Method**: GET
    - **URL**: `/books/1`
    - **Response**:
   ```json
   {
     "id": 1,
     "title": "The Great Gatsby",
     "author": "F. Scott Fitzgerald",
     "year": 1925,
     "available": true
   }
   ```

3. **Thêm một sách mới**:
    - **Method**: POST
    - **URL**: `/books`
    - **Response**:
   ```json
   {
     "id": 3,
     "title": "To Kill a Mockingbird",
     "author": "Harper Lee",
     "year": 1960,
     "available": true
   }
   ```

4. **Cập nhật toàn bộ thông tin sách**:
    - **Method**: PUT
    - **URL**: `/books/1`
    - **Response**:
   ```json
   {
     "id": 1,
     "title": "The Great Gatsby",
     "author": "F. Scott Fitzgerald",
     "year": 1925,
     "available": false
   }
   ```

5. **Xóa một sách theo id**:
    - **Method**: DELETE
    - **URL**: `/books/1`
    - **Response**:
   ```json
   {
     "message": "Book deleted successfully."
   }
   ```

6. **Tìm sách theo tác giả**:
    - **Method**: GET
    - **URL**: `/books?author=Unknown Author`
    - **Response**:
   ```json
   {
     "message": "No books found for the specified author."
   }
   ```

#### c. Gửi thử từng request đến mock server

- Gửi từng request đến mock server và kiểm tra status code và response có đúng như thiết kế không.

#### d. Lưu collection chứa mock server

- Sau khi hoàn thành, lưu collection chứa mock server và export file .json để nộp.

### 4. Câu hỏi lý thuyết

**Giải thích sự khác nhau giữa PUT và PATCH**:

- **PUT**:
    - Cập nhật toàn bộ tài nguyên. Nếu tài nguyên không tồn tại, PUT thường được sử dụng để tạo mới tài nguyên đó.
    - Ví dụ: Cập nhật thông tin một sách với tất cả các trường.

- **PATCH**:
    - Cập nhật một phần của tài nguyên. Chỉ gửi các trường cần cập nhật mà không cần gửi toàn bộ tài nguyên.
    - Ví dụ: Chỉ cập nhật trạng thái có sẵn của sách mà không cần gửi lại các thông tin khác.

**Nên dùng PUT hay PATCH trong bài tập cập nhật sách?**:
- Nên dùng **PATCH** vì thường trong cập nhật thông tin sách, không phải tất cả các trường đều cần thay đổi. Chúng ta chỉ cần thay đổi một vài trường như `available` mà không cần gửi lại toàn bộ thông tin sách.

---

### Hình thức nộp

- **File Word/PDF** cho phần lý thuyết + ảnh chụp.
- **File export collection Postman** (.json) cho mock server.