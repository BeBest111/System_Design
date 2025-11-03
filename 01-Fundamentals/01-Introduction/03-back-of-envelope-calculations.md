# 🧮 Ước Tính Nhanh (Back-of-Envelope Calculations)

## Tại sao cần ước tính?

Trong System Design Interview, bạn cần:
- Ước tính quy mô hệ thống
- Tính toán resources cần thiết
- Đánh giá feasibility của giải pháp
- Justify các quyết định thiết kế

## Các con số quan trọng cần nhớ

### 1. Powers of Two (Lũy thừa của 2)

| Power | Exact Value | Approx Value | Short |
|-------|-------------|--------------|-------|
| 10    | 1,024       | 1 thousand   | 1 KB  |
| 20    | 1,048,576   | 1 million    | 1 MB  |
| 30    | 1,073,741,824 | 1 billion  | 1 GB  |
| 40    | 1,099,511,627,776 | 1 trillion | 1 TB |
| 50    | ~10^15      | 1 quadrillion | 1 PB |

### 2. Latency Numbers

```
L1 cache reference              0.5 ns
Branch mispredict               5   ns
L2 cache reference              7   ns
Mutex lock/unlock              25   ns
Main memory reference         100   ns
Compress 1KB with Zippy     3,000   ns  =   3 µs
Send 1KB over 1 Gbps       10,000   ns  =  10 µs
Read 4KB randomly from SSD 150,000   ns  = 150 µs
Read 1MB sequentially      250,000   ns  = 250 µs
Round trip within DC       500,000   ns  = 0.5 ms
Read 1MB from SSD        1,000,000   ns  =   1 ms
Disk seek               10,000,000   ns  =  10 ms
Read 1MB from disk      20,000,000   ns  =  20 ms
Send packet CA→EU→CA   150,000,000   ns  = 150 ms
```

### 3. Time Conversions

```
1 nanosecond  = 10^-9 seconds
1 microsecond = 10^-6 seconds = 1,000 nanoseconds
1 millisecond = 10^-3 seconds = 1,000 microseconds
1 second      = 1,000 milliseconds
```

### 4. Availability Numbers

```
99%       = 3.65 days downtime/year
99.9%     = 8.76 hours downtime/year
99.99%    = 52.56 minutes downtime/year
99.999%   = 5.26 minutes downtime/year
99.9999%  = 31.56 seconds downtime/year
```

## Quy trình ước tính

### Bước 1: Xác định constraints
- Số lượng users
- Requests per second
- Data size
- Read/Write ratio

### Bước 2: Ước tính traffic
- Daily Active Users (DAU)
- Requests per user
- Peak traffic (thường 2-3x average)

### Bước 3: Tính toán storage
- Size per record
- Retention period
- Growth rate

### Bước 4: Tính toán bandwidth
- Average request size
- Average response size
- Peak bandwidth

## Ví dụ thực tế

### Ví dụ 1: URL Shortener (TinyURL)

#### Requirements
- 100 million URLs created/month
- Read:Write ratio = 100:1
- URLs stored for 5 years

#### Tính toán

**1. Write Operations**
```
100M URLs/month
= 100M / (30 days × 24 hours × 3600 seconds)
= 100M / 2.6M seconds
≈ 40 URLs/second

Peak: 40 × 2 = 80 URLs/second
```

**2. Read Operations**
```
Read:Write = 100:1
Read = 40 × 100 = 4,000 URLs/second
Peak = 8,000 URLs/second
```

**3. Storage**
```
Data per URL:
- Original URL: 200 bytes
- Short URL: 10 bytes
- Metadata: 50 bytes
Total: ~260 bytes ≈ 300 bytes

Total URLs in 5 years:
100M/month × 12 months × 5 years = 6 billion URLs

Storage needed:
6B × 300 bytes = 1.8 TB
```

**4. Bandwidth**
```
Write: 40 URLs/s × 300 bytes = 12 KB/s
Read: 4,000 URLs/s × 300 bytes = 1.2 MB/s

Peak:
Write: 24 KB/s
Read: 2.4 MB/s
```

### Ví dụ 2: Twitter

#### Requirements
- 200 million Daily Active Users (DAU)
- Each user tweets 2 times/day
- Each user views 100 tweets/day
- Tweet size: 280 characters

#### Tính toán

**1. Write Operations (Posting Tweets)**
```
200M users × 2 tweets/day
= 400M tweets/day
= 400M / (24 × 3600)
≈ 4,630 tweets/second

Peak: ~10,000 tweets/second
```

**2. Read Operations (Timeline)**
```
200M users × 100 tweets viewed/day
= 20B tweet views/day
= 20B / (24 × 3600)
≈ 231,000 reads/second

Peak: ~500,000 reads/second
```

**3. Storage per Tweet**
```
Tweet text: 280 bytes
Metadata (user_id, timestamp, etc.): 100 bytes
Media (average): 1 KB
Total: ~1.4 KB per tweet

Daily storage:
400M tweets × 1.4 KB = 560 GB/day
≈ 17 TB/month
≈ 204 TB/year
```

**4. Bandwidth**
```
Write: 4,630 tweets/s × 1.4 KB ≈ 6.5 MB/s
Read: 231,000 reads/s × 1.4 KB ≈ 323 MB/s

Peak:
Write: ~14 MB/s
Read: ~700 MB/s
```

### Ví dụ 3: Instagram

#### Requirements
- 500 million DAU
- Each user uploads 1 photo/day
- Each user views 50 photos/day
- Photo size: 2 MB average

#### Tính toán

**1. Write Operations**
```
500M photos/day
= 500M / (24 × 3600)
≈ 5,787 photos/second

Peak: ~12,000 photos/second
```

**2. Read Operations**
```
500M users × 50 photos/day
= 25B photo views/day
= 25B / (24 × 3600)
≈ 289,000 views/second

Peak: ~600,000 views/second
```

**3. Storage**
```
Daily: 500M × 2 MB = 1 PB/day
Monthly: ~30 PB
Yearly: ~365 PB

With thumbnails (multiple sizes):
Original: 2 MB
Large: 500 KB
Medium: 200 KB
Small: 50 KB
Total: ~2.75 MB per photo

Actual storage: ~1.4 PB/day
```

**4. Bandwidth**
```
Upload: 5,787 photos/s × 2 MB ≈ 11.6 GB/s
Download: 289,000 views/s × 200 KB (avg) ≈ 57.8 GB/s

Peak:
Upload: ~25 GB/s
Download: ~120 GB/s
```

## CDN Calculations

### Ví dụ: Video Streaming Service

#### Requirements
- 10 million concurrent viewers
- Average bitrate: 5 Mbps
- CDN serves 90% of traffic

#### Tính toán

```
Total bandwidth needed:
10M viewers × 5 Mbps = 50 Tbps

With CDN (90% offload):
Origin servers: 50 Tbps × 0.1 = 5 Tbps
CDN: 50 Tbps × 0.9 = 45 Tbps

Cost savings:
CDN cost: ~$0.02/GB
Origin bandwidth: ~$0.10/GB
Savings: Significant!
```

## Database Calculations

### Ví dụ: E-commerce Database

#### Requirements
- 10 million products
- 100 million users
- 1 million orders/day

#### Tables & Storage

**Products Table**
```
Columns: id, name, description, price, images, etc.
Average row size: 2 KB
Total: 10M × 2 KB = 20 GB
```

**Users Table**
```
Columns: id, email, name, address, etc.
Average row size: 500 bytes
Total: 100M × 500 bytes = 50 GB
```

**Orders Table**
```
Columns: id, user_id, total, items, timestamp, etc.
Average row size: 1 KB
Daily: 1M orders × 1 KB = 1 GB
Yearly: ~365 GB
5 years: ~1.8 TB
```

**Total Storage**
```
Base data: 20 + 50 = 70 GB
Orders (5 years): 1.8 TB
Indexes: ~30% overhead = 0.6 TB
Total: ~2.5 TB
```

## Memory (Cache) Calculations

### Ví dụ: Caching Strategy

#### 80/20 Rule
20% of data generates 80% of traffic

```
Total data: 2.5 TB
Hot data (20%): 500 GB
Cache this: 500 GB × 0.2 = 100 GB

With 100 GB cache:
- Hit rate: ~80%
- Reduced DB load significantly
- Much faster response times
```

## QPS (Queries Per Second) Calculations

### Formula
```
QPS = Total_Daily_Operations / 86,400 seconds

Peak QPS ≈ Average QPS × 2 (or more)
```

### Ví dụ
```
1 billion requests/day
= 1B / 86,400
≈ 11,574 QPS average
≈ 25,000 QPS peak

Database capacity:
MySQL: ~1,000 QPS per instance
MongoDB: ~10,000 QPS per instance
Redis: ~100,000 QPS per instance

Need: 25 MySQL instances (with load balancing)
Or: 3 MongoDB instances
Or: 1 Redis instance (for caching)
```

## Useful Formulas

### 1. Storage Growth
```
Storage = Initial_Size × (1 + Growth_Rate)^Years
```

### 2. Bandwidth
```
Bandwidth = QPS × Average_Object_Size
```

### 3. Memory for Cache
```
Cache_Size = Hot_Data_Size
Hot_Data_Size ≈ Total_Data × 0.2 (80/20 rule)
```

### 4. Number of Servers
```
Servers = (Peak_QPS × Safety_Factor) / QPS_per_Server
Safety_Factor typically 1.5-2.0
```

## Tips & Tricks

### 1. Rounding
- 1 million ≈ 10^6
- 1 billion ≈ 10^9
- 86,400 seconds/day ≈ 100,000 (for quick calculations)

### 2. Common Ratios
- Read:Write = 100:1 (read-heavy)
- Read:Write = 1:1 (balanced)
- Read:Write = 1:10 (write-heavy)

### 3. Safety Margins
- Always add 20-50% buffer
- Peak traffic: 2-3x average
- Storage: Plan for 5 years minimum

## Bài tập thực hành

### Bài 1: YouTube Clone
Ước tính cho một hệ thống như YouTube:
- 1 billion users
- 5% DAU (Daily Active Users)
- Each user watches 5 videos/day
- Each video: 50 MB average
- Videos stored for 10 years

Tính:
1. Read QPS
2. Daily storage
3. Total storage needed
4. Bandwidth required

### Bài 2: WhatsApp Clone
- 2 billion users
- 10% daily active
- Each user sends 50 messages/day
- Each message: 100 bytes
- Media messages: 20% of messages, 500 KB each

Tính:
1. Write QPS
2. Daily storage
3. Bandwidth
4. Database size after 1 year

### Bài 3: Uber Clone
- 50 million riders
- 5 million drivers
- 10 million rides/day
- Each ride generates 100 location updates
- Each update: 200 bytes

Tính:
1. Location update QPS
2. Daily storage for rides
3. Database requirements
4. Real-time processing needs

## Đáp án tham khảo

### Bài 1: YouTube Clone
```
1. Read QPS:
   1B × 0.05 × 5 videos/day
   = 250M videos/day
   = 250M / 86,400 ≈ 2,893 QPS
   Peak: ~6,000 QPS

2. Daily storage:
   Assume 1M new videos/day
   1M × 50 MB = 50 TB/day

3. Total storage (10 years):
   50 TB × 365 × 10 = 182.5 PB
   With multiple qualities: ~500 PB

4. Bandwidth:
   2,893 videos/s × 50 MB = 144.6 GB/s
   Peak: ~300 GB/s
```

## Checklist

- [ ] Nhớ được các latency numbers cơ bản
- [ ] Biết cách ước tính QPS
- [ ] Tính toán storage requirements
- [ ] Ước tính bandwidth cần thiết
- [ ] Hoàn thành 3 bài tập

---

**Tiếp theo**: [02-Networking-Basics](../02-Networking-Basics/01-osi-model.md)
