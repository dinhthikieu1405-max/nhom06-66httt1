# BÁO CÁO TH2 (PHẦN 02) – CẤU HÌNH GITHUB PROJECTS #10 VÀ WORKFLOW

> **Học phần:** CSE392 – Quản lý dự án CNTT | **Lớp:** `66HTTT1` | **Nhóm:** Nhóm 6 (`nhom06-66httt1`)  
> **Đề tài NCKH (STT 57):** Nghiên cứu và xây dựng AI Agent tư vấn và tìm Job thông minh cho sinh viên mới ra trường  
> **GitHub Project #10:** https://github.com/users/dinhthikieu1405-max/projects/10  
> **Repository nhóm:** https://github.com/dinhthikieu1405-max/nhom06-66httt1 *(nhánh làm việc: `nhom06-66httt1`)*  
> **Tài liệu liên quan:** [01_anh_xa_wbs_va_github_issues.md](./01_anh_xa_wbs_va_github_issues.md) | [03_mo_phong_thay_doi_pham_vi_va_checklist.md](./03_mo_phong_thay_doi_pham_vi_va_checklist.md)

---

## 1. Cấu Hình Repository, Project #10 Và Phân Quyền

### 1.1. Repository mặc định và xử lý 6 Issue cũ (`M01`–`M06`)
- **Repository mặc định:** Mở `nhom06-66httt1` → `Settings` → `General` → `Features` → bật **Issues**; tại Project #10 → `...` → `Settings` → `Default repository` chọn **`nhom06-66httt1`** (Project đã liên kết với repository, không cần *Link a project* lại).
- **Xử lý 6 Issue cũ (`M01`–`M06`) bên `CareerPath-AI`:**
  - Ánh xạ 1-1: `M01 = 1.3.2`, `M02 = 1.3.3`, `M03 = 1.3.4`, `M04 = 1.3.5`, `M05 = 1.3.6`, `M06 = 1.3.7`.
  - Kiều kiểm tra `Transfer issue` sang `nhom06-66httt1` nếu đủ quyền và xác minh liên kết Project sau khi chuyển; nếu giữ bên `CareerPath-AI` thì ghi rõ repository chứa Issue tại bảng báo cáo và bảo đảm quyền truy cập của 6 thành viên. **Không xóa hoặc tạo bản trùng.**
  - *Trạng thái thực tế sau kiểm tra của Kiều (ô trống cần điền — không điền giả):* `[Ghi rõ: Đã chuyển sang nhom06-66httt1 / Giữ bên CareerPath-AI]`

### 1.2. Phân quyền thành viên
- Project Settings → `Manage access`: mời 5 thành viên bằng username với quyền **`Write`**.
- Repository Settings → `Collaborators`: xác nhận quyền thao tác Issue cho đủ 6 thành viên.
- Thành viên mở Project kiểm tra tùy chọn chỉnh `Status` *(không gửi bình luận rác để thử)*.

---

## 2. Cấu Hình Trường (`Fields`), Cột (`Status`) Và Chế Độ Xem (`Views`)

### 2.1. Trường `Status` và các trường bổ sung
- **Trường `Status` (5 cột Board):** `Backlog` → `Ready` → `In progress` → `In review` → `Done` *(bỏ giới hạn `Backlog 5` nếu có để không báo đỏ các gói tương lai)*.
- **Các trường bổ sung (`Fields` → `+` → `New field`):**
  1. **`WBS ID`** (`Text`): giá trị `1.1.1`–`1.5.4`.
  2. **`Phase`** (`Single select`): `1.1 Khởi tạo và phạm vi`, `1.2 Thiết kế dữ liệu và giao diện`, `1.3 Triển khai MVP`, `1.4 Chức năng tùy chọn`, `1.5 Kiểm thử và bàn giao`.
  3. **`MoSCoW`** (`Single select`): `Must Have`, `Should Have`, `Could Have` *(các công việc quản lý chung có thể để trống MoSCoW)*.
  4. **`Priority`** *(giữ nguyên nếu Project #10 đã có sẵn)*.
  *(Không cần điền `Estimate`, `Size` hay ngày dự kiến chưa chốt).*

### 2.2. Các chế độ xem (`Views`) và minh họa
- Giữ nguyên: **`Backlog`** (Board), **`Priority board`**, **`Team items`** (nhóm theo `Assignees`).
- Bổ sung Table view **`WBS Mapping`**: hiển thị các cột `Title`, `WBS ID`, `Phase`, `Assignees`, `Status`, `Priority`, `MoSCoW`.
- **Ảnh minh họa giao diện trên Project #10:**
  - Table view: `./images/wbs-mapping.png`
  - Kanban Board: `./images/kanban-board.png`
  - Priority Board: `./images/priority-board.png`
  - Team items: `./images/team-items.png`

---

## 3. Mẫu Description Chuẩn Dùng Cho Mọi Issue

```markdown
### 1. Mục tiêu và công việc
[Mô tả mục tiêu, phạm vi và các công việc cần thực hiện của gói WBS tương ứng theo Từ điển WBS.]

### 2. Đầu ra (Deliverables)
- [Liệt kê đầy đủ các sản phẩm, tài liệu hoặc kết quả cần bàn giao của gói WBS tương ứng.]

### 3. Người phụ trách
- **Responsible (R):** [Tên thành viên phụ trách theo ma trận RACI].
- **Accountable (A):** Đinh Thị Kiều.

### 4. Tiêu chí nghiệm thu (Acceptance Criteria)
- [ ] Hoàn thành đầy đủ các công việc theo nội dung gói WBS.
- [ ] Đảm bảo các đầu ra đáp ứng yêu cầu đã xác định.
- [ ] Kiểm tra tính đầy đủ, chính xác và thống nhất của sản phẩm bàn giao.
- [ ] Lưu trữ tài liệu và sản phẩm đúng vị trí trong Repository.
- [ ] Cập nhật tiến độ và trạng thái Issue trên GitHub Projects.
- [ ] Đính kèm link tài liệu, sản phẩm, commit hoặc minh chứng hoàn thành.
- [ ] Tuân thủ điều kiện D04 hoặc quy trình CR nếu gói công việc có áp dụng.