# BÌA, DANH MỤC VÀ MỤC LỤC — CHUYÊN ĐỀ NGHIÊN CỨU 1

> **Ghi chú chuyển sang LaTeX:** Thư mục `chuyen_de_1/` gồm 8 tệp nội dung mô-đun (`00` → `07`) và tệp cơ sở dữ liệu BibTeX `references.bib`, sẵn sàng ánh xạ trực tiếp sang các lệnh `\input{...}` trong LaTeX.

---

## TRANG BÌA (Theo mẫu Đại học Phenikaa)

**BỘ GIÁO DỤC VÀ ĐÀO TẠO**  
**ĐẠI HỌC PHENIKAA**  
**TRƯỜNG CÔNG NGHỆ THÔNG TIN** *(cập nhật đúng tên Khoa/Trường khi xuất LaTeX)*

### CHUYÊN ĐỀ NGHIÊN CỨU 1

# TỔNG QUAN VỀ MẠNG CẢM BIẾN KHÔNG DÂY, BÀI TOÁN ĐỊNH VỊ NÚT TRÊN MÔI TRƯỜNG BẤT ĐẲNG HƯỚNG VÀ THUẬT TOÁN DV-HOP

- **Ngành/Chuyên ngành:** Khoa học máy tính
- **Mã số ngành:** `8480101`
- **Học viên thực hiện:** Trần Thị Uyên
- **Mã số học viên:** *(điền mã số học viên)*
- **Giảng viên hướng dẫn:** TS. Nguyễn Thị Hạnh

*Hà Nội – 2026*

---

## DANH MỤC CÁC CHỮ VIẾT TẮT

| Chữ viết tắt | Tiếng Anh | Nghĩa tiếng Việt |
| :--- | :--- | :--- |
| **ALE** | Average Localization Error | Sai số định vị trung bình |
| **AoA** | Angle of Arrival | Góc tới của tín hiệu |
| **APIT** | Approximate Point-In-Triangulation | Xấp xỉ điểm nằm trong tam giác |
| **AWSN** | Anisotropic Wireless Sensor Network | Mạng cảm biến không dây bất đẳng hướng |
| **BGWO** | Binary Grey Wolf Optimizer | Thuật toán tối ưu hóa sói xám nhị phân |
| **CDF** | Cumulative Distribution Function | Hàm phân bố tích lũy |
| **CTO** | Class Topper Optimization | Thuật toán tối ưu hóa học sinh xuất sắc |
| **DE** | Differential Evolution | Tiến hóa vi phân |
| **DOI** | Degree of Irregularity | Độ bất đẳng hướng của sóng vô tuyến |
| **DV-Hop** | Distance Vector-Hop | Định vị theo vectơ khoảng cách – bước nhảy |
| **FHO** | Fire Hawk Optimizer | Thuật toán tối ưu hóa diều hâu lửa |
| **GA** | Genetic Algorithm | Thuật toán di truyền |
| **GDOP** | Geometric Dilution of Precision | Hệ số suy giảm độ chính xác hình học |
| **GPS** | Global Positioning System | Hệ thống định vị toàn cầu |
| **IoT** | Internet of Things | Internet vạn vật |
| **IQR** | Interquartile Range | Khoảng tứ phân vị |
| **LS** | Least Squares | Bình phương tối thiểu |
| **LSTM** | Long Short-Term Memory | Mạng bộ nhớ ngắn-dài hạn |
| **MCR** | Multi-Communication Radius | Bán kính truyền thông đa mức |
| **ML** | Machine Learning | Học máy |
| **MOSSA** | Multi-Objective Salp Swarm Algorithm | Thuật toán bầy sứa đa mục tiêu |
| **NLE** | Normalized Localization Error | Sai số định vị chuẩn hóa |
| **NSGA-II** | Non-dominated Sorting Genetic Algorithm II | Thuật toán di truyền sắp xếp không trội II |
| **PSO** | Particle Swarm Optimization | Tối ưu hóa bầy đàn hạt |
| **QGJO** | Quantum Golden Jackal Optimization | Tối ưu hóa chó rừng vàng lượng tử |
| **RIM** | Radio Irregularity Model | Mô hình sóng vô tuyến bất đẳng hướng |
| **RMSE** | Root Mean Square Error | Sai số toàn phương trung bình căn bậc hai |
| **RRA** | Runner-Root Algorithm | Thuật toán thân bò – rễ cây |
| **RSSI** | Received Signal Strength Indicator | Chỉ báo cường độ tín hiệu thu |
| **TDoA** | Time Difference of Arrival | Chênh lệch thời gian tới của tín hiệu |
| **ToA** | Time of Arrival | Thời gian tới của tín hiệu |
| **UDG** | Unit Disk Graph | Đồ thị đĩa đơn vị |
| **WLS** | Weighted Least Squares | Bình phương tối thiểu có trọng số |
| **WSN** | Wireless Sensor Network | Mạng cảm biến không dây |

---

## DANH MỤC CÁC BẢNG

- **Bảng 1.1.** Phân loại các dạng kiến trúc topo mạng phổ biến trong WSNs.
- **Bảng 2.1.** So sánh nhóm kỹ thuật định vị đo khoảng cách (*Range-based*) và không đo khoảng cách (*Range-free*).
- **Bảng 2.2.** So sánh môi trường mạng đẳng hướng cổ điển và môi trường bất đẳng hướng thực tế.
- **Bảng 2.3.** Tổng hợp các chỉ số và phương pháp đánh giá định lượng trong định vị WSNs.
- **Bảng 3.1.** Khoảng cách thực và số bước nhảy tối thiểu giữa các cặp nút trong mạng ví dụ 5 nút.
- **Bảng 3.2.** Tổng hợp các nguồn sai số chính của thuật toán DV-Hop truyền thống.
- **Bảng 4.1.** Bảng tổng hợp các nghiên cứu tiêu biểu về cải tiến DV-Hop giai đoạn 2003–2026.

## DANH MỤC CÁC HÌNH VẼ, SƠ ĐỒ

- **Hình 1.1.** Cấu trúc phần cứng cơ bản của một nút cảm biến không dây.
- **Hình 2.1.** Phân loại tổng quát các kỹ thuật định vị nút trong WSNs.
- **Hình 2.2.** Minh họa mô hình truyền thông UDG so với RIM ($\text{DOI} > 0$) và các dạng topo bất đẳng hướng 2D.
- **Hình 3.1.** Sơ đồ mạng ví dụ 5 nút với bán kính truyền thông $R = 30\text{ m}$.
- **Hình 3.2.** Minh họa ba cơ chế gây sai số chủ đạo của DV-Hop trên môi trường bất đẳng hướng.
- **Hình 4.1.** Sơ đồ phân loại các hướng cải tiến thuật toán DV-Hop theo ba giai đoạn.

---

## MỤC LỤC

- **Giới thiệu chung** (`01_mo_dau.md`)
- **1. Tổng quan về mạng cảm biến không dây** (`02_tong_quan_wsn.md`)
  - 1.1. Mạng cảm biến không dây và kiến trúc mạng
  - 1.2. Ứng dụng và thách thức của WSNs
- **2. Bài toán định vị trong mạng cảm biến không dây** (`03_bai_toan_dinh_vi.md`)
  - 2.1. Giới thiệu bài toán định vị
  - 2.2. Các kỹ thuật định vị
  - 2.3. Mô hình mạng bất đẳng hướng và truyền thông vô tuyến
  - 2.4. Phương pháp đánh giá
- **3. Thuật toán DV-Hop và phân tích sai số** (`04_thuat_toan_dv_hop.md`)
  - 3.1. Thuật toán DV-Hop truyền thống
  - 3.2. Các nguồn sai số của DV-Hop
- **4. Các nghiên cứu liên quan về cải tiến DV-Hop** (`05_huong_cai_tien_dv_hop.md`)
  - 4.1. Phân loại các hướng cải tiến
  - 4.2. Cải tiến ước lượng khoảng cách và chọn nút neo
  - 4.3. Cải tiến ước lượng tọa độ
  - 4.4. Tổng hợp và nhận xét
- **Kết luận** (`06_ket_luan.md`)
- **Tài liệu tham khảo** (`07_tai_lieu_tham_khao.md` & `references.bib`)
