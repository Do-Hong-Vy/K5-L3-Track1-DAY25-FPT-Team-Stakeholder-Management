# QA · Rà chéo logic toàn bài (Đào Quang Huy)

> Chạy lại checklist này sau khi Bài 1, 2, 4 đã điền xong. Đánh `[x]` khi đạt; ghi chỗ cần sửa và báo người phụ trách file.

## 1. Vai trò khớp xuyên suốt

Tên vai trò phải giống nhau ở cả 4 bài (dùng đúng chữ trong Bài 3).

| Vai trò | Bài 1 (stakeholder) | Bài 2 (RACI) | Bài 3 (có/thiếu) | Bài 4 (năng lực / vị trí) |
| --- | --- | --- | --- | --- |
| Trưởng Phòng Đào tạo | Người quyết định | A dòng "Xin quyết định dùng chính thức" | Bên ngoài team | — |
| Chuyên viên Phòng Đào tạo | Nguồn dữ liệu / bị tác động | C | Thiếu, ưu tiên 1 (hợp tác) | Ứng viên "vị trí cần hỗ trợ" |
| Bảo mật / dữ liệu cá nhân | Thận trọng/Blocker | C dòng xin dùng chính thức | Hợp tác theo đợt | — |
| Phòng CNTT | Kỹ thuật | C hoặc I | Bên ngoài team | — |
| PM / Trưởng dự án | Team | A các việc nội bộ, A "Tạm dừng hệ thống" | Có | Ứng viên năng lực Business |
| Kỹ sư AI | Team | R bộ kiểm thử, R tạm dừng | Có | Ứng viên năng lực Technical/Governance |
| Kỹ sư triển khai & tích hợp | — | — | Thiếu, ưu tiên 2 | — |

- [x] Bài 1 có đủ: người quyết định, người dùng, nguồn dữ liệu, người bị tác động, kỹ thuật **hoặc** bảo mật (CP1.1, +1đ)
- [x] Stakeholder chính ở Bài 2 có trong Bài 1, mối lo giống nhau
- [x] Mọi tên trong RACI Bài 2 đều xuất hiện ở Bài 1 hoặc Bài 3
- [x] Vị trí cần tuyển/hỗ trợ ở Bài 4 khớp một vai trò "thiếu" ở Bài 3

## 2. Luật RACI (Bài 2)

- [x] 5–6 dòng, có "Tạm dừng hệ thống" và "Xin quyết định dùng chính thức"
- [x] Mỗi dòng đúng **1 A**, A là người, AI không là A
- [x] Mỗi dòng ≥ 1 R
- [x] Việc nội bộ: R và A thuộc team; stakeholder chỉ là A ở quyết định thuộc quyền của họ, có ghi "cần xác nhận"
- [x] C (hỏi trước) và I (báo sau) không bị dùng lẫn

## 3. Giới hạn định dạng

- [x] Bài 1: 1 trang hoặc 1 ảnh `report/team/01-stakeholder.png` có link
- [x] Bài 2: pitch chính ≤ nửa trang
- [x] Bài 3: 1 trang hoặc 1 slide (sơ đồ Mermaid hiển thị được trên GitHub)
- [x] Bài 4: 1 trang, có điểm của đủ 3 người trong `04-diem-ca-nhan.md`

## 4. Hoàn thiện chung

- [x] README "Chuẩn bị dự án" đã điền; bối cảnh giả định ở Bài 3 đã sửa theo đề tài nhóm chốt
- [x] TEAM.md: đủ MSSV, bảng Sử dụng AI, 3 mục INDIVIDUAL
- [x] Không có `.env`, API key, dữ liệu cá nhân thật
- [x] Không có số liệu bịa: số nào chưa đo phải ghi là giả định kèm cách đo

## Kết quả rà lần 1 (Đào Quang Huy)

- Bài 1–3 và README đã khớp vai trò theo bảng mục 1. Pitch chính khoảng 245 từ (dưới nửa trang). RACI 6 dòng, đạt cả 5 luật.
- Không tìm thấy `.env`, key, token hay dữ liệu cá nhân thật trong repo.
- **Còn mở:** điểm Team Health của Vỹ và Chủ, nên Bài 4 chưa có trung bình, khoảng thấp–cao và chỗ lệch. TEAM.md còn thiếu MSSV và mục INDIVIDUAL của Vỹ và Chủ. Hai người cần xác nhận việc được giao trong kế hoạch 30 ngày. Đề tài và phần chung đã chốt ngày 11/12/2026.

## Kết quả rà lần 2 · bản cuối (11/12/2026)

- Bài 4 có đủ điểm của 3 người. Đã kiểm tra lại phép tính: trung bình 2,7 / 3,0 / 4,0 / 2,3, khoảng thấp–cao đúng; *Tinh thần team* (3–5) đúng là chỗ lệch lớn nhất. Kế hoạch 30 ngày và năng lực/vị trí cần hỗ trợ khớp Bài 3.
- TEAM.md có đủ MSSV của 3 người, 3 dòng khai báo AI và 3 mục INDIVIDUAL.
- Danh sách stakeholder cá nhân của Vỹ và Chủ khớp Bài 1; pitch cá nhân của 3 người chọn 3 stakeholder khác nhau, đều khác stakeholder chính.
- Không có `.env`, key, token trong repo.
- Chủ đã xác nhận việc "Bản sửa chậm tới người dùng". Repo công khai, TA mở được link.
- **Còn mở:** mỗi người tự nộp link trên LMS.

