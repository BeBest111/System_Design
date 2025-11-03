# 🎯 Các Đặc Tính Quan Trọng của Hệ Thống

## 1. Scalability (Khả năng mở rộng)

### Định nghĩa
Khả năng của hệ thống xử lý tăng trưởng - về users, data, hoặc transactions - mà không làm giảm performance.

### Vertical Scaling (Scale Up)
**Tăng sức mạnh của server hiện tại**

#### Ưu điểm ✅
- Đơn giản, không cần thay đổi code
- Không có vấn đề về consistency
- Inter-process communication nhanh

#### Nhược điểm ❌
- Có giới hạn phần cứng
- Single point of failure
- Downtime khi upgrade
- Chi phí cao khi scale lớn

#### Ví dụ
```
Server ban đầu: 4 CPU, 16GB RAM
      ↓
Server sau upgrade: 16 CPU, 64GB RAM
```

### Horizontal Scaling (Scale Out)
**Thêm nhiều servers**

#### Ưu điểm ✅
- Không có giới hạn về scale
- Fault tolerance tốt hơn
- Chi phí hiệu quả hơn
- Flexibility cao

#### Nhược điểm ❌
- Phức tạp hơn về architecture
- Cần load balancer
- Data consistency challenges
- Network latency

#### Ví dụ
```
1 server
   ↓
3 servers → Load Balancer → Clients
   ↓
10 servers
```

## 2. Reliability (Độ tin cậy)

### Định nghĩa
Xác suất hệ thống hoạt động đúng trong một khoảng thời gian nhất định.

### Các yếu tố
- **Fault Tolerance**: Hệ thống tiếp tục hoạt động khi có lỗi
- **Redundancy**: Dự phòng các thành phần quan trọng
- **Recovery**: Khôi phục nhanh sau sự cố

### Kỹ thuật đảm bảo reliability

#### 1. Replication (Sao chép)
```
Master Database
    ↓ replicate
Slave 1, Slave 2, Slave 3
```

#### 2. Backup & Restore
- Full backup hàng ngày
- Incremental backup hàng giờ
- Disaster recovery plan

#### 3. Health Checks
```python
def health_check():
    checks = {
        'database': check_db_connection(),
        'cache': check_cache_connection(),
        'api': check_api_response()
    }
    return all(checks.values())
```

### Metrics
- **MTBF** (Mean Time Between Failures): Thời gian trung bình giữa các lỗi
- **MTTR** (Mean Time To Repair): Thời gian trung bình để sửa lỗi

## 3. Availability (Tính khả dụng)

### Định nghĩa
Tỷ lệ thời gian hệ thống hoạt động bình thường.

### SLA (Service Level Agreement)

| Availability | Downtime/year | Downtime/month | Downtime/week |
|--------------|---------------|----------------|---------------|
| 90%          | 36.5 days     | 72 hours       | 16.8 hours    |
| 99%          | 3.65 days     | 7.2 hours      | 1.68 hours    |
| 99.9%        | 8.76 hours    | 43.2 minutes   | 10.1 minutes  |
| 99.99%       | 52.6 minutes  | 4.32 minutes   | 1.01 minutes  |
| 99.999%      | 5.26 minutes  | 25.9 seconds   | 6.05 seconds  |

### Công thức
```
Availability = (Total Time - Downtime) / Total Time × 100%
```

### Strategies

#### 1. Eliminate Single Points of Failure
```
❌ Single Server
✅ Multiple Servers + Load Balancer
```

#### 2. Geographic Distribution
```
US-East → Load Balancer ← US-West
                ↓
              EU-Central
                ↓
              Asia-Pacific
```

#### 3. Graceful Degradation
- Core features vẫn hoạt động khi có lỗi
- Non-critical features có thể tắt tạm thời

## 4. Performance (Hiệu năng)

### Latency
**Thời gian từ khi gửi request đến khi nhận response**

#### Latency Numbers
```
L1 cache reference:           0.5 ns
Branch mispredict:            5   ns
L2 cache reference:           7   ns
Mutex lock/unlock:           25   ns
Main memory reference:      100   ns
Send 1K bytes over 1 Gbps: 10,000 ns = 10 µs
Read 1 MB from SSD:       100,000 ns = 100 µs
Round trip in datacenter: 500,000 ns = 0.5 ms
Read 1 MB from disk:    2,000,000 ns = 2 ms
```

### Throughput
**Số lượng operations xử lý trong một đơn vị thời gian**

#### Ví dụ
- 10,000 requests/second
- 1 TB data processed/hour
- 1 million transactions/day

### Optimization Techniques

#### 1. Caching
```python
# Without cache: 100ms query
# With cache: 1ms lookup
def get_user(user_id):
    cached = cache.get(f"user:{user_id}")
    if cached:
        return cached
    
    user = db.query(user_id)
    cache.set(f"user:{user_id}", user, ttl=300)
    return user
```

#### 2. Database Indexing
```sql
-- Slow: 1000ms
SELECT * FROM users WHERE email = 'test@example.com';

-- Fast: 10ms (with index)
CREATE INDEX idx_email ON users(email);
```

#### 3. Async Processing
```python
# Sync: Wait for email to send
send_email(user)  # 2 seconds
return response   # Total: 2+ seconds

# Async: Queue and return immediately
queue.enqueue(send_email, user)
return response   # Total: <100ms
```

## 5. Maintainability (Khả năng bảo trì)

### Định nghĩa
Mức độ dễ dàng để maintain, update, và fix bugs.

### Principles

#### 1. Operability
**Dễ dàng vận hành**
- Good monitoring và logging
- Clear documentation
- Automated deployment

#### 2. Simplicity
**Đơn giản hóa**
- Tránh over-engineering
- Clear code structure
- Remove accidental complexity

#### 3. Evolvability
**Dễ dàng phát triển**
- Modular design
- Loosely coupled components
- Easy to add new features

### Best Practices

#### 1. Clean Code
```python
# ❌ Bad
def f(x):
    return x * 2 + 10 if x > 5 else x * 3

# ✅ Good
def calculate_price(quantity):
    BULK_DISCOUNT = 2
    REGULAR_MULTIPLIER = 3
    BULK_THRESHOLD = 5
    BASE_PRICE = 10
    
    if quantity > BULK_THRESHOLD:
        return quantity * BULK_DISCOUNT + BASE_PRICE
    return quantity * REGULAR_MULTIPLIER
```

#### 2. Documentation
```python
"""
Calculate shipping cost based on weight and distance.

Args:
    weight_kg (float): Package weight in kilograms
    distance_km (float): Delivery distance in kilometers

Returns:
    float: Shipping cost in USD

Raises:
    ValueError: If weight or distance is negative
"""
```

#### 3. Monitoring
```python
# Log important events
logger.info(f"User {user_id} completed purchase")

# Track metrics
metrics.increment('purchases.count')
metrics.timing('purchase.duration', duration_ms)

# Alert on errors
if error_rate > 0.01:
    alert.send("Error rate above threshold")
```

## 6. Security (Bảo mật)

### Threats (Mối đe dọa)

#### 1. Injection Attacks
```python
# ❌ Vulnerable to SQL injection
query = f"SELECT * FROM users WHERE email = '{email}'"

# ✅ Use parameterized queries
query = "SELECT * FROM users WHERE email = ?"
cursor.execute(query, (email,))
```

#### 2. DDoS Attacks
- Rate limiting
- CDN với DDoS protection
- Auto-scaling

#### 3. Data Breaches
- Encryption at rest
- Encryption in transit (HTTPS)
- Access control

### Security Best Practices

#### 1. Authentication & Authorization
```python
# JWT Token example
def verify_token(token):
    try:
        payload = jwt.decode(token, SECRET_KEY)
        return payload['user_id']
    except jwt.InvalidTokenError:
        return None
```

#### 2. Rate Limiting
```python
from flask_limiter import Limiter

limiter = Limiter(
    app,
    default_limits=["200 per day", "50 per hour"]
)

@app.route("/api/expensive")
@limiter.limit("10 per minute")
def expensive_operation():
    pass
```

#### 3. Input Validation
```python
def validate_email(email):
    pattern = r'^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$'
    if not re.match(pattern, email):
        raise ValueError("Invalid email format")
    return email
```

## Trade-offs Matrix

| Characteristic | Cost | Complexity | Benefits |
|----------------|------|------------|----------|
| Scalability    | 💰💰💰 | 🔧🔧🔧    | 📈📈📈   |
| Reliability    | 💰💰  | 🔧🔧      | 📈📈📈   |
| Availability   | 💰💰💰 | 🔧🔧      | 📈📈📈   |
| Performance    | 💰💰  | 🔧🔧🔧    | 📈📈     |
| Security       | 💰💰  | 🔧🔧      | 📈📈📈   |

## Bài tập thực hành

### Bài 1: Phân tích Scalability
Thiết kế một hệ thống có thể scale từ:
- 1,000 users → 1,000,000 users
- 10 requests/sec → 10,000 requests/sec

### Bài 2: Tính toán Availability
Hệ thống có:
- 2 servers (mỗi server 99% uptime)
- 1 database (99.9% uptime)
- 1 load balancer (99.99% uptime)

Tính overall availability nếu:
1. Servers hoạt động song song (active-active)
2. Servers hoạt động dự phòng (active-passive)

### Bài 3: Performance Optimization
Tối ưu một API endpoint:
- Current: 500ms response time
- Goal: <100ms response time
- Suggest và giải thích 5 optimizations

## Checklist

- [ ] Hiểu Vertical vs Horizontal Scaling
- [ ] Biết cách tính Availability
- [ ] Nắm được Latency vs Throughput
- [ ] Biết các kỹ thuật tối ưu Performance
- [ ] Hiểu Security best practices
- [ ] Hoàn thành 3 bài tập

---

**Tiếp theo**: [03-Back-of-Envelope-Calculations](./03-back-of-envelope-calculations.md)
