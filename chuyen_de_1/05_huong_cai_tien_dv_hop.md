# 4. Các nghiên cứu liên quan về cải tiến DV-Hop

## 4.1. Phân loại các hướng cải tiến

Kể từ khi DV-Hop ra đời năm 2003 [4], nhiều công trình đã tập trung khắc phục từng nguồn sai số đã chỉ ra ở Phần 3 nhằm nâng cao độ chính xác và độ ổn định định vị [3, 6]. Căn cứ vào giai đoạn tác động trong quy trình thuật toán, các nghiên cứu giai đoạn 2003–2026 có thể được hệ thống hóa theo mô hình ba tầng tương ứng với ba bước của DV-Hop (**Hình 4.1**).

```mermaid
flowchart TD
    ROOT["Các hướng cải tiến DV-Hop (2003–2026)"] --> S1["Tầng 1: Tinh chỉnh số bước nhảy<br/>(Giai đoạn 1)"]
    ROOT --> S2["Tầng 2: Hiệu chỉnh khoảng cách & Chọn neo<br/>(Giai đoạn 2)"]
    ROOT --> S3["Tầng 3: Ước lượng tọa độ<br/>(Giai đoạn 3)"]

    S1 --> S1A["Bán kính truyền thông đa mức (MCR)"]
    S1 --> S1B["Ngưỡng cắt bước nhảy (MaxHop)"]

    S2 --> S2A["Hiệu chỉnh HopSize có trọng số / toàn mạng"]
    S2 --> S2B["Lọc nút neo ngoại lai & Chọn tập con neo"]
    S2 --> S2C["Ràng buộc hình học & Min-Max Bounding Box"]

    S3 --> S3A["Đại số & Động lực học (WLS, Hyperbolic, ND)"]
    S3 --> S3B["Metaheuristic đơn mục tiêu<br/>(PSO, DE, GA, RRA, CTO, FHO, QGJO)"]
    S3 --> S3C["Metaheuristic đa mục tiêu<br/>(NSGA-II, MOSSA, DEMN+HopLoss)"]
    S3 --> S3D["Lai ghép Học máy / Học sâu<br/>(ML, LSTM, Q-Learning)"]
```

*Hình 4.1. Sơ đồ phân loại các hướng cải tiến thuật toán DV-Hop theo ba giai đoạn.*

## 4.2. Cải tiến ước lượng khoảng cách và chọn nút neo

Nhóm nghiên cứu này tác động trực tiếp vào **Giai đoạn 1 và Giai đoạn 2** để giảm sai số lượng tử hóa bước nhảy, hạn chế đường đi vòng quanh vật cản và loại bỏ các nút neo gây nhiễu trước khi giải tìm tọa độ.

Ở khâu tinh chỉnh số bước nhảy, kỹ thuật **bán kính truyền thông đa mức (*Multi-Communication Radius* – MCR)** cho phép nút neo phát quảng bá ở nhiều mức công suất con (chẳng hạn $R/2$ và $R$) để phân mịn bước nhảy 1-hop thành giá trị phân số mà không cần bổ sung phần cứng đo RSSI [10]. Trên mạng bất đẳng hướng, Song và cộng sự (2025) trong thuật toán **MHMCR-DV-Hop** (*IEEE Trans. Veh. Technol.*) [10] kết hợp MCR với ngưỡng cắt bước nhảy tối đa (**MaxHop**) nhằm loại trừ các đường truyền vòng quá dài qua vật cản trên các topo C-shape và O-shape.

Ở khâu hiệu chỉnh khoảng cách và `HopSize`, các nghiên cứu kinh điển như Chen và cộng sự (2008) [14], Chen và Zhang (2012) [15] thay thế một `HopSize` cục bộ bằng trung bình có trọng số toàn mạng để phản ánh tốt hơn mật độ nút chung. Tiếp nối hướng này, Kanwar và Kumar (2021) [7] đưa vào hệ số hiệu chỉnh dựa trên độ lệch giữa khoảng cách ước lượng và khoảng cách thực giữa các cặp nút neo, còn Wang và cộng sự (2024) [11] đề xuất ước lượng khoảng cách đa nút (*multinode distance estimation*) nhằm tăng độ mịn cho $\hat{d}_{ui}$.

Đặc biệt, trong giai đoạn 2024–2026, hướng **chọn nút neo nhận thức topo (*topology-aware anchor selection*)** trở thành trọng tâm trên mạng bất đẳng hướng. Thay vì sử dụng toàn bộ $N_a$ nút neo, Song và cộng sự (2025) [10] chọn tập nút neo tin cậy không bị vật cản che khuất; Niu và cộng sự (2025) [16] dùng tối ưu hóa nhị phân để chọn tập con nút neo tối ưu theo cấu trúc topo; còn Yang và Jia (2026) [12] áp dụng sàng lọc theo chỉ số điều kiện hình học tương tự GDOP để loại bỏ các cấu hình neo gần thẳng hàng. Bên cạnh đó, Wu và cộng sự (2024) trong **GC-DV-Hop** [17] sử dụng các ràng buộc hình học để hiệu chỉnh khoảng cách, còn kỹ thuật hộp bao **Min-Max Bounding Box** ($\Omega_u = [\max_i(x_i - \hat{d}_{ui}),\, \min_i(x_i + \hat{d}_{ui})] \times [\max_i(y_i - \hat{d}_{ui}),\, \min_i(y_i + \hat{d}_{ui})]$) thường được dùng để thu hẹp miền tìm kiếm trước khi chuyển sang Giai đoạn 3 [6].

## 4.3. Cải tiến ước lượng tọa độ

Nhóm cải tiến Giai đoạn 3 tập trung thay thế phép bình phương tối thiểu OLS bằng các phương pháp giải phi tuyến bền vững hơn trước sai số khoảng cách và ngoại lai [6].

### 4.3.1. Nhóm phương pháp đại số và động lực học

Một số công trình cải tiến trực tiếp bộ giải đại số bằng **bình phương tối thiểu có trọng số (WLS)** [12] hoặc phương pháp **Hyperbolic có trọng số** [15], trong đó trọng số tỷ lệ nghịch với số bước nhảy để ưu tiên các nút neo ở gần. Liu và cộng sự (2022) [13] đề xuất **ND-DV-Hop** sử dụng hệ động lực nơ-ron (*Neural Dynamics*) giải bài toán ước lượng tọa độ dưới biên dao động sai số khoảng cách. Nhóm phương pháp này có thời gian thực thi nhanh, tuy nhiên vẫn dễ rơi vào cực tiểu cục bộ khi hàm sai số phi tuyến mạnh và có nhiều nút neo ngoại lai.

### 4.3.2. Nhóm tối ưu hóa Metaheuristic đơn mục tiêu

Trong những năm gần đây, các thuật toán tối ưu hóa metaheuristic đã được ứng dụng rộng rãi vào Giai đoạn 3 của DV-Hop nhờ khả năng tìm kiếm toàn cục mà không phụ thuộc vào tính khả vi của hàm mục tiêu [6]. Bài toán định vị nút $u$ được chuyển thành bài toán tìm tọa độ $(x_u, y_u)$ cực tiểu hóa hàm sai số khoảng cách có trọng số (thường dùng $w_{ui} = 1/h_{ui}$ hoặc $1/h_{ui}^2$):

- **Các nghiên cứu nền tảng (2018–2022):** Singh và Sharma (2018) [18] kết hợp tối ưu hóa bầy đàn hạt (**PSO-DV-Hop**); Han và cộng sự (2020) [19] ứng dụng tiến hóa vi phân (**DE-DV-Hop**); Kanwar và Kumar (2021) [7] đề xuất **RRA-DV-Hop** có khảo sát mô hình sóng RIM; Mohanta và Das (2021) [20] tích hợp thuật toán **CTO-DV-Hop**; và Jia và cộng sự (2022) [21] kết hợp *Fruit Fly Optimization* cho mạng bất đẳng hướng.
- **Các nghiên cứu gần đây (2023–2026):** Sun và cộng sự (2023) [8] phát triển thuật toán di truyền thích nghi **IAGA-DV-Hop** dưới nhiễu RIM; Yıldız (2025) [22] đề xuất **FHO-DV-Hop** dựa trên *Fire Hawk Optimizer* **không tham số điều khiển** (*parameter-free*), giảm phụ thuộc vào việc tinh chỉnh siêu tham số thủ công; và Khan và cộng sự (2026) [9] ứng dụng bầy đàn lượng tử (**QGJO-DV-Hop**) để nâng cao độ chính xác định vị các nút yếu dưới nhiễu RIM/DOI.

### 4.3.3. Nhóm tối ưu hóa Metaheuristic đa mục tiêu

Hạn chế cố hữu của hướng đơn mục tiêu là chỉ tối thiểu hóa sai lệch theo khoảng cách ước lượng $\hat{d}_{ui}$ — vốn đã chịu sai số trên mạng bất đẳng hướng — nên vẫn có nguy cơ rơi vào nghiệm đối xứng (*flip ambiguity*). Để khắc phục, Wang và cộng sự (2019) [23] tiên phong mô hình hóa bài toán định vị 2D DV-Hop bằng **NSGA-II** với hai hàm mục tiêu; Liu và cộng sự (2023) [24] mở rộng bằng thuật toán bầy sứa đa mục tiêu (**MOSSA-DV-Hop**). Đặc biệt, Wang và cộng sự (2024) (*IEEE IoTJ*) [11] đề xuất hàm **Hop Loss** đánh giá độ nhất quán giữa số bước nhảy thực và số bước nhảy tương ứng với tọa độ ứng viên, giúp lọc hiệu quả nghiệm thật trên mặt Pareto. Tuy vậy, việc tính lại đồ thị BFS toàn mạng cho từng cá thể đòi hỏi chi phí tính toán khá lớn, gợi mở nhu cầu xây dựng hàm nhất quán topo cục bộ gọn nhẹ hơn.

### 4.3.4. Nhóm lai ghép học máy và học sâu

Song song với metaheuristic, một số công trình giai đoạn 2023–2025 kết hợp các mô hình học máy [25], mạng **LSTM** để học và giảm sai số tích lũy đa hop [26], hoặc kết hợp học tăng cường **Q-Learning** với *Crayfish Optimization* và bố trí nút neo chủ động [27]. Dù giàu tiềm năng, hướng này đòi hỏi tập dữ liệu huấn luyện đủ lớn và có nguy cơ giảm khả năng tổng quát khi tỷ lệ nút neo nhỏ hoặc topo mạng thay đổi đột ngột.

## 4.4. Tổng hợp và nhận xét

*Bảng 4.1. Bảng tổng hợp các nghiên cứu tiêu biểu về cải tiến DV-Hop giai đoạn 2003–2026.*

| Công trình tiêu biểu | Năm | Tầng 1 (Hop) | Tầng 2 (`HopSize` / Neo) | Tầng 3 (Tọa độ) | Môi trường khảo sát | Điểm mạnh chính |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| Niculescu & Nath [4] | 2003 | 1 mức $R$ | 1 `HopSize` gần nhất | OLS | 2D Isotropic (UDG) | Thuật toán gốc đơn giản, mốc chuẩn cơ sở. |
| Chen & Zhang [15] | 2012 | 1 mức $R$ | `HopSize` TB toàn mạng | Weighted Hyperbolic | 2D Isotropic (UDG) | Nhanh, dễ cài đặt, cải thiện rõ so với gốc. |
| Singh & Sharma [18] | 2018 | 1 mức $R$ | Hiệu chỉnh `HopSize` | PSO (Đơn mục tiêu) | 2D Isotropic (UDG) | Mốc kinh điển của hướng bầy đàn cho DV-Hop. |
| Wang et al. [23] | 2019 | 1 mức $R$ | `HopSize` gốc | NSGA-II (Đa mục tiêu) | 2D Isotropic | Khai mở hướng tối ưu đa mục tiêu 2D. |
| Kanwar & Kumar [7] | 2021 | 1 mức $R$ | Hệ số hiệu chỉnh tại nút | RRA (Đơn mục tiêu) | 2D + **RIM (DOI)** | Đánh giá độ bền vững dưới nhiễu sóng RIM. |
| Liu et al. [13] | 2022 | 1 mức $R$ | Phân tích biên sai số | Neural Dynamics | 2D không đều | Giải hệ động lực nơ-ron bền vững hơn OLS. |
| Sun et al. [8] | 2023 | 1 mức $R$ | Hiệu chỉnh `HopSize` | IAGA (Di truyền thích nghi) | 2D + **RIM (DOI)** | Tham số lai ghép/đột biến thích nghi. |
| Liu et al. [24] | 2023 | 1 mức $R$ | `HopSize` cải tiến | MOSSA (Đa mục tiêu) | 2D không đều | Cân bằng hội tụ đa mục tiêu trên mạng không đều. |
| Wu et al. [17] | 2024 | 1 mức $R$ | Ràng buộc hình học (GC) | Tối ưu có trọng số | 2D **Anisotropic** | Giảm mạnh sai số trên topo C/F/L/H-shape. |
| Wang et al. [11] | 2024 | Đa nút | Ước lượng đa nút | Đa mục tiêu + **Hop Loss** | 2D **Anisotropic** | Triệt tiêu hiệu quả lỗi *flip ambiguity*. |
| Song et al. [10] | 2025 | **MCR + MaxHop** | Chọn nút neo tối ưu | Tối ưu tọa độ | 2D **Anisotropic** | Xử lý trực tiếp vật cản C/O/H-shape. |
| Niu et al. [16] | 2025 | 1 mức $R$ | **Chọn neo nhận thức topo** | Metaheuristic | 2D không đều | Loại bỏ nút neo gây nhiễu theo cấu trúc topo. |
| Yıldız [22] | 2025 | 1 mức $R$ | `HopSize` cải tiến | **FHO (Không tham số)** | 2D mở rộng quy mô | Không cần chỉnh siêu tham số, độ ổn định cao. |
| Rehman et al. [26] | 2025 | 1 mức $R$ | Giảm lỗi đa hop | **LSTM** | 2D đa hop | Tiết kiệm năng lượng, học sai số phi tuyến. |
| Khan et al. [9] | 2026 | 1 mức $R$ | Hiệu chỉnh cho nút yếu | **QGJO** (Lượng tử) | 2D + **RIM (DOI)** | Khai thác cơ chế lượng tử thoát cực tiểu cục bộ. |
| Yang & Jia [12] | 2026 | Bù sai số topo | Sàng lọc **GDOP** | Adaptive WLS + GWO | 2D **Anisotropic** | Kiến trúc đa mô-đun có Full Ablation chặt chẽ. |

Từ tổng hợp ở **Bảng 4.1**, có thể rút ra ba xu hướng nổi bật của các nghiên cứu định vị DV-Hop giai đoạn 2024–2026: thứ nhất, bài toán chuẩn đã chuyển dịch mạnh sang môi trường **2D bất đẳng hướng kết hợp RIM** thay cho bài toán phẳng lý tưởng; thứ hai, các giải pháp hiệu quả đều kết hợp **cải tiến đồng bộ nhiều tầng** (tinh chỉnh số bước nhảy, lọc nút neo ngoại lai, thu hẹp miền tìm kiếm và tối ưu hóa tọa độ) thay vì chỉ thay đổi một thuật toán tìm kiếm riêng lẻ; và thứ ba, **tối ưu hóa metaheuristic đa mục tiêu chống nghiệm đối xứng** cùng các thuật toán **không tham số điều khiển** đang là hướng tiếp cận giàu tiềm năng để cân bằng giữa độ chính xác, chi phí tính toán và tính ổn định.
