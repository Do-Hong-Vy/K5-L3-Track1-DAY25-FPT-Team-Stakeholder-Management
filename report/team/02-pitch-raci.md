# Bài 2 · Pitch kết luận trước và RACI

## Stakeholder chính

- Người / vai trò: Trưởng Phòng Đào tạo (Champion 1 ở Bài 1, có quyền duyệt pilot và dùng chính thức).
- Mối lo chính: sinh viên làm theo câu trả lời sai quy chế (sai hạn đăng ký, sai học phí), dẫn đến khiếu nại. Phòng Đào tạo là bên phải chịu trách nhiệm và xử lý hậu quả.

## Pitch của nhóm · tối đa nửa trang

- **Kết luận / đề xuất:** Xin chạy pilot chatbot học vụ 4 tuần cho một nhóm sinh viên giới hạn. Chatbot chỉ trả lời từ tài liệu quy chế công khai, mỗi câu kèm trích dẫn, và chỉ mở sau khi đạt ngưỡng trên bộ kiểm thử do chuyên viên Phòng Đào tạo duyệt.
- **Lý do:** (1) Câu trả lời luôn kèm nguồn, sinh viên và chuyên viên kiểm tra được ngay. (2) Câu hỏi ngoài phạm vi hoặc về hồ sơ cá nhân được chuyển về chuyên viên, bot không tự trả lời. (3) Có điều kiện tạm dừng rõ ràng, nên rủi ro nằm trong tầm kiểm soát của Phòng.
- **Bằng chứng:** Chưa có số đo trên câu hỏi thật. Kế hoạch đo: chuyên viên chọn và duyệt đáp án cho khoảng 100 câu hỏi thật (đã ẩn danh) từ hộp thư/hotline. Nhóm chỉ đề xuất mở pilot khi bot đạt **≥ 90% đúng và 100% có trích dẫn** trên bộ này (ngưỡng đề xuất, Phòng chốt lại). Trong pilot, mỗi tuần báo cáo: tỷ lệ đúng trên mẫu chấm lại, số câu chuyển chuyên viên và số phản ánh sai.
- **Việc cần quyết định:** Trưởng Phòng Đào tạo duyệt phạm vi pilot (nhóm sinh viên, 4 tuần, chỉ tài liệu công khai) và cử 1 chuyên viên duyệt đáp án, trước khi nhóm bắt đầu xây bộ kiểm thử.

**Phản biện có khả năng gặp:** "Chỉ một câu trả lời sai về hạn đăng ký môn là sinh viên có thể mất cả học kỳ. 90% đúng vẫn có thể là quá nhiều lỗi."

**Câu trả lời:** Các câu về hạn chót và học phí được đánh dấu "nhạy cảm": bot chỉ trích nguyên văn thông báo và kèm link gốc, không diễn giải. Bộ kiểm thử bắt buộc đúng 100% ở nhóm câu này mới mở pilot. Trong pilot, chỉ cần một lỗi sai quy chế ở nhóm nhạy cảm là team tạm dừng bot trong ngày, sửa xong và chấm lại trước khi mở lại (dòng "Tạm dừng hệ thống" trong RACI).

## RACI · 5–6 dòng

R: thực hiện · A: chịu trách nhiệm cuối · C: tham vấn · I: thông báo. Mỗi dòng đúng một A, ít nhất một R; AI không là A. Với việc của dự án, R và A thuộc team; stakeholder chỉ là A ở quyết định thuộc quyền của họ và cần được xác nhận.

Vai trò trong team: PM (Đỗ Hồng Vỹ), Kỹ sư AI (Đào Quang Huy), Phụ trách dữ liệu & nghiệp vụ (Vũ Văn Chủ).

| Công việc / quyết định | R | A | C | I |
| --- | --- | --- | --- | --- |
| Chốt phạm vi pilot và tiêu chí đánh giá trong team | Phụ trách dữ liệu & nghiệp vụ | PM | Chuyên viên PĐT, Kỹ sư AI | Trưởng PĐT |
| Xây và chấm bộ kiểm thử ~100 câu | Kỹ sư AI, Phụ trách dữ liệu & nghiệp vụ | PM | Chuyên viên PĐT | Trưởng PĐT |
| Chuẩn bị hồ sơ luồng dữ liệu và xin duyệt kết nối | Kỹ sư AI | PM | Bộ phận bảo mật, Phòng CNTT | Trưởng PĐT |
| Theo dõi chỉ số pilot và báo cáo tuần | Phụ trách dữ liệu & nghiệp vụ | PM | Kỹ sư AI | Trưởng PĐT, Chuyên viên PĐT |
| Tạm dừng hệ thống khi trả lời sai quy chế nghiêm trọng hoặc nghi lộ dữ liệu | Kỹ sư AI | PM | Chuyên viên PĐT (xác nhận lỗi) | Trưởng PĐT, Bộ phận bảo mật, Phòng CNTT |
| Xin quyết định dùng chính thức | PM | Trưởng PĐT *(cần xác nhận)* | Bộ phận bảo mật, Chuyên viên PĐT | Kỹ sư AI, Phòng CNTT, Phó hiệu trưởng phụ trách đào tạo |

Ở dòng cuối, PM chuẩn bị hồ sơ, còn Trưởng PĐT chịu trách nhiệm cuối vì đây là quyết định thuộc thẩm quyền của họ. Nhóm cần Trưởng PĐT xác nhận phân công này. Ở dòng tạm dừng, team dừng ngay khi chuyên viên xác nhận đó là lỗi thật (C, hỏi trước), không cần chờ Trưởng PĐT duyệt; Trưởng PĐT được báo sau (I). Riêng trường hợp nghi lộ dữ liệu thì dừng luôn, không cần chờ xác nhận.

Pitch cá nhân 3 câu cho stakeholder khác được làm trong buổi: [phiếu nháp](../working/02-pitch-ca-nhan.md).
