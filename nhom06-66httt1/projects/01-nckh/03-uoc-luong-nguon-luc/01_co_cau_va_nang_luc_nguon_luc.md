# 01 – CƠ CẤU VÀ NĂNG LỰC NGUỒN LỰC DỰ ÁN: CAREERPATH AI

> **Đề tài NCKH (STT 57):** Nghiên cứu và xây dựng AI Agent tư vấn và tìm Job thông minh cho sinh viên mới ra trường  
> **Sản phẩm:** **CareerPath AI** – Trợ lý nghề nghiệp thông minh | **Nhóm:** Nhóm 6 (`nhom06-66httt1`) – Lớp `66HTTT1` (`CSE392`)  
> **Phạm vi tham chiếu:** [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md) (26 gói WBS Cấp 3), [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md) và [danhsachnhom.md](../../../danhsachnhom.md).  
> **Hướng dẫn hoàn thiện:** Mỗi thành viên tự rà soát phần gắn `@username` của mình, điền/xác nhận giờ rảnh thực tế, cấu hình máy cá nhân và điểm năng lực trước khi commit `[task03]`.

---

## 1. Cấu Trúc Phân Rã Nguồn Lực (RBS – Resource Breakdown Structure)

### 1.1. Nhóm 1: Nhân lực & Quỹ giờ khả dụng (`Available Hours`)
- **Khung thời gian ước lượng dự kiến:** **`6 tuần`** triển khai trọng tâm học phần (từ thiết kế, xây dựng nguyên mẫu/tài liệu đến kiểm thử và bảo vệ).
- **Hệ số hiệu suất thực tế (`Focus Factor`):** **`0.75`** *(trừ thời gian chuyển đổi ngữ cảnh, họp hành đột xuất và nghỉ ngơi)*.
- **Công thức chuẩn:**
  `Available Hours = Số tuần (6) × Giờ rảnh/tuần (đã trừ lịch học/thi) × Focus Factor (0.75)`

| STT | Họ và Tên | Username GitHub | Vai trò dự án | Số tuần | Giờ rảnh/tuần *(đã trừ học/thi)* | Focus Factor | **Available Hours (giờ)** | Trạng thái xác nhận |
| :-: | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :--- |
| 1 | **Đinh Thị Kiều** | `@dinhthikieu1405-max` | `PM` *(Điều phối & Quản trị)* | 6 | `10.0` | `0.75` | **`45.00`** | `Đã xác nhận giờ rảnh đã trừ lịch học/thi` |
| 2 | **Nguyễn Phương Linh** | `@phuonglinn` | `BA` *(Phân tích & Tài liệu)* | 6 | `10.0` | `0.75` | **`45.00`** | `@phuonglinn đã xác nhận giờ rảnh đã trừ lịch học/thi` |
| 3 | **Nguyễn Thị Hồng Hà** | `@hanguyen58` | `BA / QA` *(Dữ liệu & Kiểm thử)* | 6 | `12.0` | `0.75` | **`54.00`** | `@hanguyen58 đã xác nhận giờ rảnh đã trừ lịch học/thi` |
| 4 | **Hoàng Ngọc Tú** | `@Raph7626` | `Backend / AI` *(Dev/BA)* | 6 | `12.0` | `0.75` | **`54.00`** | `@Raph7626 đã xác nhận giờ rảnh đã trừ lịch học/thi` |
| 5 | **Nguyễn Nho Nguyên** | `@nho-nguyen11` | `Fullstack / AI` *(Dev/QA)* | 6 | `12.0` | `0.75` | **`54.00`** | `@nho-nguyen11  Đã xác nhận giờ rảnh đã trừ lịch học/thi` |
| 6 | **Trương Quốc Thái** | `@truongquocthai-tlu` | `Frontend / Dev` *(QA)* | 6 | `12.0` | `0.75` | **`54.00`** | `[Đề xuất – chờ @truongquocthai-tlu xác nhận giờ rảnh thực tế]` |
| | **Tổng quỹ nhân lực Nhóm 6** | **6 thành viên** | | | **`68.0 giờ/tuần`** | | **`306.00`** | *(100% thành viên tự xác nhận trước khi chốt baseline Task 03)* |

---

### 1.2. Nhóm 2: Hạ tầng tính toán & Thiết bị (`Hardware / Compute`)
> **Phụ trách rà soát:** `[Hoàng Ngọc Tú - @Raph7626 rà soát cấu hình/GPU]`

| Loại tài nguyên | Thành phần / Thông số tối thiểu & dự kiến | Số lượng / Hạn mức | Đơn vị đo | Mục đích sử dụng | Người xác nhận thực tế |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **Máy tính cá nhân (Laptop/PC)** | CPU `>= Intel Core i5 / Ryzen 5`, RAM `>= 8–16 GB`, SSD `>= 256 GB`, Windows 10/11 | `6` máy *(đủ 6/6 thành viên)* | Máy | Soạn thảo Markdown, chạy local Backend FastAPI, Frontend React, PostgreSQL, kiểm thử | `@Raph7626 đã xác nhận là 6 máy đủ tiêu chuẩn` |
| **GPU / Huấn luyện mô hình** | Không tự huấn luyện LLM (`W04`); chỉ xử lý text nhẹ & gọi LLM qua API | `0` giờ GPU chuyên dụng *(dự phòng `10–20` giờ Google Colab/Kaggle Free nếu cần thử embedding)* | Giờ GPU | Thử nghiệm trích xuất/đối chiếu CV–JD nếu cần tăng tốc cục bộ | `Hoàng Ngọc Tú - @Raph7626 xác nhận LLM gọi qua API key` |
| **Lưu trữ & CSDL (Database)** | PostgreSQL 15 chạy Local hoặc Cloud Free Tier (Supabase / Neon / Render PostgreSQL) | `1` instance (`<= 500 MB` dữ liệu mẫu) | Tháng / MB | Lưu hồ sơ, dữ liệu CV trích xuất tạm thời, bộ JD mẫu `D03` | `Hoàng Ngọc Tú - @Raph7626 xác nhận PostgreSQL 15 chạy phần lớn là Cloud` |
| **Hosting Demo (nếu triển khai `D04`)** | Frontend: Vercel Free Tier; Backend: Render Free/Starter hoặc Demo Local qua Docker | `1` môi trường (`1`–`2` tháng học phần) | Tháng | Trình diễn luồng `M01–M06` trước giảng viên khi được yêu cầu `D04` | `Hoàng Ngọc Tú - @Raph7626 xác nhận hosting demo sẽ qua Vercel Free Tier, Render Free và Demo Local qua Docker` |

---

### 1.3. Nhóm 3: Phần mềm, Công cụ, APIs & Dữ liệu (`Software, APIs & Data`)
> **Phụ trách rà soát:** `[Nguyễn Thị Hồng Hà - @hanguyen58 rà soát dữ liệu; Nguyễn Nho Nguyên - @nho-nguyen11 rà soát API/thư viện]`

| Phân nhóm | Tên công cụ / Thư viện / Nguồn dữ liệu | Giấy phép / Gói sử dụng | Hạn mức / Dung lượng dự kiến | Mục đích trong CareerPath AI | Phụ trách rà soát |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Quản lý dự án & Mã nguồn** | Git, GitHub, GitHub Projects (`Project #10`), VS Code, Draw.io, Excel/Sheets | Miễn phí (`Free`) | `6` tài khoản Collaborator | Quản lý nhánh `nhom06-66httt1`, WBS Mapping, Gantt, Risk Register | `@nho-nguyen11` & `@dinhthikieu1405-max` |
| **Frontend & UI** | Node.js `>= 18.x`, React (`TypeScript/JavaScript`), thư viện UI responsive | Mã nguồn mở (`MIT`) | `1` repo frontend | Giao diện web 5 bước `M01–M06` (`1.3.8`) | `@nho-nguyen11` & `@truongquocthai-tlu` |
| **Backend & Xử lý CV** | Python `>= 3.10`, FastAPI, Uvicorn, SQLAlchemy/Psycopg, `PyMuPDF`, `python-docx` | Mã nguồn mở (`MIT/AGPL-compat` kiểm tra bản `PyMuPDF`) | `1` dịch vụ REST API | Xây dựng 6 nhóm API `M01–M06`, trích xuất CV PDF/DOCX | `@nho-nguyen11` & `@Raph7626` |
| **Dịch vụ AI bên thứ ba** | `Gemini API` (Free Tier / Pay-as-you-go) hoặc `OpenAI API` (dự phòng) | API Key lưu trong `.env` phía server | `~500K – 1M` tokens thử nghiệm *(có rate limit)* | Sinh tư vấn nghề nghiệp có căn cứ CV–JD (`M05`) | `[Nguyễn Nho Nguyên - @nho-nguyen11 rà soát]` |
| **Bộ dữ liệu JD minh họa (`D03`)** | Tập JD mẫu tự biên soạn hoặc trích từ nguồn tuyển dụng công khai hợp lệ *(không crawl trái phép)* | Hợp pháp / Học thuật | `30 – 50` JD mẫu (`< 5 MB`, có đủ **nguồn** & **ngày cập nhật**) | Tìm kiếm, lọc JD (`M03`) và đối chiếu CV–JD (`M04`) | `Đã xác nhận (@hanguyen58)` — 30–50 JD có nguồn & ngày cập nhật|
| **Bộ dữ liệu CV kiểm thử (`1.2.4`)** | CV giả lập / đã ẩn danh hoàn toàn (`PDF` có text, `DOCX`, ca lỗi/scan) | Nội bộ học thuật *(cấm dùng CV thật)* | `10 – 15` tệp mẫu (`< 20 MB`) | Kiểm thử trích xuất `M02`, đối chiếu `M04`, xóa dữ liệu `M06` | `Đã xác nhận (@hanguyen58)` — 10–15 CV ẩn danh, không dùng CV thật |

---

### 1.4. Nhóm 4: Ngân sách & Quỹ dự phòng rủi ro 15% (`Budget & Contingency`)
> **Phụ trách rà soát:** `[Đinh Thị Kiều - @dinhthikieu1405-max tổng hợp dự toán]`

Để thực hành lập dự toán CNTT theo chuẩn PMBOK đồng thời phản ánh đúng điều kiện sinh viên, nhóm tách rõ **Chi phí thực chi trực tiếp** và **Chi phí nhân công quy đổi giả định**:

| Khoản mục dự toán | Cơ sở tính toán | Chi phí quy đổi (VNĐ) | Thực chi tiền mặt dự kiến (VNĐ) | Ghi chú phương án tối ưu |
| :--- | :--- | :---: | :---: | :--- |
| **1. Chi phí nhân công quy đổi giả định** | `230.00` giờ công kỳ vọng (`E`) × đơn giá quy đổi sinh viên `60.000 VNĐ/giờ` | `13.800.000` | `0` | Chi phí học thuật quy đổi để đánh giá giá trị công sức |
| **2. Chi phí API AI (Gemini/OpenAI thử nghiệm)** | Ngân sách thử nghiệm tối đa cho `M05`, kiểm thử & demo (`~10 USD`) | `250.000` | `0 – 250.000` | Dùng **Gemini API Free Tier** để giảm thực chi về `0 VNĐ` |
| **3. Chi phí Hosting / Domain / In ấn kiểm thử** | Vercel/Render Free Tier (`0 VNĐ`) + in ấn/văn phòng phẩm báo cáo (`150.000 VNĐ`) | `150.000` | `0 – 150.000` | Trình diễn local hoặc dùng gói Free Tier |
| **Tổng chi phí cơ sở (Baseline Cost)** | Tổng mục `1 + 2 + 3` | **`14.200.000`** | **`0 – 400.000`** | Khớp 100% với tệp `02_bang_uoc_luong_pert_wbs.md` |
| **4. Quỹ dự phòng rủi ro (`Contingency 15%`)** | `15% × Tổng chi phí cơ sở` *(tương ứng `34.50 giờ` dự phòng tiến độ)* | **`2.130.000`** | **`0 – 60.000`** | Chỉ giải ngân khi phát sinh CR/rủi ro đã duyệt |
| **TỔNG DỰ TOÁN DỰ ÁN** | **Baseline + Dự phòng 15%** | **`16.330.000`** | **`0 – 460.000`** | Phù hợp hoàn toàn khả năng tài chính của 6 sinh viên |

---

## 2. Ma Trận Kỹ Năng Nhóm (`Skill Matrix` – Thang Điểm 1–5)

**Thang đánh giá năng lực:** `1` = Mới tìm hiểu | `2` = Biết cơ bản, cần hướng dẫn | `3` = Tự thực hiện được | `4` = Thành thạo, xử lý tốt vấn đề | `5` = Chuyên sâu, hướng dẫn được người khác.

| Nhóm kỹ năng cốt lõi CAREERPATH AI | Đinh Thị Kiều (`@dinhthikieu1405-max`) | Nguyễn Phương Linh (`@phuonglinn`) | Nguyễn Thị Hồng Hà (`@hanguyen58`) | Hoàng Ngọc Tú (`@Raph7626`) | Nguyễn Nho Nguyên (`@nho-nguyen11`) | Trương Quốc Thái (`@truongquocthai-tlu`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1. Quản lý dự án, Git/GitHub Projects & Rủi ro** | `4` | `3` | `3` | `3` | `4` | `4` |
| **2. Phân tích nghiệp vụ (BA), Phạm vi & Viết NCKH** | `3` | `4` | `4` | `3` | `3` | `3` |
| **3. Thiết kế kiến trúc, PostgreSQL & Đặc tả REST API** | `2` | `2` | `2` | `4` | `3` | `3` |
| **4. Backend Python/FastAPI & Trích xuất CV (`PyMuPDF/docx`)** | `2` | `2` | `2` | `4` | `3` | `3` |
| **5. Tích hợp LLM API (`Gemini/OpenAI`), Prompt & Căn cứ AI** | `2` | `2` | `2` | `4` | `3` | `3` |
| **6. Frontend Web responsive (`React`) & UI/UX** | `2` | `2` | `3` | `3` | `3` | `4` |
| **7. Kiểm thử (`QA`), An toàn dữ liệu & Xóa CV (`M06`)** | `3` | `3` | `4` | `3` | `3` | `4` |
| **Xác nhận cá nhân** | `@dinhthikieu1405-max` đã xác nhận cột 1 | `@phuonglinn` đã xác nhận cột 2 | `@hanguyen58` đã xác nhận cột 3 | `@Raph7626` đã xác nhận cột 4 | `@nho-nguyen11` tự xác nhận cột 5 | `[Đề xuất – chờ @truongquocthai-tlu xác nhận cột 6]` |

> **Lưu ý:** Điểm số trên là khung đề xuất ban đầu dựa trên vai trò dự án; từng thành viên kiểm tra lại cột tương ứng của mình và cập nhật điểm thực tế nếu có chênh lệch trước khi nhóm chốt ma trận chính thức.
