# 04 – CHECKLIST KIỂM TRA LỊCH BIỂU (TASK 04 – CAREERPATH AI)

- **Nhóm / Lớp:** Nhóm 6 (`nhom06-66httt1`) – Lớp `66HTTT1` (`CSE392`)
- **Đề tài:** CareerPath AI – Trợ lý nghề nghiệp thông minh (STT 57)
- **Nhánh làm bài:** `nhom06-66httt1`
- **Thư mục nộp bài:** `nhom06-66httt1/projects/01-nckh/04-lich-bieu-va-duong-gang/`

---

## Bước 9 — Kiểm tra thư mục và 15 tiêu chí (`S01–S15`) *(Đồng bộ `12` tuần / `84` ngày, `90.00h/người`)*

### 9.1. Cấu trúc thư mục nộp bài
- [x] `01_quan_he_phu_thuoc_va_thoi_luong.md`, `02_mang_cong_viec_va_duong_gang_cpm.md`, `03_bieu_do_gantt_va_toi_uu_tien_do.md`, `04_checklist_kiem_tra_lich_bieu.md`
- [ ] `images/roadmap_baseline.png` *(đã có tệp ảnh hiện hữu nhưng **bắt buộc chụp lại** sau khi PM đồng bộ lịch `12` tuần mới lên Project `#10`)*

### 9.2. Bảng tự kiểm tra 15 tiêu chí (`S01–S15`)

| Mã | Tiêu chí kiểm tra chất lượng lịch biểu | Đạt? | Minh chứng / Vị trí đối chiếu |
| :-: | :--- | :---: | :--- |
| `S01` | 100% gói WBS Cấp 3 In-Scope (`26` gói `1.1.1`–`1.5.4`) + `5 HT` có mặt; loại trừ `W01–W04`. | `[x]` | `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 1.2–1.3: đủ 26 gói + 5 HT = `417.67h`). |
| `S02` | Quy đổi Effort `E` sang Duration dùng quỹ giờ hữu dụng thực tế (`7.50 h/w` solo / `15.00 h/w` Pair Work, không chia `8h/ngày`). | `[x]` | `01` (Mục 1.1–1.2: `10.0h × 0.75 = 7.50 h/w` → `90.00h/người`). |
| `S03` | Tính đến ảnh hưởng tuần thi (`W5–W6`, `W11–W12`: giảm còn `<= 5.50 h/w`). | `[x]` | `01` (Mục 1.1) & `03` (Mục 1: bảng tải 12 tuần `0/72` ô vượt trần). |
| `S04` | Quan hệ PDM (`FS`/`SS`/`FF`, Lead/Lag) có giải trình kỹ thuật; mạng là DAG. | `[x]` | `01` (Mục 2: kiểm chứng topo sort `26/26` đỉnh, `0` vòng lặp). |
| `S05`–`S08` | Tính đúng `ES, EF, LS, LF, TF, FF`, đường găng & sơ đồ Mermaid PDM. | `[x]` | `02` (Mục 1–2: CPM lý thuyết `63d`, `13` gói `TF = 0`, RCPSP `82d`). |
| `S09` | Đánh giá xác suất hoàn thành bằng Monte Carlo RCPSP (`N = 2.000`, `seed = 42`), kèm cảnh báo không tuyệt đối hóa `100%`. | `[x]` | `02` (Mục 3.2: `47.8%` đạt `<= 84d` khi giảm tải thi `5.50 h/w`; `99.1%` khi giữ đều `7.50 h/w`; đã cảnh báo rõ). |
| `S10` | Biểu đồ Mermaid Gantt khớp 100% lịch san tải RCPSP (`26` gói + mốc `N84`). | `[x]` | `03` (Mục 2.1–2.2: khớp `26/26` gói trong khung `05/10–28/12/2026`). |
| `S11` | Phân tích tải nguồn lực 12 tuần không có tuần-thành viên vượt `100%` trần tuần. | `[x]` | `03` (Mục 1: `0/72` ô vượt `7.50h` thường / `5.50h` thi; tổng khớp Task 03, Max–Min `18.83% <= 20%`). |
| `S12` | Schedule Baseline `84` ngày (`12` tuần) được PM phê duyệt chính thức. | `[ ]` | `03` (Mục 2.2: **chờ PM `@dinhthikieu1405-max` phê duyệt bản đồng bộ `12` tuần**). |
| `S13` | 26 Issues (`#2`–`#27`) trên Project `#10` đồng bộ theo lịch `12` tuần & chụp lại ảnh `images/roadmap_baseline.png`. | `[ ]` | `03` (Mục 3: đã khớp `100%` cờ `critical-path` trong tài liệu; **chờ PM đồng bộ Project `#10` và chụp lại ảnh mới**). |
| `S14` | 100% thành viên rà soát lại bản đồng bộ `12` tuần (`90.00h/người`) và có commit `[task04]`. | `[ ]` | Bảng theo dõi Bước 10 ghi nhận SHA vòng trước và **chờ 6/6 thành viên xác nhận lại bản `12` tuần**. |
| `S15` | Không commit lên `main`, không sửa tệp gốc, không đẩy tệp rác. | `[x]` | Cần chạy `git status` & `git diff --check` trước khi push *(PM kiểm tra sau cùng)*. |

> **Xác nhận (`@hanguyen58`):** `[ ]` Chờ rà soát lại `S01–S15` theo bản đồng bộ `12` tuần (`84` ngày) | Commit tham chiếu vòng trước: `9efe4a3`

---

## Bước 10 — Theo dõi xác nhận thành viên (Chuẩn hóa Commit SHA `6/6` từ `git log`)

| STT | Họ và tên thành viên | GitHub username | Xác nhận bản `12` tuần? | Commit SHA vòng trước *(đã xác minh `git log`)* | Commit SHA xác nhận bản `12` tuần |
| :-: | :--- | :--- | :---: | :---: | :--- |
| 1 | Đinh Thị Kiều *(PM)* | `@dinhthikieu1405-max` | `[ ]` | `1f918cd` | *(Chờ PM duyệt Baseline `84d` & Project `#10`)* |
| 2 | Nguyễn Phương Linh | `@phuonglinn` | `[ ]` | `640bdba` | *(Chờ xác nhận File `01` bản `12` tuần)* |
| 3 | Nguyễn Thị Hồng Hà | `@hanguyen58` | `[ ]` | `9efe4a3` | *(Chờ xác nhận File `04` bản `12` tuần)* |
| 4 | Hoàng Ngọc Tú | `@Ralph6726` | `[ ]` | `f9615b9` | *(Chờ xác nhận File `02` Mục 3 bản `12` tuần)* |
| 5 | Nguyễn Nho Nguyên | `@nho-nguyen11` | `[ ]` | `cdbcfd0` | *(Chờ xác nhận File `02` Mục 2 bản `12` tuần)* |
| 6 | Trương Quốc Thái | `@truongquocthai-tlu` | `[ ]` | `5a1e41e` | *(Chờ xác nhận File `03` bản `12` tuần)* |

> **Chốt PM (`@dinhthikieu1405-max`):** `[ ]` Chờ PM phê duyệt chính thức Baseline `12` tuần (`84` ngày), cập nhật 26 Issues (`#2`–`#27`) trên Project `#10`, chụp lại `images/roadmap_baseline.png` và đóng checklist `S12`–`S14` *(đồng bộ nhất quán, không đánh `[x]` trước khi hoàn tất)*.

### 10.2. Lệnh Git chuẩn (`pull --rebase`, không `push --force`)
```powershell
git checkout nhom06-66httt1
git pull --rebase origin nhom06-66httt1
git add nhom06-66httt1/projects/01-nckh/04-lich-bieu-va-duong-gang/<ten-file>.md
git commit -m "docs(nhom06-66httt1): [task04] xac nhan lich bieu 12 tuan (84 ngay)"
git push origin nhom06-66httt1
```

### 10.3. Phiếu nghiệm thu nhanh (Thang điểm `10.0`)
| Hạng mục đánh giá | Điểm tối đa | Nhóm tự chấm |
| :--- | :---: | :---: |
| 1. Quy đổi Effort → Duration (`7.50 h/w` solo / `15.00 h/w` pair) & PDM 26 gói (`DAG`) | `2.0` | `2.0` |
| 2. Tính đúng CPM (`63d`), san tải RCPSP `12` tuần (`82d`, `0` quá tải) & Mermaid PDM | `3.0` | `3.0` |
| 3. Monte Carlo RCPSP (`N=2.000`, `seed=42`), phân tích tuần thi & cảnh báo `100%` | `2.0` | `2.0` |
| 4. Biểu đồ Gantt & Đồng bộ Project `#10` + ảnh `images/roadmap_baseline.png` mới | `1.5` | *(chờ PM — `S12`/`S13`)* |
| 5. Checklist `S01–S15` & Kỷ luật Git (`[task04]`, 6/6 thành viên) | `1.5` | *(chờ 6/6 SHA — `S14`)* |

---

## Phụ lục A — Câu hỏi chấm vấn đáp (10 câu gắn số liệu `12` tuần / `84` ngày)

| Câu | Câu hỏi vấn đáp trọng tâm | Phụ trách | Trả lời ngắn gắn số liệu thực tế |
| :-: | :--- | :---: | :--- |
| **1** | Vì sao chốt khung **`12` tuần (`84` ngày)** và quỹ **`90.00h/người` (`540.00h`)**? | `@phuonglinn` | `10.0h thô/w × 0.75 = 7.50h/w × 12 = 90.00h/người`; đủ phủ `417.67h` cơ sở (`77.35%`) và `480.32h` kèm dự phòng `15%` (`88.95%`). |
| **2** | `TF` khác `FF` thế nào? Có khi nào `FF > TF` không? | `@phuonglinn` | `TF` là độ trễ không làm trễ hạn dự án; `FF` là độ trễ không đẩy `ES` gói sau; luôn có `0 <= FF <= TF`. |
| **3** | Gói ngoài đường găng (`1.3.8`, `TF = 6d`) trễ `8d` thì sao? | `@Ralph6726` | Dự án trễ thêm `8 - 6 = 2d` và nhánh Frontend trở thành đường găng mới. |
| **4** | Vì sao nén vào gói có `TF > 0` (`1.1.6`, `TF = 50d`) không rút ngắn `T_CPM`? | `@nho-nguyen11` | Vì gói dư float không phải nút thắt cổ chai quyết định `max(EF) = 63d`. |
| **5** | Khi `Crashing` (`Pair Work`) cần kiểm tra ràng buộc nào từ TH3? | `@hanguyen58` | Tải tuần `<= 7.50h` (`<= 5.50h` tuần thi), khớp `Skill Matrix` và đảm bảo chênh lệch Max–Min `<= 20%` (`18.83%`). |
| **6** | Dự án có 2 đường găng song song không? Rủi ro thế nào? | `@phuonglinn` | Có: nhánh qua `1.3.3` và nhánh qua `1.3.4` (`ES=21, EF=28, TF=0`); chỉ cần 1 trong 2 nhánh trễ là đẩy lùi `1.3.5` và cả dự án. |
| **7** | Vì sao dùng Monte Carlo RCPSP (`N=2.000`) thay cho `Z-score` CPM lý thuyết? | `@Ralph6726` | Vì giảm tải tuần thi (`5.50 h/w`) và dùng chung nhân sự làm biến động ở các gói ngoài `CP` vẫn ảnh hưởng ngày kết thúc (`84.4d` TB so với `63d` CPM). |
| **8** | Khi nào chọn `Fast Tracking` thay `Crashing`? | `@nho-nguyen11` | Khi giữ chi phí `0 VNĐ` và đã chốt đặc tả đầu vào/API Contract, chấp nhận rủi ro rework nhẹ. |
| **9** | Đồng bộ Project `#10` cần khớp những trường nào? | `@hanguyen58` | `Start Date`, `Target Date` (`26` Issues `#2`–`#27`), `Estimate`, `Assignee`, nhãn `critical-path` (`13/26` gói) và ảnh `roadmap_baseline.png` mới. |
| **10** | Nếu `M04/M05` trễ trong tuần thi khiến nguy cơ vượt `84` ngày thì xử lý thế nào? | `@truongquocthai-tlu` | Kích hoạt rào CR (`05`) hoãn nhóm tùy chọn `1.4.1–1.4.3` (`50.00h`) để bảo vệ tuyệt đối MVP `M01–M06` đúng hạn `28/12/2026`. |
