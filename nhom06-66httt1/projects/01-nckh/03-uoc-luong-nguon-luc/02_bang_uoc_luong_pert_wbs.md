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
    $$E_{\text{tổng}} = \sum_{i=1}^{n} E_i = 417.67\text{ giờ}$$
  - Độ lệch chuẩn hợp nhất *(dưới giả định rủi ro giữa các gói công việc độc lập nhau)*:
    $$\sigma_{\text{tổng}} = \sqrt{\sum_{i=1}^{n} \sigma_i^2} = \sqrt{\sum_{i=1}^{n} V_i} = \sqrt{131.22} = 11.46\text{ giờ}$$
  - **Lưu ý thống kê bắt buộc:** Không cộng tuyến tính $\sum \sigma_i$ (nếu cộng tuyến tính sẽ bị phóng đại thành `56.50 giờ`); bắt buộc cộng phương sai $V_i$ trước rồi mới khai căn bậc hai ($\sqrt{131.22} = 11.46\text{ giờ}$).
- **Khoảng tin cậy thống kê (Confidence Intervals):**
  - Mức tin cậy `68.26%`: $[E_{\text{tổng}} - 1\sigma_{\text{tổng}},\; E_{\text{tổng}} + 1\sigma_{\text{tổng}}] = [406.21,\; 429.13]\text{ giờ}$
  - Mức tin cậy `95.45%`: $[E_{\text{tổng}} - 2\sigma_{\text{tổng}},\; E_{\text{tổng}} + 2\sigma_{\text{tổng}}] = [394.75,\; 440.59]\text{ giờ}$
  - Mức tin cậy `99.73%`: $[E_{\text{tổng}} - 3\sigma_{\text{tổng}},\; E_{\text{tổng}} + 3\sigma_{\text{tổng}}] = [383.29,\; 452.05]\text{ giờ}$
- **Quỹ dự phòng rủi ro (Contingency Reserve):** Tách riêng dòng dự phòng trong khoảng `10%–20%` của $E_{\text{tổng}}$; Nhóm 6 chọn tỷ lệ **`15%`** (`62.65 giờ`, tương đương `5.47 × sigma_tổng`), nên tổng nỗ lực kế hoạch là:
  $$E_{\text{kế hoạch}} = E_{\text{tổng}} + \text{Contingency Reserve} = 417.67 + 62.65 = 480.32\text{ giờ}$$
  Mức này chiếm **`88.95%`** quỹ giờ khả dụng định mức `540.00 giờ` của 6 thành viên trong 12 tuần (`90.00h/người`, còn dư đệm an toàn **`59.68 giờ`**). *(Trong kịch bản giảm tải 4 tuần thi xuống `5.50h/tuần` ở Task 04, quỹ vận hành là `492.00 giờ`, vẫn dư **`11.68 giờ`**).*
- **Quy tắc làm tròn & đồng bộ sang GitHub Project #10:**
  - Bảng PERT giữ **2 chữ số thập phân** cho $E_i$, $\sigma_i$ và $V_i$. Khi tổng hợp $\sum V_i$ theo Milestone và toàn dự án dùng giá trị chính xác chưa làm tròn ($\sum V_i = 131.22 \implies \sigma_{\text{tổng}} = 11.46\text{ giờ}$).
  - Khi cập nhật trường `Estimate` lên GitHub Project #10 (khớp bảng tải tại [03_danh_gia_va_can_bang_nguon_luc.md](./03_danh_gia_va_can_bang_nguon_luc.md) Mục 5), dùng đúng giá trị `E` (2 chữ số thập phân); nếu trường giao diện chỉ nhận số nguyên thì quy tròn nửa lên (`round half up`) và giữ nguyên giá trị 2 chữ số thập phân trong tài liệu này.
- **Ngưỡng cảnh báo rủi ro & Quy định chống ước lượng hình thức:**
  - Gắn cờ **`[!] Cao`** đối với các gói có **`sigma >= 2.00` giờ** (tương ứng **`P - O >= 12` giờ**); mức **`Trung bình`** khi `1.00 <= sigma < 2.00` giờ; mức **`Thấp`** khi `sigma < 1.00` giờ.
  - **Không đặt `O/P` đối xứng máy móc cho toàn bảng:** `15/31` mục kỹ thuật, tích hợp, AI và sửa lỗi (`1.2.1`–`1.2.4`, `1.3.1`–`1.3.8`, `1.4.1`–`1.4.3`, `1.5.1`–`1.5.4`, `HT-01`–`HT-05`) được định lượng theo công thức $M = (\text{Khối lượng} \times \text{Định mức}) \times K_{\text{kỹ năng}} + \text{Tích hợp}$ và giữ phân bố lệch phải ($P_i - M_i > M_i - O_i \implies E_i > M_i$), làm $\sum E = 417.67\text{ h} > \sum M = 400.00\text{ h}$.
- **Bao phủ đủ 6 nhóm công việc ẩn bắt buộc (`HT-01`–`HT-05`):**
  1. Họp định kỳ (12 tuần) & quản trị rủi ro $\rightarrow$ `HT-01` (`20.67h`, phối hợp `1.1.7`)
  2. Thu thập, làm sạch & gán nhãn dữ liệu (`60–80` JD & `20–25` CV) $\rightarrow$ `HT-02` (`12.33h`, phối hợp `1.2.3`–`1.2.4`)
  3. Tích hợp thành phần liên tầng (React–FastAPI–PostgreSQL–AI API) & xử lý Git $\rightarrow$ `HT-03` (`15.67h`)
  4. Kiểm thử hồi quy, sửa lỗi (`Bug Fixing`) & sửa tài liệu kỹ thuật sau test $\rightarrow$ `HT-04` (`21.33h`, phối hợp `1.5.2`–`1.5.3`)
  5. Viết báo cáo NCKH tổng kết $\rightarrow$ `HT-05` *(phần biên soạn `baocao_doan.pdf`)*
  6. Chuẩn bị slide & kịch bản tập dượt bảo vệ $\rightarrow$ `HT-05` *(phần slide & chạy thử demo bảo vệ)*
- **Trạng thái phân công & Ánh xạ Issue (TH2):** Cột `Issue (TH2)` tham chiếu 1-1 tới các Issue theo `[WBS 1.x.y]` đã lập tại [01_anh_xa_wbs_va_github_issues.md](../02-github-projects/01_anh_xa_wbs_va_github_issues.md) (trong đó `M01–M06` kế thừa từ 6 Issue cũ bên `CareerPath-AI` gắn mã `1.3.2`–`1.3.7`). Cột `Phụ trách (R) (Trước cân bằng)` phản ánh phân bổ ban đầu để đối chiếu với phương án điều chỉnh 5 gói (`1.2.1`, `1.2.4`, `1.3.2`, `1.4.3`, `1.5.4`) tại [03_danh_gia_va_can_bang_nguon_luc.md](./03_danh_gia_va_can_bang_nguon_luc.md) Mục 4–5.

---

## 2. Bảng Ước Lượng PERT 3 Điểm Chi Tiết (26 Gói WBS Cấp 3 + 5 Mục Công Việc Ẩn)

| Mã WBS | Issue (`TH2`) | Tên gói công việc *(khớp `03` & `TH2`)* | RACI (`04`) | Phụ trách Task 03 *(Trước cân bằng)* | `O` (h) | `M` (h) | `P` (h) | **`E` (h)** | **`sigma`** | **`V`** | Cảnh báo | Cơ sở ước lượng định lượng (`Basis of Estimates`) & Xác nhận |
| :---: | :---: | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`1.1.1`** | `[WBS 1.1.1]` | Thiết lập kho GitHub, danh sách nhóm và quy chuẩn Git | `A/R:` Kiều | **Kiều** (`@dinhthikieu1405-max`) | `3` | `4` | `5` | **`4.00`** | `0.33` | `0.11` | Thấp | 1 repo fork + cấu hình nhánh `nhom06-66httt1`, `danhsachnhom.md` 6 thành viên, template Issue/PR (`2h`) + 2 vòng rà chuẩn Git (`1h/vòng`); `@dinhthikieu1405-max` xác nhận. |
| **`1.1.2`** | `[WBS 1.1.2]` | Xác định bối cảnh, mục tiêu SMART và stakeholders | `R:` Linh, `A:` Kiều | **Linh** (`@phuonglinn`) | `4` | `5` | `6` | **`5.00`** | `0.33` | `0.11` | Thấp | `01_tong_quan_va_muc_tieu.md` (~80 dòng: 5 mục tiêu SMART + phân tích 4 nhóm stakeholders × `1.0h/nhóm` + `1h` review chéo); `@phuonglinn` xác nhận. |
| **`1.1.3`** | `[WBS 1.1.3]` | Xây dựng tuyên bố phạm vi, MoSCoW và tiêu chí nghiệm thu | `R:` Hà, `A:` Kiều | **Linh** (`@phuonglinn`) *(phối hợp Hà)* | `5` | `7` | `9` | **`7.00`** | `0.67` | `0.44` | Thấp | `02_tuyen_bo_pham_vi.md` (~160 dòng: 18 mã MoSCoW + 6 Deliverables + bảng tiêu chí nghiệm thu `M01–M06` × `0.8h` + `2h` đối chiếu); `@phuonglinn & @hanguyen58` xác nhận. |
| **`1.1.4`** | `[WBS 1.1.4]` | Xây dựng WBS 3 cấp và từ điển WBS | `R:` Tú, `A:` Kiều | **Linh** (`@phuonglinn`) *(phối hợp Tú)* | `4` | `6` | `8` | **`6.00`** | `0.67` | `0.44` | Thấp | Cây WBS 3 cấp (26 gói) + 26 dòng Từ điển WBS (`~0.18h/gói = 4.7h`) + bảng ánh xạ MoSCoW (`1.3h`); `@phuonglinn & @Ralph6726` xác nhận. |
| **`1.1.5`** | `[WBS 1.1.5]` | Xây dựng RACI và cơ chế kiểm soát phạm vi | `R:` Nguyên, `A:` Kiều | **Linh** (`@phuonglinn`) *(phối hợp Nguyên)* | `4` | `6` | `8` | **`6.00`** | `0.67` | `0.44` | Thấp | Ma trận RACI `26 gói × 6 người` (`3.5h`) + ma trận RACI CR 6 bước & kiểm soát 3 trụ cột (`2.5h`); `@phuonglinn & @nho-nguyen11` xác nhận. |
| **`1.1.6`** | `[WBS 1.1.6]` | Xây dựng quy trình kiểm soát thay đổi và biểu mẫu CR | `R:` Thái, `A:` Kiều | **Linh** (`@phuonglinn`) *(phối hợp Thái)* | `4` | `6` | `8` | **`6.00`** | `0.67` | `0.44` | Thấp | Quy trình CR 6 bước + sơ đồ Mermaid (`2.5h`) + biểu mẫu CR, 3 kịch bản mẫu & Change Log (`3.5h`); `@phuonglinn & @truongquocthai-tlu` xác nhận. |
| **`1.1.7`** | `[WBS 1.1.7]` | Lập Gantt, Product Backlog, GitHub Projects và sổ rủi ro | `A/R:` Kiều, `R:` Thái | **Kiều** (`@dinhthikieu1405-max`) | `8` | `10` | `14` | **`10.33`** | `1.00` | `1.00` | Trung bình | Cấu hình Project #10 + ánh xạ 26 Issues (`4h`) + lịch Gantt 12 tuần / 6 Sprint (`3h`) + Risk Register (`3h`); `P` tăng `+4h` nếu phải điều chỉnh field/view; `@dinhthikieu1405-max` xác nhận. |
| **`1.2.1`** | `[WBS 1.2.1]` | Thiết kế kiến trúc logic 5 tầng, PostgreSQL và REST API | `R:` Tú, Nguyên | **Tú** (`@Ralph6726`) | `10` | `14` | `20` | **`14.33`** | `1.67` | `2.78` | Trung bình | Kiến trúc 5 tầng (`3h`) + ERD 7 bảng PostgreSQL & index tìm kiếm (`5h`) + đặc tả OpenAPI 6 cụm API `M01–M06` (`6h`); `P` tăng `+6h` nếu đổi schema chuẩn hóa dữ liệu; `@Ralph6726` xác nhận. |
| **`1.2.2`** | `[WBS 1.2.2]` | Thiết kế luồng 5 bước và wireframe responsive | `R:` Linh, Hà | **Hà** (`@hanguyen58`) | `10` | `14` | `20` | **`14.33`** | `1.67` | `2.78` | Trung bình | 7 màn hình chính Desktop + Mobile (`1.5h/màn = 10.5h`) + thiết kế trạng thái loading/empty/error & luồng xóa CV (`3.5h`); `P` tăng `+6h` khi sửa UX theo phản hồi; `@hanguyen58` xác nhận. |
| **`1.2.3`** | `[WBS 1.2.3]` | Chuẩn hóa bộ JD minh họa (kèm nguồn và ngày cập nhật) | `R:` Linh, Hà | **Thái** (`@truongquocthai-tlu`) | `10` | `14` | `20` | **`14.33`** | `1.67` | `2.78` | Trung bình | Thu thập & chuẩn hóa `70` JD IT (Dev/BA/QA/Data cho SV mới ra trường; định mức Spike `~10 phút/JD = 11.7h`) + gắn nguồn/ngày (`R01`, `2.3h`); `P` tăng `+6h` nếu lọc trùng nguồn; `@truongquocthai-tlu` xác nhận. |
| **`1.2.4`** | `[WBS 1.2.4]` | Chuẩn bị bộ dữ liệu CV mẫu kiểm thử | `R:` Nguyên, Thái | **Tú** (`@Ralph6726`) | `8` | `10` | `14` | **`10.33`** | `1.00` | `1.00` | Trung bình | Biên soạn `22` CV giả lập ẩn danh (`PDF`/`DOCX` 1–2 cột × `20 phút = 7.3h`) + `6` ca lỗi định dạng/file scan (`2.7h`); `P` tăng `+4h` để đa dạng layout; `@Ralph6726` xác nhận. |
| **`1.3.1`** | `[WBS 1.3.1]` | Khởi tạo Backend FastAPI, PostgreSQL, `.env` và hạ tầng *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Tú** (`@Ralph6726`) | `8` | `12` | `18` | **`12.33`** | `1.67` | `2.78` | Trung bình | Khung FastAPI + SQLAlchemy + Alembic migrations (`6h`) + Docker Compose, `.env.example`, CORS & logging (`6h`); `P` tăng `+6h` nếu xung đột môi trường OS/Docker; `@Ralph6726` xác nhận. |
| **`1.3.2`** | `[WBS 1.3.2]` *(Issue `M01` cũ)* | `[M01]` Hồ sơ và tải CV (`POST /api/profiles`, `/api/cvs`) *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Tú** (`@Ralph6726`) | `8` | `11` | `16` | **`11.33`** | `1.33` | `1.78` | Trung bình | 2 endpoints CRUD + validate MIME/dung lượng PDF/DOCX (`6h`) + lưu trữ file & unit test API (`5h`, hệ số $K=1.2$); `P` tăng `+5h` nếu xử lý tên file tiếng Việt/lỗi stream; `@Ralph6726` xác nhận. |
| **`1.3.3`** | `[WBS 1.3.3]` *(Issue `M02` cũ)* | `[M02]` Trích xuất nội dung CV (`POST /api/cvs/{id}/extract`) *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Tú** (`@Ralph6726`) | `10` | `14` | `24` | **`15.00`** | **`2.33`** | `5.44` | **`[!]` Cao** | Tích hợp `PyMuPDF` & `python-docx` (`6h`) + chuẩn hóa cấu trúc mục học vấn/kỹ năng/dự án (`5h`) + xử lý ngoại lệ PDF scan/hỏng (`3h`); `P` tăng `+10h` với layout CV 2 cột phức tạp; `@Ralph6726` xác nhận. |
| **`1.3.4`** | `[WBS 1.3.4]` *(Issue `M03` cũ)* | `[M03]` Danh sách, tìm/lọc và chi tiết JD (`GET /api/jobs`) *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Nguyên** (`@nho-nguyen11`) | `10` | `13` | `18` | **`13.33`** | `1.33` | `1.78` | Trung bình | Script seed `70` JD từ JSON (`4h`) + 3 endpoints tìm kiếm từ khóa, lọc đa tiêu chí, phân trang & hiển thị nguồn/ngày (`9h`); `P` tăng `+5h` khi tối ưu truy vấn; `@nho-nguyen11` xác nhận. |
| **`1.3.5`** | `[WBS 1.3.5]` *(Issue `M04` cũ)* | `[M04]` Đối chiếu CV–JD và gợi ý việc làm (`POST /api/matches`) *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Tú** (`@Ralph6726`) | `14` | `20` | `34` | **`21.33`** | **`3.33`** | `11.11` | **`[!]` Cao** | Chuẩn hóa từ điển kỹ năng đồng nghĩa (`6h`) + thuật toán chấm điểm & tách rõ yêu cầu khớp/thiếu minh chứng trên `22 CV × 70 JD` (`10h`) + tinh chỉnh ngưỡng (`4h`); `P` tăng `+14h` nếu sai số khớp cao; `@Ralph6726` xác nhận. |
| **`1.3.6`** | `[WBS 1.3.6]` *(Issue `M05` cũ)* | `[M05]` AI tư vấn có căn cứ, rate limit & xử lý lỗi API *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Tú** (`@Ralph6726`) | `14` | `20` | `34` | **`21.33`** | **`3.33`** | `11.11` | **`[!]` Cao** | Thiết kế prompt grounding trích dẫn trực tiếp CV–JD (`8h`) + bộ lọc ẩn danh PII (`4h`) + rate limit, retry & fallback rule-based khi lỗi Gemini/OpenAI (`8h`); `P` tăng `+14h` do tinh chỉnh chống ảo giác; `@Ralph6726` xác nhận. |
| **`1.3.7`** | `[WBS 1.3.7]` *(Issue `M06` cũ)* | `[M06]` Bảo vệ, kiểm soát truy cập và xóa CV (`DELETE /api/cvs/{id}`) *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Nguyên** (`@nho-nguyen11`) | `8` | `11` | `16` | **`11.33`** | `1.33` | `1.78` | Trung bình | Middleware kiểm soát quyền sở hữu phiên/hồ sơ (`5h`) + xóa cascade bản ghi DB, lịch sử match & tệp vật lý (`6h`); `P` tăng `+5h` khi test các ca truy cập trái phép; `@nho-nguyen11` xác nhận. |
| **`1.3.8`** | `[WBS 1.3.8]` | Tích hợp Frontend Web responsive (`React`) luồng `M01–M06` *(nếu làm `D04`)* | `R:` Tú, Nguyên | **Thái** (`@truongquocthai-tlu`) | `22` | `30` | `46` | **`31.33`** | **`4.00`** | `16.00` | **`[!]` Cao** | Dựng `7` màn hình React responsive (`2.5h/màn = 17.5h`) + nối 6 nhóm API `M01–M06`, hiển thị căn cứ CV–JD, modal xác nhận xóa & 3 trạng thái tải/rỗng/lỗi (`12.5h`); `P` tăng `+16h` ở tích hợp toàn luồng; `@truongquocthai-tlu` xác nhận. |
| **`1.4.1`** | `[WBS 1.4.1]` | `[Tùy chọn - Should]` Skill Gaps (`S01`) & Lộ trình học tập (`S02`) *(chờ CR)* | `R:` Tú, Nguyên | **Nguyên** (`@nho-nguyen11`) | `10` | `15` | `28` | **`16.33`** | **`3.00`** | `9.00` | **`[!]` Cao** | Chỉ mở qua CR sau `M01–M06`: API phân tích kỹ năng cứng/mềm thiếu & sinh lộ trình học theo tuần trong giới hạn token (`11h`) + UI hiển thị (`4h`); `P` tăng `+13h` nếu vượt ngân sách token; `@nho-nguyen11` xác nhận. |
| **`1.4.2`** | `[WBS 1.4.2]` | `[Tùy chọn - Should]` Gợi ý sửa CV (`S03`) & Dashboard (`S04`) *(chờ CR)* | `R:` Tú, Nguyên | **Nguyên** (`@nho-nguyen11`) | `10` | `15` | `28` | **`16.33`** | **`3.00`** | `9.00` | **`[!]` Cao** | Chỉ mở qua CR: sinh gợi ý diễn đạt CV bám minh chứng gốc (`9h`) + màn hình dashboard theo dõi trạng thái ứng tuyển (`6h`); `P` tăng `+13h` để kiểm soát không bịa đặt thông tin; `@nho-nguyen11` xác nhận. |
| **`1.4.3`** | `[WBS 1.4.3]` | `[Tùy chọn - Could]` Tính năng nâng cao ưu tiên thấp (`C01–C04`) *(chờ CR)* | `R:` Tú, Nguyên | **Nguyên** (`@nho-nguyen11`) | `10` | `16` | `30` | **`17.33`** | **`3.33`** | `11.11` | **`[!]` Cao** | Chỉ mở cuối Tuần 10–11 qua CR khi dư tải: thống kê xu hướng JD (`C04`, `6h`) + mô phỏng câu hỏi phỏng vấn/nháp thư (`10h`); `P` tăng `+14h` do phạm vi rộng; `@nho-nguyen11` xác nhận. |
| **`1.5.1`** | `[WBS 1.5.1]` | Thiết kế bộ kịch bản kiểm thử (`M01–M06`, ca biên và lỗi) | `R:` Hà, Nguyên, Thái | **Hà** (`@hanguyen58`) | `8` | `11` | `16` | **`11.33`** | `1.33` | `1.78` | Trung bình | Thiết kế `48` test cases (`~14 phút/case = 11h`: 28 ca chức năng `M01–M06`, 10 ca biên PDF/JD, 6 ca lỗi API AI, 4 ca xóa/bảo mật); `P` tăng `+5h` nếu bổ sung ca CR; `@hanguyen58` xác nhận. |
| **`1.5.2`** | `[WBS 1.5.2]` | Thực thi kiểm thử, ghi nhận Pass/Fail và tổng hợp minh chứng (`D05`) | `R:` Hà, Nguyên, Thái | **Hà** (`@hanguyen58`) | `10` | `15` | `24` | **`15.67`** | **`2.33`** | `5.44` | **`[!]` Cao** | Chạy `48` test cases trên `22 CV × 70 JD` (`9h`) + chụp ảnh minh chứng UI/Swagger/DB & viết báo cáo kiểm thử `D05` (`6h`); `P` tăng `+9h` khi đo chất lượng tư vấn AI; `@hanguyen58` xác nhận. |
| **`1.5.3`** | `[WBS 1.5.3]` | Biên soạn tài liệu hướng dẫn sử dụng và cấu hình vận hành (`D06`) | `R:` Linh, Hà | **Linh** (`@phuonglinn`) | `8` | `10` | `14` | **`10.33`** | `1.00` | `1.00` | Trung bình | Tài liệu hướng dẫn sử dụng cho sinh viên kèm ảnh chụp 7 màn hình (`6h`) + hướng dẫn cài đặt Local/Docker & `.env` (`4h`); `P` tăng `+4h` nếu cập nhật UI cuối kỳ; `@phuonglinn` xác nhận. |
| **`1.5.4`** | `[WBS 1.5.4]` | Rà soát đồng bộ hồ sơ, checklist GitHub và bàn giao kết quả học phần | `A/R:` Kiều, `R:` Thái | **Linh** (`@phuonglinn`) *(phối hợp Kiều)* | `6` | `8` | `12` | **`8.33`** | `1.00` | `1.00` | Trung bình | Đối soát chéo tài liệu `01–05`, TH2, Task 03, 26 Issues trên Project #10 & 7 tiêu chí `README.md` (`8h`); `P` tăng `+4h` nếu phát sinh lệch số liệu; `@phuonglinn & @dinhthikieu1405-max` xác nhận. |
| **`HT-01`** | *Không tách Issue* | *[Công việc ẩn]* Họp nhóm định kỳ (12 tuần) & điều phối, kiểm soát CR | `PM` điều phối | **Kiều** (`@dinhthikieu1405-max`) | `16` | `20` | `28` | **`20.67`** | **`2.00`** | `4.00` | **`[!]` Cao** | 12 buổi họp Sprint/tuần (`1.25h/buổi = 15h`) + cập nhật bảng Kanban Project #10 & rà soát CR (`5h`); `P` tăng `+8h` khi phát sinh họp xử lý rủi ro/CR; `@dinhthikieu1405-max` xác nhận. |
| **`HT-02`** | *Gắn `1.2.3`/`1.2.4`* | *[Công việc ẩn]* Làm sạch, gắn nhãn kỹ năng & rà soát nguồn/ngày dữ liệu JD/CV | `BA/QA` | **Hà** (`@hanguyen58`) | `8` | `12` | `18` | **`12.33`** | `1.67` | `2.78` | Trung bình | Chuẩn hóa taxonomy kỹ năng IT thống nhất giữa `70` JD và `22` CV (`8h`) + rà soát ẩn danh loại bỏ 100% PII thật (`4h`); `P` tăng `+6h` nếu tỷ lệ nhiễu nhãn > 20%; `@hanguyen58` xác nhận. |
| **`HT-03`** | *Gắn `1.3.x`* | *[Công việc ẩn]* Tích hợp liên tầng (React–FastAPI–PostgreSQL–AI API) & xử lý Git | `Dev` | **Nguyên** (`@nho-nguyen11`) | `10` | `15` | `24` | **`15.67`** | **`2.33`** | `5.44` | **`[!]` Cao** | Ghép nối 4 tầng React–FastAPI–PostgreSQL–AI API qua 6 Sprint (`10h`) + review PR & giải quyết xung đột merge trên `nhom06-66httt1` (`5h`); `P` tăng `+9h` do lỗi CORS/môi trường; `@nho-nguyen11` xác nhận. |
| **`HT-04`** | *Gắn `1.5.2`* | *[Công việc ẩn]* Kiểm thử hồi quy & sửa lỗi (`Bug Fixing`) sau test `M01–M06` | `QA / Dev` | **Thái** (`@truongquocthai-tlu`) | `14` | `20` | `34` | **`21.33`** | **`3.33`** | `11.11` | **`[!]` Cao** | Sửa ~15–20 lỗi phát sinh sau vòng test `1.5.2` (lỗi bóc PDF scan/2 cột `M02`, timeout/fallback AI `M05`, lỗi UI/API) + 2 vòng regression test & cập nhật tài liệu sau test (`20h`); `P` tăng `+14h` theo mật độ lỗi; `@truongquocthai-tlu` xác nhận. |
| **`HT-05`** | *Gắn `1.5.4`* | *[Công việc ẩn]* Biên soạn báo cáo NCKH tổng kết, thiết kế slide & tập dượt bảo vệ | `BA / PM` | **Linh** (`@phuonglinn`) | `12` | `16` | `26` | **`17.00`** | **`2.33`** | `5.44` | **`[!]` Cao** | Tổng hợp báo cáo NCKH ~35–40 trang (`9h`) + thiết kế ~18 slide thuyết trình (`4h`) + quay video demo dự phòng & 2 buổi tổng duyệt bảo vệ (`3h`); `P` tăng `+10h` khi chỉnh sửa theo góp ý; `@phuonglinn` xác nhận. |

---

## 3. Bảng Tổng Hợp Bottom-Up Theo Milestone (WBS Cấp 2) & Quỹ Dự Phòng 15%

- **Nguyên tắc cộng phương sai:** Tại từng Milestone và toàn dự án, cộng phương sai từng gói $\sum V_i = \sum \sigma_i^2$ (trên giá trị chính xác trước khi làm tròn hiển thị), sau đó khai căn bậc hai $\sigma_{\text{nhóm}} = \sqrt{\sum V_i}$ và $\sigma_{\text{tổng}} = \sqrt{\sum V_i}$.

| Mã WBS Cấp 2 | Tên Milestone / Giai đoạn | Số gói | Tổng `O` (h) | Tổng `M` (h) | Tổng `P` (h) | **Tổng `E` (h)** | **Tổng phương sai $\sum V_i$** | **$\sigma_{\text{nhóm}} = \sqrt{\sum V_i}$ (h)** | Tỷ trọng `E` (%) | Nhận xét rủi ro & Đối chiếu chuẩn ngành |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`1.1`** | Khởi tạo và phạm vi (`1.1.1`–`1.1.7`) | 7 | `32` | `44` | `58` | **`44.33`** | `3.00` | **`1.73`** | `10.61%` | Rủi ro thấp; toàn bộ gói $\sigma_i \le 1.00\text{h}$; bắt buộc (Quản lý & Phạm vi) |
| **`1.2`** | Thiết kế dữ liệu và giao diện (`1.2.1`–`1.2.4`) | 4 | `38` | `52` | `74` | **`53.33`** | `9.33` | **`3.06`** | `12.77%` | Rủi ro trung bình (`1.00`–`1.67h`/gói); cần kiểm soát nguồn & ngày `70` JD (`R01`) |
| **`1.3`** | Triển khai MVP `M01–M06` (`1.3.1`–`1.3.8`) | 8 | `94` | `131` | `206` | **`137.33`** | `51.78` | **`7.20`** | `32.88%` | **Phương sai lớn nhất (`39.46%` tổng phương sai)** do `1.3.3` (`2.33`), `1.3.5` (`3.33`), `1.3.6` (`3.33`), `1.3.8` (`4.00`); chỉ làm nếu có `D04` |
| **`1.4`** | Chức năng tùy chọn `S/C` (`1.4.1`–`1.4.3`) | 3 | `30` | `46` | `86` | **`50.00`** | `29.11` | **`5.40`** | `11.97%` | **Bất định cao (`3.00`–`3.33h`)**; `[Tùy chọn có điều kiện]` – chỉ mở qua CR sau `M01–M06` |
| **`1.5`** | Kiểm thử và bàn giao (`1.5.1`–`1.5.4`) | 4 | `32` | `44` | `66` | **`45.67`** | `9.22` | **`3.04`** | `10.93%` | Rủi ro trung bình; tập trung tại `1.5.2` (`2.33h`); bắt buộc (`D05`, `D06`, nghiệm thu) |
| **`HT`** | 6 nhóm công việc ẩn bắt buộc (`HT-01`–`HT-05`) | 5 | `60` | `83` | `130` | **`87.00`** | `28.78` | **`5.36`** | `20.83%` | Rủi ro tập trung tại `HT-04` (`Bug Fixing`, $\sigma = 3.33\text{h}$, $V = 11.11$) |
| **Tổng cơ sở** | **Baseline Effort (`100% In-Scope`)** | **31** | **`286`** | **`400`** | **`620`** | **`417.67`** | **`131.22`** | **`11.46`** | **`100.00%`** | *(Nỗ lực cốt lõi không tính `1.4.x`: `367.67 giờ`; nằm đúng dải `280–550h` đồ án Web+AI Agent)* |
| **Dự phòng** | **Contingency Reserve (`15%`)** | — | — | — | — | **`62.65`** | — | — | *+15.00%* | **Căn cứ chọn `15%`:** Nằm giữa chuẩn `10%–20%`; mức `62.65h` tương đương `5.47 × sigma_tổng` (`11.46h`), đủ hấp thụ biến động nhóm `1.3`, `1.4`, `HT-04` mà vẫn giữ tổng kế hoạch dưới trần `540.00h` |
| **Tổng kế hoạch** | **Baseline + Dự phòng (`15%`)** | **31** | — | — | — | **`480.32`** | — | — | — | **Đạt / Khả thi** so với quỹ `540.00 giờ` của Nhóm 6 trong 12 tuần (`88.95%`, còn dư `59.68h`) |

### 3.1. Đối chiếu tỷ trọng giai đoạn với khung tham chiếu ISBSG & thực tế thị trường IT Việt Nam
- **Phân tích & Thiết kế (`1.2` + `HT-02`):** `65.67h / 417.67h = 15.72%` $\rightarrow$ Nằm gọn trong khung chuẩn ISBSG (`15%–25%`).
- **Xây dựng & Lập trình (`1.3` + `1.4` + `HT-03`):** `203.00h / 417.67h = 48.60%` *(nếu chưa mở CR `1.4.x` thì phần lõi chiếm `153.00h / 367.67h = 41.61%`)* $\rightarrow$ Nằm đúng vùng chuẩn ISBSG (`30%–50%`).
- **Kiểm thử & Sửa lỗi (`1.5.1`–`1.5.2` + `HT-04`):** `48.33h` cơ sở + phần dự phòng kỹ thuật phân bổ cho rủi ro lỗi $\rightarrow$ Đảm bảo không cắt xén khâu regression test.
- **Quản lý dự án, Họp định kỳ, Tài liệu & Báo cáo NCKH (`1.1` + `1.5.3`–`1.5.4` + `HT-01` + `HT-05`):** `100.67h / 417.67h = 24.10%` (bao gồm cả toàn bộ bộ hồ sơ khởi tạo & phạm vi `1.1.1`–`1.1.7` đặc thù của học phần).
- **Quy mô dự án (`417.67h` cơ sở / `480.32h` kế hoạch):** Thuộc nhóm **Loại B (Web + AI Agent tìm Job)**, nằm chính giữa vùng chấp nhận thực tế cho đồ án NCKH sinh viên (`280–550 giờ`), khắc phục hoàn toàn tình trạng ước lượng sát biên dưới (`230.00h`) của bản 6 tuần cũ.

---

## 4. Phân Tích Khoảng Tin Cậy Và Xác Suất Hoàn Thành 

### 4.1. Khoảng tin cậy tổng nỗ lực dự án đối chiếu quỹ giờ khả dụng 12 tuần (`Available Hours = 540.00h`)

| Mức tin cậy | Công thức | Khoảng nỗ lực cơ sở (giờ) | Khoảng nỗ lực kèm dự phòng `15%` (`+62.65h`) | Đối chiếu quỹ giờ khả dụng (`540.00h`) | Kết luận khả thi |
| :---: | :--- | :---: | :---: | :--- | :--- |
| **`68.26%`** | $E_{\text{tổng}} \pm 1\sigma_{\text{tổng}}$ | **`[406.21, 429.13]`** | `[468.86, 491.78]` | Cận trên cơ sở thấp hơn `540.00h` là `110.87h` *(kèm dự phòng thấp hơn `48.22h`)* | **Đạt** |
| **`95.45%`** | $E_{\text{tổng}} \pm 2\sigma_{\text{tổng}}$ | **`[394.75, 440.59]`** | `[457.40, 503.24]` | Cận trên cơ sở thấp hơn `540.00h` là `99.41h` *(kèm dự phòng thấp hơn `36.76h`)* | **Đạt** |
| **`99.73%`** | $E_{\text{tổng}} \pm 3\sigma_{\text{tổng}}$ | **`[383.29, 452.05]`** | `[445.94, 514.70]` | Cận trên cơ sở thấp hơn `540.00h` là `87.95h` *(kèm dự phòng thấp hơn `25.30h`)* | **Đạt (an toàn)** |

- **Chỉ số $Z$ theo năng lực quỹ giờ khả dụng (`540.00h` — `90.00h/người`):**
  - Không tính dự phòng ($E_{\text{tổng}} = 417.67\text{ h}$): $Z = \frac{540.00 - 417.67}{11.46} = +10.67 \implies P(X \le 540.00) > 99.99\%$.
  - Tính cả dự phòng `15%` ($E_{\text{kế hoạch}} = 480.32\text{ h}$): $Z = \frac{540.00 - 480.32}{11.46} = +5.21 \implies P(X \le 540.00) > 99.99\%$ *(lưu ý: đây là xác suất tổng nỗ lực so với quỹ định mức `540.00h`, chưa bao gồm ràng buộc phụ thuộc tuần và giảm tải tuần thi — xem mô phỏng Monte Carlo RCPSP tại Task 04)*.

### 4.2. Phân tích xác suất $Z$-score trên chuỗi phụ thuộc đường găng (PERT/CPM mở rộng)

Xét chuỗi phụ thuộc kỹ thuật dài nhất bắt buộc để hoàn thành MVP `M01–M06` và bàn giao trong 12 tuần *(không tính các gói tùy chọn `1.4.x` chỉ mở qua CR)*:
$$\text{Critical Path (CP)}: \; 1.1.1 \to 1.1.2 \to 1.1.3 \to 1.1.4 \to 1.1.7 \to 1.2.1 \to 1.3.1 \to 1.3.3 \to 1.3.5 \to 1.3.6 \to 1.3.8 \to 1.5.2 \to \text{HT-04} \to 1.5.4$$

- **Tổng nỗ lực kỳ vọng đường găng:**
  $$E_{CP} = 4.00 + 5.00 + 7.00 + 6.00 + 10.33 + 14.33 + 12.33 + 15.00 + 21.33 + 21.33 + 31.33 + 15.67 + 21.33 + 8.33 = \mathbf{193.33\text{ giờ}}$$
- **Tổng phương sai đường găng:** $\sum_{i \in CP} V_i = \mathbf{68.44\text{ giờ}^2}$.
- **Độ lệch chuẩn đường găng:** $\sigma_{CP} = \sqrt{68.44} = \mathbf{8.27\text{ giờ}}$.

| Mốc ngưỡng nỗ lực mục tiêu $T$ trên đường găng | Công thức $Z = \frac{T - E_{CP}}{\sigma_{CP}}$ | Giá trị $Z$ | Xác suất hoàn thành $P(X \le T)$ | Đánh giá điều hành |
| :---: | :---: | :---: | :---: | :--- |
| **`193.33 giờ`** *(Đúng kỳ vọng $E_{CP}$)* | `(193.33 - 193.33) / 8.27` | `0.00` | **`50.00%`** | Rủi ro trễ 50% nếu không cấp buffer đường găng |
| **`205.00 giờ`** *(Cộng `+11.67h` buffer nội bộ)* | `(205.00 - 193.33) / 8.27` | `+1.41` | **`92.08%`** | Mức an toàn cao cho mốc kiểm thử Tuần 8–9 |
| **`215.00 giờ`** *(Cộng `+21.67h` từ quỹ dự phòng `15%`)* | `(215.00 - 193.33) / 8.27` | `+2.62` | **`99.56%`** | Gần như chắc chắn hoàn thành đúng hạn bảo vệ Tuần 12 |

---

## 5. Danh Sách Gói Rủi Ro Cao (`sigma >= 2.00h` / `P - O >= 12h`) Và Biện Pháp Giảm Thiểu

Toàn bộ **12 mục** vượt ngưỡng cảnh báo rủi ro (`sigma >= 2.00` giờ và `P - O >= 12` giờ) chiếm **`99.11 / 131.22`** (**`75.53%`**) tổng phương sai toàn dự án, do đó tập trung toàn bộ biện pháp kiểm soát và nguồn dự phòng `15%` (`62.65h`):

| Mã WBS | Issue (`TH2`) | `P - O` (h) | `sigma` (h) | `V = sigma^2` | Nguyên nhân bất định chính *(theo Basis of Estimates)* | Biện pháp kiểm soát / Giảm thiểu & Phương án dự phòng |
| :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| **`1.3.3`** | `[WBS 1.3.3]` *(Issue `M02` cũ)* | `14` | **`2.33`** | `5.44` | Bố cục CV đa dạng (2 cột, bảng biểu, PDF lỗi font/scan) gây sai lệch trích xuất text (`PyMuPDF` / `python-docx`). | Chuẩn hóa trước `22` CV mẫu + `6` ca biên ở `1.2.4`; trả cảnh báo rõ khi gặp PDF scan không đọc được text. |
| **`1.3.5`** | `[WBS 1.3.5]` *(Issue `M04` cũ)* | `20` | **`3.33`** | `11.11` | Độ chính xác thuật toán đối chiếu tách rõ yêu cầu phù hợp & thiếu minh chứng (`R02`) trên `22` CV × `70` JD. | Chuẩn hóa từ điển kỹ năng ở `1.2.3` (`D03`) & `HT-02`; Pair Work `Tú + Nguyên`; fallback đối chiếu rule-based làm baseline. |
| **`1.3.6`** | `[WBS 1.3.6]` *(Issue `M05` cũ)* | `20` | **`3.33`** | `11.11` | Tinh chỉnh prompt grounding bám căn cứ CV–JD (`R02`), ẩn danh PII (`R03`), rate limit & xử lý lỗi timeout API AI (`R04`). | Viết prompt ràng buộc trích dẫn trực tiếp CV–JD; dựng mock lỗi API sớm; dự phòng `OpenAI API` (`<= 14 USD`) hoặc fallback theo `M04`. |
| **`1.3.8`** | `[WBS 1.3.8]` | `24` | **`4.00`** | `16.00` | Dựng `7` màn hình React responsive, nối đủ 6 nhóm API `M01–M06`, hiển thị căn cứ, xác nhận xóa CV & 3 trạng thái tải/rỗng/lỗi (`SPOF` giao diện). | Tích hợp cuốn chiếu từng màn hình (`M01–M03` trước); Pair Work `Thái + Hà` rà UI/UX; kích hoạt `Backup` `@nho-nguyen11` (`React 3/5`) ở Tuần 7–8. |
| **`1.4.1`** | `[WBS 1.4.1]` | `18` | **`3.00`** | `9.00` | Gói tùy chọn `S01–S02`: bất định ở logic phân tích kỹ năng thiếu và sinh lộ trình học tập trong giới hạn token API. | Giữ rào **Change Request (`05`)**: chỉ kích hoạt khi `M01–M06` đạt 100% kiểm thử; hoãn (`Deferred`) nếu chạm trần `540.00h` / trễ hạn Tuần 12. |
| **`1.4.2`** | `[WBS 1.4.2]` | `18` | **`3.00`** | `9.00` | Gói tùy chọn `S03–S04`: kiểm soát gợi ý sửa CV không bịa đặt/không ghi đè bản gốc và thêm màn hình dashboard theo dõi. | Tách dữ liệu bản gốc và bản gợi ý; giữ rào CR (`05`); chỉ mở trong Tuần 8–10 nếu toàn đội nằm trong vùng tải `<= 85%`. |
| **`1.4.3`** | `[WBS 1.4.3]` | `20` | **`3.33`** | `11.11` | Gói tùy chọn `C01–C04`: phạm vi mở rộng rộng nhất, dễ phân tán nhân lực cuối kỳ và tiêu tốn token AI. | `Pair Work` `Tú + Kiều` trong Tuần 8–10; chỉ mở `C04` (thống kê JD không tốn AI) hoặc hoãn qua CR nếu có nguy cơ trễ `84` ngày. |
| **`1.5.2`** | `[WBS 1.5.2]` | `14` | **`2.33`** | `5.44` | Khối lượng chạy `48` test cases trên `22` CV × `70` JD và đánh giá chất lượng câu trả lời tư vấn AI. | Kiểm thử cuốn chiếu cuối mỗi Sprint; tự động hóa test API bằng `pytest` để dồn thời gian kiểm tra tư vấn AI. |
| **`HT-01`** | *Không tách Issue* | `12` | **`2.00`** | `4.00` | Điều phối liên tục 12 tuần (6 Sprint), kiểm soát rào CR trên quỹ `540.00h` và cập nhật tiến độ 6 thành viên. | Duy trì họp cố định `1.25h/tuần` và cập nhật bảng Kanban GitHub Project #10 theo từng Sprint 2 tuần. |
| **`HT-03`** | *Gắn `1.3.x`* | `14` | **`2.33`** | `5.44` | Ghép nối liên tầng React–FastAPI–PostgreSQL–AI API và xử lý xung đột Git trên nhánh `nhom06-66httt1`. | Áp dụng quy chuẩn nhánh/PR chặt chẽ từ `1.1.1`; tích hợp liên tục cuối mỗi Sprint thay vì dồn cuối kỳ. |
| **`HT-04`** | *Gắn `1.5.2`* | `20` | **`3.33`** | `11.11` | Phụ thuộc số lỗi thực tế phát sinh sau `48` test cases `1.5.2` (CORS, PDF scan/hỏng `M02`, timeout/fallback AI `M05`) và sửa tài liệu sau test. | Trích quỹ dự phòng `15%` (`62.65h`) nếu vượt `21.33h`; chia đôi bug Backend (`Tú/Nguyên`) và UI (`Thái`). |
| **`HT-05`** | *Gắn `1.5.4`* | `14` | **`2.33`** | `5.44` | Tổng hợp báo cáo NCKH đầy đủ (~35–40 trang), làm slide, quay video demo và tập dượt bảo vệ cuối kỳ. | Cuốn chiếu viết báo cáo từng chương ngay sau mỗi Sprint; chốt bản nháp báo cáo ở Tuần 10. |

---

## 6. Ước Lượng Phi Nhân Sự Và Dự Toán Ngân Sách *(Đồng bộ 12 tuần với tệp `01` và `03`)*

### 6.1. Bảng ước lượng phi nhân lực và chi phí *(đối chiếu mặt bằng thị trường IT Việt Nam)*
> **Ghi chú phương pháp định giá:** Đơn giá nhân công quy đổi **`60.000 VNĐ/giờ`** nằm đúng vùng lương Gross **Fresher IT tại Việt Nam (`45.000 – 80.000 VNĐ/giờ`, tương đương `8–14 triệu VNĐ/tháng ÷ 176h` theo báo cáo ITviec / TopDev)**. Đây là đơn giá quy đổi học thuật cho đồ án sinh viên nên chưa cộng các hệ số thương mại/nhà nước (chi phí chung `65%`, thu nhập chịu thuế tính trước `6%` theo Quyết định `671/QĐ-BTTTT`).

| Nhóm | Hạng mục | Số lượng | Đơn vị | Chi phí/đơn vị (VNĐ) | Tổng VNĐ *(Quy đổi)* | Thực chi sinh viên (VNĐ) | Phương án thay thế |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **`Compute`** | Máy tính cá nhân (`6` máy) & GPU Colab dự phòng | `10–20` | Giờ GPU | `0` *(Free)* | `0` | `0` | Kaggle Free / Chạy CPU máy cá nhân (`W04` không huấn luyện LLM) |
| **`Data`** | Bộ JD minh họa (`D03`, `60–80` JD) & CV mẫu ẩn danh (`20–25` tệp) | `<= 50` | MB | `0` *(Tự biên soạn / Công khai hợp lệ)* | `0` | `0` | Nguồn JD công khai hợp lệ khác hoặc bộ dữ liệu học thuật tự tạo |
| **`API`** | API LLM (`Gemini API` / `OpenAI API`) phục vụ `M05` & kiểm thử 12 tuần | `1M–2M` | Token | `0` *(Gemini Free)* – `350.000` *(OpenAI tối đa `14 USD`)* | `350.000` | `0 – 350.000` | **Gemini API Free Tier (`0 VNĐ`)** hoặc LLM mã nguồn mở / rule-based fallback có căn cứ |
| **`Tooling`** | Hosting demo (`Vercel / Render`) & Tên miền | `2–3` | Tháng | `0` *(Free Tier)* | `0` | `0` | GitHub Pages / Mô phỏng chạy cục bộ qua Docker/Localhost |
| **`Tooling`** | In ấn báo cáo / Văn phòng phẩm phục vụ bảo vệ | `1` | Bộ | `150.000` | `150.000` | `0 – 150.000` | Nộp bản PDF điện tử trên hệ thống học phần (`0 VNĐ`) |
| **`Human` *(giả định)*** | Nhân công quy đổi giả định (`26` WBS + `5` HT) | `417.67` | Giờ công | `60.000` | `25.060.200` | `0` | Quy đổi học thuật mức Fresher IT Việt Nam để thực hành lập dự toán CNTT |
| **Tổng cơ sở (Baseline)** | | | | | **`25.560.200`** | **`0 – 500.000`** | |
| **Dự phòng (`15%`)** | Contingency Reserve (`62.65` giờ + chi phí trực tiếp) | `15%` | Tỷ lệ | `15% × Baseline` | **`3.834.030`** | **`0 – 75.000`** | |
| **TỔNG DỰ TOÁN** | | | | | **`29.394.230`** | **`0 – 575.000`** | |

> **Phương án dự phòng chi phí khi hết Free Tier / Quota (12 tuần):** Tách riêng trong Kịch bản chính `2C`: API AI = **`402.500 VNĐ`** (`350.000` + `52.500` dự phòng) và In ấn = **`172.500 VNĐ`** (`150.000` + `22.500` dự phòng), tổng **`575.000 VNĐ`**. Chi tiết bảng 9 cột và các kịch bản `1`, `2A–2C`, `3–5` (khung `12` tuần) xem tại [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md) Mục `4.1`–`4.2`.

---

## 7. Checklist Tự Kiểm Tra Báo Cáo PERT (`P01–P10`)

| Mã | Trạng thái | Tiêu chí kiểm tra | Minh chứng đối chiếu trong tệp `02` |
| :---: | :---: | :--- | :--- |
| **`P01`** | `[x]` | Bao phủ 100% gói WBS Cấp 3 In-Scope (`1.1.1`–`1.5.4`), khớp 1-1 với GitHub Issues; không đưa Out-of-Scope (`W01–W04`) vào bảng. | Mục 2: đủ 26/26 gói `1.1.1`–`1.5.4` khớp `03_wbs_phan_ra_cong_viec.md` & `01_anh_xa_wbs_va_github_issues.md`; loại trừ `W01–W04` ở đầu tài liệu. |
| **`P02`** | `[x]` | Đã bao gồm đủ 6 nhóm công việc ẩn (họp & rủi ro, dữ liệu, tích hợp, kiểm thử/bug fixing & sửa tài liệu, báo cáo NCKH, slide & kịch bản bảo vệ). | Mục 1 & Mục 2: ánh xạ đủ 6 nhóm qua 5 dòng `HT-01`–`HT-05` (`87.00 giờ`). |
| **`P03`** | `[x]` | 100% dòng thỏa mãn $0 < O \le M \le P$; không gán máy móc `O = M - x%`, `P = M + x%` cho toàn bảng. | Mục 2: 31/31 dòng thỏa $0 < O \le M \le P$; `15/31` dòng kỹ thuật/tích hợp/sửa lỗi lệch phải ($E > M$), $\sum E = 417.67\text{h} > \sum M = 400.00\text{h}$. |
| **`P04`** | `[x]` | 100% dòng tính đúng công thức $E = (O + 4M + P)/6$, $\sigma = (P - O)/6$ và $V = \sigma^2$. | Mục 2: đủ cả 3 cột `E (h)`, `sigma`, `V` làm tròn 2 chữ số thập phân cho 31/31 dòng. |
| **`P05`** | `[x]` | 100% dòng có `Basis of Estimates` định lượng, kiểm chứng được. | Mục 2: cột cuối mọi dòng ghi rõ số màn hình, endpoint, bảng ERD, số lượng `70` JD / `22` CV, `48` test case, 12 buổi họp & xác nhận `@username`. |
| **`P06`** | `[x]` | Có bảng tổng hợp Bottom-Up theo từng Milestone (WBS Cấp 2) và cấp toàn dự án khớp số học. | Mục 3: tổng hợp 5 giai đoạn `1.1`–`1.5` + `HT` (`SUM O = 286`, `SUM M = 400`, `SUM P = 620`, `SUM E = 417.67h`) và đối chiếu ISBSG tại Mục 3.1. |
| **`P07`** | `[x]` | Tính đúng độ lệch chuẩn hợp nhất $\sigma_{\text{tổng}} = \sqrt{\sum V_i}$ (không cộng tuyến tính $\sigma_i$). | Mục 3: có cột `Tổng phương sai ∑Vᵢ` (`131.22`) và `σ_nhóm = √(∑Vᵢ)` cho từng Milestone (`1.73`–`7.20`) và toàn dự án (`11.46h`). |
| **`P08`** | `[x]` | Tách riêng dòng `Contingency Reserve` trong khoảng `10%–20%` và giải thích căn cứ chọn tỷ lệ. | Mục 3 & Mục 6.1: tách riêng dòng `15% = 62.65h` (`3.834.030 VNĐ`), giải thích căn cứ `~5.47 × σ_tổng` và giữ tổng kế hoạch dưới trần `540.00h`. |
| **`P09`** | `[x]` | Đánh dấu cảnh báo và đề xuất biện pháp giảm thiểu cho các gói có $\sigma$ lớn. | Mục 2 & Mục 5: gắn cờ `[!] Cao` và bảng phân tích/giảm thiểu chi tiết cho đủ 12 mục có $\sigma \ge 2.00\text{h}$ (`P - O >= 12h`). |
| **`P10`** | `[x]` | Giá trị `E` sau quy tròn khớp với trường `Estimate` trên GitHub Projects và bảng tải tại `03_danh_gia_va_can_bang_nguon_luc.md`. | Mục 1 & Mục 3: `417.67h` (`330.67h` WBS + `87.00h` HT) khớp 100% với bảng tải 12 tuần (`540.00h`) và bảng đồng bộ Project #10 tại `03_danh_gia_va_can_bang_nguon_luc.md`. |