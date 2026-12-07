# BÁO CÁO TH2 – ÁNH XẠ PHẠM VI DỰ ÁN NCKH VÀO GITHUB PROJECTS

> **Học phần:** CSE392 – Quản lý dự án CNTT | **Lớp:** `66HTTT1` | **Nhóm:** Nhóm 6 (`nhom06-66httt1`)  
> **Đề tài NCKH (STT 57):** Nghiên cứu và xây dựng AI Agent tư vấn và tìm Job thông minh cho sinh viên mới ra trường  
> **Sản phẩm:** **CareerPath AI** – Trợ lý nghề nghiệp thông minh  
> **Nhóm trưởng điều phối:** Đinh Thị Kiều (`dinhthikieu1405-max`) | **Hạn nộp Matrix AI EDU:** `11h24 ngày 12/12/2026` *(Tối đa 1 lần nộp)*  
> **GitHub Project #10:** https://github.com/users/dinhthikieu1405-max/projects/10  
> **Repository nhóm:** https://github.com/dinhthikieu1405-max/nhom06-66httt1 *(nhánh làm việc: `nhom06-66httt1`)*  
> **Trạng thái tài liệu:** Mẫu báo cáo TH2 chuẩn theo hướng dẫn thực hiện của Nhóm 6. Các trường `[Điền số lượng / link / ảnh chụp]` được giữ trống để điền đúng dữ liệu thực tế tại thời điểm chụp minh chứng trên GitHub Projects, **không điền số liệu giả**.

---

## 1. Thông Tin Chung Về Nhóm, Đề Tài Và Nguồn Baseline

### 1.1. Thông tin nhóm và đề tài
- **Tên nhóm / nhánh GitHub:** `nhom06-66httt1` (6 thành viên: Đinh Thị Kiều – `PM`, Nguyễn Phương Linh – `BA`, Nguyễn Thị Hồng Hà – `BA/QA`, Hoàng Ngọc Tú – `Dev/BA`, Nguyễn Nho Nguyên – `Dev/QA`, Trương Quốc Thái – `QA`).
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường.
- **Định hướng sản phẩm MVP:** Hệ thống web responsive hỗ trợ sinh viên năm cuối và mới ra trường theo luồng `Hồ sơ/CV (M01–M02) → Tìm và lọc JD (M03) → Đối chiếu CV–JD (M04) → AI tư vấn có căn cứ (M05) → Kiểm soát truy cập và xóa CV (M06)`.
- **Mục tiêu TH2:** Ánh xạ phạm vi và quản trị công việc từ hồ sơ Task 01 lên GitHub Projects #10 và repository `nhom06-66httt1` *(không yêu cầu triển khai toàn bộ MVP trước hạn TH2)*.

### 1.2. Tài liệu nguồn Baseline (Task 01)
- **Tổng quan & Mục tiêu SMART (`OBJ-01`–`OBJ-05`):** [01_tong_quan_va_muc_tieu.md](../01-pham-vi-du-an/01_tong_quan_va_muc_tieu.md)
- **Tuyên bố phạm vi (`D01`–`D06` & 18 mã MoSCoW):** [02_tuyen_bo_pham_vi.md](../01-pham-vi-du-an/02_tuyen_bo_pham_vi.md)
- **WBS nguồn (26 gói cấp cuối, 5 giai đoạn `7 + 4 + 8 + 3 + 4`):** [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md) ([Link GitHub](https://github.com/dinhthikieu1405-max/nhom06-66httt1/blob/nhom06-66httt1/nhom06-66httt1/projects/01-nckh/01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md))
- **RACI nguồn (`R/A/C/I`):** [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md) ([Link GitHub](https://github.com/dinhthikieu1405-max/nhom06-66httt1/blob/nhom06-66httt1/nhom06-66httt1/projects/01-nckh/01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md))
- **Kiểm soát thay đổi & Biểu mẫu CR:** [05_kiem_soat_thay_doi_pham_vi.md](../01-pham-vi-du-an/05_kiem_soat_thay_doi_pham_vi.md)

---
## 2. Checklist 01 – Phân Tích Và Danh Sách 26 Gói WBS Ánh Xạ Thành Issues

### 2.1. Quy tắc phạm vi khi đưa vào GitHub Projects
1. Dùng chính xác **26 gói cấp cuối (`1.1.1`–`1.5.4`)** chia 5 giai đoạn (`7 + 4 + 8 + 3 + 4`); **không tự đặt mã WBS mới**.
2. Các gói `1.1.1`–`1.1.6` đã có phân công xác nhận theo Task 01; các gói còn lại là đề xuất theo RACI (`04`) cần nhóm xác nhận khi triển khai.
3. **Giai đoạn `1.3` (Triển khai MVP):** Chỉ triển khai thực tế nếu thực hiện sản phẩm `D04`; **6 Issue cũ `M01–M06`** đã tồn tại bên `CareerPath-AI` được ánh xạ trực tiếp vào `1.3.2`–`1.3.7` để hoàn thiện, **không tạo bản trùng**.
4. **Giai đoạn `1.4` (Chức năng tùy chọn):** Chỉ kích hoạt sau khi hoàn tất MVP `M01–M06` và có phiếu Change Request (CR) được phê duyệt.
5. **Hạng mục `Won't Have (W01–W04)`:** Tự động gửi CV (`W01`), Sàn tuyển dụng hoàn chỉnh (`W02`), App di động riêng (`W03`), Huấn luyện LLM từ đầu (`W04`) nằm **ngoài phạm vi**, không tạo nhiệm vụ triển khai trên Project #10.

### 2.2. Bảng 26 gói WBS và đầu việc Issue

| Mã WBS | Tên Issue / Đầu việc *(theo Checklist 01)* | Giai đoạn (`Phase`) | MoSCoW | `R` theo RACI | Tạo / Hoàn thiện TH2 | Đầu ra / Tiêu chí nghiệm thu | Ghi chú ánh xạ / Trạng thái mẫu |
| :---: | :--- | :--- | :---: | :--- | :---: | :--- | :--- |
| **`1.1.1`** | `[WBS 1.1.1] Thiết lập kho GitHub, danh sách nhóm và quy chuẩn Git` | `1.1 Khởi tạo và phạm vi` | *Quản lý chung* *(tùy chọn để trống / Must)* | Kiều | **Kiều** | Kho nhóm, danh sách thành viên, quy ước commit. | `Done` *(nếu kho, nhánh, thành viên và quy chuẩn đã kiểm tra)* |
| **`1.1.2`** | `[WBS 1.1.2] Xác định bối cảnh, mục tiêu SMART và stakeholders` | `1.1 Khởi tạo và phạm vi` | *Quản lý chung* | Linh | **Linh** | Tài liệu `01`; mục tiêu đo được, đối tượng rõ. | `In review` *(nếu chưa chốt)* / `Done` *(nếu đã nghiệm thu)* |
| **`1.1.3`** | `[WBS 1.1.3] Xây dựng tuyên bố phạm vi, MoSCoW và tiêu chí nghiệm thu` | `1.1 Khởi tạo và phạm vi` | *Quản lý chung* | Hà | **Hà** | Tài liệu `02`; deliverables, in/out scope, tiêu chí. | `In review` *(nếu chưa chốt)* / `Done` *(nếu đã nghiệm thu)* |
| **`1.1.4`** | `[WBS 1.1.4] Xây dựng WBS 3 cấp và từ điển WBS` | `1.1 Khởi tạo và phạm vi` | *Quản lý chung* | Tú | **Tú** | Tài liệu `03`; đủ 26 gói, đầu ra rõ. | `In review` *(nếu chưa chốt)* / `Done` *(nếu đã nghiệm thu)* |
| **`1.1.5`** | `[WBS 1.1.5] Xây dựng RACI và cơ chế kiểm soát phạm vi` | `1.1 Khởi tạo và phạm vi` | *Quản lý chung* | Nguyên | **Nguyên** | Tài liệu `04`; mỗi gói có một `A` và ít nhất một `R`. | `In review` *(nếu chưa chốt)* / `Done` *(nếu đã nghiệm thu)* |
| **`1.1.6`** | `[WBS 1.1.6] Xây dựng quy trình kiểm soát thay đổi và biểu mẫu CR` | `1.1 Khởi tạo và phạm vi` | *Quản lý chung* | Thái | **Thái** | Tài liệu `05`; quy trình, CR, Change Log. | `In review` *(nếu chưa chốt)* / `Done` *(nếu đã nghiệm thu)* |
| **`1.1.7`** | `[WBS 1.1.7] Lập Gantt, Product Backlog, GitHub Projects và sổ rủi ro` | `1.1 Khởi tạo và phạm vi` | *Quản lý chung* | Kiều, Thái | **Kiều** | Gantt, backlog, Project và sổ `R01–R04`. | `In progress` *(đang thiết lập Project, chưa xong đầu ra còn lại)* |
| **`1.2.1`** | `[WBS 1.2.1] Thiết kế kiến trúc logic 5 tầng, PostgreSQL và REST API` | `1.2 Thiết kế dữ liệu và giao diện` | `Must Have` | Tú, Nguyên | **Nguyên** | Kiến trúc, mô hình dữ liệu, đặc tả 6 nhóm API. | `Ready` *(nếu đủ ĐK & đã thống nhất)* / `Backlog` |
| **`1.2.2`** | `[WBS 1.2.2] Thiết kế luồng 5 bước và wireframe responsive` | `1.2 Thiết kế dữ liệu và giao diện` | `Must Have` | Linh, Hà | **Linh** | Sơ đồ luồng, wireframe có trạng thái tải/lỗi. | `Ready` / `Backlog` |
| **`1.2.3`** | `[WBS 1.2.3] Chuẩn hóa bộ JD minh họa` | `1.2 Thiết kế dữ liệu và giao diện` | `Must Have` *(M03)* | Linh, Hà | **Linh** | JD có nguồn và ngày cập nhật. | `Ready` / `Backlog` |
| **`1.2.4`** | `[WBS 1.2.4] Chuẩn bị CV mẫu kiểm thử` | `1.2 Thiết kế dữ liệu và giao diện` | `Must Have` *(M01–02, M06)* | Nguyên, Thái | **Thái** | CV ẩn danh PDF/DOCX và mẫu lỗi/scan. | `Ready` / `Backlog` |
| **`1.3.1`** | `[WBS 1.3.1] Khởi tạo Backend, PostgreSQL và hạ tầng` | `1.3 Triển khai MVP` | `Must Have` | Tú, Nguyên | **Tú** | Khung FastAPI, cấu hình local/hosting, biến môi trường bảo mật. **Chỉ triển khai nếu có `D04`.** | `Backlog` *(tạo mới nếu chưa có)* |
| **`1.3.2`** | `[WBS 1.3.2] [M01] Hồ sơ và tải CV` | `1.3 Triển khai MVP` | `Must Have` | Tú, Nguyên | **Tú** | Tạo hồ sơ, tải CV hợp lệ; `POST /api/profiles`, `/api/cvs`. **Chỉ triển khai nếu có `D04`.** | `Backlog` *(hoàn thiện Issue `M01` cũ)* |
| **`1.3.3`** | `[WBS 1.3.3] [M02] Trích xuất nội dung CV` | `1.3 Triển khai MVP` | `Must Have` | Tú, Nguyên | **Tú** | Trích xuất PDF/DOCX, cho phép rà soát; `POST /api/cvs/{id}/extract`. **Chỉ triển khai nếu có `D04`.** | `Backlog` *(hoàn thiện Issue `M02` cũ)* |
| **`1.3.4`** | `[WBS 1.3.4] [M03] Danh sách, tìm/lọc và chi tiết JD` | `1.3 Triển khai MVP` | `Must Have` | Tú, Nguyên | **Tú** | Tìm/lọc JD, hiển thị nguồn và ngày; `GET /api/jobs`. **Chỉ triển khai nếu có `D04`.** | `Backlog` *(hoàn thiện Issue `M03` cũ)* |
| **`1.3.5`** | `[WBS 1.3.5] [M04] Đối chiếu CV–JD và gợi ý việc làm` | `1.3 Triển khai MVP` | `Must Have` | Tú, Nguyên | **Tú** | Phân biệt phù hợp và thiếu minh chứng; `POST /api/matches`. **Chỉ triển khai nếu có `D04`.** | `Backlog` *(hoàn thiện Issue `M04` cũ)* |
| **`1.3.6`** | `[WBS 1.3.6] [M05] AI tư vấn có căn cứ` | `1.3 Triển khai MVP` | `Must Have` | Tú, Nguyên | **Tú** | Tư vấn dựa trên CV–JD, rate limit, xử lý lỗi; `POST /api/advice`. **Chỉ triển khai nếu có `D04`.** | `Backlog` *(hoàn thiện Issue `M05` cũ)* |
| **`1.3.7`** | `[WBS 1.3.7] [M06] Bảo vệ, kiểm soát truy cập và xóa CV` | `1.3 Triển khai MVP` | `Must Have` | Tú, Nguyên | **Tú** | Chặn truy cập trái phép, xóa CV; `DELETE /api/cvs/{id}`. **Chỉ triển khai nếu có `D04`.** | `Backlog` *(hoàn thiện Issue `M06` cũ)* |
| **`1.3.8`** | `[WBS 1.3.8] Tích hợp Frontend web responsive M01–M06` | `1.3 Triển khai MVP` | `Must Have` | Tú, Nguyên | **Tú** | React tích hợp đủ luồng nghiệp vụ, xử lý tải/lỗi. **Chỉ triển khai nếu có `D04`.** | `Backlog` *(tạo mới nếu chưa có)* |
| **`1.4.1`** | `[WBS 1.4.1] [S01–S02] Skill Gaps và lộ trình học tập` | `1.4 Chức năng tùy chọn` | `Should Have` | Tú, Nguyên | **Nguyên** | Chức năng theo CR được duyệt. **Chỉ thực hiện sau MVP và CR được phê duyệt.** | `Backlog` *(chờ CR)* |
| **`1.4.2`** | `[WBS 1.4.2] [S03–S04] Gợi ý sửa CV và dashboard ứng tuyển` | `1.4 Chức năng tùy chọn` | `Should Have` | Tú, Nguyên | **Nguyên** | Chức năng theo CR; không tự ứng tuyển. **Chỉ thực hiện sau MVP và CR được phê duyệt.** | `Backlog` *(chờ CR)* |
| **`1.4.3`** | `[WBS 1.4.3] [C01–C04] Tính năng nâng cao ưu tiên thấp` | `1.4 Chức năng tùy chọn` | `Could Have` | Tú, Nguyên | **Nguyên** | Chức năng theo CR và nguồn lực. **Chỉ thực hiện sau MVP và CR được phê duyệt.** | `Backlog` *(chờ CR)* |
| **`1.5.1`** | `[WBS 1.5.1] Thiết kế bộ kịch bản kiểm thử` | `1.5 Kiểm thử và bàn giao` | `Must Have` | Hà, Nguyên, Thái | **Thái** | Test cases `M01–M06`, ca biên và lỗi. *(Nếu không làm `D04`: rà soát tài liệu thiết kế).* | `Backlog` |
| **`1.5.2`** | `[WBS 1.5.2] Thực thi kiểm thử và tổng hợp minh chứng` | `1.5 Kiểm thử và bàn giao` | `Must Have` | Hà, Nguyên, Thái | **Thái** | Báo cáo Pass/Fail, lỗi và minh chứng thực. *(Nếu không làm `D04`: rà soát tài liệu thiết kế).* | `Backlog` |
| **`1.5.3`** | `[WBS 1.5.3] Biên soạn hướng dẫn sử dụng và vận hành` | `1.5 Kiểm thử và bàn giao` | `Must Have` | Linh, Hà | **Hà** | Hướng dẫn thao tác và cấu hình `D06`. | `Backlog` |
| **`1.5.4`** | `[WBS 1.5.4] Rà soát hồ sơ và bàn giao kết quả học phần` | `1.5 Kiểm thử và bàn giao` | `Must Have` | Kiều, Thái | **Thái** | Hồ sơ đồng bộ và biên bản bàn giao. | `Backlog` |

---
## 3. Checklist 02 – Cấu Hình GitHub Projects #10 (Kiều Điều Phối)

### 3.1. Cấu hình Repository, Project #10 và Phân quyền
- **Repository mặc định:** Mở `nhom06-66httt1` → `Settings` → `General` → `Features` → bật **Issues**; tại Project #10 → `...` → `Settings` → `Default repository` chọn **`nhom06-66httt1`** (Project đã liên kết với repository, không cần *Link a project* lại).
- **Xử lý 6 Issue cũ (`M01`–`M06`) bên `CareerPath-AI`:**
  - Ánh xạ 1-1: `M01 = 1.3.2`, `M02 = 1.3.3`, `M03 = 1.3.4`, `M04 = 1.3.5`, `M05 = 1.3.6`, `M06 = 1.3.7`.
  - Kiều kiểm tra `Transfer issue` sang `nhom06-66httt1` nếu đủ quyền và xác minh liên kết Project sau khi chuyển; nếu giữ bên `CareerPath-AI` thì ghi rõ repository chứa Issue tại bảng báo cáo và bảo đảm quyền truy cập của 6 thành viên. **Không xóa hoặc tạo bản trùng.**
  - *Trạng thái thực tế sau kiểm tra của Kiều:* `[Ghi rõ: Đã chuyển sang nhom06-66httt1 / Giữ bên CareerPath-AI]`
- **Phân quyền thành viên:**
  - Project Settings → `Manage access`: mời 5 thành viên bằng username với quyền **`Write`**.
  - Repository Settings → `Collaborators`: xác nhận quyền thao tác Issue cho đủ 6 thành viên.
  - Thành viên mở Project kiểm tra tùy chọn chỉnh `Status` *(không gửi bình luận rác để thử)*.

### 3.2. Cấu hình Trường (`Fields`), Cột (`Status`) và Chế độ xem (`Views`)
- **Trường `Status` (5 cột Board):** `Backlog` → `Ready` → `In progress` → `In review` → `Done` *(bỏ giới hạn `Backlog 5` nếu có để không báo đỏ các gói tương lai)*.
- **Các trường bổ sung (`Fields` → `+` → `New field`):**
  1. **`WBS ID`** (`Text`): giá trị `1.1.1`–`1.5.4`.
  2. **`Phase`** (`Single select`): `1.1 Khởi tạo và phạm vi`, `1.2 Thiết kế dữ liệu và giao diện`, `1.3 Triển khai MVP`, `1.4 Chức năng tùy chọn`, `1.5 Kiểm thử và bàn giao`.
  3. **`MoSCoW`** (`Single select`): `Must Have`, `Should Have`, `Could Have` *(các công việc quản lý chung có thể để trống MoSCoW)*.
  4. **`Priority`** *(giữ nguyên nếu Project #10 đã có sẵn)*.
  *(Không cần điền `Estimate`, `Size` hay ngày dự kiến chưa chốt).*
- **Các chế độ xem (`Views`):**
  - Giữ nguyên: **`Backlog`** (Board), **`Priority board`**, **`Team items`** (nhóm theo `Assignees`).
  - Bổ sung Table view **`WBS Mapping`**: hiển thị các cột `Title`, `WBS ID`, `Phase`, `Assignees`, `Status`, `Priority`, `MoSCoW`.

### 3.3. Mẫu Description chuẩn dùng cho mọi Issue
```markdown
## Mục tiêu
[Mô tả mục đích gói WBS]

## Đầu việc
- [ ] Thực hiện nội dung theo từ điển WBS.
- [ ] Rà soát đầu ra theo tiêu chí nghiệm thu.

## Đầu ra / tiêu chí nghiệm thu
[Chép nội dung đầu ra gói tương ứng ở mục 1]

## Trách nhiệm
Responsible: [R theo RACI]; Accountable: Kiều.

## Điều kiện / minh chứng
[Điều kiện D04 hoặc CR nếu áp dụng; link tài liệu/commit khi có]
```

*(Ảnh minh họa cấu hình Board/Table view của Project #10 được đính kèm tại Mục 4.3 bên dưới).*


