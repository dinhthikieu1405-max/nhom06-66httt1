# 03 – WBS VÀ TỪ ĐIỂN WBS: CAREERPATH AI

> **Tên đề tài gốc (STT 57):** Nghiên cứu và xây dựng AI Agent tư vấn và tìm Job thông minh cho sinh viên mới ra trường *(Nguồn: DS đề tài NCKH sinh viên, lần thứ 40.xlsx, STT 57)*  
> **Tên sản phẩm đề xuất:** CareerPath AI – Trợ lý nghề nghiệp thông minh  
> **Học phần & Nhóm thực hiện:** CSE392 – Quản lý dự án CNTT | Lớp `66HTTT1` | Nhóm 6 (`nhom06-66httt1`)  
> **Người phụ trách tài liệu:** Hoàng Ngọc Tú (`2451160842`) – Thành viên (`Dev/BA`)  
> **Điều phối chung & Hỗ trợ chuyên môn:** Đinh Thị Kiều (`2451160801` – `PM`) | Trương Quốc Thái (`2151163723` – `QA`)  
> **Trạng thái:** Bản dự thảo (`v0.1`) gồm **26 gói công việc cấp cuối (`1.1.1`–`1.5.4`)**, là nguồn mã WBS dùng chung cho [04_raci_va_kiem_soat_pham_vi.md](./04_raci_va_kiem_soat_pham_vi.md) và [05_kiem_soat_thay_doi_pham_vi.md](./05_kiem_soat_thay_doi_pham_vi.md); bám sát [01_tong_quan_va_muc_tieu.md](./01_tong_quan_va_muc_tieu.md) và [02_tuyen_bo_pham_vi.md](./02_tuyen_bo_pham_vi.md). Toàn bộ nội dung là **kế hoạch dự kiến**, chưa phải kết quả thực tế.

---

## 1. Mục Đích, Nguyên Tắc Phân Rã Và Phạm Vi WBS

### 1.1. Mục đích
Tài liệu này phân rã toàn bộ phạm vi đã thống nhất thành các gói công việc quản lý được, gồm 3 phần:
1. **Cấu trúc WBS 3 cấp:** `1 CareerPath AI` → `1.x` giai đoạn → `1.x.y` gói công việc.
2. **Từ điển WBS** cho cả **26 gói cấp cuối**: mã | tên gói | mô tả | đầu ra dự kiến.
3. **Đối chiếu** deliverable và các mã MoSCoW (`M01–M06`, `S01–S04`, `C01–C04`, `W01–W04`) với từng gói WBS.

### 1.2. Nguyên tắc phân rã
| Nguyên tắc | Nội dung áp dụng |
| :--- | :--- |
| **Quy tắc 100%** | Tổng các gói con bằng đúng phạm vi của gói cha; không thêm chức năng ngoài baseline của file `02`. |
| **Một gói – một đầu ra** | Mỗi gói cấp cuối có đầu ra cụ thể, kiểm tra được và không trùng với gói khác. |
| **Mã dùng chung** | Mã `1.x.y` là mã chung cho `03`, `04` (RACI) và `05` (Change Request); không tự đổi mã sau khi baseline, chỉ đổi qua CR. |
| **Gói tùy chọn** | Gói `1.3.x` chỉ thực hiện nếu làm sản phẩm `D04`; gói `1.4.x` (`Should/Could`) mang trạng thái `[Tùy chọn có điều kiện]`, chỉ kích hoạt sau khi `M01–M06` hoàn tất và có CR được phê duyệt. |
| **Ngoài phạm vi** | `W01–W04` không có gói WBS; mọi đề xuất chạm `W01–W04` mặc định bị từ chối. |
| **Không công bố vượt thực tế** | Không tự ghi ngày, cỡ mẫu, độ chính xác hay kết quả nghiên cứu khi chưa có số liệu thật. |

---

## 2. Cấu Trúc WBS 3 Cấp (26 Gói Cấp Cuối)

```text
1 CareerPath AI
├── 1.1 Khởi tạo và phạm vi
│   ├── 1.1.1 Thiết lập kho lưu trữ nhóm, danh sách thành viên và quy chuẩn Git
│   ├── 1.1.2 Xác định bối cảnh, mục tiêu SMART, đối tượng và các bên liên quan
│   ├── 1.1.3 Xây dựng tuyên bố phạm vi, 3 trụ cột dự kiến, 18 mã MoSCoW và tiêu chí nghiệm thu
│   ├── 1.1.4 Xây dựng cấu trúc WBS 3 cấp và Từ điển WBS
│   ├── 1.1.5 Xây dựng ma trận RACI và cơ chế phối hợp kiểm soát phạm vi
│   ├── 1.1.6 Xây dựng quy trình kiểm soát thay đổi phạm vi và biểu mẫu Change Request
│   └── 1.1.7 Lập lịch biểu (Gantt), Product Backlog, GitHub Projects và Sổ đăng ký rủi ro
├── 1.2 Thiết kế dữ liệu và giao diện
│   ├── 1.2.1 Thử nghiệm và chốt kiến trúc logic 5 tầng, CSDL PostgreSQL, đặc tả 6 nhóm REST API
│   ├── 1.2.2 Thiết kế luồng 5 bước và wireframe web responsive
│   ├── 1.2.3 Biên soạn và chuẩn hóa bộ dữ liệu JD minh họa
│   └── 1.2.4 Chuẩn bị bộ dữ liệu CV mẫu kiểm thử
├── 1.3 Triển khai MVP (nếu làm D04)
│   ├── 1.3.1 Dựng khung Backend, PostgreSQL, biến môi trường bảo mật, cấu hình local/hosting
│   ├── 1.3.2 Chức năng Hồ sơ và tải CV (M01)
│   ├── 1.3.3 Chức năng Trích xuất nội dung CV (M02)
│   ├── 1.3.4 Chức năng Danh sách, tìm/lọc và chi tiết JD (M03)
│   ├── 1.3.5 Chức năng Đối chiếu CV–JD và gợi ý việc làm có minh chứng (M04)
│   ├── 1.3.6 Chức năng AI tư vấn có căn cứ, rate limit, xử lý lỗi API (M05)
│   ├── 1.3.7 Chức năng Bảo vệ, kiểm soát truy cập và xóa CV (M06)
│   └── 1.3.8 Frontend Web responsive tích hợp luồng nghiệp vụ M01–M06
├── 1.4 Chức năng tùy chọn có điều kiện (Should/Could)
│   ├── 1.4.1 [Tùy chọn – Should] Phân tích khoảng trống kỹ năng (S01) và Lộ trình học tập (S02)
│   ├── 1.4.2 [Tùy chọn – Should] Gợi ý chỉnh sửa CV có duyệt (S03) và Theo dõi ứng tuyển/Dashboard (S04)
│   └── 1.4.3 [Tùy chọn – Could] Tính năng nâng cao ưu tiên thấp (C01–C04)
└── 1.5 Kiểm thử và bàn giao
    ├── 1.5.1 Thiết kế bộ kịch bản kiểm thử theo bảng nghiệm thu M01–M06 và ca biên/lỗi
    ├── 1.5.2 Thực thi kiểm thử, ghi nhận Pass/Fail và tổng hợp minh chứng
    ├── 1.5.3 Biên soạn tài liệu hướng dẫn sử dụng và cấu hình vận hành
    └── 1.5.4 Rà soát đồng bộ hồ sơ, kiểm tra checklist GitHub và bàn giao kết quả học phần
```

| Giai đoạn | Số gói cấp cuối | Mã gói |
| :--- | :---: | :---: |
| `1.1` Khởi tạo và phạm vi | 7 | `1.1.1`–`1.1.7` |
| `1.2` Thiết kế dữ liệu và giao diện | 4 | `1.2.1`–`1.2.4` |
| `1.3` Triển khai MVP | 8 | `1.3.1`–`1.3.8` |
| `1.4` Chức năng tùy chọn có điều kiện | 3 | `1.4.1`–`1.4.3` |
| `1.5` Kiểm thử và bàn giao | 4 | `1.5.1`–`1.5.4` |
| **Tổng** | **26** | `1.1.1`–`1.5.4` |

---

## 3. Từ Điển WBS (Gói Cấp Cuối)

### 3.1. Giai đoạn `1.1` – Khởi tạo và phạm vi

| Mã | Tên gói | Mô tả | Đầu ra dự kiến |
| :---: | :--- | :--- | :--- |
| **`1.1.1`** | Thiết lập kho lưu trữ nhóm, danh sách thành viên và quy chuẩn Git | Tạo kho GitHub nhánh `nhom06-66httt1`, cập nhật danh sách nhóm, thống nhất quy ước commit | Kho lưu trữ + `danhsachnhom.md` + quy ước commit |
| **`1.1.2`** | Xác định bối cảnh, mục tiêu SMART, đối tượng và các bên liên quan | Mô tả vấn đề sinh viên mới ra trường khi tìm việc; đặt mục tiêu đo được cho luồng CV–JD–AI và quyền xóa CV | `01_tong_quan_va_muc_tieu.md` |
| **`1.1.3`** | Xây dựng tuyên bố phạm vi, 3 trụ cột dự kiến, 18 mã MoSCoW và tiêu chí nghiệm thu | Chốt In/Out-of-Scope, deliverables, giả định, ràng buộc và tiêu chí nghiệm thu kiểm chứng được | `02_tuyen_bo_pham_vi.md` (baseline) |
| **`1.1.4`** | Xây dựng cấu trúc WBS 3 cấp và Từ điển WBS | Phân rã phạm vi thành gói công việc tối thiểu 3 cấp, kèm từ điển và đối chiếu MoSCoW | `03_wbs_phan_ra_cong_viec.md` |
| **`1.1.5`** | Xây dựng ma trận RACI và cơ chế phối hợp kiểm soát phạm vi | Gán `R/A/C/I` cho 6 thành viên trên từng gói WBS; nêu cơ chế kiểm soát phạm vi | `04_raci_va_kiem_soat_pham_vi.md` |
| **`1.1.6`** | Xây dựng quy trình kiểm soát thay đổi phạm vi và biểu mẫu Change Request | Quy định cách đề xuất, đánh giá, phê duyệt thay đổi; biểu mẫu CR và Change Log | `05_kiem_soat_thay_doi_pham_vi.md` |
| **`1.1.7`** | Lập lịch biểu (Gantt), Product Backlog, GitHub Projects và Sổ đăng ký rủi ro (4 rủi ro chính) | Lập kế hoạch thời gian theo lịch học phần, backlog theo MoSCoW, bảng theo dõi và sổ rủi ro `R01–R04` | Gantt + Product Backlog + GitHub Projects + Sổ rủi ro |

### 3.2. Giai đoạn `1.2` – Thiết kế dữ liệu và giao diện

| Mã | Tên gói | Mô tả | Đầu ra dự kiến |
| :---: | :--- | :--- | :--- |
| **`1.2.1`** | Thử nghiệm và chốt kiến trúc logic 5 tầng, CSDL PostgreSQL, đặc tả 6 nhóm REST API (`M01–M06`) | Kiểm chứng stack đề xuất; thiết kế mô hình dữ liệu CV, JD, kết quả đối chiếu; đặc tả 6 nhóm API | Tài liệu kiến trúc + mô hình dữ liệu + đặc tả REST API |
| **`1.2.2`** | Thiết kế luồng 5 bước và wireframe web responsive (màn hình, trạng thái tải và lỗi) | Mô tả luồng người dùng từ nhập CV đến xem tư vấn; phác thảo wireframe kèm trạng thái tải/lỗi | Sơ đồ luồng 5 bước + bộ wireframe |
| **`1.2.3`** | Biên soạn và chuẩn hóa bộ dữ liệu JD minh họa (kèm nguồn và ngày cập nhật) | Xây dựng bộ JD hợp lệ, ghi rõ nguồn và ngày thu thập/cập nhật; không thu thập trái phép (`R01`) | Bộ JD minh họa + quy tắc dữ liệu hợp lệ |
| **`1.2.4`** | Chuẩn bị bộ dữ liệu CV mẫu kiểm thử (PDF/DOCX hợp lệ ẩn danh và ca tệp lỗi/scan) | Tạo CV giả lập/ẩn danh dạng PDF/DOCX và các ca tệp lỗi, tệp scan để kiểm thử (`R03`) | Bộ CV mẫu kiểm thử ẩn danh |

### 3.3. Giai đoạn `1.3` – Triển khai MVP *(chỉ thực hiện nếu làm `D04`)*

| Mã | Tên gói | Mô tả | Đầu ra dự kiến |
| :---: | :--- | :--- | :--- |
| **`1.3.1`** | Dựng khung Backend Python/FastAPI, PostgreSQL, biến môi trường bảo mật và cấu hình local/hosting | Khởi tạo dự án backend, kết nối CSDL, đặt khóa API/DB trong `.env`, cấu hình chạy local và hosting demo khi cần | Khung backend chạy được + hướng dẫn cấu hình |
| **`1.3.2`** | Phát triển chức năng Hồ sơ và tải CV (`M01`) | Tạo hồ sơ và tải CV lên qua `POST /api/profiles`, `POST /api/cvs` | Chức năng `M01` chạy được |
| **`1.3.3`** | Phát triển chức năng Trích xuất nội dung CV (`M02`) | Trích xuất văn bản CV PDF/DOCX qua `POST /api/cvs/{id}/extract` | Chức năng `M02` chạy được |
| **`1.3.4`** | Phát triển chức năng Danh sách, tìm/lọc và chi tiết JD (`M03`) | Liệt kê, tìm/lọc và xem chi tiết JD qua `GET /api/jobs`, `GET /api/jobs/{id}` | Chức năng `M03` chạy được |
| **`1.3.5`** | Phát triển chức năng Đối chiếu CV–JD và gợi ý việc làm có minh chứng (`M04`) | Đối chiếu CV với JD, tách yêu cầu phù hợp và thiếu minh chứng qua `POST /api/matches` (`R02`) | Chức năng `M04` chạy được |
| **`1.3.6`** | Phát triển chức năng AI tư vấn có căn cứ, rate limit và xử lý lỗi API (`M05`) | Tư vấn AI bám căn cứ CV–JD qua `POST /api/advice`; giới hạn lượt gọi, xử lý lỗi/vượt hạn mức (`R02`, `R04`) | Chức năng `M05` chạy được |
| **`1.3.7`** | Phát triển chức năng Bảo vệ, kiểm soát truy cập và xóa CV (`M06`) | Chặn truy cập trái phép, xóa CV triệt để qua `DELETE /api/cvs/{id}` (`R03`) | Chức năng `M06` chạy được |
| **`1.3.8`** | Phát triển Frontend Web responsive (`React`) tích hợp khép kín luồng nghiệp vụ `M01–M06` | Dựng giao diện theo wireframe `1.2.2`, kết nối API, hiển thị căn cứ tư vấn, trạng thái tải và lỗi | Frontend chạy được, tích hợp `M01–M06` |

### 3.4. Giai đoạn `1.4` – Chức năng tùy chọn có điều kiện *(Should/Could, chỉ kích hoạt qua CR)*

| Mã | Tên gói | Mô tả | Đầu ra dự kiến |
| :---: | :--- | :--- | :--- |
| **`1.4.1`** | `[Tùy chọn – Should]` Phân tích khoảng trống kỹ năng chi tiết (`S01`) và Lộ trình học tập (`S02`) | Chỉ làm sau khi `M01–M06` hoàn tất và CR được phê duyệt | Chức năng `S01`, `S02` theo CR được duyệt |
| **`1.4.2`** | `[Tùy chọn – Should]` Gợi ý chỉnh sửa CV có duyệt (`S03`) và Theo dõi ứng tuyển/Dashboard (`S04`) | Chỉ làm khi được duyệt; người dùng tự quyết định ứng tuyển (không vi phạm `W01`) | Chức năng `S03`, `S04` theo CR được duyệt |
| **`1.4.3`** | `[Tùy chọn – Could]` Tính năng nâng cao ưu tiên thấp (`C01–C04`) | Chỉ làm khi còn nguồn lực và CR được phê duyệt; không phải cam kết | Chức năng theo mã `C` được duyệt |

### 3.5. Giai đoạn `1.5` – Kiểm thử và bàn giao

| Mã | Tên gói | Mô tả | Đầu ra dự kiến |
| :---: | :--- | :--- | :--- |
| **`1.5.1`** | Thiết kế bộ kịch bản kiểm thử (Test Cases) theo bảng nghiệm thu `M01–M06` và ca biên/lỗi | Lập ca kiểm thử từ tiêu chí nghiệm thu file `02`, gồm ca biên và ca lỗi | Bộ Test Cases |
| **`1.5.2`** | Thực thi kiểm thử, ghi nhận Pass/Fail và tổng hợp minh chứng quan sát được (`D05`) | Chạy kiểm thử, ghi kết quả Pass/Fail và minh chứng thực tế, ghi nhận lỗi | Báo cáo kiểm thử + minh chứng (`D05`) |
| **`1.5.3`** | Biên soạn tài liệu hướng dẫn sử dụng và cấu hình vận hành (`D06`) | Hướng dẫn thao tác các luồng chính và cấu hình chạy hệ thống | Tài liệu hướng dẫn (`D06`) |
| **`1.5.4`** | Rà soát đồng bộ hồ sơ, kiểm tra checklist GitHub và bàn giao kết quả học phần | Kiểm tra chéo `01`–`05`, `danhsachnhom.md`, tiêu chí `README.md`; bàn giao cho giảng viên | Bộ hồ sơ đã đồng bộ + biên bản bàn giao |

> **Nếu không làm `D04`:** các gói `1.3.x` không thực hiện; khi đó `1.5.1`–`1.5.2` chuyển thành rà soát/kiểm tra tài liệu thiết kế, và phải ghi rõ trong báo cáo.

---

## 4. Đối Chiếu Deliverable, Mã MoSCoW Và Rủi Ro Với Gói WBS

### 4.1. Đối chiếu mã MoSCoW

| Nhóm | Mã | Hạng mục | Gói WBS |
| :---: | :---: | :--- | :---: |
| **Must** | `M01` | Hồ sơ và tải CV | `1.2.1`, `1.3.2`, `1.5.1`–`1.5.2` |
| **Must** | `M02` | Trích xuất nội dung CV | `1.2.1`, `1.3.3`, `1.5.1`–`1.5.2` |
| **Must** | `M03` | Danh sách, tìm/lọc, chi tiết JD | `1.2.3`, `1.3.4`, `1.5.1`–`1.5.2` |
| **Must** | `M04` | Đối chiếu CV–JD, gợi ý việc làm có minh chứng | `1.3.5`, `1.5.1`–`1.5.2` |
| **Must** | `M05` | AI tư vấn có căn cứ | `1.3.6`, `1.5.1`–`1.5.2` |
| **Must** | `M06` | Bảo vệ, kiểm soát truy cập, xóa CV | `1.2.4`, `1.3.7`, `1.5.1`–`1.5.2` |
| **Should** | `S01`–`S02` | Phân tích khoảng trống kỹ năng chi tiết (`S01`); Lộ trình học tập (`S02`) | `1.4.1` `[Tùy chọn có điều kiện]` |
| **Should** | `S03`–`S04` | Gợi ý chỉnh sửa CV (`S03`); Theo dõi ứng tuyển và dashboard (`S04`) | `1.4.2` `[Tùy chọn có điều kiện]` |
| **Could** | `C01` | Phỏng vấn thử bằng AI | `1.4.3` `[Tùy chọn có điều kiện]` |
| **Could** | `C02` | Gợi ý thư ứng tuyển | `1.4.3` `[Tùy chọn có điều kiện]` |
| **Could** | `C03` | Thông báo việc làm | `1.4.3` `[Tùy chọn có điều kiện]` |
| **Could** | `C04` | Thống kê xu hướng tuyển dụng | `1.4.3` `[Tùy chọn có điều kiện]` |
| **Won't** | `W01`–`W04` | Tự động gửi CV; Sàn tuyển dụng hoàn chỉnh; App di động riêng; Huấn luyện LLM từ đầu | *Không có gói WBS (ngoài phạm vi)* |

> **Đã đối chiếu khớp với [02_tuyen_bo_pham_vi.md](./02_tuyen_bo_pham_vi.md):** Toàn bộ **18 mã MoSCoW** (`M01–M06`, `S01–S04`, `C01–C04`, `W01–W04`) khớp tên gọi 1-1 với tệp `02`; việc gom cặp `S01–S02` (`1.4.1`), `S03–S04` (`1.4.2`) và nhóm `C01–C04` (`1.4.3`) là cấu trúc quản lý gọn cho nhóm gói tùy chọn có điều kiện kích hoạt qua Change Request.

### 4.2. Đối chiếu deliverable

| Deliverable | Tên sản phẩm bàn giao *(khớp 1-1 tệp `02`)* | Gói WBS | Ghi chú |
| :---: | :--- | :--- | :--- |
| **`D01`** | Bộ tài liệu khởi tạo, mục tiêu & tuyên bố phạm vi | `1.1.2`, `1.1.3` | Tài liệu `01_tong_quan_va_muc_tieu.md`, `02_tuyen_bo_pham_vi.md` (baseline). |
| **`D02`** | Danh mục hồ sơ quản lý dự án | `1.1.1`, `1.1.4`–`1.1.7`, `1.5.4` | Gồm `danhsachnhom.md`, `03`–`05`, Gantt, Risk Register `R01–R04`, Product Backlog/GitHub Projects. |
| **`D03`** | Bộ dữ liệu JD minh họa | `1.2.3` *(phối hợp nền `1.2.1`, `1.2.2`, `1.2.4`)* | Kèm nguồn dữ liệu & ngày cập nhật (`R01`); `1.2.4` là bộ CV mẫu ẩn danh phục vụ kiểm thử (`R03`). |
| **`D04`** | Nguyên mẫu Web / MVP CareerPath AI | `1.3.1`–`1.3.8` | Chỉ triển khai nếu được yêu cầu trong học phần. |
| **`D05`** | Kịch bản và báo cáo kiểm thử | `1.5.1`–`1.5.2` | Test cases và minh chứng quan sát được (Pass/Fail) cho `M01–M06` và ca biên/lỗi. |
| **`D06`** | Tài liệu hướng dẫn sử dụng | `1.5.3` | Hướng dẫn thao tác người dùng và cấu hình vận hành (khi có `D04`). |

### 4.3. Đối chiếu rủi ro chính

| Rủi ro | Gói WBS xử lý |
| :---: | :--- |
| `R01` – JD lỗi thời | `1.2.3`, `1.3.4` |
| `R02` – AI thiếu căn cứ | `1.3.5`, `1.3.6`, `1.5.2` |
| `R03` – Lộ dữ liệu cá nhân | `1.2.4`, `1.3.6`, `1.3.7`, `1.5.2` |
| `R04` – Vượt chi phí API | `1.3.6`, `1.4.x`, `1.5.2` |

---

## 5. Checklist Kiểm Tra Và Đồng Bộ Trước Khi Commit

- [ ] Có tối thiểu 3 cấp; mọi gói cấp cuối (26 gói) đều có dòng trong Từ điển WBS.
- [ ] Phạm vi WBS khớp file `02`: không có gói ngoài `M01–M06` và `Should/Could` được duyệt; `W01–W04` không xuất hiện thành gói.
- [ ] Gói tùy chọn được ghi rõ (`1.3.x` nếu làm `D04`; `1.4.x` qua CR).
- [x] **Đối chiếu với Hà (`02`):** Đã khớp 18 mã MoSCoW, tên chi tiết `C01–C04` và bảng `D01–D06` (đã dọn sạch thẻ `[CẦN ĐỐI CHIẾU ...]`).
- [ ] **Đối chiếu với Linh (`01`):** Gói `1.1.2` khớp mục tiêu SMART và chỉ số.
- [ ] **Thống nhất với Nguyên (`04`):** Khóa chính thức bộ 26 mã `1.1.1`–`1.5.4` trước khi chốt RACI.
- [ ] **Thống nhất với Thái (`05`):** Mã WBS trong biểu mẫu CR và Change Log khớp file này.
- [ ] **Kiều (`PM`) rà soát cuối** trước khi chốt Scope Baseline `v1.0`.

**Commit:** `docs(nhom06-66httt1): [task01] xay dung WBS 3 cap va tu dien WBS`
