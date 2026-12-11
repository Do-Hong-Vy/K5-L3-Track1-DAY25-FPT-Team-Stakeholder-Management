# Bài 3 · Thiết kế AI team

> Nộp 1 trang hoặc 1 slide gồm sơ đồ team và bảng thứ tự tuyển.
>
> **Bối cảnh (giả định, chờ trưởng nhóm chốt trong README):** chatbot AI trả lời câu hỏi học vụ của sinh viên (quy chế, học phí, đăng ký môn) dựa trên tài liệu của Phòng Đào tạo, mỗi câu trả lời có trích dẫn nguồn. Team hiện có 3 người.

- **Giai đoạn dự án:** Thử nghiệm (pilot). Đã có bản demo nội bộ, chưa mở cho sinh viên thật dùng; số liệu chất lượng chưa đo trên câu hỏi thật.
- **Kiến trúc:** **Tập trung**. Lý do:
  - *Nhu cầu phối hợp:* chỉ có một sản phẩm, một nguồn dữ liệu (tài liệu Phòng Đào tạo) và 3 người. Cả nhóm cần dùng chung một bộ câu hỏi kiểm thử và một tiêu chí "trả lời đúng quy chế", nên các quyết định phải nằm ở cùng một chỗ.
  - *Lợi ích:* một đầu mối làm việc với Phòng Đào tạo và Phòng CNTT. Prompt, dữ liệu và bộ kiểm thử chỉ có một phiên bản, sửa lỗi nhanh, tránh mỗi người tự chỉnh mỗi kiểu.
  - *Hạn chế cần quản lý:* team AI ở xa công việc hằng ngày của chuyên viên Phòng Đào tạo, dễ hiểu sai nghiệp vụ. Cách xử lý: mỗi tuần có 1 buổi chuyên viên chấm câu trả lời mẫu. Khi mở rộng sang nhiều phòng ban thì xem xét chuyển sang mô hình kết hợp.
- **Loại team theo Team Topologies:** **Stream-aligned**. Team sở hữu trọn một dòng giá trị, từ câu hỏi của sinh viên đến câu trả lời dùng được. Team không cung cấp nền tảng cho team khác (không phải platform) và không đi hướng dẫn team khác (không phải enabling).
  - **Mục tiêu team sở hữu:** *Đầu ra:* chatbot trả lời câu hỏi học vụ có trích dẫn, đạt ngưỡng đúng do Phòng Đào tạo duyệt trên bộ kiểm thử trước khi mở cho sinh viên. *Phạm vi trách nhiệm:* dữ liệu nguồn và cập nhật quy chế, prompt và retrieval, bộ kiểm thử, theo dõi lỗi, quyết định tạm dừng khi trả lời sai quy chế. *Ngoài phạm vi:* chuyển câu hỏi cần xử lý hồ sơ cá nhân sang chuyên viên; hạ tầng cổng sinh viên do Phòng CNTT quản lý.

## Sơ đồ và vai trò

```mermaid
flowchart LR
    subgraph Team["Team AI (tập trung · stream-aligned)"]
        PM["PM / Trưởng dự án · có"]
        AIE["Kỹ sư AI (RAG, prompt, eval) · có"]
        DATA["Phụ trách dữ liệu & nghiệp vụ · có"]
        FDE["Kỹ sư triển khai & tích hợp · thiếu"]
        OPS["Kỹ sư vận hành / MLOps · cần trong 6 tháng"]
    end
    SME["Chuyên viên Phòng Đào tạo · thiếu (hợp tác)"]
    SEC["Bảo mật & dữ liệu cá nhân · thiếu (hợp tác)"]
    IT["Phòng CNTT · cổng sinh viên"]
    SV["Sinh viên"]

    PM --> AIE
    PM --> DATA
    DATA -->|tài liệu đã làm sạch| AIE
    SME -->|duyệt đáp án, cập nhật quy chế| DATA
    SME -->|chấm bộ kiểm thử| AIE
    AIE --> FDE
    FDE -->|tích hợp| IT
    SEC -->|duyệt luồng dữ liệu| FDE
    IT --> SV
    SV -->|phản hồi, câu hỏi khó| FDE
    OPS -.->|giám sát, cập nhật model| AIE
```

| Vai trò | Hiện tại: có / thiếu | Sau 6 tháng: cần có / còn thiếu | Trách nhiệm |
| --- | --- | --- | --- |
| PM / Trưởng dự án | Có (Đỗ Hồng Vỹ) | Cần có | Phạm vi pilot, làm việc với stakeholder, chịu trách nhiệm cuối việc tạm dừng trong team |
| Kỹ sư AI | Có (Đào Quang Huy) | Cần có | RAG, prompt, bộ kiểm thử, đo tỷ lệ trả lời đúng và có trích dẫn |
| Phụ trách dữ liệu & nghiệp vụ | Có (Vũ Văn Chủ) | Cần có | Thu thập và làm sạch tài liệu, theo dõi phiên bản quy chế |
| Kỹ sư triển khai & tích hợp | **Thiếu** | Cần có | Đưa chatbot lên cổng sinh viên, thu phản hồi từ người dùng thật |
| Chuyên viên Phòng Đào tạo (SME) | **Thiếu** | Cần có (bán thời gian) | Duyệt đáp án chuẩn, xác nhận ca ngoại lệ, báo khi quy chế thay đổi |
| Bảo mật & dữ liệu cá nhân | **Thiếu** | Cần có (theo đợt) | Duyệt luồng dữ liệu, quy định không gửi dữ liệu cá nhân của sinh viên ra ngoài |
| Kỹ sư vận hành / MLOps | Chưa cần | **Còn thiếu**, cần khi mở rộng | Giám sát, log, cảnh báo lỗi, cập nhật model và chỉ mục tài liệu |

## Thứ tự bổ sung 3 vị trí

| Thứ tự | Vị trí | Tự tuyển / thuê ngoài / hợp tác | Vì sao cần lúc này |
| ---: | --- | --- | --- |
| 1 | Chuyên viên Phòng Đào tạo làm người duyệt nghiệp vụ (bán thời gian) · hiện tại | **Hợp tác** với Phòng Đào tạo | Chưa có người xác nhận "đáp án đúng" thì không có bộ kiểm thử, không đo được chất lượng và không xin được thử nghiệm. Đây là trở ngại chặn mọi việc phía sau. Người này đang làm ở Phòng Đào tạo nên hợp tác nhanh và rẻ hơn tuyển mới. |
| 2 | Kỹ sư triển khai & tích hợp · trước khi pilot với sinh viên thật | **Tự tuyển** | Khi đã có ngưỡng chất lượng, việc tiếp theo là đưa chatbot lên cổng sinh viên và học từ người dùng thật. Việc này gắn chặt với sản phẩm lâu dài nên cần người trong team giữ kiến thức. Nếu tuyển trước vị trí 1 thì sẽ triển khai một sản phẩm chưa được kiểm chứng. |
| 3 | Kỹ sư vận hành / MLOps · trong 6 tháng, khi mở rộng | **Thuê ngoài** (giai đoạn đầu) | Chỉ cần khi lưu lượng và số tài liệu tăng. Lúc pilot, kỹ sư AI tự theo dõi được. Thuê ngoài để dựng giám sát và cảnh báo rồi bàn giao, tránh tuyển toàn thời gian khi chưa chắc dự án được dùng chính thức. |

*Ghi chú:* vai trò bảo mật được giải quyết bằng hợp tác theo đợt với bộ phận bảo mật/Phòng CNTT, không tính là vị trí tuyển. Vai trò này phải duyệt xong trước khi kết nối dữ liệu thật (khớp với stakeholder Bảo mật ở Bài 1 và cột C của dòng "Xin quyết định dùng chính thức" ở Bài 2).
