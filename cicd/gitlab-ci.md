# GitLab CI/CD Guide

Comprehensive guide to building CI/CD pipelines with GitLab CI/CD, including stages, jobs, artifacts, and deployment strategies.

## Table of Contents

- [Getting Started](#getting-started)
- [Pipeline Syntax](#pipeline-syntax)
- [Stages and Jobs](#stages-and-jobs)
- [Artifacts and Caching](#artifacts-and-caching)
- [Docker Integration](#docker-integration)
- [Testing Pipelines](#testing-pipelines)
- [Deployment Pipelines](#deployment-pipelines)
- [Advanced Features](#advanced-features)
- [GitLab Runner](#gitlab-runner)
- [Best Practices](#best-practices)

## Getting Started

### Basic Pipeline Structure

```yaml
# .gitlab-ci.yml
stages:
  - build
  - test
  - deploy

build-job:
  stage: build
  script:
    - echo "Building the application"
    - npm install
    - npm run build

test-job:
  stage: test
  script:
    - echo "Running tests"
    - npm test

deploy-job:
  stage: deploy
  script:
    - echo "Deploying application"
```

### Pipeline Configuration Location

The pipeline configuration file must be named `.gitlab-ci.yml` and placed in the root of your repository.

## Pipeline Syntax

### Global Configuration

```yaml
# .gitlab-ci.yml
default:
  image: node:18-alpine
  before_script:
    - echo "Starting job"
  after_script:
    - echo "Job completed"
  retry:
    max: 2
    when:
      - runner_system_failure
      - stuck_or_timeout_failure

variables:
  NODE_ENV: "production"
  POSTGRES_DB: "test_db"
  POSTGRES_USER: "test_user"
  POSTGRES_PASSWORD: "test_password"

stages:
  - build
  - test
  - deploy

include:
  - local: '/templates/security.yml'
  - template: Security/SAST.gitlab-ci.yml
```

### Job Configuration

```yaml
job-name:
  stage: build
  image: node:18
  services:
    - postgres:15
  variables:
    DATABASE_URL: "postgresql://user:pass@postgres:5432/db"
  before_script:
    - npm install
  script:
    - npm run build
    - npm test
  after_script:
    - echo "Cleanup"
  artifacts:
    paths:
      - dist/
    expire_in: 1 week
  cache:
    key: ${CI_COMMIT_REF_SLUG}
    paths:
      - node_modules/
  only:
    - main
    - develop
  except:
    - tags
  tags:
    - docker
  when: on_success
  allow_failure: false
  timeout: 1h
  retry:
    max: 2
```

## Stages and Jobs

### Multi-Stage Pipeline

```yaml
# .gitlab-ci.yml
stages:
  - build
  - test
  - security
  - deploy
  - cleanup

variables:
  NODE_VERSION: "18"

# Build Stage
build:
  stage: build
  image: node:${NODE_VERSION}-alpine
  script:
    - npm ci
    - npm run build
  artifacts:
    paths:
      - dist/
      - node_modules/
    expire_in: 1 day
  cache:
    key: ${CI_COMMIT_REF_SLUG}
    paths:
      - node_modules/
  only:
    - branches
    - merge_requests

# Test Stage
test:unit:
  stage: test
  image: node:${NODE_VERSION}-alpine
  dependencies:
    - build
  script:
    - npm run test:unit
  coverage: '/Lines\s*:\s*(\d+\.\d+)%/'
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml
      junit: junit.xml

test:integration:
  stage: test
  image: node:${NODE_VERSION}-alpine
  services:
    - name: postgres:15
      alias: postgres
    - name: redis:7
      alias: redis
  variables:
    POSTGRES_DB: test_db
    POSTGRES_USER: test_user
    POSTGRES_PASSWORD: test_password
    DATABASE_URL: "postgresql://test_user:test_password@postgres:5432/test_db"
    REDIS_URL: "redis://redis:6379"
  dependencies:
    - build
  script:
    - npm run test:integration
  artifacts:
    reports:
      junit: junit-integration.xml

# Security Stage
security:sast:
  stage: security
  image: returntocorp/semgrep
  script:
    - semgrep --config=auto --json --output=sast-report.json .
  artifacts:
    reports:
      sast: sast-report.json
  allow_failure: true

security:dependency:
  stage: security
  image: node:${NODE_VERSION}-alpine
  script:
    - npm audit --audit-level=moderate
  allow_failure: true

# Deploy Stage
deploy:staging:
  stage: deploy
  image: alpine:latest
  before_script:
    - apk add --no-cache curl
  script:
    - echo "Deploying to staging"
    - curl -X POST $STAGING_WEBHOOK_URL
  environment:
    name: staging
    url: https://staging.example.com
  only:
    - develop

deploy:production:
  stage: deploy
  image: alpine:latest
  before_script:
    - apk add --no-cache curl
  script:
    - echo "Deploying to production"
    - curl -X POST $PRODUCTION_WEBHOOK_URL
  environment:
    name: production
    url: https://example.com
    on_stop: stop:production
  only:
    - main
  when: manual

stop:production:
  stage: deploy
  image: alpine:latest
  script:
    - echo "Stopping production deployment"
  environment:
    name: production
    action: stop
  when: manual
  only:
    - main

# Cleanup Stage
cleanup:
  stage: cleanup
  script:
    - echo "Cleaning up temporary files"
  when: always
```

## Artifacts and Caching

### Artifacts

```yaml
# Artifacts configuration
build:
  stage: build
  script:
    - npm run build
  artifacts:
    # Paths to include
    paths:
      - dist/
      - build/
      - coverage/

    # Exclude patterns
    exclude:
      - dist/**/*.map

    # Expiration time
    expire_in: 1 week

    # Make artifacts available on failure
    when: always

    # Artifact reports
    reports:
      junit: junit.xml
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml
      dotenv: build.env

    # Artifact name
    name: "$CI_JOB_NAME-$CI_COMMIT_REF_SLUG"

test:
  stage: test
  dependencies:
    - build  # Download artifacts from build job
  script:
    - npm test
```

### Caching

```yaml
# Cache configuration
variables:
  CACHE_VERSION: "v1"

cache:
  # Cache key
  key:
    files:
      - package-lock.json
    prefix: ${CACHE_VERSION}

  # Cache paths
  paths:
    - node_modules/
    - .npm/

  # Cache policy
  policy: pull-push

build:
  stage: build
  cache:
    key: ${CI_COMMIT_REF_SLUG}
    paths:
      - node_modules/
    policy: pull-push
  script:
    - npm ci
    - npm run build

test:
  stage: test
  cache:
    key: ${CI_COMMIT_REF_SLUG}
    paths:
      - node_modules/
    policy: pull
  script:
    - npm test
```

### Download Artifacts from Different Pipeline

```yaml
job:
  stage: test
  script:
    - echo "Using artifacts from another pipeline"
  needs:
    - project: group/project
      job: build
      ref: main
      artifacts: true
```

## Docker Integration

### Docker-in-Docker (DinD)

```yaml
# .gitlab-ci.yml
variables:
  DOCKER_HOST: tcp://docker:2376
  DOCKER_TLS_CERTDIR: "/certs"
  DOCKER_TLS_VERIFY: 1
  DOCKER_CERT_PATH: "$DOCKER_TLS_CERTDIR/client"

build-docker:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  before_script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .
    - docker tag $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA $CI_REGISTRY_IMAGE:latest
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
    - docker push $CI_REGISTRY_IMAGE:latest
  only:
    - main
```

### Build and Push to Multiple Registries

```yaml
docker:build:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  variables:
    IMAGE_NAME: myapp
    IMAGE_TAG: $CI_COMMIT_SHORT_SHA
  before_script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - docker login -u $DOCKERHUB_USER -p $DOCKERHUB_PASSWORD
    - echo $GCP_SERVICE_KEY | docker login -u _json_key --password-stdin https://gcr.io
  script:
    # Build image
    - docker build -t $IMAGE_NAME:$IMAGE_TAG .

    # Tag for GitLab Registry
    - docker tag $IMAGE_NAME:$IMAGE_TAG $CI_REGISTRY_IMAGE:$IMAGE_TAG
    - docker tag $IMAGE_NAME:$IMAGE_TAG $CI_REGISTRY_IMAGE:latest

    # Tag for Docker Hub
    - docker tag $IMAGE_NAME:$IMAGE_TAG $DOCKERHUB_USER/$IMAGE_NAME:$IMAGE_TAG
    - docker tag $IMAGE_NAME:$IMAGE_TAG $DOCKERHUB_USER/$IMAGE_NAME:latest

    # Tag for GCR
    - docker tag $IMAGE_NAME:$IMAGE_TAG gcr.io/$GCP_PROJECT_ID/$IMAGE_NAME:$IMAGE_TAG
    - docker tag $IMAGE_NAME:$IMAGE_TAG gcr.io/$GCP_PROJECT_ID/$IMAGE_NAME:latest

    # Push to all registries
    - docker push $CI_REGISTRY_IMAGE:$IMAGE_TAG
    - docker push $CI_REGISTRY_IMAGE:latest
    - docker push $DOCKERHUB_USER/$IMAGE_NAME:$IMAGE_TAG
    - docker push $DOCKERHUB_USER/$IMAGE_NAME:latest
    - docker push gcr.io/$GCP_PROJECT_ID/$IMAGE_NAME:$IMAGE_TAG
    - docker push gcr.io/$GCP_PROJECT_ID/$IMAGE_NAME:latest
  only:
    - main
```

### Multi-Architecture Build

```yaml
docker:multiarch:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  before_script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
    - docker run --privileged --rm tonistiigi/binfmt --install all
    - docker buildx create --use --name builder
  script:
    - |
      docker buildx build \
        --platform linux/amd64,linux/arm64 \
        --tag $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA \
        --tag $CI_REGISTRY_IMAGE:latest \
        --push \
        .
  after_script:
    - docker buildx rm builder
  only:
    - main
```

## Testing Pipelines

### Comprehensive Test Pipeline

```yaml
# .gitlab-ci.yml
stages:
  - build
  - lint
  - test
  - security
  - deploy

variables:
  NODE_VERSION: "18"
  POSTGRES_VERSION: "15"

# Build
build:
  stage: build
  image: node:${NODE_VERSION}-alpine
  script:
    - npm ci
    - npm run build
  artifacts:
    paths:
      - dist/
      - node_modules/
    expire_in: 1 day
  cache:
    key: ${CI_COMMIT_REF_SLUG}
    paths:
      - node_modules/

# Lint
lint:eslint:
  stage: lint
  image: node:${NODE_VERSION}-alpine
  dependencies:
    - build
  script:
    - npm run lint
  allow_failure: false

lint:prettier:
  stage: lint
  image: node:${NODE_VERSION}-alpine
  dependencies:
    - build
  script:
    - npm run format:check
  allow_failure: false

lint:typescript:
  stage: lint
  image: node:${NODE_VERSION}-alpine
  dependencies:
    - build
  script:
    - npm run type-check
  allow_failure: false

# Unit Tests
test:unit:
  stage: test
  image: node:${NODE_VERSION}-alpine
  dependencies:
    - build
  script:
    - npm run test:unit -- --coverage
  coverage: '/Lines\s*:\s*(\d+\.\d+)%/'
  artifacts:
    reports:
      junit: junit.xml
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml
    paths:
      - coverage/
    expire_in: 30 days

# Integration Tests
test:integration:
  stage: test
  image: node:${NODE_VERSION}-alpine
  services:
    - name: postgres:${POSTGRES_VERSION}
      alias: postgres
    - name: redis:7-alpine
      alias: redis
  variables:
    POSTGRES_DB: test_db
    POSTGRES_USER: test_user
    POSTGRES_PASSWORD: test_password
    DATABASE_URL: "postgresql://test_user:test_password@postgres:5432/test_db"
    REDIS_URL: "redis://redis:6379"
  dependencies:
    - build
  before_script:
    - npm run migrate
  script:
    - npm run test:integration
  artifacts:
    reports:
      junit: junit-integration.xml

# E2E Tests
test:e2e:
  stage: test
  image: mcr.microsoft.com/playwright:v1.40.0-focal
  dependencies:
    - build
  before_script:
    - npm ci
    - npx playwright install
  script:
    - npm run test:e2e
  artifacts:
    when: always
    paths:
      - playwright-report/
      - test-results/
    expire_in: 7 days

# Performance Tests
test:performance:
  stage: test
  image: grafana/k6:latest
  script:
    - k6 run --out json=performance-results.json performance-tests.js
  artifacts:
    reports:
      metrics: performance-results.json
    paths:
      - performance-results.json
    expire_in: 30 days
  allow_failure: true

# Security Scanning
security:sast:
  stage: security
  image: returntocorp/semgrep
  script:
    - semgrep --config=auto --json --output=sast-report.json .
  artifacts:
    reports:
      sast: sast-report.json
  allow_failure: true

security:dependency:
  stage: security
  image: node:${NODE_VERSION}-alpine
  dependencies:
    - build
  script:
    - npm audit --audit-level=high --production
  allow_failure: true

security:container:
  stage: security
  image: aquasec/trivy:latest
  services:
    - docker:24-dind
  variables:
    DOCKER_HOST: tcp://docker:2376
    DOCKER_TLS_CERTDIR: "/certs"
  script:
    - trivy image --exit-code 0 --no-progress --format json -o container-scan.json $CI_REGISTRY_IMAGE:latest
  artifacts:
    reports:
      container_scanning: container-scan.json
  dependencies:
    - build
  allow_failure: true
```

## Deployment Pipelines

### Deploy to Kubernetes

```yaml
# .gitlab-ci.yml
stages:
  - build
  - deploy

variables:
  KUBE_NAMESPACE: production
  DEPLOYMENT_NAME: myapp

build:
  stage: build
  image: docker:24
  services:
    - docker:24-dind
  before_script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
  only:
    - main

deploy:staging:
  stage: deploy
  image: bitnami/kubectl:latest
  before_script:
    - kubectl config set-cluster k8s --server="$KUBE_URL" --insecure-skip-tls-verify=true
    - kubectl config set-credentials admin --token="$KUBE_TOKEN"
    - kubectl config set-context default --cluster=k8s --user=admin
    - kubectl config use-context default
  script:
    - kubectl set image deployment/$DEPLOYMENT_NAME app=$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA -n staging
    - kubectl rollout status deployment/$DEPLOYMENT_NAME -n staging
  environment:
    name: staging
    url: https://staging.example.com
  only:
    - develop

deploy:production:
  stage: deploy
  image: bitnami/kubectl:latest
  before_script:
    - kubectl config set-cluster k8s --server="$KUBE_URL" --insecure-skip-tls-verify=true
    - kubectl config set-credentials admin --token="$KUBE_TOKEN"
    - kubectl config set-context default --cluster=k8s --user=admin
    - kubectl config use-context default
  script:
    - kubectl set image deployment/$DEPLOYMENT_NAME app=$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA -n $KUBE_NAMESPACE
    - kubectl rollout status deployment/$DEPLOYMENT_NAME -n $KUBE_NAMESPACE
  environment:
    name: production
    url: https://example.com
    on_stop: rollback:production
  only:
    - main
  when: manual

rollback:production:
  stage: deploy
  image: bitnami/kubectl:latest
  before_script:
    - kubectl config set-cluster k8s --server="$KUBE_URL" --insecure-skip-tls-verify=true
    - kubectl config set-credentials admin --token="$KUBE_TOKEN"
    - kubectl config set-context default --cluster=k8s --user=admin
    - kubectl config use-context default
  script:
    - kubectl rollout undo deployment/$DEPLOYMENT_NAME -n $KUBE_NAMESPACE
  environment:
    name: production
    action: stop
  when: manual
  only:
    - main
```

### Deploy to AWS

```yaml
# .gitlab-ci.yml
deploy:aws:
  stage: deploy
  image:
    name: amazon/aws-cli:latest
    entrypoint: [""]
  before_script:
    - aws configure set aws_access_key_id $AWS_ACCESS_KEY_ID
    - aws configure set aws_secret_access_key $AWS_SECRET_ACCESS_KEY
    - aws configure set region $AWS_DEFAULT_REGION
  script:
    # Deploy to ECS
    - |
      aws ecs update-service \
        --cluster production-cluster \
        --service myapp-service \
        --force-new-deployment

    # Wait for deployment
    - |
      aws ecs wait services-stable \
        --cluster production-cluster \
        --services myapp-service

    # Update Lambda function
    - |
      aws lambda update-function-code \
        --function-name my-function \
        --image-uri $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
  environment:
    name: production
    url: https://example.com
  only:
    - main
  when: manual
```

### Deploy to Google Cloud

```yaml
# .gitlab-ci.yml
deploy:gcp:
  stage: deploy
  image: google/cloud-sdk:alpine
  before_script:
    - echo $GCP_SERVICE_KEY | base64 -d > ${HOME}/gcp-key.json
    - gcloud auth activate-service-account --key-file ${HOME}/gcp-key.json
    - gcloud config set project $GCP_PROJECT_ID
  script:
    # Deploy to Cloud Run
    - |
      gcloud run deploy myapp \
        --image $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA \
        --platform managed \
        --region us-central1 \
        --allow-unauthenticated

    # Or deploy to GKE
    - gcloud container clusters get-credentials production-cluster --region us-central1
    - kubectl set image deployment/myapp app=$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
    - kubectl rollout status deployment/myapp
  environment:
    name: production
    url: https://example.com
  only:
    - main
  when: manual
```

## Advanced Features

### Dynamic Child Pipelines

```yaml
# .gitlab-ci.yml
generate:config:
  stage: build
  script:
    - ./generate-pipeline.sh > generated-pipeline.yml
  artifacts:
    paths:
      - generated-pipeline.yml

child-pipeline:
  stage: deploy
  trigger:
    include:
      - artifact: generated-pipeline.yml
        job: generate:config
    strategy: depend
```

### Parallel Jobs

```yaml
# Run jobs in parallel
test:
  stage: test
  parallel:
    matrix:
      - NODE_VERSION: ["16", "18", "20"]
        DATABASE: ["postgres", "mysql"]
  image: node:${NODE_VERSION}
  services:
    - name: ${DATABASE}:latest
  script:
    - npm test
```

### DAG Pipelines

```yaml
# Define dependencies with needs
stages:
  - build
  - test
  - deploy

build:frontend:
  stage: build
  script:
    - npm run build:frontend

build:backend:
  stage: build
  script:
    - npm run build:backend

test:frontend:
  stage: test
  needs: [build:frontend]
  script:
    - npm run test:frontend

test:backend:
  stage: test
  needs: [build:backend]
  script:
    - npm run test:backend

deploy:
  stage: deploy
  needs: [test:frontend, test:backend]
  script:
    - ./deploy.sh
```

### Rules and Conditions

```yaml
job:
  script: echo "Hello"
  rules:
    # Run on main branch
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: always

    # Run on merge requests
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
      when: always

    # Run on tags
    - if: '$CI_COMMIT_TAG =~ /^v\d+\.\d+\.\d+$/'
      when: manual

    # Check file changes
    - changes:
        - src/**/*
      when: always

    # Default
    - when: never

deploy:
  script: ./deploy.sh
  rules:
    # Deploy to production only from main
    - if: '$CI_COMMIT_BRANCH == "main"'
      variables:
        ENVIRONMENT: "production"

    # Deploy to staging from develop
    - if: '$CI_COMMIT_BRANCH == "develop"'
      variables:
        ENVIRONMENT: "staging"

    # Manual deployment for feature branches
    - if: '$CI_COMMIT_BRANCH =~ /^feature\//'
      when: manual
      variables:
        ENVIRONMENT: "development"
```

## GitLab Runner

### Install GitLab Runner

```bash
# Linux
curl -L --output /usr/local/bin/gitlab-runner https://gitlab-runner-downloads.s3.amazonaws.com/latest/binaries/gitlab-runner-linux-amd64
chmod +x /usr/local/bin/gitlab-runner

# Create user
useradd --comment 'GitLab Runner' --create-home gitlab-runner --shell /bin/bash

# Install and start
gitlab-runner install --user=gitlab-runner --working-directory=/home/gitlab-runner
gitlab-runner start

# Register runner
gitlab-runner register \
  --url https://gitlab.com/ \
  --registration-token YOUR_TOKEN \
  --executor docker \
  --docker-image alpine:latest \
  --description "My Docker Runner" \
  --tag-list "docker,production" \
  --run-untagged="false" \
  --locked="false"
```

### Runner Configuration

```toml
# /etc/gitlab-runner/config.toml
concurrent = 10
check_interval = 0

[session_server]
  session_timeout = 1800

[[runners]]
  name = "docker-runner"
  url = "https://gitlab.com/"
  token = "YOUR_TOKEN"
  executor = "docker"
  [runners.custom_build_dir]
  [runners.cache]
    [runners.cache.s3]
    [runners.cache.gcs]
    [runners.cache.azure]
  [runners.docker]
    tls_verify = false
    image = "alpine:latest"
    privileged = true
    disable_entrypoint_overwrite = false
    oom_kill_disable = false
    disable_cache = false
    volumes = ["/cache", "/var/run/docker.sock:/var/run/docker.sock"]
    shm_size = 0
```

## Best Practices

### Complete Production Pipeline

```yaml
# .gitlab-ci.yml
workflow:
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH && $CI_OPEN_MERGE_REQUESTS'
      when: never
    - if: '$CI_COMMIT_BRANCH'

default:
  image: node:18-alpine
  cache:
    key:
      files:
        - package-lock.json
    paths:
      - node_modules/
      - .npm/

variables:
  NODE_ENV: "production"
  DOCKER_DRIVER: overlay2

stages:
  - build
  - test
  - security
  - package
  - deploy
  - verify

# Build
build:
  stage: build
  script:
    - npm ci --cache .npm --prefer-offline
    - npm run build
  artifacts:
    paths:
      - dist/
      - node_modules/
    expire_in: 1 day

# Test
test:unit:
  stage: test
  needs: [build]
  script:
    - npm run test:unit -- --coverage
  coverage: '/Lines\s*:\s*(\d+\.\d+)%/'
  artifacts:
    reports:
      junit: junit.xml
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml

test:integration:
  stage: test
  needs: [build]
  services:
    - postgres:15
    - redis:7
  variables:
    POSTGRES_DB: test
    POSTGRES_USER: test
    POSTGRES_PASSWORD: test
  script:
    - npm run migrate
    - npm run test:integration

# Security
security:sast:
  stage: security
  allow_failure: true
  script:
    - npm audit --audit-level=high

# Package
package:docker:
  stage: package
  image: docker:24
  services:
    - docker:24-dind
  before_script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA .
    - docker tag $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA $CI_REGISTRY_IMAGE:latest
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
    - docker push $CI_REGISTRY_IMAGE:latest
  only:
    - main
    - develop

# Deploy
deploy:staging:
  stage: deploy
  needs: [package:docker]
  script:
    - echo "Deploying to staging"
  environment:
    name: staging
    url: https://staging.example.com
  only:
    - develop

deploy:production:
  stage: deploy
  needs: [package:docker]
  script:
    - echo "Deploying to production"
  environment:
    name: production
    url: https://example.com
    on_stop: stop:production
  only:
    - main
  when: manual

stop:production:
  stage: deploy
  script:
    - echo "Stopping production"
  environment:
    name: production
    action: stop
  when: manual
  only:
    - main

# Verify
verify:smoke-tests:
  stage: verify
  needs: [deploy:production]
  script:
    - curl -f https://example.com/health || exit 1
  only:
    - main
  when: on_success
```

### Tips and Best Practices

1. **Use caching effectively**: Cache dependencies between jobs
2. **Optimize Docker builds**: Use multi-stage builds and layer caching
3. **Parallel execution**: Use parallel jobs and DAG pipelines
4. **Artifacts management**: Set appropriate expiration times
5. **Security scanning**: Integrate security tools in pipeline
6. **Environment protection**: Use manual gates for production
7. **Resource limits**: Set appropriate timeouts and retries
8. **Monitoring**: Track pipeline performance and failures

## Related Documentation

- [GitHub Actions](github-actions.md)
- [Jenkins](jenkins.md)
- [Docker Guide](../deployment/docker.md)
- [Kubernetes Guide](../deployment/kubernetes.md)
