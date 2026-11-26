# NDLab02 – Advanced OSPF Area 0 & Redundant WAN

## 1. Giới thiệu

Dự án thực hiện mô phỏng và cấu hình hệ thống mạng doanh nghiệp bằng **Cisco Packet Tracer**, tập trung vào giao thức định tuyến động **OSPF (Open Shortest Path First) – Area 0** và khả năng dự phòng đường truyền WAN (Redundant WAN).

Mục tiêu của bài lab là xây dựng mô hình mạng gồm nhiều router, switch và máy tính; cấu hình định tuyến OSPF; kiểm tra khả năng kết nối giữa các mạng LAN; đồng thời đánh giá khả năng chuyển đổi tuyến đường khi xảy ra sự cố trên đường truyền.

## 2. Mục tiêu bài lab

- Thiết kế mô hình mạng gồm 4 router, 4 switch và 10 máy tính.
- Cấu hình địa chỉ IP cho các giao diện LAN và WAN.
- Thiết lập giao thức định tuyến OSPF Process ID 1, Area 0.
- Cấu hình Router ID riêng biệt cho từng router.
- Kiểm tra trạng thái OSPF Neighbor và bảng định tuyến.
- Kiểm tra kết nối giữa các máy tính thuộc những mạng LAN khác nhau.
- Mô phỏng sự cố đường truyền WAN và kiểm tra khả năng định tuyến dự phòng.
- Phân tích các tình huống lỗi thường gặp trong quá trình triển khai mạng.

## 3. Công nghệ và công cụ sử dụng

| Công cụ / Công nghệ | Mục đích |
|---|---|
| Cisco Packet Tracer | Thiết kế và mô phỏng hệ thống mạng |
| Cisco IOS CLI | Cấu hình và quản trị router |
| OSPF | Định tuyến động giữa các router |
| IPv4 / Subnetting | Phân chia địa chỉ mạng |
| ICMP / Ping | Kiểm tra kết nối |
| Traceroute | Theo dõi đường đi của gói tin |

## 4. Mô hình mạng

Hệ thống bao gồm:

- **4 Routers:** R1, R2, R3, R4.
- **4 Switches:** SW1, SW2, SW3, SW4.
- **10 PCs:** PC0 đến PC9.
- **4 LAN Networks:** LAN1, LAN2, LAN3, LAN4.
- **5 WAN Links:** WAN1, WAN2, WAN3, WAN4, WAN5.

### Sơ đồ kết nối

| WAN Link | Kết nối |
|---|---|
| WAN1 | R1 – R2 |
| WAN2 | R1 – R4 |
| WAN3 | R2 – R3 |
| WAN4 | R4 – R3 |
| WAN5 | R1 – R3 |

### Các mạng LAN

| LAN | Network Address | Router |
|---|---|---|
| LAN1 | 192.168.1.0/24 | R1 |
| LAN2 | 192.168.2.0/24 | R3 |
| LAN3 | 192.168.3.0/24 | R4 |
| LAN4 | 192.168.4.0/24 | R4 |

### Router ID

| Router | Router ID |
|---|---|
| R1 | 1.1.1.1 |
| R2 | 2.2.2.2 |
| R3 | 3.3.3.3 |
| R4 | 4.4.4.4 |

## 5. Nội dung triển khai

### 5.1. Thiết kế và cấu hình thiết bị

- Xây dựng topology theo yêu cầu bài lab.
- Lắp đặt module Serial phù hợp cho các router.
- Kết nối router, switch và PC.
- Cấu hình địa chỉ IPv4, subnet mask và default gateway.
- Kiểm tra trạng thái các interface.

### 5.2. Cấu hình OSPF

- Sử dụng OSPF Process ID 1.
- Thiết lập tất cả các router trong Area 0.
- Cấu hình Router ID riêng cho từng router.
- Khai báo các mạng LAN và WAN tham gia OSPF.
- Kiểm tra quá trình hình thành OSPF Neighbor.

### 5.3. Kiểm tra định tuyến

Sử dụng các lệnh Cisco IOS:

```bash
show ip interface brief
show ip ospf neighbor
show ip ospf interface
show ip route
show ip route ospf
show running-config
```

### 5.4. Kiểm tra kết nối

Sử dụng các công cụ:

```bash
ping 192.168.4.11
tracert 192.168.4.11
```

Kiểm tra khả năng giao tiếp giữa các máy tính thuộc những mạng LAN khác nhau.

### 5.5. Kiểm tra dự phòng WAN

Thực hiện mô phỏng sự cố bằng cách tắt một hoặc nhiều đường truyền WAN, sau đó:

- Quan sát trạng thái các interface.
- Kiểm tra OSPF Neighbor.
- Kiểm tra bảng định tuyến.
- Kiểm tra khả năng chuyển đổi sang tuyến đường thay thế.
- Kiểm tra lại kết nối sau khi khôi phục đường truyền.

## 6. Các tình huống Problem Solving

Bài lab mở rộng với 15 tình huống phân tích và xử lý sự cố mạng:

| STT | Tình huống |
|---|---|
| 01 | OSPF Neighbor Stuck in INIT |
| 02 | OSPF Area Mismatch |
| 03 | Hello/Dead Timer Mismatch |
| 04 | Passive Interface Causing Missing Neighbor |
| 05 | Incorrect Wildcard Mask |
| 06 | Duplicate Router ID |
| 07 | Missing Route to LAN |
| 08 | ECMP and Failover Behavior |
| 09 | OSPF Cost Manipulation |
| 10 | Traceroute Showing Asterisks (*) |
| 11 | Serial Interface Down |
| 12 | Dual Fault Scenario |
| 13 | ARP and MAC Address Confusion |
| 14 | Asymmetric Routing |
| 15 | Packet Loss During OSPF Convergence |

Mỗi tình huống được phân tích theo các nội dung:

- Prediction: Dự đoán hiện tượng xảy ra.
- Hypotheses: Đưa ra giả thuyết nguyên nhân.
- Troubleshooting: Sử dụng lệnh CLI để kiểm tra.
- Root Cause: Xác định nguyên nhân gốc rễ.
- Fix: Đề xuất phương án khắc phục.
- Retest: Kiểm tra lại sau khi xử lý.
- Evidence: Ghi nhận hình ảnh và kết quả kiểm tra thực tế.

## 7. Cấu trúc thư mục

```text
NDLab02-OSPF-Redundant-WAN/
│
├── NDLab02_OSPF_Redundant_WAN.pkt
│
├── Report/
│   └── NDLab02_Report.docx
│
├── Evidence/
│   
└── README.md
```

## 8. Kết quả mong đợi

Sau khi hoàn thành bài lab, hệ thống cần đáp ứng các yêu cầu:

- Các router hình thành quan hệ OSPF Neighbor phù hợp với topology.
- Các mạng LAN và WAN được khai báo định tuyến chính xác.
- Các máy tính thuộc những mạng LAN khác nhau có thể giao tiếp.
- Bảng định tuyến thể hiện các tuyến OSPF phù hợp.
- Khi một đường truyền WAN gặp sự cố, hệ thống có thể lựa chọn tuyến thay thế nếu topology còn đường đi hợp lệ.
- Sau khi khôi phục đường truyền, hệ thống có thể hội tụ lại theo trạng thái định tuyến mới.


## 9. Hướng dẫn sử dụng

1. Cài đặt Cisco Packet Tracer.
2. Clone repository về máy tính:

```bash
git clone <YOUR_REPOSITORY_URL>
```

3. Mở file `NDLab02_OSPF_Redundant_WAN.pkt` bằng Cisco Packet Tracer.
4. Kiểm tra topology và cấu hình thiết bị.
5. Sử dụng CLI để kiểm tra OSPF, routing table và trạng thái kết nối.
6. Thực hiện các tình huống kiểm tra và đối chiếu với báo cáo.

## 10. Tác giả

**Student:** Lê Tâm  
**Course:** Network Design  
**Lab:** NDLab02 – Advanced OSPF Area 0 / Redundant WAN  
**Tool:** Cisco Packet Tracer

---

*This project is developed for academic purposes to practice network design, OSPF dynamic routing, WAN redundancy, network troubleshooting, and fault analysis.*