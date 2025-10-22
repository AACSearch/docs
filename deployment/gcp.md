# Google Cloud Platform Deployment Guide

Complete guide for deploying applications on Google Cloud Platform using various compute services and infrastructure-as-code tools.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Compute Engine](#compute-engine)
- [Cloud Run](#cloud-run)
- [Google Kubernetes Engine (GKE)](#google-kubernetes-engine-gke)
- [Cloud Functions](#cloud-functions)
- [Deployment Manager](#deployment-manager)
- [Terraform on GCP](#terraform-on-gcp)
- [Best Practices](#best-practices)

## Prerequisites

### Install Google Cloud SDK

```bash
# Install gcloud CLI
curl https://sdk.cloud.google.com | bash
exec -l $SHELL

# Initialize gcloud
gcloud init

# Authenticate
gcloud auth login

# Set project
gcloud config set project PROJECT_ID

# Set default region and zone
gcloud config set compute/region us-central1
gcloud config set compute/zone us-central1-a
```

### Enable Required APIs

```bash
# Enable necessary APIs
gcloud services enable compute.googleapis.com
gcloud services enable container.googleapis.com
gcloud services enable run.googleapis.com
gcloud services enable cloudfunctions.googleapis.com
gcloud services enable cloudbuild.googleapis.com
gcloud services enable containerregistry.googleapis.com
gcloud services enable artifactregistry.googleapis.com
```

## Compute Engine

### Instance Startup Script

```bash
#!/bin/bash
# startup-script.sh

# Update system
apt-get update
apt-get upgrade -y

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | bash -
apt-get install -y nodejs

# Install PM2
npm install -g pm2

# Create application directory
mkdir -p /opt/app
cd /opt/app

# Clone application
git clone https://github.com/yourusername/your-app.git .
npm install
npm run build

# Configure PM2
cat > ecosystem.config.js << 'EOF'
module.exports = {
  apps: [{
    name: 'app',
    script: 'npm',
    args: 'start',
    instances: 'max',
    exec_mode: 'cluster',
    env: {
      NODE_ENV: 'production',
      PORT: 8080
    }
  }]
};
EOF

# Start application
pm2 start ecosystem.config.js
pm2 startup systemd
pm2 save

# Install and configure nginx
apt-get install -y nginx

cat > /etc/nginx/sites-available/default << 'EOF'
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
EOF

systemctl restart nginx
```

### Create and Configure Instance

```bash
# Create instance
gcloud compute instances create web-server \
  --machine-type=e2-medium \
  --zone=us-central1-a \
  --image-family=ubuntu-2204-lts \
  --image-project=ubuntu-os-cloud \
  --boot-disk-size=50GB \
  --boot-disk-type=pd-balanced \
  --tags=http-server,https-server \
  --metadata-from-file=startup-script=startup-script.sh \
  --scopes=cloud-platform

# Create firewall rules
gcloud compute firewall-rules create allow-http \
  --allow=tcp:80 \
  --target-tags=http-server \
  --description="Allow HTTP traffic"

gcloud compute firewall-rules create allow-https \
  --allow=tcp:443 \
  --target-tags=https-server \
  --description="Allow HTTPS traffic"

# Get instance details
gcloud compute instances describe web-server --zone=us-central1-a

# SSH into instance
gcloud compute ssh web-server --zone=us-central1-a

# Stop instance
gcloud compute instances stop web-server --zone=us-central1-a

# Start instance
gcloud compute instances start web-server --zone=us-central1-a

# Delete instance
gcloud compute instances delete web-server --zone=us-central1-a
```

### Instance Template and Managed Instance Group

```bash
# Create instance template
gcloud compute instance-templates create web-server-template \
  --machine-type=e2-medium \
  --image-family=ubuntu-2204-lts \
  --image-project=ubuntu-os-cloud \
  --boot-disk-size=50GB \
  --tags=http-server \
  --metadata-from-file=startup-script=startup-script.sh \
  --scopes=cloud-platform

# Create managed instance group
gcloud compute instance-groups managed create web-server-group \
  --base-instance-name=web-server \
  --template=web-server-template \
  --size=3 \
  --zone=us-central1-a

# Configure autoscaling
gcloud compute instance-groups managed set-autoscaling web-server-group \
  --zone=us-central1-a \
  --min-num-replicas=2 \
  --max-num-replicas=10 \
  --target-cpu-utilization=0.75 \
  --cool-down-period=90

# Create health check
gcloud compute health-checks create http web-health-check \
  --port=80 \
  --request-path=/health \
  --check-interval=30s \
  --timeout=10s \
  --healthy-threshold=2 \
  --unhealthy-threshold=3

# Set named ports
gcloud compute instance-groups managed set-named-ports web-server-group \
  --named-ports=http:80 \
  --zone=us-central1-a

# Create backend service
gcloud compute backend-services create web-backend-service \
  --protocol=HTTP \
  --health-checks=web-health-check \
  --global

# Add backend
gcloud compute backend-services add-backend web-backend-service \
  --instance-group=web-server-group \
  --instance-group-zone=us-central1-a \
  --balancing-mode=UTILIZATION \
  --max-utilization=0.8 \
  --global

# Create URL map
gcloud compute url-maps create web-url-map \
  --default-service=web-backend-service

# Create HTTP proxy
gcloud compute target-http-proxies create web-http-proxy \
  --url-map=web-url-map

# Create forwarding rule
gcloud compute forwarding-rules create web-forwarding-rule \
  --global \
  --target-http-proxy=web-http-proxy \
  --ports=80
```

## Cloud Run

### Dockerfile for Cloud Run

```dockerfile
# Dockerfile
FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

FROM node:18-alpine

WORKDIR /app

COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/package*.json ./

ENV NODE_ENV=production
ENV PORT=8080

EXPOSE 8080

CMD ["node", "dist/index.js"]
```

### Deploy to Cloud Run

```bash
# Build and push image to Container Registry
gcloud builds submit --tag gcr.io/PROJECT_ID/my-app:latest

# Or build locally and push
docker build -t gcr.io/PROJECT_ID/my-app:latest .
docker push gcr.io/PROJECT_ID/my-app:latest

# Deploy to Cloud Run
gcloud run deploy my-app \
  --image gcr.io/PROJECT_ID/my-app:latest \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --port 8080 \
  --memory 512Mi \
  --cpu 1 \
  --min-instances 1 \
  --max-instances 10 \
  --concurrency 80 \
  --timeout 300 \
  --set-env-vars NODE_ENV=production,API_URL=https://api.example.com \
  --set-secrets DATABASE_URL=database-url:latest

# Deploy with traffic split (canary deployment)
gcloud run deploy my-app \
  --image gcr.io/PROJECT_ID/my-app:v2 \
  --platform managed \
  --region us-central1 \
  --no-traffic \
  --tag canary

# Route 10% traffic to new version
gcloud run services update-traffic my-app \
  --region us-central1 \
  --to-revisions canary=10,LATEST=90

# Get service URL
gcloud run services describe my-app \
  --platform managed \
  --region us-central1 \
  --format 'value(status.url)'

# View logs
gcloud run logs read my-app --region us-central1 --limit 50

# Delete service
gcloud run services delete my-app --region us-central1
```

### Cloud Run Service Configuration

```yaml
# service.yaml
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: my-app
  labels:
    cloud.googleapis.com/location: us-central1
spec:
  template:
    metadata:
      annotations:
        autoscaling.knative.dev/minScale: '1'
        autoscaling.knative.dev/maxScale: '10'
        run.googleapis.com/cpu-throttling: 'false'
        run.googleapis.com/startup-cpu-boost: 'true'
    spec:
      containerConcurrency: 80
      timeoutSeconds: 300
      serviceAccountName: cloud-run-sa@PROJECT_ID.iam.gserviceaccount.com
      containers:
      - image: gcr.io/PROJECT_ID/my-app:latest
        ports:
        - name: http1
          containerPort: 8080
        env:
        - name: NODE_ENV
          value: production
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: database-url
              key: latest
        resources:
          limits:
            cpu: '1'
            memory: 512Mi
        startupProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 0
          periodSeconds: 10
          timeoutSeconds: 3
          failureThreshold: 3
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          periodSeconds: 10
          timeoutSeconds: 3
          failureThreshold: 3
  traffic:
  - percent: 100
    latestRevision: true
```

```bash
# Deploy using YAML
gcloud run services replace service.yaml --region us-central1
```

## Google Kubernetes Engine (GKE)

### Create GKE Cluster

```bash
# Create standard cluster
gcloud container clusters create production-cluster \
  --region us-central1 \
  --machine-type n1-standard-2 \
  --num-nodes 3 \
  --disk-size 100 \
  --disk-type pd-standard \
  --enable-autoscaling \
  --min-nodes 2 \
  --max-nodes 10 \
  --enable-autorepair \
  --enable-autoupgrade \
  --enable-ip-alias \
  --network default \
  --subnetwork default \
  --enable-stackdriver-kubernetes \
  --addons HorizontalPodAutoscaling,HttpLoadBalancing,GcePersistentDiskCsiDriver \
  --workload-pool=PROJECT_ID.svc.id.goog \
  --enable-shielded-nodes

# Create autopilot cluster (managed)
gcloud container clusters create-auto production-autopilot \
  --region us-central1 \
  --release-channel regular

# Get cluster credentials
gcloud container clusters get-credentials production-cluster --region us-central1

# View cluster info
kubectl cluster-info
kubectl get nodes
```

### Deploy Application to GKE

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
  labels:
    app: my-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: app
        image: gcr.io/PROJECT_ID/my-app:latest
        ports:
        - containerPort: 8080
          name: http
        env:
        - name: NODE_ENV
          value: production
        - name: PORT
          value: "8080"
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: app-secrets
              key: database-url
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 500m
            memory: 512Mi
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 3
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
          timeoutSeconds: 3
          failureThreshold: 3
---
apiVersion: v1
kind: Service
metadata:
  name: my-app-service
spec:
  type: LoadBalancer
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 8080
    protocol: TCP
    name: http
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 75
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
      - type: Percent
        value: 50
        periodSeconds: 15
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
      - type: Percent
        value: 100
        periodSeconds: 15
      - type: Pods
        value: 4
        periodSeconds: 15
      selectPolicy: Max
```

```bash
# Create secret
kubectl create secret generic app-secrets \
  --from-literal=database-url='postgresql://user:pass@host:5432/db'

# Deploy application
kubectl apply -f deployment.yaml

# Check deployment status
kubectl rollout status deployment/my-app

# Get service external IP
kubectl get service my-app-service

# View logs
kubectl logs -f deployment/my-app

# Scale deployment
kubectl scale deployment my-app --replicas=5

# Update image
kubectl set image deployment/my-app app=gcr.io/PROJECT_ID/my-app:v2

# Rollback deployment
kubectl rollout undo deployment/my-app

# Delete resources
kubectl delete -f deployment.yaml
```

### Ingress with Google Cloud Load Balancer

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-app-ingress
  annotations:
    kubernetes.io/ingress.class: "gce"
    kubernetes.io/ingress.global-static-ip-name: "web-static-ip"
    networking.gke.io/managed-certificates: "my-app-cert"
    kubernetes.io/ingress.allow-http: "true"
spec:
  rules:
  - host: example.com
    http:
      paths:
      - path: /*
        pathType: ImplementationSpecific
        backend:
          service:
            name: my-app-service
            port:
              number: 80
---
apiVersion: networking.gke.io/v1
kind: ManagedCertificate
metadata:
  name: my-app-cert
spec:
  domains:
    - example.com
    - www.example.com
```

```bash
# Reserve static IP
gcloud compute addresses create web-static-ip --global

# Apply ingress
kubectl apply -f ingress.yaml

# Check ingress status
kubectl get ingress my-app-ingress
kubectl describe ingress my-app-ingress
```

## Cloud Functions

### Node.js Cloud Function

```javascript
// index.js
const functions = require('@google-cloud/functions-framework');

// HTTP function
functions.http('helloHttp', (req, res) => {
  console.log('Request received:', req.method, req.path);

  // CORS headers
  res.set('Access-Control-Allow-Origin', '*');

  if (req.method === 'OPTIONS') {
    res.set('Access-Control-Allow-Methods', 'GET, POST');
    res.set('Access-Control-Allow-Headers', 'Content-Type');
    res.set('Access-Control-Max-Age', '3600');
    res.status(204).send('');
    return;
  }

  const name = req.query.name || req.body.name || 'World';

  res.status(200).json({
    message: `Hello ${name}!`,
    timestamp: new Date().toISOString()
  });
});

// Cloud Event function (Pub/Sub)
functions.cloudEvent('helloPubSub', cloudEvent => {
  const base64Data = cloudEvent.data.message.data;
  const data = Buffer.from(base64Data, 'base64').toString();

  console.log(`Message received: ${data}`);
  console.log(`Event ID: ${cloudEvent.id}`);
  console.log(`Event Type: ${cloudEvent.type}`);
});

// Cloud Storage function
functions.cloudEvent('helloGCS', cloudEvent => {
  const file = cloudEvent.data;

  console.log(`File: ${file.name}`);
  console.log(`Bucket: ${file.bucket}`);
  console.log(`Event Type: ${cloudEvent.type}`);

  // Process file
  if (file.name.endsWith('.jpg')) {
    console.log('Processing image:', file.name);
    // Add image processing logic
  }
});
```

### Deploy Cloud Function

```bash
# Deploy HTTP function
gcloud functions deploy hello-http \
  --gen2 \
  --runtime nodejs18 \
  --region us-central1 \
  --source . \
  --entry-point helloHttp \
  --trigger-http \
  --allow-unauthenticated \
  --memory 256MB \
  --timeout 60s \
  --max-instances 10 \
  --set-env-vars NODE_ENV=production

# Deploy Pub/Sub triggered function
gcloud functions deploy hello-pubsub \
  --gen2 \
  --runtime nodejs18 \
  --region us-central1 \
  --source . \
  --entry-point helloPubSub \
  --trigger-topic my-topic \
  --memory 256MB

# Deploy Cloud Storage triggered function
gcloud functions deploy hello-gcs \
  --gen2 \
  --runtime nodejs18 \
  --region us-central1 \
  --source . \
  --entry-point helloGCS \
  --trigger-bucket my-bucket \
  --trigger-event google.cloud.storage.object.v1.finalized \
  --memory 512MB

# Get function details
gcloud functions describe hello-http \
  --gen2 \
  --region us-central1

# View logs
gcloud functions logs read hello-http \
  --gen2 \
  --region us-central1 \
  --limit 50

# Delete function
gcloud functions delete hello-http \
  --gen2 \
  --region us-central1
```

## Deployment Manager

### Deployment Configuration

```yaml
# deployment.yaml
imports:
- path: network.jinja
- path: compute.jinja

resources:
- name: production-network
  type: network.jinja
  properties:
    region: us-central1

- name: production-instances
  type: compute.jinja
  properties:
    zone: us-central1-a
    machineType: e2-medium
    network: $(ref.production-network.selfLink)
    count: 3
```

### Network Template

```jinja
# network.jinja
resources:
- name: {{ env["deployment"] }}-network
  type: compute.v1.network
  properties:
    autoCreateSubnetworks: false

- name: {{ env["deployment"] }}-subnet
  type: compute.v1.subnetwork
  properties:
    region: {{ properties["region"] }}
    network: $(ref.{{ env["deployment"] }}-network.selfLink)
    ipCidrRange: 10.0.0.0/24

- name: {{ env["deployment"] }}-firewall-allow-internal
  type: compute.v1.firewall
  properties:
    network: $(ref.{{ env["deployment"] }}-network.selfLink)
    sourceRanges:
    - 10.0.0.0/24
    allowed:
    - IPProtocol: tcp
      ports:
      - 1-65535
    - IPProtocol: udp
      ports:
      - 1-65535
    - IPProtocol: icmp

- name: {{ env["deployment"] }}-firewall-allow-http
  type: compute.v1.firewall
  properties:
    network: $(ref.{{ env["deployment"] }}-network.selfLink)
    sourceRanges:
    - 0.0.0.0/0
    allowed:
    - IPProtocol: tcp
      ports:
      - 80
      - 443

outputs:
- name: networkName
  value: $(ref.{{ env["deployment"] }}-network.name)
- name: subnetName
  value: $(ref.{{ env["deployment"] }}-subnet.name)
```

### Compute Template

```jinja
# compute.jinja
resources:
{% for i in range(properties['count']) %}
- name: {{ env["deployment"] }}-instance-{{ i }}
  type: compute.v1.instance
  properties:
    zone: {{ properties["zone"] }}
    machineType: zones/{{ properties["zone"] }}/machineTypes/{{ properties["machineType"] }}
    disks:
    - deviceName: boot
      type: PERSISTENT
      boot: true
      autoDelete: true
      initializeParams:
        sourceImage: projects/ubuntu-os-cloud/global/images/family/ubuntu-2204-lts
        diskSizeGb: 50
    networkInterfaces:
    - network: {{ properties["network"] }}
      accessConfigs:
      - name: External NAT
        type: ONE_TO_ONE_NAT
    metadata:
      items:
      - key: startup-script
        value: |
          #!/bin/bash
          apt-get update
          apt-get install -y nginx
          systemctl start nginx
    tags:
      items:
      - http-server
{% endfor %}
```

### Deploy with Deployment Manager

```bash
# Create deployment
gcloud deployment-manager deployments create production \
  --config deployment.yaml

# Update deployment
gcloud deployment-manager deployments update production \
  --config deployment.yaml

# Describe deployment
gcloud deployment-manager deployments describe production

# Delete deployment
gcloud deployment-manager deployments delete production
```

## Terraform on GCP

### Provider Configuration

```hcl
# main.tf
terraform {
  required_version = ">= 1.0"

  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 5.0"
    }
  }

  backend "gcs" {
    bucket = "my-terraform-state"
    prefix = "terraform/state"
  }
}

provider "google" {
  project = var.project_id
  region  = var.region
}

provider "google-beta" {
  project = var.project_id
  region  = var.region
}

# VPC Network
resource "google_compute_network" "vpc" {
  name                    = "${var.environment}-vpc"
  auto_create_subnetworks = false
  routing_mode            = "REGIONAL"
}

resource "google_compute_subnetwork" "subnet" {
  name          = "${var.environment}-subnet"
  ip_cidr_range = "10.0.0.0/24"
  region        = var.region
  network       = google_compute_network.vpc.id

  secondary_ip_range {
    range_name    = "pods"
    ip_cidr_range = "10.1.0.0/16"
  }

  secondary_ip_range {
    range_name    = "services"
    ip_cidr_range = "10.2.0.0/16"
  }
}

# Firewall Rules
resource "google_compute_firewall" "allow_internal" {
  name    = "${var.environment}-allow-internal"
  network = google_compute_network.vpc.name

  allow {
    protocol = "tcp"
    ports    = ["0-65535"]
  }

  allow {
    protocol = "udp"
    ports    = ["0-65535"]
  }

  allow {
    protocol = "icmp"
  }

  source_ranges = ["10.0.0.0/8"]
}

resource "google_compute_firewall" "allow_http" {
  name    = "${var.environment}-allow-http"
  network = google_compute_network.vpc.name

  allow {
    protocol = "tcp"
    ports    = ["80", "443"]
  }

  source_ranges = ["0.0.0.0/0"]
  target_tags   = ["http-server"]
}

# GKE Cluster
resource "google_container_cluster" "primary" {
  name     = "${var.environment}-gke-cluster"
  location = var.region

  # We can't create a cluster with no node pool defined, but we want to only use
  # separately managed node pools. So we create the smallest possible default
  # node pool and immediately delete it.
  remove_default_node_pool = true
  initial_node_count       = 1

  network    = google_compute_network.vpc.name
  subnetwork = google_compute_subnetwork.subnet.name

  ip_allocation_policy {
    cluster_secondary_range_name  = "pods"
    services_secondary_range_name = "services"
  }

  workload_identity_config {
    workload_pool = "${var.project_id}.svc.id.goog"
  }

  addons_config {
    http_load_balancing {
      disabled = false
    }
    horizontal_pod_autoscaling {
      disabled = false
    }
  }

  maintenance_policy {
    daily_maintenance_window {
      start_time = "03:00"
    }
  }
}

resource "google_container_node_pool" "primary_nodes" {
  name       = "${var.environment}-node-pool"
  location   = var.region
  cluster    = google_container_cluster.primary.name
  node_count = var.gke_num_nodes

  autoscaling {
    min_node_count = var.gke_min_nodes
    max_node_count = var.gke_max_nodes
  }

  node_config {
    machine_type = var.gke_machine_type
    disk_size_gb = 100
    disk_type    = "pd-standard"

    oauth_scopes = [
      "https://www.googleapis.com/auth/cloud-platform"
    ]

    labels = {
      environment = var.environment
    }

    tags = ["gke-node", "${var.environment}-gke"]

    metadata = {
      disable-legacy-endpoints = "true"
    }

    workload_metadata_config {
      mode = "GKE_METADATA"
    }
  }

  management {
    auto_repair  = true
    auto_upgrade = true
  }
}

# Cloud Run Service
resource "google_cloud_run_service" "app" {
  name     = "${var.environment}-app"
  location = var.region

  template {
    spec {
      containers {
        image = var.app_image

        ports {
          container_port = 8080
        }

        env {
          name  = "NODE_ENV"
          value = var.environment
        }

        env {
          name = "DATABASE_URL"
          value_from {
            secret_key_ref {
              name = google_secret_manager_secret.database_url.secret_id
              key  = "latest"
            }
          }
        }

        resources {
          limits = {
            cpu    = "1"
            memory = "512Mi"
          }
        }
      }

      container_concurrency = 80
      timeout_seconds       = 300

      service_account_name = google_service_account.cloud_run.email
    }

    metadata {
      annotations = {
        "autoscaling.knative.dev/minScale" = "1"
        "autoscaling.knative.dev/maxScale" = "10"
        "run.googleapis.com/cpu-throttling" = "false"
      }
    }
  }

  traffic {
    percent         = 100
    latest_revision = true
  }
}

# Allow public access
resource "google_cloud_run_service_iam_member" "public" {
  service  = google_cloud_run_service.app.name
  location = google_cloud_run_service.app.location
  role     = "roles/run.invoker"
  member   = "allUsers"
}

# Service Account
resource "google_service_account" "cloud_run" {
  account_id   = "${var.environment}-cloud-run-sa"
  display_name = "Cloud Run Service Account"
}

# Secret Manager
resource "google_secret_manager_secret" "database_url" {
  secret_id = "${var.environment}-database-url"

  replication {
    automatic = true
  }
}

# Grant Cloud Run access to secrets
resource "google_secret_manager_secret_iam_member" "cloud_run_secret_access" {
  secret_id = google_secret_manager_secret.database_url.id
  role      = "roles/secretmanager.secretAccessor"
  member    = "serviceAccount:${google_service_account.cloud_run.email}"
}

# Outputs
output "cloud_run_url" {
  value       = google_cloud_run_service.app.status[0].url
  description = "Cloud Run service URL"
}

output "gke_cluster_name" {
  value       = google_container_cluster.primary.name
  description = "GKE cluster name"
}

output "gke_cluster_endpoint" {
  value       = google_container_cluster.primary.endpoint
  description = "GKE cluster endpoint"
  sensitive   = true
}
```

### Variables

```hcl
# variables.tf
variable "project_id" {
  description = "GCP Project ID"
  type        = string
}

variable "region" {
  description = "GCP region"
  type        = string
  default     = "us-central1"
}

variable "environment" {
  description = "Environment name"
  type        = string
}

variable "app_image" {
  description = "Container image for the application"
  type        = string
}

variable "gke_machine_type" {
  description = "GKE node machine type"
  type        = string
  default     = "n1-standard-2"
}

variable "gke_num_nodes" {
  description = "Number of GKE nodes"
  type        = number
  default     = 3
}

variable "gke_min_nodes" {
  description = "Minimum number of GKE nodes"
  type        = number
  default     = 2
}

variable "gke_max_nodes" {
  description = "Maximum number of GKE nodes"
  type        = number
  default     = 10
}
```

### Terraform Commands

```bash
# Initialize
terraform init

# Plan
terraform plan -var-file=production.tfvars

# Apply
terraform apply -var-file=production.tfvars

# Destroy
terraform destroy -var-file=production.tfvars

# Format
terraform fmt -recursive

# Validate
terraform validate

# Output values
terraform output

# Get GKE credentials
gcloud container clusters get-credentials $(terraform output -raw gke_cluster_name) --region=$(terraform output -raw region)
```

## Best Practices

### Security

1. **IAM and Service Accounts**: Use least privilege principle
2. **VPC Service Controls**: Protect sensitive data
3. **Secret Management**: Use Secret Manager for sensitive data
4. **Binary Authorization**: Enforce deployment policies
5. **Shielded VMs**: Use shielded nodes for GKE

### High Availability

1. **Regional Resources**: Deploy across multiple zones
2. **Load Balancing**: Use Cloud Load Balancing
3. **Auto-scaling**: Configure autoscaling for all services
4. **Health Checks**: Implement comprehensive health checks
5. **Disaster Recovery**: Set up backup and recovery procedures

### Cost Optimization

1. **Committed Use Discounts**: Purchase for predictable workloads
2. **Preemptible VMs**: Use for fault-tolerant workloads
3. **Autoscaling**: Scale down during low traffic
4. **Cloud Run**: Pay only for actual usage
5. **Resource Monitoring**: Monitor and optimize resource usage

### Monitoring and Logging

1. **Cloud Monitoring**: Set up dashboards and alerts
2. **Cloud Logging**: Centralize application logs
3. **Error Reporting**: Track and analyze errors
4. **Cloud Trace**: Implement distributed tracing
5. **Cloud Profiler**: Profile application performance

### CI/CD Integration

1. **Cloud Build**: Automate builds and deployments
2. **Artifact Registry**: Store container images
3. **Binary Authorization**: Enforce image signing
4. **Progressive Rollouts**: Use canary and blue-green deployments
5. **Automated Testing**: Integrate testing in pipelines

## Related Documentation

- [Docker Guide](docker.md)
- [Kubernetes Guide](kubernetes.md)
- [GitHub Actions CI/CD](../cicd/github-actions.md)
