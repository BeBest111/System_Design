# 📊 CAP Theorem (Định lý CAP)

## Giới thiệu

**CAP Theorem** (còn gọi là Brewer's Theorem) phát biểu rằng: Một distributed database system không thể đồng thời đạt được cả 3 thuộc tính sau:

- **C**onsistency (Nhất quán)
- **A**vailability (Khả dụng)  
- **P**artition Tolerance (Chịu lỗi phân vùng)

Bạn chỉ có thể chọn **2 trong 3**.

## Ba thuộc tính

### 1. Consistency (Nhất quán)

**Định nghĩa**: Mọi read operation đều nhận được dữ liệu mới nhất hoặc error.

```
┌─────────┐                ┌─────────┐
│ Client A│─── Write X=5 ──→│ Node 1  │
└─────────┘                └────┬────┘
                                │ Replicate
                                ↓
┌─────────┐                ┌─────────┐
│ Client B│─── Read X   ───→│ Node 2  │
└─────────┘                └─────────┘
              Returns X=5 (latest value)
```

#### Ví dụ Consistent System
```python
# Bank account balance
class BankAccount:
    def __init__(self):
        self.balance = 1000
    
    def withdraw(self, amount):
        # ACID transaction
        if self.balance >= amount:
            self.balance -= amount
            return True
        return False
    
    def get_balance(self):
        # Always returns latest balance
        return self.balance

# Client A withdraws $100
account.withdraw(100)  # balance = 900

# Client B immediately checks balance
print(account.get_balance())  # Always returns 900 (consistent)
```

#### Trade-off
- ✅ Data accuracy
- ❌ May need to wait for sync
- ❌ Lower availability during network issues

### 2. Availability (Khả dụng)

**Định nghĩa**: Mọi request đều nhận được response (không guarantee là latest data).

```
┌─────────┐                ┌─────────┐
│ Client  │─── Request ────→│ Node 1  │ (Working)
└─────────┘                └─────────┘
            ← Response (OK) ─┘

┌─────────┐                ┌─────────┐
│ Client  │─── Request ────→│ Node 2  │ (Down)
└─────────┘                └────┬────┘
                                X
            Failover to Node 3
                                ↓
                           ┌─────────┐
                           │ Node 3  │ (Working)
                           └─────────┘
            ← Response (OK) ─┘
```

#### Ví dụ Available System
```python
class AvailableCache:
    def __init__(self):
        # Multiple cache nodes
        self.nodes = [
            CacheNode('node1'),
            CacheNode('node2'),
            CacheNode('node3')
        ]
    
    def get(self, key):
        # Try all nodes until one succeeds
        for node in self.nodes:
            try:
                value = node.get(key)
                if value:
                    return value  # Return even if stale
            except:
                continue  # Try next node
        
        # Always return something (even if stale or default)
        return self.get_default_value(key)

# System always responds, even if data might be stale
cache = AvailableCache()
value = cache.get('user:123')  # Always gets response
```

#### Trade-off
- ✅ Fast response
- ✅ No downtime
- ❌ Might return stale data

### 3. Partition Tolerance (Chịu lỗi phân vùng)

**Định nghĩa**: Hệ thống tiếp tục hoạt động khi có network partition (nodes không communicate được).

```
Network Partition:
┌─────────┐     ┌─────────┐
│ Node 1  │  X  │ Node 2  │
│ Node 3  │     │ Node 4  │
└─────────┘     └─────────┘
 Group A         Group B
(Can't talk to each other)

System continues to work in both groups
```

#### Ví dụ
```python
class PartitionTolerantSystem:
    def __init__(self):
        self.east_coast = Database('east')
        self.west_coast = Database('west')
    
    def write(self, key, value, region):
        # Write to local region
        if region == 'east':
            self.east_coast.write(key, value)
            
            # Try to replicate to west (may fail)
            try:
                self.west_coast.write(key, value)
            except NetworkError:
                # Queue for later sync
                self.queue_for_sync(key, value, 'west')
        
        return True  # Success even if replication fails

    def read(self, key, region):
        # Read from local region (works even during partition)
        if region == 'east':
            return self.east_coast.read(key)
        else:
            return self.west_coast.read(key)
```

## CAP Theorem Combinations

### CP (Consistency + Partition Tolerance)

**Hy sinh Availability để đảm bảo Consistency**

```
Network partition occurs:
┌─────────┐     X     ┌─────────┐
│ Node A  │           │ Node B  │
└─────────┘           └─────────┘

Read from Node B:
- Node B cannot contact Node A
- Node B returns ERROR (sacrifices availability)
- Ensures no stale data returned
```

#### Ví dụ: MongoDB (default), HBase, Redis Cluster

```python
# MongoDB example
from pymongo import MongoClient

client = MongoClient('mongodb://localhost:27017/')
db = client['mydb']

# Write with write concern = "majority"
db.users.insert_one(
    {'name': 'John'},
    write_concern={'w': 'majority'}  # Wait for majority nodes
)

# If majority can't be reached → Write fails (Consistency > Availability)

# Read with read concern = "majority"
user = db.users.find_one(
    {'name': 'John'},
    read_concern={'level': 'majority'}  # Only read if data on majority
)

# If can't reach majority → Read fails (Consistency > Availability)
```

#### Use Cases
- Financial systems (banking)
- Inventory management
- Systems requiring strong consistency

### AP (Availability + Partition Tolerance)

**Hy sinh Consistency để đảm bảo Availability**

```
Network partition occurs:
┌─────────┐     X     ┌─────────┐
│ Node A  │           │ Node B  │
│ X = 5   │           │ X = 3   │
└─────────┘           └─────────┘

Read from Node B:
- Node B returns X = 3 (stale data)
- But system remains available
- Eventually consistent after partition heals
```

#### Ví dụ: Cassandra, DynamoDB, Riak

```python
# Cassandra example
from cassandra.cluster import Cluster

cluster = Cluster(['node1', 'node2', 'node3'])
session = cluster.connect('mykeyspace')

# Write with consistency = ONE
session.execute(
    "INSERT INTO users (id, name) VALUES (1, 'John')",
    consistency_level='ONE'  # Write to any one node
)
# Returns immediately, replicates async

# Read with consistency = ONE
rows = session.execute(
    "SELECT * FROM users WHERE id = 1",
    consistency_level='ONE'  # Read from any one node
)
# Always available, might return stale data
```

#### Use Cases
- Social media feeds
- Shopping carts
- Systems where availability > consistency

### CA (Consistency + Availability)

**Cannot tolerate network partitions**

```
Single datacenter, no network partition:
┌────────────────────────────┐
│  ┌──────┐  ┌──────┐       │
│  │Node 1│──│Node 2│       │
│  └──────┘  └──────┘       │
│     │         │            │
│  ┌──────┐  ┌──────┐       │
│  │Node 3│──│Node 4│       │
│  └──────┘  └──────┘       │
└────────────────────────────┘
    Single Datacenter
    (No partition possible)
```

#### Ví dụ: Traditional RDBMS (single node), PostgreSQL (single), MySQL (single)

```python
# PostgreSQL example
import psycopg2

conn = psycopg2.connect("dbname=test user=postgres")
cur = conn.cursor()

# ACID transaction (Consistent + Available)
cur.execute("BEGIN")
cur.execute("UPDATE accounts SET balance = balance - 100 WHERE id = 1")
cur.execute("UPDATE accounts SET balance = balance + 100 WHERE id = 2")
cur.execute("COMMIT")

# Strong consistency + High availability
# But NO partition tolerance (single node)
```

#### Limitation
- Not suitable for distributed systems
- Single point of failure
- Cannot scale geographically

## Real-World Examples

### Example 1: E-commerce Shopping Cart

#### Scenario
```
User adds item to cart
      ↓
Network partition occurs
      ↓
East Coast: Cart has Item A
West Coast: Cart has Item B
      ↓
Which is correct?
```

#### AP Solution (Cassandra)
```python
# Allow both writes (AP)
east_cart = ['Item A']
west_cart = ['Item B']

# After partition heals, merge
final_cart = merge_carts(east_cart, west_cart)
# Result: ['Item A', 'Item B']

# User might see temporary inconsistency
# But cart is always available
```

#### CP Solution (MongoDB)
```python
# Only allow writes to primary
# Secondary nodes reject writes during partition

# Pros: Consistent cart
# Cons: Cart might be unavailable during partition
```

### Example 2: Social Media Post

#### AP Approach (Facebook, Twitter)
```python
# User posts status
def post_status(user_id, status):
    # Write to any available node
    local_node.write(user_id, status)
    
    # Async replicate to other nodes
    async_replicate(status, other_nodes)
    
    # Return success immediately
    return {'status': 'posted'}

# Followers might see post at different times
# But posting is always available
```

#### CP Approach (Alternative)
```python
def post_status(user_id, status):
    # Write to quorum of nodes
    if write_to_quorum(user_id, status):
        return {'status': 'posted'}
    else:
        # Failed to reach quorum
        return {'error': 'Service unavailable'}, 503

# Consistent view for all users
# But posting might fail during network issues
```

## PACELC Theorem (Extension of CAP)

**PACELC**: Else clause cho CAP

```
IF Partition:
    Choose Availability or Consistency
ELSE (no partition):
    Choose Latency or Consistency
```

### Examples

**PA/EL**: Cassandra, DynamoDB
- Partition: Choose Availability
- Else: Choose Latency (lower latency, eventual consistency)

**PC/EC**: MongoDB, HBase
- Partition: Choose Consistency
- Else: Choose Consistency (higher latency, strong consistency)

**PA/EC**: Kafka
- Partition: Choose Availability (can write to any broker)
- Else: Choose Consistency (replication)

## Quorum Reads/Writes

**Compromise between CP and AP**

```
N = Total nodes (e.g., 5)
W = Write quorum (e.g., 3)
R = Read quorum (e.g., 3)

If W + R > N:
    Strong consistency guaranteed
    
Example:
N=5, W=3, R=3
W + R = 6 > 5 ✓
At least one node is in both write and read quorum
```

### Implementation
```python
class QuorumSystem:
    def __init__(self, nodes, write_quorum, read_quorum):
        self.nodes = nodes  # List of 5 nodes
        self.W = write_quorum  # 3
        self.R = read_quorum   # 3
    
    def write(self, key, value):
        """Write to W nodes"""
        success_count = 0
        
        for node in self.nodes:
            try:
                node.write(key, value)
                success_count += 1
                
                if success_count >= self.W:
                    return True  # Quorum reached
            except:
                continue
        
        return False  # Failed to reach quorum
    
    def read(self, key):
        """Read from R nodes, return latest"""
        responses = []
        
        for node in self.nodes:
            try:
                value, timestamp = node.read(key)
                responses.append((value, timestamp))
                
                if len(responses) >= self.R:
                    break  # Quorum reached
            except:
                continue
        
        if len(responses) < self.R:
            raise Exception("Failed to reach read quorum")
        
        # Return value with latest timestamp
        return max(responses, key=lambda x: x[1])[0]
```

## Choosing the Right System

### Choose CP when:
- ✅ Data accuracy is critical
- ✅ Can tolerate temporary unavailability
- ✅ Examples: Banking, Inventory, Booking systems

### Choose AP when:
- ✅ Availability is critical
- ✅ Can tolerate temporary inconsistency
- ✅ Examples: Social media, Caching, Session storage

### Choose CA when:
- ✅ No distributed system needed
- ✅ Single datacenter sufficient
- ✅ Examples: Small applications, Internal tools

## Bài tập thực hành

### Bài 1: Phân tích hệ thống
Phân tích các hệ thống sau nên chọn CP hay AP:
1. Banking transfer system
2. Facebook news feed
3. Uber ride matching
4. E-commerce inventory
5. Twitter timeline

### Bài 2: Implement Quorum
Implement quorum-based system với:
- N = 5 nodes
- W = 3 (write quorum)
- R = 3 (read quorum)
- Handle node failures

### Bài 3: Trade-off Analysis
So sánh:
- MongoDB (CP) vs Cassandra (AP)
- For e-commerce product catalog
- Which would you choose and why?

## Checklist

- [ ] Hiểu 3 thuộc tính của CAP
- [ ] Phân biệt CP vs AP vs CA
- [ ] Biết khi nào dùng system nào
- [ ] Hiểu quorum reads/writes
- [ ] Biết PACELC theorem
- [ ] Hoàn thành 3 bài tập

---

**Tiếp theo**: [15-Consistency-Patterns](../15-Consistency-Patterns/01-consistency-models.md)
