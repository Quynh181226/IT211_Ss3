Chào bạn, đây là hướng dẫn chi tiết để giải **Bài tập 3: Thực hành với Postman** dựa trên yêu cầu của bạn. Bạn có thể dùng nội dung này để làm báo cáo (kèm theo ảnh chụp màn hình từ máy tính của bạn).

---

# BÁO CÁO KẾT QUẢ: BÀI TẬP 3 - THỰC HÀNH VỚI POSTMAN

**Mục tiêu:** Làm quen với các phương thức HTTP cơ bản (GET, POST, DELETE) và cách quản lý Collection trong Postman.

### Bước 1: Chuẩn bị
*   Mở ứng dụng Postman.
*   Tạo một Workspace mới hoặc sử dụng Workspace hiện tại.

---

### Bước 2: GET tất cả bài viết
*   **Method:** `GET`
*   **URL:** `https://jsonplaceholder.typicode.com/posts`
*   **Thực hiện:** Nhấn **Send**.
*   **Kết quả mong đợi:**
    *   **Status:** `200 OK`.
    *   **Body:** Trả về một mảng JSON chứa 100 đối tượng (từ id 1 đến 100).
    *   **Headers:** Kiểm tra dòng `Content-Type`, giá trị phải là `application/json; charset=utf-8`.

---

### Bước 3: GET một bài viết cụ thể
*   **Method:** `GET`
*   **URL:** `https://jsonplaceholder.typicode.com/posts/1`
*   **Thực hiện:** Nhấn **Send**.
*   **Kết quả mong đợi:**
    *   **Status:** `200 OK`.
    *   **Body:** Chỉ trả về 1 đối tượng duy nhất của bài viết có `id: 1`.

---

### Bước 4: POST tạo bài viết mới
*   **Method:** `POST`
*   **URL:** `https://jsonplaceholder.typicode.com/posts`
*   **Thiết lập Body:**
    1.  Chọn tab **Body**.
    2.  Chọn kiểu **raw**.
    3.  Chọn định dạng **JSON**.
    4.  Nhập nội dung sau:
        ```json
        {
            "title": "Học Web Service với Postman",
            "body": "Đây là nội dung bài viết mới tạo qua API",
            "userId": 1
        }
        ```
*   **Thực hiện:** Nhấn **Send**.
*   **Kết quả mong đợi:**
    *   **Status:** `201 Created` (Thông báo đã tạo thành công).
    *   **Body:** Trả về object vừa gửi kèm theo `id: 101`.

---

### Bước 5: DELETE một bài viết
*   **Method:** `DELETE`
*   **URL:** `https://jsonplaceholder.typicode.com/posts/1`
*   **Thực hiện:** Nhấn **Send**.
*   **Kết quả mong đợi:**
    *   **Status:** `200 OK` (hoặc `204 No Content` tùy hệ thống, nhưng với JSONPlaceholder là 200).
    *   **Body:** Thường trả về một object rỗng `{}`.

---

### Bước 6: Lưu và Xuất Collection
1.  **Lưu Request:** Với mỗi bước trên, nhấn nút **Save** (hoặc `Ctrl + S`).
2.  **Tạo Collection:** Đặt tên là **BaiTap_WebService**.
3.  **Lưu vào Collection:** Đưa tất cả 4 request vừa tạo vào thư mục này.
4.  **Export (Nếu cần nộp file):**
    *   Chuột phải vào tên Collection `BaiTap_WebService`.
    *   Chọn **Export** -> Chọn **Collection v2.1** -> Lưu file `.json` vào máy tính.

---

### Kết quả cần nộp (Gợi ý):
1.  **Mô tả:** (Dùng nội dung các bước ở trên).
2.  **Ảnh chụp màn hình:** Bạn nên chụp lại 4 ảnh tương ứng với 4 Request (GET all, GET 1, POST, DELETE), lưu ý chụp rõ phần **URL**, **Status Code** và **Response Body**.
3.  **File đính kèm:** File `BaiTap_WebService.postman_collection.json` sau khi đã export.

**Lưu ý:** Vì đây là API giả lập (Mock API), nên khi bạn POST hoặc DELETE, dữ liệu trên server sẽ không thực sự thay đổi. Các phản hồi trả về chỉ nhằm mục đích mô phỏng kết quả thành công.