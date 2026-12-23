# 03 – BIỂU ĐỒ GANTT VÀ TỐI ƯU TIẾN ĐỘ (TASK 04 – CAREERPATH AI)

- **Nhóm / Lớp:** Nhóm 6 (`nhom06-66httt1`) – Lớp `66HTTT1` (`CSE392`)
- **Đề tài:** CareerPath AI – Trợ lý nghề nghiệp thông minh (STT 57)
- **Phạm vi chuẩn:** **26 gói WBS (`1.1.1`–`1.5.4`)** + **5 HT (`HT-01`–`HT-05`)** = **`417.67h`**
- **Năng lực định mức (Task 03):** **`90.00h/người`** (tổng **`540.00h` / `12` tuần** = `10.0h thô/w × 0.75 = 7.50h hữu dụng/w`)
- **Trần tuần vận hành (có giảm tải thi):** Tuần thường `<= 7.50 h/w`; **`4` tuần thi (`W5–W6`, `W11–W12`) `<= 5.50 h/w`** (tổng quỹ vận hành **`492.00h`**)
- **Baseline đề xuất:** **`84` ngày (`12` tuần: `2026-10-05` → `2026-12-28`)**, hoàn tất đủ `26` WBS + `5` HT tại **Ngày `82` (`2026-12-26`)**, dư **`2` ngày đệm**

---

## 1. Bảng tải nguồn lực 12 tuần (`W1–W12`, `0/72` ô vượt trần tuần)

- **Tổng tải phân bổ theo thành viên:** Khớp 100% với bảng Utilization % sau cân bằng tại [03_danh_gia_va_can_bang_nguon_luc.md](../03-uoc-luong-nguon-luc/03_danh_gia_va_can_bang_nguon_luc.md) Mục 4.2 (`0` người `> 100%`, Max–Min = **`18.83% <= 20%`** trên trần `90.00h/người`).

| Tuần (Bắt đầu) | Trần (`h/w`) | Kiều | Linh | Hà | Tú | Nguyên | Thái |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `W1` (`05/10`) | `7.50` | `7.50` | `7.50` | `7.50` | `0.00` | `7.50` | `7.50` |
| `W2` (`12/10`) | `7.50` | `7.50` | `7.50` | `7.50` | `5.46` | `7.50` | `7.50` |
| `W3` (`19/10`) | `7.50` | `7.50` | `7.50` | `7.50` | `7.50` | `7.50` | `7.50` |
| `W4` (`26/10`) | `7.50` | `7.50` | `7.50` | `7.50` | `6.54` | `7.50` | `7.50` |
| `W5` (`02/11` *Thi GK*) | **`5.50`** | `5.50` | `5.50` | `5.50` | `5.50` | `5.50` | `5.50` |
| `W6` (`09/11` *Thi GK*) | **`5.50`** | `5.50` | `5.50` | `5.50` | `5.50` | `5.50` | `5.50` |
| `W7` (`16/11`) | `7.50` | `2.24` | `1.88` | `7.50` | `7.50` | `7.50` | `7.50` |
| `W8` (`23/11`) | `7.50` | `7.50` | `7.50` | `7.50` | `7.50` | `7.50` | `7.50` |
| `W9` (`30/11`) | `7.50` | `5.05` | `5.03` | `7.50` | `7.50` | `7.50` | `7.50` |
| `W10` (`07/12`) | `7.50` | `1.07` | `1.07` | `3.48` | `7.50` | `7.50` | `7.50` |
| `W11` (`14/12` *Thi CK*) | **`5.50`** | `4.88` | `4.88` | `4.62` | `2.03` | `3.18` | `5.50` |
| `W12` (`21/12` *Thi CK*) | **`5.50`** | `3.38` | `3.38` | `0.00` | `0.00` | `0.00` | `2.98` |
| **Tổng `E` (`h`)** | **`90.00` định mức** | **`65.13`** | **`64.74`** | **`71.60`** | **`62.53`** | **`74.18`** | **`79.48`** |
| **Utilization / `90.00h`** | **`77.35%` TB** | **`72.36%`** | **`71.93%`** | **`79.56%`** | **`69.48%`** | **`82.43%`** | **`88.31%`** |

*(Ghi chú làm tròn: Kiều `65.13h` là giá trị làm tròn từ tổng thực chưa làm tròn; cộng các ô hiển thị 2 chữ số của Kiều là `65.12h`, nên tổng 6 cột hiển thị = `417.65h` so với `417.67h` gốc PERT, sai số làm tròn `±0.01h/cột`; `Max – Min = 88.31% - 69.48% = 18.83% <= 20%`.)*

### 1.1. Tối ưu tiến độ (`Fast Tracking` + `Crashing` `Pair Work`) & Ràng buộc kiểm soát
- **Hiệu quả song song hóa:** CPM thuần `FS` đơn lẻ vượt xa `12` tuần; nhờ tận dụng **cụm song song (`SS`/`FF` trong `1.1`, `1.2`, `1.3.3–1.3.6`, `1.4.2–1.4.3`, `1.5.3`)** kết hợp **`Pair Work` (`15.00 h/w`)**, `T_CPM` giảm còn **`63` ngày** và lịch san tải RCPSP có giảm tải `4` tuần thi (`5.50 h/w`) hoàn tất toàn bộ `26` WBS + `5` HT tại **Ngày `82` (`26/12/2026`)**.
- **Rào chắn quản trị rủi ro:** Kết quả Monte Carlo (`N = 2.000`, `seed = 42`) cho thấy xác suất đúng hạn `<= 84` ngày là **`47.8%`** nếu có giảm tải thi (`5.50 h/w`) và **`99.1%`** nếu giữ đều `7.50 h/w` (`90.00h/người`). Do đó, nhóm **ưu tiên khóa `1.4.x` (`50.00h`) qua CR** ngay khi có dấu hiệu trễ ở cuối Sprint 4 (`W8`), để bảo toàn tuyệt đối luồng MVP `M01–M06`.
- **Quy ước ngày (`Exclusive End`):** `Target Date = Start Date + D` (khớp `EF = ES + D`), nhất quán giữa CPM, Gantt và GitHub Project `#10`.

---

## 2. Biểu đồ Gantt (`Mermaid`) và Bảng lịch san tải 26 gói WBS (`84` ngày)

### 2.1. Biểu đồ Mermaid Gantt (`26` gói WBS khớp 100% lịch san tải RCPSP `12` tuần)

```mermaid
gantt
  title Lich san tai RCPSP 12 tuan (84 ngay) - CareerPath AI (90h/nguoi)
  dateFormat YYYY-MM-DD
  axisFormat %d/%m
  section M1 - Khoi tao & Pham vi (1.1.1-1.1.7)
  1.1.1 Thiet lap kho GitHub & quy chuan :crit, w111, 2026-10-05, 4d
  1.1.2 Boi canh, muc tieu SMART         :crit, w112, 2026-10-09, 5d
  1.1.3 Tuyen bo pham vi, MoSCoW         :crit, w113, 2026-10-11, 5d
  1.1.4 WBS 3 cap & tu dien WBS          :crit, w114, 2026-10-13, 5d
  1.1.5 RACI & kiem soat pham vi         :w115, 2026-10-14, 5d
  1.1.6 Quy trinh kiem soat thay doi CR  :w116, 2026-10-15, 18d
  1.1.7 Gantt, Backlog, Project & rui ro :w117, 2026-10-15, 18d
  section M2 - Thiet ke & Du lieu (1.2.1-1.2.4)
  1.2.1 Kien truc 5 tang, DB & REST API  :crit, w121, 2026-10-18, 7d
  1.2.2 Luong 5 buoc & wireframe         :w122, 2026-10-16, 8d
  1.2.3 Chuan hoa bo 70 JD minh hoa      :w123, 2026-10-23, 8d
  1.2.4 Bo du lieu CV mau kiem thu       :w124, 2026-10-19, 10d
  section M3 - Trien khai MVP (1.3.1-1.3.8)
  1.3.1 Backend FastAPI, DB & ha tang    :crit, w131, 2026-10-22, 8d
  1.3.2 [M01] Ho so va tai CV            :w132, 2026-10-30, 14d
  1.3.3 [M02] Trich xuat noi dung CV     :crit, w133, 2026-10-30, 9d
  1.3.4 [M03] Tim/loc & chi tiet JD      :crit, w134, 2026-10-31, 12d
  1.3.5 [M04] Doi chieu CV-JD            :crit, w135, 2026-11-07, 15d
  1.3.6 [M05] AI tu van co can cu        :crit, w136, 2026-11-21, 11d
  1.3.7 [M06] Bao ve & xoa CV            :w137, 2026-12-01, 16d
  1.3.8 Frontend React M01-M06           :w138, 2026-11-17, 17d
  section M4 - Tuy chon CR (1.4.1-1.4.3)
  1.4.1 [Should] S01-S02 (qua CR)        :crit, w141, 2026-12-02, 9d
  1.4.2 [Should] S03-S04 (qua CR)        :w142, 2026-11-22, 13d
  1.4.3 [Could] C01-C04 (qua CR)         :w143, 2026-11-22, 13d
  section M5 - Kiem thu & Ban giao (1.5.1-1.5.4)
  1.5.1 Thiet ke 48 test cases           :w151, 2026-10-28, 21d
  1.5.2 Thuc thi kiem thu (D05)          :crit, w152, 2026-12-11, 9d
  1.5.3 Huong dan su dung (D06)          :w153, 2026-12-13, 7d
  1.5.4 Ra soat ho so & ban giao         :crit, w154, 2026-12-20, 6d
  section Moc Baseline 12 tuan
  Hoan tat N82 & Dem 2 ngay (N84)        :milestone, end12, 2026-12-28, 0d
```

### 2.2. Bảng Start Date / Target Date thực tế sau san tải (`26` gói WBS)

| Mã WBS | Issue # | Milestone | Phụ trách (`Pair Work` – `E` thực phân bổ) | `Start Date` *(Offset)* | `Target Date` *(Offset)* | Span (ngày) |
| :---: | :---: | :---: | :--- | :---: | :---: | :---: |
| `1.1.1` | `#7` | `M1` | Kiều (`4.00h`) | `2026-10-05` *(N0)* | `2026-10-09` *(N4)* | `4` |
| `1.1.2` | `#8` | `M1` | Linh (`5.00h`) | `2026-10-09` *(N4)* | `2026-10-14` *(N9)* | `5` |
| `1.1.3` | `#9` | `M1` | Hà (`4.93h`), Linh (`2.07h`) | `2026-10-11` *(N6)* | `2026-10-16` *(N11)* | `5` |
| `1.1.4` | `#3` | `M1` | Tú (`4.39h`), Linh (`1.61h`) | `2026-10-13` *(N8)* | `2026-10-18` *(N13)* | `5` |
| `1.1.5` | `#10` | `M1` | Nguyên (`4.66h`), Linh (`1.34h`) | `2026-10-14` *(N9)* | `2026-10-19` *(N14)* | `5` |
| `1.1.6` | `#11` | `M1` | Thái (`4.29h`), Linh (`1.71h`) | `2026-10-15` *(N10)* | `2026-11-02` *(N28)* | `18` |
| `1.1.7` | `#12` | `M1` | Kiều (`10.33h`), phối hợp Thái | `2026-10-15` *(N10)* | `2026-11-02` *(N28)* | `18` |
| `1.2.1` | `#6` | `M2` | Tú (`7.17h`), Kiều (`7.17h`) | `2026-10-18` *(N13)* | `2026-10-25` *(N20)* | `7` |
| `1.2.2` | `#5` | `M2` | Hà (`8.43h`), Linh (`5.91h`) | `2026-10-16` *(N11)* | `2026-10-24` *(N19)* | `8` |
| `1.2.3` | `#13` | `M2` | Hà (`7.17h`), Linh (`7.17h`) | `2026-10-23` *(N18)* | `2026-10-31` *(N26)* | `8` |
| `1.2.4` | `#14` | `M2` | Thái (`10.33h`), phối hợp Hà | `2026-10-19` *(N14)* | `2026-10-29` *(N24)* | `10` |
| `1.3.1` | `#15` | `M3` | Nguyên (`7.61h`), Tú (`4.73h`) | `2026-10-22` *(N17)* | `2026-10-30` *(N25)* | `8` |
| `1.3.2` | `#16` | `M3` | Thái (`11.33h`), phối hợp Tú | `2026-10-30` *(N25)* | `2026-11-13` *(N39)* | `14` |
| `1.3.3` | `#17` | `M3` | Tú (`7.50h`), Nguyên (`7.50h`) | `2026-10-30` *(N25)* | `2026-11-08` *(N34)* | `9` |
| `1.3.4` | `#18` | `M3` | Hà (`9.88h`), Nguyên (`3.45h`) | `2026-10-31` *(N26)* | `2026-11-12` *(N38)* | `12` |
| `1.3.5` | `#19` | `M3` | Tú (`12.39h`), Nguyên (`8.94h`) | `2026-11-07` *(N33)* | `2026-11-22` *(N48)* | `15` |
| `1.3.6` | `#20` | `M3` | Tú (`10.67h`), Nguyên (`10.67h`) | `2026-11-21` *(N47)* | `2026-12-02` *(N58)* | `11` |
| `1.3.7` | `#21` | `M3` | Nguyên (`6.07h`), Tú (`5.27h`) | `2026-12-01` *(N57)* | `2026-12-17` *(N73)* | `16` |
| `1.3.8` | `#4` | `M3` | Thái (`15.67h`), Hà (`15.67h`) | `2026-11-17` *(N43)* | `2026-12-04` *(N60)* | `17` |
| `1.4.1` | `#22` | `M4` | Nguyên (`9.62h`), Tú (`6.71h`) | `2026-12-02` *(N58)* | `2026-12-11` *(N67)* | `9` |
| `1.4.2` | `#23` | `M4` | Linh (`13.60h`), Thái (`2.73h`) | `2026-11-22` *(N48)* | `2026-12-05` *(N61)* | `13` |
| `1.4.3` | `#24` | `M4` | Kiều (`13.63h`), Tú (`3.71h`) | `2026-11-22` *(N48)* | `2026-12-05` *(N61)* | `13` |
| `1.5.1` | `#25` | `M5` | Thái (`5.96h`), Hà (`5.37h`) | `2026-10-28` *(N23)* | `2026-11-18` *(N44)* | `21` |
| `1.5.2` | `#26` | `M5` | Hà (`7.83h`), Thái (`7.83h`) | `2026-12-11` *(N67)* | `2026-12-20` *(N76)* | `9` |
| `1.5.3` | `#2` | `M5` | Linh (`5.17h`), Kiều (`5.17h`) | `2026-12-13` *(N69)* | `2026-12-20` *(N76)* | `7` |
| `1.5.4` | `#27` | `M5` | Kiều (`4.17h`), Linh (`4.17h`) | `2026-12-20` *(N76)* | `2026-12-26` *(N82)* | `6` |

---

## 3. Kế hoạch đồng bộ GitHub Issues & Project `#10` *(Khớp 100% cờ `critical-path` với File 02 CPM)*

> **Quy tắc ánh xạ:** Đồng bộ đúng **26 Issues `#2`–`#27`**; giữ **Issue `#1` (`[S01]`)** ngoài danh sách 26 gói WBS. Chưa cập nhật trực tiếp lên GitHub khi chưa có phê duyệt của Nhóm trưởng; ảnh `images/roadmap_baseline.png` cần được PM kiểm tra/chụp lại sau khi cập nhật lịch `12` tuần mới lên Project `#10`.

| Issue `#` | Mã WBS | `Estimate` (h) | `Assignee` sau cân bằng | `Start Date` | `Target Date` | Nhãn `critical-path` *(khớp `TF = 0` File 02)* | Trạng thái |
| :---: | :---: | :---: | :--- | :---: | :---: | :---: | :--- |
| **`#7`** | `1.1.1` | `4.00` | `@dinhthikieu1405-max` | `2026-10-05` | `2026-10-09` | `[x]` Có `[ ]` Không | Chờ PM cập nhật Project `#10` |
| **`#8`** | `1.1.2` | `5.00` | `@phuonglinn` | `2026-10-09` | `2026-10-14` | `[x]` Có `[ ]` Không | Chờ PM cập nhật Project `#10` |
| **`#9`** | `1.1.3` | `7.00` | `@hanguyen58`, `@phuonglinn` | `2026-10-11` | `2026-10-16` | `[x]` Có `[ ]` Không | Chờ PM cập nhật Project `#10` |
| **`#3`** | `1.1.4` | `6.00` | `@Ralph6726`, `@phuonglinn` | `2026-10-13` | `2026-10-18` | `[x]` Có `[ ]` Không | Chờ PM cập nhật Project `#10` |
| **`#10`** | `1.1.5` | `6.00` | `@nho-nguyen11`, `@phuonglinn` | `2026-10-14` | `2026-10-19` | `[ ]` Có `[x]` Không | Chờ PM cập nhật Project `#10` |
| **`#11`** | `1.1.6` | `6.00` | `@truongquocthai-tlu`, `@phuonglinn` | `2026-10-15` | `2026-11-02` | `[ ]` Có `[x]` Không | Chờ PM cập nhật Project `#10` |
| **`#12`** | `1.1.7` | `10.33` | `@dinhthikieu1405-max`, `@truongquocthai-tlu` | `2026-10-15` | `2026-11-02` | `[ ]` Có `[x]` Không | Chờ PM cập nhật Project `#10` |
| **`#6`** | `1.2.1` | `14.33` | `@Ralph6726`, `@dinhthikieu1405-max` | `2026-10-18` | `2026-10-25` | `[x]` Có `[ ]` Không | Chờ PM cập nhật Project `#10` |
| **`#5`** | `1.2.2` | `14.33` | `@phuonglinn`, `@hanguyen58` | `2026-10-16` | `2026-10-24` | `[ ]` Có `[x]` Không | Chờ PM cập nhật Project `#10` |
| **`#13`** | `1.2.3` | `14.33` | `@hanguyen58`, `@phuonglinn` | `2026-10-23` | `2026-10-31` | `[ ]` Có `[x]` Không | Chờ PM cập nhật Project `#10` |
| **`#14`** | `1.2.4` | `10.33` | `@hanguyen58`, `@truongquocthai-tlu` | `2026-10-19` | `2026-10-29` | `[ ]` Có `[x]` Không | Chờ PM cập nhật Project `#10` |
| **`#15`** | `1.3.1` | `12.33` | `@Ralph6726`, `@nho-nguyen11` | `2026-10-22` | `2026-10-30` | `[x]` Có `[ ]` Không | Chờ PM cập nhật Project `#10` |
| **`#16`** | `1.3.2` | `11.33` | `@truongquocthai-tlu`, `@Ralph6726` | `2026-10-30` | `2026-11-13` | `[ ]` Có `[x]` Không | Chờ PM cập nhật Project `#10` |
| **`#17`** | `1.3.3` | `15.00` | `@Ralph6726`, `@nho-nguyen11` | `2026-10-30` | `2026-11-08` | `[x]` Có `[ ]` Không | Chờ PM cập nhật Project `#10` |
| **`#18`** | `1.3.4` | `13.33` | `@nho-nguyen11`, `@hanguyen58` | `2026-10-31` | `2026-11-12` | `[x]` Có `[ ]` Không | Chờ PM cập nhật Project `#10` |
| **`#19`** | `1.3.5` | `21.33` | `@Ralph6726`, `@nho-nguyen11` | `2026-11-07` | `2026-11-22` | `[x]` Có `[ ]` Không | Chờ PM cập nhật Project `#10` |
| **`#20`** | `1.3.6` | `21.33` | `@Ralph6726`, `@nho-nguyen11` | `2026-11-21` | `2026-12-02` | `[x]` Có `[ ]` Không | Chờ PM cập nhật Project `#10` |
| **`#21`** | `1.3.7` | `11.33` | `@nho-nguyen11`, `@Ralph6726` | `2026-12-01` | `2026-12-17` | `[ ]` Có `[x]` Không | Chờ PM cập nhật Project `#10` |
| **`#4`** | `1.3.8` | `31.33` | `@truongquocthai-tlu`, `@hanguyen58` | `2026-11-17` | `2026-12-04` | `[ ]` Có `[x]` Không | Chờ PM cập nhật Project `#10` |
| **`#22`** | `1.4.1` | `16.33` | `@nho-nguyen11`, `@Ralph6726` | `2026-12-02` | `2026-12-11` | `[x]` Có `[ ]` Không | Chờ PM cập nhật Project `#10` |
| **`#23`** | `1.4.2` | `16.33` | `@truongquocthai-tlu`, `@phuonglinn` | `2026-11-22` | `2026-12-05` | `[ ]` Có `[x]` Không | Chờ PM cập nhật Project `#10` |
| **`#24`** | `1.4.3` | `17.33` | `@Ralph6726`, `@dinhthikieu1405-max` | `2026-11-22` | `2026-12-05` | `[ ]` Có `[x]` Không | Chờ PM cập nhật Project `#10` |
| **`#25`** | `1.5.1` | `11.33` | `@hanguyen58`, `@truongquocthai-tlu` | `2026-10-28` | `2026-11-18` | `[ ]` Có `[x]` Không | Chờ PM cập nhật Project `#10` |
| **`#26`** | `1.5.2` | `15.67` | `@hanguyen58`, `@truongquocthai-tlu` | `2026-12-11` | `2026-12-20` | `[x]` Có `[ ]` Không | Chờ PM cập nhật Project `#10` |
| **`#2`** | `1.5.3` | `10.33` | `@phuonglinn`, `@dinhthikieu1405-max` | `2026-12-13` | `2026-12-20` | `[ ]` Có `[x]` Không | Chờ PM cập nhật Project `#10` |
| **`#27`** | `1.5.4` | `8.33` | `@dinhthikieu1405-max`, `@phuonglinn` | `2026-12-20` | `2026-12-26` | `[x]` Có `[ ]` Không | Chờ PM cập nhật Project `#10` |

> **Kiểm tra chéo cờ `critical-path` (`TF = 0`):** Đúng **13/26 gói `Có`** (`1.1.1`, `1.1.2`, `1.1.3`, `1.1.4`, `1.2.1`, `1.3.1`, `1.3.3`, `1.3.4`, `1.3.5`, `1.3.6`, `1.4.1`, `1.5.2`, `1.5.4`) và **13/26 gói `Không`** — khớp **100%** với bảng CPM Mục 1.2 tại [02_mang_cong_viec_va_duong_gang_cpm.md](./02_mang_cong_viec_va_duong_gang_cpm.md).

> **Ảnh minh họa GitHub Projects `#10` Roadmap View (`@dinhthikieu1405-max` chụp lại sau khi đồng bộ 12 tuần):**  
> `![Roadmap Baseline 12 tuần trên GitHub Projects #10](./images/roadmap_baseline.png)`

> **Xác nhận (`@truongquocthai-tlu`):** `[ ]` Chờ rà soát lại bản `12` tuần (`84` ngày), bảng tải `W1–W12`, Monte Carlo RCPSP (`2.000` lần lặp) và bảng ánh xạ 26 Issues (`#2`–`#27`) | Commit tham chiếu vòng trước: `5a1e41e`
