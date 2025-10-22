# Integration Testing

Comprehensive guide to integration testing including API testing, database testing, and end-to-end testing with production-ready examples.

## Table of Contents

- [Overview](#overview)
- [API Testing](#api-testing)
- [Database Testing](#database-testing)
- [E2E Testing with Cypress](#e2e-testing-with-cypress)
- [E2E Testing with Playwright](#e2e-testing-with-playwright)
- [Best Practices](#best-practices)

## Overview

Integration testing validates that different parts of your application work together correctly. Unlike unit tests that test components in isolation, integration tests verify interactions between services, databases, APIs, and external systems.

### Key Concepts

1. **API Testing**: Validate REST/GraphQL endpoints
2. **Database Testing**: Test database operations and transactions
3. **E2E Testing**: Simulate real user workflows
4. **Service Integration**: Test communication between services
5. **External Dependencies**: Mock or test against real external services

## API Testing

### Setup with Supertest (Node.js/Express)

```bash
npm install --save-dev supertest @types/supertest express jest
```

**src/app.ts**:
```typescript
import express, { Express, Request, Response } from 'express';

export interface User {
  id: string;
  name: string;
  email: string;
}

export class App {
  public app: Express;
  private users: Map<string, User> = new Map();

  constructor() {
    this.app = express();
    this.app.use(express.json());
    this.setupRoutes();
  }

  private setupRoutes() {
    // Health check
    this.app.get('/health', (req: Request, res: Response) => {
      res.json({ status: 'ok', timestamp: new Date().toISOString() });
    });

    // Get all users
    this.app.get('/api/users', (req: Request, res: Response) => {
      const users = Array.from(this.users.values());
      res.json({ users, count: users.length });
    });

    // Get user by ID
    this.app.get('/api/users/:id', (req: Request, res: Response) => {
      const user = this.users.get(req.params.id);
      if (!user) {
        return res.status(404).json({ error: 'User not found' });
      }
      res.json(user);
    });

    // Create user
    this.app.post('/api/users', (req: Request, res: Response) => {
      const { name, email } = req.body;

      if (!name || !email) {
        return res.status(400).json({ error: 'Name and email are required' });
      }

      if (!email.includes('@')) {
        return res.status(400).json({ error: 'Invalid email format' });
      }

      const id = Math.random().toString(36).substr(2, 9);
      const user: User = { id, name, email };
      this.users.set(id, user);

      res.status(201).json(user);
    });

    // Update user
    this.app.put('/api/users/:id', (req: Request, res: Response) => {
      const user = this.users.get(req.params.id);
      if (!user) {
        return res.status(404).json({ error: 'User not found' });
      }

      const { name, email } = req.body;
      const updated = { ...user, ...(name && { name }), ...(email && { email }) };
      this.users.set(req.params.id, updated);

      res.json(updated);
    });

    // Delete user
    this.app.delete('/api/users/:id', (req: Request, res: Response) => {
      const deleted = this.users.delete(req.params.id);
      if (!deleted) {
        return res.status(404).json({ error: 'User not found' });
      }
      res.status(204).send();
    });

    // Search users
    this.app.get('/api/users/search', (req: Request, res: Response) => {
      const { q } = req.query;
      if (!q) {
        return res.status(400).json({ error: 'Query parameter q is required' });
      }

      const query = String(q).toLowerCase();
      const results = Array.from(this.users.values()).filter(user =>
        user.name.toLowerCase().includes(query) ||
        user.email.toLowerCase().includes(query)
      );

      res.json({ results, count: results.length });
    });
  }

  public clearUsers() {
    this.users.clear();
  }
}
```

**src/__tests__/api.integration.test.ts**:
```typescript
import request from 'supertest';
import { App } from '../app';

describe('API Integration Tests', () => {
  let app: App;

  beforeEach(() => {
    app = new App();
  });

  afterEach(() => {
    app.clearUsers();
  });

  describe('Health Check', () => {
    it('should return health status', async () => {
      const response = await request(app.app)
        .get('/health')
        .expect(200);

      expect(response.body).toHaveProperty('status', 'ok');
      expect(response.body).toHaveProperty('timestamp');
    });
  });

  describe('User CRUD Operations', () => {
    describe('POST /api/users', () => {
      it('should create a new user', async () => {
        const userData = {
          name: 'John Doe',
          email: 'john@example.com'
        };

        const response = await request(app.app)
          .post('/api/users')
          .send(userData)
          .expect(201);

        expect(response.body).toMatchObject(userData);
        expect(response.body.id).toBeDefined();
      });

      it('should return 400 for missing name', async () => {
        const response = await request(app.app)
          .post('/api/users')
          .send({ email: 'john@example.com' })
          .expect(400);

        expect(response.body.error).toContain('required');
      });

      it('should return 400 for invalid email', async () => {
        const response = await request(app.app)
          .post('/api/users')
          .send({ name: 'John', email: 'invalid-email' })
          .expect(400);

        expect(response.body.error).toContain('Invalid email');
      });

      it('should validate content-type', async () => {
        await request(app.app)
          .post('/api/users')
          .set('Content-Type', 'application/json')
          .send({ name: 'John', email: 'john@example.com' })
          .expect(201);
      });
    });

    describe('GET /api/users', () => {
      it('should return empty list initially', async () => {
        const response = await request(app.app)
          .get('/api/users')
          .expect(200);

        expect(response.body.users).toEqual([]);
        expect(response.body.count).toBe(0);
      });

      it('should return all users', async () => {
        // Create users
        await request(app.app).post('/api/users').send({
          name: 'John',
          email: 'john@example.com'
        });
        await request(app.app).post('/api/users').send({
          name: 'Jane',
          email: 'jane@example.com'
        });

        const response = await request(app.app)
          .get('/api/users')
          .expect(200);

        expect(response.body.users).toHaveLength(2);
        expect(response.body.count).toBe(2);
      });
    });

    describe('GET /api/users/:id', () => {
      it('should return user by id', async () => {
        const createResponse = await request(app.app)
          .post('/api/users')
          .send({ name: 'John', email: 'john@example.com' });

        const userId = createResponse.body.id;

        const response = await request(app.app)
          .get(`/api/users/${userId}`)
          .expect(200);

        expect(response.body.id).toBe(userId);
        expect(response.body.name).toBe('John');
      });

      it('should return 404 for non-existent user', async () => {
        const response = await request(app.app)
          .get('/api/users/nonexistent')
          .expect(404);

        expect(response.body.error).toContain('not found');
      });
    });

    describe('PUT /api/users/:id', () => {
      it('should update user', async () => {
        const createResponse = await request(app.app)
          .post('/api/users')
          .send({ name: 'John', email: 'john@example.com' });

        const userId = createResponse.body.id;

        const response = await request(app.app)
          .put(`/api/users/${userId}`)
          .send({ name: 'John Updated' })
          .expect(200);

        expect(response.body.name).toBe('John Updated');
        expect(response.body.email).toBe('john@example.com');
      });

      it('should return 404 for non-existent user', async () => {
        await request(app.app)
          .put('/api/users/nonexistent')
          .send({ name: 'Test' })
          .expect(404);
      });
    });

    describe('DELETE /api/users/:id', () => {
      it('should delete user', async () => {
        const createResponse = await request(app.app)
          .post('/api/users')
          .send({ name: 'John', email: 'john@example.com' });

        const userId = createResponse.body.id;

        await request(app.app)
          .delete(`/api/users/${userId}`)
          .expect(204);

        await request(app.app)
          .get(`/api/users/${userId}`)
          .expect(404);
      });
    });
  });

  describe('User Workflows', () => {
    it('should complete full CRUD workflow', async () => {
      // Create
      const createResponse = await request(app.app)
        .post('/api/users')
        .send({ name: 'John', email: 'john@example.com' })
        .expect(201);

      const userId = createResponse.body.id;

      // Read
      await request(app.app)
        .get(`/api/users/${userId}`)
        .expect(200);

      // Update
      await request(app.app)
        .put(`/api/users/${userId}`)
        .send({ name: 'John Updated' })
        .expect(200);

      // Delete
      await request(app.app)
        .delete(`/api/users/${userId}`)
        .expect(204);

      // Verify deletion
      await request(app.app)
        .get(`/api/users/${userId}`)
        .expect(404);
    });
  });
});
```

### REST API Testing with Python (requests + pytest)

```bash
pip install pytest requests pytest-asyncio httpx
```

**app.py** (FastAPI):
```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, EmailStr
from typing import List, Optional
from uuid import uuid4

app = FastAPI()

class User(BaseModel):
    id: Optional[str] = None
    name: str
    email: EmailStr

class UserStore:
    def __init__(self):
        self.users = {}

    def create(self, name: str, email: str) -> User:
        user_id = str(uuid4())
        user = User(id=user_id, name=name, email=email)
        self.users[user_id] = user
        return user

    def get(self, user_id: str) -> Optional[User]:
        return self.users.get(user_id)

    def list_all(self) -> List[User]:
        return list(self.users.values())

    def update(self, user_id: str, name: Optional[str], email: Optional[str]) -> User:
        user = self.users.get(user_id)
        if not user:
            raise HTTPException(status_code=404, detail="User not found")

        if name:
            user.name = name
        if email:
            user.email = email

        return user

    def delete(self, user_id: str) -> bool:
        if user_id in self.users:
            del self.users[user_id]
            return True
        return False

store = UserStore()

@app.get("/health")
async def health():
    return {"status": "ok"}

@app.post("/api/users", response_model=User, status_code=201)
async def create_user(user: User):
    return store.create(user.name, user.email)

@app.get("/api/users", response_model=List[User])
async def list_users():
    return store.list_all()

@app.get("/api/users/{user_id}", response_model=User)
async def get_user(user_id: str):
    user = store.get(user_id)
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    return user

@app.put("/api/users/{user_id}", response_model=User)
async def update_user(user_id: str, user: User):
    return store.update(user_id, user.name, user.email)

@app.delete("/api/users/{user_id}", status_code=204)
async def delete_user(user_id: str):
    if not store.delete(user_id):
        raise HTTPException(status_code=404, detail="User not found")
```

**tests/test_api_integration.py**:
```python
import pytest
from fastapi.testclient import TestClient
from app import app, store


@pytest.fixture
def client():
    """Provide test client."""
    return TestClient(app)


@pytest.fixture(autouse=True)
def reset_store():
    """Reset store before each test."""
    store.users.clear()
    yield
    store.users.clear()


class TestAPIIntegration:
    """API integration tests."""

    def test_health_check(self, client):
        """Test health endpoint."""
        response = client.get("/health")
        assert response.status_code == 200
        assert response.json() == {"status": "ok"}

    def test_create_user(self, client):
        """Test creating a user."""
        user_data = {"name": "John Doe", "email": "john@example.com"}

        response = client.post("/api/users", json=user_data)

        assert response.status_code == 201
        data = response.json()
        assert data["name"] == user_data["name"]
        assert data["email"] == user_data["email"]
        assert "id" in data

    def test_create_user_invalid_email(self, client):
        """Test creating user with invalid email."""
        user_data = {"name": "John", "email": "invalid-email"}

        response = client.post("/api/users", json=user_data)

        assert response.status_code == 422

    def test_get_all_users(self, client):
        """Test getting all users."""
        # Create users
        client.post("/api/users", json={"name": "John", "email": "john@example.com"})
        client.post("/api/users", json={"name": "Jane", "email": "jane@example.com"})

        response = client.get("/api/users")

        assert response.status_code == 200
        users = response.json()
        assert len(users) == 2

    def test_get_user_by_id(self, client):
        """Test getting user by ID."""
        # Create user
        create_response = client.post(
            "/api/users",
            json={"name": "John", "email": "john@example.com"}
        )
        user_id = create_response.json()["id"]

        # Get user
        response = client.get(f"/api/users/{user_id}")

        assert response.status_code == 200
        data = response.json()
        assert data["id"] == user_id
        assert data["name"] == "John"

    def test_get_nonexistent_user(self, client):
        """Test getting non-existent user."""
        response = client.get("/api/users/nonexistent")
        assert response.status_code == 404

    def test_update_user(self, client):
        """Test updating user."""
        # Create user
        create_response = client.post(
            "/api/users",
            json={"name": "John", "email": "john@example.com"}
        )
        user_id = create_response.json()["id"]

        # Update user
        response = client.put(
            f"/api/users/{user_id}",
            json={"name": "John Updated", "email": "john@example.com"}
        )

        assert response.status_code == 200
        data = response.json()
        assert data["name"] == "John Updated"

    def test_delete_user(self, client):
        """Test deleting user."""
        # Create user
        create_response = client.post(
            "/api/users",
            json={"name": "John", "email": "john@example.com"}
        )
        user_id = create_response.json()["id"]

        # Delete user
        response = client.delete(f"/api/users/{user_id}")
        assert response.status_code == 204

        # Verify deletion
        get_response = client.get(f"/api/users/{user_id}")
        assert get_response.status_code == 404

    def test_full_crud_workflow(self, client):
        """Test complete CRUD workflow."""
        # Create
        create_response = client.post(
            "/api/users",
            json={"name": "John", "email": "john@example.com"}
        )
        assert create_response.status_code == 201
        user_id = create_response.json()["id"]

        # Read
        get_response = client.get(f"/api/users/{user_id}")
        assert get_response.status_code == 200

        # Update
        update_response = client.put(
            f"/api/users/{user_id}",
            json={"name": "John Updated", "email": "john@example.com"}
        )
        assert update_response.status_code == 200

        # Delete
        delete_response = client.delete(f"/api/users/{user_id}")
        assert delete_response.status_code == 204

        # Verify
        final_get = client.get(f"/api/users/{user_id}")
        assert final_get.status_code == 404
```

## Database Testing

### Setup with PostgreSQL and TypeORM

```bash
npm install --save-dev @testcontainers/postgresql pg typeorm
```

**src/entity/User.entity.ts**:
```typescript
import { Entity, PrimaryGeneratedColumn, Column, CreateDateColumn, UpdateDateColumn } from 'typeorm';

@Entity('users')
export class User {
  @PrimaryGeneratedColumn('uuid')
  id!: string;

  @Column({ type: 'varchar', length: 255 })
  name!: string;

  @Column({ type: 'varchar', length: 255, unique: true })
  email!: string;

  @Column({ type: 'boolean', default: true })
  active!: boolean;

  @CreateDateColumn()
  createdAt!: Date;

  @UpdateDateColumn()
  updatedAt!: Date;
}
```

**src/repository/UserRepository.ts**:
```typescript
import { Repository } from 'typeorm';
import { User } from '../entity/User.entity';

export class UserRepository {
  constructor(private repository: Repository<User>) {}

  async create(name: string, email: string): Promise<User> {
    const user = this.repository.create({ name, email });
    return await this.repository.save(user);
  }

  async findById(id: string): Promise<User | null> {
    return await this.repository.findOne({ where: { id } });
  }

  async findByEmail(email: string): Promise<User | null> {
    return await this.repository.findOne({ where: { email } });
  }

  async findAll(): Promise<User[]> {
    return await this.repository.find();
  }

  async findActive(): Promise<User[]> {
    return await this.repository.find({ where: { active: true } });
  }

  async update(id: string, updates: Partial<User>): Promise<User | null> {
    await this.repository.update(id, updates);
    return await this.findById(id);
  }

  async delete(id: string): Promise<boolean> {
    const result = await this.repository.delete(id);
    return result.affected !== 0;
  }

  async count(): Promise<number> {
    return await this.repository.count();
  }
}
```

**src/__tests__/database.integration.test.ts**:
```typescript
import { DataSource } from 'typeorm';
import { PostgreSqlContainer, StartedPostgreSqlContainer } from '@testcontainers/postgresql';
import { User } from '../entity/User.entity';
import { UserRepository } from '../repository/UserRepository';

describe('Database Integration Tests', () => {
  let container: StartedPostgreSqlContainer;
  let dataSource: DataSource;
  let userRepository: UserRepository;

  beforeAll(async () => {
    // Start PostgreSQL container
    container = await new PostgreSqlContainer('postgres:15-alpine').start();

    // Create data source
    dataSource = new DataSource({
      type: 'postgres',
      host: container.getHost(),
      port: container.getPort(),
      username: container.getUsername(),
      password: container.getPassword(),
      database: container.getDatabase(),
      entities: [User],
      synchronize: true,
      logging: false
    });

    await dataSource.initialize();
    userRepository = new UserRepository(dataSource.getRepository(User));
  }, 60000);

  afterAll(async () => {
    await dataSource.destroy();
    await container.stop();
  });

  beforeEach(async () => {
    // Clean database before each test
    await dataSource.getRepository(User).clear();
  });

  describe('User CRUD Operations', () => {
    it('should create user', async () => {
      const user = await userRepository.create('John Doe', 'john@example.com');

      expect(user.id).toBeDefined();
      expect(user.name).toBe('John Doe');
      expect(user.email).toBe('john@example.com');
      expect(user.active).toBe(true);
      expect(user.createdAt).toBeInstanceOf(Date);
    });

    it('should enforce unique email constraint', async () => {
      await userRepository.create('John', 'john@example.com');

      await expect(
        userRepository.create('Jane', 'john@example.com')
      ).rejects.toThrow();
    });

    it('should find user by id', async () => {
      const created = await userRepository.create('John', 'john@example.com');
      const found = await userRepository.findById(created.id);

      expect(found).toBeDefined();
      expect(found?.id).toBe(created.id);
      expect(found?.name).toBe('John');
    });

    it('should find user by email', async () => {
      await userRepository.create('John', 'john@example.com');
      const found = await userRepository.findByEmail('john@example.com');

      expect(found).toBeDefined();
      expect(found?.email).toBe('john@example.com');
    });

    it('should return null for non-existent user', async () => {
      const found = await userRepository.findById('nonexistent-id');
      expect(found).toBeNull();
    });

    it('should find all users', async () => {
      await userRepository.create('John', 'john@example.com');
      await userRepository.create('Jane', 'jane@example.com');
      await userRepository.create('Bob', 'bob@example.com');

      const users = await userRepository.findAll();
      expect(users).toHaveLength(3);
    });

    it('should find only active users', async () => {
      const user1 = await userRepository.create('John', 'john@example.com');
      await userRepository.create('Jane', 'jane@example.com');

      // Deactivate one user
      await userRepository.update(user1.id, { active: false });

      const activeUsers = await userRepository.findActive();
      expect(activeUsers).toHaveLength(1);
      expect(activeUsers[0].email).toBe('jane@example.com');
    });

    it('should update user', async () => {
      const user = await userRepository.create('John', 'john@example.com');

      const updated = await userRepository.update(user.id, {
        name: 'John Updated',
        active: false
      });

      expect(updated?.name).toBe('John Updated');
      expect(updated?.active).toBe(false);
      expect(updated?.updatedAt.getTime()).toBeGreaterThan(user.updatedAt.getTime());
    });

    it('should delete user', async () => {
      const user = await userRepository.create('John', 'john@example.com');

      const deleted = await userRepository.delete(user.id);
      expect(deleted).toBe(true);

      const found = await userRepository.findById(user.id);
      expect(found).toBeNull();
    });

    it('should count users', async () => {
      expect(await userRepository.count()).toBe(0);

      await userRepository.create('John', 'john@example.com');
      await userRepository.create('Jane', 'jane@example.com');

      expect(await userRepository.count()).toBe(2);
    });
  });

  describe('Database Transactions', () => {
    it('should rollback on error', async () => {
      const queryRunner = dataSource.createQueryRunner();
      await queryRunner.connect();
      await queryRunner.startTransaction();

      try {
        const repo = new UserRepository(queryRunner.manager.getRepository(User));

        await repo.create('John', 'john@example.com');
        await repo.create('Jane', 'jane@example.com');

        // Simulate error
        throw new Error('Simulated error');
      } catch (error) {
        await queryRunner.rollbackTransaction();
      } finally {
        await queryRunner.release();
      }

      // Verify no users were created
      const count = await userRepository.count();
      expect(count).toBe(0);
    });

    it('should commit successful transaction', async () => {
      const queryRunner = dataSource.createQueryRunner();
      await queryRunner.connect();
      await queryRunner.startTransaction();

      try {
        const repo = new UserRepository(queryRunner.manager.getRepository(User));

        await repo.create('John', 'john@example.com');
        await repo.create('Jane', 'jane@example.com');

        await queryRunner.commitTransaction();
      } catch (error) {
        await queryRunner.rollbackTransaction();
      } finally {
        await queryRunner.release();
      }

      const count = await userRepository.count();
      expect(count).toBe(2);
    });
  });
});
```

### Database Testing with Python (SQLAlchemy + PostgreSQL)

```python
import pytest
from sqlalchemy import create_engine, Column, String, Boolean, DateTime
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker, Session
from datetime import datetime
import uuid

Base = declarative_base()

class User(Base):
    __tablename__ = 'users'

    id = Column(String, primary_key=True, default=lambda: str(uuid.uuid4()))
    name = Column(String(255), nullable=False)
    email = Column(String(255), unique=True, nullable=False)
    active = Column(Boolean, default=True)
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)

class UserRepository:
    def __init__(self, session: Session):
        self.session = session

    def create(self, name: str, email: str) -> User:
        user = User(name=name, email=email)
        self.session.add(user)
        self.session.commit()
        self.session.refresh(user)
        return user

    def find_by_id(self, user_id: str) -> User | None:
        return self.session.query(User).filter(User.id == user_id).first()

    def find_by_email(self, email: str) -> User | None:
        return self.session.query(User).filter(User.email == email).first()

    def find_all(self) -> list[User]:
        return self.session.query(User).all()

    def update(self, user_id: str, **kwargs) -> User | None:
        user = self.find_by_id(user_id)
        if not user:
            return None

        for key, value in kwargs.items():
            setattr(user, key, value)

        self.session.commit()
        self.session.refresh(user)
        return user

    def delete(self, user_id: str) -> bool:
        user = self.find_by_id(user_id)
        if user:
            self.session.delete(user)
            self.session.commit()
            return True
        return False

@pytest.fixture(scope='session')
def engine():
    """Create test database engine."""
    # Use SQLite for testing
    engine = create_engine('sqlite:///:memory:', echo=False)
    Base.metadata.create_all(engine)
    yield engine
    engine.dispose()

@pytest.fixture
def db_session(engine):
    """Create database session."""
    Session = sessionmaker(bind=engine)
    session = Session()
    yield session
    session.rollback()
    session.close()

    # Clean all tables
    for table in reversed(Base.metadata.sorted_tables):
        session.execute(table.delete())
    session.commit()

@pytest.fixture
def user_repo(db_session):
    """Provide user repository."""
    return UserRepository(db_session)

class TestDatabaseIntegration:
    """Database integration tests."""

    def test_create_user(self, user_repo):
        """Test creating user."""
        user = user_repo.create('John Doe', 'john@example.com')

        assert user.id is not None
        assert user.name == 'John Doe'
        assert user.email == 'john@example.com'
        assert user.active is True

    def test_find_by_id(self, user_repo):
        """Test finding user by ID."""
        created = user_repo.create('John', 'john@example.com')
        found = user_repo.find_by_id(created.id)

        assert found is not None
        assert found.id == created.id

    def test_find_by_email(self, user_repo):
        """Test finding user by email."""
        user_repo.create('John', 'john@example.com')
        found = user_repo.find_by_email('john@example.com')

        assert found is not None
        assert found.email == 'john@example.com'

    def test_update_user(self, user_repo):
        """Test updating user."""
        user = user_repo.create('John', 'john@example.com')
        updated = user_repo.update(user.id, name='John Updated')

        assert updated.name == 'John Updated'

    def test_delete_user(self, user_repo):
        """Test deleting user."""
        user = user_repo.create('John', 'john@example.com')
        deleted = user_repo.delete(user.id)

        assert deleted is True
        assert user_repo.find_by_id(user.id) is None
```

## E2E Testing with Cypress

### Setup

```bash
npm install --save-dev cypress @cypress/webpack-preprocessor
```

**cypress.config.ts**:
```typescript
import { defineConfig } from 'cypress';

export default defineConfig({
  e2e: {
    baseUrl: 'http://localhost:3000',
    setupNodeEvents(on, config) {
      // implement node event listeners here
    },
    video: false,
    screenshotOnRunFailure: true,
    viewportWidth: 1280,
    viewportHeight: 720
  }
});
```

**cypress/e2e/user-management.cy.ts**:
```typescript
describe('User Management E2E Tests', () => {
  beforeEach(() => {
    // Reset database state
    cy.request('POST', 'http://localhost:3000/api/test/reset');
    cy.visit('/');
  });

  describe('User Registration', () => {
    it('should register a new user', () => {
      cy.get('[data-cy=register-button]').click();

      cy.get('[data-cy=name-input]').type('John Doe');
      cy.get('[data-cy=email-input]').type('john@example.com');
      cy.get('[data-cy=password-input]').type('SecurePass123!');
      cy.get('[data-cy=submit-button]').click();

      cy.url().should('include', '/dashboard');
      cy.get('[data-cy=welcome-message]').should('contain', 'Welcome, John Doe');
    });

    it('should show validation errors', () => {
      cy.get('[data-cy=register-button]').click();
      cy.get('[data-cy=submit-button]').click();

      cy.get('[data-cy=name-error]').should('be.visible');
      cy.get('[data-cy=email-error]').should('be.visible');
    });

    it('should prevent duplicate email registration', () => {
      // Create user via API
      cy.request('POST', 'http://localhost:3000/api/users', {
        name: 'Existing User',
        email: 'existing@example.com',
        password: 'password123'
      });

      // Try to register with same email
      cy.get('[data-cy=register-button]').click();
      cy.get('[data-cy=email-input]').type('existing@example.com');
      cy.get('[data-cy=name-input]').type('New User');
      cy.get('[data-cy=password-input]').type('password123');
      cy.get('[data-cy=submit-button]').click();

      cy.get('[data-cy=error-message]').should('contain', 'Email already exists');
    });
  });

  describe('User Login', () => {
    beforeEach(() => {
      // Create test user
      cy.request('POST', 'http://localhost:3000/api/users', {
        name: 'Test User',
        email: 'test@example.com',
        password: 'TestPass123!'
      });
    });

    it('should login with valid credentials', () => {
      cy.get('[data-cy=login-button]').click();
      cy.get('[data-cy=email-input]').type('test@example.com');
      cy.get('[data-cy=password-input]').type('TestPass123!');
      cy.get('[data-cy=submit-button]').click();

      cy.url().should('include', '/dashboard');
      cy.get('[data-cy=user-menu]').should('contain', 'Test User');
    });

    it('should reject invalid credentials', () => {
      cy.get('[data-cy=login-button]').click();
      cy.get('[data-cy=email-input]').type('test@example.com');
      cy.get('[data-cy=password-input]').type('wrongpassword');
      cy.get('[data-cy=submit-button]').click();

      cy.get('[data-cy=error-message]').should('contain', 'Invalid credentials');
    });

    it('should persist session', () => {
      cy.get('[data-cy=login-button]').click();
      cy.get('[data-cy=email-input]').type('test@example.com');
      cy.get('[data-cy=password-input]').type('TestPass123!');
      cy.get('[data-cy=submit-button]').click();

      // Reload page
      cy.reload();

      // Should still be logged in
      cy.url().should('include', '/dashboard');
    });
  });

  describe('User Profile Management', () => {
    beforeEach(() => {
      // Login
      cy.request('POST', 'http://localhost:3000/api/auth/login', {
        email: 'test@example.com',
        password: 'TestPass123!'
      }).then((response) => {
        window.localStorage.setItem('token', response.body.token);
      });

      cy.visit('/profile');
    });

    it('should display user profile', () => {
      cy.get('[data-cy=profile-name]').should('contain', 'Test User');
      cy.get('[data-cy=profile-email]').should('contain', 'test@example.com');
    });

    it('should update user profile', () => {
      cy.get('[data-cy=edit-button]').click();
      cy.get('[data-cy=name-input]').clear().type('Updated Name');
      cy.get('[data-cy=save-button]').click();

      cy.get('[data-cy=success-message]').should('be.visible');
      cy.get('[data-cy=profile-name]').should('contain', 'Updated Name');
    });

    it('should change password', () => {
      cy.get('[data-cy=change-password-button]').click();
      cy.get('[data-cy=current-password]').type('TestPass123!');
      cy.get('[data-cy=new-password]').type('NewPass123!');
      cy.get('[data-cy=confirm-password]').type('NewPass123!');
      cy.get('[data-cy=submit-button]').click();

      cy.get('[data-cy=success-message]').should('contain', 'Password updated');
    });
  });

  describe('User Workflows', () => {
    it('should complete full user journey', () => {
      // Register
      cy.get('[data-cy=register-button]').click();
      cy.get('[data-cy=name-input]').type('Journey User');
      cy.get('[data-cy=email-input]').type('journey@example.com');
      cy.get('[data-cy=password-input]').type('Password123!');
      cy.get('[data-cy=submit-button]').click();

      // Verify dashboard
      cy.url().should('include', '/dashboard');

      // Navigate to profile
      cy.get('[data-cy=user-menu]').click();
      cy.get('[data-cy=profile-link]').click();

      // Update profile
      cy.get('[data-cy=edit-button]').click();
      cy.get('[data-cy=bio-input]').type('This is my bio');
      cy.get('[data-cy=save-button]').click();

      // Logout
      cy.get('[data-cy=user-menu]').click();
      cy.get('[data-cy=logout-button]').click();

      cy.url().should('eq', Cypress.config().baseUrl + '/');
    });
  });
});
```

**cypress/support/commands.ts**:
```typescript
declare namespace Cypress {
  interface Chainable {
    login(email: string, password: string): Chainable<void>;
    createUser(name: string, email: string, password: string): Chainable<void>;
    resetDatabase(): Chainable<void>;
  }
}

Cypress.Commands.add('login', (email: string, password: string) => {
  cy.request('POST', 'http://localhost:3000/api/auth/login', {
    email,
    password
  }).then((response) => {
    window.localStorage.setItem('token', response.body.token);
  });
});

Cypress.Commands.add('createUser', (name: string, email: string, password: string) => {
  cy.request('POST', 'http://localhost:3000/api/users', {
    name,
    email,
    password
  });
});

Cypress.Commands.add('resetDatabase', () => {
  cy.request('POST', 'http://localhost:3000/api/test/reset');
});
```

## E2E Testing with Playwright

### Setup

```bash
npm install --save-dev @playwright/test
npx playwright install
```

**playwright.config.ts**:
```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests/e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure'
  },
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] }
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] }
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] }
    }
  ],
  webServer: {
    command: 'npm run start',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI
  }
});
```

**tests/e2e/user-management.spec.ts**:
```typescript
import { test, expect, Page } from '@playwright/test';

test.describe('User Management E2E Tests', () => {
  test.beforeEach(async ({ page }) => {
    // Reset database
    await page.request.post('http://localhost:3000/api/test/reset');
    await page.goto('/');
  });

  test.describe('User Registration', () => {
    test('should register new user', async ({ page }) => {
      await page.getByRole('button', { name: 'Register' }).click();

      await page.getByLabel('Name').fill('John Doe');
      await page.getByLabel('Email').fill('john@example.com');
      await page.getByLabel('Password').fill('SecurePass123!');
      await page.getByRole('button', { name: 'Submit' }).click();

      await expect(page).toHaveURL(/.*dashboard/);
      await expect(page.getByText('Welcome, John Doe')).toBeVisible();
    });

    test('should show validation errors for empty form', async ({ page }) => {
      await page.getByRole('button', { name: 'Register' }).click();
      await page.getByRole('button', { name: 'Submit' }).click();

      await expect(page.getByText('Name is required')).toBeVisible();
      await expect(page.getByText('Email is required')).toBeVisible();
    });

    test('should prevent duplicate email', async ({ page, request }) => {
      // Create existing user
      await request.post('http://localhost:3000/api/users', {
        data: {
          name: 'Existing User',
          email: 'existing@example.com',
          password: 'password123'
        }
      });

      await page.getByRole('button', { name: 'Register' }).click();
      await page.getByLabel('Name').fill('New User');
      await page.getByLabel('Email').fill('existing@example.com');
      await page.getByLabel('Password').fill('password123');
      await page.getByRole('button', { name: 'Submit' }).click();

      await expect(page.getByText('Email already exists')).toBeVisible();
    });
  });

  test.describe('User Login', () => {
    test.beforeEach(async ({ request }) => {
      // Create test user
      await request.post('http://localhost:3000/api/users', {
        data: {
          name: 'Test User',
          email: 'test@example.com',
          password: 'TestPass123!'
        }
      });
    });

    test('should login with valid credentials', async ({ page }) => {
      await page.getByRole('button', { name: 'Login' }).click();
      await page.getByLabel('Email').fill('test@example.com');
      await page.getByLabel('Password').fill('TestPass123!');
      await page.getByRole('button', { name: 'Submit' }).click();

      await expect(page).toHaveURL(/.*dashboard/);
      await expect(page.getByText('Test User')).toBeVisible();
    });

    test('should reject invalid credentials', async ({ page }) => {
      await page.getByRole('button', { name: 'Login' }).click();
      await page.getByLabel('Email').fill('test@example.com');
      await page.getByLabel('Password').fill('wrongpassword');
      await page.getByRole('button', { name: 'Submit' }).click();

      await expect(page.getByText('Invalid credentials')).toBeVisible();
    });

    test('should persist session across page reload', async ({ page }) => {
      await page.getByRole('button', { name: 'Login' }).click();
      await page.getByLabel('Email').fill('test@example.com');
      await page.getByLabel('Password').fill('TestPass123!');
      await page.getByRole('button', { name: 'Submit' }).click();

      await page.reload();
      await expect(page).toHaveURL(/.*dashboard/);
    });
  });

  test.describe('Parallel User Actions', () => {
    test('should handle concurrent user registrations', async ({ context }) => {
      const page1 = await context.newPage();
      const page2 = await context.newPage();

      await page1.goto('/');
      await page2.goto('/');

      // Register users in parallel
      await Promise.all([
        registerUser(page1, 'User One', 'user1@example.com', 'pass123'),
        registerUser(page2, 'User Two', 'user2@example.com', 'pass123')
      ]);

      await expect(page1).toHaveURL(/.*dashboard/);
      await expect(page2).toHaveURL(/.*dashboard/);
    });
  });
});

async function registerUser(page: Page, name: string, email: string, password: string) {
  await page.getByRole('button', { name: 'Register' }).click();
  await page.getByLabel('Name').fill(name);
  await page.getByLabel('Email').fill(email);
  await page.getByLabel('Password').fill(password);
  await page.getByRole('button', { name: 'Submit' }).click();
}
```

**tests/e2e/fixtures.ts**:
```typescript
import { test as base } from '@playwright/test';

type TestFixtures = {
  authenticatedPage: Page;
};

export const test = base.extend<TestFixtures>({
  authenticatedPage: async ({ page, request }, use) => {
    // Create and login user
    await request.post('http://localhost:3000/api/users', {
      data: {
        name: 'Test User',
        email: 'test@example.com',
        password: 'TestPass123!'
      }
    });

    const loginResponse = await request.post('http://localhost:3000/api/auth/login', {
      data: {
        email: 'test@example.com',
        password: 'TestPass123!'
      }
    });

    const { token } = await loginResponse.json();

    await page.goto('/');
    await page.evaluate((token) => {
      localStorage.setItem('token', token);
    }, token);

    await use(page);
  }
});

export { expect } from '@playwright/test';
```

## Best Practices

### 1. Test Data Management

```typescript
// Use factories for test data
class UserFactory {
  static create(overrides = {}): User {
    return {
      id: uuid(),
      name: 'Test User',
      email: `test-${Date.now()}@example.com`,
      createdAt: new Date(),
      ...overrides
    };
  }

  static createMany(count: number): User[] {
    return Array.from({ length: count }, () => this.create());
  }
}
```

### 2. Clean Database State

```typescript
beforeEach(async () => {
  await database.clean(); // Clean all tables
});

afterAll(async () => {
  await database.disconnect();
});
```

### 3. Use Test Containers

```typescript
// Isolated database for each test run
const container = await new PostgreSqlContainer().start();
```

### 4. API Test Patterns

```typescript
// Arrange-Act-Assert pattern
it('should create resource', async () => {
  // Arrange
  const data = { name: 'Test' };

  // Act
  const response = await request(app).post('/api/resource').send(data);

  // Assert
  expect(response.status).toBe(201);
  expect(response.body.name).toBe('Test');
});
```

### 5. E2E Test Selectors

```typescript
// Use data-testid attributes
<button data-testid="submit-button">Submit</button>

// In tests
await page.getByTestId('submit-button').click();
```

### 6. Retry Logic

```typescript
test.describe.configure({ retries: 2 });

test('flaky test', async ({ page }) => {
  // Test that might need retries
});
```

### 7. Test Isolation

```typescript
// Each test should be independent
test('test A', async () => {
  const user = await createTestUser();
  // Test with user
  await cleanup(user);
});

test('test B', async () => {
  const user = await createTestUser();
  // Test with user
  await cleanup(user);
});
```

## Running Integration Tests

```bash
# API Tests
npm run test:integration

# Database Tests
npm run test:db

# E2E Tests with Cypress
npm run cypress:run

# E2E Tests with Playwright
npm run playwright test

# All integration tests
npm run test:all
```
