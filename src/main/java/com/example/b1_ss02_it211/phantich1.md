products là một List<Product>.
Khi gọi .toString(), Java sẽ:

Chuyển danh sách thành chuỗi text thông thường
Không tạo JSON hợp lệ
Gọi toString() mặc định của từng object Product

Kết quả trả về sẽ có dạng kiểu như:

[ProductController$Product@1a2b3c, ProductController$Product@4d5e6f]

Hoặc nếu override toString() thì cũng chỉ là chuỗi text:

[id=HP001, name=Áo thun, price=199.0]

Đây không phải JSON hợp lệ, nên:

Frontend
Mobile app
Postman
JavaScript fetch/Axios

không thể parse dữ liệu bằng JSON.parse().