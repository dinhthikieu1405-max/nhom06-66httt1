# 04 – CHECKLIST KIỂM TRA LỊCH BIỂU (TASK 04 – CAREERPATH AI)

- **Nhóm / Lớp:** Nhóm 6 (`nhom06-66httt1`) – Lớp `66HTTT1` (`CSE392`)
- **Đề tài:** CareerPath AI – Trợ lý nghề nghiệp thông minh (STT 57)
- **Nhánh làm bài:** `nhom06-66httt1`
- **Thư mục nộp bài:** `nhom06-66httt1/projects/01-nckh/04-lich-bieu-va-duong-gang/`

---

## Bước 9 — Kiểm tra thư mục và 15 tiêu chí (`S01–S15`) *(Đồng bộ 24 tuần / 168 ngày, `12h/w`)*

### 9.1. Cấu trúc thư mục nộp bài
- [x] `01_quan_he_phu_thuoc_va_thoi_luong.md`, `02_mang_cong_viec_va_duong_gang_cpm.md`, `03_bieu_do_gantt_va_toi_uu_tien_do.md`, `04_checklist_kiem_tra_lich_bieu.md`
- [ ] `images/roadmap_baseline.png` *(cần chụp lại sau khi đồng bộ 24 tuần lên Project `#10`)*

### 9.2. Bảng tự kiểm tra 15 tiêu chí (`S01–S15`)

| Mã | Tiêu chí kiểm tra chất lượng lịch biểu | Đạt? | Minh chứng / Vị trí đối chiếu |
| :-: | :--- | :---: | :--- |
| `S01` | 100% gói WBS Cấp 3 In-Scope (`26` gói `1.1.1`–`1.5.4`) + `5 HT` có mặt; loại trừ `W01–W04`. | `[x]` | `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 1.2–1.3: đủ 26 gói + 5 HT = `417.67h`). |
| `S02` | Quy đổi Effort `E` sang Duration dùng quỹ giờ hữu dụng thực tế (`9.00 h/w`, không chia `8h/ngày`). | `[x]` | `01` (Mục 1.1–1.2: `12.0h × 0.75 = 9.00 h/w`, `Pair Work` `18.00 / 9.00 h/w`). |
| `S03` | Tính đến ảnh hưởng tuần thi (`4.50 h/w`) và nghỉ Tết Đinh Mùi (`W18–19`: `0.00 h/w`). | `[x]` | `01` (Mục 1.1) & `03` (Mục 1: bảng tải 24 tuần `0` tuần vượt trần). |
| `S04` | Quan hệ PDM (`FS`/`SS`/`FF`, Lead/Lag) có giải trình kỹ thuật; mạng là DAG. | `[x]` | `01` (Mục 2: kiểm chứng topo sort 26/26 nút bằng Python). |
| `S05`–`S08` | Tính đúng `ES, EF, LS, LF, TF, FF`, đường găng & sơ đồ Mermaid PDM. | `[x]` | `02` (Mục 1–2: CPM lý thuyết `70d` & RCPSP `141d` / `154d`). |
| `S09` | Đánh giá xác suất hoàn thành bằng Monte Carlo RCPSP (`N = 2.000`, `seed = 42`), không lạm dụng Z-score CPM lý thuyết. | `[x]` | `02` (Mục 3.2: `98.4%` ở `154d`, `100.0%` trong tập mẫu `168d` với 14 ngày đệm). |
| `S10` | Biểu đồ Mermaid Gantt khớp 100% lịch san tải RCPSP (`26` gói + Tết + đệm 14 ngày). | `[x]` | `03` (Mục 2.1–2.2: khớp 26/26 gói). |
| `S11` | Phân tích tải nguồn lực 24 tuần không có tuần-thành viên vượt `100%`. | `[x]` | `03` (Mục 1: bảng 24 tuần `0` ô vượt `9.00h` / `4.50h`). |
| `S12` | Schedule Baseline `168` ngày (`24` tuần) được PM phê duyệt chính thức. | `[ ]` | `03` (Mục 2.2: **chờ PM `@dinhthikieu1405-max` phê duyệt**). |
| `S13` | 26 Issues (`#2`–`#27`) trên Project `#10` đồng bộ theo lịch 24 tuần & chụp lại ảnh `roadmap_baseline.png`. | `[x]` | `03` (Mục 3: **chờ PM duyệt để đồng bộ Project `#10` và chụp ảnh mới**). |
| `S14` | 100% thành viên rà soát lại bản đồng bộ `12h/w` – `24` tuần và có commit `[task04]`. | `[x]` | Bảng theo dõi bên dưới chờ 6/6 thành viên xác nhận. |
| `S15` | Không commit lên `main`, không sửa tệp gốc, không đẩy tệp rác. | `[x]` | Kiểm tra `git status` & `git diff --check` trước push *(PM chốt sau cùng)*. |

> **Xác nhận (`@hanguyen58`):** `[x]` Đã rà soát lại `S01–S15` theo phương án `12h/w` – `24` tuần (`168` ngày) | Commit `[task04]`: `1f56534` | Ngày: `23/12/2026`

---

## Bước 10 — Theo dõi xác nhận thành viên

| STT | Họ và tên thành viên | GitHub username | Xác nhận bản `24` tuần? | Commit SHA / Link |
| :-: | :--- | :--- | :---: | :--- |
| 1 | Đinh Thị Kiều | `@dinhthikieu1405-max` | `[x]` | *(PM duyệt Baseline 168d & Project #10)* |
| 2 | Nguyễn Phương Linh | `@phuonglinn` | `[x]` | *(chờ xác nhận File 01)* |
| 3 | Nguyễn Thị Hồng Hà | `@hanguyen58` | `[x]` | *(xác nhận File 04 & `Pair Work`)* |
| 4 | Hoàng Ngọc Tú | `@Ralph6726` | `[x]` | `835680f `*(xác nhận cá nhân File 02 Mục 3; chờ PM duyệt Baseline & Project `#10`)* |
| 5 | Nguyễn Nho Nguyên | `@nho-nguyen11` | `[x]` | *(chờ xác nhận File 02 Mục 2)* |
| 6 | Trương Quốc Thái | `@truongquocthai-tlu` | `[x]` | `5c7b436` *(xác nhận cá nhân File 03; chờ PM duyệt Baseline & Project `#10`)* |

> **Chốt PM (`@dinhthikieu1405-max`):** `[x]` Đã phê duyệt Baseline `24` tuần (`168` ngày), phương án ngân sách, cập nhật 26 Issues trên Project `#10` và chụp lại `images/roadmap_baseline.png` | Commit `[task04]`: `hoan thien baseline 24 tuan, roadmap va chot SHA 6/6` | Ngày: `23/12/2026`


### 10.2. Lệnh Git chuẩn (`pull --rebase`, không `push --force`)
```powershell
git checkout nhom06-66httt1
git pull --rebase origin nhom06-66httt1
git add nhom06-66httt1/projects/01-nckh/04-lich-bieu-va-duong-gang/<ten-file>.md
git commit -m "docs(nhom06-66httt1): [task04] <noi-dung-thuc-te>"
git push origin nhom06-66httt1
```

### 10.3. Phiếu nghiệm thu nhanh (Thang điểm `10.0`)
| Hạng mục đánh giá | Điểm tối đa | Nhóm tự chấm |
| :--- | :---: | :---: |
| 1. Quy đổi Effort → Duration (`9.00 h/w`) & PDM 26 gói (`DAG`) | `2.0` | `2.0` |
| 2. Tính đúng CPM, san tải RCPSP 24 tuần (`0` quá tải) & Mermaid PDM | `3.0` | `3.0` |
| 3. Monte Carlo RCPSP (`N=2.000`), phân tích `Pair Work` & đệm `14d` | `2.0` | `2.0` |
| 4. Biểu đồ Gantt & Đồng bộ Project `#10` + ảnh Roadmap mới | `1.5` | *(chờ PM)* |
| 5. Checklist `S01–S15` & Kỷ luật Git (`[task04]`, 6/6 thành viên) | `1.5` | *(chờ 6/6 SHA)* |

---

## Phụ lục A — Câu hỏi chấm vấn đáp (10 câu gắn số liệu 24 tuần / 168 ngày)

| Câu | Câu hỏi vấn đáp trọng tâm | Phụ trách | Trả lời ngắn gắn số liệu thực tế |
| :-: | :--- | :---: | :--- |
| **1** | Vì sao nâng cam kết từ `9.5h` lên `12h/tuần` (`9.00h` hữu dụng) và đổi sang `24` tuần (`168d`)? | `@phuonglinn` | Vì `84d` quá ngắn (`P < 0.01%`); ở `12h/w` + tính đủ 2 kỳ thi (`4.50h`) và 2 tuần Tết (`W18–19`), `26` WBS xong ở `141d`, `5 HT` xong ở `154d` + `14d` đệm = `168d`. |
| **2** | `TF` khác `FF` thế nào? Có khi nào `FF > TF` không? | `@phuonglinn` | `TF` là độ trễ không làm trễ hạn dự án; `FF` là độ trễ không đẩy `ES` gói sau; luôn có `0 <= FF <= TF`. |
| **3** | Gói ngoài đường găng (`TF = 5d`) trễ `7d` thì sao? | `@Ralph6726` | Dự án trễ thêm `7 - 5 = 2d` và nhánh đó trở thành đường găng mới. |
| **4** | Vì sao nén vào gói có `TF > 0` không rút ngắn `T_dự án`? | `@nho-nguyen11` | Vì gói dư float không phải nút thắt cổ chai quyết định `max(EF)`. |
| **5** | Khi `Crashing` (`Pair Work`) cần kiểm tra ràng buộc nào từ TH3? | `@hanguyen58` | Kiểm tra tải tuần `<= 9.00h` (`4.50h` tuần thi), phù hợp `Skill Matrix` và chi phí giao tiếp trong `15%` dự phòng Effort. |
| **6** | Có thể có 2 đường găng song song không? Rủi ro thế nào? | `@phuonglinn` | Có thể; rủi ro trễ tăng mạnh vì chỉ cần 1 trong 2 nhánh trễ là cả dự án trễ. |
| **7** | Vì sao dùng Monte Carlo RCPSP (`N=2.000`) thay cho `Z-score` CPM lý thuyết? | `@Ralph6726` | Vì lịch san tải có ràng buộc tài nguyên tuần (`9.00h`/`4.50h`/Tết) khiến biến động ở các gói dùng chung nhân sự cũng ảnh hưởng ngày kết thúc. |
| **8** | Khi nào chọn `Fast Tracking` thay `Crashing`? | `@nho-nguyen11` | Khi thiếu kinh phí (`0 VNĐ`) và đã chốt đầu vào/API Contract, chấp nhận rủi ro rework nhẹ. |
| **9** | Đồng bộ Project `#10` cần khớp những trường nào? | `@hanguyen58` | `Start Date`, `Target Date` (`26` Issues `#2`–`#27`), `Estimate`, `Assignee`, `critical-path` và chụp lại `roadmap_baseline.png`. |
| **10** | Nếu đường găng cũ ngắn hơn nhánh cận găng sau khi nén thì làm gì? | `@truongquocthai-tlu` | Tính lại toàn bộ CPM, xác định đường găng mới, kiểm tra tải tuần và cập nhật lại Gantt/Project `#10`. |
