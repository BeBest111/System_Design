# 🏗️ Microservices Architecture

## Giới thiệu

**Microservices** là kiến trúc phân tán, chia application thành nhiều services nhỏ, độc lập, communicate qua network.

## Monolithic vs Microservices

### Monolithic Architecture

```
┌─────────────────────────────────────┐
│         Single Application          │
│                                     │
│  ┌───────┐  ┌──────┐  ┌─────────┐ │
│  │  UI   │  │Logic │  │Database │ │
│  └───────┘  └──────┘  └─────────┘ │
│                                     │
│  All in one deployment unit         │
└─────────────────────────────────────┘
```

#### Ưu điểm ✅
- Simple to develop
- Easy to test
- Easy to deploy (một package)
- Simple scaling (replicate toàn bộ app)

#### Nhược điểm ❌
- Hard to scale specific features
- Technology stack lock-in
- Long deployment cycles
- Risk của bug ảnh hưởng toàn bộ hệ thống

### Microservices Architecture

```
┌──────────┐  ┌──────────┐  ┌──────────┐
│  User    │  │ Product  │  │ Order    │
│ Service  │  │ Service  │  │ Service  │
└────┬─────┘  └────┬─────┘  └────┬─────┘
     │ DB          │ DB          │ DB
     
┌──────────┐  ┌──────────┐  ┌──────────┐
│ Payment  │  │ Shipping │  │ Notif    │
│ Service  │  │ Service  │  │ Service  │
└────┬─────┘  └────┬─────┘  └────┬─────┘
     │ DB          │ DB          │ DB
```

#### Ưu điểm ✅
- Independent deployment
- Technology flexibility
- Easier to scale specific services
- Team autonomy
- Fault isolation

#### Nhược điểm ❌
- Distributed system complexity
- Network latency
- Data consistency challenges
- Testing complexity
- Operational overhead

## Microservices Design Patterns

### 1. API Gateway Pattern

**Single entry point cho clients**

```
┌─────────┐
│ Clients │
└────┬────┘
     │
     ↓
┌─────────────┐
│ API Gateway │ ← Authentication, Rate Limiting, Routing
└──────┬──────┘
       │
   ┌───┴───┬───────┬───────┐
   ↓       ↓       ↓       ↓
[User]  [Product] [Order] [Payment]
Service  Service  Service  Service
```

#### Implementation (Python Flask)

```python
from flask import Flask, request, jsonify
import requests

app = Flask(__name__)

# Service URLs
SERVICES = {
    'user': 'http://user-service:8001',
    'product': 'http://product-service:8002',
    'order': 'http://order-service:8003'
}

def verify_token(token):
    """Verify JWT token"""
    try:
        # Verify logic here
        return True
    except:
        return False

@app.before_request
def authenticate():
    """Global authentication"""
    token = request.headers.get('Authorization')
    if not token or not verify_token(token):
        return jsonify({'error': 'Unauthorized'}), 401

@app.route('/api/users/<path:path>', methods=['GET', 'POST', 'PUT', 'DELETE'])
def user_service(path):
    """Route to user service"""
    url = f"{SERVICES['user']}/{path}"
    resp = requests.request(
        method=request.method,
        url=url,
        json=request.get_json(),
        headers={'X-User-ID': request.user_id}
    )
    return resp.json(), resp.status_code

@app.route('/api/products/<path:path>', methods=['GET', 'POST', 'PUT', 'DELETE'])
def product_service(path):
    """Route to product service"""
    url = f"{SERVICES['product']}/{path}"
    resp = requests.request(
        method=request.method,
        url=url,
        json=request.get_json()
    )
    return resp.json(), resp.status_code

@app.route('/api/orders/<path:path>', methods=['GET', 'POST', 'PUT', 'DELETE'])
def order_service(path):
    """Route to order service"""
    url = f"{SERVICES['order']}/{path}"
    resp = requests.request(
        method=request.method,
        url=url,
        json=request.get_json()
    )
    return resp.json(), resp.status_code

if __name__ == '__main__':
    app.run(port=8000)
```

### 2. Service Discovery Pattern

**Services tự động register và discover nhau**

```
┌─────────────────┐
│Service Registry │ ← Consul, Eureka, etcd
└────────┬────────┘
         │
    ┌────┴────┬─────────┐
    ↓         ↓         ↓
 Service A Service B Service C
 (Register) (Register) (Register)
 
 Service A discovers Service B address
```

#### Using Consul

**Service Registration**
```python
import consul
import socket

# Connect to Consul
c = consul.Consul()

# Register service
service_name = 'user-service'
service_port = 8001
service_id = f"{service_name}-{socket.gethostname()}"

c.agent.service.register(
    name=service_name,
    service_id=service_id,
    address=socket.gethostname(),
    port=service_port,
    check=consul.Check.http(
        f"http://{socket.gethostname()}:{service_port}/health",
        interval="10s"
    )
)

print(f"Registered {service_id}")
```

**Service Discovery**
```python
import consul
import requests

c = consul.Consul()

def get_service_url(service_name):
    """Discover service URL"""
    # Get healthy instances
    index, services = c.health.service(service_name, passing=True)
    
    if not services:
        raise Exception(f"No healthy instances of {service_name}")
    
    # Pick random instance (or use load balancing)
    service = services[0]['Service']
    return f"http://{service['Address']}:{service['Port']}"

# Usage
user_service_url = get_service_url('user-service')
response = requests.get(f"{user_service_url}/users/123")
```

### 3. Circuit Breaker Pattern

**Prevent cascading failures**

```
Normal:  [Service A] ──→ [Service B] (Working)

Failure: [Service A] ──X [Service B] (Down)
         │
         └──→ Circuit Breaker Opens
              (Stop sending requests)
              
Recovery:[Service A] ──→ [Service B] (Testing)
              Circuit Breaker Half-Open
```

#### Implementation

```python
from datetime import datetime, timedelta
from enum import Enum

class CircuitState(Enum):
    CLOSED = "closed"      # Normal operation
    OPEN = "open"          # Failing, block requests
    HALF_OPEN = "half_open" # Testing recovery

class CircuitBreaker:
    def __init__(self, 
                 failure_threshold=5,
                 timeout=60,
                 success_threshold=2):
        self.failure_threshold = failure_threshold
        self.timeout = timeout
        self.success_threshold = success_threshold
        
        self.failure_count = 0
        self.success_count = 0
        self.last_failure_time = None
        self.state = CircuitState.CLOSED
    
    def call(self, func, *args, **kwargs):
        """Execute function with circuit breaker"""
        
        if self.state == CircuitState.OPEN:
            # Check if timeout expired
            if self._should_attempt_reset():
                self.state = CircuitState.HALF_OPEN
                self.success_count = 0
            else:
                raise Exception("Circuit breaker is OPEN")
        
        try:
            result = func(*args, **kwargs)
            self._on_success()
            return result
        except Exception as e:
            self._on_failure()
            raise e
    
    def _on_success(self):
        """Handle successful call"""
        self.failure_count = 0
        
        if self.state == CircuitState.HALF_OPEN:
            self.success_count += 1
            if self.success_count >= self.success_threshold:
                self.state = CircuitState.CLOSED
                print("Circuit breaker CLOSED")
    
    def _on_failure(self):
        """Handle failed call"""
        self.failure_count += 1
        self.last_failure_time = datetime.now()
        
        if self.failure_count >= self.failure_threshold:
            self.state = CircuitState.OPEN
            print(f"Circuit breaker OPEN (failures: {self.failure_count})")
    
    def _should_attempt_reset(self):
        """Check if should try to reset"""
        return (self.last_failure_time and 
                datetime.now() - self.last_failure_time > timedelta(seconds=self.timeout))

# Usage
import requests

circuit_breaker = CircuitBreaker(failure_threshold=3, timeout=30)

def call_external_service(user_id):
    response = requests.get(f'http://api.example.com/users/{user_id}', timeout=2)
    response.raise_for_status()
    return response.json()

# Protected call
try:
    user = circuit_breaker.call(call_external_service, 123)
    print(user)
except Exception as e:
    print(f"Service unavailable: {e}")
    # Return fallback data
    user = {'id': 123, 'name': 'Unknown'}
```

### 4. Saga Pattern

**Distributed transactions across microservices**

#### Choreography-Based Saga

```
Order Service    Payment Service   Inventory Service
     │                  │                  │
     ├─Create Order     │                  │
     ├─Publish Event───→│                  │
     │                  ├─Process Payment  │
     │                  ├─Publish Event───→│
     │                  │                  ├─Reserve Items
     │                  │                  ├─Success!
```

**Implementation**

```python
import json
import pika

class SagaOrchestrator:
    def __init__(self):
        # RabbitMQ connection
        self.connection = pika.BlockingConnection(
            pika.ConnectionParameters('localhost')
        )
        self.channel = self.connection.channel()
        
        # Declare exchanges
        self.channel.exchange_declare(exchange='orders', exchange_type='topic')
        self.channel.exchange_declare(exchange='payments', exchange_type='topic')
        self.channel.exchange_declare(exchange='inventory', exchange_type='topic')
    
    def create_order(self, order_data):
        """Step 1: Create order"""
        order_id = self._save_order(order_data)
        
        # Publish event
        self.channel.basic_publish(
            exchange='orders',
            routing_key='order.created',
            body=json.dumps({
                'order_id': order_id,
                'user_id': order_data['user_id'],
                'amount': order_data['amount'],
                'items': order_data['items']
            })
        )
        
        return order_id
    
    def _save_order(self, order_data):
        # Save to database
        return 'order_123'

class PaymentService:
    def __init__(self):
        self.connection = pika.BlockingConnection(
            pika.ConnectionParameters('localhost')
        )
        self.channel = self.connection.channel()
        
        # Subscribe to order events
        self.channel.queue_declare(queue='payment_queue')
        self.channel.queue_bind(
            exchange='orders',
            queue='payment_queue',
            routing_key='order.created'
        )
    
    def start(self):
        """Listen for order events"""
        self.channel.basic_consume(
            queue='payment_queue',
            on_message_callback=self.process_payment,
            auto_ack=False
        )
        
        print('Payment Service listening...')
        self.channel.start_consuming()
    
    def process_payment(self, ch, method, properties, body):
        """Process payment"""
        order = json.loads(body)
        
        try:
            # Process payment
            payment_id = self._charge_card(order['user_id'], order['amount'])
            
            # Publish success event
            self.channel.basic_publish(
                exchange='payments',
                routing_key='payment.success',
                body=json.dumps({
                    'order_id': order['order_id'],
                    'payment_id': payment_id,
                    'items': order['items']
                })
            )
            
            ch.basic_ack(delivery_tag=method.delivery_tag)
        except Exception as e:
            # Publish failure event (trigger compensation)
            self.channel.basic_publish(
                exchange='payments',
                routing_key='payment.failed',
                body=json.dumps({
                    'order_id': order['order_id'],
                    'error': str(e)
                })
            )
            
            ch.basic_nack(delivery_tag=method.delivery_tag)
    
    def _charge_card(self, user_id, amount):
        # Payment processing logic
        return 'payment_456'

class InventoryService:
    def __init__(self):
        self.connection = pika.BlockingConnection(
            pika.ConnectionParameters('localhost')
        )
        self.channel = self.connection.channel()
        
        # Subscribe to payment events
        self.channel.queue_declare(queue='inventory_queue')
        self.channel.queue_bind(
            exchange='payments',
            queue='inventory_queue',
            routing_key='payment.success'
        )
    
    def start(self):
        """Listen for payment events"""
        self.channel.basic_consume(
            queue='inventory_queue',
            on_message_callback=self.reserve_items,
            auto_ack=False
        )
        
        print('Inventory Service listening...')
        self.channel.start_consuming()
    
    def reserve_items(self, ch, method, properties, body):
        """Reserve inventory"""
        data = json.loads(body)
        
        try:
            # Reserve items
            for item in data['items']:
                self._reserve_item(item['product_id'], item['quantity'])
            
            # Publish success
            self.channel.basic_publish(
                exchange='inventory',
                routing_key='inventory.reserved',
                body=json.dumps({
                    'order_id': data['order_id']
                })
            )
            
            ch.basic_ack(delivery_tag=method.delivery_tag)
        except Exception as e:
            # Compensate: Refund payment
            self.channel.basic_publish(
                exchange='payments',
                routing_key='payment.refund',
                body=json.dumps({
                    'order_id': data['order_id'],
                    'payment_id': data['payment_id']
                })
            )
            
            ch.basic_nack(delivery_tag=method.delivery_tag)
    
    def _reserve_item(self, product_id, quantity):
        # Reserve inventory logic
        pass
```

### 5. CQRS (Command Query Responsibility Segregation)

**Separate read and write operations**

```
Write Path (Commands):
Client → API → Command Handler → Write DB (Optimized for writes)
                    ↓
                  Events
                    ↓
              Event Handlers
                    ↓
           Read DB (Denormalized)

Read Path (Queries):
Client → API → Query Handler → Read DB (Optimized for reads)
```

**Implementation**

```python
from dataclasses import dataclass
from typing import List
import json

# Commands
@dataclass
class CreateOrderCommand:
    user_id: int
    items: List[dict]
    total_amount: float

@dataclass
class UpdateOrderStatusCommand:
    order_id: str
    status: str

# Events
@dataclass
class OrderCreatedEvent:
    order_id: str
    user_id: int
    items: List[dict]
    total_amount: float

# Write Side (Command Handlers)
class OrderCommandHandler:
    def __init__(self, write_db, event_bus):
        self.write_db = write_db
        self.event_bus = event_bus
    
    def handle_create_order(self, command: CreateOrderCommand):
        # Validate
        if command.total_amount <= 0:
            raise ValueError("Invalid amount")
        
        # Write to database (normalized)
        order_id = self.write_db.execute("""
            INSERT INTO orders (user_id, total_amount, status)
            VALUES (?, ?, 'pending')
        """, (command.user_id, command.total_amount))
        
        for item in command.items:
            self.write_db.execute("""
                INSERT INTO order_items (order_id, product_id, quantity, price)
                VALUES (?, ?, ?, ?)
            """, (order_id, item['product_id'], item['quantity'], item['price']))
        
        # Publish event
        event = OrderCreatedEvent(
            order_id=order_id,
            user_id=command.user_id,
            items=command.items,
            total_amount=command.total_amount
        )
        self.event_bus.publish('order.created', event)
        
        return order_id

# Read Side (Query Handlers + Event Handlers)
class OrderQueryHandler:
    def __init__(self, read_db):
        self.read_db = read_db
    
    def get_order_summary(self, order_id):
        # Read from denormalized view
        return self.read_db.query("""
            SELECT * FROM order_summary_view
            WHERE order_id = ?
        """, (order_id,))
    
    def get_user_orders(self, user_id, limit=10):
        # Fast read from optimized view
        return self.read_db.query("""
            SELECT * FROM user_orders_view
            WHERE user_id = ?
            ORDER BY created_at DESC
            LIMIT ?
        """, (user_id, limit))

class OrderEventHandler:
    def __init__(self, read_db):
        self.read_db = read_db
    
    def on_order_created(self, event: OrderCreatedEvent):
        # Update read model (denormalized)
        self.read_db.execute("""
            INSERT INTO order_summary_view (
                order_id, user_id, item_count, total_amount, status
            ) VALUES (?, ?, ?, ?, 'pending')
        """, (
            event.order_id,
            event.user_id,
            len(event.items),
            event.total_amount
        ))
        
        # Update user orders view
        self.read_db.execute("""
            INSERT INTO user_orders_view (
                order_id, user_id, total_amount, created_at
            ) VALUES (?, ?, ?, NOW())
        """, (event.order_id, event.user_id, event.total_amount))
```

## Service Communication

### 1. Synchronous (REST/gRPC)

```python
# REST
import requests

def get_user_profile(user_id):
    response = requests.get(f'http://user-service/users/{user_id}')
    return response.json()

# gRPC
import grpc
from proto import user_pb2, user_pb2_grpc

channel = grpc.insecure_channel('user-service:50051')
stub = user_pb2_grpc.UserServiceStub(channel)

def get_user_profile(user_id):
    request = user_pb2.GetUserRequest(user_id=user_id)
    response = stub.GetUser(request)
    return response
```

### 2. Asynchronous (Message Queue)

```python
import pika
import json

# Producer
connection = pika.BlockingConnection(pika.ConnectionParameters('localhost'))
channel = connection.channel()

channel.queue_declare(queue='orders')

order = {
    'order_id': '123',
    'user_id': '456',
    'items': [...]
}

channel.basic_publish(
    exchange='',
    routing_key='orders',
    body=json.dumps(order)
)

# Consumer
def callback(ch, method, properties, body):
    order = json.loads(body)
    print(f"Processing order: {order['order_id']}")
    # Process order
    ch.basic_ack(delivery_tag=method.delivery_tag)

channel.basic_consume(queue='orders', on_message_callback=callback)
channel.start_consuming()
```

## Microservices Best Practices

### 1. Database per Service
```
✅ Each service has own database
❌ Shared database across services
```

### 2. API Versioning
```python
@app.route('/api/v1/users', methods=['GET'])
def get_users_v1():
    # Old version
    pass

@app.route('/api/v2/users', methods=['GET'])
def get_users_v2():
    # New version with additional fields
    pass
```

### 3. Health Checks
```python
@app.route('/health', methods=['GET'])
def health_check():
    checks = {
        'database': check_database(),
        'cache': check_cache(),
        'message_queue': check_mq()
    }
    
    if all(checks.values()):
        return {'status': 'healthy', 'checks': checks}, 200
    else:
        return {'status': 'unhealthy', 'checks': checks}, 503
```

## Bài tập thực hành

### Bài 1: Design Microservices
Chia monolithic e-commerce app thành microservices:
- Identify services
- Define boundaries
- Design communication

### Bài 2: Implement Circuit Breaker
Implement circuit breaker cho HTTP requests với:
- Failure threshold = 5
- Timeout = 60 seconds
- Test with failing service

### Bài 3: Implement Saga
Implement saga pattern cho order processing:
- Create order
- Process payment
- Reserve inventory
- Handle failures

## Checklist

- [ ] Hiểu Monolithic vs Microservices
- [ ] Biết các design patterns
- [ ] Implement circuit breaker
- [ ] Understand service communication
- [ ] Know best practices
- [ ] Hoàn thành 3 bài tập

---

**Tiếp theo**: [13-CDN](../13-CDN/01-cdn-basics.md)
