# CHUYÊN ĐỀ NGHIÊN CỨU 3

> **Trạng thái:** ⏳ Chưa bắt đầu (đã dựng khung sườn)  
> **Cập nhật lần cuối:** 2026-12-07  
> **Mẫu bìa gốc:** `Template/Mẫu Bìa Chuyên đề.docx`  
> **Quy cách & chống đạo văn:** Xem `docs/tao_bao_cao.md` (≤ 20% trùng lặp, trích dẫn IEEE)

---

## Thông tin bìa (dự kiến)

- **Cơ sở đào tạo:** Đại học Phenikaa — Khoa/Viện: *(điền tên Khoa/Trường CNTT)*
- **Tên chuyên đề (dự kiến):** *Thiết kế mô hình cải tiến DV-Hop kết hợp tối ưu hóa metaheuristic, xây dựng kịch bản mô phỏng và đánh giá thực nghiệm* *(cần chốt chính thức với GVHD)*
- **Chuyên ngành:** Khoa học máy tính — Mã số: `8480101`
- **Học viên:** Trần Thị Uyên — Mã số HV: *(cần điền)*
- **Giảng viên hướng dẫn:** TS. Nguyễn Thị Hạnh

---

## Khung nội dung dự kiến

### 1. Mở đầu
- Mục tiêu thiết kế thuật toán đề xuất và kế hoạch thực nghiệm kiểm chứng.

### 2. Đề xuất mô hình cải tiến DV-Hop kết hợp Metaheuristic
- Sơ đồ khối tổng thể của mô hình đề xuất.
- Cải tiến ước lượng khoảng cách / `HopSize` (Bước 2).
- Thiết kế hàm mục tiêu có trọng số và cơ chế tối ưu hóa metaheuristic cải tiến (Bước 3).
- Mã giả (Pseudocode) và phân tích độ phức tạp tính toán.

### 3. Thiết lập môi trường mô phỏng và kịch bản thực nghiệm
- Công cụ mô phỏng, cấu hình phần cứng/phần mềm, tham số mạng và tham số thuật toán (đồng bộ với `docs/code.md`).
- Các thuật toán đối chứng: DV-Hop gốc, PSO-DV-Hop, GA-DV-Hop, RRA/CTO/IDV-VVSHCO...
- Bộ chỉ số đánh giá: ALE, RMSE, Std, IQR, Coverage, Runtime.

### 4. Kết quả thực nghiệm và phân tích
- Thí nghiệm 1: Ảnh hưởng của tỷ lệ nút neo (Anchor Ratio).
- Thí nghiệm 2: Ảnh hưởng của mật độ / tổng số nút (Scalability).
- Thí nghiệm 3: Ảnh hưởng của bán kính truyền thông (`R`).
- Thí nghiệm 4: Đánh giá trên mạng bất đẳng hướng (C-shape, O-shape, vùng trống) và môi trường có nhiễu (DOI).
- Thí nghiệm 5: So sánh tốc độ hội tụ và thời gian thực thi.

### 5. Kết luận Chuyên đề 3
- Đánh giá mức độ cải thiện định lượng so với các thuật toán đối chứng và những điểm cần hoàn thiện cho Luận văn Thạc sĩ.

### Tài liệu tham khảo (chuẩn IEEE)
- *(Cập nhật khi soạn thảo, đồng bộ với `docs/tai_lieu_tham_khao.md`)*
