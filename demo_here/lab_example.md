# Lab: Minh Họa MAC Protocol Trên Packet Tracer

## Mục Tiêu
- Tạo mô phỏng mạng LAN đơn giản để quan sát cơ chế truy cập đa phương tiện
- Minh họa xung đột và cách MAC Protocol giải quyết
- Phân tích cách hoạt động của CSMA/CD trong môi trường thực tế

## Chuẩn Bị
1. Cisco Packet Tracer (phiên bản 7.0 trở lên)
2. Thời gian thực hiện: 30-45 phút

## Topology
```mermaid
graph LR
    PC1[PC-1] --- H[Hub]
    PC2[PC-2] --- H
    PC3[PC-3] --- H
    PC4[PC-4] --- H
```

## Các Bước Thực Hiện

### Bước 1: Thiết Lập Topology
1. Kéo 4 PC từ End Devices vào workspace
2. Kéo 1 Hub từ Network Devices vào workspace
3. Sử dụng cáp Straight-through để kết nối các PC với Hub

### Bước 2: Cấu Hình IP
1. PC-1: 192.168.1.10/24
2. PC-2: 192.168.1.20/24
3. PC-3: 192.168.1.30/24
4. PC-4: 192.168.1.40/24

### Bước 3: Quan Sát MAC Protocol
1. Chuyển sang Simulation Mode
2. Thiết lập lọc gói tin:
   - Chọn "Edit Filters"
   - Bật ICMP và ARP
   - Tắt các protocol khác

### Bước 4: Thử Nghiệm Và Quan Sát
1. **Demo Xung Đột**:
   - Từ PC-1 ping đến PC-2
   - Đồng thời từ PC-3 ping đến PC-4
   - Quan sát PDU và collision domain

2. **Phân Tích CSMA/CD**:
   - Ghi nhận thời điểm xung đột xảy ra
   - Quan sát cơ chế backoff
   - Xem cách các PC phát lại gói tin

## Kết Quả Mong Đợi

### 1. Quan Sát Được
- Xung đột khi nhiều PC cùng truyền
- Cơ chế phát hiện xung đột
- Quá trình trì hoãn ngẫu nhiên (random backoff)

### 2. Phân Tích PDU
| Thời điểm | Sự kiện | Hành động của MAC |
|-----------|----------|-------------------|
| T0 | PC-1 và PC-3 cùng gửi | Phát hiện xung đột |
| T1 | Collision detected | Gửi jam signal |
| T2 | Random backoff | Chờ thời gian ngẫu nhiên |
| T3 | Thử lại | Truyền lại gói tin |

## Giải Thích Kết Quả

### 1. Vai Trò của Hub
- Hub là thiết bị Layer 1
- Tạo ra một collision domain chung
- Minh họa nhu cầu MAC Protocol

### 2. CSMA/CD Hoạt Động
```mermaid
sequenceDiagram
    participant PC1
    participant Hub
    participant PC2
    PC1->>Hub: Gửi Frame
    Note right of Hub: Kiểm tra đường truyền
    Hub->>PC2: Forward Frame
    Note left of PC1: Nếu có xung đột
    PC1->>PC1: Random Backoff
    Note right of PC2: Nhận Frame thành công
```

## Kết Luận
- Demo thể hiện rõ vai trò của MAC Protocol
- Minh họa cách CSMA/CD xử lý xung đột
- Giúp hiểu rõ hơn về collision domain và cơ chế truy cập đa phương tiện

## Tips Khi Demo
1. Chạy ở chế độ Simulation để dễ quan sát
2. Sử dụng Add Complex PDU để kiểm soát timing
3. Capture màn hình khi có xung đột để phân tích
