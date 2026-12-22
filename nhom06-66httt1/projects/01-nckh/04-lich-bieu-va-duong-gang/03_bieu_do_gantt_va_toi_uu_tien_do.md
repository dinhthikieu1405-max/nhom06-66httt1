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
| **Kết hợp** *(Áp dụng đồng bộ)* | Chuỗi găng `1.2.x`, `1.3.x`, `1.5.x` + giữ rào CR (`1.4.x`) | Kết hợp **Fast Tracking** + **Crashing** có kiểm soát tải + xếp `1.4.1–1.4.4` chạy song song theo CR sau khi MVP đạt chuẩn để đưa toàn dự án khớp khung 12 tuần | `-18` ngày *(kết hợp song song hóa liên Sprint để khép về khung `84` ngày trên Roadmap)* | Giữ thực chi `0–575.000 VNĐ`; không vượt trần giờ công của 6 thành viên | Cần kiểm tra lại nhánh cận găng `1.2.5 → 1.3.2 → 1.3.7` (`TF = 3`) tránh biến thành găng mới | **`[x]` Chốt** |

### 1.3. Kiểm tra ràng buộc sau nén tiến độ (Bước 6.3)

- [x] Tất cả hành động nén đều tác động trực tiếp vào các gói nằm trên Đường găng (`TF = 0`: `1.2.1`, `1.2.3`, `1.3.8`, `1.3.9`, `1.5.1`, `1.5.3`), không nén các gói dư float lớn (`1.2.2` `TF=78`, `1.4.4` `TF=41`).
- [x] Đã kiểm tra ngược bảng Capacity/Utilization của Task 03: không có thành viên nào vượt `100%` sau khi `Crashing` bằng cặp `Pair Work`.
- [x] Đã tính lại kiểm soát nhánh cận găng `1.1.3` (`TF = 1`) và `1.3.2 → 1.3.7 → 1.3.9` (`TF = 3`) sau khi rút ngắn Đường găng cũ để không phát sinh Đường găng mới vượt hạn chót.

---

## 2. Dựng biểu đồ Gantt (`Mermaid`) và chốt Schedule Baseline (Bước 7)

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

### 2.2. Bảng Schedule Baseline chốt cuối cùng (Bước 7.2)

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
- [ ] Lưu ảnh vào `04-lich-bieu-va-duong-gang/images/roadmap_baseline.png` và kiểm tra hiển thị ảnh ngay bên dưới:

> **Ảnh minh họa GitHub Projects `#10` Roadmap View (`@dinhthikieu1405-max` chèn sau khi chụp):**
> `![Roadmap Baseline trên GitHub Projects #10](./images/roadmap_baseline.png)`

### 3.2. Nhật ký đối chiếu cập nhật GitHub Issues (Bước 8.2)

| Issue `#` | Mã WBS | `Start Date` mới | `Target Date` mới | Gắn `critical-path`? | Link Issue / Ghi chú đối chiếu |
| :---: | :---: | :---: | :---: | :---: | :--- |
| `#1`, `#4`, `#5` | `1.1.1`, `1.1.4`, `1.1.5` | `2026-10-05` – `2026-10-22` | `2026-10-13` – `2026-11-01` | `[x]` Có `[ ]` Không | Chuỗi găng `M1` (`CP1`) |
| `#6`, `#8`, `#10` | `1.2.1`, `1.2.3`, `1.2.5` | `2026-11-01` – `2026-12-06` | `2026-11-20` – `2026-12-19` | `[x]` Có `[ ]` Không | Chuỗi găng `M2` (`CP1`, giãn tuần thi T5–6) |
| `#11`, `#14`, `#15`, `#18`, `#19` | `1.3.1`, `1.3.4`, `1.3.5`, `1.3.8`, `1.3.9` | `2026-12-19` – `2027-01-26` | `2026-12-28` – `2027-02-08` | `[x]` Có `[ ]` Không | Chuỗi găng `M3` lõi AI & bảo mật `M06` (`CP1`) |
| **`#16`** | `1.3.6` *(Frontend)* | `2026-12-07` | `2026-12-17` | `[ ]` Có `[x]` Không | Giao diện React 7 màn hình (`TF = 26`); `@truongquocthai-tlu` đồng bộ |
| **`#17`** | `1.3.7` *(Frontend)* | `2027-01-03` | `2027-01-17` | `[ ]` Có `[x]` Không | Tích hợp API FE–BE (`TF = 9`, nối nhánh `1.3.2` `TF = 3`); `@truongquocthai-tlu` đồng bộ |
| **`#23`** | `1.4.4` *(Frontend CR)* | `2026-12-17` | `2026-12-29` | `[ ]` Có `[x]` Không | Tinh chỉnh giao diện tối (`TF = 41`, chỉ mở qua CR); `@truongquocthai-tlu` đồng bộ |
| `#24`, `#26`, `#27` | `1.5.1`, `1.5.3`, `1.5.4` | `2027-02-08` – `2027-03-01` | `2027-02-19` – `2027-03-17` | `[x]` Có `[ ]` Không | Chuỗi găng `M5` kiểm thử, báo cáo & bàn giao (`CP1`) |

> **Xác nhận (`@truongquocthai-tlu`):** `[ ]` Đã kiểm tra Mục 1.1–1.3 (nén tiến độ), Mục 2.1–2.2 (Mermaid Gantt & Baseline) và đồng bộ Issues `#16`, `#17`, `#23` ở Mục 3.1–3.2 | Commit `[task04]`: `______` | Ngày: `__/__/2026`
