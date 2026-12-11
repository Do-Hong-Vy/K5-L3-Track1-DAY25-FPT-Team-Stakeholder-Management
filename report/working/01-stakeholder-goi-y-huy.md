# Nháp · Stakeholder gợi ý từ Đào Quang Huy (CP1 cá nhân)

> Gửi Vũ Văn Chủ để tổng hợp vào [Bài 1](../team/01-stakeholder.md). Tập trung vào mảng kỹ thuật, dữ liệu, vận hành, bảo mật. Bối cảnh giả định giống [Bài 3](../team/03-ai-team.md); thái độ là dự đoán, cần xác minh khi gặp.

| # | Stakeholder | Nhóm vai trò (CP1.1) | Ảnh hưởng · Quan tâm (dự đoán) | Thái độ (dự đoán) | Được / mất | Mối lo |
| ---: | --- | --- | --- | --- | --- | --- |
| 1 | Trưởng Phòng Đào tạo | Người quyết định / dừng | Cao · Cao | Ủng hộ có điều kiện | Giảm tải câu hỏi lặp / chịu trách nhiệm nếu bot trả lời sai quy chế | Sinh viên làm theo câu trả lời sai |
| 2 | Chuyên viên Phòng Đào tạo | Nguồn dữ liệu, người bị tác động | Thấp–TB · Cao | Thận trọng | Bớt trả lời câu lặp / thêm việc duyệt đáp án | Phải sửa lỗi của bot, bị so sánh |
| 3 | Sinh viên | Người dùng trực tiếp | Thấp · Cao | Ủng hộ | Có câu trả lời 24/7 / có thể nhận thông tin sai | Câu trả lời sai hạn, sai học phí |
| 4 | Phòng CNTT (quản trị cổng sinh viên) | Kỹ thuật | Cao · Thấp | Thận trọng | Có quy trình tích hợp rõ / thêm việc vận hành, chịu sự cố | Ảnh hưởng hiệu năng và ổn định cổng |
| 5 | Bộ phận bảo mật / phụ trách dữ liệu cá nhân | Bảo mật | Cao · Thấp | Thận trọng (có thể là Blocker) | Kiểm soát luồng dữ liệu / chịu trách nhiệm khi lộ dữ liệu | Dữ liệu sinh viên gửi ra API bên ngoài |
| 6 | Nhà cung cấp LLM API | Kỹ thuật (bên ngoài) | TB · Thấp | Trung lập | Có khách hàng / không | Không áp dụng; rủi ro là chi phí và điều khoản dữ liệu |
| 7 | Cố vấn học tập | Người bị tác động | Thấp · TB | Trung lập | Bớt câu hỏi cơ bản / sinh viên đến với hiểu sai từ bot | Phải đính chính thông tin sai |

**Đề xuất cho Bài 1:** Bảo mật (#5) và Phòng CNTT (#4) nằm ô *Giữ hài lòng*: có quyền chặn triển khai nhưng ít quan tâm hằng ngày. Bảo mật là ứng viên Top Thận trọng/Blocker. Hành động đề xuất: gửi sơ đồ luồng dữ liệu (không gửi mã sinh viên, họ tên ra API) trước khi kết nối dữ liệu thật.
