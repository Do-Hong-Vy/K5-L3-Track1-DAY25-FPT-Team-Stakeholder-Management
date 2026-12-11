# Phân công nhiệm vụ · Team 3 người (Day 25)

- **Repo chung của nhóm:** `https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management`
- **Hạn nộp LMS (cá nhân tự dán link repo trên):** trước **23:59 ngày làm lab (UTC+7)**
- **Tài liệu tham khảo nhanh:** [README.md](README.md) · [CHECKPOINTS.md](CHECKPOINTS.md) · [RUBRIC.md](RUBRIC.md) · [RULES.md](RULES.md) · [SUBMISSION.md](SUBMISSION.md) · [Hướng dẫn thực hành](docs/huong-dan-thuc-hanh.md) · [Ví dụ xuyên suốt](docs/vi-du-xuyen-suot.md)

---

## 1. Tổng quan chia việc 3 người

> Nguyên tắc chia: **mỗi người làm chủ (owner) các file riêng biệt** để làm song song không bị Git conflict, đồng thời **mỗi người tự hoàn thành đầy đủ phần cá nhân** để bảo toàn 10/10 điểm tham gia & đóng góp.

| Thành viên | Họ và tên / MSSV | Vai trò | File phụ trách chính (Owner) | Trọng số | Rà soát chéo |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **Thành viên 1** | **Đỗ Hồng Vỹ** *(điền MSSV)* | **Trưởng nhóm** · Điều phối & Pitch/RACI | `README.md` (mục Chuẩn bị dự án)<br>`TEAM.md` (thông tin chung & chốt cuối)<br>`report/team/02-pitch-raci.md` (**Bài 2**) | 25đ + Điều phối | Rà soát tổng thể & `SUBMISSION.md` |
| **Thành viên 2** | **Vũ Văn Chủ** *(điền MSSV)* | **Stakeholder & Team Health** | `report/team/01-stakeholder.md` (**Bài 1**)<br>`report/team/04-team-health-growth.md` (**Bài 4**) | 20đ + 20đ | Rà soát `02-pitch-raci.md` (luật RACI) |
| **Thành viên 3** | **Đào Quang Huy** · 2A202603642 | **Kiến trúc AI Team & QA đồng bộ** | `report/team/03-ai-team.md` (**Bài 3**)<br>Hỗ trợ góc nhìn Kỹ thuật/Bảo mật cho Bài 1 | 25đ + QA | Rà soát logic xuyên suốt Bài 1, 2, 4 theo `RUBRIC.md` |

---

## 2. Việc bắt buộc cho CẢ 3 thành viên (Phần cá nhân)

Mỗi thành viên đều phải làm 5 đầu việc sau để đủ dữ liệu cho bài nhóm và đủ bằng chứng chấm điểm cá nhân:

- [ ] **Chốt bối cảnh dự án chung (5 phút đầu):** Thống nhất tên nhóm, tên dự án, việc AI hỗ trợ, người dùng trực tiếp, người quyết định, giai đoạn hiện tại và 1 vấn đề cần xử lý tiếp. — ✅ *Huy đã soạn (chatbot học vụ, xem README); ⏳ chờ cả nhóm xác nhận*
- [ ] **CP1 cá nhân:** Mỗi người tự liệt kê ít nhất **6 stakeholder** (gồm người quyết định/dừng, người dùng, nguồn dữ liệu, người bị tác động, kỹ thuật, bảo mật) gửi cho Vũ Văn Chủ (Thành viên 2) tổng hợp. — ✅ Huy · ⏳ Vỹ, Chủ
- [ ] **CP2 cá nhân ([`report/working/02-pitch-ca-nhan.md`](report/working/02-pitch-ca-nhan.md)):** Mỗi người viết **1 pitch 3 câu** cho một stakeholder *khác* stakeholder chính của bài nhóm. — ✅ Huy · ⏳ Vỹ, Chủ
- [ ] **CP4 cá nhân ([`report/working/04-diem-ca-nhan.md`](report/working/04-diem-ca-nhan.md)):** Mỗi người tự chấm **1–5 điểm** cho đủ 4 khía cạnh (*Chất lượng AI, Tiến độ, Tinh thần team, Tốc độ ra sản phẩm*) kèm ghi chú quan sát. — ✅ Huy · ⏳ Vỹ, Chủ
- [ ] **Cập nhật [`TEAM.md`](TEAM.md):** Điền đúng Họ tên, MSSV, Vai trò, Phân công; khai báo công cụ AI đã dùng (nếu có) ở bảng **Sử dụng AI**; viết đầy đủ mục **`INDIVIDUAL · Đóng góp cá nhân`** (theo mẫu `HoVaTenKhongDau-MSSV`, dẫn tên file/commit cụ thể). — ✅ Huy · ⏳ Vỹ, Chủ (MSSV + mục INDIVIDUAL + dòng khai báo AI)
- [ ] **Nộp LMS:** Tự dán link repo fork `https://github.com/Do-Hong-Vy/K5-L3-Track1-DAY25-FPT-Team-Stakeholder-Management` vào **Lab Submission Day 25** trên LMS trước hạn. — ⏳ cả 3 người, sau khi merge bản cuối

---

## 3. Chi tiết nhiệm vụ từng thành viên

### Thành viên 1 · Đỗ Hồng Vỹ (Trưởng nhóm — Setup, Bài 2 & Chốt nộp)

1. **Setup dự án chung ([`README.md`](README.md) & [`TEAM.md`](TEAM.md)):**
   - [x] Điền bảng *Chuẩn bị dự án của nhóm* trong `README.md` (phân biệt rõ số liệu đã đo và giả định cần xác minh). — *nháp do Huy soạn, chờ Vỹ duyệt*
   - [x] Điền phần *Thông tin nhóm* đầu file `TEAM.md` (Tên nhóm, GitHub trưởng nhóm, dự án, link repo chung). — *nháp do Huy soạn, chờ Vỹ duyệt*
2. **Chủ trì Bài 2 · Pitch & RACI ([`report/team/02-pitch-raci.md`](report/team/02-pitch-raci.md) — 25 điểm):**
   - [x] **Stakeholder chính & Mối lo (3đ):** Chọn 1 stakeholder chính từ Bài 1, nêu mối lo cụ thể gắn với tác động lên chính họ. — *nháp do Huy soạn, chờ Vỹ duyệt*
   - [x] **Pitch kết luận trước (8đ, tối đa nửa trang):** Đưa *Kết luận / đề xuất* lên đầu → 2–3 *Lý do* → *Bằng chứng* (ghi nguồn/bối cảnh đo hoặc kế hoạch đo nếu chưa có số) → *Việc cần quyết định* (ai quyết định điều gì, trước khi nào). — *nháp do Huy soạn, chờ Vỹ duyệt*
   - [x] **Phản biện & Trả lời (4đ):** Nêu 1 phản biện sát mối lo thực tế và câu trả lời có hành động hoặc bằng chứng cụ thể. — *nháp do Huy soạn, chờ Vỹ duyệt*
   - [x] **Bảng RACI 5–6 dòng (10đ):** Gồm các việc của dự án và **bắt buộc có 2 dòng**: `Tạm dừng hệ thống` và `Xin quyết định dùng chính thức`. — *nháp do Huy soạn, chờ Vỹ duyệt*
   - [x] Tự kiểm RACI: mỗi dòng **đúng 1 A** (A phải là người, AI không bao giờ là A), **ít nhất 1 R**; việc nội bộ thì R & A thuộc team; quyết định bên ngoài thì stakeholder làm A (ghi rõ cần xác nhận); phân biệt rõ C (hỏi trước) và I (báo sau). — *nháp do Huy soạn, chờ Vỹ duyệt*
3. **Điều phối Bài 4 & Chốt repo:**
   - [ ] Dẫn dắt thảo luận 10 phút khi nhóm so điểm Team Health, chọn chỗ lệch lớn nhất và thống nhất ưu tiên.
   - [ ] Kiểm tra danh sách checklist trong `SUBMISSION.md`, merge các nhánh (nếu chia nhánh), bảo đảm không có `.env`/API key/dữ liệu nhạy cảm, push commit cuối lên `master` và báo các thành viên nộp link lên LMS.

---

### Thành viên 2 · Vũ Văn Chủ (Phụ trách Bài 1 & Bài 4)

1. **Chủ trì Bài 1 · Sơ đồ Stakeholder & Chiến lược ([`report/team/01-stakeholder.md`](report/team/01-stakeholder.md) — 20 điểm):**
   - [x] **Nhận diện (3đ):** Thu thập stakeholder của cả 3 thành viên, lọc còn tối thiểu **6 stakeholder** đại diện đủ các nhóm (người quyết định/dừng, người dùng, nguồn dữ liệu, người bị tác động, kỹ thuật, bảo mật). — *nháp do Huy soạn, chờ Chủ duyệt*
   - [x] **Ma trận 4 ô (5đ):** Xếp đúng 2 trục *Ảnh hưởng × Quan tâm* (*Giữ hài lòng, Quản lý chặt, Theo dõi, Thông tin đầy đủ*), nhất quán theo quyền quyết định/tác động và mức độ quan tâm. — *nháp do Huy soạn, chờ Chủ duyệt*
   - [x] **Thái độ & Được/Mất (4đ):** Ghi rõ thái độ (*ủng hộ / trung lập / thận trọng / phản đối*) và được/mất của từng stakeholder. — *nháp do Huy soạn, chờ Chủ duyệt*
   - [x] **Ưu tiên (3đ):** Xác định **Top 2 Champion** và **Top 2 Thận trọng/Blocker** (nếu thực tế chưa đủ 2 thì giải thích rõ dựa trên bối cảnh dự án, không tự bịa). — *nháp do Huy soạn, chờ Chủ duyệt*
   - [x] **Chiến lược & Định dạng (5đ):** Ghi rõ mối lo, hành động cụ thể (gắn với mối lo, tránh chung chung) và thời điểm cho từng người ưu tiên. Gói gọn đúng **1 trang** (hoặc xuất 1 ảnh lưu tại `report/team/01-stakeholder.png` và gắn link vào `.md`). — *nháp do Huy soạn, chờ Chủ duyệt*
   - [x] Chuyển ngay Top Stakeholder & mối lo chính cho Đỗ Hồng Vỹ (Thành viên 1) làm Bài 2. — *không cần: Bài 1 và Bài 2 viết cùng lúc, đã khớp*
2. **Chủ trì viết Bài 4 · Team Health & Growth Plan ([`report/team/04-team-health-growth.md`](report/team/04-team-health-growth.md) — 20 điểm):**
   - [ ] **Hiện trạng (6đ):** Sau khi cả 3 người điền `report/working/04-diem-ca-nhan.md`, tính *Điểm trung bình*, khoảng *Thấp–cao*, và ghi chú quan sát cho cả 4 khía cạnh. — ⏳ *chờ điểm của Vỹ và Chủ*
   - [ ] **Chênh lệch & Ưu tiên (4đ):** Ghi rõ khía cạnh lệch nhiều nhất, điều nhóm rút ra sau trao đổi và **2–3 điều cần cải thiện** gắn trực tiếp hiện trạng. — ⏳ *chờ so điểm; 2–3 điều cần cải thiện đã có nháp*
   - [x] **Kế hoạch 30 ngày (5đ):** Ghi bảng việc làm cụ thể trong 30 ngày, *Người phụ trách* rõ ràng và *Dấu hiệu hoàn thành* kiểm tra được. Gói gọn trong **1 trang**. — *nháp do Huy soạn, chờ Chủ duyệt*
   - [x] **Năng lực & Hỗ trợ (5đ):** Ghi **1 vai trò & năng lực cần nâng** (chọn đúng trục *Technical / Business / Governance*, cấp hiện tại L1/L2/L3 → mục tiêu & việc học cụ thể) và **1 vị trí cần tuyển hoặc hỗ trợ** kèm lý do gắn nhu cầu team. — *nháp do Huy soạn, chờ Chủ duyệt*
3. **Rà soát chéo Bài 2:**
   - [ ] Đối chiếu `report/team/02-pitch-raci.md` với bảng tiêu chí CP2 trong `RUBRIC.md` (đặc biệt check quy tắc 1 A, >=1 R, và 2 dòng bắt buộc).

---

### Thành viên 3 · Đào Quang Huy (Phụ trách Bài 3 & QA đồng bộ toàn bài)

1. **Hỗ trợ Bài 1 ngay đầu giờ:**
   - [x] Đề xuất các stakeholder mảng kỹ thuật, dữ liệu, vận hành và bảo mật gửi Vũ Văn Chủ (Thành viên 2) để danh sách Bài 1 bao phủ đủ vai trò theo tiêu chí `CP1.1`.
2. **Chủ trì Bài 3 · Thiết kế AI Team ([`report/team/03-ai-team.md`](report/team/03-ai-team.md) — 25 điểm):**
   - [x] **Kiến trúc phù hợp (5đ):** Nêu rõ *Giai đoạn dự án*, chọn mô hình (**tập trung / nhúng / kết hợp**) và giải thích cụ thể cả 3 ý: *nhu cầu phối hợp*, *lợi ích mô hình*, *hạn chế cần quản lý*.
   - [x] **Sơ đồ & Vai trò (7đ):** Vẽ sơ đồ thể hiện vai trò và quan hệ (bằng Mermaid trong `.md` hoặc ảnh/slide tại `report/team/03-ai-team.png/.pdf` kèm link); điền bảng vai trò *hiện có / còn thiếu hiện tại* và *nhu cầu sau 6 tháng* cùng trách nhiệm chính. Gói gọn trong **1 trang hoặc 1 slide**.
   - [x] **Team Topologies (4đ):** Gọi đúng loại team (`stream-aligned`, `platform`, `enabling`, hoặc `complicated-subsystem`), giải thích vì sao phù hợp, nêu rõ *mục tiêu team sở hữu* (gồm **đầu ra** và **phạm vi trách nhiệm**).
   - [x] **Thứ tự bổ sung 3 vị trí (9đ):** Lập bảng xếp thứ tự 1, 2, 3; chọn rõ hình thức (**tự tuyển / thuê ngoài / hợp tác**) và giải thích vì sao vị trí đó cần ở đúng thứ tự đã chọn.
3. **QA & Đồng bộ logic toàn bài (theo [`RUBRIC.md`](RUBRIC.md)):**
   - [x] Kiểm tra chéo 4 bài để các vai trò khớp nhau xuyên suốt: Stakeholder ở **Bài 1** ↔ Người trong RACI ở **Bài 2** ↔ Vai trò có/thiếu ở **Bài 3** ↔ Vị trí hỗ trợ/năng lực ở **Bài 4**. — *Bài 1–3 đã khớp; Bài 4 rà lại khi có đủ điểm*
   - [x] Kiểm tra giới hạn định dạng (Bài 1: 1 trang/ảnh; Bài 2 pitch: <= nửa trang; Bài 3: 1 trang/slide; Bài 4: 1 trang) và nhắc các thành viên hoàn thiện đủ `TEAM.md`.

---

## 4. Thứ tự phối hợp (Tránh chờ nhau & tránh conflict)

1. **Bước 1 · Setup & Đầu vào (cả 3 người):** Chốt dự án (Đỗ Hồng Vỹ ghi `README.md` + `TEAM.md`) → mỗi người gửi nhanh >= 6 stakeholder cho Vũ Văn Chủ.
2. **Bước 2 · Làm song song đợt 1:**
   - Vũ Văn Chủ hoàn thiện **Bài 1** (`01-stakeholder.md`) trước tiên để mở khóa đầu vào cho Bài 2.
   - Đào Quang Huy bắt đầu dựng khung **Bài 3** (`03-ai-team.md`) ngay theo dự án đã chốt.
   - Đỗ Hồng Vỹ chuẩn bị cấu trúc Pitch & danh sách việc cho bảng RACI của **Bài 2**.
3. **Bước 3 · Làm song song đợt 2:**
   - Đỗ Hồng Vỹ hoàn thiện **Bài 2** (`02-pitch-raci.md`) dựa trên Top Stakeholder từ Bài 1.
   - Cả 3 người điền **Pitch 3 câu cá nhân** (`02-pitch-ca-nhan.md`) và **Điểm Team Health cá nhân** (`04-diem-ca-nhan.md`).
   - Đào Quang Huy hoàn tất **Bài 3** (`03-ai-team.md`).
4. **Bước 4 · Chốt Bài 4:** Cả 3 người bàn 10 phút chỗ lệch điểm lớn nhất → Vũ Văn Chủ hoàn thiện **Bài 4** (`04-team-health-growth.md`).
5. **Bước 5 · Hoàn tất `TEAM.md` & QA cuối:** Cả 3 người điền mục cá nhân + khai báo AI trong `TEAM.md` → Đào Quang Huy rà chéo theo `RUBRIC.md` → Đỗ Hồng Vỹ kiểm tra checklist `SUBMISSION.md`, push commit cuối và báo cả nhóm nộp link trên LMS.

---

## 5. Quy ước Git cho team 3 người

- Pull mới nhất trước khi làm:
  ```bash
  git pull origin master
  ```
- Để tránh đụng độ trên các file dùng chung (`TEAM.md`, `report/working/02-pitch-ca-nhan.md`, `report/working/04-diem-ca-nhan.md`), nên tạo nhánh riêng theo thành viên rồi gộp vào `master`, hoặc nhắn nhóm trước khi sửa file chung:
  - Thành viên 1 (Đỗ Hồng Vỹ): `feat/vy-setup-bai2`
  - Thành viên 2 (Vũ Văn Chủ): `feat/chu-bai1-bai4`
  - Thành viên 3 (Đào Quang Huy): `feat/huy-bai3-qa`
- Nếu có thêm ảnh hoặc slide (`01-stakeholder.png`, `03-ai-team.pdf`, v.v.), bắt buộc đặt trong `report/team/` và gắn link trong file `.md` tương ứng.
- **Bảo mật:** Không commit `.env`, API key, token, mật khẩu hoặc dữ liệu nhạy cảm lên repo.

---

## 6. Tình trạng & việc còn thiếu (cập nhật 11/12/2026)

Bản nháp của Bài 1–4, README và TEAM.md (phần chung) đã nằm trên `master`. **Huy đã xong toàn bộ phần của mình.** Các việc dưới đây đang chờ, đánh dấu `[x]` khi xong:

**Vũ Văn Chủ**
- [ ] Điền 1 dòng điểm Team Health vào [`report/working/04-diem-ca-nhan.md`](report/working/04-diem-ca-nhan.md)
- [ ] Viết 1 pitch 3 câu vào [`report/working/02-pitch-ca-nhan.md`](report/working/02-pitch-ca-nhan.md), cho stakeholder khác Trưởng Phòng Đào tạo và khác Bộ phận bảo mật (Huy đã chọn), ví dụ Chuyên viên PĐT, Phòng CNTT hoặc Sinh viên
- [ ] Điền MSSV trong bảng thành viên và mục `VuVanChu-MSSV` trong [`TEAM.md`](TEAM.md); thêm dòng khai báo AI nếu có dùng
- [ ] Duyệt nháp [Bài 1](report/team/01-stakeholder.md) và [Bài 4](report/team/04-team-health-growth.md); xác nhận việc "Bản sửa chậm tới người dùng" được giao cho mình trong kế hoạch 30 ngày
- [ ] Rà soát chéo Bài 2 theo CP2 trong `RUBRIC.md` (Huy đã rà một lần)
- [ ] Sau khi có đủ 3 dòng điểm: điền trung bình, khoảng thấp–cao và "chỗ lệch nhiều nhất" vào Bài 4 (hoặc gửi điểm để Huy điền)

**Đỗ Hồng Vỹ**
- [ ] Điền 1 dòng điểm Team Health vào [`report/working/04-diem-ca-nhan.md`](report/working/04-diem-ca-nhan.md)
- [ ] Viết 1 pitch 3 câu vào [`report/working/02-pitch-ca-nhan.md`](report/working/02-pitch-ca-nhan.md), cho stakeholder chưa ai chọn
- [ ] Điền MSSV trong bảng thành viên và mục `DoHongVy-MSSV` trong [`TEAM.md`](TEAM.md); thêm dòng khai báo AI nếu có dùng
- [ ] Duyệt nháp [README](README.md) và [Bài 2](report/team/02-pitch-raci.md); xác nhận việc "Đầu vào chốt muộn" được giao cho mình trong kế hoạch 30 ngày
- [ ] Dẫn 10 phút so điểm Team Health, rồi kiểm tra checklist `SUBMISSION.md` lần cuối

**Cả nhóm**
- [ ] Xác nhận đề tài *chatbot học vụ* (Huy soạn). Nếu đổi đề tài, báo Huy để sửa đồng bộ Bài 1–4
- [ ] Huy chạy lại [`report/working/qa-checklist-huy.md`](report/working/qa-checklist-huy.md) khi các mục trên xong (còn 2 mục: Bài 4 và TEAM.md)
- [ ] Mỗi người tự nộp link repo trên LMS trước 23:59 (UTC+7)
