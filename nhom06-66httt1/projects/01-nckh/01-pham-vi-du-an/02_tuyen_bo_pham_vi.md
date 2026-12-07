# 02 – TUYÊN BỐ PHẠM VI DỰ ÁN: CAREERPATH AI

> **Tên đề tài gốc (STT 57):** Nghiên cứu và xây dựng AI Agent tư vấn và tìm Job thông minh cho sinh viên mới ra trường  
> **Tên sản phẩm đề xuất:** CareerPath AI – Trợ lý nghề nghiệp thông minh  
> **Học phần & Nhóm thực hiện:** CSE392 – Quản lý dự án CNTT | Lớp 66HTTT1 | Nhóm 6 (`nhom06-66httt1`)  
> **Người phụ trách tài liệu:** Nguyễn Thị Hồng Hà  
> **Nguồn đề tài:** *DS đề tài NCKH sinh viên, lần thứ 40.xlsx*, STT 57  
> **Trạng thái:** Phương án phân tích phạm vi (baseline dự kiến phục vụ lập WBS, RACI và kiểm soát thay đổi trong Task 01); **chưa phải sản phẩm đã triển khai hay kết quả nghiên cứu đã hoàn thành**.

---

## 1. Phạm vi sản phẩm và phạm vi công việc

### 1.1. Phạm vi sản phẩm (Product Scope)
**CareerPath AI** được định hướng là một **hệ thống web phiên bản MVP** hỗ trợ sinh viên năm cuối và sinh viên mới ra trường chuẩn bị ứng tuyển theo luồng nghiệp vụ khép kín:

`Hồ sơ / Tải CV (M01)` → `Trích xuất nội dung CV (M02)` → `Tìm và lọc JD (M03)` → `Đối chiếu CV–JD & gợi ý việc làm (M04)` → `AI tư vấn nghề nghiệp có căn cứ (M05)` → `Người dùng xem, tự quyết định ứng tuyển & quản lý/xóa CV (M06)`

**Các đặc trưng kỹ thuật và vận hành dự kiến (phương án tham khảo phục vụ `M01–M06`, chưa chốt nhà cung cấp cố định):**
- **Công nghệ dự kiến:** Frontend web responsive **React** (chỉ khảo sát **Flutter Web** như công nghệ giao diện nếu giảng viên yêu cầu; không mặc định làm ứng dụng di động riêng); Backend **Python / FastAPI**; Cơ sở dữ liệu **PostgreSQL** (local hoặc cloud); Thư viện đọc CV **PyMuPDF**, **python-docx**; Tích hợp mô hình AI qua API (**Gemini API** hoặc **OpenAI API**).
- **Hạ tầng và danh mục API dự kiến:** Phát triển trên máy cá nhân, quản lý mã nguồn trên GitHub (Docker nếu cần); demo dự kiến chạy local hoặc hosting phù hợp (ví dụ Vercel/Render hoặc tương đương nếu đủ nguồn lực). Các nhóm API dự kiến bám sát `M01–M06`:
  - `POST /api/profiles`, `POST /api/cvs` (`M01`)
  - `POST /api/cvs/{id}/extract` (`M02`)
  - `GET /api/jobs`, `GET /api/jobs/{id}` (`M03`)
  - `POST /api/matches` (`M04`)
  - `POST /api/advice` (`M05`)
  - `DELETE /api/cvs/{id}` (`M06`)
- **Giao diện (UI/UX) dự kiến:** Web responsive gồm các màn hình: Hồ sơ & tải CV, Danh sách & bộ lọc JD, Chi tiết JD, Kết quả đối chiếu & tư vấn AI (hiển thị căn cứ từ CV–JD), Quản lý/xóa hồ sơ; hiển thị trạng thái tải, trạng thái rỗng và thông báo lỗi. AI chỉ phân tích và đề xuất; người dùng tự quyết định ứng tuyển.

### 1.2. Phạm vi công việc (Project / Work Scope)
Trong phạm vi học phần CSE392, Nhóm 6 thực hiện các nhóm công việc quản lý dự án và kỹ thuật dự kiến sau (làm đầu vào phân rã WBS ở [03_wbs_phan_ra_cong_viec.md](./03_wbs_phan_ra_cong_viec.md) và phân công RACI ở [04_raci_va_kiem_soat_pham_vi.md](./04_raci_va_kiem_soat_pham_vi.md)):
1. **Khởi tạo & Xác định phạm vi:** Thống nhất mục tiêu SMART ([01_tong_quan_va_muc_tieu.md](./01_tong_quan_va_muc_tieu.md)), tuyên bố phạm vi, phân loại 18 hạng mục MoSCoW, lập WBS, ma trận RACI, quy trình kiểm soát thay đổi ([05_kiem_soat_thay_doi_pham_vi.md](./05_kiem_soat_thay_doi_pham_vi.md)) và danh sách nhóm ([danhsachnhom.md](../../../danhsachnhom.md)).
2. **Lập kế hoạch & Hồ sơ quản lý dự án:** Thiết lập lịch biểu, quản lý rủi ro, Product Backlog/GitHub Projects và theo dõi thay đổi trong suốt học phần.
3. **Chuẩn bị dữ liệu & Kịch bản kiểm thử:** Biên soạn bộ dữ liệu JD minh họa (có nguồn và ngày), chuẩn bị dữ liệu CV mẫu (ẩn danh/giả lập) và bộ kịch bản kiểm thử cho `M01–M06`.
4. **Thiết kế & Xây dựng nguyên mẫu web / MVP (nếu được yêu cầu trong học phần):** Thử nghiệm 3 trụ cột (Công nghệ, Hạ tầng/API, UI/UX), hoàn thiện các chức năng bắt buộc `M01–M06` trước khi xét điều kiện mở rộng sang `Should/Could`.
5. **Kiểm thử, Hướng dẫn & Bàn giao học phần:** Thực thi kiểm thử theo tiêu chí quan sát được, tổng hợp minh chứng và hoàn thiện tài liệu hướng dẫn sử dụng.

---

## 2. Bảng sản phẩm bàn giao (Deliverables)

> **Lưu ý về trạng thái:** Các sản phẩm và tiêu chí dưới đây là **danh mục bàn giao đề xuất** và **tiêu chí nghiệm thu dự kiến**. Nhóm chỉ ghi nhận minh chứng thực tế sau khi từng hạng mục được tạo và kiểm tra tương ứng.

| Mã | Sản phẩm | Mô tả | Tiêu chí nghiệm thu (quan sát được) | Minh chứng |
| :--- | :--- | :--- | :--- | :--- |
| **D01** | **Bộ tài liệu khởi tạo, mục tiêu & tuyên bố phạm vi** | Gồm tổng quan và mục tiêu SMART (`01`), tuyên bố phạm vi và MoSCoW (`02`), làm baseline thống nhất cho toàn nhóm. | Thể hiện đủ 18 mã MoSCoW đúng 4 nhóm (`M/S/C/W`); phân biệt rõ hạng mục cam kết (`Must`) và hạng mục tùy chọn (`Should/Could`); mọi tiêu chí đều có cách kiểm tra; không khẳng định hệ thống đã vận hành. | Các file Markdown (`01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md`) và lịch sử commit trên nhánh `nhom06-66httt1`. |
| **D02** | **Danh mục hồ sơ quản lý dự án** | Bộ hồ sơ điều hành dự án học phần gồm: danh sách & phân công nhóm (`danhsachnhom.md`), WBS 3 cấp & từ điển WBS (`03`), ma trận RACI (`04`), quy trình & nhật ký kiểm soát thay đổi (`05`), lịch biểu (Gantt), sổ rủi ro và Product Backlog. | Quan sát được WBS tối thiểu 3 cấp khớp 100% phạm vi tại tài liệu `02`; RACI đủ 6 thành viên và đúng 1 `A` mỗi gói; có mẫu Change Request tái sử dụng và Risk Register cho 4 rủi ro chính (JD lỗi thời, AI thiếu căn cứ, lộ dữ liệu, chi phí API). | Các file `03`, `04`, `05`, `danhsachnhom.md`, lịch sử commit `[task01]` của 6/6 thành viên, bảng GitHub Projects/Issues và file kế hoạch/rủi ro của nhóm. |
| **D03** | **Bộ dữ liệu JD minh họa** | Tập tin tuyển dụng mẫu hoặc trích từ nguồn công khai được phép sử dụng, phục vụ tìm/lọc (`M03`), đối chiếu (`M04`) và tư vấn (`M05`). | Mỗi JD mẫu hiển thị đầy đủ trường quan sát được: mã JD, chức danh, cấp độ phù hợp sinh viên, danh sách kỹ năng/yêu cầu, mô tả, **nguồn dữ liệu** và **ngày thu thập/cập nhật**; lọc được theo từ khóa/tiêu chí và không chứa dữ liệu thu thập trái phép. | File dữ liệu JD mẫu (JSON/CSV/SQL seed) kèm mô tả nguồn gốc lưu trong kho tài liệu/mã nguồn (khi triển khai giai đoạn dữ liệu). |
| **D04** | **Nguyên mẫu Web / MVP CareerPath AI** *(nếu được yêu cầu)* | Ứng dụng web responsive thực thi luồng cốt lõi `M01–M06` (Frontend, Backend API, PostgreSQL, bộ đọc CV PDF/DOCX và kết nối API AI qua biến môi trường server). | Quan sát trực tiếp trên trình duyệt (local hoặc demo): (1) tạo hồ sơ, tải CV hợp lệ và hiện lỗi khi tải tệp sai định dạng; (2) hiển thị text trích xuất từ PDF/DOCX và báo lỗi khi không đọc được; (3) tìm/lọc JD hiển thị nguồn & ngày; (4) hiển thị đối chiếu tách rõ yêu cầu **phù hợp** và **thiếu minh chứng**; (5) sinh tư vấn có căn cứ CV–JD, báo lỗi an toàn khi API lỗi, không tự gửi CV; (6) xóa CV và xác nhận không truy xuất lại được. | Link mã nguồn trên GitHub (không chứa API key hay CV thật), file `.env.example`, ảnh chụp màn hình hoặc video demo luồng `M01–M06` (khi triển khai). |
| **D05** | **Kịch bản và báo cáo kiểm thử** | Bộ test case và kết quả kiểm thử quan sát được cho 6 hạng mục `M01–M06`, bao gồm cả luồng chính và ca biên/lỗi. | Có đầy đủ bước thực hiện, dữ liệu mẫu (CV hợp lệ ẩn danh, CV lỗi, bộ JD mẫu) và kết quả kỳ vọng quan sát được cho các luồng trọng tâm: tải & trích xuất CV; **tìm/lọc JD**; **đối chiếu CV–JD có căn cứ**; **tư vấn AI & xử lý lỗi API**; **kiểm soát truy cập & xóa CV**. Mỗi ca kiểm thử ghi rõ trạng thái Pass/Fail khi chạy thử. | Tài liệu danh sách Test Cases, thư mục dữ liệu CV mẫu kiểm thử (không dùng dữ liệu nhạy cảm thật), ảnh chụp UI/Swagger/DB trước–sau khi xóa CV và bảng tổng hợp kết quả kiểm thử (khi thực thi). |
| **D06** | **Tài liệu hướng dẫn sử dụng** | Hướng dẫn thao tác từng bước cho sinh viên/người dùng cuối (và hướng dẫn cấu hình môi trường nếu có nguyên mẫu `D04` được yêu cầu). | Người dùng chưa tham gia phát triển làm theo từng bước có đánh số để thực hiện đủ luồng khai báo hồ sơ, tìm JD, đọc kết quả đối chiếu/tư vấn và xóa CV; giải thích rõ ý nghĩa thông báo lỗi và cách bảo vệ dữ liệu; chỉ ghi hướng dẫn chạy phần mềm khi nguyên mẫu `D04` đã tồn tại. | File tài liệu hướng dẫn sử dụng (Markdown/PDF) có ảnh chụp minh họa giao diện (khi có nguyên mẫu). |

---

## 3. Hạng mục trong phạm vi (In-Scope: M01–M06 và Should/Could có điều kiện)

> **Nguyên tắc ưu tiên:** Phải hoàn thành và kiểm thử đạt toàn bộ `M01–M06` trước khi mở rộng sang `Should` hoặc `Could`. Các hạng mục `Should` và `Could` là **tùy chọn có điều kiện**, không phải cam kết bắt buộc của phiên bản MVP.

### 3.1. Nhóm Must-Have (`M01–M06`) — Bắt buộc trong MVP

| Mã | Tên hạng mục | Phạm vi thực hiện dự kiến | API minh họa | Tiêu chí kiểm tra quan sát được (dự kiến) |
| :--- | :--- | :--- | :--- | :--- |
| **M01** | **Hồ sơ và tải CV** | Nhập thông tin hồ sơ người dùng và tải tệp CV (PDF/DOCX), kiểm tra định dạng/kích thước hợp lệ. | `POST /api/profiles`<br>`POST /api/cvs` | Hồ sơ mẫu được tạo và hiển thị; tải CV hợp lệ thành công; tải tệp sai định dạng hiển thị thông báo lỗi rõ ràng. |
| **M02** | **Trích xuất nội dung CV** | Đọc nội dung văn bản từ CV PDF/DOCX bằng thư viện máy chủ (`PyMuPDF`, `python-docx`); xử lý lỗi khi tệp hỏng hoặc không có văn bản đọc được. | `POST /api/cvs/{id}/extract` | Nội dung trích xuất từ CV PDF/DOCX mẫu hiển thị đọc được; tệp không trích xuất được trả về cảnh báo phù hợp trên UI. |
| **M03** | **Danh sách, tìm/lọc JD** | Hiển thị danh sách JD mẫu có **nguồn** và **ngày**, hỗ trợ tìm kiếm theo từ khóa, lọc theo tiêu chí và xem chi tiết từng JD. | `GET /api/jobs`<br>`GET /api/jobs/{id}` | Danh sách hiển thị đúng nguồn/ngày của từng JD; tìm/lọc trả về tập JD khớp điều kiện; mở xem được chi tiết JD. |
| **M04** | **Đối chiếu CV–JD và gợi ý việc làm** | Đối chiếu thông tin CV/hồ sơ với yêu cầu JD để gợi ý vị trí phù hợp, chỉ rõ phần **đã có minh chứng** và **còn thiếu minh chứng**. | `POST /api/matches` | Với một cặp CV–JD mẫu, kết quả hiển thị tách biệt được các yêu cầu đã đáp ứng và yêu cầu còn thiếu minh chứng theo nội dung CV–JD. |
| **M05** | **AI tư vấn nghề nghiệp** | Gọi dịch vụ AI từ backend (với dữ liệu đã giảm thông tin nhạy cảm) để tư vấn dựa trên căn cứ CV–JD; xử lý khi API lỗi; không tự ứng tuyển. | `POST /api/advice` | Phản hồi tư vấn bám sát kết quả đối chiếu `M04`; khi giả lập lỗi API AI, hệ thống hiển thị thông báo lỗi an toàn và không sập giao diện; không có chức năng tự gửi CV. |
| **M06** | **Bảo vệ và xóa CV** | Kiểm soát truy cập hồ sơ/CV, bảo vệ khóa API phía máy chủ và cung cấp chức năng xóa CV cùng dữ liệu liên quan theo chính sách. | `DELETE /api/cvs/{id}` | Truy cập/xóa trái phép bị từ chối; khi chủ sở hữu thực hiện xóa CV, API xác nhận xóa thành công và truy vấn lại không còn trả về dữ liệu CV đã xóa. |

### 3.2. Nhóm Should-Have (`S01–S04`) — Trong phạm vi có điều kiện

| Mã | Tên hạng mục | Mô tả dự kiến | Điều kiện kích hoạt (không coi là cam kết mặc định) |
| :--- | :--- | :--- | :--- |
| **S01** | **Phân tích khoảng trống kỹ năng chi tiết** | Phân tách chi tiết kỹ năng cứng/kỹ năng mềm còn thiếu theo từng nhóm yêu cầu JD. | Chỉ thực hiện khi `M01–M06` đạt 100% kiểm thử, dữ liệu JD mẫu đã chuẩn hóa kỹ năng và còn quỹ thời gian. |
| **S02** | **Lộ trình học tập** | Gợi ý thứ tự bổ sung kỹ năng/kiến thức tương ứng với khoảng trống đã phân tích. | Chỉ thực hiện khi `M04`/`S01` ổn định và nằm trong giới hạn chi phí/token API. |
| **S03** | **Gợi ý chỉnh sửa CV** | Đề xuất cách diễn đạt lại mục kỹ năng/dự án trong CV cho sát JD mục tiêu (do người dùng tự duyệt). | Chỉ thực hiện sau khi `M02`, `M04`, `M05` ổn định và có ràng buộc chống AI bịa đặt thông tin không có trong CV. |
| **S04** | **Theo dõi ứng tuyển và dashboard** | Lưu trạng thái các JD người dùng tự đánh dấu quan tâm/đã tự nộp và hiển thị bảng tổng hợp cá nhân. | Chỉ thực hiện sau khi hoàn tất luồng lõi `M01–M06` và còn nhân lực/thời gian thiết kế UI + bảng dữ liệu. |

### 3.3. Nhóm Could-Have (`C01–C04`) — Trong phạm vi tùy chọn nâng cao

| Mã | Tên hạng mục | Mô tả dự kiến | Điều kiện kích hoạt (ưu tiên thấp nhất) |
| :--- | :--- | :--- | :--- |
| **C01** | **Phỏng vấn thử bằng AI** | Mô phỏng hỏi–đáp phỏng vấn theo JD đã chọn. | Chỉ cân nhắc khi toàn bộ `M01–M06` và các mục `Should` được chọn đã kiểm thử đạt, không ảnh hưởng hạn mức API của `M05` và còn dư thời gian trước hạn nộp. |
| **C02** | **Gợi ý thư ứng tuyển** | Sinh bản nháp thư ứng tuyển để người dùng tự chỉnh sửa và tự gửi. | Chỉ cân nhắc sau `M04–M05` khi còn dư thời gian; bắt buộc không tự động gửi (giữ nguyên ranh giới `W01`). |
| **C03** | **Thông báo việc làm** | Thông báo khi có JD mới phù hợp với hồ sơ trong tập dữ liệu mẫu. | Chỉ cân nhắc khi có cơ chế lưu trạng thái người dùng ổn định và còn dư thời gian phát triển. |
| **C04** | **Thống kê xu hướng tuyển dụng** | Thống kê vị trí/kỹ năng xuất hiện nhiều trong bộ JD mẫu. | Chỉ cân nhắc khi tập JD mẫu đủ đa dạng và không ảnh hưởng tiến độ bàn giao chính. |

---

## 4. Hạng mục ngoài phạm vi (Out-of-Scope: W01–W04)

*`W01–W04` là ranh giới phạm vi trong giai đoạn học phần hiện tại nhằm tránh phình phạm vi, không phải chức năng bị loại bỏ vĩnh viễn về dài hạn.*

| Mã | Tên hạng mục | Ranh giới loại trừ | Lý do không thực hiện trong giai đoạn học phần |
| :--- | :--- | :--- | :--- |
| **W01** | **Tự động gửi CV** | Hệ thống không tự nộp hồ sơ, không tự điền form tuyển dụng hay tự gửi email ứng tuyển thay người dùng. | Rủi ro gửi sai thông tin, thiếu kiểm soát đồng thuận của ứng viên và vấn đề tuân thủ với bên tuyển dụng. |
| **W02** | **Sàn tuyển dụng hoàn chỉnh** | Không xây dựng phân hệ nhà tuyển dụng đăng/duyệt tin, quản lý quy trình tuyển dụng đa bên (ATS) hay nhắn tin tuyển dụng hai chiều. | Độ phức tạp nghiệp vụ và khối lượng phát triển vượt quá phạm vi trợ lý MVP và nhân lực nhóm trong một học phần. |
| **W03** | **App di động riêng** | Không phát triển và phát hành ứng dụng di động native (iOS/Android); tập trung giao diện web responsive (chỉ khảo sát Flutter Web nếu giảng viên yêu cầu). | Tránh phân tán nhân lực cho đa nền tảng khi mục tiêu cốt lõi là web MVP. |
| **W04** | **Huấn luyện LLM từ đầu** | Không tự thu thập kho dữ liệu lớn để huấn luyện (pre-train) hoặc tinh chỉnh sâu mô hình ngôn ngữ lớn từ đầu; chỉ gọi mô hình AI qua API. | Chi phí tính toán (GPU), dữ liệu và thời gian vượt xa điều kiện của môn học. |

---

## 5. Giả định và ràng buộc

### 5.1. Giả định (Assumptions)
1. **Dữ liệu JD hợp lệ:** Tập JD dùng cho thiết kế, kiểm thử và demo (nếu có) là dữ liệu mẫu do nhóm biên soạn hoặc trích từ nguồn công khai được phép sử dụng, có ghi rõ nguồn và ngày.
2. **Định dạng CV chuẩn văn bản:** Trong phạm vi MVP, CV tải lên là tệp PDF có lớp text hoặc DOCX đọc được; tệp scan dạng ảnh hoặc hỏng cấu trúc được xử lý bằng thông báo lỗi/hướng dẫn tải lại (`M02`).
3. **Khả năng truy cập dịch vụ ngoài:** Dịch vụ AI qua API bên ngoài và công cụ lưu trữ mã nguồn GitHub khả dụng trong quá trình thực hiện và trình diễn (nếu được yêu cầu demo).
4. **Phối hợp 6 thành viên:** Cả 6 thành viên Nhóm 6 thực hiện và commit đúng nhánh `nhom06-66httt1` theo phân công thống nhất.

### 5.2. Ràng buộc (Constraints)
1. **Ràng buộc dữ liệu JD hợp lệ:** Tuyệt đối không thu thập (crawl) trái phép dữ liệu từ các trang cấm truy cập tự động; không sử dụng JD thiếu nguồn/ngày gây sai lệch ngữ cảnh tuyển dụng.
2. **Ràng buộc nhân lực (6 người):** Nhóm 6 gồm 6 thành viên (Kiều, Hà, Linh, Tú, Nguyên, Thái) thực hiện trong bối cảnh học song song nhiều học phần; phân công phải khớp gói WBS và dồn ưu tiên cho `M01–M06` trước khi xét mở rộng.
3. **Ràng buộc lịch học phần:** Toàn bộ phạm vi sản phẩm và hồ sơ quản lý phải phù hợp mốc thời gian các bài thực hành và nghiệm thu của học phần **CSE392** tại Trường Đại học Thủy Lợi; các yếu tố chưa chốt mốc/chi phí cụ thể không tự bịa số liệu mà thống nhất theo lịch giảng viên.
4. **Ràng buộc API & chi phí:** Chưa cam kết nhà cung cấp API hay hosting cố định ở bước tuyên bố phạm vi; khi tích hợp bắt buộc đặt giới hạn lượt gọi (rate limit), theo dõi ngân sách thử nghiệm và có cơ chế báo lỗi an toàn khi API vượt hạn mức hoặc gián đoạn.
5. **Ràng buộc bảo mật & quyền riêng tư:**
   - Lưu API key và chuỗi kết nối CSDL trong biến môi trường phía máy chủ; **không** đưa khóa bí mật, tệp rác, tệp ZIP hoặc **dữ liệu CV thật** lên kho GitHub.
   - Sử dụng **HTTPS** nếu triển khai ngoài môi trường local.
   - Giảm thiểu thông tin nhạy cảm trước khi gửi nội dung CV tới dịch vụ AI bên ngoài.
   - Kiểm soát quyền truy cập và hỗ trợ xóa CV cùng dữ liệu liên quan theo `M06`.

---

## 6. Liên kết mục tiêu SMART và quy trình thay đổi

### 6.1. Liên kết mục tiêu SMART với phạm vi và deliverables
Phạm vi trong tài liệu này được thiết kế để hiện thực hóa trực tiếp các mục tiêu SMART tại [01_tong_quan_va_muc_tieu.md](./01_tong_quan_va_muc_tieu.md) theo 4 nhóm liên kết sau (chỉ số và thời hạn cụ thể được thống nhất đồng bộ với `01_tong_quan_va_muc_tieu.md`, không tự đặt con số chưa xác nhận):

1. **Liên kết mục tiêu hoàn thiện hồ sơ phạm vi & dữ liệu nền:**
   - *Mục tiêu gắn kết:* Chốt phạm vi MVP, 18 mã MoSCoW, hồ sơ quản lý (WBS/RACI/CR) và bộ dữ liệu JD mẫu có đủ nguồn/ngày trước giai đoạn triển khai kỹ thuật.
   - *Ánh xạ:* `M03` (dữ liệu nền) ↔ `D01`, `D02`, `D03`.
2. **Liên kết mục tiêu thực thi luồng nghiệp vụ cốt lõi CV–JD–AI (`M01–M05`):**
   - *Mục tiêu gắn kết:* Khi nguyên mẫu được yêu cầu triển khai, bảo đảm luồng tải/trích xuất CV, tìm/lọc JD, đối chiếu chỉ rõ điểm khớp/thiếu minh chứng và AI tư vấn có căn cứ vận hành ổn định, vượt qua các ca kiểm thử định sẵn.
   - *Ánh xạ:* `M01–M05` ↔ `D04`, `D05`.
3. **Liên kết mục tiêu an toàn dữ liệu, bảo mật API & quyền xóa CV (`M06`):**
   - *Mục tiêu gắn kết:* Kiểm soát truy cập CV, không lộ khóa API/CV thật trên GitHub, xử lý an toàn khi API AI lỗi và xác minh xóa bỏ được dữ liệu CV qua kiểm thử `M06`.
   - *Ánh xạ:* `M05`, `M06` ↔ `D04`, `D05`, `D06`.
4. **Liên kết mục tiêu mở rộng có kiểm soát & bàn giao hướng dẫn:**
   - *Mục tiêu gắn kết:* Chỉ xem xét các hạng mục `Should` (`S01–S04`) hoặc `Could` (`C01–C04`) khi `M01–M06` đã kiểm thử đạt; hoàn tất tài liệu hướng dẫn sử dụng (`D06`) đúng tiến độ học phần.
   - *Ánh xạ:* `S01–S04`, `C01–C04` (tùy chọn) ↔ `D06`.

### 6.2. Liên kết quy trình kiểm soát thay đổi phạm vi
Mọi đề xuất thay đổi liên quan đến 18 hạng mục MoSCoW, tech stack (như khảo sát/chuyển sang Flutter Web khi giảng viên yêu cầu), dữ liệu JD hoặc tiêu chí nghiệm thu đều được kiểm soát theo quy trình chi tiết tại [05_kiem_soat_thay_doi_pham_vi.md](./05_kiem_soat_thay_doi_pham_vi.md):

1. **Tiếp nhận & Ghi nhận (Change Request):** Mọi đề xuất bổ sung/điều chỉnh phải lập phiếu Change Request (ghi rõ người đề xuất, phạm vi cũ/mới, lý do và mã MoSCoW liên quan).
2. **Đánh giá tác động:** Rà soát ảnh hưởng lên 3 trụ cột (Công nghệ, Hạ tầng/API, UI/UX), ranh giới `W01–W04`, nhân lực 6 người, chi phí API, rủi ro và cấu trúc WBS/RACI.
3. **Thẩm quyền phê duyệt:**
   - Thay đổi trong thẩm quyền nội bộ nhóm (không phá vỡ baseline MVP `M01–M06` và tiến độ học phần): Nhóm trưởng (**Kiều**) phê duyệt sau khi nhóm thống nhất (có rà soát chuyên môn của **Thái**).
   - Thay đổi xuất phát từ yêu cầu của **Giảng viên** hoặc làm thay đổi mục tiêu cốt lõi/công nghệ chính: Xin ý kiến xác nhận của Giảng viên trước khi áp dụng.
   - Đề xuất vượt nguồn lực hiện tại (ví dụ đòi hỏi thêm `C01` khi chưa xong `Must`): Từ chối hoặc hoãn sang hàng đợi `Should/Could`.
4. **Cập nhật đồng bộ baseline:** Khi CR được duyệt, người phụ trách cập nhật lần lượt `02_tuyen_bo_pham_vi.md` (Hà), `03_wbs_phan_ra_cong_viec.md` (Tú), `04_raci_va_kiem_soat_pham_vi.md` (Nguyên) và ghi nhận vào nhật ký thay đổi ở `05_kiem_soat_thay_doi_pham_vi.md` (Thái).
5. **Thông báo & Kiểm tra chéo:** Thông báo cho cả 6 thành viên và đối chiếu lại ở lần rà soát tiến độ tiếp theo trên nhánh `nhom06-66httt1`.
