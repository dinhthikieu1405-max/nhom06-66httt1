# 01 – QUAN HỆ PHỤ THUỘC VÀ THỜI LƯỢNG (TASK 04 – CAREERPATH AI)

## Thông tin nhóm & khai báo lịch biểu

| Thông tin nhóm | Nội dung |
| :--- | :--- |
| **Tên nhóm / lớp** | Nhóm 6 (`nhom06-66httt1`) – Lớp `66HTTT1` (`CSE392`) |
| **Tên đề tài NCKH** | CareerPath AI – Trợ lý nghề nghiệp thông minh (STT 57) |
| **Kho Fork (URL)** | `https://github.com/dinhthikieu1405-max/nhom06-66httt1` |
| **Nhánh làm bài** | `nhom06-66httt1` *(100% thao tác trên nhánh nhóm; không sửa `main` hoặc `README.md` gốc)* |
| **GitHub Project (URL)** | `https://github.com/users/dinhthikieu1405-max/projects/10` (Project `#10`) |
| **Ngày bắt đầu (`Ngày 0`)** | `05/10/2026` |
| **Baseline đề xuất (`T_Baseline`)** | **`22/03/2027`** *(Khung **`24 tuần` / `168` ngày lịch**: `141` ngày 26 WBS + `HT` hoàn tất tuần `22` (`154d`) + **`14` ngày dự phòng tiến độ**)* |
| **Năng lực áp dụng** | **`12.0h` cam kết/người/tuần** × `Focus Factor 0.75` = **`9.00h` hữu dụng/tuần** (`4.50 h/w` tuần thi; `0.00 h/w` nghỉ Tết `01/02–14/02/2027`) |
| **Lịch sử điều chỉnh** | Chuyển từ mốc cũ `12 tuần` (`84d`, `9.5h/w`) sang **`24 tuần` (`168d`, `12.0h/w`)** theo góp ý giảng viên và kiểm chứng tải từng tuần |

> **Lưu ý đồng bộ WBS & Công việc ẩn:** Giữ nguyên **26 gói WBS (`1.1.1`–`1.5.4`, `330.67h`)** khớp TH1–TH3 (`#2`–`#27`; `#1` `[S01]` nằm ngoài 26 gói) và **5 công việc ẩn `HT-01`–`HT-05` (`87.00h`)** = **`417.67h`**. `Pair Work` chỉ ghép đúng chuyên môn theo `Skill Matrix`/`RACI`, phần chi phí giao tiếp ~10% được hấp thụ bởi `HT-01`/`HT-03` và `14` ngày đệm cuối kỳ.

---

## Bước 0 — Chuẩn bị nhánh làm việc và đối chiếu đầu vào

- [x] Đã xác nhận nhánh `nhom06-66httt1` và đối chiếu đủ đầu vào TH1 (`03_wbs_phan_ra_cong_viec.md`: 26 gói), TH2 (`#2`–`#27` trên Project `#10`), TH3 (`1.080.00h` / `24` tuần, `417.67h` PERT).
- **Quy ước ngày lịch:** Thống nhất quy ước **kết thúc mở (`exclusive end`)**: `Target Date = Start Date + D` (khớp `EF = ES + D`, ví dụ `D = 4` ngày từ `2026-10-05` có `Target Date = 2026-10-09`; trên Mermaid Gantt thanh `4d` phủ trọn `05–08/10`).

---

## Bước 1 — Quy ước lịch `24` tuần và quy đổi Effort → Duration

### 1.1. Khung lịch `05/10/2026 – 22/03/2027` (`24` tuần)

| Giai đoạn / Tuần | Khoảng thời gian | Trạng thái | Quỹ giờ hữu dụng/tuần/TV | Ghi chú tác động |
| :--- | :--- | :--- | :---: | :--- |
| **Tuần 1 – Tuần 4** | `05/10/2026 – 01/11/2026` | Bình thường | `9.00 h/tuần` | Khởi tạo (`1.1.x`), kiến trúc, wireframe & CV mẫu (`1.2.1`, `1.2.2`, `1.2.4`) |
| **Tuần 5 – Tuần 6** | `02/11/2026 – 15/11/2026` | Tuần thi giữa kỳ | `4.50 h/tuần` | Giảm công suất trong 2 tuần thi (`1.2.3`, bắt đầu `1.3.1`) |
| **Tuần 7 – Tuần 10** | `16/11/2026 – 13/12/2026` | Bình thường | `9.00 h/tuần` | Triển khai `M01–M04` (`1.3.1`–`1.3.5`) & thiết kế test (`1.5.1`) |
| **Tuần 11 – Tuần 12** | `14/12/2026 – 27/12/2026` | Tuần thi cuối kỳ | `4.50 h/tuần` | Chuyển `1.3.6` (`M05`) & `1.3.8` sang sau thi để không quá tải |
| **Tuần 13 – Tuần 17** | `28/12/2026 – 31/01/2027` | Bình thường | `9.00 h/tuần` | Hoàn tất `M05–M06`, `1.4.1–1.4.3`, `1.5.2` (`28/01`), `1.5.3` (`01/02`) |
| **Tuần 18 – Tuần 19** | `01/02/2027 – 14/02/2027` | **Nghỉ Tết Đinh Mùi** | `0.00 h/tuần` | Mùng 1 Tết (`06/02/2027`); dừng toàn bộ tác vụ trong 2 tuần |
| **Tuần 20 – Tuần 22** | `15/02/2027 – 08/03/2027` | Bình thường | `9.00 h/tuần` | Hoàn tất `1.5.4` (`23/02/2027`, `N141`) và toàn bộ `HT-01`–`HT-05` (`N154`) |
| **Tuần 23 – Tuần 24** | `09/03/2027 – 22/03/2027` | **Dự phòng tiến độ** | `9.00 h/tuần` | **`14` ngày đệm** sau khi hoàn tất toàn bộ phạm vi (không tính trùng 15% Effort) |

### 1.2. Phiếu quy đổi Effort (`E`) → Duration (`D`) cho 100% 26 gói WBS Cấp 3 (`9.00 h/w`)

| Mã WBS | Issue # | Tên gói công việc *(khớp TH1–TH3)* | Phụ trách (`R` / `Pair Work`) | Effort `E` (h) | Quỹ giờ/tuần | Trùng thi? | `D_tuần` | `D` (ngày) |
| :--- | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| `1.1.1` | `#7` | Thiết lập kho GitHub, danh sách nhóm và quy chuẩn Git | `@dinhthikieu1405-max` | `4.00` | `9.00` | Không | `0.44` | `4` |
| `1.1.2` | `#8` | Xác định bối cảnh, mục tiêu SMART và stakeholders | `@phuonglinn` | `5.00` | `9.00` | Không | `0.56` | `4` |
| `1.1.3` | `#9` | Xây dựng tuyên bố phạm vi, MoSCoW và tiêu chí nghiệm thu | `@phuonglinn`, `@hanguyen58` *(pair)* | `7.00` | `18.00` | Không | `0.39` | `3` |
| `1.1.4` | `#3` | Xây dựng WBS 3 cấp và từ điển WBS | `@phuonglinn`, `@Ralph6726` *(pair)* | `6.00` | `18.00` | Không | `0.33` | `3` |
| `1.1.5` | `#10` | Xây dựng RACI và cơ chế kiểm soát phạm vi | `@phuonglinn`, `@nho-nguyen11` *(pair)* | `6.00` | `18.00` | Không | `0.33` | `3` |
| `1.1.6` | `#11` | Xây dựng quy trình kiểm soát thay đổi và biểu mẫu CR | `@phuonglinn`, `@truongquocthai-tlu` *(pair)* | `6.00` | `18.00` | Không | `0.33` | `3` |
| `1.1.7` | `#12` | Lập Gantt, Product Backlog, GitHub Projects và sổ rủi ro | `@dinhthikieu1405-max` | `10.33` | `9.00` | Không | `1.15` | `9` |
| `1.2.1` | `#6` | Thiết kế kiến trúc logic 5 tầng, PostgreSQL và REST API | `@Ralph6726`, `@dinhthikieu1405-max` *(pair)* | `14.33` | `18.00` | Không | `0.80` | `6` |
| `1.2.2` | `#5` | Thiết kế luồng 5 bước và wireframe responsive | `@hanguyen58`, `@phuonglinn` *(pair)* | `14.33` | `18.00` | Không | `0.80` | `6` |
| `1.2.3` | `#13` | Chuẩn hóa bộ JD minh họa (kèm nguồn và ngày cập nhật) | `@hanguyen58`, `@phuonglinn` *(pair)* | `14.33` | `9.00` | Có (T5–6) | `1.59` | `12` |
| `1.2.4` | `#14` | Chuẩn bị bộ dữ liệu CV mẫu kiểm thử | `@hanguyen58`, `@truongquocthai-tlu` *(pair)* | `10.33` | `9.00` | Có (T5–6) | `1.15` | `9` |
| `1.3.1` | `#15` | Khởi tạo Backend FastAPI, PostgreSQL, .env và hạ tầng | `@dinhthikieu1405-max`, `@Ralph6726` *(pair)* | `12.33` | `18.00` | Không | `0.69` | `5` |
| `1.3.2` | `#16` | [M01] Hồ sơ và tải CV | `@truongquocthai-tlu` | `11.33` | `9.00` | Không | `1.26` | `9` |
| `1.3.3` | `#17` | [M02] Trích xuất nội dung CV | `@Ralph6726`, `@nho-nguyen11` *(pair)* | `15.00` | `18.00` | Không | `0.83` | `6` |
| `1.3.4` | `#18` | [M03] Danh sách, tìm/lọc và chi tiết JD | `@nho-nguyen11` | `13.33` | `9.00` | Không | `1.48` | `11` |
| `1.3.5` | `#19` | [M04] Đối chiếu CV–JD và gợi ý việc làm | `@Ralph6726`, `@nho-nguyen11` *(pair)* | `21.33` | `18.00` | Không | `1.18` | `9` |
| `1.3.6` | `#20` | [M05] AI tư vấn có căn cứ, rate limit & fallback | `@Ralph6726`, `@nho-nguyen11` *(pair)* | `21.33` | `18.00` | Không | `1.18` | `9` |
| `1.3.7` | `#21` | [M06] Bảo vệ, kiểm soát truy cập và xóa CV | `@nho-nguyen11` | `11.33` | `9.00` | Không | `1.26` | `9` |
| `1.3.8` | `#4` | Tích hợp Frontend Web responsive (React) luồng M01–M06 | `@truongquocthai-tlu`, `@hanguyen58` *(pair)* | `31.33` | `18.00` | Không | `1.74` | `13` |
| `1.4.1` | `#22` | [Tùy chọn - Should] Skill Gaps (S01) & Lộ trình học tập (S02) | `@nho-nguyen11`, `@Ralph6726` *(pair)* | `16.33` | `18.00` | Không | `0.91` | `7` |
| `1.4.2` | `#23` | [Tùy chọn - Should] Gợi ý sửa CV (S03) & Dashboard (S04) | `@truongquocthai-tlu`, `@phuonglinn` *(pair)* | `16.33` | `18.00` | Không | `0.91` | `7` |
| `1.4.3` | `#24` | [Tùy chọn - Could] Tính năng nâng cao ưu tiên thấp (C01–C04) | `@hanguyen58`, `@dinhthikieu1405-max` *(pair)* | `17.33` | `18.00` | Không | `0.96` | `7` |
| `1.5.1` | `#25` | Thiết kế bộ kịch bản kiểm thử (M01–M06, ca biên & lỗi) | `@hanguyen58` | `11.33` | `9.00` | Không | `1.26` | `9` |
| `1.5.2` | `#26` | Thực thi kiểm thử, ghi nhận Pass/Fail và minh chứng (D05) | `@hanguyen58`, `@truongquocthai-tlu` *(pair)* | `15.67` | `18.00` | Không | `0.87` | `7` |
| `1.5.3` | `#2` | Biên soạn tài liệu hướng dẫn sử dụng và vận hành (D06) | `@phuonglinn` | `10.33` | `9.00` | Không | `1.15` | `9` |
| `1.5.4` | `#27` | Rà soát đồng bộ hồ sơ, checklist GitHub và bàn giao | `@dinhthikieu1405-max` | `8.33` | `9.00` | Không | `0.93` | `7` |

### 1.3. Phân bổ 5 công việc ẩn (`HT-01`–`HT-05`, `87.00h`) đến Tuần `22` (`154` ngày)

| Mã | Tên công việc ẩn (TH3) | Phụ trách | `E` (h) | Giai đoạn thực hiện | Nguyên tắc chống tính trùng |
| :---: | :--- | :--- | :---: | :--- | :--- |
| `HT-01` | Họp định kỳ & điều phối, kiểm soát CR | `@dinhthikieu1405-max` | `20.67` | Tuần `1–22` (trừ `W18–19` Tết: `1.03h/tuần`) | Hoạt động quản trị định kỳ, tính vào trần tuần của Kiều |
| `HT-02` | Làm sạch, gắn nhãn kỹ năng & nguồn JD/CV | `@hanguyen58` | `12.33` | Rải vào khoảng trống Tuần `3–10` | Nằm dưới trần `9.00h`/`4.50h` của Hà |
| `HT-03` | Tích hợp liên tầng & xử lý Git | `@nho-nguyen11` | `15.67` | Rải vào khoảng trống Tuần `5–16` | Nằm dưới trần `9.00h`/`4.50h` của Nguyên |
| `HT-04` | Kiểm thử hồi quy & sửa lỗi (`Bug Fixing`) | `@truongquocthai-tlu` | `21.33` | Rải vào Tuần `8–17` song hành test cuốn chiếu | Không dồn cuối kỳ, tổng tải tuần `<= 9.00h` |
| `HT-05` | Biên soạn báo cáo NCKH, slide & tập dượt | `@phuonglinn` | `17.00` | Rải vào Tuần `10–17` & hoàn thiện sau `1.5.3` | Không cộng đè vào `D` của `1.5.3` |

---

## Bước 2 — Quan hệ phụ thuộc PDM (`26` gói) và kiểm tra DAG

### 2.1. Tham chiếu nhanh 4 loại quan hệ PDM và Lead/Lag

| Ký hiệu | Ý nghĩa logic | Ví dụ thực tế trong dự án CareerPath AI |
| :---: | :--- | :--- |
| **`FS`** | Gói B bắt đầu sau khi gói A kết thúc | `1.3.1` → `1.3.2` (`M01` cần khung FastAPI) |
| **`SS`** | Gói B bắt đầu sau khi gói A đã bắt đầu | `1.3.5 SS +7d` → `1.3.6` (AI grounding gối đầu đối chiếu `M04`) |
| **`FF`** | Gói B kết thúc sau hoặc cùng lúc gói A kết thúc | `1.3.6 FF +2d` → `1.3.8` (React hoàn tất đồng bộ sau `M05`) |
| **`SF`** | Gói B kết thúc khi gói A bắt đầu *(hiếm dùng)* | Dừng hệ thống cũ khi hệ thống mới vận hành |

### 2.2. Bảng quan hệ phụ thuộc kỹ thuật PDM (26 gói)

| Mã WBS | Tên gói công việc | Tiền nhiệm (`Predecessors`) | Loại | Lead / Lag | Lý do phụ thuộc kỹ thuật |
| :--- | :--- | :--- | :---: | :---: | :--- |
| `1.1.1` | Thiết lập kho GitHub, danh sách nhóm và quy chuẩn Git | — *(Khởi đầu)* | `—` | `0` | Gói mở đầu dự án |
| `1.1.2` | Xác định bối cảnh, mục tiêu SMART và stakeholders | `1.1.1` | `FS` | `FS 0d` | Bắt đầu sau khi chốt kho GitHub & quy chuẩn |
| `1.1.3` | Xây dựng tuyên bố phạm vi, MoSCoW và tiêu chí nghiệm thu | `1.1.2` | `SS` | `SS+2d` | Song song hóa tuyên bố phạm vi sau khi khởi tạo bối cảnh 2 ngày |
| `1.1.4` | Xây dựng WBS 3 cấp và từ điển WBS | `1.1.3` | `SS` | `SS+2d` | Phân rã WBS song song khi đã có khung MoSCoW bước đầu |
| `1.1.5` | Xây dựng RACI và cơ chế kiểm soát phạm vi | `1.1.4` | `SS` | `SS+1d` | Lập RACI ngay sau khi có khung WBS 1 ngày |
| `1.1.6` | Xây dựng quy trình kiểm soát thay đổi và biểu mẫu CR | `1.1.5` | `SS` | `SS+1d` | Xây dựng quy trình CR song song theo ma trận RACI |
| `1.1.7` | Lập Gantt, Product Backlog, GitHub Projects và sổ rủi ro | `1.1.4`, `1.1.6` | `FF, SS` | `SS+2d`, `FF 0d` | Lập Gantt/Projects từ WBS & chốt cùng lúc hoàn tất CR |
| `1.2.1` | Thiết kế kiến trúc logic 5 tầng, PostgreSQL và REST API | `1.1.4` | `FS` | `FS 0d` | Đặc tả kiến trúc & API dựa trên cây WBS 3 cấp |
| `1.2.2` | Thiết kế luồng 5 bước và wireframe responsive | `1.1.3` | `FS` | `FS 0d` | Thiết kế wireframe dựa trên tuyên bố phạm vi & luồng MoSCoW |
| `1.2.3` | Chuẩn hóa bộ JD minh họa (kèm nguồn và ngày cập nhật) | `1.1.5` | `FS` | `FS 0d` | Chuẩn hóa 70 JD theo ma trận vai trò & phạm vi dữ liệu |
| `1.2.4` | Chuẩn bị bộ dữ liệu CV mẫu kiểm thử | `1.2.2` | `SS` | `SS+3d` | Chuẩn bị CV mẫu song song sau khi có luồng 5 bước 3 ngày |
| `1.3.1` | Khởi tạo Backend FastAPI, PostgreSQL, .env và hạ tầng | `1.2.1` | `SS` | `SS+4d` | Dựng khung Backend song song sau khi chốt kiến trúc lõi 4 ngày |
| `1.3.2` | [M01] Hồ sơ và tải CV | `1.3.1` | `FS` | `FS 0d` | Module M01 cần khung FastAPI & PostgreSQL |
| `1.3.3` | [M02] Trích xuất nội dung CV | `1.2.4`, `1.3.1` | `FS` | `FS 0d` | Trích xuất CV cần bộ CV mẫu kiểm thử & hạ tầng Backend |
| `1.3.4` | [M03] Danh sách, tìm/lọc và chi tiết JD | `1.2.3`, `1.3.1` | `FS` | `FS 0d` | Kho JD cần bộ 70 JD chuẩn hóa & hạ tầng Backend |
| `1.3.5` | [M04] Đối chiếu CV–JD và gợi ý việc làm | `1.3.3`, `1.3.4` | `SS` | `SS+5d` | Đối chiếu CV–JD chạy gối đầu sau M02/M03 5 ngày |
| `1.3.6` | [M05] AI tư vấn có căn cứ, rate limit & fallback | `1.3.5` | `SS` | `SS+7d` | AI grounding chạy gối đầu sau thuật toán đối chiếu 7 ngày |
| `1.3.7` | [M06] Bảo vệ, kiểm soát truy cập và xóa CV | `1.3.2`, `1.3.4` | `FS` | `FS 0d` | Kiểm soát truy cập/xóa CV cần M01 & M03 |
| `1.3.8` | Tích hợp Frontend Web responsive (React) luồng M01–M06 | `1.2.2`, `1.3.2`, `1.3.6` | `FF, FS, SS` | `FS 0d`, `SS+3d`, `FF+2d` | Frontend React nối luồng từ wireframe, M01 & hoàn tất cùng M05 (+2d) |
| `1.4.1` | [Tùy chọn - Should] Skill Gaps (S01) & Lộ trình học tập (S02) | `1.3.6` | `FS` | `FS 0d` | Mở rộng S01–S02 qua CR sau khi lõi AI M05 ổn định |
| `1.4.2` | [Tùy chọn - Should] Gợi ý sửa CV (S03) & Dashboard (S04) | `1.3.8` | `SS` | `SS+5d` | Mở rộng S03–S04 song song sau khi tích hợp FE–BE 5 ngày |
| `1.4.3` | [Tùy chọn - Could] Tính năng nâng cao ưu tiên thấp (C01–C04) | `1.3.8` | `SS` | `SS+5d` | Mở rộng C01–C04 song song khi còn đệm nguồn lực |
| `1.5.1` | Thiết kế bộ kịch bản kiểm thử (M01–M06, ca biên & lỗi) | `1.2.1`, `1.2.2` | `FS` | `FS 0d` | Thiết kế 48 test cases ngay sau khi chốt API & wireframe |
| `1.5.2` | Thực thi kiểm thử, ghi nhận Pass/Fail và minh chứng (D05) | `1.3.8`, `1.4.1`, `1.4.2`, `1.4.3`, `1.5.1` | `FS` | `FS 0d` | Thực thi kiểm thử sau khi khóa MVP & các CR được duyệt |
| `1.5.3` | Biên soạn tài liệu hướng dẫn sử dụng và vận hành (D06) | `1.3.8`, `1.5.2` | `SS` | `SS+7d`, `SS+2d` | Cập nhật hướng dẫn D06 song song sau khi chạy kiểm thử 2 ngày |
| `1.5.4` | Rà soát đồng bộ hồ sơ, checklist GitHub và bàn giao | `1.5.2`, `1.5.3` | `FS` | `FS 0d` | Nghiệm thu tổng thể và chốt hồ sơ bàn giao cuối cùng |

### 2.3. Kiểm tra tính hợp lệ của mạng công việc (`DAG`)
- [x] Đủ `26/26` gói WBS (`1.1.1`–`1.5.4`), `0` vòng lặp, `0` nút mồ côi (kiểm chứng topo sort Python).

> **Xác nhận (`@phuonglinn`):** `[x]` Đã rà soát bảng 26 gói WBS (`12h/w`), `HT-05` và PDM/DAG 24 tuần | Commit `[task04]`: `Update 01` | Ngày: `23/12/2026`
