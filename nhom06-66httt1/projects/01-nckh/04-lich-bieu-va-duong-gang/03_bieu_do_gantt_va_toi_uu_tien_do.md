# 03 – BIỂU ĐỒ GANTT VÀ TỐI ƯU TIẾN ĐỘ (TASK 04 – CAREERPATH AI)

- **Nhóm / Lớp:** Nhóm 6 (`nhom06-66httt1`) – Lớp `66HTTT1` (`CSE392`)
- **Đề tài:** CareerPath AI – Trợ lý nghề nghiệp thông minh (STT 57)
- **Nhánh làm bài:** `nhom06-66httt1`
- **Ngày bắt đầu dự án (Ngày 0):** `2026-10-05`
- **Hạn chót tham chiếu học phần:** `2026-12-27` (`84` ngày lịch / `12` tuần)
- **Đường găng gốc (`CP1`):** `1.1.1 → 1.1.4 → 1.1.5 → 1.2.1 → 1.2.3 → 1.2.5 → 1.3.1 → 1.3.4 → 1.3.5 → 1.3.8 → 1.3.9 → 1.5.1 → 1.5.3 → 1.5.4`

---

## 1. Giả lập trễ 7 ngày & nén tiến độ (Bước 6)

### 1.1. Kịch bản giả lập bắt buộc (Bước 6.1)
| Thông tin kịch bản giả lập | Nội dung nhóm điền |
| :--- | :--- |
| **Gói găng bị trễ 7 ngày** | `1.5.3` – Hoàn thiện báo cáo NCKH, slide & video (`#26`, `D = 19` ngày, `σ_D = 3.62` ngày — cao nhất trong nhóm gói găng) |
| **Nguyên nhân trễ giả định** | Trùng lịch thi cuối kỳ/bảo vệ (Tuần 11–12), phải sửa lại biểu đồ/số liệu thực nghiệm sau khi chốt demo và thiếu thống nhất phần video trình diễn |
| **Tác động nếu không xử lý** | `T_dự án` tăng từ `163` lên `170` ngày; `D_CP` cộng dồn tăng từ `172` lên `179` ngày; độ lệch chuẩn `σ_CP` giữ ở `8.75` ngày (chưa kể biến động phát sinh); độ lệch so với mốc `84` ngày càng nới rộng |

### 1.2. So sánh Fast Tracking vs Crashing (Bước 6.2)
| Kỹ thuật nén | Gói găng tác động | Giải pháp kỹ thuật cụ thể | Rút ngắn | Tác động Utilization / Chi phí | Rủi ro (Rework / CP mới) | Chọn? |
| :--- | :--- | :--- | :---: | :--- | :--- | :---: |
| **Fast Tracking** *(Song song hóa)* | `1.5.3` (`#26`), `1.3.8` (`#18`), `1.3.9` (`#19`) | Chốt sớm API Contract & bộ mẫu `70` JD / `22` CV để viết nháp báo cáo/slide từ giai đoạn `1.5.1`; chạy song song rà soát lỗi `M06` với hoàn thiện fallback | `-10` ngày | Không tăng giờ công trực tiếp; `0 VNĐ` chi phí thêm | Có thể phát sinh rework nhẹ nếu sửa schema/UI phút cuối | **Có** |
| **Crashing** *(Thêm nguồn lực)* | `1.5.1` (`#24`), `1.2.1` (`#6`), `1.2.3` (`#8`) | Ghép `Pair Work` đúng ma trận Backup chéo (`@phuonglinn` hỗ trợ tài liệu, `@nho-nguyen11` hỗ trợ debug/deploy) | `-8` ngày | Tăng tải tạm thời ở cặp hỗ trợ nhưng vẫn kiểm soát `<= 100%` nhờ bù giờ rảnh | Dễ phát sinh xung đột merge nếu không chia nhánh/issue rõ | **Có** |
| **Kết hợp (Áp dụng cho Baseline)** | Nhóm gói găng `1.2.x`, `1.3.x`, `1.5.x` + rà soát phạm vi CR (`1.4.x`) | Kết hợp **Fast Tracking** (`1.5.3` song song `1.5.1`), **Crashing** có kiểm soát tải + khóa MVP trước khi mở rộng CR | `-18` ngày *(giảm áp lực trễ 7 ngày & đưa khung bàn giao về sát lịch học kỳ)* | Giữ thực chi `0–575.000 VNĐ`; không vượt ngưỡng tải cá nhân của Task 03 | Cần tính lại CPM sau nén để kiểm tra nhánh cận găng `1.3.2 → 1.3.7` (`TF = 3`) | **Chốt** |

### 1.3. Kiểm tra ràng buộc sau nén tiến độ (Bước 6.3)
- [x] Tác động trực tiếp vào các gói có `TF = 0` (`1.5.1`, `1.5.3`, `1.2.1`, `1.2.3`); không nén gói dư float lớn (`1.2.2`, `1.4.4`).
- [x] Kiểm tra ngược Capacity/Utilization ở Task 03: các cặp backup chéo giữ tải trong ngưỡng cho phép (`<= 100%`), không tạo SPOF mới.
- [x] Sau khi rút ngắn chuỗi `1.5.x`, rà soát lại nhánh `1.3.2 → 1.3.7 → 1.3.9` (`TF = 3` ở tệp 02) để tránh biến thành đường găng mới mà không có kế hoạch QA.

---

## 2. Biểu đồ Gantt (Mermaid) & Schedule Baseline (Bước 7)

### 2.1. Biểu đồ Mermaid Gantt (Bước 7.1)
```mermaid
gantt
  title Schedule Baseline - CareerPath AI (nhom06-66httt1)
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
  1.3.6 Frontend React 7 man        :w136, after w125, 10d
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
  1.5.2 Trien khai demo             :w152, 2026-12-10, 17d
  1.5.3 Bao cao, slide & video      :crit, w153, 2026-12-18, 19d
  1.5.4 Nghiem thu & ban giao       :crit, w154, after w153, 16d

  ### 2.2. Bảng Schedule Baseline chốt cuối cùng (Bước 7.2)
| Mã WBS | Issue # | Milestone | Phụ trách (R) | Start Date (offset) | Target Date (offset) | D (ngày) | Đường găng? |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: | :---: |
| `1.1.1` | `#1` | M1 | `@dinhthikieu1405-max` | Ngày `0` | Ngày `8` | `8` | Có |
| `1.1.2` | `#2` | M1 | `@nho-nguyen11` | Ngày `8` | Ngày `19` | `11` | Không |
| `1.1.3` | `#3` | M1 | `@dinhthikieu1405-max` | Ngày `8` | Ngày `16` | `8` | Không |
| `1.1.4` | `#4` | M1 | `@phuonglinn` | Ngày `8` | Ngày `17` | `9` | Có |
| `1.1.5` | `#5` | M1 | `@hanguyen58` | Ngày `17` | Ngày `27` | `10` | Có |
| `1.2.1` | `#6` | M2 | `@phuonglinn` | Ngày `27` | Ngày `46` | `19` | Có |
| `1.2.2` | `#7` | M2 | `@hanguyen58` | Ngày `10` | Ngày `28` | `18` | Không |
| `1.2.3` | `#8` | M2 | `@Ralph6726` | Ngày `46` | Ngày `62` | `16` | Có |
| `1.2.4` | `#9` | M2 | `@hanguyen58` | Ngày `27` | Ngày `46` | `19` | Không |
| `1.2.5` | `#10` | M2 | `@Ralph6726` | Ngày `62` | Ngày `75` | `13` | Có |
| `1.3.1` | `#11` | M3 | `@Ralph6726` | Ngày `75` | Ngày `84` | `9` | Có |
| `1.3.2` | `#12` | M3 | `@Ralph6726` | Ngày `75` | Ngày `90` | `15` | Không |
| `1.3.3` | `#13` | M3 | `@nho-nguyen11` | Ngày `62` | Ngày `76` | `14` | Không |
| `1.3.4` | `#14` | M3 | `@Ralph6726` | Ngày `84` | Ngày `93` | `9` | Có |
| `1.3.5` | `#15` | M3 | `@nho-nguyen11` | Ngày `93` | Ngày `102` | `9` | Có |
| `1.3.6` | `#16` | M3 | `@truongquocthai-tlu` | Ngày `63` | Ngày `73` | `10` | Không |
| `1.3.7` | `#17` | M3 | `@truongquocthai-tlu` | Ngày `90` | Ngày `104` | `14` | Không |
| `1.3.8` | `#18` | M3 | `@nho-nguyen11` | Ngày `102` | Ngày `113` | `11` | Có |
| `1.3.9` | `#19` | M3 | `@hanguyen58` | Ngày `113` | Ngày `126` | `13` | Có |
| `1.4.1` | `#20` | M4 | `@phuonglinn` | Ngày `102` | Ngày `116` | `14` | Không |
| `1.4.2` | `#21` | M4 | `@nho-nguyen11` | Ngày `104` | Ngày `117` | `13` | Không |
| `1.4.3` | `#22` | M4 | `@dinhthikieu1405-max` | Ngày `93` | Ngày `105` | `12` | Không |
| `1.4.4` | `#23` | M4 | `@truongquocthai-tlu` | Ngày `73` | Ngày `85` | `12` | Không |
| `1.5.1` | `#24` | M5 | `@hanguyen58` | Ngày `126` | Ngày `137` | `11` | Có |
| `1.5.2` | `#25` | M5 | `@Ralph6726` | Ngày `120` | Ngày `137` | `17` | Không |
| `1.5.3` | `#26` | M5 | `@dinhthikieu1405-max` | Ngày `128` | Ngày `147` | `19` | Có |
| `1.5.4` | `#27` | M5 | `@phuonglinn` | Ngày `147` | Ngày `163` | `16` | Có |

> **Xác nhận Gantt & Frontend (`@truongquocthai-tlu`):** [ ] Đã đối chiếu Gantt & Issue `#16`, `#17`, `#23` | Commit `[task04]`: `________` | Ngày: `____/____/2026`