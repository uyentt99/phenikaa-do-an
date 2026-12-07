# Quy tắc dự án Đồ án / Luận văn Thạc sĩ (Phenikaa University)

Đây là workspace phục vụ thực hiện **Luận văn Thạc sĩ ngành Khoa học máy tính (Mã số: 8480101)** tại **Đại học Phenikaa** của học viên **Trần Thị Uyên** (GVHD dự kiến: **TS. Nguyễn Thị Hạnh**).

- **Đề tài:** *Nâng cao độ chính xác định vị trong mạng cảm biến không dây dựa trên cải tiến thuật toán DV-Hop kết hợp với các mô hình tối ưu hóa metaheuristic*.
- **Lộ trình sản phẩm dự kiến:** Đề cương (đã có) → Chuyên đề 1 → Chuyên đề 2 → Chuyên đề 3 → Luận văn Thạc sĩ cuối cùng (+ mã nguồn mô phỏng & thực nghiệm).

---

## 1. Cấu trúc thư mục chuẩn

- `AGENTS.md` — Quy tắc dự án (file này, luôn áp dụng cho toàn workspace).
- `docs/` — Hệ thống 5 tài liệu quản lý và làm việc cốt lõi:
  - `docs/quan_ly_chung.md` — Quản lý tổng thể tiến độ, cột mốc, sản phẩm, công việc cần làm và nhật ký dự án.
  - `docs/code.md` — Kiến trúc mã nguồn, môi trường chạy, chuẩn tái lập thí nghiệm và bảng theo dõi kết quả mô phỏng.
  - `docs/tai_lieu_tham_khao.md` — Danh mục toàn bộ bài báo (PDF cục bộ & danh mục trích dẫn), trạng thái đọc, tóm tắt nhanh và lỗi trích dẫn cần sửa.
  - `docs/tao_bao_cao.md` — Quy cách trình bày luận văn/chuyên đề của ĐH Phenikaa, checklist liêm chính học thuật (QĐ 2992/QĐ-ĐHP-ĐT) và quy trình xuất báo cáo.
  - `docs/huong_nghien_cuu.md` — Bài toán nghiên cứu, phân tích hạn chế DV-Hop, các hướng cải tiến với metaheuristic, bộ chỉ số đánh giá và ánh xạ sang 3 chuyên đề.
- `reports/` — Bản thảo Markdown cho các sản phẩm học thuật:
  - `reports/de_cuong.md` — Hồ sơ theo dõi & tóm tắt đề cương hiện có (`decuongts_tranthiuyen.pdf`).
  - `reports/chuyen_de_1.md` — Chuyên đề nghiên cứu 1.
  - `reports/chuyen_de_2.md` — Chuyên đề nghiên cứu 2.
  - `reports/chuyen_de_3.md` — Chuyên đề nghiên cứu 3.
  - `reports/luan_van_thac_si.md` — Bản thảo tổng hợp Luận văn Thạc sĩ cuối cùng.
- `src/` — Mã nguồn mô phỏng, thuật toán và script vẽ biểu đồ (sẽ khởi tạo ở giai đoạn cài đặt).
- `dv-hop/` — Kho bài báo PDF gốc (KHÔNG tự ý xóa hoặc sửa nội dung gốc).
- `Template/` — Biểu mẫu và quy định chính thức của Đại học Phenikaa (KHÔNG sửa file gốc).
- `decuongts_tranthiuyen.pdf` — Đề cương dự tuyển gốc (KHÔNG sửa file gốc).

---

## 2. Quy tắc BẮT BUỘC cập nhật tài liệu thường xuyên

Mọi thay đổi trong dự án **bắt buộc phải được đồng bộ ngay lập tức** vào hệ thống `docs/` trước khi kết thúc phiên làm việc. Không để tài liệu bị lỗi thời so với trạng thái thực tế của mã nguồn, bài báo hay bản thảo.

### Ma trận kích hoạt cập nhật (Trigger → Tài liệu phải cập nhật)

| Khi có hoạt động / thay đổi | Tài liệu BẮT BUỘC cập nhật |
| :--- | :--- |
| Hoàn thành công việc, đổi trạng thái chuyên đề/đồ án, thêm/sửa mốc thời gian | `docs/quan_ly_chung.md` |
| Khởi tạo, chỉnh sửa mã nguồn, thay đổi tham số thuật toán hoặc chạy thí nghiệm mới | `docs/code.md` + `docs/quan_ly_chung.md` |
| Tải thêm PDF, đọc/tóm tắt bài báo, thêm trích dẫn mới hoặc sửa lỗi trích dẫn | `docs/tai_lieu_tham_khao.md` |
| Chốt hướng cải tiến, thay đổi công thức hàm mục tiêu, giả thuyết hoặc kịch bản thử nghiệm | `docs/huong_nghien_cuu.md` |
| Cập nhật quy định trường, định dạng báo cáo hoặc tiến độ soạn thảo các chuyên đề/luận văn | `docs/tao_bao_cao.md` + file tương ứng trong `reports/` + `docs/quan_ly_chung.md` |

### Chuẩn ghi nhận khi cập nhật

1. **Ngày cập nhật:** Luôn cập nhật trường `Cập nhật lần cuối: YYYY-MM-DD` ở đầu mỗi file `docs/*.md` khi chỉnh sửa.
2. **Nhật ký thay đổi (Changelog):** Ghi tối thiểu 1 dòng vào mục Nhật ký cập nhật của `docs/quan_ly_chung.md` sau mỗi phiên có thay đổi đáng kể.
3. **Ký hiệu trạng thái thống nhất:**
   - `✅ Hoàn thành`
   - `🔄 Đang thực hiện`
   - `⏳ Chưa bắt đầu`
   - `⚠️ Cần xử lý`
4. **Đường dẫn tương đối:** Trong nội dung Markdown, ưu tiên dùng đường dẫn tương đối tính từ thư mục gốc dự án để dễ di chuyển và quản lý phiên bản.

---

## 3. Quy tắc viết báo cáo & liêm chính học thuật (Đại học Phenikaa)

- **Kiểm tra trùng lặp (QĐ 2992/QĐ-ĐHP-ĐT):** Tỷ lệ trùng lặp tổng thể bắt buộc **≤ 20%**. Tuyệt đối không sao chép nguyên văn không trích dẫn, không dịch nguyên xi không ghi nguồn, không dùng thủ thuật đánh lừa phần mềm kiểm tra trùng lặp, không chép nội dung AI tạo sinh không hợp lệ.
- **Chuẩn trích dẫn:** Thống nhất dùng chuẩn **IEEE** (`[1]`, `[2, 5]`, `[2-4]`), đánh số theo thứ tự xuất hiện trong văn bản, khớp 1-1 với danh mục Tài liệu tham khảo.
- **Quy cách luận văn khối Kỹ thuật – KHUD:** Khổ A4, font Times New Roman cỡ 13 (Unicode), dãn dòng 1,5 lines; lề trên 3,5 cm, dưới 3,0 cm, trái 3,5 cm, phải 2,0 cm; độ dài phần nội dung chính 50–70 trang; đánh số bảng/hình theo chương (tên Bảng phía trên, tên Hình phía dưới); tiếng Việt thống nhất trong hình vẽ (trừ thuật ngữ chuyên ngành).
- **Phong cách hành văn & đặt tiêu đề cá nhân:** Khi soạn thảo Chuyên đề 1–3 và Luận văn, bắt buộc tuân thủ hướng dẫn tại **Mục 6 của `docs/tao_bao_cao.md`** (rút ra từ `DATN-BK-20202-TranThiUyen.zip` và `decuongts_tranthiuyen.pdf`: tiêu đề ngắn gọn trực diện, văn xuôi mạch lạc từ gốc đến chi tiết có câu chuyển ý, thống nhất thuật ngữ *miền quan tâm*, *trạm thu phát*, *nút neo*, *nút chưa biết*).

---

## 4. Quy tắc mã nguồn & thực nghiệm

- **Khả năng tái lập (Reproducibility):** Mọi thí nghiệm mô phỏng phải cố định `random seed`, lưu rõ cấu hình mạng (kích thước vùng, số nút, tỷ lệ nút neo, bán kính truyền thông `R`, dạng topo mạng, nhiễu, số lần chạy lặp Monte Carlo).
- **Bộ chỉ số đánh giá chuẩn:** Mỗi thí nghiệm cần ghi nhận tối thiểu sai số định vị chuẩn hóa / RMSE (`ALE`/`RMSE`), độ lệch chuẩn (`Std`), độ phủ định vị (`Coverage`), thời gian chạy (`Runtime`) và so sánh trực tiếp với DV-Hop gốc + ít nhất 2–3 thuật toán đối chứng (như PSO-DV-Hop, GA-DV-Hop, RRA/CTO/IDV-VVSHCO...).
- **Tách biệt dữ liệu:** Không trộn mã nguồn, dữ liệu đầu ra thô và hình vẽ báo cáo; lưu tách rõ `src/`, `results/` (hoặc `outputs/`) khi bắt đầu cài đặt.

---

## 5. Quy tắc Git & Compact Changelog

- **Chỉ commit khi người dùng yêu cầu:** KHÔNG tự động chạy `git commit` sau mỗi lần sửa đổi nhỏ. Chỉ thực hiện `git commit` khi người dùng chủ động yêu cầu (ví dụ: *"commit đi"*, *"lưu git nhé"*).
- **Theo dõi tài liệu tham khảo trong Git:** Thư mục `dv-hop/01_surveys/`, `dv-hop/02_classic_baselines/`, `dv-hop/03_recent_2023_2026/` được Git theo dõi để dễ dàng truy vết tài liệu mới thêm vào (`git status` / `git log`). Thư mục `dv-hop/99_archive_offtopic_duplicate/` và các file nén `*.zip` vẫn nằm trong `.gitignore`.
- **Compact Changelog khi commit:**
  - Trong quá trình làm việc trước khi commit, ghi nhận các cập nhật chi tiết vào mục Nhật ký (Changelog) của `docs/quan_ly_chung.md`.
  - Khi người dùng yêu cầu `git commit`, **bắt buộc gộp (compact) các dòng Changelog nhỏ cùng đợt/chưa commit thành 1 dòng tóm tắt ngắn gọn, súc tích** đại diện cho đúng commit đó trước khi `git add` & `git commit`.

---

## 6. Quy tắc bảo vệ tệp gốc

- Không xóa, đổi tên hoặc ghi đè các tệp gốc trong `Template/`, `dv-hop/` và `decuongts_tranthiuyen.pdf` nếu người dùng chưa yêu cầu rõ ràng.
- Khi phát hiện file trùng lặp (ví dụ `kanwar2020.pdf` có mặt ở cả `dv-hop/` và `dv-hop/trend/`) hoặc file ngoài phạm vi đề tài, chỉ **ghi chú rõ trong `docs/tai_lieu_tham_khao.md`**, không tự ý xóa.
