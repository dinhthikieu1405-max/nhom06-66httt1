# Danh Sách Nhóm Và Phân Công Nhiệm Vụ

## 1. Thông Tin Chung

- **Tên nhóm:** `nhom06-66httt1`
- **Tên lớp học phần:** CSE392-QLDACNTT
- **Tên đề tài / dự án:** Careerpath AI - trợ lý nghề nghiệp thông minh
- **Giảng viên hướng dẫn:** Đỗ Oanh Cường

---

## 2. Danh Sách Thành Viên

| STT | Họ và Tên | Mã Sinh Viên | Lớp Sinh Hoạt | Vai Trò Trong Dự Án | Nhiệm Vụ Phân Công (Task 01) | Tỷ Lệ Đóng Góp (%) | Email |
| :-: | :--- | :-: | :-: | :--- | :--- | :-: | :--- |
| 1 | Đinh Thị Kiều | 2451160801 | 66HTTT1 | Nhóm trưởng (PM) | Quản lý GitHub, cập nhật `danhsachnhom.md`, điều phối và rà soát tổng thể | 100% | 2451160801@e.tlu.edu.vn |
| 2 | Nguyễn Phương Linh | 2451160805 | 66HTTT1 | Thành viên (BA) | Biên soạn `01_tong_quan_va_muc_tieu.md` (Tổng quan, mục tiêu SMART, Stakeholders) | 100% | 2451160805@e.tlu.edu.vn |
| 3 | Nguyễn Thị Hồng Hà | 2451165388 | 66HTTT1 | Thành viên (BA/QA) | Biên soạn `02_tuyen_bo_pham_vi.md` (Deliverables, tiêu chí nghiệm thu, In/Out-of-Scope) | 100% | 2451165388@e.tlu.edu.vn |
| 4 | Hoàng Ngọc Tú | 2451160842 | 66HTTT1 | Thành viên (Dev/BA) | Biên soạn `03_wbs_phan_ra_cong_viec.md` (Sơ đồ cây WBS 3 cấp và Từ điển WBS) | 100% | 2451160842@e.tlu.edu.vn |
| 5 | Nguyễn Nho Nguyên | 2251172442 | 66HTTT1 | Thành viên (Dev/QA) | Biên soạn `04_raci_va_kiem_soat_pham_vi.md` (Ma trận RACI và quy trình Change Request) | 100% | 2251172442@e.tlu.edu.vn |
| 6 | Trương Quốc Thái | 2151163723 | 66HTTT1 | Thành viên (QA) | Kiểm soát thay đổi phạm vi, tổng hợp tài liệu NCKH gốc và kiểm thử chất lượng hồ sơ | 100% | 2151163723@e.tlu.edu.vn |
---

## 3. Cấu Trúc Thư Mục Và Danh Mục Bàn Giao (Deliverables)

Toàn bộ hồ sơ quản lý dự án và mã nguồn (nếu có) phải được đặt trong thư mục nhóm theo cấu trúc khuyến nghị:

```text
<ten-nhom>-<ten-lop>/
├── danhsachnhom.md              # Tệp tin thông tin nhóm này
├── README.md                    # (Tùy chọn) Tổng quan dự án và hướng dẫn xem tài liệu/chạy demo
├── docs/                        # Hồ sơ quản lý dự án và báo cáo đồ án
│   ├── 01_project_charter/      # Tôn chỉ dự án, tuyên bố phạm vi
│   ├── 02_ke_hoach/             # WBS, biểu đồ Gantt (.mpp/.xlsx), kế hoạch chi phí và nhân lực
│   ├── 03_giam_sat_rui_ro/      # Sổ đăng ký rủi ro, biên bản họp, báo cáo tiến độ
│   └── baocao_doan.pdf          # Báo cáo tổng kết đồ án
└── src/                         # (Nếu có) Mã nguồn sản phẩm / prototype minh họa
    ├── backend/
    ├── frontend/
    └── database/
```

---

## 4. Hướng Dẫn Mở Tài Liệu Và Thực Thi Mã Nguồn (Nếu Có)

### 4.1. Công cụ và môi trường yêu cầu
- Công cụ quản lý dự án & soạn thảo: Git, GitHub, Visual Studio Code (Markdown), Draw.io, Excel.
- Hệ điều hành: Windows 10/11.
- Nền tảng thực thi (dự kiến cho giai đoạn phát triển prototype): Node.js >= 18.x, Python >= 3.10.
- Cơ sở dữ liệu (nếu có mã nguồn): PostgreSQL 15, MySQL 8.0, MongoDB 6.0

### 4.2. Các bước cài đặt và khởi chạy
1. Bước 1: Clone kho lưu trữ Fork của nhóm về máy cục bộ và chuyển sang nhánh làm việc nhom06-66httt1.
2. Mở thư mục nhom06-66httt1/projects/01-nckh/01-pham-vi-du-an/ bằng Visual Studio Code hoặc xem trực tiếp trên giao diện GitHub.
3. Bước 3: Kiểm tra các tệp Markdown theo thứ tự từ 01 đến 04 để theo dõi đầy đủ hồ sơ xác định phạm vi dự án.
