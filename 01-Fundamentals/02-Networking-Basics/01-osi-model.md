# 🌐 Mô hình OSI (OSI Model)

## Giới thiệu

**OSI Model** (Open Systems Interconnection Model) là mô hình tham chiếu gồm 7 tầng, mô tả cách dữ liệu truyền qua mạng.

## 7 Tầng của OSI Model

```
┌─────────────────────┐
│  7. Application     │  ← User Interaction
├─────────────────────┤
│  6. Presentation    │  ← Data Format
├─────────────────────┤
│  5. Session         │  ← Session Management
├─────────────────────┤
│  4. Transport       │  ← TCP/UDP
├─────────────────────┤
│  3. Network         │  ← IP Routing
├─────────────────────┤
│  2. Data Link       │  ← MAC Address
├─────────────────────┤
│  1. Physical        │  ← Cables, Signals
└─────────────────────┘
```

## Chi tiết từng tầng

### Layer 1: Physical (Tầng Vật Lý)

#### Chức năng
- Truyền dữ liệu dưới dạng bits (0 và 1)
- Định nghĩa đặc tính vật lý: voltage, timing, cables

#### Thiết bị
- Cables (cáp)
- Hubs
- Repeaters

#### Ví dụ
```
Digital Signal: 0 1 0 1 1 0 0 1
      ↓
Electrical Signal: ▁▔▁▔▔▁▁▔
      ↓
Physical Medium: Copper/Fiber
```

### Layer 2: Data Link (Tầng Liên Kết Dữ Liệu)

#### Chức năng
- Frame dữ liệu
- Địa chỉ MAC (Media Access Control)
- Error detection
- Flow control

#### Thiết bị
- Switches
- Bridges
- Network Interface Cards (NIC)

#### Frame Structure
```
┌─────────┬─────────┬──────────┬──────┬─────┐
│Preamble │ Dest MAC│ Src MAC  │ Data │ FCS │
└─────────┴─────────┴──────────┴──────┴─────┘
   7 bytes   6 bytes   6 bytes   Vary  4 bytes
```

#### Ví dụ
```
Source MAC: AA:BB:CC:DD:EE:FF
Dest MAC:   11:22:33:44:55:66
Data:       "Hello World"
```

### Layer 3: Network (Tầng Mạng)

#### Chức năng
- Routing packets giữa các networks
- Địa chỉ IP (Logical addressing)
- Path determination
- Packet forwarding

#### Protocols
- **IP** (Internet Protocol)
- **ICMP** (Internet Control Message Protocol)
- **ARP** (Address Resolution Protocol)

#### Thiết bị
- Routers
- Layer 3 Switches

#### IP Packet Structure
```
┌──────────┬────────────┬──────────┬──────────┬──────┐
│ Version  │ Header Len │   TTL    │ Protocol │ Data │
├──────────┼────────────┼──────────┼──────────┤      │
│ Source IP│            │          │          │      │
├──────────┤ Dest IP    │          │          │      │
│          │            │          │          │      │
└──────────┴────────────┴──────────┴──────────┴──────┘
```

#### Ví dụ Routing
```
Client (192.168.1.10)
      ↓
Router A (192.168.1.1)
      ↓
Internet
      ↓
Router B (10.0.0.1)
      ↓
Server (10.0.0.100)
```

### Layer 4: Transport (Tầng Giao Vận)

#### Chức năng
- End-to-end communication
- Port numbers
- Segmentation và reassembly
- Error recovery
- Flow control

#### Protocols

**TCP (Transmission Control Protocol)**
- Connection-oriented
- Reliable
- Ordered delivery
- Error checking

```
┌────────────┬────────────┬──────────────┬──────┐
│ Source Port│ Dest Port  │ Seq Number   │ Data │
├────────────┼────────────┼──────────────┤      │
│ Ack Number │   Flags    │   Checksum   │      │
└────────────┴────────────┴──────────────┴──────┘
```

**UDP (User Datagram Protocol)**
- Connectionless
- Unreliable (no guarantees)
- Faster than TCP
- No error recovery

```
┌────────────┬────────────┬──────────┬──────┐
│ Source Port│ Dest Port  │ Length   │ Data │
└────────────┴────────────┴──────────┴──────┘
```

#### Port Numbers
```
Well-known ports (0-1023):
- HTTP: 80
- HTTPS: 443
- FTP: 21
- SSH: 22
- SMTP: 25
- DNS: 53

Registered ports (1024-49151):
- MySQL: 3306
- PostgreSQL: 5432
- Redis: 6379
- MongoDB: 27017

Dynamic ports (49152-65535):
- Used by clients
```

#### TCP vs UDP

| Feature | TCP | UDP |
|---------|-----|-----|
| Connection | Yes | No |
| Reliability | High | Low |
| Speed | Slower | Faster |
| Overhead | High | Low |
| Use Cases | HTTP, Email, File Transfer | Video, Gaming, DNS |

### Layer 5: Session (Tầng Phiên)

#### Chức năng
- Establish, manage, terminate sessions
- Synchronization
- Dialog control

#### Protocols
- NetBIOS
- PPTP (Point-to-Point Tunneling Protocol)
- RPC (Remote Procedure Call)

#### Ví dụ
```
Client → Server: Open Session
Client ↔ Server: Exchange Data
Client → Server: Close Session
```

### Layer 6: Presentation (Tầng Trình Bày)

#### Chức năng
- Data format translation
- Encryption/Decryption
- Compression/Decompression
- Character encoding

#### Formats
- **Image**: JPEG, PNG, GIF
- **Video**: MPEG, H.264
- **Text**: ASCII, Unicode, UTF-8
- **Encryption**: SSL/TLS

#### Ví dụ
```
Application Layer: "Hello"
      ↓
Presentation: Encrypt + Compress
      ↓
Result: "3kj2h4k5j6h7k8j9"
      ↓
Send to Session Layer
```

### Layer 7: Application (Tầng Ứng Dụng)

#### Chức năng
- User interface
- Application services
- Network services

#### Protocols
- **HTTP/HTTPS**: Web browsing
- **FTP**: File transfer
- **SMTP**: Email sending
- **POP3/IMAP**: Email receiving
- **DNS**: Domain name resolution
- **SSH**: Secure shell
- **Telnet**: Remote access

#### Ví dụ HTTP Request
```http
GET /api/users/123 HTTP/1.1
Host: api.example.com
User-Agent: Mozilla/5.0
Accept: application/json
Authorization: Bearer token123
```

## Luồng dữ liệu qua các tầng

### Sending Data (Gửi)
```
Application Layer
    ↓ Add HTTP Header
Presentation Layer
    ↓ Encrypt/Compress
Session Layer
    ↓ Session Info
Transport Layer
    ↓ Add TCP/UDP Header + Port
Network Layer
    ↓ Add IP Header + IP Address
Data Link Layer
    ↓ Add MAC Header + MAC Address
Physical Layer
    ↓ Convert to bits
Network Cable
```

### Receiving Data (Nhận)
```
Network Cable
    ↓ Convert to digital signal
Physical Layer
    ↓ Remove framing
Data Link Layer
    ↓ Check MAC, remove header
Network Layer
    ↓ Check IP, remove header
Transport Layer
    ↓ Check port, reassemble
Session Layer
    ↓ Manage session
Presentation Layer
    ↓ Decrypt/Decompress
Application Layer
    ↓ Display to user
```

## TCP/IP Model vs OSI Model

```
OSI Model (7 layers)        TCP/IP Model (4 layers)

Application                 Application
Presentation          →     
Session                     

Transport             →     Transport

Network               →     Internet

Data Link             →     Network Access
Physical                    
```

## Thực hành với Python

### Layer 7: Application Layer
```python
import requests

# HTTP Request
response = requests.get('https://api.github.com/users/octocat')
print(response.json())
```

### Layer 4: Transport Layer
```python
import socket

# TCP Socket
sock = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
sock.connect(('example.com', 80))
sock.send(b'GET / HTTP/1.1\r\nHost: example.com\r\n\r\n')
data = sock.recv(1024)
print(data)
sock.close()
```

### Layer 3: Network Layer
```python
import subprocess

# Ping (ICMP)
result = subprocess.run(['ping', '-c', '4', 'google.com'], 
                       capture_output=True, text=True)
print(result.stdout)
```

### Layer 2: Data Link Layer
```python
import socket

# Get MAC Address
import uuid
mac = ':'.join(['{:02x}'.format((uuid.getnode() >> elements) & 0xff)
                for elements in range(0,2*6,2)][::-1])
print(f"MAC Address: {mac}")
```

## Troubleshooting theo OSI Model

### Layer 1 (Physical)
```bash
# Check cable connection
ethtool eth0

# Check network interface
ifconfig
ip link show
```

### Layer 2 (Data Link)
```bash
# Check MAC address
arp -a
ip neighbor show
```

### Layer 3 (Network)
```bash
# Check IP connectivity
ping 8.8.8.8
traceroute google.com
```

### Layer 4 (Transport)
```bash
# Check open ports
netstat -tuln
ss -tuln
```

### Layer 7 (Application)
```bash
# Check HTTP
curl -I https://google.com
wget --spider https://google.com
```

## Common Issues

### Layer 1: Physical
- ❌ Cable unplugged
- ❌ Network interface down
- ✅ Check: `ip link show`, `ethtool`

### Layer 2: Data Link
- ❌ Wrong VLAN
- ❌ MAC filtering
- ✅ Check: `arp -a`, switch configuration

### Layer 3: Network
- ❌ Wrong IP address
- ❌ Wrong subnet mask
- ❌ No default gateway
- ✅ Check: `ping`, `traceroute`

### Layer 4: Transport
- ❌ Port blocked by firewall
- ❌ Service not listening
- ✅ Check: `netstat`, `telnet`

### Layer 7: Application
- ❌ Wrong URL
- ❌ Authentication failed
- ❌ Server error
- ✅ Check: `curl`, application logs

## Bài tập thực hành

### Bài 1: Phân tích một HTTP Request
Cho HTTP request sau, xác định thông tin ở mỗi layer:
```
GET /api/users HTTP/1.1
Host: api.example.com:443
```

Xác định:
- Layer 7: ?
- Layer 4: ?
- Layer 3: ?

### Bài 2: Troubleshooting
Website không load được. Troubleshoot theo OSI model:
1. Kiểm tra Layer 1: ?
2. Kiểm tra Layer 3: ?
3. Kiểm tra Layer 7: ?

### Bài 3: Code Exercise
Viết Python code để:
1. Tạo TCP socket connection
2. Gửi HTTP request
3. Nhận và parse response

## Checklist

- [ ] Hiểu 7 tầng của OSI Model
- [ ] Phân biệt TCP vs UDP
- [ ] Biết các protocols chính ở mỗi layer
- [ ] Biết cách troubleshoot theo OSI
- [ ] Hoàn thành 3 bài tập

---

**Tiếp theo**: [02-TCP-IP](./02-tcp-ip.md)
