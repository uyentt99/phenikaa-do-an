# 1. Tổng quan về mạng cảm biến không dây

## 1.1. Mạng cảm biến không dây và kiến trúc mạng

Cảm biến là thiết bị có khả năng chuyển đổi các kích thích vật lý từ môi trường xung quanh (như ánh sáng, nhiệt độ, độ ẩm, áp suất, rung động hoặc nồng độ khí) thành tín hiệu điện và tín hiệu số. Khi tích hợp đơn vị cảm biến cùng với bộ vi điều khiển, bộ lưu trữ, bộ thu phát vô tuyến và bộ cấp nguồn, ta thu được một **nút cảm biến** (*sensor node*) có khả năng tự cảm nhận, xử lý sơ bộ và truyền thông tin không dây [1, 2]. Nhờ sự tiến bộ nhanh chóng của công nghệ vi điện tử, các nút cảm biến ngày càng được chế tạo với kích thước nhỏ gọn và chi phí thấp, cho phép triển khai số lượng lớn trên một vùng địa lý cần giám sát, gọi là **miền quan tâm** [1].

Một **mạng cảm biến không dây** (*Wireless Sensor Network* – WSN) được hình thành từ tập hợp lớn các nút cảm biến triển khai trong miền quan tâm cùng với một hoặc nhiều **trạm thu phát** (*sink* hoặc *base station*) [1, 2]. Các nút cảm biến thực hiện đo đạc liên tục và chuyển tiếp dữ liệu không dây theo cơ chế đa bước nhảy (*multi-hop*) về trạm thu phát. Khác với nút cảm biến có tài nguyên hạn chế, trạm thu phát thường có nguồn năng lượng ổn định và năng lực tính toán cao, vừa đóng vai trò trung tâm thu thập – phân tích dữ liệu, vừa điều phối quản lý mạng và kết nối tới người dùng cuối hoặc hệ thống IoT bên ngoài [1, 2].

### 1.1.1. Cấu trúc phần cứng của nút cảm biến

Về mặt phần cứng, mỗi nút cảm biến không dây thông thường được cấu thành từ bốn khối cơ bản và một số thành phần mở rộng tùy theo mục đích ứng dụng [1, 2] (**Hình 1.1**):

- **Khối cảm biến (*Sensing Unit*):** Bao gồm một hoặc nhiều đầu dò cảm biến thu nhận tín hiệu vật lý và bộ chuyển đổi tương tự – số (*Analog-to-Digital Converter* – ADC) đưa tín hiệu về dạng số để xử lý.
- **Khối xử lý (*Processing Unit*):** Gồm bộ vi điều khiển (MCU) tiêu thụ điện năng thấp và bộ nhớ dung lượng nhỏ (RAM/Flash), đảm nhiệm việc điều phối hoạt động của nút, tổng hợp dữ liệu cục bộ và thực thi các giao thức định tuyến, định vị.
- **Khối thu phát vô tuyến (*Transceiver Unit*):** Thực hiện kết nối không dây giữa các nút lân cận theo các chuẩn công suất thấp (như IEEE 802.15.4/ZigBee, BLE, LoRa) với bốn trạng thái vận hành: phát (*transmit*), thu (*receive*), chờ (*idle*) và ngủ (*sleep*).
- **Khối nguồn (*Power Unit*):** Thường dùng pin dung lượng hữu hạn, có thể bổ sung mạch thu hoạch năng lượng (*energy harvesting*) từ môi trường (năng lượng mặt trời, rung động, nhiệt) nhằm kéo dài thời gian sống của nút [1].
- **Thành phần mở rộng (tùy chọn):** Bộ định vị GPS (chỉ lắp trên một tỷ lệ nhỏ nút neo để tiết kiệm chi phí và năng lượng) hoặc bộ phận hỗ trợ di chuyển (*mobilizer*) đối với mạng cảm biến di động [2, 3].

```mermaid
flowchart LR
    subgraph Node["Nút cảm biến không dây (Sensor Node)"]
        S["Khối cảm biến<br/>(Sensor + ADC)"] --> P["Khối xử lý<br/>(MCU + Bộ nhớ)"]
        P <--> T["Khối thu phát vô tuyến<br/>(RF Transceiver)"]
        PWR["Khối nguồn<br/>(Pin / Thu hoạch năng lượng)"] -.-> S
        PWR -.-> P
        PWR -.-> T
        OPT["Mô-đun mở rộng<br/>(GPS ở nút neo / Mobilizer)"] -.-> P
    end
```

*Hình 1.1. Cấu trúc phần cứng cơ bản của một nút cảm biến không dây.*

### 1.1.2. Phân loại nút và kiến trúc mạng

Trong bài toán định vị, các nút trong WSN thường được chia thành ba nhóm theo chức năng vận hành [3, 4]: các **nút cảm biến thông thường (*sensor nodes*)** đảm nhiệm đo đạc và chuyển tiếp tin; các **nút neo (*anchor nodes*)** biết chính xác tọa độ của mình nhờ GPS hoặc cấu hình thủ công ban đầu (thường chiếm tỷ lệ $10\%–30\%$ tổng số nút); và các **nút chưa biết (*unknown nodes*)** cần dựa vào nút neo và thông tin kết nối lân cận để ước lượng tọa độ.

Tùy vào phương thức tổ chức và truyền tin, WSNs có thể áp dụng nhiều cấu trúc topo khác nhau như hình sao (*star*), cây phân cấp (*tree*), lưới (*mesh*) hoặc lai ghép (*hybrid*) [1, 2], được tổng hợp trong **Bảng 1.1**.

*Bảng 1.1. Phân loại các dạng kiến trúc topo mạng phổ biến trong WSNs [1, 2].*

| Cấu trúc topo | Đặc điểm kết nối | Ưu điểm chính | Hạn chế chính |
| :--- | :--- | :--- | :--- |
| **Hình sao (*Star*)** | Các nút cảm biến truyền trực tiếp (1-hop) tới trạm thu phát trung tâm. | Cấu trúc đơn giản, độ trễ thấp, dễ đồng bộ. | Phạm vi phủ hẹp; trạm thu phát dễ quá tải và tạo điểm lỗi đơn. |
| **Cây / Phân cấp (*Tree / Cluster*)** | Tổ chức theo phân cấp cụm; nút trưởng cụm gom dữ liệu và chuyển tiếp lên cấp trên. | Tiết kiệm năng lượng nhờ tổng hợp dữ liệu, mở rộng quy mô tốt. | Khi nút cha hoặc trưởng cụm cạn pin, nhánh con bị ngắt kết nối. |
| **Lưới (*Mesh*)** | Các nút liên kết ngang hàng đa chặng (*multi-hop*) với nhiều tuyến truyền dự phòng. | Độ tin cậy cao, tự phục hồi khi gặp nút hỏng hoặc vật cản; phổ biến trong DV-Hop. | Độ phức tạp định tuyến và chi phí bản tin điều khiển cao hơn. |
| **Lai ghép (*Hybrid*)** | Kết hợp mạng hình sao ở tầng cục bộ và mạng lưới ở tầng trục chuyển tiếp. | Cân bằng tốt giữa hiệu quả năng lượng, độ tin cậy và khả năng mở rộng. | Thiết kế giao thức và quản lý mạng phức tạp hơn. |

Bên cạnh dạng topo, dựa trên đặc tính phần cứng và cơ chế vận hành, mạng cảm biến không dây còn được phân loại theo ba cặp tiêu chí cơ bản sau [1, 3]:

- **Mạng đồng nhất và mạng không đồng nhất:** Trong mạng đồng nhất, mọi nút cảm biến có năng lực cảm nhận, xử lý, bộ nhớ và bán kính truyền thông như nhau. Ngược lại, mạng không đồng nhất bao gồm nhiều loại nút có cấu hình phần cứng và nguồn năng lượng khác nhau nhằm tối ưu hóa nhiệm vụ chuyên biệt.
- **Mạng tĩnh và mạng di động:** Trong mạng tĩnh, vị trí các nút cảm biến cố định sau khi được rải trên miền quan tâm — đây là mô hình tiêu chuẩn của đa số bài toán định vị DV-Hop. Trong mạng di động, các nút cảm biến hoặc trạm thu phát có thể dịch chuyển theo thời gian, giúp linh hoạt mở rộng vùng bao phủ nhưng làm tăng tiêu hao năng lượng và độ phức tạp cập nhật topo.
- **Mạng đơn chặng (*single-hop*) và đa chặng (*multi-hop*):** Ở mạng *single-hop*, nút cảm biến gửi dữ liệu trực tiếp về trạm thu phát, chỉ phù hợp với vùng nhỏ. Ở mạng *multi-hop*, dữ liệu được chuyển tiếp qua nhiều nút trung gian, giúp mở rộng miền quan tâm và giảm công suất phát vô tuyến trên từng chặng.

## 1.2. Ứng dụng và thách thức của WSNs

### 1.2.1. Ứng dụng của WSNs

Nhờ khả năng triển khai nhanh, hoạt động tự trị và thu thập dữ liệu liên tục trên diện rộng, WSNs đã chứng minh giá trị thực tiễn trong nhiều lĩnh vực quan trọng [1, 2]:

- **Giám sát môi trường và phòng chống thiên tai:** Các nút cảm biến được bố trí trong rừng, lưu vực sông hoặc khu vực đồi núi để theo dõi chất lượng không khí, mức độ ô nhiễm nguồn nước, mực nước lũ, nguy cơ sạt lở đất và phát hiện sớm cháy rừng [1, 2].
- **Nông nghiệp thông minh:** Mạng cảm biến đo độ ẩm đất, nhiệt độ, cường độ ánh sáng và các thông số dinh dưỡng theo từng khu vực canh tác, từ đó hỗ trợ hệ thống tưới tiêu và bón phân tự động chính xác [1, 2].
- **Y tế và chăm sóc sức khỏe:** Theo dõi từ xa các chỉ số sinh tồn của bệnh nhân tại bệnh viện hoặc tại nhà, kết hợp định vị hỗ trợ cảnh báo và ứng cứu khẩn cấp kịp thời [2, 3].
- **Công nghiệp và đô thị thông minh:** Giám sát kết cấu cầu đường, theo dõi an toàn hầm mỏ, kiểm soát dây chuyền sản xuất, quản lý giao thông và hệ thống bãi đỗ xe thông minh [1, 2].
- **An ninh, quốc phòng và cứu hộ cứu nạn:** Giám sát biên giới, phát hiện xâm nhập trái phép và hỗ trợ định vị mục tiêu hoặc lực lượng cứu hộ trong điều kiện mất hạ tầng viễn thông cố định [1, 3].

### 1.2.2. Thách thức của WSNs

Song hành với tiềm năng ứng dụng rộng lớn, việc thiết kế và vận hành WSNs trong điều kiện thực tế vẫn đối mặt với nhiều thách thức kỹ thuật [1, 2, 3]:

- **Hạn chế về năng lượng:** Phần lớn nút cảm biến hoạt động bằng pin dung lượng nhỏ và khó thay thế hoặc sạc lại sau khi triển khai. Vì hoạt động thu phát vô tuyến tiêu tốn năng lượng lớn hơn nhiều so với tính toán nội bộ, mọi giao thức định tuyến và định vị đều phải hạn chế tối đa số gói tin trao đổi [1, 3].
- **Giới hạn tài nguyên phần cứng và chi phí:** Để triển khai mật độ lớn với chi phí thấp, nút cảm biến có năng lực xử lý và bộ nhớ hạn chế, khiến việc trang bị GPS hoặc các bộ đo thời gian/góc độ phân giải cao cho toàn bộ mạng trở nên bất khả thi [2, 3].
- **Ảnh hưởng của môi trường truyền thông và địa hình:** Suy hao đường truyền, hiệu ứng đa đường (*multipath*), che khuất (*shadowing*) và chướng ngại vật vật lý khiến vùng phủ sóng thực tế bị méo và phá vỡ tính đồng đều của kết nối mạng [3].
- **Khả năng mở rộng và độ tin cậy:** Mạng phải duy trì hiệu năng ổn định khi quy mô tăng lên hàng trăm nút, đồng thời chịu được sự cố nút hỏng, nút cạn pin làm thay đổi cấu trúc topo cục bộ [1, 3].
- **Bài toán định vị và bảo mật:** Việc định vị chính xác các nút trong điều kiện không đo khoảng cách, tỷ lệ nút neo thấp và môi trường có vật cản vẫn là thách thức mở, song song với yêu cầu đảm bảo tính toàn vẹn dữ liệu và chống các tấn công giả mạo vị trí [3].

Có thể thấy, WSNs vừa mang lại nhiều ứng dụng thiết thực trên quy mô lớn, vừa chịu các ràng buộc khắt khe về tài nguyên, năng lượng và điều kiện môi trường thực tế. Chính sự kết hợp giữa yêu cầu ứng dụng và các giới hạn kỹ thuật này đã thúc đẩy nhiều nghiên cứu chuyên sâu về bài toán định vị nút cảm biến — nội dung sẽ được trình bày chi tiết trong Phần 2.
