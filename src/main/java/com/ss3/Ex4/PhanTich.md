Dưới đây là hướng dẫn chi tiết để bạn thực hiện hai bài tập về Web Service với Spring Boot và thiết kế API cho hệ thống quản lý thư viện.

---

## Bài Tập 4: Khởi tạo dự án Web Service với Spring Boot (trả JSON/XML)

### Bước 1: Tạo một project Spring Boot

1. **Truy cập Spring Initializr**: [https://start.spring.io/](https://start.spring.io/)
2. **Chọn các thông số sau**:
    - Project: **Maven Project**
    - Language: **Java**
    - Spring Boot: **3.2.x**
    - Group: `com.example`
    - Artifact: `sinhvienservice`
    - Dependencies:
        - **Spring Web**
        - **Jackson Dataformat XML**

3. **Tải xuống và giải nén dự án**.

### Bước 2: Tạo class SinhVien

Tạo một class `SinhVien` trong package `com.example.sinhvienservice.model`.

```java
package com.example.sinhvienservice.model;

public class SinhVien {
    private String maSV;
    private String hoTen;
    private double diemTB;

    // Constructor mặc định
    public SinhVien() {}

    // Constructor đầy đủ
    public SinhVien(String maSV, String hoTen, double diemTB) {
        this.maSV = maSV;
        this.hoTen = hoTen;
        this.diemTB = diemTB;
    }

    // Getters và Setters
    public String getMaSV() { return maSV; }
    public void setMaSV(String maSV) { this.maSV = maSV; }
    public String getHoTen() { return hoTen; }
    public void setHoTen(String hoTen) { this.hoTen = hoTen; }
    public double getDiemTB() { return diemTB; }
    public void setDiemTB(double diemTB) { this.diemTB = diemTB; }
}
```

### Bước 3: Tạo RestController

Tạo một class `SinhVienController` trong package `com.example.sinhvienservice.controller`.

```java
package com.example.sinhvienservice.controller;

import com.example.sinhvienservice.model.SinhVien;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

import java.util.ArrayList;
import java.util.List;

@RestController
public class SinhVienController {

    @GetMapping(value = "/sinhvien", produces = {"application/json", "application/xml"})
    public List<SinhVien> getAllSinhVien() {
        List<SinhVien> sinhVienList = new ArrayList<>();
        sinhVienList.add(new SinhVien("SV001", "Nguyễn Văn A", 8.5));
        sinhVienList.add(new SinhVien("SV002", "Trần Thị B", 9.0));
        sinhVienList.add(new SinhVien("SV003", "Lê Văn C", 7.5));
        return sinhVienList;
    }
}
```

### Bước 4: Chạy ứng dụng

1. **Chạy ứng dụng trên cổng 8080**: Mở terminal và điều hướng đến thư mục dự án, chạy lệnh:
   ```bash
   mvn spring-boot:run
   ```

### Bước 5: Kiểm tra bằng Postman

1. **Gửi request GET với header Accept: application/json**:
    - URL: `http://localhost:8080/sinhvien`
    - Header: `Accept: application/json`
    - Kết quả: Nhận được danh sách sinh viên dưới dạng JSON.

2. **Gửi request GET với header Accept: application/xml**:
    - URL: `http://localhost:8080/sinhvien`
    - Header: `Accept: application/xml`
    - Kết quả: Nhận được danh sách sinh viên dưới dạng XML.

3. **Gửi request GET không có header Accept**:
    - URL: `http://localhost:8080/sinhvien`
    - Kết quả: Nhận được danh sách sinh viên dưới dạng JSON (mặc định).

### Bước 6: Nộp bài

1. **Mã nguồn của dự án**: Tạo file .zip hoặc upload lên GitHub/GitLab.
2. **Ảnh chụp màn hình Postman cho cả 3 trường hợp**: (JSON, XML, mặc định).

---

## Bài Tập 5: Thiết kế API quản lý thư viện (lý thuyết + mock server)

### 1. Thiết kế các endpoint

| Chức năng                        | HTTP Method | Đường dẫn (URL)                  | Mã trạng thái thành công | Mã trạng thái lỗi  |
|----------------------------------|-------------|----------------------------------|--------------------------|---------------------|
| Lấy danh sách tất cả sách       | GET         | /books                           | 200 OK                   | 500 Internal Server Error (lỗi server) <br> 404 Not Found (nếu không tìm thấy) |
| Lấy chi tiết một sách theo id   | GET         | /books/{id}                     | 200 OK                   | 404 Not Found (sách không tồn tại) <br> 400 Bad Request (id không hợp lệ) |
| Thêm một sách mới               | POST        | /books                           | 201 Created              | 400 Bad Request (dữ liệu không hợp lệ) <br> 500 Internal Server Error (lỗi server) |
| Cập nhật toàn bộ thông tin sách | PUT         | /books/{id}                     | 200 OK                   | 404 Not Found (sách không tồn tại) <br> 400 Bad Request (dữ liệu không hợp lệ) |
| Xóa một sách theo id            | DELETE      | /books/{id}                     | 204 No Content           | 404 Not Found (sách không tồn tại) <br> 500 Internal Server Error (lỗi server) |
| Tìm sách theo tác giả           | GET         | /books?author={author}         | 200 OK                   | 404 Not Found (không tìm thấy sách) <br> 400 Bad Request (tác giả không hợp lệ) |

### 2. Ví dụ cụ thể cho 2 request/response

#### Thêm một sách mới thành công

**Request:**
```json
POST /books
{
  "title": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "year": 1925,
  "available": true
}
```

**Response:**
```json
{
  "id": 1,
  "title": "The Great Gatsby",
  "author": "F. Scott Fitzgerald",
  "year": 1925,
  "available": true
}
```

#### Tìm sách theo tác giả không có kết quả

**Request:**
```
GET /books?author=Unknown Author
```

**Response:**
```json
{
  "message": "No books found for the specified author."
}
```

### 3. Thực hành trên Postman Mock Server

1. **Tạo một Mock Server trong Postman**:
    - Mở Postman, chọn "Mock Server", tạo một mock server mới.

2. **Định nghĩa các endpoint**:
    - Tạo các request mẫu cho các endpoint đã thiết kế ở câu 1 và định nghĩa phản hồi giả định cho từng endpoint.

3. **Gửi thử từng request đến mock server**:
    - Kiểm tra status code và response có đúng như thiết kế không.

4. **Lưu collection chứa mock server**:
    - Export file .json của collection để nộp.

### 4. Câu hỏi lý thuyết

**Sự khác nhau giữa PUT và PATCH**:

- **PUT**:
    - Cập nhật toàn bộ tài nguyên. Nếu tài nguyên không tồn tại, PUT thường được sử dụng để tạo mới tài nguyên đó.
    - Ví dụ: Cập nhật thông tin một sách với tất cả các trường.

- **PATCH**:
    - Cập nhật một phần của tài nguyên. Chỉ gửi các trường cần cập nhật mà không cần gửi toàn bộ tài nguyên.
    - Ví dụ: Chỉ cập nhật trạng thái có sẵn của sách mà không cần gửi lại các thông tin khác.

**Nên dùng PUT hay PATCH trong bài tập cập nhật sách?**:
- Nên dùng **PATCH** vì thường trong cập nhật thông tin sách, không phải tất cả các trường đều cần thay đổi. Chúng ta chỉ cần thay đổi một vài trường như `available` mà không cần gửi lại toàn bộ thông tin sách.

---