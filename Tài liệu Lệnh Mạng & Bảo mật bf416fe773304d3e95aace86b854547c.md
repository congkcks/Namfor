# Tài liệu Lệnh Mạng & Bảo mật

Tài liệu tổng hợp các lệnh mạng, cấu hình switch và bảo mật thường dùng.

## 🌊 MAC Flooding Attack

```bash
macof -i eth0 -n 200
```

**Tác dụng:** Tạo 200 địa chỉ MAC giả mạo trên interface eth0 để tràn bảng MAC của switch (MAC flooding attack)

---

## 🔍 Kiểm tra Bảng MAC

```
conf terminal
```

**Tác dụng:** Vào chế độ cấu hình toàn cục trên thiết bị mạng (switch/router)

```
show mac address-table
```

**Tác dụng:** Hiển thị bảng địa chỉ MAC của switch

---

## 🔀 ARP Spoofing & IP Forwarding

```bash
echo 1 > /proc/sys/net/ipv4/ip_forward
```

**Tác dụng:** Bật chức năng IP forwarding trên Linux (cho phép máy chuyển tiếp gói tin giữa các interface)

```bash
arpspoof -i eth0 -t 192.168.1.10 192.168.1.12
```

**Tác dụng:** Giả mạo ARP để máy 192.168.1.10 nghĩ rằng địa chỉ MAC của 192.168.1.12 là địa chỉ MAC của máy tấn công

```bash
arpspoof -i eth0 -t 192.168.1.12 192.168.1.10
```

**Tác dụng:** Giả mạo ARP theo chiều ngược lại để máy 192.168.1.12 nghĩ rằng địa chỉ MAC của 192.168.1.10 là địa chỉ MAC của máy tấn công (Man-in-the-Middle)

---

## ⚙️ Cấu hình Interface

```bash
ifconfig eth0 192.168.1.11 netmask 255.255.255.0
```

**Tác dụng:** Gán địa chỉ IP 192.168.1.11 với subnet mask 255.255.255.0 cho interface eth0

```
show ip interface brief
```

**Tác dụng:** Hiển thị thông tin tóm tắt của các interface (IP, status, protocol)

---

## 🔒 Cấu hình Port Security

```
interface ethernet 1/2
```

**Tác dụng:** Chọn interface ethernet 1/2 để cấu hình

```
switchport mode access
```

**Tác dụng:** Đặt port ở chế độ access (kết nối với end device, không phải trunk)

```
switchport port-security
```

**Tác dụng:** Bật tính năng port security trên port

```
switchport port-security maximum 5
```

**Tác dụng:** Giới hạn tối đa 5 địa chỉ MAC được phép kết nối vào port này

```
switchport port-security violation shutdown
```

**Tác dụng:** Tự động shutdown port khi phát hiện vi phạm port security (có MAC không được phép)

```
no shutdown
```

**Tác dụng:** Bật (kích hoạt) interface

```
show interface ethernet 1/3 switchport
```

**Tác dụng:** Hiển thị thông tin chi tiết cấu hình switchport của interface ethernet 1/3

---

## 🌳 Spanning Tree Protocol

```
show spanning-tree vlan 1
```

**Tác dụng:** Hiển thị thông tin Spanning Tree Protocol cho VLAN 1

```
spanning-tree portfast
```

**Tác dụng:** Bật PortFast - cho phép port chuyển sang trạng thái forwarding ngay lập tức (dùng cho end device, không dùng cho switch-to-switch)

```
spanning-tree bpduguard enable
```

**Tác dụng:** Bật BPDU Guard - tự động shutdown port nếu nhận được BPDU (ngăn chặn kết nối với switch không mong muốn)

---

## 📌 Các Interface khác

```
interface ethernet 1/0
```

**Tác dụng:** Chọn interface ethernet 1/0 để cấu hình

---

## 🖥️ Cấu hình IP cho thiết bị

```
ip 192.168.10.10/24
```

**Tác dụng:** Gán địa chỉ IP 192.168.10.10 với subnet /24 (255.255.255.0)

```
ip 192.168.10.20/24
```

**Tác dụng:** Gán địa chỉ IP 192.168.10.20 với subnet /24 (255.255.255.0)

---

> **⚠️ Lưu ý:** Các lệnh MAC flooding và ARP spoofing là các kỹ thuật tấn công mạng, chỉ nên sử dụng trong môi trường lab/học tập có kiểm soát hoặc với sự cho phép rõ ràng. Việc sử dụng trái phép có thể vi phạm pháp luật.
>