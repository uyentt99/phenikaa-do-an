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
│   ├── topology.py          # Sinh vị trí nút trên miền vuông hoặc miền có vật cản
│   ├── graph.py             # Dựng đồ thị vô hướng từ quy tắc liên kết, tính số bước nhảy ngắn nhất
│   └── noise.py             # Sinh bán kính truyền thông theo hướng từ hệ số RIM
├── algorithms/              # Các thuật toán định vị
│   ├── dv_hop_basic.py      # Baseline: DV-Hop gốc (Niculescu & Nath)
│   ├── dv_hop_improved.py   # Các cải tiến bước 2 (HopSize có trọng số, lọc nút neo, hiệu chỉnh sai số)
│   ├── pso_dvhop.py         # Đối chứng: PSO-DV-Hop (Singh & Sharma 2018/2019)
│   ├── ga_dvhop.py          # Đối chứng: GA-DV-Hop
│   ├── rra_dvhop.py         # Đối chứng: Runner-Root DV-Hop (Kanwar & Kumar 2020)
│   ├── cto_dvhop.py         # Đối chứng: Class Topper Optimization DV-Hop (Mohanta & Das 2021)
│   └── proposed_model.py    # Mô hình đề xuất của luận văn
├── evaluation/              # Đánh giá và trực quan hóa
│   ├── metrics.py           # Tính NLE, RMSE, Std, IQR, CDF, độ phủ và thời gian chạy
│   └── plots.py             # Xuất biểu đồ tiếng Việt chuẩn cho báo cáo (DPI >= 300)
└── run_experiments.py       # Script chạy hàng loạt theo kịch bản & xuất CSV/PNG vào results/
```

---

## 3. Bộ kịch bản thực nghiệm dự kiến

Mục 2.1 và mục 4 của [hướng nghiên cứu](huong_nghien_cuu.md) là nguồn cấu hình cho mô hình mạng và kịch bản E2.

- Sinh vị trí nút và dãy hệ số RIM riêng cho từng nút theo cấu hình và hạt giống đã lưu. Giữ dãy hệ số cố định trong từng lần chạy. Dựng cạnh vô hướng khi đoạn nối nằm trong miền triển khai và cặp nút liên lạc được theo cả hai chiều.
- Khi thay đổi DOI, giữ nguyên miền, vị trí các nút và tập nút neo. Khi thay đổi dạng miền, giữ cùng mức DOI. Các thuật toán đối chứng dùng chung đồ thị ở bán kính danh định `R` trong từng lần chạy Monte Carlo ghép cặp. Khi cần đồ thị cho các mức bán kính nhỏ hơn, dùng cùng miền và dãy hệ số RIM.
- Khi mô phỏng DV-Hop theo số bước nhảy, tính HopSize từ các nút neo tiếp cận được. Với các nút neo gần nhất có cùng số bước nhảy, chọn nút có chỉ số nhỏ nhất để việc tái lập cho cùng kết quả.
- Với phương án dùng hộp bao Min–Max, kiểm tra phần giao giữa hộp và miền triển khai trước khi khởi tạo bộ giải. Dùng lại miền triển khai khi phần giao rỗng hoặc thiếu dữ liệu để dựng hộp. Ghi nhận trường hợp dùng lại miền để theo dõi ảnh hưởng của cách thu hẹp miền tìm kiếm.
- Kiểm tra hai trường hợp khi triển khai. DOI bằng 0 trên miền vuông phải cho đồ thị UDG. Trên miền có vật cản, cặp nút có đoạn nối đi xuyên vùng cấm phải bị loại dù khoảng cách nhỏ hơn bán kính truyền thông của cả hai nút.

---

## 4. Quy chuẩn tái lập & chỉ số cần xuất

Mỗi lần chạy thí nghiệm phải lưu log kèm:
- Phiên bản thuật toán, cấu hình tham số metaheuristic (kích thước quần thể `N`, số vòng lặp `T_max`, trọng số quán tính, hệ số học...).
- Các chỉ số bắt buộc:
  - **NLE:** sai số định vị trung bình chuẩn hóa theo bán kính danh định `R`.
  - **RMSE** (đơn vị mét).
  - **Độ ổn định:** Độ lệch chuẩn (`Std`) và khoảng tứ phân vị (`IQR`).
  - **Độ phủ định vị (Coverage):** tỷ lệ nút chưa biết định vị được.
  - **Chi phí tính toán:** Thời gian chạy trung bình (`Runtime` — giây/mili-giây) và tốc độ hội tụ theo số vòng lặp.
- Tính chỉ số sai số theo nút trên tập nút có tọa độ ước lượng hợp lệ. Ghi số nút ước lượng được và độ phủ trên toàn bộ tập nút chưa biết. Với tập rỗng, ghi các chỉ số sai số là khuyết. Độ lệch chuẩn mẫu theo nút cần ít nhất hai nút có ước lượng hợp lệ.

---

## 5. Bảng theo dõi các thí nghiệm (Experiment Log)

| Mã TN | Ngày | Thuật toán | Kịch bản mạng | NLE (%) | RMSE (m) | Std | Độ phủ (%) | Runtime (s) | Ghi chú |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| *(Chưa có)* | — | — | — | — | — | — | — | — | Chờ khởi tạo `src/` |

---

## 6. Môi trường & hướng dẫn chạy

- *(Sẽ cập nhật ngay khi chọn ngôn ngữ chính thức — Python hay MATLAB — và tạo `requirements.txt` / script chạy đầu tiên).*
