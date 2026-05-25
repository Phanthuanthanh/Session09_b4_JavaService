# Phân tích: Sự khác biệt về mục đích cấu hình Log giữa Dev và Prod

1. **Môi trường Dev (Development):** - **Mục đích:** Hỗ trợ lập trình viên dò lỗi (debug) theo thời gian thực ngay trong lúc viết code.
    - **Đặc thù:** Cần hiển thị log ngay lập tức trên màn hình Console để dễ quan sát. Yêu cầu cấp độ log chi tiết (`DEBUG` hoặc `TRACE`) để theo dõi sát sao từng biến số, câu lệnh SQL hoặc luồng chạy của logic. Tốc độ hệ thống không phải là ưu tiên hàng đầu.

2. **Môi trường Prod (Production):**
    - **Mục đích:** Lưu trữ bằng chứng, dấu vết giao dịch và hỗ trợ điều tra nguyên nhân khi hệ thống gặp sự cố thực tế.
    - **Đặc thù:** Tuyệt đối không in ra Console để tránh gây nghẽn cổ chai làm chậm hệ thống. Log bắt buộc phải ghi ra file vật lý. Chỉ giữ lại những thông tin quan trọng (`INFO`, `WARN`, `ERROR`) để tránh làm phình to ổ cứng. Bắt buộc phải có cơ chế tự động xoay vòng (Rotation) - cắt nhỏ file khi quá nặng (ví dụ >10MB) và xóa file cũ (quá 30 ngày) để đảm bảo Server không bao giờ bị sập do đầy bộ nhớ.