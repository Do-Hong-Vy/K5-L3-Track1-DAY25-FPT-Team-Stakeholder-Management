# Bài 1 · Sơ đồ stakeholder và chiến lược

> Nộp 1 ảnh hoặc 1 trang. Cá nhân liệt kê ít nhất 6 stakeholder, sau đó nhóm thống nhất.
>
> Dự án: chatbot học vụ trả lời câu hỏi sinh viên dựa trên tài liệu Phòng Đào tạo (PĐT), giai đoạn thử nghiệm. Thái độ là nhận định của nhóm, cần xác minh khi gặp trực tiếp.

## Ma trận ảnh hưởng – quan tâm

| | Quan tâm thấp | Quan tâm cao |
| --- | --- | --- |
| **Ảnh hưởng cao** | **Giữ hài lòng:** Phó hiệu trưởng phụ trách đào tạo (ủng hộ), Bộ phận bảo mật / dữ liệu cá nhân (thận trọng), Phòng CNTT (thận trọng) | **Quản lý chặt:** Trưởng Phòng Đào tạo (ủng hộ có điều kiện), Chuyên viên Phòng Đào tạo (thận trọng) |
| **Ảnh hưởng thấp** | **Theo dõi:** Nhà cung cấp LLM API (trung lập) | **Thông tin đầy đủ:** Sinh viên (ủng hộ), Cố vấn học tập (trung lập) |

*Cơ sở xếp:* Phó hiệu trưởng có quyền cao nhất nhưng chỉ theo dõi kết quả, nên thuộc nhóm Giữ hài lòng. Bảo mật và CNTT có quyền chặn kết nối dữ liệu và tích hợp nhưng không dùng sản phẩm hằng ngày. Trưởng PĐT duyệt pilot và chịu trách nhiệm khi trả lời sai. Chuyên viên PĐT là nguồn đáp án và nhận câu hỏi được chuyển: nếu họ không tham gia, pilot không chạy được. Sinh viên và cố vấn học tập bị tác động trực tiếp nhưng không có quyền quyết định.

## Đánh giá và chiến lược

| Người / vai trò | Nhóm · thái độ | Được / mất | Mối lo | Hành động tiếp theo | Khi nào |
| --- | --- | --- | --- | --- | --- |
| Trưởng Phòng Đào tạo · **Champion 1** | Quản lý chặt · ủng hộ có điều kiện | Giảm câu hỏi lặp cho phòng / chịu trách nhiệm nếu bot trả lời sai quy chế | Sinh viên làm theo câu trả lời sai, gây khiếu nại | Trình phạm vi pilot (chỉ tài liệu công khai, mỗi câu có trích dẫn), ngưỡng đúng trên bộ kiểm thử và điều kiện tạm dừng; xin cử 1 chuyên viên duyệt đáp án | Trước khi xây bộ kiểm thử (tuần 1) |
| Phó hiệu trưởng phụ trách đào tạo · **Champion 2** | Giữ hài lòng · ủng hộ | Có kết quả chuyển đổi số để báo cáo / rủi ro uy tín nếu bot sai công khai | Sự cố lan ra ngoài trường | Gửi bản tóm tắt 1 trang về pilot qua Trưởng PĐT, báo kết quả cuối pilot | Khi Trưởng PĐT duyệt; cuối pilot |
| Bộ phận bảo mật / dữ liệu cá nhân · **Thận trọng 1 (có thể Blocker)** | Giữ hài lòng · thận trọng | Kiểm soát luồng dữ liệu rõ hơn / chịu trách nhiệm nếu lộ dữ liệu | Mã sinh viên, họ tên bị gửi ra API bên ngoài | Gửi sơ đồ luồng dữ liệu (lọc thông tin cá nhân trước khi gọi API, không lưu log có định danh); xin duyệt bằng văn bản | Trước khi kết nối cổng sinh viên |
| Chuyên viên Phòng Đào tạo · **Thận trọng 2** | Quản lý chặt · thận trọng | Bớt trả lời câu lặp / thêm việc duyệt đáp án, lo bị đánh giá qua bot | Phải sửa lỗi của bot, bị thay thế | Cùng chọn câu hỏi và duyệt đáp án cho bộ kiểm thử; khẳng định bot chỉ trả lời câu lặp, câu khó chuyển về chuyên viên | Tuần 1, sau đó họp 30 phút mỗi tuần |
| Phòng CNTT | Giữ hài lòng · thận trọng | Quy trình tích hợp rõ / thêm việc vận hành | Ảnh hưởng hiệu năng cổng sinh viên | Gửi yêu cầu tích hợp và kế hoạch giới hạn lưu lượng khi pilot | Trước khi tích hợp |
| Sinh viên | Thông tin đầy đủ · ủng hộ | Có câu trả lời 24/7 / có thể nhận thông tin sai | Câu trả lời sai hạn, sai học phí | Hiện rõ nguồn trích dẫn và nút "chuyển chuyên viên"; thông báo đây là bản thử nghiệm | Khi mở pilot |

*Hai người còn lại:* cố vấn học tập (trung lập) bớt câu hỏi cơ bản nhưng có thể phải đính chính thông tin sai từ bot. Nhà cung cấp LLM API (trung lập) không được hay mất gì trực tiếp; rủi ro cần theo dõi là chi phí và điều khoản dữ liệu.
