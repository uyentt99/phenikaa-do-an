# Định hướng Nghiên cứu, Đề xuất Bài toán, Thuật toán & Bộ Baseline

> **Cập nhật lần cuối:** 2026-12-08  
> **Cơ sở phân tích:** Rà soát trực tiếp toàn văn **31 bài báo lõi** trong kho `dv-hop/` (5 survey 2024–2025, 12 baseline kinh điển 2003–2022, 14 bài SOTA 2023–2026) cùng Abstract 2 bài Q1 mới nhất (`Yang 2026 — MEGA-DV-Hop`, `Afizudeen 2025 — DAPA-QCOA`).

### Trạng thái quyết định hiện tại
- ✅ **Tên đề tài gốc:** Giữ nguyên 100% (*"Nâng cao độ chính xác định vị trong mạng cảm biến không dây dựa trên cải tiến thuật toán DV-Hop kết hợp với các mô hình tối ưu hóa metaheuristic"* — không cần thủ tục xin đổi đề tài).
- ✅ **Bài toán đã chốt:** Định vị 2D trong miền có vật cản với mô hình truyền sóng bất đẳng hướng (RIM). Các thuật toán đối chứng được chạy lại trên cùng đồ thị và kịch bản E2 của dự án.
- ✅ **Quy mô thực nghiệm đã chốt:** **Option E2** (chuẩn bài báo Q1/Q2: 50 lần Monte Carlo ghép cặp, vùng $100\times 100\text{ m}$ + mở rộng $200\times 200\text{ m}$, 5 mức DOI, Full Ablation 8 tổ hợp 3-bit, CDF, Boxplot, Friedman + Holm-adjusted $p$-value, phân tích độ phức tạp $O(\cdot)$).
- ⏳ **Còn chờ chốt nốt với GVHD (TS. Nguyễn Thị Hạnh):** Phương án thuật toán (**P1 / P2 / P3**, khuyến nghị **P1**) và gói baseline 2023–2026 (**B2** hay **B3**).

---

## 1. Phân tích "Bài toán Cũ hay Mới" & Khảo sát 4 Hướng từ Kho 31 Bài Lõi

### 1.1. Ranh giới giữa bài toán Cũ (bão hòa) và bài toán Chuẩn SOTA 2024–2026

| Khía cạnh | Thiết lập CŨ (2012–2021 — đã bão hòa) | Thiết lập Chuẩn SOTA 2024–2026 (Đã chốt áp dụng) |
| :--- | :--- | :--- |
| **Môi trường mạng** | 2D hình vuông đồng đều (Isotropic), không vật cản | **2D Bất đẳng hướng (Anisotropic):** có vật cản/lỗ hổng (**C-shape, O-shape, H/S-shape**) |
| **Mô hình sóng vô tuyến** | Đĩa đơn vị lý tưởng (UDG — sóng tròn đều bán kính $R$) | **Mô hình bất đẳng hướng vô tuyến (RIM)** với độ méo sóng $\text{DOI} \in [0, 0.3]$ |
| **Xử lý Bước 1–2** | Dùng nguyên số hop ngắn nhất & toàn bộ nút neo | Tinh chỉnh hop (**MCR + ngưỡng MaxHop**) + **lọc nút neo ngoại lai** bị vòng qua vật cản |
| **Hàm mục tiêu Bước 3** | Độ khớp khoảng cách có thể tương đương ở hai vị trí gần đối xứng | Độ khớp khoảng cách và độ nhất quán kết nối, dùng hai mục tiêu hoặc gộp thành một hàm có phạt |
| **Thuật toán tối ưu** | PSO/GA cổ điển nhiều tham số cần chỉnh tay | **Metaheuristic không tham số (FHO)** hoặc **Đa mục tiêu (NSGA-II / MO-FHO)** có thu hẹp miền tìm kiếm |

Các nghiên cứu đối chứng dùng nhiều dạng miền và mô hình truyền sóng khác nhau. Dự án dùng lại cơ chế thuật toán đã mô tả trong từng nguồn và so sánh định lượng trên cùng cấu hình E2. Thiết lập nguyên gốc của từng bài được ghi riêng trong hồ sơ đối chứng.

### 1.2. Đánh giá định lượng các hướng lớn (thang 10, dựa trên toàn văn `dv-hop/`)

| Tiêu chí đánh giá | **B1 (2D Anisotropic + Đơn mục tiêu)** | **B2 (2D Đa mục tiêu)** | **B2 (3D Many-Obj)** | **B3 (ML/LSTM + DV-Hop)** | ⭐ **B1+B2 Tích hợp (2D Anisotropic Multi-Obj)** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **1. Mức độ đánh giá cao (Hội đồng / Q1–Q2)** | 8.5 | 9.0 | 9.0 | 8.0 | **9.5** |
| **2. Độ đầy đủ Baseline trong kho PDF** | 10.0 | 9.5 | 7.5 | 5.0 *(chỉ có 2 bài ML)* | **10.0** |
| **3. Độ chặt chẽ mô hình bài toán** | 9.5 | 8.5 | 8.0 | 6.5 *(dễ overfit khi $N_a$ nhỏ)* | **9.5** |
| **4. Độ đầy đủ mô hình thực nghiệm** | 10.0 | 9.5 | 7.5 | 7.0 *(cần cross-topology)* | **10.0** |
| **5. Tính khả thi & Khớp tên đề tài gốc** | 9.5 | 8.5 | 6.5 | 7.0 *(lệch trục metaheuristic)* | **9.0** |
| **Điểm trung bình** | **9.5** *(An toàn)* | **9.0** | **7.7** | **6.7** *(Không làm trục chính)* | ⭐ **9.6** *(Khuyến nghị #1)* |

---

## 2. Đề xuất 3 Phương án (Options) Mô hình & Thuật toán trên Bài toán 2D Anisotropic + RIM

### 2.1. Mô hình mạng chung (dùng thống nhất cho mọi Option)
- **Không gian triển khai:** Vùng 2D $L \times L$ ($100\text{ m} \times 100\text{ m}$ và mở rộng $200\text{ m} \times 200\text{ m}$), gồm $N_a$ nút neo và $N_u = N - N_a$ nút chưa biết.
- **Mô hình truyền sóng:** Dùng biến thể RIM theo bán kính $R_i(\theta)=R K_i(\theta)$, dựa trên truy hồi theo góc của Zhou và cộng sự. Lấy $K_i(0)=1$ và $K_i(\theta)=K_i(\theta-1)+\varepsilon_{i,\theta}\,\mathrm{DOI}$ ở các góc nguyên $1$ đến $359$, với bước lấy mẫu đều $\varepsilon_{i,\theta}\in[-1,1]$. Chấp nhận dãy khi mọi hệ số dương và $|K_i(359)-K_i(0)|\le\mathrm{DOI}$. Nội suy tuyến tính theo vòng góc. Mỗi nút dùng một dãy riêng, cố định trong mỗi lần chạy. [Zhou và cộng sự, 2006](https://doi.org/10.1145/1149283.1149287)
- **Đồ thị kết nối:** Gọi $D$ là miền cho phép đặt nút, kể cả biên. Phần ngoài $D$ chặn liên lạc trực tiếp. Chỉ giữ cạnh vô hướng $\{u,v\}$ khi $[p_u,p_v]\subseteq D$ và $d(u,v)\le\min\{R_u(\theta_{uv}),R_v(\theta_{vu})\}$. Khi $\mathrm{DOI}=0$, ngưỡng khoảng cách bằng $R$ và quy tắc vật cản vẫn áp dụng. Trên miền vuông không vật cản, trường hợp này là UDG.
- **4 topo chuẩn:** Random Uniform, C-shaped, O-shaped, H-shaped/S-shaped.

### 2.2. Ba phương án kiến trúc thuật toán để chọn lựa

#### ⭐ Option P1 (Khuyến nghị #1 — Tích hợp B1+B2): *2D Anisotropic Multi-Objective DV-Hop*
- **Tầng 1 (Bước 1 — Tinh chỉnh số hop):** Áp dụng bán kính truyền thông đa mức (**MCR** 1-hop) kết hợp ngưỡng cắt **MaxHop** (tham khảo `2025_Song`) để hạn chế đường đi vòng dài qua vật cản.
- **Tầng 2 (Bước 2 — `HopSize` có trọng số + Lọc neo + Thu hẹp miền $\Omega_u$):**
  - Lọc bỏ nút neo ngoại lai có sai lệch hình học lớn do vòng qua vật cản; tính `HopSize` có trọng số ưu tiên nút neo gần.
  - Dựng hộp bao Min–Max $B_u$ từ các nút neo đã chọn. Dùng $\Omega_u=D\cap B_u$ làm miền tìm kiếm xấp xỉ. Khi phần giao rỗng hoặc thiếu dữ liệu để dựng hộp, dùng lại miền triển khai $D$. Nếu khoảng cách bị ước lượng thấp, phần giao vẫn có thể loại vị trí thực dù khác rỗng. Cần kiểm tra tác động của việc giới hạn miền trong thực nghiệm.
- **Tầng 3 (Bước 3 — Tối ưu hóa 2 mục tiêu cục bộ + Chọn nghiệm Pareto):**
  - *Mục tiêu 1 (Độ khớp khoảng cách có trọng số):*
    $$\min f_1(x_u, y_u) = \sum_{i \in \mathcal{A}_u} \frac{1}{h_{ui}^2} \left( \sqrt{(x_u - x_i)^2 + (y_u - y_i)^2} - \hat{d}_{ui} \right)^2$$
  - *Mục tiêu 2 (Độ nhất quán topo cục bộ — Local Hop/Connectivity Consistency Loss):*
    $$\min f_2(x_u, y_u) = \sum_{i \in \mathcal{A}_u^{(1)}} \max\left(0,\, d(u, i) - R\right)^2 + \sum_{i \in \mathcal{A}_u^{(\ge 2)}} \max\left(0,\, R - d(u, i)\right)^2 + \alpha \sum_{i \in \mathcal{A}_u} \left| \left\lceil \frac{d(u, i)}{\overline{HS}_u} \right\rceil - h_{ui} \right|$$
    Hai số hạng dùng ngưỡng $R$ hiện là xấp xỉ theo UDG. Trong E2, một cặp nút có thể cách nhau dưới $R$ mà thiếu liên kết vì vật cản hoặc tầm truyền theo hướng. Cần kiểm tra hoặc hiệu chỉnh các số hạng đó theo quy tắc liên kết ở mục 2.1 và theo thông tin thực sự có sẵn cho bộ giải. Chuyên đề 2 sẽ phân tích khả năng phân biệt nghiệm gần đối xứng và chi phí của phép đánh giá cục bộ trước khi chốt hàm mục tiêu.
  - *Bộ giải Metaheuristic:* **NSGA-II cải tiến** (khởi tạo trong $\Omega_u$) hoặc **Multi-Objective Fire Hawk Optimizer (MO-FHO)** (không tham số).
  - *Ra quyết định Pareto:* Chọn 1 tọa độ cuối cùng trên mặt Pareto bằng **Knee-point / TOPSIS chuẩn hóa min-max**.
- **Chống trùng lặp với SOTA 2025–2026:** Khác hoàn toàn `Yang 2026 (MEGA-DV-Hop)` (GDOP + WLS warm-start GWO đơn mục tiêu) và `Afizudeen 2025 (DAPA-QCOA)` (bố trí neo chủ động + Q-learning Crayfish).

#### Option P2 (Khuyến nghị #2 — An toàn, gọn nhẹ): *2D Anisotropic Single-Objective Penalized DV-Hop + FHO cải tiến*
- Giữ nguyên Tầng 1 và Tầng 2 như Option P1.
- Tầng 3 gộp thành **1 hàm mục tiêu có phạt**: $\min_{(x_u,y_u)\in\Omega_u} F(x_u, y_u) = f_1(x_u, y_u) + \lambda \cdot f_2(x_u, y_u)$, giải bằng **Parameter-Free FHO cải tiến** (thêm Opposition-Based Learning + Lévy Flight, hoặc lai ghép FHO-DE).

#### Option P3 (Nâng cao 2 tầng): *2D Anisotropic Two-Stage (Binary + Continuous) Metaheuristic DV-Hop*
- **Tầng rời rạc (Bước 2):** Dùng **Binary Metaheuristic** (Binary FHO / Binary GWO cải tiến, tham khảo `2025_Niu`) chọn tập con nút neo tối ưu $s \in \{0,1\}^{N_a}$ tránh vật cản & đồng thẳng hàng.
- **Tầng liên tục (Bước 3):** Dùng **Continuous FHO / DE** tối ưu tọa độ $(x_u, y_u)$ trên tập con nút neo đã chọn.

### 2.3. Bảng so sánh nhanh 3 Option thuật toán

| Tiêu chí | ⭐ **Option P1 (Multi-Obj)** | **Option P2 (Single-Obj FHO)** | **Option P3 (2-Stage Binary+Cont)** |
| :--- | :---: | :---: | :---: |
| **Tính mới khoa học** | Rất cao (Môi trường + $f_2$ cục bộ + Pareto) | Cao (Môi trường + FHO cải tiến) | Rất cao (Môi trường + Chọn neo rời rạc) |
| **Độ khó toán học & code Python** | Trung bình (~250 dòng lõi) | Dễ (~180 dòng lõi) | Trung bình – Khá (~300 dòng lõi) |
| **Tốc độ chạy trên E2 (50 runs)** | Vừa phải | Rất nhanh | Khá lâu |
| **Tiềm năng nộp báo Q1/Q2** | ⭐⭐⭐ Rất cao | ⭐⭐ Khá | ⭐⭐⭐ Cao |

---

## 3. Đề xuất 3 Gói Baseline So sánh (Ưu tiên SOTA 2023–2026 — 100% có PDF cục bộ)

Nguyên tắc chuẩn Q1: chỉ giữ **1–2 mốc kinh điển bắt buộc** (`DV-Hop 2003` + `PSO 2018` / `NSGA-II 2019`), còn lại **~70% là thuật toán mới 2023–2026** để không bị chê cũ.

### Option B1 — Gói Chuẩn hiện đại (6 thuật toán — hợp với P2 hoặc P3)
| STT | Thuật toán | Năm & Nguồn | File PDF cục bộ (`dv-hop/`) | Vai trò đối chứng | Độ khó tái lập |
| :-: | :--- | :--- | :--- | :--- | :---: |
| 1 | **DV-Hop gốc** | 2003 (*Telecommun. Syst.*) | `02_classic_baselines/2003_Niculescu_DV-Hop-Original.pdf` | Mốc nền cơ sở (0%) | Rất dễ |
| 2 | **PSO-DV-Hop** | 2018 (*Springer*) | `02_classic_baselines/2018_Singh_PSO-Improved-DV-Hop.pdf` | Mốc bầy đàn kinh điển | Rất dễ |
| 3 | **IAGA-DV-Hop** | 2023 (*WPC*) | `03_recent_2023_2026/2023_Sun_Adaptive-GA-DV-Hop.pdf` | Tiến hóa thích nghi 2023 (có RIM) | Dễ |
| 4 | **GC-DV-Hop** | 2024 (*IEEE Access*) | `03_recent_2023_2026/2024_Wu_Geometric-Constraint-DV-Hop.pdf` | Ràng buộc hình học 2024 (C/F/L/H) | Dễ – TB |
| 5 | **MHMCR-DV-Hop** | 2025 (*IEEE TVT* Q1) | `03_recent_2023_2026/2025_Song_MHMCR-Anisotropic-DV-Hop.pdf` | SOTA mạng bất đẳng hướng 2025 | Trung bình |
| 6 | **FHO-DV-Hop** | 2025 (*MDPI Math*) | `03_recent_2023_2026/2025_Yildiz_Fire-Hawk-ParameterFree-DV-Hop.pdf` | Metaheuristic không tham số 2025 | Dễ |

### ⭐ Option B2 — Gói Chuyên sâu Đa mục tiêu + Bất đẳng hướng (7 thuật toán — khớp nhất với P1)
| STT | Thuật toán | Năm & Nguồn | File PDF cục bộ (`dv-hop/`) | Vai trò đối chứng | Độ khó tái lập |
| :-: | :--- | :--- | :--- | :--- | :---: |
| 1 | **DV-Hop gốc** | 2003 (*Telecommun. Syst.*) | `02_classic_baselines/2003_Niculescu_DV-Hop-Original.pdf` | Mốc nền cơ sở | Rất dễ |
| 2 | **PSO-DV-Hop** | 2018 (*Springer*) | `02_classic_baselines/2018_Singh_PSO-Improved-DV-Hop.pdf` | Đơn mục tiêu kinh điển | Rất dễ |
| 3 | **NSGA-II-DV-Hop** | 2019 (*MDPI Math*, 131 cit.) | `02_classic_baselines/2019_WangP_MultiObjective-NSGA2-DV-Hop.pdf` | Mốc đa mục tiêu 2D kinh điển | Trung bình |
| 4 | **IMSSA-DV-Hop** | 2023 (*MDPI Sensors*) | `03_recent_2023_2026/2023_Liu_MultiObjective-SSA-DV-Hop.pdf` | Đa mục tiêu, thử trên miền vuông và chữ C | Trung bình |
| 5 | **DEMN+HopLoss** | 2024 (*IEEE IoTJ* Q1, 43 cit.) | `03_recent_2023_2026/2024_WangP_Multinode-HopLoss-DV-Hop.pdf` | SOTA đa mục tiêu Hop Loss 2024 | TB – Khá |
| 6 | **MHMCR-DV-Hop** | 2025 (*IEEE TVT* Q1) | `03_recent_2023_2026/2025_Song_MHMCR-Anisotropic-DV-Hop.pdf` | SOTA mạng bất đẳng hướng 2025 | Trung bình |
| 7 | **FHO-DV-Hop** | 2025 (*MDPI Math*) | `03_recent_2023_2026/2025_Yildiz_Fire-Hawk-ParameterFree-DV-Hop.pdf` | Metaheuristic không tham số 2025 | Dễ |

### Option B3 — Gói Tối tân 2024–2026 (7 thuật toán — dành cho mục tiêu nộp báo Q1/Q2)
Giữ duy nhất `DV-Hop (2003)` + **6 thuật toán toàn bộ từ 2024–2026**:
1. `DV-Hop` (`Niculescu 2003`) — Mốc nền 0%.
2. `GC-DV-Hop` (`Wu 2024`, *IEEE Access*) — Ràng buộc hình học 2024.
3. `DEMN+HopLoss` (`Wang 2024`, *IEEE IoTJ* Q1) — Đa mục tiêu Hop Loss 2024.
4. `MHMCR-DV-Hop` (`Song 2025`, *IEEE TVT* Q1) — Bất đẳng hướng 2025.
5. `FHO-DV-Hop` (`Yıldız 2025`, *MDPI Math*) — Metaheuristic không tham số 2025.
6. `BGWO-DV-Hop` (`Niu 2025`, *MDPI Future Internet*) — Chọn nút neo theo topo 2025.
7. `QGJO-DV-Hop` (`Khan 2026`, *Nature Scientific Reports*) — hướng tối ưu bầy đàn lượng tử cho định vị nút yếu.

---

## 4. Quy mô Thực nghiệm Chuẩn (Đã chốt ✅ Option E2)

- **Vùng triển khai:** $100\text{ m} \times 100\text{ m}$ (chuẩn) **+ mở rộng $200\text{ m} \times 200\text{ m}$** (kiểm tra Scalability với $N$ lên đến 300 nút).
- **4 topo mạng:** Random Uniform, C-shaped, O-shaped, H-shaped (hoặc S-shaped). Khi khảo sát hình học, giữ cùng mức DOI giữa các dạng miền. Khi khảo sát DOI, giữ nguyên miền, vị trí các nút và tập nút neo. Trong từng lần chạy, dùng chung đồ thị ở bán kính danh định $R$. Thuật toán có nhiều mức bán kính dựng đồ thị ở từng mức từ cùng miền và dãy hệ số RIM.
- **Ma trận 6 kịch bản khảo sát (cố định cùng `random seed` qua 50 lần Monte Carlo ghép cặp):**
  1. Thay đổi tỷ lệ nút neo $Ar \in \{10\%, 15\%, 20\%, 25\%, 30\%\}$.
  2. Thay đổi mật độ/số nút $N \in \{100, 150, 200, 250, 300\}$.
  3. Thay đổi bán kính truyền thông $R \in \{20, 25, 30, 35, 40\}\text{ m}$.
  4. So sánh trên cả 4 topo bất đẳng hướng (Random, C, O, H/S).
  5. Khảo sát độ bền vững dưới nhiễu RIM với **5 mức $\text{DOI} \in \{0.0, 0.05, 0.1, 0.2, 0.3\}$**.
  6. **Full Ablation Study (8 tổ hợp 3-bit):** bật/tắt độc lập từng tầng (Tầng 1 MCR/MaxHop, Tầng 2 Lọc neo/Min-Max, Tầng 3 Đa mục tiêu/FHO) để định lượng đóng góp từng thành phần (theo chuẩn `Yang 2026`).
- **Bộ chỉ số & Kiểm định thống kê đầy đủ:**
  - `NLE` (`%` theo $R$), `RMSE` (m), `Std`, `IQR` (**Boxplot**), **Node-error CDF**, `Coverage`, `Runtime`, đường cong hội tụ, phân tích độ phức tạp lý thuyết $O(\cdot)$. Các chỉ số sai số theo nút dùng tập nút định vị thành công và đi kèm độ phủ trên toàn bộ tập nút chưa biết. Thời gian chạy đo chi phí xử lý. Nếu đánh giá hiệu quả năng lượng, cần xác định mô hình tiêu thụ và chỉ số riêng.
  - **Kiểm định thống kê:** **Wilcoxon signed-rank test** ghép cặp + **Friedman test kèm Holm-adjusted $p$-value** ($p < 0.05$).

---

## 5. Gợi ý Combo chốt nhanh với Option E2 & Ánh xạ sang 3 Chuyên đề

| Combo đi kèm **E2** | Cấu hình | Phù hợp với mục tiêu |
| :--- | :--- | :--- |
| ⭐ **Combo A (Cân bằng nhất)** | **P1 + B2 + E2** | Luận văn ThS xuất sắc + rất mạnh về dòng Đa mục tiêu & Bất đẳng hướng |
| ⭐ **Combo B (Mới nhất 2024–2026)** | **P1 + B3 + E2** | Tối ưu nhất nếu đặt mục tiêu gửi bài tạp chí quốc tế Q1/Q2 song song |
| **Combo C (Gọn, chạy nhanh nhất)** | **P2 + B1 + E2** | Đơn mục tiêu FHO cải tiến, chạy 50 Monte Carlo rất nhanh |

### Ánh xạ sang 3 Chuyên đề & Luận văn Thạc sĩ
| Sản phẩm | Nội dung tương ứng | Đóng góp vào Luận văn cuối |
| :--- | :--- | :--- |
| **Chuyên đề 1** *(~25–30 tr., không mô phỏng)* | Tổng quan WSNs, định vị Range-based/Range-free, mô hình **2D Anisotropic + RIM**, toán học DV-Hop & nguồn sai số (kèm ví dụ tính tay + sơ đồ hình học), **Taxonomy các hướng cải tiến DV-Hop (2003–2026)**, và **chuẩn chỉ số/kịch bản đánh giá** | **Chương 1 (1.1 – 1.3)** & **Chương 2 (chuẩn đánh giá)** |
| **Chuyên đề 2** | Cơ sở toán học Metaheuristic, mô hình hóa hàm mục tiêu đơn/đa mục tiêu cho DV-Hop, mổ xẻ & so sánh sâu các SOTA 2018–2026; chốt khoảng trống nghiên cứu | **Chương 1 (1.3 – 1.4)** & **Chương 2 (2.1 – 2.2)** |
| **Chuyên đề 3** | Thiết kế chi tiết mô hình đề xuất (P1/P2/P3), cài đặt mô phỏng Python (`src/`), thực nghiệm chuẩn E2 (Full Ablation + Friedman/Wilcoxon) | **Chương 2 (2.3 – 2.4)** & **Chương 3** |
| **Luận văn Thạc sĩ** | Tổng hợp hoàn chỉnh 50–70 trang chuẩn khối KT-KHUD ĐH Phenikaa, biên tập chống trùng lặp ≤ 20% | Sản phẩm tốt nghiệp |
