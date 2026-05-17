# Tối ưu và Kiểm soát API Quản lý Kho hàng

## 1. Vai trò của HTTP Status Codes

HTTP Status Codes giúp client biết chính xác kết quả xử lý request.

Ví dụ:
- 200 OK → Thành công
- 201 CREATED → Tạo mới thành công
- 204 NO CONTENT → Xóa thành công
- 404 NOT FOUND → Không tìm thấy dữ liệu

Việc sử dụng status code giúp:
- API rõ ràng và dễ kiểm soát
- Client xử lý lỗi chính xác
- Dễ debug và tích hợp hệ thống

---

## 2. Tác hại của việc trả về null

Nếu API trả về:

```java
return null;