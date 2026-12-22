# 03 – ĐÁNH GIÁ VÀ CÂN BẰNG NGUỒN LỰC DỰ ÁN: CAREERPATH AI

> **Đề tài NCKH (STT 57):** Nghiên cứu và xây dựng AI Agent tư vấn và tìm Job thông minh cho sinh viên mới ra trường  
> **Nguồn số liệu:** Đối chiếu trực tiếp giữa Quỹ giờ khả dụng tại [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md) (`1.080.00 giờ` trong `24 tuần` ở mức `12h/người/tuần`, nâng cấp từ phương án `12 tuần / 513.00 giờ` cũ) và Tổng giờ công kỳ vọng PERT tại [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) (`417.67 giờ` gồm `330.67h` từ 26 gói WBS + `87.00h` từ `HT-01`–`HT-05`, chưa gồm dự phòng `15%` = `62.65 giờ`; riêng `14` ngày đệm cuối kỳ ở TH4 là dự phòng tiến độ, không tính trùng vào `480.32h` dự phòng Effort).
> **Ngưỡng kiểm soát tải:** `< 60%` = Dư tải | `60%–85%` = Tối ưu | `86%–100%` = Cận biên | `> 100%` = **Quá tải (bắt buộc điều chỉnh)**. Mục tiêu sau cân bằng: không ai `> 100%` và chênh lệch Cao nhất – Thấp nhất `<= 20%`.

---

## 1. Đánh Giá Cân Bằng Tải Trước Điều Chỉnh *(Lịch sử khung 12 tuần – `513.00h`, trước khi mở rộng lên 24 tuần / `1.080.00h`)*

> **Lưu ý phương pháp:** Quỹ `85.50h/người` (`12 tuần × 9.5h × 0.75`) ở bảng lịch sử dưới đây **chưa** trừ riêng tuần thi (`4.50 h/w`) và nghỉ Tết 2027; khi đối chiếu sang khung **24 tuần (`1.080.00h`, `12h/w`)** ở Mục `4.4`, nhóm đã tính đủ `4` tuần thi (`4.50 h/w`) và `2` tuần nghỉ Tết (`0.00 h/w`).

| STT | Thành viên (`Username`) | Vai trò | `Available Hours` (h) | Các gói WBS & Công việc ẩn được giao *(Trước điều chỉnh)* | Tổng `E` được giao (h) | **`Utilization (%)`** | Phân loại trạng thái |
| :-: | :--- | :--- | :---: | :--- | :---: | :---: | :--- |
| 1 | **Đinh Thị Kiều** (`@dinhthikieu1405-max`) | `PM` | `85.50` | `1.1.1 (4.00)`, `1.1.7 (10.33)`, `HT-01 (20.67)` | `35.00` | **`40.94%`** | **Dư tải** *(Under-utilized)* |
| 2 | **Nguyễn Phương Linh** (`@phuonglinn`) | `BA` | `85.50` | `1.1.2 (5.00)`, `1.1.3 (7.00)`, `1.1.4 (6.00)`, `1.1.5 (6.00)`, `1.1.6 (6.00)`, `1.5.3 (10.33)`, `1.5.4 (8.33)`, `HT-05 (17.00)` | `65.67` | **`76.80%`** | **Tối ưu** *(Optimal)* |
| 3 | **Nguyễn Thị Hồng Hà** (`@hanguyen58`) | `BA / QA` | `85.50` | `1.2.2 (14.33)`, `1.5.1 (11.33)`, `1.5.2 (15.67)`, `HT-02 (12.33)` | `53.67` | **`62.77%`** | **Tối ưu thấp** *(Còn dư tải)* |
| 4 | **Hoàng Ngọc Tú** (`@Ralph6726`) | `Backend / AI` | `85.50` | `1.2.1 (14.33)`, `1.2.4 (10.33)`, `1.3.1 (12.33)`, `1.3.2 (11.33)`, `1.3.3 (15.00)`, `1.3.5 (21.33)`, `1.3.6 (21.33)` | `106.00` | **`123.98%`** | **QUÁ TẢI NẶNG** *(Over-allocated > 100%)* |
| 5 | **Nguyễn Nho Nguyên** (`@nho-nguyen11`) | `Fullstack / AI` | `85.50` | `1.3.4 (13.33)`, `1.3.7 (11.33)`, `1.4.1 (16.33)`, `1.4.2 (16.33)`, `1.4.3 (17.33)`, `HT-03 (15.67)` | `90.33` | **`105.65%`** | **QUÁ TẢI** *(Over-allocated > 100%)* |
| 6 | **Trương Quốc Thái** (`@truongquocthai-tlu`) | `Frontend / Dev` | `85.50` | `1.2.3 (14.33)`, `1.3.8 (31.33)`, `HT-04 (21.33)` | `67.00` | **`78.36%`** | **Tối ưu** *(Optimal)* |
| | **TOÀN NHÓM** | **6 người** | **`513.00`** | **26 gói WBS (`330.67h`) + 5 Công việc ẩn (`87.00h`)** | **`417.67`** | **`81.42%`** | **Chênh lệch Max – Min: `83.04%`** *(Bắt buộc cân bằng)* |

**Nhận xét trước điều chỉnh:**
1. **Hai điểm quá tải (`> 100%`):** **Hoàng Ngọc Tú (`@Ralph6726`)** đạt **`123.98%`** (`106.00h / 85.50h`, vượt trần `20.50h`) do ôm trọn kiến trúc Backend/DB, chuẩn bị dữ liệu CV mẫu và cả 3 gói bất định cao (`1.3.3`, `1.3.5`, `1.3.6`); **Nguyễn Nho Nguyên (`@nho-nguyen11`)** đạt **`105.65%`** (`90.33h / 85.50h`, vượt trần `4.83h`) nếu mở toàn bộ 3 gói tùy chọn `1.4.1–1.4.3` (`50.00h`).
2. **Mất cân đối tải (`83.04% > 20%`):** **Kiều (`40.94%`)** đang dư tải đáng kể và **Hà (`62.77%`)** còn khoảng trống chuyên môn QA/Dữ liệu, trong khi nhóm kỹ thuật Backend/AI bị dồn cục. Cần điều chuyển công việc và khóa rào CR cho `1.4.x` để đưa toàn bộ 6 thành viên về vùng tối ưu `65%–85%`.

---

## 2. Phân Tích Khoảng Trống Kỹ Năng (`Skill Gap`) & Điểm Nghẽn Đơn Điểm (`SPOF`)

| Hạng mục / Gói WBS rủi ro cao | Thành viên bị ảnh hưởng | Phân tích vấn đề (`Skill Gap` / `SPOF`) | Biện pháp khắc phục (`Pair Work` / `Backup` / Quỹ giờ học) |
| :--- | :--- | :--- | :--- |
| **Backend FastAPI, Trích xuất `M02`, Đối chiếu `M04` & AI Grounding `M05`** (`1.3.3`, `1.3.5`, `1.3.6`) | **Hoàng Ngọc Tú (`@Ralph6726`)** | **SPOF + Quá tải (`123.98%`):** Nếu dồn hết `M01–M05` và `1.2.4` cho Tú, khi Tú bận lịch thi sẽ tắc toàn bộ luồng cốt lõi; yêu cầu chống AI bịa đặt (`R02`) và xử lý PDF scan (`M02`) đòi hỏi kinh nghiệm xử lý biên. | **Cặp `Pair Work` Backend/AI:** **Tú (`@Ralph6726`) & Nguyên (`@nho-nguyen11`)** làm dự phòng chéo; chuyển `1.2.4` (`10.33h`) sang **Hà (`@hanguyen58`)**, chuyển `1.3.2` (`M01`, `11.33h`) sang **Thái (`@truongquocthai-tlu`)** và san sẻ `4.33h` rà đặc tả `1.2.1` sang **Kiều (`@dinhthikieu1405-max`)**, giảm tải cho Tú `-26.00h` về `93.57%` rồi phân tách tiếp `7.33h` hỗ trợ kiểm thử/tích hợp lõi sang **Nguyên** hoặc **Kiều** để đưa Tú xuống `85.00%` (`72.67h`). |
| **Frontend React tích hợp toàn luồng, API `M01` & Bug Fixing** (`1.3.2`, `1.3.8`, `HT-04`) | **Trương Quốc Thái (`@truongquocthai-tlu`)** | **SPOF giao diện + `sigma >= 2.00` (`1.3.8`: `4.00`; `HT-04`: `3.33`):** Chỉ có Thái (`4/5`) và Nguyên (`3/5`) thành thạo React; nhận thêm `1.3.2` (`11.33h`) làm tổng tải đạt `91.61%` (nếu giữ nguyên `1.2.3`) hoặc **`74.85%` (`64.00h`)** khi chuyển `1.2.3` (`14.33h`) về đúng `R` trong RACI là **Linh & Hà**. | **Tối ưu phân vai đúng RACI:** Trả `1.2.3` (`14.33h`, chuẩn hóa `70` JD) về **Hà (`@hanguyen58`)** (`8.33h`) và **Linh (`@phuonglinn`)** (`6.00h`), giúp Thái nhận `1.3.2` (`11.33h`) mà tổng tải chỉ ở mức **`74.85%` (`64.00h / 85.50h`)**. **Cặp `Pair Work` Frontend/QA (`Thái & Hà`)** rà soát UI/UX sớm; **Nguyên (`@nho-nguyen11`)** làm `Backup` React & FastAPI (`4.00h` dự phòng học khung API nằm gọn trong quỹ đệm `21.50h` cá nhân). |
| **Điều phối Project 12 tuần, Quản trị Git & Hồ sơ NCKH** (`1.1.x`, `1.5.3`, `1.5.4`, `HT-05`) | **Đinh Thị Kiều (`@dinhthikieu1405-max`) & Nguyễn Phương Linh (`@phuonglinn`)** | **Rủi ro lệch đồng bộ tài liệu 12 tuần:** Nếu tách rời quản trị dự án và báo cáo NCKH dễ phát sinh sai lệch số liệu giữa các Sprint. | **Cặp `Pair Work` PM/BA:** **Kiều (`@dinhthikieu1405-max`) & Linh (`@phuonglinn`)** phối hợp chặt chẽ (`1.5.4` trả về Kiều làm `A/R`, Kiều tham gia rà đặc tả `1.2.1` và điều phối CR `1.4.3`; Linh cùng Hà chuẩn hóa dữ liệu JD `1.2.3`). |
| **Mở rộng có điều kiện `Should/Could`** (`1.4.1`–`1.4.3`) | **Nguyễn Nho Nguyên (`@nho-nguyen11`)** | **Quá tải (`105.65%`) & Rủi ro token AI:** 3 gói đều có `sigma >= 3.00`; nếu mở sớm sẽ vượt trần `85.50h` của Nguyên và tiêu tốn token API của `M05`. | Giữ nguyên rào **Change Request (`05`)**: không triển khai `1.4.x` trước Tuần 9 khi `M01–M06` đạt 100% kiểm thử; tách `12.33h` của `1.4.3` sang **Hà (`7.33h`)** và **Kiều (`5.00h`)** để đưa Nguyên về **`91.23%` (`78.00h`, và chỉ `33.00h` = `38.60%` cho phần lõi MVP)**. |

### 2.1. Chi tiết Skill Gap, SPOF, Pair Work & Backup cho các gói kỹ thuật trọng yếu của Thái (`1.3.2`, `1.3.8`, `HT-04`)
| Gói WBS | Năng lực cần thiết | Điểm Skill Matrix | Skill Gap & SPOF | Pair Work & Backup |
| :-: | :--- | :--- | :--- | :--- |
| **`1.3.2`** (`11.33h`) | FastAPI CRUD (`/api/profiles`, `/api/cvs`), kiểm tra MIME/dung lượng PDF/DOCX. | Python/FastAPI: `3/5`; REST API: `3/5`. | **Skill Gap nhẹ:** Cần làm quen khung `1.3.1` (`4.00h` trích từ đệm cá nhân `21.50h`). | **Pair Work:** `@Ralph6726` (`4/5`) + `@truongquocthai-tlu`; **Backup:** `@nho-nguyen11` (`3/5`). |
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
- **CSDL & Hosting:** PostgreSQL 15 chạy local qua Docker Compose hoặc sử dụng bản Free Tier (Supabase/Neon/Render); Frontend React chạy local hoặc Vercel Free Tier. Đảm bảo không phát sinh chi phí cố định bắt buộc.
- **API AI & Rate Limit:** Sử dụng **Gemini API Free Tier** là phương án ưu tiên số 1 (`0 VNĐ`), kèm giới hạn lượt gọi (rate limit) phía Backend FastAPI và cơ chế fallback **rule-based đối chiếu từ khóa CV–JD có căn cứ** khi vượt hạn mức hoặc gián đoạn mạng (`M05` / `R04`).
> `@Ralph6726` đã xác nhận khả thi hạ tầng: không dùng GPU rời (LLM gọi qua API key); PostgreSQL 15 chạy local qua Docker khi phát triển / cloud Free Tier khi demo; Backend Render Free hoặc Docker local, Frontend Vercel Free; phối hợp `@nho-nguyen11`.

### 3.3. Khả thi Ngân sách (`Đinh Thị Kiều - @dinhthikieu1405-max` phụ trách đánh giá)
- Tổng dự toán quy đổi (`29.394.230 VNĐ`, gồm nhân công giả định mức Fresher IT Việt Nam `60.000 VNĐ/h` và `15%` dự phòng) là số liệu thực hành quản lý dự án CNTT; **chi phí tiền mặt thực tế** của nhóm trong 12 tuần chỉ dao động từ **`0` đến tối đa `575.000 VNĐ`** (`~95.800 VNĐ/sinh viên` cho cả học kỳ nếu có mua credit API dự phòng hoặc in ấn) — **hoàn toàn khả thi**.

### 3.4. Tổng hợp trả lời 5 câu hỏi đánh giá khả thi bắt buộc *(theo Mục 10.4 TH3)*
| STT | Câu hỏi đánh giá khả thi | Kết luận & Giải trình | Minh chứng / Dẫn chiếu cụ thể |
| :-: | :--- | :--- | :--- |
| **1** | **Dataset có nguồn tải hợp pháp, giấy phép phù hợp không?** | **Có.** Bộ JD minh họa (`60–80` JD) tự biên soạn hoặc trích từ nguồn công khai hợp lệ (ghi rõ **nguồn** & **ngày**); bộ CV kiểm thử (`20–25` CV) dùng mẫu giả lập/ẩn danh, **tuyệt đối không dùng CV thật** và cấm crawl trái phép. | `01` Mục 3 (`Dữ liệu`); `02` Mục 2 (`1.2.3`, `1.2.4`) & Mục 6.1 (`Data`); file `02_tuyen_bo_pham_vi.md` (`D03`, `R01`, `R03`). |
| **2** | **Số bản ghi đã gán nhãn có phù hợp thời gian không?** | **Phù hợp.** `70` JD mẫu + `22` CV kiểm thử nằm trọn trong `14.33h` (`1.2.3`) + `10.33h` (`1.2.4`) + `12.33h` làm sạch/gắn nhãn (`HT-02`), tổng `37.00h` (trung bình `~24 phút/mẫu`). | `02` Mục 2 (`1.2.3`, `1.2.4`, `HT-02`); `03` Mục 3.1 (xác nhận của `@hanguyen58`). |
| **3** | **GPU/VRAM/RAM có đủ cho huấn luyện thử nghiệm không?** | **Đủ (không cần GPU rời).** Đề tài loại trừ tự huấn luyện LLM (`W04`), chỉ trích xuất văn bản nhẹ và gọi LLM qua API nên `6/6` máy cá nhân (`RAM >= 8–16 GB`) đáp ứng tốt; có sẵn Google Colab/Kaggle Free dự phòng `10–20h`. | `01` Mục 3 (`Máy tính/GPU`, `Cloud/GPU` xác nhận bởi `@Ralph6726`); `02` Mục 6.1 (`Compute`); `03` Mục 3.2. |
| **4** | **API/Hosting có nằm trong ngân sách không?** | **Có.** Phương án chuẩn dùng `Gemini API Free Tier`, `Vercel Free`, `Render Free` / `Local Docker` tốn **`0 VNĐ`**. Ngân sách tối đa dự phòng (`575.000 VNĐ`, gồm `14 USD` API + in ấn + `15%` dự phòng) nằm hoàn toàn trong khả năng sinh viên. | `01` Mục 4; `02` Mục 6.1 (`API`, `Tooling`); `03` Mục 3.3. |
| **5** | **Nếu hết hạn mức miễn phí, phương án thay thế nào đang sẵn sàng?** | **Đã có đủ cho từng nhóm:** (1) API LLM: chuyển sang `OpenAI API` trong hạn mức `14 USD` hoặc fallback **rule-based đối chiếu từ khóa CV–JD có căn cứ**; (2) Hosting: chạy Demo Local bằng Docker/Localhost (`0 VNĐ`); (3) Colab hết giờ: chuyển sang Kaggle Free/CPU cục bộ. | `01` Mục 3 (`Giới hạn & Ràng buộc`); `02` Mục 6.1 (`Phương án thay thế`); Issue `[WBS 1.3.6]` (`M05`). |

---

## 4. Kế Hoạch Cân Bằng Tải Và So Sánh Trước – Sau Điều Chỉnh (Khung 12 Tuần)

### 4.1. Các biện pháp điều chỉnh áp dụng (`Resource Smoothing` & `Resource Leveling`)
> **Cam kết kiểm soát phạm vi (Mục 10.2 TH3):** Toàn bộ điều chỉnh dưới đây chỉ dùng **Resource Smoothing** và **Resource Leveling** (điều chuyển nhân sự/giãn mốc gói tùy chọn `1.4.x`); **không** cắt giảm Acceptance Criteria tại `02_tuyen_bo_pham_vi.md` và **không** đưa `Out-of-Scope (W01–W04)` vào kế hoạch.

1. **Điều chuyển `1.2.4` (`10.33h`, Chuẩn bị bộ CV mẫu kiểm thử) & `8.33h` của `1.2.3` (Chuẩn hóa `70` JD) sang Hà (`@hanguyen58`):** Chuyển `1.2.4` (`10.33h`) từ **Tú** và `8.33h` trong `1.2.3` từ **Thái** sang **Hà** (`6.00h` còn lại của `1.2.3` chuyển sang **Linh** đúng theo vai trò `R: Linh, Hà` trong RACI `04`).
2. **Điều chuyển `1.3.2` (`11.33h`, Hồ sơ & tải CV `M01`) từ Tú sang Thái (`@truongquocthai-tlu`):** Giảm tải lõi Backend cho **Tú** (`-11.33h`), trong khi **Thái** sau khi bàn giao `1.2.3` chỉ tăng ròng `-3.00h` về mức tối ưu **`74.85%` (`64.00h`)**.
3. **San sẻ rà soát đặc tả `1.2.1` (`4.33h` trong `14.33h`) & hỗ trợ kiểm thử tích hợp `1.3.1` (`7.33h` trong `12.33h`) của Tú:** **Kiều (`@dinhthikieu1405-max`)** nhận `4.33h` kiểm tra chéo đặc tả 6 nhóm API trong `1.2.1` (`Tú` giữ `10.00h`), đồng thời **Kiều** phối hợp dựng hạ tầng Docker/môi trường `.env` (`7.33h` trong `1.3.1`, `Tú` giữ `5.00h` khung FastAPI/SQLAlchemy) — đưa **Tú** từ `123.98%` xuống **`85.00%` (`72.67h`)**.
4. **Phân tách và giãn tiến độ gói `1.4.3` (`17.33h`, `C01–C04` – chỉ mở qua CR):** Nếu kích hoạt qua CR sau Tuần 9, **Hà (`@hanguyen58`)** nhận `7.33h` thống kê xu hướng JD (`C04`), **Kiều (`@dinhthikieu1405-max`)** nhận `5.00h` đánh giá CR/điều phối `C01–C04`, **Nguyên (`@nho-nguyen11`)** giữ `5.00h` khung kỹ thuật *(giãn toàn bộ `1.4.x` sang Tuần 10–11 sau khi `M01–M06` đạt 100%; đưa **Nguyên** từ `105.65%` xuống **`91.23%` (`78.00h`)** nếu mở CR, và chỉ **`33.00h` (`38.60%`)** ở phần lõi MVP)*.
5. **Trả gói `1.5.4` (`8.33h`, Rà soát đồng bộ & bàn giao) về đúng vai trò `PM`:** Chuyển từ **Linh (`@phuonglinn`)** sang **Kiều (`@dinhthikieu1405-max`)** đúng theo `A/R` trong RACI `04`.

### 4.2. Bảng so sánh Trước và Sau điều chỉnh *(đầy đủ 6 thành viên, quỹ `85.50h/người`, tổng `513.00h`)*

| STT | Thành viên (`Username`) | `Available` (h) | **Util. Trước** (`E` / `%`) | **Util. Sau** (`E` / `%`) | **Giờ điều chuyển** | Cách xử lý & Phân bổ sau cân bằng | Trạng thái Sau |
| :-: | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| 1 | **Đinh Thị Kiều** (`@dinhthikieu1405-max`) | `85.50` | `35.00h` / **`40.94%`** | `60.00h` / **`70.18%`** | **`+25.00h`** | `Resource Smoothing`: nhận `1.5.4` (`8.33h` từ Linh), `1.2.1` review (`4.33h` từ Tú), `1.3.1` hạ tầng (`7.33h` từ Tú), `1.4.3` CR (`5.00h` từ Nguyên). | **Tối ưu (`Optimal`)** |
| 2 | **Nguyễn Phương Linh** (`@phuonglinn`) | `85.50` | `65.67h` / **`76.80%`** | `63.33h` / **`74.07%`** | **`-2.33h`** | `Resource Smoothing`: chuyển `1.5.4` (`8.33h`) về `A/R` Kiều; nhận `6.00h` chuẩn hóa nội dung JD (`1.2.3`) từ Thái. | **Tối ưu (`Optimal`)** |
| 3 | **Nguyễn Thị Hồng Hà** (`@hanguyen58`) | `85.50` | `53.67h` / **`62.77%`** | `79.67h` / **`93.18%`** *(lõi: `72.33h` / `84.60%`)* | **`+26.00h`** | `Resource Smoothing`: nhận `1.2.4` (`10.33h` từ Tú), `8.33h` dữ liệu JD (`1.2.3` từ Thái) và `7.33h` phần `C04` của `1.4.3` (chỉ mở qua CR). | **Tối ưu phần lõi (`84.60%`)** |
| 4 | **Hoàng Ngọc Tú** (`@Ralph6726`) | `85.50` | `106.00h` / **`123.98%`** | `72.67h` / **`85.00%`** | **`-33.33h`** | `Resource Smoothing`: chuyển `1.2.4` (`10.33h`) sang Hà, `1.3.2` (`11.33h`) sang Thái, `1.2.1` (`4.33h`) & `1.3.1` (`7.33h`) sang Kiều. | **Tối ưu (`Optimal`)** |
| 5 | **Nguyễn Nho Nguyên** (`@nho-nguyen11`) | `85.50` | `90.33h` / **`105.65%`** | `78.00h` / **`91.23%`** *(lõi: `33.00h` / `38.60%`)* | **`-12.33h`** | `Smoothing` + `Leveling`: tách `12.33h` của `1.4.3` sang Hà & Kiều; giãn `1.4.x` sang Tuần 10–11 sau khi `M01–M06` đạt 100%. | **Tối ưu (`<= 91.23%`)** |
| 6 | **Trương Quốc Thái** (`@truongquocthai-tlu`) | `85.50` | `67.00h` / **`78.36%`** | `64.00h` / **`74.85%`** | **`-3.00h`** | `Resource Smoothing`: chuyển `1.2.3` (`14.33h`) về Hà/Linh; nhận `1.3.2` (`M01`, `11.33h` từ Tú) kèm `Pair Work` với Tú/Nguyên. | **Tối ưu (`Optimal`)** |
| | **TỔNG / CHÊNH LỆCH** | **`513.00`** | **`417.67h` / `81.42%`** | **`417.67h` / `81.42%`** | **`0.00h`** | **Chênh lệch trước: `83.04%` → Chênh lệch sau (phần lõi MVP): `14.42%` (`<= 20%`)** | **0 người > 100% – ĐẠT** |

### 4.3. Phân tích độ nhạy nguồn lực cá nhân (Kịch bản bổ trợ `7.5–11.5 giờ thô/tuần` cho Thái trong 12 tuần)
> **Lưu ý:** Đây là **phân tích kịch bản bổ trợ** nhằm kiểm tra ngưỡng an toàn quỹ giờ của Thái (`12 tuần`, `Focus Factor = 0.75`), **không** thay đổi số liệu kế hoạch của nhóm (`9.50h thô/tuần`, `85.50h`).

| Giờ thô/tuần | `Available Hours` (`12 × h × 0.75`) | `Util` cơ sở (`64.00h`) | Phân loại cơ sở | `Util` kèm `4.00h` đào tạo (`68.00h`) | Phân loại kèm đào tạo |
| :-: | :---: | :---: | :--- | :---: | :--- |
| `7.5h` | `67.50h` | `94.81%` | **Cận biên** (`> 85%–100%`) | `100.74%` | **QUÁ TẢI** (`> 100%`) |
| `8.5h` | `76.50h` | `83.66%` | **Tối ưu** (`60%–85%`) | `88.89%` | **Cận biên** (`> 85%–100%`) |
| **`9.5h`** *(Kế hoạch)* | **`85.50h`** | **`74.85%`** | **Tối ưu** (`60%–85%`) | **`79.53%`** | **Tối ưu** (`60%–85%`) |
| `10.5h` | `94.50h` | `67.72%` | **Tối ưu** (`60%–85%`) | `71.96%` | **Tối ưu** (`60%–85%`) |
| `11.5h` | `103.50h` | `61.84%` | **Tối ưu** (`60%–85%`) | `65.70%` | **Tối ưu** (`60%–85%`) |

- **Ngưỡng tối thiểu không quá tải (`<= 100%`):** Demand cơ sở (`64.00h`) cần `>= 7.11h thô/tuần`; kèm `4.00h` đào tạo (`68.00h`) cần `>= 7.56h thô/tuần`.
- **Ngưỡng tối thiểu duy trì tải tối ưu (`<= 85%`):** Demand cơ sở cần `>= 8.37h thô/tuần`; kèm `4.00h` đào tạo cần `>= 8.89h thô/tuần` — mức cam kết `9.50h thô/tuần` (`85.50h`) hoàn toàn an toàn.

### 4.4. Bảng tổng hợp Nguồn lực sau đồng bộ khung `24` tuần (`12.0h/tuần`, `180.00h/người`, `1.080.00h` toàn nhóm)

Khi chuyển từ `12` tuần (`9.5h/w`, `513.00h`) sang **`24` tuần (`12.0h/w`, `180.00h/người` gồm `18` tuần thường × `9.00h` + `4` tuần thi × `4.50h` + `2` tuần Tết × `0.00h`)** và áp dụng `Pair Work` cho `1.2.2`, `1.2.4`, `1.3.3`, `1.3.5`, `1.3.6`, `1.4.1`–`1.4.3`, `1.5.2`:

| STT | Thành viên (`Username`) | `Available` 24 tuần (h) | Tổng `E` giao (`26` WBS + `5` HT) | **`Utilization (%)`** | Chênh lệch & Trạng thái |
| :-: | :--- | :---: | :---: | :---: | :--- |
| 1 | **Đinh Thị Kiều** (`@dinhthikieu1405-max`) | `180.00` | `65.33h` | **`36.29%`** | Cân bằng theo tuần (`0` tuần `> 100%`) |
| 2 | **Nguyễn Phương Linh** (`@phuonglinn`) | `180.00` | `67.33h` | **`37.41%`** | Cân bằng theo tuần (`0` tuần `> 100%`) |
| 3 | **Nguyễn Thị Hồng Hà** (`@hanguyen58`) | `180.00` | `78.82h` | **`43.79%`** | Cân bằng theo tuần (`0` tuần `> 100%`) |
| 4 | **Hoàng Ngọc Tú** (`@Ralph6726`) | `180.00` | `53.32h` | **`29.62%`** | Cân bằng theo tuần (`0` tuần `> 100%`) |
| 5 | **Nguyễn Nho Nguyên** (`@nho-nguyen11`) | `180.00` | `80.32h` | **`44.62%`** | Cân bằng theo tuần (`0` tuần `> 100%`) |
| 6 | **Trương Quốc Thái** (`@truongquocthai-tlu`) | `180.00` | `72.49h` | **`40.27%`** | Cân bằng theo tuần (`0` tuần `> 100%`) |
| | **TOÀN NHÓM** | **`1.080.00`** | **`417.67h`** *(làm tròn `417.61h`)* | **`38.67%`** | **Max–Min: `15.00% <= 20%`, `0` tuần quá tải** |

---

## 5. Bảng Dữ Liệu Đồng Bộ Lên GitHub Project #10 *(Lịch sử 12 tuần; khung `24` tuần xem TH4 File `03` Mục `3`)*

> **Phụ trách cập nhật Project #10:** **Đinh Thị Kiều (`@dinhthikieu1405-max`)** cập nhật trường `Estimate` (theo giá trị `E` PERT mới) và `Start Date` / `Target Date` theo khung **12 tuần (6 Sprint × 2 tuần)** lên 26 Issues trên https://github.com/users/dinhthikieu1405-max/projects/10 sau khi 6 thành viên xác nhận xong số liệu Task 03.

| Mã WBS | Tên Issue trên Project #10 | `Estimate` (`E` giờ) | Assignee chính sau cân bằng | `Start Date` *(dự kiến)* | `Target Date` *(dự kiến)* | Ghi chú đồng bộ |
| :---: | :--- | :---: | :--- | :---: | :---: | :--- |
| **`1.1.1`** | `[WBS 1.1.1] Thiết lập kho GitHub, danh sách nhóm và quy chuẩn Git` | `4.00` | `@dinhthikieu1405-max` | Tuần 1 | Tuần 1 | Đã hoàn thành (`Done`) |
| **`1.1.2`** | `[WBS 1.1.2] Xác định bối cảnh, mục tiêu SMART và stakeholders` | `5.00` | `@phuonglinn` | Tuần 1 | Tuần 1 | Đồng bộ từ Task 01 |
| **`1.1.3`** | `[WBS 1.1.3] Xây dựng tuyên bố phạm vi, MoSCoW và tiêu chí nghiệm thu` | `7.00` | `@phuonglinn` / `@hanguyen58` | Tuần 1 | Tuần 1 | Đồng bộ từ Task 01 |
| **`1.1.4`** | `[WBS 1.1.4] Xây dựng WBS 3 cấp và từ điển WBS` | `6.00` | `@phuonglinn` / `@Ralph6726` | Tuần 1 | Tuần 2 | Đồng bộ từ Task 01 |
| **`1.1.5`** | `[WBS 1.1.5] Xây dựng RACI và cơ chế kiểm soát phạm vi` | `6.00` | `@phuonglinn` / `@nho-nguyen11` | Tuần 1 | Tuần 2 | Đồng bộ từ Task 01 |
| **`1.1.6`** | `[WBS 1.1.6] Xây dựng quy trình kiểm soát thay đổi và biểu mẫu CR` | `6.00` | `@phuonglinn` / `@truongquocthai-tlu` | Tuần 2 | Tuần 2 | Đồng bộ từ Task 01 |
| **`1.1.7`** | `[WBS 1.1.7] Lập Gantt, Product Backlog, GitHub Projects và sổ rủi ro` | `10.33` | `@dinhthikieu1405-max` | Tuần 2 | Tuần 2 | Bao gồm cấu hình TH2 & Task 03 (12 tuần) |
| **`1.2.1`** | `[WBS 1.2.1] Thiết kế kiến trúc logic 5 tầng, PostgreSQL và REST API` | `14.33` | `@Ralph6726` *(10.00h)*, `@dinhthikieu1405-max` *(4.33h)* | Tuần 3 | Tuần 3 | Phối hợp chốt đặc tả API & ERD |
| **`1.2.2`** | `[WBS 1.2.2] Thiết kế luồng 5 bước và wireframe responsive` | `14.33` | `@hanguyen58` | Tuần 3 | Tuần 4 | Đủ 7 màn hình + trạng thái tải/lỗi |
| **`1.2.3`** | `[WBS 1.2.3] Chuẩn hóa bộ JD minh họa` | `14.33` | `@hanguyen58` *(8.33h)*, `@phuonglinn` *(6.00h)* | Tuần 3 | Tuần 4 | `60–80` JD có nguồn & ngày cập nhật |
| **`1.2.4`** | `[WBS 1.2.4] Chuẩn bị CV mẫu kiểm thử` | `10.33` | `@hanguyen58` | Tuần 3 | Tuần 4 | `20–25` CV ẩn danh + `6–8` ca lỗi |
| **`1.3.1`** | `[WBS 1.3.1] Khởi tạo Backend, PostgreSQL và hạ tầng` | `12.33` | `@dinhthikieu1405-max` *(7.33h)*, `@Ralph6726` *(5.00h)* | Tuần 4 | Tuần 4 | Docker Compose, PostgreSQL & FastAPI |
| **`1.3.2`** | `[WBS 1.3.2] [M01] Hồ sơ và tải CV` | `11.33` | `@truongquocthai-tlu` | Tuần 4 | Tuần 5 | Chuyển từ Tú → Thái khi cân bằng tải |
| **`1.3.3`** | `[WBS 1.3.3] [M02] Trích xuất nội dung CV` | `15.00` | `@Ralph6726` | Tuần 5 | Tuần 6 | Cảnh báo `[!]` `sigma = 2.33` |
| **`1.3.4`** | `[WBS 1.3.4] [M03] Danh sách, tìm/lọc và chi tiết JD` | `13.33` | `@nho-nguyen11` | Tuần 5 | Tuần 6 | Hiển thị nguồn & ngày JD |
| **`1.3.5`** | `[WBS 1.3.5] [M04] Đối chiếu CV–JD và gợi ý việc làm` | `21.33` | `@Ralph6726` | Tuần 6 | Tuần 7 | Cảnh báo `[!]` `sigma = 3.33` |
| **`1.3.6`** | `[WBS 1.3.6] [M05] AI tư vấn có căn cứ` | `21.33` | `@Ralph6726` | Tuần 6 | Tuần 7 | Cảnh báo `[!]` `sigma = 3.33` |
| **`1.3.7`** | `[WBS 1.3.7] [M06] Bảo vệ, kiểm soát truy cập và xóa CV` | `11.33` | `@nho-nguyen11` | Tuần 7 | Tuần 7 | Kiểm soát truy cập & xóa triệt để |
| **`1.3.8`** | `[WBS 1.3.8] Tích hợp Frontend web responsive M01–M06` | `31.33` | `@truongquocthai-tlu` | Tuần 6 | Tuần 8 | Cảnh báo `[!]` `sigma = 4.00` |
| **`1.4.1`** | `[WBS 1.4.1] [S01–S02] Skill Gaps và lộ trình học tập` | `16.33` | `@nho-nguyen11` | Tuần 10 | Tuần 11 | Tùy chọn – chỉ mở qua CR sau Tuần 9 |
| **`1.4.2`** | `[WBS 1.4.2] [S03–S04] Gợi ý sửa CV và dashboard ứng tuyển` | `16.33` | `@nho-nguyen11` | Tuần 10 | Tuần 11 | Tùy chọn – chỉ mở qua CR sau Tuần 9 |
| **`1.4.3`** | `[WBS 1.4.3] [C01–C04] Tính năng nâng cao ưu tiên thấp` | `17.33` | `@hanguyen58` *(7.33h)*, `@dinhthikieu1405-max` *(5.00h)*, `@nho-nguyen11` *(5.00h)* | Tuần 10 | Tuần 11 | Tùy chọn – giãn cuối kỳ sau MVP qua CR |
| **`1.5.1`** | `[WBS 1.5.1] Thiết kế bộ kịch bản kiểm thử` | `11.33` | `@hanguyen58` | Tuần 8 | Tuần 8 | `45–50` test cases bao phủ `M01–M06` & lỗi |
| **`1.5.2`** | `[WBS 1.5.2] Thực thi kiểm thử và tổng hợp minh chứng` | `15.67` | `@hanguyen58` | Tuần 8 | Tuần 10 | Cảnh báo `[!]` `sigma = 2.33`, lập `D05` |
| **`1.5.3`** | `[WBS 1.5.3] Biên soạn hướng dẫn sử dụng và vận hành` | `10.33` | `@phuonglinn` | Tuần 10 | Tuần 11 | Tài liệu `D06` |
| **`1.5.4`** | `[WBS 1.5.4] Rà soát hồ sơ và bàn giao kết quả học phần` | `8.33` | `@dinhthikieu1405-max` | Tuần 11 | Tuần 12 | Trả về đúng `A/R` của PM khi cân bằng tải |

### 5.1. Quy trình bình luận Issue khi thay đổi kế hoạch *(theo Bước 5 – Mục 11 TH3)*
Đối với **các gói có điều chỉnh phân công/ước lượng sau cân bằng** (`1.2.1`, `1.2.3`, `1.2.4`, `1.3.1`, `1.3.2`, `1.4.3`, `1.5.4`), khi cập nhật `Assignee` / `Estimate` / `Start Date` / `Target Date` trên GitHub Project #10 (view `WBS Mapping`: https://github.com/users/dinhthikieu1405-max/projects/10), cần đăng bình luận ngắn ngay trên Issue tương ứng theo mẫu:
```text
[Task 03 - Cân bằng nguồn lực 12 tuần]
- Lý do điều chỉnh: <VD: (123.98% @Ralph6726 Giảm cho tải> 100%) bằng Resource Smoothing>
- Effort E trước / sau: <VD: (Tú) - 11.33h> 11.33h (Thái)>
- Người phụ trách mới: <@username>
- Ngày cập nhật: <DD/MM/YYYY>
```
