# 04 – CHECKLIST TỰ KIỂM TRA ƯỚC LƯỢNG NGUỒN LỰC (15 TIÊU CHÍ): CAREERPATH AI

> **Đề tài NCKH (STT 57):** Nghiên cứu và xây dựng AI Agent tư vấn và tìm Job thông minh cho sinh viên mới ra trường  
> **Nhóm thực hiện:** Nhóm 6 (`nhom06-66httt1`) – Lớp `66HTTT1` (`CSE392`)  
> **Quy ước sử dụng:** Từng thành viên được phân công rà soát các tiêu chí dưới đây kiểm tra số liệu thực tế trong `01`, `02`, `03`, đánh dấu `[x]` khi xác nhận đạt và ghi bổ sung đường dẫn commit / ảnh chụp đồng bộ GitHub Project #10 nếu cần trước khi nộp bài.

---

## Bảng Checklist 15 Tiêu Chí Kiểm Tra (`C01–C15`)

### Nhóm A — Kiểm tra phạm vi và độ bao phủ ước lượng
| Mã | Trạng thái | Tiêu chí kiểm tra | Người phụ trách rà soát | Minh chứng / Vị trí đối chiếu |
| :---: | :---: | :--- | :--- | :--- |
| **`C01`** | `[x]` | 100% gói công việc WBS Cấp 3 (In-Scope: `1.1.1`–`1.5.4`) và GitHub Issues tương ứng đều có dòng ước lượng nguồn lực (không bỏ sót gói nào). | **Hoàng Ngọc Tú** (`@Ralph6726`) | [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) Mục 2: đủ 26/26 gói `1.1.1`–`1.5.4` khớp `03` & TH2. |
| **`C02`** | `[x]` | Đã tính đủ các **công việc ẩn thường bị bỏ quên**: họp nhóm định kỳ, thu thập/làm sạch dữ liệu, tích hợp hệ thống, kiểm thử, sửa lỗi (`Bug Fixing`), viết báo cáo NCKH và chuẩn bị slide bảo vệ. | **Nguyễn Phương Linh** (`@phuonglinn`) | [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) Mục 2: 5 dòng `HT-01`–`HT-05` (`87.00 giờ`). |
| **`C03`** | `[x]` | Tuyệt đối không đưa hạng mục thuộc danh sách **Out-of-Scope (`W01–W04`)** vào bảng ước lượng. | **Nguyễn Thị Hồng Hà** (`@hanguyen58`) | Không có gói `W01–W04` trong [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md); loại trừ rõ ở phần đầu tệp `02`. |
| **`C04`** | `[x]` | Đã tách bạch và ước lượng đủ cả nguồn lực nhân sự (`Human`) lẫn 3 nhóm phi nhân sự (`Compute`, `API/Dữ liệu/Phần mềm`, `Ngân sách`); sử dụng đơn vị đo thống nhất toàn bảng. | **Đinh Thị Kiều** (`@dinhthikieu1405-max`) | [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md) Mục 1–4 & [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) Mục 6 (giờ công, VNĐ). |

### Nhóm B — Kiểm tra phương pháp và độ tin cậy số liệu
| Mã | Trạng thái | Tiêu chí kiểm tra | Người phụ trách rà soát | Minh chứng / Vị trí đối chiếu |
| :---: | :---: | :--- | :--- | :--- |
| **`C05`** | `[x]` | Mọi gói công việc WBS Cấp 3 đều áp dụng ước lượng 3 điểm PERT thỏa mãn `O <= M <= P` và tính chính xác `E = (O + 4M + P) / 6`, `sigma = (P - O) / 6`, `V = sigma^2`, kèm `SQRT(SUM(V_i))` tổng hợp giai đoạn. | **Nguyễn Nho Nguyên** (`@nho-nguyen11`) | Toàn bộ 31 dòng (26 WBS + 5 HT) tại `02_bang_uoc_luong_pert_wbs.md` Mục 2 & Mục 3: `Sum E = 417.67h`, `Sum V = 131.22`, `sigma_tổng = 11.46h`. |
| **`C06`** | `[x]` | Các gói công việc có độ bất định cao (`sigma >= 2.00` hoặc chênh lệch `P - O >= 12h`) đã được đánh dấu cảnh báo rủi ro tiến độ kèm biện pháp kiểm soát. | **Trương Quốc Thái** (`@truongquocthai-tlu`) | Đã kiểm chứng cả 31 dòng tại `02_bang_uoc_luong_pert_wbs.md` Mục 2 & Mục 5: gắn đủ `[!] Cao` và biện pháp giảm thiểu cho 12 mục có `sigma >= 2.00` (`1.3.3`, `1.3.5`, `1.3.6`, `1.3.8`, `1.4.1`–`1.4.3`, `1.5.2`, `HT-01`, `HT-03`–`HT-05`). |
| **`C07`** | `[x]` | Có cột giải trình **Cơ sở ước lượng (Basis of Estimates)** định lượng rõ ràng (không điền số tròn cảm tính thiếu căn cứ). | **Hoàng Ngọc Tú** (`@Ralph6726`) | Cột cuối bảng PERT (`02` Mục 2) nêu định lượng cụ thể (số màn hình, endpoint, bảng ERD, `70` JD / `22` CV, `48` ca test, `12` buổi họp, ~35–40 trang báo cáo) & `@username` xác nhận. |
| **`C08`** | `[x]` | Quỹ giờ làm việc áp dụng hệ số hiệu suất thực tế (`Focus Factor = 0.75`), không giả định 100%; khoản **dự phòng rủi ro (`15%`)** được tách thành dòng riêng, không giấu đệm tùy tiện. | **Đinh Thị Kiều** (`@dinhthikieu1405-max`) | `Focus Factor = 0.75` tại `01` Mục 1 (`10.0h thô/w × 0.75 × 12 = 90.00h/người`, tổng **`540.00h`**); dòng dự phòng `15% = 62.65 giờ` (`3.834.030 VNĐ`) tách riêng ở `02` Mục 3 & 6.1. |

### Nhóm C — Kiểm tra đánh giá năng lực thực tế và cân bằng nguồn lực
| Mã | Trạng thái | Tiêu chí kiểm tra | Người phụ trách rà soát | Minh chứng / Vị trí đối chiếu |
| :---: | :---: | :--- | :--- | :--- |
| **`C09`** | `[ ]` | Quỹ giờ khả dụng (`Available Hours`) của từng thành viên đã trừ lịch học chính khóa, lịch thi giữa kỳ/cuối kỳ và lịch bận cá nhân. | **6/6 Thành viên** *(từng `@username` tự xác nhận)* | Đã đồng nhất khung **`12` tuần (`90.00h/người`, tổng `540.00h`)** kèm giảm tải `4` tuần thi (`W5–W6`, `W11–W12`: `<= 5.50h/tuần`, quỹ vận hành `492.00h`); **chờ 6/6 thành viên tự xác nhận lại**. |
| **`C10`** | `[x]` | Sau khi cân bằng tải, **không có thành viên nào bị quá tải (`Utilization > 100%`)** và chênh lệch `Utilization %` giữa thành viên cao nhất và thấp nhất `<= 20%`. | **Nguyễn Nho Nguyên** (`@nho-nguyen11`) | `03_danh_gia_va_can_bang_nguon_luc.md` Mục 4.2: trên trần `90.00h/người` từ **`69.48%` đến `88.31%`** (`0` người `> 100%`, chênh lệch Max–Min **`18.83% <= 20%`**; khớp bảng tải `W1–W12` tại Task 04). |
| **`C11`** | `[x]` | Đã hoàn thành **Skill Matrix**, chỉ rõ các **Skill Gap** và **Single Point of Failure**, kèm giờ đào tạo dự kiến và biện pháp dự phòng/Pair Work cụ thể. | **Trương Quốc Thái** (`@truongquocthai-tlu`) | Skill Matrix 6×7 & bảng giờ đào tạo (`14.00h`) + Pair Work tại `01` Mục 2 & 2.1; phân tích SPOF & độ nhạy tại `03` Mục 2, 2.1 & 4.3. |
| **`C12`** | `[x]` | Đã đánh giá tính khả thi của dữ liệu, cấu hình phần cứng/Cloud và chi phí; trả lời đủ 5 câu hỏi khả thi kèm phương án dự phòng miễn phí. | **Nguyễn Thị Hồng Hà** (`@hanguyen58`) & **Hoàng Ngọc Tú** (`@Ralph6726`) | `03_danh_gia_va_can_bang_nguon_luc.md` Mục 3.1–3.4 (bảng trả lời 5 câu hỏi Mục 10.4 TH3, phương án `0 VNĐ` với Gemini Free/Local). |

### Nhóm D — Kiểm tra tính đồng bộ với GitHub Projects và kỷ luật Git
| Mã | Trạng thái | Tiêu chí kiểm tra | Người phụ trách rà soát | Minh chứng / Vị trí đối chiếu |
| :---: | :---: | :--- | :--- | :--- |
| **`C13`** | `[ ]` | Trường `Estimate` và `Start Date`/`Target Date` trên **GitHub Projects (#10)** đã được cập nhật khớp với kết quả PERT sau cân bằng tải và có bình luận cập nhật trên các Issue điều chuyển. | **Đinh Thị Kiều** (`@dinhthikieu1405-max`) | Đã lập bảng ánh xạ `26` Issues (`#2`–`#27`) cho khung **`12` tuần (`84` ngày)** tại `03` Mục 5 & TH4 File `03` Mục 3; **chờ PM Kiều duyệt và cập nhật lên Project `#10`**. |
| **`C14`** | `[x]` | 100% thành viên có tên trong `danhsachnhom.md` tự tham gia ước lượng phần việc của mình và có ít nhất **01 commit** mang mã `[task03]` từ tài khoản GitHub cá nhân. | **Đinh Thị Kiều** (`@dinhthikieu1405-max`) & **6/6 Thành viên** | Đã kiểm chứng `git log --grep="task03"` có đủ **6/6 thành viên**: Kiều, Tú, Nguyên, Hà, Linh, Thái. |
| **`C15`** | `[x]` | Không commit vào nhánh `main`, không sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác (`~$*`, `*.zip`, `node_modules/`...). | **Trương Quốc Thái** (`@truongquocthai-tlu`) & **Đinh Thị Kiều** | Đã kiểm chứng nhánh `nhom06-66httt1` sạch tệp rác, không sửa `README.md`/`.gitignore`/`_template_nhom/`, `git ls-files -u` trống, `0` conflict marker và `git diff --check` đạt `0`. |

---

## Hướng Dẫn 6 Thành Viên Xác Nhận & Commit `[task03]`

1. Kéo bản nền mới nhất: `git pull --rebase origin nhom06-66httt1`.
2. Kiểm tra & cập nhật phần gắn `@username` của mình tại `01`, `02`, `03` theo khung **12 tuần (`90.00h/người`, tổng `540.00h` / `417.67h` cơ sở / `480.32h` kế hoạch)**.
3. Đánh dấu `[x]` vào các tiêu chí `C09` (sau khi 6/6 tự xác nhận lại `90.00h/người`) và `C13` (sau khi PM cập nhật Project `#10`).
4. Commit riêng từng thành viên bằng đúng tài khoản cá nhân:
   ```bash
   git add nhom06-66httt1/projects/01-nckh/03-uoc-luong-nguon-luc/
   git commit -m "docs(nhom06-66httt1): [task03] xac nhan quy gio 90h va uoc luong PERT 12 tuan"
   git push origin nhom06-66httt1
   ```