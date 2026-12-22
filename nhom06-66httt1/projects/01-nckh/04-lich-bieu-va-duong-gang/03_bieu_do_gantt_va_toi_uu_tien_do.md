# 03 – BIỂU ĐỒ GANTT VÀ TỐI ƯU TIẾN ĐỘ (TASK 04 – CAREERPATH AI)

- **Nhóm / Lớp:** Nhóm 6 (`nhom06-66httt1`) – Lớp `66HTTT1` (`CSE392`)
- **Đề tài:** CareerPath AI – Trợ lý nghề nghiệp thông minh (STT 57)
- **Nhánh làm bài:** `nhom06-66httt1`
- **Ngày bắt đầu dự án (Ngày 0):** `2026-10-05`
- **Hạn chót tham chiếu học phần:** `2026-12-27` (`84` ngày lịch / `12` tuần)
- **Đường găng gốc (`CP1`):** `1.1.1 → 1.1.4 → 1.1.5 → 1.2.1 → 1.2.3 → 1.2.5 → 1.3.1 → 1.3.4 → 1.3.5 → 1.3.8 → 1.3.9 → 1.5.1 → 1.5.3 → 1.5.4`

---

## 1. Giả lập trễ 7 ngày và Nén tiến độ (Bước 6)

### 1.1. Kịch bản giả lập bắt buộc (Bước 6.1)

| Thông tin kịch bản giả lập | Nội dung nhóm điền |
| :--- | :--- |
| **Gói găng bị trễ 7 ngày (Mã WBS & Tên)** | `1.5.3` – Hoàn thiện báo cáo NCKH, slide & video (`#26`, `D = 19` ngày, `σ_D = 3.62` ngày — độ lệch chuẩn lớn nhất trên `CP1`) |
| **Nguyên nhân trễ giả định** | Trùng lịch thi cuối kỳ/bảo vệ (Tuần 11–12), phải sửa lại biểu đồ/số liệu thực nghiệm sau khi chốt demo và thiếu thống nhất kịch bản quay video trình diễn |
| **Tác động nếu không xử lý (`D_CP` mới và `P(X <= T)` mới)** | `D_CP` tăng từ `172` lên **`179` ngày** (`T_dự án` mạng tăng từ `163` lên **`170` ngày**); so với `T_tham chiếu = 172d`, `Z` giảm từ `0.00` (`50.00%`) xuống **`-0.80`** (**`21.19%`**); so với hạn chót `T_mục tiêu = 84d`, `Z` giảm từ `-10.06` xuống **`-10.86`** (`< 0.01%`) |

### 1.2. Phiếu thiết kế và so sánh Fast Tracking vs Crashing (Bước 6.2)

| Kỹ thuật nén | Gói găng tác động | Giải pháp kỹ thuật cụ thể | Rút ngắn | Tác động Utilization / Chi phí | Rủi ro (Rework / CP mới) | Chọn? |
| :--- | :--- | :--- | :---: | :--- | :--- | :---: |
| **Fast Tracking** *(Song song hóa)* | `1.5.3` (`#26`), `1.3.8` (`#18`), `1.3.9` (`#19`) | Chốt sớm API Contract & bộ mẫu `70` JD / `22` CV để viết nháp báo cáo/slide từ giai đoạn `1.5.1`; chạy song song rà soát lỗi bảo mật `M06` với hoàn thiện fallback (`1.3.8`) | `-10` ngày | Không tăng giờ công trực tiếp; `0 VNĐ` chi phí thêm | Có thể phát sinh rework nhẹ nếu sửa schema/UI phút cuối | **`[x]` Chọn** |
| **Crashing** *(Thêm nguồn lực)* | `1.5.1` (`#24`), `1.2.1` (`#6`), `1.2.3` (`#8`) | Ghép `Pair Work` đúng ma trận Backup chéo từ Task 03 (`@phuonglinn` hỗ trợ tài liệu & test case, `@nho-nguyen11` hỗ trợ DB/deploy, `@truongquocthai-tlu` hỗ trợ UI/QA) | `-8` ngày | Tăng tải tạm thời ở cặp hỗ trợ nhưng vẫn giữ Utilization `<= 100%` nhờ bù giờ rảnh | Dễ phát sinh xung đột merge nếu không chia rõ Issue/nhánh con | **`[x]` Chọn** |
| **Kết hợp** *(Áp dụng đồng bộ)* | Chuỗi găng `1.2.x`, `1.3.x`, `1.5.x` + giữ rào CR (`1.4.x`) | Kết hợp **Fast Tracking** + **Crashing** có kiểm soát tải + xếp `1.4.1–1.4.4` chạy song song theo CR sau khi MVP đạt chuẩn | `-18` ngày theo cộng tuyến tính lý thuyết (`163 → 145` ngày; `170 → 152` ngày từ kịch bản trễ); **khi tính lại CPM thực tế (Mục 1.4) chỉ giảm `-16` ngày (`163 → 147` ngày)** — chưa đạt `84` ngày (`2026-12-27`) | Giữ thực chi `0–575.000 VNĐ`; không vượt trần giờ công của 6 thành viên *(chưa có bảng kiểm tra lại tải sau nén)* | Cần kiểm tra lại nhánh cận găng `1.2.5 → 1.3.2 → 1.3.5` (`TF = 3`) tránh biến thành găng mới | **`[x]` Chốt hướng phân tích** |

### 1.3. Kiểm tra ràng buộc sau nén tiến độ (Bước 6.3)

- [x] Tất cả hành động nén đều tác động trực tiếp vào các gói nằm trên Đường găng (`TF = 0`: `1.2.1`, `1.2.3`, `1.3.8`, `1.3.9`, `1.5.1`, `1.5.3`), không nén các gói dư float lớn (`1.2.2` `TF=78`, `1.4.4` `TF=41`).
- [ ] **Chưa kiểm chứng tải nguồn lực sau nén:** Chưa có bảng tính lại `Capacity / Utilization (%)` sau `Crashing` (`-8` ngày) để chứng minh không thành viên nào vượt `100%`.
- [ ] **Chưa tính lại bảng CPM sau nén:** Chưa có bảng tính lại `ES/EF/LS/LF/TF` sau khi rút `-18` ngày và chưa kiểm soát bằng số liệu cho hai nhánh cận găng trong File `02` (`1.1.3` với `TF = 1` và `1.2.5 → 1.3.2 → 1.3.5` với `TF = 3`; lưu ý `1.3.7` có `TF = 9`).

### 1.4. Kết quả mô phỏng định lượng trước – sau nén (kiểm chứng độc lập)

| Kịch bản mô phỏng | `T_dự án` (ngày) | Mức giảm thực tế | Đường găng (`CP`) & Nút thắt mới | `Z` so với `84d` (`P <= 84d`) | Kết luận khả thi |
| :--- | :---: | :---: | :--- | :---: | :--- |
| **1. Mạng gốc (`CP1`, chưa nén)** | **`163`** *(D_CP `172`)* | — | `1.1.1 → 1.1.4 → 1.1.5 → 1.2.1 → 1.2.3 → 1.2.5 → 1.3.1 → 1.3.4 → 1.3.5 → 1.3.8 → 1.3.9 → 1.5.1 → 1.5.3 → 1.5.4` | **`-9.03`** / `-10.06` (`< 0.01%`) | Vượt hạn `84d` (`+79d` mạng / `+80d` lịch) |
| **2. Giả lập trễ `+7d` tại `1.5.3`** | **`170`** *(D_CP `179`)* | `+7` ngày | Giữ nguyên `CP1` (`1.5.3` có `σ_D = 3.62d` lớn nhất trên `CP1`) | **`-9.83`** / `-10.86` (`< 0.01%`) | Rủi ro trễ lan trực tiếp tới `1.5.4` |
| **3. Chỉ Fast Tracking** *(chồng lấn `-10d` trên `1.3.5→1.3.8→1.3.9`)* | **`154`** | **`-9` ngày** *(không đạt `-10d`)* | **Đổi sang `CP` mới:** `1.3.2 → 1.3.7 → 1.3.9 / 1.4.2` (nhánh `TF=9` thành găng) | **`-8.00`** (`< 0.01%`) | Bị chặn bởi nhánh `1.3.2 → 1.3.7` (`TF=9`) |
| **4. Chỉ Crashing** *(`1.2.1 -4d`, `1.2.3 -3d`, `1.5.1 -1d`)* | **`156`** | **`-7` ngày** *(không đạt `-8d`)* | Giữ `CP1` (`1.5.3` nối `SS +2d` từ `1.5.1` nên rút `1.5.1` không rút `ES` của `1.5.3`) | **`-8.23`** (`< 0.01%`) | Rút `1.5.1` không kéo `1.5.3` về sớm hơn |
| **5. Kết hợp FT + Crashing** *(trạng thái mô phỏng)* | **`147`** | **`-16` ngày** *(không đạt `-18d` lý thuyết `145d`)* | `... → 1.2.5 → 1.3.2 → 1.3.7 → 1.3.9/1.4.2 → 1.5.1 → 1.5.3 → 1.5.4` (nhánh `1.3.1→1.3.4→1.3.5→1.3.8` còn `TF = 1`) | **`-7.20`** *(ước lượng với `σ_CP ~ 8.75d`, `< 0.01%`; chưa tính lại `σ_CP` mới)* | **Không khả thi mục tiêu `84d`** (còn dư **`+63d`**; cần PM chốt lại cấu trúc/phạm vi) |

- **Giải thích chênh lệch `163` ngày (TH4) vs `12` tuần / `84` ngày (TH3) & lưu ý `Z-score`:**
  1. **Nguyên nhân mạng gốc kéo dài `163` ngày:** Quy đổi Effort `E` sang ngày lịch theo năng lực sinh viên (`7.13 h/w`, tuần thi `4.50 h/w`) kết hợp chuỗi `14` gói nối tiếp `FS` trên `CP1` (hầu như không chồng lấn liên pha) khiến riêng 6 gói găng áp dụng mức tuần thi `4.50 h/w` (`1.2.1`, `1.2.3`, `1.2.5`, `1.5.1`, `1.5.3`, `1.5.4`) đã chiếm `94` ngày (`> 84` ngày), dù trong lịch `163` ngày các gói này rơi sang tháng 12/2026–03/2027 (ngoài 2 kỳ thi gốc).
  2. **Đơn vị & Tổng hợp phương sai `SS +2d`:** Toàn bảng dùng **ngày lịch**; trên `CP1`, quan hệ `1.5.1 (11d) --SS+2d--> 1.5.3 (19d)` tạo độ chồng lấn `9` ngày (`D_CP = 172d` nhưng `T_dự án = 163d`), nên `Z` tính theo ngày hoàn thành thực của mạng là `(84 - 163)/8.75 = -9.03` (thay vì `-10.06` theo `D_CP = 172d`). Ngoài ra, nếu trừ phương sai thời lượng của `1.5.1` (`5.43` — vốn không đẩy `EF` của `1.5.3` khi `D_1.5.1 <= 21d`), `σ_CP` là `√71.07 = 8.43` ngày (File `02` đang giữ `8.75` ngày). *Lưu ý: Các kết quả `Z` và `P(X <= 84)` trên chỉ là ước lượng theo giả định độc lập hiện tại, chưa phải kết quả nghiệm thu cuối cùng.*
- **Kiểm tra tải nguồn lực theo tuần (bao gồm tuần thi `4.50 h/w` ở Tuần 5–6 & 11–12):** Tổng giờ `27` gói ở File `01` là **`330.66h`** (chưa gộp `87.00h` `HT-01`–`HT-05` của TH3), nên tổng giờ từng người (`39.00h`–`77.83h`) đều `< 85.50h`. Tuy nhiên khi rải theo tuần trên mạng gốc `163d`, do nhiều gói chạy trùng tuần (và gói `Pair Work` đang gán `100%` Effort cho `1` tên `R` ở File `01`), một số tuần bị **vượt trần `7.13 h/w` / `4.50 h/w`**: `@Ralph6726` đỉnh **`20.00 h/w`** (Tuần 13), `@nho-nguyen11` **`13.68 h/w`** (Tuần 16), `@hanguyen58` **`10.70 h/w`** (Tuần 4), `@truongquocthai-tlu` **`14.00 h/w`** (Tuần 10) và **`6.71 h/w`** (Tuần 12 – tuần thi).

---

## 2. Dựng biểu đồ Gantt (`Mermaid`) và đối chiếu Schedule Baseline (Bước 7)

> **Phân biệt rõ 3 loại lịch biểu:**
> 1. **Lịch mạng gốc (`163` ngày, `2026-10-05` → `2027-03-17`):** Thể hiện ở Mục 2.1 và Mục 2.2 bên dưới (khớp 100% `ES`, `D`, `crit` của File `02` Mục 2.2).
> 2. **Lịch mô phỏng sau nén (`147` ngày):** Tóm tắt ở Mục 1.4 (`-16` ngày thực tế, phát sinh đường găng mới qua `1.3.2 → 1.3.7`), chưa dùng làm Baseline vì vẫn vượt hạn `84` ngày.
> 3. **Schedule Baseline chính thức (`84` ngày):** **Chưa có / Chờ PM phê duyệt** sau khi thống nhất ánh xạ WBS–Issues và phương án đưa lịch về `2026-12-27`.

### 2.1. Biểu đồ Mermaid Gantt chuẩn (khớp 100% `ES` & `D` của bảng CPM – Bước 7.1)

```mermaid
gantt
  title Schedule Baseline - Du an NCKH CareerPath AI (nhom06-66httt1)
  dateFormat YYYY-MM-DD
  axisFormat %d/%m
  section M1 - Khoi tao & Pham vi
  1.1.1 Chot de cuong & Scope      :crit, w111, 2026-10-05, 8d
  1.1.2 Repo, Projects & CI/CD      :w112, after w111, 11d
  1.1.3 RACI, RBS & quy trinh       :w113, after w111, 8d
  1.1.4 Khao sat sinh vien          :crit, w114, after w111, 9d
  1.1.5 Phap ly & bao mat           :crit, w115, after w114, 10d
  section M2 - Thiet ke & Du lieu
  1.2.1 Dac ta SRS & kien truc      :crit, w121, after w115, 19d
  1.2.2 UI/UX & wireframe 7 man     :w122, 2026-10-15, 18d
  1.2.3 ERD & PostgreSQL 15         :crit, w123, after w121, 16d
  1.2.4 Bo mau JD (70) & CV (22)    :w124, after w115, 19d
  1.2.5 API Contract & Prompt       :crit, w125, after w123, 13d
  section M3 - Phat trien MVP (M01-M06)
  1.3.1 Trich xuat CV (M01)         :crit, w131, after w125, 9d
  1.3.2 FastAPI core & Auth (M02)   :w132, after w125, 15d
  1.3.3 Kho JD chuan hoa (M03)      :w133, after w123, 14d
  1.3.4 Doi chieu CV-JD (M04)       :crit, w134, after w131, 9d
  1.3.5 LLM API & grounding (M05)   :crit, w135, after w134, 9d
  1.3.6 Frontend React 7 man        :w136, 2026-12-07, 10d
  1.3.7 Tich hop API FE-BE          :w137, after w132, 14d
  1.3.8 Fallback & local demo       :crit, w138, after w135, 11d
  1.3.9 Bao mat & xu ly loi (M06)   :crit, w139, after w138, 13d
  section M4 - Mo rong CR (Tuy chon)
  1.4.1 CR-01 Lo trinh hoc tap      :w141, after w135, 14d
  1.4.2 CR-02 Xuat PDF/DOCX         :w142, after w137, 13d
  1.4.3 CR-03 So sanh da JD          :w143, after w134, 12d
  1.4.4 CR-04 Giao dien toi         :w144, after w136, 12d
  section M5 - Kiem thu & Ban giao
  1.5.1 Kiem thu E2E toan luong     :crit, w151, after w139, 11d
  1.5.2 Trien khai demo             :w152, 2027-02-02, 17d
  1.5.3 Bao cao, slide & video      :crit, w153, 2027-02-10, 19d
  1.5.4 Nghiem thu & ban giao       :crit, w154, after w153, 16d
```

### 2.2. Bảng lịch biểu theo mạng CPM gốc (chờ chốt Baseline sau nén – Bước 7.2)

| Mã WBS | Issue # | Milestone | Phụ trách (`R`) | `Start Date` *(Ngày / Offset)* | `Target Date` *(Ngày / Offset)* | `D` (ngày) | Đường găng? |
| :---: | :---: | :---: | :--- | :---: | :---: | :---: | :---: |
| `1.1.1` | `#1` | `M1` | `@dinhthikieu1405-max` | `2026-10-05` *(N0)* | `2026-10-13` *(N8)* | `8` | **Có** |
| `1.1.2` | `#2` | `M1` | `@nho-nguyen11` | `2026-10-13` *(N8)* | `2026-10-24` *(N19)* | `11` | Không |
| `1.1.3` | `#3` | `M1` | `@dinhthikieu1405-max` | `2026-10-13` *(N8)* | `2026-10-21` *(N16)* | `8` | Không |
| `1.1.4` | `#4` | `M1` | `@phuonglinn` | `2026-10-13` *(N8)* | `2026-10-22` *(N17)* | `9` | **Có** |
| `1.1.5` | `#5` | `M1` | `@hanguyen58` | `2026-10-22` *(N17)* | `2026-11-01` *(N27)* | `10` | **Có** |
| `1.2.1` | `#6` | `M2` | `@phuonglinn` | `2026-11-01` *(N27)* | `2026-11-20` *(N46)* | `19` | **Có** |
| `1.2.2` | `#7` | `M2` | `@hanguyen58` | `2026-10-15` *(N10)* | `2026-11-02` *(N28)* | `18` | Không |
| `1.2.3` | `#8` | `M2` | `@Ralph6726` | `2026-11-20` *(N46)* | `2026-12-06` *(N62)* | `16` | **Có** |
| `1.2.4` | `#9` | `M2` | `@hanguyen58` | `2026-11-01` *(N27)* | `2026-11-20` *(N46)* | `19` | Không |
| `1.2.5` | `#10` | `M2` | `@Ralph6726` | `2026-12-06` *(N62)* | `2026-12-19` *(N75)* | `13` | **Có** |
| `1.3.1` | `#11` | `M3` | `@Ralph6726` | `2026-12-19` *(N75)* | `2026-12-28` *(N84)* | `9` | **Có** |
| `1.3.2` | `#12` | `M3` | `@Ralph6726` | `2026-12-19` *(N75)* | `2027-01-03` *(N90)* | `15` | Không |
| `1.3.3` | `#13` | `M3` | `@nho-nguyen11` | `2026-12-06` *(N62)* | `2026-12-20` *(N76)* | `14` | Không |
| `1.3.4` | `#14` | `M3` | `@Ralph6726` | `2026-12-28` *(N84)* | `2027-01-06` *(N93)* | `9` | **Có** |
| `1.3.5` | `#15` | `M3` | `@nho-nguyen11` | `2027-01-06` *(N93)* | `2027-01-15` *(N102)* | `9` | **Có** |
| `1.3.6` | `#16` | `M3` | `@truongquocthai-tlu` | `2026-12-07` *(N63)* | `2026-12-17` *(N73)* | `10` | Không |
| `1.3.7` | `#17` | `M3` | `@truongquocthai-tlu` | `2027-01-03` *(N90)* | `2027-01-17` *(N104)* | `14` | Không |
| `1.3.8` | `#18` | `M3` | `@nho-nguyen11` | `2027-01-15` *(N102)* | `2027-01-26` *(N113)* | `11` | **Có** |
| `1.3.9` | `#19` | `M3` | `@hanguyen58` | `2027-01-26` *(N113)* | `2027-02-08` *(N126)* | `13` | **Có** |
| `1.4.1` | `#20` | `M4` | `@phuonglinn` | `2027-01-15` *(N102)* | `2027-01-29` *(N116)* | `14` | Không |
| `1.4.2` | `#21` | `M4` | `@nho-nguyen11` | `2027-01-17` *(N104)* | `2027-01-30` *(N117)* | `13` | Không |
| `1.4.3` | `#22` | `M4` | `@dinhthikieu1405-max` | `2027-01-06` *(N93)* | `2027-01-18` *(N105)* | `12` | Không |
| `1.4.4` | `#23` | `M4` | `@truongquocthai-tlu` | `2026-12-17` *(N73)* | `2026-12-29` *(N85)* | `12` | Không |
| `1.5.1` | `#24` | `M5` | `@hanguyen58` | `2027-02-08` *(N126)* | `2027-02-19` *(N137)* | `11` | **Có** |
| `1.5.2` | `#25` | `M5` | `@Ralph6726` | `2027-02-02` *(N120)* | `2027-02-19` *(N137)* | `17` | Không |
| `1.5.3` | `#26` | `M5` | `@dinhthikieu1405-max` | `2027-02-10` *(N128)* | `2027-03-01` *(N147)* | `19` | **Có** |
| `1.5.4` | `#27` | `M5` | `@phuonglinn` | `2027-03-01` *(N147)* | `2027-03-17` *(N163)* | `16` | **Có** |

---

## 3. Đồng bộ Schedule Baseline lên GitHub Projects Roadmap (Bước 8)

### 3.1. Checklist thao tác đồng bộ trên GitHub Projects `#10` (Bước 8.1)

- [ ] Cập nhật trường `Start Date` và `Target Date` cho 100% Issues WBS Cấp 3 (`#1`–`#27`) khớp tuyệt đối với bảng Schedule Baseline (Mục 2.2).
- [ ] Cập nhật `Due Date` của từng Milestone (`M1`–`M5`) khớp với ngày kết thúc (`EF`) của gói công việc cuối cùng thuộc Milestone đó (`M1`: `2026-11-01`, `M2`: `2026-12-19`, `M3`: `2027-02-08`, `M4`: `2027-01-30`, `M5`: `2027-03-17`).
- [ ] Tạo nhãn (`Label`) `critical-path` với mã màu đỏ `#B91C1C` / `#B60205` và gắn cho 100% GitHub Issues thuộc Đường găng (`TF = 0`: `14` gói).
- [ ] Mở chế độ xem `Roadmap View` trên GitHub Project `#10`, kiểm tra thanh tiến độ hiển thị đầy đủ, chụp ảnh màn hình rõ nét.
- [ ] Chụp/kiểm tra lại ảnh `04-lich-bieu-va-duong-gang/images/roadmap_baseline.png` sau khi nhóm trưởng chốt phương án nén `84` ngày và đồng bộ lại ánh xạ Issue `#1`–`#27` *(hiện đã có ảnh chụp Roadmap mạng gốc ngày 22/12/2026 tại commit `918f22e`)*:

> **Ảnh minh họa GitHub Projects `#10` Roadmap View (đã chèn tại `918f22e`, đang hiển thị lịch tới tháng 03/2027):**
> `![Roadmap Baseline trên GitHub Projects #10](./images/roadmap_baseline.png)`

### 3.2. Nhật ký đối chiếu cập nhật GitHub Issues (Bước 8.2)

> **Cảnh báo sai lệch ánh xạ Issue `#` (phát hiện khi đối chiếu GitHub API ngày `22/12/2026`):** Bộ tài liệu TH4 (`01`, `02`, `03`) đang đánh số tuần tự `1.1.1 → #1` đến `1.5.4 → #27`, dẫn tới các mã Issue Frontend `#16`, `#17`, `#23` trong bảng dưới **không khớp** với Issue thực tế trên repo (`#16` là `1.3.2 [M01] Hồ sơ và tải CV`, `#17` là `1.3.3 [M02] Trích xuất nội dung CV`, `#23` là `1.4.2 [S03–S04]`, còn Issue Frontend thực tế là `#4` – `1.3.8 Tích hợp Frontend web responsive M01–M06`). Chưa cập nhật ngày trên Issues/Project `#10` cho tới khi PM thống nhất bảng ánh xạ và Baseline hợp lệ; trường `Start Date` / `Target Date` trên GitHub Projects `#10` chưa kiểm chứng được qua API công khai.

| Issue `#` | Mã WBS *(theo TH4)* | `Start Date` mạng gốc | `Target Date` mạng gốc | Gắn `critical-path`? | Link Issue / Ghi chú đối chiếu thực tế |
| :---: | :---: | :---: | :---: | :---: | :--- |
| `#1`, `#4`, `#5` | `1.1.1`, `1.1.4`, `1.1.5` | `2026-10-05` – `2026-10-22` | `2026-10-13` – `2026-11-01` | `[x]` Có `[ ]` Không | Chuỗi găng `M1` (`CP1`) *(lưu ý trên GitHub `#1` là `[S01]`, `#4` là `1.3.8 Frontend`, `#5` là `1.2.2`)* |
| `#6`, `#8`, `#10` | `1.2.1`, `1.2.3`, `1.2.5` | `2026-11-01` – `2026-12-06` | `2026-11-20` – `2026-12-19` | `[x]` Có `[ ]` Không | Chuỗi găng `M2` (`CP1`, giãn tuần thi T5–6) |
| `#11`, `#14`, `#15`, `#18`, `#19` | `1.3.1`, `1.3.4`, `1.3.5`, `1.3.8`, `1.3.9` | `2026-12-19` – `2027-01-26` | `2026-12-28` – `2027-02-08` | `[x]` Có `[ ]` Không | Chuỗi găng `M3` lõi AI & bảo mật `M06` (`CP1`) |
| **`#16`** | `1.3.6` *(TH4 ghi Frontend)* | `2026-12-07` | `2026-12-17` | `[ ]` Có `[x]` Không | **Chờ PM chốt ánh xạ:** Trên GitHub `#16` thực tế là `[WBS 1.3.2] [M01] Hồ sơ và tải CV` (`backend`), chưa cập nhật ngày |
| **`#17`** | `1.3.7` *(TH4 ghi Frontend)* | `2027-01-03` | `2027-01-17` | `[ ]` Có `[x]` Không | **Chờ PM chốt ánh xạ:** Trên GitHub `#17` thực tế là `[WBS 1.3.3] [M02] Trích xuất nội dung CV` (`backend`), chưa cập nhật ngày |
| **`#23`** | `1.4.4` *(TH4 ghi Frontend CR)* | `2026-12-17` | `2026-12-29` | `[ ]` Có `[x]` Không | **Chờ PM chốt ánh xạ:** Trên GitHub `#23` thực tế là `[WBS 1.4.2] [S03–S04] Gợi ý sửa CV & dashboard` (`backend`), chưa cập nhật ngày |
| `#24`, `#26`, `#27` | `1.5.1`, `1.5.3`, `1.5.4` | `2027-02-08` – `2027-03-01` | `2027-02-19` – `2027-03-17` | `[x]` Có `[ ]` Không | Chuỗi găng `M5` kiểm thử, báo cáo & bàn giao (`CP1`) |

> **Xác nhận (`@truongquocthai-tlu`):** `[ ]` **Phần đã rà soát:** kiểm chứng nén tiến độ Mục `1.2–1.4`, đối chiếu Mermaid Gantt & mạng gốc `163` ngày ở Mục `2`, và ghi nhận sai lệch ánh xạ Issues `#16`, `#17`, `#23` vs `#4` ở Mục `3.2`. **Phần chờ PM (`@dinhthikieu1405-max`) xử lý:** chốt ánh xạ WBS–Issues ở File `01–02`, phê duyệt Baseline `84` ngày và kiểm chứng trường Date trên Project `#10` *(chờ Thái trực tiếp kiểm tra & tự xác nhận)* | Commit `[task04]`: `______` | Ngày: `__/__/2026`
