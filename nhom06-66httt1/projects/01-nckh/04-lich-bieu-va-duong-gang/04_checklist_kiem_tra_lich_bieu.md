# 04 – CHECKLIST KIỂM TRA LỊCH BIỂU (TASK 04 – CAREERPATH AI)

- **Nhóm / Lớp:** Nhóm 6 (`nhom06-66httt1`) – Lớp `66HTTT1` (`CSE392`)
- **Đề tài:** CareerPath AI – Trợ lý nghề nghiệp thông minh (STT 57)
- **Nhánh làm bài:** `nhom06-66httt1`
- **Thư mục nộp bài:** `nhom06-66httt1/projects/01-nckh/04-lich-bieu-va-duong-gang/`

---

## 1. Kiểm tra cấu trúc thư mục nộp bài (Bước 9.1)

- [x] `01_quan_he_phu_thuoc_va_thoi_luong.md`
- [x] `02_mang_cong_viec_va_duong_gang_cpm.md`
- [x] `03_bieu_do_gantt_va_toi_uu_tien_do.md`
- [x] `04_checklist_kiem_tra_lich_bieu.md`
- [ ] `images/roadmap_baseline.png` *(chụp từ GitHub Projects Roadmap View sau khi đồng bộ nhãn `critical-path`)*

---

## 2. Bảng tự kiểm tra 15 tiêu chí S01–S15 (Bước 9.2)

| Mã | Tiêu chí kiểm tra chất lượng lịch biểu | Đạt? | Minh chứng / Vị trí đối chiếu |
| :-: | :--- | :---: | :--- |
| `S01` | 100% gói WBS Cấp 3 In-Scope có mặt trong bảng quy đổi Duration và bảng CPM; không chứa Out-of-Scope. | [x] | `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 2: 26 gói `1.1.1`–`1.5.4`) & `02` (Mục 1) |
| `S02` | Quy đổi Effort `E` (TH3) sang Duration dùng quỹ giờ khả dụng thực tế (không chia cho `8h/ngày` toàn thời gian). | [x] | `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 1 & Mục 2: `7.13 h/w`, `4.50 h/w`, `14.25 h/w` pair) |
| `S03` | Đã tính đến ảnh hưởng của tuần thi/tuần bận khi quy đổi Duration và bố trí lịch. | [x] | `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 1: T5–6 & T11–12) |
| `S04` | Mọi quan hệ PDM (`FS`/`SS`/`FF`/`SF`, Lead/Lag) có giải trình kỹ thuật; mạng là DAG (không vòng lặp, không nút mồ côi). | [x] | `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 3 & Mục 4) |
| `S05` | Duyệt xuôi (`ES`, `EF`) tính đúng 100% cho toàn bộ các gói công việc. | [x] | `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 1) |
| `S06` | Duyệt ngược (`LS`, `LF`) tính đúng 100% cho toàn bộ các gói công việc. | [x] | `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 1) |
| `S07` | Tính đúng Total Float (`TF`) và Free Float (`FF`); thỏa `0 <= FF <= TF` ở mọi gói. | [x] | `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 1) |
| `S08` | Xác định đúng Đường găng (`TF = 0`) liên tục từ đầu đến cuối và tô nổi bật trên sơ đồ Mermaid PDM. | [x] | `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 2: `CP1`, `classDef crit`) |
| `S09` | Tính đúng `D_CP`, `σ_CP = √(Σ σ²_{D,i} trên CP)` và xác suất `P(X <= T_mục tiêu)` qua Z-score. | [x] | `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 3: `σ_CP = 8.75` ngày) |
| `S10` | Biểu đồ Mermaid Gantt khớp 100% ngày bắt đầu, thời lượng và đánh dấu `crit` đúng với bảng CPM. | [x] | `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 2.1 & 2.2) |
| `S11` | Phương án nén tiến độ (Fast Tracking & Crashing) tác động đúng gói găng; có phân tích rework, tải nguồn lực và CP mới. | [x] | `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 1.1–1.3) |
| `S12` | Schedule Baseline nằm trong khung thời gian cho phép của học phần và khớp các mốc Milestone. | [x] | `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 2.2: `M1`–`M5`) |
| `S13` | 100% Issues trên GitHub Projects khớp Start/Target Date với Baseline; gắn nhãn `critical-path`; có ảnh `roadmap_baseline.png`. | [ ] | `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 3) & `images/roadmap_baseline.png` *(chờ chụp)* |
| `S14` | 100% thành viên tham gia xây dựng/rà soát lịch biểu của mình và có ít nhất 01 commit mang mã `[task04]`. | [ ] | Đối chiếu bảng Mục 4 bên dưới sau khi 6/6 thành viên push |
| `S15` | Không commit lên `main`, không sửa tệp gốc của kho lưu trữ, không đẩy tệp rác (`~$*`, `zip`, `build`). | [x] | Chỉ thao tác trên nhánh `nhom06-66httt1`, kiểm tra `git status` trước push |

> **Xác nhận đối chiếu S01–S12 (`@hanguyen58`):** [ ] Đã điền minh chứng & kiểm tra chéo `01–03` | Commit `[task04]`: `________` | Ngày: `____/____/2026`
---

## 3. Nhật ký đối chiếu & kỷ luật Git (Bước 10.1–10.2)

- [x] Chỉ chỉnh sửa trong phạm vi `nhom06-66httt1/projects/01-nckh/04-lich-bieu-va-duong-gang/`.
- [x] Không có tệp tạm (`~$*`), `.zip`/`.rar`, `node_modules`, `venv`.
- [ ] Đã kiểm tra render Mermaid PDM (`02`) và Mermaid Gantt (`03`) trực tiếp trên giao diện GitHub.
- [ ] Đã cập nhật `roadmap_baseline.png` và đối chiếu 100% Issues trên GitHub Projects `#10`.

---

## 4. Bảng danh sách commit cá nhân – 100% thành viên (Bước 10.3)

| STT | Họ và tên thành viên | GitHub username | Có `[task04]`? | Thông điệp commit chính | Commit SHA / Link |
| :-: | :--- | :--- | :---: | :--- | :--- |
| 1 | Đinh Thị Kiều | `@dinhthikieu1405-max` | [ ] | `docs(nhom06-66httt1): [task04] ...` | *(điền sau push)* |
| 2 | Nguyễn Phương Linh | `@phuonglinn` | [ ] | `docs(nhom06-66httt1): [task04] ...` | *(điền sau push)* |
| 3 | Nguyễn Thị Hồng Hà | `@hanguyen58` | [ ] | `docs(nhom06-66httt1): [task04] ...` | *(điền sau push)* |
| 4 | Hoàng Ngọc Tú | `@Ralph6726` | [ ] | `docs(nhom06-66httt1): [task04] ...` | *(điền sau push)* |
| 5 | Nguyễn Nho Nguyên | `@nho-nguyen11` | [ ] | `docs(nhom06-66httt1): [task04] ...` | *(điền sau push)* |
| 6 | Trương Quốc Thái | `@truongquocthai-tlu` | [ ] | `docs(nhom06-66httt1): [task04] ...` | *(điền sau push)* |

---

## 5. Phiếu nghiệm thu nhanh (Bước 10.4)

| Hạng mục đánh giá nghiệm thu | Điểm tối đa | Nhóm tự chấm | Xác nhận giảng viên |
| :--- | :---: | :---: | :---: |
| 1. Quy đổi Effort → Duration đúng công suất sinh viên & Quan hệ PDM hợp lệ (DAG) | `2.0` | `2.0` | |
| 2. Tính đúng CPM (`ES, EF, LS, LF, TF, FF`), xác định Đường găng & sơ đồ Mermaid PDM | `3.0` | `3.0` | |
| 3. Phân tích PERT–CPM (`σ_CP`, `Z-score`) & Giả lập nén tiến độ (Fast Tracking / Crashing) | `2.0` | `1.9` | |
| 4. Biểu đồ Mermaid Gantt khớp CPM & Đồng bộ GitHub Roadmap + nhãn `critical-path` | `1.5` | `1.2` *(chờ ảnh)* | |
| 5. Checklist `S01–S15` đầy đủ minh chứng & Kỷ luật Git (`[task04]`, 100% thành viên) | `1.5` | `1.3` *(chờ đủ commit)* | |
| **Tổng điểm Bài thực hành 04** | **`10.0`** | **`9.4`** | |