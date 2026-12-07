# 3. Thuật toán DV-Hop và phân tích sai số

## 3.1. Thuật toán DV-Hop truyền thống

Thuật toán **DV-Hop** (*Distance Vector-Hop*) do Niculescu và Nath đề xuất năm 2003 [4] là phương pháp định vị không đo khoảng cách kinh điển, hoạt động dựa trên cơ chế định tuyến vectơ khoảng cách. Ý tưởng cốt lõi của DV-Hop là thay thế phép đo khoảng cách vật lý trực tiếp bằng tích giữa số bước nhảy tối thiểu và khoảng cách trung bình mỗi bước nhảy trong mạng. Quy trình thực thi của thuật toán gồm ba giai đoạn tuần tự như sau.

### 3.1.1. Giai đoạn 1: Xác định số bước nhảy tối thiểu

Mỗi nút neo $A_i$ ($i = 1, 2, \dots, N_a$) khởi tạo và phát quảng bá (*flooding*) một gói tin định vị có cấu trúc $\{ID_i,\; (x_i, y_i),\; h_i\}$, trong đó $(x_i, y_i)$ là tọa độ thực của nút neo $A_i$ và bộ đếm bước nhảy ban đầu được gán $h_i = 0$ [4].

Khi một nút $v$ bất kỳ trong mạng nhận được gói tin từ nút neo $A_i$ kèm giá trị bước nhảy $h$, nút $v$ kiểm tra bảng định tuyến cục bộ của mình. Nếu $v$ chưa từng ghi nhận $ID_i$, hoặc giá trị $h + 1$ nhỏ hơn số bước nhảy hiện lưu $h_{vi}$, nút $v$ cập nhật $h_{vi} \leftarrow h + 1$ và tiếp tục phát quảng bá gói tin tới các nút lân cận với bộ đếm tăng thêm 1. Ngược lại, nếu $h + 1 \ge h_{vi}$, gói tin bị loại bỏ để tránh truyền lặp vô hạn. Kết thúc Giai đoạn 1, mọi nút thuộc cùng thành phần liên thông đều xác định được số bước nhảy ngắn nhất $h_{vi}$ tới tất cả các nút neo [4].

### 3.1.2. Giai đoạn 2: Ước lượng khoảng cách trung bình mỗi bước nhảy và khoảng cách tới nút neo

Sau khi nhận được tọa độ và số bước nhảy tối thiểu tới các nút neo khác, mỗi nút neo $A_i$ tính khoảng cách trung bình trên mỗi bước nhảy ($\text{HopSize}_i$) dựa trên tỷ số giữa tổng khoảng cách Euclid thực và tổng số bước nhảy tới các nút neo còn lại [4]:

$$\text{HopSize}_i = \frac{\sum_{j=1,\, j \neq i}^{N_a} \sqrt{(x_i - x_j)^2 + (y_i - y_j)^2}}{\sum_{j=1,\, j \neq i}^{N_a} h_{ij}} \tag{3.1}$$

Tiếp theo, các nút neo phát tán giá trị $\text{HopSize}_i$ của mình vào mạng. Mỗi nút chưa biết $u$ chỉ giữ lại giá trị $\text{HopSize}_{i^*}$ đầu tiên mà nó nhận được — tương ứng với nút neo $A_{i^*}$ gần nó nhất về số bước nhảy — và dùng giá trị này để ước lượng khoảng cách tới mọi nút neo $A_i$ ($i = 1, \dots, N_a$) [4]:

$$\hat{d}_{ui} = h_{ui} \cdot \text{HopSize}_{i^*} \tag{3.2}$$

### 3.1.3. Giai đoạn 3: Ước lượng tọa độ nút chưa biết

Khi đã có tập khoảng cách ước lượng $\{\hat{d}_{u1}, \dots, \hat{d}_{u,N_a}\}$ tới $N_a \ge 3$ nút neo không đồng thẳng hàng, tọa độ thực $(x_u, y_u)$ của nút chưa biết $u$ thỏa mãn hệ phương trình hình học [4]:

$$\begin{cases}
(x_u - x_1)^2 + (y_u - y_1)^2 = \hat{d}_{u1}^2 \\
(x_u - x_2)^2 + (y_u - y_2)^2 = \hat{d}_{u2}^2 \\
\qquad\qquad \vdots \\
(x_u - x_{N_a})^2 + (y_u - y_{N_a})^2 = \hat{d}_{u,N_a}^2
\end{cases} \tag{3.3}$$

Để tuyến tính hóa hệ phương trình bậc hai (3.3), ta lấy lần lượt $N_a - 1$ phương trình đầu trừ đi phương trình thứ $N_a$, thu được hệ phương trình đại số tuyến tính dạng ma trận $\mathbf{A}\mathbf{X} = \mathbf{b}$ [4, 13]:

$$\mathbf{A} = \begin{bmatrix}
2(x_1 - x_{N_a}) & 2(y_1 - y_{N_a}) \\
2(x_2 - x_{N_a}) & 2(y_2 - y_{N_a}) \\
\vdots & \vdots \\
2(x_{N_a - 1} - x_{N_a}) & 2(y_{N_a - 1} - y_{N_a})
\end{bmatrix}, \quad
\mathbf{X} = \begin{bmatrix} x_u \\ y_u \end{bmatrix}, \quad
\mathbf{b} = \begin{bmatrix}
x_1^2 - x_{N_a}^2 + y_1^2 - y_{N_a}^2 + \hat{d}_{u,N_a}^2 - \hat{d}_{u1}^2 \\
x_2^2 - x_{N_a}^2 + y_2^2 - y_{N_a}^2 + \hat{d}_{u,N_a}^2 - \hat{d}_{u2}^2 \\
\vdots \\
x_{N_a - 1}^2 - x_{N_a}^2 + y_{N_a - 1}^2 - y_{N_a}^2 + \hat{d}_{u,N_a}^2 - \hat{d}_{u,N_a-1}^2
\end{bmatrix} \tag{3.4}$$

Nghiệm ước lượng tọa độ $(\hat{x}_u, \hat{y}_u)^T$ được tính theo phương pháp bình phương tối thiểu thông thường (*Ordinary Least Squares* – OLS) [4, 13]:

$$\hat{\mathbf{X}} = (\mathbf{A}^T \mathbf{A})^{-1} \mathbf{A}^T \mathbf{b} \tag{3.5}$$

với điều kiện ma trận $\mathbf{A}^T \mathbf{A}$ khả nghịch (tức các nút neo không đồng thẳng hàng).

### 3.1.4. Ví dụ minh họa trên mạng 5 nút

Để minh họa trực quan quy trình tính toán của DV-Hop truyền thống, xét một mạng nhỏ gồm 5 nút triển khai trên miền 2D với bán kính truyền thông đồng nhất $R = 30\text{ m}$ (mô hình UDG): ba nút neo đặt tại $A_1(0, 0)$, $A_2(50, 0)$, $A_3(25, 45)$; một nút trung chuyển $N_1(25, 10)$; và một nút cần định vị $U(20, 25)$ (**Hình 3.1**).

```mermaid
graph TD
    A3["A3 (25, 45)<br/>[Nút neo]"] ---|d = 20.62 m| U["U (20, 25)<br/>[Nút cần định vị]"]
    U ---|d = 15.81 m| N1["N1 (25, 10)<br/>[Nút trung chuyển]"]
    N1 ---|d = 26.93 m| A1["A1 (0, 0)<br/>[Nút neo]"]
    N1 ---|d = 26.93 m| A2["A2 (50, 0)<br/>[Nút neo]"]
```

*Hình 3.1. Sơ đồ mạng ví dụ 5 nút với bán kính truyền thông $R = 30\text{ m}$.*

Với ngưỡng $R = 30\text{ m}$, mạng có bốn liên kết trực tiếp là $(A_1, N_1)$, $(A_2, N_1)$, $(N_1, U)$ và $(U, A_3)$. Khoảng cách thực và số bước nhảy ngắn nhất thu được sau Giai đoạn 1 được trình bày ở **Bảng 3.1**.

*Bảng 3.1. Khoảng cách thực và số bước nhảy tối thiểu giữa các cặp nút trong mạng ví dụ 5 nút.*

| Cặp nút | Khoảng cách Euclid thực (m) | Đường đi ngắn nhất | Số bước nhảy tối thiểu $h$ |
| :--- | :---: | :--- | :---: |
| $(A_1, A_2)$ | $50{,}0000$ | $A_1 \to N_1 \to A_2$ | $2$ |
| $(A_1, A_3)$ | $51{,}4782$ | $A_1 \to N_1 \to U \to A_3$ | $3$ |
| $(A_2, A_3)$ | $51{,}4782$ | $A_2 \to N_1 \to U \to A_3$ | $3$ |
| $(U, A_1)$ | $32{,}0156$ | $U \to N_1 \to A_1$ | $2$ |
| $(U, A_2)$ | $39{,}0512$ | $U \to N_1 \to A_2$ | $2$ |
| $(U, A_3)$ | $20{,}6155$ | $U \to A_3$ | $1$ |

Ở Giai đoạn 2, áp dụng công thức (3.1) cho ba nút neo ta được:

$$\text{HopSize}_{A_1} = \text{HopSize}_{A_2} = \frac{50{,}0000 + 51{,}4782}{2 + 3} = \frac{101{,}4782}{5} = 20{,}2956\text{ m}$$

$$\text{HopSize}_{A_3} = \frac{51{,}4782 + 51{,}4782}{3 + 3} = \frac{102{,}9563}{6} = 17{,}1594\text{ m}$$

Do $A_3$ là nút neo gần $U$ nhất về số bước nhảy ($h_{U,A_3} = 1$), nút $U$ chọn $\text{HopSize}_{A_3} = 17{,}1594\text{ m}$ để tính khoảng cách ước lượng theo (3.2): $\hat{d}_{U,A_1} = 34{,}3188\text{ m}$ (thực tế $32{,}0156\text{ m}$), $\hat{d}_{U,A_2} = 34{,}3188\text{ m}$ (thực tế $39{,}0512\text{ m}$) và $\hat{d}_{U,A_3} = 17{,}1594\text{ m}$ (thực tế $20{,}6155\text{ m}$).

Sang Giai đoạn 3, chọn $A_3(25, 45)$ làm phương trình trừ cuối trong (3.4), ta thiết lập và giải hệ phương trình tuyến tính:

$$\mathbf{A} = \begin{bmatrix} -50 & -90 \\ 50 & -90 \end{bmatrix}, \quad \mathbf{b} = \begin{bmatrix} -3533{,}3333 \\ -1033{,}3333 \end{bmatrix} \implies \hat{\mathbf{X}} = \begin{bmatrix} 25{,}0000 \\ 25{,}3704 \end{bmatrix}$$

So với tọa độ thực $U(20{,}0;\; 25{,}0)$, sai số định vị đạt $e_U = 5{,}0137\text{ m}$, tương ứng $\text{NLE} = 16{,}71\%\,R$. Ví dụ này cho thấy ngay cả trên một mạng rất nhỏ, liên thông đầy đủ và không có vật cản hay nhiễu sóng, việc lượng tử hóa bước nhảy thành số nguyên ($h_{U,A_1} = h_{U,A_2} = 2 \Rightarrow \hat{d}_{U,A_1} = \hat{d}_{U,A_2}$) đã kéo tọa độ ước lượng $\hat{x}_U$ về đúng trục đối xứng $x = 25\text{ m}$ dù thực tế nút $U$ nằm lệch hẳn về phía $A_1$.

## 3.2. Các nguồn sai số của DV-Hop

Khi triển khai trên môi trường thực tế **2D bất đẳng hướng kết hợp RIM**, sai số định vị của DV-Hop truyền thống tăng lên rất nhanh do tác động cộng hưởng của năm nguồn sai số chính xuyên suốt ba giai đoạn [10, 11, 12, 13]:

- **Sai số lượng tử hóa bước nhảy (Giai đoạn 1):** Mọi nút nằm trong phạm vi truyền thông 1-hop $(0, R]$ đều được gán cùng giá trị $h = 1$, không phân biệt khoảng cách thực gần hay xa. Sự rời rạc hóa này gây sai lệch ngay từ bước nhảy đầu tiên, đặc biệt rõ khi mật độ nút thưa hoặc bán kính $R$ lớn [10, 13].
- **Sai số đường đi gấp khúc (*Detour Path*) trên mạng bất đẳng hướng (Giai đoạn 1–2):** Trên các topo có vật cản hoặc lỗ hổng như chữ C, chữ O hay chữ H, đường đi ngắn nhất giữa nút chưa biết và nút neo buộc phải đi vòng quanh biên vật cản [10, 12]. Khi đó, chiều dài thực của tuyến truyền lớn hơn rất nhiều so với khoảng cách đường chim bay, khiến số bước nhảy $h_{ui}$ tăng vọt và khoảng cách ước lượng $\hat{d}_{ui}$ bị phóng đại nghiêm trọng, đồng thời kéo sai lệch giá trị $\text{HopSize}_i$ giữa các cặp nút neo [10].
- **Sai số tích lũy đa bước nhảy và méo sóng vô tuyến RIM (Giai đoạn 2):** Sai số trên từng bước nhảy bị cộng dồn tuyến tính theo $h_{ui}$, trong khi việc chỉ sử dụng duy nhất $\text{HopSize}_{i^*}$ của nút neo gần nhất không phản ánh được sự thay đổi mật độ nút trên toàn miền quan tâm [11, 13]. Ngoài ra, dưới mô hình **RIM** ($\text{DOI} > 0$), bán kính truyền thông thay đổi theo góc phương vị làm đứt hoặc thêm ngẫu nhiên các liên kết 1-hop và phá vỡ tính đối xứng của đồ thị kết nối [7, 8, 9].
- **Hiện tượng nghiệm đối xứng (*Flip Ambiguity*) và cấu hình neo suy biến (Giai đoạn 3):** Khi tập nút neo gần thẳng hàng hoặc tập trung về cùng một phía của nút chưa biết (thường gặp ở vùng biên mạng hoặc trên một nhánh của topo chữ C/H), tồn tại nghiệm giả đối xứng qua trục nối các nút neo vẫn cho sai lệch khoảng cách rất nhỏ [11, 12]. Nếu ma trận $\mathbf{A}$ có số điều kiện lớn (GDOP xấu), nhiễu nhỏ trong vectơ $\mathbf{b}$ cũng bị khuếch đại mạnh vào tọa độ ước lượng [12].
- **Tính nhạy cảm với ngoại lai của phép bình phương tối thiểu OLS (Giai đoạn 3):** Việc chọn cố định nút neo thứ $N_a$ làm phương trình trừ chung khiến mọi sai số ở $\hat{d}_{u,N_a}$ lan truyền sang toàn bộ $N_a - 1$ hàng của vectơ $\mathbf{b}$ [13]. Bên cạnh đó, OLS đánh trọng số ngang nhau cho mọi nút neo (kể cả nút neo ở rất xa bị vòng qua vật cản), nên chỉ một nút neo ngoại lai có thể kéo lệch đáng kể vị trí ước lượng [11, 13].

```mermaid
flowchart TD
    E1["1. Đường gấp khúc (Detour Path)<br/>Vật cản C/O/H-shape → h_ui tăng vọt → d_hat >> d_thực"]
    E2["2. Méo sóng vô tuyến RIM (DOI > 0)<br/>R(θ) không đều → thay đổi liên kết 1-hop & HopSize"]
    E3["3. Nghiệm đối xứng (Flip Ambiguity) & OLS<br/>Nút neo gần thẳng hàng / ngoại lai → nghiệm bị kéo lệch"]

    E1 --> OUT["Sai số định vị tăng cao trong DV-Hop gốc<br/>(NLE thường vượt 40%–80% R trên mạng bất đẳng hướng)"]
    E2 --> OUT
    E3 --> OUT
```

*Hình 3.2. Minh họa ba cơ chế gây sai số chủ đạo của DV-Hop trên môi trường bất đẳng hướng.*

*Bảng 3.2. Tổng hợp các nguồn sai số chính của thuật toán DV-Hop truyền thống.*

| Nguồn sai số | Giai đoạn phát sinh | Nguyên nhân chính | Mức độ tác động trên 2D Anisotropic + RIM |
| :--- | :---: | :--- | :--- |
| **Lượng tử hóa bước nhảy** | Giai đoạn 1 | Rời rạc hóa khoảng cách liên tục thành số hop nguyên. | Trung bình – Cao (nhất là mật độ thấp, $R$ lớn). |
| **Đường đi gấp khúc (*Detour*)** | Giai đoạn 1–2 | Vật cản/lỗ hổng làm đường đi dài hơn nhiều đường thẳng. | **Rất cao** (nguồn sai số chi phối trên C/O/H-shape). |
| **Tích lũy sai số & `HopSize` cục bộ** | Giai đoạn 2 | Chỉ dùng 1 `HopSize` gần nhất; sai số tăng theo $h_{ui}$. | Cao (tăng mạnh khi mở rộng miền quan tâm). |
| **Méo sóng vô tuyến (RIM/DOI)** | Giai đoạn 1–2 | Vùng phủ không tròn đều gây biến động liên kết 1-hop. | Trung bình – Cao (tăng theo mức `DOI`). |
| **Suy biến OLS & *Flip Ambiguity*** | Giai đoạn 3 | Trọng số ngang nhau, lan truyền sai số nút neo cuối, hình học xấu. | **Rất cao** (tạo ngoại lai sai số lớn ở vùng biên). |

Những phân tích trên cho thấy muốn nâng cao đáng kể độ chính xác định vị trong điều kiện thực tế, không thể chỉ điều chỉnh đơn lẻ một tham số mà cần hiểu rõ các hướng cải tiến đã được đề xuất cho từng giai đoạn của DV-Hop. Phần 4 tiếp theo sẽ hệ thống hóa các nghiên cứu liên quan giai đoạn 2003–2026.
