# CHUYÊN ĐỀ NGHIÊN CỨU 1

> **Trạng thái:** 🔄 Đang thực hiện (bản LaTeX đã hiệu đính theo góp ý rà soát, chờ GVHD góp ý)  
> **Cập nhật lần cuối:** 2026-12-08  
> **Mã nguồn chính (duy nhất):** `chuyen_de_1/latex/` — `main.tex`, `preamble.tex`, `cover.tex`, `chapters/*.tex`, `references.bib`, `figures/`, `fonts/`  
> **Bản PDF:** `chuyen_de_1/latex/main.pdf` — 28 trang, trong đó **20 trang nội dung chính** (tr. 1–20), 3 hình vẽ, 7 bảng biểu và 27 TLTK IEEE  
> **Biên dịch:** `xelatex main.tex` → `bibtex main` → `xelatex main.tex` ×2 (MiKTeX cục bộ hoặc Overleaf với Compiler = XeLaTeX)  
> **Quy cách, văn phong & chống đạo văn:** Xem `docs/tao_bao_cao.md`

> [!NOTE]
> Các bản nháp Markdown cũ (`chuyen_de_1/00_bia_va_muc_luc.md` → `07_tai_lieu_tham_khao.md`) đã được xóa ngày 2026-12-08 để giữ bản LaTeX là nguồn duy nhất. Nếu cần, có thể khôi phục từ lịch sử Git.

---

## Thông tin bìa

- **Cơ sở đào tạo:** Đại học Phenikaa (đã ẩn dòng tên Khoa/Trường trong `cover.tex`, có thể bật lại khi cần)
- **Tên chuyên đề:** *Định vị nút bằng DV-Hop trong mạng cảm biến không dây* *(cần GVHD chốt chính thức)*
- **Chuyên ngành:** Khoa học máy tính — Mã số: `8480101`
- **Học viên:** Trần Thị Uyên — MSHV: `25800121`
- **Giảng viên hướng dẫn:** TS. Nguyễn Thị Hạnh

---

## Cấu trúc Chuyên đề 1 (theo `chuyen_de_1/latex/chapters/`)

- **Danh mục từ viết tắt** (`00_viet_tat.tex`, 2 cột, 12 mục, tr. `i`)
- **Danh mục bảng, hình vẽ** (`main.tex`, gộp 1 trang: 7 bảng & 3 hình, tr. `ii`)
- **Giới thiệu chung** (`01_mo_dau.tex`, tr. 1)
- **Chương 1. Tổng quan về mạng cảm biến không dây** (`02_tong_quan_wsn.tex`, tr. 2–3)
  - 1.1. Kiến trúc nút cảm biến và mạng cảm biến không dây *(Bảng 1.1)*
  - 1.2. Vai trò của thông tin vị trí và các ràng buộc thực tế
- **Chương 2. Bài toán định vị trong mạng cảm biến không dây** (`03_bai_toan_dinh_vi.tex`, tr. 4–9)
  - 2.1. Mô hình hóa bài toán định vị 2D ($N$, $N_a$, $N_u$)
  - 2.2. Phân loại các kỹ thuật định vị *(Hình 2.1, Bảng 2.1)*
  - 2.3. Mô hình truyền sóng và mạng bất đẳng hướng *(UDG, RIM/DOI, dạng miền có vật cản; Hình 2.2, Bảng 2.2)*
  - 2.4. Chỉ số đánh giá định vị *(quy ước tập $\mathcal{U}_{\text{loc}}$; NLE, RMSE, Std, CDF, độ phủ, thời gian chạy; Bảng 2.3)*
- **Chương 3. Thuật toán DV-Hop và phân tích sai số** (`04_thuat_toan_dv_hop.tex`, tr. 10–15)
  - 3.1. Thuật toán DV-Hop truyền thống *(3 giai đoạn; phân biệt bước giải gốc và OLS đối chứng; ví dụ 5 nút; Hình 3.1, Bảng 3.1)*
  - 3.2. Các nguồn sai số của DV-Hop *(5 nguồn sai số; Bảng 3.2)*
- **Chương 4. Các nghiên cứu liên quan về cải tiến DV-Hop** (`05_huong_cai_tien.tex`, tr. 16–19)
  - 4.1. Phân loại các hướng cải tiến
  - 4.2. Cải tiến ước lượng khoảng cách và chọn nút neo
  - 4.3. Cải tiến ước lượng tọa độ
  - 4.4. Tổng hợp và nhận xét *(Bảng 4.1: 10 công trình tiêu biểu)*
- **Kết luận** (`06_ket_luan.tex`, tr. 20)
- **Tài liệu tham khảo** (`references.bib` + `IEEEtran`, 27 mục `[1]`–`[27]`, tr. 21–23)
