# Unit Testing

Comprehensive guide to unit testing across multiple languages and frameworks with best practices and production-ready examples.

## Table of Contents

- [Overview](#overview)
- [Jest (JavaScript/TypeScript)](#jest-javascripttypescript)
- [Mocha (JavaScript/TypeScript)](#mocha-javascripttypescript)
- [Pytest (Python)](#pytest-python)
- [JUnit (Java)](#junit-java)
- [Mocking Strategies](#mocking-strategies)
- [Best Practices](#best-practices)

## Overview

Unit testing validates individual components in isolation, ensuring each function, method, or class works correctly independent of external dependencies.

### Key Principles

1. **Isolation**: Test units in isolation from dependencies
2. **Fast**: Unit tests should execute quickly
3. **Deterministic**: Same input always produces same output
4. **Independent**: Tests don't depend on execution order
5. **Clear**: Test names describe what's being tested

## Jest (JavaScript/TypeScript)

### Setup

```bash
npm install --save-dev jest @types/jest ts-jest
```

**jest.config.js**:
```javascript
module.exports = {
  preset: 'ts-jest',
  testEnvironment: 'node',
  collectCoverageFrom: [
    'src/**/*.{js,ts}',
    '!src/**/*.d.ts',
    '!src/**/*.test.{js,ts}'
  ],
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80
    }
  },
  testMatch: ['**/__tests__/**/*.test.{js,ts}']
};
```

### Basic Unit Tests

**src/calculator.ts**:
```typescript
export class Calculator {
  add(a: number, b: number): number {
    return a + b;
  }

  subtract(a: number, b: number): number {
    return a - b;
  }

  multiply(a: number, b: number): number {
    return a * b;
  }

  divide(a: number, b: number): number {
    if (b === 0) {
      throw new Error('Division by zero');
    }
    return a / b;
  }

  power(base: number, exponent: number): number {
    return Math.pow(base, exponent);
  }
}
```

**src/__tests__/calculator.test.ts**:
```typescript
import { Calculator } from '../calculator';

describe('Calculator', () => {
  let calculator: Calculator;

  beforeEach(() => {
    calculator = new Calculator();
  });

  describe('add', () => {
    it('should add two positive numbers', () => {
      expect(calculator.add(2, 3)).toBe(5);
    });

    it('should add negative numbers', () => {
      expect(calculator.add(-2, -3)).toBe(-5);
    });

    it('should handle zero', () => {
      expect(calculator.add(5, 0)).toBe(5);
    });

    it('should handle decimal numbers', () => {
      expect(calculator.add(1.5, 2.3)).toBeCloseTo(3.8);
    });
  });

  describe('subtract', () => {
    it('should subtract two numbers', () => {
      expect(calculator.subtract(5, 3)).toBe(2);
    });

    it('should handle negative results', () => {
      expect(calculator.subtract(3, 5)).toBe(-2);
    });
  });

  describe('multiply', () => {
    it('should multiply two numbers', () => {
      expect(calculator.multiply(4, 5)).toBe(20);
    });

    it('should handle zero multiplication', () => {
      expect(calculator.multiply(5, 0)).toBe(0);
    });

    it('should handle negative multiplication', () => {
      expect(calculator.multiply(-3, 4)).toBe(-12);
    });
  });

  describe('divide', () => {
    it('should divide two numbers', () => {
      expect(calculator.divide(10, 2)).toBe(5);
    });

    it('should throw error on division by zero', () => {
      expect(() => calculator.divide(10, 0)).toThrow('Division by zero');
    });

    it('should handle decimal division', () => {
      expect(calculator.divide(5, 2)).toBe(2.5);
    });
  });

  describe('power', () => {
    it('should calculate power correctly', () => {
      expect(calculator.power(2, 3)).toBe(8);
    });

    it('should handle power of zero', () => {
      expect(calculator.power(5, 0)).toBe(1);
    });

    it('should handle negative exponents', () => {
      expect(calculator.power(2, -1)).toBe(0.5);
    });
  });
});
```

### Testing Async Code

**src/userService.ts**:
```typescript
export interface User {
  id: string;
  name: string;
  email: string;
}

export class UserService {
  async fetchUser(id: string): Promise<User> {
    // Simulate API call
    return new Promise((resolve) => {
      setTimeout(() => {
        resolve({
          id,
          name: 'John Doe',
          email: 'john@example.com'
        });
      }, 100);
    });
  }

  async createUser(name: string, email: string): Promise<User> {
    if (!email.includes('@')) {
      throw new Error('Invalid email');
    }

    return {
      id: Math.random().toString(36).substr(2, 9),
      name,
      email
    };
  }

  async updateUser(id: string, updates: Partial<User>): Promise<User> {
    const user = await this.fetchUser(id);
    return { ...user, ...updates };
  }
}
```

**src/__tests__/userService.test.ts**:
```typescript
import { UserService } from '../userService';

describe('UserService', () => {
  let userService: UserService;

  beforeEach(() => {
    userService = new UserService();
  });

  describe('fetchUser', () => {
    it('should fetch user by id', async () => {
      const user = await userService.fetchUser('123');

      expect(user).toEqual({
        id: '123',
        name: 'John Doe',
        email: 'john@example.com'
      });
    });

    it('should handle multiple concurrent fetches', async () => {
      const results = await Promise.all([
        userService.fetchUser('1'),
        userService.fetchUser('2'),
        userService.fetchUser('3')
      ]);

      expect(results).toHaveLength(3);
      expect(results[0].id).toBe('1');
      expect(results[2].id).toBe('3');
    });
  });

  describe('createUser', () => {
    it('should create user with valid data', async () => {
      const user = await userService.createUser('Jane Doe', 'jane@example.com');

      expect(user).toMatchObject({
        name: 'Jane Doe',
        email: 'jane@example.com'
      });
      expect(user.id).toBeDefined();
    });

    it('should reject invalid email', async () => {
      await expect(
        userService.createUser('Jane Doe', 'invalid-email')
      ).rejects.toThrow('Invalid email');
    });
  });

  describe('updateUser', () => {
    it('should update user fields', async () => {
      const updated = await userService.updateUser('123', {
        name: 'Jane Smith'
      });

      expect(updated).toEqual({
        id: '123',
        name: 'Jane Smith',
        email: 'john@example.com'
      });
    });
  });
});
```

### Testing with Mocks

**src/orderService.ts**:
```typescript
import { UserService } from './userService';

export interface Order {
  id: string;
  userId: string;
  items: string[];
  total: number;
}

export class OrderService {
  constructor(private userService: UserService) {}

  async createOrder(userId: string, items: string[], total: number): Promise<Order> {
    const user = await this.userService.fetchUser(userId);

    if (!user) {
      throw new Error('User not found');
    }

    return {
      id: Math.random().toString(36).substr(2, 9),
      userId,
      items,
      total
    };
  }

  async getOrdersWithUser(orderId: string): Promise<{ order: Order; userName: string }> {
    const order: Order = {
      id: orderId,
      userId: '123',
      items: ['item1', 'item2'],
      total: 100
    };

    const user = await this.userService.fetchUser(order.userId);

    return {
      order,
      userName: user.name
    };
  }
}
```

**src/__tests__/orderService.test.ts**:
```typescript
import { OrderService } from '../orderService';
import { UserService } from '../userService';

jest.mock('../userService');

describe('OrderService', () => {
  let orderService: OrderService;
  let mockUserService: jest.Mocked<UserService>;

  beforeEach(() => {
    mockUserService = new UserService() as jest.Mocked<UserService>;
    orderService = new OrderService(mockUserService);
  });

  afterEach(() => {
    jest.clearAllMocks();
  });

  describe('createOrder', () => {
    it('should create order for valid user', async () => {
      mockUserService.fetchUser.mockResolvedValue({
        id: '123',
        name: 'John Doe',
        email: 'john@example.com'
      });

      const order = await orderService.createOrder('123', ['item1', 'item2'], 100);

      expect(order).toMatchObject({
        userId: '123',
        items: ['item1', 'item2'],
        total: 100
      });
      expect(mockUserService.fetchUser).toHaveBeenCalledWith('123');
      expect(mockUserService.fetchUser).toHaveBeenCalledTimes(1);
    });

    it('should throw error for invalid user', async () => {
      mockUserService.fetchUser.mockResolvedValue(null as any);

      await expect(
        orderService.createOrder('invalid', ['item1'], 50)
      ).rejects.toThrow('User not found');
    });
  });

  describe('getOrdersWithUser', () => {
    it('should return order with user name', async () => {
      mockUserService.fetchUser.mockResolvedValue({
        id: '123',
        name: 'John Doe',
        email: 'john@example.com'
      });

      const result = await orderService.getOrdersWithUser('order123');

      expect(result).toEqual({
        order: expect.objectContaining({
          id: 'order123',
          userId: '123'
        }),
        userName: 'John Doe'
      });
    });
  });
});
```

## Mocha (JavaScript/TypeScript)

### Setup

```bash
npm install --save-dev mocha chai @types/mocha @types/chai ts-node
```

**package.json**:
```json
{
  "scripts": {
    "test": "mocha -r ts-node/register 'test/**/*.test.ts'"
  }
}
```

### Basic Tests

**src/stringUtils.ts**:
```typescript
export class StringUtils {
  capitalize(str: string): string {
    if (!str) return '';
    return str.charAt(0).toUpperCase() + str.slice(1).toLowerCase();
  }

  reverse(str: string): string {
    return str.split('').reverse().join('');
  }

  isPalindrome(str: string): boolean {
    const cleaned = str.toLowerCase().replace(/[^a-z0-9]/g, '');
    return cleaned === cleaned.split('').reverse().join('');
  }

  truncate(str: string, maxLength: number): string {
    if (str.length <= maxLength) return str;
    return str.substring(0, maxLength - 3) + '...';
  }

  countWords(str: string): number {
    return str.trim().split(/\s+/).filter(word => word.length > 0).length;
  }
}
```

**test/stringUtils.test.ts**:
```typescript
import { expect } from 'chai';
import { StringUtils } from '../src/stringUtils';

describe('StringUtils', () => {
  let stringUtils: StringUtils;

  before(() => {
    // Runs once before all tests
    stringUtils = new StringUtils();
  });

  describe('capitalize', () => {
    it('should capitalize first letter', () => {
      expect(stringUtils.capitalize('hello')).to.equal('Hello');
    });

    it('should lowercase remaining letters', () => {
      expect(stringUtils.capitalize('hELLO')).to.equal('Hello');
    });

    it('should handle empty string', () => {
      expect(stringUtils.capitalize('')).to.equal('');
    });

    it('should handle single character', () => {
      expect(stringUtils.capitalize('a')).to.equal('A');
    });
  });

  describe('reverse', () => {
    it('should reverse a string', () => {
      expect(stringUtils.reverse('hello')).to.equal('olleh');
    });

    it('should handle palindromes', () => {
      expect(stringUtils.reverse('racecar')).to.equal('racecar');
    });

    it('should handle empty string', () => {
      expect(stringUtils.reverse('')).to.equal('');
    });
  });

  describe('isPalindrome', () => {
    it('should detect palindromes', () => {
      expect(stringUtils.isPalindrome('racecar')).to.be.true;
    });

    it('should ignore case', () => {
      expect(stringUtils.isPalindrome('RaceCar')).to.be.true;
    });

    it('should ignore spaces and punctuation', () => {
      expect(stringUtils.isPalindrome('A man, a plan, a canal: Panama')).to.be.true;
    });

    it('should detect non-palindromes', () => {
      expect(stringUtils.isPalindrome('hello')).to.be.false;
    });
  });

  describe('truncate', () => {
    it('should truncate long strings', () => {
      const result = stringUtils.truncate('This is a very long string', 10);
      expect(result).to.equal('This is...');
      expect(result).to.have.lengthOf(10);
    });

    it('should not truncate short strings', () => {
      expect(stringUtils.truncate('Short', 10)).to.equal('Short');
    });

    it('should handle exact length', () => {
      expect(stringUtils.truncate('ExactLen', 8)).to.equal('ExactLen');
    });
  });

  describe('countWords', () => {
    it('should count words correctly', () => {
      expect(stringUtils.countWords('hello world')).to.equal(2);
    });

    it('should handle multiple spaces', () => {
      expect(stringUtils.countWords('hello   world')).to.equal(2);
    });

    it('should handle leading/trailing spaces', () => {
      expect(stringUtils.countWords('  hello world  ')).to.equal(2);
    });

    it('should handle empty string', () => {
      expect(stringUtils.countWords('')).to.equal(0);
    });

    it('should handle single word', () => {
      expect(stringUtils.countWords('hello')).to.equal(1);
    });
  });
});
```

### Async Tests with Mocha

**test/asyncOperations.test.ts**:
```typescript
import { expect } from 'chai';

class AsyncOperations {
  async delay(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }

  async fetchData(id: string): Promise<{ id: string; data: string }> {
    await this.delay(10);
    return { id, data: `Data for ${id}` };
  }

  async processItems(items: string[]): Promise<string[]> {
    return Promise.all(items.map(async (item) => {
      await this.delay(5);
      return item.toUpperCase();
    }));
  }
}

describe('AsyncOperations', () => {
  let operations: AsyncOperations;

  beforeEach(() => {
    operations = new AsyncOperations();
  });

  describe('fetchData', () => {
    it('should fetch data with async/await', async () => {
      const result = await operations.fetchData('123');
      expect(result).to.deep.equal({ id: '123', data: 'Data for 123' });
    });

    it('should fetch data with promises', () => {
      return operations.fetchData('456').then((result) => {
        expect(result.id).to.equal('456');
      });
    });
  });

  describe('processItems', () => {
    it('should process multiple items', async () => {
      const items = ['apple', 'banana', 'cherry'];
      const result = await operations.processItems(items);

      expect(result).to.deep.equal(['APPLE', 'BANANA', 'CHERRY']);
    });

    it('should handle empty array', async () => {
      const result = await operations.processItems([]);
      expect(result).to.be.an('array').that.is.empty;
    });
  });
});
```

## Pytest (Python)

### Setup

```bash
pip install pytest pytest-cov pytest-mock
```

**pytest.ini**:
```ini
[pytest]
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*
addopts =
    --cov=src
    --cov-report=html
    --cov-report=term-missing
    --cov-fail-under=80
    -v
```

### Basic Unit Tests

**src/calculator.py**:
```python
class Calculator:
    """A simple calculator class."""

    def add(self, a: float, b: float) -> float:
        """Add two numbers."""
        return a + b

    def subtract(self, a: float, b: float) -> float:
        """Subtract b from a."""
        return a - b

    def multiply(self, a: float, b: float) -> float:
        """Multiply two numbers."""
        return a * b

    def divide(self, a: float, b: float) -> float:
        """Divide a by b."""
        if b == 0:
            raise ValueError("Division by zero")
        return a / b

    def power(self, base: float, exponent: float) -> float:
        """Calculate base raised to exponent."""
        return base ** exponent

    def sqrt(self, n: float) -> float:
        """Calculate square root."""
        if n < 0:
            raise ValueError("Cannot calculate square root of negative number")
        return n ** 0.5
```

**tests/test_calculator.py**:
```python
import pytest
from src.calculator import Calculator


class TestCalculator:
    """Test suite for Calculator class."""

    @pytest.fixture
    def calculator(self):
        """Fixture to provide calculator instance."""
        return Calculator()

    def test_add_positive_numbers(self, calculator):
        """Test adding positive numbers."""
        assert calculator.add(2, 3) == 5

    def test_add_negative_numbers(self, calculator):
        """Test adding negative numbers."""
        assert calculator.add(-2, -3) == -5

    def test_add_mixed_numbers(self, calculator):
        """Test adding positive and negative numbers."""
        assert calculator.add(5, -3) == 2

    def test_add_with_zero(self, calculator):
        """Test adding with zero."""
        assert calculator.add(5, 0) == 5

    def test_add_decimals(self, calculator):
        """Test adding decimal numbers."""
        result = calculator.add(1.5, 2.3)
        assert abs(result - 3.8) < 0.0001

    def test_subtract(self, calculator):
        """Test subtraction."""
        assert calculator.subtract(5, 3) == 2

    def test_subtract_negative_result(self, calculator):
        """Test subtraction with negative result."""
        assert calculator.subtract(3, 5) == -2

    def test_multiply(self, calculator):
        """Test multiplication."""
        assert calculator.multiply(4, 5) == 20

    def test_multiply_by_zero(self, calculator):
        """Test multiplication by zero."""
        assert calculator.multiply(5, 0) == 0

    def test_multiply_negative(self, calculator):
        """Test multiplication with negative numbers."""
        assert calculator.multiply(-3, 4) == -12

    def test_divide(self, calculator):
        """Test division."""
        assert calculator.divide(10, 2) == 5

    def test_divide_by_zero_raises_error(self, calculator):
        """Test that division by zero raises ValueError."""
        with pytest.raises(ValueError, match="Division by zero"):
            calculator.divide(10, 0)

    def test_divide_decimal(self, calculator):
        """Test decimal division."""
        assert calculator.divide(5, 2) == 2.5

    def test_power(self, calculator):
        """Test power calculation."""
        assert calculator.power(2, 3) == 8

    def test_power_zero_exponent(self, calculator):
        """Test power with zero exponent."""
        assert calculator.power(5, 0) == 1

    def test_power_negative_exponent(self, calculator):
        """Test power with negative exponent."""
        assert calculator.power(2, -1) == 0.5

    def test_sqrt(self, calculator):
        """Test square root."""
        assert calculator.sqrt(9) == 3

    def test_sqrt_zero(self, calculator):
        """Test square root of zero."""
        assert calculator.sqrt(0) == 0

    def test_sqrt_negative_raises_error(self, calculator):
        """Test that sqrt of negative number raises ValueError."""
        with pytest.raises(ValueError, match="Cannot calculate square root"):
            calculator.sqrt(-1)


# Parametrized tests
class TestCalculatorParametrized:
    """Parametrized test cases for Calculator."""

    @pytest.fixture
    def calculator(self):
        return Calculator()

    @pytest.mark.parametrize("a,b,expected", [
        (2, 3, 5),
        (0, 0, 0),
        (-1, 1, 0),
        (100, 200, 300),
        (1.5, 2.5, 4.0),
    ])
    def test_add_parametrized(self, calculator, a, b, expected):
        """Test add with multiple parameter sets."""
        assert calculator.add(a, b) == expected

    @pytest.mark.parametrize("a,b,expected", [
        (2, 3, 6),
        (0, 5, 0),
        (-2, 3, -6),
        (10, -2, -20),
    ])
    def test_multiply_parametrized(self, calculator, a, b, expected):
        """Test multiply with multiple parameter sets."""
        assert calculator.multiply(a, b) == expected

    @pytest.mark.parametrize("base,exponent,expected", [
        (2, 0, 1),
        (2, 1, 2),
        (2, 3, 8),
        (5, 2, 25),
        (10, -1, 0.1),
    ])
    def test_power_parametrized(self, calculator, base, exponent, expected):
        """Test power with multiple parameter sets."""
        assert calculator.power(base, exponent) == expected
```

### Testing with Fixtures

**src/user_manager.py**:
```python
from typing import Dict, List, Optional
from dataclasses import dataclass


@dataclass
class User:
    """User data class."""
    id: str
    username: str
    email: str
    active: bool = True


class UserManager:
    """Manages user operations."""

    def __init__(self):
        self.users: Dict[str, User] = {}

    def create_user(self, id: str, username: str, email: str) -> User:
        """Create a new user."""
        if id in self.users:
            raise ValueError(f"User with id {id} already exists")

        if not email or '@' not in email:
            raise ValueError("Invalid email address")

        user = User(id=id, username=username, email=email)
        self.users[id] = user
        return user

    def get_user(self, id: str) -> Optional[User]:
        """Get user by id."""
        return self.users.get(id)

    def update_user(self, id: str, **kwargs) -> User:
        """Update user fields."""
        user = self.users.get(id)
        if not user:
            raise ValueError(f"User with id {id} not found")

        for key, value in kwargs.items():
            if hasattr(user, key):
                setattr(user, key, value)

        return user

    def delete_user(self, id: str) -> bool:
        """Delete user by id."""
        if id in self.users:
            del self.users[id]
            return True
        return False

    def list_active_users(self) -> List[User]:
        """List all active users."""
        return [user for user in self.users.values() if user.active]

    def count_users(self) -> int:
        """Count total users."""
        return len(self.users)
```

**tests/test_user_manager.py**:
```python
import pytest
from src.user_manager import UserManager, User


@pytest.fixture
def user_manager():
    """Provide a fresh UserManager instance."""
    return UserManager()


@pytest.fixture
def populated_user_manager():
    """Provide a UserManager with sample users."""
    manager = UserManager()
    manager.create_user('1', 'alice', 'alice@example.com')
    manager.create_user('2', 'bob', 'bob@example.com')
    manager.create_user('3', 'charlie', 'charlie@example.com')
    return manager


class TestUserManager:
    """Test suite for UserManager."""

    def test_create_user(self, user_manager):
        """Test creating a new user."""
        user = user_manager.create_user('1', 'alice', 'alice@example.com')

        assert user.id == '1'
        assert user.username == 'alice'
        assert user.email == 'alice@example.com'
        assert user.active is True

    def test_create_duplicate_user_raises_error(self, user_manager):
        """Test that creating duplicate user raises error."""
        user_manager.create_user('1', 'alice', 'alice@example.com')

        with pytest.raises(ValueError, match="already exists"):
            user_manager.create_user('1', 'bob', 'bob@example.com')

    def test_create_user_invalid_email(self, user_manager):
        """Test that invalid email raises error."""
        with pytest.raises(ValueError, match="Invalid email"):
            user_manager.create_user('1', 'alice', 'invalid-email')

    def test_get_user(self, populated_user_manager):
        """Test getting existing user."""
        user = populated_user_manager.get_user('1')

        assert user is not None
        assert user.username == 'alice'

    def test_get_nonexistent_user(self, user_manager):
        """Test getting non-existent user returns None."""
        user = user_manager.get_user('999')
        assert user is None

    def test_update_user(self, populated_user_manager):
        """Test updating user fields."""
        updated = populated_user_manager.update_user(
            '1',
            username='alice_updated',
            email='alice_new@example.com'
        )

        assert updated.username == 'alice_updated'
        assert updated.email == 'alice_new@example.com'

    def test_update_nonexistent_user_raises_error(self, user_manager):
        """Test updating non-existent user raises error."""
        with pytest.raises(ValueError, match="not found"):
            user_manager.update_user('999', username='test')

    def test_delete_user(self, populated_user_manager):
        """Test deleting user."""
        result = populated_user_manager.delete_user('1')

        assert result is True
        assert populated_user_manager.get_user('1') is None
        assert populated_user_manager.count_users() == 2

    def test_delete_nonexistent_user(self, user_manager):
        """Test deleting non-existent user returns False."""
        result = user_manager.delete_user('999')
        assert result is False

    def test_list_active_users(self, populated_user_manager):
        """Test listing active users."""
        # Deactivate one user
        populated_user_manager.update_user('2', active=False)

        active_users = populated_user_manager.list_active_users()

        assert len(active_users) == 2
        assert all(user.active for user in active_users)
        assert '2' not in [user.id for user in active_users]

    def test_count_users(self, populated_user_manager):
        """Test counting users."""
        assert populated_user_manager.count_users() == 3

        populated_user_manager.delete_user('1')
        assert populated_user_manager.count_users() == 2
```

## JUnit (Java)

### Setup

**pom.xml** (Maven):
```xml
<dependencies>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <version>5.10.0</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-core</artifactId>
        <version>5.5.0</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-junit-jupiter</artifactId>
        <version>5.5.0</version>
        <scope>test</scope>
    </dependency>
</dependencies>
```

### Basic Unit Tests

**src/main/java/com/example/Calculator.java**:
```java
package com.example;

public class Calculator {

    public int add(int a, int b) {
        return a + b;
    }

    public int subtract(int a, int b) {
        return a - b;
    }

    public int multiply(int a, int b) {
        return a * b;
    }

    public double divide(double a, double b) {
        if (b == 0) {
            throw new IllegalArgumentException("Division by zero");
        }
        return a / b;
    }

    public double power(double base, double exponent) {
        return Math.pow(base, exponent);
    }

    public boolean isPrime(int n) {
        if (n <= 1) return false;
        if (n <= 3) return true;
        if (n % 2 == 0 || n % 3 == 0) return false;

        for (int i = 5; i * i <= n; i += 6) {
            if (n % i == 0 || n % (i + 2) == 0) {
                return false;
            }
        }
        return true;
    }
}
```

**src/test/java/com/example/CalculatorTest.java**:
```java
package com.example;

import org.junit.jupiter.api.*;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.*;

@DisplayName("Calculator Tests")
class CalculatorTest {

    private Calculator calculator;

    @BeforeAll
    static void setupAll() {
        System.out.println("Starting Calculator tests");
    }

    @BeforeEach
    void setup() {
        calculator = new Calculator();
    }

    @AfterEach
    void tearDown() {
        calculator = null;
    }

    @AfterAll
    static void tearDownAll() {
        System.out.println("Finished Calculator tests");
    }

    @Nested
    @DisplayName("Addition Tests")
    class AdditionTests {

        @Test
        @DisplayName("Should add two positive numbers")
        void testAddPositiveNumbers() {
            assertEquals(5, calculator.add(2, 3));
        }

        @Test
        @DisplayName("Should add negative numbers")
        void testAddNegativeNumbers() {
            assertEquals(-5, calculator.add(-2, -3));
        }

        @Test
        @DisplayName("Should handle zero")
        void testAddWithZero() {
            assertEquals(5, calculator.add(5, 0));
            assertEquals(5, calculator.add(0, 5));
        }

        @ParameterizedTest
        @CsvSource({
            "1, 2, 3",
            "5, 5, 10",
            "-1, 1, 0",
            "100, 200, 300"
        })
        @DisplayName("Should add various number combinations")
        void testAddParametrized(int a, int b, int expected) {
            assertEquals(expected, calculator.add(a, b));
        }
    }

    @Nested
    @DisplayName("Subtraction Tests")
    class SubtractionTests {

        @Test
        void testSubtract() {
            assertEquals(2, calculator.subtract(5, 3));
        }

        @Test
        void testSubtractNegativeResult() {
            assertEquals(-2, calculator.subtract(3, 5));
        }
    }

    @Nested
    @DisplayName("Multiplication Tests")
    class MultiplicationTests {

        @Test
        void testMultiply() {
            assertEquals(20, calculator.multiply(4, 5));
        }

        @Test
        void testMultiplyByZero() {
            assertEquals(0, calculator.multiply(5, 0));
        }

        @Test
        void testMultiplyNegative() {
            assertEquals(-12, calculator.multiply(-3, 4));
        }
    }

    @Nested
    @DisplayName("Division Tests")
    class DivisionTests {

        @Test
        void testDivide() {
            assertEquals(5.0, calculator.divide(10, 2), 0.0001);
        }

        @Test
        @DisplayName("Should throw exception when dividing by zero")
        void testDivideByZero() {
            Exception exception = assertThrows(
                IllegalArgumentException.class,
                () -> calculator.divide(10, 0)
            );

            assertTrue(exception.getMessage().contains("Division by zero"));
        }

        @Test
        void testDivideDecimal() {
            assertEquals(2.5, calculator.divide(5, 2), 0.0001);
        }
    }

    @Nested
    @DisplayName("Power Tests")
    class PowerTests {

        @Test
        void testPower() {
            assertEquals(8.0, calculator.power(2, 3), 0.0001);
        }

        @Test
        void testPowerZeroExponent() {
            assertEquals(1.0, calculator.power(5, 0), 0.0001);
        }

        @Test
        void testPowerNegativeExponent() {
            assertEquals(0.5, calculator.power(2, -1), 0.0001);
        }
    }

    @Nested
    @DisplayName("Prime Number Tests")
    class PrimeTests {

        @ParameterizedTest
        @ValueSource(ints = {2, 3, 5, 7, 11, 13, 17, 19, 23, 29})
        @DisplayName("Should identify prime numbers")
        void testPrimeNumbers(int number) {
            assertTrue(calculator.isPrime(number));
        }

        @ParameterizedTest
        @ValueSource(ints = {0, 1, 4, 6, 8, 9, 10, 12, 15, 20})
        @DisplayName("Should identify non-prime numbers")
        void testNonPrimeNumbers(int number) {
            assertFalse(calculator.isPrime(number));
        }
    }
}
```

### Testing with Mocks

**src/main/java/com/example/UserService.java**:
```java
package com.example;

public interface UserService {
    User findById(String id);
    User save(User user);
    void delete(String id);
}
```

**src/main/java/com/example/User.java**:
```java
package com.example;

public class User {
    private String id;
    private String name;
    private String email;

    public User(String id, String name, String email) {
        this.id = id;
        this.name = name;
        this.email = email;
    }

    // Getters and setters
    public String getId() { return id; }
    public void setId(String id) { this.id = id; }

    public String getName() { return name; }
    public void setName(String name) { this.name = name; }

    public String getEmail() { return email; }
    public void setEmail(String email) { this.email = email; }
}
```

**src/main/java/com/example/OrderService.java**:
```java
package com.example;

import java.util.List;

public class OrderService {

    private final UserService userService;

    public OrderService(UserService userService) {
        this.userService = userService;
    }

    public Order createOrder(String userId, List<String> items, double total) {
        User user = userService.findById(userId);

        if (user == null) {
            throw new IllegalArgumentException("User not found");
        }

        return new Order(generateId(), userId, items, total);
    }

    public OrderWithUser getOrderWithUser(String orderId) {
        Order order = new Order(orderId, "123", List.of("item1", "item2"), 100.0);
        User user = userService.findById(order.getUserId());

        return new OrderWithUser(order, user.getName());
    }

    private String generateId() {
        return "ORD-" + System.currentTimeMillis();
    }
}

class Order {
    private String id;
    private String userId;
    private List<String> items;
    private double total;

    public Order(String id, String userId, List<String> items, double total) {
        this.id = id;
        this.userId = userId;
        this.items = items;
        this.total = total;
    }

    public String getId() { return id; }
    public String getUserId() { return userId; }
    public List<String> getItems() { return items; }
    public double getTotal() { return total; }
}

class OrderWithUser {
    private Order order;
    private String userName;

    public OrderWithUser(Order order, String userName) {
        this.order = order;
        this.userName = userName;
    }

    public Order getOrder() { return order; }
    public String getUserName() { return userName; }
}
```

**src/test/java/com/example/OrderServiceTest.java**:
```java
package com.example;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Arrays;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock
    private UserService userService;

    private OrderService orderService;

    @BeforeEach
    void setup() {
        orderService = new OrderService(userService);
    }

    @Test
    void testCreateOrderWithValidUser() {
        // Arrange
        String userId = "123";
        List<String> items = Arrays.asList("item1", "item2");
        double total = 100.0;

        User mockUser = new User(userId, "John Doe", "john@example.com");
        when(userService.findById(userId)).thenReturn(mockUser);

        // Act
        Order order = orderService.createOrder(userId, items, total);

        // Assert
        assertNotNull(order);
        assertEquals(userId, order.getUserId());
        assertEquals(items, order.getItems());
        assertEquals(total, order.getTotal());

        verify(userService, times(1)).findById(userId);
    }

    @Test
    void testCreateOrderWithInvalidUser() {
        // Arrange
        String userId = "invalid";
        List<String> items = Arrays.asList("item1");

        when(userService.findById(userId)).thenReturn(null);

        // Act & Assert
        Exception exception = assertThrows(
            IllegalArgumentException.class,
            () -> orderService.createOrder(userId, items, 50.0)
        );

        assertTrue(exception.getMessage().contains("User not found"));
        verify(userService).findById(userId);
    }

    @Test
    void testGetOrderWithUser() {
        // Arrange
        String orderId = "order123";
        User mockUser = new User("123", "John Doe", "john@example.com");

        when(userService.findById("123")).thenReturn(mockUser);

        // Act
        OrderWithUser result = orderService.getOrderWithUser(orderId);

        // Assert
        assertNotNull(result);
        assertEquals("John Doe", result.getUserName());
        assertEquals(orderId, result.getOrder().getId());

        verify(userService).findById("123");
    }
}
```

## Mocking Strategies

### Manual Mocks

**Manual mock implementation**:
```typescript
// src/__mocks__/userService.ts
export class UserService {
  private mockUsers = new Map([
    ['1', { id: '1', name: 'Alice', email: 'alice@example.com' }],
    ['2', { id: '2', name: 'Bob', email: 'bob@example.com' }]
  ]);

  async fetchUser(id: string) {
    return this.mockUsers.get(id) || null;
  }

  async createUser(name: string, email: string) {
    const id = String(this.mockUsers.size + 1);
    const user = { id, name, email };
    this.mockUsers.set(id, user);
    return user;
  }
}
```

### Spy Functions

```typescript
describe('Function Spies', () => {
  it('should track function calls', () => {
    const mockCallback = jest.fn(x => x * 2);

    [1, 2, 3].forEach(mockCallback);

    expect(mockCallback).toHaveBeenCalledTimes(3);
    expect(mockCallback).toHaveBeenCalledWith(1);
    expect(mockCallback).toHaveBeenCalledWith(2);
    expect(mockCallback).toHaveBeenCalledWith(3);
    expect(mockCallback.mock.results[0].value).toBe(2);
  });

  it('should mock return values', () => {
    const mock = jest.fn();

    mock
      .mockReturnValueOnce('first')
      .mockReturnValueOnce('second')
      .mockReturnValue('default');

    expect(mock()).toBe('first');
    expect(mock()).toBe('second');
    expect(mock()).toBe('default');
    expect(mock()).toBe('default');
  });
});
```

### Partial Mocks

```typescript
// src/api.ts
export const api = {
  fetchUser: async (id: string) => {
    const response = await fetch(`/api/users/${id}`);
    return response.json();
  },

  fetchPosts: async (userId: string) => {
    const response = await fetch(`/api/users/${userId}/posts`);
    return response.json();
  }
};

// src/__tests__/api.test.ts
import { api } from '../api';

jest.mock('../api', () => ({
  ...jest.requireActual('../api'),
  fetchUser: jest.fn()
}));

describe('Partial API Mock', () => {
  it('should mock only fetchUser', async () => {
    const mockFetchUser = api.fetchUser as jest.Mock;
    mockFetchUser.mockResolvedValue({ id: '1', name: 'Alice' });

    const user = await api.fetchUser('1');
    expect(user.name).toBe('Alice');
    expect(mockFetchUser).toHaveBeenCalled();
  });
});
```

## Best Practices

### 1. Test Organization

```typescript
describe('Feature', () => {
  describe('Subfeature', () => {
    it('should behave in specific way', () => {
      // Arrange
      const input = setupInput();

      // Act
      const result = performAction(input);

      // Assert
      expect(result).toBe(expectedOutput);
    });
  });
});
```

### 2. Test Naming

```typescript
// Good
it('should throw error when email is invalid', () => {});
it('should return user data when ID exists', () => {});

// Bad
it('test1', () => {});
it('works', () => {});
```

### 3. DRY with Fixtures

```typescript
describe('UserManager', () => {
  let userManager: UserManager;
  let testUser: User;

  beforeEach(() => {
    userManager = new UserManager();
    testUser = {
      id: '1',
      name: 'Test User',
      email: 'test@example.com'
    };
  });

  // Tests use userManager and testUser
});
```

### 4. Avoid Test Interdependence

```typescript
// Bad - tests depend on each other
describe('Bad', () => {
  let userId: string;

  it('creates user', () => {
    userId = createUser(); // Affects next test
  });

  it('updates user', () => {
    updateUser(userId); // Depends on previous test
  });
});

// Good - tests are independent
describe('Good', () => {
  it('creates user', () => {
    const userId = createUser();
    expect(userId).toBeDefined();
  });

  it('updates user', () => {
    const userId = createUser(); // Own setup
    updateUser(userId);
    // Assert
  });
});
```

### 5. Test Coverage Goals

```json
{
  "jest": {
    "coverageThreshold": {
      "global": {
        "branches": 80,
        "functions": 80,
        "lines": 80,
        "statements": 80
      }
    }
  }
}
```

### 6. Mock External Dependencies

```typescript
// Mock external API calls
jest.mock('axios');
const mockedAxios = axios as jest.Mocked<typeof axios>;

it('should fetch data from API', async () => {
  mockedAxios.get.mockResolvedValue({ data: { id: 1 } });

  const result = await fetchData();

  expect(result.id).toBe(1);
  expect(mockedAxios.get).toHaveBeenCalledWith('/api/data');
});
```

### 7. Test Edge Cases

```typescript
describe('Edge Cases', () => {
  it('handles empty string', () => {});
  it('handles null values', () => {});
  it('handles undefined', () => {});
  it('handles very large numbers', () => {});
  it('handles special characters', () => {});
  it('handles concurrent operations', () => {});
});
```

## Running Tests

### Jest
```bash
# Run all tests
npm test

# Watch mode
npm test -- --watch

# Coverage
npm test -- --coverage

# Specific file
npm test calculator.test.ts
```

### Mocha
```bash
# Run all tests
npm test

# Specific file
mocha test/calculator.test.ts

# Watch mode
mocha --watch
```

### Pytest
```bash
# Run all tests
pytest

# Specific file
pytest tests/test_calculator.py

# Specific test
pytest tests/test_calculator.py::TestCalculator::test_add

# Coverage
pytest --cov=src --cov-report=html
```

### JUnit
```bash
# Maven
mvn test

# Gradle
./gradlew test

# Specific test
mvn test -Dtest=CalculatorTest
```
