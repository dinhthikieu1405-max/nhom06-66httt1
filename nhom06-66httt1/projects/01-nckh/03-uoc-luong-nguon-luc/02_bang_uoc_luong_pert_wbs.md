# 02 – BẢNG ƯỚC LƯỢNG PERT 3 ĐIỂM THEO WBS & DỰ TOÁN: CAREERPATH AI

> **Đề tài NCKH (STT 57):** Nghiên cứu và xây dựng AI Agent tư vấn và tìm Job thông minh cho sinh viên mới ra trường  
> **Đầu vào:** 26 gói WBS Cấp 3 từ [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md), RACI từ [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md) và cấu trúc năng lực tại [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md).  
> **Quy tắc kiểm soát phạm vi:** Chỉ ước lượng 100% gói In-Scope (`1.1.1`–`1.5.4`) và 5 công việc ẩn bắt buộc (`HT-01`–`HT-05`). **Tuyệt đối không đưa `W01–W04` (Out-of-Scope) vào bảng ước lượng.**

---

## 1. Công Thức PERT, Quy Tắc Làm Tròn Và Quy Ước Đọc Bảng

- **Ước lượng 3 điểm (đơn vị: giờ công – `person-hours`), thỏa mãn `O <= M <= P`:**
  - `E = (O + 4×M + P) / 6` *(Giờ công kỳ vọng, giữ **2 chữ số thập phân** trong bảng PERT)*
  - `sigma = (P - O) / 6` *(Độ lệch chuẩn, giữ **2 chữ số thập phân** trong bảng PERT)*
- **Quy tắc làm tròn & đồng bộ sang GitHub Project #10:** Bảng PERT luôn giữ giá trị chính xác đến 2 chữ số thập phân (`E`). Khi cập nhật trường `Estimate` lên GitHub Project #10, dùng đúng giá trị `E` (hoặc quy tròn số nguyên gần nhất nếu trường giao diện chỉ nhận số nguyên — khi đó bảng PERT vẫn giữ nguyên 2 chữ số thập phân và ghi chú rõ giá trị quy tròn).
- **Cảnh báo rủi ro tiến độ:** Đánh dấu **`[!]`** tại cột `Cảnh báo` đối với các gói có **`sigma >= 2.00`** (độ bất định cao, cần theo dõi sát hoặc chuẩn bị phương án dự phòng).
- **Trạng thái phân công & Ánh xạ Issue (TH2):** Cột `Issue (TH2)` tham chiếu 1-1 tới các Issue theo `[WBS 1.x.y]` đã lập tại [01_anh_xa_wbs_va_github_issues.md](../02-github-projects/01_anh_xa_wbs_va_github_issues.md) (trong đó `M01–M06` kế thừa từ 6 Issue cũ bên `CareerPath-AI` gắn mã `1.3.2`–`1.3.7`); cột `Phụ trách Task 03 (Trước cân bằng)` phản ánh phân bổ chuyên môn để các thành viên tự kiểm tra/điều chỉnh.

---

## 2. Bảng Ước Lượng PERT 3 Điểm (26 Gói WBS Cấp 3 + 5 Công Việc Ẩn)

| Mã WBS | Issue (`TH2`) | Tên gói công việc *(khớp `03` & `TH2`)* | RACI (`04`) | Phụ trách Task 03 *(Trước cân bằng)* | `O` (h) | `M` (h) | `P` (h) | **`E` (h)** | **`sigma`** | Cảnh báo | Cơ sở ước lượng (Basis of Estimates) & Xác nhận |
| :---: | :---: | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`1.1.1`** | `[WBS 1.1.1]` | Thiết lập kho GitHub, danh sách nhóm và quy chuẩn Git | `A/R:` Kiều | **Kiều** (`@dinhthikieu1405-max`) | `2` | `3` | `4` | **`3.00`** | `0.33` | — | Đã thực hiện ở Task 01: tạo repo fork, nhánh `nhom06-66httt1`, `danhsachnhom.md` 6 thành viên. `@dinhthikieu1405-max`đã xác nhận/điều chỉnh O, M, P |
| **`1.1.2`** | `[WBS 1.1.2]` | Xác định bối cảnh, mục tiêu SMART và stakeholders | `R:` Linh, `A:` Kiều | **Linh** (`@phuonglinn`) | `3` | `4` | `5` | **`4.00`** | `0.33` | — | Dựa trên khối lượng `01_tong_quan_va_muc_tieu.md` (~76 dòng, 5 mục tiêu SMART, 4 nhóm stakeholders). `@phuonglinn` đã xác nhận/điều chỉnh O, M, P |
| **`1.1.3`** | `[WBS 1.1.3]` | Xây dựng tuyên bố phạm vi, MoSCoW và tiêu chí nghiệm thu | `R:` Hà, `A:` Kiều | **Linh** (`@phuonglinn`) *(phối hợp Hà)* | `4` | `5` | `6` | **`5.00`** | `0.33` | — | Dựa trên `02_tuyen_bo_pham_vi.md` (152 dòng, 18 mã MoSCoW, 6 Deliverables, bảng nghiệm thu). `@phuonglinn & @hanguyen58` đã xác nhận/điều chỉnh O, M, P |
| **`1.1.4`** | `[WBS 1.1.4]` | Xây dựng WBS 3 cấp và từ điển WBS | `R:` Tú, `A:` Kiều | **Linh** (`@phuonglinn`) *(phối hợp Tú)* | `3` | `4` | `5` | **`4.00`** | `0.33` | — | Cây WBS 3 cấp, 26 dòng Từ điển WBS và bảng đối chiếu MoSCoW trong `03`. `@phuonglinn & @Raph7626 ` đã xác nhận/điều chỉnh O, M, P` |
| **`1.1.5`** | `[WBS 1.1.5]` | Xây dựng RACI và cơ chế kiểm soát phạm vi | `R:` Nguyên, `A:` Kiều | **Linh** (`@phuonglinn`) *(phối hợp Nguyên)* | `3` | `4` | `5` | **`4.00`** | `0.33` | — | Ma trận RACI 26 dòng × 6 người, RACI CR 6 bước và kiểm soát 3 trụ cột trong `04`. `@phuonglinn & @nho-nguyen11` đã xác nhận/điều chỉnh O, M, P` |
| **`1.1.6`** | `[WBS 1.1.6]` | Xây dựng quy trình kiểm soát thay đổi và biểu mẫu CR | `R:` Thái, `A:` Kiều | **Linh** (`@phuonglinn`) *(phối hợp Thái)* | `3` | `4` | `5` | **`4.00`** | `0.33` | — | Quy trình CR 6 bước, Mermaid, biểu mẫu CR, 3 ví dụ và Change Log trong `05`. `@phuonglinn & @truongquocthai-tlu`đã xác nhận/điều chỉnh O, M, P |
| **`1.1.7`** | `[WBS 1.1.7]` | Lập Gantt, Product Backlog, GitHub Projects và sổ rủi ro | `A/R:` Kiều, `R:` Thái | **Kiều** (`@dinhthikieu1405-max`) | `5` | `7` | `9` | **`7.00`** | `0.67` | — | Cấu hình Project #10, ánh xạ 26 Issues, lập lịch Gantt 6 tuần và Risk Register 4 rủi ro chính. `@dinhthikieu1405-max`đã xác nhận/điều chỉnh O, M, P |
| **`1.2.1`** | `[WBS 1.2.1]` | Thiết kế kiến trúc logic 5 tầng, PostgreSQL và REST API | `R:` Tú, Nguyên | **Tú** (`@Raph7626`) | `6` | `8` | `10` | **`8.00`** | `0.67` | — | Thiết kế kiến trúc 5 tầng, ~6 bảng ERD PostgreSQL và đặc tả 6 nhóm REST API (`M01–M06`). `@Raph7626`đã xác nhận O, M, P` |
| **`1.2.2`** | `[WBS 1.2.2]` | Thiết kế luồng 5 bước và wireframe responsive | `R:` Linh, Hà | **Hà** (`@hanguyen58`) | `6` | `8` | `10` | **`8.00`** | `0.67` | — | Thiết kế 5–6 màn hình chính (CV, lọc JD, chi tiết JD, đối chiếu/tư vấn, xóa CV) + trạng thái tải/lỗi. `@hanguyen58` đã xác nhận O, M, P |
| **`1.2.3`** | `[WBS 1.2.3]` | Chuẩn hóa bộ JD minh họa (kèm nguồn và ngày cập nhật) | `R:` Linh, Hà | **Thái** (`@truongquocthai-tlu`) | `6` | `8` | `10` | **`8.00`** | `0.67` | — | Thu thập hợp pháp/biên soạn `30–50` JD mẫu CNTT (nhóm vị trí Frontend/Backend/BA/QA cho SV mới ra trường), chuẩn hóa JSON/CSV đủ trường kỹ năng, nguồn & ngày (`R01`). `@truongquocthai-tlu` đã xác nhận O, M, P *(theo bản nhóm chốt tại `e9dbea1`)* |
| **`1.2.4`** | `[WBS 1.2.4]` | Chuẩn bị bộ dữ liệu CV mẫu kiểm thử | `R:` Nguyên, Thái | **Tú** (`@Raph7626`) | `4` | `6` | `8` | **`6.00`** | `0.67` | — | Tạo `10–15` CV giả lập ẩn danh (`PDF`/`DOCX`) và 4–5 ca lỗi định dạng/file scan. `@Raph7626` đã xác nhận O, M, P |
| **`1.3.1`** | `[WBS 1.3.1]` | Khởi tạo Backend FastAPI, PostgreSQL, `.env` và hạ tầng *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Tú** (`@Raph7626`) | `5` | `7` | `9` | **`7.00`** | `0.67` | — | Khởi tạo FastAPI, SQLAlchemy/PostgreSQL migrations, `.env.example`, middleware bảo mật cơ bản. `@Raph7626` đã xác nhận O, M, P` |
| **`1.3.2`** | `[WBS 1.3.2]` *(Issue `M01` cũ)* | `[M01]` Hồ sơ và tải CV (`POST /api/profiles`, `/api/cvs`) *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Tú** (`@Raph7626`) | `5` | `6` | `10` | **`6.50`** | `0.83` | — | 2 API endpoints, kiểm tra MIME/dung lượng tệp PDF/DOCX và lưu trữ an toàn. `@Raph7626`đã xác nhận O, M, P |
| **`1.3.3`** | `[WBS 1.3.3]` *(Issue `M02` cũ)* | `[M02]` Trích xuất nội dung CV (`POST /api/cvs/{id}/extract`) *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Tú** (`@Raph7626`) | `5` | `7` | `12` | **`7.50`** | `1.17` | — | Tích hợp `PyMuPDF` & `python-docx`, chuẩn hóa text và xử lý ngoại lệ PDF scan/hỏng. `@Raph7626 ` xác nhận O, M, P |
| **`1.3.4`** | `[WBS 1.3.4]` *(Issue `M03` cũ)* | `[M03]` Danh sách, tìm/lọc và chi tiết JD (`GET /api/jobs`) *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Nguyên** (`@nho-nguyen11`) | `6` | `8` | `10` | **`8.00`** | `0.67` | — | Script seed JD từ `1.2.3`, API tìm kiếm từ khóa, lọc tiêu chí và hiển thị nguồn/ngày. `@nho-nguyen11 `xác nhận/điều chỉnh O, M, P |
| **`1.3.5`** | `[WBS 1.3.5]` *(Issue `M04` cũ)* | `[M04]` Đối chiếu CV–JD và gợi ý việc làm (`POST /api/matches`) *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Tú** (`@Raph7626`) | `7` | `10` | `19` | **`11.00`** | **`2.00`** | **`[!]`** | Xây dựng thuật toán đối chiếu tách rõ yêu cầu phù hợp & thiếu minh chứng; bất định cao ở độ chính xác khớp kỹ năng. `@Raph7626` xác nhận O, M, P` |
| **`1.3.6`** | `[WBS 1.3.6]` *(Issue `M05` cũ)* | `[M05]` AI tư vấn có căn cứ, rate limit & xử lý lỗi API *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Tú** (`@Raph7626`) | `7` | `10` | `19` | **`11.00`** | **`2.00`** | **`[!]`** | Prompt grounding theo CV–JD, ẩn danh PII trước khi gửi API, rate limit & fallback lỗi API AI. `@Raph7626 ` xác nhận O, M, P |
| **`1.3.7`** | `[WBS 1.3.7]` *(Issue `M06` cũ)* | `[M06]` Bảo vệ, kiểm soát truy cập và xóa CV (`DELETE /api/cvs/{id}`) *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Nguyên** (`@nho-nguyen11`) | `5` | `6` | `10` | **`6.50`** | `0.83` | — | Kiểm soát quyền sở hữu CV, từ chối truy cập trái phép và xóa triệt để DB/tệp liên quan. `@nho-nguyen11 ` xác nhận/điều chỉnh O, M, P |
| **`1.3.8`** | `[WBS 1.3.8]` | Tích hợp Frontend Web responsive (`React`) luồng `M01–M06` *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Thái** (`@truongquocthai-tlu`) | `12` | `16` | `26` | **`17.00`** | **`2.33`** | **`[!]`** | Dựng `5–6` màn hình React responsive theo `1.2.2`, nối 6 nhóm REST API `M01–M06`, hiển thị căn cứ CV–JD, xác nhận xóa CV và xử lý trạng thái tải/rỗng/lỗi; bất định cao ở tích hợp toàn luồng. `@truongquocthai-tlu` xác nhận O, M, P *(theo bản nhóm chốt tại `e9dbea1`)* |
| **`1.4.1`** | `[WBS 1.4.1]` | `[Tùy chọn - Should]` Skill Gaps (`S01`) & Lộ trình học tập (`S02`) *(chờ CR)* | `R:` Tú, Nguyên | **Nguyên** (`@nho-nguyen11`) | `5` | `7` | `18` | **`8.50`** | **`2.17`** | **`[!]`** | Chỉ kích hoạt qua CR sau `M01–M06`: phân tích kỹ năng cứng/mềm thiếu và sinh lộ trình trong giới hạn token. `@nho-nguyen11 ` xác nhận/điều chỉnh O, M, P |
| **`1.4.2`** | `[WBS 1.4.2]` | `[Tùy chọn - Should]` Gợi ý sửa CV (`S03`) & Dashboard (`S04`) *(chờ CR)* | `R:` Tú, Nguyên | **Nguyên** (`@nho-nguyen11`) | `5` | `7` | `18` | **`8.50`** | **`2.17`** | **`[!]`** | Chỉ kích hoạt qua CR: sinh đề xuất sửa CV (không bịa đặt, không ghi đè gốc) + dashboard tự đánh dấu. `@nho-nguyen11 ` xác nhận/điều chỉnh O, M, P` |
| **`1.4.3`** | `[WBS 1.4.3]` | `[Tùy chọn - Could]` Tính năng nâng cao ưu tiên thấp (`C01–C04`) *(chờ CR)* | `R:` Tú, Nguyên | **Nguyên** (`@nho-nguyen11`) | `5` | `8` | `20` | **`9.50`** | **`2.50`** | **`[!]`** | Chỉ mở qua CR khi dư nguồn lực: mô phỏng phỏng vấn/nháp thư ứng tuyển/thông báo/thống kê JD mẫu. `@nho-nguyen11` xác nhận O, M, P |
| **`1.5.1`** | `[WBS 1.5.1]` | Thiết kế bộ kịch bản kiểm thử (`M01–M06`, ca biên và lỗi) | `R:` Hà, Nguyên, Thái | **Hà** (`@hanguyen58`) | `4` | `6` | `8` | **`6.00`** | `0.67` | — | Viết ~25–30 test cases bao phủ `M01–M06`, lỗi định dạng, lỗi API AI và kiểm tra xóa dữ liệu CV. `@hanguyen58 ` xác nhận O, M, P` |
| **`1.5.2`** | `[WBS 1.5.2]` | Thực thi kiểm thử, ghi nhận Pass/Fail và tổng hợp minh chứng (`D05`) | `R:` Hà, Nguyên, Thái | **Hà** (`@hanguyen58`) | `6` | `8` | `13` | **`8.50`** | `1.17` | — | Chạy toàn bộ test cases trên bộ mẫu `1.2.3–1.2.4`, chụp ảnh UI/Swagger/DB và lập báo cáo `D05`. `@hanguyen58` xác nhận O, M, P` |
| **`1.5.3`** | `[WBS 1.5.3]` | Biên soạn tài liệu hướng dẫn sử dụng và cấu hình vận hành (`D06`) | `R:` Linh, Hà | **Linh** (`@phuonglinn`) | `4` | `6` | `8` | **`6.00`** | `0.67` | — | Tài liệu hướng dẫn từng bước cho sinh viên + hướng dẫn `.env`/cài đặt local kèm ảnh minh họa. `@phuonglinn` xác nhận/điều chỉnh O, M, P` |
| **`1.5.4`** | `[WBS 1.5.4]` | Rà soát đồng bộ hồ sơ, checklist GitHub và bàn giao kết quả học phần | `A/R:` Kiều, `R:` Thái | **Linh** (`@phuonglinn`) *(phối hợp Kiều)* | `4` | `5` | `6` | **`5.00`** | `0.33` | — | Kiểm tra chéo `01–05`, TH2, Task 03 và 7 tiêu chí `README.md` trước khi mở Pull Request nộp bài. `@phuonglinn & @dinhthikieu1405-max`xác nhận/điều chỉnh O, M, P` |
| **`HT-01`** | *Không tách Issue* | *[Công việc ẩn]* Họp nhóm định kỳ (6 tuần) & điều phối, kiểm soát CR | `PM` điều phối | **Kiều** (`@dinhthikieu1405-max`) | `8` | `10` | `15` | **`10.50`** | `1.17` | — | 6 buổi họp tuần (`~1.5h/buổi`), điều phối Project #10 và rà soát Change Request phát sinh. `@dinhthikieu1405-max ` đã xác nhận/điều chỉnh O, M, P` |
| **`HT-02`** | *Gắn `1.2.3`/`1.2.4`* | *[Công việc ẩn]* Làm sạch, gắn nhãn kỹ năng & rà soát nguồn/ngày dữ liệu JD/CV | `BA/QA` | **Hà** (`@hanguyen58`) | `4` | `6` | `8` | **`6.00`** | `0.67` | — | Chuẩn hóa tên kỹ năng đồng nhất giữa JD và CV test, rà soát ẩn danh loại bỏ thông tin cá nhân thật. `@hanguyen58` xác nhận O, M, P` |
| **`HT-03`** | *Gắn `1.3.x`* | *[Công việc ẩn]* Tích hợp liên tầng (React–FastAPI–PostgreSQL–AI API) & xử lý Git | `Dev` | **Nguyên** (`@nho-nguyen11`) | `5` | `7` | `12` | **`7.50`** | `1.17` | — | Ghép nối các module Backend/Frontend, giải quyết xung đột merge trên nhánh `nhom06-66httt1`. `@nho-nguyen11 ` xác nhận/điều chỉnh O, M, P` |
| **`HT-04`** | *Gắn `1.5.2`* | *[Công việc ẩn]* Kiểm thử hồi quy & sửa lỗi (`Bug Fixing`) sau test `M01–M06` | `QA / Dev` | **Thái** (`@truongquocthai-tlu`) | `6` | `9` | `18` | **`10.00`** | **`2.00`** | **`[!]`** | Xử lý lỗi phát sinh sau vòng test `1.5.2` (CORS/API React–FastAPI, edge-case trích xuất PDF scan/hỏng `M02`, timeout/fallback API AI `M05`) và chạy kiểm thử hồi quy; phụ thuộc số lỗi thực tế nên `sigma = 2.00`. `@truongquocthai-tlu` xác nhận O, M, P *(theo bản nhóm chốt tại `e9dbea1`)* |
| **`HT-05`** | *Gắn `1.5.4`* | *[Công việc ẩn]* Biên soạn báo cáo NCKH tổng kết, thiết kế slide & tập dượt bảo vệ | `BA / PM` | **Linh** (`@phuonglinn`) | `6` | `8` | `13` | **`8.50`** | `1.17` | — | Tổng hợp báo cáo `baocao_doan.pdf`, slide thuyết trình và chạy thử kịch bản demo bảo vệ. `@phuonglinn ` xác nhận/điều chỉnh O, M, P` |

---
## 3. Tổng Hợp Bottom-Up Theo Giai Đoạn & Quỹ Dự Phòng 15%

- **Công thức hợp nhất độ lệch chuẩn giai đoạn & toàn dự án:** `sigma_tổng = SQRT(SUM(sigma_i^2))` *(tính từ `sigma_i = (P_i - O_i)/6` dưới giả định chuẩn PERT rằng phương sai rủi ro giữa các gói công việc độc lập nhau)*.

| Nhóm công việc (Cấp 2 / Milestone) | Số hạng mục | Tổng `O` (h) | Tổng `M` (h) | Tổng `P` (h) | **Tổng `E` (h)** | **Tổng `sigma`** | Tỷ trọng `E` (%) | Nhận xét rủi ro & Phạm vi |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`1.1` Khởi tạo và phạm vi** | 7 gói (`1.1.1`–`1.1.7`) | `23` | `31` | `39` | **`31.00`** | **`1.05`** | `13.48%` | Rủi ro thấp; toàn bộ gói `<= 0.67`; bắt buộc (Quản lý & Phạm vi) |
| **`1.2` Thiết kế dữ liệu và giao diện** | 4 gói (`1.2.1`–`1.2.4`) | `22` | `30` | `38` | **`30.00`** | **`1.33`** | `13.04%` | Rủi ro thấp (`0.67`/gói); cần kiểm soát nguồn & ngày JD (`R01`) |
| **`1.3` Triển khai MVP (`M01–M06`)** | 8 gói (`1.3.1`–`1.3.8`) | `52` | `70` | `115` | **`74.50`** | **`4.13`** | `32.39%` | **Rủi ro tiến độ cao nhất** do `1.3.5` (`2.00`), `1.3.6` (`2.00`), `1.3.8` (`2.33`); chỉ làm nếu có `D04` |
| **`1.4` Chức năng tùy chọn (`S/C`)** | 3 gói (`1.4.1`–`1.4.3`) | `15` | `22` | `56` | **`26.50`** | **`3.95`** | `11.52%` | **Bất định cao (`2.17`–`2.50`)**; `[Tùy chọn có điều kiện]` – chỉ mở qua CR sau `M01–M06` |
| **`1.5` Kiểm thử và bàn giao** | 4 gói (`1.5.1`–`1.5.4`) | `18` | `25` | `35` | **`25.50`** | **`1.54`** | `11.09%` | Rủi ro trung bình thấp (`0.33`–`1.17`); bắt buộc (`D05`, `D06`, nghiệm thu) |
| **`HT` Công việc ẩn bắt buộc** | 5 mục (`HT-01`–`HT-05`) | `29` | `40` | `66` | **`42.50`** | **`2.92`** | `18.48%` | Rủi ro tập trung tại `HT-04` (`Bug Fixing`, `sigma = 2.00`) |
| **TỔNG TRƯỚC DỰ PHÒNG (`SUM E`)** | **31 mục** | **`159`** | **`218`** | **`349`** | **`230.00`** | **`6.82`** | **`100.00%`** | *(Nỗ lực cốt lõi không tính `1.4.x`: `203.50 giờ`)* |
| **Contingency Reserve (`15%`)** | *Tách riêng* | — | — | — | **`34.50`** | — | *+15.00%* | Đủ bù `~5× sigma_tổng` (`34.50h` vs `6.82h`); chọn `15%` theo ngưỡng chuẩn `10%–20%` cho rủi ro `M04/M05/UI/Bug` |
| **TỔNG KẾ HOẠCH (`SUM E + Dự phòng`)** | **Bao gồm 15% dự phòng** | — | — | — | **`264.50`** | — | — | **Khả thi** so với quỹ `306.00 giờ` của Nhóm 6 (`86.44%`) |

---

## 4. Ước Lượng Phi Nhân Sự Và Dự Toán Ngân Sách *(Theo Mục 9.3)*

### 4.1. Bảng ước lượng phi nhân lực và chi phí *(đồng bộ 100% với tệp `01`)*
| Nhóm | Hạng mục | Số lượng | Đơn vị | Chi phí/đơn vị (VNĐ) | Tổng VNĐ *(Quy đổi)* | Thực chi sinh viên (VNĐ) | Phương án thay thế |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`Compute`** | Máy tính cá nhân (`6` máy) & GPU Colab dự phòng | `10–20` | Giờ GPU | `0` *(Free)* | `0` | `0` | Kaggle Free / Chạy CPU máy cá nhân (`W04` không huấn luyện LLM) |
| **`Data`** | Bộ JD minh họa (`D03`, `30–50` JD) & CV mẫu ẩn danh (`10–15` tệp) | `<= 25` | MB | `0` *(Tự biên soạn / Công khai hợp lệ)* | `0` | `0` | Nguồn JD công khai hợp lệ khác hoặc bộ dữ liệu học thuật tự tạo |
| **`API`** | API LLM (`Gemini API` / `OpenAI API`) phục vụ `M05` & kiểm thử | `500K–1M` | Token | `0` *(Gemini Free)* – `250.000` *(OpenAI tối đa `10 USD`)* | `250.000` | `0 – 250.000` | **Gemini API Free Tier (`0 VNĐ`)** hoặc LLM mã nguồn mở / rule-based fallback có căn cứ |
| **`Tooling`** | Hosting demo (`Vercel / Render`) & Tên miền | `1–2` | Tháng | `0` *(Free Tier)* | `0` | `0` | GitHub Pages / Mô phỏng chạy cục bộ qua Docker/Localhost |
| **`Tooling`** | In ấn báo cáo / Văn phòng phẩm phục vụ bảo vệ | `1` | Bộ | `150.000` | `150.000` | `0 – 150.000` | Nộp bản PDF điện tử trên hệ thống học phần (`0 VNĐ`) |
| **`Human` *(giả định)*** | Nhân công quy đổi giả định (`26` WBS + `5` HT) | `230.00` | Giờ công | `60.000` | `13.800.000` | `0` | Quy đổi học thuật để thực hành lập dự toán CNTT |
| **Tổng cơ sở (Baseline)** | | | | | **`14.200.000`** | **`0 – 400.000`** | |
| **Dự phòng (`15%`)** | Contingency Reserve (`34.50` giờ + chi phí trực tiếp) | `15%` | Tỷ lệ | `15% × Baseline` | **`2.130.000`** | **`0 – 60.000`** | |
| **TỔNG DỰ TOÁN** | | | | | **`16.330.000`** | **`0 – 460.000`** | |
