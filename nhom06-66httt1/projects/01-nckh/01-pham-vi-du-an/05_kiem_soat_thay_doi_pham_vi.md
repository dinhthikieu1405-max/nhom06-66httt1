# KIỂM SOÁT THAY ĐỔI PHẠM VI DỰ ÁN (SCOPE CHANGE CONTROL)

> **Trạng thái tài liệu:** **BẢN NHÁP (Draft v0.1)** — Phục vụ rà soát nội bộ và hoàn thiện cùng các tài liệu Task 01 khác của Nhóm 6.  
> **Lưu ý kế thừa:** Nội dung kế thừa trực tiếp từ kết quả phân tích phạm vi MVP và 18 hạng mục MoSCoW của Bài thực hành 1 (TH1). Đây là phương án quản lý dự án do nhóm đề xuất, chưa phải kết quả nghiên cứu thực nghiệm hay sản phẩm phần mềm đã triển khai.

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
| **Phiên bản hiện tại** | `v0.1` (Bản nháp – Draft) |
| **Ngày khởi tạo** | `05/12/2026` |
| **Trạng thái phê duyệt** | Chờ người phụ trách rà soát và nhóm thống nhất chốt `v1.0` |

---

## 1. Mục Đích Và Nguyên Tắc Kiểm Soát Phạm Vi

### 1.1. Mục đích

Tài liệu này thiết lập khung quy tắc, vai trò và quy trình chuẩn để kiểm soát mọi yêu cầu thay đổi liên quan đến phạm vi của dự án **CareerPath AI** trong khuôn khổ học phần `CSE392`, nhằm:

1. **Ngăn chặn trượt phạm vi (Scope Creep) và mở rộng không kiểm soát (Gold Plating):** Giữ tập trung vào phiên bản web **MVP (Minimum Viable Product)** phù hợp với thời gian và nguồn lực của Nhóm 6.
2. **Bảo vệ các hạng mục cốt lõi (`Must Have: M01–M06`):** Đảm bảo luồng nghiệp vụ nền tảng (`Hồ sơ/CV → Tìm và lọc JD → Đối chiếu yêu cầu → AI tư vấn → Người dùng xem và quyết định`) không bị gián đoạn bởi các yêu cầu phát sinh chưa thiết yếu.
3. **Đảm bảo đánh giá tác động toàn diện trước khi quyết định:** Mọi đề xuất thêm, bớt hoặc điều chỉnh yêu cầu đều phải được phân tích tác động tới **Phạm vi (MoSCoW) – Tiến độ (WBS) – Nhân lực (RACI) – Ngân sách API – Rủi ro/Bảo mật**.
4. **Minh bạch hóa lịch sử thay đổi và đồng bộ hồ sơ dự án:** Ghi nhận đầy đủ các quyết định phê duyệt, hoãn hoặc từ chối thông qua Change Request (CR) và lịch sử phiên bản trên nhánh `nhom06-66httt1`.

### 1.2. Nguyên tắc kiểm soát phạm vi (7 nguyên tắc cốt lõi)

1. **Hoàn thành `Must Have` trước khi mở rộng:** Tuyệt đối hoàn tất toàn bộ **6 hạng mục `M01–M06`** trước khi xem xét triển khai các hạng mục `Should Have (S01–S04)` hoặc `Could Have (C01–C04)`.
2. **Giữ vững ranh giới `Won't Have (W01–W04)`:** Không tiếp nhận triển khai các hạng mục thuộc nhóm `W01–W04` trong giai đoạn học phần. Lưu ý: `Won't Have` là giới hạn phạm vi của giai đoạn hiện tại để đảm bảo tính khả thi, không phải là chức năng bị loại bỏ vĩnh viễn khỏi tầm nhìn sản phẩm.
3. **Mọi thay đổi chạm tới Baseline đều phải qua CR:** Không thành viên nào tự ý thêm tính năng, cắt bớt yêu cầu hoặc thay đổi tiêu chí nghiệm thu ngoài Scope Baseline đã chốt mà không lập biểu mẫu **Change Request (CR)** và có xác nhận theo thẩm quyền.
4. **Bảo vệ nguyên tắc đạo đức & an toàn sản phẩm:**
   - AI chỉ đóng vai trò phân tích và tư vấn **có căn cứ từ dữ liệu CV–JD** (`NFR-01`), không suy diễn thiếu bằng chứng.
   - Người dùng toàn quyền kiểm soát và **xóa dữ liệu CV** (`M06` / `NFR-02`).
   - Người dùng tự quyết định ứng tuyển ngoài hệ thống; tuyệt đối **không tự động gửi CV** (`NFR-05` / `W01`).
5. **Đánh giá bắt buộc 4 rủi ro trọng yếu từ TH1:** Mọi CR đều phải kiểm tra xem có làm phát sinh hoặc làm trầm trọng thêm 4 rủi ro đã nhận diện hay không:
   - `R01`: Dữ liệu JD lỗi thời (`NFR-03`).
   - `R02`: Phản hồi AI thiếu căn cứ (`NFR-01`).
   - `R03`: Lộ dữ liệu cá nhân của sinh viên (`NFR-02`).
   - `R04`: Vượt chi phí gọi API AI (`NFR-04`).
6. **Đồng bộ đầy đủ tài liệu liên quan trước khi đóng CR:** Một CR được phê duyệt chỉ được xem là hoàn tất khi các tài liệu bị ảnh hưởng (`01` đến `05`, `MOSCOW.md`, `REQUIREMENTS.md`, `USE_CASES.md`, hoặc bảng kế hoạch/WBS) đã được cập nhật thống nhất.
7. **Trung thực, có căn cứ:** Không tự ý bổ sung số liệu nghiên cứu, kết quả thử nghiệm, hay cam kết tính năng ngoài dữ liệu thực tế và sự thống nhất của nhóm.

---

## 2. Baseline Phạm Vi Dự Án (Scope Baseline)

### 2.1. Cấu trúc Scope Baseline của Nhóm 6

Theo chuẩn quản lý phạm vi dự án, **Scope Baseline** của CareerPath AI được cấu thành từ 3 trụ cột tài liệu:

| Thành phần Baseline | Tài liệu đại diện trong Nhóm 6 | Trạng thái hiện tại |
| :--- | :--- | :--- |
| **1. Tuyên bố phạm vi (Scope Statement)** | [02_tuyen_bo_pham_vi.md](./02_tuyen_bo_pham_vi.md) *(Hà phụ trách)* | Đang chờ hoàn thiện (hiện file trống) |
| **2. Cấu trúc phân rã công việc (WBS) & Từ điển WBS** | [03_wbs_phan_ra_cong_viec.md](./03_wbs_phan_ra_cong_viec.md) *(Tú phụ trách)* | Đang chờ hoàn thiện (hiện file trống) |
| **3. Cơ sở yêu cầu & Danh mục 18 hạng mục MoSCoW** | Bộ tài liệu TH1 (`PROJECT_CONTEXT.md`, `PROJECT_BRIEF.md`, `REQUIREMENTS.md`, `USE_CASES.md`, `MOSCOW.md`) | Đã hoàn thành tại TH1 – làm nền tảng kế thừa cho Task 01 |

*(Ghi chú: Do các tệp `01`, `02`, `03`, `04` trong thư mục `01-pham-vi-du-an/` hiện đang được các thành viên hoàn thiện song song, mã gói công việc WBS cụ thể và các mục tiêu SMART chi tiết sẽ được ánh xạ đồng bộ trước khi nhóm chốt `Baseline v1.0`.)*

### 2.2. Luồng nghiệp vụ cốt lõi MVP

```text
Hồ sơ/CV → Tìm và lọc JD → Đối chiếu yêu cầu → AI tư vấn → Người dùng xem và quyết định
```

* **Nền tảng:** Hệ thống web phiên bản MVP.
* **Đối tượng sử dụng chính:** Sinh viên năm cuối và sinh viên mới ra trường.
* **Dữ liệu đầu vào:** Hồ sơ/CV do người dùng tự cung cấp và bộ dữ liệu JD mẫu (hoặc nguồn được phép sử dụng, có ghi rõ ngày cập nhật và nguồn gốc JD).

### 2.3. Bảng Baseline 18 hạng mục MoSCoW và mức kiểm soát thay đổi

Toàn bộ **18 hạng mục** từ `MOSCOW.md` (TH1) được cố định làm ranh giới kiểm soát phạm vi như sau:

#### A. Nhóm M – MUST HAVE (6 hạng mục – Lõi MVP, khóa chặt trong Baseline)

| Mã | Tên hạng mục | Ánh xạ FR / UC | Mức kiểm soát thay đổi |
| :---: | :--- | :---: | :--- |
| `M01` | Hồ sơ và tải CV | `FR-01` / `UC-01` | **Khóa lõi MVP.** Không được loại bỏ; mọi điều chỉnh định dạng/luồng nhập liệu phải qua CR và không làm gián đoạn luồng tiếp nhận CV. |
| `M02` | Trích xuất nội dung CV | `FR-02` / `UC-02` | **Khóa lõi MVP.** Mọi thay đổi phương thức trích xuất phải bảo toàn tính toàn vẹn dữ liệu cho người dùng rà soát và hạn chế dữ liệu nhạy cảm. |
| `M03` | Danh sách, tìm/lọc JD | `FR-03` / `UC-03` | **Khóa lõi MVP.** Bắt buộc giữ nguyên yêu cầu hiển thị **ngày cập nhật và nguồn JD** (`NFR-03`). |
| `M04` | Đối chiếu CV–JD và gợi ý việc làm | `FR-04` / `UC-04` | **Khóa lõi MVP.** Phải hiển thị rõ yêu cầu đã đáp ứng và yêu cầu còn thiếu minh chứng. |
| `M05` | AI tư vấn nghề nghiệp | `FR-05` / `UC-05` | **Khóa lõi MVP.** Phản hồi AI bắt buộc bám sát căn cứ từ CV–JD (`NFR-01`) và chịu ràng buộc ngân sách API (`NFR-04`). |
| `M06` | Bảo vệ và xóa CV | `FR-06` / `UC-06` | **Khóa lõi MVP.** Không được cắt giảm hay trì hoãn; thiếu `M06`, MVP không đạt tiêu chí an toàn dữ liệu cá nhân (`NFR-02`). |

#### B. Nhóm S – SHOULD HAVE (4 hạng mục – Mở rộng có điều kiện)

| Mã | Tên hạng mục | Ánh xạ FR | Điều kiện kích hoạt thay đổi / đưa vào thực thi |
| :---: | :--- | :---: | :--- |
| `S01` | Phân tích khoảng trống kỹ năng chi tiết | `FR-07` | Chỉ mở rộng sau khi hoàn thành và nghiệm thu toàn bộ `M01–M06`, có xác nhận nguồn lực thông qua CR. |
| `S02` | Lộ trình học tập | `FR-08` | Triển khai sau khi hoàn tất luồng tư vấn cốt lõi; phải gắn trực tiếp với khoảng trống kỹ năng từ bước đối chiếu. |
| `S03` | Gợi ý chỉnh sửa CV | `FR-09` | Triển khai sau `M01–M06`; bắt buộc không tự ý ghi đè dữ liệu CV gốc khi người dùng chưa xác nhận. |
| `S04` | Theo dõi ứng tuyển và dashboard | `FR-10` | Triển khai sau `M01–M06` nếu còn thời gian phát triển và không làm phức tạp hóa luồng MVP. |

#### C. Nhóm C – COULD HAVE (4 hạng mục – Bổ sung nếu dư thời gian và ngân sách)

| Mã | Tên hạng mục | Ánh xạ FR | Điều kiện kích hoạt thay đổi / đưa vào thực thi |
| :---: | :--- | :---: | :--- |
| `C01` | Phỏng vấn thử bằng AI | `FR-11` | Chỉ xem xét khi hoàn tất `M`, cân đối xong `S` và chứng minh không vượt giới hạn chi phí API (`R04` / `NFR-04`). |
| `C02` | Gợi ý thư ứng tuyển | `FR-12` | Chỉ bổ sung khi còn dư thời gian, vẫn giữ nguyên tắc người dùng tự kiểm tra và tự gửi ngoài hệ thống. |
| `C03` | Thông báo việc làm | `FR-13` | Chỉ xem xét khi còn nguồn lực; lưu ý tính phù hợp với bộ JD mẫu. |
| `C04` | Thống kê xu hướng tuyển dụng | `FR-14` | Chỉ bổ sung khi còn nguồn lực; thống kê phải dựa trên đúng tập JD hiện có, không bịa đặt số liệu ngoài dữ liệu. |

#### D. Nhóm W – WON'T HAVE (4 hạng mục – Ngoài phạm vi học phần / Out-of-Scope)

| Mã | Tên hạng mục | Chính sách kiểm soát trong giai đoạn hiện tại |
| :---: | :--- | :--- |
| `W01` | Tự động gửi CV | **Từ chối mặc định** trong giai đoạn học phần. Vi phạm nguyên tắc `NFR-05 (No Auto-Apply)` và làm tăng rủi ro dữ liệu (`R03`). |
| `W02` | Sàn tuyển dụng hoàn chỉnh | **Từ chối mặc định.** Quy mô nghiệp vụ (nhà tuyển dụng, kiểm duyệt tin, thanh toán) vượt phạm vi học phần. |
| `W03` | App di động riêng | **Từ chối mặc định.** Không phân tán nguồn lực sang Android/iOS khi web MVP là mục tiêu chính. |
| `W04` | Huấn luyện LLM từ đầu | **Từ chối mặc định.** Chi phí hạ tầng, dữ liệu và độ phức tạp kỹ thuật không khả thi trong khuôn khổ môn học. |

### 2.4. Yêu cầu phi chức năng, tiêu chí nghiệm thu MVP và sản phẩm bàn giao

1. **6 Yêu cầu phi chức năng ràng buộc phạm vi (`REQUIREMENTS.md`):**
   - `NFR-01`: Tính minh bạch và căn cứ của AI (chỉ ra bằng chứng từ CV–JD, hạn chế suy diễn).
   - `NFR-02`: Quyền riêng tư và bảo vệ dữ liệu (hạn chế lưu thông tin nhạy cảm, cho phép xóa CV hoàn toàn).
   - `NFR-03`: Tính cập nhật và nguồn gốc JD (`100%` bản ghi JD hiển thị ngày cập nhật và nguồn JD).
   - `NFR-04`: Kiểm soát chi phí API AI (có giới hạn/cảnh báo ngưỡng sử dụng API, xử lý lỗi mượt mà).
   - `NFR-05`: Tính đúng phạm vi kiểm soát — No Auto-Apply (không tự động gửi CV).
   - `NFR-06`: Khả năng sử dụng — Usability (hoàn thành trơn tru luồng cốt lõi `Hồ sơ/CV → Tìm JD → Đối chiếu → Xem tư vấn → Xóa CV`).
2. **Tiêu chí nghiệm thu MVP (`PROJECT_CONTEXT.md`):**
   - MVP đạt mục tiêu khi người dùng có thể nhập hồ sơ/tải CV, tìm vị trí từ bộ JD, xem đối chiếu CV–JD và nhận tư vấn giải thích những yêu cầu đã có hoặc còn thiếu minh chứng; đồng thời cho phép xóa dữ liệu CV và không tự động gửi hồ sơ.
3. **Sản phẩm bàn giao dự kiến (`PROJECT_CONTEXT.md` & `PROJECT_BRIEF.md`):**
   - Bộ tài liệu yêu cầu và phạm vi; danh sách hạng mục ưu tiên (MoSCoW); nguyên mẫu web hoặc MVP (nếu được yêu cầu); bộ dữ liệu JD minh họa; kịch bản kiểm thử và tài liệu hướng dẫn sử dụng.

### 2.5. Quy định chốt Baseline (Baseline Freeze)

* **Mốc chốt Baseline lần 1 (`v1.0`):** Được thiết lập ngay sau khi cả 5 tài liệu trong thư mục `01-pham-vi-du-an/` (`01` đến `05`) được hoàn thiện, rà soát chéo không còn mâu thuẫn và được Nhóm 6 thống nhất thông qua.
* **Hiệu lực sau khi chốt:** Kể từ mốc `v1.0`, mọi thay đổi đối với phạm vi MVP, danh sách MoSCoW, gói công việc WBS hoặc trách nhiệm RACI đều phải tuân thủ quy trình CR tại Mục 4.

---

## 3. Vai Trò Và Trách Nhiệm Kiểm Soát Thay Đổi

### 3.1. Phân công trách nhiệm các thành viên Nhóm 6 và các bên liên quan

Dựa trên danh sách nhóm tại [danhsachnhom.md](../../../danhsachnhom.md) và phân công thống nhất cho Task 01:

| Thành viên / Bên liên quan | Mã SV / Vai trò | Nhiệm vụ chính trong Task 01 | Trách nhiệm trong kiểm soát thay đổi phạm vi |
| :--- | :--- | :--- | :--- |
| **Đinh Thị Kiều** | `2451160801` – Nhóm trưởng (PM) | Danh sách nhóm và quản lý chung | Chủ trì điều phối tiếp nhận CR; triệu tập rà soát nhóm; giữ quyền **phê duyệt cuối cùng** ở cấp quản lý nhóm cho các thay đổi thuộc thẩm quyền nhóm; điều phối cập nhật tiến độ và nộp bài trên GitHub. |
| **Trương Quốc Thái** | `2151163723` – Thành viên (Dev/QA) | **Kiểm soát thay đổi phạm vi** và hỗ trợ rà soát chuyên môn | Đầu mối tiếp nhận, ghi mã CR, sàng lọc sơ bộ theo ranh giới TH1 (`18 hạng mục MoSCoW`, `NFR-01..06`); rà soát tính nhất quán giữa yêu cầu – thiết kế – kiểm thử; cập nhật Nhật ký thay đổi và tài liệu `05`. |
| **Nguyễn Phương Linh** | `2451160805` – Thành viên (BA) | Tổng quan và mục tiêu SMART (`01`) | Đánh giá tác động của CR tới mục tiêu SMART, bối cảnh bài toán, đặc tả yêu cầu (`FR/NFR`) và luồng nghiệp vụ (`UC`); cập nhật file `01` khi CR được duyệt. |
| **Nguyễn Thị Hồng Hà** | `2451165388` – Thành viên (Dev/QA) | Tuyên bố phạm vi (`02`) | Đối chiếu CR với ranh giới In-Scope / Out-of-Scope và tiêu chí nghiệm thu trong Tuyên bố phạm vi; cập nhật file `02` và kiểm soát khía cạnh kiểm thử/demo khi phạm vi thay đổi. |
| **Hoàng Ngọc Tú** | `2451160842` – Thành viên (Dev/QA) | WBS và từ điển WBS (`03`) | Đánh giá tác động của CR tới các gói công việc (Work Packages), khối lượng thực hiện, chi phí/ngân sách API và tiến độ WBS; cập nhật file `03` khi CR được duyệt. |
| **Nguyễn Nho Nguyên** | `2251172442` – Thành viên (Dev/QA) | Ma trận RACI (`04`) | Đánh giá tác động của CR tới phân công trách nhiệm (`R/A/C/I`), nguồn lực thực hiện và rủi ro phối hợp; cập nhật file `04` khi CR được duyệt. |
| **Đỗ Oanh Cường** | Giảng viên hướng dẫn | Hướng dẫn & Nghiệm thu học phần `CSE392` | Tham vấn chuyên môn và xem xét các thay đổi lớn làm thay đổi bản chất đề tài 57, mục tiêu học phần hoặc sản phẩm bàn giao cốt lõi (nếu có). |

### 3.2. Phân cấp thẩm quyền phê duyệt `[Đề xuất – cần nhóm xác nhận]`

| Cấp độ thay đổi | Đặc điểm nhận diện | Thẩm quyền xem xét & phê duyệt |
| :--- | :--- | :--- |
| **Mức 1 – Thay đổi nhỏ (Minor)** | Không làm thay đổi hạng mục MoSCoW, không thêm/bớt yêu cầu `M01–M06`, không phát sinh chi phí API và không làm trễ mốc nộp bài nhóm. | **Thái** (Đầu mối kiểm soát phạm vi) + **Thành viên sở hữu tài liệu liên quan** rà soát, báo cáo **Kiều (PM)** xác nhận nhanh. |
| **Mức 2 – Thay đổi trung bình (Moderate)** | Điều chỉnh tiêu chí nghiệm thu của `FR/NFR`, thay đổi phân rã WBS/RACI, hoặc kích hoạt hạng mục `Should Have (S01–S04)` / `Could Have (C01–C04)` sau khi đã hoàn thành `M01–M06`. | **Nhóm trưởng (Kiều)** chủ trì họp/biểu quyết cùng **cả nhóm (CCB nội bộ)**; cần đa số đồng thuận *(đề xuất tối thiểu 4/6 thành viên đồng ý, trong đó có PM và người phụ trách phần bị ảnh hưởng)*. |
| **Mức 3 – Thay đổi lớn (Major)** | Ảnh hưởng trực tiếp tới lõi `Must Have (M01–M06)`, thay đổi mục tiêu SMART cốt lõi, vượt giới hạn ngân sách API/thời gian học phần, hoặc chạm ranh giới `Won't Have (W01–W04)`. | **Toàn bộ Nhóm 6 đồng thuận** xem xét nghiêm ngặt (mặc định giữ nguyên ranh giới `W01–W04`); nếu liên quan đến định hướng đề tài hoặc sản phẩm bàn giao học phần, **xin ý kiến Giảng viên hướng dẫn** trước khi chốt. |

---

## 4. Quy Trình Tiếp Nhận, Đánh Giá, Phê Duyệt Hoặc Từ Chối Thay Đổi

### 4.1. Sơ đồ luồng xử lý Change Request (Mermaid)

```mermaid
flowchart TD
    S1["1. Đề xuất & Tiếp nhận CR<br/>(Người đề xuất điền Biểu mẫu CR)"] --> S2["2. Sàng lọc sơ bộ<br/>(Thái kiểm tra hợp lệ & ranh giới MoSCoW)"]
    S2 --> C1{"Chạm Won't Have (W01-W04)<br/>hoặc vi phạm NFR-02 / NFR-05?"}
    C1 -- "Có (Không có ngoại lệ hợp lý)" --> R1["Từ chối nhanh có giải thích<br/>& Ghi nhận vào Change Log"]
    C1 -- "Không / Cần xem xét thêm" --> S3["3. Phân tích tác động 6 chiều<br/>(BA, Scope, WBS, RACI, API, Rủi ro R01-R04)"]
    S3 --> S4["4. Xem xét & Ra quyết định<br/>(PM Kiều / CCB Nhóm 6 / Tham vấn GVHD)"]
    S4 --> D1{"Kết quả quyết định?"}
    D1 -- "Từ chối (Rejected)" --> R2["Đóng CR trạng thái Từ chối<br/>& Lưu Change Log"]
    D1 -- "Hoãn lại (Deferred)" --> R3["Đưa vào danh sách chờ sau MVP<br/>& Lưu Change Log"]
    D1 -- "Phê duyệt / Phê duyệt có điều kiện" --> S5["5. Thực thi thay đổi & Đồng bộ tài liệu<br/>(Cập nhật 01-05, WBS, RACI, MoSCoW)"]
    S5 --> S6["6. Xác minh, Đóng CR & Cập nhật phiên bản<br/>(QA/Thái kiểm tra chéo & PM xác nhận)"]
```

### 4.2. Mô tả chi tiết từng bước quy trình

| Bước | Tên bước | Người thực hiện chính | Đầu vào (Input) | Hoạt động chính | Đầu ra (Output) |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **1** | **Đề xuất & Tiếp nhận** | Bất kỳ thành viên nào (Người đề xuất) | Nhu cầu thay đổi từ phát triển, kiểm thử hoặc góp ý của GVHD | Điền biểu mẫu CR (Mục 5), mô tả rõ Hiện trạng (As-Is), Đề xuất (To-Be) và lý do thực tế; gửi lên kênh trao đổi chung của nhóm và báo cho đầu mối kiểm soát phạm vi (**Thái**). | Phiếu CR ở trạng thái `Đang tiếp nhận` |
| **2** | **Sàng lọc sơ bộ** | **Thái** (Đầu mối kiểm soát phạm vi) | Phiếu CR mới | Cấp mã định danh (`CR-001`, `CR-002`...); kiểm tra tính đầy đủ thông tin; đối chiếu nhanh với **18 hạng mục MoSCoW** và các ranh giới cứng (`W01–W04`, `NFR-01`, `NFR-02`, `NFR-05`). Nếu vi phạm rõ rệt ranh giới `Won't Have` hoặc làm mất an toàn dữ liệu (`No Auto-Apply` / `Xóa CV`), đề xuất từ chối nhanh kèm căn cứ. | CR được phân loại mức độ (Nhỏ / Trung bình / Lớn) hoặc đề xuất `Từ chối nhanh` |
| **3** | **Phân tích tác động** | **Thái** phối hợp **Linh (BA), Hà (Scope), Tú (WBS), Nguyên (RACI)** | CR đã qua sàng lọc | Phân tích tác động trên 6 khía cạnh: (1) Phạm vi & MoSCoW; (2) Mục tiêu SMART & Yêu cầu `FR/NFR`; (3) WBS & Tiến độ; (4) Nhân lực & Ma trận RACI; (5) Chi phí/lượt gọi API (`R04`); (6) Rủi ro `R01–R03` và tiêu chí nghiệm thu. | Báo cáo đánh giá tác động hoàn chỉnh trong phiếu CR |
| **4** | **Xem xét & Ra quyết định** | **Kiều (PM)** / **CCB Nhóm 6** *(tham vấn GVHD nếu Mức 3)* | CR kèm đánh giá tác động | Họp ngắn hoặc thảo luận trực tuyến để chọn 1 trong 4 trạng thái quyết định: **Phê duyệt**, **Phê duyệt có điều kiện**, **Hoãn lại (Deferred)**, hoặc **Từ chối (Rejected)**. Ghi rõ lý do và điều kiện đi kèm (nếu có). | Quyết định chính thức có chữ ký/xác nhận của người có thẩm quyền |
| **5** | **Thực thi & Đồng bộ tài liệu** | Thành viên được phân công (`R` theo RACI) | CR đã phê duyệt | Triển khai nội dung kỹ thuật/tài liệu theo đúng phạm vi được duyệt; đồng thời cập nhật đồng bộ các tệp liên quan (`01` đến `05`, `MOSCOW.md`, `REQUIREMENTS.md`, WBS, RACI) trên nhánh `nhom06-66httt1`. | Sản phẩm & hồ sơ phạm vi đã cập nhật |
| **6** | **Xác minh, Đóng CR & Cập nhật phiên bản** | **Thái** kiểm tra chéo; **Kiều (PM)** xác nhận đóng CR | Tài liệu/sản phẩm sau cập nhật | Kiểm tra tính nhất quán giữa các file (`01`–`05`) và tiêu chí nghiệm thu; cập nhật **Nhật ký thay đổi (Change Log)** và tăng số phiên bản tài liệu ở Mục 7; chuyển trạng thái CR sang `Đã đóng (Closed)`. | CR `Closed` + Phiên bản mới đã ghi nhận |

### 4.3. Khung thời gian xử lý đề xuất `[Đề xuất – cần nhóm xác nhận]`

| Mức độ thay đổi | Thời gian sàng lọc & đánh giá dự kiến | Hình thức phê duyệt | Ghi chú áp dụng |
| :--- | :--- | :--- | :--- |
| **Nhỏ (Minor)** | Trong vòng `24 giờ` kể từ khi tiếp nhận | Xác nhận nhanh qua kênh chat/GitHub của nhóm | Áp dụng cho chỉnh sửa nhỏ, làm rõ tiêu chí trong phạm vi đã chốt |
| **Trung bình (Moderate)** | Trong vòng `48 giờ` kể từ khi tiếp nhận | Thảo luận & biểu quyết nhóm (CCB nội bộ) | Áp dụng khi cần cân đối lại WBS, RACI hoặc mở rộng `Should/Could` |
| **Lớn (Major)** | Trong vòng `72 giờ` *(hoặc theo lịch họp nhóm / lịch hướng dẫn của GVHD)* | Họp toàn nhóm và tham vấn GVHD nếu chạm mục tiêu/bàn giao học phần | Bắt buộc có phân tích phương án dự phòng nếu giữ nguyên phạm vi cũ |

---

## 5. Biểu Mẫu Change Request (CR Template)

Khi có yêu cầu thay đổi phạm vi, thành viên đề xuất sao chép nguyên mẫu dưới đây, điền đầy đủ thông tin và gửi để Nhóm 6 đánh giá:

```markdown
### PHIẾU YÊU CẦU THAY ĐỔI PHẠM VI (CHANGE REQUEST)

#### A. Thông tin chung
- **Mã CR:** `CR-XXX`
- **Tiêu đề thay đổi:** [Tên ngắn gọn, rõ ràng của thay đổi]
- **Ngày đề xuất:** [DD/MM/YYYY]
- **Người đề xuất:** [Họ và tên – Vai trò]
- **Mức độ thay đổi dự kiến:** [ ] Nhỏ (Minor) | [ ] Trung bình (Moderate) | [ ] Lớn (Major)
- **Hạng mục MoSCoW / FR / UC / WBS liên quan:** [Ví dụ: M03 / FR-03 / WBS ...]
- **Trạng thái hiện tại:** [Đang tiếp nhận / Đang đánh giá / Phê duyệt / Phê duyệt có điều kiện / Hoãn / Từ chối / Đã đóng]

#### B. Mô tả thay đổi và Lý do
- **Hiện trạng (As-Is):** [Mô tả phạm vi/yêu cầu hiện hành trong Baseline]
- **Đề xuất thay đổi (To-Be):** [Mô tả cụ thể nội dung muốn thêm, sửa hoặc loại bỏ]
- **Lý do & Giá trị mang lại:** [Vì sao cần thay đổi? Giải quyết vấn đề gì cho người dùng hoặc dự án?]

#### C. Đánh giá tác động (Impact Assessment)
| Khía cạnh đánh giá | Mức độ tác động (Không / Thấp / TB / Cao) | Phân tích chi tiết |
| :--- | :---: | :--- |
| **1. Phạm vi & MoSCoW** | | [Có chạm W01–W04 hoặc làm chậm M01–M06 không?] |
| **2. Mục tiêu SMART & Đặc tả (FR/NFR)** | | [Cần sửa file 01, 02 hay REQUIREMENTS/USE_CASES không?] |
| **3. WBS & Tiến độ thực hiện** | | [Ảnh hưởng gói công việc nào trong file 03? Có trễ hạn không?] |
| **4. RACI & Nguồn lực nhóm** | | [Có thay đổi người phụ trách R/A/C/I trong file 04 không?] |
| **5. Chi phí / Ngân sách API AI** | | [Có làm tăng số lượt gọi API hoặc rủi ro R04 / NFR-04 không?] |
| **6. Rủi ro (R01–R03) & Bảo mật CV** | | [Tác động tới ngày/nguồn JD, căn cứ AI, hoặc quyền xóa CV?] |

#### D. Quyết định phê duyệt (CCB Nhóm 6)
- **Quyết định:** [ ] Phê duyệt | [ ] Phê duyệt có điều kiện | [ ] Hoãn lại (Deferred) | [ ] Từ chối (Rejected)
- **Điều kiện / Lý do quyết định:** [Ghi rõ căn cứ dựa trên nguyên tắc kiểm soát phạm vi và MoSCoW]
- **Người phê duyệt / Đại diện xác nhận:** [Kiều – PM / Thái – Scope Control / Tập thể Nhóm 6]
- **Ngày ra quyết định:** [DD/MM/YYYY]

#### E. Checklist đồng bộ sau phê duyệt (Chỉ thực hiện khi Phê duyệt)
- [ ] Cập nhật `01_tong_quan_va_muc_tieu.md` (nếu ảnh hưởng mục tiêu SMART)
- [ ] Cập nhật `02_tuyen_bo_pham_vi.md` (nếu ảnh hưởng In-Scope / Out-of-Scope / Nghiệm thu)
- [ ] Cập nhật `03_wbs_phan_ra_cong_viec.md` (nếu thêm/sửa/bớt gói công việc WBS)
- [ ] Cập nhật `04_raci_va_kiem_soat_pham_vi.md` (nếu thay đổi ma trận RACI)
- [ ] Cập nhật `05_kiem_soat_thay_doi_pham_vi.md` (ghi Change Log & tăng phiên bản)
- [ ] Kiểm tra đồng bộ với bộ tài liệu yêu cầu TH1 (`MOSCOW.md`, `REQUIREMENTS.md`, `USE_CASES.md`) nếu có
```

---

## 6. Ví Dụ Minh Họa Thay Đổi Phạm Vi CareerPath AI

> **Lưu ý quan trọng:** Các ví dụ dưới đây là **tình huống giả định minh họa** nhằm giúp Nhóm 6 hình dung cách áp dụng biểu mẫu CR và quy trình ra quyết định vào đúng ngữ cảnh đề tài **CareerPath AI**. Đây **không phải** các yêu cầu thay đổi thực tế đã phát sinh hoặc kết quả thử nghiệm đã triển khai.

### Ví dụ 1 (`CR-DEMO-01`): Phê duyệt — Bổ sung nhãn cảnh báo ngày cập nhật JD trong `M03`

| Trường thông tin | Nội dung minh họa |
| :--- | :--- |
| **Mã CR & Trạng thái** | `CR-DEMO-01` — **Phê duyệt (Approved)** |
| **Mức độ & Phạm vi** | **Nhỏ (Minor)** — Nằm trong `M03 (FR-03 / UC-03)` và củng cố `NFR-03` |
| **Hiện trạng (As-Is)** | Giao diện danh sách JD hiện chỉ hiển thị trường văn bản ghi ngày cập nhật và nguồn JD theo yêu cầu tối thiểu của `M03` và `NFR-03`. |
| **Đề xuất (To-Be)** | Bổ sung nhãn cảnh báo trực quan (ví dụ: thẻ nhắc "Dữ liệu JD cần kiểm tra lại thời hạn") đối với các JD mẫu có ngày cập nhật đã cũ trên giao diện `UC-03`, giúp sinh viên nhận diện nhanh hơn. |
| **Đánh giá tác động** | - **Phạm vi/MoSCoW:** Hoàn toàn nằm trong `M03`, không thêm chức năng ngoài MVP.<br>- **WBS & Tiến độ:** Chỉ điều chỉnh nhỏ ở phần giao diện hiển thị danh sách JD, không làm trễ mốc MVP.<br>- **Chi phí API:** Không phát sinh (xử lý hoàn toàn ở tầng hiển thị dữ liệu JD).<br>- **Rủi ro (`R01`):** Giảm trực tiếp rủi ro sinh viên tham khảo nhầm JD lỗi thời. |
| **Quyết định & Lý do** | **Phê duyệt.** Thay đổi nhỏ, chi phí thấp, bảo vệ trực tiếp tiêu chí kiểm soát rủi ro `R01` và `NFR-03` mà không làm phình phạm vi. |

---

### Ví dụ 2 (`CR-DEMO-02`): Hoãn lại — Đưa sớm `C01 (Phỏng vấn thử bằng AI)` vào giữa giai đoạn MVP

| Trường thông tin | Nội dung minh họa |
| :--- | :--- |
| **Mã CR & Trạng thái** | `CR-DEMO-02` — **Hoãn lại (Deferred)** |
| **Mức độ & Phạm vi** | **Trung bình (Moderate)** — Liên quan hạng mục `C01 (FR-11 – Could Have)` |
| **Hiện trạng (As-Is)** | Nhóm đang tập trung hoàn thiện luồng lõi `M04 (Đối chiếu CV–JD)` và `M05 (AI tư vấn có căn cứ)`. |
| **Đề xuất (To-Be)** | Thành viên đề xuất làm song song thêm tính năng **Phỏng vấn thử bằng AI (`C01`)** ngay trong giai đoạn đầu để tăng tính hấp dẫn khi trình diễn demo. |
| **Đánh giá tác động** | - **Phạm vi/MoSCoW:** Vi phạm nguyên tắc *"Hoàn thành toàn bộ Must Have trước khi mở rộng Should/Could"*.<br>- **WBS & Tiến độ:** Phân tán nhân lực đang phụ trách `M04`, `M05` và viết kịch bản kiểm thử cốt lõi.<br>- **Chi phí API (`R04` / `NFR-04`):** Hội thoại phỏng vấn thử nhiều lượt làm tăng đáng kể lượng token và nguy cơ chạm ngưỡng ngân sách API.<br>- **Rủi ro (`R02`):** Nếu làm vội, câu hỏi phỏng vấn dễ thiếu bám sát căn cứ CV–JD. |
| **Quyết định & Lý do** | **Hoãn lại (Deferred).** Ghi nhận vào danh sách backlog chờ sau MVP; chỉ xem xét mở lại CR này sau khi toàn bộ `M01–M06` đã nghiệm thu đạt và kiểm tra còn đủ thời gian, ngân sách API. |

---

### Ví dụ 3 (`CR-DEMO-03`): Từ chối — Bổ sung tính năng tự động nộp CV đến nhà tuyển dụng (`W01`)

| Trường thông tin | Nội dung minh họa |
| :--- | :--- |
| **Mã CR & Trạng thái** | `CR-DEMO-03` — **Từ chối (Rejected)** |
| **Mức độ & Phạm vi** | **Lớn (Major)** — Chạm trực tiếp hạng mục `W01 (Won't Have)` và vi phạm `NFR-05` |
| **Hiện trạng (As-Is)** | CareerPath AI chỉ phân tích, đối chiếu CV–JD và tư vấn có căn cứ; sinh viên tự xem xét và tự quyết định ứng tuyển ngoài hệ thống (`NFR-05`). |
| **Đề xuất (To-Be)** | Đề xuất tích hợp tính năng tự động gửi email hoặc nộp CV hàng loạt thay cho sinh viên tới các tin tuyển dụng phù hợp. |
| **Đánh giá tác động** | - **Phạm vi/MoSCoW:** Thuộc nhóm `W01 – Tự động gửi CV` (đã loại khỏi phạm vi học phần).<br>- **Rủi ro & Bảo mật (`R03` / `NFR-02`):** Cần lưu trữ thêm thông tin liên hệ/hồ sơ gửi đi, phát sinh rủi ro gửi nhầm hồ sơ, spam nhà tuyển dụng và lộ dữ liệu cá nhân.<br>- **Pháp lý/Dữ liệu (`M03`):** Bộ JD hiện tại chỉ là JD mẫu hoặc nguồn tham khảo phục vụ tư vấn, không phải cổng tiếp nhận ứng tuyển trực tiếp. |
| **Quyết định & Lý do** | **Từ chối ngay từ bước sàng lọc / CCB.** Vi phạm ranh giới Out-of-Scope (`W01`) và nguyên tắc an toàn cốt lõi (`NFR-05: No Auto-Apply`). Nếu phát triển hướng sản phẩm thực tế ngoài phạm vi học phần, có thể xem xét ở các giai đoạn tương lai sau này. |

---

## 7. Nhật Ký Thay Đổi Và Quản Lý Phiên Bản

### 7.1. Quy ước đánh số phiên bản tài liệu (`vX.Y`)

| Ký hiệu phiên bản | Ý nghĩa | Thời điểm áp dụng |
| :---: | :--- | :--- |
| **`v0.x`** | **Bản nháp (Draft)** | Trong quá trình soạn thảo, góp ý và rà soát nội bộ trước khi chốt Baseline (ví dụ: `v0.1`, `v0.2`). |
| **`v1.0`** | **Baseline chính thức lần đầu** | Khi cả nhóm hoàn tất rà soát bộ 5 tài liệu phạm vi Task 01 và chốt Scope Baseline. |
| **`v1.x`** | **Cập nhật nhỏ / CR Mức 1–2** | Bổ sung, làm rõ nội dung hoặc cập nhật sau các CR đã phê duyệt không làm thay đổi nền tảng Baseline (ví dụ: `v1.1`, `v1.2`). |
| **`v2.0`** | **Điều chỉnh lớn Baseline (CR Mức 3)** | Khi có CR lớn được phê duyệt làm thay đổi cấu trúc phạm vi cốt lõi hoặc WBS chính thức (luôn phải gắn kèm mã `CR-XXX`). |

### 7.2. Quy tắc quản lý phiên bản trên GitHub (Theo quy chuẩn học phần)

Tuân thủ đúng hướng dẫn tại [README.md](../../../../README.md) của kho lưu trữ học phần:
1. Chỉ làm việc và cập nhật tài liệu trên nhánh riêng `nhom06-66httt1`, bên trong thư mục `nhom06-66httt1/`.
2. Tuyệt đối **không** chỉnh sửa các tệp gốc của kho lưu trữ (`README.md`, `.gitignore`, `_template_nhom/`) và không dùng `git add .` ở thư mục gốc.
3. Chỉ định rõ thư mục nhóm khi stage (`git add nhom06-66httt1/`) và sử dụng thông điệp commit chuẩn:
   `docs(nhom06-66httt1): <mo-ta-ngan-gon-khong-dau>` (ví dụ khi cập nhật CR: `docs(nhom06-66httt1): cap nhat CR-001 vao tai lieu kiem soat pham vi`).

### 7.3. Bảng Nhật ký yêu cầu thay đổi (Change Log)

*(Hiện tại chưa phát sinh CR chính thức sau khi khởi tạo bản nháp `v0.1`. Các CR thực tế sẽ được ghi nối tiếp vào bảng dưới đây.)*

| Mã CR | Ngày đề xuất | Người đề xuất | Mô tả ngắn gọn thay đổi | Mức độ | Hạng mục MoSCoW / WBS | Quyết định | Phiên bản sau cập nhật | Ghi chú |
| :---: | :---: | :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| *—* | *—* | *—* | *Chưa có CR chính thức phát sinh* | *—* | *—* | *—* | *—* | *Khởi tạo bản nháp v0.1* |

### 7.4. Bảng Lịch sử phiên bản tài liệu (Document Version History)

| Phiên bản | Ngày cập nhật | Tác giả | Tóm tắt nội dung thay đổi | Trạng thái |
| :---: | :---: | :--- | :--- | :--- |
| **`v0.1`** | `05/12/2026` | Trương Quốc Thái | Khởi tạo bản nháp quy trình và kế hoạch kiểm soát thay đổi phạm vi CareerPath AI, kế thừa khung MVP và 18 hạng mục MoSCoW từ TH1. | Bản nháp (Draft) |

---

## 8. Liên Kết Với Các Tài Liệu Phạm Vi, WBS Và RACI

### 8.1. Hệ thống tài liệu trong Repository Nhóm 6 (`nhom06-66httt1`)

| STT | Tài liệu | Người phụ trách | Vai trò liên kết với Kiểm soát thay đổi phạm vi | Trạng thái hiện tại |
| :---: | :--- | :--- | :--- | :--- |
| 1 | [01_tong_quan_va_muc_tieu.md](./01_tong_quan_va_muc_tieu.md) | Nguyễn Phương Linh | Cung cấp bối cảnh và **mục tiêu SMART** để đánh giá xem CR có làm lệch mục tiêu dự án hay không. | Chờ hoàn thiện |
| 2 | [02_tuyen_bo_pham_vi.md](./02_tuyen_bo_pham_vi.md) | Nguyễn Thị Hồng Hà | Xác định **ranh giới In-Scope / Out-of-Scope** và tiêu chí nghiệm thu làm chuẩn đối chiếu khi sàng lọc CR. | Chờ hoàn thiện |
| 3 | [03_wbs_phan_ra_cong_viec.md](./03_wbs_phan_ra_cong_viec.md) | Hoàng Ngọc Tú | Cung cấp **cấu trúc WBS & Từ điển WBS** để đánh giá tác động khối lượng công việc và tiến độ của từng CR. | Chờ hoàn thiện |
| 4 | [04_raci_va_kiem_soat_pham_vi.md](./04_raci_va_kiem_soat_pham_vi.md) | Nguyễn Nho Nguyên | Cung cấp **ma trận RACI** để xác định ai thực hiện (`R`), ai phê duyệt (`A`), ai tham vấn (`C`) và ai nhận thông báo (`I`) khi xử lý thay đổi. | Chờ hoàn thiện |
| 5 | `05_kiem_soat_thay_doi_pham_vi.md` *(Tài liệu này)* | Trương Quốc Thái | Quy định nguyên tắc, Baseline kiểm soát theo MoSCoW, quy trình CR, biểu mẫu và nhật ký phiên bản. | Bản nháp (`v0.1`) |
| 6 | [danhsachnhom.md](../../../danhsachnhom.md) | Đinh Thị Kiều | Hồ sơ thông tin thành viên, vai trò trong dự án và danh mục bàn giao của nhóm. | Đã khởi tạo |
| 7 | [README.md](../../../../README.md) | Giảng viên học phần | Quy chuẩn cấu trúc thư mục, phân nhánh `nhom06-66httt1`, quy tắc commit và tạo Pull Request. | Tài liệu gốc |

### 8.2. Tài liệu nền tảng kế thừa từ Bài thực hành 1 (`2 TH1 - Antigravity`)

Do bộ tài liệu phân tích yêu cầu TH1 được lưu tại thư mục thực hành cục bộ `2 TH1 - Antigravity` *(ngoài phạm vi kho GitHub này trừ khi nhóm thống nhất đưa vào thư mục hồ sơ dự án)*, các quy chiếu trong tài liệu này bám sát theo các tệp gốc sau:

| Tên tài liệu TH1 | Nội dung kế thừa trực tiếp |
| :--- | :--- |
| `PROJECT_CONTEXT.md` | Bối cảnh đề tài STT 57, phạm vi MVP, ranh giới ngoài phạm vi, tiêu chí nghiệm thu và 4 rủi ro chính. |
| `docs/PROJECT_BRIEF.md` | Tóm tắt dự án, 4 nhóm bên liên quan và luồng nghiệp vụ 5 bước. |
| `docs/MOSCOW.md` | Danh sách chi tiết **18 hạng mục MoSCoW** (`M01–M06`, `S01–S04`, `C01–C04`, `W01–W04`) và lý do phân loại. |
| `docs/REQUIREMENTS.md` | Đặc tả **14 yêu cầu chức năng (`FR-01`..`FR-14`)** và **6 yêu cầu phi chức năng (`NFR-01`..`NFR-06`)**. |
| `docs/USE_CASES.md` | **3 tác nhân (`ACT-01`..`ACT-03`)**, sơ đồ luồng nghiệp vụ và đặc tả **6 Use Case cốt lõi (`UC-01`..`UC-06`)**. |
| `docs/TH1_REPORT.md` | Báo cáo tổng hợp TH1 và các giới hạn phạm vi của dự án. |

### 8.3. Checklist đồng bộ trước khi chốt `v1.0`

- [ ] Đối chiếu ranh giới nội dung giữa file `04_raci_va_kiem_soat_pham_vi.md` (Nguyên) và file `05_kiem_soat_thay_doi_pham_vi.md` (Thái) để tránh trùng lặp hoặc mâu thuẫn tên gọi/vai trò.
- [ ] Điền đầy đủ mã ánh xạ **Mục tiêu SMART** (từ file `01`), **Tiêu chí nghiệm thu chi tiết** (từ file `02`), **Mã gói công việc WBS** (từ file `03`) và **Vai trò RACI cụ thể cho từng bước CR** (từ file `04`) sau khi 4 file trên hoàn thành.
- [ ] Nhóm trưởng (Kiều) và cả 6 thành viên thống nhất các tham số đang đánh dấu `[Đề xuất – cần nhóm xác nhận]` (mức độ thay đổi, tỷ lệ biểu quyết CCB, khung thời gian xử lý CR).
- [ ] Nâng trạng thái tài liệu từ `v0.1 (Bản nháp)` lên `v1.0 (Scope Baseline chính thức)`.
