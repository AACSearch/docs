# Mocking and Test Data Generation

Comprehensive guide to creating mock services, generating test data, and building realistic test scenarios for effective testing.

## Table of Contents

- [Overview](#overview)
- [Mock Service Creation](#mock-service-creation)
- [Test Data Generation](#test-data-generation)
- [Mocking External APIs](#mocking-external-apis)
- [Database Mocking](#database-mocking)
- [Test Scenarios](#test-scenarios)
- [Best Practices](#best-practices)

## Overview

Mocking is the practice of creating simulated versions of dependencies to test components in isolation. This approach provides:

1. **Speed**: Tests run faster without real dependencies
2. **Reliability**: No external service failures
3. **Isolation**: Test only the code you want to test
4. **Control**: Simulate edge cases and error conditions

## Mock Service Creation

### Manual Mock Services (TypeScript)

**src/services/PaymentService.ts**:
```typescript
export interface PaymentResult {
  success: boolean;
  transactionId?: string;
  error?: string;
}

export interface PaymentService {
  processPayment(amount: number, cardToken: string): Promise<PaymentResult>;
  refund(transactionId: string): Promise<PaymentResult>;
  getTransactionStatus(transactionId: string): Promise<string>;
}

export class StripePaymentService implements PaymentService {
  async processPayment(amount: number, cardToken: string): Promise<PaymentResult> {
    // Real Stripe API call
    try {
      const response = await fetch('https://api.stripe.com/v1/charges', {
        method: 'POST',
        headers: {
          'Authorization': `Bearer ${process.env.STRIPE_KEY}`
        },
        body: JSON.stringify({ amount, source: cardToken })
      });
      const data = await response.json();
      return {
        success: true,
        transactionId: data.id
      };
    } catch (error) {
      return {
        success: false,
        error: 'Payment failed'
      };
    }
  }

  async refund(transactionId: string): Promise<PaymentResult> {
    // Real refund logic
    return { success: true, transactionId };
  }

  async getTransactionStatus(transactionId: string): Promise<string> {
    // Real status check
    return 'completed';
  }
}
```

**src/__mocks__/PaymentService.ts**:
```typescript
import { PaymentService, PaymentResult } from '../services/PaymentService';

export class MockPaymentService implements PaymentService {
  private transactions: Map<string, { amount: number; status: string }> = new Map();
  private shouldFail: boolean = false;
  private failureMessage: string = 'Payment failed';

  // Test control methods
  setShouldFail(shouldFail: boolean, message?: string) {
    this.shouldFail = shouldFail;
    if (message) this.failureMessage = message;
  }

  reset() {
    this.transactions.clear();
    this.shouldFail = false;
  }

  getTransactionCount(): number {
    return this.transactions.size;
  }

  async processPayment(amount: number, cardToken: string): Promise<PaymentResult> {
    if (this.shouldFail) {
      return {
        success: false,
        error: this.failureMessage
      };
    }

    const transactionId = `txn_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
    this.transactions.set(transactionId, { amount, status: 'completed' });

    return {
      success: true,
      transactionId
    };
  }

  async refund(transactionId: string): Promise<PaymentResult> {
    if (!this.transactions.has(transactionId)) {
      return {
        success: false,
        error: 'Transaction not found'
      };
    }

    const transaction = this.transactions.get(transactionId)!;
    transaction.status = 'refunded';

    return {
      success: true,
      transactionId
    };
  }

  async getTransactionStatus(transactionId: string): Promise<string> {
    const transaction = this.transactions.get(transactionId);
    return transaction?.status || 'not_found';
  }
}
```

**src/services/OrderService.ts**:
```typescript
import { PaymentService } from './PaymentService';

export interface Order {
  id: string;
  userId: string;
  items: Array<{ productId: string; quantity: number; price: number }>;
  total: number;
  status: 'pending' | 'paid' | 'refunded' | 'failed';
  transactionId?: string;
}

export class OrderService {
  constructor(private paymentService: PaymentService) {}

  async createOrder(
    userId: string,
    items: Array<{ productId: string; quantity: number; price: number }>,
    cardToken: string
  ): Promise<Order> {
    const total = items.reduce((sum, item) => sum + item.price * item.quantity, 0);

    const paymentResult = await this.paymentService.processPayment(total, cardToken);

    if (!paymentResult.success) {
      return {
        id: this.generateId(),
        userId,
        items,
        total,
        status: 'failed'
      };
    }

    return {
      id: this.generateId(),
      userId,
      items,
      total,
      status: 'paid',
      transactionId: paymentResult.transactionId
    };
  }

  async refundOrder(orderId: string, order: Order): Promise<boolean> {
    if (!order.transactionId) {
      throw new Error('Order has no transaction ID');
    }

    const result = await this.paymentService.refund(order.transactionId);
    return result.success;
  }

  private generateId(): string {
    return `order_${Date.now()}_${Math.random().toString(36).substr(2, 9)}`;
  }
}
```

**src/__tests__/OrderService.test.ts**:
```typescript
import { OrderService } from '../services/OrderService';
import { MockPaymentService } from '../__mocks__/PaymentService';

describe('OrderService with Mock Payment', () => {
  let orderService: OrderService;
  let mockPaymentService: MockPaymentService;

  beforeEach(() => {
    mockPaymentService = new MockPaymentService();
    orderService = new OrderService(mockPaymentService);
  });

  afterEach(() => {
    mockPaymentService.reset();
  });

  describe('createOrder', () => {
    it('should create order with successful payment', async () => {
      const items = [
        { productId: 'prod1', quantity: 2, price: 10 },
        { productId: 'prod2', quantity: 1, price: 20 }
      ];

      const order = await orderService.createOrder('user123', items, 'tok_visa');

      expect(order.status).toBe('paid');
      expect(order.total).toBe(40);
      expect(order.transactionId).toBeDefined();
      expect(mockPaymentService.getTransactionCount()).toBe(1);
    });

    it('should create order with failed payment', async () => {
      mockPaymentService.setShouldFail(true, 'Insufficient funds');

      const items = [{ productId: 'prod1', quantity: 1, price: 100 }];

      const order = await orderService.createOrder('user123', items, 'tok_visa');

      expect(order.status).toBe('failed');
      expect(order.transactionId).toBeUndefined();
    });

    it('should handle payment service errors', async () => {
      mockPaymentService.setShouldFail(true, 'Service unavailable');

      const items = [{ productId: 'prod1', quantity: 1, price: 50 }];

      const order = await orderService.createOrder('user123', items, 'tok_visa');

      expect(order.status).toBe('failed');
    });
  });

  describe('refundOrder', () => {
    it('should refund successful order', async () => {
      const items = [{ productId: 'prod1', quantity: 1, price: 50 }];
      const order = await orderService.createOrder('user123', items, 'tok_visa');

      const refunded = await orderService.refundOrder(order.id, order);

      expect(refunded).toBe(true);
      const status = await mockPaymentService.getTransactionStatus(order.transactionId!);
      expect(status).toBe('refunded');
    });

    it('should throw error for order without transaction', async () => {
      const order = {
        id: 'order1',
        userId: 'user1',
        items: [],
        total: 0,
        status: 'failed' as const
      };

      await expect(orderService.refundOrder(order.id, order)).rejects.toThrow(
        'Order has no transaction ID'
      );
    });
  });
});
```

### Jest Mock Functions

**src/services/EmailService.ts**:
```typescript
export interface EmailService {
  sendEmail(to: string, subject: string, body: string): Promise<boolean>;
  sendBulkEmail(recipients: string[], subject: string, body: string): Promise<number>;
}

export class UserNotificationService {
  constructor(private emailService: EmailService) {}

  async notifyUserRegistration(email: string, name: string): Promise<boolean> {
    return await this.emailService.sendEmail(
      email,
      'Welcome!',
      `Hello ${name}, welcome to our platform!`
    );
  }

  async notifyPasswordReset(email: string, resetToken: string): Promise<boolean> {
    return await this.emailService.sendEmail(
      email,
      'Password Reset',
      `Your reset token: ${resetToken}`
    );
  }

  async sendNewsletter(subscribers: string[], content: string): Promise<number> {
    return await this.emailService.sendBulkEmail(
      subscribers,
      'Newsletter',
      content
    );
  }
}
```

**src/__tests__/UserNotificationService.test.ts**:
```typescript
import { UserNotificationService } from '../services/UserNotificationService';
import { EmailService } from '../services/EmailService';

describe('UserNotificationService', () => {
  let notificationService: UserNotificationService;
  let mockEmailService: jest.Mocked<EmailService>;

  beforeEach(() => {
    // Create mock with jest.fn()
    mockEmailService = {
      sendEmail: jest.fn(),
      sendBulkEmail: jest.fn()
    };

    notificationService = new UserNotificationService(mockEmailService);
  });

  afterEach(() => {
    jest.clearAllMocks();
  });

  describe('notifyUserRegistration', () => {
    it('should send welcome email', async () => {
      mockEmailService.sendEmail.mockResolvedValue(true);

      const result = await notificationService.notifyUserRegistration(
        'user@example.com',
        'John Doe'
      );

      expect(result).toBe(true);
      expect(mockEmailService.sendEmail).toHaveBeenCalledWith(
        'user@example.com',
        'Welcome!',
        'Hello John Doe, welcome to our platform!'
      );
      expect(mockEmailService.sendEmail).toHaveBeenCalledTimes(1);
    });

    it('should handle email failure', async () => {
      mockEmailService.sendEmail.mockResolvedValue(false);

      const result = await notificationService.notifyUserRegistration(
        'user@example.com',
        'John'
      );

      expect(result).toBe(false);
    });

    it('should handle email service error', async () => {
      mockEmailService.sendEmail.mockRejectedValue(new Error('SMTP error'));

      await expect(
        notificationService.notifyUserRegistration('user@example.com', 'John')
      ).rejects.toThrow('SMTP error');
    });
  });

  describe('notifyPasswordReset', () => {
    it('should send password reset email', async () => {
      mockEmailService.sendEmail.mockResolvedValue(true);

      await notificationService.notifyPasswordReset('user@example.com', 'reset123');

      expect(mockEmailService.sendEmail).toHaveBeenCalledWith(
        'user@example.com',
        'Password Reset',
        'Your reset token: reset123'
      );
    });
  });

  describe('sendNewsletter', () => {
    it('should send newsletter to multiple subscribers', async () => {
      const subscribers = ['user1@example.com', 'user2@example.com', 'user3@example.com'];
      mockEmailService.sendBulkEmail.mockResolvedValue(3);

      const result = await notificationService.sendNewsletter(subscribers, 'Newsletter content');

      expect(result).toBe(3);
      expect(mockEmailService.sendBulkEmail).toHaveBeenCalledWith(
        subscribers,
        'Newsletter',
        'Newsletter content'
      );
    });

    it('should return partial success count', async () => {
      mockEmailService.sendBulkEmail.mockResolvedValue(2);

      const result = await notificationService.sendNewsletter(
        ['user1@example.com', 'user2@example.com', 'invalid@'],
        'Content'
      );

      expect(result).toBe(2);
    });
  });

  describe('Mock call tracking', () => {
    it('should track multiple calls', async () => {
      mockEmailService.sendEmail.mockResolvedValue(true);

      await notificationService.notifyUserRegistration('user1@example.com', 'User1');
      await notificationService.notifyUserRegistration('user2@example.com', 'User2');
      await notificationService.notifyPasswordReset('user3@example.com', 'token');

      expect(mockEmailService.sendEmail).toHaveBeenCalledTimes(3);

      // Check specific calls
      expect(mockEmailService.sendEmail.mock.calls[0][0]).toBe('user1@example.com');
      expect(mockEmailService.sendEmail.mock.calls[1][0]).toBe('user2@example.com');
      expect(mockEmailService.sendEmail.mock.calls[2][0]).toBe('user3@example.com');
    });
  });
});
```

### Python Mock Services

**src/payment_service.py**:
```python
from abc import ABC, abstractmethod
from typing import Dict, Optional
from dataclasses import dataclass


@dataclass
class PaymentResult:
    success: bool
    transaction_id: Optional[str] = None
    error: Optional[str] = None


class PaymentService(ABC):
    @abstractmethod
    async def process_payment(self, amount: float, card_token: str) -> PaymentResult:
        pass

    @abstractmethod
    async def refund(self, transaction_id: str) -> PaymentResult:
        pass


class MockPaymentService(PaymentService):
    """Mock payment service for testing."""

    def __init__(self):
        self.transactions: Dict[str, Dict] = {}
        self.should_fail = False
        self.failure_message = "Payment failed"

    def set_should_fail(self, should_fail: bool, message: str = "Payment failed"):
        """Configure mock to simulate failures."""
        self.should_fail = should_fail
        self.failure_message = message

    def reset(self):
        """Reset mock state."""
        self.transactions.clear()
        self.should_fail = False

    async def process_payment(self, amount: float, card_token: str) -> PaymentResult:
        if self.should_fail:
            return PaymentResult(success=False, error=self.failure_message)

        transaction_id = f"txn_{len(self.transactions) + 1}"
        self.transactions[transaction_id] = {
            "amount": amount,
            "card_token": card_token,
            "status": "completed"
        }

        return PaymentResult(success=True, transaction_id=transaction_id)

    async def refund(self, transaction_id: str) -> PaymentResult:
        if transaction_id not in self.transactions:
            return PaymentResult(success=False, error="Transaction not found")

        self.transactions[transaction_id]["status"] = "refunded"
        return PaymentResult(success=True, transaction_id=transaction_id)

    def get_transaction_count(self) -> int:
        return len(self.transactions)
```

**tests/test_payment_mock.py**:
```python
import pytest
from src.payment_service import MockPaymentService, PaymentResult


@pytest.fixture
def payment_service():
    """Provide mock payment service."""
    service = MockPaymentService()
    yield service
    service.reset()


class TestMockPaymentService:
    """Tests for mock payment service."""

    @pytest.mark.asyncio
    async def test_successful_payment(self, payment_service):
        """Test successful payment processing."""
        result = await payment_service.process_payment(100.0, "tok_visa")

        assert result.success is True
        assert result.transaction_id is not None
        assert payment_service.get_transaction_count() == 1

    @pytest.mark.asyncio
    async def test_failed_payment(self, payment_service):
        """Test failed payment."""
        payment_service.set_should_fail(True, "Insufficient funds")

        result = await payment_service.process_payment(100.0, "tok_visa")

        assert result.success is False
        assert result.error == "Insufficient funds"
        assert payment_service.get_transaction_count() == 0

    @pytest.mark.asyncio
    async def test_refund_successful(self, payment_service):
        """Test successful refund."""
        # Process payment first
        payment_result = await payment_service.process_payment(100.0, "tok_visa")

        # Refund
        refund_result = await payment_service.refund(payment_result.transaction_id)

        assert refund_result.success is True
        assert refund_result.transaction_id == payment_result.transaction_id

    @pytest.mark.asyncio
    async def test_refund_nonexistent_transaction(self, payment_service):
        """Test refund of non-existent transaction."""
        result = await payment_service.refund("invalid_txn")

        assert result.success is False
        assert result.error == "Transaction not found"
```

## Test Data Generation

### Faker.js for JavaScript/TypeScript

```bash
npm install --save-dev @faker-js/faker
```

**tests/factories/UserFactory.ts**:
```typescript
import { faker } from '@faker-js/faker';

export interface User {
  id: string;
  firstName: string;
  lastName: string;
  email: string;
  age: number;
  address: {
    street: string;
    city: string;
    state: string;
    zipCode: string;
    country: string;
  };
  phone: string;
  createdAt: Date;
  isActive: boolean;
}

export class UserFactory {
  static create(overrides: Partial<User> = {}): User {
    return {
      id: faker.string.uuid(),
      firstName: faker.person.firstName(),
      lastName: faker.person.lastName(),
      email: faker.internet.email(),
      age: faker.number.int({ min: 18, max: 80 }),
      address: {
        street: faker.location.streetAddress(),
        city: faker.location.city(),
        state: faker.location.state(),
        zipCode: faker.location.zipCode(),
        country: faker.location.country()
      },
      phone: faker.phone.number(),
      createdAt: faker.date.past(),
      isActive: faker.datatype.boolean(),
      ...overrides
    };
  }

  static createMany(count: number, overrides: Partial<User> = {}): User[] {
    return Array.from({ length: count }, () => this.create(overrides));
  }

  static createInactive(): User {
    return this.create({ isActive: false });
  }

  static createWithEmail(email: string): User {
    return this.create({ email });
  }

  static createRecent(): User {
    return this.create({
      createdAt: faker.date.recent()
    });
  }
}

export interface Product {
  id: string;
  name: string;
  description: string;
  price: number;
  category: string;
  inStock: boolean;
  quantity: number;
  sku: string;
  imageUrl: string;
}

export class ProductFactory {
  static create(overrides: Partial<Product> = {}): Product {
    return {
      id: faker.string.uuid(),
      name: faker.commerce.productName(),
      description: faker.commerce.productDescription(),
      price: parseFloat(faker.commerce.price()),
      category: faker.commerce.department(),
      inStock: faker.datatype.boolean(),
      quantity: faker.number.int({ min: 0, max: 1000 }),
      sku: faker.string.alphanumeric(10).toUpperCase(),
      imageUrl: faker.image.url(),
      ...overrides
    };
  }

  static createMany(count: number): Product[] {
    return Array.from({ length: count }, () => this.create());
  }

  static createOutOfStock(): Product {
    return this.create({ inStock: false, quantity: 0 });
  }

  static createInCategory(category: string): Product {
    return this.create({ category });
  }
}

export interface Order {
  id: string;
  userId: string;
  items: Array<{ productId: string; quantity: number; price: number }>;
  total: number;
  status: 'pending' | 'processing' | 'shipped' | 'delivered' | 'cancelled';
  createdAt: Date;
  shippingAddress: string;
}

export class OrderFactory {
  static create(overrides: Partial<Order> = {}): Order {
    const itemCount = faker.number.int({ min: 1, max: 5 });
    const items = Array.from({ length: itemCount }, () => ({
      productId: faker.string.uuid(),
      quantity: faker.number.int({ min: 1, max: 3 }),
      price: parseFloat(faker.commerce.price())
    }));

    const total = items.reduce((sum, item) => sum + item.price * item.quantity, 0);

    return {
      id: faker.string.uuid(),
      userId: faker.string.uuid(),
      items,
      total,
      status: faker.helpers.arrayElement([
        'pending',
        'processing',
        'shipped',
        'delivered',
        'cancelled'
      ]),
      createdAt: faker.date.past(),
      shippingAddress: faker.location.streetAddress({ useFullAddress: true }),
      ...overrides
    };
  }

  static createMany(count: number): Order[] {
    return Array.from({ length: count }, () => this.create());
  }

  static createForUser(userId: string): Order {
    return this.create({ userId });
  }

  static createWithStatus(status: Order['status']): Order {
    return this.create({ status });
  }
}
```

**tests/example.test.ts**:
```typescript
import { UserFactory, ProductFactory, OrderFactory } from './factories/UserFactory';

describe('Test Data Generation Examples', () => {
  describe('User Factory', () => {
    it('should generate random users', () => {
      const users = UserFactory.createMany(10);

      expect(users).toHaveLength(10);
      expect(users[0].email).toContain('@');
      expect(users[0].age).toBeGreaterThanOrEqual(18);
    });

    it('should override specific fields', () => {
      const user = UserFactory.create({
        email: 'specific@example.com',
        isActive: false
      });

      expect(user.email).toBe('specific@example.com');
      expect(user.isActive).toBe(false);
    });

    it('should generate inactive users', () => {
      const user = UserFactory.createInactive();
      expect(user.isActive).toBe(false);
    });
  });

  describe('Product Factory', () => {
    it('should generate products', () => {
      const products = ProductFactory.createMany(5);

      expect(products).toHaveLength(5);
      products.forEach(product => {
        expect(product.price).toBeGreaterThan(0);
        expect(product.sku).toMatch(/^[A-Z0-9]+$/);
      });
    });

    it('should generate out of stock products', () => {
      const product = ProductFactory.createOutOfStock();

      expect(product.inStock).toBe(false);
      expect(product.quantity).toBe(0);
    });
  });

  describe('Order Factory', () => {
    it('should generate orders with items', () => {
      const order = OrderFactory.create();

      expect(order.items.length).toBeGreaterThan(0);
      expect(order.total).toBeGreaterThan(0);
    });

    it('should generate orders for specific user', () => {
      const userId = 'user-123';
      const orders = Array.from({ length: 3 }, () =>
        OrderFactory.createForUser(userId)
      );

      orders.forEach(order => {
        expect(order.userId).toBe(userId);
      });
    });
  });
});
```

### Faker for Python

```bash
pip install Faker
```

**tests/factories.py**:
```python
from faker import Faker
from typing import List, Dict, Any
from dataclasses import dataclass
from datetime import datetime


fake = Faker()


@dataclass
class User:
    id: str
    first_name: str
    last_name: str
    email: str
    age: int
    phone: str
    address: Dict[str, str]
    created_at: datetime
    is_active: bool


class UserFactory:
    """Factory for generating test users."""

    @staticmethod
    def create(**overrides) -> User:
        """Create a single user with optional overrides."""
        defaults = {
            "id": fake.uuid4(),
            "first_name": fake.first_name(),
            "last_name": fake.last_name(),
            "email": fake.email(),
            "age": fake.random_int(min=18, max=80),
            "phone": fake.phone_number(),
            "address": {
                "street": fake.street_address(),
                "city": fake.city(),
                "state": fake.state(),
                "zip_code": fake.zipcode(),
                "country": fake.country()
            },
            "created_at": fake.date_time_this_year(),
            "is_active": fake.boolean()
        }

        defaults.update(overrides)
        return User(**defaults)

    @staticmethod
    def create_many(count: int, **overrides) -> List[User]:
        """Create multiple users."""
        return [UserFactory.create(**overrides) for _ in range(count)]

    @staticmethod
    def create_inactive() -> User:
        """Create inactive user."""
        return UserFactory.create(is_active=False)

    @staticmethod
    def create_with_email(email: str) -> User:
        """Create user with specific email."""
        return UserFactory.create(email=email)


@dataclass
class Product:
    id: str
    name: str
    description: str
    price: float
    category: str
    in_stock: bool
    quantity: int
    sku: str


class ProductFactory:
    """Factory for generating test products."""

    @staticmethod
    def create(**overrides) -> Product:
        """Create a single product."""
        defaults = {
            "id": fake.uuid4(),
            "name": fake.catch_phrase(),
            "description": fake.text(max_nb_chars=200),
            "price": round(fake.random.uniform(10.0, 1000.0), 2),
            "category": fake.word(),
            "in_stock": fake.boolean(),
            "quantity": fake.random_int(min=0, max=1000),
            "sku": fake.bothify(text='???-########').upper()
        }

        defaults.update(overrides)
        return Product(**defaults)

    @staticmethod
    def create_many(count: int) -> List[Product]:
        """Create multiple products."""
        return [ProductFactory.create() for _ in range(count)]

    @staticmethod
    def create_out_of_stock() -> Product:
        """Create out of stock product."""
        return ProductFactory.create(in_stock=False, quantity=0)


@dataclass
class Order:
    id: str
    user_id: str
    items: List[Dict[str, Any]]
    total: float
    status: str
    created_at: datetime


class OrderFactory:
    """Factory for generating test orders."""

    @staticmethod
    def create(**overrides) -> Order:
        """Create a single order."""
        item_count = fake.random_int(min=1, max=5)
        items = [
            {
                "product_id": fake.uuid4(),
                "quantity": fake.random_int(min=1, max=3),
                "price": round(fake.random.uniform(10.0, 100.0), 2)
            }
            for _ in range(item_count)
        ]

        total = sum(item["price"] * item["quantity"] for item in items)

        defaults = {
            "id": fake.uuid4(),
            "user_id": fake.uuid4(),
            "items": items,
            "total": round(total, 2),
            "status": fake.random_element(
                elements=["pending", "processing", "shipped", "delivered", "cancelled"]
            ),
            "created_at": fake.date_time_this_year()
        }

        defaults.update(overrides)
        return Order(**defaults)

    @staticmethod
    def create_many(count: int) -> List[Order]:
        """Create multiple orders."""
        return [OrderFactory.create() for _ in range(count)]

    @staticmethod
    def create_for_user(user_id: str) -> Order:
        """Create order for specific user."""
        return OrderFactory.create(user_id=user_id)
```

**tests/test_factories.py**:
```python
import pytest
from tests.factories import UserFactory, ProductFactory, OrderFactory


class TestFactories:
    """Test data factory tests."""

    def test_user_factory_creates_valid_user(self):
        """Test user factory generates valid data."""
        user = UserFactory.create()

        assert user.id is not None
        assert "@" in user.email
        assert 18 <= user.age <= 80
        assert user.address["city"] is not None

    def test_user_factory_with_overrides(self):
        """Test user factory with custom values."""
        user = UserFactory.create(
            email="custom@example.com",
            is_active=False
        )

        assert user.email == "custom@example.com"
        assert user.is_active is False

    def test_user_factory_creates_multiple(self):
        """Test creating multiple users."""
        users = UserFactory.create_many(10)

        assert len(users) == 10
        # Check uniqueness
        emails = [u.email for u in users]
        assert len(emails) == len(set(emails))

    def test_product_factory_creates_valid_product(self):
        """Test product factory."""
        product = ProductFactory.create()

        assert product.price > 0
        assert product.sku is not None
        assert len(product.description) > 0

    def test_order_factory_creates_valid_order(self):
        """Test order factory."""
        order = OrderFactory.create()

        assert len(order.items) > 0
        assert order.total > 0
        assert order.status in ["pending", "processing", "shipped", "delivered", "cancelled"]

    def test_order_factory_for_specific_user(self):
        """Test creating order for specific user."""
        user_id = "user-123"
        order = OrderFactory.create_for_user(user_id)

        assert order.user_id == user_id
```

## Mocking External APIs

### MSW (Mock Service Worker)

```bash
npm install --save-dev msw
```

**tests/mocks/handlers.ts**:
```typescript
import { rest } from 'msw';

export const handlers = [
  // Mock GitHub API
  rest.get('https://api.github.com/users/:username', (req, res, ctx) => {
    const { username } = req.params;

    return res(
      ctx.status(200),
      ctx.json({
        login: username,
        id: 12345,
        name: 'Test User',
        bio: 'Test bio',
        public_repos: 42,
        followers: 100
      })
    );
  }),

  // Mock weather API
  rest.get('https://api.weather.com/current', (req, res, ctx) => {
    const city = req.url.searchParams.get('city');

    if (!city) {
      return res(ctx.status(400), ctx.json({ error: 'City required' }));
    }

    return res(
      ctx.status(200),
      ctx.json({
        city,
        temperature: 72,
        conditions: 'Sunny',
        humidity: 45
      })
    );
  }),

  // Mock payment API
  rest.post('https://api.stripe.com/v1/charges', async (req, res, ctx) => {
    const body = await req.json();

    if (body.amount > 1000000) {
      return res(
        ctx.status(402),
        ctx.json({ error: 'Amount too large' })
      );
    }

    return res(
      ctx.status(200),
      ctx.json({
        id: 'ch_test_123',
        amount: body.amount,
        status: 'succeeded'
      })
    );
  })
];
```

**tests/mocks/server.ts**:
```typescript
import { setupServer } from 'msw/node';
import { handlers } from './handlers';

export const server = setupServer(...handlers);
```

**tests/setup.ts**:
```typescript
import { server } from './mocks/server';

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

**src/services/GitHubService.ts**:
```typescript
export interface GitHubUser {
  login: string;
  name: string;
  bio: string;
  publicRepos: number;
  followers: number;
}

export class GitHubService {
  async getUser(username: string): Promise<GitHubUser> {
    const response = await fetch(`https://api.github.com/users/${username}`);

    if (!response.ok) {
      throw new Error(`Failed to fetch user: ${response.statusText}`);
    }

    const data = await response.json();

    return {
      login: data.login,
      name: data.name,
      bio: data.bio,
      publicRepos: data.public_repos,
      followers: data.followers
    };
  }
}
```

**tests/GitHubService.test.ts**:
```typescript
import { GitHubService } from '../services/GitHubService';
import { server } from './mocks/server';
import { rest } from 'msw';

describe('GitHubService with MSW', () => {
  const service = new GitHubService();

  it('should fetch user data', async () => {
    const user = await service.getUser('testuser');

    expect(user.login).toBe('testuser');
    expect(user.name).toBe('Test User');
    expect(user.publicRepos).toBe(42);
  });

  it('should handle API errors', async () => {
    server.use(
      rest.get('https://api.github.com/users/:username', (req, res, ctx) => {
        return res(ctx.status(404), ctx.json({ message: 'Not found' }));
      })
    );

    await expect(service.getUser('nonexistent')).rejects.toThrow();
  });

  it('should handle network errors', async () => {
    server.use(
      rest.get('https://api.github.com/users/:username', (req, res, ctx) => {
        return res.networkError('Network error');
      })
    );

    await expect(service.getUser('testuser')).rejects.toThrow();
  });
});
```

## Database Mocking

### In-Memory Database

**tests/helpers/testDb.ts**:
```typescript
import { DataSource } from 'typeorm';
import { User } from '../../src/entity/User';

export class TestDatabase {
  private static instance: DataSource;

  static async getInstance(): Promise<DataSource> {
    if (!this.instance) {
      this.instance = new DataSource({
        type: 'sqlite',
        database: ':memory:',
        entities: [User],
        synchronize: true,
        logging: false
      });

      await this.instance.initialize();
    }

    return this.instance;
  }

  static async clear(): Promise<void> {
    const dataSource = await this.getInstance();
    const entities = dataSource.entityMetadatas;

    for (const entity of entities) {
      const repository = dataSource.getRepository(entity.name);
      await repository.clear();
    }
  }

  static async close(): Promise<void> {
    if (this.instance) {
      await this.instance.destroy();
    }
  }
}
```

## Test Scenarios

### Complex Workflow Testing

```typescript
describe('E-commerce Purchase Workflow', () => {
  let user: User;
  let products: Product[];
  let paymentService: MockPaymentService;

  beforeEach(() => {
    // Setup test data
    user = UserFactory.create({ isActive: true });
    products = ProductFactory.createMany(5, { inStock: true });
    paymentService = new MockPaymentService();
  });

  it('should complete full purchase workflow', async () => {
    // 1. User browses products
    const selectedProduct = products[0];
    expect(selectedProduct.inStock).toBe(true);

    // 2. Add to cart
    const cart = new ShoppingCart(user.id);
    cart.addItem(selectedProduct.id, 2);
    expect(cart.getItemCount()).toBe(2);

    // 3. Calculate total
    const total = cart.calculateTotal(products);
    expect(total).toBeGreaterThan(0);

    // 4. Process payment
    const orderService = new OrderService(paymentService);
    const order = await orderService.createOrder(
      user.id,
      cart.items,
      'tok_visa'
    );

    expect(order.status).toBe('paid');
    expect(order.total).toBe(total);

    // 5. Verify inventory update
    expect(paymentService.getTransactionCount()).toBe(1);
  });

  it('should handle payment failure gracefully', async () => {
    paymentService.setShouldFail(true, 'Card declined');

    const cart = new ShoppingCart(user.id);
    cart.addItem(products[0].id, 1);

    const orderService = new OrderService(paymentService);
    const order = await orderService.createOrder(
      user.id,
      cart.items,
      'tok_visa_debit'
    );

    expect(order.status).toBe('failed');
    expect(order.transactionId).toBeUndefined();
  });
});
```

## Best Practices

### 1. Mock at the Right Level

```typescript
// Good: Mock at service boundary
const mockPaymentService = new MockPaymentService();
const orderService = new OrderService(mockPaymentService);

// Bad: Mock too deep
jest.mock('stripe');
```

### 2. Keep Mocks Simple

```typescript
// Good: Simple, focused mock
class MockEmailService {
  async send(to: string, subject: string): Promise<boolean> {
    return true;
  }
}

// Bad: Overly complex mock
class ComplexMockEmailService {
  // Too much logic, becomes hard to maintain
}
```

### 3. Reset Mock State

```typescript
afterEach(() => {
  mockService.reset();
  jest.clearAllMocks();
});
```

### 4. Use Factories for Consistency

```typescript
// Good: Consistent test data
const user = UserFactory.create();

// Bad: Manual data creation (prone to inconsistency)
const user = { id: '1', name: 'Test', email: 'test@test.com' };
```

### 5. Verify Mock Interactions

```typescript
it('should call service correctly', async () => {
  await service.doSomething();

  expect(mockService.method).toHaveBeenCalledWith(expectedArg);
  expect(mockService.method).toHaveBeenCalledTimes(1);
});
```

### 6. Document Mock Behavior

```typescript
/**
 * Mock payment service that simulates Stripe API.
 *
 * Use setShouldFail() to simulate payment failures.
 * Use reset() to clear state between tests.
 */
export class MockPaymentService {
  // Implementation
}
```

### 7. Test Both Success and Failure

```typescript
describe('Payment Processing', () => {
  it('should handle successful payment', async () => {
    // Test success path
  });

  it('should handle payment failure', async () => {
    mockService.setShouldFail(true);
    // Test failure path
  });

  it('should handle network errors', async () => {
    // Test error conditions
  });
});
```
