# KIỂM SOÁT THAY ĐỔI PHẠM VI DỰ ÁN (SCOPE CHANGE CONTROL)

> **Trạng thái tài liệu:** **BẢN NHÁP (`v0.3` – Đồng bộ cuối Task 01)** — Đã đồng bộ với `01`–`04`, `danhsachnhom.md` và bộ tài liệu TH1; chờ Nhóm 6 rà soát chốt các tham số `[Đề xuất – cần nhóm xác nhận]` trước khi ban hành `v1.0`.  
> **Quy ước phân biệt thông tin trong tài liệu:**
> - **`[Kế thừa TH1 / Đã thống nhất]`**: Nội dung lấy từ bộ tài liệu TH1 (`CareerPath AI`) và phân công Task 01 của Nhóm 6.
> - **`[Đề xuất – cần nhóm xác nhận]`**: Tham số quy trình (thẩm quyền CCB, tỷ lệ biểu quyết, thời hạn xử lý CR, mốc chốt Baseline) do người soạn đề xuất, **chưa có hiệu lực chính thức cho đến khi Nhóm 6 thống nhất**.
> - **`[Tình huống giả định minh họa]`**: Ví dụ minh họa cách xử lý CR, không phải dữ liệu thực tế đã phát sinh.

---

## Thông Tin Kiểm Soát Tài Liệu

| Thuộc tính | Thông tin chi tiết |
| :--- | :--- |
| **Tên dự án** | **CareerPath AI – Trợ lý nghề nghiệp thông minh** |
| **Tên đề tài gốc (STT 57)** | Nghiên cứu và xây dựng AI Agent tư vấn và tìm Job thông minh cho sinh viên mới ra trường *(Nguồn: DS đề tài NCKH sinh viên, lần thứ 40.xlsx, STT 57)* |
| **Học phần / Lớp** | Quản lý dự án công nghệ thông tin (`CSE392`) – Lớp `66HTTT1` |
| **Nhóm thực hiện** | Nhóm 6 (`nhom06-66httt1`) – Trường Đại học Thủy Lợi |
| **Giảng viên hướng dẫn** | Đỗ Oanh Cường |
| **Người soạn thảo (Task 01)** | Trương Quốc Thái (`2151163723`) – Kiểm soát thay đổi phạm vi & Hỗ trợ rà soát chuyên môn |
| **Phiên bản hiện tại** | `v0.3` (Bản nháp – Đồng bộ liên tài liệu) |
| **Ngày cập nhật** | `07/12/2026` |
| **Trạng thái phê duyệt** | Đã đồng bộ dữ liệu từ `01`–`04`; chờ Nhóm 6 biểu quyết chốt các tham số đề xuất và xác nhận `v1.0` |

---

## 1. Mục Đích Và Nguyên Tắc Kiểm Soát Phạm Vi

### 1.1. Mục đích

Tài liệu này thiết lập quy trình và bộ tiêu chí kiểm soát mọi thay đổi liên quan đến phạm vi dự án **CareerPath AI** trong học phần `CSE392`, nhằm:

1. **Ngăn ngừa trượt phạm vi (Scope Creep) và mở rộng tự phát (Gold Plating):** Giữ tập trung vào phiên bản web **MVP (Minimum Viable Product)** phù hợp nguồn lực Nhóm 6.
2. **Bảo vệ lõi MVP (`M01–M06`):** Đảm bảo luồng nghiệp vụ cốt lõi không bị gián đoạn bởi các yêu cầu phát sinh ngoài kế hoạch.
3. **Đánh giá tác động toàn diện trước khi quyết định:** Mọi thay đổi đều phải được xem xét trên các chiều: Phạm vi (MoSCoW), Mục tiêu/Yêu cầu, WBS/Tiến độ, Trách nhiệm (RACI), Ngân sách API và Rủi ro.
4. **Minh bạch hóa lịch sử thay đổi:** Lưu vết đầy đủ các quyết định phê duyệt, hoãn hoặc từ chối thông qua phiếu **Change Request (CR)** và nhật ký phiên bản.

### 1.2. Nguyên tắc kiểm soát phạm vi

1. **Ưu tiên tuyệt đối cho `Must Have` `[Kế thừa TH1]`:** Hoàn thành toàn bộ **6 hạng mục `M01–M06`** trước khi xem xét mở rộng sang `Should Have (S01–S04)` hoặc `Could Have (C01–C04)`.
2. **Giữ vững ranh giới `Won't Have (W01–W04)` `[Kế thừa TH1]`:** Không triển khai các hạng mục thuộc nhóm `W01–W04` trong giai đoạn học phần. Lưu ý: `Won't Have` là giới hạn phạm vi giai đoạn hiện tại, không phải loại bỏ vĩnh viễn khỏi định hướng dài hạn.
3. **Mọi thay đổi chạm tới Baseline đều phải qua CR `[Đề xuất – cần nhóm xác nhận]`:** Không tự ý thêm/bớt chức năng hoặc đổi tiêu chí nghiệm thu khi chưa lập phiếu CR và được thông qua theo thẩm quyền nhóm thống nhất.
4. **Bảo vệ nguyên tắc cốt lõi của sản phẩm `[Kế thừa TH1]`:**
   - AI tư vấn phải **có căn cứ từ dữ liệu CV–JD**, không suy diễn thiếu bằng chứng (`NFR-01`).
   - Người dùng toàn quyền kiểm soát và **xóa dữ liệu CV** (`M06` / `NFR-02`).
   - Người dùng tự quyết định ứng tuyển; tuyệt đối **không tự động gửi CV** (`NFR-05` / `W01`).
5. **Kiểm tra bắt buộc 4 rủi ro trọng yếu `[Kế thừa TH1]`:** Mọi CR phải đánh giá tác động tới `R01` (JD lỗi thời / `NFR-03`), `R02` (AI thiếu căn cứ / `NFR-01`), `R03` (Lộ dữ liệu cá nhân / `NFR-02`) và `R04` (Vượt chi phí API / `NFR-04`).
6. **Đồng bộ hồ sơ trước khi đóng CR:** Chỉ đóng CR khi các tài liệu bị ảnh hưởng (`01`–`05` và tài liệu yêu cầu liên quan) đã được cập nhật thống nhất.
7. **Trung thực, không bịa số liệu:** Không tự ý đưa số liệu nghiên cứu, kết quả thử nghiệm hoặc mã WBS/SMART chưa được nhóm hoàn thiện vào tài liệu.

---

## 2. Baseline Phạm Vi Dự Án (Khung Tham Chiếu Hiện Hành)

### 2.1. Cấu trúc Scope Baseline của Nhóm 6

Một **Scope Baseline** hoàn chỉnh của Nhóm 6 bao gồm 5 thành phần liên kết chặt chẽ:

| Thành phần Baseline | Tài liệu đại diện | Trạng thái hiện tại |
| :--- | :--- | :--- |
| **1. Tổng quan & Mục tiêu SMART (`OBJ-01`–`OBJ-05`)** | [01_tong_quan_va_muc_tieu.md](./01_tong_quan_va_muc_tieu.md) *(Linh phụ trách)* | Đã hoàn thiện bản nháp Task 01 |
| **2. Tuyên bố phạm vi, `D01`–`D06` & 18 mã MoSCoW** | [02_tuyen_bo_pham_vi.md](./02_tuyen_bo_pham_vi.md) *(Hà phụ trách)* | Đã hoàn thiện bản nháp Task 01 |
| **3. WBS 3 cấp (26 gói `1.1.1`–`1.5.4`) & Từ điển WBS** | [03_wbs_phan_ra_cong_viec.md](./03_wbs_phan_ra_cong_viec.md) *(Tú phụ trách)* | Đã hoàn thiện bản nháp `v0.1` |
| **4. Ma trận RACI & Cơ chế kiểm soát phạm vi** | [04_raci_va_kiem_soat_pham_vi.md](./04_raci_va_kiem_soat_pham_vi.md) *(Nguyên phụ trách)* | Đã hoàn thiện bản dự thảo `v0.2` |
| **5. Cơ sở yêu cầu nền tảng (`FR-01..14`, `NFR-01..06`, `UC-01..06`)** | Bộ tài liệu TH1 (`PROJECT_CONTEXT.md`, `PROJECT_BRIEF.md`, `REQUIREMENTS.md`, `USE_CASES.md`, `MOSCOW.md`) | `[Kế thừa TH1]` – Đã hoàn thành tại TH1 |

> **Lưu ý về trạng thái Baseline:** Các tài liệu `01`–`05` đã được đồng bộ đầy đủ cấu trúc ở mức bản nháp. **Scope Baseline chính thức (`v1.0`) của Task 01 chỉ được chốt** sau khi Nhóm 6 rà soát chéo các sai lệch nhỏ còn lại và biểu quyết thống nhất các tham số đang gắn nhãn `[Đề xuất – cần nhóm xác nhận]`.

### 2.2. Luồng nghiệp vụ cốt lõi MVP `[Kế thừa TH1]`

```text
Hồ sơ/CV → Tìm và lọc JD → Đối chiếu yêu cầu → AI tư vấn → Người dùng xem và quyết định
```

* **Nền tảng:** Hệ thống web phiên bản MVP.
* **Đối tượng sử dụng:** Sinh viên năm cuối và sinh viên mới ra trường.
* **Dữ liệu đầu vào:** Hồ sơ/CV do người dùng cung cấp và bộ dữ liệu JD mẫu hoặc nguồn được phép sử dụng (kèm ngày cập nhật và nguồn gốc JD).

### 2.3. Bảng kiểm soát 18 hạng mục MoSCoW `[Kế thừa TH1]`

#### A. Nhóm M – MUST HAVE (6 hạng mục – Lõi MVP)

| Mã | Tên hạng mục | Ánh xạ FR / UC | Nguyên tắc kiểm soát thay đổi |
| :---: | :--- | :---: | :--- |
| `M01` | Hồ sơ và tải CV | `FR-01` / `UC-01` | Bắt buộc cho MVP; không cắt giảm luồng tiếp nhận và kiểm tra định dạng CV. |
| `M02` | Trích xuất nội dung CV | `FR-02` / `UC-02` | Bắt buộc cho MVP; cho phép người dùng rà soát, chỉnh sửa trước khi đối chiếu. |
| `M03` | Danh sách, tìm/lọc JD | `FR-03` / `UC-03` | Bắt buộc cho MVP; mọi điều chỉnh phải giữ trường **ngày cập nhật và nguồn JD** (`NFR-03`). |
| `M04` | Đối chiếu CV–JD và gợi ý việc làm | `FR-04` / `UC-04` | Bắt buộc cho MVP; phải chỉ rõ yêu cầu đã đáp ứng và yêu cầu còn thiếu minh chứng. |
| `M05` | AI tư vấn nghề nghiệp | `FR-05` / `UC-05` | Bắt buộc cho MVP; tư vấn có căn cứ từ CV–JD (`NFR-01`) và trong giới hạn API (`NFR-04`). |
| `M06` | Bảo vệ và xóa CV | `FR-06` / `UC-06` | Bắt buộc cho MVP; không được trì hoãn hay cắt bỏ chức năng xóa dữ liệu CV (`NFR-02`). |

#### B. Nhóm S – SHOULD HAVE (4 hạng mục – Mở rộng có điều kiện)

| Mã | Tên hạng mục | Ánh xạ FR | Điều kiện xem xét mở rộng |
| :---: | :--- | :---: | :--- |
| `S01` | Phân tích khoảng trống kỹ năng chi tiết | `FR-07` | Chỉ mở rộng sau khi hoàn thành `M01–M06` và còn nguồn lực triển khai. |
| `S02` | Lộ trình học tập | `FR-08` | Triển khai sau `M01–M06`; bám sát các kỹ năng thiếu từ kết quả đối chiếu. |
| `S03` | Gợi ý chỉnh sửa CV | `FR-09` | Triển khai sau `M01–M06`; không tự ghi đè dữ liệu CV gốc khi chưa có xác nhận. |
| `S04` | Theo dõi ứng tuyển và dashboard | `FR-10` | Triển khai sau `M01–M06` nếu không làm phức tạp hóa luồng MVP. |

#### C. Nhóm C – COULD HAVE (4 hạng mục – Bổ sung khi đủ thời gian và ngân sách)

| Mã | Tên hạng mục | Ánh xạ FR | Điều kiện xem xét bổ sung |
| :---: | :--- | :---: | :--- |
| `C01` | Phỏng vấn thử bằng AI | `FR-11` | Chỉ xem xét sau `M` và `S`, đồng thời kiểm soát được chi phí API (`R04` / `NFR-04`). |
| `C02` | Gợi ý thư ứng tuyển | `FR-12` | Chỉ bổ sung khi dư thời gian; người dùng tự kiểm tra và tự gửi ngoài hệ thống. |
| `C03` | Thông báo việc làm | `FR-13` | Chỉ xem xét khi còn nguồn lực và phù hợp với tập dữ liệu JD hiện có. |
| `C04` | Thống kê xu hướng tuyển dụng | `FR-14` | Chỉ bổ sung khi còn nguồn lực; thống kê phải dựa trên đúng tập JD trong hệ thống. |

#### D. Nhóm W – WON'T HAVE (4 hạng mục – Ngoài phạm vi học phần)

| Mã | Tên hạng mục | Chính sách kiểm soát trong giai đoạn hiện tại |
| :---: | :--- | :--- |
| `W01` | Tự động gửi CV | **Ngoài phạm vi (Từ chối mặc định).** Vi phạm `NFR-05 (No Auto-Apply)` và tăng rủi ro `R03`. |
| `W02` | Sàn tuyển dụng hoàn chỉnh | **Ngoài phạm vi (Từ chối mặc định).** Vượt quy mô đồ án học phần. |
| `W03` | App di động riêng | **Ngoài phạm vi (Từ chối mặc định).** Tập trung nguồn lực cho web MVP. |
| `W04` | Huấn luyện LLM từ đầu | **Ngoài phạm vi (Từ chối mặc định).** Chi phí hạ tầng và độ phức tạp không khả thi. |

### 2.4. Yêu cầu phi chức năng, tiêu chí nghiệm thu và sản phẩm bàn giao `[Kế thừa TH1 & Đồng bộ file 02]`

* **6 Yêu cầu phi chức năng (`REQUIREMENTS.md`):** `NFR-01` (Minh bạch & căn cứ AI), `NFR-02` (Quyền riêng tư & xóa CV), `NFR-03` (Ngày cập nhật & nguồn JD), `NFR-04` (Kiểm soát chi phí API AI), `NFR-05` (Không tự động gửi CV), `NFR-06` (Khả năng sử dụng luồng 5 bước).
* **6 Sản phẩm bàn giao (`D01`–`D06` theo `02_tuyen_bo_pham_vi.md`):**
  * `D01`: Bộ tài liệu khởi tạo, mục tiêu & tuyên bố phạm vi (`01`, `02`).
  * `D02`: Danh mục hồ sơ quản lý dự án (`03`, `04`, `05`, `danhsachnhom.md`, Gantt, Sổ rủi ro `R01–R04`, Product Backlog).
  * `D03`: Bộ dữ liệu JD minh họa (có nguồn dữ liệu và ngày thu thập/cập nhật).
  * `D04`: Nguyên mẫu Web / MVP CareerPath AI *(chỉ triển khai nếu được yêu cầu)*.
  * `D05`: Kịch bản và báo cáo kiểm thử (`M01–M06` và ca biên/lỗi).
  * `D06`: Tài liệu hướng dẫn sử dụng (và cấu hình vận hành nếu có `D04`).
* **Tiêu chí nghiệm thu tổng quát MVP:** Người dùng nhập được hồ sơ/CV (`PDF`/`DOCX`), tìm/lọc vị trí từ bộ JD có nguồn và ngày, xem đối chiếu tách rõ yêu cầu đã đáp ứng và thiếu minh chứng, nhận tư vấn AI có căn cứ CV–JD (báo lỗi an toàn khi API lỗi), xóa được dữ liệu CV và hệ thống không tự động gửi hồ sơ (`W01` / `NFR-05`).

### 2.5. Bảng truy vết SMART – MoSCoW – Deliverables – WBS phục vụ đánh giá tác động CR

Bảng dưới đây ánh xạ xuyên suốt giữa [01_tong_quan_va_muc_tieu.md](./01_tong_quan_va_muc_tieu.md), [02_tuyen_bo_pham_vi.md](./02_tuyen_bo_pham_vi.md), [03_wbs_phan_ra_cong_viec.md](./03_wbs_phan_ra_cong_viec.md) và [04_raci_va_kiem_soat_pham_vi.md](./04_raci_va_kiem_soat_pham_vi.md) để tra cứu nhanh phạm vi bị ảnh hưởng khi phát sinh Change Request:

| Mục tiêu SMART (`01`) | Mã MoSCoW / FR (`02`, TH1) | Deliverable (`02`) | Gói WBS (`03`) | Rủi ro & Trụ cột liên quan (`04`) |
| :--- | :--- | :--- | :--- | :--- |
| **`OBJ-01`** *(Hồ sơ phạm vi & QLDA Task 01)* | Toàn bộ khung `M/S/C/W` (18 mã) | `D01`, `D02` | `1.1.1`–`1.1.7`, `1.5.4` | Toàn bộ 3 trụ cột; `R01–R04` |
| **`OBJ-02`** *(Hồ sơ & trích xuất CV)* | `M01` (`FR-01`), `M02` (`FR-02`) | `D04` *(nếu làm)*, `D05` | `1.2.1`, `1.2.2`, `1.2.4`, `1.3.1`–`1.3.3`, `1.3.8` | Trụ cột Công nghệ, API, UI/UX; `R03` |
| **`OBJ-03`** *(Tìm/lọc JD & đối chiếu CV–JD)* | `M03` (`FR-03`), `M04` (`FR-04`) | `D03`, `D04` *(nếu làm)*, `D05` | `1.2.1`–`1.2.3`, `1.3.4`, `1.3.5`, `1.3.8` | Trụ cột API, UI/UX; `R01`, `R02` |
| **`OBJ-04`** *(AI tư vấn có căn cứ & bảo mật/xóa CV)* | `M05` (`FR-05`), `M06` (`FR-06`) | `D04` *(nếu làm)*, `D05` | `1.2.4`, `1.3.6`, `1.3.7`, `1.3.8` | Trụ cột Công nghệ, Hạ tầng/API; `R02`, `R03`, `R04` |
| **`OBJ-05`** *(Hoàn thiện MVP, kiểm thử & bàn giao)* | `M01–M06` *(bắt buộc)*; `S01–S04`, `C01–C04` *(tùy chọn qua CR)* | `D03`, `D04`, `D05`, `D06` | `1.4.1`–`1.4.3` *(qua CR)*, `1.5.1`–`1.5.4` | Toàn bộ 3 trụ cột; `R01–R04` |
| *Ngoài phạm vi giai đoạn hiện tại* | `W01–W04` | *Không có* | *Không có gói WBS (Từ chối mặc định)* | Vi phạm `NFR-05`, `R03`, `R04` |

### 2.6. Quy định chốt Baseline `[Đề xuất – cần nhóm xác nhận]`

* Đề xuất chốt **Scope Baseline `v1.0`** ngay sau khi cả 5 tài liệu (`01` đến `05`) hoàn thiện và được Nhóm 6 rà soát thống nhất.
* Từ mốc `v1.0` trở đi, mọi thay đổi ảnh hưởng đến phạm vi, WBS hoặc trách nhiệm đều phải đi qua quy trình CR tại Mục 4.

---

## 3. Vai Trò Và Trách Nhiệm Kiểm Soát Thay Đổi

> **Phân định ranh giới với tài liệu của Nguyên:** Ma trận RACI tổng thể và cơ chế phối hợp thực hiện công việc dự án được quy định tại [04_raci_va_kiem_soat_pham_vi.md](./04_raci_va_kiem_soat_pham_vi.md). Mục này chỉ xác định **vai trò chuyên trách trong luồng xử lý Change Request (CR)** để tránh trùng lặp.

### 3.1. Vai trò trong quy trình xử lý CR

| Vai trò trong quy trình CR | Thành viên đảm nhận *(theo phân công Task 01)* | Trách nhiệm cốt lõi đối với Change Request |
| :--- | :--- | :--- |
| **Người đề xuất (Requester)** | Bất kỳ thành viên nào trong Nhóm 6 | Phát hiện nhu cầu thay đổi, điền Biểu mẫu CR (Mục 5) và gửi cho đầu mối kiểm soát phạm vi. |
| **Đầu mối kiểm soát phạm vi (Scope Control Lead)** | **Trương Quốc Thái** (`2151163723`) | Tiếp nhận, đánh mã CR, sàng lọc sơ bộ theo `18 hạng mục MoSCoW` & `NFR-01..06`; điều phối đánh giá tác động; kiểm tra chéo sau thực thi và cập nhật Change Log. |
| **Điều phối & Phê duyệt cấp nhóm (PM)** | **Đinh Thị Kiều** (`2451160801`) | Chủ trì xem xét CR, điều phối biểu quyết của nhóm (CCB nội bộ) và xác nhận đóng CR sau khi đồng bộ tài liệu. |
| **Nhóm đánh giá tác động chuyên môn (Impact Reviewers)** | **Nguyễn Phương Linh** (`01` – BA/SMART), **Nguyễn Thị Hồng Hà** (`02` – Phạm vi), **Hoàng Ngọc Tú** (`03` – WBS), **Nguyễn Nho Nguyên** (`04` – RACI) | Đánh giá tác động của CR lên tài liệu/mảng mình phụ trách và cập nhật đồng bộ tệp tương ứng khi CR được phê duyệt. |
| **Tham vấn học phần (Advisor)** | **Đỗ Oanh Cường** *(GVHD)* | Tham vấn khi có thay đổi lớn ảnh hưởng đến định hướng đề tài 57 hoặc sản phẩm bàn giao học phần `CSE392`. |

### 3.2. Phân cấp thẩm quyền phê duyệt `[Đề xuất – cần nhóm xác nhận]`

| Mức độ thay đổi | Tiêu chí nhận diện đề xuất | Cơ chế phê duyệt đề xuất *(cần nhóm chốt)* |
| :--- | :--- | :--- |
| **Mức 1 – Nhỏ (Minor)** | Không đổi hạng mục MoSCoW, không chạm `M01–M06`, không tăng chi phí API và không trễ mốc nộp bài. | **Thái** + **Thành viên sở hữu tài liệu liên quan** rà soát, báo cáo **Kiều (PM)** xác nhận. |
| **Mức 2 – Trung bình (Moderate)** | Sửa tiêu chí nghiệm thu `FR/NFR`, điều chỉnh WBS/RACI, hoặc mở rộng sang `Should/Could` sau khi xong `M01–M06`. | **Nhóm 6 (CCB nội bộ)** biểu quyết đa số *(đề xuất tối thiểu `4/6` thành viên đồng ý, gồm PM và người phụ trách mảng liên quan)*. |
| **Mức 3 – Lớn (Major)** | Tác động lõi `M01–M06`, đổi mục tiêu cốt lõi, vượt giới hạn ngân sách API/thời gian hoặc chạm `W01–W04`. | **Toàn bộ Nhóm 6** xem xét nghiêm ngặt (mặc định từ chối `W01–W04`); xin ý kiến **GVHD** nếu ảnh hưởng định hướng đề tài hoặc sản phẩm bàn giao. |

---

## 4. Quy Trình Tiếp Nhận, Đánh Giá, Phê Duyệt Hoặc Từ Chối Thay Đổi

### 4.1. Sơ đồ luồng xử lý Change Request (Mermaid)

```mermaid
flowchart TD
    S1["1. De xuat va Tiep nhan CR (Dien bieu mau CR)"] --> S2["2. Sang loc so bo (Kiem tra MoSCoW va NFR)"]
    S2 --> C1{"Cham Won't Have W01-W04 hoac vi pham NFR-02 / NFR-05?"}
    C1 -- "Co" --> R1["Tu choi nhanh co giai thich & Ghi Change Log"]
    C1 -- "Khong" --> S3["3. Phan tich tac dong 6 chieu"]
    S3 --> S4["4. Xem xet va Ra quyet dinh"]
    S4 --> D1{"Ket qua quyet dinh?"}
    D1 -- "Tu choi (Rejected)" --> R2["Dong CR trang thai Tu choi & Luu Change Log"]
    D1 -- "Hoan lai (Deferred)" --> R3["Dua vao danh sach cho sau MVP & Luu Change Log"]
    D1 -- "Phe duyet / Co dieu kien" --> S5["5. Thuc thi va Dong bo tai lieu (01-05, WBS, RACI)"]
    S5 --> S6["6. Xac minh, Dong CR va Cap nhat phien ban"]
```

### 4.2. Mô tả chi tiết các bước xử lý

| Bước | Tên bước | Đầu vào | Hoạt động chính *(đồng bộ RACI tại file `04`)* | Đầu ra |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **Đề xuất & Tiếp nhận CR** | Nhu cầu thay đổi từ phát triển, kiểm thử hoặc góp ý GVHD | Thành viên phát hiện điền Biểu mẫu CR (Mục 5), nêu rõ Hiện trạng (As-Is), Đề xuất (To-Be), mã `OBJ/MoSCoW/WBS` và gửi **Thái (`A/R`)**; các thành viên liên quan tham vấn (`C`), **Kiều (`PM`)** nắm thông tin (`I`). | Phiếu CR (`Đang tiếp nhận`) |
| **2** | **Sàng lọc sơ bộ** | Phiếu CR mới | **Thái (`A/R`)** cấp mã (`CR-001`, ...), kiểm tra tính đầy đủ và đối chiếu nhanh `18 hạng mục MoSCoW` + ranh giới cứng (`W01–W04`, `NFR-01`, `NFR-02`, `NFR-05`), tham vấn **Hà (`C`)** về ranh giới phạm vi. Nếu vi phạm rõ rệt, từ chối nhanh có căn cứ. | CR được phân mức (Nhỏ/TB/Lớn) hoặc `Từ chối nhanh` |
| **3** | **Phân tích tác động 6 chiều** | CR đã qua sàng lọc | Dưới sự điều phối của **Kiều (`PM`, `A`)**, **Thái (`R`)** cùng **Linh, Hà, Tú, Nguyên (`R`)** đánh giá 6 chiều: (1) MoSCoW & `D01–D06`; (2) `OBJ-01..05` & `FR/NFR`; (3) WBS `1.1.1–1.5.4` & Tiến độ; (4) RACI (`04`); (5) Ngân sách API (`R04`); (6) Rủi ro `R01–R03`. | Bảng đánh giá tác động 6 chiều trên `01`–`05` |
| **4** | **Xem xét & Ra quyết định** | CR kèm đánh giá tác động | **Kiều (`PM`, `A/R`)** chủ trì cùng các thành viên tham vấn (`C`) / CCB nội bộ *(tham vấn GVHD nếu Mức 3)* chọn 1 trong 4 quyết định: **Phê duyệt**, **Phê duyệt có điều kiện**, **Hoãn lại (Deferred)**, hoặc **Từ chối (Rejected)**. | Quyết định chính thức trên phiếu CR |
| **5** | **Thực thi & Đồng bộ tài liệu** | CR được phê duyệt | Dưới sự điều phối của **Kiều (`A`)**, thành viên phụ trách (`R`) triển khai thay đổi và cập nhật đồng bộ các tệp liên quan (`01`–`05`, WBS, RACI, tài liệu TH1 nếu cần) trên nhánh `nhom06-66httt1`. | Sản phẩm & hồ sơ phạm vi đã cập nhật |
| **6** | **Xác minh, Đóng CR & Cập nhật Change Log** | Hồ sơ sau cập nhật | **Thái (`R`)** kiểm tra chéo tính nhất quán và cập nhật Change Log / Lịch sử phiên bản (Mục 7); **Kiều (`PM`, `A`)** xác nhận đóng CR (`Closed`). Các thành viên còn lại được thông báo (`I`). | CR `Closed` + Phiên bản mới |

### 4.3. Khung thời gian xử lý đề xuất `[Đề xuất – cần nhóm xác nhận]`

| Mức độ thay đổi | Thời gian xử lý dự kiến đề xuất | Hình thức xem xét đề xuất |
| :--- | :--- | :--- |
| **Nhỏ (Minor)** | Trong vòng `24 giờ` | Xác nhận nhanh trên kênh làm việc của nhóm |
| **Trung bình (Moderate)** | Trong vòng `48 giờ` | Thảo luận & biểu quyết nhóm (CCB nội bộ) |
| **Lớn (Major)** | Trong vòng `72 giờ` *(hoặc theo lịch họp nhóm / lịch GVHD)* | Họp toàn nhóm và tham vấn GVHD nếu cần |

---

## 5. Biểu Mẫu Change Request (CR Template)

Sao chép nguyên mẫu dưới đây khi đề xuất thay đổi phạm vi:

```markdown
### PHIẾU YÊU CẦU THAY ĐỔI PHẠM VI (CHANGE REQUEST)

#### A. Thông tin chung
- **Mã CR:** `CR-XXX`
- **Tiêu đề thay đổi:** [Tên ngắn gọn, rõ ràng của thay đổi]
- **Ngày đề xuất:** [DD/MM/YYYY]
- **Người đề xuất:** [Họ và tên]
- **Mức độ thay đổi dự kiến:** [ ] Nhỏ (Minor) | [ ] Trung bình (Moderate) | [ ] Lớn (Major)
- **Hạng mục MoSCoW / SMART / Deliverable / WBS liên quan:** [Ví dụ: M03 / OBJ-03 / D03 / WBS 1.2.3, 1.3.4]
- **Trạng thái hiện tại:** [Đang tiếp nhận / Đang đánh giá / Phê duyệt / Phê duyệt có điều kiện / Hoãn / Từ chối / Đã đóng]

#### B. Mô tả thay đổi và Lý do
- **Hiện trạng (As-Is):** [Mô tả phạm vi/yêu cầu hiện hành]
- **Đề xuất thay đổi (To-Be):** [Mô tả cụ thể nội dung muốn thêm, sửa hoặc loại bỏ]
- **Lý do & Giá trị mang lại:** [Giải quyết vấn đề gì cho người dùng hoặc dự án?]

#### C. Đánh giá tác động (Impact Assessment)
| Khía cạnh đánh giá | Mức độ (Không / Thấp / TB / Cao) | Phân tích chi tiết |
| :--- | :---: | :--- |
| **1. Phạm vi & MoSCoW** | | [Có chạm W01–W04 hoặc làm chậm M01–M06 không?] |
| **2. Mục tiêu & Đặc tả (FR/NFR)** | | [Có cần sửa file 01, 02 hay REQUIREMENTS/USE_CASES không?] |
| **3. WBS & Tiến độ thực hiện** | | [Ảnh hưởng gói công việc nào trong file 03? Có trễ hạn không?] |
| **4. Trách nhiệm & Nguồn lực (04)** | | [Có thay đổi phân công trong file 04 không?] |
| **5. Chi phí / Ngân sách API AI** | | [Có tăng lượt gọi API hoặc rủi ro R04 / NFR-04 không?] |
| **6. Rủi ro (R01–R03) & Bảo mật CV** | | [Tác động tới ngày/nguồn JD, căn cứ AI, hoặc quyền xóa CV?] |

#### D. Quyết định phê duyệt *(theo cơ chế nhóm thống nhất)*
- **Quyết định:** [ ] Phê duyệt | [ ] Phê duyệt có điều kiện | [ ] Hoãn lại (Deferred) | [ ] Từ chối (Rejected)
- **Điều kiện / Lý do quyết định:** [Ghi rõ căn cứ dựa trên nguyên tắc kiểm soát phạm vi và MoSCoW]
- **Người xác nhận / Phê duyệt:** [Theo phân cấp thẩm quyền nhóm đã chốt]
- **Ngày ra quyết định:** [DD/MM/YYYY]

#### E. Checklist đồng bộ sau phê duyệt (Chỉ thực hiện khi Phê duyệt)
- [ ] Cập nhật `01_tong_quan_va_muc_tieu.md` (nếu ảnh hưởng mục tiêu)
- [ ] Cập nhật `02_tuyen_bo_pham_vi.md` (nếu ảnh hưởng In-Scope / Out-of-Scope / Nghiệm thu)
- [ ] Cập nhật `03_wbs_phan_ra_cong_viec.md` (nếu thêm/sửa/bớt gói công việc WBS)
- [ ] Cập nhật `04_raci_va_kiem_soat_pham_vi.md` (nếu thay đổi phân công RACI)
- [ ] Cập nhật `05_kiem_soat_thay_doi_pham_vi.md` (ghi Change Log & tăng phiên bản)
- [ ] Kiểm tra đồng bộ tài liệu yêu cầu TH1 (`MOSCOW.md`, `REQUIREMENTS.md`, `USE_CASES.md`) nếu có
```

---

## 6. Ví Dụ Minh Họa Thay Đổi Phạm Vi CareerPath AI

> **Lưu ý `[Tình huống giả định minh họa]`:** Cả 3 ví dụ dưới đây là tình huống giả định để minh họa cách áp dụng quy trình CR vào ngữ cảnh CareerPath AI; **không phải** CR thực tế đã phát sinh hay kết quả triển khai thực nghiệm.

### Ví dụ 1 (`CR-DEMO-01`): Phê duyệt — Bổ sung nhãn cảnh báo ngày cập nhật JD trong `M03`

| Trường thông tin | Nội dung minh họa |
| :--- | :--- |
| **Mã CR & Trạng thái** | `CR-DEMO-01` — **Phê duyệt (Approved)** |
| **Mức độ & Phạm vi** | **Nhỏ (Minor)** — Nằm trong `M03 (FR-03 / UC-03)`, `OBJ-03`, `D03`, WBS `1.2.3` / `1.3.4` và củng cố `NFR-03` |
| **Hiện trạng (As-Is)** | Giao diện danh sách JD hiện chỉ hiển thị văn bản ghi ngày cập nhật và nguồn JD theo yêu cầu tối thiểu của `M03` và `NFR-03`. |
| **Đề xuất (To-Be)** | Bổ sung nhãn cảnh báo trực quan (ví dụ: thẻ nhắc kiểm tra lại thời hạn) đối với các JD mẫu có ngày cập nhật đã cũ trên giao diện `UC-03`. |
| **Đánh giá tác động** | Nằm hoàn toàn trong `M03`; không trễ mốc MVP; không phát sinh chi phí API; giảm trực tiếp rủi ro `R01` (JD lỗi thời). |
| **Quyết định & Lý do** | **Phê duyệt.** Thay đổi nhỏ, chi phí bằng 0, củng cố kiểm soát rủi ro `R01` và `NFR-03`. |

### Ví dụ 2 (`CR-DEMO-02`): Hoãn lại — Đưa sớm `C01 (Phỏng vấn thử bằng AI)` vào giữa giai đoạn MVP

| Trường thông tin | Nội dung minh họa |
| :--- | :--- |
| **Mã CR & Trạng thái** | `CR-DEMO-02` — **Hoãn lại (Deferred)** |
| **Mức độ & Phạm vi** | **Trung bình (Moderate)** — Liên quan `C01 (FR-11 – Could Have)`, `OBJ-05`, WBS `1.4.3` |
| **Hiện trạng (As-Is)** | Nhóm đang tập trung hoàn thiện luồng lõi `M04 (Đối chiếu CV–JD)` và `M05 (AI tư vấn có căn cứ)`. |
| **Đề xuất (To-Be)** | Đề xuất làm song song tính năng **Phỏng vấn thử bằng AI (`C01`)** ngay trong giai đoạn MVP để tăng tính hấp dẫn khi demo. |
| **Đánh giá tác động** | Vi phạm nguyên tắc hoàn thành `Must Have` trước `Should/Could`; phân tán nhân lực khỏi `M04–M05`; tăng tiêu thụ token và rủi ro vượt ngân sách API (`R04` / `NFR-04`). |
| **Quyết định & Lý do** | **Hoãn lại (Deferred).** Chỉ mở lại xem xét sau khi nghiệm thu xong toàn bộ `M01–M06` và kiểm tra còn đủ thời gian, ngân sách API. |

### Ví dụ 3 (`CR-DEMO-03`): Từ chối — Bổ sung tính năng tự động nộp CV (`W01`)

| Trường thông tin | Nội dung minh họa |
| :--- | :--- |
| **Mã CR & Trạng thái** | `CR-DEMO-03` — **Từ chối (Rejected)** |
| **Mức độ & Phạm vi** | **Lớn (Major)** — Chạm trực tiếp `W01 (Won't Have)` và vi phạm `NFR-05` |
| **Hiện trạng (As-Is)** | CareerPath AI chỉ phân tích và tư vấn có căn cứ; sinh viên tự xem xét và tự quyết định ứng tuyển ngoài hệ thống (`NFR-05`). |
| **Đề xuất (To-Be)** | Đề xuất tích hợp tính năng tự động gửi email hoặc nộp CV hàng loạt tới nhà tuyển dụng. |
| **Đánh giá tác động** | Thuộc nhóm `W01 – Tự động gửi CV` (Out-of-Scope); phát sinh rủi ro gửi nhầm hồ sơ và lộ dữ liệu cá nhân (`R03` / `NFR-02`); bộ JD hiện tại chỉ phục vụ tham khảo/tư vấn. |
| **Quyết định & Lý do** | **Từ chối ngay tại bước sàng lọc.** Vi phạm ranh giới Out-of-Scope (`W01`) và nguyên tắc an toàn `NFR-05 (No Auto-Apply)`. |

---

## 7. Nhật Ký Thay Đổi Và Quản Lý Phiên Bản

### 7.1. Quy ước đánh số phiên bản `[Đề xuất – cần nhóm xác nhận]`

| Ký hiệu | Ý nghĩa | Thời điểm áp dụng đề xuất |
| :---: | :--- | :--- |
| **`v0.x`** | **Bản nháp (Draft)** | Trong quá trình soạn thảo, rà soát nội bộ trước khi chốt Baseline (`v0.1`, `v0.2`...). |
| **`v1.0`** | **Baseline chính thức** | Khi cả nhóm hoàn tất rà soát bộ 5 tài liệu Task 01 và thống nhất chốt Baseline. |
| **`v1.x`** | **Cập nhật nhỏ** | Điều chỉnh nhỏ hoặc sau CR Mức 1–2 đã duyệt không làm thay đổi nền tảng Baseline. |
| **`v2.0`** | **Điều chỉnh lớn Baseline** | Sau CR Mức 3 được duyệt làm thay đổi phạm vi cốt lõi hoặc WBS (gắn kèm mã `CR-XXX`). |

### 7.2. Quy tắc quản lý phiên bản trên GitHub `[Theo quy chuẩn học phần]`

Tuân thủ [README.md](../../../../README.md) của kho lưu trữ:
1. Chỉ làm việc trên nhánh `nhom06-66httt1`, bên trong thư mục `nhom06-66httt1/`.
2. Không chỉnh sửa `README.md` gốc, `.gitignore`, `_template_nhom/` và không dùng `git add .` tại thư mục gốc.
3. Stage đúng thư mục/tệp của nhóm và dùng thông điệp chuẩn: `docs(nhom06-66httt1): <mo-ta-ngan-gon-khong-dau>`.

### 7.3. Bảng Nhật ký yêu cầu thay đổi (Change Log)

*(Hiện chưa phát sinh CR chính thức sau khi khởi tạo bản nháp.)*

| Mã CR | Ngày đề xuất | Người đề xuất | Mô tả ngắn gọn thay đổi | Mức độ | Hạng mục MoSCoW / WBS | Quyết định | Phiên bản sau cập nhật | Ghi chú |
| :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| **`CR-001`** | `22/12/2026` | Đinh Thị Kiều (`PM`) & Trương Quốc Thái (`Scope Lead`) | Ghi nhận rà soát khung lịch biểu: **giữ nguyên Baseline 12 tuần (`84` ngày: `05/10/2026 – 28/12/2026`, `6` Sprint × `2` tuần)**, chuẩn hóa quỹ giờ định mức **`90.00h/người` (tổng `540.00h`)** kèm giảm tải tuần thi (`W5–W6`, `W11–W12`: `5.50h/tuần`); giữ nguyên `26` WBS + `5 HT` (`417.67h`) và ngân sách chính `29.394.230 VNĐ` (`0–575.000 VNĐ` thực chi). | **Mức 2 – Trung bình** *(chuẩn hóa lịch biểu & nguồn lực 12 tuần, không đổi phạm vi)* | Toàn bộ `26` gói WBS (`1.1.1`–`1.5.4`), `OBJ-05` | **Đã đồng bộ tài liệu 12 tuần; chờ PM duyệt cuối, 6/6 thành viên xác nhận & cập nhật Project `#10`** | `v0.4` *(dự kiến)* | Đóng CR sau khi 6/6 thành viên xác nhận và cập nhật Project `#10` |

### 7.4. Bảng Lịch sử phiên bản tài liệu (Document Version History)

| Phiên bản | Ngày cập nhật | Tác giả | Tóm tắt nội dung thay đổi | Trạng thái |
| :---: | :---: | :--- | :--- | :--- |
| **`v0.1`** | `05/12/2026` | Trương Quốc Thái | Khởi tạo bản nháp quy trình và kế hoạch kiểm soát thay đổi phạm vi CareerPath AI, kế thừa khung MVP và 18 hạng mục MoSCoW từ TH1. | Bản nháp |
| **`v0.2`** | `05/12/2026` | Trương Quốc Thái | Rà soát lần 2: tinh gọn phần trùng lặp với RACI (`04`), tách nhãn rõ `[Kế thừa TH1]` / `[Đề xuất – cần nhóm xác nhận]` / `[Tình huống giả định minh họa]`, làm sạch sơ đồ Mermaid và làm rõ điều kiện chốt `v1.0`. | Bản nháp |
| **`v0.3`** | `07/12/2026` | Trương Quốc Thái | Đồng bộ cuối Task 01: cập nhật trạng thái hoàn thiện `01`–`04`, bổ sung bảng truy vết `SMART – MoSCoW – Deliverables – WBS`, đồng bộ RACI 6 bước xử lý CR với `04`, bổ sung mã `OBJ/D/WBS` vào mẫu và ví dụ CR, kiểm tra liên kết tương đối. | Bản nháp (Hiện tại) |

---

## 8. Liên Kết Với Các Tài Liệu Phạm Vi, WBS Và RACI

### 8.1. Tài liệu trong Repository Nhóm 6 (`nhom06-66httt1`)

| STT | Tài liệu | Người phụ trách | Vai trò liên kết với Kiểm soát thay đổi phạm vi | Trạng thái hiện tại |
| :---: | :--- | :--- | :--- | :--- |
| 1 | [01_tong_quan_va_muc_tieu.md](./01_tong_quan_va_muc_tieu.md) | Nguyễn Phương Linh | Cung cấp bối cảnh và **5 mục tiêu SMART (`OBJ-01`–`OBJ-05`)** làm cơ sở đối chiếu tác động CR. | Đã hoàn thiện bản nháp Task 01 |
| 2 | [02_tuyen_bo_pham_vi.md](./02_tuyen_bo_pham_vi.md) | Nguyễn Thị Hồng Hà | Xác định **ranh giới In-Scope / Out-of-Scope**, `D01`–`D06` và tiêu chí nghiệm thu. | Đã hoàn thiện bản nháp Task 01 |
| 3 | [03_wbs_phan_ra_cong_viec.md](./03_wbs_phan_ra_cong_viec.md) | Hoàng Ngọc Tú | Cung cấp **WBS 3 cấp (26 gói `1.1.1`–`1.5.4`) & Từ điển WBS** để đánh giá tác động khối lượng và tiến độ CR. | Đã hoàn thiện bản nháp (`v0.1`) |
| 4 | [04_raci_va_kiem_soat_pham_vi.md](./04_raci_va_kiem_soat_pham_vi.md) | Nguyễn Nho Nguyên | Quy định **ma trận RACI** tổng thể và RACI 6 bước CR để xác định trách nhiệm phối hợp. | Đã hoàn thiện bản dự thảo (`v0.2`) |
| 5 | `05_kiem_soat_thay_doi_pham_vi.md` *(Tài liệu này)* | Trương Quốc Thái | Quy định nguyên tắc, khung MoSCoW kiểm soát, bảng truy vết, quy trình CR, biểu mẫu và nhật ký phiên bản. | Bản nháp (`v0.3`) |
| 6 | [danhsachnhom.md](../../../danhsachnhom.md) | Đinh Thị Kiều | Hồ sơ thành viên, vai trò trong dự án và danh mục bàn giao. | Đã hoàn thiện thông tin nhóm |
| 7 | [README.md](../../../../README.md) | Giảng viên học phần | Quy chuẩn thư mục, nhánh `nhom06-66httt1`, commit và Pull Request. | Tài liệu gốc |

### 8.2. Tài liệu nền tảng kế thừa từ TH1 (`2 TH1 - Antigravity`)

Bộ tài liệu TH1 nằm tại thư mục thực hành cục bộ `2 TH1 - Antigravity`, là nguồn tham chiếu cho các mã hạng mục trong tài liệu này:
- `PROJECT_CONTEXT.md`: Đề tài STT 57, phạm vi MVP, ngoài phạm vi, tiêu chí nghiệm thu, 4 rủi ro chính.
- `docs/PROJECT_BRIEF.md`: Bối cảnh, 4 nhóm bên liên quan, luồng nghiệp vụ 5 bước.
- `docs/MOSCOW.md`: Chi tiết **18 hạng mục MoSCoW** (`M01–M06`, `S01–S04`, `C01–C04`, `W01–W04`).
- `docs/REQUIREMENTS.md`: **14 yêu cầu chức năng (`FR-01`..`FR-14`)** và **6 yêu cầu phi chức năng (`NFR-01`..`NFR-06`)**.
- `docs/USE_CASES.md`: **3 tác nhân (`ACT-01`..`ACT-03`)** và **6 Use Case cốt lõi (`UC-01`..`UC-06`)**.
- `docs/TH1_REPORT.md`: Báo cáo tổng hợp và giới hạn dự án TH1.

### 8.3. Checklist cần nhóm xác nhận trước khi nâng lên `v1.0`

- [x] Rà soát và thống nhất ranh giới phân công giữa `04_raci_va_kiem_soat_pham_vi.md` (Nguyên) và `05_kiem_soat_thay_doi_pham_vi.md` (Thái) ở mức bản nháp.
- [x] Điền đồng bộ mã **Mục tiêu SMART (`OBJ-01`–`OBJ-05`)**, **Sản phẩm bàn giao (`D01`–`D06`)**, **Mã gói công việc WBS (`1.1.1`–`1.5.4`)** và đồng bộ **RACI 6 bước CR** từ `01`–`04`.
- [ ] Các thành viên xử lý các điểm rà soát liên tài liệu còn lại *(đã hoàn tất: dọn thẻ `[CẦN ĐỐI CHIẾU]` ở `03` và làm rõ stack mặc định `React + FastAPI + PostgreSQL` ở `01`; còn lại: cập nhật tham chiếu dòng/bảng sau `v0.3` ở `04`, bổ sung `05` và bỏ `MySQL/MongoDB` ở `danhsachnhom.md`)*.
- [ ] Nhóm 6 biểu quyết chốt các mục đang gắn nhãn `[Đề xuất – cần nhóm xác nhận]`: phân cấp thẩm quyền CCB (`4/6`), khung thời gian xử lý CR (`24h / 48h / 72h`), kênh gửi/duyệt CR chính thức và quy ước phiên bản `vX.Y`.
- [ ] Kiều (`PM`) & Thái (`QA`) kiểm tra chéo lần cuối và xác nhận thời điểm chốt **Scope Baseline `v1.0`** của Task 01.
