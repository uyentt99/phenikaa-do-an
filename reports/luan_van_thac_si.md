# LUẬN VĂN THẠC SĨ KHOA HỌC MÁY TÍNH

> **Trạng thái:** ⏳ Chưa bắt đầu (đã cập nhật khung sườn chuẩn Đại học Phenikaa — khối KT-KHUD, đồng bộ 3 Chuyên đề & Option E2)  
> **Cập nhật lần cuối:** 2026-12-08  
> **Quy định áp dụng:**
> - `Template/Cau truc, hinh thuc luan van ThS KT-KHUD (1).pdf` (50–70 trang nội dung chính, Times New Roman 13, A4, lề 3.5 / 3.0 / 3.5 / 2.0 cm)
> - `Template/2992. (300726) QĐ ban hành Quy định về trích dẫn và kiểm tra trùng lặp dữ liệu trong đào tạo ThS, TS (1).pdf` (≤ 20% trùng lặp, trích dẫn IEEE)

---

## Phần Tiền mục *(đánh số trang La Mã: i, ii, iii...)*

- **Trang bìa chính** (bìa cứng chữ nhũ vàng — Phụ lục 1)
- **Trang phụ bìa** (Phụ lục 2)
  - **Đề tài:** *Nâng cao độ chính xác định vị trong mạng cảm biến không dây dựa trên cải tiến thuật toán DV-Hop kết hợp với các mô hình tối ưu hóa metaheuristic*
  - **Chuyên ngành:** Khoa học máy tính (`8480101`)
  - **Học viên:** Trần Thị Uyên
  - **Người hướng dẫn khoa học:** TS. Nguyễn Thị Hạnh
- **Lời cảm ơn**
- **Lời cam đoan** *(theo mẫu trang 8)*
- **Danh mục các chữ viết tắt** *(xếp theo thứ tự ABC: ALE, CDF, DE, DOI, DV-Hop, FHO, GA, GPS, IQR, MCR, NLE, NSGA-II, PSO, RIM, RMSE, TOPSIS, UDG, WSN...)*
- **Danh mục các bảng**
- **Danh mục các hình vẽ, biểu đồ**
- **Mục lục**

---

## MỞ ĐẦU *(~2 trang)*

1. Lý do chọn đề tài
2. Mục tiêu nghiên cứu (mục tiêu chung & mục tiêu cụ thể)
3. Đối tượng và phạm vi nghiên cứu *(tập trung bài toán chuẩn 2D Anisotropic + RIM)*
4. Phương pháp nghiên cứu
5. Ý nghĩa khoa học và thực tiễn
6. Cấu trúc của luận văn

---

## CHƯƠNG 1. TỔNG QUAN *(~30% nội dung chính — tổng hợp & biên tập từ Chuyên đề 1 & 2)*

### 1.1. Tổng quan về mạng cảm biến không dây (WSNs) và môi trường mạng bất đẳng hướng
### 1.2. Bài toán định vị trong WSNs, mô hình UDG/RIM và thuật toán DV-Hop truyền thống
### 1.3. Tổng quan phân loại các nghiên cứu cải tiến DV-Hop và xu hướng tối ưu hóa Metaheuristic (2018–2026)
### 1.4. Phân tích khoảng trống nghiên cứu và đặt vấn đề của luận văn
### 1.5. Kết luận Chương 1

---

## CHƯƠNG 2. PHƯƠNG PHÁP, KỸ THUẬT NGHIÊN CỨU *(~20% nội dung chính — tổng hợp từ Chuyên đề 1, 2 & 3)*

### 2.1. Phân tích toán học nguồn sai số DV-Hop trên mạng 2D Anisotropic + RIM
### 2.2. Cơ sở lý thuyết các mô hình tối ưu hóa Metaheuristic đơn mục tiêu và đa mục tiêu
### 2.3. Đề xuất mô hình cải tiến DV-Hop 3 tầng kết hợp Metaheuristic *(P1 / P2 / P3)*
- 2.3.1. Tầng 1: Tinh chỉnh số bước nhảy bằng MCR và ngưỡng MaxHop
- 2.3.2. Tầng 2: Lọc nút neo ngoại lai, tính `HopSize` có trọng số và thu hẹp miền tìm kiếm $\Omega_u$
- 2.3.3. Tầng 3: Thiết kế hàm mục tiêu (độ khớp khoảng cách + độ nhất quán topo cục bộ) và bộ giải Metaheuristic
- 2.3.4. Quy trình thuật toán, mã giả và phân tích độ phức tạp $O(\cdot)$
### 2.4. Chuẩn chỉ số đánh giá và thiết kế kịch bản thực nghiệm (Option E2)
### 2.5. Kết luận Chương 2

---

## CHƯƠNG 3. KẾT QUẢ VÀ THẢO LUẬN *(~50% nội dung chính — tổng hợp & mở rộng từ Chuyên đề 3)*

### 3.1. Môi trường cài đặt, bộ thuật toán đối chứng (SOTA 2023–2026) và tham số mô phỏng
### 3.2. Kết quả thực nghiệm trên mạng phân bố đồng đều và khả năng mở rộng ($100\times 100$ & $200\times 200$)
- 3.2.1. Ảnh hưởng của tỷ lệ nút neo ($Ar$)
- 3.2.2. Ảnh hưởng của mật độ / tổng số nút ($N$) và kích thước vùng
- 3.2.3. Ảnh hưởng của bán kính truyền thông ($R$)
### 3.3. Kết quả thực nghiệm trên mạng bất đẳng hướng và môi trường nhiễu sóng RIM
- 3.3.1. So sánh trên các topo bất đẳng hướng (Random, C-shape, O-shape, H/S-shape; Boxplot & CDF)
- 3.3.2. Độ bền vững dưới nhiễu bất đẳng hướng vô tuyến RIM ($\text{DOI} \in [0, 0.3]$)
### 3.4. Nghiên cứu thành phần (Full Ablation Study 8 tổ hợp 3-bit)
### 3.5. Kiểm định thống kê (Wilcoxon & Friedman–Holm), hội tụ và chi phí tính toán (`Runtime`)
### 3.6. Thảo luận tổng hợp
### 3.7. Kết luận Chương 3

---

## KẾT LUẬN VÀ KHUYẾN NGHỊ *(~2 trang)*

1. Các kết quả chính và đóng góp của luận văn
2. Hạn chế của nghiên cứu
3. Hướng phát triển tiếp theo

---

## TÀI LIỆU THAM KHẢO *(chuẩn IEEE)*

*(Tổng hợp và chuẩn hóa từ `docs/tai_lieu_tham_khao.md`, kiểm tra không trùng lặp, đúng thứ tự xuất hiện)*

---

## PHỤ LỤC *(nếu có)*

- Phụ lục A: Bảng số liệu thống kê chi tiết và kết quả kiểm định qua 50 lần chạy Monte Carlo
- Phụ lục B: Trích đoạn mã nguồn cốt lõi (`src/`)
