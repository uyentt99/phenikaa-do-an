# Quản lý chung Dự án Đồ án / Luận văn Thạc sĩ

> **Cập nhật lần cuối:** 2026-12-08  
> **Quy tắc dự án:** Xem [AGENTS.md](../AGENTS.md)

---

## 1. Thông tin chung đề tài

| Hạng mục                           | Thông tin                                                                                                                                                                                                                    |
| :--------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Cơ sở đào tạo**                  | Đại học Phenikaa (Phenikaa University)                                                                                                                                                                                       |
| **Trình độ**                       | Thạc sĩ (dự tuyển 09/2025)                                                                                                                                                                                                   |
| **Chuyên ngành**                   | Khoa học máy tính — Mã số: `8480101`                                                                                                                                                                                         |
| **Học viên**                       | Trần Thị Uyên (MSHV: `25800121`)                                                                                                                                                                                             |
| **GVHD (dự kiến)**                 | TS. Nguyễn Thị Hạnh                                                                                                                                                                                                          |
| **Tên đề tài**                     | Nâng cao độ chính xác định vị trong mạng cảm biến không dây dựa trên cải tiến thuật toán DV-Hop kết hợp với các mô hình tối ưu hóa metaheuristic                                                                             |
| **Bài toán & Thực nghiệm đã chốt** | Bài toán chuẩn **2D Anisotropic + RIM** (so sánh trực diện 1-1 với SOTA 2024–2026) • Quy mô thực nghiệm **Option E2** (chuẩn Q1/Q2: 50 Monte Carlo, $100\times 100$ & $200\times 200$, Full Ablation 8 tổ hợp, CDF/Friedman) |
| **Nguồn đề cương gốc**             | `decuongts_tranthiuyen.pdf` (23 trang)                                                                                                                                                                                       |

---

## 2. Bản đồ tài liệu dự án

### Hệ thống tài liệu quản lý (`docs/`)

- **Quản lý chung:** `docs/quan_ly_chung.md` (file này)
- **Mã nguồn & mô phỏng:** `docs/code.md`
- **Tài liệu tham khảo:** `docs/tai_lieu_tham_khao.md`
- **Quy cách & tạo báo cáo:** `docs/tao_bao_cao.md`
- **Hướng nghiên cứu, đề xuất bài toán & baseline:** `docs/huong_nghien_cuu.md`

### Hệ thống sản phẩm học thuật (`reports/`)

| Sản phẩm                  | File bản thảo / Hồ sơ                                    | Trạng thái        | Ghi chú                                                                                                                                                                                                                                 |
| :------------------------ | :------------------------------------------------------- | :---------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Đề cương nghiên cứu**   | `reports/de_cuong.md` (gốc: `decuongts_tranthiuyen.pdf`) | ✅ Hoàn thành     | Đã có bản PDF 23 trang (09/2025); cần lưu ý 2 lỗi nhỏ về trích dẫn khi đưa vào luận văn                                                                                                                                                 |
| **Chuyên đề 1**           | `reports/chuyen_de_1.md` & `chuyen_de_1/latex/`          | 🔄 Đang thực hiện | Đã làm rõ phạm vi mạng tĩnh đa bước nhảy và thêm Hình 1.2 về các cấu hình mạng; mô hình 2D và cách đánh giá đã đồng bộ với hướng nghiên cứu. Bản PDF có **23 trang nội dung chính** trong 31 trang, gồm 6 hình, 7 bảng và 29 TLTK. Chờ GVHD góp ý. |
| **Chuyên đề 2**           | `reports/chuyen_de_2.md`                                 | ⏳ Chưa bắt đầu   | Đã cập nhật khung sườn (~25–30 tr.): Metaheuristic đơn/đa mục tiêu & mổ xẻ SOTA 2018–2026 trên 2D Anisotropic + RIM                                                                                                                     |
| **Chuyên đề 3**           | `reports/chuyen_de_3.md`                                 | ⏳ Chưa bắt đầu   | Đã cập nhật khung sườn (~25–35 tr.): Kiến trúc 3 tầng (P1/P2/P3), baseline B2/B3 & thực nghiệm chuẩn Option E2                                                                                                                          |
| **Luận văn Thạc sĩ cuối** | `reports/luan_van_thac_si.md`                            | ⏳ Chưa bắt đầu   | Đã đồng bộ khung sườn 50–70 trang chuẩn KT-KHUD ĐH Phenikaa với 3 Chuyên đề & Option E2 (gồm Ablation + thống kê)                                                                                                                       |
| **Mã nguồn mô phỏng**     | `src/` (chưa khởi tạo)                                   | ⏳ Chưa bắt đầu   | Chưa có file code nào trong workspace; xem chi tiết tại `docs/code.md`                                                                                                                                                                  |

---

## 3. Lộ trình tổng thể (theo Đề cương dự tuyển)

| Giai đoạn       | Thời gian dự kiến | Mục tiêu chính                                                                            | Trạng thái hiện tại                                             |
| :-------------- | :---------------- | :---------------------------------------------------------------------------------------- | :-------------------------------------------------------------- |
| **Giai đoạn 1** | 10/2025 – 12/2025 | Khảo sát tài liệu và xác định bài toán nghiên cứu                                         | 🔄 Đang thực hiện (đã có đề cương + 17 PDF cục bộ + 1 file zip) |
| **Giai đoạn 2** | 01/2026 – 04/2026 | Nghiên cứu mô hình và thiết kế thuật toán (hàm mục tiêu, cải tiến DV-Hop + metaheuristic) | ⏳ Chưa bắt đầu                                                 |
| **Giai đoạn 3** | 05/2026 – 08/2026 | Cài đặt, mô phỏng và thu thập dữ liệu thực nghiệm                                         | ⏳ Chưa bắt đầu                                                 |
| **Giai đoạn 4** | 09/2026 – 12/2026 | Phân tích, so sánh và đánh giá hiệu quả                                                   | ⏳ Chưa bắt đầu                                                 |
| **Giai đoạn 5** | 01/2027 – 06/2027 | Hoàn thiện luận văn, kiểm tra trùng lặp (≤ 20%) và bảo vệ                                 | ⏳ Chưa bắt đầu                                                 |

---

## 4. Hiện trạng tài nguyên trong workspace

- **Đề cương gốc:** `decuongts_tranthiuyen.pdf` (đã rà soát toàn bộ 23 trang, 45 tài liệu tham khảo).
- **Biểu mẫu & quy định (`Template/`):**
  - `Template/Cau truc, hinh thuc luan van ThS KT-KHUD (1).pdf` — Quy định cấu trúc và hình thức luận văn ThS khối Kỹ thuật – KHUD.
  - `Template/2992. (300726) QĐ ban hành Quy định về trích dẫn và kiểm tra trùng lặp dữ liệu trong đào tạo ThS, TS (1).pdf` — Quy định trích dẫn & kiểm tra trùng lặp ≤ 20%.
  - `Template/Mẫu Bìa Chuyên đề.docx` — Mẫu bìa cho Chuyên đề 1, 2, 3.
  - `Template/764_QĐban hành Quy định mức lệ phí gia hạn đào tạo bậc sau đại học đối với khóa TS từ năm 2024.pdf` — Văn bản hành chính (áp dụng khóa TS, tham khảo thêm).
- **Kho bài báo (`dv-hop/`):** Đã chuẩn hóa tên & phân loại hoàn chỉnh thành 4 thư mục (`01_surveys/`: 5 PDF + 1 zip; `02_classic_baselines/`: 12 PDF; `03_recent_2023_2026/`: 14 PDF SOTA 2023–2026 — tổng **31 bài lõi** phủ đều B1/B2/B3; `99_archive_offtopic_duplicate/`: 3 PDF trùng/ngoài phạm vi). Các thư mục `01`–`03` đã được mở theo dõi trong Git.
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

| Ngày       | Nội dung thay đổi                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Người/Agent thực hiện |
| :--------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------- |
| 2026-12-07 | Khởi tạo bộ quy tắc dự án (`AGENTS.md`), 5 tài liệu quản lý trong `docs/`, 5 file sản phẩm học thuật trong `reports/`; quét toàn bộ đề cương, biểu mẫu `Template/` và kho bài báo `dv-hop/` để cập nhật tình hình hiện tại.                                                                                                                                                                                                                                                                                                                                                                                     | Antigravity           |
| 2026-12-07 | Khởi tạo kho lưu trữ Git cục bộ, tạo `.gitignore` (loại trừ PDF/ZIP/Template nặng và cache) và tạo commit đầu tiên cho toàn bộ tài liệu dự án.                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Antigravity           |
| 2026-12-08 | Rà soát sâu kho PDF `dv-hop/` & 45 TLTK đề cương, khảo sát xu hướng 2024–2026, chuẩn hóa tên 16/17 file PDF trong `dv-hop/`, cập nhật phân tích khả thi & 3 mũi nhọn đề xuất (B1/B2/B3) vào `docs/huong_nghien_cuu.md` và `docs/tai_lieu_tham_khao.md`.                                                                                                                                                                                                                                                                                                                                                         | Antigravity           |
| 2026-12-08 | Quét OpenAlex lọc 13 bài baseline 2023–2026 + bài gốc 2003; tải tự động thành công 3 bài Open Access vào `dv-hop/recent/` và cập nhật danh sách DOI cần tải bổ sung trong `docs/tai_lieu_tham_khao.md`.                                                                                                                                                                                                                                                                                                                                                                                                         | Antigravity           |
| 2026-12-08 | Ghi nhận thêm 4 bài mới tải (`2023_Wu`, `2024_WangP`, `2025_Rehman`, `2026_Khan`), chuẩn hóa lại cấu trúc `dv-hop/` thành 4 thư mục (`01_surveys`, `02_classic_baselines`, `03_recent_2023_2026`, `99_archive_offtopic_duplicate`) và cập nhật toàn bộ `docs/tai_lieu_tham_khao.md`.                                                                                                                                                                                                                                                                                                                            | Antigravity           |
| 2026-12-08 | Bổ sung 10 bài báo mới (nâng kho lên 31 bài lõi phủ đủ 3 hướng B1/B2/B3), lưu Abstract gốc của `Yang 2026 (MEGA-DV-Hop)` & `Afizudeen 2025 (DAPA-QCOA)`, mở theo dõi `dv-hop/01..03` trong Git và thêm quy tắc chỉ commit khi yêu cầu + compact Changelog trong `AGENTS.md`.                                                                                                                                                                                                                                                                                                                                    | Antigravity           |
| 2026-12-08 | Trích xuất & phân tích toàn văn 26 bài báo kỹ thuật lõi; chốt phạm vi bài toán chuẩn **2D Anisotropic + RIM** và quy mô thực nghiệm **Option E2**; gộp toàn bộ phương án thuật toán (`P1–P3`) & gói baseline 2023–2026 (`B1–B3`) vào `docs/huong_nghien_cuu.md` và đồng bộ `docs/code.md`, `docs/quan_ly_chung.md`.                                                                                                                                                                                                                                                                                             | Antigravity           |
| 2026-12-08 | Cập nhật đồng bộ khung sườn `reports/` theo 2D Anisotropic + RIM & Option E2; lưu quy chuẩn giọng văn/tiêu đề cá nhân vào `docs/tao_bao_cao.md` (Mục 6) & `AGENTS.md`; hoàn thiện bản thảo chi tiết Chuyên đề 1 tại `chuyen_de_1/` (`00`–`07` + `references.bib`, 4 phần chính, 27 TLTK IEEE, kiểm chứng 3 vòng).                                                                                                                                                                                                                                                                                               | Antigravity           |
| 2026-12-08 | Dựng và hiệu đính hoàn chỉnh bản LaTeX Chuyên đề 1 tại `chuyen_de_1/latex/` (XeLaTeX + Times New Roman 13pt + IEEEtran, biên dịch sạch `main.pdf` 28 trang tổng / 20 trang nội dung chính, Danh mục từ viết tắt 2 cột 12 mục, gộp Danh mục bảng & hình vẽ 1 trang, 3 hình cốt lõi, 7 bảng, 27 TLTK IEEE); xóa các bản nháp `.md` cũ, cập nhật `.gitignore`, `reports/chuyen_de_1.md` và hệ thống `docs/`. | Antigravity & Codex |
| 2026-12-08 | Hiệu đính Chuyên đề 1: rút phần dẫn nhập và kiến thức nền, chuẩn hóa mô hình RIM và chỉ số E2, làm rõ hộp bao Min–Max và nghiệm đối xứng, cập nhật Hình 4.1 và Bảng 4.1. Xuất PDF 30 trang (22 trang nội dung chính, 29 tài liệu tham khảo), đồng bộ hồ sơ nghiên cứu và Chuyên đề 2–3. | Antigravity & Codex |
| 2026-12-08 | Viết lại Giới thiệu chung và Chương 1 của Chuyên đề 1, bổ sung Hình 1.2 và làm rõ mạch từ kết nối mạng đến sai số và độ phủ định vị. Xuất PDF 31 trang, gồm 23 trang nội dung chính, và đồng bộ hồ sơ báo cáo. | Codex |
