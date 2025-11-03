# 🔄 Load Balancing (Cân Bằng Tải)

## Định nghĩa

**Load Balancer** là một thiết bị hoặc phần mềm phân phối network traffic đến nhiều servers để:
- Tối ưu hóa resource utilization
- Tăng throughput
- Giảm response time
- Tránh overload một server

## Tại sao cần Load Balancing?

### Without Load Balancer ❌
```
                 All traffic
Users ─────────────────────────→ Single Server (Overloaded!)
                                      ↓
                                  Database
Problem: Single point of failure, limited capacity
```

### With Load Balancer ✅
```
                  Load Balancer
Users ────────────────┬────────────
                      ├──→ Server 1
                      ├──→ Server 2
                      └──→ Server 3
                            ↓
                         Database
Benefits: High availability, scalability, fault tolerance
```

## Load Balancing Algorithms

### 1. Round Robin

**Phân phối tuần tự cho các servers**

#### Cách hoạt động
```
Request 1 → Server 1
Request 2 → Server 2
Request 3 → Server 3
Request 4 → Server 1 (lặp lại)
```

#### Code Example
```python
class RoundRobinLoadBalancer:
    def __init__(self, servers):
        self.servers = servers
        self.current = 0
    
    def get_next_server(self):
        server = self.servers[self.current]
        self.current = (self.current + 1) % len(self.servers)
        return server

# Usage
lb = RoundRobinLoadBalancer(['server1', 'server2', 'server3'])
print(lb.get_next_server())  # server1
print(lb.get_next_server())  # server2
print(lb.get_next_server())  # server3
print(lb.get_next_server())  # server1
```

#### Ưu điểm ✅
- Đơn giản
- Phân phối đều
- Không cần theo dõi state

#### Nhược điểm ❌
- Không tính đến server capacity
- Không tính đến request complexity
- Server yếu hơn vẫn nhận request như nhau

### 2. Weighted Round Robin

**Round Robin nhưng có trọng số**

#### Cách hoạt động
```
Server 1: weight = 5 (mạnh nhất)
Server 2: weight = 3 (trung bình)
Server 3: weight = 2 (yếu nhất)

Distribution:
S1, S1, S1, S1, S1, S2, S2, S2, S3, S3 (repeat)
```

#### Code Example
```python
class WeightedRoundRobinLoadBalancer:
    def __init__(self, servers_with_weights):
        self.servers = []
        for server, weight in servers_with_weights:
            self.servers.extend([server] * weight)
        self.current = 0
    
    def get_next_server(self):
        server = self.servers[self.current]
        self.current = (self.current + 1) % len(self.servers)
        return server

# Usage
lb = WeightedRoundRobinLoadBalancer([
    ('server1', 5),
    ('server2', 3),
    ('server3', 2)
])
```

### 3. Least Connections

**Chọn server có ít connections nhất**

#### Cách hoạt động
```
Server 1: 5 connections
Server 2: 3 connections  ← Choose this
Server 3: 7 connections
```

#### Code Example
```python
class LeastConnectionsLoadBalancer:
    def __init__(self, servers):
        self.connections = {server: 0 for server in servers}
    
    def get_next_server(self):
        server = min(self.connections, key=self.connections.get)
        self.connections[server] += 1
        return server
    
    def release_connection(self, server):
        if self.connections[server] > 0:
            self.connections[server] -= 1

# Usage
lb = LeastConnectionsLoadBalancer(['server1', 'server2', 'server3'])
server = lb.get_next_server()
# ... process request ...
lb.release_connection(server)
```

#### Ưu điểm ✅
- Tốt cho long-lived connections
- Phân phối đều hơn round robin
- Tính đến load thực tế

### 4. Least Response Time

**Chọn server có response time thấp nhất**

#### Code Example
```python
import time

class LeastResponseTimeLoadBalancer:
    def __init__(self, servers):
        self.response_times = {server: [] for server in servers}
    
    def get_next_server(self):
        avg_times = {}
        for server, times in self.response_times.items():
            if times:
                avg_times[server] = sum(times) / len(times)
            else:
                avg_times[server] = 0
        
        return min(avg_times, key=avg_times.get)
    
    def record_response_time(self, server, response_time):
        self.response_times[server].append(response_time)
        # Keep only last 100 measurements
        if len(self.response_times[server]) > 100:
            self.response_times[server].pop(0)
```

### 5. IP Hash

**Sử dụng client IP để chọn server**

#### Cách hoạt động
```
Client IP: 192.168.1.10
Hash: 192.168.1.10 → 12345
Server: 12345 % 3 = 0 → Server 1

Same client always goes to same server (session persistence)
```

#### Code Example
```python
import hashlib

class IPHashLoadBalancer:
    def __init__(self, servers):
        self.servers = servers
    
    def get_server(self, client_ip):
        hash_value = int(hashlib.md5(client_ip.encode()).hexdigest(), 16)
        server_index = hash_value % len(self.servers)
        return self.servers[server_index]

# Usage
lb = IPHashLoadBalancer(['server1', 'server2', 'server3'])
print(lb.get_server('192.168.1.10'))  # Always same server
print(lb.get_server('192.168.1.10'))  # Always same server
print(lb.get_server('192.168.1.20'))  # Different server
```

#### Ưu điểm ✅
- Session persistence
- Không cần sticky sessions
- Predictable routing

### 6. Random

**Chọn server ngẫu nhiên**

#### Code Example
```python
import random

class RandomLoadBalancer:
    def __init__(self, servers):
        self.servers = servers
    
    def get_next_server(self):
        return random.choice(self.servers)
```

## Load Balancer Types

### 1. Layer 4 Load Balancer (Transport Layer)

**Hoạt động ở TCP/UDP level**

#### Đặc điểm
- Nhanh hơn
- Chỉ nhìn vào IP và port
- Không inspect packet content
- Connection-based

#### Ví dụ
```
Client → [LB checks: IP, Port] → Server
```

#### Use Cases
- High-performance applications
- Non-HTTP traffic
- Simple load distribution

### 2. Layer 7 Load Balancer (Application Layer)

**Hoạt động ở HTTP/HTTPS level**

#### Đặc điểm
- Thông minh hơn
- Inspect HTTP headers, cookies, URL
- Content-based routing
- SSL termination

#### Ví dụ
```
Client → [LB checks: URL, Headers, Cookies] → Appropriate Server

/api/* → API Servers
/static/* → Static File Servers
/admin/* → Admin Servers
```

#### Code Example (Nginx Config)
```nginx
http {
    upstream api_servers {
        server api1.example.com;
        server api2.example.com;
    }
    
    upstream static_servers {
        server static1.example.com;
        server static2.example.com;
    }
    
    server {
        listen 80;
        
        location /api/ {
            proxy_pass http://api_servers;
        }
        
        location /static/ {
            proxy_pass http://static_servers;
        }
    }
}
```

## Health Checks

**Kiểm tra server còn sống không**

### Types of Health Checks

#### 1. Active Health Checks
```python
import requests

def health_check(server):
    try:
        response = requests.get(f'http://{server}/health', timeout=2)
        return response.status_code == 200
    except:
        return False

# Periodic check
import time
while True:
    for server in servers:
        if not health_check(server):
            remove_from_pool(server)
    time.sleep(10)
```

#### 2. Passive Health Checks
```python
def handle_request(server):
    try:
        response = forward_request(server)
        return response
    except Exception as e:
        # Server failed, increment error count
        server_errors[server] += 1
        if server_errors[server] > 5:
            remove_from_pool(server)
        raise
```

### Health Check Endpoint
```python
from flask import Flask, jsonify

app = Flask(__name__)

@app.route('/health')
def health():
    # Check database connection
    db_ok = check_database()
    
    # Check cache connection
    cache_ok = check_cache()
    
    if db_ok and cache_ok:
        return jsonify({'status': 'healthy'}), 200
    else:
        return jsonify({'status': 'unhealthy'}), 503
```

## Session Persistence (Sticky Sessions)

### Problem
```
User logs in → Server 1 (session stored)
Next request → Server 2 (no session!) ❌
```

### Solutions

#### 1. Cookie-based Sticky Sessions
```python
def handle_request(request):
    server_id = request.cookies.get('server_id')
    
    if server_id and is_server_healthy(server_id):
        server = servers[server_id]
    else:
        server = load_balancer.get_next_server()
        set_cookie('server_id', server.id)
    
    return forward_to(server)
```

#### 2. Session Store (Better Solution)
```python
import redis

# Centralized session store
session_store = redis.Redis(host='redis.example.com')

def handle_request(request):
    session_id = request.cookies.get('session_id')
    session_data = session_store.get(session_id)
    
    # Any server can handle the request
    server = load_balancer.get_next_server()
    return forward_to(server, session_data)
```

## Load Balancing in Practice

### 1. DNS Load Balancing

```
example.com → 1.2.3.4 (Server 1)
example.com → 5.6.7.8 (Server 2)
example.com → 9.10.11.12 (Server 3)
```

#### Ưu điểm ✅
- Simple
- Geographic distribution

#### Nhược điểm ❌
- DNS caching issues
- No health checks
- Slow failover

### 2. Hardware Load Balancers

**Ví dụ:** F5 BIG-IP, Citrix NetScaler

#### Ưu điểm ✅
- High performance
- Advanced features
- Dedicated hardware

#### Nhược điểm ❌
- Expensive
- Vendor lock-in
- Less flexible

### 3. Software Load Balancers

**Ví dụ:** Nginx, HAProxy, Apache

#### Nginx Example
```nginx
upstream backend {
    least_conn;  # Algorithm
    
    server backend1.example.com weight=5;
    server backend2.example.com weight=3;
    server backend3.example.com backup;  # Failover
    
    # Health check
    check interval=3000 rise=2 fall=3 timeout=1000;
}

server {
    listen 80;
    
    location / {
        proxy_pass http://backend;
        proxy_next_upstream error timeout invalid_header http_500;
    }
}
```

#### HAProxy Example
```haproxy
frontend http_front
    bind *:80
    default_backend http_back

backend http_back
    balance roundrobin
    option httpchk GET /health
    
    server server1 192.168.1.10:80 check
    server server2 192.168.1.11:80 check
    server server3 192.168.1.12:80 check backup
```

## Cloud Load Balancers

### AWS Elastic Load Balancer (ELB)

#### Types
1. **Application Load Balancer (ALB)** - Layer 7
2. **Network Load Balancer (NLB)** - Layer 4
3. **Classic Load Balancer (CLB)** - Legacy

#### Example with Terraform
```hcl
resource "aws_lb" "main" {
  name               = "my-load-balancer"
  internal           = false
  load_balancer_type = "application"
  subnets            = aws_subnet.public.*.id
}

resource "aws_lb_target_group" "main" {
  name     = "my-target-group"
  port     = 80
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id
  
  health_check {
    path                = "/health"
    interval            = 30
    timeout             = 5
    healthy_threshold   = 2
    unhealthy_threshold = 2
  }
}

resource "aws_lb_listener" "main" {
  load_balancer_arn = aws_lb.main.arn
  port              = "80"
  protocol          = "HTTP"
  
  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.main.arn
  }
}
```

## Complete Example: Python Load Balancer

```python
import requests
from flask import Flask, request
import random
import time
from threading import Thread

app = Flask(__name__)

class LoadBalancer:
    def __init__(self):
        self.servers = [
            'http://server1:8001',
            'http://server2:8002',
            'http://server3:8003'
        ]
        self.healthy_servers = set(self.servers)
        self.current = 0
        
        # Start health check thread
        Thread(target=self.health_check_loop, daemon=True).start()
    
    def get_next_server(self):
        """Round robin among healthy servers"""
        healthy_list = list(self.healthy_servers)
        if not healthy_list:
            return None
        
        server = healthy_list[self.current % len(healthy_list)]
        self.current += 1
        return server
    
    def health_check(self, server):
        """Check if server is healthy"""
        try:
            response = requests.get(f'{server}/health', timeout=2)
            return response.status_code == 200
        except:
            return False
    
    def health_check_loop(self):
        """Periodic health check"""
        while True:
            for server in self.servers:
                if self.health_check(server):
                    self.healthy_servers.add(server)
                else:
                    self.healthy_servers.discard(server)
                    print(f"Server {server} is unhealthy")
            time.sleep(10)

lb = LoadBalancer()

@app.route('/<path:path>', methods=['GET', 'POST', 'PUT', 'DELETE'])
def proxy(path):
    server = lb.get_next_server()
    
    if not server:
        return {'error': 'No healthy servers'}, 503
    
    try:
        # Forward request to backend server
        url = f'{server}/{path}'
        resp = requests.request(
            method=request.method,
            url=url,
            headers={k: v for k, v in request.headers if k != 'Host'},
            data=request.get_data(),
            cookies=request.cookies,
            allow_redirects=False
        )
        
        return resp.content, resp.status_code
    except Exception as e:
        print(f"Error forwarding to {server}: {e}")
        return {'error': 'Server error'}, 500

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=8000)
```

## Bài tập thực hành

### Bài 1: Implement Load Balancer
Tạo load balancer với:
- Round robin algorithm
- Health checks every 10 seconds
- Remove unhealthy servers

### Bài 2: Compare Algorithms
So sánh performance của:
- Round Robin
- Least Connections
- Random

Với 3 servers và 1000 requests.

### Bài 3: Nginx Configuration
Cấu hình Nginx load balancer cho:
- 3 backend servers
- Health checks
- Weighted distribution (5:3:2)
- SSL termination

## Checklist

- [ ] Hiểu các load balancing algorithms
- [ ] Phân biệt Layer 4 vs Layer 7
- [ ] Biết cách implement health checks
- [ ] Hiểu session persistence
- [ ] Cấu hình được Nginx/HAProxy
- [ ] Hoàn thành 3 bài tập

---

**Tiếp theo**: [07-Caching](../07-Caching/01-caching-strategies.md)
