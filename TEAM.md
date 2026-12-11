# Thông tin nhóm

- Tên nhóm: FPT
- Trưởng nhóm và tài khoản GitHub: Đỗ Hồng Vỹ (`Do-Hong-Vy`)
- Tên dự án, mô tả ngắn và giai đoạn hiện tại: Chatbot học vụ, trả lời câu hỏi của sinh viên về quy chế, học phí, đăng ký môn dựa trên tài liệu Phòng Đào tạo, có trích dẫn nguồn. Giai đoạn: thử nghiệm (demo nội bộ, chưa mở cho sinh viên thật).
- Link repo chung của nhóm: https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
| ---: | --- | --- | --- | --- |
| 1 | Đỗ Hồng Vỹ | [điền] | Trưởng nhóm | Setup dự án, điều phối nhóm, chủ trì Bài 2 (Pitch & RACI), chốt nộp bài |
| 2 | Vũ Văn Chủ | 2A202603873 | Thành viên | Chủ trì Bài 1 (Stakeholder) & Bài 4 (Team Health & Growth Plan), rà soát Bài 2 |
| 3 | Đào Quang Huy | 2A202603642 | Thành viên | Chủ trì Bài 3 (Thiết kế AI team), hỗ trợ Bài 1 (kỹ thuật/bảo mật), QA toàn bài |

## Sử dụng AI

Khai báo theo [quy tắc dùng AI](RULES.md#sử-dụng-ai). Nếu không dùng, ghi "Không dùng".

| Công cụ | Dùng vào việc gì | Nhóm đã kiểm tra thế nào |
| --- | --- | --- |
| Claude Code (Đào Quang Huy) | Soạn nháp README (chuẩn bị dự án), Bài 1–4, danh sách stakeholder kỹ thuật, checklist QA | Đối chiếu từng bài với RUBRIC; cả nhóm rà lại bối cảnh và phân vai; không dùng số liệu chưa đo, chỗ chưa có số ghi rõ là giả định kèm cách đo |
| Codex / ChatGPT (hỗ trợ Vũ Văn Chủ) | Đọc dự án, soạn pitch và danh sách stakeholder, đề xuất điểm Team Health, rà RACI và cập nhật phần việc cá nhân | Đối chiếu README, TASK, RULES và RUBRIC; điểm đề xuất chờ Chủ xác nhận, không coi là kết quả đo |
| [điền] | [điền] | [điền] |

## INDIVIDUAL · Đóng góp cá nhân

Mỗi thành viên thêm một mục theo mẫu sau.

### DoHongVy-[MSSV]

- Công việc đã làm và phần bài phụ trách [điền]
- Bằng chứng đóng góp, chẳng hạn tên file hoặc link commit [điền]
- Điều đã học hoặc cách áp dụng vào dự án [điền]

### VuVanChu-2A202603873

- Công việc: phụ trách Bài 1 và Bài 4; chuẩn bị danh sách stakeholder, pitch cá nhân và điểm Team Health đề xuất; rà soát RACI Bài 2 theo rubric. Điểm cá nhân cần Chủ xác nhận; phần tổng hợp Bài 4 chờ đủ điểm và trao đổi nhóm.
- Bằng chứng: [danh sách stakeholder và rà RACI](report/working/01-stakeholder-goi-y-chu.md), [pitch cá nhân](report/working/02-pitch-ca-nhan.md), [điểm Team Health](report/working/04-diem-ca-nhan.md).
- Điều rút ra từ rà soát: cần xác định đúng người có quyền quyết định và người thực hiện trong RACI; chất lượng chatbot phải được kiểm thử bằng đáp án do chuyên viên nghiệp vụ duyệt trước khi mở pilot.

### DaoQuangHuy-2A202603642

- Công việc đã làm và phần bài phụ trách: soạn bản nháp đầu cho README (chuẩn bị dự án), Bài 1, Bài 2 và Bài 4 để các thành viên phụ trách rà và chỉnh; chủ trì Bài 3 (chọn kiến trúc tập trung, team stream-aligned, sơ đồ vai trò có/thiếu hiện tại và sau 6 tháng, thứ tự bổ sung 3 vị trí). Đề xuất 7 stakeholder mảng kỹ thuật, dữ liệu, bảo mật cho Bài 1. Viết pitch 3 câu cho bộ phận bảo mật, tự chấm Team Health, lập checklist QA rà chéo 4 bài theo RUBRIC.
- Bằng chứng đóng góp: [README.md](README.md), [Bài 1](report/team/01-stakeholder.md), [Bài 2](report/team/02-pitch-raci.md), [Bài 3](report/team/03-ai-team.md), [Bài 4](report/team/04-team-health-growth.md), [report/working/01-stakeholder-goi-y-huy.md](report/working/01-stakeholder-goi-y-huy.md), [report/working/qa-checklist-huy.md](report/working/qa-checklist-huy.md), dòng của Huy trong [02-pitch-ca-nhan.md](report/working/02-pitch-ca-nhan.md) và [04-diem-ca-nhan.md](report/working/04-diem-ca-nhan.md). Commit trên nhánh `feat/huy-bai3-qa`.
- Điều đã học hoặc cách áp dụng vào dự án: thứ tự tuyển phải đi theo trở ngại đang chặn dự án. Ở đây chưa có người nghiệp vụ duyệt đáp án thì chưa đo được chất lượng, nên vị trí đó phải đứng trước kỹ sư triển khai. Bảo mật có quyền chặn dù ít quan tâm, nên phải gửi luồng dữ liệu cho họ duyệt trước khi kết nối dữ liệu thật.
