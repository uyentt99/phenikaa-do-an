# 2. Bài toán định vị trong mạng cảm biến không dây

## 2.1. Giới thiệu bài toán định vị

Trong mạng cảm biến không dây, dữ liệu đo đạc từ các nút cảm biến chỉ thực sự có giá trị khai thác khi gắn liền với tọa độ không gian của nút phát sinh dữ liệu [3]. Do đó, **định vị (*localization*)** là một trong những yêu cầu cốt lõi trong quá trình thiết kế và triển khai WSNs. Thông tin vị trí chính xác không chỉ phục vụ trực tiếp cho các ứng dụng giám sát mục tiêu (như phát hiện vị trí đám cháy, điểm rò rỉ hóa chất hay vùng sạt lở), mà còn hỗ trợ tối ưu hóa vùng bao phủ, định tuyến theo vị trí địa lý và kéo dài thời gian sống của mạng [3, 5].

Về mặt hình thức, xét một mạng WSN gồm $N$ nút cảm biến được triển khai trên miền quan tâm hai chiều, bao gồm tập $N_a$ nút neo đã biết tọa độ thực $\{(x_i, y_i)\}_{i=1}^{N_a}$ và tập $N_u = N - N_a$ nút chưa biết có tọa độ thực chưa xác định $\{(x_u, y_u)\}_{u=1}^{N_u}$. Bài toán định vị nút đặt mục tiêu xây dựng phương pháp ước lượng tọa độ $(\hat{x}_u, \hat{y}_u)$ cho các nút chưa biết dựa trên thông tin thu thập từ mạng sao cho sai lệch giữa vị trí ước lượng và vị trí thực là nhỏ nhất [5, 6].

## 2.2. Các kỹ thuật định vị

Dựa vào việc có sử dụng phép đo khoảng cách hay góc vật lý giữa các nút hay không, các kỹ thuật định vị trong WSNs được chia thành hai nhóm cơ bản là **định vị dựa trên khoảng cách (*Range-based*)** và **định vị không dựa trên khoảng cách (*Range-free*)** [3, 5, 6] (**Hình 2.1**).

```mermaid
flowchart TD
    LOC["Kỹ thuật định vị nút trong WSNs"] --> RB["Định vị dựa trên khoảng cách (Range-based)"]
    LOC --> RF["Định vị không dựa trên khoảng cách (Range-free)"]

    RB --> RSSI["RSSI (Cường độ tín hiệu thu)"]
    RB --> TOA["ToA (Thời gian tới)"]
    RB --> TDOA["TDoA (Chênh lệch thời gian tới)"]
    RB --> AOA["AoA (Góc tới tín hiệu)"]

    RF --> CENT["Centroid (Trọng tâm)"]
    RF --> APIT["APIT (Điểm trong tam giác)"]
    RF --> AMOR["Amorphous"]
    RF --> DVHOP["DV-Hop (Vectơ khoảng cách - bước nhảy)"]
```

*Hình 2.1. Phân loại tổng quát các kỹ thuật định vị nút trong WSNs.*

### 2.2.1. Định vị dựa trên khoảng cách (Range-based)

Các phương pháp *range-based* trước hết ước lượng khoảng cách hoặc góc hình học giữa nút chưa biết và các nút neo dựa trên đặc tính vật lý của tín hiệu truyền, sau đó tính tọa độ nút bằng các phép tính hình học kinh điển [5, 6]:

- **Các kỹ thuật đo tín hiệu:**
  - *RSSI (Received Signal Strength Indicator):* Suy ra khoảng cách từ độ suy hao công suất tín hiệu thu so với công suất phát. Kỹ thuật này không đòi hỏi phần cứng bổ sung nhưng rất nhạy với nhiễu đa đường, phản xạ và che khuất [5].
  - *ToA (Time of Arrival):* Tính khoảng cách dựa trên thời gian truyền sóng giữa nút phát và nút thu. ToA cho độ chính xác cao nhưng yêu cầu đồng bộ đồng hồ cực kỳ chính xác giữa toàn bộ các nút [5, 6].
  - *TDoA (Time Difference of Arrival):* Phát đồng thời hai tín hiệu có vận tốc truyền khác nhau (thường là sóng vô tuyến RF và sóng siêu âm) để tính khoảng cách từ chênh lệch thời gian tới, giúp bỏ yêu cầu đồng bộ đồng hồ toàn mạng nhưng cần thêm phần cứng siêu âm và bị giới hạn tầm đo [5].
  - *AoA (Angle of Arrival):* Xác định góc tới của tín hiệu bằng mảng ăng-ten định hướng, tránh được phép đo khoảng cách nhưng làm tăng đáng kể kích thước, chi phí và năng lượng tiêu thụ của nút [5, 6].
- **Các phương pháp suy luận tọa độ hình học:**
  - *Trilateration (Định vị tam giác cạnh):* Xác định tọa độ 2D của nút chưa biết thông qua giao điểm của ít nhất ba đường tròn có tâm tại ba nút neo không thẳng hàng và bán kính bằng các khoảng cách đo được.
  - *Multilateration (Định vị đa cạnh):* Tổng quát hóa *trilateration* khi có nhiều hơn ba nút neo (hoặc trong không gian 3D), thường giải bằng hệ phương trình bình phương tối thiểu để giảm ảnh hưởng nhiễu đo.
  - *Triangulation (Định vị tam giác góc):* Tính tọa độ nút dựa trên các góc tới đo được từ AoA kết hợp với tọa độ đã biết của các nút neo theo định lý lượng giác trong tam giác.

### 2.2.2. Định vị không dựa trên khoảng cách (Range-free)

Ngược lại, các kỹ thuật *range-free* không đo trực tiếp khoảng cách vật lý mà chỉ khai thác thông tin kết nối topo (*connectivity*) và số bước nhảy (*hop count*) giữa các nút trong mạng, giúp giảm mạnh chi phí phần cứng và tiêu hao năng lượng [3, 6]:

- **Centroid:** Nút chưa biết ước lượng tọa độ của mình bằng trung bình cộng tọa độ tất cả các nút neo nằm trong phạm vi liên lạc trực tiếp 1-hop. Phương pháp này đơn giản nhưng yêu cầu mật độ nút neo rất cao mới đảm bảo độ chính xác [6].
- **APIT (*Approximate Point-In-Triangulation*):** Nút chưa biết kiểm tra xem mình có nằm bên trong các tam giác tạo bởi các bộ ba nút neo hay không, sau đó lấy trọng tâm phần giao của các tam giác chứa nó. APIT nhạy cảm với phân bố nút không đều và hiệu ứng biên mạng [6].
- **Amorphous:** Tương tự ý tưởng đếm bước nhảy như DV-Hop nhưng ước lượng độ dài trung bình mỗi bước nhảy từ công thức giải tích dựa trên mật độ nút giả định trước [6].
- **DV-Hop (*Distance Vector-Hop*):** Các nút neo tính khoảng cách trung bình mỗi bước nhảy thực tế dựa trên khoảng cách Euclid và số bước nhảy tới các nút neo khác, rồi phát tán cho nút chưa biết để quy đổi số bước nhảy sang khoảng cách ước lượng [4]. Nhờ hoạt động hiệu quả trên mạng đa bước nhảy với tỷ lệ nút neo vừa phải, DV-Hop là thuật toán *range-free* phổ biến nhất hiện nay.

*Bảng 2.1. So sánh nhóm kỹ thuật định vị đo khoảng cách (Range-based) và không đo khoảng cách (Range-free) [3, 5, 6].*

| Tiêu chí so sánh | Nhóm đo khoảng cách (*Range-based*) | Nhóm không đo khoảng cách (*Range-free*) |
| :--- | :--- | :--- |
| **Yêu cầu phần cứng** | Cao (mảng ăng-ten, bộ phát/thu siêu âm, mạch đồng bộ thời gian chính xác — trừ RSSI). | Rất thấp (chỉ sử dụng bộ thu phát RF tiêu chuẩn có sẵn). |
| **Chi phí & năng lượng** | Cao, khó nhân rộng cho mạng mật độ lớn giá rẻ. | Thấp, phù hợp với ràng buộc năng lượng của WSNs. |
| **Độ chính xác lý tưởng** | Rất cao (có thể đạt mức decimet đến dưới 1 m với ToA/TDoA). | Trung bình ($20\%–45\%\,R$ với DV-Hop truyền thống). |
| **Độ nhạy với môi trường** | Rất nhạy với nhiễu đa đường và vật cản chắn tia nhìn thẳng (NLOS). | Ít phụ thuộc biên độ tín hiệu tức thời, nhưng nhạy với biến dạng topo. |
| **Khả năng mở rộng** | Tốt ở quy mô vừa. | Rất tốt; DV-Hop đảm bảo độ phủ toàn mạng với $10\%–20\%$ nút neo. |

## 2.3. Mô hình mạng bất đẳng hướng và truyền thông vô tuyến

Trong giai đoạn nghiên cứu sớm, phần lớn các thuật toán định vị *range-free* được đánh giá trên môi trường **đẳng hướng lý tưởng (*2D Isotropic + UDG*)**: các nút rải đều trên hình vuông không có vật cản và liên lạc với nhau theo phạm vi hình tròn cố định. Tuy nhiên, các công trình giai đoạn 2023–2026 [7, 8, 9, 10, 11, 12] cho thấy kịch bản lý tưởng này đã bão hòa và không còn sát với điều kiện triển khai thực tế.

### 2.3.1. Mô hình đĩa đơn vị (UDG) và mô hình bất đẳng hướng vô tuyến (RIM)

Theo mô hình **Đồ thị Đĩa Đơn vị (*Unit Disk Graph* – UDG)**, hai nút $u$ và $v$ kết nối trực tiếp khi và chỉ khi khoảng cách Euclid giữa chúng không vượt quá bán kính truyền thông danh định $R$:

$$(u, v) \in E \iff d(u, v) = \sqrt{(x_u - x_v)^2 + (y_u - y_v)^2} \le R \tag{2.1}$$

Trong thực tế, tính không đẳng hướng của ăng-ten và suy hao kênh truyền theo phương làm tầm truyền thay đổi theo góc phương vị $\theta \in [0, 360^\circ)$. Để phản ánh hiện tượng này, **Mô hình Bất đẳng hướng Vô tuyến (*Radio Irregularity Model* – RIM)** [7, 8, 9] xác định bán kính truyền thông thực tế theo hướng $\theta$ của nút $i$ là:

$$R_i(\theta) = R \cdot K_i(\theta) \tag{2.2}$$

trong đó hệ số biến thiên $K_i(\theta)$ phụ thuộc vào **Độ bất đẳng hướng (*Degree of Irregularity* – DOI)** — mức biến thiên cực đại của bán kính truyền thông trên mỗi đơn vị góc — theo hệ thức truy hồi:

$$K_i(\theta) = \begin{cases} 1, & \theta = 0 \\ K_i(\theta - 1) + \text{rand} \cdot \text{DOI}, & 0 < \theta < 360,\; \theta \in \mathbb{Z} \end{cases} \tag{2.3}$$

với $\text{rand} \in [-1, 1]$ thỏa mãn điều kiện khép vòng $|K_i(0) - K_i(359)| \le \text{DOI}$ [7, 8, 9]. Khi $\text{DOI} = 0$, mô hình RIM trở về UDG lý tưởng; khi $\text{DOI}$ tăng trong khoảng $[0{,}05;\; 0{,}3]$, vùng phủ sóng bị méo mạnh và có thể phát sinh liên kết bất đối xứng giữa hai nút.

### 2.3.2. Các dạng topo mạng bất đẳng hướng

Bên cạnh sự bất đẳng hướng của sóng vô tuyến, vật cản địa hình (tòa nhà, hồ nước, đồi núi) hoặc các cụm nút cạn pin tạo nên những miền quan tâm không lồi (*non-convex*), gọi là **mạng cảm biến bất đẳng hướng (*Anisotropic WSN* – AWSN)** [10, 11, 12]. Bốn dạng topo chuẩn thường được sử dụng để đánh giá thuật toán định vị hiện đại gồm (**Hình 2.2**):

- **Random Uniform (Phân bố đều):** Miền hình vuông lồi không có vật cản, đóng vai trò kịch bản nền cơ sở.
- **C-shaped (Hình chữ C):** Có một vật cản lớn ăn sâu vào giữa miền quan tâm, buộc đường truyền giữa hai nhánh trên và dưới phải đi vòng dài [10, 12].
- **O-shaped (Hình chữ O):** Xuất hiện lỗ hổng phủ sóng ở vùng trung tâm, làm bẻ cong toàn bộ các đường đi ngắn nhất đi qua giữa mạng [10, 11].
- **H-shaped / S-shaped (Hình chữ H hoặc chữ S):** Có nhiều vùng khuyết đối xứng hoặc uốn khúc liên tiếp, làm khoảng cách bước nhảy lệch rất xa khoảng cách đường thẳng Euclid [10, 11].

```mermaid
flowchart LR
    subgraph Radio["Mô hình truyền thông vô tuyến"]
        UDG["UDG (DOI = 0)<br/>Vùng phủ sóng tròn đều bán kính R"]
        RIM["RIM (DOI > 0)<br/>Vùng phủ sóng méo theo góc R(θ) = R·K(θ)"]
    end

    subgraph Topo["Các dạng topo triển khai chuẩn 2D"]
        T1["Random Uniform<br/>(Đẳng hướng)"]
        T2["C-shaped<br/>(Vật cản chữ C)"]
        T3["O-shaped<br/>(Lỗ hổng trung tâm)"]
        T4["H / S-shaped<br/>(Nhiều vùng khuyết)"]
    end

    Radio --> Topo
```

*Hình 2.2. Minh họa mô hình truyền thông UDG so với RIM ($\text{DOI} > 0$) và các dạng topo bất đẳng hướng 2D.*

*Bảng 2.2. So sánh môi trường mạng đẳng hướng cổ điển và môi trường bất đẳng hướng thực tế.*

| Khía cạnh | Môi trường cổ điển (2D Isotropic + UDG) | Môi trường thực tế (2D Anisotropic + RIM) |
| :--- | :--- | :--- |
| **Hình học miền quan tâm** | Hình vuông lồi, phân bố đều, không vật cản. | Vùng không lồi có vật cản/lỗ hổng (**C, O, H/S-shape**) [10, 11, 12]. |
| **Mô hình sóng vô tuyến** | Đĩa đơn vị lý tưởng UDG ($\text{DOI} = 0$). | Mô hình sóng bất đẳng hướng **RIM** ($\text{DOI} \in [0, 0{,}3]$) [7, 8, 9]. |
| **Quan hệ đường đi – khoảng cách** | Đường ngắn nhất gần thẳng; $\hat{d}_{ui} \approx d_{ui}$. | Đường ngắn nhất bị bẻ cong quanh vật cản; $\hat{d}_{ui} \gg d_{ui}$. |
| **Mức độ nghiên cứu** | Đã bão hòa. | Bài toán mở trọng tâm giai đoạn 2024–2026 [10, 11, 12]. |

## 2.4. Phương pháp đánh giá

Để đánh giá toàn diện hiệu quả của một thuật toán định vị trong WSNs, cần kết hợp giữa các **tiêu chí đánh giá tổng quát** về mặt hệ thống và các **chỉ số định lượng toán học** chuẩn hóa [3, 6, 10, 12].

### 2.4.1. Các tiêu chí đánh giá tổng quát

Một kỹ thuật định vị hiệu quả trong WSNs thường được xem xét trên chín tiêu chí cơ bản [3, 6]:

- **Độ chính xác (*Accuracy*):** Đo mức độ gần nhau giữa tọa độ ước lượng và tọa độ thực của các nút chưa biết.
- **Độ ổn định lặp lại (*Precision*):** Phản ánh tính nhất quán và mức độ phân tán sai số của thuật toán qua nhiều lần chạy hoặc trên các nút khác nhau.
- **Độ phủ (*Coverage*):** Tỷ lệ phần trăm các nút chưa biết được định vị thành công trên toàn miền quan tâm.
- **Khả năng chịu lỗi (*Robustness*):** Đánh giá độ bền vững của thuật toán trước nhiễu sóng vô tuyến (DOI), lỗi đo đạc, sự cố nút hỏng hoặc địa hình có vật cản.
- **Khả năng mở rộng (*Scalability*):** Đánh giá khả năng duy trì độ chính xác và kiểm soát chi phí khi số lượng nút hoặc kích thước miền quan tâm tăng lên.
- **Tuổi thọ mạng (*Network Lifetime*) và Hiệu quả năng lượng (*Energy Efficiency*):** Phản ánh lượng năng lượng tiêu thụ cho truyền thông và tính toán trong quá trình định vị, ảnh hưởng trực tiếp đến thời gian hoạt động của toàn mạng.
- **Độ phức tạp tính toán (*Computational Complexity*):** Đánh giá yêu cầu về CPU, bộ nhớ và độ phức tạp lý thuyết $O(\cdot)$ so với tài nguyên hạn chế của nút cảm biến.
- **Khả năng đáp ứng thời gian thực (*Real-time Performance*):** Đo thời gian xử lý cần thiết để tính toán và cập nhật tọa độ nút.

### 2.4.2. Các chỉ số định lượng và phương pháp kiểm định chuẩn

Xét $N_u$ nút chưa biết có tọa độ thực $(x_u, y_u)$, tọa độ ước lượng $(\hat{x}_u, \hat{y}_u)$ và bán kính truyền thông danh định $R$. Sai số định vị Euclid tại nút $u$ được tính bởi:

$$e_u = \sqrt{(\hat{x}_u - x_u)^2 + (\hat{y}_u - y_u)^2} \tag{2.4}$$

Từ $e_u$, sáu chỉ số định lượng chuẩn được sử dụng xuyên suốt trong các công trình định vị DV-Hop [10, 11, 12]:

1. **Sai số định vị chuẩn hóa trung bình (*Normalized Localization Error* – NLE / ALE theo $R$):** Cho phép so sánh công bằng giữa các mạng có bán kính $R$ khác nhau:

$$\text{NLE} = \frac{1}{N_u \cdot R} \sum_{u=1}^{N_u} e_u \times 100\% \tag{2.5}$$

2. **Sai số toàn phương trung bình căn bậc hai (*Root Mean Square Error* – RMSE):** Đo sai số tuyệt đối (m) và phản ánh rõ các điểm ngoại lai có sai số lớn:

$$\text{RMSE} = \sqrt{\frac{1}{N_u} \sum_{u=1}^{N_u} e_u^2} \tag{2.6}$$

3. **Độ lệch chuẩn (*Standard Deviation* – Std) và Khoảng tứ phân vị (IQR / Boxplot):** Đo mức độ phân tán và tính ổn định của sai số định vị:

$$\text{Std} = \sqrt{\frac{1}{N_u - 1} \sum_{u=1}^{N_u} (e_u - \bar{e})^2}, \quad \text{với } \bar{e} = \frac{1}{N_u} \sum_{u=1}^{N_u} e_u \tag{2.7}$$

4. **Hàm phân bố tích lũy sai số (*Node-Error CDF*):** Cho biết tỷ lệ nút có sai số không vượt quá ngưỡng $\tau$, với $\mathbb{I}(\cdot)$ là hàm chỉ thị [12]:

$$F(\tau) = \frac{1}{N_u} \sum_{u=1}^{N_u} \mathbb{I}(e_u \le \tau) \tag{2.8}$$

5. **Độ phủ định vị (*Coverage*):** Tỷ lệ phần trăm số nút định vị thành công ($N_{\text{loc}}$) trên tổng số nút chưa biết:

$$\text{Coverage} = \frac{N_{\text{loc}}}{N_u} \times 100\% \tag{2.9}$$

6. **Thời gian thực thi (`Runtime`) và Độ phức tạp $O(\cdot)$:** Đánh giá chi phí tính toán thực tế cùng đường cong hội tụ theo số vòng lặp [10].

Bên cạnh các chỉ số công thức, các nghiên cứu chuẩn quốc tế giai đoạn 2024–2026 [10, 12] thường đánh giá độ nhạy thuật toán theo tỷ lệ nút neo ($Ar$), tổng số nút ($N$), bán kính truyền thông ($R$), bốn dạng topo bất đẳng hướng và nhiều mức `DOI`, kết hợp chạy lặp **Monte Carlo ghép cặp** (cố định cùng `random seed`), phân tích cắt bỏ thành phần (**Ablation Study**) và kiểm định thống kê phi tham số (**Wilcoxon**, **Friedman–Holm** ở mức ý nghĩa $p < 0{,}05$) để bảo đảm kết luận khách quan (**Bảng 2.3**).

*Bảng 2.3. Tổng hợp các chỉ số và phương pháp đánh giá định lượng trong định vị WSNs.*

| Nhóm đánh giá | Chỉ số / Phương pháp chuẩn | Ý nghĩa đánh giá |
| :--- | :--- | :--- |
| **Độ chính xác** | `NLE / ALE (%)`, `RMSE (m)`, `Node-error CDF` | Sai số tương đối theo $R$, sai số tuyệt đối nhạy ngoại lai và phân bố sai số toàn mạng. |
| **Độ ổn định & độ phủ** | `Std`, `IQR (Boxplot)`, `Coverage (%)` | Tính nhất quán qua các lần chạy và tỷ lệ nút định vị thành công. |
| **Chi phí tính toán** | `Runtime (s)`, độ phức tạp $O(\cdot)$ | Đánh đổi giữa độ chính xác và thời gian xử lý. |
| **Độ bền vững & thống kê** | Khảo sát $Ar, N, R$, 4 topo, `DOI`; Monte Carlo ghép cặp, Ablation, **Wilcoxon & Friedman–Holm** | Kiểm chứng khả năng mở rộng, chống nhiễu và ý nghĩa thống kê ($p < 0{,}05$). |
