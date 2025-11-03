# 🎯 System Design là gì?

## Định nghĩa

**System Design** (Thiết kế hệ thống) là quá trình xác định kiến trúc, các thành phần, module, giao diện và dữ liệu của một hệ thống để đáp ứng các yêu cầu cụ thể.

## Tại sao System Design quan trọng?

### 1. Khả năng mở rộng (Scalability)
- Hệ thống cần phục vụ từ hàng nghìn đến hàng triệu người dùng
- Dữ liệu tăng trưởng theo thời gian
- Cần xử lý lượng request ngày càng lớn

### 2. Độ tin cậy (Reliability)
- Hệ thống hoạt động liên tục 24/7
- Giảm thiểu downtime
- Xử lý lỗi một cách graceful

### 3. Hiệu suất (Performance)
- Thời gian phản hồi nhanh
- Tối ưu hóa tài nguyên
- Trải nghiệm người dùng tốt

### 4. Khả năng bảo trì (Maintainability)
- Code dễ đọc, dễ hiểu
- Dễ dàng thêm tính năng mới
- Dễ dàng sửa lỗi

## Các thành phần chính của System Design

### 1. Client (Máy khách)
- Web browsers
- Mobile apps
- Desktop applications

### 2. Load Balancer (Cân bằng tải)
- Phân phối traffic đến nhiều servers
- Tăng availability
- Health checks

### 3. Application Servers
- Xử lý business logic
- API endpoints
- Middleware

### 4. Database
- Lưu trữ dữ liệu
- SQL vs NoSQL
- Caching layer

### 5. CDN (Content Delivery Network)
- Phân phối nội dung tĩnh
- Giảm latency
- Tăng tốc độ load

### 6. Message Queue
- Xử lý bất đồng bộ
- Decoupling services
- Retry mechanism

## Kiến trúc cơ bản

```
┌─────────┐
│ Client  │
└────┬────┘
     │
     ▼
┌─────────────┐
│Load Balancer│
└──────┬──────┘
       │
   ┌───┴───┐
   ▼       ▼
┌────┐   ┌────┐
│App1│   │App2│
└──┬─┘   └──┬─┘
   │        │
   └───┬────┘
       ▼
   ┌────────┐
   │Database│
   └────────┘
```

## Quy trình thiết kế hệ thống

### Bước 1: Hiểu yêu cầu
- Functional requirements (tính năng)
- Non-functional requirements (hiệu năng, bảo mật)
- Scale estimates (ước tính quy mô)

### Bước 2: High-Level Design
- Xác định các thành phần chính
- Vẽ sơ đồ kiến trúc tổng quan
- Chọn công nghệ phù hợp

### Bước 3: Deep Dive
- Chi tiết hóa từng thành phần
- Xử lý edge cases
- Tối ưu hóa

### Bước 4: Bottleneck & Trade-offs
- Xác định điểm nghẽn
- Đánh giá trade-offs
- Đề xuất giải pháp

## Các câu hỏi quan trọng

### Về tính năng
- [ ] Hệ thống cần làm gì?
- [ ] Ai là người dùng?
- [ ] Tính năng nào quan trọng nhất?

### Về quy mô
- [ ] Có bao nhiêu người dùng?
- [ ] Có bao nhiêu requests/giây?
- [ ] Dữ liệu lớn như thế nào?

### Về hiệu năng
- [ ] Latency mong muốn là gì?
- [ ] Throughput cần đạt bao nhiêu?
- [ ] Availability cần là bao nhiêu? (99.9%, 99.99%?)

## Các metrics quan trọng

### Availability (Tính khả dụng)
- 99% = 3.65 ngày downtime/năm
- 99.9% = 8.76 giờ downtime/năm
- 99.99% = 52.56 phút downtime/năm
- 99.999% = 5.26 phút downtime/năm

### Latency (Độ trễ)
- Reading 1 MB from RAM: ~250 μs
- Reading 1 MB from SSD: ~1 ms
- Reading 1 MB from HDD: ~20 ms
- Packet CA → EU → CA: ~150 ms

### Throughput (Thông lượng)
- Requests per second (RPS)
- Queries per second (QPS)
- Transactions per second (TPS)

## Kỹ năng cần có

### 1. Kiến thức kỹ thuật
- Networking basics
- Database fundamentals
- Operating systems
- Data structures & algorithms

### 2. Kỹ năng phân tích
- Phân tích yêu cầu
- Ước tính capacity
- Đánh giá trade-offs

### 3. Kinh nghiệm thực tế
- Đã làm việc với hệ thống lớn
- Hiểu các vấn đề thực tế
- Biết cách debug và tối ưu

## Tài nguyên học tập

### Sách
- "Designing Data-Intensive Applications" - Martin Kleppmann
- "System Design Interview" - Alex Xu
- "Building Microservices" - Sam Newman

### Websites
- High Scalability Blog
- Martin Fowler's Blog
- AWS Architecture Center

### Courses
- Grokking the System Design Interview
- System Design Primer (GitHub)
- Educative.io System Design courses

## Bài tập

### Bài 1: Phân tích hệ thống
Chọn một website/app bạn thường dùng (Facebook, Twitter, YouTube) và:
1. Liệt kê các tính năng chính
2. Ước tính số lượng người dùng
3. Vẽ sơ đồ kiến trúc đơn giản

### Bài 2: Tính toán
Tính toán cho một hệ thống với:
- 100 triệu users
- 1 triệu active users/ngày
- Mỗi user gửi 10 requests/ngày
- Mỗi request ~1KB data

Tính:
- Requests/second
- Bandwidth cần thiết
- Storage cần thiết cho 1 năm

### Bài 3: Trade-offs
Liệt kê ưu/nhược điểm của:
- SQL vs NoSQL
- Horizontal vs Vertical scaling
- Synchronous vs Asynchronous processing

## Checklist

- [ ] Hiểu định nghĩa System Design
- [ ] Nắm được các thành phần chính
- [ ] Biết quy trình thiết kế
- [ ] Hiểu các metrics quan trọng
- [ ] Hoàn thành 3 bài tập

---

**Tiếp theo**: [02-Key-Characteristics](./02-key-characteristics.md)
