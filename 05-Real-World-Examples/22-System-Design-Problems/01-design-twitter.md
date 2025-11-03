# 📱 Thiết Kế Hệ Thống Twitter

## 1. Requirements (Yêu cầu)

### Functional Requirements
- ✅ Users có thể post tweets (280 characters)
- ✅ Users có thể follow/unfollow users khác
- ✅ Users có thể view timeline (tweets từ people họ follow)
- ✅ Users có thể search tweets
- ✅ Users có thể like/retweet tweets

### Non-Functional Requirements
- 📊 Scale: 200 million Daily Active Users (DAU)
- ⚡ Low latency: Timeline load < 200ms
- 🔄 High availability: 99.99%
- 📈 Read-heavy: Read:Write = 100:1

## 2. Back-of-Envelope Calculations

### Traffic Estimates
```
DAU: 200 million
Average tweets per user: 2 per day
Total tweets per day: 400 million

Tweets per second:
400M / 86,400 seconds = 4,630 tweets/sec
Peak: ~10,000 tweets/sec

Timeline views:
Each user views 100 tweets per day
200M × 100 = 20 billion views/day
= 231,000 views/sec
Peak: ~500,000 views/sec
```

### Storage Estimates
```
Average tweet size: 
- Text: 280 bytes
- Metadata (user_id, timestamp, etc.): 100 bytes  
- Media URL: 50 bytes
Total: ~430 bytes per tweet

Daily storage:
400M tweets × 430 bytes = 172 GB/day
Yearly: 172 GB × 365 = 62.8 TB/year

With media (images/videos):
Average 20% tweets have media (1 MB average)
400M × 0.2 × 1 MB = 80 TB/day
```

### Bandwidth Estimates
```
Write bandwidth:
4,630 tweets/sec × 430 bytes = 2 MB/sec
With media: 4,630 × 0.2 × 1 MB = 926 MB/sec

Read bandwidth:
231,000 views/sec × 430 bytes = 99 MB/sec
With media: 231,000 × 0.2 × 1 MB = 46 GB/sec
```

## 3. High-Level Design

```
┌─────────────┐
│   Clients   │ (Web, Mobile, Desktop)
└──────┬──────┘
       │
       ↓
┌──────────────┐
│ Load Balancer│
└──────┬───────┘
       │
   ┌───┴────┬──────────┬──────────┐
   ↓        ↓          ↓          ↓
[API]   [Tweet]   [Timeline]  [Search]
Servers  Service   Service     Service
   │        │          │          │
   └────┬───┴──────┬───┴──────┬───┘
        │          │          │
    ┌───┴──┐   ┌───┴──┐   ┌───┴──┐
    │Cache │   │Queue │   │Search│
    │Redis │   │Kafka │   │Engine│
    └──────┘   └──────┘   └──────┘
        │          │          │
    ┌───┴──────────┴──────────┴───┐
    │        Databases              │
    │ Users | Tweets | Graph | etc │
    └──────────────────────────────┘
```

## 4. Database Design

### Users Table (PostgreSQL)
```sql
CREATE TABLE users (
    user_id BIGSERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    display_name VARCHAR(100),
    bio TEXT,
    profile_image_url VARCHAR(255),
    verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    follower_count INT DEFAULT 0,
    following_count INT DEFAULT 0,
    tweet_count INT DEFAULT 0
);

CREATE INDEX idx_username ON users(username);
CREATE INDEX idx_email ON users(email);
```

### Tweets Table (Cassandra - Wide Column)
```sql
-- Time-series optimized
CREATE TABLE tweets (
    tweet_id BIGINT PRIMARY KEY,
    user_id BIGINT,
    content TEXT,
    media_urls LIST<TEXT>,
    created_at TIMESTAMP,
    like_count INT,
    retweet_count INT,
    reply_count INT
) WITH CLUSTERING ORDER BY (created_at DESC);

CREATE INDEX ON tweets(user_id);
CREATE INDEX ON tweets(created_at);
```

### Followers Graph (Graph Database - Neo4j)
```cypher
// User nodes
CREATE (u:User {user_id: 123, username: 'john_doe'})

// Follow relationship
MATCH (follower:User {user_id: 123})
MATCH (following:User {user_id: 456})
CREATE (follower)-[:FOLLOWS]->(following)

// Query: Get followers
MATCH (follower:User)-[:FOLLOWS]->(user:User {user_id: 123})
RETURN follower

// Query: Get following
MATCH (user:User {user_id: 123})-[:FOLLOWS]->(following:User)
RETURN following
```

### Timeline Cache (Redis)
```
Key: "timeline:user:{user_id}"
Type: Sorted Set (by timestamp)
Value: [tweet_id1, tweet_id2, tweet_id3, ...]
TTL: 1 hour

Example:
ZADD timeline:user:123 1704067200 tweet_456
ZADD timeline:user:123 1704070800 tweet_789
ZREVRANGE timeline:user:123 0 99  # Get latest 100 tweets
```

## 5. Core APIs

### Post Tweet
```python
@app.route('/api/v1/tweets', methods=['POST'])
@authenticate
def post_tweet():
    """
    POST /api/v1/tweets
    Headers: Authorization: Bearer <token>
    Body: {
        "content": "Hello Twitter!",
        "media_urls": ["https://..."]
    }
    """
    user_id = get_user_id_from_token()
    content = request.json['content']
    media_urls = request.json.get('media_urls', [])
    
    # Validate
    if len(content) > 280:
        return {'error': 'Tweet too long'}, 400
    
    # Create tweet
    tweet_id = generate_tweet_id()
    tweet = {
        'tweet_id': tweet_id,
        'user_id': user_id,
        'content': content,
        'media_urls': media_urls,
        'created_at': datetime.now(),
        'like_count': 0,
        'retweet_count': 0
    }
    
    # Save to database
    db.tweets.insert(tweet)
    
    # Publish to message queue for fanout
    kafka.publish('tweets', {
        'tweet_id': tweet_id,
        'user_id': user_id
    })
    
    # Update user tweet count
    db.users.update(
        {'user_id': user_id},
        {'$inc': {'tweet_count': 1}}
    )
    
    return {'tweet_id': tweet_id}, 201
```

### Get Timeline
```python
@app.route('/api/v1/timeline', methods=['GET'])
@authenticate
def get_timeline():
    """
    GET /api/v1/timeline?limit=20&cursor=tweet_456
    """
    user_id = get_user_id_from_token()
    limit = request.args.get('limit', 20, type=int)
    cursor = request.args.get('cursor')
    
    # Try cache first
    cache_key = f"timeline:{user_id}"
    cached_timeline = redis.zrevrange(cache_key, 0, limit - 1)
    
    if cached_timeline:
        tweet_ids = cached_timeline
    else:
        # Get from database - Fan-out on Read approach
        # Get users that this user follows
        following_ids = get_following_ids(user_id)
        
        # Get tweets from those users
        tweets = db.tweets.find({
            'user_id': {'$in': following_ids}
        }).sort('created_at', -1).limit(limit)
        
        tweet_ids = [t['tweet_id'] for t in tweets]
        
        # Cache for next time
        if tweet_ids:
            redis.zadd(cache_key, {
                tid: time.time() for tid in tweet_ids
            })
            redis.expire(cache_key, 3600)
    
    # Fetch tweet details
    tweets = db.tweets.find({'tweet_id': {'$in': tweet_ids}})
    
    # Enrich with user data
    enriched_tweets = []
    for tweet in tweets:
        user = get_user(tweet['user_id'])
        enriched_tweets.append({
            **tweet,
            'user': {
                'username': user['username'],
                'display_name': user['display_name'],
                'profile_image_url': user['profile_image_url']
            }
        })
    
    return {'tweets': enriched_tweets}
```

### Follow User
```python
@app.route('/api/v1/users/<int:target_user_id>/follow', methods=['POST'])
@authenticate
def follow_user(target_user_id):
    """
    POST /api/v1/users/456/follow
    """
    user_id = get_user_id_from_token()
    
    if user_id == target_user_id:
        return {'error': 'Cannot follow yourself'}, 400
    
    # Check if already following
    if is_following(user_id, target_user_id):
        return {'error': 'Already following'}, 400
    
    # Add to graph database
    neo4j.run("""
        MATCH (follower:User {user_id: $follower_id})
        MATCH (following:User {user_id: $following_id})
        CREATE (follower)-[:FOLLOWS]->(following)
    """, follower_id=user_id, following_id=target_user_id)
    
    # Update counters
    db.users.update(
        {'user_id': user_id},
        {'$inc': {'following_count': 1}}
    )
    db.users.update(
        {'user_id': target_user_id},
        {'$inc': {'follower_count': 1}}
    )
    
    # Invalidate timeline cache
    redis.delete(f"timeline:{user_id}")
    
    return {'status': 'success'}
```

## 6. Timeline Generation Strategies

### Strategy 1: Fan-out on Write (Push Model)
```
User posts tweet
      ↓
For each follower:
    Add tweet to their timeline cache
      ↓
Fast reads, slow writes
```

**Implementation:**
```python
def fanout_tweet(tweet_id, user_id):
    """Fan-out tweet to all followers"""
    # Get all followers
    followers = get_followers(user_id)
    
    # Add to each follower's timeline (async)
    for follower_id in followers:
        redis.zadd(
            f"timeline:{follower_id}",
            {tweet_id: time.time()}
        )
        
        # Keep only latest 1000 tweets
        redis.zremrangebyrank(f"timeline:{follower_id}", 0, -1001)

# Async worker
@kafka.consumer('tweets')
def process_tweet_event(event):
    tweet_id = event['tweet_id']
    user_id = event['user_id']
    fanout_tweet(tweet_id, user_id)
```

**Pros:**
- ✅ Fast timeline reads
- ✅ Pre-computed timelines

**Cons:**
- ❌ Slow for celebrity users (millions of followers)
- ❌ Wasted work if users don't check timeline

### Strategy 2: Fan-out on Read (Pull Model)
```
User requests timeline
      ↓
Get all followed users
      ↓
Get latest tweets from them
      ↓
Merge and sort
      ↓
Return timeline
```

**Implementation:**
```python
def get_timeline(user_id, limit=20):
    """Generate timeline on-the-fly"""
    # Get following list
    following_ids = get_following_ids(user_id)
    
    # Get recent tweets from each (parallel)
    with ThreadPoolExecutor() as executor:
        futures = [
            executor.submit(get_user_tweets, uid, limit=20)
            for uid in following_ids
        ]
        
        all_tweets = []
        for future in futures:
            all_tweets.extend(future.result())
    
    # Sort by timestamp
    all_tweets.sort(key=lambda t: t['created_at'], reverse=True)
    
    return all_tweets[:limit]
```

**Pros:**
- ✅ Fast writes
- ✅ No wasted work
- ✅ Works well for celebrity users

**Cons:**
- ❌ Slow timeline reads
- ❌ Heavy database load

### Strategy 3: Hybrid Approach (Twitter's Actual Implementation)

```
Regular users:
    Use Fan-out on Write (fast reads)

Celebrity users (> 1M followers):
    Use Fan-out on Read (fast writes)

Timeline generation:
    Merge pre-computed timeline + 
    Latest tweets from celebrities
```

**Implementation:**
```python
def get_hybrid_timeline(user_id, limit=20):
    """Hybrid approach"""
    # Get pre-computed timeline from cache
    cached_tweets = redis.zrevrange(f"timeline:{user_id}", 0, limit - 1)
    
    # Get celebrity users this user follows
    celebrity_following = get_celebrity_following(user_id)
    
    if celebrity_following:
        # Get latest tweets from celebrities
        celebrity_tweets = []
        for celeb_id in celebrity_following:
            tweets = db.tweets.find({
                'user_id': celeb_id
            }).sort('created_at', -1).limit(20)
            celebrity_tweets.extend(tweets)
        
        # Merge with cached timeline
        all_tweet_ids = cached_tweets + [t['tweet_id'] for t in celebrity_tweets]
        
        # Get full tweet objects
        tweets = db.tweets.find({'tweet_id': {'$in': all_tweet_ids}})
        
        # Sort by timestamp
        tweets = sorted(tweets, key=lambda t: t['created_at'], reverse=True)
    else:
        # Just use cached timeline
        tweets = db.tweets.find({'tweet_id': {'$in': cached_tweets}})
    
    return tweets[:limit]

def is_celebrity(user_id):
    """Check if user is celebrity"""
    user = db.users.find_one({'user_id': user_id})
    return user['follower_count'] > 1_000_000

def fanout_tweet(tweet_id, user_id):
    """Smart fanout"""
    if is_celebrity(user_id):
        # Don't fanout - will be fetched on-read
        return
    
    # Normal fanout for regular users
    followers = get_followers(user_id)
    for follower_id in followers:
        redis.zadd(f"timeline:{follower_id}", {tweet_id: time.time()})
```

## 7. Search Implementation

### Elasticsearch Setup
```python
from elasticsearch import Elasticsearch

es = Elasticsearch(['http://elasticsearch:9200'])

# Create index
es.indices.create(index='tweets', body={
    'mappings': {
        'properties': {
            'tweet_id': {'type': 'long'},
            'user_id': {'type': 'long'},
            'content': {
                'type': 'text',
                'analyzer': 'standard'
            },
            'created_at': {'type': 'date'},
            'like_count': {'type': 'integer'},
            'retweet_count': {'type': 'integer'}
        }
    }
})

# Index tweet
def index_tweet(tweet):
    es.index(index='tweets', id=tweet['tweet_id'], body=tweet)

# Search
@app.route('/api/v1/search', methods=['GET'])
def search_tweets():
    query = request.args.get('q')
    
    results = es.search(index='tweets', body={
        'query': {
            'match': {
                'content': query
            }
        },
        'sort': [
            {'created_at': 'desc'}
        ],
        'size': 20
    })
    
    tweets = [hit['_source'] for hit in results['hits']['hits']]
    return {'tweets': tweets}
```

## 8. Scaling Considerations

### Database Sharding
```python
def get_user_shard(user_id):
    """Shard users by user_id"""
    return user_id % 10  # 10 shards

def get_tweet_shard(tweet_id):
    """Shard tweets by tweet_id"""
    return tweet_id % 100  # 100 shards

# Route to appropriate shard
user_db = USER_SHARDS[get_user_shard(user_id)]
tweet_db = TWEET_SHARDS[get_tweet_shard(tweet_id)]
```

### CDN for Media
```
User uploads image
      ↓
Upload to S3
      ↓
Process (resize, compress)
      ↓
Store multiple versions
      ↓
Serve via CloudFront CDN
```

### Rate Limiting
```python
from flask_limiter import Limiter

limiter = Limiter(app, key_func=lambda: get_user_id_from_token())

@app.route('/api/v1/tweets', methods=['POST'])
@limiter.limit("100 per hour")  # Max 100 tweets per hour
def post_tweet():
    pass
```

## 9. Bài tập thực hành

### Bài 1: Tính toán chi tiết
Tính toán cho hệ thống với:
- 500 million DAU
- Average 5 tweets per user per day
- 30% tweets có images
- Storage needed for 5 years

### Bài 2: Implement Timeline
Implement timeline generation với:
- Fan-out on write
- Cache in Redis
- Handle pagination

### Bài 3: Optimize Search
Thiết kế search system cho:
- Full-text search
- Hashtag search
- User mentions
- Trending topics

## Checklist

- [ ] Hiểu requirements và calculations
- [ ] Design database schema
- [ ] Implement core APIs
- [ ] Understand timeline strategies
- [ ] Implement search
- [ ] Consider scaling
- [ ] Hoàn thành 3 bài tập

---

**Tiếp theo**: [02-design-instagram.md](./02-design-instagram.md)
