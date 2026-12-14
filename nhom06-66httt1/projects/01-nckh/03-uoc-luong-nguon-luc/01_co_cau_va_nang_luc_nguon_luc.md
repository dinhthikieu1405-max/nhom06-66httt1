# 01 – CƠ CẤU VÀ NĂNG LỰC NGUỒN LỰC DỰ ÁN: CAREERPATH AI

> **Đề tài NCKH (STT 57):** Nghiên cứu và xây dựng AI Agent tư vấn và tìm Job thông minh cho sinh viên mới ra trường  
> **Sản phẩm:** **CareerPath AI** – Trợ lý nghề nghiệp thông minh | **Nhóm:** Nhóm 6 (`nhom06-66httt1`) – Lớp `66HTTT1` (`CSE392`)  
> **Phạm vi tham chiếu:** [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md) (26 gói WBS Cấp 3), [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md) và [danhsachnhom.md](../../../danhsachnhom.md).  
> **Cấu trúc tài liệu (theo Mục 8 – BTH 03):** `1. Bảng RBS nhân sự` → `2. Bảng Skill Matrix` → `3. Bảng Hạ tầng, Công cụ và Dữ liệu` → `4. Ngân sách & Quỹ dự phòng 15%`.

---

## 1. Bảng RBS Nhân Sự & Quỹ Giờ Khả Dụng (`Available Hours`) 

- **Khung thời gian ước lượng dự kiến:** **`6 tuần`** triển khai trọng tâm học phần (đã trừ lịch học chính khóa, lịch thi và việc cá nhân).
- **Hệ số hiệu suất thực tế (`Focus Factor`):** **`0.75`** *(trừ thời gian họp, chuyển ngữ cảnh, sai sót và sinh hoạt)*.
- **Công thức mỗi dòng:** `Available Hours = Số tuần (6) × Giờ rảnh/tuần × Focus Factor (0.75)`

| STT | Thành viên (`Username`) | Vai trò | Số tuần | Giờ rảnh/tuần *(đã trừ học/thi)* | Focus Factor | **Available Hours (giờ)** | Trạng thái xác nhận |
| :-: | :--- | :--- | :-: | :-: | :-: | :-: | :--- |
| 1 | **Đinh Thị Kiều** (`@dinhthikieu1405-max`) | `PM` *(Điều phối & Quản trị)* | 6 | `10.0` | `0.75` | **`45.00`** | ` xác nhận giờ rảnh đã trừ lịch học/thi` |
| 2 | **Nguyễn Phương Linh** (`@phuonglinn`) | `BA` *(Phân tích & Tài liệu)* | 6 | `10.0` | `0.75` | **`45.00`** | `@phuonglinn` đã xác nhận giờ rảnh đã trừ lịch học/thi` |
| 3 | **Nguyễn Thị Hồng Hà** (`@hanguyen58`) | `BA / QA` *(Dữ liệu & Kiểm thử)* | 6 | `12.0` | `0.75` | **`54.00`** | `@hanguyen58 `đã xác nhận giờ rảnh đã trừ lịch học/thi` |
| 4 | **Hoàng Ngọc Tú** (`@Ralph6726`) | `Backend / AI` *(Dev/BA)* | 6 | `12.0` | `0.75` | **`54.00`** | `@Ralph6726` xác nhận giờ rảnh đã trừ lịch học/thi |
| 5 | **Nguyễn Nho Nguyên** (`@nho-nguyen11`) | `Fullstack / AI` *(Dev/QA)* | 6 | `12.0` | `0.75` | **`54.00`** | `@nho-nguyen11` xác nhận giờ rảnh đã trừ lịch học/thi |
| 6 | **Trương Quốc Thái** (`@truongquocthai-tlu`) | `Frontend / Dev` *(QA)* | 6 | `12.0` | `0.75` | **`54.00`** | `[Đề xuất – chờ @truongquocthai-tlu xác nhận giờ rảnh thực tế]` |
| | **Tổng quỹ nhân lực Nhóm 6** | **6 thành viên** | | **`68.0 giờ/tuần`** | | **`306.00`** | *(5/6 thành viên đã xác nhận; chờ `@truongquocthai-tlu`)* |

---

## 2. Bảng Skill Matrix (Thang 1–5) & Giờ Đào Tạo / Pair Work *(Mục 8.2)*

**Thang đánh giá năng lực:** `1` = Chưa biết / cần hướng dẫn nhiều | `2` = Biết cơ bản | `3` = Làm được công việc cơ bản độc lập | `4` = Thành thạo | `5` = Chuyên gia, hỗ trợ được người khác.

| Thành viên (`Username`) | Python / FastAPI & Trích xuất CV | LLM API (`Gemini/OpenAI`) & AI Grounding | Hệ thống, PostgreSQL & REST API | Frontend Web (`React`) & UI/UX | BA, Tài liệu NCKH & Quản trị dự án | Quản lý Git / Projects & Rủi ro | QA / Kiểm thử & Bảo mật (`M06`) | Trạng thái xác nhận |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Đinh Thị Kiều** (`@dinhthikieu1405-max`) | `2` | `2` | `2` | `2` | `3` | `4` | `3` | `@dinhthikieu1405-max` tự xác nhận |
| **Nguyễn Phương Linh** (`@phuonglinn`) | `2` | `2` | `2` | `2` | `4` | `3` | `3` | `@phuonglinn` đã xác nhận |
| **Nguyễn Thị Hồng Hà** (`@hanguyen58`) | `2` | `2` | `2` | `3` | `4` | `3` | `4` | `@hanguyen58` đã xác nhận |
| **Hoàng Ngọc Tú** (`@Ralph6726`) | `4` | `4` | `4` | `3` | `3` | `3` | `3` | `@Ralph6726` tự xác nhận |
| **Nguyễn Nho Nguyên** (`@nho-nguyen11`) | `3` | `3` | `3` | `3` | `3` | `4` | `3` | `@nho-nguyen11` tự xác nhận |
| **Trương Quốc Thái** (`@truongquocthai-tlu`) | `3` | `3` | `3` | `4` | `3` | `4` | `4` | `[Đề xuất – chờ @truongquocthai-tlu xác nhận dòng cá nhân]` |

### 2.1. Tổng hợp Skill Gap, tổng số giờ dự kiến cần đào tạo và cặp ghép Pair Work
| Khoảng trống kỹ năng / Rủi ro (`Skill Gap`) | Thành viên liên quan | Giờ đào tạo / nghiên cứu dự kiến | Cặp ghép `Pair Work` & `Backup` |
| :--- | :--- | :---: | :--- |
| **FastAPI & Backend cơ bản cho `M01` (`1.3.2`)** | Trương Quốc Thái (`@truongquocthai-tlu`, Backend `3/5`) | **`4.00 giờ`** *(trích từ quỹ giờ rảnh chưa phân bổ `12.50h` hoặc quỹ dự phòng `15%` (`34.50h`), không cộng đè vào `230.00h`)* | **Pair Work:** `@Ralph6726` + `@truongquocthai-tlu`; **Backup:** `@nho-nguyen11` |
| **Tích hợp React 5 màn hình & QA giao diện (`1.3.8`, `1.2.2`)** | Trương Quốc Thái (`@truongquocthai-tlu`, React `4/5`) & Hồng Hà (`@hanguyen58`, UI `3/5`) | **`2.00 giờ`** *(đã tính trong `O/M/P` của `1.2.2` và `1.3.8`)* | **Pair Work:** `@truongquocthai-tlu` + `@hanguyen58`; **Backup:** `@nho-nguyen11` |
| **Thuật toán đối chiếu `M04` & Prompt AI có căn cứ `M05` (`1.3.5`, `1.3.6`)** | Hoàng Ngọc Tú (`@Ralph6726`, AI `4/5`) & Nguyễn Nho Nguyên (`@nho-nguyen11`, AI `3/5`) | **`3.00 giờ`** *(đã tính trong `O/M/P` của `1.3.5`–`1.3.6`)* | **Pair Work:** `@Ralph6726` + `@nho-nguyen11` |
| **Tổng hợp giờ dự kiến cần đào tạo / nghiên cứu** | **6 thành viên** | **`9.00 giờ`** *(`4.00h` dự phòng + `5.00h` trong PERT)* | Chi tiết phân tích SPOF xem thêm tại [03_danh_gia_va_can_bang_nguon_luc.md](./03_danh_gia_va_can_bang_nguon_luc.md) Mục 2 |

### 2.2. Kế hoạch đề xuất đào tạo FastAPI `4.00 giờ` cho gói `1.3.2` (`M01`)
> **Lưu ý:** Đây là **phương án đề xuất** (chưa phải kết quả đào tạo đã thực hiện), sử dụng từ `12.50h` quỹ giờ chưa phân bổ của Thái / quỹ dự phòng `15%` (`34.50h`), **không** cộng thêm vào `230.00h` cơ sở.

| Giai đoạn | Thời lượng | Nội dung thực hiện đề xuất | Tiêu chí đánh giá sau đào tạo |
| :---: | :---: | :--- | :--- |
| **1** | `1.50 giờ` | Nghiên cứu cấu trúc Backend từ gói `1.3.1` (router FastAPI, mô hình SQLAlchemy/PostgreSQL, biến môi trường `.env`). | Khởi chạy thành công khung Backend `1.3.1` ở môi trường local. |
| **2** | `1.50 giờ` | Thực hành viết và kiểm thử API `POST /api/profiles` và `POST /api/cvs` (upload CV, kiểm tra MIME/dung lượng `PDF`/`DOCX`). | Test thành công 2 endpoint `M01` qua Swagger/Postman: nhận tệp hợp lệ, trả lỗi HTTP 4xx rõ ràng khi tệp sai định dạng. |
| **3** | `1.00 giờ` | Pair Review mã nguồn và xử lý ngoại lệ cùng `@Ralph6726` / `@nho-nguyen11`. | Được reviewer xác nhận đạt chuẩn API `M01` trước khi nối Frontend `1.3.8`. |

---

## 3. Bảng Hạ Tầng, Công Cụ Và Dữ Liệu *(Mục 8.3)*

> **Phụ trách rà soát:** Hạ tầng/GPU: **Hoàng Ngọc Tú (`@Ralph6726`)** | Dữ liệu CV/JD: **Nguyễn Thị Hồng Hà (`@hanguyen58`)** | API/Thư viện/Phần mềm: **Nguyễn Nho Nguyên (`@nho-nguyen11`)**

| Loại nguồn lực | Chi tiết | Khả năng cung ứng | Giới hạn & Ràng buộc | Xác nhận thực tế của nhóm |
| :--- | :--- | :--- | :--- | :--- |
| **Máy tính/GPU** | `6` máy tính cá nhân (`CPU >= Intel Core i5 / Ryzen 5`, `RAM >= 8–16 GB`, `SSD >= 256 GB`, Windows 10/11); không tự huấn luyện LLM (`W04`) | **Có sẵn (`6/6` máy đủ tiêu chuẩn; `0` giờ GPU chuyên dụng bắt buộc)** | Tốc độ xử lý cục bộ phụ thuộc RAM khi chạy đồng thời Docker + PostgreSQL + React | `@Ralph6726 ` tự xác nhận là 6 máy đủ tiêu chuẩn` và LLM gọi qua API key |
| **Cloud / GPU & CSDL** | Dự phòng `Google Colab / Kaggle Free` nếu cần thử embedding; `PostgreSQL 15` (Local/Cloud Free Tier); Demo hosting `Vercel Free` + `Render Free` / Docker local | **Có sẵn (`10–20` giờ Colab Free/tháng; `1` DB `<= 500 MB`; `1` môi trường demo Free)** | Colab giới hạn `~12h/phiên`; DB Free giới hạn `~500 MB`; `Render Free` tự sleep sau `15 phút` không có request | `@Ralph6726` tự xác nhận PostgreSQL 15 chạy phần lớn là Cloud; hosting demo qua Vercel Free, Render Free và Demo Local qua Docker` |
| **API (Dịch vụ AI ngoài)** | `Gemini API` (Free Tier / Pay-as-you-go) hoặc `OpenAI API` (dự phòng), lưu API key trong `.env` phía máy chủ (`M05`) | **Có sẵn (`~500K – 1M` tokens thử nghiệm, có rate limit)** | Giới hạn RPM/TPM theo Free Tier; nếu hết hạn mức miễn phí phải chuyển sang `OpenAI` trong ngân sách `<= 10 USD` hoặc fallback đối chiếu rule-based có căn cứ CV–JD *(không tự suy đoán khả thi vô hạn)* | `[Nguyễn Nho Nguyên - @nho-nguyen11 rà soát]` |
| **Dữ liệu (`D03` & `1.2.4`)** | (1) `30–50` JD mẫu CNTT tự biên soạn hoặc trích từ nguồn công khai hợp lệ (kèm **nguồn** & **ngày cập nhật**); (2) `10–15` CV giả lập/ẩn danh (`PDF` có text, `DOCX`, ca lỗi/scan) | **Có sẵn (`30–50` JD `< 5 MB`; `10–15` CV mẫu `< 20 MB`)** | Cấm crawl trái phép (`R01`); nếu nguồn JD không có giấy phép/nguồn hợp lệ thì hủy nguồn đó ngay. Tuyệt đối không dùng CV thật (`R03`) | `Đã xác nhận (@hanguyen58)` — `30–50` JD có nguồn & ngày cập nhật; `10–15` CV ẩn danh, không dùng CV thật |
| **Phần mềm & Thư viện** | Git, GitHub, GitHub Projects (`Project #10`), VS Code, Draw.io, Excel/Sheets; Node.js `>= 18.x`, React (`MIT`), Python `>= 3.10`, FastAPI, `PyMuPDF`, `python-docx` | **Miễn phí (`6` tài khoản Collaborator; stack mã nguồn mở)** | Giới hạn quyền thao tác trên đúng nhánh `nhom06-66httt1`; `PyMuPDF` dùng giấy phép AGPL-3.0 (chỉ phục vụ học thuật/NCKH nội bộ; phương án thay thế `pdfplumber`/`pypdf` MIT/BSD) | `@nho-nguyen11`, `@dinhthikieu1405-max`, `@Ralph6726`, `@truongquocthai-tlu` |

---

## 4. Ngân Sách & Quỹ Dự Phòng Rủi Ro 15% *(Nhóm 4 RBS)*

> **Phụ trách rà soát:** `[Đinh Thị Kiều - @dinhthikieu1405-max tổng hợp dự toán]`

Để thực hành lập dự toán CNTT theo chuẩn PMBOK đồng thời phản ánh đúng điều kiện sinh viên, nhóm tách rõ **Chi phí thực chi trực tiếp** và **Chi phí nhân công quy đổi giả định**:

| Khoản mục dự toán | Cơ sở tính toán | Chi phí quy đổi (VNĐ) | Thực chi tiền mặt dự kiến (VNĐ) | Ghi chú phương án tối ưu |
| :--- | :--- | :---: | :---: | :--- |
| **1. Chi phí nhân công quy đổi giả định** | `230.00` giờ công kỳ vọng (`E`) × đơn giá quy đổi sinh viên `60.000 VNĐ/giờ` | `13.800.000` | `0` | Chi phí học thuật quy đổi để đánh giá giá trị công sức |
| **2. Chi phí API AI (Gemini/OpenAI thử nghiệm)** | Ngân sách thử nghiệm tối đa cho `M05`, kiểm thử & demo (`~10 USD`) | `250.000` | `0 – 250.000` | Dùng **Gemini API Free Tier** để giảm thực chi về `0 VNĐ` |
| **3. Chi phí Hosting / Domain / In ấn kiểm thử** | Vercel/Render Free Tier (`0 VNĐ`) + in ấn/văn phòng phẩm báo cáo (`150.000 VNĐ`) | `150.000` | `0 – 150.000` | Trình diễn local hoặc dùng gói Free Tier |
| **Tổng chi phí cơ sở (Baseline Cost)** | Tổng mục `1 + 2 + 3` | **`14.200.000`** | **`0 – 400.000`** | Khớp 100% với tệp `02_bang_uoc_luong_pert_wbs.md` |
| **4. Quỹ dự phòng rủi ro (`Contingency 15%`)** | `15% × Tổng chi phí cơ sở` *(tương ứng `34.50 giờ` dự phòng tiến độ)* | **`2.130.000`** | **`0 – 60.000`** | Chỉ giải ngân khi phát sinh CR/rủi ro đã duyệt |
| **TỔNG DỰ TOÁN DỰ ÁN** | **Baseline + Dự phòng 15%** | **`16.330.000`** | **`0 – 460.000`** | Phù hợp hoàn toàn khả năng tài chính của 6 sinh viên trong nhóm |
