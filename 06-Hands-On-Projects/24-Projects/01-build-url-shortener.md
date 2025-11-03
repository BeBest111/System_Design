# 🚀 Dự Án 1: URL Shortener (TinyURL Clone)

## Mục tiêu học tập

Qua dự án này bạn sẽ học được:
- ✅ Database design
- ✅ Unique ID generation
- ✅ Base62 encoding
- ✅ Caching strategies
- ✅ Rate limiting
- ✅ Analytics tracking

## Requirements

### Functional
- Shorten long URLs thành short URLs
- Redirect short URL về original URL
- Custom short URLs (optional)
- Expiration time cho URLs
- Analytics (click count, locations, etc.)

### Non-Functional
- High availability (99.9%)
- Low latency (< 100ms redirect)
- URL không được đoán trước được
- Scale: 100 million URLs

## Bước 1: Database Design

### Schema Design

```sql
-- URLs Table
CREATE TABLE urls (
    id BIGSERIAL PRIMARY KEY,
    short_code VARCHAR(10) UNIQUE NOT NULL,
    original_url TEXT NOT NULL,
    user_id BIGINT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    expires_at TIMESTAMP,
    click_count INTEGER DEFAULT 0,
    is_custom BOOLEAN DEFAULT FALSE,
    is_active BOOLEAN DEFAULT TRUE
);

-- Indexes
CREATE INDEX idx_short_code ON urls(short_code);
CREATE INDEX idx_user_id ON urls(user_id);
CREATE INDEX idx_created_at ON urls(created_at);

-- Analytics Table
CREATE TABLE url_analytics (
    id BIGSERIAL PRIMARY KEY,
    url_id BIGINT REFERENCES urls(id),
    clicked_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ip_address INET,
    user_agent TEXT,
    referer TEXT,
    country VARCHAR(2),
    city VARCHAR(100)
);

CREATE INDEX idx_url_id ON url_analytics(url_id);
CREATE INDEX idx_clicked_at ON url_analytics(clicked_at);
```

## Bước 2: ID Generation và Encoding

### Base62 Encoder

```python
# base62.py
class Base62:
    """Convert numbers to base62 strings"""
    
    ALPHABET = "0123456789abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"
    BASE = len(ALPHABET)
    
    @classmethod
    def encode(cls, num):
        """Convert number to base62 string"""
        if num == 0:
            return cls.ALPHABET[0]
        
        result = []
        while num:
            num, remainder = divmod(num, cls.BASE)
            result.append(cls.ALPHABET[remainder])
        
        return ''.join(reversed(result))
    
    @classmethod
    def decode(cls, string):
        """Convert base62 string to number"""
        num = 0
        for char in string:
            num = num * cls.BASE + cls.ALPHABET.index(char)
        return num

# Test
print(Base62.encode(12345))  # '3d7'
print(Base62.decode('3d7'))  # 12345
```

### Unique ID Generator

#### Option 1: Auto-increment Database ID
```python
def generate_short_code_from_db():
    """Use database auto-increment ID"""
    cursor.execute(
        "INSERT INTO urls (original_url) VALUES (%s) RETURNING id",
        (original_url,)
    )
    url_id = cursor.fetchone()[0]
    short_code = Base62.encode(url_id)
    
    # Update short_code
    cursor.execute(
        "UPDATE urls SET short_code = %s WHERE id = %s",
        (short_code, url_id)
    )
    
    return short_code
```

#### Option 2: Twitter Snowflake (Distributed ID)
```python
import time
import random

class SnowflakeIDGenerator:
    """
    64-bit ID:
    - 41 bits: timestamp (milliseconds)
    - 10 bits: machine ID
    - 12 bits: sequence number
    """
    
    def __init__(self, machine_id):
        self.machine_id = machine_id & 0x3FF  # 10 bits
        self.sequence = 0
        self.last_timestamp = -1
        
        # Epoch (Jan 1, 2020)
        self.epoch = 1577836800000
    
    def generate(self):
        timestamp = int(time.time() * 1000)
        
        if timestamp < self.last_timestamp:
            raise Exception("Clock moved backwards!")
        
        if timestamp == self.last_timestamp:
            # Same millisecond - increment sequence
            self.sequence = (self.sequence + 1) & 0xFFF  # 12 bits
            if self.sequence == 0:
                # Sequence overflow - wait next millisecond
                while timestamp <= self.last_timestamp:
                    timestamp = int(time.time() * 1000)
        else:
            self.sequence = 0
        
        self.last_timestamp = timestamp
        
        # Construct ID
        id = ((timestamp - self.epoch) << 22) | \
             (self.machine_id << 12) | \
             self.sequence
        
        return id

# Usage
id_gen = SnowflakeIDGenerator(machine_id=1)
url_id = id_gen.generate()
short_code = Base62.encode(url_id)
```

## Bước 3: Core Application

### Flask Application

```python
# app.py
from flask import Flask, request, redirect, jsonify, render_template
import psycopg2
from datetime import datetime, timedelta
import redis
import hashlib

app = Flask(__name__)

# Database connection
def get_db():
    return psycopg2.connect(
        host='localhost',
        database='urlshortener',
        user='postgres',
        password='password'
    )

# Redis cache
cache = redis.Redis(host='localhost', port=6379, db=0)

# ID Generator
id_generator = SnowflakeIDGenerator(machine_id=1)

# Shorten URL
@app.route('/api/shorten', methods=['POST'])
def shorten_url():
    """
    POST /api/shorten
    Body: {
        "url": "https://example.com/very/long/url",
        "custom_code": "mylink" (optional),
        "expires_in_days": 30 (optional)
    }
    """
    data = request.json
    original_url = data.get('url')
    custom_code = data.get('custom_code')
    expires_in_days = data.get('expires_in_days')
    
    # Validate URL
    if not original_url or not is_valid_url(original_url):
        return jsonify({'error': 'Invalid URL'}), 400
    
    # Check if custom code available
    if custom_code:
        if not is_valid_custom_code(custom_code):
            return jsonify({'error': 'Invalid custom code'}), 400
        
        if code_exists(custom_code):
            return jsonify({'error': 'Custom code already taken'}), 409
        
        short_code = custom_code
        is_custom = True
    else:
        # Generate short code
        url_id = id_generator.generate()
        short_code = Base62.encode(url_id)
        is_custom = False
    
    # Calculate expiration
    expires_at = None
    if expires_in_days:
        expires_at = datetime.now() + timedelta(days=expires_in_days)
    
    # Save to database
    db = get_db()
    cursor = db.cursor()
    
    try:
        cursor.execute("""
            INSERT INTO urls (short_code, original_url, expires_at, is_custom)
            VALUES (%s, %s, %s, %s)
            RETURNING id
        """, (short_code, original_url, expires_at, is_custom))
        
        url_id = cursor.fetchone()[0]
        db.commit()
        
        # Cache the mapping
        cache_key = f"url:{short_code}"
        cache.setex(cache_key, 3600, original_url)  # 1 hour TTL
        
        short_url = f"http://short.ly/{short_code}"
        
        return jsonify({
            'short_url': short_url,
            'short_code': short_code,
            'original_url': original_url
        }), 201
        
    except Exception as e:
        db.rollback()
        return jsonify({'error': str(e)}), 500
    finally:
        cursor.close()
        db.close()

# Redirect
@app.route('/<short_code>')
def redirect_url(short_code):
    """Redirect short URL to original URL"""
    
    # Check cache first
    cache_key = f"url:{short_code}"
    cached_url = cache.get(cache_key)
    
    if cached_url:
        # Track analytics async
        track_analytics(short_code, request)
        return redirect(cached_url.decode('utf-8'))
    
    # Query database
    db = get_db()
    cursor = db.cursor()
    
    cursor.execute("""
        SELECT original_url, expires_at, is_active
        FROM urls
        WHERE short_code = %s
    """, (short_code,))
    
    result = cursor.fetchone()
    
    if not result:
        return render_template('404.html'), 404
    
    original_url, expires_at, is_active = result
    
    # Check if expired
    if expires_at and datetime.now() > expires_at:
        return render_template('expired.html'), 410
    
    # Check if active
    if not is_active:
        return render_template('inactive.html'), 410
    
    # Cache for next time
    cache.setex(cache_key, 3600, original_url)
    
    # Increment click count
    cursor.execute("""
        UPDATE urls
        SET click_count = click_count + 1
        WHERE short_code = %s
    """, (short_code,))
    db.commit()
    
    # Track analytics
    track_analytics(short_code, request)
    
    cursor.close()
    db.close()
    
    return redirect(original_url)

# Analytics
def track_analytics(short_code, request):
    """Track click analytics"""
    from threading import Thread
    
    def _track():
        try:
            db = get_db()
            cursor = db.cursor()
            
            # Get URL ID
            cursor.execute("SELECT id FROM urls WHERE short_code = %s", (short_code,))
            url_id = cursor.fetchone()[0]
            
            # Get geo location from IP (use external service)
            ip_address = request.remote_addr
            country, city = get_location(ip_address)
            
            # Insert analytics
            cursor.execute("""
                INSERT INTO url_analytics (
                    url_id, ip_address, user_agent, referer, country, city
                ) VALUES (%s, %s, %s, %s, %s, %s)
            """, (
                url_id,
                ip_address,
                request.headers.get('User-Agent'),
                request.headers.get('Referer'),
                country,
                city
            ))
            
            db.commit()
            cursor.close()
            db.close()
        except Exception as e:
            print(f"Analytics error: {e}")
    
    # Track asynchronously
    Thread(target=_track).start()

# Get Analytics
@app.route('/api/analytics/<short_code>')
def get_analytics(short_code):
    """
    GET /api/analytics/abc123
    """
    db = get_db()
    cursor = db.cursor()
    
    # Get URL info
    cursor.execute("""
        SELECT id, original_url, created_at, click_count
        FROM urls
        WHERE short_code = %s
    """, (short_code,))
    
    result = cursor.fetchone()
    if not result:
        return jsonify({'error': 'Not found'}), 404
    
    url_id, original_url, created_at, click_count = result
    
    # Get click timeline
    cursor.execute("""
        SELECT DATE(clicked_at) as date, COUNT(*) as clicks
        FROM url_analytics
        WHERE url_id = %s
        GROUP BY DATE(clicked_at)
        ORDER BY date DESC
        LIMIT 30
    """, (url_id,))
    
    timeline = [
        {'date': str(row[0]), 'clicks': row[1]}
        for row in cursor.fetchall()
    ]
    
    # Get top countries
    cursor.execute("""
        SELECT country, COUNT(*) as clicks
        FROM url_analytics
        WHERE url_id = %s AND country IS NOT NULL
        GROUP BY country
        ORDER BY clicks DESC
        LIMIT 10
    """, (url_id,))
    
    countries = [
        {'country': row[0], 'clicks': row[1]}
        for row in cursor.fetchall()
    ]
    
    cursor.close()
    db.close()
    
    return jsonify({
        'short_code': short_code,
        'original_url': original_url,
        'created_at': str(created_at),
        'total_clicks': click_count,
        'timeline': timeline,
        'top_countries': countries
    })

# Helper functions
def is_valid_url(url):
    """Validate URL format"""
    import re
    pattern = re.compile(
        r'^https?://'  # http:// or https://
        r'(?:(?:[A-Z0-9](?:[A-Z0-9-]{0,61}[A-Z0-9])?\.)+[A-Z]{2,6}\.?|'  # domain
        r'localhost|'  # localhost
        r'\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3})'  # IP
        r'(?::\d+)?'  # optional port
        r'(?:/?|[/?]\S+)$', re.IGNORECASE)
    return pattern.match(url) is not None

def is_valid_custom_code(code):
    """Validate custom code"""
    import re
    # Only alphanumeric, 3-20 characters
    return bool(re.match(r'^[a-zA-Z0-9]{3,20}$', code))

def code_exists(short_code):
    """Check if code already exists"""
    cached = cache.exists(f"url:{short_code}")
    if cached:
        return True
    
    db = get_db()
    cursor = db.cursor()
    cursor.execute("SELECT 1 FROM urls WHERE short_code = %s", (short_code,))
    exists = cursor.fetchone() is not None
    cursor.close()
    db.close()
    
    return exists

def get_location(ip_address):
    """Get location from IP address"""
    # Use service like ip-api.com
    import requests
    try:
        response = requests.get(f'http://ip-api.com/json/{ip_address}')
        data = response.json()
        return data.get('countryCode'), data.get('city')
    except:
        return None, None

if __name__ == '__main__':
    app.run(debug=True, port=5000)
```

## Bước 4: Rate Limiting

```python
# rate_limiter.py
from functools import wraps
from flask import request, jsonify
import redis
import hashlib

cache = redis.Redis(host='localhost', port=6379, db=0)

def rate_limit(max_requests=10, window=60):
    """
    Rate limit decorator
    max_requests: number of requests allowed
    window: time window in seconds
    """
    def decorator(f):
        @wraps(f)
        def wrapper(*args, **kwargs):
            # Get client identifier (IP or user ID)
            identifier = request.remote_addr
            
            # Create rate limit key
            key = f"rate_limit:{identifier}:{f.__name__}"
            
            # Get current count
            current = cache.get(key)
            
            if current and int(current) >= max_requests:
                return jsonify({
                    'error': 'Rate limit exceeded',
                    'retry_after': cache.ttl(key)
                }), 429
            
            # Increment counter
            pipe = cache.pipeline()
            pipe.incr(key)
            pipe.expire(key, window)
            pipe.execute()
            
            return f(*args, **kwargs)
        
        return wrapper
    return decorator

# Usage
@app.route('/api/shorten', methods=['POST'])
@rate_limit(max_requests=10, window=60)  # 10 requests per minute
def shorten_url():
    pass
```

## Bước 5: Testing

```python
# test_app.py
import unittest
from app import app
import json

class URLShortenerTest(unittest.TestCase):
    
    def setUp(self):
        self.app = app.test_client()
        self.app.testing = True
    
    def test_shorten_url(self):
        """Test URL shortening"""
        response = self.app.post('/api/shorten',
            data=json.dumps({
                'url': 'https://example.com/very/long/url'
            }),
            content_type='application/json'
        )
        
        self.assertEqual(response.status_code, 201)
        data = json.loads(response.data)
        self.assertIn('short_url', data)
        self.assertIn('short_code', data)
    
    def test_custom_code(self):
        """Test custom short code"""
        response = self.app.post('/api/shorten',
            data=json.dumps({
                'url': 'https://example.com',
                'custom_code': 'mylink'
            }),
            content_type='application/json'
        )
        
        self.assertEqual(response.status_code, 201)
        data = json.loads(response.data)
        self.assertEqual(data['short_code'], 'mylink')
    
    def test_redirect(self):
        """Test URL redirect"""
        # First create short URL
        response = self.app.post('/api/shorten',
            data=json.dumps({
                'url': 'https://example.com'
            }),
            content_type='application/json'
        )
        
        data = json.loads(response.data)
        short_code = data['short_code']
        
        # Test redirect
        response = self.app.get(f'/{short_code}')
        self.assertEqual(response.status_code, 302)
        self.assertEqual(response.location, 'https://example.com')
    
    def test_rate_limiting(self):
        """Test rate limiting"""
        # Make 11 requests (limit is 10)
        for i in range(11):
            response = self.app.post('/api/shorten',
                data=json.dumps({
                    'url': f'https://example.com/{i}'
                }),
                content_type='application/json'
            )
        
        # 11th request should be rate limited
        self.assertEqual(response.status_code, 429)

if __name__ == '__main__':
    unittest.main()
```

## Bước 6: Deployment

### Docker Setup

**Dockerfile**
```dockerfile
FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["gunicorn", "-w", "4", "-b", "0.0.0.0:5000", "app:app"]
```

**docker-compose.yml**
```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "5000:5000"
    environment:
      - DATABASE_URL=postgresql://postgres:password@db:5432/urlshortener
      - REDIS_URL=redis://redis:6379/0
    depends_on:
      - db
      - redis
  
  db:
    image: postgres:13
    environment:
      - POSTGRES_DB=urlshortener
      - POSTGRES_PASSWORD=password
    volumes:
      - postgres_data:/var/lib/postgresql/data
  
  redis:
    image: redis:6-alpine
    volumes:
      - redis_data:/data

volumes:
  postgres_data:
  redis_data:
```

### Run Application
```bash
# Start services
docker-compose up -d

# Create database tables
docker-compose exec app python create_tables.py

# View logs
docker-compose logs -f app

# Stop services
docker-compose down
```

## Bài tập mở rộng

### 1. Add Authentication
- User registration/login
- JWT tokens
- User dashboard với URLs của họ

### 2. Add QR Code Generation
```python
import qrcode
from io import BytesIO

@app.route('/api/qrcode/<short_code>')
def generate_qr(short_code):
    """Generate QR code for short URL"""
    short_url = f"http://short.ly/{short_code}"
    
    qr = qrcode.QRCode(version=1, box_size=10, border=5)
    qr.add_data(short_url)
    qr.make(fit=True)
    
    img = qr.make_image(fill_color="black", back_color="white")
    
    buffer = BytesIO()
    img.save(buffer, format='PNG')
    buffer.seek(0)
    
    return send_file(buffer, mimetype='image/png')
```

### 3. Add URL Preview
- Fetch title, description, image từ original URL
- Display trong analytics dashboard

### 4. Add Batch Processing
- Shorten multiple URLs cùng lúc
- Export/import URLs

## Checklist

- [ ] Database schema designed
- [ ] Base62 encoding implemented
- [ ] Core API working
- [ ] Caching implemented
- [ ] Rate limiting added
- [ ] Analytics tracking working
- [ ] Tests written
- [ ] Deployed với Docker

---

**Tiếp theo**: [02-build-chat-system.md](./02-build-chat-system.md)
