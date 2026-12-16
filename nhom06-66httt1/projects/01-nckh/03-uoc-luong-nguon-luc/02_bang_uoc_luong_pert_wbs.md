# 02 – BẢNG ƯỚC LƯỢNG PERT 3 ĐIỂM THEO WBS & DỰ TOÁN: CAREERPATH AI

> **Đề tài NCKH (STT 57):** Nghiên cứu và xây dựng AI Agent tư vấn và tìm Job thông minh cho sinh viên mới ra trường<br>
> **Đầu vào:** 26 gói WBS Cấp 3 từ [03_wbs_phan_ra_cong_viec.md](../01-pham-vi-du-an/03_wbs_phan_ra_cong_viec.md), RACI từ [04_raci_va_kiem_soat_pham_vi.md](../01-pham-vi-du-an/04_raci_va_kiem_soat_pham_vi.md), ánh xạ Issue tại [01_anh_xa_wbs_va_github_issues.md](../02-github-projects/01_anh_xa_wbs_va_github_issues.md) và cấu trúc năng lực tại [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md).<br>
> **Quy tắc kiểm soát phạm vi:** Chỉ ước lượng 100% gói In-Scope (`1.1.1`–`1.5.4`) và 6 nhóm công việc ẩn bắt buộc (`HT-01`–`HT-05`). **Tuyệt đối không đưa `W01–W04` (Out-of-Scope) vào bảng ước lượng.**

---

## 1. Quy Ước Tính Toán, Công Thức PERT Và Ngưỡng Cảnh Báo

- **Đơn vị tính & Ràng buộc cận:** Toàn bộ bảng dùng đơn vị **giờ công (`person-hours`)** và 100% dòng thỏa mãn ràng buộc:
  $$0 < O_i \le M_i \le P_i$$
- **Công thức ước lượng 3 điểm PERT cho từng gói công việc:**
  - **Giá trị kỳ vọng (Expected Effort):**
    $$E_i = \frac{O_i + 4M_i + P_i}{6}$$
  - **Độ lệch chuẩn gói công việc (Standard Deviation):**
    $$\sigma_i = \frac{P_i - O_i}{6}$$
  - **Phương sai gói công việc (Variance):**
    $$V_i = \sigma_i^2 = \left(\frac{P_i - O_i}{6}\right)^2$$
- **Tổng hợp Bottom-Up theo Milestone (WBS Cấp 2) và toàn dự án:**
  - Tổng nỗ lực cơ sở:
    $$E_{\text{tổng}} = \sum_{i=1}^{n} E_i$$
  - Độ lệch chuẩn hợp nhất *(dưới giả định rủi ro giữa các gói công việc độc lập nhau)*:
    $$\sigma_{\text{tổng}} = \sqrt{\sum_{i=1}^{n} \sigma_i^2} = \sqrt{\sum_{i=1}^{n} V_i}$$
  - **Lưu ý thống kê bắt buộc:** Không cộng tuyến tính $\sum \sigma_i$ (nếu cộng tuyến tính sẽ bị phóng đại thành `31.67 giờ`); bắt buộc cộng phương sai $V_i$ trước rồi mới khai căn bậc hai ($\sqrt{46.50} = 6.82\text{ giờ}$).
- **Khoảng tin cậy thống kê (Confidence Intervals):**
  - Mức tin cậy `68.26%`: $[E_{\text{tổng}} - 1\sigma_{\text{tổng}},\; E_{\text{tổng}} + 1\sigma_{\text{tổng}}]$
  - Mức tin cậy `95.45%`: $[E_{\text{tổng}} - 2\sigma_{\text{tổng}},\; E_{\text{tổng}} + 2\sigma_{\text{tổng}}]$
  - Mức tin cậy `99.73%`: $[E_{\text{tổng}} - 3\sigma_{\text{tổng}},\; E_{\text{tổng}} + 3\sigma_{\text{tổng}}]$
- **Quỹ dự phòng rủi ro (Contingency Reserve):** Tách riêng dòng dự phòng trong khoảng `10%–20%` của $E_{\text{tổng}}$; Nhóm 6 chọn tỷ lệ **`15%`** (`34.50 giờ`), nên tổng nỗ lực kế hoạch là $E_{\text{kế hoạch}} = E_{\text{tổng}} + \text{Contingency Reserve} = 230.00 + 34.50 = 264.50\text{ giờ}$.
- **Quy tắc làm tròn & đồng bộ sang GitHub Project #10:**
  - Bảng PERT giữ **2 chữ số thập phân** cho $E_i$, $\sigma_i$ và $V_i$. Khi tổng hợp $\sum V_i$ theo Milestone và toàn dự án dùng giá trị chính xác chưa làm tròn ($\sum V_i = 46.50 \implies \sigma_{\text{tổng}} = 6.82\text{ giờ}$; chênh lệch nhỏ nếu cộng trực tiếp cột $V_i$ đã làm tròn 2 chữ số là `46.42` chỉ do quy tròn hiển thị).
  - Khi cập nhật trường `Estimate` lên GitHub Project #10 (khớp bảng tải tại [03_danh_gia_va_can_bang_nguon_luc.md](./03_danh_gia_va_can_bang_nguon_luc.md) Mục 5), dùng đúng giá trị `E` (2 chữ số thập phân); nếu trường giao diện chỉ nhận số nguyên thì quy tròn nửa lên (`round half up`) và giữ nguyên giá trị 2 chữ số thập phân trong tài liệu này.
- **Ngưỡng cảnh báo rủi ro & Quy định chống ước lượng hình thức:**
  - Gắn cờ **`[!] Cao`** đối với các gói có **`sigma >= 2.00` giờ** (tương ứng **`P - O >= 12` giờ**); mức **`Trung bình`** khi `1.00 <= sigma < 2.00` giờ; mức **`Thấp`** khi `sigma < 1.00` giờ.
  - **Không đặt `O/P` đối xứng máy móc cho toàn bảng:** `14/31` mục kỹ thuật, tích hợp, AI và sửa lỗi (`1.3.2`–`1.3.3`, `1.3.5`–`1.3.8`, `1.4.1`–`1.4.3`, `1.5.2`, `HT-01`, `HT-03`–`HT-05`) đều phân bố lệch phải ($P_i - M_i > M_i - O_i \implies E_i > M_i$), làm $\sum E = 230.00\text{ h} > \sum M = 218.00\text{ h}$. Các gói tài liệu/thiết kế chuẩn hóa ít biến động giữ biên hẹp đối xứng theo thực tế xác nhận của thành viên.
- **Bao phủ đủ 6 nhóm công việc ẩn bắt buộc (`HT-01`–`HT-05`):**
  1. Họp định kỳ & quản trị rủi ro $\rightarrow$ `HT-01` (`10.50h`, phối hợp `1.1.7`)
  2. Thu thập, làm sạch & gán nhãn dữ liệu $\rightarrow$ `HT-02` (`6.00h`, phối hợp `1.2.3`–`1.2.4`)
  3. Tích hợp thành phần liên tầng $\rightarrow$ `HT-03` (`7.50h`)
  4. Kiểm thử hồi quy, sửa lỗi (`Bug Fixing`) & sửa tài liệu kỹ thuật sau test $\rightarrow$ `HT-04` (`10.00h`, phối hợp `1.5.2`–`1.5.3`)
  5. Viết báo cáo NCKH tổng kết $\rightarrow$ `HT-05` *(phần biên soạn `baocao_doan.pdf`)*
  6. Chuẩn bị slide & kịch bản tập dượt bảo vệ $\rightarrow$ `HT-05` *(phần slide & chạy thử demo bảo vệ)*
- **Trạng thái phân công & Ánh xạ Issue (TH2):** Cột `Issue (TH2)` tham chiếu 1-1 tới các Issue theo `[WBS 1.x.y]` đã lập tại [01_anh_xa_wbs_va_github_issues.md](../02-github-projects/01_anh_xa_wbs_va_github_issues.md) (trong đó `M01–M06` kế thừa từ 6 Issue cũ bên `CareerPath-AI` gắn mã `1.3.2`–`1.3.7`). Cột `Phụ trách (R) (Trước cân bằng)` phản ánh phân bổ ban đầu để đối chiếu với phương án điều chỉnh 5 gói (`1.2.1`, `1.2.4`, `1.3.2`, `1.4.3`, `1.5.4`) tại [03_danh_gia_va_can_bang_nguon_luc.md](./03_danh_gia_va_can_bang_nguon_luc.md) Mục 4–5.

---

## 2. Bảng Ước Lượng PERT 3 Điểm Chi Tiết (26 Gói WBS Cấp 3 + 5 Mục Công Việc Ẩn)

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
| **`1.2.3`** | `[WBS 1.2.3]` | Chuẩn hóa bộ JD minh họa (kèm nguồn và ngày cập nhật) | `R:` Linh, Hà | **Thái** (`@truongquocthai-tlu`) | `6` | `8` | `10` | **`8.00`** | `0.67` | — | Thu thập hợp pháp/biên soạn `30–50` JD mẫu CNTT (nhóm vị trí Frontend/Backend/BA/QA cho SV mới ra trường), chuẩn hóa JSON/CSV đủ trường kỹ năng, nguồn & ngày (`R01`). `@truongquocthai-tlu` đã xác nhận O, M, P |
| **`1.2.4`** | `[WBS 1.2.4]` | Chuẩn bị bộ dữ liệu CV mẫu kiểm thử | `R:` Nguyên, Thái | **Tú** (`@Raph7626`) | `4` | `6` | `8` | **`6.00`** | `0.67` | — | Tạo `10–15` CV giả lập ẩn danh (`PDF`/`DOCX`) và 4–5 ca lỗi định dạng/file scan. `@Raph7626` đã xác nhận O, M, P |
| **`1.3.1`** | `[WBS 1.3.1]` | Khởi tạo Backend FastAPI, PostgreSQL, `.env` và hạ tầng *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Tú** (`@Raph7626`) | `5` | `7` | `9` | **`7.00`** | `0.67` | — | Khởi tạo FastAPI, SQLAlchemy/PostgreSQL migrations, `.env.example`, middleware bảo mật cơ bản. `@Raph7626` đã xác nhận O, M, P` |
| **`1.3.2`** | `[WBS 1.3.2]` *(Issue `M01` cũ)* | `[M01]` Hồ sơ và tải CV (`POST /api/profiles`, `/api/cvs`) *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Tú** (`@Raph7626`) | `5` | `6` | `10` | **`6.50`** | `0.83` | — | 2 API endpoints, kiểm tra MIME/dung lượng tệp PDF/DOCX và lưu trữ an toàn. `@Raph7626`đã xác nhận O, M, P |
| **`1.3.3`** | `[WBS 1.3.3]` *(Issue `M02` cũ)* | `[M02]` Trích xuất nội dung CV (`POST /api/cvs/{id}/extract`) *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Tú** (`@Raph7626`) | `5` | `7` | `12` | **`7.50`** | `1.17` | — | Tích hợp `PyMuPDF` & `python-docx`, chuẩn hóa text và xử lý ngoại lệ PDF scan/hỏng. `@Raph7626 ` xác nhận O, M, P |
| **`1.3.4`** | `[WBS 1.3.4]` *(Issue `M03` cũ)* | `[M03]` Danh sách, tìm/lọc và chi tiết JD (`GET /api/jobs`) *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Nguyên** (`@nho-nguyen11`) | `6` | `8` | `10` | **`8.00`** | `0.67` | — | Script seed JD từ `1.2.3`, API tìm kiếm từ khóa, lọc tiêu chí và hiển thị nguồn/ngày. `@nho-nguyen11 `xác nhận/điều chỉnh O, M, P |
| **`1.3.5`** | `[WBS 1.3.5]` *(Issue `M04` cũ)* | `[M04]` Đối chiếu CV–JD và gợi ý việc làm (`POST /api/matches`) *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Tú** (`@Raph7626`) | `7` | `10` | `19` | **`11.00`** | **`2.00`** | **`[!]`** | Xây dựng thuật toán đối chiếu tách rõ yêu cầu phù hợp & thiếu minh chứng; bất định cao ở độ chính xác khớp kỹ năng. `@Raph7626` xác nhận O, M, P` |
| **`1.3.6`** | `[WBS 1.3.6]` *(Issue `M05` cũ)* | `[M05]` AI tư vấn có căn cứ, rate limit & xử lý lỗi API *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Tú** (`@Raph7626`) | `7` | `10` | `19` | **`11.00`** | **`2.00`** | **`[!]`** | Prompt grounding theo CV–JD, ẩn danh PII trước khi gửi API, rate limit & fallback lỗi API AI. `@Raph7626 ` xác nhận O, M, P |
| **`1.3.7`** | `[WBS 1.3.7]` *(Issue `M06` cũ)* | `[M06]` Bảo vệ, kiểm soát truy cập và xóa CV (`DELETE /api/cvs/{id}`) *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Nguyên** (`@nho-nguyen11`) | `5` | `6` | `10` | **`6.50`** | `0.83` | — | Kiểm soát quyền sở hữu CV, từ chối truy cập trái phép và xóa triệt để DB/tệp liên quan. `@nho-nguyen11 ` xác nhận/điều chỉnh O, M, P |
| **`1.3.8`** | `[WBS 1.3.8]` | Tích hợp Frontend Web responsive (`React`) luồng `M01–M06` *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Thái** (`@truongquocthai-tlu`) | `12` | `16` | `26` | **`17.00`** | **`2.33`** | **`[!]`** | Dựng `5–6` màn hình React responsive theo `1.2.2`, nối 6 nhóm REST API `M01–M06`, hiển thị căn cứ CV–JD, xác nhận xóa CV và xử lý trạng thái tải/rỗng/lỗi; bất định cao ở tích hợp toàn luồng. `@truongquocthai-tlu` xác nhận O, M, P |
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
| **`HT-04`** | *Gắn `1.5.2`* | *[Công việc ẩn]* Kiểm thử hồi quy & sửa lỗi (`Bug Fixing`) sau test `M01–M06` | `QA / Dev` | **Thái** (`@truongquocthai-tlu`) | `6` | `9` | `18` | **`10.00`** | **`2.00`** | **`[!]`** | Xử lý lỗi phát sinh sau vòng test `1.5.2` (CORS/API React–FastAPI, edge-case trích xuất PDF scan/hỏng `M02`, timeout/fallback API AI `M05`) và chạy kiểm thử hồi quy; phụ thuộc số lỗi thực tế nên `sigma = 2.00`. `@truongquocthai-tlu` xác nhận O, M, P |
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

## 3. Bảng Tổng Hợp Bottom-Up Theo Milestone (WBS Cấp 2) & Quỹ Dự Phòng 15%

- **Nguyên tắc cộng phương sai:** Tại từng Milestone và toàn dự án, cộng phương sai từng gói $\sum V_i = \sum \sigma_i^2$ (trên giá trị chính xác trước khi làm tròn hiển thị), sau đó khai căn bậc hai $\sigma_{\text{nhóm}} = \sqrt{\sum V_i}$ và $\sigma_{\text{tổng}} = \sqrt{\sum V_i}$.

| Mã WBS Cấp 2 | Tên Milestone / Giai đoạn | Số gói | Tổng `O` (h) | Tổng `M` (h) | Tổng `P` (h) | **Tổng `E` (h)** | **Tổng phương sai $\sum V_i$** | **$\sigma_{\text{nhóm}} = \sqrt{\sum V_i}$ (h)** | Tỷ trọng `E` (%) | Nhận xét rủi ro & Phạm vi |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`1.1`** | Khởi tạo và phạm vi (`1.1.1`–`1.1.7`) | 7 | `23` | `31` | `39` | **`31.00`** | `1.11` | **`1.05`** | `13.48%` | Rủi ro thấp; toàn bộ gói $\sigma_i \le 0.67\text{h}$; bắt buộc (Quản lý & Phạm vi) |
| **`1.2`** | Thiết kế dữ liệu và giao diện (`1.2.1`–`1.2.4`) | 4 | `22` | `30` | `38` | **`30.00`** | `1.78` | **`1.33`** | `13.04%` | Rủi ro thấp (`0.67h`/gói); cần kiểm soát nguồn & ngày JD (`R01`) |
| **`1.3`** | Triển khai MVP `M01–M06` (`1.3.1`–`1.3.8`) | 8 | `52` | `70` | `115` | **`74.50`** | `17.08` | **`4.13`** | `32.39%` | **Phương sai lớn nhất (`36.73%` tổng phương sai)** do `1.3.5` (`2.00`), `1.3.6` (`2.00`), `1.3.8` (`2.33`); chỉ làm nếu có `D04` |
| **`1.4`** | Chức năng tùy chọn `S/C` (`1.4.1`–`1.4.3`) | 3 | `15` | `22` | `56` | **`26.50`** | `15.64` | **`3.95`** | `11.52%` | **Bất định cao (`2.17`–`2.50h`)**; `[Tùy chọn có điều kiện]` – chỉ mở qua CR sau `M01–M06` |
| **`1.5`** | Kiểm thử và bàn giao (`1.5.1`–`1.5.4`) | 4 | `18` | `25` | `35` | **`25.50`** | `2.36` | **`1.54`** | `11.09%` | Rủi ro trung bình thấp (`0.33`–`1.17h`); bắt buộc (`D05`, `D06`, nghiệm thu) |
| **`HT`** | 6 nhóm công việc ẩn bắt buộc (`HT-01`–`HT-05`) | 5 | `29` | `40` | `66` | **`42.50`** | `8.53` | **`2.92`** | `18.48%` | Rủi ro tập trung tại `HT-04` (`Bug Fixing`, $\sigma = 2.00\text{h}$, $V = 4.00$) |
| **Tổng cơ sở** | **Baseline Effort (`100% In-Scope`)** | **31** | **`159`** | **`218`** | **`349`** | **`230.00`** | **`46.50`** | **`6.82`** | **`100.00%`** | *(Nỗ lực cốt lõi không tính `1.4.x`: `203.50 giờ`)* |
| **Dự phòng** | **Contingency Reserve (`15%`)** | — | — | — | — | **`34.50`** | — | — | *+15.00%* | **Căn cứ chọn `15%`:** Nằm giữa chuẩn `10%–20%`; mức `34.50h` tương đương `5.06 × sigma_tổng` (`6.82h`), đủ hấp thụ biến động của nhóm `1.3` (`17.08`), `1.4` (`15.64`) và `HT-04` (`4.00`) |
| **Tổng kế hoạch** | **Baseline + Dự phòng (`15%`)** | **31** | — | — | — | **`264.50`** | — | — | — | **Đạt / Khả thi** so với quỹ `306.00 giờ` của Nhóm 6 (`86.44%`, còn dư `41.50h`) |

---

## 4. Phân Tích Khoảng Tin Cậy Và Xác Suất Hoàn Thành (Nâng Cao)

### 4.1. Khoảng tin cậy tổng nỗ lực dự án đối chiếu quỹ giờ khả dụng (`Available Hours = 306.00h`)


| Mức tin cậy | Công thức | Khoảng nỗ lực cơ sở (giờ) | Khoảng nỗ lực kèm dự phòng `15%` (`+34.50h`) | Đối chiếu quỹ giờ khả dụng (`306.00h`) | Kết luận khả thi |
| :---: | :--- | :---: | :---: | :--- | :--- |
| **`68.26%`** | $E_{\text{tổng}} \pm 1\sigma_{\text{tổng}}$ | **`[223.18, 236.82]`** | `[257.68, 271.32]` | Cận trên cơ sở thấp hơn `306.00h` là `69.18h` *(kèm dự phòng thấp hơn `34.68h`)* | **Đạt** |
| **`95.45%`** | $E_{\text{tổng}} \pm 2\sigma_{\text{tổng}}$ | **`[216.36, 243.64]`** | `[250.86, 278.14]` | Cận trên cơ sở thấp hơn `306.00h` là `62.36h` *(kèm dự phòng thấp hơn `27.86h`)* | **Đạt** |
| **`99.73%`** | $E_{\text{tổng}} \pm 3\sigma_{\text{tổng}}$ | **`[209.54, 250.46]`** | `[244.04, 284.96]` | Cận trên cơ sở thấp hơn `306.00h` là `55.54h` *(kèm dự phòng thấp hơn `21.04h`)* | **Đạt** |

- **Chỉ số $Z$ theo năng lực quỹ giờ khả dụng (`306.00h`):**
  - Không tính dự phòng ($E_{\text{tổng}} = 230.00\text{ h}$): $Z = \frac{306.00 - 230.00}{6.82} = +11.15 \implies P(X \le 306.00) > 99.99\%$.
  - Tính cả dự phòng `15%` ($E_{\text{kế hoạch}} = 264.50\text{ h}$): $Z = \frac{306.00 - 264.50}{6.82} = +6.09 \implies P(X \le 306.00) > 99.99\%$.

### 4.2. Phân tích xác suất $Z$-score trên chuỗi phụ thuộc đường găng (PERT/CPM mở rộng)

Xét chuỗi phụ thuộc kỹ thuật dài nhất bắt buộc để hoàn thành MVP `M01–M06` và bàn giao trong 6 tuần *(không tính các gói tùy chọn `1.4.x` chỉ mở qua CR)*:
$$\text{Critical Path (CP)}: \; 1.1.1 \to 1.1.2 \to 1.1.3 \to 1.1.4 \to 1.1.7 \to 1.2.1 \to 1.3.1 \to 1.3.3 \to 1.3.5 \to 1.3.6 \to 1.3.8 \to 1.5.2 \to \text{HT-04} \to 1.5.4$$

- **Tổng nỗ lực kỳ vọng đường găng:** $E_{CP} = \sum_{i \in CP} E_i = 3.00 + 4.00 + 5.00 + 4.00 + 7.00 + 8.00 + 7.00 + 7.50 + 11.00 + 11.00 + 17.00 + 8.50 + 10.00 + 5.00 = \mathbf{108.00\text{ giờ}}$.
- **Tổng phương sai đường găng:** $\sum_{i \in CP} V_i = \mathbf{22.06\text{ giờ}^2}$.
- **Độ lệch chuẩn đường găng:** $\sigma_{CP} = \sqrt{22.06} = \mathbf{4.70\text{ giờ}}$.

| Mốc ngưỡng nỗ lực mục tiêu $T$ trên đường găng | Công thức $Z = \frac{T - E_{CP}}{\sigma_{CP}}$ | Giá trị $Z$ | Xác suất hoàn thành $P(X \le T)$ | Đánh giá điều hành |
| :---: | :---: | :---: | :---: | :--- |
| **`108.00 giờ`** *(Đúng kỳ vọng $E_{CP}$)* | `(108.00 - 108.00) / 4.70` | `0.00` | **`50.00%`** | Rủi ro trễ 50% nếu không cấp buffer đường găng |
| **`115.00 giờ`** *(Cộng `+7.00h` buffer nội bộ)* | `(115.00 - 108.00) / 4.70` | `+1.49` | **`93.20%`** | Mức an toàn cao cho mốc kiểm thử Tuần 5–6 |
| **`120.00 giờ`** *(Cộng `+12.00h` từ quỹ dự phòng `15%`)* | `(120.00 - 108.00) / 4.70` | `+2.56` | **`99.47%`** | Gần như chắc chắn hoàn thành đúng hạn bảo vệ |

---

## 5. Danh Sách Gói Rủi Ro Cao (`sigma >= 2.00h` / `P - O >= 12h`) Và Biện Pháp Giảm Thiểu

Toàn bộ **7 mục** vượt ngưỡng cảnh báo rủi ro (`sigma >= 2.00` giờ và `P - O >= 12` giờ) chiếm **`33.07 / 46.50`** (**`71.12%`**) tổng phương sai toàn dự án, do đó tập trung toàn bộ biện pháp kiểm soát và nguồn dự phòng `15%`:

| Mã WBS | Issue (`TH2`) | `P - O` (h) | `sigma` (h) | `V = sigma^2` | Nguyên nhân bất định chính *(theo Basis of Estimates)* | Biện pháp kiểm soát / Giảm thiểu & Phương án dự phòng |
| :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| **`1.3.5`** | `[WBS 1.3.5]` *(Issue `M04` cũ)* | `12` | **`2.00`** | `4.00` | Độ chính xác thuật toán đối chiếu tách rõ yêu cầu phù hợp & thiếu minh chứng (`R02`) trên `10–15` CV × `30–50` JD đa dạng. | Chuẩn hóa trước từ điển kỹ năng ở `1.2.3` (`D03`) & `HT-02`; Pair Work `Tú + Nguyên`; fallback đối chiếu rule-based theo danh mục kỹ năng chuẩn làm baseline trước. |
| **`1.3.6`** | `[WBS 1.3.6]` *(Issue `M05` cũ)* | `12` | **`2.00`** | `4.00` | Tinh chỉnh prompt grounding bám căn cứ CV–JD (`R02`), ẩn danh PII (`R03`), rate limit & xử lý lỗi timeout API AI (`R04`). | Viết prompt ràng buộc trích dẫn trực tiếp CV–JD; dựng mock lỗi API & rate limit sớm; dự phòng chuyển `OpenAI API` (`<= 10 USD`) hoặc fallback trả lời theo kết quả `M04`. |
| **`1.3.8`** | `[WBS 1.3.8]` | `14` | **`2.33`** | `5.44` | Dựng `5–6` màn hình React responsive, nối đủ 6 nhóm API `M01–M06`, hiển thị căn cứ, xác nhận xóa CV & 3 trạng thái tải/rỗng/lỗi (`SPOF` giao diện). | Tích hợp cuốn chiếu theo từng màn hình (`M01–M03` trước); Pair Work `Thái + Hà` rà soát UI/UX; kích hoạt `Backup` `@nho-nguyen11` (`React 3/5`) khi cận mốc Tuần 5. |
| **`1.4.1`** | `[WBS 1.4.1]` | `13` | **`2.17`** | `4.69` | Gói tùy chọn `S01–S02`: bất định ở logic phân tích kỹ năng thiếu và sinh lộ trình học tập trong giới hạn token API. | Giữ rào **Change Request (`05`)**: chỉ kích hoạt sau khi `M01–M06` đạt 100% kiểm thử; hoãn sang giai đoạn sau MVP (`Deferred`) nếu thiếu quỹ giờ Tuần 6. |
| **`1.4.2`** | `[WBS 1.4.2]` | `13` | **`2.17`** | `4.69` | Gói tùy chọn `S03–S04`: kiểm soát gợi ý sửa CV không bịa đặt/không ghi đè bản gốc và thêm màn hình dashboard theo dõi. | Tách dữ liệu bản gốc và bản gợi ý; giữ rào CR (`05`); chỉ mở trong Tuần 6 nếu toàn đội vẫn nằm trong vùng tải `<= 85%`. |
| **`1.4.3`** | `[WBS 1.4.3]` | `15` | **`2.50`** | `6.25` | Gói tùy chọn `C01–C04`: phạm vi mở rộng rộng nhất (`sigma` cao nhất toàn bảng), dễ phân tán nhân lực và tiêu tốn token AI. | Đã phân tách tải sau cân bằng (`Hà 4.5h`, `Kiều 3.0h`, `Nguyên 2.0h`) và giãn sang cuối Tuần 6; chỉ mở `C04` (thống kê JD không tốn AI) hoặc hoãn toàn bộ qua CR. |
| **`HT-04`** | *Gắn `1.5.2`* | `12` | **`2.00`** | `4.00` | Phụ thuộc số lỗi thực tế phát sinh sau ~25–30 test cases `1.5.2` (CORS, PDF scan/hỏng `M02`, timeout/fallback AI `M05`) và sửa tài liệu sau test. | Kiểm thử cuốn chiếu từng API sau khi xong `M01–M03` với bộ `1.2.4`; trích quỹ dự phòng `15%` (`34.50h`) nếu vượt `10.00h`; chia đôi bug Backend (`Tú/Nguyên`) và UI (`Thái`). |

---

## 6. Ước Lượng Phi Nhân Sự Và Dự Toán Ngân Sách *(Theo Mục 9.3; đồng bộ với tệp `01` và `03`)*

### 6.1. Bảng ước lượng phi nhân lực và chi phí *(đồng bộ 100% với tệp `01`)*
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

---

## 7. Checklist Tự Kiểm Tra Báo Cáo PERT (`P01–P10`)

| Mã | Trạng thái | Tiêu chí kiểm tra | Minh chứng đối chiếu trong tệp `02` |
| :---: | :---: | :--- | :--- |
| **`P01`** | `[x]` | Bao phủ 100% gói WBS Cấp 3 In-Scope (`1.1.1`–`1.5.4`), khớp 1-1 với GitHub Issues; không đưa Out-of-Scope (`W01–W04`) vào bảng. | Mục 2: đủ 26/26 gói `1.1.1`–`1.5.4` khớp `03_wbs_phan_ra_cong_viec.md` & `01_anh_xa_wbs_va_github_issues.md`; loại trừ `W01–W04` ở đầu tài liệu. |
| **`P02`** | `[x]` | Đã bao gồm đủ 6 nhóm công việc ẩn (họp & rủi ro, dữ liệu, tích hợp, kiểm thử/bug fixing & sửa tài liệu, báo cáo NCKH, slide & kịch bản bảo vệ). | Mục 1 & Mục 2: ánh xạ đủ 6 nhóm qua 5 dòng `HT-01`–`HT-05` (`42.50 giờ`). |
| **`P03`** | `[x]` | 100% dòng thỏa mãn $0 < O \le M \le P$; không gán máy móc `O = M - x%`, `P = M + x%` cho toàn bảng. | Mục 2: 31/31 dòng thỏa $0 < O \le M \le P$; `14/31` dòng kỹ thuật/tích hợp/sửa lỗi lệch phải ($E > M$), $\sum E = 230.00\text{h} > \sum M = 218.00\text{h}$. |
| **`P04`** | `[x]` | 100% dòng tính đúng công thức $E = (O + 4M + P)/6$, $\sigma = (P - O)/6$ và $V = \sigma^2$. | Mục 2: đủ cả 3 cột `E (h)`, `sigma (h)`, `V = sigma^2` làm tròn 2 chữ số thập phân cho 31/31 dòng. |
| **`P05`** | `[x]` | 100% dòng có `Basis of Estimates` định lượng, kiểm chứng được. | Mục 2: cột cuối mọi dòng ghi rõ số màn hình, endpoint, bảng ERD, số lượng JD/CV, test case, số trang/buổi họp & xác nhận `@username`. |
| **`P06`** | `[x]` | Có bảng tổng hợp Bottom-Up theo từng Milestone (WBS Cấp 2) và cấp toàn dự án khớp số học. | Mục 3: tổng hợp 5 giai đoạn `1.1`–`1.5` + `HT` (`SUM O = 159`, `SUM M = 218`, `SUM P = 349`, `SUM E = 230.00h`). |
| **`P07`** | `[x]` | Tính đúng độ lệch chuẩn hợp nhất $\sigma_{\text{tổng}} = \sqrt{\sum V_i}$ (không cộng tuyến tính $\sigma_i$). | Mục 3: có cột `Tổng phương sai ∑Vᵢ` (`46.50`) và `σ_nhóm = √(∑Vᵢ)` cho từng Milestone (`1.05`–`4.13`) và toàn dự án (`6.82h`). |
| **`P08`** | `[x]` | Tách riêng dòng `Contingency Reserve` trong khoảng `10%–20%` và giải thích căn cứ chọn tỷ lệ. | Mục 3 & Mục 6.1: tách riêng dòng `15% = 34.50h` (`2.130.000 VNĐ`), giải thích căn cứ `~5.06 × σ_tổng` cho nhóm `1.3`, `1.4` và `HT-04`. |
| **`P09`** | `[x]` | Đánh dấu cảnh báo và đề xuất biện pháp giảm thiểu cho các gói có $\sigma$ lớn. | Mục 2 & Mục 5: gắn cờ `[!] Cao` và bảng phân tích/giảm thiểu chi tiết cho đủ 7 mục có $\sigma \ge 2.00\text{h}$ (`P - O >= 12h`). |
| **`P10`** | `[x]` | Giá trị `E` sau quy tròn khớp với trường `Estimate` trên GitHub Projects và bảng tải tại `03_danh_gia_va_can_bang_nguon_luc.md`. | Mục 1 & Mục 3: `230.00h` (`187.50h` WBS + `42.50h` HT) khớp 100% với bảng tải Mục 1/Mục 4 và bảng đồng bộ Project #10 tại `03_danh_gia_va_can_bang_nguon_luc.md` Mục 5. |
