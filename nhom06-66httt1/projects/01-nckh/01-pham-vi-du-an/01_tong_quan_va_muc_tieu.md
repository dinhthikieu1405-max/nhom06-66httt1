# 01. TỔNG QUAN VÀ MỤC TIÊU DỰ ÁN

## 1. Thông tin chung về đề tài và sản phẩm

- **Tên đề tài NCKH gốc (STT 57):** Nghiên cứu và xây dựng AI Agent tư vấn và tìm Job thông minh cho sinh viên mới ra trường *(Nguồn: DS đề tài NCKH sinh viên, lần thứ 40.xlsx)*.
- **Tên sản phẩm dự kiến:** **CAREERPATH AI** – Trợ lý nghề nghiệp thông minh.
- **Đơn vị thực hiện:** Nhóm 06 – Lớp `66HTTT1` – Học phần Quản Lý Dự Án CNTT (`CSE392`), Trường Đại học Thủy Lợi.

---

## 2. Bối cảnh, vấn đề, đối tượng và nhu cầu

### 2.1. Bối cảnh và vấn đề thực tiễn
- **Bối cảnh:** Sinh viên năm cuối và sinh viên mới tốt nghiệp khi chuẩn bị tham gia thị trường lao động thường gặp khó khăn trong việc xác định vị trí việc làm phù hợp với năng lực hiện tại.
- **Vấn đề cần giải quyết:**
  1. Khó tự đánh giá mức độ đáp ứng của CV cá nhân so với yêu cầu thực tế trong mô tả công việc (JD).
  2. Khó nhận diện rõ kỹ năng còn thiếu để lên kế hoạch bổ sung và chỉnh sửa hồ sơ trước khi ứng tuyển.
  3. Dữ liệu tin tuyển dụng có nguy cơ lỗi thời nếu không ghi rõ nguồn và thời gian cập nhật; phản hồi tư vấn nếu không gắn với căn cứ từ CV–JD sẽ thiếu độ tin cậy.
  4. Rủi ro lộ thông tin cá nhân trong CV và phát sinh chi phí nếu không kiểm soát truy cập, quyền xóa dữ liệu và hạn mức gọi API AI.

### 2.2. Đối tượng mục tiêu và nhu cầu
- **Đối tượng mục tiêu:** Sinh viên năm cuối và sinh viên mới ra trường.
- **Nhu cầu chính của người dùng:**
  - Khai báo hồ sơ và tải lên CV cá nhân (`PDF`/`DOCX`) nhanh chóng, có thông báo rõ khi tệp lỗi.
  - Tìm kiếm, lọc danh sách việc làm (JD) theo tiêu chí phù hợp và biết rõ nguồn/ngày của JD.
  - Xem kết quả đối chiếu giữa CV và JD (yêu cầu đã đáp ứng và yêu cầu còn thiếu minh chứng).
  - Nhận tư vấn nghề nghiệp từ AI dựa trên căn cứ CV–JD để chủ động hoàn thiện hồ sơ và tự quyết định việc ứng tuyển (hệ thống không tự động gửi CV).
  - Kiểm soát quyền truy cập và chủ động xóa CV cùng dữ liệu liên quan khi không còn nhu cầu sử dụng.

---

## 3. Mục tiêu dự án (SMART)

Dự án tập trung hoàn thành phiên bản **MVP web** đáp ứng 6 hạng mục ưu tiên bắt buộc (`M01`–`M06`) trước khi xem xét mở rộng:

| Mã | Mục tiêu (Specific & Relevant) | Chỉ số đo lường (Measurable) | Cách đo / Minh chứng (Achievable) | Thời hạn (Time-bound) |
| :--- | :--- | :--- | :--- | :--- |
| **OBJ-01** | Hoàn thiện bộ tài liệu xác định phạm vi và quản lý dự án theo chuẩn Nhiệm vụ 01 (`01`–`05` và `danhsachnhom.md`). | Đủ `100%` tài liệu bắt buộc; `100%` thành viên có commit hợp lệ gắn `[task01]`. | Kiểm tra cấu trúc thư mục trên nhánh `nhom06-66httt1` và lịch sử commit trên GitHub. | Hoàn thành trong giai đoạn 1.1, đúng hạn nộp Task 01 của học phần CSE392 |
| **OBJ-02** | Xây dựng phân hệ quản lý hồ sơ, tải lên và trích xuất nội dung CV (`M01`, `M02`). | Hỗ trợ đọc tệp `PDF`/`DOCX` hợp lệ; xử lý và báo lỗi `100%` trường hợp tệp không hợp lệ/không trích xuất được trong bộ test mẫu. | Chạy kịch bản kiểm thử với bộ hồ sơ mẫu, CV `PDF`/`DOCX` hợp lệ và các ca tệp lỗi. | Hoàn thành trong giai đoạn 1.2–1.3 theo lịch biểu (1.1.7) nếu triển khai D04 |
| **OBJ-03** | Xây dựng danh mục tìm/lọc JD và tính năng đối chiếu CV–JD (`M03`, `M04`). | `100%` JD mẫu hiển thị nguồn và ngày cập nhật; lọc được theo tiêu chí và trả về kết quả đối chiếu chỉ rõ yêu cầu phù hợp/thiếu minh chứng. | Kiểm thử trên bộ JD mẫu và đối chiếu tối thiểu một cặp CV–JD mẫu theo tiêu chí nghiệm thu. | Hoàn thành trong giai đoạn 1.2–1.3 theo lịch biểu (1.1.7) nếu triển khai D04 |
| **OBJ-04** | Tích hợp AI tư vấn nghề nghiệp có căn cứ và kiểm soát bảo mật dữ liệu CV (`M05`, `M06`). | Phản hồi tư vấn AI bám sát căn cứ CV–JD, có xử lý lỗi API và không tự động gửi CV; cho phép kiểm soát truy cập và xóa CV cùng dữ liệu liên quan. | Kiểm thử phản hồi mẫu, giả lập lỗi dịch vụ AI API và chạy ca kiểm thử phân quyền/xóa dữ liệu CV. | Hoàn thành trong giai đoạn 1.3 trước kiểm thử tổng thể (1.5) nếu triển khai D04 |
| **OBJ-05** | Hoàn thiện nguyên mẫu/MVP và tài liệu nghiệm thu phục vụ báo cáo học phần. | Hoàn tất `6/6` hạng mục `Must have` (`M01`–`M06`), kèm bộ JD minh họa, kịch bản kiểm thử và tài liệu hướng dẫn sử dụng. | Demo vận hành luồng nghiệp vụ đầy đủ (`CV -> Lọc JD -> Đối chiếu -> Tư vấn -> Xóa CV`) và nghiệm thu với giảng viên. | Hoàn thành trong giai đoạn 1.5, trước buổi nghiệm thu cuối kỳ học phần CSE392 |

> **Ghi chú khung thời gian:** Toàn bộ mục tiêu `OBJ-01`–`OBJ-05`, `18` mã MoSCoW và `26` gói WBS được lập kế hoạch đồng bộ trên khung **12 tuần (`84` ngày: `05/10/2026 – 28/12/2026`, `6` Sprint × `2` tuần)** để khớp với bộ hồ sơ ước lượng nguồn lực (`03`) và lịch biểu CPM/RCPSP (`04`).

---

## 4. Sản phẩm cốt lõi dự kiến

### 4.1. Sản phẩm hệ thống (Phiên bản MVP Web)
Hệ thống web responsive **CAREERPATH AI** vận hành theo luồng nghiệp vụ cốt lõi:
`Hồ sơ/CV -> Tìm và lọc JD -> Đối chiếu yêu cầu -> AI tư vấn -> Người dùng xem và tự quyết định ứng tuyển`.

- **6 chức năng cốt lõi (`Must have`):**
  1. `M01` – Tạo hồ sơ và tải lên CV.
  2. `M02` – Trích xuất nội dung CV (`PDF`/`DOCX`).
  3. `M03` – Hiển thị danh sách, tìm kiếm và lọc JD (có nguồn/ngày).
  4. `M04` – Đối chiếu CV–JD và gợi ý việc làm phù hợp kèm minh chứng.
  5. `M05` – AI tư vấn nghề nghiệp dựa trên căn cứ CV–JD (có giới hạn lượt gọi/chi phí API, không tự ứng tuyển).
  6. `M06` – Bảo vệ quyền truy cập và xóa dữ liệu CV theo chính sách.
- **Định hướng công nghệ dự kiến (mặc định):** Frontend **`React`** (web responsive — **không** mặc định sử dụng `Flutter Web`; chỉ khảo sát `Flutter Web` nếu có yêu cầu bắt buộc từ giảng viên thông qua quy trình Change Request), Backend **`Python / FastAPI`**, Cơ sở dữ liệu **`PostgreSQL`**, trích xuất CV bằng **`PyMuPDF` & `python-docx`**, tích hợp AI qua **`Gemini API`** *(dự phòng `OpenAI API`)*.

### 4.2. Sản phẩm tài liệu & dữ liệu bàn giao
- Tài liệu xác định yêu cầu và phạm vi dự án (`01`–`04`).
- Danh sách hạng mục ưu tiên theo phương pháp `MoSCoW` (18 hạng mục).
- Bộ dữ liệu JD minh họa (được phép sử dụng, có ghi rõ nguồn và ngày).
- Kịch bản kiểm thử cho 6 hạng mục `Must have` và tài liệu hướng dẫn sử dụng.

---

## 5. Danh sách các bên liên quan chính (Stakeholders)

| STT | Nhóm bên liên quan | Đại diện cụ thể | Vai trò và mối quan tâm chính |
| :-: | :--- | :--- | :--- |
| 1 | **Người dùng mục tiêu** | Sinh viên năm cuối, sinh viên mới ra trường | Sử dụng hệ thống để tải CV, tìm JD, xem đối chiếu và nhận tư vấn cải thiện hồ sơ; quan tâm đến độ chính xác, tính dễ dùng và quyền bảo mật/xóa CV. |
| 2 | **Nhóm phát triển** | Thành viên Nhóm 06 – `66HTTT1` *(chi tiết tại `danhsachnhom.md`)* | Lập kế hoạch, phân tích phạm vi, thiết kế, lập trình MVP, kiểm thử và báo cáo; quan tâm đến tiến độ, phân công WBS/RACI và giới hạn phạm vi hợp lý. |
| 3 | **Giảng viên hướng dẫn / Giảng viên học phần** | Đỗ Oanh Cường | Giao đề tài, định hướng phương pháp quản lý dự án, phê duyệt phạm vi và nghiệm thu sản phẩm cuối kỳ. |
| 4 | **Đơn vị / Nguồn cung cấp dữ liệu JD (nếu có)** | Bộ JD mẫu học thuật hoặc các đơn vị/nguồn tuyển dụng được phép sử dụng hợp lệ | Cung cấp dữ liệu JD đầu vào có nguồn gốc và ngày cập nhật rõ ràng để phục vụ tìm kiếm, đối chiếu và kiểm thử hệ thống. |