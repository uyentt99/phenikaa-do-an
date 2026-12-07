# Quản lý chung Dự án Đồ án / Luận văn Thạc sĩ

> **Cập nhật lần cuối:** 2026-12-07  
> **Quy tắc dự án:** Xem [AGENTS.md](../AGENTS.md)

---

## 1. Thông tin chung đề tài

| Hạng mục | Thông tin |
| :--- | :--- |
| **Cơ sở đào tạo** | Đại học Phenikaa (Phenikaa University) |
| **Trình độ** | Thạc sĩ (dự tuyển 09/2025) |
| **Chuyên ngành** | Khoa học máy tính — Mã số: `8480101` |
| **Học viên** | Trần Thị Uyên |
| **GVHD (dự kiến)** | TS. Nguyễn Thị Hạnh |
| **Tên đề tài** | Nâng cao độ chính xác định vị trong mạng cảm biến không dây dựa trên cải tiến thuật toán DV-Hop kết hợp với các mô hình tối ưu hóa metaheuristic |
| **Nguồn đề cương gốc** | `decuongts_tranthiuyen.pdf` (23 trang) |

---

## 2. Bản đồ tài liệu dự án

### Hệ thống tài liệu quản lý (`docs/`)
- **Quản lý chung:** `docs/quan_ly_chung.md` (file này)
- **Mã nguồn & mô phỏng:** `docs/code.md`
- **Tài liệu tham khảo:** `docs/tai_lieu_tham_khao.md`
- **Quy cách & tạo báo cáo:** `docs/tao_bao_cao.md`
- **Hướng nghiên cứu:** `docs/huong_nghien_cuu.md`

### Hệ thống sản phẩm học thuật (`reports/`)
| Sản phẩm | File bản thảo / Hồ sơ | Trạng thái | Ghi chú |
| :--- | :--- | :--- | :--- |
| **Đề cương nghiên cứu** | `reports/de_cuong.md` (gốc: `decuongts_tranthiuyen.pdf`) | ✅ Hoàn thành | Đã có bản PDF 23 trang (09/2025); cần lưu ý 2 lỗi nhỏ về trích dẫn khi đưa vào luận văn |
| **Chuyên đề 1** | `reports/chuyen_de_1.md` | ⏳ Chưa bắt đầu | Đã tạo khung sườn: Tổng quan WSNs và định vị dựa trên DV-Hop |
| **Chuyên đề 2** | `reports/chuyen_de_2.md` | ⏳ Chưa bắt đầu | Đã tạo khung sườn: Tối ưu hóa metaheuristic và ứng dụng cải tiến DV-Hop |
| **Chuyên đề 3** | `reports/chuyen_de_3.md` | ⏳ Chưa bắt đầu | Đã tạo khung sườn: Đề xuất mô hình cải tiến, mô phỏng & đánh giá thực nghiệm |
| **Luận văn Thạc sĩ cuối** | `reports/luan_van_thac_si.md` | ⏳ Chưa bắt đầu | Đã tạo khung sườn chuẩn khối KT-KHUD ĐH Phenikaa (50–70 trang) |
| **Mã nguồn mô phỏng** | `src/` (chưa khởi tạo) | ⏳ Chưa bắt đầu | Chưa có file code nào trong workspace; xem chi tiết tại `docs/code.md` |

---

## 3. Lộ trình tổng thể (theo Đề cương dự tuyển)

| Giai đoạn | Thời gian dự kiến | Mục tiêu chính | Trạng thái hiện tại |
| :--- | :--- | :--- | :--- |
| **Giai đoạn 1** | 10/2025 – 12/2025 | Khảo sát tài liệu và xác định bài toán nghiên cứu | 🔄 Đang thực hiện (đã có đề cương + 17 PDF cục bộ + 1 file zip) |
| **Giai đoạn 2** | 01/2026 – 04/2026 | Nghiên cứu mô hình và thiết kế thuật toán (hàm mục tiêu, cải tiến DV-Hop + metaheuristic) | ⏳ Chưa bắt đầu |
| **Giai đoạn 3** | 05/2026 – 08/2026 | Cài đặt, mô phỏng và thu thập dữ liệu thực nghiệm | ⏳ Chưa bắt đầu |
| **Giai đoạn 4** | 09/2026 – 12/2026 | Phân tích, so sánh và đánh giá hiệu quả | ⏳ Chưa bắt đầu |
| **Giai đoạn 5** | 01/2027 – 06/2027 | Hoàn thiện luận văn, kiểm tra trùng lặp (≤ 20%) và bảo vệ | ⏳ Chưa bắt đầu |

---

## 4. Hiện trạng tài nguyên trong workspace

- **Đề cương gốc:** `decuongts_tranthiuyen.pdf` (đã rà soát toàn bộ 23 trang, 45 tài liệu tham khảo).
- **Biểu mẫu & quy định (`Template/`):**
  - `Template/Cau truc, hinh thuc luan van ThS KT-KHUD (1).pdf` — Quy định cấu trúc và hình thức luận văn ThS khối Kỹ thuật – KHUD.
  - `Template/2992. (300726) QĐ ban hành Quy định về trích dẫn và kiểm tra trùng lặp dữ liệu trong đào tạo ThS, TS (1).pdf` — Quy định trích dẫn & kiểm tra trùng lặp ≤ 20%.
  - `Template/Mẫu Bìa Chuyên đề.docx` — Mẫu bìa cho Chuyên đề 1, 2, 3.
  - `Template/764_QĐban hành Quy định mức lệ phí gia hạn đào tạo bậc sau đại học đối với khóa TS từ năm 2024.pdf` — Văn bản hành chính (áp dụng khóa TS, tham khảo thêm).
- **Kho bài báo (`dv-hop/`):**
  - `dv-hop/` gồm 10 file PDF (trong đó 8 bài trực tiếp về DV-Hop/PSO/RRA/CTO/Neural Dynamics/VVSHCO và 2 bài UAV-NOMA ngoài trọng tâm).
  - `dv-hop/trend/` gồm 7 file PDF (trong đó `kanwar2020.pdf` trùng với `dv-hop/kanwar2020.pdf`) và 1 file nén `ScienceDirect_articles_24Sep2025_09-43-02.099.zip` (chứa 6 PDF, trong đó 1 bài tổng quan định vị Indoor/Outdoor 2022 liên quan trực tiếp).
- **Mã nguồn (`src/`):** Chưa có mã nguồn mô phỏng nào.

---

## 5. Việc cần làm tiếp theo (Next Actions)

1. ⚠️ **Chốt tên chính thức của Chuyên đề 1, 2, 3** với GVHD (TS. Nguyễn Thị Hạnh) và cập nhật tiêu đề vào `reports/chuyen_de_1.md`, `2`, `3`.
2. 🔄 **Đọc sâu & tóm tắt có cấu trúc** nhóm bài báo lõi trong `dv-hop/` (`chen-zhang-2012.pdf`, `PSO_2018.pdf`, `kanwar2020.pdf`, `mohanta2021.pdf`, `liu2022.pdf`, `zhong_2024.pdf`, `DV-HOP.pdf`, `Application_Research-2024.pdf`) và cập nhật bảng trong `docs/tai_lieu_tham_khao.md`.
3. ⏳ **Soạn thảo Chuyên đề 1** dựa trên nền tảng mục 1–2 của đề cương và các bài tổng quan 2024–2025 (`Vishwas 2025`, `Ahmad 2024`, `Kandris 2024`).
4. ⏳ **Khởi tạo môi trường code (`src/`)** và cài đặt baseline **DV-Hop gốc** + **PSO-DV-Hop** để kiểm chứng thiết lập mô phỏng.
5. ⚠️ **Xử lý 2 lỗi trích dẫn còn tồn từ đề cương** (trùng `[3]`/`[28]` và chuỗi thô `[Recent Trends, 2025]`) khi chuyển nội dung sang Chuyên đề 1 & Luận văn.

---

## 6. Nhật ký cập nhật (Changelog)

| Ngày | Nội dung thay đổi | Người/Agent thực hiện |
| :--- | :--- | :--- |
| 2026-12-07 | Khởi tạo bộ quy tắc dự án (`AGENTS.md`), 5 tài liệu quản lý trong `docs/`, 5 file sản phẩm học thuật trong `reports/`; quét toàn bộ đề cương, biểu mẫu `Template/` và kho bài báo `dv-hop/` để cập nhật tình hình hiện tại. | Antigravity |
| 2026-12-07 | Khởi tạo kho lưu trữ Git cục bộ, tạo `.gitignore` (loại trừ PDF/ZIP/Template nặng và cache) và tạo commit đầu tiên cho toàn bộ tài liệu dự án. | Antigravity |
