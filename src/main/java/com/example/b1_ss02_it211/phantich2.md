# Phân tích POST và PUT

## 1. Sự khác nhau giữa POST và PUT

### POST
- Dùng để tạo mới dữ liệu.
- Không có tính idempotent.
- Gửi nhiều lần có thể tạo nhiều bản ghi trùng lặp.

Ví dụ:
POST /api/customers

---

### PUT
- Dùng để cập nhật dữ liệu đã tồn tại.
- Có tính idempotent.
- Gửi nhiều lần vẫn cho cùng kết quả.

Ví dụ:
PUT /api/customers/{id}

---

## 2. Lỗi trong đoạn code

API đang dùng POST cho cả:
- tạo mới
- cập nhật

Khi không tìm thấy ID:

```java
customers.add(customer);
```
hệ thống lại tạo khách hàng mới thay vì báo lỗi.

Điều này gây:

trùng lặp dữ liệu
cập nhật thành tạo mới
lỗi khi người dùng bấm cập nhật nhiều lần
## 3. Cách xử lý đúng
   API POST
   Chỉ dùng để tạo khách hàng mới.
   Tự sinh ID.
   Trả về HTTP 201 CREATED.

Ví dụ:
POST /api/customers

API PUT
Chỉ dùng để cập nhật khách hàng đã tồn tại.
URL phải chứa ID.

Ví dụ:
PUT /api/customers/{id}

Nếu không tìm thấy khách hàng:

trả về HTTP 404 NOT FOUND.
##  4. Kết luận
   POST phù hợp cho tạo mới.
   PUT phù hợp cho cập nhật.
   Tách riêng API giúp tránh dữ liệu trùng lặp và đúng chuẩn RESTful API.
