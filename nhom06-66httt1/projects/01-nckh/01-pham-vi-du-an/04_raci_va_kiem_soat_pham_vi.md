# 04 – MA TRẬN RACI VÀ KIỂM SOÁT PHẠM VI DỰ ÁN: CAREERPATH AI

> **Tên đề tài gốc (STT 57):** Nghiên cứu và xây dựng AI Agent tư vấn và tìm Job thông minh cho sinh viên mới ra trường *(Nguồn: DS đề tài NCKH sinh viên, lần thứ 40.xlsx, STT 57)*  
> **Tên sản phẩm đề xuất:** CareerPath AI – Trợ lý nghề nghiệp thông minh  
> **Học phần & Nhóm thực hiện:** CSE392 – Quản lý dự án CNTT | Lớp `66HTTT1` | Nhóm 6 (`nhom06-66httt1`)  
> **Người phụ trách tài liệu:** Nguyễn Nho Nguyên (`2251172442`) – Thành viên (`Dev/QA`)  
> **Điều phối chung & Hỗ trợ chuyên môn:** Đinh Thị Kiều (`2451160801` – `PM`, điều phối chung) | Trương Quốc Thái (`2151163723` – `QA`, hỗ trợ chuyên môn & kiểm soát thay đổi phạm vi)  
> **Trạng thái:** Bản dự thảo hoàn chỉnh (`v0.2`) sử dụng chính xác **26 gói công việc cấp cuối** trong [03_wbs_phan_ra_cong_viec.md](./03_wbs_phan_ra_cong_viec.md), bám sát **Báo cáo phân tích phạm vi dự án CareerPath AI (TH1)**, [02_tuyen_bo_pham_vi.md](./02_tuyen_bo_pham_vi.md) và đồng bộ quy trình Change Request với [05_kiem_soat_thay_doi_pham_vi.md](./05_kiem_soat_thay_doi_pham_vi.md).

---

## 1. Mục Đích, Nguyên Tắc RACI Và Vai Trò Đã Xác Nhận

### 1.1. Mục đích
Tài liệu này quy định đầy đủ 3 trụ cột quản trị thực thi của Nhóm 6:
1. **Ma trận RACI** cho toàn bộ **26 gói công việc cấp cuối (`1.1.1`–`1.5.4`)** trong WBS của [03_wbs_phan_ra_cong_viec.md](./03_wbs_phan_ra_cong_viec.md).
2. **Cơ chế kiểm soát phạm vi dự án** gắn với 6 hạng mục lõi `M01–M06`, ranh giới ngoài phạm vi `W01–W04`, checklist 3 trụ cột (`Công nghệ`, `Hạ tầng/API`, `UI/UX`), bảng nghiệm thu `M01–M06` và 4 rủi ro chính trong Báo cáo TH1.
3. **Quy trình kiểm soát thay đổi (Change Request – CR)** và phân trách nhiệm thực thi CR, đồng bộ nhất quán với biểu mẫu CR và Change Log tại [05_kiem_soat_thay_doi_pham_vi.md](./05_kiem_soat_thay_doi_pham_vi.md).

### 1.2. Quy ước ký hiệu RACI
| Ký hiệu | Vai trò | Quy tắc áp dụng |
| :---: | :--- | :--- |
| **`R`** | **Responsible** *(Người thực hiện)* | Thành viên trực tiếp thực hiện công việc và tạo đầu ra của gói WBS. **Mỗi dòng phải có ít nhất một `R`.** |
| **`A`** | **Accountable** *(Người chịu trách nhiệm cuối cùng / Phê duyệt)* | Thành viên điều phối, kiểm tra đầu ra và chịu trách nhiệm nghiệm thu cuối cùng. **Mỗi dòng chỉ có đúng một `A`.** *(`A/R` nghĩa là vừa chịu trách nhiệm cuối cùng vừa trực tiếp thực hiện).* |
| **`C`** | **Consulted** *(Người được tham vấn)* | Thành viên đóng góp chuyên môn, đối chiếu tài liệu hoặc rà soát chất lượng trước khi chốt (trao đổi hai chiều). |
| **`I`** | **Informed** *(Người được thông báo)* | Thành viên được cập nhật kết quả, tiến độ hoặc quyết định thay đổi sau khi hoàn tất bước công việc. |

### 1.3. Vai trò dự án đã được nhóm xác nhận & nguyên tắc không gán giả định
Căn cứ [danhsachnhom.md](../../../danhsachnhom.md), năng lực và vai trò dự án chính thức của 6 thành viên Nhóm 6 đã được xác nhận gồm:

| STT | Thành viên | Mã SV | Vai trò dự án chính thức | Năng lực & nhiệm vụ đã xác nhận |
| :-: | :--- | :---: | :--- | :--- |
| 1 | **Đinh Thị Kiều** | `2451160801` | **Nhóm trưởng (`PM`)** | Quản lý GitHub, cập nhật `danhsachnhom.md`, **điều phối chung** và rà soát tổng thể; chủ trì xem xét phê duyệt cấp nhóm. |
| 2 | **Nguyễn Phương Linh** | `2451160805` | **Thành viên (`BA`)** | Biên soạn `01_tong_quan_va_muc_tieu.md` (Tổng quan, mục tiêu SMART, Stakeholders); rà soát nghiệp vụ & tài liệu hướng dẫn. |
| 3 | **Nguyễn Thị Hồng Hà** | `2451165388` | **Thành viên (`BA/QA`)** | Biên soạn `02_tuyen_bo_pham_vi.md` (Deliverables, tiêu chí nghiệm thu, In/Out-of-Scope); phối hợp BA và kiểm thử nghiệm thu. |
| 4 | **Hoàng Ngọc Tú** | `2451160842` | **Thành viên (`Dev/BA`)** | Biên soạn `03_wbs_phan_ra_cong_viec.md` (WBS 3 cấp và Từ điển WBS); tham gia thiết kế & phát triển kỹ thuật theo vai trò `Dev/BA`. |
| 5 | **Nguyễn Nho Nguyên** | `2251172442` | **Thành viên (`Dev/QA`)** | Biên soạn `04_raci_va_kiem_soat_pham_vi.md` (Ma trận RACI và quy trình Change Request); tham gia phát triển & kiểm thử theo vai trò `Dev/QA`. |
| 6 | **Trương Quốc Thái** | `2151163723` | **Thành viên (`QA`)** | Kiểm soát thay đổi phạm vi (`05_kiem_soat_thay_doi_pham_vi.md`), tổng hợp tài liệu NCKH gốc, **hỗ trợ chuyên môn** và kiểm thử chất lượng hồ sơ. |

> **Nguyên tắc không gán giả định thành trách nhiệm chính thức:**
> 1. Các gói **`1.1.1`–`1.1.6` (Task 01)** phản ánh **phân công chính thức đã được cả nhóm xác nhận** tại `danhsachnhom.md`.
> 2. Các gói **`1.1.7` và `1.2`–`1.5`** được phân bổ **đúng theo vai trò dự án (`PM / BA / BA-QA / Dev-BA / Dev-QA / QA`)** ở mức **đề xuất chờ nhóm chốt chi tiết**: **Kiều (`PM`)** giữ vai trò điều phối chung (`A`), **Thái (`QA`)** hỗ trợ chuyên môn (`C`/`R` kiểm soát chất lượng và thay đổi), còn các đầu việc kỹ thuật/kiểm thử cụ thể không tự gán cứng tên cá nhân trước khi nhóm họp thống nhất phân chia module.
> 3. Các gói **`1.4.1`–`1.4.3` (`Should/Could`)** giữ trạng thái **`[Tùy chọn có điều kiện]`** — chỉ kích hoạt trách nhiệm thực hiện sau khi có phiếu CR được phê duyệt.

---

## 2. Ma Trận RACI Trên Toàn Bộ 26 Gói Cấp Cuối WBS (`1.1.1`–`1.5.4`)

*Kiểm tra ràng buộc: 6 thành viên đủ cột; mỗi dòng có **đúng 1 `A`** (hoặc `A/R`) và **ít nhất 1 `R`**.*

| Mã WBS | Tên gói công việc cấp cuối *(khớp 100% file `03`)* | Kiều (`PM`) | Linh (`BA`) | Hà (`BA/QA`) | Tú (`Dev/BA`) | Nguyên (`Dev/QA`) | Thái (`QA`) | Trạng thái xác nhận |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **`1.1.1`** | Thiết lập kho lưu trữ nhóm, danh sách thành viên và quy chuẩn Git | **`A/R`** | `I` | `I` | `I` | `I` | `C` | **Đã xác nhận** *(Task 01)* |
| **`1.1.2`** | Xác định bối cảnh, mục tiêu SMART, đối tượng và các bên liên quan | **`A`** | **`R`** | `C` | `I` | `I` | `C` | **Đã xác nhận** *(Task 01)* |
| **`1.1.3`** | Xây dựng tuyên bố phạm vi, 3 trụ cột dự kiến, 18 mã MoSCoW và tiêu chí nghiệm thu | **`A`** | `C` | **`R`** | `I` | `I` | `C` | **Đã xác nhận** *(Task 01)* |
| **`1.1.4`** | Xây dựng cấu trúc WBS 3 cấp và Từ điển WBS | **`A`** | `C` | `C` | **`R`** | `C` | `C` | **Đã xác nhận** *(Task 01)* |
| **`1.1.5`** | Xây dựng ma trận RACI và cơ chế phối hợp kiểm soát phạm vi | **`A`** | `I` | `C` | `C` | **`R`** | `C` | **Đã xác nhận** *(Task 01)* |
| **`1.1.6`** | Xây dựng quy trình kiểm soát thay đổi phạm vi và biểu mẫu Change Request | **`A`** | `I` | `C` | `I` | `C` | **`R`** | **Đã xác nhận** *(Task 01)* |
| **`1.1.7`** | Lập lịch biểu (Gantt), Product Backlog, GitHub Projects và Sổ đăng ký rủi ro (4 rủi ro chính) | **`A/R`** | `C` | `C` | `C` | `C` | **`R`** | Đề xuất theo vai trò `PM/QA` *(chờ chốt)* |
| **`1.2.1`** | Thử nghiệm & chốt kiến trúc logic 5 tầng, CSDL PostgreSQL và đặc tả 6 nhóm REST API (`M01–M06`) | **`A`** | `C` | `C` | **`R`** | **`R`** | `C` | Đề xuất theo vai trò `Dev` *(chờ chốt)* |
| **`1.2.2`** | Thiết kế luồng 5 bước và wireframe web responsive (màn hình, trạng thái tải và lỗi) | **`A`** | **`R`** | **`R`** | `C` | `C` | `C` | Đề xuất theo vai trò `BA` *(chờ chốt)* |
| **`1.2.3`** | Biên soạn và chuẩn hóa bộ dữ liệu JD minh họa (kèm nguồn và ngày cập nhật) | **`A`** | **`R`** | **`R`** | `C` | `I` | `C` | Đề xuất theo vai trò `BA` *(chờ chốt)* |
| **`1.2.4`** | Chuẩn bị bộ dữ liệu CV mẫu kiểm thử (PDF/DOCX hợp lệ ẩn danh và ca tệp lỗi/scan) | **`A`** | `C` | `C` | `I` | **`R`** | **`R`** | Đề xuất theo vai trò `QA` *(chờ chốt)* |
| **`1.3.1`** | Dựng khung Backend Python/FastAPI, PostgreSQL, biến môi trường bảo mật và cấu hình local/hosting | **`A`** | `I` | `I` | **`R`** | **`R`** | `C` | Đề xuất theo vai trò `Dev` *(nếu làm `D04`)* |
| **`1.3.2`** | Phát triển chức năng Hồ sơ và tải CV (`M01`: `POST /api/profiles`, `POST /api/cvs`) | **`A`** | `C` | `C` | **`R`** | **`R`** | `C` | Đề xuất theo vai trò `Dev` *(nếu làm `D04`)* |
| **`1.3.3`** | Phát triển chức năng Trích xuất nội dung CV (`M02`: `POST /api/cvs/{id}/extract`) | **`A`** | `C` | `C` | **`R`** | **`R`** | `C` | Đề xuất theo vai trò `Dev` *(nếu làm `D04`)* |
| **`1.3.4`** | Phát triển chức năng Danh sách, tìm/lọc và chi tiết JD (`M03`: `GET /api/jobs`, `GET /api/jobs/{id}`) | **`A`** | `C` | `C` | **`R`** | **`R`** | `C` | Đề xuất theo vai trò `Dev` *(nếu làm `D04`)* |
| **`1.3.5`** | Phát triển chức năng Đối chiếu CV–JD và gợi ý việc làm có minh chứng (`M04`: `POST /api/matches`) | **`A`** | `C` | `C` | **`R`** | **`R`** | `C` | Đề xuất theo vai trò `Dev` *(nếu làm `D04`)* |
| **`1.3.6`** | Phát triển chức năng AI tư vấn có căn cứ, rate limit và xử lý lỗi API (`M05`: `POST /api/advice`) | **`A`** | `C` | `C` | **`R`** | **`R`** | `C` | Đề xuất theo vai trò `Dev` *(nếu làm `D04`)* |
| **`1.3.7`** | Phát triển chức năng Bảo vệ, kiểm soát truy cập và xóa CV (`M06`: `DELETE /api/cvs/{id}`) | **`A`** | `I` | `C` | **`R`** | **`R`** | `C` | Đề xuất theo vai trò `Dev` *(nếu làm `D04`)* |
| **`1.3.8`** | Phát triển Frontend Web responsive (`React`) tích hợp khép kín luồng nghiệp vụ `M01–M06` | **`A`** | `C` | `C` | **`R`** | **`R`** | `C` | Đề xuất theo vai trò `Dev` *(nếu làm `D04`)* |
| **`1.4.1`** | `[Tùy chọn - Should]` Phân tích khoảng trống kỹ năng chi tiết (`S01`) và Lộ trình học tập (`S02`) | **`A`** | `C` | `C` | **`R`** | **`R`** | `C` | `[Tùy chọn có điều kiện]` *(qua CR)* |
| **`1.4.2`** | `[Tùy chọn - Should]` Gợi ý chỉnh sửa CV có duyệt (`S03`) và Theo dõi ứng tuyển / Dashboard (`S04`) | **`A`** | `C` | `C` | **`R`** | **`R`** | `C` | `[Tùy chọn có điều kiện]` *(qua CR)* |
| **`1.4.3`** | `[Tùy chọn - Could]` Tính năng nâng cao ưu tiên thấp (`C01–C04`) | **`A`** | `C` | `C` | **`R`** | **`R`** | `C` | `[Tùy chọn có điều kiện]` *(qua CR)* |
| **`1.5.1`** | Thiết kế bộ kịch bản kiểm thử (Test Cases) theo bảng nghiệm thu `M01–M06` và ca biên/lỗi | **`A`** | `C` | **`R`** | `I` | **`R`** | **`R`** | Đề xuất theo vai trò `QA` *(chờ chốt)* |
| **`1.5.2`** | Thực thi kiểm thử, ghi nhận Pass/Fail và tổng hợp minh chứng quan sát được (`D05`) | **`A`** | `I` | **`R`** | `C` | **`R`** | **`R`** | Đề xuất theo vai trò `QA` *(chờ chốt)* |
| **`1.5.3`** | Biên soạn tài liệu hướng dẫn sử dụng và cấu hình vận hành (`D06`) | **`A`** | **`R`** | **`R`** | `C` | `C` | `C` | Đề xuất theo vai trò `BA/QA` *(chờ chốt)* |
| **`1.5.4`** | Rà soát đồng bộ hồ sơ, kiểm tra checklist GitHub và bàn giao kết quả học phần | **`A/R`** | `C` | `C` | `C` | `C` | **`R`** | Đề xuất theo vai trò `PM/QA` *(chờ chốt)* |

> **Lưu ý về phân công chi tiết khối `Dev` (`1.2.1`, `1.3.1`–`1.3.8`, `1.4.1`–`1.4.3`):** Cả **Tú (`Dev/BA`)** và **Nguyên (`Dev/QA`)** đều giữ vai trò `R` ở mức đề xuất theo vai trò dự án, dưới sự điều phối chung của **Kiều (`PM`)** và hỗ trợ chuyên môn/QA của **Thái (`QA`)**. Nhóm sẽ họp chốt người phụ trách chính từng module (Frontend React, Backend FastAPI, PostgreSQL, xử lý CV PDF/DOCX, tích hợp API AI) trước khi bắt đầu triển khai, tránh gán giả định khi chưa thống nhất.

---

## 3. Cơ Chế Kiểm Soát Phạm Vi, Ba Trụ Cột Và Bốn Rủi Ro Chính

### 3.1. Nguyên tắc kiểm soát phạm vi và luồng ưu tiên MoSCoW
1. **Bảo vệ tuyệt đối lõi `Must Have (M01–M06)`:** Hoàn thành toàn bộ `M01–M06` và đạt 100% ca kiểm thử nghiệm thu (`1.5.1`–`1.5.2`) trước khi xem xét mở rộng sang `Should` (`S01–S04`) hoặc `Could` (`C01–C04`).
2. **Giữ vững ranh giới `Won't Have (W01–W04)`:** Không phát triển sàn tuyển dụng hoàn chỉnh (`W02`), không tự động gửi CV (`W01`), không làm app di động riêng (`W03`), không tự huấn luyện LLM từ đầu (`W04`).
3. **Không công bố vượt thực tế:** Mọi phương án trong giai đoạn phân tích đều giữ đúng trạng thái dự kiến; chỉ ghi nhận minh chứng thực tế (`D04`, `D05`, `D06`) sau khi có sản phẩm và kết quả kiểm thử quan sát được.

### 3.2. Kiểm soát 3 trụ cột và 4 rủi ro chính theo Báo cáo TH1

| Trụ cột / Rủi ro | Điều kiện kiểm soát bắt buộc *(theo Báo cáo TH1 & file `02`)* | Gói WBS áp dụng | Đầu mối điều phối & rà soát |
| :--- | :--- | :---: | :--- |
| **Trụ cột 1: Công nghệ** *(Đề xuất; cần thử nghiệm)* | Kiểm chứng stack `React`, `Python/FastAPI`, `PostgreSQL`, `PyMuPDF`, `python-docx`, `Gemini/OpenAI API`; chỉ khảo sát `Flutter Web` nếu giảng viên yêu cầu (qua CR). | `1.2.1`, `1.3.1`–`1.3.8` | **Kiều (`A`)** điều phối; **Tú & Nguyên (`R`)** thử nghiệm; **Thái (`C`)** rà soát phạm vi công nghệ. |
| **Trụ cột 2: Hạ tầng & API** *(Đề xuất; cần thử nghiệm)* | Khóa API/DB đặt trong biến môi trường phía máy chủ (`.env`), dùng HTTPS khi triển khai ngoài local, hosting demo (`Vercel/Render`) chỉ dùng khi cần & đủ nguồn lực; giữ đủ 6 nhóm REST API `M01–M06`. | `1.2.1`, `1.3.1`–`1.3.7` | **Kiều (`A`)** điều phối; **Tú & Nguyên (`R`)** cấu hình; **Thái (`C`)** kiểm tra an toàn & bảo mật repo. |
| **Trụ cột 3: UI/UX** *(Đề xuất; cần thiết kế và kiểm thử)* | Web responsive bám đủ luồng 5 bước, hiển thị căn cứ tư vấn CV–JD, trạng thái tải và thông báo lỗi; người dùng tự quyết định ứng tuyển. | `1.2.2`, `1.3.8`, `1.5.1`–`1.5.2` | **Kiều (`A`)** điều phối; **Linh & Hà (`R` thiết kế)**; **Hà, Nguyên, Thái (`R` kiểm thử)**. |
| **Rủi ro 1 (`R01`): JD lỗi thời** | Mọi JD mẫu phải ghi rõ **nguồn dữ liệu** và **ngày thu thập/cập nhật**; không thu thập trái phép. | `1.2.3`, `1.3.4`, `1.5.1` | **Linh & Hà (`R` dữ liệu)**; **Thái (`C`)** kiểm tra nguồn & ngày JD. |
| **Rủi ro 2 (`R02`): AI thiếu căn cứ** | Đối chiếu tách rõ yêu cầu **phù hợp** và **thiếu minh chứng**; tư vấn AI phải bám sát căn cứ CV–JD. | `1.3.5`, `1.3.6`, `1.5.1`–`1.5.2` | **Tú & Nguyên (`R` kỹ thuật)**; **Hà, Nguyên, Thái (`R` kiểm thử)**. |
| **Rủi ro 3 (`R03`): Lộ dữ liệu cá nhân** | Dùng CV giả lập/ẩn danh khi thử nghiệm; giảm thông tin nhạy cảm trước khi gửi API AI; `DELETE /api/cvs/{id}` xóa triệt để và chặn truy cập trái phép. | `1.2.4`, `1.3.6`, `1.3.7`, `1.5.2` | **Nguyên & Thái (`R` mẫu ẩn danh & test `M06`)**; **Kiều (`A`)** rà soát repo không lộ CV/key. |
| **Rủi ro 4 (`R04`): Vượt chi phí API** | Giới hạn lượt gọi (rate limit), thiết lập ngân sách API thử nghiệm và xử lý lỗi an toàn khi vượt hạn mức hoặc API gián đoạn. | `1.3.6`, `1.4.1`–`1.4.3`, `1.5.2` | **Kiều (`A`)** theo dõi ngân sách; **Thái (`C`)** kiểm tra tác động chi phí trong mọi CR. |

---

## 4. Quy Trình Kiểm Soát Thay Đổi (Change Request) Và Đồng Bộ Với File `05`

> **Phân định ranh giới với tài liệu của Thái ([05_kiem_soat_thay_doi_pham_vi.md](./05_kiem_soat_thay_doi_pham_vi.md)):**  
> File `04` giữ đầy đủ nội dung bắt buộc về **nguyên tắc kích hoạt CR, quy trình xử lý CR 6 bước gắn với ma trận RACI và thẩm quyền phê duyệt**; đồng thời dẫn chiếu trực tiếp sang **sơ đồ Mermaid, Biểu mẫu CR Template, 3 ví dụ minh họa và Change Log / Lịch sử phiên bản** trong file `05` để tránh trùng lặp và giữ một nguồn dữ liệu thống nhất.

### 4.1. Các thay đổi bắt buộc phải đi qua Change Request (CR)
1. Bổ sung, cắt giảm hoặc sửa tiêu chí nghiệm thu của **18 hạng mục MoSCoW** hoặc **26 gói WBS (`1.1.1`–`1.5.4`)**.
2. Kích hoạt bất kỳ gói **`[Tùy chọn có điều kiện]` (`1.4.1`–`1.4.3`)** sau khi hoàn tất lõi `M01–M06`.
3. Thay đổi phương án công nghệ/hạ tầng chính (như khảo sát `Flutter Web` khi giảng viên yêu cầu, thay đổi hosting/CSDL/API AI) hoặc thay đổi danh mục REST API.
4. Điều chỉnh phân công `R/A` làm ảnh hưởng tiến độ bàn giao `D01–D06`.

### 4.2. Ma trận RACI trong luồng xử lý Change Request (6 bước)
Đồng bộ 1-1 với luồng 6 bước tại [05_kiem_soat_thay_doi_pham_vi.md](./05_kiem_soat_thay_doi_pham_vi.md#L172-L182):

| Bước | Hoạt động chính | Kiều (`PM`) | Linh (`BA`) | Hà (`BA/QA`) | Tú (`Dev/BA`) | Nguyên (`Dev/QA`) | Thái (`QA`) | Kết quả & tham chiếu file `05` |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1** | **Đề xuất & Tiếp nhận CR** *(thành viên phát hiện điền mẫu CR gửi Thái)* | `I` | `C` | `C` | `C` | `C` | **`A/R`** | Phiếu CR theo Biểu mẫu Mục 5 file `05`. |
| **2** | **Sàng lọc sơ bộ** *(cấp mã `CR-XXX`, kiểm tra `W01–W04` & `NFR`)* | `I` | `I` | `C` | `I` | `I` | **`A/R`** | Phân mức CR hoặc `Từ chối nhanh` có căn cứ. |
| **3** | **Phân tích tác động 6 chiều** *(MoSCoW, SMART/FR-NFR, WBS, RACI, API, Rủi ro)* | **`A`** | **`R`** | **`R`** | **`R`** | **`R`** | **`R`** | Đánh giá đủ 6 chiều trên `01`–`05`. |
| **4** | **Xem xét & Ra quyết định** *(Phê duyệt / Có điều kiện / Hoãn / Từ chối)* | **`A/R`** | `C` | `C` | `C` | `C` | `C` | Quyết định chính thức; tham vấn GVHD nếu Mức 3. |
| **5** | **Thực thi & Đồng bộ tài liệu** *(cập nhật `01`–`05`, WBS, RACI)* | **`A`** | **`R`** | **`R`** | **`R`** | **`R`** | **`R`** | Đồng bộ hồ sơ trên nhánh `nhom06-66httt1`. |
| **6** | **Xác minh, Đóng CR & Cập nhật Change Log** | **`A`** | `I` | `I` | `I` | `I` | **`R`** | Thái kiểm tra chéo & ghi Change Log; Kiều đóng `Closed`. |

### 4.3. Thẩm quyền phê duyệt & các điểm đang chờ trao đổi thống nhất với Thái (`05`)
Theo [05_kiem_soat_thay_doi_pham_vi.md](./05_kiem_soat_thay_doi_pham_vi.md#L144-L190), các tham số dưới đây đang ở trạng thái `[Đề xuất – cần nhóm xác nhận]`, cần **Nguyên (`04`)** trao đổi cùng **Thái (`05`)** và trình **Kiều (`PM`)** + cả nhóm chốt trước khi nâng lên `v1.0`:
- **Mức 1 – Nhỏ (Minor):** Không đổi MoSCoW, không chạm `M01–M06`, không tăng chi phí API, không trễ hạn → Đề xuất: **Thái** + chủ sở hữu tài liệu liên quan rà soát, báo cáo **Kiều (`PM`)** xác nhận *(SLA đề xuất: `24 giờ`)*.
- **Mức 2 – Trung bình (Moderate):** Sửa tiêu chí nghiệm thu, điều chỉnh WBS/RACI hoặc kích hoạt `Should/Could` sau khi xong `M01–M06` → Đề xuất: **CCB nội bộ Nhóm 6** biểu quyết đa số `≥ 4/6` thành viên gồm PM và chủ sở hữu mảng liên quan *(SLA đề xuất: `48 giờ`)*.
- **Mức 3 – Lớn (Major):** Tác động lõi `M01–M06`, đổi mục tiêu/công nghệ chính hoặc chạm `W01–W04` → Đề xuất: Toàn bộ Nhóm 6 xem xét (từ chối mặc định `W01–W04`), **xin ý kiến Giảng viên hướng dẫn (Đỗ Oanh Cường)** nếu ảnh hưởng định hướng đề tài STT 57 hoặc sản phẩm bàn giao học phần *(SLA đề xuất: `72 giờ` hoặc theo lịch GVHD)*.

---

## 5. Checklist Đồng Bộ & Nội Dung Cần Nhóm Xác Nhận Chốt `v1.0`

- [ ] **Trao đổi giữa Nguyên (`04`) và Thái (`05`):** Thống nhất ranh giới phân công giữa `04` (RACI + kiểm soát phạm vi/CR cấp điều phối) và `05` (quy trình chi tiết, biểu mẫu CR, ví dụ minh họa, Change Log); kiểm tra khớp 100% vai trò và thuật ngữ.
- [ ] **Đối chiếu đồng bộ với Tú (`03`):** Khóa chính thức bộ **26 mã WBS cấp cuối (`1.1.1`–`1.5.4`)** dùng chung cho `03`, `04` và `05`.
- [ ] **Cập nhật sau khi Linh hoàn thiện file `01`:** Đối chiếu lại mã mục tiêu SMART từ [01_tong_quan_va_muc_tieu.md](./01_tong_quan_va_muc_tieu.md) vào `1.1.2` và checklist kiểm soát tác động CR.
- [ ] **Cả nhóm biểu quyết chốt:**
  1. Các tham số CR đề xuất (`4/6` CCB nội bộ, `24h / 48h / 72h`, kênh gửi/duyệt CR chính thức, quy ước phiên bản `v1.0`).
  2. Phân công chi tiết từng module cho các gói đề xuất (`1.1.7`, `1.2`–`1.5`) theo năng lực thực tế đã xác nhận của 6 thành viên.
- [ ] **Kiều (`PM`) & Thái (`QA`) rà soát cuối:** Kiểm tra chéo 5 tệp `01`–`05`, `danhsachnhom.md` và 7 tiêu chí `README.md` trước khi chốt **Scope Baseline `v1.0`**.
