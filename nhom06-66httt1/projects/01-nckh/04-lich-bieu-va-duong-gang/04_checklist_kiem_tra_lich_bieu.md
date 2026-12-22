# 04 – CHECKLIST KIỂM TRA LỊCH BIỂU (TASK 04 – CAREERPATH AI)

- **Nhóm / Lớp:** Nhóm 6 (`nhom06-66httt1`) – Lớp `66HTTT1` (`CSE392`)
- **Đề tài:** CareerPath AI – Trợ lý nghề nghiệp thông minh (STT 57)
- **Nhánh làm bài:** `nhom06-66httt1`
- **Thư mục nộp bài:** `nhom06-66httt1/projects/01-nckh/04-lich-bieu-va-duong-gang/`

---

## Bước 9 — Hoàn thiện thư mục và Tự kiểm tra 15 tiêu chí

### 9.1. Kiểm tra cấu trúc thư mục nộp bài

```text
nhom06-66httt1/projects/01-nckh/04-lich-bieu-va-duong-gang/
├── 01_quan_he_phu_thuoc_va_thoi_luong.md
├── 02_mang_cong_viec_va_duong_gang_cpm.md
├── 03_bieu_do_gantt_va_toi_uu_tien_do.md
├── 04_checklist_kiem_tra_lich_bieu.md
└── images/
    └── roadmap_baseline.png
```

- [x] `01_quan_he_phu_thuoc_va_thoi_luong.md`
- [x] `02_mang_cong_viec_va_duong_gang_cpm.md`
- [x] `03_bieu_do_gantt_va_toi_uu_tien_do.md`
- [x] `04_checklist_kiem_tra_lich_bieu.md`
- [x] `images/roadmap_baseline.png` *(chụp từ GitHub Project `#10` Roadmap View sau khi đồng bộ nhãn `critical-path`)*

### 9.2. Bảng tự kiểm tra 15 tiêu chí (`S01–S15`)

| Mã | Tiêu chí kiểm tra chất lượng lịch biểu | Đạt? | Minh chứng / Vị trí đối chiếu |
| :-: | :--- | :---: | :--- |
| `S01` | 100% gói WBS Cấp 3 In-Scope có mặt trong bảng quy đổi Duration và bảng CPM; không chứa Out-of-Scope. | `[x]` | `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 1.3: 27 dòng `1.1.1`–`1.5.4`) & `02` (Mục 2.2), loại trừ `W01–W04`. |
| `S02` | Quy đổi Effort `E` (TH3) sang Duration dùng quỹ giờ khả dụng thực tế (không chia cho `8h/ngày` toàn thời gian). | `[x]` | `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 1.1–1.3: `7.13 h/w`, tuần thi `4.50 h/w`, `14.25 h/w` pair work). |
| `S03` | Đã tính đến ảnh hưởng của tuần thi/tuần bận khi quy đổi Duration và bố trí lịch. | `[x]` | `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 1.1 & 1.3: Tuần 5–6 & Tuần 11–12 tính quỹ `4.50 h/w`, `1.5.1` dùng `9.00 h/w`). |
| `S04` | Mọi quan hệ PDM (`FS`/`SS`/`FF`/`SF`, Lead/Lag) có giải trình kỹ thuật; mạng là DAG (không vòng lặp, không nút mồ côi). | `[x]` | `01_quan_he_phu_thuoc_va_thoi_luong.md` (Mục 2.1–2.3: giải trình `SS +2d`, `SS +1d`, `FF 0d`, kiểm tra DAG). |
| `S05` | Duyệt xuôi (`ES`, `EF`) tính đúng 100% cho toàn bộ các gói công việc. | `[x]` | `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 2.2–2.3: `T_dự án = max(EF) = 163` ngày). |
| `S06` | Duyệt ngược (`LS`, `LF`) tính đúng 100% cho toàn bộ các gói công việc. | `[x]` | `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 2.2–2.3: `LS = LF - D`, `MIN` tại nút phân nhánh). |
| `S07` | Tính đúng Total Float (`TF`) và Free Float (`FF`); thỏa `0 <= FF <= TF` ở mọi gói. | `[x]` | `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 2.2–2.3: kiểm tra đủ 27/27 gói). |
| `S08` | Xác định đúng Đường găng (`TF = 0`) liên tục từ đầu đến cuối và tô nổi bật trên sơ đồ Mermaid PDM. | `[x]` | `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 3.1–3.2: `CP1` 14 gói, `classDef crit`). |
| `S09` | Tính đúng `D_CP`, `σ_CP = √(Σ σ²_{D,i} trên CP)` và xác suất `P(X <= T_mục tiêu)` qua Z-score. | `[x]` | `02_mang_cong_viec_va_duong_gang_cpm.md` (Mục 4.1–4.2: `D_CP = 172d`, `σ_CP = 8.75d`, tra `Z` theo Bảng 2.1). |
| `S10` | Biểu đồ Mermaid Gantt khớp 100% ngày bắt đầu, thời lượng và đánh dấu `crit` đúng với bảng CPM. | `[x]` | `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 2.1–2.2: khớp `ES` và `D` cho 27/27 gói). |
| `S11` | Phương án nén tiến độ (Fast Tracking & Crashing) tác động đúng gói găng; có phân tích rework, tải nguồn lực và CP mới. | `[x]` | `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 1.1–1.3: trễ 7 ngày `1.5.3`, nén `-18d`, kiểm tra `TF=1`, `TF=3`). |
| `S12` | Schedule Baseline nằm trong khung thời gian cho phép của học phần và khớp các mốc Milestone. | `[x]` | `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 2.2 & 3.1: `M1`–`M5` đồng bộ từ khung gốc `84` ngày). |
| `S13` | 100% Issues trên GitHub Projects khớp Start/Target Date với Baseline; gắn nhãn `critical-path`; có ảnh `roadmap_baseline.png`. | `[x]` | `03_bieu_do_gantt_va_toi_uu_tien_do.md` (Mục 3.1–3.2) & `images/roadmap_baseline.png` *(PM `@dinhthikieu1405-max` tick sau chụp)*. |
| `S14` | 100% thành viên tham gia xây dựng/rà soát lịch biểu của mình và có ít nhất 01 commit mang mã `[task04]`. | `[ ]` | Đối chiếu bảng Bước 10.3 bên dưới sau khi 6/6 thành viên push trên nhánh `nhom06-66httt1`. |
| `S15` | Không commit lên `main`, không sửa tệp gốc của kho lưu trữ, không đẩy tệp rác (`~$*`, `zip`, `build`). | `[ ]` | Kiểm tra `git status` & `git diff --check` trước push *(PM `@dinhthikieu1405-max` chốt sau cùng)*. |

> **Xác nhận (`@hanguyen58`):** `[x]` Đã kiểm tra minh chứng `S01–S12`, kỷ luật Git (Mục 10.1–10.2) và câu 5, 9 Phụ lục A | Commit `[task04]`: `ebefbc7` | Ngày: `22/12/2026`

---

## Bước 10 — Commit, Push, Theo dõi đóng góp và Nghiệm thu

### 10.1. Kiểm tra trước khi commit

- [x] Chỉ các tệp nằm trong thư mục `nhom06-66httt1/projects/01-nckh/04-lich-bieu-va-duong-gang/` được thay đổi.
- [x] Không có tệp tạm (`~$*`), tệp nén (`.zip`/`.rar`), `node_modules`, `venv` hoặc tệp nhị phân thừa (trừ ảnh `images/roadmap_baseline.png`).
- [ ] Kiểm tra hiển thị sơ đồ Mermaid PDM (`02`) và Mermaid Gantt (`03`) trực tiếp trên giao diện web GitHub không bị lỗi cú pháp.
- [ ] Mỗi thành viên tự kiểm tra phần gói công việc mình phụ trách và tự thực hiện commit từ tài khoản GitHub cá nhân.

### 10.2. Lệnh commit và đồng bộ nhánh nhóm (`pull --rebase`)

```powershell
git checkout nhom06-66httt1
git pull --rebase origin nhom06-66httt1
git add nhom06-66httt1/projects/01-nckh/04-lich-bieu-va-duong-gang/<ten-file>.md
git commit -m "docs(nhom06-66httt1): [task04] <xac-nhan-phan-phu-trach>"
git push origin nhom06-66httt1
```

> **Lưu ý khi `git push` bị rejected (do thành viên khác vừa push trước):** Chạy lại `git pull --rebase origin nhom06-66httt1`, giải quyết conflict (nếu có), sau đó chạy `git push origin nhom06-66httt1` *(tuyệt đối không dùng `git push --force`)*.

### 10.3. Bảng danh sách commit cá nhân – 100% thành viên (Bước 10.3)

| STT | Họ và tên thành viên | GitHub username | Có `[task04]`? | Thông điệp commit chính | Commit SHA / Link |
| :-: | :--- | :--- | :---: | :--- | :--- |
| 1 | Đinh Thị Kiều | `@dinhthikieu1405-max` | `[ ]` | `docs(nhom06-66httt1): [task04] ...` | *(PM điền sau push)* |
| 2 | Nguyễn Phương Linh | `@phuonglinn` | `[ ]` | `docs(nhom06-66httt1): [task04] ...` | *(điền sau push)* |
| 3 | Nguyễn Thị Hồng Hà | `@hanguyen58` | `[ ]` | `docs(nhom06-66httt1): [task04] ...` | *(điền sau push)* |
| 4 | Hoàng Ngọc Tú | `@Ralph6726` | `[ ]` | `docs(nhom06-66httt1): [task04] ...` | *(điền sau push)* |
| 5 | Nguyễn Nho Nguyên | `@nho-nguyen11` | `[ ]` | `docs(nhom06-66httt1): [task04] ...` | *(điền sau push)* |
| 6 | Trương Quốc Thái | `@truongquocthai-tlu` | `[ ]` | `docs(nhom06-66httt1): [task04] ...` | *(điền sau push)* |

### 10.4. Phiếu nghiệm thu nhanh (Thang điểm `10.0`)

| Hạng mục đánh giá nghiệm thu | Điểm tối đa | Nhóm tự chấm | Xác nhận giảng viên |
| :--- | :---: | :---: | :---: |
| 1. Quy đổi Effort → Duration đúng công suất sinh viên & Quan hệ PDM hợp lệ (`DAG`) | `2.0` | `2.0` | |
| 2. Tính đúng CPM (`ES, EF, LS, LF, TF, FF`), xác định Đường găng & sơ đồ Mermaid PDM | `3.0` | `3.0` | |
| 3. Phân tích PERT–CPM (`σ_CP`, `Z-score`) & Giả lập nén tiến độ (`Fast Tracking` / `Crashing`) | `2.0` | `2.0` | |
| 4. Biểu đồ Mermaid Gantt khớp CPM & Đồng bộ GitHub Roadmap + nhãn `critical-path` | `1.5` | *(chốt sau ảnh)* | |
| 5. Checklist `S01–S15` đầy đủ minh chứng & Kỷ luật Git (`[task04]`, 100% thành viên) | `1.5` | *(chốt sau 6/6 SHA)* | |
| **Tổng điểm Bài thực hành 04** | **`10.0`** | ***(chốt khi đủ 10.3)*** | |

> **Chốt PM (`@dinhthikieu1405-max`):** `[ ]` Đã chèn `images/roadmap_baseline.png`, tick `S13–S15`, điền đủ SHA của 6/6 thành viên ở Mục 10.3 và chốt phiếu nghiệm thu Mục 10.4 | Commit `[task04]`: `______` | Ngày: `__/__/2026`

---

## Phụ lục A — Câu hỏi chấm vấn đáp và tự đánh giá (10 câu gắn số liệu Nhóm 6)

| Câu | Câu hỏi vấn đáp trọng tâm | Phụ trách (`@name`) | Trả lời ngắn / Ghi chú số liệu thực tế của Nhóm 6 |
| :-: | :--- | :---: | :--- |
| **1** | Tại sao gói công việc có `E = 16` giờ công nhưng Duration của sinh viên thường kéo dài `10–14` ngày chứ không phải `2` ngày? | **`@phuonglinn`** | Vì sinh viên chỉ có quỹ rảnh `7.13 h/tuần` (`4.50 h/tuần` tuần thi; `14.25 h/tuần` khi `Pair Work`), không làm toàn thời gian `8h/ngày`. Ví dụ gói `1.3.1` (`E = 16.50h`, `14.25 h/w`) cần `⌈1.16 × 7⌉ = 9` ngày; gói `1.3.2` (`E = 15.00h`, `7.13 h/w`) cần `⌈2.11 × 7⌉ = 15` ngày. |
| **2** | Total Float (`TF`) khác Free Float (`FF`) ở điểm nào? Có trường hợp nào `FF > TF` không? | **`@phuonglinn`** | `TF` là mức trễ tối đa không làm trễ `T_dự án`, còn `FF` là mức trễ tối đa không làm đẩy `ES` của gói kế tiếp (`0 <= FF <= TF`). Không bao giờ có `FF > TF`. Ví dụ trong bảng CPM của nhóm: `1.3.2` có `TF = 3` nhưng `FF = 0` (trễ `1` ngày là đẩy `1.3.5` và `1.3.7`); `1.3.6` (`TF = 26, FF = 0`); `1.3.7` (`TF = 9, FF = 0`). |
| **3** | Nếu một gói nằm ngoài Đường găng (`TF = 5` ngày) bị trễ `7` ngày, điều gì xảy ra với hạn chót và Đường găng của dự án? | **`@Ralph6726`** | Phần trễ vượt quá `TF` (`7 - 5 = 2` ngày) sẽ làm tổng thời lượng dự án bị đẩy trễ thêm `2` ngày và nhánh chứa gói đó trở thành Đường găng mới. Đối chiếu ở nhóm: nhánh `1.3.2` có `TF = 3` ngày — nếu `1.3.2` trễ `5` ngày thì `T_dự án` tăng từ `163` lên `165` ngày; còn nhánh `1.1.2` / `1.3.3` có `TF = 8` ngày nếu trễ `7` ngày thì vẫn trong `TF` nên chưa trễ hạn chót. |
| **4** | Tại sao nén tiến độ (`Fast Tracking` / `Crashing`) vào gói có `TF = 4` ngày lại không giúp rút ngắn tổng thời lượng dự án? | **`@nho-nguyen11`** | Vì gói có `TF > 0` không phải là nút thắt cổ chai quyết định `T_dự án`; việc rút ngắn nó chỉ làm tăng `TF` của riêng nhánh đó trong khi chuỗi găng `CP1` (`TF = 0`, `D_CP = 172` ngày / `T_dự án = 163` ngày) vẫn giữ nguyên chiều dài. Muốn rút ngắn `T_dự án` phải nén trực tiếp vào 14 gói trên `CP1`. |
| **5** | Khi áp dụng `Crashing` vào gói trên Đường găng, cần kiểm tra ngược ràng buộc nào từ Task 03? | **`@hanguyen58`** | Phải kiểm tra ngược bảng **Capacity / Utilization (%)** trong `03_danh_gia_va_can_bang_nguon_luc.md` (đảm bảo không thành viên nào vượt trần `100%` quỹ `85.50h/người` hay chênh lệch tải `> 20%`), kiểm tra **Skill Matrix** để ghép đúng cặp `Pair Work / Backup`, và kiểm tra ngân sách (`0–575.000 VNĐ`). |
| **6** | Một dự án có thể có `2` Đường găng song song không? Khi đó rủi ro trễ tiến độ thay đổi thế nào? | **`@phuonglinn`** | **Có thể**, khi hai nhánh song song cùng có tổng thời lượng bằng `T_dự án` (`TF = 0`). Khi đó rủi ro trễ tiến độ **tăng lên rõ rệt** vì chỉ cần 1 trong 2 nhánh bị trễ (thậm chí xác suất hoàn thành đúng hạn bằng tích xác suất của hai nhánh nếu độc lập) là toàn bộ dự án bị trễ. |
| **7** | Vì sao khi tính `Z-score` chỉ cộng phương sai $\sigma^2$ của các gói trên Đường găng chứ không cộng toàn bộ dự án? | **`@Ralph6726`** | Vì hạn chót của dự án được quyết định bởi chuỗi Đường găng `CP1` (`14` gói, `D_CP = 172` ngày, $\sigma_{CP} = \sqrt{76.50} = 8.75$ ngày); các gói ngoài đường găng đã có `TF > 0` hấp thụ một phần biến động. Nếu cộng phương sai của cả 27 gói sẽ làm $\sigma$ bị phóng đại sai lệch. |
| **8** | Giữa `Fast Tracking` và `Crashing`, kỹ thuật nào phù hợp hơn khi nhóm thiếu kinh phí nhưng đã chốt API Contract? | **`@nho-nguyen11`** | **`Fast Tracking`** (song song hóa) phù hợp hơn vì không tốn thêm kinh phí hay giờ công trực tiếp (`0 VNĐ`), tận dụng việc đã chốt API Contract (`1.2.5`) để chạy song song UI React (`1.3.6`), fallback (`1.3.8`) và viết nháp báo cáo (`1.5.3`), chấp nhận rủi ro rework ở mức kiểm soát được. |
| **9** | Khi đồng bộ Schedule Baseline lên GitHub Projects, những trường thông tin và nhãn nào bắt buộc phải khớp bảng CPM? | **`@hanguyen58`** | Bắt buộc khớp 100%: `Start Date`, `Target Date` cho toàn bộ 27 Issues (`#1`–`#27`), `Due Date` cho 5 Milestones (`M1`–`M5`), gắn nhãn màu đỏ `critical-path` (`#B91C1C` / `#B60205`) cho đủ 14 Issues trên `CP1` (`TF = 0`), và lưu ảnh chụp `images/roadmap_baseline.png` trên Roadmap View. |
| **10** | Nếu sau khi nén Đường găng cũ, độ dài đường này ngắn hơn một nhánh song song khác, nhóm phải thực hiện bước nào? | **`@truongquocthai-tlu`** | Nhánh song song đó (ví dụ nhánh cận găng `1.2.5 → 1.3.2 → 1.3.7` có `TF = 3` ngày hoặc `1.1.3` có `TF = 1` ngày) sẽ trở thành **Đường găng mới**. Nhóm phải **tính lại toàn bộ bảng CPM**, cập nhật lại `D_CP` và $\sigma_{CP}$ mới, rồi tiếp tục nén trên Đường găng mới nếu vẫn vượt hạn chót, sau đó mới cập nhật lại Gantt và GitHub Roadmap. |
