# 01 – CƠ CẤU VÀ NĂNG LỰC NGUỒN LỰC DỰ ÁN: CAREERPATH AI

> **Đề tài NCKH (STT 57):** Nghiên cứu và xây dựng AI Agent tư vấn và tìm Job thông minh cho sinh viên mới ra trường  
> **Sản phẩm:** **CareerPath AI** – Trợ lý nghề nghiệp thông minh | **Nhóm:** Nhóm 6 (`nhom06-66httt1`) – Lớp `66HTTT1` (`CSE392`)  
> **Phạm vi tham chiếu:** [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md) (26 gói WBS Cấp 3), [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md) và [danhsachnhom.md](../../../danhsachnhom.md).  
> **Cấu trúc tài liệu (theo Mục 8 – BTH 03):** `1. Bảng RBS nhân sự` → `2. Bảng Skill Matrix` → `3. Bảng Hạ tầng, Công cụ và Dữ liệu` → `4. Ngân sách & Quỹ dự phòng 15%`.

---

## 1. Bảng RBS Nhân Sự & Quỹ Giờ Khả Dụng (`Available Hours`)

- **Khung thời gian ước lượng hiện hành (đồng bộ TH4 – `22/12/2026`):** **`24 tuần` (`168` ngày: `05/10/2026 – 22/03/2027`)**, gồm `18` tuần bình thường (`9.00h` hữu dụng/tuần), `4` tuần thi (`W5–6`, `W11–12`: `4.50h` hữu dụng/tuần) và `2` tuần nghỉ Tết Nguyên Đán 2027 (`W18–19`: `01/02–14/02/2027`, `0.00h`).
- **Lịch sử điều chỉnh:** Phương án cũ dùng `12 tuần × 9.5h/tuần × 0.75 = 85.50h/người` (`513.00h` toàn nhóm). Theo góp ý của giảng viên (`9.5h/tuần` hơi ít, khuyến nghị `12h/tuần`) và kết quả kiểm chứng tải theo tuần, Nhóm trưởng thống nhất nâng mức cam kết lên **`12.0h/người/tuần`** (`Focus Factor 0.75` → **`9.00h` hữu dụng/tuần thường**) trên khung **`24 tuần`** (`18 × 9.00 + 4 × 4.50 + 2 × 0 = 180.00h/người`, tổng nhóm **`1.080.00h`**).

| STT | Thành viên (`Username`) | Vai trò | Backup / Dự phòng | Tuần thường / Thi / Tết | Giờ cam kết thô/tuần | Focus Factor | **Available Hours 24 tuần (giờ)** | Trạng thái xác nhận |
| :-: | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :--- |
| 1 | **Đinh Thị Kiều** (`@dinhthikieu1405-max`) | `PM` *(Điều phối & Quản trị)* | `@phuonglinn` | `18 / 4 / 2` | `12.0` *(thi `6.0`)* | `0.75` | **`180.00`** | `[ ]` Chờ xác nhận mức `12h/w` & `24` tuần |
| 2 | **Nguyễn Phương Linh** (`@phuonglinn`) | `BA` *(Phân tích & Tài liệu)* | `@hanguyen58` | `18 / 4 / 2` | `12.0` *(thi `6.0`)* | `0.75` | **`180.00`** | `[ ]` Chờ xác nhận mức `12h/w` & `24` tuần |
| 3 | **Nguyễn Thị Hồng Hà** (`@hanguyen58`) | `BA / QA` *(Dữ liệu & Kiểm thử)* | `@phuonglinn` | `18 / 4 / 2` | `12.0` *(thi `6.0`)* | `0.75` | **`180.00`** | `[ ]` Chờ xác nhận mức `12h/w` & `24` tuần |
| 4 | **Hoàng Ngọc Tú** (`@Ralph6726`) | `Backend / AI` *(Dev/BA)* | `@nho-nguyen11` | `18 / 4 / 2` | `12.0` *(thi `6.0`)* | `0.75` | **`180.00`** | `[ ]` Chờ xác nhận mức `12h/w` & `24` tuần |
| 5 | **Nguyễn Nho Nguyên** (`@nho-nguyen11`) | `Fullstack / AI` *(Dev/QA)* | `@Ralph6726` | `18 / 4 / 2` | `12.0` *(thi `6.0`)* | `0.75` | **`180.00`** | `[ ]` Chờ xác nhận mức `12h/w` & `24` tuần |
| 6 | **Trương Quốc Thái** (`@truongquocthai-tlu`) | `Frontend / Dev` *(QA)* | `@nho-nguyen11` | `18 / 4 / 2` | `12.0` *(thi `6.0`)* | `0.75` | **`180.00`** | `[ ]` Chờ xác nhận mức `12h/w` & `24` tuần |
| | **Tổng quỹ nhân lực Nhóm 6** | **6 thành viên** | **Pair Work đủ 6/6** | **24 tuần** | **`72.0 giờ/tuần`** | | **`1.080.00`** | *(Lịch sử cũ 12 tuần: `513.00h`)* |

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
| **Cloud / GPU & CSDL** | Dự phòng `Google Colab / Kaggle Free`; `PostgreSQL 15` Docker Local hoặc **Neon Free (`1 GB`, `100 CU-hours/tháng`, scale-to-zero `5 phút`)** / **Supabase Free (`500 MB`, pause sau `7 ngày` không dùng)** | **Có sẵn (`0 VNĐ`) — Dùng xuyên suốt `24 tuần` + bảo vệ** | **Lưu ý kỹ thuật (`22/12/2026`):** `Render Free Postgres` tự hết hạn/xóa sau **`30 ngày`**, nên **không** dùng suốt 24 tuần; ưu tiên `Docker Local` + `Neon Free` / `Supabase Free` | `@Ralph6726` xác nhận |
| **Hosting & Tên miền Demo** | Frontend trên `Vercel Hobby` (`$0`, phi thương mại); Backend trên `Render Free` (`$0`, spin down sau `15 phút`) hoặc trình diễn Docker local | **Có sẵn (`0 VNĐ`) — Dùng xuyên suốt `24 tuần` + buổi bảo vệ** | `Render Free` ngủ đông sau `15 phút` (cold start `~30–50s`); nếu cần online 24/7 ở tháng cuối bảo vệ hoặc suốt 6 tháng, xem Bảng 4.1 (`Đề xuất`) | `@Ralph6726` xác nhận |
| **API (Dịch vụ AI ngoài)** | `Gemini API` (Google AI Studio Free Tier, theo RPM/RPD) hoặc `OpenAI API` (dự phòng trả phí theo token) | **Có sẵn (`~1M – 2M` tokens thử nghiệm; phụ thuộc khối lượng test, không phụ thuộc số tuần)** | Free Tier của Google AI Studio có giới hạn RPM/RPD và prompt có thể được dùng để cải thiện mô hình; hết Free Tier -> chuyển `OpenAI/Gemini Paid` (`<= 14 USD` / `350.000 VNĐ`) hoặc fallback rule-based | `@nho-nguyen11` xác nhận |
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

### 4.1. Bảng phương án dự phòng chi phí khi hết Free Tier / Quota *(Tra cứu ngày `22–23/12/2026` – Đề xuất chờ PM duyệt)*

> **Nguyên tắc đồng bộ & kiểm soát chi phí:**
> - **Giữ nguyên ngân sách chính:** **`29.394.230 VNĐ`** (gồm `28.819.230 VNĐ` nhân công quy đổi & `15%` dự phòng; **`0 – 575.000 VNĐ`** thực chi dự kiến gồm `350.000 VNĐ` API + `150.000 VNĐ` In ấn + `75.000 VNĐ` dự phòng). Không tính trùng khoản `350.000 VNĐ` API hoặc `15%` dự phòng đã có trong ngân sách chính.
> - **Lịch sử & Tỷ giá:** Bản gốc `07d987c` (`230.00h`) là `16.330.000 VNĐ`; tăng lên `29.394.230 VNĐ` ở `4cba1a8` do Effort tăng `230h → 417.67h`, không phải do đổi `12 → 24` tuần. Mức `350.000 VNĐ` API là trần VNĐ gốc (`14 USD × 25.000`); nếu tính `14 USD × 26.000 = 364.000 VNĐ`, phần chênh `+14.000 VNĐ` nằm trong `15%` dự phòng.

| Dịch vụ / Công cụ | Gói miễn phí đang dùng | Giới hạn Free Tier | Tình huống cần trả phí | Phương án miễn phí thay thế | Phương án trả phí | Đơn giá *(Nguồn chính thức)* | Chi phí dự trù | Điều kiện kích hoạt |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: | :--- |
| **Frontend (`Vercel`)** | Vercel Hobby (`$0`) | Phi thương mại, `1 TB` transfer/tháng | Dự án thương mại hoặc vượt quota build/băng thông | GitHub Pages / chạy local Docker (`0 VNĐ`) | Vercel Pro (`$20/tháng/seat`) | `$20/tháng` (`520.000 VNĐ`, `vercel.com/pricing`) | `0` *(chỉ bật nếu thương mại)* | Chỉ kích hoạt nếu có yêu cầu thương mại hóa ngoài học phần |
| **Backend (`Render`)** | Render Free Web (`$0`) | `0.1 CPU`, `512 MB RAM`, spin down sau `15 phút` | Cần server chạy 24/7 không ngủ đông khi bảo vệ | Bật sẵn Demo Local qua Docker Compose (`0 VNĐ`) | Render Starter Web | `$7/tháng` (`182.000 VNĐ`, `render.com/pricing`) | `182.000` *(1 tháng)* – `1.092.000` *(6 tháng)* | PM duyệt khi hội đồng yêu cầu link online không cold-start |
| **Database (`PostgreSQL`)** | Docker Local (`$0`) / Neon Free (`$0`) | Neon: `1 GB`, `100 CU-h/tháng`; Supabase: `500 MB`, pause `7 ngày`; Render Free DB **xóa sau `30 ngày`** | Hết `100 CU-h` hoặc cần DB Cloud liên tục 24/7 | PostgreSQL `15` Docker Local (`0 VNĐ`, không giới hạn) | Render Postgres Basic (`256 MB`, `1 GB`) | `$6/tháng` (`156.000 VNĐ`, `render.com/pricing`) | `156.000` *(1 tháng)* – `936.000` *(6 tháng)* | Hết hạn/quota DB Cloud Free hoặc cần demo online ổn định |
| **AI API (`Gemini / OpenAI`)** | Gemini API Free Tier (`$0`) | Giới hạn RPM/RPD theo tài khoản Google AI Studio | Hết quota/token miễn phí hoặc cần bảo mật không train trên prompt | Rule-based đối chiếu CV–JD có căn cứ (`M04`) | Gemini 2.5 Flash Paid / GPT-4o mini | Gemini: `$0.30/1M` in, `$2.50/1M` out; GPT-4o mini: `$0.15/$0.60` (`ai.google.dev`) | `<= 350.000 VNĐ` *(đã có sẵn trong ngân sách chính)* | Hết quota Free Tier trong lúc chạy `48` test case hoặc demo |
| **Tên miền & SSL** | Subdomain `*.vercel.app` / `*.onrender.com` (`$0`) | Subdomain mặc định kèm SSL tự động | Hội đồng yêu cầu tên miền riêng | `.id.vn` miễn phí `2` năm cho SV `18–23` tuổi (VNNIC) | `.com` qua Cloudflare Registrar | `.com`: `$11.17/năm` (`290.420 VNĐ`, `cloudflare.com`); `.id.vn`: `10k + 50k/năm` (`vnnic.vn`) | `0` *(`.id.vn`)* – `290.420` *(`.com`)* | Chỉ mua nếu PM xác nhận bắt buộc có domain riêng |
| **GitHub & AI Coding** | GitHub Free (`$0`) | `2.000` phút Actions/tháng, `500 MB` Packages | Vượt phút CI/CD hoặc cần Copilot cá nhân | Giảm tần suất CI, tự review code (`0 VNĐ`) | GitHub Copilot Pro *(tùy chọn cá nhân)* | `$10/tháng` (`260.000 VNĐ`, `github.com/pricing`) | `0` *(không thuộc chi phí bắt buộc dự án)* | Cá nhân tự cân nhắc nếu cần, không trích quỹ nhóm |
| **Backup & Lưu trữ** | GitHub + `pg_dump` Docker Local (`$0`) | Giới hạn dung lượng repo (`< 50 MB` dataset) | Cần lưu trữ file CV/backup cloud riêng | Lưu local + Google Drive cá nhân (`0 VNĐ`) | Object Storage (`S3 / Backblaze B2`) | `~$0.006–$0.023/GB/tháng` (`< 15.000 VNĐ/tháng`) | `0 – 90.000` | Chỉ mở nếu lưu trữ > `1 GB` ngoài local |

### 4.2. Tổng hợp các Kịch bản ngân sách `24` tuần *(Tách riêng API AI & In ấn; không tính trùng dự phòng)*

- **Tách riêng 2 khoản thực chi chính trong Kịch bản `2C`:**
  - **API AI trả phí (`Gemini / OpenAI`):** `350.000 VNĐ` cơ sở + `52.500 VNĐ` dự phòng (`15%`) = **`402.500 VNĐ`**
  - **In ấn & Văn phòng phẩm báo cáo:** `150.000 VNĐ` cơ sở + `22.500 VNĐ` dự phòng (`15%`) = **`172.500 VNĐ`**
  - **Tổng thực chi `2C` (`API AI + In ấn`):** `500.000 VNĐ` cơ sở + `75.000 VNĐ` dự phòng = **`575.000 VNĐ`**

| Kịch bản ngân sách | Khoản đã bao gồm | Thực chi cơ sở | Dự phòng `15%` | **Tổng thực chi** | **Tổng ngân sách (gồm nhân công `28.819.230`)** | **Bình quân / 1 TV (`÷ 6`)** |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **1. Free Tier & Local hoàn toàn** | `0 VNĐ` *(toàn bộ miễn phí)* | `0` | `0` | **`0`** | **`28.819.230`** | **`0 VNĐ/người`** |
| **2A. Chỉ In ấn** *(dùng AI Free Tier)* | In ấn (`150k` + `22.5k`) | `150.000` | `22.500` | **`172.500`** | **`28.991.730`** | **`~28.750 VNĐ/người`** |
| **2B. Chỉ API AI trả phí** *(nộp PDF mềm)* | API AI (`350k` + `52.5k`) | `350.000` | `52.500` | **`402.500`** | **`29.221.730`** | **`~67.083 VNĐ/người`** |
| **2C. API AI + In ấn** *(Phương án chính)* | API AI (`402.5k`) + In ấn (`172.5k`) | `500.000` | `75.000` | **`575.000`** | **`29.394.230`** *(Ngân sách chính)* | **`~95.833 VNĐ/người`** |
| **3. Cloud `1` tháng cuối bảo vệ** | `2C` + Render Web & DB (`$13 = 338k`) | `838.000` | `125.700` | **`963.700`** | **`29.782.930`** *(Đề xuất dự phòng)* | **`~160.617 VNĐ/người`** |
| **4. API + Cloud `2` tháng + Domain `.com`** | `2C` + Cloud `2` tháng (`676k`) + `.com` (`290.42k`) | `1.466.420` | `219.963` | **`1.686.383`** | **`30.505.613`** *(Đề xuất dự phòng)* | **`~281.064 VNĐ/người`** |
| **5. Cloud `24` tuần (`6` tháng) + `.com`** | `2C` + Cloud `6` tháng (`2.028k`) + `.com` (`290.42k`) | `2.818.420` | `422.763` | **`3.241.183`** | **`32.060.413`** *(Kịch bản chi phí cao nhất trong các phương án đang xét)* | **`~540.197 VNĐ/người`** |

> **Quy tắc giải ngân & phê duyệt:** Mọi khoản chi vượt quá `0 VNĐ` (đặc biệt từ Kịch bản `2` đến `5`) **không** tự động kích hoạt thanh toán; bắt buộc phải được Nhóm trưởng (`@dinhthikieu1405-max`) phê duyệt trước khi chi tiêu.