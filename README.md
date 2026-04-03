# Bagisto Headless - Nguyễn Văn Công

## 1. Ảnh minh chứng

### Danh sách sản phẩm trong Admin
![Admin](images/admin-products.png)

### Query GraphQL + Console
![GraphQL](images/graphql-query.png)

### Frontend hiển thị sản phẩm
![Frontend](images/frontend.png)

---

## 2. Câu hỏi

### Câu 1
GraphQL giúp giảm payload vì chỉ trả về các trường dữ liệu cần thiết, trong khi REST API thường trả về toàn bộ dữ liệu của resource. Trong bài này, em chỉ lấy các trường như id, name, price nên dữ liệu nhẹ hơn và tối ưu hơn.

### Câu 2
Em sẽ sử dụng Mutation vì đây là hành động thay đổi dữ liệu. Query chỉ dùng để lấy dữ liệu, còn Mutation dùng để cập nhật, thêm hoặc xóa dữ liệu. Việc thay đổi giá sản phẩm là cập nhật dữ liệu nên phải dùng Mutation.