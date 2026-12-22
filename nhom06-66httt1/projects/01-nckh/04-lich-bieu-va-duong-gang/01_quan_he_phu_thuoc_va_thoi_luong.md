# 01 – QUAN HỆ PHỤ THUỘC VÀ THỜI LƯỢNG (TASK 04 – CAREERPATH AI)

## Thông tin nhóm & khai báo lịch biểu

| Thông tin nhóm | Nội dung |
| :--- | :--- |
| **Tên nhóm / lớp** | Nhóm 6 (`nhom06-66httt1`) – Lớp `66HTTT1` (`CSE392`) |
| **Tên đề tài NCKH** | CareerPath AI – Trợ lý nghề nghiệp thông minh (STT 57) |
| **Kho Fork (URL)** | `https://github.com/dinhthikieu1405-max/Nhom6-66HTTT1` |
| **Nhánh làm bài** | `nhom06-66httt1` *(100% thao tác trên nhánh nhóm; không sửa `main` hoặc `README.md` gốc)* |
| **GitHub Project (URL)** | `https://github.com/users/dinhthikieu1405-max/projects/10` (Project `#10`) |
| **Ngày bắt đầu dự án (Ngày 0)** | `05/10/2026` |
| **Hạn chót mục tiêu (`T_mục tiêu`)** | `27/12/2026` *(Tổng số ngày lịch: `84` ngày — khung `12 tuần` / 6 Sprint × 2 tuần)* |

> **Lưu ý bắt buộc trước khi thực hiện:**
> - Thực hiện 100% thao tác trên nhánh nhóm (`nhom06-66httt1`); không làm việc hoặc commit lên nhánh `main`; không sửa `README.md` gốc.
> - Giữ nguyên 100% gói công việc WBS Cấp 3 In-Scope đã chốt ở TH1–TH3 (`1.1.1`–`1.5.4`); không tự ý xóa gói việc hay đưa hạng mục Out-of-Scope (`W01–W04`) vào lịch biểu (mọi thay đổi phạm vi phải đi qua Change Request).
> - Quy đổi thời lượng dùng quỹ giờ khả dụng thực tế của sinh viên (`7.13 h/tuần`, tuần thi `4.50 h/tuần`, ghép cặp `14.25 h/tuần`), **không** lấy Effort `E` chia cho `8 giờ/ngày` như nhân sự toàn thời gian.

---

## Bước 0 — Chuẩn bị nhánh làm việc và đối chiếu đầu vào

### 0.1. Đồng bộ kho làm việc

```powershell
git checkout nhom06-66httt1
git pull origin nhom06-66httt1
git status
```

- [x] Đã xác nhận đang đứng đúng trên nhánh `nhom06-66httt1`, không có thay đổi chưa commit từ Task 03.
- [x] GitHub Project `#10` của nhóm đang ở trạng thái Public và bật sẵn chế độ xem `Roadmap`.

### 0.2. Bảng kiểm tra đầu vào bắt buộc từ TH1–TH3

| Tài liệu đầu vào | Vị trí đối chiếu trong kho Fork | Đã có? (`x`) | Ghi chú / Đối chiếu thực tế |
| :--- | :--- | :---: | :--- |
| Cây WBS 3 cấp (100% In-Scope) | `01-pham-vi-du-an/` (TH1) | `[x]` | 100% gói WBS Cấp 3 In-Scope (`1.1.1`–`1.5.4`), loại trừ `W01–W04` |
| GitHub Issues khớp 1–1 WBS Cấp 3 | `02-github-projects/` + Project `#10` (TH2) | `[x]` | Đồng bộ 27 Issues (`#1`–`#27`), mã WBS & phụ trách `R` |
| Bảng Available Hours & lịch tuần thi | `03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md` | `[x]` | 6 TV × `85.50h` = `513.00h` (`7.13 h/w/TV` sau `Focus Factor 0.75`) |
| Bảng PERT đầy đủ `E`, `σ`, `V = σ²` | `03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md` | `[x]` | Cơ sở `417.67h` (gồm `HT-01`–`HT-05`), dự phòng `15%` (`62.65h`) |
| Bảng phân công sau cân bằng tải | `03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md` | `[x]` | Có `Pair Work` (`14.25 h/w`) & Backup chéo 6/6 thành viên |

### 0.3. Khởi tạo thư mục nộp bài

```text
nhom06-66httt1/projects/01-nckh/04-lich-bieu-va-duong-gang/
├── 01_quan_he_phu_thuoc_va_thoi_luong.md
├── 02_mang_cong_viec_va_duong_gang_cpm.md
├── 03_bieu_do_gantt_va_toi_uu_tien_do.md
├── 04_checklist_kiem_tra_lich_bieu.md
└── images/
    └── roadmap_baseline.png
```

---

## Bước 1 — Thiết lập quy ước lịch và quy đổi Effort → Duration

### 1.1. Khai báo khung lịch dự án và các tuần thi / tuần bận

- **Công thức quy đổi chuẩn:**
  $$D_{\text{tuần}} = \frac{E_i}{\sum(\text{Giờ khả dụng/tuần của các thành viên trực tiếp làm gói})}, \qquad D_i = \lceil D_{\text{tuần}} \times 7 \rceil \text{ (ngày lịch)}$$
- **Quỹ giờ chuẩn:** `7.13 h/tuần/TV` (`9.50h thô/tuần × Focus Factor 0.75`); khi ghép cặp `Pair Work` 2 thành viên trực tiếp trên gói dùng `14.25 h/tuần`; giai đoạn tuần thi/bảo vệ giảm còn `4.50 h/tuần/TV` (`9.00 h/tuần` nếu `Pair Work` trong tuần thi).

| Giai đoạn / Tuần | Khoảng thời gian | Trạng thái | Quỹ giờ khả dụng TB/tuần/TV | Hệ số giãn `D` | Ghi chú tác động |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Tuần 1 – Tuần 4** | `05/10/2026 – 01/11/2026` | Bình thường | `7.13 h/tuần` | `1.00x` | Khởi tạo, WBS/RACI, khảo sát & pháp lý (`1.1.x`) |
| **Tuần 5 – Tuần 6** | `02/11/2026 – 15/11/2026` | Tuần thi giữa kỳ | `4.50 h/tuần` | `1.58x` *(tính theo quỹ `4.50 h/w`)* | Giảm công suất, giãn `D` ở nhóm thiết kế & chuẩn bị dữ liệu (`1.2.x`) |
| **Tuần 7 – Tuần 10** | `16/11/2026 – 13/12/2026` | Bình thường | `7.13 h/tuần` | `1.00x` | Xây dựng MVP `M01–M06`, tích hợp & các gói `CR` (`1.3.x`–`1.4.x`) |
| **Tuần 11 – Tuần 12** | `14/12/2026 – 27/12/2026` | Tuần thi / Bảo vệ | `4.50 h/tuần` | `1.58x` *(tính theo quỹ `4.50 h/w`)* | Kiểm thử E2E, triển khai demo, báo cáo & nghiệm thu (`1.5.x`) |

### 1.2. Ví dụ mẫu quy đổi chuẩn (gói `1.2.1` và gói kỹ thuật `1.3.4`)

| Thông số gói WBS | Giá trị mẫu (`1.2.1` – Tuần thi) | Giá trị mẫu (`1.3.4` – Pair Work) | Cách tính đúng *(theo năng lực sinh viên)* |
| :--- | :---: | :---: | :--- |
| **Effort kỳ vọng (`E`) từ TH3** | `12.00` giờ công | `18.00` giờ công | Kế thừa trực tiếp từ bảng PERT ở TH3 |
| **Quỹ giờ khả dụng TV phụ trách** | `4.50` giờ/tuần | `14.25` giờ/tuần | `1.2.1` rơi vào Tuần thi giữa kỳ (`4.50 h/w`); `1.3.4` chạy `Pair Work` 2 TV (`7.13 × 2 = 14.25 h/w`) |
| **Thời lượng theo tuần (`D_tuần`)** | `2.67` tuần | `1.26` tuần | `12.00 / 4.50 = 2.67` tuần; `18.00 / 14.25 = 1.26` tuần |
| **Thời lượng ngày lịch (`D`)** | **`19` ngày lịch** | **`9` ngày lịch** | `⌈2.67 × 7⌉ = ⌈18.67⌉ = 19` ngày; `⌈1.26 × 7⌉ = ⌈8.84⌉ = 9` ngày (**KHÔNG** chia cho `8h/ngày`) |

### 1.3. Phiếu quy đổi Effort (`E`) → Duration (`D`) cho 100% gói WBS Cấp 3

| Mã WBS | Issue # | Tên gói công việc | Phụ trách (`R`) | Effort `E` (h) | Quỹ giờ/tuần (`h/w`) | Trùng thi? | `D_tuần` | `D` (ngày) |
| :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `1.1.1` | `#1` | Chốt đề cương & Scope Baseline | `@dinhthikieu1405-max` | `8.00` | `7.13` | Không | `1.12` | `8` |
| `1.1.2` | `#2` | Thiết lập Repo, GitHub Projects & CI/CD cơ bản | `@nho-nguyen11` | `10.50` | `7.13` | Không | `1.47` | `11` |
| `1.1.3` | `#3` | Phân công RACI, RBS & chuẩn hóa quy trình | `@dinhthikieu1405-max` | `7.50` | `7.13` | Không | `1.05` | `8` |
| `1.1.4` | `#4` | Khảo sát nhu cầu sinh viên & tiêu chí đánh giá | `@phuonglinn` | `9.00` | `7.13` | Không | `1.26` | `9` |
| `1.1.5` | `#5` | Rà soát pháp lý dữ liệu & bảo mật (`R01`, `R03`) | `@hanguyen58` | `9.33` | `7.13` | Không | `1.31` | `10` |
| `1.2.1` | `#6` | Đặc tả SRS & kiến trúc hệ thống CareerPath AI | `@phuonglinn` | `12.00` | `4.50` | Có (T5–6) | `2.67` | `19` |
| `1.2.2` | `#7` | Thiết kế UI/UX & wireframe 7 màn hình | `@hanguyen58` | `11.50` | `4.50` | Có (T5–6) | `2.56` | `18` |
| `1.2.3` | `#8` | Thiết kế ERD & script khởi tạo PostgreSQL 15 | `@Ralph6726` | `10.00` | `4.50` | Có (T5–6) | `2.22` | `16` |
| `1.2.4` | `#9` | Chuẩn bị bộ mẫu JD (70) & CV ẩn danh (22 + lỗi) | `@hanguyen58` | `12.00` | `4.50` | Có (T5–6) | `2.67` | `19` |
| `1.2.5` | `#10` | Đặc tả API Contract & prompt grounding schema | `@Ralph6726` | `7.83` | `4.50` | Có (T5–6) | `1.74` | `13` |
| `1.3.1` | `#11` | Module trích xuất & chuẩn hóa CV (`M01`) | `@Ralph6726` | `16.50` | `14.25` *(pair)* | Không | `1.16` | `9` |
| `1.3.2` | `#12` | Xây dựng FastAPI core & Auth/Session (`M02`) | `@Ralph6726` | `15.00` | `7.13` | Không | `2.10` | `15` |
| `1.3.3` | `#13` | Quản lý hồ sơ & kho JD chuẩn hóa (`M03`) | `@nho-nguyen11` | `13.50` | `7.13` | Không | `1.89` | `14` |
| `1.3.4` | `#14` | Thuật toán đối chiếu CV–JD & Skill Gap (`M04`) | `@Ralph6726` | `18.00` | `14.25` *(pair)* | Không | `1.26` | `9` |
| `1.3.5` | `#15` | Tích hợp LLM API & tư vấn có căn cứ (`M05`) | `@nho-nguyen11` | `17.50` | `14.25` *(pair)* | Không | `1.23` | `9` |
| `1.3.6` | `#16` | Xây dựng Frontend React 7 màn hình | `@truongquocthai-tlu` | `20.00` | `14.25` *(pair)* | Không | `1.40` | `10` |
| `1.3.7` | `#17` | Tích hợp API Frontend–Backend & state | `@truongquocthai-tlu` | `14.00` | `7.13` | Không | `1.96` | `14` |
| `1.3.8` | `#18` | Cơ chế fallback (rule-based / local demo) | `@nho-nguyen11` | `10.50` | `7.13` | Không | `1.47` | `11` |
| `1.3.9` | `#19` | Rà soát bảo mật cơ bản & xử lý lỗi (`M06`) | `@hanguyen58` | `12.33` | `7.13` | Không | `1.73` | `13` |
| `1.4.1` | `#20` | Tùy chọn CR-01: Gợi ý lộ trình học tập | `@phuonglinn` | `14.00` | `7.13` | Không | `1.96` | `14` |
| `1.4.2` | `#21` | Tùy chọn CR-02: Xuất báo cáo PDF/DOCX | `@nho-nguyen11` | `13.00` | `7.13` | Không | `1.82` | `13` |
| `1.4.3` | `#22` | Tùy chọn CR-03: So sánh đa JD | `@dinhthikieu1405-max` | `11.50` | `7.13` | Không | `1.61` | `12` |
| `1.4.4` | `#23` | Tùy chọn CR-04: Tinh chỉnh giao diện tối | `@truongquocthai-tlu` | `11.50` | `7.13` | Không | `1.61` | `12` |
| `1.5.1` | `#24` | Kiểm thử tích hợp & E2E toàn luồng | `@hanguyen58` | `13.50` | `9.00` *(pair/thi)* | Có (T11–12) | `1.50` | `11` |
| `1.5.2` | `#25` | Triển khai demo (Vercel/Render + Docker) | `@Ralph6726` | `10.50` | `4.50` | Có (T11–12) | `2.33` | `17` |
| `1.5.3` | `#26` | Hoàn thiện báo cáo NCKH, slide & video | `@dinhthikieu1405-max` | `12.00` | `4.50` | Có (T11–12) | `2.67` | `19` |
| `1.5.4` | `#27` | Nghiệm thu nội bộ & bàn giao kho mã | `@phuonglinn` | `9.67` | `4.50` | Có (T11–12) | `2.15` | `16` |

> **Điểm kiểm tra Bước 1:** Kiểm tra ngẫu nhiên 3 gói kỹ thuật lõi `1.3.1` (`E = 16.50h → D = 9` ngày), `1.3.4` (`E = 18.00h → D = 9` ngày) và `1.3.6` (`E = 20.00h → D = 10` ngày) đều quy đổi đúng theo quỹ giờ khả dụng `14.25 h/tuần` (`Pair Work`), không mắc lỗi chia `8h/ngày`; nhóm `1.5.1`–`1.5.4` đã tính đúng theo quỹ tuần thi (`4.50 h/w` và `9.00 h/w` pair/thi).

---

## Bước 2 — Thiết lập quan hệ phụ thuộc PDM và kiểm tra DAG

### 2.1. Tham chiếu nhanh 4 loại quan hệ PDM và Lead/Lag

| Ký hiệu | Tên gọi | Ý nghĩa logic | Ví dụ thực tế trong dự án CareerPath AI |
| :---: | :--- | :--- | :--- |
| **`FS`** | Finish-to-Start | Gói B chỉ bắt đầu sau khi gói A kết thúc | Chốt ERD `1.2.3` (`A`) → Xây dựng FastAPI/Auth `1.3.2` (`B`) |
| **`SS`** | Start-to-Start | Gói B bắt đầu sau khi gói A đã bắt đầu | Khảo sát `1.1.4` (`A`) chạy 2 ngày → Bắt đầu Wireframe `1.2.2` (`B`) |
| **`FF`** | Finish-to-Finish | Gói B kết thúc sau hoặc cùng lúc gói A kết thúc | Kiểm thử E2E `1.5.1` (`A`) ↔ Hoàn tất triển khai demo `1.5.2` (`B`) |
| **`SF`** | Start-to-Finish | Gói B kết thúc khi gói A bắt đầu *(hiếm dùng)* | Dừng hệ thống cũ (`B`) khi hệ thống mới vận hành (`A`) |
| **`Lead / Lag`** | Sớm (`-`) / Trễ (`+`) | Chồng lấn hoặc chờ trễ giữa 2 gói phụ thuộc | `SS +2d`: `1.5.3` viết báo cáo/slide sau khi `1.5.1` chạy kiểm thử `2` ngày |

### 2.2. Phiếu lập bảng phụ thuộc kỹ thuật PDM

| Mã WBS | Tên gói công việc | Tiền nhiệm (`Predecessors`) | Loại (`FS/SS/FF/SF`) | Lead / Lag | Lý do phụ thuộc kỹ thuật |
| :--- | :--- | :--- | :---: | :---: | :--- |
| `1.1.1` | Chốt đề cương & Scope Baseline | — *(Khởi đầu)* | — | `0` | Gói mở đầu dự án |
| `1.1.2` | Thiết lập Repo, GitHub Projects & CI/CD cơ bản | `1.1.1` | `FS` | `0` | Có phạm vi mới dựng repo, Project `#10` & chuẩn nhánh |
| `1.1.3` | Phân công RACI, RBS & chuẩn hóa quy trình | `1.1.1` | `FS` | `0` | Chốt vai trò sau khi chốt phạm vi |
| `1.1.4` | Khảo sát nhu cầu sinh viên & tiêu chí đánh giá | `1.1.1` | `FS` | `0` | Khảo sát bám theo khung đề tài đã duyệt |
| `1.1.5` | Rà soát pháp lý dữ liệu & bảo mật (`R01`, `R03`) | `1.1.3`, `1.1.4` | `FS` | `0` | Rà soát pháp lý & phân quyền trước khi thu thập mẫu |
| `1.2.1` | Đặc tả SRS & kiến trúc hệ thống CareerPath AI | `1.1.2`, `1.1.5` | `FS` | `0` | Đặc tả SRS dựa trên hạ tầng repo, phạm vi & ràng buộc pháp lý |
| `1.2.2` | Thiết kế UI/UX & wireframe 7 màn hình | `1.1.4` | `SS` | `+2d` | Wireframe chạy song song sau khi có kết quả khảo sát bước đầu `2` ngày |
| `1.2.3` | Thiết kế ERD & script khởi tạo PostgreSQL 15 | `1.2.1` | `FS` | `0` | ERD phụ thuộc mô hình thực thể trong SRS |
| `1.2.4` | Chuẩn bị bộ mẫu JD (70) & CV ẩn danh (22 + lỗi) | `1.1.5` | `FS` | `0` | Thu thập & chuẩn hóa JD/CV sau khi duyệt điều kiện pháp lý (`R01`, `R03`) |
| `1.2.5` | Đặc tả API Contract & prompt grounding schema | `1.2.1`, `1.2.3` | `FS` | `0` | Chốt API Contract & schema JSON sau khi có SRS & ERD |
| `1.3.1` | Module trích xuất & chuẩn hóa CV (`M01`) | `1.2.4`, `1.2.5` | `FS` | `0` | Cần bộ mẫu CV và schema trích xuất JSON |
| `1.3.2` | Xây dựng FastAPI core & Auth/Session (`M02`) | `1.2.3`, `1.2.5` | `FS` | `0` | Backend cần CSDL PostgreSQL & API Contract |
| `1.3.3` | Quản lý hồ sơ & kho JD chuẩn hóa (`M03`) | `1.2.3`, `1.2.4` | `FS` | `0` | Kho JD cần bảng DB và bộ `70` JD chuẩn hóa |
| `1.3.4` | Thuật toán đối chiếu CV–JD & Skill Gap (`M04`) | `1.3.1`, `1.3.3` | `FS` | `0` | Đối chiếu cần đầu ra text CV chuẩn hóa (`M01`) & kho JD (`M03`) |
| `1.3.5` | Tích hợp LLM API & tư vấn có căn cứ (`M05`) | `1.3.2`, `1.3.4` | `FS` | `0` | AI grounding cần FastAPI core & kết quả đối chiếu CV–JD |
| `1.3.6` | Xây dựng Frontend React 7 màn hình | `1.2.2`, `1.2.5` | `SS` | `+1d` | Dựng giao diện React song song sau khi chốt UI/UX & API Contract `1` ngày |
| `1.3.7` | Tích hợp API Frontend–Backend & state | `1.3.2`, `1.3.6` | `FS` | `0` | Nối API cần cả FastAPI core và 7 màn hình React sẵn sàng |
| `1.3.8` | Cơ chế fallback (rule-based / local demo) | `1.3.5` | `FS` | `0` | Fallback xử lý lỗi hạn mức làm sau luồng LLM chính (`M05`) |
| `1.3.9` | Rà soát bảo mật cơ bản & xử lý lỗi (`M06`) | `1.3.7`, `1.3.8` | `FS` | `0` | Rà soát bảo mật, quyền xóa CV & lỗi sau khi nối đủ luồng |
| `1.4.1` | Tùy chọn CR-01: Gợi ý lộ trình học tập | `1.3.5` | `FS` | `0` | `CR-01` mở rộng từ lõi tư vấn AI (`M05`) khi có CR duyệt |
| `1.4.2` | Tùy chọn CR-02: Xuất báo cáo PDF/DOCX | `1.3.7` | `FS` | `0` | `CR-02` xuất dữ liệu sau khi luồng API FE–BE ổn định |
| `1.4.3` | Tùy chọn CR-03: So sánh đa JD | `1.3.4` | `FS` | `0` | `CR-03` mở rộng từ thuật toán đối chiếu (`M04`) |
| `1.4.4` | Tùy chọn CR-04: Tinh chỉnh giao diện tối | `1.3.6` | `FS` | `0` | `CR-04` tinh chỉnh theme sau khi hoàn tất 7 màn hình React |
| `1.5.1` | Kiểm thử tích hợp & E2E toàn luồng | `1.3.9`, `1.4.1`, `1.4.2`, `1.4.3`, `1.4.4` | `FS` | `0` | Kiểm thử E2E sau khi khóa MVP (`M01–M06`) & các CR được duyệt |
| `1.5.2` | Triển khai demo (Vercel/Render + Docker) | `1.5.1` | `FF` | `0` | Hoàn tất cấu hình môi trường demo đồng thời với chốt kiểm thử E2E |
| `1.5.3` | Hoàn thiện báo cáo NCKH, slide & video | `1.5.1` | `SS` | `+2d` | Cập nhật số liệu thực nghiệm, slide & video demo sau khi chạy E2E `2` ngày |
| `1.5.4` | Nghiệm thu nội bộ & bàn giao kho mã | `1.5.2`, `1.5.3` | `FS` | `0` | Nghiệm thu tổng thể và chốt hồ sơ bàn giao cuối cùng |

### 2.3. Kiểm tra tính hợp lệ của mạng công việc (`DAG`)

- [x] **Không tồn tại vòng lặp (`Cycle`):** Mạng đi một chiều từ `1.1.x` → `1.2.x` → `1.3.x` → `1.4.x` → `1.5.x`, không có chuỗi phụ thuộc khép kín.
- [x] **Không tồn tại nút mồ côi:** Mọi gói (trừ gói khởi đầu `1.1.1`) đều có ít nhất 1 `Predecessor`; mọi gói (trừ gói kết thúc `1.5.4`) đều có ít nhất 1 `Successor`.
- [x] **Giải trình đầy đủ `SS/FF` & `Lead/Lag`:** Đã nêu rõ căn cứ kỹ thuật cho `1.2.2` (`SS +2d`), `1.3.6` (`SS +1d`), `1.5.2` (`FF 0d`) và `1.5.3` (`SS +2d`).

> **Xác nhận (`@phuonglinn`):** `[ ]` Đã rà soát Mục 1.1, PDM các gói `1.1.4`, `1.2.1`, `1.4.1`, `1.5.4` và tính hợp lệ DAG | Commit `[task04]`: `______` | Ngày: `__/__/2026`
