# CHUYÊN ĐỀ NGHIÊN CỨU 1

> **Trạng thái:** 🔄 Đang thực hiện (đã đồng bộ mô hình mạng và cách đánh giá với hướng nghiên cứu, chờ GVHD góp ý)\
> **Cập nhật lần cuối:** 2026-12-08  
> **Mã nguồn chính (duy nhất):** `chuyen_de_1/latex/` — `main.tex`, `preamble.tex`, `cover.tex`, `chapters/*.tex`, `references.bib`, `figures/`, `fonts/`  
> **Bản PDF:** `chuyen_de_1/latex/main.pdf` — 31 trang, trong đó **23 trang nội dung chính** (tr. 1–23), 6 hình vẽ, 7 bảng và 29 tài liệu tham khảo IEEE\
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
- **Danh mục bảng, hình vẽ** (`main.tex`, gộp 1 trang: 7 bảng & 6 hình, tr. `ii`)
- **Giới thiệu chung** (`01_mo_dau.tex`, tr. 1) *(vai trò của thông tin vị trí, cơ chế và nguồn sai số của DV-Hop, phạm vi chuyên đề)*
- **Chương 1. Tổng quan về mạng cảm biến không dây** (`02_tong_quan_wsn.tex`, tr. 2–4)
  - 1.1. Cấu trúc và hoạt động của mạng cảm biến không dây *(Hình 1.1, Bảng 1.1, Hình 1.2 và phạm vi mạng tĩnh đa bước nhảy)*
  - 1.2. Nhu cầu và thách thức định vị *(ví dụ nút đo độ ẩm, năng lượng chuyển tiếp, thay đổi đường đến nút neo, sai số và độ phủ định vị)*
- **Chương 2. Bài toán định vị trong mạng cảm biến không dây** (`03_bai_toan_dinh_vi.tex`, tr. 5–11)
  - 2.1. Mô hình hóa bài toán định vị 2D ($N$, $N_a$, $N_u$)
  - 2.2. Phân loại các kỹ thuật định vị *(Hình 2.1, Bảng 2.1)*
  - 2.3. Mô hình truyền sóng và mạng bất đẳng hướng *(biến thể RIM theo bán kính, ảnh hưởng của vật cản và quy tắc liên kết hai chiều; Hình 2.2, Bảng 2.2)*
  - 2.4. Chỉ số đánh giá định vị *(quy ước tập $\mathcal{U}_{\text{loc}}$, bộ chỉ số và cách đối chiếu các kịch bản E2; Bảng 2.3)*
- **Chương 3. Thuật toán DV-Hop và phân tích sai số** (`04_thuat_toan_dv_hop.tex`, tr. 12–17)
  - 3.1. Thuật toán DV-Hop truyền thống *(3 giai đoạn; phân biệt bước giải gốc và OLS đối chứng; ví dụ 5 nút; Hình 3.1, Bảng 3.1)*
  - 3.2. Các nguồn sai số của DV-Hop *(5 nguồn sai số và ví dụ hình học về nghiệm đối xứng; Bảng 3.2)*
- **Chương 4. Các nghiên cứu liên quan về cải tiến DV-Hop** (`05_huong_cai_tien.tex`, tr. 18–22)
  - 4.1. Phân loại các hướng cải tiến *(Hình 4.1)*
  - 4.2. Cải tiến ước lượng khoảng cách và chọn nút neo *(điều kiện dùng hộp bao Min–Max và phương án khi giao rỗng)*
  - 4.3. Cải tiến ước lượng tọa độ *(tách 4 tiểu mục 4.3.1–4.3.4)*
  - 4.4. Tổng hợp và nhận xét *(Bảng 4.1 đối chiếu 15 công trình theo giai đoạn cải tiến và kịch bản)*
- **Kết luận** (`06_ket_luan.tex`, tr. 23)
- **Tài liệu tham khảo** (`references.bib` + `IEEEtran`, 29 mục `[1]`–`[29]`, tr. 24–26)
