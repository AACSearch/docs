# Jenkins CI/CD Guide

Comprehensive guide to building CI/CD pipelines with Jenkins, including declarative and scripted pipelines, plugins, and deployment strategies.

## Table of Contents

- [Getting Started](#getting-started)
- [Declarative Pipeline](#declarative-pipeline)
- [Scripted Pipeline](#scripted-pipeline)
- [Pipeline Syntax](#pipeline-syntax)
- [Build and Test](#build-and-test)
- [Docker Integration](#docker-integration)
- [Deployment Pipelines](#deployment-pipelines)
- [Shared Libraries](#shared-libraries)
- [Best Practices](#best-practices)

## Getting Started

### Install Jenkins

```bash
# Using Docker
docker run -d -p 8080:8080 -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  --name jenkins \
  jenkins/jenkins:lts

# Get initial admin password
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword

# Access Jenkins at http://localhost:8080
```

### Install Jenkins on Ubuntu

```bash
# Add Jenkins repository
curl -fsSL https://pkg.jenkins.io/debian-stable/jenkins.io-2023.key | sudo tee \
  /usr/share/keyrings/jenkins-keyring.asc > /dev/null

echo deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] \
  https://pkg.jenkins.io/debian-stable binary/ | sudo tee \
  /etc/apt/sources.list.d/jenkins.list > /dev/null

# Update and install
sudo apt-get update
sudo apt-get install -y jenkins

# Start Jenkins
sudo systemctl start jenkins
sudo systemctl enable jenkins

# Get initial admin password
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

### Essential Plugins

- Pipeline
- Git
- Docker Pipeline
- Kubernetes
- Blue Ocean
- Credentials Binding
- Email Extension
- Slack Notification
- Workspace Cleanup

## Declarative Pipeline

### Basic Declarative Pipeline

```groovy
// Jenkinsfile
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building...'
                sh 'npm install'
                sh 'npm run build'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing...'
                sh 'npm test'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying...'
                sh './deploy.sh'
            }
        }
    }
}
```

### Complete Declarative Pipeline

```groovy
// Jenkinsfile
pipeline {
    agent {
        docker {
            image 'node:18-alpine'
            args '-v /var/run/docker.sock:/var/run/docker.sock'
        }
    }

    environment {
        NODE_ENV = 'production'
        REGISTRY = 'registry.example.com'
        IMAGE_NAME = 'myapp'
        DOCKER_CREDS = credentials('docker-credentials')
    }

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        disableConcurrentBuilds()
        timeout(time: 1, unit: 'HOURS')
        timestamps()
    }

    parameters {
        choice(
            name: 'ENVIRONMENT',
            choices: ['development', 'staging', 'production'],
            description: 'Target environment'
        )
        booleanParam(
            name: 'RUN_TESTS',
            defaultValue: true,
            description: 'Run test suite'
        )
        string(
            name: 'VERSION',
            defaultValue: '1.0.0',
            description: 'Version to deploy'
        )
    }

    triggers {
        pollSCM('H/5 * * * *')
        cron('H 0 * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.GIT_COMMIT_SHORT = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()
                }
            }
        }

        stage('Build') {
            steps {
                echo "Building version ${params.VERSION}"
                sh 'npm ci'
                sh 'npm run build'
            }
        }

        stage('Test') {
            when {
                expression { params.RUN_TESTS == true }
            }
            parallel {
                stage('Unit Tests') {
                    steps {
                        sh 'npm run test:unit'
                    }
                }
                stage('Integration Tests') {
                    steps {
                        sh 'npm run test:integration'
                    }
                }
            }
            post {
                always {
                    junit 'test-results/**/*.xml'
                    publishCoverage adapters: [
                        coberturaAdapter('coverage/cobertura-coverage.xml')
                    ]
                }
            }
        }

        stage('Code Quality') {
            steps {
                script {
                    def scannerHome = tool 'SonarQube Scanner'
                    withSonarQubeEnv('SonarQube') {
                        sh "${scannerHome}/bin/sonar-scanner"
                    }
                }
            }
        }

        stage('Security Scan') {
            steps {
                sh 'npm audit --audit-level=high'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build(
                        "${REGISTRY}/${IMAGE_NAME}:${GIT_COMMIT_SHORT}",
                        "--build-arg VERSION=${params.VERSION} ."
                    )
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    docker.withRegistry("https://${REGISTRY}", 'docker-credentials') {
                        docker.image("${REGISTRY}/${IMAGE_NAME}:${GIT_COMMIT_SHORT}").push()
                        docker.image("${REGISTRY}/${IMAGE_NAME}:${GIT_COMMIT_SHORT}").push('latest')
                    }
                }
            }
        }

        stage('Deploy') {
            when {
                branch 'main'
            }
            steps {
                script {
                    if (params.ENVIRONMENT == 'production') {
                        input message: 'Deploy to production?', ok: 'Deploy'
                    }
                }
                sh """
                    kubectl set image deployment/myapp \
                        app=${REGISTRY}/${IMAGE_NAME}:${GIT_COMMIT_SHORT} \
                        -n ${params.ENVIRONMENT}
                """
                sh """
                    kubectl rollout status deployment/myapp \
                        -n ${params.ENVIRONMENT} \
                        --timeout=5m
                """
            }
        }
    }

    post {
        always {
            cleanWs()
        }
        success {
            echo 'Pipeline succeeded!'
            slackSend(
                color: 'good',
                message: "Build ${env.BUILD_NUMBER} succeeded for ${env.JOB_NAME}"
            )
        }
        failure {
            echo 'Pipeline failed!'
            slackSend(
                color: 'danger',
                message: "Build ${env.BUILD_NUMBER} failed for ${env.JOB_NAME}"
            )
            emailext(
                subject: "Build Failed: ${env.JOB_NAME} - ${env.BUILD_NUMBER}",
                body: "Build failed. Check console output at ${env.BUILD_URL}",
                to: 'team@example.com'
            )
        }
    }
}
```

## Scripted Pipeline

### Basic Scripted Pipeline

```groovy
// Jenkinsfile
node {
    stage('Checkout') {
        checkout scm
    }

    stage('Build') {
        sh 'npm install'
        sh 'npm run build'
    }

    stage('Test') {
        sh 'npm test'
    }

    stage('Deploy') {
        sh './deploy.sh'
    }
}
```

### Advanced Scripted Pipeline

```groovy
// Jenkinsfile
properties([
    parameters([
        choice(name: 'ENVIRONMENT', choices: ['dev', 'staging', 'prod'], description: 'Environment'),
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Run tests')
    ])
])

node('docker') {
    def app
    def gitCommit

    try {
        stage('Checkout') {
            checkout scm
            gitCommit = sh(returnStdout: true, script: 'git rev-parse --short HEAD').trim()
            echo "Building commit ${gitCommit}"
        }

        stage('Build') {
            docker.image('node:18-alpine').inside {
                sh 'npm ci'
                sh 'npm run build'
                stash includes: 'dist/**', name: 'build-artifacts'
            }
        }

        if (params.RUN_TESTS) {
            stage('Test') {
                parallel(
                    'Unit Tests': {
                        docker.image('node:18-alpine').inside {
                            sh 'npm run test:unit'
                        }
                    },
                    'Integration Tests': {
                        docker.image('node:18-alpine').inside {
                            sh 'npm run test:integration'
                        }
                    }
                )
            }
        }

        stage('Docker Build') {
            app = docker.build("myapp:${gitCommit}")
        }

        stage('Docker Push') {
            docker.withRegistry('https://registry.example.com', 'docker-credentials') {
                app.push("${gitCommit}")
                app.push("latest")
            }
        }

        if (params.ENVIRONMENT == 'prod') {
            stage('Approval') {
                input message: 'Deploy to production?', ok: 'Deploy'
            }
        }

        stage('Deploy') {
            sh """
                kubectl set image deployment/myapp app=myapp:${gitCommit} -n ${params.ENVIRONMENT}
                kubectl rollout status deployment/myapp -n ${params.ENVIRONMENT}
            """
        }

        currentBuild.result = 'SUCCESS'
    } catch (Exception e) {
        currentBuild.result = 'FAILURE'
        throw e
    } finally {
        stage('Cleanup') {
            cleanWs()
        }

        stage('Notify') {
            if (currentBuild.result == 'SUCCESS') {
                slackSend color: 'good', message: "Build ${env.BUILD_NUMBER} succeeded"
            } else {
                slackSend color: 'danger', message: "Build ${env.BUILD_NUMBER} failed"
            }
        }
    }
}
```

## Pipeline Syntax

### Agents

```groovy
// Any available agent
agent any

// Specific label
agent {
    label 'linux'
}

// Docker agent
agent {
    docker {
        image 'node:18-alpine'
        args '-v /tmp:/tmp'
    }
}

// Kubernetes pod
agent {
    kubernetes {
        yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: node
    image: node:18
    command: ['cat']
    tty: true
        '''
    }
}

// No agent at pipeline level
agent none
```

### Environment Variables

```groovy
pipeline {
    agent any

    environment {
        // Pipeline-level
        APP_NAME = 'myapp'
        VERSION = '1.0.0'

        // From credentials
        AWS_CREDENTIALS = credentials('aws-creds')
        API_KEY = credentials('api-key')

        // Computed
        BUILD_TIMESTAMP = sh(
            script: 'date +%Y%m%d%H%M%S',
            returnStdout: true
        ).trim()
    }

    stages {
        stage('Build') {
            environment {
                // Stage-level
                NODE_ENV = 'production'
            }
            steps {
                sh 'echo "Building ${APP_NAME} version ${VERSION}"'
                sh 'echo "Environment: ${NODE_ENV}"'
            }
        }
    }
}
```

### Parameters

```groovy
pipeline {
    agent any

    parameters {
        string(
            name: 'VERSION',
            defaultValue: '1.0.0',
            description: 'Version to build'
        )
        choice(
            name: 'ENVIRONMENT',
            choices: ['dev', 'staging', 'prod'],
            description: 'Target environment'
        )
        booleanParam(
            name: 'SKIP_TESTS',
            defaultValue: false,
            description: 'Skip test execution'
        )
        text(
            name: 'RELEASE_NOTES',
            defaultValue: '',
            description: 'Release notes'
        )
    }

    stages {
        stage('Build') {
            steps {
                echo "Building version: ${params.VERSION}"
                echo "Target environment: ${params.ENVIRONMENT}"
            }
        }
    }
}
```

### When Conditions

```groovy
pipeline {
    agent any

    stages {
        stage('Deploy to Staging') {
            when {
                branch 'develop'
            }
            steps {
                echo 'Deploying to staging'
            }
        }

        stage('Deploy to Production') {
            when {
                allOf {
                    branch 'main'
                    environment name: 'DEPLOY_ENV', value: 'production'
                }
            }
            steps {
                echo 'Deploying to production'
            }
        }

        stage('Run Tests') {
            when {
                not {
                    branch 'main'
                }
            }
            steps {
                echo 'Running tests'
            }
        }

        stage('Tag Release') {
            when {
                tag pattern: "v\\d+\\.\\d+\\.\\d+", comparator: "REGEXP"
            }
            steps {
                echo 'Creating release'
            }
        }
    }
}
```

## Build and Test

### Node.js Pipeline

```groovy
// Jenkinsfile
pipeline {
    agent {
        docker {
            image 'node:18-alpine'
        }
    }

    stages {
        stage('Install') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Lint') {
            steps {
                sh 'npm run lint'
            }
        }

        stage('Test') {
            parallel {
                stage('Unit Tests') {
                    steps {
                        sh 'npm run test:unit -- --coverage'
                    }
                }
                stage('Integration Tests') {
                    steps {
                        sh 'npm run test:integration'
                    }
                }
            }
            post {
                always {
                    junit 'test-results/**/*.xml'
                    publishHTML([
                        reportDir: 'coverage',
                        reportFiles: 'index.html',
                        reportName: 'Coverage Report'
                    ])
                }
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'dist/**/*', fingerprint: true
            }
        }
    }
}
```

### Python Pipeline

```groovy
// Jenkinsfile
pipeline {
    agent {
        docker {
            image 'python:3.11-slim'
        }
    }

    stages {
        stage('Setup') {
            steps {
                sh 'pip install -r requirements.txt'
                sh 'pip install -r requirements-dev.txt'
            }
        }

        stage('Lint') {
            parallel {
                stage('Flake8') {
                    steps {
                        sh 'flake8 src/'
                    }
                }
                stage('Black') {
                    steps {
                        sh 'black --check src/'
                    }
                }
                stage('MyPy') {
                    steps {
                        sh 'mypy src/'
                    }
                }
            }
        }

        stage('Test') {
            steps {
                sh 'pytest --cov=src --cov-report=xml --cov-report=html'
            }
            post {
                always {
                    junit 'test-results.xml'
                    publishCoverage adapters: [
                        coberturaAdapter('coverage.xml')
                    ]
                }
            }
        }

        stage('Build') {
            steps {
                sh 'python setup.py bdist_wheel'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'dist/*.whl', fingerprint: true
            }
        }
    }
}
```

### Go Pipeline

```groovy
// Jenkinsfile
pipeline {
    agent {
        docker {
            image 'golang:1.21-alpine'
        }
    }

    environment {
        GO111MODULE = 'on'
        CGO_ENABLED = '0'
    }

    stages {
        stage('Dependencies') {
            steps {
                sh 'go mod download'
                sh 'go mod verify'
            }
        }

        stage('Build') {
            steps {
                sh 'go build -o app ./cmd/app'
            }
        }

        stage('Test') {
            steps {
                sh 'go test -v -race -coverprofile=coverage.txt -covermode=atomic ./...'
            }
            post {
                always {
                    publishCoverage adapters: [
                        goCoverageAdapter('coverage.txt')
                    ]
                }
            }
        }

        stage('Lint') {
            steps {
                sh 'go vet ./...'
                sh 'golangci-lint run'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'app', fingerprint: true
            }
        }
    }
}
```

## Docker Integration

### Build and Push Docker Image

```groovy
// Jenkinsfile
pipeline {
    agent any

    environment {
        REGISTRY = 'registry.example.com'
        IMAGE_NAME = 'myapp'
        DOCKER_CREDS = credentials('docker-credentials')
    }

    stages {
        stage('Build Image') {
            steps {
                script {
                    def gitCommit = sh(
                        returnStdout: true,
                        script: 'git rev-parse --short HEAD'
                    ).trim()

                    def app = docker.build(
                        "${REGISTRY}/${IMAGE_NAME}:${gitCommit}",
                        "--build-arg VERSION=${env.BUILD_NUMBER} ."
                    )

                    docker.withRegistry("https://${REGISTRY}", 'docker-credentials') {
                        app.push(gitCommit)
                        app.push('latest')
                    }
                }
            }
        }

        stage('Scan Image') {
            steps {
                sh """
                    docker run --rm \
                        -v /var/run/docker.sock:/var/run/docker.sock \
                        aquasec/trivy:latest image \
                        --exit-code 0 \
                        --severity HIGH,CRITICAL \
                        ${REGISTRY}/${IMAGE_NAME}:latest
                """
            }
        }
    }
}
```

### Multi-Stage Docker Build

```groovy
// Jenkinsfile
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                script {
                    def customImage = docker.build(
                        "myapp:${env.BUILD_NUMBER}",
                        "--target production ."
                    )
                }
            }
        }

        stage('Test in Container') {
            steps {
                script {
                    docker.image("myapp:${env.BUILD_NUMBER}").inside {
                        sh 'npm test'
                    }
                }
            }
        }

        stage('Push') {
            steps {
                script {
                    docker.withRegistry('https://registry.example.com', 'docker-credentials') {
                        docker.image("myapp:${env.BUILD_NUMBER}").push()
                        docker.image("myapp:${env.BUILD_NUMBER}").push('latest')
                    }
                }
            }
        }
    }

    post {
        always {
            sh "docker rmi myapp:${env.BUILD_NUMBER} || true"
        }
    }
}
```

## Deployment Pipelines

### Deploy to Kubernetes

```groovy
// Jenkinsfile
pipeline {
    agent any

    environment {
        KUBECONFIG = credentials('kubeconfig')
        NAMESPACE = 'production'
        DEPLOYMENT_NAME = 'myapp'
    }

    stages {
        stage('Build and Push') {
            steps {
                script {
                    def app = docker.build("myapp:${env.BUILD_NUMBER}")
                    docker.withRegistry('https://registry.example.com', 'docker-credentials') {
                        app.push("${env.BUILD_NUMBER}")
                        app.push('latest')
                    }
                }
            }
        }

        stage('Deploy') {
            steps {
                sh """
                    kubectl set image deployment/${DEPLOYMENT_NAME} \
                        app=registry.example.com/myapp:${env.BUILD_NUMBER} \
                        -n ${NAMESPACE}
                """
                sh """
                    kubectl rollout status deployment/${DEPLOYMENT_NAME} \
                        -n ${NAMESPACE} \
                        --timeout=5m
                """
            }
        }

        stage('Verify') {
            steps {
                sh """
                    kubectl get deployment ${DEPLOYMENT_NAME} -n ${NAMESPACE}
                    kubectl get pods -n ${NAMESPACE} -l app=${DEPLOYMENT_NAME}
                """
            }
        }
    }

    post {
        failure {
            sh """
                kubectl rollout undo deployment/${DEPLOYMENT_NAME} \
                    -n ${NAMESPACE}
            """
        }
    }
}
```

### Deploy to AWS

```groovy
// Jenkinsfile
pipeline {
    agent any

    environment {
        AWS_CREDENTIALS = credentials('aws-credentials')
        AWS_REGION = 'us-east-1'
        ECR_REGISTRY = '123456789012.dkr.ecr.us-east-1.amazonaws.com'
        IMAGE_NAME = 'myapp'
    }

    stages {
        stage('Build') {
            steps {
                sh 'npm ci'
                sh 'npm run build'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${IMAGE_NAME}:${env.BUILD_NUMBER}")
                }
            }
        }

        stage('Push to ECR') {
            steps {
                withAWS(credentials: 'aws-credentials', region: "${AWS_REGION}") {
                    script {
                        sh """
                            aws ecr get-login-password --region ${AWS_REGION} | \
                            docker login --username AWS --password-stdin ${ECR_REGISTRY}
                        """

                        docker.image("${IMAGE_NAME}:${env.BUILD_NUMBER}").push(
                            "${ECR_REGISTRY}/${IMAGE_NAME}:${env.BUILD_NUMBER}"
                        )
                    }
                }
            }
        }

        stage('Deploy to ECS') {
            steps {
                withAWS(credentials: 'aws-credentials', region: "${AWS_REGION}") {
                    sh """
                        aws ecs update-service \
                            --cluster production-cluster \
                            --service myapp-service \
                            --force-new-deployment
                    """
                    sh """
                        aws ecs wait services-stable \
                            --cluster production-cluster \
                            --services myapp-service
                    """
                }
            }
        }
    }
}
```

## Shared Libraries

### Define Shared Library

```groovy
// vars/buildAndDeploy.groovy
def call(Map config) {
    pipeline {
        agent any

        stages {
            stage('Build') {
                steps {
                    script {
                        sh "npm install"
                        sh "npm run build"
                    }
                }
            }

            stage('Test') {
                when {
                    expression { config.runTests }
                }
                steps {
                    sh "npm test"
                }
            }

            stage('Deploy') {
                steps {
                    script {
                        deploy(config.environment)
                    }
                }
            }
        }
    }
}

def deploy(environment) {
    echo "Deploying to ${environment}"
    // Deployment logic
}
```

### Use Shared Library

```groovy
// Jenkinsfile
@Library('my-shared-library') _

buildAndDeploy(
    runTests: true,
    environment: 'production'
)
```

### Custom Step in Shared Library

```groovy
// vars/dockerBuildAndPush.groovy
def call(String imageName, String imageTag = 'latest') {
    def registry = 'registry.example.com'
    def credentials = 'docker-credentials'

    script {
        def app = docker.build("${registry}/${imageName}:${imageTag}")

        docker.withRegistry("https://${registry}", credentials) {
            app.push(imageTag)
            if (imageTag != 'latest') {
                app.push('latest')
            }
        }
    }
}

// Usage in Jenkinsfile
@Library('my-shared-library') _

pipeline {
    agent any

    stages {
        stage('Build and Push') {
            steps {
                dockerBuildAndPush('myapp', env.BUILD_NUMBER)
            }
        }
    }
}
```

## Best Practices

### Complete Production Pipeline

```groovy
// Jenkinsfile
@Library('shared-library') _

pipeline {
    agent none

    options {
        buildDiscarder(logRotator(numToKeepStr: '30'))
        disableConcurrentBuilds()
        timeout(time: 1, unit: 'HOURS')
        timestamps()
    }

    parameters {
        choice(name: 'ENVIRONMENT', choices: ['staging', 'production'], description: 'Environment')
        booleanParam(name: 'SKIP_TESTS', defaultValue: false, description: 'Skip tests')
    }

    environment {
        REGISTRY = 'registry.example.com'
        IMAGE_NAME = 'myapp'
        DOCKER_CREDS = credentials('docker-credentials')
    }

    stages {
        stage('Checkout') {
            agent any
            steps {
                checkout scm
                script {
                    env.GIT_COMMIT_SHORT = sh(
                        returnStdout: true,
                        script: 'git rev-parse --short HEAD'
                    ).trim()
                }
            }
        }

        stage('Build') {
            agent {
                docker {
                    image 'node:18-alpine'
                }
            }
            steps {
                sh 'npm ci'
                sh 'npm run build'
                stash includes: 'dist/**', name: 'build-output'
            }
        }

        stage('Test') {
            when {
                expression { !params.SKIP_TESTS }
            }
            agent {
                docker {
                    image 'node:18-alpine'
                }
            }
            steps {
                unstash 'build-output'
                sh 'npm test'
            }
            post {
                always {
                    junit 'test-results/**/*.xml'
                    publishCoverage adapters: [
                        coberturaAdapter('coverage/cobertura-coverage.xml')
                    ]
                }
            }
        }

        stage('Security Scan') {
            agent any
            steps {
                sh 'npm audit --audit-level=high'
            }
        }

        stage('Docker Build') {
            agent any
            steps {
                script {
                    docker.build("${REGISTRY}/${IMAGE_NAME}:${GIT_COMMIT_SHORT}")
                }
            }
        }

        stage('Docker Push') {
            agent any
            steps {
                script {
                    docker.withRegistry("https://${REGISTRY}", 'docker-credentials') {
                        def image = docker.image("${REGISTRY}/${IMAGE_NAME}:${GIT_COMMIT_SHORT}")
                        image.push()
                        image.push('latest')
                    }
                }
            }
        }

        stage('Deploy') {
            agent any
            when {
                branch 'main'
            }
            steps {
                script {
                    if (params.ENVIRONMENT == 'production') {
                        input message: 'Deploy to production?', ok: 'Deploy'
                    }
                }
                sh """
                    kubectl set image deployment/myapp \
                        app=${REGISTRY}/${IMAGE_NAME}:${GIT_COMMIT_SHORT} \
                        -n ${params.ENVIRONMENT}
                """
                sh """
                    kubectl rollout status deployment/myapp \
                        -n ${params.ENVIRONMENT} \
                        --timeout=5m
                """
            }
        }
    }

    post {
        always {
            node('master') {
                cleanWs()
            }
        }
        success {
            slackSend(
                color: 'good',
                message: "Build ${env.BUILD_NUMBER} succeeded - ${env.JOB_NAME}"
            )
        }
        failure {
            slackSend(
                color: 'danger',
                message: "Build ${env.BUILD_NUMBER} failed - ${env.JOB_NAME}"
            )
            emailext(
                subject: "Build Failed: ${env.JOB_NAME} - ${env.BUILD_NUMBER}",
                body: "Build failed. Check console output at ${env.BUILD_URL}",
                to: 'team@example.com'
            )
        }
    }
}
```

### Tips and Best Practices

1. **Use Declarative Pipeline**: Easier to maintain and understand
2. **Agent Management**: Use specific agents for different stages
3. **Credentials**: Use Jenkins credentials store
4. **Workspace Cleanup**: Clean workspace after builds
5. **Parallel Execution**: Run independent stages in parallel
6. **Timeouts**: Set appropriate timeouts
7. **Notifications**: Set up build notifications
8. **Shared Libraries**: Reuse common pipeline code
9. **Stash/Unstash**: Share files between stages
10. **Post Actions**: Always clean up resources

## Related Documentation

- [GitHub Actions](github-actions.md)
- [GitLab CI/CD](gitlab-ci.md)
- [Docker Guide](../deployment/docker.md)
- [Kubernetes Guide](../deployment/kubernetes.md)
