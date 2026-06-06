Phần 1 - Phân tích logic: Thách thức khi kiểm thử hệ thống nhiều Service
Khi hệ thống mở rộng thành các service độc lập (UserService, BookingService, NotificationService), việc kiểm thử đối mặt với nhiều thách thức mới:

Sự phụ thuộc lẫn nhau: Một luồng đặt lịch (Booking) cần gọi đến UserService để xác thực và NotificationService để gửi thông báo. Lỗi mạng, timeout hoặc định dạng dữ liệu sai lệch giữa các service sẽ làm sập toàn bộ luồng.

Tại sao Unit Test là chưa đủ? Unit Test hoạt động trong môi trường cô lập, sử dụng Mock để giả lập các service khác. Nếu UserService thay đổi cấu trúc dữ liệu trả về (ví dụ: đổi tên trường userId thành id), Unit Test của BookingService vẫn Pass (vì nó đang dùng bản Mock cũ), nhưng khi chạy thực tế hệ thống sẽ Crash.

Vai trò của các loại kiểm thử bổ sung:

Integration Test (Kiểm thử tích hợp): Đảm bảo các thành phần bên trong một service (Controller, Service, Repository) hoặc giữa service với Database hoạt động trơn tru với nhau mà không dùng Mock toàn bộ.

API Test (Kiểm thử giao tiếp API): Đóng vai trò như một client gọi thực tế vào các endpoint REST để kiểm chứng mã trạng thái (Status Code), cấu trúc JSON trả về và hiệu năng, đảm bảo "hợp đồng giao tiếp" (API Contract) giữa các service được tôn trọng.

End-to-End Test (E2E Test - Kiểm thử đầu cuối): Mô phỏng hành vi của người dùng thực tế từ đầu đến cuối (User đăng nhập -> Đặt lịch -> Nhận email thành công). Nó đảm bảo hệ thống mang lại giá trị nghiệp vụ đúng như mong đợi.

Phần 2 - Báo cáo: Chiến lược kiểm thử hệ thống Booking Service
1. Mô hình Test Pyramid (Kim tự tháp kiểm thử)
   Để đảm bảo tốc độ phát triển và tối ưu chi phí, hệ thống sẽ áp dụng mô hình Test Pyramid với tỷ lệ phân bổ như sau:

Tầng đáy - Unit Test (~70 - 80%): Viết nhiều nhất, chạy cực nhanh, bao phủ mọi logic tính toán chi tiết và các rẽ nhánh phức tạp.

Tầng giữa - Integration/API Test (~15 - 20%): Đảm bảo database hoạt động đúng, các API Endpoint nhận/trả dữ liệu chuẩn xác. Chạy chậm hơn tầng đáy một chút.

Tầng đỉnh - E2E Test (~5%): Chỉ viết cho các luồng nghiệp vụ cốt lõi nhất (như luồng Booking thành công). Việc bảo trì E2E rất tốn kém và chạy chậm nên cần giới hạn số lượng.

2. Bộ công cụ (Tech Stack) kiểm thử đề xuất
   Hệ thống sử dụng hệ sinh thái Spring Boot với các công cụ mạnh mẽ:

JUnit 5: Nền tảng cốt lõi để chạy và tổ chức các test cases.

Mockito: Dùng trong Unit Test để làm "giả" (mock) các dependency (như giả lập hàm gửi email để không tốn tiền gửi thật).

AssertJ: Viết các câu lệnh kiểm chứng (assertion) dễ đọc, trôi chảy (ví dụ: assertThat(user.getName()).isEqualTo("Admin")).

Spring Boot Test & @WebMvcTest / @DataJpaTest: * @WebMvcTest: Dùng để test riêng tầng Controller (API routing, validate đầu vào) mà không cần load toàn bộ ứng dụng.

@DataJpaTest: Dùng để test riêng tầng Repository, xác minh các câu query SQL gọi xuống Database.

REST Assured: Sử dụng trong API Test, tự động hóa việc gọi các HTTP request (GET, POST) và verify cấu trúc JSON trả về.

3. Kiểm soát chất lượng tự động với JaCoCo
   Cách sử dụng: Tích hợp plugin JaCoCo vào công cụ build (Maven/Gradle). Sau mỗi lần chạy test, JaCoCo sẽ xuất báo cáo (HTML/XML) hiển thị rõ dòng code/nhánh logic nào chưa được test.

Lý do cần ngưỡng tối thiểu (80% Line, 70% Branch): Đây là "chốt chặn" an toàn. Nó ép buộc lập trình viên khi làm tính năng mới phải viết kèm Test case. Nếu coverage tụt xuống dưới ngưỡng này, hệ thống sẽ báo lỗi (Build Failed), ngăn chặn code kém chất lượng được đẩy lên môi trường thật.

4. Chiến lược kiểm thử giao tiếp API giữa các Service
   Thay vì phụ thuộc vào việc gọi service thực tế (dễ bị chập chờn mạng), hệ thống sẽ:

Sử dụng REST Assured để viết các bộ kiểm thử tự động, verify đầu ra của UserService và NotificationService.

Sử dụng cơ chế giả lập HTTP Server (như WireMock) trong lúc test BookingService để giả lập các phản hồi (Success, Timeout, 500 Error) từ các service vệ tinh, đảm bảo BookingService có cơ chế xử lý lỗi/rollback an toàn.

5. Tự động hóa với quy trình CI/CD
   Để giảm sự phụ thuộc vào kiểm thử thủ công và phát hiện lỗi sớm:

Tích hợp lệnh test (ví dụ: mvn clean verify) vào 파peline CI/CD (như GitHub Actions, GitLab CI hoặc Jenkins).

Quy trình chuẩn: Mỗi khi lập trình viên tạo Pull Request (PR) để gộp code, CI Server sẽ tự động kéo code về -> Compile -> Chạy toàn bộ Unit/Integration Test -> Chạy báo cáo JaCoCo.

Nếu bất kỳ Test case nào failed hoặc Coverage không đạt, nút "Merge" sẽ bị vô hiệu hóa. Quản lý chất lượng giờ đây hoàn toàn tự động và minh bạch.