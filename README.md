# 📅 Hệ thống Quản lý Công việc & Deadline (V1)

> **Tài liệu đặc tả kỹ thuật và nghiệp vụ**
>
> Tự động thu thập deadline từ `courses.uit`, bóc tách đầu việc từ tin nhắn nhóm bằng AI và đồng bộ về Notion để quản lý, sắp xếp công việc theo ngày.

## 📑 Mục lục

1. [Mục tiêu và phạm vi](#1-mục-tiêu-và-phạm-vi)
2. [Kiến trúc tổng quan](#2-kiến-trúc-tổng-quan)
3. [Tác nhân và quyền hạn](#3-tác-nhân-và-quyền-hạn)
4. [Cấu trúc dữ liệu](#4-cấu-trúc-dữ-liệu)
5. [Luồng nghiệp vụ chính](#5-luồng-nghiệp-vụ-chính)
6. [Xử lý ngoại lệ và ràng buộc](#6-xử-lý-ngoại-lệ-và-ràng-buộc)

## 1. Mục tiêu và phạm vi

### 🎯 Mục tiêu

Xây dựng công cụ cá nhân tự động thu thập hạn nộp bài tập từ `courses.uit` và phân tích tin nhắn chia việc nhóm hoặc thông báo chữ bằng AI. Dữ liệu được đưa vào Notion để người dùng nắm rõ việc cần làm trong ngày, chủ động sắp xếp công việc và tránh bỏ sót deadline.

### ✅ Trong phạm vi V1

- Tự động đồng bộ lịch deadline định dạng `.ics` từ `courses.uit` thông qua n8n.
- Cung cấp khu vực Inbox thô trên Notion để dán tin nhắn Zalo hoặc thông báo chữ; n8n và AI phân tích nội dung thành task/subtask.
- Quản lý công việc hai cấp (Task cha ↔ Subtask) và kéo thả theo ngày trên Notion.

### ❌ Ngoài phạm vi V1

- Tự xây dựng giao diện Web App riêng (dự kiến ở giai đoạn sau).
- Tự động đọc hoặc cào tin nhắn trực tiếp từ Zalo bằng unofficial API (dự kiến ở giai đoạn sau).
- Chia khung giờ cố định trong ngày (timeblocking theo giờ).
- Cào bài đăng diễn đàn hoặc thông báo chữ trên Moodle cần lưu cookie/đăng nhập.

## 2. Kiến trúc tổng quan

```mermaid
flowchart LR
    subgraph Sources["Nguồn dữ liệu đầu vào"]
        ICS["courses.uit (.ics)"]
        RAW["Notion: Inbox thô<br/>(Tin nhắn Zalo / Thông báo chữ)"]
    end

    subgraph Engine["n8n Automation Engine"]
        W1["Workflow 1: Sync .ics<br/>(Mỗi 2 tiếng)"]
        W2["Workflow 2: AI Parser<br/>(Mỗi 5–15 phút)"]
        LLM["AI / LLM<br/>(Trích xuất JSON & Map Task cha)"]
    end

    subgraph Target["Notion Workspace"]
        DB[("Database:<br/>Công việc & Deadline")]
        VIEW["Calendar / Board View<br/>(Kéo thả theo ngày)"]
    end

    ICS --> W1 --> DB
    RAW --> W2 <--> LLM
    W2 --> DB
    DB <--> VIEW
```

## 3. Tác nhân và quyền hạn

| Tác nhân | Quyền hạn và trách nhiệm |
| --- | --- |
| Người dùng cá nhân | Toàn quyền xem, chỉnh sửa, phân loại, nối quan hệ cha–con, kéo thả Ngày làm, đánh dấu hoàn thành trên Notion và dán dữ liệu mới vào Inbox thô. |
| Hệ thống tự động (n8n + AI) | Chỉ đọc URL `.ics` từ `courses.uit`; đọc/ghi qua Notion API trên hai database đích. |

> [!IMPORTANT]
> **Nguyên tắc bất khả xâm phạm:** Hệ thống tự động không được ghi đè các trường dữ liệu người dùng đã tự chỉnh sửa trên những task đã tồn tại.

## 4. Cấu trúc dữ liệu

### 4.1. Database: Công việc & Deadline

| Tên trường | Kiểu (Notion) | Vai trò và quy tắc nghiệp vụ |
| --- | --- | --- |
| Tên công việc | Title | Tên bài tập từ Moodle hoặc đầu việc con do AI bóc tách. |
| Môn học | Select | Mã/tên môn học tách từ `.ics` (ví dụ: `EC312.R11`, `SS003.R16`). |
| Phân loại | Select | Cá nhân hoặc Nhóm (AI/luật gợi ý; người dùng có thể sửa thủ công). |
| Task cha / Subtask | Relation (Sub-items) | Liên kết đầu việc con vào bài tập nhóm/đồ án cha. |
| Ngày làm | Date (chỉ ngày) | Ngày dự kiến thực hiện; dùng để kéo thả trên lịch/bảng ngày. |
| Deadline | Date (có giờ) | Hạn chót nộp bài (ví dụ: 23:59); dùng để sắp xếp ưu tiên và cảnh báo. |
| Trạng thái | Status | Chưa làm · Đang làm · Hoàn thành. |
| Ghi chú / Cảnh báo | Text | Gắn cờ hệ thống (ví dụ: Cần kiểm tra, Deadline vừa dời). |
| Moodle UID | Text | Mã định danh duy nhất từ file `.ics`, dùng để đối chiếu và chống tạo trùng. |

### 4.2. Database: Inbox thô

| Tên trường | Kiểu (Notion) | Vai trò và quy tắc nghiệp vụ |
| --- | --- | --- |
| Nội dung tin nhắn | Title / Text | Đoạn chat Zalo chia việc nhóm hoặc thông báo chữ được dán vào. |
| Trạng thái xử lý | Select | Chờ xử lý (mặc định) · Đã xử lý · Lỗi. |
| Kết quả / Log | Text | Tóm tắt số task/subtask đã tạo hoặc thông báo lỗi chi tiết. |

## 5. Luồng nghiệp vụ chính

### 5.1. Đồng bộ `.ics` từ `courses.uit`

**Lịch chạy:** Định kỳ mỗi 2 tiếng qua n8n.

1. Tải và phân tích cú pháp file `.ics` từ Moodle.
2. Đối chiếu Moodle UID với database **Công việc & Deadline**:
   - **Chưa tồn tại:** Tạo Task cha với Môn học, Deadline, gợi ý Phân loại và Trạng thái = Chưa làm; để trống Ngày làm.
   - **Đã tồn tại:** So sánh Deadline mới với giá trị cũ. Nếu hạn nộp thay đổi, chỉ cập nhật Deadline và thêm cờ **Deadline vừa dời**. Giữ nguyên Tên công việc, Ngày làm, Trạng thái, Phân loại và toàn bộ Subtask.

### 5.2. Bóc tách Inbox thô bằng AI

**Lịch chạy:** Định kỳ mỗi 5–15 phút qua n8n.

1. Truy vấn các dòng trong Inbox thô có Trạng thái xử lý = **Chờ xử lý**.
2. Lấy danh sách Task cha chưa **Hoàn thành** từ Công việc & Deadline làm ngữ cảnh (context) gửi kèm prompt cho AI.
3. AI trích xuất danh sách đầu việc (tên việc, deadline nếu có, gợi ý ID của Task cha tương ứng).
4. Tạo task/subtask mới trong Công việc & Deadline; để trống Ngày làm.
5. Cập nhật dòng Inbox thô sang **Đã xử lý** và ghi tóm tắt vào cột Kết quả / Log.

### 5.3. Theo dõi và sắp xếp công việc hằng ngày trên Notion

- **Khu vực Chưa xếp ngày (Backlog):** Lọc task chưa có Ngày làm và chưa Hoàn thành; sắp xếp theo Deadline gần nhất lên đầu.
- **Bảng/Lịch theo ngày:** Người dùng kéo thả Task cha (bài cá nhân) hoặc Subtask (bài nhóm) vào ngày dự kiến làm, và có thể chuyển sang ngày khác khi điều chỉnh kế hoạch.

## 6. Xử lý ngoại lệ và ràng buộc.

- **AI không chắc chắn Task cha hoặc thiếu hạn chót:** Vẫn tạo task độc lập (để trống Task cha) và gắn nhãn **Cần kiểm tra** vào Ghi chú / Cảnh báo để người dùng rà soát, tránh bỏ sót dữ liệu.
- **Nội dung dán vào không chứa đầu việc:** Không tạo task rác; chuyển trạng thái sang **Đã xử lý** và ghi log `Không tìm thấy công việc`.
- **Task bị trễ Ngày làm:** Thiết lập View/bộ lọc riêng trên Notion cho task có Ngày làm trước hôm nay và chưa Hoàn thành để chuyển sang ngày mới, tránh trôi việc.
- **Lỗi kết nối/API (Moodle, AI, Notion):** Giữ nguyên văn bản gốc trong Inbox thô; chuyển trạng thái sang **Lỗi** kèm chi tiết lỗi ở cột log để xử lý lại.

> [!WARNING]
> **Lưu ý kỹ thuật khi triển khai**
>
> - **Moodle Token:** Link `.ics` có thể hết hạn hoặc thay đổi nếu người dùng reset token trên `courses.uit`; khi đó cần cập nhật URL trong n8n.
> - **Notion API Rate Limit:** Khi tạo nhiều task/subtask từ một tin nhắn dài, luồng n8n cần chạy tuần tự hoặc giãn nhịp khoảng 300 ms/request để tránh vượt giới hạn tốc độ của Notion API.
