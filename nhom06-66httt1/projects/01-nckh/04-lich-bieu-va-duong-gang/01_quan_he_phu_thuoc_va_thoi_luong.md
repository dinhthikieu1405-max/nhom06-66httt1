# 01 – QUAN HỆ PHỤ THUỘC VÀ THỜI LƯỢNG (TASK 04 – CAREERPATH AI)

## Thông tin nhóm & khai báo lịch biểu
| Hạng mục | Nội dung |
| :--- | :--- |
| **Tên nhóm / lớp** | Nhóm 6 (`nhom06-66httt1`) – Lớp `66HTTT1` (`CSE392`) |
| **Tên đề tài NCKH** | CareerPath AI – Trợ lý nghề nghiệp thông minh (STT 57) |
| **Kho Fork (URL)** | `https://github.com/dinhthikieu1405-max/Nhom6-66HTTT1` |
| **Nhánh làm bài** | `nhom06-66httt1` *(100% thao tác trên nhánh nhóm; không sửa `main` hoặc `README.md` gốc)* |
| **GitHub Project (URL)** | GitHub Projects `#10` (đồng bộ với `02-github-projects/`) |
| **Ngày bắt đầu dự án (Ngày 0)** | `05/10/2026` *(điều chỉnh theo lịch học kỳ thực tế của lớp)* |
| **Hạn chót mục tiêu (T_mục tiêu)** | `27/12/2026` *(Tổng số ngày lịch: `84` ngày — khung `12 tuần` / 6 Sprint × 2 tuần)* |

> **Lưu ý ràng buộc:** Giữ nguyên 100% gói công việc WBS Cấp 3 In-Scope đã chốt ở TH1–TH3 (không tự ý xóa gói việc hay thêm Out-of-Scope; mọi thay đổi phạm vi phải đi qua Change Request). Quy đổi thời lượng dùng quỹ giờ khả dụng thực tế (không chia cho `8h/ngày`).

---

## 0. Đối chiếu đầu vào bắt buộc từ TH1–TH3
| Tài liệu đầu vào | Vị trí đối chiếu trong kho Fork | Trạng thái | Ghi chú |
| :--- | :--- | :---: | :--- |
| Cây WBS 3 cấp (100% In-Scope) | `01-pham-vi-du-an/` (TH1) | Đã có | 26 gói WBS Cấp 3 (`1.1.1`–`1.5.4`) |
| GitHub Issues khớp 1–1 WBS Cấp 3 | GitHub Issues + Project (TH2) | Đã có | Đồng bộ mã WBS & phụ trách `R` |
| Bảng Available Hours & lịch tuần thi | `03-uoc-luong-nguon-luc/01_co_cau_va_nang_luc_nguon_luc.md` | Đã có | 6 TV × `85.50h` = `513.00h` (`7.13h/w/TV` sau `0.75`) |
| Bảng PERT đầy đủ `E`, `σ`, `V = σ²` | `03-uoc-luong-nguon-luc/02_bang_uoc_luong_pert_wbs.md` | Đã có | Cơ sở `417.67h` (gồm `HT-01`–`HT-05`), dự phòng `15%` |
| Bảng phân công sau cân bằng tải | `03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md` | Đã có | Có Pair Work & Backup 6/6 |

---

## 1. Quy ước lịch làm việc & lịch tuần thi (Bước 1.1)
- **Công thức quy đổi:** $D_{\text{tuần}} = \frac{E}{\sum(\text{Giờ khả dụng/tuần của nhóm phụ trách trực tiếp})}$; $D = \lceil D_{\text{tuần}} \times 7 \rceil$ (làm tròn lên số nguyên ngày lịch).
- **Quỹ giờ chuẩn:** `7.13 h/tuần/TV` (`9.5 × 0.75`); khi ghép cặp `Pair Work` trực tiếp trên gói dùng `14.25 h/tuần`.

| Giai đoạn / Tuần | Khoảng thời gian | Trạng thái | Quỹ giờ khả dụng TB/tuần/TV | Hệ số giãn `D` | Ghi chú tác động |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Tuần 1 – Tuần 4** | `05/10 – 01/11/2026` | Bình thường | `7.13 h/tuần` | `1.00x` | Khởi tạo, WBS/RACI, khảo sát & pháp lý |
| **Tuần 5 – Tuần 6** | `02/11 – 15/11/2026` | Tuần thi giữa kỳ | `4.50 h/tuần` | `1.58x` *(tính theo quỹ `4.50h/w`)* | Giảm công suất, ưu tiên gói ít phụ thuộc |
| **Tuần 7 – Tuần 10** | `16/11 – 13/12/2026` | Bình thường | `7.13 h/tuần` | `1.00x` | Xây dựng MVP `M01–M06`, tích hợp & CR |
| **Tuần 11 – Tuần 12** | `14/12 – 27/12/2026` | Tuần thi / Bảo vệ | `4.50 h/tuần` | `1.58x` *(tính theo quỹ `4.50h/w`)* | Kiểm thử E2E, triển khai demo & nghiệm thu |

---

## 2. Quy đổi Effort (E) → Duration (D) cho 100% gói WBS Cấp 3 (Bước 1.3)

| Mã WBS | Issue # | Tên gói công việc | Phụ trách (R) | Effort E (h) | Quỹ giờ/tuần (h/w) | Trùng thi? | D_tuần | D (ngày) |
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
| `1.3.2` | `#12` | Xây dựng FastAPI core & Auth/Session (`M02`) | `@Ralph6726` | `15.00` | `7.13` | Không | `2.11` | `15` |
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

*(Ghi chú kiểm tra Bước 1: các gói `1.5.1`–`1.5.4` đã tính lại `D_tuần` theo đúng quỹ `4.50 h/w` của tuần thi/bảo vệ để khớp 100% với cột `Quỹ giờ/tuần`.)*

---

## 3. Bảng quan hệ phụ thuộc kỹ thuật PDM (Bước 2.2)

| Mã WBS | Tên gói công việc | Tiền nhiệm (Predecessors) | Loại | Lead / Lag | Lý do phụ thuộc kỹ thuật |
| :--- | :--- | :--- | :---: | :---: | :--- |
| `1.1.1` | Chốt đề cương & Scope Baseline | — (Khởi đầu) | — | `0` | Gói mở đầu dự án |
| `1.1.2` | Thiết lập Repo, GitHub Projects & CI/CD cơ bản | `1.1.1` | `FS` | `0` | Có phạm vi mới dựng repo & chuẩn nhánh |
| `1.1.3` | Phân công RACI, RBS & chuẩn hóa quy trình | `1.1.1` | `FS` | `0` | Chốt vai trò sau khi chốt phạm vi |
| `1.1.4` | Khảo sát nhu cầu sinh viên & tiêu chí đánh giá | `1.1.1` | `FS` | `0` | Khảo sát bám theo khung đề tài |
| `1.1.5` | Rà soát pháp lý dữ liệu & bảo mật (`R01`, `R03`) | `1.1.3`, `1.1.4` | `FS` | `0` | Rà soát pháp lý trước khi thu thập mẫu |
| `1.2.1` | Đặc tả SRS & kiến trúc hệ thống CareerPath AI | `1.1.2`, `1.1.5` | `FS` | `0` | Đặc tả SRS dựa trên phạm vi & ràng buộc |
| `1.2.2` | Thiết kế UI/UX & wireframe 7 màn hình | `1.1.4` | `SS` | `+2d` | Wireframe chạy song song sau khi có khảo sát 2 ngày |
| `1.2.3` | Thiết kế ERD & script khởi tạo PostgreSQL 15 | `1.2.1` | `FS` | `0` | ERD phụ thuộc thực thể trong SRS |
| `1.2.4` | Chuẩn bị bộ mẫu JD (70) & CV ẩn danh (22 + lỗi) | `1.1.5` | `FS` | `0` | Chuẩn hóa JD/CV sau khi duyệt pháp lý |
| `1.2.5` | Đặc tả API Contract & prompt grounding schema | `1.2.1`, `1.2.3` | `FS` | `0` | Chốt API/Prompt sau khi có SRS & ERD |
| `1.3.1` | Module trích xuất & chuẩn hóa CV (`M01`) | `1.2.4`, `1.2.5` | `FS` | `0` | Cần mẫu CV & schema trích xuất |
| `1.3.2` | Xây dựng FastAPI core & Auth/Session (`M02`) | `1.2.3`, `1.2.5` | `FS` | `0` | Backend cần DB & API Contract |
| `1.3.3` | Quản lý hồ sơ & kho JD chuẩn hóa (`M03`) | `1.2.3`, `1.2.4` | `FS` | `0` | Kho JD cần bảng DB & dữ liệu chuẩn hóa |
| `1.3.4` | Thuật toán đối chiếu CV–JD & Skill Gap (`M04`) | `1.3.1`, `1.3.3` | `FS` | `0` | Đối chiếu cần đầu ra CV & JD |
| `1.3.5` | Tích hợp LLM API & tư vấn có căn cứ (`M05`) | `1.3.2`, `1.3.4` | `FS` | `0` | AI grounding cần API core & kết quả đối chiếu |
| `1.3.6` | Xây dựng Frontend React 7 màn hình | `1.2.2`, `1.2.5` | `SS` | `+1d` | Dựng UI React sau khi chốt contract 1 ngày |
| `1.3.7` | Tích hợp API Frontend–Backend & state | `1.3.2`, `1.3.6` | `FS` | `0` | Nối API cần cả Backend & UI sẵn sàng |
| `1.3.8` | Cơ chế fallback (rule-based / local demo) | `1.3.5` | `FS` | `0` | Fallback làm sau luồng LLM chính |
| `1.3.9` | Rà soát bảo mật cơ bản & xử lý lỗi (`M06`) | `1.3.7`, `1.3.8` | `FS` | `0` | Rà soát bảo mật & lỗi sau khi nối đủ luồng |
| `1.4.1` | Tùy chọn CR-01: Gợi ý lộ trình học tập | `1.3.5` | `FS` | `0` | CR-01 dựa trên lõi tư vấn |
| `1.4.2` | Tùy chọn CR-02: Xuất báo cáo PDF/DOCX | `1.3.7` | `FS` | `0` | CR-02 xuất dữ liệu sau khi có luồng chính |
| `1.4.3` | Tùy chọn CR-03: So sánh đa JD | `1.3.4` | `FS` | `0` | CR-03 mở rộng từ bộ đối chiếu |
| `1.4.4` | Tùy chọn CR-04: Tinh chỉnh giao diện tối | `1.3.6` | `FS` | `0` | CR-04 tinh chỉnh sau khi có UI nền |
| `1.5.1` | Kiểm thử tích hợp & E2E toàn luồng | `1.3.9`, `1.4.1`, `1.4.2`, `1.4.3`, `1.4.4` | `FS` | `0` | E2E sau khi khóa MVP & các CR duyệt |
| `1.5.2` | Triển khai demo (Vercel/Render + Docker) | `1.5.1` | `FF` | `0` | Hoàn tất triển khai cùng lúc chốt E2E |
| `1.5.3` | Hoàn thiện báo cáo NCKH, slide & video | `1.5.1` | `SS` | `+2d` | Làm báo cáo/slide song song sau khi có kết quả test |
| `1.5.4` | Nghiệm thu nội bộ & bàn giao kho mã | `1.5.2`, `1.5.3` | `FS` | `0` | Nghiệm thu & bàn giao cuối cùng |

---

## 4. Kiểm tra tính hợp lệ của mạng công việc (DAG – Bước 2.3)
- [x] **Không tồn tại vòng lặp (Cycle):** Mạng đi một chiều từ `1.1.x` → `1.2.x` → `1.3.x` → `1.4.x` → `1.5.x`.
- [x] **Không tồn tại nút mồ côi:** `1.1.1` là nút khởi đầu, `1.5.4` là nút kết thúc; các gói trung gian đều có đủ tiền nhiệm và kế tiếp.
- [x] **Giải trình SS/FF & Lead/Lag:** Đã ghi rõ cơ sở kỹ thuật cho `1.2.2` (`SS +2d`), `1.3.6` (`SS +1d`), `1.5.2` (`FF 0d`) và `1.5.3` (`SS +2d`).

> **Xác nhận phần BA & PDM (`@phuonglinn`):** [ ] Đã rà soát `1.1.4`, `1.2.1`, `1.4.1`, `1.5.4` & DAG | Commit `[task04]`: `________` | Ngày: `____/____/2026`