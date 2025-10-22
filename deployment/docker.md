# Docker Guide

Comprehensive guide to containerizing applications with Docker, including Dockerfile best practices, multi-stage builds, optimization techniques, and security considerations.

## Table of Contents

- [Getting Started](#getting-started)
- [Dockerfile Basics](#dockerfile-basics)
- [Multi-Stage Builds](#multi-stage-builds)
- [Language-Specific Examples](#language-specific-examples)
- [Optimization Techniques](#optimization-techniques)
- [Security Best Practices](#security-best-practices)
- [Docker Compose](#docker-compose)
- [Build and Push](#build-and-push)
- [Advanced Patterns](#advanced-patterns)

## Getting Started

### Install Docker

```bash
# Linux
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Add user to docker group
sudo usermod -aG docker $USER

# Start Docker
sudo systemctl start docker
sudo systemctl enable docker

# Verify installation
docker --version
docker run hello-world
```

### Basic Docker Commands

```bash
# Build image
docker build -t myapp:latest .

# Run container
docker run -d -p 8080:8080 --name myapp myapp:latest

# List running containers
docker ps

# List all containers
docker ps -a

# View logs
docker logs myapp
docker logs -f myapp  # Follow logs

# Execute command in container
docker exec -it myapp /bin/sh

# Stop container
docker stop myapp

# Remove container
docker rm myapp

# Remove image
docker rmi myapp:latest

# Prune unused resources
docker system prune -a
```

## Dockerfile Basics

### Simple Node.js Dockerfile

```dockerfile
# Use official Node.js image
FROM node:18-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production

# Copy application code
COPY . .

# Expose port
EXPOSE 3000

# Set environment variable
ENV NODE_ENV=production

# Start application
CMD ["node", "index.js"]
```

### Dockerfile Instructions

```dockerfile
# FROM - Base image
FROM node:18-alpine

# LABEL - Add metadata
LABEL maintainer="you@example.com"
LABEL version="1.0"
LABEL description="My application"

# ARG - Build-time variables
ARG NODE_VERSION=18
ARG BUILD_DATE

# ENV - Environment variables
ENV NODE_ENV=production
ENV PORT=3000

# WORKDIR - Set working directory
WORKDIR /app

# COPY - Copy files from host to container
COPY package*.json ./
COPY src/ ./src/

# ADD - Copy and extract archives
ADD https://example.com/file.tar.gz /tmp/

# RUN - Execute commands during build
RUN npm install
RUN apt-get update && apt-get install -y curl

# EXPOSE - Document port
EXPOSE 3000

# VOLUME - Create mount point
VOLUME /data

# USER - Set user for subsequent instructions
USER node

# CMD - Default command (can be overridden)
CMD ["node", "index.js"]

# ENTRYPOINT - Configure container as executable
ENTRYPOINT ["docker-entrypoint.sh"]

# HEALTHCHECK - Check container health
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
  CMD curl -f http://localhost:3000/health || exit 1
```

## Multi-Stage Builds

### Node.js Multi-Stage Build

```dockerfile
# Stage 1: Build
FROM node:18-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install all dependencies (including devDependencies)
RUN npm ci

# Copy source code
COPY . .

# Build application
RUN npm run build

# Run tests
RUN npm test

# Stage 2: Production
FROM node:18-alpine

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install only production dependencies
RUN npm ci --only=production

# Copy built artifacts from builder stage
COPY --from=builder /app/dist ./dist

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

# Change ownership
RUN chown -R nodejs:nodejs /app

# Switch to non-root user
USER nodejs

# Expose port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD node healthcheck.js

# Start application
CMD ["node", "dist/index.js"]
```

### Go Multi-Stage Build

```dockerfile
# Stage 1: Build
FROM golang:1.21-alpine AS builder

WORKDIR /app

# Copy go mod files
COPY go.mod go.sum ./

# Download dependencies
RUN go mod download

# Copy source code
COPY . .

# Build binary
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o main .

# Stage 2: Production
FROM alpine:latest

# Install ca-certificates for HTTPS
RUN apk --no-cache add ca-certificates

WORKDIR /root/

# Copy binary from builder
COPY --from=builder /app/main .

# Expose port
EXPOSE 8080

# Run binary
CMD ["./main"]
```

### Python Multi-Stage Build

```dockerfile
# Stage 1: Builder
FROM python:3.11-slim AS builder

WORKDIR /app

# Install build dependencies
RUN apt-get update && \
    apt-get install -y --no-install-recommends gcc && \
    rm -rf /var/lib/apt/lists/*

# Copy requirements
COPY requirements.txt .

# Install Python dependencies in virtual environment
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
RUN pip install --no-cache-dir -r requirements.txt

# Stage 2: Production
FROM python:3.11-slim

WORKDIR /app

# Copy virtual environment from builder
COPY --from=builder /opt/venv /opt/venv

# Copy application code
COPY . .

# Set PATH to use virtual environment
ENV PATH="/opt/venv/bin:$PATH"
ENV PYTHONUNBUFFERED=1

# Create non-root user
RUN useradd -m -u 1000 appuser && \
    chown -R appuser:appuser /app

USER appuser

EXPOSE 8000

CMD ["python", "app.py"]
```

## Language-Specific Examples

### React/Vite Application

```dockerfile
# Stage 1: Build
FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

# Stage 2: Production with Nginx
FROM nginx:alpine

# Copy nginx configuration
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Copy built assets
COPY --from=builder /app/dist /usr/share/nginx/html

# Expose port
EXPOSE 80

# Start nginx
CMD ["nginx", "-g", "daemon off;"]
```

```nginx
# nginx.conf
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # Cache static assets
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;

    # Gzip compression
    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_types text/plain text/css text/xml text/javascript application/javascript application/xml+rss application/json;
}
```

### Java Spring Boot

```dockerfile
# Stage 1: Build
FROM maven:3.9-eclipse-temurin-17 AS builder

WORKDIR /app

# Copy pom.xml
COPY pom.xml .

# Download dependencies
RUN mvn dependency:go-offline

# Copy source code
COPY src ./src

# Build application
RUN mvn clean package -DskipTests

# Stage 2: Production
FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

# Copy JAR from builder
COPY --from=builder /app/target/*.jar app.jar

# Create non-root user
RUN addgroup -S spring && adduser -S spring -G spring
USER spring:spring

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

### .NET Application

```dockerfile
# Stage 1: Build
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS builder

WORKDIR /app

# Copy csproj and restore
COPY *.csproj ./
RUN dotnet restore

# Copy everything else and build
COPY . ./
RUN dotnet publish -c Release -o out

# Stage 2: Production
FROM mcr.microsoft.com/dotnet/aspnet:8.0

WORKDIR /app

# Copy build artifacts
COPY --from=builder /app/out .

EXPOSE 80

ENTRYPOINT ["dotnet", "MyApp.dll"]
```

### Ruby on Rails

```dockerfile
# Stage 1: Builder
FROM ruby:3.2-alpine AS builder

WORKDIR /app

# Install dependencies
RUN apk add --no-cache build-base postgresql-dev nodejs yarn

# Copy Gemfile
COPY Gemfile Gemfile.lock ./
RUN bundle install --jobs 4 --retry 3

# Copy package files
COPY package.json yarn.lock ./
RUN yarn install --frozen-lockfile

# Copy application code
COPY . .

# Precompile assets
RUN bundle exec rails assets:precompile

# Stage 2: Production
FROM ruby:3.2-alpine

WORKDIR /app

# Install runtime dependencies
RUN apk add --no-cache postgresql-client nodejs tzdata

# Copy gems from builder
COPY --from=builder /usr/local/bundle /usr/local/bundle

# Copy application and assets
COPY --from=builder /app /app

# Create user
RUN addgroup -g 1000 rails && \
    adduser -D -u 1000 -G rails rails && \
    chown -R rails:rails /app

USER rails

EXPOSE 3000

CMD ["bundle", "exec", "rails", "server", "-b", "0.0.0.0"]
```

## Optimization Techniques

### Layer Caching

```dockerfile
# Bad - Changes to any file invalidate cache
FROM node:18-alpine
COPY . .
RUN npm install

# Good - Leverage layer caching
FROM node:18-alpine
WORKDIR /app

# Copy only package files first
COPY package*.json ./
RUN npm ci

# Copy source code last
COPY . .
```

### Minimize Layers

```dockerfile
# Bad - Multiple RUN commands create multiple layers
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get install -y wget
RUN rm -rf /var/lib/apt/lists/*

# Good - Combine commands into single layer
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl wget && \
    rm -rf /var/lib/apt/lists/*
```

### Use .dockerignore

```
# .dockerignore
node_modules
npm-debug.log
.git
.gitignore
README.md
.env
.env.local
.vscode
.idea
*.md
.DS_Store
coverage
.next
dist
build
*.log
```

### Optimize Image Size

```dockerfile
# Use Alpine images (smaller)
FROM node:18-alpine  # ~170MB
# instead of
FROM node:18  # ~900MB

# Remove unnecessary files
RUN apt-get update && \
    apt-get install -y --no-install-recommends package && \
    rm -rf /var/lib/apt/lists/*

# Use npm ci instead of npm install
RUN npm ci --only=production

# Remove dev dependencies
RUN npm prune --production
```

### Build Arguments for Flexibility

```dockerfile
ARG NODE_VERSION=18
FROM node:${NODE_VERSION}-alpine

ARG BUILD_ENV=production
ENV NODE_ENV=${BUILD_ENV}

ARG PORT=3000
EXPOSE ${PORT}
```

```bash
# Build with custom arguments
docker build \
  --build-arg NODE_VERSION=20 \
  --build-arg BUILD_ENV=staging \
  --build-arg PORT=8080 \
  -t myapp:latest .
```

## Security Best Practices

### Use Non-Root User

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

# Change file ownership
RUN chown -R nodejs:nodejs /app

# Switch to non-root user
USER nodejs

EXPOSE 3000

CMD ["node", "index.js"]
```

### Scan for Vulnerabilities

```bash
# Scan image with Trivy
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy:latest image myapp:latest

# Scan with Docker Scout
docker scout cves myapp:latest

# Scan with Snyk
snyk container test myapp:latest
```

### Use Official Base Images

```dockerfile
# Good - Official image
FROM node:18-alpine

# Better - Specify digest for immutability
FROM node:18-alpine@sha256:abc123...

# Avoid - Unknown source
FROM randomuser/node:latest
```

### Minimize Attack Surface

```dockerfile
FROM node:18-alpine

# Install only necessary packages
RUN apk add --no-cache dumb-init

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production && \
    npm cache clean --force

COPY . .

# Remove unnecessary files
RUN rm -rf .git .github tests *.md

# Use dumb-init to handle signals properly
ENTRYPOINT ["dumb-init", "--"]

USER node

CMD ["node", "index.js"]
```

### Health Checks

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 3000

# Add health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
  CMD node healthcheck.js

CMD ["node", "index.js"]
```

```javascript
// healthcheck.js
const http = require('http');

const options = {
  host: 'localhost',
  port: 3000,
  path: '/health',
  timeout: 2000
};

const request = http.request(options, (res) => {
  console.log(`STATUS: ${res.statusCode}`);
  process.exit(res.statusCode === 200 ? 0 : 1);
});

request.on('error', (err) => {
  console.error('ERROR:', err);
  process.exit(1);
});

request.end();
```

### Secrets Management

```dockerfile
# Never do this - hardcoded secrets
ENV API_KEY=secret123
ENV DATABASE_PASSWORD=password

# Good - Use build secrets (BuildKit)
# Build with: docker build --secret id=apikey,src=.apikey -t myapp .
RUN --mount=type=secret,id=apikey \
    API_KEY=$(cat /run/secrets/apikey) && \
    echo "API Key configured"

# Runtime - Pass via environment variables
# docker run -e API_KEY=$API_KEY myapp
```

## Docker Compose

### Basic Compose File

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://postgres:password@db:5432/myapp
    depends_on:
      - db
      - redis
    restart: unless-stopped
    networks:
      - app-network

  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
      - POSTGRES_DB=myapp
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - app-network
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    command: redis-server --appendonly yes
    volumes:
      - redis-data:/data
    networks:
      - app-network
    restart: unless-stopped

volumes:
  postgres-data:
  redis-data:

networks:
  app-network:
    driver: bridge
```

### Production Compose Setup

```yaml
# docker-compose.yml
version: '3.8'

services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    depends_on:
      - app
    networks:
      - frontend
      - backend
    restart: always

  app:
    build:
      context: .
      dockerfile: Dockerfile
      args:
        - NODE_ENV=production
    environment:
      - NODE_ENV=production
      - DATABASE_URL=${DATABASE_URL}
      - REDIS_URL=${REDIS_URL}
    env_file:
      - .env.production
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    networks:
      - backend
    restart: always
    deploy:
      replicas: 3
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M

  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_USER=${DB_USER}
      - POSTGRES_PASSWORD=${DB_PASSWORD}
      - POSTGRES_DB=${DB_NAME}
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    networks:
      - backend
    restart: always
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER}"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    command: redis-server --requirepass ${REDIS_PASSWORD}
    volumes:
      - redis-data:/data
    networks:
      - backend
    restart: always
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 3

volumes:
  postgres-data:
    driver: local
  redis-data:
    driver: local

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true
```

### Compose Commands

```bash
# Start services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down

# Stop and remove volumes
docker-compose down -v

# Rebuild images
docker-compose build

# Scale service
docker-compose up -d --scale app=3

# Execute command in service
docker-compose exec app sh

# View running services
docker-compose ps
```

## Build and Push

### Build and Tag

```bash
# Build image
docker build -t myapp:latest .

# Build with tag
docker build -t myapp:1.0.0 .

# Build with multiple tags
docker build -t myapp:latest -t myapp:1.0.0 .

# Build for specific platform
docker build --platform linux/amd64 -t myapp:latest .

# Build with BuildKit
DOCKER_BUILDKIT=1 docker build -t myapp:latest .

# Build with cache from registry
docker build \
  --cache-from myregistry/myapp:latest \
  -t myapp:latest .
```

### Push to Registry

```bash
# Docker Hub
docker login
docker tag myapp:latest username/myapp:latest
docker push username/myapp:latest

# AWS ECR
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin 123456789012.dkr.ecr.us-east-1.amazonaws.com

docker tag myapp:latest 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:latest
docker push 123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp:latest

# Google Container Registry
gcloud auth configure-docker
docker tag myapp:latest gcr.io/project-id/myapp:latest
docker push gcr.io/project-id/myapp:latest

# Azure Container Registry
az acr login --name myregistry
docker tag myapp:latest myregistry.azurecr.io/myapp:latest
docker push myregistry.azurecr.io/myapp:latest
```

## Advanced Patterns

### Development with Hot Reload

```dockerfile
# Dockerfile.dev
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "run", "dev"]
```

```yaml
# docker-compose.dev.yml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile.dev
    ports:
      - "3000:3000"
    volumes:
      - .:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
```

### Conditional Build Steps

```dockerfile
ARG BUILD_ENV=production

FROM node:18-alpine

WORKDIR /app

COPY package*.json ./

# Install dependencies based on environment
RUN if [ "$BUILD_ENV" = "production" ]; then \
      npm ci --only=production; \
    else \
      npm install; \
    fi

COPY . .

# Run build only in production
RUN if [ "$BUILD_ENV" = "production" ]; then \
      npm run build; \
    fi

EXPOSE 3000

CMD ["npm", "start"]
```

### Multi-Architecture Builds

```bash
# Create buildx builder
docker buildx create --name mybuilder --use

# Build for multiple platforms
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t myapp:latest \
  --push .
```

## Related Documentation

- [Kubernetes Guide](kubernetes.md)
- [AWS Deployment](aws.md)
- [GCP Deployment](gcp.md)
- [Azure Deployment](azure.md)
- [GitHub Actions CI/CD](../cicd/github-actions.md)
