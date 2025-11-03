# 💾 Caching Strategies (Chiến lược Bộ nhớ đệm)

## Caching là gì?

**Caching** là kỹ thuật lưu trữ tạm thời dữ liệu thường xuyên được truy cập ở một nơi nhanh hơn để giảm thời gian truy xuất.

### Lợi ích
- ⚡ Giảm latency
- 📉 Giảm tải cho database
- 💰 Tiết kiệm chi phí
- 📈 Tăng throughput

## Cache Hierarchy

```
┌────────────────────────────────────┐
│     Browser Cache (Fastest)        │  ← 0ms
├────────────────────────────────────┤
│     CDN Cache                      │  ← 10-50ms
├────────────────────────────────────┤
│     Application Cache (Redis)      │  ← 1-5ms
├────────────────────────────────────┤
│     Database Query Cache           │  ← 10-50ms
├────────────────────────────────────┤
│     Database (Slowest)             │  ← 50-200ms
└────────────────────────────────────┘
```

## Caching Strategies

### 1. Cache-Aside (Lazy Loading)

**Application quản lý cache thủ công**

#### Flow
```
1. Application checks cache
2. If cache miss → query database
3. Store result in cache
4. Return data
```

#### Diagram
```
┌─────────────┐
│ Application │
└──────┬──────┘
       │
   1. Check cache
       ↓
   ┌───────┐        ┌──────────┐
   │ Cache │───────→│ Database │
   └───────┘        └──────────┘
       ↑                 │
   3. Store          2. If miss
       └─────────────────┘
```

#### Code Example
```python
import redis
import mysql.connector

cache = redis.Redis(host='localhost', port=6379)
db = mysql.connector.connect(host='localhost', user='root', database='mydb')

def get_user(user_id):
    # 1. Check cache
    cache_key = f'user:{user_id}'
    cached_data = cache.get(cache_key)
    
    if cached_data:
        print("Cache hit!")
        return json.loads(cached_data)
    
    # 2. Cache miss - query database
    print("Cache miss - querying database")
    cursor = db.cursor(dictionary=True)
    cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))
    user = cursor.fetchone()
    
    if user:
        # 3. Store in cache (TTL = 1 hour)
        cache.setex(cache_key, 3600, json.dumps(user))
    
    return user
```

#### Ưu điểm ✅
- Chỉ cache data được request
- Cache failure không ảnh hưởng app
- Dễ implement

#### Nhược điểm ❌
- Cache miss penalty
- Data có thể stale
- Cần quản lý cache invalidation

#### Khi nào dùng?
- Read-heavy workloads
- Data ít thay đổi
- Cache miss có thể chấp nhận được

### 2. Write-Through Cache

**Ghi data vào cache và database cùng lúc**

#### Flow
```
1. Application writes to cache
2. Cache writes to database
3. Confirm write success
```

#### Diagram
```
┌─────────────┐
│ Application │
└──────┬──────┘
       │
   1. Write
       ↓
   ┌───────┐  2. Write  ┌──────────┐
   │ Cache │───────────→│ Database │
   └───────┘            └──────────┘
```

#### Code Example
```python
class WriteThroughCache:
    def __init__(self, cache, database):
        self.cache = cache
        self.database = database
    
    def set_user(self, user_id, user_data):
        # 1. Write to cache
        cache_key = f'user:{user_id}'
        self.cache.set(cache_key, json.dumps(user_data))
        
        # 2. Write to database
        self.database.execute(
            "INSERT INTO users VALUES (%s, %s, %s) "
            "ON DUPLICATE KEY UPDATE name=%s, email=%s",
            (user_id, user_data['name'], user_data['email'],
             user_data['name'], user_data['email'])
        )
        
        return True
    
    def get_user(self, user_id):
        cache_key = f'user:{user_id}'
        
        # Always hit cache (always consistent)
        cached_data = self.cache.get(cache_key)
        return json.loads(cached_data) if cached_data else None
```

#### Ưu điểm ✅
- Data consistency
- Cache always fresh
- No cache miss penalty

#### Nhược điểm ❌
- Write latency tăng
- Viết data không bao giờ đọc (lãng phí)
- Cache failure = write failure

#### Khi nào dùng?
- Cần data consistency cao
- Read > Write
- Data luôn được đọc sau khi viết

### 3. Write-Behind (Write-Back) Cache

**Ghi vào cache trước, sau đó async ghi vào database**

#### Flow
```
1. Application writes to cache
2. Return success immediately
3. Async write to database later
```

#### Diagram
```
┌─────────────┐
│ Application │
└──────┬──────┘
       │
   1. Write (fast)
       ↓
   ┌───────┐  3. Async  ┌──────────┐
   │ Cache │───────────→│ Database │
   └───────┘            └──────────┘
       │
   2. Return ✓
```

#### Code Example
```python
import threading
import queue
import time

class WriteBackCache:
    def __init__(self, cache, database):
        self.cache = cache
        self.database = database
        self.write_queue = queue.Queue()
        
        # Start background writer thread
        self.writer_thread = threading.Thread(
            target=self._background_writer, 
            daemon=True
        )
        self.writer_thread.start()
    
    def set_user(self, user_id, user_data):
        # 1. Write to cache (fast)
        cache_key = f'user:{user_id}'
        self.cache.set(cache_key, json.dumps(user_data))
        
        # 2. Queue for database write
        self.write_queue.put((user_id, user_data))
        
        # 3. Return immediately
        return True
    
    def _background_writer(self):
        """Background thread writes to database"""
        while True:
            try:
                # Get from queue (blocking)
                user_id, user_data = self.write_queue.get(timeout=1)
                
                # Write to database
                self.database.execute(
                    "INSERT INTO users VALUES (%s, %s, %s) "
                    "ON DUPLICATE KEY UPDATE name=%s, email=%s",
                    (user_id, user_data['name'], user_data['email'],
                     user_data['name'], user_data['email'])
                )
                
                self.write_queue.task_done()
            except queue.Empty:
                continue
```

#### Ưu điểm ✅
- Write latency thấp
- Batch writes (hiệu quả hơn)
- Tốt cho write-heavy workloads

#### Nhược điểm ❌
- Risk data loss (cache crash)
- Complexity cao
- Database có thể stale

#### Khi nào dùng?
- Write-heavy workloads
- Write latency critical
- Có thể chấp nhận data loss nhỏ

### 4. Refresh-Ahead Cache

**Tự động refresh cache trước khi expire**

#### Code Example
```python
import time
import threading

class RefreshAheadCache:
    def __init__(self, cache, database, ttl=3600, refresh_threshold=0.8):
        self.cache = cache
        self.database = database
        self.ttl = ttl
        self.refresh_threshold = refresh_threshold
    
    def get_user(self, user_id):
        cache_key = f'user:{user_id}'
        
        # Get from cache with TTL info
        cached_data = self.cache.get(cache_key)
        ttl_remaining = self.cache.ttl(cache_key)
        
        if cached_data:
            # Check if need refresh
            if ttl_remaining < (self.ttl * self.refresh_threshold):
                # Refresh in background
                threading.Thread(
                    target=self._refresh_cache,
                    args=(user_id,),
                    daemon=True
                ).start()
            
            return json.loads(cached_data)
        
        # Cache miss - fetch and cache
        return self._fetch_and_cache(user_id)
    
    def _refresh_cache(self, user_id):
        """Background refresh"""
        print(f"Refreshing cache for user {user_id}")
        self._fetch_and_cache(user_id)
    
    def _fetch_and_cache(self, user_id):
        cursor = self.database.cursor(dictionary=True)
        cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))
        user = cursor.fetchone()
        
        if user:
            cache_key = f'user:{user_id}'
            self.cache.setex(cache_key, self.ttl, json.dumps(user))
        
        return user
```

#### Ưu điểm ✅
- Giảm cache misses
- Consistent performance
- User không chờ refresh

#### Nhược điểm ❌
- Overhead của refresh
- Có thể refresh data không dùng
- Complexity

## Cache Invalidation Strategies

### 1. Time-To-Live (TTL)

**Cache tự động expire sau một khoảng thời gian**

```python
# Set với TTL = 1 hour
cache.setex('user:123', 3600, user_data)

# Check TTL còn lại
ttl = cache.ttl('user:123')
print(f"TTL remaining: {ttl} seconds")
```

#### Best Practices
```python
# Short TTL for frequently changing data
cache.setex('stock_price:AAPL', 60, price)  # 1 minute

# Medium TTL for user data
cache.setex('user:123', 3600, user_data)  # 1 hour

# Long TTL for static data
cache.setex('config:app', 86400, config)  # 1 day
```

### 2. Event-Based Invalidation

**Invalidate khi data thay đổi**

```python
def update_user(user_id, new_data):
    # Update database
    db.execute("UPDATE users SET name=%s WHERE id=%s", 
               (new_data['name'], user_id))
    
    # Invalidate cache
    cache_key = f'user:{user_id}'
    cache.delete(cache_key)
    
    # Or update cache
    cache.setex(cache_key, 3600, json.dumps(new_data))
```

### 3. Pattern-Based Invalidation

**Invalidate nhiều keys theo pattern**

```python
def invalidate_user_caches(user_id):
    # Get all keys matching pattern
    keys = cache.keys(f'user:{user_id}:*')
    
    if keys:
        cache.delete(*keys)

# Usage
invalidate_user_caches(123)
# Deletes: user:123:profile, user:123:posts, etc.
```

## Cache Eviction Policies

### 1. LRU (Least Recently Used)

**Xóa item ít được dùng gần đây nhất**

```python
from collections import OrderedDict

class LRUCache:
    def __init__(self, capacity):
        self.cache = OrderedDict()
        self.capacity = capacity
    
    def get(self, key):
        if key not in self.cache:
            return None
        
        # Move to end (most recently used)
        self.cache.move_to_end(key)
        return self.cache[key]
    
    def put(self, key, value):
        if key in self.cache:
            self.cache.move_to_end(key)
        
        self.cache[key] = value
        
        # Evict least recently used
        if len(self.cache) > self.capacity:
            self.cache.popitem(last=False)

# Usage
cache = LRUCache(3)
cache.put('a', 1)
cache.put('b', 2)
cache.put('c', 3)
cache.put('d', 4)  # Evicts 'a'
```

### 2. LFU (Least Frequently Used)

**Xóa item ít được dùng nhất**

```python
from collections import defaultdict

class LFUCache:
    def __init__(self, capacity):
        self.capacity = capacity
        self.cache = {}
        self.frequencies = defaultdict(int)
    
    def get(self, key):
        if key not in self.cache:
            return None
        
        # Increment frequency
        self.frequencies[key] += 1
        return self.cache[key]
    
    def put(self, key, value):
        if key in self.cache:
            self.frequencies[key] += 1
        else:
            self.frequencies[key] = 1
        
        self.cache[key] = value
        
        # Evict least frequently used
        if len(self.cache) > self.capacity:
            lfu_key = min(self.frequencies, key=self.frequencies.get)
            del self.cache[lfu_key]
            del self.frequencies[lfu_key]
```

### 3. FIFO (First In First Out)

**Xóa item cũ nhất**

```python
from collections import deque

class FIFOCache:
    def __init__(self, capacity):
        self.capacity = capacity
        self.cache = {}
        self.queue = deque()
    
    def put(self, key, value):
        if key not in self.cache:
            if len(self.cache) >= self.capacity:
                # Remove oldest
                oldest = self.queue.popleft()
                del self.cache[oldest]
            
            self.queue.append(key)
        
        self.cache[key] = value
```

## Caching Levels

### 1. Client-Side Caching

**Browser Cache**

```html
<!-- HTTP Headers -->
<meta http-equiv="Cache-Control" content="max-age=3600">

<!-- Service Worker -->
<script>
self.addEventListener('fetch', event => {
    event.respondWith(
        caches.match(event.request).then(response => {
            return response || fetch(event.request);
        })
    );
});
</script>
```

**Local Storage**

```javascript
// Store in localStorage
localStorage.setItem('user', JSON.stringify(userData));

// Retrieve
const user = JSON.parse(localStorage.getItem('user'));

// With expiry
function setWithExpiry(key, value, ttl) {
    const item = {
        value: value,
        expiry: new Date().getTime() + ttl
    };
    localStorage.setItem(key, JSON.stringify(item));
}

function getWithExpiry(key) {
    const itemStr = localStorage.getItem(key);
    if (!itemStr) return null;
    
    const item = JSON.parse(itemStr);
    if (new Date().getTime() > item.expiry) {
        localStorage.removeItem(key);
        return null;
    }
    return item.value;
}
```

### 2. CDN Caching

**Cloudflare Example**

```javascript
// Cloudflare Workers
addEventListener('fetch', event => {
    event.respondWith(handleRequest(event.request));
});

async function handleRequest(request) {
    const cache = caches.default;
    
    // Try cache first
    let response = await cache.match(request);
    
    if (!response) {
        // Fetch from origin
        response = await fetch(request);
        
        // Cache if successful
        if (response.ok) {
            const headers = new Headers(response.headers);
            headers.set('Cache-Control', 'max-age=3600');
            
            response = new Response(response.body, {
                status: response.status,
                headers: headers
            });
            
            event.waitUntil(cache.put(request, response.clone()));
        }
    }
    
    return response;
}
```

### 3. Application-Level Caching

**Redis Example**

```python
import redis
import pickle

cache = redis.Redis(host='localhost', port=6379, db=0)

# Cache function results
def cache_result(ttl=3600):
    def decorator(func):
        def wrapper(*args, **kwargs):
            # Create cache key
            key = f"{func.__name__}:{args}:{kwargs}"
            
            # Check cache
            cached = cache.get(key)
            if cached:
                return pickle.loads(cached)
            
            # Call function
            result = func(*args, **kwargs)
            
            # Cache result
            cache.setex(key, ttl, pickle.dumps(result))
            
            return result
        return wrapper
    return decorator

@cache_result(ttl=300)
def expensive_query(user_id):
    # Expensive database query
    return db.query(f"SELECT * FROM users WHERE id = {user_id}")
```

### 4. Database Caching

**Query Result Cache**

```python
# MySQL Query Cache (deprecated in 8.0)
# Use application-level caching instead

# PostgreSQL - Prepared statements
cursor.execute("""
    PREPARE get_user AS
    SELECT * FROM users WHERE id = $1
""")

# Execute prepared statement (cached plan)
cursor.execute("EXECUTE get_user(%s)", (user_id,))
```

## Distributed Caching

### Redis Cluster

```python
from redis.cluster import RedisCluster

# Connect to Redis Cluster
cache = RedisCluster(
    host='redis-cluster.example.com',
    port=6379
)

# Use normally
cache.set('key', 'value')
value = cache.get('key')
```

### Memcached

```python
import memcache

# Connect to Memcached
cache = memcache.Client(['127.0.0.1:11211'])

# Store data
cache.set('user:123', user_data, time=3600)

# Retrieve data
user = cache.get('user:123')

# Delete
cache.delete('user:123')
```

## Cache Stampede Problem

### Problem
```
Cache expires
        ↓
100 requests hit at same time
        ↓
All query database
        ↓
Database overload!
```

### Solution 1: Lock
```python
import threading

locks = {}
lock_manager = threading.Lock()

def get_user_with_lock(user_id):
    cache_key = f'user:{user_id}'
    
    # Check cache
    cached = cache.get(cache_key)
    if cached:
        return json.loads(cached)
    
    # Get or create lock for this key
    with lock_manager:
        if cache_key not in locks:
            locks[cache_key] = threading.Lock()
        key_lock = locks[cache_key]
    
    # Only one thread queries database
    with key_lock:
        # Double-check cache
        cached = cache.get(cache_key)
        if cached:
            return json.loads(cached)
        
        # Query database
        user = db.query(user_id)
        cache.setex(cache_key, 3600, json.dumps(user))
        return user
```

### Solution 2: Probabilistic Early Expiration
```python
import random
import time

def get_with_early_expiration(key, fetch_func, ttl=3600):
    cached = cache.get(key)
    ttl_remaining = cache.ttl(key)
    
    if cached:
        # Probabilistically refresh before expiry
        if ttl_remaining > 0:
            # More likely to refresh as expiry approaches
            refresh_probability = 1 - (ttl_remaining / ttl)
            if random.random() < refresh_probability:
                # Refresh in background
                threading.Thread(
                    target=lambda: cache.setex(key, ttl, fetch_func()),
                    daemon=True
                ).start()
        
        return cached
    
    # Cache miss
    value = fetch_func()
    cache.setex(key, ttl, value)
    return value
```

## Best Practices

### 1. Cache Naming Convention
```python
# Good patterns
"user:123"                    # Single entity
"user:123:profile"            # Nested entity
"users:active"                # Collection
"posts:user:123"              # Related entities
"config:app:v2"               # Versioned

# Bad patterns
"u123"                        # Not clear
"user_profile_123"            # Use colons
"the_user_with_id_123"        # Too verbose
```

### 2. Set Appropriate TTLs
```python
# Frequently changing data - short TTL
cache.setex('stock:AAPL:price', 30, price)

# User data - medium TTL
cache.setex('user:123:profile', 3600, profile)

# Static config - long TTL
cache.setex('config:features', 86400, config)

# Permanent data - no expiry
cache.set('country:codes', country_codes)
```

### 3. Monitor Cache Performance
```python
def get_with_metrics(key, fetch_func):
    start = time.time()
    cached = cache.get(key)
    
    if cached:
        metrics.increment('cache.hit')
        metrics.timing('cache.get.latency', time.time() - start)
        return cached
    
    metrics.increment('cache.miss')
    value = fetch_func()
    cache.set(key, value)
    metrics.timing('cache.miss.latency', time.time() - start)
    
    return value

# Monitor hit rate
hit_rate = cache_hits / (cache_hits + cache_misses)
print(f"Cache hit rate: {hit_rate:.2%}")
```

## Bài tập thực hành

### Bài 1: Implement LRU Cache
Tạo LRU Cache với:
- Capacity = 100
- O(1) get và put operations
- Thread-safe

### Bài 2: Cache Strategy
Thiết kế caching strategy cho:
- E-commerce product catalog
- User sessions
- Product recommendations

### Bài 3: Cache Invalidation
Implement cache invalidation cho:
- User updates profile
- Admin updates product
- Cascade invalidation

## Checklist

- [ ] Hiểu các caching strategies
- [ ] Biết cache eviction policies
- [ ] Implement được LRU cache
- [ ] Hiểu cache invalidation
- [ ] Biết xử lý cache stampede
- [ ] Hoàn thành 3 bài tập

---

**Tiếp theo**: [08-Database-Design](../08-Database-Design/01-database-fundamentals.md)
