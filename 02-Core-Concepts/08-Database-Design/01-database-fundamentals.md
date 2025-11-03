# 🗄️ Database Design Fundamentals

## Giới thiệu

Database là thành phần quan trọng nhất trong hầu hết các hệ thống. Thiết kế database tốt ảnh hưởng trực tiếp đến performance, scalability và maintainability.

## Database Types Overview

```
┌─────────────────────────────────────────────────┐
│              DATABASES                          │
├─────────────────┬───────────────────────────────┤
│  RELATIONAL     │       NON-RELATIONAL         │
│  (SQL)          │       (NoSQL)                │
├─────────────────┼───────────────────────────────┤
│ • MySQL         │ • Document: MongoDB          │
│ • PostgreSQL    │ • Key-Value: Redis           │
│ • Oracle        │ • Column: Cassandra          │
│ • SQL Server    │ • Graph: Neo4j               │
└─────────────────┴───────────────────────────────┘
```

## SQL vs NoSQL

### SQL (Relational Databases)

#### Đặc điểm
- ✅ ACID transactions
- ✅ Schema-based (structured)
- ✅ Relations (JOIN)
- ✅ Strong consistency
- ❌ Harder to scale horizontally

#### Khi nào dùng?
- Cần ACID compliance
- Data có relationships phức tạp
- Schema ổn định
- Complex queries với JOINs

#### Ví dụ
```sql
-- Users table
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Posts table
CREATE TABLE posts (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    title VARCHAR(200) NOT NULL,
    content TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);

-- Query with JOIN
SELECT 
    u.username,
    p.title,
    p.created_at
FROM users u
JOIN posts p ON u.id = p.user_id
WHERE u.id = 123
ORDER BY p.created_at DESC
LIMIT 10;
```

### NoSQL (Non-Relational Databases)

#### Đặc điểm
- ✅ Flexible schema
- ✅ Horizontal scaling
- ✅ High throughput
- ✅ Eventually consistent
- ❌ Limited query capabilities

#### Types

**1. Document Stores (MongoDB)**
```javascript
// Store entire document
{
    "_id": "user_123",
    "username": "john_doe",
    "email": "john@example.com",
    "posts": [
        {
            "title": "My First Post",
            "content": "Hello World",
            "created_at": "2024-01-01"
        },
        {
            "title": "Second Post",
            "content": "More content",
            "created_at": "2024-01-02"
        }
    ],
    "profile": {
        "age": 25,
        "location": "San Francisco"
    }
}

// Query
db.users.findOne({
    "_id": "user_123"
})
```

**2. Key-Value Stores (Redis)**
```python
import redis

cache = redis.Redis()

# Simple key-value
cache.set('user:123:name', 'John Doe')
cache.set('user:123:email', 'john@example.com')

# Get
name = cache.get('user:123:name')

# Hash (better for objects)
cache.hset('user:123', mapping={
    'name': 'John Doe',
    'email': 'john@example.com',
    'age': 25
})

# Get all fields
user = cache.hgetall('user:123')
```

**3. Column-Family Stores (Cassandra)**
```sql
-- Create table
CREATE TABLE users (
    user_id UUID PRIMARY KEY,
    username TEXT,
    email TEXT,
    created_at TIMESTAMP
);

-- Insert
INSERT INTO users (user_id, username, email, created_at)
VALUES (uuid(), 'john_doe', 'john@example.com', toTimestamp(now()));

-- Query
SELECT * FROM users WHERE user_id = ?;
```

**4. Graph Databases (Neo4j)**
```cypher
// Create nodes
CREATE (u:User {name: 'John', age: 25})
CREATE (u2:User {name: 'Jane', age: 23})

// Create relationship
MATCH (u:User {name: 'John'})
MATCH (u2:User {name: 'Jane'})
CREATE (u)-[:FOLLOWS]->(u2)

// Query
MATCH (u:User {name: 'John'})-[:FOLLOWS]->(following)
RETURN following
```

## Database Design Principles

### 1. Normalization

**Mục đích**: Giảm redundancy và improve data integrity

#### Normal Forms

**1NF (First Normal Form)**
- Mỗi cell chứa atomic value
- Mỗi record unique

```sql
-- ❌ Not 1NF
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    phones VARCHAR(200)  -- '123-456, 789-012'
);

-- ✅ 1NF
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(100)
);

CREATE TABLE user_phones (
    user_id INT,
    phone VARCHAR(20),
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

**2NF (Second Normal Form)**
- Phải là 1NF
- Không có partial dependency

```sql
-- ❌ Not 2NF
CREATE TABLE orders (
    order_id INT,
    product_id INT,
    customer_name VARCHAR(100),  -- Depends only on order_id
    product_name VARCHAR(100),   -- Depends only on product_id
    quantity INT,
    PRIMARY KEY (order_id, product_id)
);

-- ✅ 2NF
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_name VARCHAR(100)
);

CREATE TABLE products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100)
);

CREATE TABLE order_items (
    order_id INT,
    product_id INT,
    quantity INT,
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);
```

**3NF (Third Normal Form)**
- Phải là 2NF
- Không có transitive dependency

```sql
-- ❌ Not 3NF
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100),
    dept_id INT,
    dept_name VARCHAR(100)  -- Depends on dept_id (transitive)
);

-- ✅ 3NF
CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(100),
    dept_id INT,
    FOREIGN KEY (dept_id) REFERENCES departments(dept_id)
);

CREATE TABLE departments (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(100)
);
```

### 2. Denormalization

**Mục đích**: Improve read performance

**Khi nào denormalize?**
- Read >> Write
- Query performance critical
- Complex JOINs too slow

```sql
-- Normalized (nhiều JOINs)
SELECT 
    o.order_id,
    u.username,
    u.email,
    p.product_name,
    p.price,
    oi.quantity
FROM orders o
JOIN users u ON o.user_id = u.id
JOIN order_items oi ON o.order_id = oi.order_id
JOIN products p ON oi.product_id = p.id;

-- Denormalized (một query)
CREATE TABLE order_details (
    order_id INT PRIMARY KEY,
    user_id INT,
    username VARCHAR(100),      -- Denormalized
    user_email VARCHAR(100),    -- Denormalized
    product_id INT,
    product_name VARCHAR(100),  -- Denormalized
    product_price DECIMAL(10,2),-- Denormalized
    quantity INT,
    created_at TIMESTAMP
);

SELECT * FROM order_details WHERE order_id = 123;
```

## Indexing

### Tại sao cần Indexing?

```sql
-- Without index: Full table scan (slow)
SELECT * FROM users WHERE email = 'john@example.com';
-- Scan 1,000,000 rows

-- With index: Index lookup (fast)
CREATE INDEX idx_email ON users(email);
-- Lookup ~log(n) operations
```

### Types of Indexes

#### 1. B-Tree Index (Default)
```sql
-- Single column
CREATE INDEX idx_username ON users(username);

-- Composite index
CREATE INDEX idx_name_email ON users(last_name, first_name, email);

-- Good for:
-- - Equality searches (=)
-- - Range searches (<, >, BETWEEN)
-- - ORDER BY
-- - Prefix searches (LIKE 'abc%')
```

#### 2. Hash Index
```sql
-- MySQL
CREATE INDEX idx_hash ON users(email) USING HASH;

-- Good for:
-- - Exact match (=)
-- - Very fast lookup

-- Not good for:
-- - Range queries
-- - ORDER BY
-- - LIKE searches
```

#### 3. Full-Text Index
```sql
-- Create full-text index
CREATE FULLTEXT INDEX idx_content ON posts(title, content);

-- Search
SELECT * FROM posts 
WHERE MATCH(title, content) AGAINST('mysql database');

-- With relevance score
SELECT *, MATCH(title, content) AGAINST('mysql database') as score
FROM posts 
WHERE MATCH(title, content) AGAINST('mysql database')
ORDER BY score DESC;
```

#### 4. Covering Index
```sql
-- Query
SELECT user_id, username, email FROM users WHERE age > 25;

-- Covering index (includes all columns in query)
CREATE INDEX idx_age_covering ON users(age, user_id, username, email);

-- Database doesn't need to access table rows
-- All data is in the index!
```

### Index Best Practices

#### 1. Index Selective Columns
```sql
-- ✅ Good: High cardinality
CREATE INDEX idx_email ON users(email);  -- All unique

-- ❌ Bad: Low cardinality
CREATE INDEX idx_gender ON users(gender);  -- Only 2-3 values
```

#### 2. Index Order Matters
```sql
-- Composite index
CREATE INDEX idx_composite ON users(last_name, first_name, age);

-- ✅ Can use index
SELECT * FROM users WHERE last_name = 'Smith';
SELECT * FROM users WHERE last_name = 'Smith' AND first_name = 'John';
SELECT * FROM users WHERE last_name = 'Smith' AND first_name = 'John' AND age = 25;

-- ❌ Cannot use index efficiently
SELECT * FROM users WHERE first_name = 'John';
SELECT * FROM users WHERE age = 25;
```

#### 3. Too Many Indexes = Problem
```sql
-- Each index:
-- - Slows down INSERT/UPDATE/DELETE
-- - Takes storage space
-- - Needs maintenance

-- ✅ Good: 3-5 indexes per table
-- ❌ Bad: 20+ indexes per table
```

### Analyze Index Usage
```sql
-- Check index usage
EXPLAIN SELECT * FROM users WHERE email = 'john@example.com';

-- Output
+----+-------------+-------+------+---------------+-----------+
| id | select_type | table | type | possible_keys | key       |
+----+-------------+-------+------+---------------+-----------+
|  1 | SIMPLE      | users | ref  | idx_email     | idx_email |
+----+-------------+-------+------+---------------+-----------+

-- Type meanings:
-- ALL: Full table scan (BAD!)
-- index: Full index scan
-- range: Index range scan
-- ref: Index lookup (GOOD)
-- eq_ref: Unique index lookup (BEST)
```

## Sharding (Horizontal Partitioning)

### Tại sao Sharding?

```
Single Database (10TB)
        ↓
    Too slow!
        ↓
Shard into 10 databases (1TB each)
        ↓
    10x faster!
```

### Sharding Strategies

#### 1. Hash-Based Sharding
```python
def get_shard(user_id, num_shards=4):
    return user_id % num_shards

# Examples
get_shard(1)   # Shard 1
get_shard(5)   # Shard 1
get_shard(2)   # Shard 2
get_shard(10)  # Shard 2

# Distributes evenly
```

**Ưu điểm**: Even distribution
**Nhược điểm**: Hard to add/remove shards

#### 2. Range-Based Sharding
```python
def get_shard(user_id):
    if user_id < 1000000:
        return 'shard_1'
    elif user_id < 2000000:
        return 'shard_2'
    elif user_id < 3000000:
        return 'shard_3'
    else:
        return 'shard_4'
```

**Ưu điểm**: Easy to add shards
**Nhược điểm**: Uneven distribution (hot spots)

#### 3. Geographic Sharding
```python
def get_shard(user_location):
    shards = {
        'US': 'shard_us',
        'EU': 'shard_eu',
        'ASIA': 'shard_asia'
    }
    return shards.get(user_location, 'shard_us')
```

**Ưu điểm**: Low latency (data close to users)
**Nhược điểm**: Uneven distribution

#### 4. Consistent Hashing
```python
import hashlib

class ConsistentHashing:
    def __init__(self, nodes, virtual_nodes=150):
        self.nodes = nodes
        self.virtual_nodes = virtual_nodes
        self.ring = {}
        
        # Add nodes to ring
        for node in nodes:
            for i in range(virtual_nodes):
                key = self._hash(f"{node}:{i}")
                self.ring[key] = node
        
        # Sort ring
        self.sorted_keys = sorted(self.ring.keys())
    
    def _hash(self, key):
        return int(hashlib.md5(key.encode()).hexdigest(), 16)
    
    def get_node(self, key):
        hash_val = self._hash(str(key))
        
        # Find first node >= hash_val
        for ring_key in self.sorted_keys:
            if ring_key >= hash_val:
                return self.ring[ring_key]
        
        # Wrap around to first node
        return self.ring[self.sorted_keys[0]]

# Usage
ch = ConsistentHashing(['shard_1', 'shard_2', 'shard_3'])
print(ch.get_node('user_123'))  # shard_2
print(ch.get_node('user_456'))  # shard_1

# Add new shard
ch = ConsistentHashing(['shard_1', 'shard_2', 'shard_3', 'shard_4'])
# Only ~25% of data needs to move!
```

### Sharding Implementation

```python
import mysql.connector

class ShardedDatabase:
    def __init__(self, shard_configs):
        self.shards = {}
        for shard_id, config in shard_configs.items():
            self.shards[shard_id] = mysql.connector.connect(**config)
    
    def get_shard(self, user_id):
        shard_id = user_id % len(self.shards)
        return self.shards[shard_id]
    
    def get_user(self, user_id):
        shard = self.get_shard(user_id)
        cursor = shard.cursor(dictionary=True)
        cursor.execute("SELECT * FROM users WHERE id = %s", (user_id,))
        return cursor.fetchone()
    
    def create_user(self, user_id, username, email):
        shard = self.get_shard(user_id)
        cursor = shard.cursor()
        cursor.execute(
            "INSERT INTO users (id, username, email) VALUES (%s, %s, %s)",
            (user_id, username, email)
        )
        shard.commit()

# Configuration
shard_configs = {
    0: {'host': 'shard0.db', 'user': 'root', 'password': 'pass', 'database': 'app'},
    1: {'host': 'shard1.db', 'user': 'root', 'password': 'pass', 'database': 'app'},
    2: {'host': 'shard2.db', 'user': 'root', 'password': 'pass', 'database': 'app'},
    3: {'host': 'shard3.db', 'user': 'root', 'password': 'pass', 'database': 'app'}
}

db = ShardedDatabase(shard_configs)
user = db.get_user(12345)
```

## Replication

### Master-Slave Replication

```
┌────────┐
│ Master │ (Write)
└───┬────┘
    │ Replicate
    ├─────────┬─────────┐
    ↓         ↓         ↓
┌───────┐ ┌───────┐ ┌───────┐
│Slave 1│ │Slave 2│ │Slave 3│ (Read)
└───────┘ └───────┘ └───────┘
```

#### Configuration (MySQL)

**Master Config**
```ini
# my.cnf
[mysqld]
server-id = 1
log_bin = /var/log/mysql/mysql-bin.log
binlog_do_db = myapp
```

**Slave Config**
```ini
# my.cnf
[mysqld]
server-id = 2
relay_log = /var/log/mysql/mysql-relay-bin
log_bin = /var/log/mysql/mysql-bin.log
```

**Setup Replication**
```sql
-- On Master
CREATE USER 'replicator'@'%' IDENTIFIED BY 'password';
GRANT REPLICATION SLAVE ON *.* TO 'replicator'@'%';
SHOW MASTER STATUS;

-- On Slave
CHANGE MASTER TO
    MASTER_HOST='master.db',
    MASTER_USER='replicator',
    MASTER_PASSWORD='password',
    MASTER_LOG_FILE='mysql-bin.000001',
    MASTER_LOG_POS=107;

START SLAVE;
SHOW SLAVE STATUS\G
```

### Master-Master Replication

```
┌────────┐ ←──Replicate──→ ┌────────┐
│Master 1│                  │Master 2│
└────────┘                  └────────┘
   ↓                           ↓
  Write                      Write
```

**Use case**: High availability, geographic distribution

## Connection Pooling

```python
from sqlalchemy import create_engine
from sqlalchemy.pool import QueuePool

# Create connection pool
engine = create_engine(
    'mysql://user:pass@localhost/db',
    poolclass=QueuePool,
    pool_size=10,          # Normal connections
    max_overflow=20,       # Extra connections when needed
    pool_timeout=30,       # Wait timeout
    pool_recycle=3600,     # Recycle connections after 1 hour
    pool_pre_ping=True     # Check connection before use
)

# Use connection from pool
with engine.connect() as conn:
    result = conn.execute("SELECT * FROM users")
    # Connection automatically returned to pool
```

## Bài tập thực hành

### Bài 1: Design E-commerce Database
Thiết kế database cho e-commerce với:
- Users, Products, Orders, Reviews
- Relationships đúng
- Indexes appropriate

### Bài 2: Optimize Query
Tối ưu query sau:
```sql
SELECT * FROM orders o
JOIN users u ON o.user_id = u.id
JOIN products p ON o.product_id = p.id
WHERE o.created_at > '2024-01-01'
AND p.category = 'Electronics'
ORDER BY o.created_at DESC
LIMIT 100;
```

### Bài 3: Implement Sharding
Implement sharding logic cho:
- 1 billion users
- 4 shards
- Hash-based sharding

## Checklist

- [ ] Hiểu SQL vs NoSQL
- [ ] Biết normalization forms
- [ ] Understand indexing strategies
- [ ] Implement sharding
- [ ] Configure replication
- [ ] Hoàn thành 3 bài tập

---

**Tiếp theo**: [09-Database-Types](../09-Database-Types/01-sql-databases.md)
