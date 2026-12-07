# CHUYÊN ĐỀ NGHIÊN CỨU 1

> **Trạng thái:** ⏳ Chưa bắt đầu (đã dựng khung sườn)  
> **Cập nhật lần cuối:** 2026-12-07  
> **Mẫu bìa gốc:** `Template/Mẫu Bìa Chuyên đề.docx`  
> **Quy cách & chống đạo văn:** Xem `docs/tao_bao_cao.md` (≤ 20% trùng lặp, trích dẫn IEEE)

---

## Thông tin bìa (dự kiến)

- **Cơ sở đào tạo:** Đại học Phenikaa — Khoa/Viện: *(điền tên Khoa/Trường CNTT)*
- **Tên chuyên đề (dự kiến):** *Tổng quan về mạng cảm biến không dây và bài toán định vị nút dựa trên thuật toán DV-Hop* *(cần chốt chính thức với GVHD)*
- **Chuyên ngành:** Khoa học máy tính — Mã số: `8480101`
- **Học viên:** Trần Thị Uyên — Mã số HV: *(cần điền)*
- **Giảng viên hướng dẫn:** TS. Nguyễn Thị Hạnh

---

## Khung nội dung dự kiến

### 1. Mở đầu
- Đặt vấn đề và mục tiêu của Chuyên đề 1.
- Phạm vi và cấu trúc trình bày.

### 2. Tổng quan về Mạng cảm biến không dây (WSNs)
- Kiến trúc nút cảm biến và cấu trúc mạng WSNs.
- Các lĩnh vực ứng dụng tiêu biểu (WSN kết hợp IoT, giám sát môi trường, nông nghiệp, y tế, trong nhà/ngoài trời).
- Các thách thức chính: năng lượng, chi phí, nhiễu, mở rộng quy mô, bảo mật và định vị.
- *Tài liệu tham khảo ưu tiên:* `electronics-13-02268-v2.pdf`, `murthy-koteswararao-2024...pdf`, `Recent_Trends_in_Localization_Routing_and_Security...pdf`.

### 3. Bài toán định vị trong WSNs
- Phân loại kỹ thuật định vị:
  - Định vị đo khoảng cách (Range-based): RSSI, ToA, TDoA, AoA.
  - Định vị không đo khoảng cách (Range-free): Centroid, APIT, Amorphous, **DV-Hop**.
- Bảng so sánh ưu/nhược điểm giữa các nhóm phương pháp.
- *Tài liệu tham khảo ưu tiên:* `Recent_Advances_in_WSN-Based_Indoor_Localization...pdf`, `A-Comprehensive-Review-of-Indoor-Outdoor-Localization-Solution_2022_Computer.pdf`.

### 4. Thuật toán DV-Hop truyền thống và phân tích nguồn sai số
- Trình bày chi tiết 3 giai đoạn của DV-Hop (trao đổi hop tối thiểu → tính `HopSize` và ước lượng khoảng cách → ước lượng tọa độ bằng bình phương tối thiểu / trilateration).
- Phân tích toán học các nguồn gây sai số chính: đường gấp khúc, phân bố nút không đều (mạng bất đẳng hướng), sai số tích lũy theo số hop, nhạy cảm của Least Squares.
- Tổng hợp nhanh các hướng cải tiến DV-Hop (cải tiến bước 1–2 và cải tiến bước 3).

### 5. Kết luận Chuyên đề 1
- Tóm tắt các phát hiện chính làm cơ sở chuyển tiếp sang Chuyên đề 2 (ứng dụng tối ưu hóa metaheuristic).

### Tài liệu tham khảo (chuẩn IEEE)
- *(Cập nhật khi soạn thảo, đồng bộ với `docs/tai_lieu_tham_khao.md`)*
