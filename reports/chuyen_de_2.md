# CHUYÊN ĐỀ NGHIÊN CỨU 2

> **Trạng thái:** ⏳ Chưa bắt đầu (đã cập nhật khung sườn đồng bộ kho SOTA 2018–2026 & bài toán 2D Anisotropic + RIM)  
> **Cập nhật lần cuối:** 2026-12-08  
> **Độ dài mục tiêu:** **25–30 trang** phần nội dung chính *(chưa tính bìa, mục lục, danh mục bảng/hình và TLTK)*  
> **Mẫu bìa gốc:** `Template/Mẫu Bìa Chuyên đề.docx`  
> **Quy cách & chống đạo văn:** Xem `docs/tao_bao_cao.md` (≤ 20% trùng lặp, trích dẫn IEEE)

---

## Thông tin bìa (dự kiến)

- **Cơ sở đào tạo:** Đại học Phenikaa — Khoa/Viện: *(điền tên Khoa/Trường CNTT)*
- **Tên chuyên đề (dự kiến):** *Nghiên cứu các thuật toán tối ưu hóa metaheuristic đơn mục tiêu và đa mục tiêu ứng dụng cải tiến định vị DV-Hop trong mạng cảm biến không dây bất đẳng hướng* *(cần chốt chính thức với GVHD)*
- **Chuyên ngành:** Khoa học máy tính — Mã số: `8480101`
- **Học viên:** Trần Thị Uyên — Mã số HV: *(cần điền)*
- **Giảng viên hướng dẫn:** TS. Nguyễn Thị Hạnh

---

## Khung nội dung chi tiết (dự kiến 25–30 trang nội dung chính)

> **Lưu ý phân tách với Chuyên đề 1:** Không lặp lại dài dòng tổng quan WSNs hay 3 bước DV-Hop gốc (chỉ tóm tắt ngắn gọn 0,5–1 trang bằng diễn đạt mới); tập trung **chiều sâu toán học** về Metaheuristic, mô hình hóa bài toán tối ưu và mổ xẻ các công trình SOTA 2018–2026.

### 1. Mở đầu *(1–2 trang)*
- Đặt vấn đề: hạn chế của phép bình phương tối thiểu (Least Squares) ở Bước 3 DV-Hop trước bài toán phi tuyến, đa cực trị và hiện tượng *flip ambiguity* trên mạng **2D Anisotropic + RIM**.
- Mục tiêu, phạm vi và cấu trúc trình bày của Chuyên đề 2.

### 2. Cơ sở lý thuyết về tối ưu hóa Metaheuristic *(5–6 trang)*
- Khái niệm bài toán tối ưu liên tục, tối ưu rời rạc/nhị phân và cơ chế cân bằng khám phá (*exploration*) – khai thác (*exploitation*).
- Phân loại các họ thuật toán Metaheuristic chủ đạo trong định vị WSN:
  - Tiến hóa (*Evolutionary*): GA, DE, **NSGA-II**.
  - Trí tuệ bầy đàn (*Swarm Intelligence*): PSO, GWO, SSA, Quantum Swarm (QGJO).
  - Cảm hứng tự nhiên/không tham số (*Parameter-Free / Nature-inspired*): **Fire Hawk Optimizer (FHO)**, RRA, CTO, VVSHCO.
- Cơ sở lý thuyết tối ưu hóa **Đa mục tiêu (Multi-Objective Optimization)**: quan hệ trội Pareto (*Pareto dominance*), mặt biên Pareto (*Pareto front*), sắp xếp không trội nhanh (*non-dominated sorting*), khoảng cách tụ tập (*crowding distance*) và kỹ thuật chọn nghiệm cuối (**Knee-point / TOPSIS**).
- *Tài liệu tham khảo ưu tiên:* `dv-hop/01_surveys/2024_Ahmad_Survey-Optimization-WSN-Localization.pdf`, `dv-hop/02_classic_baselines/2019_WangP_MultiObjective-NSGA2-DV-Hop.pdf`, `dv-hop/03_recent_2023_2026/2025_Yildiz_Fire-Hawk-ParameterFree-DV-Hop.pdf`.

### 3. Mô hình hóa bài toán tối ưu cho định vị DV-Hop trên mạng 2D Anisotropic + RIM *(5–6 trang)*
- Biểu diễn nghiệm liên tục $(x_u, y_u)$ và biến chọn nút neo nhị phân $s \in \{0,1\}^{N_a}$.
- Kỹ thuật thu hẹp miền tìm kiếm: **Min-Max Bounding Box $\Omega_u$** và ràng buộc hình học (*Geometric Constraint*).
- Các mô hình hàm mục tiêu:
  - **Đơn mục tiêu (Single-Objective):** MSE cổ điển, sai số bình phương có trọng số $w_{ui} = 1/h_{ui}^2$, và hàm mục tiêu có thành phần phạt topo.
  - **Đa mục tiêu (Multi-Objective):** Kết hợp độ khớp khoảng cách có trọng số ($f_1$) với độ nhất quán kết nối/số bước nhảy (*Hop Loss / Local Connectivity Consistency* — $f_2$) để triệt tiêu nghiệm đối xứng (*flip ambiguity*).

### 4. Khảo sát và so sánh sâu các công trình SOTA cải tiến DV-Hop bằng Metaheuristic (2018–2026) *(10–12 trang)*
- **4.1. Nhóm đơn mục tiêu kinh điển & cải tiến hiện đại:**
  - `2018_Singh_PSO-Improved-DV-Hop.pdf`, `2020_Han_DE-DV-Hop.pdf`, `2020_Kanwar_RRA-DV-Hop.pdf` (có RIM), `2021_Mohanta_CTO-DV-Hop.pdf`.
  - `2023_Sun_Adaptive-GA-DV-Hop.pdf` (IAGA có RIM), `2024_Wu_Geometric-Constraint-DV-Hop.pdf` (GC-DV-Hop), `2024_Panda_IDV-VVSHCO-DV-Hop.pdf`, `2025_Yildiz_Fire-Hawk-ParameterFree-DV-Hop.pdf` (FHO không tham số), `2026_Khan_Quantum-Swarm-DV-Hop.pdf` (QGJO có RIM/DOI).
- **4.2. Nhóm tối ưu chuyên sâu cho mạng Bất đẳng hướng & Chọn nút neo:**
  - `2022_Jia_FruitFly-Anisotropic-DV-Hop.pdf`, `2022_Liu_Neural-Dynamics-ND-DV-Hop.pdf`.
  - `2025_Song_MHMCR-Anisotropic-DV-Hop.pdf` (**MHMCR-DV-Hop**, *IEEE TVT* Q1), `2025_Niu_Topology-Aware-Anchor-DV-Hop.pdf` (BGWO chọn neo theo topo).
  - Rà soát đối chiếu thêm xu hướng mới nhất 2025–2026 (`MEGA-DV-Hop` — Yang & Jia 2026 *IEEE IoTJ*; `DAPA-QCOA` — Afizudeen & Pavithra 2025) để đảm bảo tính mới không trùng lặp.
- **4.3. Nhóm tối ưu hóa Đa mục tiêu cho DV-Hop:**
  - `2019_WangP_MultiObjective-NSGA2-DV-Hop.pdf` (NSGA-II 2D), `2019_Cai_MultiObjective-3D-NSGA2-DV-Hop.pdf` (3D), `2023_Liu_MultiObjective-SSA-DV-Hop.pdf` (IMSSA-DV-Hop), `2023_WangP_3D-ManyObjective-NSGA3-DV-Hop.pdf` (NSGA-III), `2024_WangP_Multinode-HopLoss-DV-Hop.pdf` (**DEMN+HopLoss**, *IEEE IoTJ* Q1).
- **4.4. Bảng tổng hợp so sánh đa chiều:** Cơ chế Bước 1–2, hàm mục tiêu & bộ giải Bước 3, môi trường (Isotropic vs Anisotropic, UDG vs RIM), ưu điểm & hạn chế còn tồn tại.

### 5. Phân tích khoảng trống nghiên cứu, định hướng đề xuất & Kết luận Chuyên đề 2 *(3–4 trang)*
- Tổng kết **3 khoảng trống nghiên cứu cốt lõi** (chưa kết hợp đồng bộ lọc topo/MCR–MaxHop + hàm nhất quán cục bộ chi phí thấp $O(|\mathcal{A}_u|)$ + bộ giải Metaheuristic đa mục tiêu/không tham số trên bài toán 2D Anisotropic + RIM).
- Trình bày sơ bộ **định hướng kiến trúc 3 tầng đề xuất** (theo phương án đã chốt với GVHD từ **P1 / P2 / P3** trong `docs/huong_nghien_cuu.md`) làm đầu vào trực tiếp cho **Chuyên đề 3**.

### Tài liệu tham khảo (chuẩn IEEE)
- *(Cập nhật khi soạn thảo, đồng bộ 1-1 với `docs/tai_lieu_tham_khao.md`)*
