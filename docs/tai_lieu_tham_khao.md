# Quản lý Tài liệu Tham khảo (Literature Review)

> **Cập nhật lần cuối:** 2026-12-08  
> **Chuẩn trích dẫn áp dụng:** IEEE (`[1]`, `[2, 5]`, `[2-4]`, sắp xếp theo thứ tự xuất hiện — theo QĐ 2992/QĐ-ĐHP-ĐT).  
> **Quy ước đặt tên PDF trong `dv-hop/`:** `YYYY_TacGiaDau_ChuDeNgan.pdf`

---

## 1. Cấu trúc phân loại thư mục `dv-hop/` (đã chuẩn hóa)

```text
dv-hop/
├── 01_surveys/                     # 5 PDF tổng quan (2024–2025) + 1 zip (Asaad 2022)
├── 02_classic_baselines/           # 12 PDF nền tảng & đối chứng kinh điển (2003–2022) — đã có gốc Niculescu 2003, Chen 2008/2012, PSO, DE, NSGA-II, RRA, CTO, FruitFly, ND!
├── 03_recent_2023_2026/            # 14 PDF SOTA gần đây (2023–2026) — phủ đủ cả 3 mũi nhọn B1, B2, B3!
└── 99_archive_offtopic_duplicate/  # 1 bản trùng + 2 bài UAV-NOMA ngoài phạm vi (lưu trữ, bỏ qua trong Git)
```

- **Tổng kho cục bộ hiện có:** **34 file PDF** + **1 file zip** (trong đó **31 bài lõi trực tiếp phục vụ luận văn**, gồm 5 survey, 12 baseline kinh điển và 14 bài SOTA 2023–2026 — đều đã được Git theo dõi).
- **Lỗi trích dẫn phát hiện trong Đề cương gốc (`decuongts_tranthiuyen.pdf`) cần sửa khi biên soạn Chuyên đề/Luận văn:**
  - `[3]` và `[28]` bị trùng lặp cùng bài Vishwas & Ramesh (2025).
  - Mục 2.1.3b (trang 6) còn sót trích dẫn thô `[Recent Trends, 2025]`.
- **Đối chiếu với bản PDF Chuyên đề 1 ngày 2026-12-08.** Vishwas & Ramesh xuất hiện một lần ở `[3]` và bản chuyên đề dùng trích dẫn số. Nếu giữ Hình 1.2 và hai ảnh trong Hình 2.2, ghi lại nguồn gốc của các ảnh đã xuất hiện ở Hình 1–3 của đề cương, xác minh nguồn ban đầu hoặc ghi rõ hình do học viên vẽ nếu có căn cứ.
- **Nguồn đối chứng trong Chuyên đề 1.** Chương 3 phân biệt bước giải tọa độ bằng Taylor lặp của Niculescu và Nath với bản triển khai dùng bình phương tối thiểu tuyến tính. Bảng 4.1 ghi miền thử nghiệm của Song và cộng sự (vuông, C, S) và Wang và cộng sự 2019 (ngẫu nhiên, C, O, X). Mục Wang và cộng sự 2024 dùng thông tin [bản tạp chí IEEE](https://doi.org/10.1109/JIOT.2024.3404492). Khan và cộng sự 2026 được dẫn về định vị nút yếu bằng tối ưu bầy đàn lượng tử.
- **Nguồn RIM trong Chuyên đề 1.** Zhou, He, Krishnamurthy và Stankovic (2006), *ACM Transactions on Sensor Networks*, 2(2), tr. 221–262, dùng hệ số truy hồi theo góc để điều chỉnh suy hao đường truyền. Chuyên đề áp dụng nguyên tắc truy hồi vào bán kính để dựng đồ thị kết nối. Kanwar và Kumar (§5) và Sun và cộng sự (§6) dùng dạng bán kính hiệu dụng biến thiên theo hệ số ngẫu nhiên. [Bài báo của Zhou và cộng sự](https://doi.org/10.1145/1149283.1149287)
- **Đã hiệu đính Bảng 4.1 của Chuyên đề 1 theo bài báo gốc.** Yıldız 2025 giữ nguyên hai giai đoạn đầu và dùng FHO ở giai đoạn giải tọa độ. Bài thử bốn cấu hình gồm ngẫu nhiên, miền tròn, lưới vuông và miền chữ S (§4–5). Liu và cộng sự 2023 gọi thuật toán là IMSSA-DV-Hop (§3.6). Niculescu và Nath 2003 mô phỏng trên mạng phân bố đều và mạng dạng chữ C (§4, Hình 4–5).
- **Nguồn hộp bao Min–Max trong Chuyên đề 1.** Langendoen và Reijers (2003), *Computer Networks*, 43(4), tr. 499–518, trình bày phép lấy giao các hộp quanh nút neo và dùng tâm giao làm ước lượng tọa độ (§2.3.2). Chuyên đề xét dùng hộp này để giới hạn miền tìm kiếm. [Bài báo của Langendoen và Reijers](https://doi.org/10.1016/S1389-1286(03)00356-6)

---

## 2. Nhóm `dv-hop/01_surveys/` — Bài Tổng quan & Xu hướng (2022–2025)

| STT | File cục bộ                                                                   | Tác giả & Năm                           | Tạp chí                    | Khớp Đề cương          | Vai trò sử dụng                                                                                        |
| :-- | :---------------------------------------------------------------------------- | :-------------------------------------- | :------------------------- | :--------------------- | :----------------------------------------------------------------------------------------------------- |
| 1   | `dv-hop/01_surveys/2025_Vishwas_Survey-WSN-Localization-Routing-Security.pdf` | H. N. Vishwas, T. K. Ramesh (2025)      | _IEEE Access_ (23 tr.)     | `[3]` _(trùng `[28]`)_ | Tổng quan mới nhất 2025 về định vị, định tuyến, bảo mật WSN → **Chuyên đề 1**.                         |
| 2   | `dv-hop/01_surveys/2024_Ahmad_Survey-Optimization-WSN-Localization.pdf`       | R. Ahmad et al. (2024)                  | _IEEE Access_ (30 tr.)     | `[2]`                  | **Xương sống Chuyên đề 2:** Tổng quan toàn diện thuật toán tối ưu hóa & metaheuristic cho định vị WSN. |
| 3   | `dv-hop/01_surveys/2024_AhmadNS_Survey-WSN-Indoor-Localization.pdf`           | N. S. Ahmad (2024)                      | _IEEE Access_ (41 tr.)     | —                      | Tổng quan định vị WSN trong nhà, thách thức nhiễu & xu hướng mới → **Chuyên đề 1**.                    |
| 4   | `dv-hop/01_surveys/2024_Kandris_Survey-Advanced-WSN-Trends.pdf`               | D. Kandris, E. Anastasiadis (2024)      | _MDPI Electronics_ (6 tr.) | —                      | Tổng quan ngắn ứng dụng & thách thức WSN → mở đầu **Chuyên đề 1**.                                     |
| 5   | `dv-hop/01_surveys/2024_Murthy_Survey-WSN-IoT-Review.pdf`                     | M. Y. B. Murthy, A. Koteswararao (2024) | _IJAACS_ (22 tr.)          | `[13]`                 | Bối cảnh tích hợp WSN + IoT → **Chuyên đề 1**.                                                         |
| 6   | `dv-hop/01_surveys/ScienceDirect_articles_24Sep2025_09-43-02.099.zip`         | S. M. Asaad, H. S. Maghdid (2022)       | _Comput. Netw._            | `[32]`                 | Chỉ dùng bài Indoor/Outdoor Localization (5 bài còn lại trong zip ngoài phạm vi).                      |

---

## 3. Nhóm `dv-hop/02_classic_baselines/` — Nền tảng & Đối chứng kinh điển (2003–2022)

| STT | File cục bộ                                                           | Tác giả & Năm                                      | Khớp ĐC | Ý tưởng kỹ thuật chính (Bước 2 & Bước 3)                                                                                      | Trạng thái          |
| :-- | :-------------------------------------------------------------------- | :------------------------------------------------- | :------ | :---------------------------------------------------------------------------------------------------------------------------- | :------------------ |
| 1   | `dv-hop/02_classic_baselines/2003_Niculescu_DV-Hop-Original.pdf`      | D. Niculescu, B. Nath (2003, _Telecommun. Syst._)  | `[29]`  | ⭐ **Bài gốc khai sinh DV-Hop** (1.770 cit., 14 tr.): chuẩn công thức 3 bước DV-Hop gốc.                                       | ⏳ Chưa tóm tắt sâu |
| 2   | `dv-hop/02_classic_baselines/2008_ChenH_Improved-DV-Hop-ICIEA.pdf`    | H. Chen, K. Sezaki, P. Deng, H. C. So (2008, _IEEE ICIEA_) | — | Bài cải tiến DV-Hop kinh điển đầu đời (5 tr., ĐH Tokyo & CityU HK): cải thiện độ chính xác & khảo sát ảnh hưởng nút neo.       | ⏳ Chưa tóm tắt sâu |
| 3   | `dv-hop/02_classic_baselines/2012_Chen_Improved-DV-Hop.pdf`           | X. Chen, B. Zhang (2012)                           | `[33]`  | Hiệu chỉnh `HopSize` trung bình toàn mạng + ước lượng 2D hyperbolic có trọng số.                                              | ⏳ Chưa tóm tắt sâu |
| 2   | `dv-hop/02_classic_baselines/2018_Singh_PSO-Improved-DV-Hop.pdf`      | S. P. Singh, S. C. Sharma (2018, Springer)         | —       | Hiệu chỉnh `HopSize` + tối ưu bước 3 bằng **PSO** (đối chứng PSO chuẩn).                                                      | ⏳ Chưa tóm tắt sâu |
| 4   | `dv-hop/02_classic_baselines/2019_Singh_PSO-Improved-DV-Hop-IETE.pdf` | S. P. Singh, S. C. Sharma (2019, IETE)             | `[41]`  | Bản mở rộng triển khai PSO-DV-Hop (tương đồng cao với bản 2018).                                                              | ⏳ Chưa tóm tắt sâu |
| 5   | `dv-hop/02_classic_baselines/2019_Cai_MultiObjective-3D-NSGA2-DV-Hop.pdf` | X. Cai, P. Wang et al. (2019, _IEEE Sensors J._) | —       | ⭐ **B2 (165 cit.):** Bài kinh điển khai mở hướng **Multi-Objective 3D DV-Hop với NSGA-II**.                                  | ⏳ Chưa tóm tắt sâu |
| 6   | `dv-hop/02_classic_baselines/2019_WangP_MultiObjective-NSGA2-DV-Hop.pdf` | P. Wang, F. Xue et al. (2019, _MDPI Math._)     | —       | ⭐ **B2 (131 cit.):** **Multi-Objective 2D DV-Hop với NSGA-II** trong IoT (dễ tái lập làm baseline B2).                       | ⏳ Chưa tóm tắt sâu |
| 7   | `dv-hop/02_classic_baselines/2020_Han_DE-DV-Hop.pdf`                  | D. Han, Y. Yu (2020, _MDPI Sensors_)               | —       | ⭐ **B1 (91 cit.):** Baseline **DE-DV-Hop** kinh điển (24 tr.), rất phù hợp làm thành phần lai ghép PSO-DE / GWO-DE.          | ⏳ Chưa tóm tắt sâu |
| 8   | `dv-hop/02_classic_baselines/2020_Kanwar_RRA-DV-Hop.pdf`              | V. Kanwar, A. Kumar (2020/2021, _J. Supercomput._) | `[42]`  | Hệ số hiệu chỉnh `HopSize` tại nút chưa biết + **Runner-Root Algorithm (RRA)**; có xét **mô hình RIM (bất đẳng hướng)**.      | ⏳ Chưa tóm tắt sâu |
| 9   | `dv-hop/02_classic_baselines/2021_Mohanta_CTO-DV-Hop.pdf`             | T. K. Mohanta, D. K. Das (2021, _WPC_)             | `[43]`  | Hiệu chỉnh `HopSize` nút neo + **Class Topper Optimization (CTO)**.                                                           | ⏳ Chưa tóm tắt sâu |
| 10  | `dv-hop/02_classic_baselines/2022_Jia_FruitFly-Anisotropic-DV-Hop.pdf` | W. Jia, G. Qi et al. (2022, _JKSUCIS_ Elsevier Q1) | —       | ⭐ **B1 (35 cit.):** DV-Hop kết hợp **Fruit Fly Optimization** chuyên cho **mạng bất đẳng hướng (Anisotropic)**.              | ⏳ Chưa tóm tắt sâu |
| 11  | `dv-hop/02_classic_baselines/2022_Liu_Neural-Dynamics-ND-DV-Hop.pdf`  | J. Liu et al. (2022, _Neurocomputing_)             | —       | **ND-DV-Hop (Neural Dynamics):** Phân tích biên dao động sai số khoảng cách, giải bằng hệ động lực nơ-ron cho mạng không đều. | ⏳ Chưa tóm tắt sâu |

---

## 4. Nhóm `dv-hop/03_recent_2023_2026/` — Nghiên cứu SOTA gần đây (2023–2026)

| STT | File cục bộ | Tác giả & Năm | Tạp chí & DOI | Số trang | Đóng góp chính & Phù hợp hướng |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `dv-hop/03_recent_2023_2026/2026_Khan_Quantum-Swarm-DV-Hop.pdf` | Z. U. Khan, H. Gao, J. Ma (2026) | *Nature Scientific Reports* (`10.1038/s41598-026-38364-3`, 16 cit.) | 39 tr. | ⭐ **Mới nhất 2026:** Tối ưu hóa bầy đàn lượng tử (Quantum Swarm) cho định vị nút yếu trong WSN. |
| 2 | `dv-hop/03_recent_2023_2026/2025_Song_MHMCR-Anisotropic-DV-Hop.pdf` | R. Song, S. Xing, B. Lian (2025) | *IEEE Trans. Veh. Technol.* Vol. 74, No. 10 (`10.1109/tvt.2025.3571292`) | 12 tr. | ⭐ **B1 (Q1 IEEE TVT 2025):** **MHMCR-DV-Hop** (Max Hop Multi-Communication Radius) + tối ưu chọn nút neo trong **mạng bất đẳng hướng**. |
| 3 | `dv-hop/03_recent_2023_2026/2025_Yildiz_Fire-Hawk-ParameterFree-DV-Hop.pdf` | Doğan Yıldız (2025) | *MDPI Mathematics* (`10.3390/math13203246`) | 45 tr. | ⭐ **B1:** Metaheuristic không tham số (**Fire Hawk Optimizer — FHO**) cho DV-Hop, mở rộng tốt. |
| 3 | `dv-hop/03_recent_2023_2026/2025_Niu_Topology-Aware-Anchor-DV-Hop.pdf` | H. Niu, Y. Li, S. Hou (2025) | *MDPI Future Internet* (`10.3390/fi17060253`) | 18 tr. | ⭐ **B1:** Tối ưu chọn nút neo nhận thức topo (**Topology-Aware Anchor Selection**). |
| 4 | `dv-hop/03_recent_2023_2026/2025_Rehman_LSTM-Optimized-DV-Hop.pdf` | A. U. Rehman et al. (2025) | *Nature Scientific Reports* (`10.1038/s41598-025-93937-y`, 28 cit.) | 23 tr. | ⭐ **B3:** Khung DV-Hop tối ưu hóa bằng **LSTM** giảm sai số tích lũy đa hop & tiết kiệm năng lượng. |
| 5 | `dv-hop/03_recent_2023_2026/2024_WangP_Multinode-HopLoss-DV-Hop.pdf` | P. Wang, X. Wang, W. Li et al. (2024) | *IEEE IoTJ* / arXiv:2403.04365 (`10.1109/jiot.2024.3404492`, 43 cit.) | 12 tr. | ⭐ **B1 (rất mạnh):** Ước lượng khoảng cách dùng thông tin đa nút & **Hop Loss** để chọn nghiệm chuẩn. |
| 6 | `dv-hop/03_recent_2023_2026/2024_Wu_Geometric-Constraint-DV-Hop.pdf` | G. Wu et al. (2024) | *IEEE Access* (`10.1109/ACCESS.2024.3384370`) | 14 tr. | ⭐ **B1:** Cơ chế **ràng buộc hình học (Geometric Constraint)** & hàm trọng số tối ưu cho mạng không đều. |
| 7 | `dv-hop/03_recent_2023_2026/2024_WangZ_FuncDV-Hop-Variable-Scenarios.pdf` | Z. Wang, H. Shen, Z. Zhou (2024) | Research Square Preprint (`10.21203/rs.3.rs-3151076/v1`) | 29 tr. | **FuncDV-Hop:** Phân tích sai số từng bước, hàm bậc thang phân đoạn & hiệu chỉnh MLE đa kịch bản. |
| 8 | `dv-hop/03_recent_2023_2026/2023_Liu_MultiObjective-SSA-DV-Hop.pdf` | W. Liu, J. Li, A. Zheng (2023) | *MDPI Sensors* (`10.3390/s23073698`, 30 cit.) | 21 tr. | ⭐ **B2:** IMSSA-DV-Hop dùng thuật toán bầy salp đa mục tiêu và thử trên miền vuông, chữ C. |
| 9 | `dv-hop/03_recent_2023_2026/2023_Wu_Improved-3D-DV-Hop.pdf` | Y. Wu, C. Zhang, L. Tong, X. Shi (2023) | *IEEE Access* (`10.1109/ACCESS.2023.3303569`, 26 cit.) | 12 tr. | Baseline **3D DV-Hop** cải tiến trong không gian 3 chiều. |
| 11 | `dv-hop/03_recent_2023_2026/2023_Sun_Adaptive-GA-DV-Hop.pdf` | H. Sun, H. Li, Z. Meng, D. Wang (2023) | *Wirel. Pers. Commun.* (`10.1007/s11277-023-10376-6`, 37 cit.) | 25 tr. | ⭐ **Baseline GA-DV-Hop hiện đại:** Cải tiến DV-Hop bằng thuật toán di truyền thích nghi (Improved Adaptive GA). |
| 12 | `dv-hop/03_recent_2023_2026/2023_WangP_3D-ManyObjective-NSGA3-DV-Hop.pdf` | P. Wang, H. Li, X. Cai (2023) | *Soft Computing* / Research Square (`10.1007/s00500-023-09475-0`, 12 cit.) | 17 tr. | ⭐ **B2:** Mô hình định vị **3D Many-Objective DV-Hop với NSGA-III** + lọc ngoại lai. |
| 13 | `dv-hop/03_recent_2023_2026/2023_Liouane_ML-DV-Hop.pdf` | O. Liouane, S. Femmam (2023) | *IJ-ICT* (`10.11591/ijict.v12i2.pp140-149`) | 10 tr. | ⭐ **B3:** Ứng dụng **Machine Learning** cải tiến DV-Hop không đo khoảng cách trong WSN. |
| 14 | `dv-hop/03_recent_2023_2026/2024_Panda_IDV-VVSHCO-DV-Hop.pdf` | S. K. Panda et al. (2024) | Research Square Preprint (`[45]` trong ĐC) | 20 tr. | **IDV-VVSHCO:** DV-Hop kết hợp Variable Velocity Strategy Human Conception Optimization. |

---

## 5. Nhóm `dv-hop/99_archive_offtopic_duplicate/` (Lưu trữ, không dùng làm tài liệu lõi)

- `DUPLICATE_2020_Kanwar_RRA-DV-Hop.pdf` — Trùng hoàn toàn với `02_classic_baselines/2020_Kanwar_RRA-DV-Hop.pdf`.
- `OFFTOPIC_2023_Nguyen_UAV-NOMA-Adaptive-Decoding.pdf` — Chủ đề UAV-NOMA (ngoài phạm vi).
- `OFFTOPIC_Tran_UAV-NOMA-Relay-ShortPacket.pdf` — Chủ đề UAV-NOMA (ngoài phạm vi).

---

## 6. Danh sách bài trả phí Q1/Q2 tùy chọn & Tóm tắt Abstract (để tránh trùng hướng nghiên cứu)

| STT | Tác giả & Năm                               | Tiêu đề                                                                                                                               | Tạp chí                                    | DOI                            | Vai trò & Mức ưu tiên                                |
| :-- | :------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------ | :----------------------------------------- | :----------------------------- | :--------------------------------------------------- |
| 1   | J. Yang, Y. Jia (2026)                      | A Multimodule Geometry-Aware Adaptive DV-Hop Localization Algorithm for Anisotropic IoT-Enabled WSNs                                  | _IEEE Internet of Things Journal_ (Q1 2026)| `10.1109/jiot.2026.3735160`    | 🟡 Đã lấy Abstract (xem bên dưới để tránh trùng **B1**) |
| 2   | S. Afizudeen, R. Pavithra (2025)            | An Improved DV-Hop Localization Algorithm in Anisotropic-Based WSN Using Domination Method and Q-Learning-Based Crayfish Optimization | _Int. J. Commun. Syst._ (Wiley)            | `10.1002/dac.70370`            | 🟡 Đã lấy Abstract (xem bên dưới để tránh trùng **B1+B3**) |
| 3   | V. C. S. R. Rayavarapu, A. Mahapatro (2023) | MOANS DV-Hop: An anchor node subset based localization algorithm for WSNs                                                             | _Ad Hoc Networks_ (Elsevier Q1, 39 cit.)   | `10.1016/j.adhoc.2023.103323`  | 🟢 Tùy chọn (Chọn tập con nút neo)                   |
| 4   | A. Almomani, F. M. Al-Turjman (2026)        | Leveraging neural networks for energy-efficient DV-Hop localization using RSSI in WSNs                                                | _Telecommun. Syst._ (Springer 2026)        | `10.1007/s11235-026-01490-4`   | 🟢 Tùy chọn (**B3** Neural Network 2026)             |

### Tóm tắt Abstract công khai của 2 bài chưa tải được (phục vụ rà soát chống trùng ý tưởng)

1. **`MEGA-DV-Hop` — Yang & Jia (2026, *IEEE IoTJ*, `10.1109/jiot.2026.3735160`):**
   - **Ý tưởng lõi:** Xây dựng khung 4 mô-đun độc lập (điều khiển bằng vector 4-bit cho phép chạy đủ 16 tổ hợp ablation): (1) Bù sai số nhận thức topo kèm sàng lọc chỉ số điều kiện theo hướng GDOP, (2) Tái tạo khoảng cách riêng theo từng nút neo, (3) Bình phương tối thiểu có trọng số thích nghi (Adaptive WLS), (4) **Grey Wolf Optimization (GWO) khởi động ấm từ nghiệm WLS**.
   - **Thực nghiệm chuẩn mực:** 100 lần chạy Monte Carlo ghép cặp trên 4 topo (Uniform, C-shape, U-shape, Obstacle-constrained), kiểm định cặp Holm-adjusted (`p < 0.001`), giảm RMSE 65.37%–68.73% so với DV-Hop gốc.
   - **Lưu ý tránh trùng:** Tránh lặp lại nguyên tổ hợp *"GDOP screening + WLS warm-start GWO"*; có thể học hỏi cách thiết kế **ablation study + kiểm định thống kê ghép cặp** rất bài bản của họ.
   <details>
   <summary>Abstract gốc tiếng Anh (OpenAlex)</summary>

   > Range-free localization provides a low-cost solution for Internet of Things (IoT)-enabled wireless sensor networks (WSNs), yet conventional DV-Hop remains vulnerable to topology-induced hop-distance bias, unfavorable anchor geometry, unequal observation reliability, and nonlinear coordinate-estimation residuals in anisotropic deployments. This paper proposes MEGA-DV-Hop, an error-source-oriented framework that preserves anchor-specific distance information through distance reconstruction and uses a reliability-aware WLS estimate to initialize nonlinear coordinate refinement. A four-bit control vector independently activates topology-aware compensation with GDOP-inspired condition-number screening, anchor-specific distance reconstruction, adaptive weighted least squares (WLS), and WLS-guided warm-start grey wolf optimization (GWO), thereby supporting all 16 module combinations and systematic error-source decomposition. Full-combination ablation and parameter-sensitivity experiments are further conducted to quantify the contribution of each module and assess the robustness of the adopted parameter settings. In 100 paired Monte Carlo trials covering uniform, C-shaped, U-shaped, and obstacle-constrained deployments, the complete configuration achieves mean RMSEs of 4.371, 8.482, 8.981, and 5.848 m, respectively. These values correspond to reductions of 65.37% - 68.73% relative to the internal DV-Hop ablation baseline, with all Holm-adjusted paired tests satisfying p<0.001. NLE and node-error CDF results provide consistent rankings, confirming improved localization accuracy and robustness under irregular network conditions.

   </details>

2. **`DAPA-QCOA` — Afizudeen & Pavithra (2025, *Wiley IJCS*, `10.1002/dac.70370`):**
   - **Ý tưởng lõi:** Giải quyết định vị trên mạng bất đẳng hướng (AWSN — topo C, S, O-shape) bằng 2 thành phần: (1) **DAPA (Domination-based Anchor Placement)** để tìm số lượng nút neo tối thiểu và **vị trí đặt nút neo chủ động** tối ưu, (2) **QCOA (Q-learning-based Crayfish Optimization Algorithm)** để tối ưu hóa tọa độ nút chưa biết.
   - **Lưu ý tránh trùng:** Bài này giả định **bố trí nút neo chủ động (anchor placement)** bằng tập thống trị + Q-learning Crayfish; nếu luận văn của ta xét kịch bản **nút neo phân bố ngẫu nhiên** (không kiểm soát vị trí đặt neo) hoặc hướng khác thì hoàn toàn không bị trùng.
   <details>
   <summary>Abstract gốc tiếng Anh (OpenAlex)</summary>

   > Sensor localization is a crucial factor in ensuring reliable operation in wireless sensor network (WSN). The existing research on localization focuses more under isotropic conditions, assuming homogeneous environments with uniformly distributed nodes. In contrast, real-world deployments frequently exhibit Anisotropic WSN (AWSN) characteristics, including irregular topologies, obstacles, and non-uniform connectivity, which significantly challenge the localization process. Among many localization methods, the DV-Hop algorithm is widely used approach for its cost-effectiveness and easy implementations. However, the DV-Hop algorithm performs poorly when there is an obstacle encountered; the average hop distance might deteriorate, and it is hard to locate the coordinates of the location of unknown nodes. In order to achieve better localization accuracy with cost-effective, this study proposes Domination-based Anchor Placement for AWSNs (DAPA) to obtain minimum anchor requirement and optimal anchor placement. Further, a Q-learning-based Crayfish Optimization Algorithm (QCOA) is proposed to enhance the DV-Hop algorithm localization accuracy. The proposed QCOA was compared using 10 benchmark functions with some similar existing optimization algorithms. The proposed DAPA approach was compared with random anchor deployment method using three variants of DV-Hop algorithms. DAPA outperform the random anchor deployment in each three comparisons. Further, the proposed DAPA-based QCOA algorithm simulated in C-, S-, and O-shaped topologies based on localization error from varying the AWSN metrics. The proposed algorithm achieves high localization accuracy among the existing algorithms.

   </details>

---

## 7. Bộ câu truy vấn (Search Queries) gợi ý cho Google Scholar / IEEE Xplore / ScienceDirect

- **Survey mới (2024–2026):** `"DV-Hop" AND ("survey" OR "review") AND "metaheuristic" AND "wireless sensor networks"`
- **Mạng bất đẳng hướng / vật cản / RIM:** `"DV-Hop" AND ("anisotropic" OR "irregular" OR "obstacle" OR "RIM") AND "localization"`
- **Đa mục tiêu (Multi-objective):** `"DV-Hop" AND ("NSGA-II" OR "NSGA-III" OR "multi-objective" OR "Pareto") AND "localization"`
- **Lai ML / GNN + DV-Hop:** `"DV-Hop" AND ("graph neural network" OR "GNN" OR "ELM" OR "LSTM") AND "localization"`

---

## 8. Ghi chú tóm tắt sâu từng bài báo (Reading Notes)

_(Mỗi khi đọc chi tiết công thức & tham số mô phỏng của 1 bài trong mục 2–4, ghi bổ sung xuống đây và đổi trạng thái sang `✅ Đã đọc`.)_
