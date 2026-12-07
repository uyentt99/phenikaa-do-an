# CHUYÊN ĐỀ NGHIÊN CỨU 3

> **Trạng thái:** ⏳ Chưa bắt đầu (đã cập nhật theo bài toán 2D Anisotropic + RIM & chuẩn thực nghiệm **Option E2**)  
> **Cập nhật lần cuối:** 2026-12-08  
> **Độ dài mục tiêu:** **25–35 trang** phần nội dung chính *(chưa tính bìa, mục lục, danh mục bảng/hình và TLTK)*  
> **Mẫu bìa gốc:** `Template/Mẫu Bìa Chuyên đề.docx`  
> **Quy cách & chống đạo văn:** Xem `docs/tao_bao_cao.md` (≤ 20% trùng lặp, trích dẫn IEEE)

---

## Thông tin bìa (dự kiến)

- **Cơ sở đào tạo:** Đại học Phenikaa — Khoa/Viện: *(điền tên Khoa/Trường CNTT)*
- **Tên chuyên đề (dự kiến):** *Thiết kế mô hình cải tiến DV-Hop kết hợp tối ưu hóa metaheuristic cho mạng bất đẳng hướng, xây dựng mô phỏng và đánh giá thực nghiệm* *(cần chốt chính thức với GVHD)*
- **Chuyên ngành:** Khoa học máy tính — Mã số: `8480101`
- **Học viên:** Trần Thị Uyên — Mã số HV: *(cần điền)*
- **Giảng viên hướng dẫn:** TS. Nguyễn Thị Hạnh

---

## Khung nội dung chi tiết (đồng bộ `docs/huong_nghien_cuu.md` & `docs/code.md`)

### 1. Mở đầu *(1–2 trang)*
- Tóm tắt khoảng trống nghiên cứu từ Chuyên đề 2, mục tiêu thiết kế thuật toán đề xuất và kế hoạch kiểm chứng thực nghiệm theo chuẩn **Option E2**.

### 2. Đề xuất mô hình cải tiến DV-Hop kết hợp Metaheuristic (Kiến trúc 3 tầng) *(7–9 trang)*
*(Triển khai chi tiết theo phương án đã chốt với GVHD trong `docs/huong_nghien_cuu.md`: khuyến nghị **Option P1** — 2D Anisotropic Multi-Objective DV-Hop, hoặc **P2 / P3**)*
- **2.1. Sơ đồ khối tổng thể của mô hình 3 tầng.**
- **2.2. Tầng 1 (Tinh chỉnh số hop):** Bán kính truyền thông đa mức (**MCR** 1-hop) kết hợp ngưỡng cắt **MaxHop** nhằm loại bỏ đường vòng dài qua vật cản.
- **2.3. Tầng 2 (`HopSize` có trọng số, lọc nút neo ngoại lai & thu hẹp miền tìm kiếm $\Omega_u$):**
  - Cơ chế sàng lọc nút neo có sai lệch hình học lớn và tính `HopSize` có trọng số.
  - Dùng phần giao của hộp bao Min–Max và miền triển khai làm miền tìm kiếm xấp xỉ. Quay về miền triển khai khi phần giao rỗng hoặc thiếu dữ liệu để dựng hộp.
- **2.4. Tầng 3 (Tối ưu hóa tọa độ bằng Metaheuristic):**
  - Thiết kế hàm mục tiêu từ độ khớp khoảng cách và độ nhất quán kết nối. Kiểm tra khả năng phân biệt nghiệm gần đối xứng và chi phí đánh giá theo phương án đã chọn.
  - Bộ giải Metaheuristic (**NSGA-II cải tiến / MO-FHO** + chọn nghiệm Pareto bằng **Knee-point / TOPSIS** cho P1; hoặc **FHO cải tiến** cho P2; hoặc **Binary + Continuous** cho P3).
- **2.5. Mã giả (Pseudocode) đầy đủ và phân tích độ phức tạp lý thuyết $O(\cdot)$** (so sánh chi phí thời gian/bộ nhớ với DV-Hop gốc và các baseline).

### 3. Thiết lập môi trường mô phỏng và kịch bản thực nghiệm (Chuẩn Option E2) *(4–5 trang)*
- Môi trường phần cứng/phần mềm Python (`src/`), cơ chế cố định `random seed` ghép cặp cho **50 lần chạy Monte Carlo** (đồng bộ với `docs/code.md`).
- **Không gian & mô hình mạng:** Vùng $100\text{ m}\times 100\text{ m}$ + mở rộng $200\text{ m}\times 200\text{ m}$ (kiểm tra Scalability); 4 topo (**Random Uniform, C-shaped, O-shaped, H/S-shaped**); mô hình sóng **UDG** và **RIM** ($\text{DOI} \in \{0.0, 0.05, 0.1, 0.2, 0.3\}$).
- **Bộ thuật toán đối chứng (gói đã chốt B2 hoặc B3 — ~70% SOTA 2023–2026):**
  - Gói khuyến nghị **B2**: `DV-Hop (2003)`, `PSO-DV-Hop (2018)`, `NSGA-II-DV-Hop (2019)`, `IMSSA-DV-Hop (2023)`, `DEMN+HopLoss (2024)`, `MHMCR-DV-Hop (2025)`, `FHO-DV-Hop (2025)` *(hoặc gói **B3** bổ sung `GC-DV-Hop 2024`, `BGWO 2025`, `QGJO 2026`)*.
- **Bộ chỉ số & kiểm định thống kê:** `ALE/NLE (%)`, `RMSE (m)`, `Std`, `IQR` (**Boxplot**), **Node-error CDF**, `Coverage`, `Runtime`, đường cong hội tụ, **Wilcoxon signed-rank test** và **Friedman test kèm Holm-adjusted $p$-value** ($p < 0.05$).

### 4. Kết quả thực nghiệm, Ablation Study và phân tích *(12–15 trang)*
- **4.1. Thí nghiệm 1:** Ảnh hưởng của tỷ lệ nút neo $Ar \in \{10\%, 15\%, 20\%, 25\%, 30\%\}$.
- **4.2. Thí nghiệm 2:** Ảnh hưởng của mật độ / tổng số nút $N \in \{100, 150, 200, 250, 300\}$ và khả năng mở rộng trên vùng $200\text{ m}\times 200\text{ m}$.
- **4.3. Thí nghiệm 3:** Ảnh hưởng của bán kính truyền thông $R \in \{20, 25, 30, 35, 40\}\text{ m}$.
- **4.4. Thí nghiệm 4:** So sánh trực diện trên 4 topo bất đẳng hướng (Random, C-shape, O-shape, H/S-shape) kèm biểu đồ **Boxplot** và **Node-error CDF**.
- **4.5. Thí nghiệm 5:** Độ bền vững dưới nhiễu bất đẳng hướng vô tuyến **RIM** qua 5 mức $\text{DOI} \in \{0.0, 0.05, 0.1, 0.2, 0.3\}$.
- **4.6. Thí nghiệm 6 — Full Ablation Study (8 tổ hợp 3-bit):** Bật/tắt độc lập Tầng 1, Tầng 2, Tầng 3 để định lượng mức đóng góp của từng thành phần.
- **4.7. Kiểm định thống kê (Wilcoxon & Friedman–Holm), tốc độ hội tụ và thời gian chạy (`Runtime`).**

### 5. Kết luận Chuyên đề 3 *(1–2 trang)*
- Tổng kết mức cải thiện định lượng (RMSE/NLE) đạt được so với DV-Hop gốc và các SOTA 2023–2026, đánh đổi thời gian chạy và các điểm cần tinh chỉnh khi tổng hợp vào Luận văn Thạc sĩ.

### Tài liệu tham khảo (chuẩn IEEE)
- *(Cập nhật khi soạn thảo, đồng bộ 1-1 với `docs/tai_lieu_tham_khao.md`)*
