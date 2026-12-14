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
| **`C02`** | `[x]` | Đã tính đủ các **công việc ẩn thường bị bỏ quên**: họp nhóm định kỳ, thu thập/làm sạch dữ liệu, tích hợp hệ thống, kiểm thử, sửa lỗi (`Bug Fixing`), viết báo cáo NCKH và chuẩn bị slide bảo vệ. | **Nguyễn Phương Linh** (`@phuonglinn`) | [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) Mục 2: 5 dòng `HT-01`–`HT-05` (`42.50 giờ`). |
| **`C03`** | `[x]` | Tuyệt đối không đưa hạng mục thuộc danh sách **Out-of-Scope (`W01–W04`)** vào bảng ước lượng. | **Nguyễn Thị Hồng Hà** (`@hanguyen58`) | Không có gói `W01–W04` trong [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md); loại trừ ở phần đầu tệp `02`. |
| **`C04`** | `[x]` | Đã tách bạch và ước lượng đủ cả nguồn lực nhân sự (`Human`) lẫn 3 nhóm phi nhân sự (`Compute`, `API/Dữ liệu/Phần mềm`, `Ngân sách`); sử dụng đơn vị đo thống nhất toàn bảng. | **Đinh Thị Kiều** (`@dinhthikieu1405-max`) | [01_co_cau_va_nang_luc_nguon_luc.md](./01_co_cau_va_nang_luc_nguon_luc.md) Mục 1–4 & [02_bang_uoc_luong_pert_wbs.md](./02_bang_uoc_luong_pert_wbs.md) Mục 4 (giờ công, VNĐ). |

### Nhóm B — Kiểm tra phương pháp và độ tin cậy số liệu
| Mã | Trạng thái | Tiêu chí kiểm tra | Người phụ trách rà soát | Minh chứng / Vị trí đối chiếu |
| :---: | :---: | :--- | :--- | :--- |
| **`C05`** | `[x]` | Mọi gói công việc WBS Cấp 3 đều áp dụng ước lượng 3 điểm PERT thỏa mãn `O <= M <= P` và tính chính xác `E = (O + 4M + P) / 6`, `sigma = (P - O) / 6`, kèm `SQRT(SUM(sigma^2))` tổng hợp giai đoạn. | **Nguyễn Nho Nguyên** (`@nho-nguyen11`) | Toàn bộ 31 dòng (26 WBS + 5 HT) tại `02_bang_uoc_luong_pert_wbs.md` Mục 2 & Mục 3: `Sum E = 230.00h`, `sigma_tổng = 6.82h`. |
| **`C06`** | `[x]` | Các gói công việc có độ bất định cao (`sigma >= 2.00` hoặc chênh lệch `P - O` lớn) đã được đánh dấu cảnh báo rủi ro tiến độ. | **Trương Quốc Thái** (`@truongquocthai-tlu`) | Đã kiểm chứng cả 31 dòng tại `02_bang_uoc_luong_pert_wbs.md` Mục 2 & **Mục 3.1**: gắn đủ `[!]` và phân tích nguyên nhân/giảm thiểu/dự phòng cho 7 mục có `sigma >= 2.00` (`1.3.5`, `1.3.6`, `1.3.8`, `1.4.1`–`1.4.3`, `HT-04`). |
| **`C07`** | `[x]` | Có cột giải trình **Cơ sở ước lượng (Basis of Estimates)** rõ ràng (không điền số tròn cảm tính thiếu căn cứ). | **Hoàng Ngọc Tú** (`@Ralph6726`) | Cột cuối bảng PERT (`02` Mục 2) nêu rõ số màn hình, endpoint, số JD/CV, ca test và ghi chú `@username xác nhận`. |
| **`C08`** | `[x]` | Quỹ giờ làm việc áp dụng hệ số hiệu suất thực tế (`Focus Factor = 0.75`), không giả định 100%; khoản **dự phòng rủi ro (`15%`)** được tách thành dòng riêng, không giấu đệm tùy tiện. | **Đinh Thị Kiều** (`@dinhthikieu1405-max`) | `Focus Factor = 0.75` tại `01` Mục 1; dòng dự phòng `15% = 34.50 giờ` (`2.130.000 VNĐ`) tách riêng ở `02` Mục 3 & 4.1. |

### Nhóm C — Kiểm tra đánh giá năng lực thực tế và cân bằng nguồn lực
| Mã | Trạng thái | Tiêu chí kiểm tra | Người phụ trách rà soát | Minh chứng / Vị trí đối chiếu |
| :---: | :---: | :--- | :--- | :--- |
| **`C09`** | `[ ]` | Quỹ giờ khả dụng (`Available Hours`) của từng thành viên đã trừ lịch học chính khóa, lịch thi giữa kỳ/cuối kỳ và lịch bận cá nhân. | **6/6 Thành viên** *(từng `@username` tự xác nhận)* | Đã xác nhận `5/6` thành viên (`Kiều`, `Linh`, `Hà`, `Tú`, `Nguyên`, tổng `306.00h`); **còn chờ `@truongquocthai-tlu` xác nhận giờ rảnh thực tế ở `01` Mục 1**. |
| **`C10`** | `[x]` | Sau khi cân bằng tải, **không có thành viên nào bị quá tải (`Utilization > 100%`)** và chênh lệch `Utilization %` giữa thành viên cao nhất và thấp nhất `<= 20%`. | **Nguyễn Nho Nguyên** (`@nho-nguyen11`) | `03_danh_gia_va_can_bang_nguon_luc.md` Mục 4.2: sau cân bằng từ `67.78%` đến `78.89%` (lệch `11.11% <= 20%`, 0 người quá tải). |
| **`C11`** | `[ ]` | Đã hoàn thành **Skill Matrix**, chỉ rõ các **Skill Gap** và **Single Point of Failure**, kèm giờ đào tạo dự kiến và biện pháp dự phòng/Pair Work cụ thể. | **Trương Quốc Thái** (`@truongquocthai-tlu`) | Skill Matrix 6×7, bảng giờ đào tạo (`9.00h`) & kế hoạch đào tạo FastAPI `4.00h` tại `01` Mục 2, 2.1, **2.2**; phân tích SPOF & độ nhạy tại `03` Mục 2, **2.1**, **4.3** *(chờ `@truongquocthai-tlu` xác nhận dòng Skill Matrix và nhận bàn giao `1.3.2`)*. |
| **`C12`** | `[x]` | Đã đánh giá tính khả thi của dữ liệu, cấu hình phần cứng/Cloud và chi phí; trả lời đủ 5 câu hỏi khả thi kèm phương án dự phòng miễn phí. | **Nguyễn Thị Hồng Hà** (`@hanguyen58`) & **Hoàng Ngọc Tú** (`@Ralph6726`) | `03_danh_gia_va_can_bang_nguon_luc.md` Mục 3.1–3.4 (bảng trả lời 5 câu hỏi Mục 10.4 TH3, phương án `0 VNĐ` với Gemini Free/Local). |

### Nhóm D — Kiểm tra tính đồng bộ với GitHub Projects và kỷ luật Git
| Mã | Trạng thái | Tiêu chí kiểm tra | Người phụ trách rà soát | Minh chứng / Vị trí đối chiếu |
| :---: | :---: | :--- | :--- | :--- |
| **`C13`** | `[ ]` | Trường `Estimate` và `Start Date`/`Target Date` trên **GitHub Projects (#10)** đã được cập nhật khớp với kết quả PERT sau cân bằng tải và có bình luận cập nhật trên các Issue điều chuyển. | **Đinh Thị Kiều** (`@dinhthikieu1405-max`) | Đã lập bảng ánh xạ `Estimate`/`Dates` và mẫu bình luận Step 5 tại `03` Mục 5 & 5.1; **chờ Kiều kiểm tra xác nhận giao diện Project #10 và bình luận trên 5 Issue điều chuyển (`1.2.1`, `1.2.4`, `1.3.2`, `1.4.3`, `1.5.4`)**. |
| **`C14`** | `[x]` | 100% thành viên có tên trong `danhsachnhom.md` tự tham gia ước lượng phần việc của mình và có ít nhất **01 commit** mang mã `[task03]` từ tài khoản GitHub cá nhân. | **Đinh Thị Kiều** (`@dinhthikieu1405-max`) & **6/6 Thành viên** | Đã kiểm chứng `git log --grep="task03"` có đủ **6/6 thành viên**: Kiều (`280f723`..`372045a`), Tú (`f7af158`), Nguyên (`0fd5ee5`..`72af3d0`), Hà (`b4edb19`), Linh (`09c0186`..`1676dab`), Thái (`2f0a977`..`aa1138b`). |
| **`C15`** | `[ ]` | Không commit vào nhánh `main`, không sửa tệp gốc (`README.md`, `.gitignore`, `_template_nhom/`), không đẩy tệp rác (`~$*`, `*.zip`, `node_modules/`...). | **Trương Quốc Thái** (`@truongquocthai-tlu`) & **Đinh Thị Kiều** | Đã giải quyết 2 khối conflict trong `01` (từ commit `29ba1af`), `git ls-files -u` trống, `git diff --check` đạt `0`, sạch tệp rác và không sửa tệp gốc; **giữ `[ ]` chờ kiểm tra chéo lần cuối sau khi commit/push bản hoàn thiện**. |

---

## Hướng Dẫn 6 Thành Viên Xác Nhận & Commit `[task03]`

1. Kéo bản nền mới nhất: `git pull origin nhom06-66httt1`.
2. Kiểm tra & cập nhật phần gắn `@username` của mình tại `01`, `02`, `03` (nếu thay đổi `O, M, P` hoặc giờ rảnh, cập nhật đồng bộ sang `E`, `sigma` và `Utilization %`).
3. Đánh dấu `[x]` vào các tiêu chí `C09`, `C13`, `C14`, `C15` khi hoàn tất kiểm tra thực tế.
4. Commit riêng từng thành viên bằng đúng tài khoản cá nhân:
   ```bash
   git add nhom06-66httt1/projects/01-nckh/03-uoc-luong-nguon-luc/
   git commit -m "docs(nhom06-66httt1): [task03] xac nhan nguon luc va uoc luong PERT phan viec ca nhan"
   git push origin nhom06-66httt1
   ```
