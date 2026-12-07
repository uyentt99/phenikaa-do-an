# Định hướng Nghiên cứu & Phương pháp luận

> **Cập nhật lần cuối:** 2026-12-07  
> **Nguồn cơ sở:** `decuongts_tranthiuyen.pdf` và kho tài liệu `dv-hop/`.

---

## 1. Bài toán nghiên cứu

### Bối cảnh
- Trong **Mạng cảm biến không dây (WSNs)**, thông tin vị trí của nút cảm biến là điều kiện thiết yếu để dữ liệu thu thập có ý nghĩa (giám sát môi trường, nông nghiệp thông minh, y tế, IoT công nghiệp, cứu hộ...).
- Trang bị GPS cho toàn bộ nút không khả thi do chi phí cao, tiêu thụ năng lượng lớn và kém hiệu quả trong môi trường trong nhà/che khuất.
- **Định vị không đo khoảng cách (Range-free)** — tiêu biểu là **DV-Hop (Distance Vector-Hop)** — được ưa chuộng nhờ không cần phần cứng đo khoảng cách chuyên dụng, chi phí thấp và dễ triển khai trên diện rộng.

### Hạn chế cốt lõi của DV-Hop truyền thống
1. **Sai số ước lượng khoảng cách trung bình mỗi bước nhảy (HopSize):** Ở bước 2, DV-Hop giả định các bước nhảy thẳng hàng và đồng đều, dẫn đến sai số lớn khi đường đi bị gấp khúc hoặc phân bố nút không đều (mạng C-shape, O-shape, có vật cản).
2. **Sai số tích lũy theo số bước nhảy (Hop Count):** Nút chưa biết càng cách xa nút neo, sai số khoảng cách ước lượng càng phình to.
3. **Phương pháp ước lượng tọa độ ở bước 3 (Least Squares / Trilateration):** Nhạy cảm mạnh với nhiễu và các nút neo đặt gần thẳng hàng (collinear), dễ cho nghiệm lệch lớn.
4. **Hiệu năng suy giảm theo quy mô và nhiễu:** Khi mật độ nút neo thấp hoặc bán kính truyền thông bất đẳng hướng (DOI), độ chính xác giảm mạnh.

---

## 2. Mục tiêu & Câu hỏi nghiên cứu

- **Mục tiêu tổng quát:** Nâng cao độ chính xác và độ ổn định định vị trong WSN bằng cách cải tiến thuật toán **DV-Hop** kết hợp với các mô hình **tối ưu hóa metaheuristic**.
- **Các câu hỏi nghiên cứu định hướng:**
  1. Làm thế nào giảm sai số ước lượng `HopSize` và khoảng cách ở bước 2 của DV-Hop trong cả mạng đồng đều và mạng bất đẳng hướng/có vùng trống?
  2. Thuật toán metaheuristic nào (hoặc cơ chế lai ghép/cải tiến nào) thay thế bước 3 (Least Squares) đạt cân bằng tốt nhất giữa độ chính xác định vị, khả năng tránh cực trị địa phương và chi phí tính toán?
  3. Mô hình đề xuất duy trì tính ổn định và khả năng mở rộng ra sao khi thay đổi tỷ lệ nút neo, mật độ nút, bán kính truyền thông và nhiễu?

---

## 3. Các hướng cải tiến tiềm năng (cần chốt trong Giai đoạn 2)

### Hướng cải tiến Bước 1–2 (Ước lượng Hop Count & HopSize)
- **Hiệu chỉnh HopSize có trọng số (Weighted HopSize):** Thay vì chỉ lấy `HopSize` từ nút neo gần nhất, tính trung bình có trọng số dựa trên sai số khoảng cách của tất cả (hoặc top-K) nút neo.
- **Cải tiến bước nhảy (Multi-communication radius / Fractional Hop):** Chia nhỏ mức công suất phát hoặc dùng thông tin nút láng giềng chung để giảm lỗi lượng tử hóa của số bước nhảy nguyên.
- **Ràng buộc hình học (Geometric Constraint):** Tham khảo `Application_Research-2024.pdf` để loại bỏ các cặp nút neo gây méo khoảng cách.

### Hướng cải tiến Bước 3 (Tối ưu hóa tọa độ bằng Metaheuristic)
- Thay thế giải hệ tuyến tính Least Squares bằng bài toán tối ưu phi tuyến tối thiểu hóa hàm mục tiêu (sai số bình phương có trọng số giữa khoảng cách ước lượng $\hat{d}_i$ và khoảng cách Euclid tới các nút neo):
  $$f(x, y) = \sum_{i=1}^{m} w_i \left( \sqrt{(x - x_i)^2 + (y - y_i)^2} - \hat{d}_i \right)^2$$
- **Các mô hình đối chứng đã có tài liệu trong `dv-hop/`:**
  - **DV-Hop gốc** (baseline).
  - **PSO-DV-Hop** (`PSO_2018.pdf`, `PSO_2019pdf.pdf`).
  - **RRA-DV-Hop** — Runner-Root Algorithm (`kanwar2020.pdf`).
  - **CTO-DV-Hop** — Class Topper Optimization (`mohanta2021.pdf`).
  - **Neural Dynamics DV-Hop** (`liu2022.pdf`).
  - **IDV-VVSHCO** — Variable Velocity Strategy Human Conception Optimization (`DV-HOP.pdf`).
  - **Variable Scenarios DV-Hop** (`zhong_2024.pdf`).
- **Ý tưởng đề xuất (dự kiến lựa chọn sau khi hoàn tất Chuyên đề 2):**
  - Kết hợp **Weighted HopSize + Ràng buộc khoảng tin cậy** (Bước 2) với một thuật toán **metaheuristic cải tiến/lai ghép** (Bước 3) có cơ chế thích nghi trọng số, khởi tạo thông minh (dựa trên hộp bao giới hạn / Min-Max bounding box) và cơ chế thoát cực trị địa phương (Lévy flight / đột biến thích nghi / tìm kiếm cục bộ).

---

## 4. Bộ tiêu chí đánh giá (theo Đề cương)

| Nhóm tiêu chí | Chỉ số cụ thể | Mức độ ưu tiên trong mô phỏng |
| :--- | :--- | :--- |
| **Độ chính xác (Accuracy)** | RMSE, ALE (Normalized Localization Error) | Bắt buộc (trọng tâm) |
| **Độ ổn định (Precision)** | Độ lệch chuẩn (`Std`), Khoảng tứ phân vị (`IQR`) | Bắt buộc (trọng tâm) |
| **Độ phủ (Coverage)** | Tỷ lệ nút chưa biết định vị được (%) | Bắt buộc |
| **Độ bền vững (Robustness)** | Sai số dưới topo không đều (C/O-shape) và nhiễu truyền thông (DOI) | Bắt buộc |
| **Khả năng mở rộng (Scalability)** | Xu hướng sai số & thời gian khi tăng số nút (100 → 500) | Bắt buộc |
| **Hiệu năng tính toán** | Thời gian chạy trung bình (`Runtime`), số vòng lặp hội tụ | Bắt buộc |
| **Năng lượng & Thời gian thực** | Đánh giá phân tích (hoặc mô phỏng bổ sung nếu mở rộng) | Bổ sung / Thảo luận |

---

## 5. Ánh xạ 3 Chuyên đề sang cấu trúc Luận văn cuối cùng

| Sản phẩm | Nội dung dự kiến | Đóng góp vào Luận văn cuối |
| :--- | :--- | :--- |
| **Chuyên đề 1** | Tổng quan WSNs, bài toán định vị không đo khoảng cách và phân tích chi tiết thuật toán DV-Hop cùng các hạn chế | Nền tảng **Chương 1 (Phần 1.1 – 1.2)** |
| **Chuyên đề 2** | Nghiên cứu các thuật toán tối ưu hóa metaheuristic (PSO, GA, RRA, CTO, IDV-VVSHCO...) và tổng quan ứng dụng cải tiến DV-Hop | Nền tảng **Chương 1 (Phần 1.3)** & **Chương 2 (Phần 2.1 – 2.2)** |
| **Chuyên đề 3** | Thiết kế mô hình cải tiến DV-Hop kết hợp metaheuristic, xây dựng kịch bản mô phỏng và đánh giá thực nghiệm so sánh | Nền tảng **Chương 2 (Phần 2.3)** & **Chương 3 (Kết quả & thảo luận)** |
| **Luận văn Thạc sĩ** | Tổng hợp, chuẩn hóa toàn văn 50–70 trang, bổ sung phân tích sâu, kiểm tra trùng lặp ≤ 20% và hoàn thiện bảo vệ | Sản phẩm tốt nghiệp cuối cùng |
