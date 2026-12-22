# 02 – MẠNG CÔNG VIỆC VÀ ĐƯỜNG GĂNG CPM (TASK 04 – CAREERPATH AI)

- **Nhóm / Lớp:** Nhóm 6 (`nhom06-66httt1`) – Lớp `66HTTT1` (`CSE392`)
- **Đề tài:** CareerPath AI – Trợ lý nghề nghiệp thông minh (STT 57)
- **Nhánh làm bài:** `nhom06-66httt1`
- **Tổng thời lượng mạng (`T_dự án`):** **`163` ngày lịch** *(tính theo quan hệ PDM & giãn thời lượng tuần thi ở tệp 01)*
- **Tổng thời lượng cộng dồn Đường găng (`D_CP`):** **`172` ngày lịch** *(do `1.5.3` có quan hệ `SS +2d` chồng lấn `9` ngày với `1.5.1`)*
- **Độ lệch chuẩn Đường găng (`σ_CP`):** **`8.75` ngày lịch**

---

## 1. Công thức bắt buộc và quy ước tính toán (Mục 2 phiếu TH4)

| Chỉ số / Bước | Công thức chuẩn | Đơn vị / Ghi chú |
| :--- | :--- | :--- |
| **Thời lượng theo tuần** | $D_{\text{tuần}} = E_{\text{gói}} / \sum(\text{Giờ khả dụng/tuần của các TV trực tiếp làm gói})$ | tuần lịch |
| **Thời lượng theo ngày** | $D = \lceil D_{\text{tuần}} \times 7 \rceil$ (làm tròn lên số nguyên ngày lịch) | ngày lịch |
| **Duyệt xuôi (Forward)** | $ES_{\text{đầu}} = 0$ ; $EF_i = ES_i + D_i$ ; $ES_j = \max(EF_i + \text{Lag}_{ij})$ *(với `FS`)* | ngày lịch |
| **Tổng thời lượng dự án** | $T_{\text{dự án}} = \max_i(EF_i)$ | ngày lịch |
| **Duyệt ngược (Backward)** | $LF_{\text{cuối}} = T_{\text{dự án}}$ ; $LS_i = LF_i - D_i$ ; $LF_i = \min(LS_j - \text{Lag}_{ij})$ *(với `FS`)* | ngày lịch |
| **Total Float (`TF`)** | $TF_i = LS_i - ES_i = LF_i - EF_i$ | ngày (`TF >= 0`) |
| **Free Float (`FF`)** | $FF_i = \min_{j \in \text{Succ}(i)}(ES_j - \text{Lag}_{ij}) - EF_i$ *(tương ứng độ dư tới nút kế tiếp)* | ngày (`0 <= FF <= TF`) |
| **Đường găng (`CP`)** | Chuỗi liên tục từ đầu đến cuối dự án gồm các gói có `TF = 0` | quyết định hạn chót |
| **Độ lệch chuẩn Đường găng** | $\sigma_{CP} = \sqrt{\sum_{i \in CP} \sigma_{D,i}^2}$ — chỉ cộng các gói thuộc `CP` | ngày lịch |
| **Chỉ số chuẩn hóa `Z`** | $Z = \frac{T_{\text{mục tiêu}} - D_{CP}}{\sigma_{CP}}$ *(hoặc đối chiếu theo $T_{\text{dự án}}$)* | tra bảng phân phối chuẩn |

> **Quy ước thống nhất:** Sử dụng thống nhất đơn vị **NGÀY LỊCH**, mốc khởi đầu tại **Ngày 0** (`05/10/2026`). Giữ 2 chữ số thập phân cho $E$, $\sigma_D$, $\sigma_{CP}$ và $Z$.

### 1.1. Bảng tra nhanh Z-score và ngưỡng ra quyết định (Bảng 2.1)

| Giá trị `Z` | Xác suất $P(X \le T_{\text{mục tiêu}})$ | Mức đánh giá | Hành động bắt buộc của nhóm |
| :---: | :---: | :--- | :--- |
| `Z < 0.00` | `< 50.0%` | **Không khả thi** | Bắt buộc nén tiến độ (`Fast Tracking` / `Crashing`) trước khi chốt Baseline |
| `Z = 0.00` | `50.0%` | **Rủi ro trễ cao** | Không được cam kết hạn chót khi chưa có đệm hoặc phương án nén lịch |
| `Z = +1.00` | `84.13%` | **Mức cơ bản** | Chấp nhận tối thiểu; cần theo dõi sát các gói găng có $\sigma$ lớn |
| `Z = +1.645` | `95.00%` | **Ngưỡng khuyến nghị** | Mức tin cậy đạt chuẩn cho đồ án NCKH; giữ nguyên làm Schedule Baseline |
| `Z = +2.00` | `97.72%` | **Rất an toàn** | Dư đệm cao; kiểm tra lại xem ước lượng có đang bị thổi phồng hay không |

---

## 2. Tính toán CPM: Duyệt xuôi, Duyệt ngược và Float (Bước 3)

### 2.1. Ví dụ mẫu tính CPM trên mạng 5 gói (`A–E`, Bước 3.1)

Quan hệ mẫu: `A` (`4d`, khởi đầu); `B` (`6d`, sau `A`); `C` (`3d`, sau `A`); `D` (`2d`, sau `C`); `E` (`3d`, sau `B` và `D`).

| Gói | Tiền nhiệm | `D` (ngày) | `ES` | `EF` | `LS` | `LF` | `TF` | `FF` | Găng? |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `A` | — | `4` | `0` | `4` | `0` | `4` | **`0`** | `0` | **Có** |
| `B` | `A` | `6` | `4` | `10` | `4` | `10` | **`0`** | `0` | **Có** |
| `C` | `A` | `3` | `4` | `7` | `5` | `8` | `1` | `0` | Không |
| `D` | `C` | `2` | `7` | `9` | `8` | `10` | `1` | `1` | Không |
| `E` | `B, D` | `3` | `10` | `13` | `10` | `13` | **`0`** | `0` | **Có** |

> **Nhận xét mẫu:** Đường găng là `A → B → E` (`13` ngày). Gói `C` có `TF = 1` nhưng `FF = 0`: nếu `C` trễ `1` ngày thì `D` bị đẩy muộn `1` ngày, nhưng tổng dự án vẫn giữ `13` ngày.

### 2.2. Bảng tính CPM đầy đủ 100% gói WBS Cấp 3 của nhóm (Bước 3.2)

- **Lưu ý quan hệ phi `FS`:** `1.2.2` (`SS +2d` từ `1.1.4`), `1.3.6` (`SS +1d` từ `1.2.2` và `1.2.5`), `1.5.2` (`FF 0d` với `1.5.1`), `1.5.3` (`SS +2d` từ `1.5.1`).

| Mã WBS | Issue # | `D` (ngày) | Tiền nhiệm | `ES` | `EF` | `LS` | `LF` | `TF` | `FF` | Găng (`TF=0`)? |
| :--- | :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `1.1.1` | `#1` | `8` | — | `0` | `8` | `0` | `8` | **`0`** | `0` | **Có** |
| `1.1.2` | `#2` | `11` | `1.1.1` | `8` | `19` | `16` | `27` | `8` | `8` | Không |
| `1.1.3` | `#3` | `8` | `1.1.1` | `8` | `16` | `9` | `17` | `1` | `1` | Không |
| `1.1.4` | `#4` | `9` | `1.1.1` | `8` | `17` | `8` | `17` | **`0`** | `0` | **Có** |
| `1.1.5` | `#5` | `10` | `1.1.3`, `1.1.4` | `17` | `27` | `17` | `27` | **`0`** | `0` | **Có** |
| `1.2.1` | `#6` | `19` | `1.1.2`, `1.1.5` | `27` | `46` | `27` | `46` | **`0`** | `0` | **Có** |
| `1.2.2` | `#7` | `18` | `1.1.4` *(`SS +2d`)* | `10` | `28` | `88` | `106` | `78` | `52` | Không |
| `1.2.3` | `#8` | `16` | `1.2.1` | `46` | `62` | `46` | `62` | **`0`** | `0` | **Có** |
| `1.2.4` | `#9` | `19` | `1.1.5` | `27` | `46` | `51` | `70` | `24` | `16` | Không |
| `1.2.5` | `#10` | `13` | `1.2.1`, `1.2.3` | `62` | `75` | `62` | `75` | **`0`** | `0` | **Có** |
| `1.3.1` | `#11` | `9` | `1.2.4`, `1.2.5` | `75` | `84` | `75` | `84` | **`0`** | `0` | **Có** |
| `1.3.2` | `#12` | `15` | `1.2.3`, `1.2.5` | `75` | `90` | `78` | `93` | `3` | `0` | Không |
| `1.3.3` | `#13` | `14` | `1.2.3`, `1.2.4` | `62` | `76` | `70` | `84` | `8` | `8` | Không |
| `1.3.4` | `#14` | `9` | `1.3.1`, `1.3.3` | `84` | `93` | `84` | `93` | **`0`** | `0` | **Có** |
| `1.3.5` | `#15` | `9` | `1.3.2`, `1.3.4` | `93` | `102` | `93` | `102` | **`0`** | `0` | **Có** |
| `1.3.6` | `#16` | `10` | `1.2.2`, `1.2.5` *(`SS +1d`)* | `63` | `73` | `89` | `99` | `26` | `0` | Không |
| `1.3.7` | `#17` | `14` | `1.3.2`, `1.3.6` | `90` | `104` | `99` | `113` | `9` | `0` | Không |
| `1.3.8` | `#18` | `11` | `1.3.5` | `102` | `113` | `102` | `113` | **`0`** | `0` | **Có** |
| `1.3.9` | `#19` | `13` | `1.3.7`, `1.3.8` | `113` | `126` | `113` | `126` | **`0`** | `0` | **Có** |
| `1.4.1` | `#20` | `14` | `1.3.5` | `102` | `116` | `112` | `126` | `10` | `10` | Không |
| `1.4.2` | `#21` | `13` | `1.3.7` | `104` | `117` | `113` | `126` | `9` | `9` | Không |
| `1.4.3` | `#22` | `12` | `1.3.4` | `93` | `105` | `114` | `126` | `21` | `21` | Không |
| `1.4.4` | `#23` | `12` | `1.3.6` | `73` | `85` | `114` | `126` | `41` | `41` | Không |
| `1.5.1` | `#24` | `11` | `1.3.9`, `1.4.1`, `1.4.2`, `1.4.3`, `1.4.4` | `126` | `137` | `126` | `137` | **`0`** | `0` | **Có** |
| `1.5.2` | `#25` | `17` | `1.5.1` *(`FF 0d`)* | `120` | `137` | `130` | `147` | `10` | `10` | Không |
| `1.5.3` | `#26` | `19` | `1.5.1` *(`SS +2d`)* | `128` | `147` | `128` | `147` | **`0`** | `0` | **Có** |
| `1.5.4` | `#27` | `16` | `1.5.2`, `1.5.3` | `147` | `163` | `147` | `163` | **`0`** | `0` | **Có** |

### 2.3. Quy tắc tự kiểm tra số học CPM (Bước 3.3)

- [x] $EF_i = ES_i + D_i$ và $LS_i = LF_i - D_i$ đúng 100% ở tất cả các gói công việc (`27/27`).
- [x] $TF_i = LS_i - ES_i = LF_i - EF_i \ge 0$ ở tất cả các gói.
- [x] $0 \le FF_i \le TF_i$ ở mọi gói (tuyệt đối không có dòng nào $FF > TF$; các gói `1.3.2`, `1.3.6`, `1.3.7` có `FF = 0` nhưng `TF > 0`).
- [x] $T_{\text{dự án}} = \max(EF_i) = 163$ ngày khớp đúng tổng thời lượng `CP1` (`172` ngày) trừ đi `9` ngày chồng lấn `SS +2d` tại cặp `1.5.1 → 1.5.3`.

> **Điểm kiểm tra Bước 3:** Tại các nút hội tụ (`1.2.1`, `1.3.4`, `1.3.5`, `1.3.9`, `1.5.1`, `1.5.4`) đều đã lấy `MAX(EF_i + Lag)` khi duyệt xuôi; tại các nút phân nhánh (`1.1.1`, `1.2.3`, `1.2.5`, `1.3.5`, `1.5.1`) đều đã lấy `MIN(LS_j - Lag)` khi duyệt ngược.

---

## 3. Sơ đồ mạng PDM (Mermaid) và chốt Đường găng (Bước 4)

### 3.1. Sơ đồ mạng `Mermaid flowchart LR` (Bước 4.1)

```mermaid
flowchart LR
  W111["1.1.1 (8d)<br/>ES:0 EF:8 | TF:0"]:::crit --> W112["1.1.2 (11d)<br/>ES:8 EF:19 | TF:8"]
  W111 --> W113["1.1.3 (8d)<br/>ES:8 EF:16 | TF:1"]
  W111 --> W114["1.1.4 (9d)<br/>ES:8 EF:17 | TF:0"]:::crit
  W113 --> W115["1.1.5 (10d)<br/>ES:17 EF:27 | TF:0"]:::crit
  W114 --> W115
  W114 -. "SS+2d" .-> W122["1.2.2 (18d)<br/>ES:10 EF:28 | TF:78"]
  W112 --> W121["1.2.1 (19d)<br/>ES:27 EF:46 | TF:0"]:::crit
  W115 --> W121
  W115 --> W124["1.2.4 (19d)<br/>ES:27 EF:46 | TF:24"]
  W121 --> W123["1.2.3 (16d)<br/>ES:46 EF:62 | TF:0"]:::crit
  W121 --> W125["1.2.5 (13d)<br/>ES:62 EF:75 | TF:0"]:::crit
  W123 --> W125
  W124 --> W131["1.3.1 (9d)<br/>ES:75 EF:84 | TF:0"]:::crit
  W125 --> W131
  W125 --> W132["1.3.2 (15d)<br/>ES:75 EF:90 | TF:3"]
  W124 --> W133["1.3.3 (14d)<br/>ES:62 EF:76 | TF:8"]
  W122 -. "SS+1d" .-> W136["1.3.6 (10d)<br/>ES:63 EF:73 | TF:26"]
  W131 --> W134["1.3.4 (9d)<br/>ES:84 EF:93 | TF:0"]:::crit
  W133 --> W134
  W132 --> W135["1.3.5 (9d)<br/>ES:93 EF:102 | TF:0"]:::crit
  W134 --> W135
  W132 --> W137["1.3.7 (14d)<br/>ES:90 EF:104 | TF:9"]
  W136 --> W137
  W135 --> W138["1.3.8 (11d)<br/>ES:102 EF:113 | TF:0"]:::crit
  W137 --> W139["1.3.9 (13d)<br/>ES:113 EF:126 | TF:0"]:::crit
  W138 --> W139
  W135 --> W141["1.4.1 (14d)<br/>ES:102 EF:116 | TF:10"]
  W137 --> W142["1.4.2 (13d)<br/>ES:104 EF:117 | TF:9"]
  W134 --> W143["1.4.3 (12d)<br/>ES:93 EF:105 | TF:21"]
  W136 --> W144["1.4.4 (12d)<br/>ES:73 EF:85 | TF:41"]
  W139 --> W151["1.5.1 (11d)<br/>ES:126 EF:137 | TF:0"]:::crit
  W141 --> W151
  W142 --> W151
  W143 --> W151
  W144 --> W151
  W151 -. "FF" .-> W152["1.5.2 (17d)<br/>ES:120 EF:137 | TF:10"]
  W151 -. "SS+2d" .-> W153["1.5.3 (19d)<br/>ES:128 EF:147 | TF:0"]:::crit
  W152 --> W154["1.5.4 (16d)<br/>ES:147 EF:163 | TF:0"]:::crit
  W153 --> W154
  classDef crit fill:#FEF2F2,stroke:#B91C1C,stroke-width:2.5px,color:#991B1B;
```

### 3.2. Bảng tổng hợp Đường găng và các nhánh cận găng (`Near-Critical`, Bước 4.2)

| Loại nhánh | Chuỗi mã WBS liên tiếp | Tổng thời lượng (ngày) | `TF` nhỏ nhất | Nhận xét mức rủi ro tiến độ |
| :--- | :--- | :---: | :---: | :--- |
| **Đường găng 1 (`CP1`)** | `1.1.1 → 1.1.4 → 1.1.5 → 1.2.1 → 1.2.3 → 1.2.5 → 1.3.1 → 1.3.4 → 1.3.5 → 1.3.8 → 1.3.9 → 1.5.1 → 1.5.3 → 1.5.4` | **`172` ngày** *(mạng `163` ngày do `SS +2d`)* | **`0`** | Không được phép trễ dù `1` ngày; mọi chậm trễ sẽ đẩy trực tiếp `EF` của `1.5.4` |
| **Đường găng 2** | *(Không có)* | — | — | Dự án chỉ có `1` đường găng duy nhất trước nén |
| **Nhánh cận găng 1** | `1.1.1 → 1.1.3 → 1.1.5` | `26` ngày | **`1` ngày** | Rất nhạy: chỉ cần `1.1.3` trễ `> 1` ngày sẽ trở thành đường găng song song với `1.1.4` |
| **Nhánh cận găng 2** | `1.2.5 → 1.3.2 → 1.3.5` | `37` ngày | **`3` ngày** | Dễ biến thành đường găng mới nếu nén `1.3.1/1.3.4` hoặc `1.3.2` (`FastAPI core`) trễ `> 3` ngày |
| **Nhánh cận găng 3** | `1.1.1 → 1.1.2 → 1.2.1` và `1.2.3 → 1.3.3 → 1.3.4` | `38–39` ngày | **`8` ngày** | Có đệm vừa phải (`TF = 8`), cần giữ tiến độ thiết lập Repo (`1.1.2`) & kho JD (`1.3.3`) |

> **Xác nhận (`@nho-nguyen11`):** `[x]` Đã rà soát sơ đồ Mermaid `flowchart LR` (Mục 3.1), bảng Đường găng & nhánh cận găng `TF=3`, `TF=8` (Mục 3.2) và Phụ lục B | Commit `[task04]`: `02_mang_cong_viec_va_duong_gang_cpm.md` | Ngày: `22/12/2026`

---

## 4. Kết hợp PERT + CPM: Tính xác suất hoàn thành (`Z-score`, Bước 5)

### 4.1. Phiếu quy đổi độ lệch chuẩn thời lượng trên Đường găng `CP1` (Bước 5.1)

Công thức quy đổi: $\sigma_{D,i} = \left(\frac{\sigma_{E,i}}{\text{Quỹ giờ khả dụng/tuần}}\right) \times 7$.

| Mã WBS *(thuộc `CP1`)* | `E` (h) | `σ_E` (h) | Quỹ giờ/tuần (`h/w`) | `D_i` (ngày) | `σ_{D,i}` (ngày) | Phương sai `σ²_{D,i}` (ngày²) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `1.1.1` | `8.00` | `0.67` | `7.13` | `8` | `0.66` | `0.44` |
| `1.1.4` | `9.00` | `1.00` | `7.13` | `9` | `0.98` | `0.96` |
| `1.1.5` | `9.33` | `1.17` | `7.13` | `10` | `1.15` | `1.32` |
| `1.2.1` | `12.00` | `2.17` | `4.50` | `19` | `3.38` | `11.42` |
| `1.2.3` | `10.00` | `2.00` | `4.50` | `16` | `3.11` | `9.67` |
| `1.2.5` | `7.83` | `1.67` | `4.50` | `13` | `2.60` | `6.76` |
| `1.3.1` | `16.50` | `2.67` | `14.25` | `9` | `1.31` | `1.72` |
| `1.3.4` | `18.00` | `4.00` | `14.25` | `9` | `1.96` | `3.84` |
| `1.3.5` | `17.50` | `4.00` | `14.25` | `9` | `1.96` | `3.84` |
| `1.3.8` | `10.50` | `2.50` | `7.13` | `11` | `2.45` | `6.00` |
| `1.3.9` | `12.33` | `2.33` | `7.13` | `13` | `2.29` | `5.24` |
| `1.5.1` | `13.50` | `3.00` | `9.00` | `11` | `2.33` | `5.43` |
| `1.5.3` | `12.00` | `2.33` | `4.50` | `19` | **`3.62`** | **`13.10`** |
| `1.5.4` | `9.67` | `1.67` | `4.50` | `16` | `2.60` | `6.76` |
| **Tổng trên `CP1` (`14` gói)** | — | — | — | **`D_CP = 172`** | — | **`Σ σ²_{D,i} = 76.50`** |

### 4.2. Phiếu tính `Z-score` và kết luận khả thi tiến độ (Bước 5.2)

| Thông số thống kê | Biểu thức thay số của nhóm | Kết quả |
| :--- | :--- | :---: |
| **Tổng thời lượng Đường găng (`D_CP`)** | $\sum_{i \in CP1} D_i$ *(tổng độ dài tuần tự các gói găng; mạng `T_dự án = 163` ngày)* | **`172` ngày** |
| **Tổng phương sai trên Đường găng** | $\sum_{i \in CP1} \sigma_{D,i}^2$ *(chỉ cộng 14 gói trên `CP1`)* | **`76.50` ngày²** |
| **Độ lệch chuẩn Đường găng (`σ_CP`)** | $\sqrt{76.50}$ | **`8.75` ngày** |
| **Hạn chót mục tiêu học phần (`T_mục tiêu`)** | Số ngày lịch từ `05/10/2026` đến `27/12/2026` (`12 tuần`) | **`84` ngày** |
| **Chỉ số chuẩn hóa `Z` (so với `T_mục tiêu = 84d`)** | $Z = \frac{84 - 172}{8.75}$ *(nếu tính theo `T_dự án = 163d`: $Z = \frac{84 - 163}{8.75} = -9.03$)* | **`-10.06`** |
| **Xác suất hoàn thành đúng hạn $P(X \le 84)$** | Tra bảng phân phối chuẩn chuẩn hóa | **`< 0.01%`** |
| **Ngưỡng tham chiếu theo Bảng tra 2.1 (trên `D_CP = 172d`)** | `Z = 0.00` (`172.00d`: `50.0%`) \| `Z = +1.00` (`180.75d`: `84.13%`) \| `Z = +1.645` (`186.39d`: `95.00%`) \| `Z = +2.00` (`189.50d`: `97.72%`) | Cần nén mạnh từ `163d` về khung `84d` |
| **Kết luận hành động** | `[ ]` Đạt chuẩn ($P \ge 85\%$) \| **`[x]` Cần nén tiến độ ở Bước 6** | **Bắt buộc nén** |

> **Điểm kiểm tra Bước 5:** Chỉ cộng phương sai $\sigma_{D,i}^2$ của **14 gói nằm trên Đường găng `CP1`** (`Σ σ²_{D,i} = 76.50`), tuyệt đối không cộng phương sai của 13 gói ngoài đường găng.

> **Xác nhận (`@Ralph6726`):** `[ ]` Đã kiểm tra bảng quy đổi `σ_E → σ_D` trên `CP1` (Mục 4.1) và tính `Z-score` đối chiếu Bảng tra 2.1 (Mục 4.2) | Commit `[task04]`: `______` | Ngày: `__/__/2026`

---

## Phụ lục B — Bảng xử lý tình huống và sự cố thường gặp

| Tình huống / Lỗi phát sinh | Cách xử lý bắt buộc của Nhóm 6 |
| :--- | :--- |
| **Mạng PDM bị vòng lặp hoặc có gói mồ côi** | Rà soát lại trình tự kỹ thuật ở tệp `01`; tách gói bị gộp chéo và nối đủ `Predecessor` / `Successor` từ `1.1.1` tới `1.5.4` trước khi tính CPM. |
| **Tính ra `FF > TF` hoặc `TF < 0`** | Kiểm tra lại công thức `MAX(EF_i + Lag)` khi duyệt xuôi, `MIN(LS_j - Lag)` khi duyệt ngược và dấu `Lead/Lag` (`SS +2d`, `SS +1d`, `FF 0d`); tuyệt đối không giữ kết quả âm hoặc `FF > TF`. |
| **`D_CP > T_mục tiêu` hoặc $P(X \le T) < 85\%$** | Áp dụng `Fast Tracking` (song song hóa `1.2.x`–`1.3.x`, viết báo cáo song song test) hoặc `Crashing` (`Pair Work` hỗ trợ gói găng) ở Bước 6; không tự ý giảm ảo Effort `E` đã chốt ở TH3. |
| **Crashing làm `Utilization` thành viên `> 100%`** | Chuyển nguồn lực hỗ trợ từ thành viên dư tải (`< 60%`) hoặc chuyển sang `Fast Tracking`; giữ tải sau cân bằng `<= 100%` theo Task 03. |
| **Sơ đồ Mermaid không hiển thị trên GitHub** | Kiểm tra ký tự đặc biệt (dấu ngoặc kép, dấu hai chấm) trong tên nút; đặt nhãn nút trong dấu ngoặc kép `"..."` và đóng đúng thẻ ```` ``` ```` của khối `mermaid`. |
| **Không thấy cột `Start Date` / `Target Date` trên GitHub Project `#10`** | Vào Project `#10` → `+ Add field` → tạo trường kiểu `Date` tên `Start Date` và `Target Date`, sau đó bật hiển thị trên `Roadmap View`. |
| **`git push` bị rejected** | Chạy `git pull --rebase origin nhom06-66httt1`, xử lý conflict (nếu có) rồi `git push origin nhom06-66httt1`; nghiêm cấm `git push --force`. |

```

### 3.2. Bảng tổng hợp Đường găng và các nhánh cận găng (`Near-Critical`, Bước 4.2)

| Loại nhánh | Chuỗi mã WBS liên tiếp | Tổng thời lượng (ngày) | `TF` nhỏ nhất | Nhận xét mức rủi ro tiến độ |
| :--- | :--- | :---: | :---: | :--- |
| **Đường găng 1 (`CP1`)** | `1.1.1 → 1.1.4 → 1.1.5 → 1.2.1 → 1.2.3 → 1.2.5 → 1.3.1 → 1.3.4 → 1.3.5 → 1.3.8 → 1.3.9 → 1.5.1 → 1.5.3 → 1.5.4` | **`172` ngày** *(mạng `163` ngày do `SS +2d`)* | **`0`** | Không được phép trễ dù `1` ngày; mọi chậm trễ sẽ đẩy trực tiếp `EF` của `1.5.4` |
| **Đường găng 2** | *(Không có)* | — | — | Dự án chỉ có `1` đường găng duy nhất trước nén |
| **Nhánh cận găng 1** | `1.1.1 → 1.1.3 → 1.1.5` | `26` ngày | **`1` ngày** | Rất nhạy: chỉ cần `1.1.3` trễ `> 1` ngày sẽ trở thành đường găng song song với `1.1.4` |
| **Nhánh cận găng 2** | `1.2.5 → 1.3.2 → 1.3.5` | `37` ngày | **`3` ngày** | Dễ biến thành đường găng mới nếu nén `1.3.1/1.3.4` hoặc `1.3.2` (`FastAPI core`) trễ `> 3` ngày |
| **Nhánh cận găng 3** | `1.1.1 → 1.1.2 → 1.2.1` và `1.2.3 → 1.3.3 → 1.3.4` | `38–39` ngày | **`8` ngày** | Có đệm vừa phải (`TF = 8`), cần giữ tiến độ thiết lập Repo (`1.1.2`) & kho JD (`1.3.3`) |

> **Xác nhận (`@nho-nguyen11`):** `[x]` Đã rà soát sơ đồ Mermaid `flowchart LR` (Mục 3.1), bảng Đường găng & nhánh cận găng `TF=3`, `TF=8` (Mục 3.2) và Phụ lục B | Commit `[task04]`: `02_mang_cong_viec_va_duong_gang_cpm.md` | Ngày: `22/12/2026`

---

## 4. Kết hợp PERT + CPM: Tính xác suất hoàn thành (`Z-score`, Bước 5)

### 4.1. Phiếu quy đổi độ lệch chuẩn thời lượng trên Đường găng `CP1` (Bước 5.1)

Công thức quy đổi: $\sigma_{D,i} = \left(\frac{\sigma_{E,i}}{\text{Quỹ giờ khả dụng/tuần}}\right) \times 7$.

| Mã WBS *(thuộc `CP1`)* | `E` (h) | `σ_E` (h) | Quỹ giờ/tuần (`h/w`) | `D_i` (ngày) | `σ_{D,i}` (ngày) | Phương sai `σ²_{D,i}` (ngày²) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `1.1.1` | `8.00` | `0.67` | `7.13` | `8` | `0.66` | `0.44` |
| `1.1.4` | `9.00` | `1.00` | `7.13` | `9` | `0.98` | `0.96` |
| `1.1.5` | `9.33` | `1.17` | `7.13` | `10` | `1.15` | `1.32` |
| `1.2.1` | `12.00` | `2.17` | `4.50` | `19` | `3.38` | `11.42` |
| `1.2.3` | `10.00` | `2.00` | `4.50` | `16` | `3.11` | `9.67` |
| `1.2.5` | `7.83` | `1.67` | `4.50` | `13` | `2.60` | `6.76` |
| `1.3.1` | `16.50` | `2.67` | `14.25` | `9` | `1.31` | `1.72` |
| `1.3.4` | `18.00` | `4.00` | `14.25` | `9` | `1.96` | `3.84` |
| `1.3.5` | `17.50` | `4.00` | `14.25` | `9` | `1.96` | `3.84` |
| `1.3.8` | `10.50` | `2.50` | `7.13` | `11` | `2.45` | `6.00` |
| `1.3.9` | `12.33` | `2.33` | `7.13` | `13` | `2.29` | `5.24` |
| `1.5.1` | `13.50` | `3.00` | `9.00` | `11` | `2.33` | `5.43` |
| `1.5.3` | `12.00` | `2.33` | `4.50` | `19` | **`3.62`** | **`13.10`** |
| `1.5.4` | `9.67` | `1.67` | `4.50` | `16` | `2.60` | `6.76` |
| **Tổng trên `CP1` (`14` gói)** | — | — | — | **`D_CP = 172`** | — | **`Σ σ²_{D,i} = 76.50`** |

### 4.2. Phiếu tính `Z-score` và kết luận khả thi tiến độ (Bước 5.2)

| Thông số thống kê | Biểu thức thay số của nhóm | Kết quả |
| :--- | :--- | :---: |
| **Tổng thời lượng Đường găng (`D_CP`)** | $\sum_{i \in CP1} D_i$ *(tổng độ dài tuần tự các gói găng; mạng `T_dự án = 163` ngày)* | **`172` ngày** |
| **Tổng phương sai trên Đường găng** | $\sum_{i \in CP1} \sigma_{D,i}^2$ *(chỉ cộng 14 gói trên `CP1`)* | **`76.50` ngày²** |
| **Độ lệch chuẩn Đường găng (`σ_CP`)** | $\sqrt{76.50}$ | **`8.75` ngày** |
| **Hạn chót mục tiêu học phần (`T_mục tiêu`)** | Số ngày lịch từ `05/10/2026` đến `27/12/2026` (`12 tuần`) | **`84` ngày** |
| **Chỉ số chuẩn hóa `Z` (so với `T_mục tiêu = 84d`)** | $Z = \frac{84 - 172}{8.75}$ *(nếu tính theo `T_dự án = 163d`: $Z = \frac{84 - 163}{8.75} = -9.03$)* | **`-10.06`** |
| **Xác suất hoàn thành đúng hạn $P(X \le 84)$** | Tra bảng phân phối chuẩn chuẩn hóa | **`< 0.01%`** |
| **Ngưỡng tham chiếu theo Bảng tra 2.1 (trên `D_CP = 172d`)** | `Z = 0.00` (`172.00d`: `50.0%`) \| `Z = +1.00` (`180.75d`: `84.13%`) \| `Z = +1.645` (`186.39d`: `95.00%`) \| `Z = +2.00` (`189.50d`: `97.72%`) | Cần nén mạnh từ `163d` về khung `84d` |
| **Kết luận hành động** | `[ ]` Đạt chuẩn ($P \ge 85\%$) \| **`[x]` Cần nén tiến độ ở Bước 6** | **Bắt buộc nén** |

> **Điểm kiểm tra Bước 5:** Chỉ cộng phương sai $\sigma_{D,i}^2$ của **14 gói nằm trên Đường găng `CP1`** (`Σ σ²_{D,i} = 76.50`), tuyệt đối không cộng phương sai của 13 gói ngoài đường găng.

> **Xác nhận (`@Ralph6726`):** `[ ]` Đã kiểm tra bảng quy đổi `σ_E → σ_D` trên `CP1` (Mục 4.1) và tính `Z-score` đối chiếu Bảng tra 2.1 (Mục 4.2) | Commit `[task04]`: `______` | Ngày: `__/__/2026`

---

## Phụ lục B — Bảng xử lý tình huống và sự cố thường gặp

| Tình huống / Lỗi phát sinh | Cách xử lý bắt buộc của Nhóm 6 |
| :--- | :--- |
| **Mạng PDM bị vòng lặp hoặc có gói mồ côi** | Rà soát lại trình tự kỹ thuật ở tệp `01`; tách gói bị gộp chéo và nối đủ `Predecessor` / `Successor` từ `1.1.1` tới `1.5.4` trước khi tính CPM. |
| **Tính ra `FF > TF` hoặc `TF < 0`** | Kiểm tra lại công thức `MAX(EF_i + Lag)` khi duyệt xuôi, `MIN(LS_j - Lag)` khi duyệt ngược và dấu `Lead/Lag` (`SS +2d`, `SS +1d`, `FF 0d`); tuyệt đối không giữ kết quả âm hoặc `FF > TF`. |
| **`D_CP > T_mục tiêu` hoặc $P(X \le T) < 85\%$** | Áp dụng `Fast Tracking` (song song hóa `1.2.x`–`1.3.x`, viết báo cáo song song test) hoặc `Crashing` (`Pair Work` hỗ trợ gói găng) ở Bước 6; không tự ý giảm ảo Effort `E` đã chốt ở TH3. |
| **Crashing làm `Utilization` thành viên `> 100%`** | Chuyển nguồn lực hỗ trợ từ thành viên dư tải (`< 60%`) hoặc chuyển sang `Fast Tracking`; giữ tải sau cân bằng `<= 100%` theo Task 03. |
| **Sơ đồ Mermaid không hiển thị trên GitHub** | Kiểm tra ký tự đặc biệt (dấu ngoặc kép, dấu hai chấm) trong tên nút; đặt nhãn nút trong dấu ngoặc kép `"..."` và đóng đúng thẻ ```` ``` ```` của khối `mermaid`. |
| **Không thấy cột `Start Date` / `Target Date` trên GitHub Project `#10`** | Vào Project `#10` → `+ Add field` → tạo trường kiểu `Date` tên `Start Date` và `Target Date`, sau đó bật hiển thị trên `Roadmap View`. |
| **`git push` bị rejected** | Chạy `git pull --rebase origin nhom06-66httt1`, xử lý conflict (nếu có) rồi `git push origin nhom06-66httt1`; nghiêm cấm `git push --force`. |