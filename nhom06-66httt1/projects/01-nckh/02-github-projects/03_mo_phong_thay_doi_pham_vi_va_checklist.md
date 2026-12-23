# BÁO CÁO TH2 (PHẦN 03) – MÔ PHỎNG THAY ĐỔI PHẠM VI, PHÂN CÔNG, MINH CHỨNG VÀ CHECKLIST

> **Học phần:** CSE392 – Quản lý dự án CNTT | **Lớp:** `66HTTT1` | **Nhóm:** Nhóm 6 (`nhom06-66httt1`)  
> **Đề tài NCKH (STT 57):** Nghiên cứu và xây dựng AI Agent tư vấn và tìm Job thông minh cho sinh viên mới ra trường  
> **Nhóm trưởng điều phối:** Đinh Thị Kiều (`dinhthikieu1405-max`) | **Hạn nộp Matrix AI EDU:** `11h24 ngày 12/12/2026` *(Tối đa 1 lần nộp)*  
> **Tài liệu liên quan:** [01_anh_xa_wbs_va_github_issues.md](./01_anh_xa_wbs_va_github_issues.md) | [02_cau_hinh_github_projects_va_workflow.md](./02_cau_hinh_github_projects_va_workflow.md)

---

## 1. Phân Công Thực Hiện, Tiến Độ Thực Tế Và Minh Chứng

### 1.1. Bảng phân công tạo / hoàn thiện Issue TH2 (6/6 thành viên)
*Lưu ý: Đây là phân công người thao tác tạo/hoàn thiện Issue trên GitHub cho bài TH2 (không thay thế vai trò RACI của dự án). Mỗi thành viên tự đăng nhập tài khoản GitHub cá nhân để tạo/cập nhật đúng các mã được giao; Kiều (`dinhthikieu1405-max`) kiểm tra chéo và xác nhận `R` trước khi gán `Assignees` chính thức.*

| STT | Thành viên | Username GitHub | Danh sách mã WBS phụ trách tạo / hoàn thiện Issue TH2 | Số lượng | Ghi chú thao tác |
| :-: | :--- | :--- | :--- | :-: | :--- |
| 1 | **Đinh Thị Kiều** | `dinhthikieu1405-max` | `1.1.1`, `1.1.7` | **2** | Tạo mới `1.1.1`, `1.1.7`; cấu hình Project #10, quyền truy cập và rà soát tổng thể. |
| 2 | **Nguyễn Phương Linh** | `phuonglinn` | `1.1.2`, `1.2.2`, `1.2.3` | **3** | Tạo mới 3 Issue thuộc giai đoạn `1.1` và `1.2`. |
| 3 | **Nguyễn Thị Hồng Hà** | `hanguyen58` | `1.1.3`, `1.5.3` | **2** | Tạo mới 2 Issue thuộc giai đoạn `1.1` và `1.5`. |
| 4 | **Hoàng Ngọc Tú** | `Ralph6726` | `1.1.4`, `1.3.1`, `1.3.2`, `1.3.3`, `1.3.4`, `1.3.5`, `1.3.6`, `1.3.7`, `1.3.8` | **9** | Tạo mới `1.1.4`; hoàn thiện 6 Issue cũ `M01–M06` (`1.3.2`–`1.3.7`); chỉ tạo `1.3.1` và `1.3.8` nếu chưa có. |
| 5 | **Nguyễn Nho Nguyên** | `nho-nguyen11` | `1.1.5`, `1.2.1`, `1.4.1`, `1.4.2`, `1.4.3` | **5** | Tạo mới 5 Issue thuộc `1.1`, `1.2` và nhóm chờ CR `1.4`. |
| 6 | **Trương Quốc Thái** | `truongquocthai-tlu` | `1.1.6`, `1.2.4`, `1.5.1`, `1.5.2`, `1.5.4` | **5** | Tạo mới 5 Issue thuộc `1.1`, `1.2` và `1.5`; phối hợp Kiều kiểm tra chéo 26 mã. |
| | **Tổng cộng** | | **Đủ 26 gói WBS (`1.1.1`–`1.5.4`)** | **26** | *(20 gói bổ sung mới + 6 gói `M01–M06` đã tồn tại)* |

*(Quy tắc gán `Assignees`: chọn đúng username của người `R` đã xác nhận từ tài khoản thật/danh sách cộng tác viên, không tự đoán username; có thể gán nhiều `R`; Kiều là `A` điều phối nên không cần gán vào mọi Issue).*

*(Ghi chú kiểm soát trung thực: các ô `[...]` dưới đây được giữ trống theo quy tắc không điền số giả. Danh sách 4 nhóm ô trống thực tế nhóm phải tự điền trước khi nộp: (1) Thời điểm chụp minh chứng `[DD/MM/YYYY – HH:MM]`; (2) Quyết định triển khai `D04`; (3) Bảng đếm `Status` 5 cột (`Backlog`, `Ready`, `In progress`, `In review`, `Done`, tổng `.../26`); (4) Ảnh/ghi chú vị trí thực tế 6 Issue cũ `M01–M06` tại Minh chứng 02 và mục 1.1 tệp `02`.)*

### 1.2. Thống kê tiến độ thực tế tại thời điểm chụp minh chứng
- **Thời điểm ghi nhận số liệu:** `[DD/MM/YYYY – HH:MM]`
- **Quyết định đối với `D04` (Giai đoạn `1.3`):** `[Ghi rõ: Thực hiện có điều kiện D04 / Chưa kích hoạt D04 — nếu không làm D04, giữ 1.3.x ở dạng kế hoạch có điều kiện và chuyển 1.5.1–1.5.2 sang rà soát tài liệu thiết kế]`

| Trạng thái (`Status`) | Số lượng Issue | Danh sách mã WBS thực tế trong cột | Ghi chú kiểm tra trung thực |
| :--- | :---: | :--- | :--- |
| **`Backlog`** | `[...]` | `[Điền các mã 1.x.y đang ở Backlog]` | Chưa bắt đầu triển khai (`1.3.x`, `1.4.x`, `1.5.x`, hoặc `1.2.x` chưa chốt) |
| **`Ready`** | `[...]` | `[Điền các mã 1.x.y đang ở Ready]` | Đủ điều kiện và đã thống nhất thực hiện |
| **`In progress`** | `[...]` | `[Điền các mã 1.x.y đang ở In progress]` | Ví dụ `1.1.7` đang thiết lập Project/Gantt/Rủi ro |
| **`In review`** | `[...]` | `[Điền các mã 1.x.y đang ở In review]` | Đã có tài liệu/commit nhưng chưa nghiệm thu chốt cuối |
| **`Done`** | `[...]` | `[Điền các mã 1.x.y đã Done]` | Đã kiểm tra đủ đầu ra và có link minh chứng đính kèm |
| **Tổng cộng trên Project #10** | **`[.../26]`** | **Không trùng mã; không có `W01–W04`** | |

### 1.3. Danh mục minh chứng chụp màn hình (đính kèm khi nộp)
1. **Minh chứng 01 – Table view `WBS Mapping`:** Hiển thị đủ **26 gói WBS** có `WBS ID` và `Phase`.
   - *Ảnh đính kèm:* `./images/wbs-mapping.png`
2. **Minh chứng 02 – Repository nhóm:** Repository `nhom06-66httt1` hiển thị **Project #10** đã liên kết *(kèm ghi chú vị trí 6 Issue `M01–M06` nếu giữ ở `CareerPath-AI` hoặc đã chuyển về `nhom06-66httt1`)*.
   - *Ảnh/Link đính kèm:* `[Chèn ảnh 02 / ghi chú vị trí M01–M06]`
3. **Minh chứng 03 – Kanban Board:** Hiển thị đầy đủ 5 cột trạng thái (`Backlog`, `Ready`, `In progress`, `In review`, `Done`).
   - *Ảnh đính kèm:* `./images/kanban-board.png`
4. **Minh chứng 04 – Issue mẫu chi tiết:** Thể hiện đủ `Description` theo mẫu 5 mục, `WBS ID`, `Assignees` và `Status`.
   - *Ảnh đính kèm:* `./images/issue-detail.png`
5. **Minh chứng 05 – `Team items` view:** Thể hiện phân bổ nhiệm vụ theo từng thành viên (`Assignees`).
   - *Ảnh đính kèm:* `./images/team-items.png`
6. **Minh chứng 06 – `Priority board`:** Thể hiện phân loại mức độ ưu tiên và các công việc có trạng thái thực tế.
   - *Ảnh đính kèm:* `./images/priority-board.png`

---

## 2. Mô Phỏng Tình Huống Thay Đổi Phạm Vi (`Change Request`)

- **Tình huống mô phỏng (`CR-TH2-01`):** Trong quá trình rà soát danh sách công việc trên GitHub Project #10, phát sinh đề xuất đưa sớm một số chức năng thuộc nhóm tùy chọn (`1.4.1` Skill Gaps & lộ trình học tập hoặc `1.4.2` Gợi ý sửa CV & dashboard ứng tuyển) vào làm song song ngay với giai đoạn triển khai MVP (`1.3.x`), đồng thời có yêu cầu bổ sung thêm tính năng ngoài phạm vi `Won't Have` (`W01–W04`).
- **Đánh giá tác động:**
  - Nếu kéo sớm nhóm `1.4.x` trước khi hoàn tất MVP `M01–M06` sẽ làm phân tán nguồn lực `Dev/QA` và tăng rủi ro trễ hạn các gói `Must Have`.
  - Các hạng mục thuộc `Won't Have (W01–W04)` nằm ngoài tuyên bố phạm vi Baseline nên không đưa vào Project #10.
- **Quyết định xử lý:**
  - **Từ chối/không đưa** các hạng mục `W01–W04` vào phạm vi dự án.
  - **Giữ nguyên quy tắc kiểm soát với `1.4.1–1.4.3`:** chỉ kích hoạt sau khi hoàn tất MVP `M01–M06` và có phiếu `Change Request (CR)` được phê duyệt theo quy trình tại `05_kiem_soat_thay_doi_pham_vi.md`, đồng thời cập nhật `Status` và `MoSCoW` minh bạch trên Project #10.

---

## 3. Kết Luận, Checklist Rà Soát Trước Khi Nộp Và Liên Kết Chính Thức

### 3.1. Checklist kiểm tra của Kiều (`PM`) và Thái (`QA`) trước khi nộp Matrix AI EDU
- [ ] **Quyền xem cho Giảng viên:** Đã kiểm tra link Project #10 và repository `nhom06-66httt1` ở trạng thái giảng viên xem được.
- [ ] **Tính toàn vẹn 26 mã WBS:** Đủ 26 gói cấp cuối (`7 + 4 + 8 + 3 + 4`), không trùng mã, không tạo trùng 6 Issue cũ `M01–M06`, không chứa `W01–W04`.
- [ ] **Đủ 6 thành viên & phân công hợp lệ:** Đủ 6 người tham gia tạo/hoàn thiện Issue theo đúng bảng Mục 1.1; chỉ gán `Assignees` theo username thật của `R` đã xác nhận.
- [ ] **Giai đoạn tùy chọn & điều kiện `D04`:** Giai đoạn `1.3` ghi rõ điều kiện `D04`; giai đoạn `1.4` ghi rõ chờ sau MVP và CR được phê duyệt; trạng thái cột trung thực, không ép `Done` toàn bộ.
- [ ] **Kiểm tra yêu cầu nộp trên Matrix AI EDU:** Kiểm tra đúng định dạng tệp và yêu cầu ở cuối bài TH2 trước khi gửi chính thức (**chỉ nộp tối đa 1 lần** trước `11h24 ngày 12/12/2026`).

### 3.2. Kết luận và liên kết chính thức
- **Kết luận:** Nhóm 6 đã ánh xạ đầy đủ phạm vi dự án **CareerPath AI (STT 57)** từ bộ hồ sơ Task 01 (`01`–`05`) vào **GitHub Project #10** với đủ 26 gói công việc WBS 3 cấp, gắn trường theo dõi `WBS ID`, `MoSCoW`, `Priority` và phân công minh bạch cho 6/6 thành viên trên nhánh `nhom06-66httt1`.
- **Link GitHub Project #10:** https://github.com/users/dinhthikieu1405-max/projects/10
- **Link Repository nhóm:** https://github.com/dinhthikieu1405-max/nhom06-66httt1
- **Link nhánh làm việc nhóm:** https://github.com/dinhthikieu1405-max/nhom06-66httt1/tree/nhom06-66httt1
- **Link WBS & RACI nguồn:** [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md) | [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md)