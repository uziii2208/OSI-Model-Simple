# Dự Án Môn Học: MAC Protocol trong Mạng Máy Tính

## Mô tả Dự Án
Dự án này được thực hiện cho môn học Mạng Máy Tính, nhằm nghiên cứu và minh họa chi tiết về MAC Protocol (Media Access Control Protocol) trong mô hình OSI. Tập trung vào các giao thức mạng LAN (Local Area Network) và các phương pháp truy cập kênh phổ biến: FDMA (Frequency Division Multiple Access), TDMA (Time Division Multiple Access), và CDMA (Code Division Multiple Access). 

Mục đích chính là cung cấp minh họa trực quan và giải thích kỹ lưỡng để trình bày cho giảng viên, giúp dễ dàng hiểu và hình dung các khái niệm trừu tượng. Dự án không chỉ dừng ở lý thuyết mà còn bao gồm các sơ đồ minh họa bằng Mermaid để làm rõ từng cơ chế hoạt động.

## Mục Tiêu
- Hiểu rõ vai trò của MAC Protocol trong lớp Liên kết Dữ liệu (Data Link Layer) của mô hình OSI.
- Giải thích chi tiết cơ chế hoạt động của từng phương pháp truy cập kênh.
- So sánh ưu nhược điểm giữa các phương pháp.
- Cung cấp minh họa trực quan để hỗ trợ thuyết trình.
- Gợi ý sử dụng công cụ mô phỏng nếu cần minh chứng thực tế.

## Tổng Quan Về Mô Hình OSI Và MAC Protocol
Mô hình OSI (Open Systems Interconnection) là một khung tham chiếu tiêu chuẩn để mô tả cách các hệ thống mạng giao tiếp với nhau, gồm 7 lớp. MAC Protocol thuộc lớp 2 - Lớp Liên kết Dữ liệu (Data Link Layer), chịu trách nhiệm kiểm soát truy cập vào môi trường truyền dẫn vật lý (Physical Layer).

MAC Protocol đảm bảo rằng nhiều thiết bị có thể chia sẻ cùng một kênh truyền mà không gây xung đột, đặc biệt trong mạng LAN nơi nhiều nút kết nối chung một đường truyền. Các phương pháp chính bao gồm FDMA, TDMA, và CDMA, mỗi phương pháp sử dụng cách phân chia tài nguyên khác nhau để tránh va chạm dữ liệu.

### Minh Họa Mô Hình OSI Với MAC Protocol
Dưới đây là sơ đồ minh họa vị trí của MAC Protocol trong mô hình OSI:

```mermaid
flowchart TD
    A[Layer 7: Application<br>HTTP, FTP] --> B[Layer 6: Presentation<br>Mã hóa, định dạng]
    B --> C[Layer 5: Session<br>Quản lý kết nối]
    C --> D[Layer 4: Transport<br>TCP, UDP]
    D --> E[Layer 3: Network<br>IP Addressing]
    E --> F[Layer 2: Data Link<br>MAC Protocol]
    F --> G[Layer 1: Physical<br>Cáp, sóng radio]
    F --> H[Chức năng MAC]
    H --> I[Ứng dụng: Mạng LAN, Wi-Fi]
    
    H --> J[Kiểm soát truy cập kênh]
    H --> K[Tránh xung đột CSMA/CD]
    H --> L[Phân bổ tài nguyên]
```

## Chi Tiết Các Phương Pháp Truy Cập Kênh

### 1. FDMA (Frequency Division Multiple Access)
FDMA là phương pháp phân chia băng tần (tần số) thành các kênh con riêng biệt cho từng người dùng. Mỗi thiết bị được gán một dải tần số cố định để truyền dữ liệu, tránh xung đột bằng cách sử dụng tần số khác nhau.

**Giải Thích Kỹ Lưỡng**:
- **Cơ Chế Hoạt Động**: Toàn bộ băng thông được chia thành các khoảng tần số nhỏ (sub-channels). Mỗi nút mạng sử dụng một sub-channel độc quyền. Ví dụ, trong hệ thống radio, các đài phát thanh sử dụng tần số khác nhau để tránh nhiễu.
- **Ưu Điểm**: Đơn giản triển khai, không cần đồng bộ thời gian, và hiệu quả cho lưu lượng dữ liệu liên tục (như voice).
- **Nhược Điểm**: Lãng phí băng thông nếu một kênh không được sử dụng đầy đủ; giới hạn số lượng người dùng bởi số lượng sub-channels; nhạy cảm với nhiễu tần số.
- **Ứng Dụng**: Trong mạng di động thế hệ đầu (1G), radio FM, và một số hệ thống truyền hình.

**Minh Họa Bằng Sơ Đồ**:
```mermaid
flowchart LR
    A[Băng Thông Tổng] --> B[Sub-channel 1]
    A --> C[Sub-channel 2]
    A --> D[Sub-channel 3]
    B --> E[Truyền dữ liệu]
    C --> E
    D --> E
    
    subgraph Thiết bị
    B -- 100-200 MHz --- User1[Thiết bị A]
    C -- 200-300 MHz --- User2[Thiết bị B]
    D -- 300-400 MHz --- User3[Thiết bị C]
    end
```

### 2. TDMA (Time Division Multiple Access)
TDMA phân chia thời gian thành các khe thời gian (time slots) cố định, và mỗi thiết bị được gán một hoặc nhiều slot để truyền dữ liệu. Các thiết bị phải đồng bộ thời gian để tránh chồng chéo.

**Giải Thích Kỹ Lưỡng**:
- **Cơ Chế Hoạt Động**: Thời gian được chia thành các khung (frames), mỗi khung gồm nhiều slot. Mỗi nút chỉ truyền trong slot của mình. Ví dụ, trong GSM (2G), nhiều cuộc gọi chia sẻ cùng tần số nhưng ở các slot thời gian khác nhau.
- **Ưu Điểm**: Hiệu quả sử dụng băng thông (không lãng phí tần số), phù hợp cho dữ liệu burst (không liên tục), và dễ mở rộng số lượng người dùng.
- **Nhược Điểm**: Yêu cầu đồng bộ thời gian chính xác (sử dụng clock chung), độ trễ nếu slot không được sử dụng, và nhạy cảm với lỗi đồng bộ.
- **Ứng Dụng**: Trong mạng di động 2G (GSM), Bluetooth, và một số hệ thống vệ tinh.

**Minh Họa Bằng Sơ Đồ**:
```mermaid
timeline
    title Khung Thời Gian TDMA
    Frame 1 : Slot 1 (Thiết bị A) : Slot 2 (Thiết bị B) : Slot 3 (Thiết bị C)
    Frame 2 : Slot 1 (Thiết bị A) : Slot 2 (Thiết bị B) : Slot 3 (Thiết bị C)
    subgraph "Ưu Nhược"
    H[Ưu: Tiết kiệm băng thông]
    I[Nhược: Cần đồng bộ thời gian]
    end
```

### 3. CDMA (Code Division Multiple Access)
CDMA sử dụng mã hóa (codes) để phân biệt các tín hiệu từ nhiều thiết bị, cho phép chúng truyền đồng thời trên cùng tần số và thời gian. Mỗi thiết bị được gán một mã orthogonal (vuông góc) để mã hóa dữ liệu.

**Giải Thích Kỹ Lưỡng**:
- **Cơ Chế Hoạt Động**: Dữ liệu được nhân với mã code (spreading code) để lan tỏa tín hiệu. Bên nhận sử dụng mã tương ứng để giải mã, loại bỏ nhiễu từ các mã khác. Ví dụ, trong 3G (UMTS), nhiều người dùng chia sẻ băng thông bằng mã CDMA.
- **Ưu Điểm**: Bảo mật cao (do mã hóa), chống nhiễu tốt, và sử dụng tối ưu băng thông (không phân chia cố định).
- **Nhược Điểm**: Phức tạp tính toán (yêu cầu xử lý tín hiệu số mạnh), giới hạn bởi số lượng mã orthogonal, và hiệu suất giảm khi số người dùng tăng (multiple access interference).
- **Ứng Dụng**: Trong mạng di động 3G, GPS, và Wi-Fi (một phần).

**Minh Họa Bằng Sơ Đồ**:
```mermaid
graph TD
    A[Thiết bị A<br>Mã Code: 1010] --> B[Truyền đồng thời<br>trên cùng tần số/thời gian]
    C[Thiết bị B<br>Mã Code: 1100] --> B
    D[Thiết bị C<br>Mã Code: 0110] --> B
    B --> E[Bên nhận: Giải mã bằng code tương ứng<br>Lọc bỏ nhiễu từ mã khác]
    subgraph "Ưu Nhược"
    J[Ưu: Bảo mật, chống nhiễu]
    K[Nhược: Phức tạp, giới hạn mã]
    end
```

## So Sánh Các Phương Pháp
Dưới đây là bảng so sánh chi tiết:

| Phương Pháp | Phân Chia Tài Nguyên | Ưu Điểm | Nhược Điểm | Ứng Dụng Tiêu Biểu |
|-------------|----------------------|---------|------------|-------------------|
| FDMA       | Tần số              | Đơn giản, không cần đồng bộ | Lãng phí băng thông, giới hạn người dùng | Radio FM, 1G di động |
| TDMA       | Thời gian           | Tiết kiệm băng thông, dễ mở rộng | Cần đồng bộ, độ trễ | GSM (2G), Bluetooth |
| CDMA       | Mã hóa              | Bảo mật cao, sử dụng tối ưu | Phức tạp, nhiễu khi đông người dùng | 3G di động, GPS |

## Các Bước Thực Hiện Dự Án
1. **Nghiên cứu Lý Thuyết**: Đọc tài liệu về OSI, MAC, và các phương pháp truy cập kênh từ sách giáo khoa hoặc nguồn uy tín.
2. **Thiết Kế Minh Họa**: Sử dụng Mermaid để vẽ sơ đồ chi tiết như trên.
3. **Chuẩn Bị Thuyết Trình**: Tạo slide PowerPoint hoặc Google Slides, tích hợp sơ đồ và giải thích từng phần.
4. **Mô Phỏng (Tùy Chọn)**: Sử dụng Cisco Packet Tracer để mô phỏng mạng LAN đơn giản với CSMA/CD (một biến thể của MAC), ví dụ: Kết nối 4 PC qua hub và quan sát xung đột gói tin.

## Packet Tracer: Có Nên Sử Dụng?
- **Có**: Để minh họa thực tế, bạn có thể tạo một topology mạng LAN với switch/router và cấu hình MAC address. Ví dụ: Mô phỏng TDMA bằng cách thiết lập thời gian slot thủ công (dù Packet Tracer không hỗ trợ trực tiếp FDMA/CDMA, nhưng hữu ích cho CSMA).
- **Không**: Nếu tập trung lý thuyết, sơ đồ Mermaid là đủ. Packet Tracer phù hợp nếu giảng viên yêu cầu demo thực tế.
- **Gợi Ý**: Bắt đầu với mạng đơn giản: 3 PC kết nối qua switch, gửi gói tin và xem log để giải thích truy cập kênh.

## Kết Luận
Dự án này cung cấp cái nhìn toàn diện và chi tiết về MAC Protocol, với minh họa trực quan giúp dễ dàng trình bày. Các phương pháp FDMA, TDMA, CDMA đều có vai trò quan trọng trong mạng LAN, tùy thuộc vào yêu cầu cụ thể. Nếu cần mở rộng, có thể thêm phần về các protocol hiện đại như CSMA/CA trong Wi-Fi.

## Tài Liệu Tham Khảo
- Sách: "Computer Networking: A Top-Down Approach" bởi Kurose và Ross.
- Tài nguyên trực tuyến: Tài liệu Cisco về OSI Model.