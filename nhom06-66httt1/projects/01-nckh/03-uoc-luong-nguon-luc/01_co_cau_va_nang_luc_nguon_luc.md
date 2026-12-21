# 01 – CƠ CẤU VÀ NĂNG LỰC NGUỒN LỰC DỰ ÁN: CAREERPATH AI

> **Đề tài NCKH (STT 57):** Nghiên cứu và xây dựng AI Agent tư vấn và tìm Job thông minh cho sinh viên mới ra trường  
> **Sản phẩm:** **CareerPath AI** – Trợ lý nghề nghiệp thông minh | **Nhóm:** Nhóm 6 (`nhom06-66httt1`) – Lớp `66HTTT1` (`CSE392`)  
> **Phạm vi tham chiếu:** [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md) (26 gói WBS Cấp 3), [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md) và [danhsachnhom.md](../../../danhsachnhom.md).  
> **Cấu trúc tài liệu (theo Mục 8 – BTH 03):** `1. Bảng RBS nhân sự` → `2. Bảng Skill Matrix` → `3. Bảng Hạ tầng, Công cụ và Dữ liệu` → `4. Ngân sách & Quỹ dự phòng 15%`.

---

## 1. Bảng RBS Nhân Sự & Quỹ Giờ Khả Dụng (`Available Hours`)

- **Khung thời gian ước lượng dự kiến:** **`12 tuần`** triển khai trọng tâm học phần (6 Sprint × 2 tuần, đã trừ lịch học chính khóa, lịch thi và việc cá nhân).
- **Hệ số hiệu suất thực tế (`Focus Factor`):** **`0.75`** *(trừ thời gian họp, chuyển ngữ cảnh, sai sót và sinh hoạt)*.
- **Công thức mỗi dòng:** `Available Hours = Số tuần (12) × Giờ rảnh/tuần × Focus Factor (0.75)`

| STT | Thành viên (`Username`) | Vai trò | Backup / Dự phòng | Số tuần | Giờ rảnh/tuần *(đã trừ học/thi)* | Focus Factor | **Available Hours (giờ)** | Trạng thái xác nhận |
| :-: | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :--- |
| 1 | **Đinh Thị Kiều** (`@dinhthikieu1405-max`) | `PM` *(Điều phối & Quản trị)* | `@phuonglinn` | 12 | `9.5` | `0.75` | **`85.50`** | `@dinhthikieu1405-max` đã xác nhận giờ rảnh đã trừ lịch học/thi |
| 2 | **Nguyễn Phương Linh** (`@phuonglinn`) | `BA` *(Phân tích & Tài liệu)* | `@hanguyen58` | 12 | `9.5` | `0.75` | **`85.50`** | `@phuonglinn` đã xác nhận giờ rảnh đã trừ lịch học/thi |
| 3 | **Nguyễn Thị Hồng Hà** (`@hanguyen58`) | `BA / QA` *(Dữ liệu & Kiểm thử)* | `@phuonglinn` | 12 | `9.5` | `0.75` | **`85.50`** | `@hanguyen58` đã xác nhận giờ rảnh đã trừ lịch học/thi |
| 4 | **Hoàng Ngọc Tú** (`@Ralph6726`) | `Backend / AI` *(Dev/BA)* | `@nho-nguyen11` | 12 | `9.5` | `0.75` | **`85.50`** | `@Ralph6726` đã xác nhận giờ rảnh đã trừ lịch học/thi |
| 5 | **Nguyễn Nho Nguyên** (`@nho-nguyen11`) | `Fullstack / AI` *(Dev/QA)* | `@Ralph6726` | 12 | `9.5` | `0.75` | **`85.50`** | `@nho-nguyen11` đã xác nhận giờ rảnh đã trừ lịch học/thi |
| 6 | **Trương Quốc Thái** (`@truongquocthai-tlu`) | `Frontend / Dev` *(QA)* | `@nho-nguyen11` | 12 | `9.5` | `0.75` | **`85.50`** | `@truongquocthai-tlu` đã xác nhận giờ rảnh đã trừ lịch học/thi |
| | **Tổng quỹ nhân lực Nhóm 6** | **6 thành viên** | **Pair Work đủ 6/6** | | **`57.0 giờ/tuần`** | | **`513.00`** | *(6/6 thành viên đã xác nhận)* |

### 1.1. Ma trận hỗ trợ chéo & cơ sở Backup lẫn nhau
| Thành viên chính | Người Backup | Lý do hỗ trợ chéo | Khả năng & kỹ thuật có thể hỗ trợ / thay thế | Điều kiện kích hoạt Backup |
| :--- | :--- | :--- | :--- | :--- |
| **Đinh Thị Kiều** (`PM`) | `@phuonglinn` | Giao thoa mạnh ở quản trị hồ sơ & tài liệu NCKH (`BA/PM` `3–4/5`) | Rà soát tiến độ trên GitHub Projects `#10`, cập nhật biên bản/báo cáo, tổng hợp checklist bàn giao | Kiều bận lịch bảo vệ/thi hoặc cần tách riêng phần đối chiếu số liệu |
| **Nguyễn Phương Linh** (`BA`) | `@hanguyen58` | Cả hai cùng mạnh về đặc tả nghiệp vụ & tài liệu (`4/5`) | Viết/chuẩn hóa SRS, WBS, RACI, đối chiếu yêu cầu với bộ mẫu JD/CV | Linh trễ deadline tài liệu hoặc cần rà soát chéo trước khi nộp |
| **Nguyễn Thị Hồng Hà** (`BA / QA`) | `@phuonglinn` | Nền tảng `BA` tương đồng (`4/5`), hỗ trợ san tải tài liệu & kiểm soát dữ liệu | Kiểm tra tính đầy đủ của nguồn JD/CV, đối chiếu rubric/checklist, ghi nhận log lỗi cơ bản | Hà tập trung xử lý ca lỗi/scan nhiều hoặc bận lịch kiểm thử |
| **Hoàng Ngọc Tú** (`Backend / AI`) | `@nho-nguyen11` | Cả hai nằm trong nhóm kỹ thuật lõi (`AI/API` `4/5` vs `3/5`, `Hệ thống` `4/5` vs `3/5`) | Bảo trì endpoint FastAPI, kiểm tra luồng gọi Gemini/OpenAI API, debug lỗi tích hợp DB/API | Tú quá tải module `M04/M05` hoặc cần review PR nhanh |
| **Nguyễn Nho Nguyên** (`Fullstack / AI`) | `@Ralph6726` | Đối ứng trực tiếp với Tú về `Backend`, `AI` & `Git/Projects` (`4/5`) | Xử lý migration PostgreSQL, tối ưu truy vấn, gỡ lỗi xung đột merge & cấu hình môi trường | Nguyên gặp vướng ở phần nối giao diện hoặc cần chốt kiến trúc lõi |
| **Trương Quốc Thái** (`Frontend / Dev`) | `@nho-nguyen11` | Nguyên có nền `Fullstack` (`3/5` React & `3/5` Hệ thống) nên nối được UI–API | Gánh bớt component React, nối API/state, kiểm tra responsive & hỗ trợ fix bug giao diện | Thái kẹt lịch học/thi hoặc cần ghép cặp xử lý màn hình phức tạp |

> **Ghi chú kiểm thử chéo (`QA`):** `@hanguyen58` (`4/5` QA) và `@truongquocthai-tlu` (`4/5` QA) hỗ trợ chéo nhau ở khâu kiểm thử hồi quy, đối chiếu test case và rà soát bảo mật (`M06`).

---

## 2. Bảng Skill Matrix (Thang 1–5) & Giờ Đào Tạo / Pair Work *(Mục 8.2)*

**Thang đánh giá năng lực:** `1` = Chưa biết / cần hướng dẫn nhiều | `2` = Biết cơ bản | `3` = Làm được công việc cơ bản độc lập | `4` = Thành thạo | `5` = Chuyên gia, hỗ trợ được người khác.

| Thành viên (`Username`) | Python / FastAPI & Trích xuất CV | LLM API (`Gemini/OpenAI`) & AI Grounding | Hệ thống, PostgreSQL & REST API | Frontend Web (`React`) & UI/UX | BA, Tài liệu NCKH & Quản trị dự án | Quản lý Git / Projects & Rủi ro | QA / Kiểm thử & Bảo mật (`M06`) | Điểm TB | Trạng thái xác nhận |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Đinh Thị Kiều** (`@dinhthikieu1405-max`) | `2` | `2` | `2` | `2` | `3` | `4` | `3` | `2.57` | `@dinhthikieu1405-max` đã xác nhận |
| **Nguyễn Phương Linh** (`@phuonglinn`) | `2` | `2` | `2` | `2` | `4` | `3` | `3` | `2.57` | `@phuonglinn` đã xác nhận |
| **Nguyễn Thị Hồng Hà** (`@hanguyen58`) | `2` | `2` | `2` | `3` | `4` | `3` | `4` | `2.86` | `@hanguyen58` đã xác nhận |
| **Hoàng Ngọc Tú** (`@Ralph6726`) | `4` | `4` | `4` | `3` | `3` | `3` | `3` | `3.43` | `@Ralph6726` đã xác nhận |
| **Nguyễn Nho Nguyên** (`@nho-nguyen11`) | `3` | `3` | `3` | `3` | `3` | `4` | `3` | `3.14` | `@nho-nguyen11` đã xác nhận |
| **Trương Quốc Thái** (`@truongquocthai-tlu`) | `3` | `3` | `3` | `4` | `3` | `4` | `4` | `3.43` | `@truongquocthai-tlu` đã xác nhận |

### 2.1. Tổng hợp Skill Gap, tổng số giờ dự kiến cần đào tạo và cặp ghép Pair Work
| Khoảng trống kỹ năng / Rủi ro (`Skill Gap`) | Thành viên liên quan | Giờ đào tạo / nghiên cứu dự kiến | Cặp ghép `Pair Work` & `Backup` |
| :--- | :--- | :---: | :--- |
| **FastAPI & Backend cơ bản cho `M01` (`1.3.2`)** | Trương Quốc Thái (`@truongquocthai-tlu`, Backend `3/5`) | **`4.00 giờ`** *(trích từ quỹ giờ rảnh chưa phân bổ / quỹ dự phòng 15%, không cộng đè vào `417.67h`)* | **Pair Work:** `@Ralph6726` + `@truongquocthai-tlu`; **Backup:** `@nho-nguyen11` |
| **Tích hợp React 7 màn hình & QA giao diện (`1.3.8`, `1.2.2`)** | Trương Quốc Thái (`@truongquocthai-tlu`, React `4/5`) & Hồng Hà (`@hanguyen58`, UI `3/5`) | **`4.00 giờ`** *(đã tính trong `O/M/P` của `1.2.2` và `1.3.8`)* | **Pair Work:** `@truongquocthai-tlu` + `@hanguyen58`; **Backup:** `@nho-nguyen11` |
| **Thuật toán đối chiếu `M04` & Prompt AI có căn cứ `M05` (`1.3.5`, `1.3.6`)** | Hoàng Ngọc Tú (`@Ralph6726`, AI `4/5`) & Nguyễn Nho Nguyên (`@nho-nguyen11`, AI `3/5`) | **`6.00 giờ`** *(đã tính trong `O/M/P` của `1.3.5`–`1.3.6`)* | **Pair Work:** `@Ralph6726` + `@nho-nguyen11` |
| **Tổng hợp giờ dự kiến cần đào tạo / nghiên cứu** | **6 thành viên** | **`14.00 giờ`** *(`4.00h` dự phòng + `10.00h` trong PERT)* | Chi tiết phân tích SPOF xem thêm tại [03_danh_gia_va_can_bang_nguon_luc.md](./03_danh_gia_va_can_bang_nguon_luc.md) Mục 2 |

---

## 3. Bảng Hạ Tầng, Công Cụ Và Dữ Liệu *(Mục 8.3)*

> **Phụ trách rà soát:** Hạ tầng/GPU: **Hoàng Ngọc Tú (`@Ralph6726`)** | Dữ liệu CV/JD: **Nguyễn Thị Hồng Hà (`@hanguyen58`)** | API/Thư viện/Phần mềm: **Nguyễn Nho Nguyên (`@nho-nguyen11`)**

### 3.1. Bảng bóc tách cấu hình máy tính cá nhân & GPU của 6 thành viên
| STT | Thành viên (`Username`) | Model / Thiết bị | CPU | RAM | SSD / Lưu trữ | GPU / VRAM | Hệ điều hành | Ghi chú / Xác nhận |
| :-: | :--- | :--- | :--- | :---: | :---: | :--- | :--- | :--- |
| 1 | **Đinh Thị Kiều** (`@dinhthikieu1405-max`) | HP EliteBook 845 G8 Notebook PC | AMD Ryzen 5 PRO 5650U (12 CPUs, ~2.3GHz) | `16 GB` | `512 GB` | AMD Radeon Graphics *(chưa chụp tab Display)* | Windows 11 Pro 64-bit | Đã xác nhận |
| 2 | **Nguyễn Phương Linh** (`@phuonglinn`) | ASUS TUF Gaming A16 FA617NT | AMD Ryzen 7 7735HS (16 CPUs, ~3.2GHz) | `16 GB` | `512 GB` | Radeon Graphics + *(kiểm tra GPU rời ở tab Display)* | Windows 11 Home 64-bit | Đã xác nhận |
| 3 | **Nguyễn Thị Hồng Hà** (`@hanguyen58`) | LENOVO – ThinkBook 16 G6 IRL | Intel Core i5-13420H (12 CPUs, ~2.1GHz) | `16 GB` | `512 GB` | iGPU tích hợp *(chưa chụp tab Display)* | Windows 11 Pro 64-bit | Đã xác nhận |
| 4 | **Hoàng Ngọc Tú** (`@Ralph6726`) | HP Envy 13-ba1356TU | Intel Core i5-1135G7 @ 2.40GHz | `8 GB` | `512 GB` | Intel Iris Xe Graphics | Windows 11 Home 64-bit | Đã xác nhận |
| 5 | **Nguyễn Nho Nguyên** (`@nho-nguyen11`) | Dell Inspiron 16 7635 2-in-1 | AMD Ryzen 5 7530U (12 CPUs, ~2.0GHz) | `16 GB` | `512 GB` | AMD Radeon Graphics *(chưa chụp tab Display)* | Windows 11 Home 64-bit | Đã xác nhận |
| 6 | **Trương Quốc Thái** (`@truongquocthai-tlu`) | ASUS ZenBook UX325EA | Intel Core i5-1135G7 @ 2.40GHz (8 CPUs) | `8 GB` | `512 GB` | Intel Iris Xe *(chưa chụp tab Display)* | Windows 11 Home Single Language | Đã xác nhận |

> **Đánh giá đáp ứng phần cứng:** `6/6` máy đạt chuẩn chạy môi trường phát triển (`4/6` máy `16 GB` RAM, `2/6` máy `8 GB` RAM, `6/6` máy `512 GB` SSD). Dự án không tự huấn luyện LLM (`W04`) và không dựng Vector DB riêng nên **không bắt buộc GPU/VRAM rời**; 2 máy `8 GB` RAM (`@Ralph6726`, `@truongquocthai-tlu`) ưu tiên tắt tab/ứng dụng nền hoặc nối DB Cloud Free Tier khi chạy đồng thời nhiều container.

### 3.2. Bảng Cloud, API, Nguồn dữ liệu & Công cụ phần mềm
| Loại nguồn lực | Chi tiết & Nguồn lấy dữ liệu | Khả năng cung ứng & Thời hạn dùng | Giới hạn, Ràng buộc & Phương án thay thế | Xác nhận thực tế của nhóm |
| :--- | :--- | :--- | :--- | :--- |
| **Cloud / GPU & CSDL** | Dự phòng `Google Colab / Kaggle Free` nếu cần chạy script; `PostgreSQL 15` chạy local qua Docker hoặc Cloud Free Tier (`Supabase / Neon / Render Postgres Free`) | **Có sẵn (`0 VNĐ`) — Dùng xuyên suốt `12 tuần` + bảo vệ** | Colab giới hạn `~12h/phiên`; DB Free giới hạn `<= 500 MB` (đủ cho `70` JD + `22` CV). Nếu DB Cloud hết hạn dùng thử hoặc chạm giới hạn -> chuyển 100% sang `PostgreSQL 15` Docker local | `@Ralph6726` xác nhận |
| **Hosting & Tên miền Demo** | Frontend trên `Vercel Free`; Backend trên `Render Free` (kèm tên miền mặc định `.vercel.app` / `.onrender.com`) hoặc trình diễn Docker local | **Có sẵn (`0 VNĐ`) — Dùng xuyên suốt `12 tuần` + buổi bảo vệ** | `Render Free` tự sleep sau `15 phút` không có request (cold start `~30–50s`). Phương án thay thế: bật sẵn **Demo Local** qua Docker Compose khi bảo vệ hoặc nâng cấp gói trả phí (xem Bảng 4.1) | `@Ralph6726` xác nhận |
| **API (Dịch vụ AI ngoài)** | `Gemini API` (Google AI Studio Free Tier) hoặc `OpenAI API` (dự phòng), lưu API key trong `.env` phía máy chủ (`M05`) | **Có sẵn (`~1M – 2M` tokens thử nghiệm trong `12 tuần`; tốc độ gọi theo RPM/TPM/RPD của tier hiện hành)** | Bị giới hạn RPM/TPM/RPD theo quota tài khoản; hết hạn mức miễn phí thì đổi sang `OpenAI` (`<= 14 USD` / `350.000 VNĐ`) hoặc fallback đối chiếu **rule-based có căn cứ CV–JD** | `@nho-nguyen11` xác nhận |
| **Dataset (`D03` & `1.2.4`) — Nguồn dữ liệu** | **Dung lượng:** `60–80` JD (`70` JD chuẩn hóa, `< 10 MB`) + `20–25` CV mẫu (`22` CV chuẩn + `6–8` ca lỗi/scan, `< 40 MB`).<br>**Nguồn lấy dữ liệu:**<br>• **Bộ JD:** Nhóm BA/QA tự biên soạn theo khung vị trí IT Fresher/Intern và trích lọc thủ công từ tin tuyển dụng công khai hợp lệ (**TopCV, VietnamWorks, ITviec** — lưu kèm **URL nguồn & ngày truy xuất**).<br>• **Bộ CV:** Nhóm tự thiết kế giả lập/ẩn danh hoàn toàn (`PDF` có text, `DOCX` và `6–8` file lỗi/scan để test bắt lỗi `M01`) | **Có sẵn (`< 50 MB` tổng bộ mẫu) — Dùng nội bộ suốt `12 tuần`** | **Giấy phép & Pháp lý:** Tuyệt đối cấm dùng bot crawl tự động (`R01`); loại bỏ ngay nguồn thiếu xuất xứ rõ ràng. Tuyệt đối không thu thập hay sử dụng CV thật của sinh viên/ứng viên ngoài (`R03` — tuân thủ Nghị định `13/2023/NĐ-CP`) | `Xác nhận (@hanguyen58)` — đủ nguồn, ngày cập nhật và ẩn danh |
| **IDE, GitHub, Framework & Thư viện** | **IDE:** VS Code, Antigravity IDE.<br>**GitHub:** Repo `nhom06-66httt1`, GitHub Projects (`#10`).<br>**Framework:** React, FastAPI.<br>**Thư viện/Runtime:** Node.js `>= 18.x`, Python `>= 3.10`, `PyMuPDF`, `python-docx` | **Miễn phí (`6` Collaborator; MIT / mã nguồn mở) — Dùng suốt `12 tuần`** | Đúng nhánh `nhom06-66httt1`; `PyMuPDF` là `AGPL-3.0` (chỉ dùng nội bộ học thuật; dự phòng `pdfplumber`/`pypdf` MIT/BSD) | `@nho-nguyen11`, `@dinhthikieu1405-max`, `@Ralph6726`, `@truongquocthai-tlu` |

---

## 4. Ngân Sách & Quỹ Dự Phòng Rủi Ro 15% *(Nhóm 4 RBS)*

> **Phụ trách rà soát:** **Đinh Thị Kiều (`@dinhthikieu1405-max`)** tổng hợp dự toán  
> **Ghi chú định giá:** Đơn giá nhân công quy đổi **`60.000 VNĐ/giờ`** bám sát mặt bằng lương Gross **Fresher IT tại Việt Nam (`45.000 – 80.000 VNĐ/giờ`)** theo báo cáo thị trường IT Việt Nam; đây là đơn giá quy đổi học thuật nên chưa cộng chi phí chung/thuế doanh nghiệp theo Quyết định `671/QĐ-BTTTT`.

Để thực hành lập dự toán CNTT theo chuẩn PMBOK đồng thời phản ánh đúng điều kiện sinh viên, nhóm tách rõ **Chi phí nhân công quy đổi giả định** và **Chi phí thực chi trực tiếp** (kèm kịch bản nếu hết gói miễn phí tại Mục 4.1):

| Khoản mục dự toán | Cơ sở tính toán & Thời hạn sử dụng | Chi phí quy đổi (VNĐ) | Thực chi gói Free Tier (VNĐ) | Thực chi dự phòng hết Free (VNĐ) | Ghi chú phương án tối ưu |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **1. Chi phí nhân công quy đổi giả định** | `417.67` giờ công kỳ vọng cơ sở (`E`, chưa gồm `62.65h` dự phòng) × `60.000 VNĐ/giờ` (trong `12 tuần`) | `25.060.200` | `0` | `0` | Chi phí học thuật quy đổi để đánh giá giá trị công sức |
| **2. Chi phí API AI (Gemini / OpenAI)** | Thử nghiệm `M05`, kiểm thử & demo trong **`12 tuần`** (trần ngân sách `~14 USD` nếu hết Free Tier) | `350.000` | `0` | `350.000` | Dùng **Gemini API Free Tier** để giữ thực chi ở `0 VNĐ` |
| **3. Chi phí Cloud, CSDL & Hosting** | `Vercel Free` + `Render Free` + `PostgreSQL 15` Docker/Free Tier dùng suốt **`12 tuần` + buổi bảo vệ** | `0` | `0` | `0` *(xem Bảng 4.1)* | Ưu tiên Free Tier & Docker local; nếu hết Free xem chi tiết 3 phương án ở Mục 4.1 |
| **4. Chi phí Dữ liệu JD / CV mẫu (`D03` & `1.2.4`)** | Tự biên soạn & ẩn danh nội bộ dùng suốt **`12 tuần`** | `0` | `0` | `0` | Không mua dataset; cấm crawl trái phép (`R01`) |
| **5. Chi phí In ấn & Văn phòng phẩm báo cáo** | In ấn tài liệu, đóng quyển báo cáo NCKH & slide cho **1 lần nghiệm thu/bảo vệ cuối kỳ** (Tuần 11–12) | `150.000` | `0` | `150.000` | Tách riêng khỏi Cloud; về `0 VNĐ` nếu chỉ nộp bản mềm |
| **Tổng chi phí cơ sở (Baseline Cost)** | Tổng mục `1 + 2 + 3 + 4 + 5` | **`25.560.200`** | **`0`** | **`500.000`** | Khớp 100% với tệp `02_bang_uoc_luong_pert_wbs.md` |
| **6. Quỹ dự phòng rủi ro (`Contingency 15%`)** | `15% × Tổng chi phí cơ sở` *(tương ứng `62.65 giờ` dự phòng tiến độ)* | **`3.834.030`** | **`0`** | **`75.000`** | Chỉ giải ngân khi phát sinh CR/rủi ro đã duyệt |
| **TỔNG DỰ TOÁN DỰ ÁN** | **Baseline + Dự phòng 15%** | **`29.394.230`** | **`0`** | **`575.000`** | Đảm bảo mức thực chi sinh viên từ `0` đến tối đa `575.000 VNĐ` |

### 4.1. Bảng bóc tách chi phí hạ tầng Cloud/Hosting & API theo từng phương án (Khung 12 tuần / 3 tháng)

Để tránh ước lượng chung chung, bảng dưới đây tách rõ **chi phí từng thành phần** (Frontend, Backend, Database, AI API) cho 3 phương án vận hành xuyên suốt **`12 tuần` (`3 tháng`)** *(tỷ giá quy đổi tham chiếu `1 USD = 26.000 VNĐ`)*:

| Phương án vận hành | Chi tiết từng dịch vụ & cấu hình | Đơn giá / tháng | Tổng chi phí 12 tuần (3 tháng) | Điều kiện áp dụng |
| :--- | :--- | :---: | :---: | :--- |
| **Phương án 1: Free Tier + Docker Local** *(Phương án chính)* | • **Frontend:** Vercel Free (`0 USD`)<br>• **Backend:** Render Free (`0 USD`, tự sleep sau 15 phút)<br>• **Database:** PostgreSQL 15 Docker Local (`0 USD`) hoặc Neon/Supabase Free (`<= 500 MB`)<br>• **AI API:** Gemini API Free Tier (`0 USD`) | **`0 VNĐ/tháng`** | **`0 VNĐ`** | **Áp dụng mặc định** cho toàn bộ 12 tuần phát triển và trình diễn local/demo bảo vệ |
| **Phương án 2: Nâng cấp gói cơ bản khi hết Free** *(Giữ server luôn bật & DB Cloud)* | • **Frontend:** Vercel Free (`0 USD`)<br>• **Backend:** Render Starter (`0.5 CPU / 512 MB RAM`, không ngủ đông) = **`$7/tháng`** (`182.000 VNĐ`)<br>• **Database:** Render Postgres Basic (`256 MB RAM / 1 GB SSD`) = **`$6/tháng`** (`156.000 VNĐ`)<br>• **AI API:** Giữ Gemini Free Tier (`0 VNĐ`) hoặc nạp trả phí tối đa **`$4.5/tháng`** (`117.000 VNĐ`) | • **Chỉ Cloud:** `$13/tháng` (`338.000 VNĐ`)<br>• **Cloud + AI API:** `$17.5/tháng` (`455.000 VNĐ`) | • **Chỉ Cloud:** **`1.014.000 VNĐ`**<br>• **Cloud + AI API:** **`1.364.000 VNĐ`** *(gồm `350.000 VNĐ` AI API ở Mục 2)* | Kích hoạt nếu DB miễn phí hết hạn/đầy dung lượng và hội đồng yêu cầu chạy link online 24/7 không dùng Docker local |
| **Phương án 3: Hạ tầng Cloud độc lập mở rộng** *(Tách DB chuyên dụng & băng thông lớn)* | • **Frontend:** Vercel Pro = **`$20/tháng`** (`520.000 VNĐ`)<br>• **Backend:** Render Standard (`1 CPU / 2 GB RAM`) = **`$25/tháng`** (`650.000 VNĐ`)<br>• **Database:** Supabase Pro / Neon Launch (`8 GB SSD`, backup tự động) = **`$25/tháng`** (`650.000 VNĐ`)<br>• **AI API:** Trả phí theo token = **`$10/tháng`** (`260.000 VNĐ`) | • **Chỉ Cloud:** `$70/tháng` (`1.820.000 VNĐ`)<br>• **Cloud + AI API:** `$80/tháng` (`2.080.000 VNĐ`) | • **Chỉ Cloud:** **`5.460.000 VNĐ`**<br>• **Cloud + AI API:** **`6.240.000 VNĐ`** | Chỉ dùng nếu mở rộng thành sản phẩm triển khai thực tế cho hàng trăm sinh viên truy cập đồng thời *(ngoài phạm vi NCKH học phần)* |