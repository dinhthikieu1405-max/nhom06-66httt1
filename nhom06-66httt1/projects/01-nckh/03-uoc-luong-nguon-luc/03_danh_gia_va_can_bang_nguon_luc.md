# 03 – ĐÁNH GIÁ VÀ CÂN BẰNG NGUỒN LỰC DỰ ÁN: CAREERPATH AI

> **Đề tài NCKH (STT 57):** Nghiên cứu và xây dựng AI Agent tư vấn và tìm Job thông minh cho sinh viên mới ra trường  
> **Nguồn số liệu:** Đối chiếu trực tiếp giữa Quỹ giờ khả dụng định mức 12 tuần tại [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md) (**`90.00h/người`**, tổng **`540.00 giờ`** = `12 tuần × 10.0h thô/tuần × 0.75`; quỹ vận hành giảm tải `4` tuần thi `W5–W6`, `W11–W12` là **`492.00 giờ`**) và Tổng giờ công kỳ vọng PERT tại [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) (**`417.67 giờ`** gồm `330.67h` từ 26 gói WBS + `87.00h` từ `HT-01`–`HT-05`, chưa gồm dự phòng `15%` = `62.65 giờ`).  
> **Ngưỡng kiểm soát tải:** `< 60%` = Dư tải | `60%–85%` = Tối ưu | `86%–100%` = Cận biên | `> 100%` = **Quá tải (bắt buộc điều chỉnh)**. Mục tiêu sau cân bằng: **0 người `> 100%`** và chênh lệch Cao nhất – Thấp nhất **`<= 20%`**.

---

## 1. Đánh Giá Cân Bằng Tải Trước Điều Chỉnh *(Khung 12 tuần – Trần `90.00h/người`, Tổng `540.00h`)*

| STT | Thành viên (`Username`) | Vai trò | `Available Hours` (h) | Các gói WBS & Công việc ẩn được giao *(Trước điều chỉnh)* | Tổng `E` được giao (h) | **`Utilization (%)`** | Phân loại trạng thái |
| :-: | :--- | :--- | :---: | :--- | :---: | :---: | :--- |
| 1 | **Đinh Thị Kiều** (`@dinhthikieu1405-max`) | `PM` | `90.00` | `1.1.1 (4.00)`, `1.1.7 (10.33)`, `HT-01 (20.67)` | `35.00` | **`38.89%`** | **Dư tải** *(Under-utilized)* |
| 2 | **Nguyễn Phương Linh** (`@phuonglinn`) | `BA` | `90.00` | `1.1.2 (5.00)`, `1.1.3 (7.00)`, `1.1.4 (6.00)`, `1.1.5 (6.00)`, `1.1.6 (6.00)`, `1.5.3 (10.33)`, `1.5.4 (8.33)`, `HT-05 (17.00)` | `65.67` | **`72.96%`** | **Tối ưu** *(Optimal)* |
| 3 | **Nguyễn Thị Hồng Hà** (`@hanguyen58`) | `BA / QA` | `90.00` | `1.2.2 (14.33)`, `1.5.1 (11.33)`, `1.5.2 (15.67)`, `HT-02 (12.33)` | `53.67` | **`59.63%`** | **Dư tải nhẹ** *(Sát ngưỡng 60%)* |
| 4 | **Hoàng Ngọc Tú** (`@Ralph6726`) | `Backend / AI` | `90.00` | `1.2.1 (14.33)`, `1.2.4 (10.33)`, `1.3.1 (12.33)`, `1.3.2 (11.33)`, `1.3.3 (15.00)`, `1.3.5 (21.33)`, `1.3.6 (21.33)` | `106.00` | **`117.78%`** | **QUÁ TẢI NẶNG** *(Over-allocated > 100%)* |
| 5 | **Nguyễn Nho Nguyên** (`@nho-nguyen11`) | `Fullstack / AI` | `90.00` | `1.3.4 (13.33)`, `1.3.7 (11.33)`, `1.4.1 (16.33)`, `1.4.2 (16.33)`, `1.4.3 (17.33)`, `HT-03 (15.67)` | `90.33` | **`100.37%`** | **QUÁ TẢI** *(Over-allocated > 100%)* |
| 6 | **Trương Quốc Thái** (`@truongquocthai-tlu`) | `Frontend / Dev` | `90.00` | `1.2.3 (14.33)`, `1.3.8 (31.33)`, `HT-04 (21.33)` | `67.00` | **`74.44%`** | **Tối ưu** *(Optimal)* |
| | **TOÀN NHÓM** | **6 người** | **`540.00`** | **26 gói WBS (`330.67h`) + 5 Công việc ẩn (`87.00h`)** | **`417.67`** | **`77.35%`** | **Chênh lệch Max – Min: `78.89%`** *(Bắt buộc cân bằng)* |

**Nhận xét trước điều chỉnh:**
1. **Hai điểm quá tải (`> 100%`):** **Hoàng Ngọc Tú (`@Ralph6726`)** đạt **`117.78%`** (`106.00h / 90.00h`, vượt trần `16.00h`) do ôm trọn kiến trúc Backend/DB, chuẩn bị dữ liệu CV mẫu và cả 3 gói bất định cao (`1.3.3`, `1.3.5`, `1.3.6`); **Nguyễn Nho Nguyên (`@nho-nguyen11`)** đạt **`100.37%`** (`90.33h / 90.00h`, vượt trần `0.33h`) nếu mở toàn bộ 3 gói tùy chọn `1.4.1–1.4.3` (`50.00h`).
2. **Mất cân đối tải (`78.89% > 20%`):** **Kiều (`38.89%`)** đang dư tải đáng kể và **Hà (`59.63%`)** còn khoảng trống chuyên môn QA/Dữ liệu, trong khi nhóm kỹ thuật Backend/AI bị dồn cục. Cần áp dụng `Pair Work` + `Resource Smoothing` / `Leveling` và giữ rào CR cho `1.4.x` để đưa toàn bộ 6 thành viên về vùng an toàn (`0` người `> 100%`, chênh lệch Max–Min `<= 20%`).

---

## 2. Phân Tích Khoảng Trống Kỹ Năng (`Skill Gap`) & Điểm Nghẽn Đơn Điểm (`SPOF`)

| Hạng mục / Gói WBS rủi ro cao | Thành viên bị ảnh hưởng | Phân tích vấn đề (`Skill Gap` / `SPOF`) | Biện pháp khắc phục (`Pair Work` / `Backup` / Quỹ giờ học) |
| :--- | :--- | :--- | :--- |
| **Backend FastAPI, Trích xuất `M02`, Đối chiếu `M04` & AI Grounding `M05`** (`1.3.3`, `1.3.5`, `1.3.6`) | **Hoàng Ngọc Tú (`@Ralph6726`)** | **SPOF + Quá tải (`117.78%`):** Nếu dồn hết `M01–M05` và `1.2.4` cho Tú, khi Tú bận lịch thi sẽ tắc toàn bộ luồng cốt lõi; yêu cầu chống AI bịa đặt (`R02`) và xử lý PDF scan (`M02`) đòi hỏi kinh nghiệm xử lý biên. | **Cặp `Pair Work` Backend/AI:** **Tú (`@Ralph6726`) & Nguyên (`@nho-nguyen11`)** làm dự phòng chéo cho `1.3.1`, `1.3.3`, `1.3.5`, `1.3.6`, `1.3.7`, `1.4.1`; chuyển `1.2.4` sang **Hà + Thái**, san sẻ `1.2.1` với **Kiều**, đưa Tú về **`62.53h` (`69.48%`)**. |
| **Frontend React tích hợp toàn luồng, API `M01` & Bug Fixing** (`1.3.2`, `1.3.8`, `HT-04`) | **Trương Quốc Thái (`@truongquocthai-tlu`)** | **SPOF giao diện + `sigma >= 2.00` (`1.3.8`: `4.00`; `HT-04`: `3.33`):** Chỉ có Thái (`4/5`) và Nguyên (`3/5`) thành thạo React; nhận thêm phối hợp `1.3.2` (`M01`) và kiểm thử `1.5.1`–`1.5.2` khiến tổng tải Thái đạt **`79.48h` (`88.31%`)**. | **Tối ưu phân vai đúng RACI:** Trả `1.2.3` (`14.33h`, chuẩn hóa `70` JD) về **Hà & Linh**; **Cặp `Pair Work` Frontend/QA (`Thái & Hà`)** cho `1.3.8` và `1.5.1–1.5.2`; **Nguyên (`@nho-nguyen11`)** làm `Backup` React & FastAPI (`4.00h` dự phòng học khung API nằm trong đệm cá nhân `10.52h`). |
| **Điều phối Project 12 tuần, Quản trị Git & Hồ sơ NCKH** (`1.1.x`, `1.5.3`, `1.5.4`, `HT-05`) | **Đinh Thị Kiều (`@dinhthikieu1405-max`) & Nguyễn Phương Linh (`@phuonglinn`)** | **Rủi ro lệch đồng bộ tài liệu 12 tuần:** Nếu tách rời quản trị dự án và báo cáo NCKH dễ phát sinh sai lệch số liệu giữa 6 Sprint. | **Cặp `Pair Work` PM/BA:** **Kiều & Linh** phối hợp chặt chẽ ở `1.5.3–1.5.4` (`1.5.4` giữ đúng `A/R` PM); Kiều phối hợp `1.1.7`, `1.2.1`, `1.4.3`; Linh cùng Hà hoàn tất `1.2.2–1.2.3`, đưa tải hai thành viên về **`72.36%`** và **`71.93%`**. |
| **Mở rộng có điều kiện `Should/Could`** (`1.4.1`–`1.4.3`) | **Nguyễn Nho Nguyên (`@nho-nguyen11`)** | **Quá tải (`100.37%`) & Rủi ro token AI:** 3 gói đều có `sigma >= 3.00`; nếu mở sớm khi chưa xong `M01–M06` sẽ dồn tải tuần thi cuối kỳ và tiêu tốn token API của `M05`. | Giữ nguyên rào **Change Request (`05`)**: `1.4.1` (`Nguyên + Tú`), `1.4.2` (`Thái + Linh`), `1.4.3` (`Tú + Kiều`); khóa kích hoạt nếu tiến độ `M01–M06` có nguy cơ vượt mốc `84` ngày; đưa Nguyên về **`74.18h` (`82.43%`)**. |

### 2.1. Chi tiết Skill Gap, SPOF, Pair Work & Backup cho các gói kỹ thuật trọng yếu của Thái (`1.3.2`, `1.3.8`, `HT-04`)
| Gói WBS | Năng lực cần thiết | Điểm Skill Matrix | Skill Gap & SPOF | Pair Work & Backup |
| :-: | :--- | :--- | :--- | :--- |
| **`1.3.2`** (`11.33h`) | FastAPI CRUD (`/api/profiles`, `/api/cvs`), kiểm tra MIME/dung lượng PDF/DOCX. | Python/FastAPI: `3/5`; REST API: `3/5`. | **Skill Gap nhẹ:** Cần làm quen khung `1.3.1` (`4.00h` trích từ đệm cá nhân `10.52h`). | **Pair Work:** `@truongquocthai-tlu` + `@Ralph6726` (`4/5`); **Backup:** `@nho-nguyen11` (`3/5`). |
| **`1.3.8`** (`31.33h`) | React responsive 7 màn hình, nối 6 nhóm API, xử lý tải/rỗng/lỗi. | React/UI: `4/5`; QA: `4/5`. | **SPOF giao diện + `sigma = 4.00`:** Chỉ Thái (`4/5`) và Nguyên (`3/5`) thạo React. | **Pair Work:** `@truongquocthai-tlu` + `@hanguyen58` (`UI 3/5`, `QA 4/5`); **Backup:** `@nho-nguyen11`. |
| **`HT-04`** (`21.33h`) | Debug liên tầng (CORS, API, PDF, fallback AI), kiểm thử hồi quy. | React: `4/5`; FastAPI: `3/5`; QA: `4/5`. | **Rủi ro dồn tải cuối kỳ (`sigma = 3.33`):** Phụ thuộc mật độ lỗi sau `1.5.2`. | Phối hợp `@hanguyen58` khoanh vùng lỗi; `@Ralph6726`/`@nho-nguyen11` hỗ trợ lỗi Backend/AI. |

---

## 3. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu Và Ngân Sách

### 3.1. Khả thi Dữ liệu CV / JD (`Nguyễn Thị Hồng Hà - @hanguyen58` phụ trách đánh giá)
- **Bộ dữ liệu JD (`1.2.3`, `D03`):** Quy mô `60–80` JD mẫu CNTT (trọng tâm `70` JD chuẩn hóa) hoàn toàn khả thi để biên soạn/trích xuất hợp pháp từ nguồn công khai được phép sử dụng trong `14.33 giờ` + `12.33 giờ` làm sạch & gắn nhãn (`HT-02`). Ràng buộc bắt buộc: mọi JD phải có **nguồn** và **ngày thu thập/cập nhật** để triệt tiêu rủi ro `R01`.
- **Bộ dữ liệu CV kiểm thử (`1.2.4`):** Quy mô `20–25` CV giả lập/ẩn danh (`22` CV chuẩn) dạng PDF (có lớp text), DOCX và `6–8` ca tệp lỗi/scan. **Tuyệt đối không dùng CV thật** của sinh viên để bảo đảm tuân thủ quyền riêng tư (`R03`).
> `@hanguyen58` đã kiểm tra và xác nhận khả thi bộ `60–80` JD công khai (kèm nguồn và ngày cập nhật theo `R01`) và `20–25` CV giả lập/ẩn danh (tuyệt đối không dùng CV thật theo `R03`) trong định mức `HT-02`.

### 3.2. Khả thi Hạ tầng tính toán, GPU/Colab, PostgreSQL & API miễn phí (`Hoàng Ngọc Tú - @Ralph6726` & `Nguyễn Nho Nguyên - @nho-nguyen11` phụ trách đánh giá)
- **Phần cứng & GPU:** Vì đề tài **không tự huấn luyện LLM (`W04`)** và **không triển khai Vector DB riêng** mà trích xuất text bằng `PyMuPDF`/`python-docx` và đối chiếu/gọi API, 6 máy tính cá nhân hiện có (`RAM >= 8–16 GB`) hoàn toàn đáp ứng nhu cầu phát triển mà **không cần GPU rời hay thuê máy chủ đắt tiền** (Colab/Kaggle Free chỉ dùng dự phòng `10–20h` nếu thử nghiệm).
- **CSDL & Hosting:** PostgreSQL 15 chạy local qua Docker Compose hoặc sử dụng bản Free Tier (Neon/Supabase; lưu ý Render Free Postgres tự xóa sau 30 ngày nên không dùng xuyên suốt 12 tuần); Frontend React chạy local hoặc Vercel Free Tier.
- **API AI & Rate Limit:** Sử dụng **Gemini API Free Tier** là phương án ưu tiên số 1 (`0 VNĐ`), kèm giới hạn lượt gọi (rate limit) phía Backend FastAPI và cơ chế fallback **rule-based đối chiếu từ khóa CV–JD có căn cứ** khi vượt hạn mức hoặc gián đoạn mạng (`M05` / `R04`).
> `@Ralph6726` đã xác nhận khả thi hạ tầng: không dùng GPU rời (LLM gọi qua API key); PostgreSQL 15 chạy local qua Docker khi phát triển / cloud Free Tier khi demo; Backend Render Free hoặc Docker local, Frontend Vercel Free; phối hợp `@nho-nguyen11`.

### 3.3. Khả thi Ngân sách (`Đinh Thị Kiều - @dinhthikieu1405-max` phụ trách đánh giá)
- Tổng dự toán quy đổi (`29.394.230 VNĐ`, gồm nhân công giả định mức Fresher IT Việt Nam `60.000 VNĐ/h` và `15%` dự phòng) là số liệu thực hành quản lý dự án CNTT; **chi phí tiền mặt thực tế** của nhóm trong 12 tuần chỉ dao động từ **`0` đến tối đa `575.000 VNĐ`** (`~95.833 VNĐ/sinh viên` cho cả học kỳ nếu có mua credit API dự phòng hoặc in ấn) — **hoàn toàn khả thi**.

### 3.4. Tổng hợp trả lời 5 câu hỏi đánh giá khả thi bắt buộc *(theo Mục 10.4 TH3)*
| STT | Câu hỏi đánh giá khả thi | Kết luận & Giải trình | Minh chứng / Dẫn chiếu cụ thể |
| :-: | :--- | :--- | :--- |
| **1** | **Dataset có nguồn tải hợp pháp, giấy phép phù hợp không?** | **Có.** Bộ JD minh họa (`60–80` JD) tự biên soạn hoặc trích từ nguồn công khai hợp lệ (ghi rõ **nguồn** & **ngày**); bộ CV kiểm thử (`20–25` CV) dùng mẫu giả lập/ẩn danh, **tuyệt đối không dùng CV thật** và cấm crawl trái phép. | `01` Mục 3 (`Dữ liệu`); `02` Mục 2 (`1.2.3`, `1.2.4`) & Mục 6.1 (`Data`); file `02_tuyen_bo_pham_vi.md` (`D03`, `R01`, `R03`). |
| **2** | **Số bản ghi đã gán nhãn có phù hợp thời gian không?** | **Phù hợp.** `70` JD mẫu + `22` CV kiểm thử nằm trọn trong `14.33h` (`1.2.3`) + `10.33h` (`1.2.4`) + `12.33h` làm sạch/gắn nhãn (`HT-02`), tổng `37.00h` (trung bình `~24 phút/mẫu`). | `02` Mục 2 (`1.2.3`, `1.2.4`, `HT-02`); `03` Mục 3.1 (xác nhận của `@hanguyen58`). |
| **3** | **GPU/VRAM/RAM có đủ cho huấn luyện thử nghiệm không?** | **Đủ (không cần GPU rời).** Đề tài loại trừ tự huấn luyện LLM (`W04`), chỉ trích xuất văn bản nhẹ và gọi LLM qua API nên `6/6` máy cá nhân (`RAM >= 8–16 GB`) đáp ứng tốt; có sẵn Google Colab/Kaggle Free dự phòng `10–20h`. | `01` Mục 3 (`Máy tính/GPU`, `Cloud/GPU` xác nhận bởi `@Ralph6726`); `02` Mục 6.1 (`Compute`); `03` Mục 3.2. |
| **4** | **API/Hosting có nằm trong ngân sách không?** | **Có.** Phương án chuẩn dùng `Gemini API Free Tier`, `Vercel Free`, `Render Free` / `Local Docker` tốn **`0 VNĐ`**. Ngân sách tối đa dự phòng (`575.000 VNĐ`, gồm `14 USD` API + in ấn + `15%` dự phòng) nằm hoàn toàn trong khả năng sinh viên. | `01` Mục 4; `02` Mục 6.1 (`API`, `Tooling`); `03` Mục 3.3. |
| **5** | **Nếu hết hạn mức miễn phí, phương án thay thế nào đang sẵn sàng?** | **Đã có đủ cho từng nhóm:** (1) API LLM: chuyển sang `OpenAI API` trong hạn mức `14 USD` hoặc fallback **rule-based đối chiếu từ khóa CV–JD có căn cứ**; (2) Hosting: chạy Demo Local bằng Docker/Localhost (`0 VNĐ`); (3) Colab hết giờ: chuyển sang Kaggle Free/CPU cục bộ. | `01` Mục 3 (`Giới hạn & Ràng buộc`); `02` Mục 6.1 (`Phương án thay thế`); Issue `[WBS 1.3.6]` (`M05`). |

---

## 4. Kế Hoạch Cân Bằng Tải Và So Sánh Trước – Sau Điều Chỉnh (Khung 12 Tuần – Trần `90.00h/người`)

### 4.1. Các biện pháp điều chỉnh áp dụng (`Resource Smoothing`, `Pair Work` & `Resource Leveling`)
> **Cam kết kiểm soát phạm vi (Mục 10.2 TH3):** Toàn bộ điều chỉnh dưới đây chỉ dùng **Resource Smoothing**, **Pair Work đúng chuyên môn** và **Resource Leveling** (phân bổ lại người phụ trách & giãn tải tuần thi `W5–W6`, `W11–W12`); **không** cắt giảm Acceptance Criteria tại `02_tuyen_bo_pham_vi.md` và **không** đưa `Out-of-Scope (W01–W04)` vào kế hoạch.

1. **Áp dụng `Pair Work` đúng Skill Matrix cho các gói nặng/bất định cao (`sigma >= 2.00` hoặc `>= 10h`):**
   - Nhóm BA/PM: `1.1.3` (`Hà + Linh`), `1.1.4` (`Tú + Linh`), `1.1.5` (`Nguyên + Linh`), `1.1.6` (`Thái + Linh`), `1.1.7` (`Kiều + Thái`), `1.2.2`–`1.2.3` (`Linh + Hà`), `1.5.3`–`1.5.4` (`Kiều + Linh`).
   - Nhóm Backend/AI: `1.2.1` (`Tú + Kiều`), `1.3.1` (`Tú + Nguyên`), `1.3.2` (`Thái + Tú`), `1.3.3`, `1.3.5`, `1.3.6`, `1.3.7`, `1.4.1` (`Tú + Nguyên`), `1.3.4` (`Nguyên + Hà`).
   - Nhóm Frontend/QA/Mở rộng: `1.2.4` (`Hà + Thái`), `1.3.8` (`Thái + Hà`), `1.4.2` (`Thái + Linh`), `1.4.3` (`Tú + Kiều`), `1.5.1`–`1.5.2` (`Hà + Thái`).
2. **Triệt tiêu 2 điểm quá tải (`Tú 117.78%`, `Nguyên 100.37%`):** Giảm ròng tải của **Tú** (`-43.47h` → `69.48%`) và **Nguyên** (`-16.15h` → `82.43%`), đồng thời nâng tải hợp lý cho **Kiều** (`+30.13h` → `72.36%`), **Hà** (`+17.93h` → `79.56%`) và **Thái** (`+12.48h` → `88.31%`).
3. **Giảm tải tuần thi (`W5–W6`, `W11–W12`) trong lịch biểu Task 04:** Phân bổ lại khối lượng theo ngày trong mô phỏng RCPSP sao cho `8` tuần thường `<= 7.50h/tuần` và `4` tuần thi `<= 5.50h/tuần` (`0/72` ô vượt trần).

### 4.2. Bảng so sánh Trước và Sau điều chỉnh *(đầy đủ 6 thành viên, trần `90.00h/người`, tổng `540.00h`)*

> **Ghi chú đồng bộ:** Tổng giờ `E` sau cân bằng của 6 thành viên khớp 100% với tổng dòng theo từng thành viên của **bảng tải 12 tuần (`W1–W12`)** tại [03_bieu_do_gantt_va_toi_uu_tien_do.md](../04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md).

| STT | Thành viên (`Username`) | `Available` (h) | **Util. Trước** (`E` / `%`) | **Util. Sau** (`E` / `%`) | **Giờ điều chuyển** | Phân bổ vai trò sau cân bằng *(khớp Task 04)* | Trạng thái Sau |
| :-: | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| 1 | **Đinh Thị Kiều** (`@dinhthikieu1405-max`) | `90.00` | `35.00h` / **`38.89%`** | `65.13h` / **`72.36%`** | **`+30.13h`** | `PM` + `Pair Work`: `1.1.1`, `1.1.7`, `1.2.1`, `1.4.3`, `1.5.3`, `1.5.4`, `HT-01` | **Tối ưu (`Optimal`)** |
| 2 | **Nguyễn Phương Linh** (`@phuonglinn`) | `90.00` | `65.67h` / **`72.96%`** | `64.74h` / **`71.93%`** | **`-0.93h`** | `BA` + `Pair Work`: `1.1.2`–`1.1.6`, `1.2.2`, `1.2.3`, `1.4.2`, `1.5.3`, `1.5.4`, `HT-05` | **Tối ưu (`Optimal`)** |
| 3 | **Nguyễn Thị Hồng Hà** (`@hanguyen58`) | `90.00` | `53.67h` / **`59.63%`** | `71.60h` / **`79.56%`** | **`+17.93h`** | `BA/QA` + `Pair Work`: `1.1.3`, `1.2.2`–`1.2.4`, `1.3.4`, `1.3.8`, `1.5.1`, `1.5.2`, `HT-02` | **Tối ưu (`Optimal`)** |
| 4 | **Hoàng Ngọc Tú** (`@Ralph6726`) | `90.00` | `106.00h` / **`117.78%`** | `62.53h` / **`69.48%`** | **`-43.47h`** | `Backend/AI` + `Pair Work`: `1.1.4`, `1.2.1`, `1.3.1`–`1.3.3`, `1.3.5`–`1.3.7`, `1.4.1`, `1.4.3` | **Tối ưu (`Optimal`)** |
| 5 | **Nguyễn Nho Nguyên** (`@nho-nguyen11`) | `90.00` | `90.33h` / **`100.37%`** | `74.18h` / **`82.43%`** | **`-16.15h`** | `Fullstack/AI` + `Pair Work`: `1.1.5`, `1.3.1`, `1.3.3`–`1.3.7`, `1.4.1`, `HT-03` | **Tối ưu (`Optimal`)** |
| 6 | **Trương Quốc Thái** (`@truongquocthai-tlu`) | `90.00` | `67.00h` / **`74.44%`** | `79.48h` / **`88.31%`** | **`+12.48h`** | `Frontend/QA` + `Pair Work`: `1.1.6`, `1.1.7`, `1.2.4`, `1.3.2`, `1.3.8`, `1.4.2`, `1.5.1`, `1.5.2`, `HT-04` | **Cận biên nhẹ (`<= 100%`)** |
| | **TỔNG / CHÊNH LỆCH** | **`540.00`** | **`417.67h` / `77.35%`** | **`417.66h`\* / `77.35%`** | **`0.00h`** | **Chênh lệch trước: `78.89%` → Chênh lệch sau: `18.83%` (`<= 20%`)** | **`0` người `> 100%` – ĐẠT** |

*\*Tổng làm tròn `2` chữ số thập phân từ `417.67h` (chênh `0.01h` do làm tròn từng thành viên).*

### 4.3. Phân tích độ nhạy nguồn lực cá nhân (Kịch bản bổ trợ `8.0–12.0 giờ thô/tuần` cho Thái trong 12 tuần)
> **Lưu ý:** Đây là **phân tích kịch bản bổ trợ** nhằm kiểm tra ngưỡng an toàn quỹ giờ của Thái (`12 tuần`, `Focus Factor = 0.75`), **không** thay đổi số liệu kế hoạch của nhóm (`10.0h thô/tuần`, `90.00h`).

| Giờ thô/tuần | `Available Hours` (`12 × h × 0.75`) | `Util` cơ sở (`79.48h`) | Phân loại cơ sở | `Util` kèm `4.00h` đào tạo (`83.48h`) | Phân loại kèm đào tạo |
| :-: | :---: | :---: | :--- | :---: | :--- |
| `8.0h` | `72.00h` | `110.39%` | **QUÁ TẢI** (`> 100%`) | `115.94%` | **QUÁ TẢI** (`> 100%`) |
| `9.0h` | `81.00h` | `98.12%` | **Cận biên** (`> 85%–100%`) | `103.06%` | **QUÁ TẢI** (`> 100%`) |
| **`10.0h`** *(Kế hoạch)* | **`90.00h`** | **`88.31%`** | **Cận biên nhẹ** (`<= 100%`) | **`92.76%`** | **Cận biên** (`<= 100%`) |
| `11.0h` | `99.00h` | `80.28%` | **Tối ưu** (`60%–85%`) | `84.32%` | **Tối ưu** (`60%–85%`) |
| `12.0h` | `108.00h` | `73.59%` | **Tối ưu** (`60%–85%`) | `77.30%` | **Tối ưu** (`60%–85%`) |

- **Ngưỡng tối thiểu không quá tải (`<= 100%`):** Demand cơ sở của Thái (`79.48h`) cần `>= 8.83h thô/tuần`; kèm `4.00h` đào tạo (`83.48h`) cần `>= 9.28h thô/tuần` — mức cam kết chuẩn **`10.0h thô/tuần` (`90.00h`)** đáp ứng an toàn, không quá tải.

---

## 5. Bảng Dữ Liệu Đồng Bộ Lên GitHub Project #10 *(Khung 12 tuần – `05/10/2026 – 28/12/2026`)*

> **Phụ trách cập nhật Project #10:** **Đinh Thị Kiều (`@dinhthikieu1405-max`)** cập nhật trường `Estimate` (giá trị `E` PERT) và `Start Date` / `Target Date` theo **lịch san tải RCPSP 12 tuần (`6` Sprint × `2` tuần)** lên **26 Issues `#2`–`#27`** trên https://github.com/users/dinhthikieu1405-max/projects/10 sau khi 6/6 thành viên xác nhận xong Task 03 và Task 04. *(Đồng bộ 100% với [03_bieu_do_gantt_va_toi_uu_tien_do.md](../04-lich-bieu-va-duong-gang/03_bieu_do_gantt_va_toi_uu_tien_do.md) Mục 3).*

| Mã WBS | Issue `#` | Tên Issue trên Project #10 | `Estimate` (`E` giờ) | Assignee sau cân bằng (`Pair Work`) | `Start Date` *(Offset)* | `Target Date` *(Offset)* |
| :---: | :---: | :--- | :---: | :--- | :---: | :---: |
| **`1.1.1`** | `#7` | `[WBS 1.1.1] Thiết lập kho GitHub, danh sách nhóm và quy chuẩn Git` | `4.00` | `@dinhthikieu1405-max` | `2026-10-05` *(N0)* | `2026-10-09` *(N4)* |
| **`1.1.2`** | `#8` | `[WBS 1.1.2] Xác định bối cảnh, mục tiêu SMART và stakeholders` | `5.00` | `@phuonglinn` | `2026-10-09` *(N4)* | `2026-10-14` *(N9)* |
| **`1.1.3`** | `#9` | `[WBS 1.1.3] Xây dựng tuyên bố phạm vi, MoSCoW và tiêu chí nghiệm thu` | `7.00` | `@hanguyen58`, `@phuonglinn` | `2026-10-11` *(N6)* | `2026-10-16` *(N11)* |
| **`1.1.4`** | `#3` | `[WBS 1.1.4] Xây dựng WBS 3 cấp và từ điển WBS` | `6.00` | `@Ralph6726`, `@phuonglinn` | `2026-10-13` *(N8)* | `2026-10-18` *(N13)* |
| **`1.1.5`** | `#10` | `[WBS 1.1.5] Xây dựng RACI và cơ chế kiểm soát phạm vi` | `6.00` | `@nho-nguyen11`, `@phuonglinn` | `2026-10-14` *(N9)* | `2026-10-19` *(N14)* |
| **`1.1.6`** | `#11` | `[WBS 1.1.6] Xây dựng quy trình kiểm soát thay đổi và biểu mẫu CR` | `6.00` | `@truongquocthai-tlu`, `@phuonglinn` | `2026-10-15` *(N10)* | `2026-11-02` *(N28)* |
| **`1.1.7`** | `#12` | `[WBS 1.1.7] Lập Gantt, Product Backlog, GitHub Projects và sổ rủi ro` | `10.33` | `@dinhthikieu1405-max`, `@truongquocthai-tlu` | `2026-10-15` *(N10)* | `2026-11-02` *(N28)* |
| **`1.2.1`** | `#6` | `[WBS 1.2.1] Thiết kế kiến trúc logic 5 tầng, PostgreSQL và REST API` | `14.33` | `@Ralph6726`, `@dinhthikieu1405-max` | `2026-10-18` *(N13)* | `2026-10-25` *(N20)* |
| **`1.2.2`** | `#5` | `[WBS 1.2.2] Thiết kế luồng 5 bước và wireframe responsive` | `14.33` | `@phuonglinn`, `@hanguyen58` | `2026-10-16` *(N11)* | `2026-10-24` *(N19)* |
| **`1.2.3`** | `#13` | `[WBS 1.2.3] Chuẩn hóa bộ JD minh họa` | `14.33` | `@hanguyen58`, `@phuonglinn` | `2026-10-23` *(N18)* | `2026-10-31` *(N26)* |
| **`1.2.4`** | `#14` | `[WBS 1.2.4] Chuẩn bị CV mẫu kiểm thử` | `10.33` | `@hanguyen58`, `@truongquocthai-tlu` | `2026-10-19` *(N14)* | `2026-10-29` *(N24)* |
| **`1.3.1`** | `#15` | `[WBS 1.3.1] Khởi tạo Backend, PostgreSQL và hạ tầng` | `12.33` | `@Ralph6726`, `@nho-nguyen11` | `2026-10-22` *(N17)* | `2026-10-30` *(N25)* |
| **`1.3.2`** | `#16` | `[WBS 1.3.2] [M01] Hồ sơ và tải CV` | `11.33` | `@truongquocthai-tlu`, `@Ralph6726` | `2026-10-30` *(N25)* | `2026-11-13` *(N39)* |
| **`1.3.3`** | `#17` | `[WBS 1.3.3] [M02] Trích xuất nội dung CV` | `15.00` | `@Ralph6726`, `@nho-nguyen11` | `2026-10-30` *(N25)* | `2026-11-08` *(N34)* |
| **`1.3.4`** | `#18` | `[WBS 1.3.4] [M03] Danh sách, tìm/lọc và chi tiết JD` | `13.33` | `@nho-nguyen11`, `@hanguyen58` | `2026-10-31` *(N26)* | `2026-11-12` *(N38)* |
| **`1.3.5`** | `#19` | `[WBS 1.3.5] [M04] Đối chiếu CV–JD và gợi ý việc làm` | `21.33` | `@Ralph6726`, `@nho-nguyen11` | `2026-11-07` *(N33)* | `2026-11-22` *(N48)* |
| **`1.3.6`** | `#20` | `[WBS 1.3.6] [M05] AI tư vấn có căn cứ` | `21.33` | `@Ralph6726`, `@nho-nguyen11` | `2026-11-21` *(N47)* | `2026-12-02` *(N58)* |
| **`1.3.7`** | `#21` | `[WBS 1.3.7] [M06] Bảo vệ, kiểm soát truy cập và xóa CV` | `11.33` | `@nho-nguyen11`, `@Ralph6726` | `2026-12-01` *(N57)* | `2026-12-17` *(N73)* |
| **`1.3.8`** | `#4` | `[WBS 1.3.8] Tích hợp Frontend web responsive M01–M06` | `31.33` | `@truongquocthai-tlu`, `@hanguyen58` | `2026-11-17` *(N43)* | `2026-12-04` *(N60)* |
| **`1.4.1`** | `#22` | `[WBS 1.4.1] [S01–S02] Skill Gaps và lộ trình học tập` | `16.33` | `@nho-nguyen11`, `@Ralph6726` | `2026-12-02` *(N58)* | `2026-12-11` *(N67)* |
| **`1.4.2`** | `#23` | `[WBS 1.4.2] [S03–S04] Gợi ý sửa CV và dashboard ứng tuyển` | `16.33` | `@truongquocthai-tlu`, `@phuonglinn` | `2026-11-22` *(N48)* | `2026-12-05` *(N61)* |
| **`1.4.3`** | `#24` | `[WBS 1.4.3] [C01–C04] Tính năng nâng cao ưu tiên thấp` | `17.33` | `@Ralph6726`, `@dinhthikieu1405-max` | `2026-11-22` *(N48)* | `2026-12-05` *(N61)* |
| **`1.5.1`** | `#25` | `[WBS 1.5.1] Thiết kế bộ kịch bản kiểm thử` | `11.33` | `@hanguyen58`, `@truongquocthai-tlu` | `2026-10-28` *(N23)* | `2026-11-18` *(N44)* |
| **`1.5.2`** | `#26` | `[WBS 1.5.2] Thực thi kiểm thử và tổng hợp minh chứng` | `15.67` | `@hanguyen58`, `@truongquocthai-tlu` | `2026-12-11` *(N67)* | `2026-12-20` *(N76)* |
| **`1.5.3`** | `#2` | `[WBS 1.5.3] Biên soạn hướng dẫn sử dụng và vận hành` | `10.33` | `@phuonglinn`, `@dinhthikieu1405-max` | `2026-12-13` *(N69)* | `2026-12-20` *(N76)* |
| **`1.5.4`** | `#27` | `[WBS 1.5.4] Rà soát hồ sơ và bàn giao kết quả học phần` | `8.33` | `@dinhthikieu1405-max`, `@phuonglinn` | `2026-12-20` *(N76)* | `2026-12-26` *(N82)* |

### 5.1. Quy trình bình luận Issue khi thay đổi kế hoạch *(theo Bước 5 – Mục 11 TH3)*
Đối với các gói có điều chỉnh phân công/ước lượng sau cân bằng, khi PM cập nhật `Assignee` / `Estimate` / `Start Date` / `Target Date` trên GitHub Project #10 (view `WBS Mapping`: https://github.com/users/dinhthikieu1405-max/projects/10), đăng bình luận ngắn ngay trên Issue tương ứng theo mẫu:
```text
[Task 03 - Cân bằng nguồn lực 12 tuần (90.00h/người, tổng 540.00h)]
- Lý do điều chỉnh: <VD: Giảm tải @Ralph6726 từ 117.78% xuống 69.48% bằng Pair Work & Resource Smoothing>
- Effort E trước / sau: <VD: 11.33h (Tú) -> 11.33h (Thái + Tú)>
- Người phụ trách mới: <@username1, @username2>
- Ngày cập nhật: <DD/MM/YYYY>
```
