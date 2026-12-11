# Bài 1 — Spring Framework, Spring Boot và Auto-Configuration

## Mục tiêu

Sau bài này, bạn có thể:

- Phân biệt vai trò của Spring Framework và Spring Boot.
- Giải thích Spring Boot giúp giảm cấu hình thủ công như thế nào.
- Nhận biết một cấu hình được Spring Boot tự động tạo và một component do ứng dụng tự khai báo.

## 1. Spring Framework và Spring Boot

**Spring Framework** cung cấp các nền tảng như IoC/Dependency Injection, quản lý bean, AOP và Spring MVC. Nó giúp các thành phần ứng dụng phối hợp với nhau mà không phải tự quản lý mọi phụ thuộc.

**Spring Boot** xây dựng trên Spring Framework, giúp tạo và chạy ứng dụng dễ hơn nhờ các lựa chọn mặc định hợp lý, starter dependencies, auto-configuration và embedded server. Boot không thay thế Spring Framework; Boot tự cấu hình nhiều phần Spring dựa trên những gì ứng dụng đang dùng.

Ví dụ trong project này: Spring MVC xử lý request; Spring Boot cấu hình nền tảng web và server nhúng để ứng dụng có thể khởi động mà không cần tự lắp từng thành phần.

## 2. Auto-Configuration là gì?

Khi khởi động, Spring Boot xem xét loại ứng dụng, thư viện có trên classpath và các bean/cấu hình đã được ứng dụng khai báo. Các cấu hình tự động có điều kiện sẽ đăng ký những bean phù hợp nếu ứng dụng chưa cung cấp cấu hình thay thế.

Có thể hình dung:

1. Thêm dependency web vào `pom.xml`.
2. Các lớp Spring MVC và server tương ứng có mặt trên classpath.
3. Spring Boot nhận ra ứng dụng web và cấu hình hạ tầng web cần thiết.
4. Ứng dụng khởi động và endpoint có thể nhận HTTP request.

Đây là mô hình để hiểu ý tưởng; chi tiết điều kiện và bean cụ thể phụ thuộc phiên bản và dependency. Trong project này, phiên bản khai báo là Spring Boot 4.2.0.

## 3. Phân biệt cấu hình tự động và component của ứng dụng

- `@SpringBootApplication` trên `DemoApplication` là điểm cấu hình/khởi động chính. Nó bật cơ chế auto-configuration và component scan quanh package `com.example.demo`.
- `HelloController` có `@RestController` nên được component scan phát hiện và đăng ký như component của ứng dụng.
- Hạ tầng Spring MVC/server là ví dụ về phần Boot có thể tự cấu hình dựa trên dependency và điều kiện phù hợp.

Điểm dễ nhầm: Auto-Configuration không có nghĩa là Boot tự viết controller hoặc endpoint nghiệp vụ cho mình. Controller `/` trong project là do ứng dụng khai báo.

## Ghi chú

- Starter dependency giúp gom các thư viện thường dùng; bản thân việc có starter không đồng nghĩa mọi tính năng đều được bật vô điều kiện.
- Auto-configuration thường có thể được thay thế hoặc điều chỉnh bằng cấu hình/bean của ứng dụng.
- `@SpringBootApplication` không phải toàn bộ Spring Boot. Đây là annotation tiện ích ở lớp ứng dụng, còn nhiều cấu hình xảy ra bên dưới trong quá trình khởi động.

## Thực hành

### Bước 1 — Quan sát ứng dụng hiện tại

1. Chạy `.\mvnw.cmd test`.
2. Chạy `.\mvnw.cmd spring-boot:run`.
3. Gửi GET tới `http://localhost:8080/` bằng trình duyệt hoặc `curl.exe`.
4. Ghi lại response và trả lời:
   - Thành phần nào trong project khai báo endpoint `/`?
   - Dependency web nằm ở đâu?
   - Theo bạn, phần nào là Spring MVC của framework và phần nào là hỗ trợ khởi động/cấu hình của Boot?

Chưa cần sửa code. Khi đã phân biệt được phần do ứng dụng khai báo với hạ tầng do Boot hỗ trợ, chuyển sang bước tiếp theo cùng người hướng dẫn.

### Bước 2 — Thử thay đổi có kiểm soát

Sau khi trao đổi kết quả Bước 1, đổi nội dung response của endpoint hiện có, chạy lại ứng dụng và xác nhận endpoint vẫn hoạt động. Không thêm controller hoặc dependency mới trong bước này.

### Bước 3 — Tự giải thích cơ chế

Mô tả bằng lời luồng từ dependency web trong `pom.xml` đến lúc ứng dụng nhận request. Nêu rõ controller nào do ứng dụng viết và hạ tầng nào Spring Boot hỗ trợ cấu hình.

## Lệnh kiểm tra

```powershell
.\mvnw.cmd test
.\mvnw.cmd spring-boot:run
```

Kết quả mong đợi:

- Test `contextLoads` chạy thành công.
- Ứng dụng khởi động và GET `http://localhost:8080/` trả về `Hello Spring Boot`.

## Tiêu chí tự kiểm tra

- [ ] Nói được Spring Boot xây dựng trên Spring Framework, không thay thế framework.
- [ ] Giải thích được auto-configuration dựa trên classpath và điều kiện.
- [ ] Phân biệt được controller do ứng dụng khai báo với hạ tầng web Boot hỗ trợ cấu hình.
- [ ] Hoàn thành các bước thực hành và trao đổi câu trả lời.

**Trạng thái:** Đang học. Chỉ cập nhật roadmap thành hoàn thành sau khi người học hoàn thành thực hành và câu hỏi kiểm tra.
