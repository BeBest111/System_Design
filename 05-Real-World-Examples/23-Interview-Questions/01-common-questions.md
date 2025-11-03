# 📝 Câu hỏi phỏng vấn System Design thường gặp

## Cách tiếp cận phỏng vấn System Design

### Quy trình 6 bước

```
1. Clarify Requirements (5 phút)
   ├─ Functional requirements
   ├─ Non-functional requirements
   └─ Scale estimates

2. High-Level Design (10 phút)
   ├─ Draw architecture diagram
   ├─ Identify major components
   └─ Explain data flow

3. Deep Dive (15 phút)
   ├─ Database schema
   ├─ API design
   ├─ Algorithms
   └─ Specific components

4. Bottlenecks (5 phút)
   ├─ Identify potential issues
   ├─ Single points of failure
   └─ Performance bottlenecks

5. Scaling (5 phút)
   ├─ How to scale?
   ├─ Caching strategy
   └─ Load balancing

6. Trade-offs (5 phút)
   ├─ Consistency vs Availability
   ├─ Cost vs Performance
   └─ Complexity vs Simplicity
```

## Top 25 Câu hỏi System Design

### 1. Design a URL Shortener (TinyURL)

#### Key Points
```python
# Requirements
- Shorten long URLs
- Redirect short → original
- Analytics tracking
- High availability

# Scale
- 100M URLs created/month
- 100:1 read:write ratio
- Store for 5 years

# Solution highlights
1. Base62 encoding for short codes
2. Database: URL mapping table
3. Cache: Redis for fast lookups
4. Analytics: Kafka + Cassandra

# Schema
CREATE TABLE urls (
    id BIGINT PRIMARY KEY,
    short_code VARCHAR(10),
    original_url TEXT,
    created_at TIMESTAMP,
    click_count INT
);
```

### 2. Design Instagram

#### Key Points
```python
# Requirements
- Upload/view photos
- Follow users
- News feed
- Search

# Scale
- 500M DAU
- 50M photos/day
- 2MB average photo size

# Solution highlights
1. Object storage (S3) for images
2. CDN for image delivery
3. Graph database for follows
4. Timeline generation: hybrid approach
5. Search: Elasticsearch

# Components
┌──────────┐
│ Clients  │
└────┬─────┘
     ↓
┌─────────────┐
│  CDN        │ ← Images
└─────────────┘
     ↓
┌─────────────┐
│ API Gateway │
└──────┬──────┘
   ┌───┴───┬──────────┐
   ↓       ↓          ↓
[Upload][Feed]   [Search]
Service Service  Service
   ↓       ↓          ↓
  S3   [Graph DB] [ElasticSearch]
```

### 3. Design WhatsApp/Chat System

#### Key Points
```python
# Requirements
- 1-on-1 messaging
- Group chat
- Online status
- Message delivery confirmation
- End-to-end encryption

# Scale
- 2B users
- 100B messages/day

# Solution highlights
1. WebSocket connections for real-time
2. Message queue (Kafka) for reliability
3. Cassandra for message storage
4. Redis for online status
5. Push notifications (FCM/APNs)

# Message flow
Client A → WebSocket → Chat Server → Kafka
                                       ↓
Client B ← WebSocket ← Chat Server ← Kafka
```

### 4. Design YouTube/Video Streaming

#### Key Points
```python
# Requirements
- Upload videos
- Stream videos
- Search videos
- Recommendations
- Comments

# Scale
- 1B users
- 500 hours uploaded/minute
- 1B hours watched/day

# Solution highlights
1. Video processing pipeline
   - Transcoding (multiple formats)
   - Thumbnail generation
   - Subtitles
2. CDN for video delivery
3. Adaptive bitrate streaming (HLS/DASH)
4. Recommendation engine (ML)
5. Distributed file storage

# Video upload flow
Upload → S3 → Processing Queue → Transcoding Workers
           ↓
      Metadata DB
           ↓
      Search Index
```

### 5. Design Twitter

#### Key Points
```python
# Requirements
- Post tweets
- Follow users
- Timeline
- Trending topics
- Search

# Scale
- 200M DAU
- 400M tweets/day
- 20B timeline views/day

# Solution highlights
1. Tweet storage: Cassandra
2. Timeline generation: Fan-out on write + Fan-out on read hybrid
3. Graph DB for social graph
4. Cache: Redis for timelines
5. Search: Elasticsearch

# Timeline generation
def get_timeline(user_id):
    # Regular users: pre-computed
    cached = redis.get(f"timeline:{user_id}")
    
    # Celebrities: fetch on-read
    celebrity_tweets = fetch_celebrity_tweets(user_id)
    
    # Merge
    return merge(cached, celebrity_tweets)
```

### 6. Design Uber/Ride-Sharing

#### Key Points
```python
# Requirements
- Match riders with drivers
- Real-time location tracking
- ETA calculation
- Pricing
- Payment

# Scale
- 100M users
- 10M rides/day

# Solution highlights
1. QuadTree/Geohash for location indexing
2. WebSocket for real-time updates
3. Matching algorithm (closest driver)
4. Route optimization (Google Maps API)
5. Surge pricing based on supply/demand

# Matching algorithm
def find_nearby_drivers(rider_location, radius=5):
    # Query drivers within radius
    drivers = quadtree.query(rider_location, radius)
    
    # Sort by distance
    drivers.sort(key=lambda d: distance(rider_location, d.location))
    
    # Return top 5
    return drivers[:5]
```

### 7. Design Netflix

#### Key Points
```python
# Requirements
- Video streaming
- Recommendations
- Continue watching
- Multiple profiles
- Downloads

# Scale
- 200M subscribers
- 1B hours watched/month

# Solution highlights
1. Adaptive bitrate streaming
2. Content preloading
3. CDN (Open Connect)
4. ML recommendations
5. Offline viewing (encrypted downloads)

# Recommendation system
User Profile → [Viewing History, Ratings, Preferences]
              ↓
          ML Model (Collaborative Filtering + Content-based)
              ↓
          Ranked Recommendations
              ↓
          Personalized Homepage
```

### 8. Design Facebook News Feed

#### Key Points
```python
# Requirements
- Post updates
- View news feed
- Like/comment
- Friend recommendations
- Notifications

# Scale
- 2B users
- 1M posts/minute

# Solution highlights
1. Feed ranking algorithm (EdgeRank)
2. Feed generation: hybrid approach
3. Real-time updates: WebSocket
4. Graph database for social graph
5. ML for content ranking

# Feed ranking factors
score = affinity × weight × time_decay

affinity = how close user is to poster
weight = post type importance
time_decay = recency of post
```

### 9. Design Google Drive/Dropbox

#### Key Points
```python
# Requirements
- Upload/download files
- Sync across devices
- Share files
- Version control
- Offline access

# Scale
- 500M users
- 1PB total storage

# Solution highlights
1. Chunking files (4MB chunks)
2. Deduplication (hash-based)
3. Delta sync (only changed parts)
4. Metadata database
5. Conflict resolution

# File sync algorithm
def sync_file(file):
    # Split into chunks
    chunks = split_into_chunks(file, chunk_size=4MB)
    
    # Calculate hash for each chunk
    for chunk in chunks:
        chunk_hash = sha256(chunk)
        
        # Check if chunk exists
        if not exists(chunk_hash):
            upload(chunk, chunk_hash)
    
    # Update metadata
    update_metadata(file, chunk_hashes)
```

### 10. Design Rate Limiter

#### Key Points
```python
# Requirements
- Limit requests per user
- Different limits for different APIs
- Distributed system
- Low latency

# Algorithms

# 1. Token Bucket
class TokenBucket:
    def __init__(self, capacity, refill_rate):
        self.capacity = capacity
        self.tokens = capacity
        self.refill_rate = refill_rate  # tokens per second
        self.last_refill = time.time()
    
    def allow_request(self):
        self.refill()
        
        if self.tokens >= 1:
            self.tokens -= 1
            return True
        return False
    
    def refill(self):
        now = time.time()
        tokens_to_add = (now - self.last_refill) * self.refill_rate
        self.tokens = min(self.capacity, self.tokens + tokens_to_add)
        self.last_refill = now

# 2. Sliding Window (Redis)
def is_allowed(user_id, limit=100, window=60):
    key = f"rate_limit:{user_id}"
    now = time.time()
    
    # Remove old entries
    redis.zremrangebyscore(key, 0, now - window)
    
    # Count requests in window
    count = redis.zcard(key)
    
    if count < limit:
        # Add current request
        redis.zadd(key, {now: now})
        redis.expire(key, window)
        return True
    
    return False
```

### 11. Design Web Crawler

#### Key Points
```python
# Requirements
- Crawl billions of pages
- Respect robots.txt
- Avoid duplicate URLs
- Distributed crawling
- Handle failures

# Solution highlights
1. URL frontier (queue)
2. DNS resolver cache
3. Content deduplication (hash)
4. Politeness (delay between requests)
5. Distributed workers

# Crawler architecture
class WebCrawler:
    def __init__(self):
        self.frontier = URLQueue()  # Priority queue
        self.visited = BloomFilter()  # Memory efficient
        self.dns_cache = DNSCache()
    
    def crawl(self):
        while not self.frontier.empty():
            url = self.frontier.get()
            
            if self.visited.contains(url):
                continue
            
            # Fetch page
            html = self.fetch(url)
            
            # Extract links
            links = self.extract_links(html)
            
            # Add to frontier
            for link in links:
                if not self.visited.contains(link):
                    self.frontier.add(link)
            
            # Mark as visited
            self.visited.add(url)
            
            # Store content
            self.store(url, html)
```

### 12. Design Notification System

#### Key Points
```python
# Requirements
- Multiple channels (email, SMS, push)
- Priority levels
- Rate limiting
- Retry mechanism
- Template management

# Scale
- 100M notifications/day

# Solution highlights
1. Message queue (Kafka)
2. Worker pools per channel
3. Template engine
4. Delivery tracking
5. User preferences

# Architecture
Event → API → Validation → Queue (Kafka)
                              ↓
              ┌───────────────┼───────────────┐
              ↓               ↓               ↓
         Email Worker    SMS Worker    Push Worker
              ↓               ↓               ↓
         Email Provider  SMS Provider  FCM/APNs
              ↓               ↓               ↓
         Delivery Status Database

# Implementation
class NotificationService:
    def send(self, user_id, notification):
        # Check user preferences
        preferences = get_preferences(user_id)
        
        # Enqueue for each enabled channel
        for channel in preferences.enabled_channels:
            message = {
                'user_id': user_id,
                'channel': channel,
                'template': notification.template,
                'data': notification.data,
                'priority': notification.priority
            }
            
            kafka.publish(f'notifications.{channel}', message)
```

### 13. Design API Rate Limiter

Xem câu 10 ở trên.

### 14. Design Yelp/Nearby Places

#### Key Points
```python
# Requirements
- Search nearby restaurants
- Filter by cuisine, rating, price
- Real-time updates
- User reviews

# Solution highlights
1. Geospatial indexing (QuadTree/Geohash)
2. Elasticsearch for search
3. Cache popular searches
4. Redis for real-time data

# QuadTree for geospatial search
class QuadTree:
    def __init__(self, boundary, capacity=4):
        self.boundary = boundary
        self.capacity = capacity
        self.points = []
        self.divided = False
    
    def insert(self, point):
        if not self.boundary.contains(point):
            return False
        
        if len(self.points) < self.capacity:
            self.points.append(point)
            return True
        
        if not self.divided:
            self.subdivide()
        
        return (self.northeast.insert(point) or
                self.northwest.insert(point) or
                self.southeast.insert(point) or
                self.southwest.insert(point))
    
    def query(self, range):
        found = []
        
        if not self.boundary.intersects(range):
            return found
        
        for point in self.points:
            if range.contains(point):
                found.append(point)
        
        if self.divided:
            found.extend(self.northeast.query(range))
            found.extend(self.northwest.query(range))
            found.extend(self.southeast.query(range))
            found.extend(self.southwest.query(range))
        
        return found
```

### 15. Design Typeahead/Autocomplete

#### Key Points
```python
# Requirements
- Suggest completions as user types
- Low latency (< 100ms)
- Handle typos
- Personalized suggestions

# Solution highlights
1. Trie data structure
2. Cache popular queries
3. Machine learning for ranking
4. Distributed across regions

# Trie implementation
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False
        self.frequency = 0

class Autocomplete:
    def __init__(self):
        self.root = TrieNode()
    
    def insert(self, word, frequency=1):
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True
        node.frequency = frequency
    
    def search(self, prefix, limit=10):
        # Find prefix node
        node = self.root
        for char in prefix:
            if char not in node.children:
                return []
            node = node.children[char]
        
        # DFS to find all completions
        results = []
        self._dfs(node, prefix, results)
        
        # Sort by frequency and return top N
        results.sort(key=lambda x: x[1], reverse=True)
        return [word for word, freq in results[:limit]]
    
    def _dfs(self, node, prefix, results):
        if node.is_end:
            results.append((prefix, node.frequency))
        
        for char, child in node.children.items():
            self._dfs(child, prefix + char, results)
```

## Mẹo phỏng vấn

### 1. Clarify Requirements
```
❓ "What features are most important?"
❓ "How many users do we expect?"
❓ "What's the read/write ratio?"
❓ "Any special constraints?"
```

### 2. Think Out Loud
```
✅ "I'm thinking we could use..."
✅ "The trade-off here is..."
✅ "Let me draw this out..."
```

### 3. Start Simple
```
1. Basic design first
2. Identify bottlenecks
3. Optimize iteratively
4. Explain trade-offs
```

### 4. Know Your Numbers
```
- QPS calculations
- Storage estimates
- Bandwidth requirements
- Latency budgets
```

### 5. Common Patterns
```
- Caching layers
- Load balancing
- Database sharding
- Message queues
- Microservices
```

## Bài tập

### Bài 1: Practice Mock Interview
Tập phỏng vấn với bạn:
1. Design a parking lot system
2. 45 phút
3. Theo quy trình 6 bước

### Bài 2: Time Yourself
Giải các bài sau trong 45 phút mỗi bài:
- Design Instagram
- Design Uber
- Design Netflix

### Bài 3: Review Solutions
So sánh solution của bạn với:
- System Design Primer (GitHub)
- High Scalability blog
- Tech company engineering blogs

## Checklist chuẩn bị phỏng vấn

- [ ] Biết quy trình 6 bước
- [ ] Practice 10+ system design problems
- [ ] Nhớ common patterns
- [ ] Biết tính toán capacity
- [ ] Understand trade-offs
- [ ] Draw clean diagrams
- [ ] Explain decisions clearly
- [ ] Mock interview practice

---

**Chúc bạn phỏng vấn thành công! 🎯**
