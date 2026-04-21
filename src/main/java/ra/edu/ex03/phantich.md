## Phần 1 – Phân tích: application.properties

## Lợi ích của việc đưa cấu hình ra file properties

Việc đưa các thông số như tên bệnh viện, hotline vào `application.properties` thay vì viết cứng trong code mang lại các lợi ích:

- Dễ thay đổi: chỉ cần sửa 1 nơi, không phải tìm trong nhiều file Java
- Tách biệt cấu hình và logic: code sạch, dễ bảo trì
- Linh hoạt theo môi trường: có thể dùng các file cấu hình khác nhau (dev, prod)
- Giảm lỗi: tránh sửa sót khi có nhiều vị trí hard-code

## Kết luận

Sử dụng `application.properties` giúp quản lý cấu hình tập trung, dễ bảo trì và phù hợp với thực tế dự án.