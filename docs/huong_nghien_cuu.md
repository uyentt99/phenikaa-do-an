# Định hướng Nghiên cứu, Phân tích Tính khả thi & Đề xuất Thuật toán

> **Cập nhật lần cuối:** 2026-12-08  
> **Bối cảnh rà soát:** Đề cương nộp dự tuyển (`decuongts_tranthiuyen.pdf`, 09/2025) mới dừng ở mức tổng quan rộng, tài liệu thuật toán lõi phần lớn từ 2012–2021 và **chưa chốt thuật toán đề xuất cụ thể**. Tài liệu này phân tích các phương án chiến lược và đề xuất hướng đi cập nhật theo xu hướng 2025–2026.

---

## 1. Phân tích tính khả thi: Giữ nguyên, Tinh chỉnh hay Đổi hoàn toàn đề tài?

| Tiêu chí đánh giá | Phương án A: Giữ nguyên 100% như đề cương cũ *(2D đồng đều + 1 metaheuristic đơn thuần)* | Phương án B: Giữ tên đề tài gốc nhưng NÂNG CẤP bài toán & thuật toán theo hướng 2025–2026 *(Khuyến nghị)* | Phương án C: Đổi hoàn toàn sang đề tài mới *(bỏ hẳn DV-Hop)* |
| :--- | :--- | :--- | :--- |
| **Thủ tục hành chính** | Không cần đổi tên đề tài | Không cần đổi (hoặc chỉ cụ thể hóa phạm vi trong đề cương chi tiết) | Phải làm thủ tục xin đổi đề tài, rủi ro chậm tiến độ |
| **Tận dụng tài liệu đã có** | Tận dụng 100% | Tận dụng ~85–90% (đề cương + kho `dv-hop/` + survey 2024–2025) | Gần như làm lại từ 0 (tốn 3–6 tháng) |
| **Tính mới khoa học (2026–2027)** | ⚠️ **Thấp / Bão hòa.** Chỉ thay PSO bằng 1 thuật toán metaheuristic khác trên mạng 2D đồng đều dễ bị hội đồng hỏi *"có gì mới ngoài việc lắp ghép thuật toán?"* | ✅ **Cao & thuyết phục.** Giải quyết điểm nghẽn thực tế (mạng bất đẳng hướng/vật cản/nhiễu RIM, 3D hoặc đa mục tiêu/lai nhẹ ML) | Tùy đề tài mới, nhưng rủi ro kỹ thuật cao nếu thiếu nền tảng |
| **Khả năng cài đặt & thực nghiệm** | Rất dễ, nhanh có số liệu | **Khả thi cao** bằng Python/MATLAB (chạy mô phỏng chuẩn trên máy cá nhân hoàn toàn đủ) | Không chắc chắn (nếu sang AI/LLM/Hardware sẽ cần GPU hoặc thiết bị thật) |
| **Kết luận khuyến nghị** | ❌ Không nên làm quá đơn giản | ⭐ **CHỌN PHƯƠNG ÁN B** | ❌ Không khuyến nghị |

> **Nhận định cốt lõi:** **Nên giữ nguyên trục DV-Hop + Metaheuristic** (đúng thế mạnh bạn đã chuẩn bị và phù hợp tên đề tài đã nộp), **nhưng phải nâng cấp chiều sâu bài toán** thay vì chỉ dừng ở "DV-Hop 2D đồng đều + 1 metaheuristic đơn mục tiêu".

---

## 2. Tại sao DV-Hop vẫn còn đất nghiên cứu trong giai đoạn 2025–2027?

Phân tích từ kho `dv-hop/` và các công trình 2024–2026 (*IEEE TVT 2025*, *IEEE IoTJ 2026*, *IEEE Access 2024–2025*, *MDPI Sensors 2025*) chỉ ra 4 điểm nghẽn lớn mà DV-Hop truyền thống và các bản PSO/GA/CTO cũ chưa giải quyết triệt để:

1. **Suy giảm nghiêm trọng trong mạng bất đẳng hướng (Anisotropic / có lỗ hổng / vật cản — C-shape, O-shape, H-shape) & nhiễu truyền thông (RIM):** Đường đi ngắn nhất bị vòng qua vật cản làm khoảng cách hop lớn hơn nhiều so với khoảng cách Euclid thẳng.
2. **Chất lượng đầu vào của Bước 2 quyết định trần độ chính xác của Bước 3:** Nếu khoảng cách ước lượng $\hat{d}_i$ ở Bước 2 bị méo nặng, metaheuristic ở Bước 3 dù mạnh đến đâu cũng chỉ tối ưu hóa trên **hàm mục tiêu bị sai lệch**.
3. **Đánh đổi giữa độ chính xác, độ ổn định và chi phí tính toán:** Nhiều thuật toán metaheuristic mới có quá nhiều siêu tham số cần tinh chỉnh tay, dễ hội tụ sớm (premature convergence) hoặc chạy quá chậm khi mạng mở rộng lên 300–500 nút.
4. **Thiếu bài toán đa mục tiêu & mở rộng 3D:** Hầu hết bài cũ chỉ tối ưu đơn mục tiêu (tổng sai số bình phương), bỏ qua yếu tố hình học nút neo (đồng thẳng hàng / đồng phẳng) hoặc chi phí truyền thông/năng lượng.

---

## 3. Đề xuất 3 mũi nhọn cụ thể trong Phương án B (để chọn 1 hướng chốt với GVHD)

### ⭐ Mũi nhọn B1 (Khuyến nghị ưu tiên #1 — Cân bằng nhất giữa Tính mới & Khả thi)
**Tên hướng kỹ thuật:** *Cải tiến DV-Hop thích nghi ràng buộc hình học kết hợp Metaheuristic lai ghép / không tham số cho mạng cảm biến bất đẳng hướng (Anisotropic WSNs).*
- **Đóng góp 1 (Cải tiến Bước 1–2 — Giảm sai số đầu vào):**
  - Kết hợp **Multi-communication radius** (hoặc phân đoạn mức hop) + **Weighted HopSize có ràng buộc hình học** (tham khảo `2024_Wu_Geometric-Constraint-DV-Hop.pdf` và `2020_Kanwar_RRA-DV-Hop.pdf`) để lọc bỏ ảnh hưởng của các đường đi vòng qua vật cản/vùng trống.
- **Đóng góp 2 (Cải tiến Bước 3 — Tối ưu hóa tọa độ thông minh):**
  - Thu hẹp miền tìm kiếm bằng **Min-Max Bounding Box** để tăng tốc hội tụ.
  - Thay Least Squares bằng **Metaheuristic cải tiến/lai ghép ít tham số** (ứng viên mạnh: **Parameter-Free Fire Hawk Optimizer (FHO) cải tiến**, hoặc **GWO-DE / PSO-DE lai ghép có Lévy Flight & trọng số thích nghi**) tối ưu hóa hàm mục tiêu **có trọng số theo nghịch đảo bình phương số hop** ($w_i = 1 / h_i^2$).
- **Kịch bản chứng minh tính mới:** Không chỉ test trên mạng vuông đồng đều, mà chứng minh vượt trội rõ rệt trên **mạng C-shape, O-shape, H-shape và mô hình nhiễu RIM (DOI = 0.0 → 0.3)**.
- **Đánh giá:** Dễ giải thích toán học, dễ cài đặt sạch bằng Python, kết quả biểu đồ trực quan rất đẹp, cực kỳ khớp với tên đề tài gốc.

### Mũi nhọn B2 (Tính mới cao — Phù hợp nếu muốn hướng tới bài báo quốc tế Q1/Q2)
**Tên hướng kỹ thuật:** *Định vị DV-Hop đa mục tiêu (Multi-Objective DV-Hop) bằng NSGA-II / MOPSO cải tiến (trên mạng bất đẳng hướng hoặc 3D).*
- **Ý tưởng cốt lõi:** Thay vì 1 hàm mục tiêu duy nhất, thiết kế **2–3 hàm mục tiêu đồng thời** (ví dụ: $f_1$ = sai số khoảng cách có trọng số, $f_2$ = độ nhất quán kết nối / phạt vi phạm bán kính truyền thông $R$ với láng giềng 1-hop, $f_3$ = chỉ số hình học GDOP/đồng phẳng) rồi dùng **NSGA-II hoặc MOPSO cải tiến** chọn nghiệm tối ưu từ tập Pareto.
- **Ưu điểm:** Tính học thuật rất cao, tách biệt hẳn khỏi hàng trăm bài metaheuristic đơn mục tiêu.
- **Thách thức:** Cần giải thích rõ cơ chế chọn 1 tọa độ cuối cùng từ tập Pareto và chi phí chạy mô phỏng lâu hơn B1.

### Mũi nhọn B3 (Xu hướng AI hiện đại — Nếu muốn có yếu tố Machine Learning)
**Tên hướng kỹ thuật:** *Mô hình lai Học máy nhẹ (ELM / GNN nhỏ) hiệu chỉnh khoảng cách đa hop kết hợp Metaheuristic tinh chỉnh tọa độ trong DV-Hop.*
- **Ý tưởng cốt lõi:** Dùng dữ liệu cặp nút neo (biết tọa độ thật & số hop) để huấn luyện nhanh một mô hình **Extreme Learning Machine (ELM)** hoặc **Ridge/MLP nhẹ** dự đoán sai số khoảng cách phi tuyến của mạng (thay cho công thức `HopSize` tuyến tính ở Bước 2), sau đó dùng **Metaheuristic (Bước 3)** tìm tọa độ tối ưu.
- **Ưu điểm:** Bắt kịp xu hướng AI/ML 2024–2026, rất hợp ngành Khoa học máy tính (`8480101`).
- **Thách thức:** Cần kiểm soát hiện tượng quá khớp (overfitting) khi tỷ lệ nút neo thấp (10–15%) và cần đổi nhẹ cách diễn đạt phạm vi để làm rõ vai trò của cả ML lẫn Metaheuristic.

---

## 4. Bộ thuật toán đối chứng & Chỉ số đánh giá chuẩn

Dù chọn B1, B2 hay B3, hệ thống thực nghiệm sẽ so sánh công bằng trên cùng bộ `random seed` với **5–6 đối chứng**:
1. **DV-Hop gốc** (Niculescu & Nath, 2003) — Baseline cơ bản.
2. **Weighted / Geometric DV-Hop** (`2012_Chen` hoặc `2024_Wu`) — Để chứng minh riêng đóng góp của Bước 3.
3. **PSO-DV-Hop** (`2018_Singh` / `2019_Singh`) — Đối chứng bầy đàn kinh điển.
4. **GA-DV-Hop** (`[39]` Kanwar 2020) — Đối chứng tiến hóa kinh điển.
5. **1–2 thuật toán hiện đại (2020–2025):** `2020_Kanwar_RRA-DV-Hop`, `2021_Mohanta_CTO-DV-Hop`, `2022_Liu_ND-DV-Hop`, hoặc `FHO-DV-Hop (2025)`.

**Bộ chỉ số bắt buộc:**
- **ALE** (Average Localization Error chuẩn hóa theo `R`) & **RMSE** (mét).
- **Độ ổn định:** Độ lệch chuẩn (`Std`), Khoảng tứ phân vị (`IQR`) qua 30–50 lần chạy Monte Carlo + kiểm định thống kê (Wilcoxon rank-sum test / Friedman test).
- **Độ phủ (Coverage)** & **Chi phí tính toán (Runtime, đường cong hội tụ)**.
- **Độ bền vững (Robustness):** Biến thiên sai số theo mức nhiễu `DOI` và các topo bất đẳng hướng (C-shape, O-shape, H-shape).

---

## 5. Lộ trình chốt hướng & Ánh xạ sang 3 Chuyên đề

### Bước tiếp theo để chốt hướng (1–2 tuần tới)
1. **Chọn 1 trong 3 mũi nhọn (B1, B2, hoặc B3)** — khuyến nghị chọn **B1** (hoặc **B1 kết hợp nhẹ ý tưởng B3** ở Bước 2 nếu muốn thêm yếu tố KHMT) và trao đổi nhanh với **TS. Nguyễn Thị Hạnh**.
2. Tải bổ sung 4–5 bài báo mới nhất (2024–2026) tương ứng với mũi nhọn đã chọn từ danh sách truy vấn trong `docs/tai_lieu_tham_khao.md`.
3. Cài đặt thử nghiệm nhanh (prototype) trên Python với mạng vuông + mạng C-shape để kiểm chứng mức giảm ALE trước khi viết Chuyên đề 2 & 3.

### Ánh xạ 3 Chuyên đề sang Luận văn cuối cùng
| Sản phẩm | Nội dung dự kiến (sau khi cập nhật) | Đóng góp vào Luận văn cuối |
| :--- | :--- | :--- |
| **Chuyên đề 1** | Tổng quan WSNs, định vị không đo khoảng cách, phân tích toán học DV-Hop và thách thức trên mạng bất đẳng hướng / có nhiễu | Nền tảng **Chương 1 (1.1 – 1.2)** |
| **Chuyên đề 2** | Khảo sát & so sánh sâu các thuật toán tối ưu hóa Metaheuristic (2018–2026) cho DV-Hop; phân tích khoảng trống & đề xuất bài toán | Nền tảng **Chương 1 (1.3 – 1.4)** & **Chương 2 (2.1 – 2.2)** |
| **Chuyên đề 3** | Thiết kế chi tiết mô hình đề xuất (B1/B2/B3), cài đặt mô phỏng, kiểm định thống kê & đánh giá thực nghiệm trên đa kịch bản | Nền tảng **Chương 2 (2.3 – 2.4)** & **Chương 3** |
| **Luận văn Thạc sĩ** | Tổng hợp, hoàn thiện 50–70 trang theo chuẩn ĐH Phenikaa, kiểm tra trùng lặp ≤ 20% và bảo vệ | Sản phẩm tốt nghiệp cuối cùng |
