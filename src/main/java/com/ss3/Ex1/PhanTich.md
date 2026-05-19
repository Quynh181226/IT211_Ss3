Dưới đây là phần trả lời cho bài tập về lý thuyết tổng quan về Web Service và định dạng dữ liệu.

---

### Câu 1: Khái niệm Web Service

**Web Service** là một phương thức giao tiếp giữa các ứng dụng thông qua Internet, cho phép các hệ thống khác nhau (thường được viết bằng các ngôn ngữ lập trình khác nhau) tương tác với nhau. Web Service sử dụng các giao thức mạng, thường là HTTP, để truyền tải dữ liệu và thực hiện các thao tác.

**Ví dụ thực tế**: Một ứng dụng di động muốn hiển thị thông tin thời tiết có thể sử dụng Web Service của một dịch vụ thời tiết. Ứng dụng sẽ gửi yêu cầu đến Web Service và nhận dữ liệu thời tiết dưới dạng JSON hoặc XML để hiển thị cho người dùng.

---

### Câu 2: Bảng so sánh giữa SOAP và REST

| Tiêu chí                     | SOAP                                      | REST                                      |
|------------------------------|-------------------------------------------|-------------------------------------------|
| Giao thức truyền tải         | Giao thức độc lập (thường sử dụng HTTP, SMTP) | Thường sử dụng HTTP                       |
| Định dạng dữ liệu chính      | XML                                       | JSON (thường) và XML                     |
| Trạng thái (stateful/stateless) | Thường là stateful (có thể duy trì trạng thái) | Stateless (không duy trì trạng thái)     |
| Tính dễ dàng triển khai      | Khó hơn do yêu cầu cấu hình phức tạp và chuẩn mực cao | Dễ dàng hơn, dễ dàng sử dụng HTTP methods (GET, POST, PUT, DELETE) |

---

### Câu 3: Chuyển đổi JSON sang XML

Dữ liệu JSON:

```json
{
  "sinhvien": {
    "maso": "SV001",
    "hoten": "Nguyễn Văn A",
    "diem": [8.5, 7.0, 9.0]
  }
}
```

Dữ liệu XML tương ứng:

```xml
<sinhvien>
    <maso>SV001</maso>
    <hoten>Nguyễn Văn A</hoten>
    <diem>8.5</diem>
    <diem>7.0</diem>
    <diem>9.0</diem>
</sinhvien>
```

---

### Câu 4: Ưu điểm của JSON so với XML trong truyền tải dữ liệu qua Web Service

1. **Nhẹ hơn và dễ đọc hơn**: JSON có cú pháp ngắn gọn hơn XML, giúp giảm kích thước dữ liệu truyền tải và dễ dàng hơn cho con người đọc và hiểu.

2. **Tương thích tốt với JavaScript**: JSON có thể được phân tích cú pháp trực tiếp trong JavaScript mà không cần phải sử dụng thư viện bổ sung, điều này làm cho việc tích hợp với ứng dụng web trở nên dễ dàng hơn.

---