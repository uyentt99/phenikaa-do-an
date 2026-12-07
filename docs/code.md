# Tài liệu Mã nguồn & Mô phỏng Thực nghiệm

> **Cập nhật lần cuối:** 2026-12-08  
> **Trạng thái hiện tại:** ⏳ Chưa có mã nguồn trong workspace (chưa khởi tạo thư mục `src/`). Xem phương án bài toán (2D Anisotropic + RIM), gói baseline 2023–2026 và quy mô thực nghiệm E2 tại `docs/huong_nghien_cuu.md`.

---

## 1. Tình hình mã nguồn hiện tại

- Kết quả rà soát toàn bộ workspace `d:\Workspace\Phenikaa\Đồ án` ngày `2026-12-07`:
  - **Chưa có bất kỳ file mã nguồn** (`.py`, `.m`, `.ipynb`, `.cpp`, v.v.) hay thư mục `src/` nào.
  - Hiện mới có đề cương nghiên cứu (`decuongts_tranthiuyen.pdf`), kho bài báo tham khảo (`dv-hop/`) và quy định/biểu mẫu (`Template/`).

---

## 2. Kiến trúc mã nguồn đề xuất (`src/`)

Khi bước sang giai đoạn cài đặt và mô phỏng, đề xuất sử dụng **Python 3.10+** (dễ tái lập, hỗ trợ tốt `numpy`, `scipy`, `matplotlib`, `pandas`, `networkx`) hoặc **MATLAB** (nếu GVHD yêu cầu). Cấu trúc thư mục chuẩn đề xuất:

```text
src/
├── config/                  # File cấu hình kịch bản thí nghiệm (YAML/JSON)
│   └── default_wsn.yaml
├── wsn/                     # Mô hình mạng cảm biến không dây
│   ├── topology.py          # Sinh nút ngẫu nhiên, phân bố không đều (C-shape, O-shape, H-shape, chữ nhật có vật cản)
│   ├── graph.py             # Xây dựng ma trận kề, tính khoảng cách hop ngắn nhất (BFS/Floyd-Warshall)
│   └── noise.py             # Mô hình nhiễu truyền thông / bất định bán kính R
├── algorithms/              # Các thuật toán định vị
│   ├── dv_hop_basic.py      # Baseline: DV-Hop gốc (Niculescu & Nath)
│   ├── dv_hop_improved.py   # Các cải tiến bước 2 (HopSize có trọng số, lọc nút neo, hiệu chỉnh sai số)
│   ├── pso_dvhop.py         # Đối chứng: PSO-DV-Hop (Singh & Sharma 2018/2019)
│   ├── ga_dvhop.py          # Đối chứng: GA-DV-Hop
│   ├── rra_dvhop.py         # Đối chứng: Runner-Root DV-Hop (Kanwar & Kumar 2020)
│   ├── cto_dvhop.py         # Đối chứng: Class Topper Optimization DV-Hop (Mohanta & Das 2021)
│   └── proposed_model.py    # Mô hình đề xuất của luận văn
├── evaluation/              # Đánh giá và trực quan hóa
│   ├── metrics.py           # Tính RMSE, ALE (Normalized Localization Error), Std, IQR, Coverage, Runtime
│   └── plots.py             # Xuất biểu đồ tiếng Việt chuẩn cho báo cáo (DPI >= 300)
└── run_experiments.py       # Script chạy hàng loạt theo kịch bản & xuất CSV/PNG vào results/
```

---

## 3. Bộ kịch bản thực nghiệm dự kiến

Dựa trên nội dung nghiên cứu trong `decuongts_tranthiuyen.pdf`, mã nguồn cần hỗ trợ đánh giá theo các trục biến thiên sau:

1. **Thay đổi tỷ lệ nút neo (Anchor Ratio):** ví dụ 10%, 15%, 20%, 25%, 30%, 35%.
2. **Thay đổi tổng số nút (Node Density / Scalability):** ví dụ 100, 150, 200, 300, 500 nút trong vùng `100m × 100m` (hoặc `200m × 200m`).
3. **Thay đổi bán kính truyền thông (`R`):** ví dụ 15m, 20m, 25m, 30m, 35m.
4. **Thay đổi cấu trúc mạng (Topology / Robustness):**
   - Mạng đồng đều (Random Uniform Square).
   - Mạng phân bố không đều / có vùng trống (C-shape, O-shape, X-shape hoặc có vật cản).
   - Mạng có nhiễu bán kính truyền thông (DOI — Degree of Irregularity).
5. **Số lần chạy lặp Monte Carlo:** tối thiểu 30–50 lần chạy độc lập mỗi cấu hình với `random seed` cố định để tính trung bình, `Std` và `IQR`.

---

## 4. Quy chuẩn tái lập & chỉ số cần xuất

Mỗi lần chạy thí nghiệm phải lưu log kèm:
- Phiên bản thuật toán, cấu hình tham số metaheuristic (kích thước quần thể `N`, số vòng lặp `T_max`, trọng số quán tính, hệ số học...).
- Các chỉ số bắt buộc:
  - **ALE (Average Localization Error / Normalized Error):** chuẩn hóa theo bán kính `R`.
  - **RMSE** (đơn vị mét).
  - **Độ ổn định:** Độ lệch chuẩn (`Std`) và khoảng tứ phân vị (`IQR`).
  - **Độ phủ định vị (Coverage):** tỷ lệ nút chưa biết định vị được.
  - **Chi phí tính toán:** Thời gian chạy trung bình (`Runtime` — giây/mili-giây) và tốc độ hội tụ theo số vòng lặp.

---

## 5. Bảng theo dõi các thí nghiệm (Experiment Log)

| Mã TN | Ngày | Thuật toán | Kịch bản mạng | ALE (chuẩn hóa R) | RMSE (m) | Std | Runtime (s) | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| *(Chưa có)* | — | — | — | — | — | — | — | Chờ khởi tạo `src/` |

---

## 6. Môi trường & hướng dẫn chạy

- *(Sẽ cập nhật ngay khi chọn ngôn ngữ chính thức — Python hay MATLAB — và tạo `requirements.txt` / script chạy đầu tiên).*
