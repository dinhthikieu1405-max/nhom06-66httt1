# 03 – ĐÁNH GIÁ VÀ CÂN BẰNG NGUỒN LỰC DỰ ÁN: CAREERPATH AI

> **Đề tài NCKH (STT 57):** Nghiên cứu và xây dựng AI Agent tư vấn và tìm Job thông minh cho sinh viên mới ra trường  
> **Nguồn số liệu:** Đối chiếu trực tiếp giữa Quỹ giờ khả dụng tại [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md) (`306.00 giờ`) và Tổng giờ công kỳ vọng PERT tại [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) (`230.00 giờ` chưa gồm dự phòng `15%` = `34.50 giờ`).  
> **Ngưỡng kiểm soát tải:** `< 60%` = Dư tải | `60%–85%` = Tối ưu | `86%–100%` = Cận biên | `> 100%` = **Quá tải (bắt buộc điều chỉnh)**. Mục tiêu sau cân bằng: không ai `> 100%` và chênh lệch Cao nhất – Thấp nhất `<= 20%`.

---

## 1. Đánh Giá Cân Bằng Tải Trước Điều Chỉnh (`Demand vs. Capacity`)

| STT | Thành viên (`Username`) | Vai trò | `Available Hours` (h) | Các gói WBS & Công việc ẩn được giao *(Trước điều chỉnh)* | Tổng `E` được giao (h) | **`Utilization (%)`** | Phân loại trạng thái |
| :-: | :--- | :--- | :---: | :--- | :---: | :---: | :--- |
| 1 | **Đinh Thị Kiều** (`@dinhthikieu1405-max`) | `PM` | `45.00` | `1.1.1 (3.00)`, `1.1.7 (7.00)`, `HT-01 (10.50)` | `20.50` | **`45.56%`** | **Dư tải** *(Under-utilized)* |
| 2 | **Nguyễn Phương Linh** (`@phuonglinn`) | `BA` | `45.00` | `1.1.2 (4.00)`, `1.1.3 (5.00)`, `1.1.4 (4.00)`, `1.1.5 (4.00)`, `1.1.6 (4.00)`, `1.5.3 (6.00)`, `1.5.4 (5.00)`, `HT-05 (8.50)` | `40.50` | **`90.00%`** | **Cận biên** *(High Risk 86–100%)* |
| 3 | **Nguyễn Thị Hồng Hà** (`@hanguyen58`) | `BA / QA` | `54.00` | `1.2.2 (8.00)`, `1.5.1 (6.00)`, `1.5.2 (8.50)`, `HT-02 (6.00)` | `28.50` | **`52.78%`** | **Dư tải** *(Under-utilized)* |
| 4 | **Hoàng Ngọc Tú** (`@Ralph6726`) | `Backend / AI` | `54.00` | `1.2.1 (8.00)`, `1.2.4 (6.00)`, `1.3.1 (7.00)`, `1.3.2 (6.50)`, `1.3.3 (7.50)`, `1.3.5 (11.00)`, `1.3.6 (11.00)` | `57.00` | **`105.56%`** | **QUÁ TẢI** *(Over-allocated > 100%)* |
| 5 | **Nguyễn Nho Nguyên** (`@nho-nguyen11`) | `Fullstack / AI` | `54.00` | `1.3.4 (8.00)`, `1.3.7 (6.50)`, `1.4.1 (8.50)`, `1.4.2 (8.50)`, `1.4.3 (9.50)`, `HT-03 (7.50)` | `48.50` | **`89.81%`** | **Cận biên** *(High Risk 86–100%)* |
| 6 | **Trương Quốc Thái** (`@truongquocthai-tlu`) | `Frontend / Dev` | `54.00` | `1.2.3 (8.00)`, `1.3.8 (17.00)`, `HT-04 (10.00)` | `35.00` | **`64.81%`** | **Tối ưu** *(Optimal)* |
| | **TOÀN NHÓM** | **6 người** | **`306.00`** | **26 gói WBS (`187.50h`) + 5 Công việc ẩn (`42.50h`)** | **`230.00`** | **`75.16%`** | **Chênh lệch Max – Min: `60.00%`** *(Bắt buộc cân bằng)* |

**Nhận xét trước điều chỉnh:**
1. **Điểm quá tải nghiêm trọng (`> 100%`):** **Hoàng Ngọc Tú (`@Ralph6726`)** đạt **`105.56%`** do ôm trọn kiến trúc Backend/DB, chuẩn bị dữ liệu CV mẫu và cả 2 gói bất định cao (`1.3.5`, `1.3.6`, mỗi gói `sigma = 2.00`).
2. **Hai điểm cận biên (`> 85% – 100%`):** **Nguyễn Phương Linh (`@phuonglinn`)** ở mức **`90.00%`** (`40.50h / 45.00h`) do giữ cả nhóm tài liệu `1.1.2–1.1.6`, `1.5.3–1.5.4` và `HT-05`; **Nguyễn Nho Nguyên (`@nho-nguyen11`)** ở mức **`89.81%`** (`48.50h / 54.00h`) nếu tính cả 3 gói tùy chọn `1.4.1–1.4.3` (`26.50h`).
3. **Mất cân đối tải (`60.00% > 20%`):** **Kiều (`45.56%`)** và **Hà (`52.78%`)** đang dư tải rõ rệt, cần điều chuyển việc phù hợp chuyên môn PM, QA và dữ liệu để đưa tất cả thành viên về vùng tối ưu `60%–85%`.

---

## 2. Phân Tích Khoảng Trống Kỹ Năng (`Skill Gap`) & Điểm Nghẽn Đơn Điểm (`SPOF`)

| Hạng mục / Gói WBS rủi ro cao | Thành viên bị ảnh hưởng | Phân tích vấn đề (`Skill Gap` / `SPOF`) | Biện pháp khắc phục (`Pair Work` / `Backup` / Quỹ giờ học) |
| :--- | :--- | :--- | :--- |
| **Backend FastAPI, Đối chiếu `M04` & AI Grounding `M05`** (`1.3.3`, `1.3.5`, `1.3.6`) | **Hoàng Ngọc Tú (`@Ralph6726`)** | **SPOF + Quá tải:** Nếu dồn hết `M01–M05` cho Tú, khi Tú bận lịch thi sẽ tắc toàn bộ luồng cốt lõi; yêu cầu chống AI bịa đặt (`R02`) và xử lý PDF scan (`M02`) đòi hỏi kinh nghiệm xử lý biên. | **Cặp `Pair Work` Backend/AI:** **Tú (`@Ralph6726`) & Nguyên (`@nho-nguyen11`)** làm dự phòng chéo; chuyển `1.3.2` (`M01`) sang **Thái (`@truongquocthai-tlu`)** hỗ trợ API cơ bản để Tú tập trung vào `1.3.3`, `1.3.5`, `1.3.6`. |
| **Frontend React tích hợp toàn luồng, API `M01` & Bug Fixing** (`1.3.2`, `1.3.8`, `HT-04`) | **Trương Quốc Thái (`@truongquocthai-tlu`)** | **SPOF giao diện + `sigma >= 2.00` (`1.3.8`: `2.33`; `HT-04`: `2.00`):** Chỉ có Thái (`4/5`) và Nguyên (`3/5`) thành thạo React; nhận thêm `1.3.2` (`6.50h`) làm tổng tải đạt `76.85%`. Nếu chậm tích hợp `5–6` màn hình hoặc phát sinh nhiều lỗi CORS/trích xuất PDF/timeout AI sẽ dồn áp lực vào cuối Tuần 4–6. | **Cặp `Pair Work` Frontend/QA (`Thái & Hà`) khả thi:** Hà (`@hanguyen58`, UI `3/5`, QA `4/5`) nắm chắc wireframe `1.2.2` và test cases `1.5.1`, hỗ trợ rà soát UI/UX và kiểm thử sớm từng màn hình. **Dự phòng kỹ thuật:** Nguyên (`@nho-nguyen11`, React `3/5`, Backend `3/5`) làm `Backup` code React (`1.3.8`) và API `M01` (`1.3.2`); nếu cần dùng tối đa `4.00h` dự phòng học FastAPI từ quỹ dự phòng `15%` (`34.50h`) / quỹ giờ chưa phân bổ (`54.00 - 41.50 = 12.50h`), tải thực tế của Thái tăng từ `76.85%` (`41.50h`) lên **`84.26%` (`45.50h / 54.00h`)**, vẫn thuộc vùng tối ưu (`60%–85%`) và **không** cộng thêm vào `230.00h` cơ sở. |
| **Điều phối Project, Quản trị Git & Hồ sơ NCKH** (`1.1.x`, `1.5.3`, `1.5.4`, `HT-05`) | **Đinh Thị Kiều (`@dinhthikieu1405-max`) & Nguyễn Phương Linh (`@phuonglinn`)** | **Rủi ro lệch đồng bộ tài liệu:** Nếu một bạn phụ trách quá nhiều văn bản phạm vi/báo cáo dễ sai lệch chi tiết kỹ thuật và kiểm thử. | **Cặp `Pair Work` PM/BA:** **Kiều (`@dinhthikieu1405-max`) & Linh (`@phuonglinn`)** chia đôi phần hành chính/đồng bộ (`1.5.4` trả về Kiều làm `A/R`, Linh giữ `1.5.3` và `HT-05`), có **Thái (`QA`)** kiểm tra chéo. |
| **Mở rộng có điều kiện `Should/Could`** (`1.4.1`–`1.4.3`) | **Nguyễn Nho Nguyên (`@nho-nguyen11`)** | **Skill Gap thời gian & Token AI:** 3 gói đều có `sigma >= 2.17`; nếu mở sớm sẽ rút cạn quỹ giờ và vượt chi phí API của `M05`. | Giữ nguyên rào **Change Request (`05`)**: không triển khai `1.4.x` trước khi `M01–M06` đạt 100% kiểm thử; nếu mở qua CR thì phân chia `C04` (thống kê JD) sang **Hà (`@hanguyen58`)**. |

### 2.1. Chi tiết Skill Gap, SPOF, Pair Work & Backup cho 4 gói của Thái (`1.2.3`, `1.3.2`, `1.3.8`, `HT-04`)
| Gói WBS | Năng lực cần thiết | Điểm Skill Matrix dự kiến *(chờ xác nhận)* | Skill Gap & SPOF | Pair Work & Backup |
| :-: | :--- | :--- | :--- | :--- |
| **`1.2.3`** (`8.00h`) | Phân tích JD CNTT, chuẩn hóa JSON/CSV, kiểm soát nguồn/ngày (`R01`). | BA/NCKH: `3/5`; QA/Dữ liệu: `4/5`. | Không có Skill Gap lớn; không là SPOF. | `Linh` & `Hà` (`R` theo RACI `04`) rà soát nguồn & cấu trúc kỹ năng. |
| **`1.3.2`** (`6.50h`) | FastAPI CRUD (`/api/profiles`, `/api/cvs`), kiểm tra MIME/dung lượng PDF/DOCX. | Python/FastAPI: `3/5`; REST API: `3/5`. | **Skill Gap nhẹ:** Cần làm quen khung `1.3.1` (`4.00h` đề xuất tại `01` Mục 2.2). | **Pair Work:** `@Ralph6726` (`4/5`) + `@truongquocthai-tlu`; **Backup:** `@nho-nguyen11` (`3/5`). |
| **`1.3.8`** (`17.00h`) | React responsive 5–6 màn hình, nối 6 nhóm API, xử lý tải/rỗng/lỗi. | React/UI: `4/5`; QA: `4/5`. | **SPOF giao diện + `sigma = 2.33`:** Chỉ Thái (`4/5`) và Nguyên (`3/5`) thạo React. | **Pair Work:** `@truongquocthai-tlu` + `@hanguyen58` (`UI 3/5`, `QA 4/5`); **Backup:** `@nho-nguyen11`. |
| **`HT-04`** (`10.00h`) | Debug liên tầng (CORS, API, PDF, fallback AI), kiểm thử hồi quy. | React: `4/5`; FastAPI: `3/5`; QA: `4/5`. | **Rủi ro dồn tải cuối kỳ (`sigma = 2.00`):** Phụ thuộc mật độ lỗi sau `1.5.2`. | Phối hợp `@hanguyen58` khoanh vùng lỗi; `@Ralph6726`/`@nho-nguyen11` hỗ trợ lỗi Backend/AI. |

---

## 3. Đánh Giá Tính Khả Thi Hạ Tầng, Dữ Liệu Và Ngân Sách

### 3.1. Khả thi Dữ liệu CV / JD (`Nguyễn Thị Hồng Hà - @hanguyen58` phụ trách đánh giá)
- **Bộ dữ liệu JD (`1.2.3`, `D03`):** Quy mô `30–50` JD mẫu CNTT hoàn toàn khả thi để biên soạn/trích xuất hợp pháp từ nguồn công khai được phép sử dụng trong `8.00 giờ` + `6.00 giờ` làm sạch (`HT-02`). Ràng buộc bắt buộc: mọi JD phải có **nguồn** và **ngày thu thập/cập nhật** để triệt tiêu rủi ro `R01`.
- **Bộ dữ liệu CV kiểm thử (`1.2.4`):** Chỉ cần `10–15` CV giả lập/ẩn danh dạng PDF (có lớp text), DOCX và 4–5 ca tệp lỗi/scan. **Tuyệt đối không dùng CV thật** của sinh viên để bảo đảm tuân thủ quyền riêng tư (`R03`).
> `@hanguyen58` xác nhận đã kiểm tra và xác nhận khả thi bộ `30–50` JD công khai (kèm nguồn và ngày cập nhật theo `R01`) và `10–15` CV giả lập/ẩn danh (tuyệt đối không dùng CV thật theo `R03`) trong định mức `HT-02`
### 3.2. Khả thi Hạ tầng tính toán, GPU/Colab, PostgreSQL & API miễn phí (`Hoàng Ngọc Tú - @Ralph6726` & `Nguyễn Nho Nguyên - @nho-nguyen11` phụ trách đánh giá)
- **Phần cứng & GPU:** Vì đề tài **không tự huấn luyện LLM (`W04`)** mà chỉ trích xuất text bằng `PyMuPDF`/`python-docx` và đối chiếu/gọi API, 6 máy tính cá nhân hiện có (`RAM >= 8 GB`) hoàn toàn đáp ứng nhu cầu phát triển mà **không cần GPU rời hay thuê máy chủ đắt tiền** (Colab Free chỉ dùng dự phòng nếu thử embedding).
- **CSDL & Hosting:** PostgreSQL 15 chạy local hoặc sử dụng bản Free Tier (Supabase/Neon/Render); Frontend React chạy local hoặc Vercel Free Tier. Đảm bảo không phát sinh chi phí cố định bắt buộc.
- **API AI & Rate Limit:** Sử dụng **Gemini API Free Tier** là phương án ưu tiên số 1 (`0 VNĐ`), kèm giới hạn lượt gọi (rate limit) phía Backend FastAPI và thông báo lỗi an toàn khi vượt hạn mức hoặc gián đoạn mạng (`M05` / `R04`).
> `@Ralph6726` đã xác nhận khả thi hạ tầng: không dùng GPU rời (LLM gọi qua API key); PostgreSQL 15 chạy local khi phát triển / cloud khi demo; Backend Render Free hoặc Docker local, Frontend Vercel Free; phối hợp `@nho-nguyen11`.

### 3.3. Khả thi Ngân sách (`Đinh Thị Kiều - @dinhthikieu1405-max` phụ trách đánh giá)
- Tổng dự toán quy đổi (`16.330.000 VNĐ`, gồm `15%` dự phòng) là số liệu thực hành quản lý dự án CNTT; **chi phí tiền mặt thực tế** của nhóm chỉ dao động từ **`0` đến tối đa `460.000 VNĐ`** (`~76.000 VNĐ/sinh viên` cho cả học kỳ nếu có mua credit API dự phòng hoặc in ấn) — **hoàn toàn khả thi**.

### 3.4. Tổng hợp trả lời 5 câu hỏi đánh giá khả thi bắt buộc *(theo Mục 10.4 TH3)*
| STT | Câu hỏi đánh giá khả thi | Kết luận & Giải trình | Minh chứng / Dẫn chiếu cụ thể |
| :-: | :--- | :--- | :--- |
| **1** | **Dataset có nguồn tải hợp pháp, giấy phép phù hợp không?** | **Có.** Bộ JD minh họa tự biên soạn hoặc trích từ nguồn công khai hợp lệ (ghi rõ **nguồn** & **ngày**); bộ CV kiểm thử dùng mẫu giả lập/ẩn danh, **tuyệt đối không dùng CV thật** và cấm crawl trái phép. | `01` Mục 3 (`Dữ liệu`); `02` Mục 2 (`1.2.3`, `1.2.4`) & Mục 4.1 (`Data`); file `02_tuyen_bo_pham_vi.md` (`D03`, `R01`, `R03`). |
| **2** | **Số bản ghi đã gán nhãn có phù hợp thời gian không?** | **Phù hợp.** `30–50` JD mẫu + `10–15` CV kiểm thử nằm trọn trong `8.00h` (`1.2.3`) + `6.00h` (`1.2.4`) + `6.00h` làm sạch (`HT-02`), tổng `20.00h` (khoảng `25–30 phút/mẫu`). | `02` Mục 2 (`1.2.3`, `1.2.4`, `HT-02`); `03` Mục 3.1 (xác nhận của `@hanguyen58`). |
| **3** | **GPU/VRAM/RAM có đủ cho huấn luyện thử nghiệm không?** | **Đủ (không cần GPU rời).** Đề tài loại trừ tự huấn luyện LLM (`W04`), chỉ trích xuất văn bản nhẹ và gọi LLM qua API nên `6/6` máy cá nhân (`RAM >= 8–16 GB`) đáp ứng tốt; có sẵn Google Colab/Kaggle Free dự phòng `10–20h`. | `01` Mục 3 (`Máy tính/GPU`, `Cloud/GPU` xác nhận bởi `@Ralph6726`); `02` Mục 4.1 (`Compute`); `03` Mục 3.2. |
| **4** | **API/Hosting có nằm trong ngân sách không?** | **Có.** Phương án chuẩn dùng `Gemini API Free Tier`, `Vercel Free`, `Render Free` / `Local Docker` tốn **`0 VNĐ`**. Ngân sách tối đa dự phòng (`460.000 VNĐ`, gồm `10 USD` API + in ấn) nằm hoàn toàn trong khả năng sinh viên. | `01` Mục 4; `02` Mục 4.1 (`API`, `Tooling`); `03` Mục 3.3. |
| **5** | **Nếu hết hạn mức miễn phí, phương án thay thế nào đang sẵn sàng?** | **Đã có đủ cho từng nhóm:** (1) API LLM: chuyển sang `OpenAI API` trong hạn mức `10 USD` hoặc fallback **rule-based đối chiếu từ khóa CV–JD có căn cứ**; (2) Hosting: chạy Demo Local bằng Docker/Localhost (`0 VNĐ`); (3) Colab hết giờ: chuyển sang Kaggle Free/CPU cục bộ. | `01` Mục 3 (`Giới hạn & Ràng buộc`); `02` Mục 4.1 (`Phương án thay thế`); Issue `[WBS 1.3.6]` (`M05`). |

---

## 4. Kế Hoạch Cân Bằng Tải Và So Sánh Trước – Sau Điều Chỉnh

### 4.1. Các biện pháp điều chỉnh áp dụng (`Resource Smoothing` & `Resource Leveling`)
> **Cam kết kiểm soát phạm vi (Mục 10.2 TH3):** Toàn bộ điều chỉnh dưới đây chỉ dùng **Resource Smoothing** và **Resource Leveling** (điều chuyển nhân sự/giãn mốc gói tùy chọn `1.4.x`); **không** cắt giảm Acceptance Criteria tại `02_tuyen_bo_pham_vi.md` và **không** đưa `Out-of-Scope (W01–W04)` vào kế hoạch.

1. **Điều chuyển `1.2.4` (`6.00h`, Chuẩn bị CV mẫu kiểm thử) — *Ngày thay đổi: `09/12/2026`*:** Chuyển từ **Tú (`@Ralph6726`)** sang **Hà (`@hanguyen58`)** thực hiện chính *(Kỹ thuật: `Resource Smoothing`; lý do: Tú quá tải `105.56%`, Hà đúng chuyên môn QA/Dữ liệu và RACI `04`)*.
> `@Ralph6726` đã xác nhận bàn giao task 1.2.4 + hỗ trợ 1.4.3<br>
> `@hanguyen58` xác nhận đã nhận bàn giao
2. **Điều chuyển `1.3.2` (`6.50h`, Hồ sơ & tải CV `M01`) — *Ngày thay đổi: `09/12/2026`*:** Chuyển từ **Tú (`@Ralph6726`)** sang **Thái (`@truongquocthai-tlu`)** *(Kỹ thuật: `Resource Smoothing`; **tác động riêng của gói `1.3.2`:** giảm tải cho Tú `-6.50h` từ `105.56%` xuống `93.52%` và tăng tải cho Thái `+6.50h` từ `35.00h` [`64.81%`] lên `41.50h` [`76.85%`], hoặc `45.50h` [`84.26%`] nếu dùng thêm `4.00h` dự phòng học FastAPI; **kết hợp cùng các điều chuyển `1.2.4`, `1.2.1`, `1.4.3`, `1.5.4` của toàn nhóm** giúp Tú giảm tổng cộng `-14.50h` về `78.70%` và đưa cả 6 thành viên về vùng tối ưu `67.78%–78.89%`)*.
> Đã thống nhất theo kế hoạch cân bằng nguồn lực của nhóm (bàn giao `1.3.2` – `6.50h` sang `@truongquocthai-tlu`, mức tải `76.85%`).
3. **San sẻ rà soát đặc tả `1.2.1` (`2.00h` trong `8.00h`) — *Ngày thay đổi: `09/12/2026`*:** **Kiều (`@dinhthikieu1405-max`)** nhận `2.00h` kiểm tra chéo đặc tả 6 nhóm API cùng **Tú** (`Tú` giữ `6.00h`) *(Kỹ thuật: `Resource Smoothing`; lý do: Tú quá tải, Kiều đang dư tải `45.56%`)*.
4. **Phân tách và giãn tiến độ gói `1.4.3` (`9.50h`, `C01–C04` – chỉ mở qua CR) — *Ngày thay đổi: `09/12/2026`*:** Nếu kích hoạt qua CR, **Hà (`@hanguyen58`)** nhận `4.50h` thống kê xu hướng JD (`C04`), **Kiều (`@dinhthikieu1405-max`)** nhận `3.00h` đánh giá CR/điều phối `C01–C04`, **Nguyên (`@nho-nguyen11`)** giữ `2.00h` khung kỹ thuật *(Kỹ thuật: `Resource Smoothing` + `Resource Leveling`: giãn toàn bộ `1.4.x` sang cuối Tuần 5–6 sau khi `M01–M06` đạt 100%; lý do: Nguyên cận biên `89.81%`)*.
> `@hanguyen58` đã kiểm tra và thống nhất phương án phân tách gói 1.4.3 (9.50h, chỉ mở qua CR): nhận 4.50h phụ trách phần thống kê xu hướng tuyển dụng trên bộ JD (C04) và đồng ý giãn tiến độ 1.4.x sang cuối Tuần 5–6 sau khi M01–M06 đạt 100%.
5. **Trả gói `1.5.4` (`5.00h`, Rà soát đồng bộ & bàn giao) về đúng vai trò `PM` — *Ngày thay đổi: `09/12/2026`*:** Chuyển từ **Linh (`@phuonglinn`)** sang **Kiều (`@dinhthikieu1405-max`)** *(Kỹ thuật: `Resource Smoothing`; lý do: Linh cận biên `90.00%`, Kiều là `A/R` của `1.5.4` trong `04`)*.

### 4.2. Bảng so sánh Trước và Sau điều chỉnh *(đầy đủ 6 thành viên, theo Mục 10.3)*

| STT | Thành viên (`Username`) | `Available` | **Util. Trước** (`E` / `%`) | **Util. Sau** (`E` / `%`) | **Giờ điều chuyển** | Cách xử lý & Ngày thay đổi | Trạng thái Sau |
| :-: | :--- | :---: | :---: | :---: | :---: | :--- | :--- |
| 1 | **Đinh Thị Kiều** (`@dinhthikieu1405-max`) | `45.00` | `20.50h` / **`45.56%`** | `30.50h` / **`67.78%`** | **`+10.00h`** | `Resource Smoothing` (`09/12/2026`): nhận `1.5.4` (`5h` từ Linh), `1.2.1` review (`2h` từ Tú), `1.4.3` CR (`3h` từ Nguyên). | **Tối ưu (`Optimal`)** |
| 2 | **Nguyễn Phương Linh** (`@phuonglinn`) | `45.00` | `40.50h` / **`90.00%`** | `35.50h` / **`78.89%`** | **`-5.00h`** | `Resource Smoothing` (`09/12/2026`): chuyển `1.5.4` (`5h`) về đúng `A/R` Kiều. | **Tối ưu (`Optimal`)** |
| 3 | **Nguyễn Thị Hồng Hà** (`@hanguyen58`) | `54.00` | `28.50h` / **`52.78%`** | `39.00h` / **`72.22%`** | **`+10.50h`** | `Resource Smoothing` (`09/12/2026`): nhận `1.2.4` (`6h` từ Tú) và phần `C04` của `1.4.3` (`4.5h` từ Nguyên). | **Tối ưu (`Optimal`)** |
| 4 | **Hoàng Ngọc Tú** (`@Ralph6726`) | `54.00` | `57.00h` / **`105.56%`** | `42.50h` / **`78.70%`** | **`-14.50h`** | `Resource Smoothing` (`09/12/2026`): chuyển `1.2.4` (`6h`) sang Hà, `1.3.2` (`6.5h`) sang Thái, `1.2.1` (`2h`) sang Kiều. | **Tối ưu (`Optimal`)** |
| 5 | **Nguyễn Nho Nguyên** (`@nho-nguyen11`) | `54.00` | `48.50h` / **`89.81%`** | `41.00h` / **`75.93%`** | **`-7.50h`** | `Smoothing` + `Leveling` (`09/12/2026`): tách `7.5h` của `1.4.3` sang Hà & Kiều; giãn `1.4.x` sang Tuần 6. | **Tối ưu (`Optimal`)** |
| 6 | **Trương Quốc Thái** (`@truongquocthai-tlu`) | `54.00` | `35.00h` / **`64.81%`** | `41.50h` / **`76.85%`** | **`+6.50h`** | `Resource Smoothing` (`09/12/2026`): nhận `1.3.2` (`M01`, `6.5h` từ Tú) kèm `Pair Work` với Tú/Nguyên. | **Tối ưu (`Optimal`)** |
| | **TỔNG / CHÊNH LỆCH** | **`306.00`** | **`230.00h` / `75.16%`** | **`230.00h` / `75.16%`** | **`0.00h`** | **Chênh lệch trước: `60.00%` → Chênh lệch sau: `11.11%` (`<= 20%`)** | **0 người > 100% – ĐẠT** |

### 4.3. Phân tích độ nhạy nguồn lực cá nhân (Kịch bản bổ trợ `8–14 giờ/tuần` cho Thái)
> **Lưu ý:** Đây là **phân tích kịch bản bổ trợ** nhằm kiểm tra ngưỡng an toàn quỹ giờ của Thái (`6 tuần`, `Focus Factor = 0.75`), **không** thay đổi số liệu kế hoạch của nhóm (`12.0h/tuần`, `54.00h`).

| Giờ rảnh/tuần | `Available Hours` (`6 × h × 0.75`) | `Util` cơ sở (`41.50h`) | Phân loại cơ sở | `Util` kèm `4.00h` đào tạo (`45.50h`) | Phân loại kèm đào tạo |
| :-: | :---: | :---: | :--- | :---: | :--- |
| `8h` | `36.00h` | `115.28%` | **QUÁ TẢI** (`> 100%`) | `126.39%` | **QUÁ TẢI** (`> 100%`) |
| `9h` | `40.50h` | `102.47%` | **QUÁ TẢI** (`> 100%`) | `112.35%` | **QUÁ TẢI** (`> 100%`) |
| `10h` | `45.00h` | `92.22%` | **Cận biên** (`> 85%–100%`) | `101.11%` | **QUÁ TẢI** (`> 100%`) |
| `11h` | `49.50h` | `83.84%` | **Tối ưu** (`60%–85%`) | `91.92%` | **Cận biên** (`> 85%–100%`) |
| **`12h`** *(Kế hoạch)* | **`54.00h`** | **`76.85%`** | **Tối ưu** (`60%–85%`) | **`84.26%`** | **Tối ưu** (`60%–85%`) |
| `13h` | `58.50h` | `70.94%` | **Tối ưu** (`60%–85%`) | `77.78%` | **Tối ưu** (`60%–85%`) |
| `14h` | `63.00h` | `65.87%` | **Tối ưu** (`60%–85%`) | `72.22%` | **Tối ưu** (`60%–85%`) |

- **Ngưỡng tối thiểu không quá tải (`<= 100%`):** Demand cơ sở (`41.50h`) cần `>= 9.22h/tuần` (thực tế `>= 10h/tuần`); kèm `4.00h` đào tạo (`45.50h`) cần `>= 10.11h/tuần` (thực tế `>= 11h/tuần`).
- **Ngưỡng tối thiểu duy trì tải tối ưu (`<= 85%`):** Demand cơ sở cần `>= 10.85h/tuần` (`>= 11h/tuần`); kèm `4.00h` đào tạo cần `>= 11.90h/tuần` (`>= 12h/tuần` — mức đề xuất `12.0h/tuần` là ngưỡng an toàn tối thiểu).

---

## 5. Bảng Dữ Liệu Đồng Bộ Lên GitHub Project #10

> **Phụ trách cập nhật Project #10:** **Đinh Thị Kiều (`@dinhthikieu1405-max`)** đã cập nhật trường `Estimate` (theo giá trị `E` PERT) và `Start Date` / `Target Date` theo khung 6 tuần lên 26 Issues trên https://github.com/users/dinhthikieu1405-max/projects/10 sau khi 6 thành viên xác nhận xong số liệu Task 03.

| Mã WBS | Tên Issue trên Project #10 | `Estimate` (`E` giờ) | Assignee chính sau cân bằng | `Start Date` *(dự kiến)* | `Target Date` *(dự kiến)* | Ghi chú đồng bộ |
| :---: | :--- | :---: | :--- | :---: | :---: | :--- |
| **`1.1.1`** | `[WBS 1.1.1] Thiết lập kho GitHub, danh sách nhóm và quy chuẩn Git` | `3.00` | `@dinhthikieu1405-max` | Tuần 1 | Tuần 1 | Đã hoàn thành (`Done`) |
| **`1.1.2`** | `[WBS 1.1.2] Xác định bối cảnh, mục tiêu SMART và stakeholders` | `4.00` | `@phuonglinn` | Tuần 1 | Tuần 1 | Đồng bộ từ Task 01 |
| **`1.1.3`** | `[WBS 1.1.3] Xây dựng tuyên bố phạm vi, MoSCoW và tiêu chí nghiệm thu` | `5.00` | `@phuonglinn` / `@hanguyen58` | Tuần 1 | Tuần 1 | Đồng bộ từ Task 01 |
| **`1.1.4`** | `[WBS 1.1.4] Xây dựng WBS 3 cấp và từ điển WBS` | `4.00` | `@phuonglinn` / `@Ralph6726` | Tuần 1 | Tuần 1 | Đồng bộ từ Task 01 |
| **`1.1.5`** | `[WBS 1.1.5] Xây dựng RACI và cơ chế kiểm soát phạm vi` | `4.00` | `@phuonglinn` / `@nho-nguyen11` | Tuần 1 | Tuần 1 | Đồng bộ từ Task 01 |
| **`1.1.6`** | `[WBS 1.1.6] Xây dựng quy trình kiểm soát thay đổi và biểu mẫu CR` | `4.00` | `@phuonglinn` / `@truongquocthai-tlu` | Tuần 1 | Tuần 1 | Đồng bộ từ Task 01 |
| **`1.1.7`** | `[WBS 1.1.7] Lập Gantt, Product Backlog, GitHub Projects và sổ rủi ro` | `7.00` | `@dinhthikieu1405-max` | Tuần 1 | Tuần 2 | Bao gồm cấu hình TH2 & Task 03 |
| **`1.2.1`** | `[WBS 1.2.1] Thiết kế kiến trúc logic 5 tầng, PostgreSQL và REST API` | `8.00` | `@Ralph6726` *(6h)*, `@dinhthikieu1405-max` *(2h)* | Tuần 2 | Tuần 2 | Phối hợp chốt đặc tả API |
| **`1.2.2`** | `[WBS 1.2.2] Thiết kế luồng 5 bước và wireframe responsive` | `8.00` | `@hanguyen58` | Tuần 2 | Tuần 2 | Đủ trạng thái tải/lỗi |
| **`1.2.3`** | `[WBS 1.2.3] Chuẩn hóa bộ JD minh họa` | `8.00` | `@truongquocthai-tlu` | Tuần 2 | Tuần 3 | Có nguồn & ngày cập nhật |
| **`1.2.4`** | `[WBS 1.2.4] Chuẩn bị CV mẫu kiểm thử` | `6.00` | `@hanguyen58` | Tuần 2 | Tuần 3 | Đã chuyển từ Tú → Hà khi cân bằng tải |
| **`1.3.1`** | `[WBS 1.3.1] Khởi tạo Backend, PostgreSQL và hạ tầng` | `7.00` | `@Ralph6726` | Tuần 3 | Tuần 3 | Triển khai nếu có `D04` |
| **`1.3.2`** | `[WBS 1.3.2] [M01] Hồ sơ và tải CV` | `6.50` | `@truongquocthai-tlu` | Tuần 3 | Tuần 4 | Đã chuyển từ Tú → Thái khi cân bằng tải |
| **`1.3.3`** | `[WBS 1.3.3] [M02] Trích xuất nội dung CV` | `7.50` | `@Ralph6726` | Tuần 3 | Tuần 4 | `PyMuPDF` / `python-docx` |
| **`1.3.4`** | `[WBS 1.3.4] [M03] Danh sách, tìm/lọc và chi tiết JD` | `8.00` | `@nho-nguyen11` | Tuần 3 | Tuần 4 | Hiển thị nguồn & ngày JD |
| **`1.3.5`** | `[WBS 1.3.5] [M04] Đối chiếu CV–JD và gợi ý việc làm` | `11.00` | `@Ralph6726` | Tuần 4 | Tuần 5 | Có cảnh báo `[!]` `sigma = 2.00` |
| **`1.3.6`** | `[WBS 1.3.6] [M05] AI tư vấn có căn cứ` | `11.00` | `@Ralph6726` | Tuần 4 | Tuần 5 | Có cảnh báo `[!]` `sigma = 2.00` |
| **`1.3.7`** | `[WBS 1.3.7] [M06] Bảo vệ, kiểm soát truy cập và xóa CV` | `6.50` | `@nho-nguyen11` | Tuần 4 | Tuần 5 | Kiểm soát truy cập & xóa triệt để |
| **`1.3.8`** | `[WBS 1.3.8] Tích hợp Frontend web responsive M01–M06` | `17.00` | `@truongquocthai-tlu` | Tuần 4 | Tuần 5 | Có cảnh báo `[!]` `sigma = 2.33` |
| **`1.4.1`** | `[WBS 1.4.1] [S01–S02] Skill Gaps và lộ trình học tập` | `8.50` | `@nho-nguyen11` | Tuần 6 | Tuần 6 | Tùy chọn – chỉ mở qua CR sau `M01–M06` |
| **`1.4.2`** | `[WBS 1.4.2] [S03–S04] Gợi ý sửa CV và dashboard ứng tuyển` | `8.50` | `@nho-nguyen11` | Tuần 6 | Tuần 6 | Tùy chọn – chỉ mở qua CR sau `M01–M06` |
| **`1.4.3`** | `[WBS 1.4.3] [C01–C04] Tính năng nâng cao ưu tiên thấp` | `9.50` | `@hanguyen58` *(4.5h)*, `@dinhthikieu1405-max` *(3h)*, `@nho-nguyen11` *(2h)* | Tuần 6 | Tuần 6 | Tùy chọn – giãn cuối kỳ sau MVP qua CR |
| **`1.5.1`** | `[WBS 1.5.1] Thiết kế bộ kịch bản kiểm thử` | `6.00` | `@hanguyen58` | Tuần 5 | Tuần 5 | Bao phủ `M01–M06` và ca lỗi |
| **`1.5.2`** | `[WBS 1.5.2] Thực thi kiểm thử và tổng hợp minh chứng` | `8.50` | `@hanguyen58` | Tuần 5 | Tuần 6 | Ghi nhận Pass/Fail & ảnh chứng minh `D05` |
| **`1.5.3`** | `[WBS 1.5.3] Biên soạn hướng dẫn sử dụng và vận hành` | `6.00` | `@phuonglinn` | Tuần 6 | Tuần 6 | Tài liệu `D06` |
| **`1.5.4`** | `[WBS 1.5.4] Rà soát hồ sơ và bàn giao kết quả học phần` | `5.00` | `@dinhthikieu1405-max` | Tuần 6 | Tuần 6 | Trả về đúng `A/R` của PM khi cân bằng tải |

### 5.1. Quy trình bình luận Issue khi thay đổi kế hoạch *(theo Bước 5 – Mục 11 TH3)*
Đối với **5 gói có điều chỉnh phân công/lịch sau cân bằng** (`1.2.1`, `1.2.4`, `1.3.2`, `1.4.3`, `1.5.4`), khi cập nhật `Assignee` / `Estimate` / `Start Date` / `Target Date` trên GitHub Project #10 (view `WBS Mapping`: https://github.com/users/dinhthikieu1405-max/projects/10), cần đăng bình luận ngắn ngay trên Issue tương ứng theo mẫu:
```text
[Task 03 - Cân bằng nguồn lực]
- Lý do điều chỉnh: <VD: Giảm tải cho @Ralph6726 (105.56% > 100%) bằng Resource Smoothing>
- Effort E trước / sau: <VD: 6.50h (Tú) -> 6.50h (Thái)>
- Người phụ trách mới: <@username>
- Ngày cập nhật: <DD/MM/YYYY>
```
> **Lưu ý giao diện GitHub Projects:** Nếu trường `Estimate` / `Start Date` / `Target Date` trên Project #10 cần bổ sung custom field mới hoặc chỉnh trực tiếp trên Table view `WBS Mapping`, **Đinh Thị Kiều (`@dinhthikieu1405-max`)** ghi chú rõ thao tác đã cập nhật và kiểm tra lại đường dẫn Issue trước khi chốt `C13` trong tệp `04`.
