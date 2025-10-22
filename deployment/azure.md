# Azure Deployment Guide

Complete guide for deploying applications on Microsoft Azure using various compute services and infrastructure-as-code tools.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Azure App Service](#azure-app-service)
- [Azure Container Instances (ACI)](#azure-container-instances-aci)
- [Azure Kubernetes Service (AKS)](#azure-kubernetes-service-aks)
- [Azure Functions](#azure-functions)
- [Azure Virtual Machines](#azure-virtual-machines)
- [ARM Templates](#arm-templates)
- [Bicep](#bicep)
- [Terraform on Azure](#terraform-on-azure)
- [Best Practices](#best-practices)

## Prerequisites

### Install Azure CLI

```bash
# Install Azure CLI on Linux
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

# Install on macOS
brew install azure-cli

# Login
az login

# Set default subscription
az account set --subscription "Your Subscription Name"

# List locations
az account list-locations --output table

# Set default location
az config set defaults.location=eastus
```

### Install Additional Tools

```bash
# Install kubectl
az aks install-cli

# Install Bicep
az bicep install

# Upgrade Bicep
az bicep upgrade
```

## Azure App Service

### Deploy Web App with Azure CLI

```bash
# Create resource group
az group create \
  --name myResourceGroup \
  --location eastus

# Create App Service plan
az appservice plan create \
  --name myAppServicePlan \
  --resource-group myResourceGroup \
  --sku B1 \
  --is-linux

# Create web app (Node.js)
az webapp create \
  --resource-group myResourceGroup \
  --plan myAppServicePlan \
  --name myapp-unique-name \
  --runtime "NODE:18-lts" \
  --deployment-local-git

# Configure app settings
az webapp config appsettings set \
  --resource-group myResourceGroup \
  --name myapp-unique-name \
  --settings \
    NODE_ENV=production \
    API_URL=https://api.example.com

# Set connection string
az webapp config connection-string set \
  --resource-group myResourceGroup \
  --name myapp-unique-name \
  --connection-string-type SQLAzure \
  --settings DefaultConnection="Server=tcp:myserver.database.windows.net,1433;Database=mydb"

# Enable Application Insights
az monitor app-insights component create \
  --app myapp-insights \
  --location eastus \
  --resource-group myResourceGroup \
  --application-type web

# Link to web app
APPINSIGHTS_KEY=$(az monitor app-insights component show \
  --app myapp-insights \
  --resource-group myResourceGroup \
  --query instrumentationKey -o tsv)

az webapp config appsettings set \
  --resource-group myResourceGroup \
  --name myapp-unique-name \
  --settings APPINSIGHTS_INSTRUMENTATIONKEY=$APPINSIGHTS_KEY

# Configure custom domain
az webapp config hostname add \
  --resource-group myResourceGroup \
  --webapp-name myapp-unique-name \
  --hostname www.example.com

# Enable HTTPS
az webapp update \
  --resource-group myResourceGroup \
  --name myapp-unique-name \
  --https-only true

# Scale up
az appservice plan update \
  --name myAppServicePlan \
  --resource-group myResourceGroup \
  --sku P1V2

# Scale out (manual)
az appservice plan update \
  --name myAppServicePlan \
  --resource-group myResourceGroup \
  --number-of-workers 3

# Configure autoscale
az monitor autoscale create \
  --resource-group myResourceGroup \
  --resource myAppServicePlan \
  --resource-type Microsoft.Web/serverfarms \
  --name autoscale-plan \
  --min-count 2 \
  --max-count 10 \
  --count 3

az monitor autoscale rule create \
  --resource-group myResourceGroup \
  --autoscale-name autoscale-plan \
  --condition "CpuPercentage > 75 avg 5m" \
  --scale out 1

az monitor autoscale rule create \
  --resource-group myResourceGroup \
  --autoscale-name autoscale-plan \
  --condition "CpuPercentage < 25 avg 5m" \
  --scale in 1
```

### Deploy from GitHub

```bash
# Configure GitHub deployment
az webapp deployment source config \
  --name myapp-unique-name \
  --resource-group myResourceGroup \
  --repo-url https://github.com/username/repo \
  --branch main \
  --manual-integration

# Deploy from local Git
git remote add azure <git-url-from-webapp-create>
git push azure main

# Deploy ZIP
az webapp deployment source config-zip \
  --resource-group myResourceGroup \
  --name myapp-unique-name \
  --src app.zip
```

### Deploy Container to App Service

```bash
# Create container-based web app
az webapp create \
  --resource-group myResourceGroup \
  --plan myAppServicePlan \
  --name myapp-container \
  --deployment-container-image-name myregistry.azurecr.io/myapp:latest

# Configure registry credentials
az webapp config container set \
  --name myapp-container \
  --resource-group myResourceGroup \
  --docker-custom-image-name myregistry.azurecr.io/myapp:latest \
  --docker-registry-server-url https://myregistry.azurecr.io \
  --docker-registry-server-user <username> \
  --docker-registry-server-password <password>

# Enable continuous deployment
az webapp deployment container config \
  --name myapp-container \
  --resource-group myResourceGroup \
  --enable-cd true

# Get webhook URL
az webapp deployment container show-cd-url \
  --name myapp-container \
  --resource-group myResourceGroup
```

## Azure Container Instances (ACI)

### Deploy Single Container

```bash
# Create container instance
az container create \
  --resource-group myResourceGroup \
  --name mycontainer \
  --image mcr.microsoft.com/azuredocs/aci-helloworld \
  --dns-name-label myapp-dns \
  --ports 80 \
  --cpu 1 \
  --memory 1.5 \
  --environment-variables \
    NODE_ENV=production \
    API_URL=https://api.example.com

# Create from private registry
az container create \
  --resource-group myResourceGroup \
  --name myapp-container \
  --image myregistry.azurecr.io/myapp:latest \
  --registry-login-server myregistry.azurecr.io \
  --registry-username <username> \
  --registry-password <password> \
  --dns-name-label myapp \
  --ports 8080 \
  --cpu 2 \
  --memory 4 \
  --environment-variables NODE_ENV=production \
  --secure-environment-variables DATABASE_PASSWORD=<password>

# Show container details
az container show \
  --resource-group myResourceGroup \
  --name myapp-container \
  --output table

# Get logs
az container logs \
  --resource-group myResourceGroup \
  --name myapp-container

# Execute command in container
az container exec \
  --resource-group myResourceGroup \
  --name myapp-container \
  --exec-command "/bin/sh"

# Delete container
az container delete \
  --resource-group myResourceGroup \
  --name myapp-container \
  --yes
```

### Multi-Container Group with YAML

```yaml
# container-group.yaml
apiVersion: 2019-12-01
location: eastus
name: mycontainergroup
properties:
  containers:
  - name: web
    properties:
      image: myregistry.azurecr.io/web:latest
      resources:
        requests:
          cpu: 1.0
          memoryInGb: 1.5
      ports:
      - port: 80
        protocol: TCP
      environmentVariables:
      - name: NODE_ENV
        value: production
      - name: DATABASE_HOST
        value: db
      - name: DATABASE_PASSWORD
        secureValue: <password>
  - name: db
    properties:
      image: postgres:15
      resources:
        requests:
          cpu: 1.0
          memoryInGb: 2.0
      environmentVariables:
      - name: POSTGRES_DB
        value: myapp
      - name: POSTGRES_USER
        value: admin
      - name: POSTGRES_PASSWORD
        secureValue: <password>
      volumeMounts:
      - name: postgres-data
        mountPath: /var/lib/postgresql/data
  volumes:
  - name: postgres-data
    azureFile:
      shareName: postgres-data
      storageAccountName: mystorageaccount
      storageAccountKey: <storage-key>
  imageRegistryCredentials:
  - server: myregistry.azurecr.io
    username: <username>
    password: <password>
  ipAddress:
    type: Public
    ports:
    - protocol: TCP
      port: 80
    dnsNameLabel: myapp-containergroup
  osType: Linux
  restartPolicy: Always
tags: {}
type: Microsoft.ContainerInstance/containerGroups
```

```bash
# Deploy container group
az container create \
  --resource-group myResourceGroup \
  --file container-group.yaml
```

## Azure Kubernetes Service (AKS)

### Create AKS Cluster

```bash
# Create resource group
az group create \
  --name myAKSResourceGroup \
  --location eastus

# Create AKS cluster
az aks create \
  --resource-group myAKSResourceGroup \
  --name myAKSCluster \
  --node-count 3 \
  --node-vm-size Standard_DS2_v2 \
  --enable-managed-identity \
  --enable-addons monitoring \
  --enable-cluster-autoscaler \
  --min-count 2 \
  --max-count 10 \
  --network-plugin azure \
  --network-policy calico \
  --generate-ssh-keys

# Create with Azure CNI and specific network configuration
az aks create \
  --resource-group myAKSResourceGroup \
  --name myAKSCluster \
  --node-count 3 \
  --network-plugin azure \
  --vnet-subnet-id /subscriptions/<sub-id>/resourceGroups/myVNetRG/providers/Microsoft.Network/virtualNetworks/myVNet/subnets/myAKSSubnet \
  --docker-bridge-address 172.17.0.1/16 \
  --dns-service-ip 10.2.0.10 \
  --service-cidr 10.2.0.0/24 \
  --enable-managed-identity \
  --attach-acr myregistry

# Get credentials
az aks get-credentials \
  --resource-group myAKSResourceGroup \
  --name myAKSCluster

# Verify connection
kubectl get nodes

# Add node pool
az aks nodepool add \
  --resource-group myAKSResourceGroup \
  --cluster-name myAKSCluster \
  --name highcpu \
  --node-count 2 \
  --node-vm-size Standard_F8s_v2 \
  --node-taints workload=cpu:NoSchedule \
  --labels workload=cpu

# Scale node pool
az aks nodepool scale \
  --resource-group myAKSResourceGroup \
  --cluster-name myAKSCluster \
  --name nodepool1 \
  --node-count 5

# Upgrade cluster
az aks upgrade \
  --resource-group myAKSResourceGroup \
  --name myAKSCluster \
  --kubernetes-version 1.27.7

# Stop cluster (to save costs)
az aks stop \
  --resource-group myAKSResourceGroup \
  --name myAKSCluster

# Start cluster
az aks start \
  --resource-group myAKSResourceGroup \
  --name myAKSCluster
```

### Deploy Application to AKS

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
  labels:
    app: myapp
spec:
  replicas: 3
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: app
        image: myregistry.azurecr.io/myapp:latest
        ports:
        - containerPort: 8080
        env:
        - name: NODE_ENV
          value: production
        resources:
          requests:
            cpu: 250m
            memory: 256Mi
          limits:
            cpu: 500m
            memory: 512Mi
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: myapp-service
spec:
  type: LoadBalancer
  ports:
  - port: 80
    targetPort: 8080
  selector:
    app: myapp
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: myapp-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: myapp
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
```

```bash
# Deploy application
kubectl apply -f deployment.yaml

# Check deployment
kubectl get deployments
kubectl get pods
kubectl get services

# Get external IP
kubectl get service myapp-service

# View logs
kubectl logs -f deployment/myapp

# Scale manually
kubectl scale deployment myapp --replicas=5
```

### Ingress Controller with Application Gateway

```bash
# Enable Application Gateway Ingress Controller
az aks enable-addons \
  --resource-group myAKSResourceGroup \
  --name myAKSCluster \
  --addons ingress-appgw \
  --appgw-name myApplicationGateway \
  --appgw-subnet-id /subscriptions/<sub-id>/resourceGroups/myVNetRG/providers/Microsoft.Network/virtualNetworks/myVNet/subnets/myAGSubnet
```

```yaml
# ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: myapp-ingress
  annotations:
    kubernetes.io/ingress.class: azure/application-gateway
    appgw.ingress.kubernetes.io/ssl-redirect: "true"
    appgw.ingress.kubernetes.io/connection-draining: "true"
    appgw.ingress.kubernetes.io/connection-draining-timeout: "30"
spec:
  tls:
  - hosts:
    - example.com
    secretName: tls-secret
  rules:
  - host: example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: myapp-service
            port:
              number: 80
```

## Azure Functions

### Node.js Function

```javascript
// HttpTrigger/index.js
module.exports = async function (context, req) {
    context.log('HTTP trigger function processed a request.');

    const name = req.query.name || (req.body && req.body.name);

    if (name) {
        context.res = {
            status: 200,
            body: {
                message: `Hello, ${name}!`,
                timestamp: new Date().toISOString()
            },
            headers: {
                'Content-Type': 'application/json'
            }
        };
    } else {
        context.res = {
            status: 400,
            body: {
                error: "Please pass a name on the query string or in the request body"
            }
        };
    }
};
```

### Function Configuration

```json
{
  "bindings": [
    {
      "authLevel": "function",
      "type": "httpTrigger",
      "direction": "in",
      "name": "req",
      "methods": [
        "get",
        "post"
      ]
    },
    {
      "type": "http",
      "direction": "out",
      "name": "res"
    }
  ]
}
```

### Deploy Azure Functions

```bash
# Create storage account
az storage account create \
  --name myfunctionsstorage \
  --location eastus \
  --resource-group myResourceGroup \
  --sku Standard_LRS

# Create function app (consumption plan)
az functionapp create \
  --resource-group myResourceGroup \
  --consumption-plan-location eastus \
  --runtime node \
  --runtime-version 18 \
  --functions-version 4 \
  --name myfunction-app-unique \
  --storage-account myfunctionsstorage

# Create function app (premium plan)
az functionapp plan create \
  --resource-group myResourceGroup \
  --name myPremiumPlan \
  --location eastus \
  --sku EP1 \
  --is-linux

az functionapp create \
  --resource-group myResourceGroup \
  --name myfunction-premium \
  --storage-account myfunctionsstorage \
  --plan myPremiumPlan \
  --runtime node \
  --runtime-version 18 \
  --functions-version 4

# Configure app settings
az functionapp config appsettings set \
  --name myfunction-app-unique \
  --resource-group myResourceGroup \
  --settings \
    NODE_ENV=production \
    API_KEY=your-api-key

# Deploy from local
func azure functionapp publish myfunction-app-unique

# Deploy from ZIP
az functionapp deployment source config-zip \
  --resource-group myResourceGroup \
  --name myfunction-app-unique \
  --src function.zip

# Get function keys
az functionapp keys list \
  --name myfunction-app-unique \
  --resource-group myResourceGroup

# View logs
az functionapp log tail \
  --name myfunction-app-unique \
  --resource-group myResourceGroup
```

## Azure Virtual Machines

### Create VM with Custom Script

```bash
# Create VM
az vm create \
  --resource-group myResourceGroup \
  --name myVM \
  --image UbuntuLTS \
  --size Standard_DS2_v2 \
  --admin-username azureuser \
  --generate-ssh-keys \
  --public-ip-sku Standard \
  --custom-data cloud-init.txt

# cloud-init.txt
cat > cloud-init.txt << 'EOF'
#cloud-config
package_upgrade: true
packages:
  - nginx
  - nodejs
  - npm
runcmd:
  - systemctl start nginx
  - systemctl enable nginx
  - npm install -g pm2
EOF

# Open port 80
az vm open-port \
  --port 80 \
  --resource-group myResourceGroup \
  --name myVM

# Run command on VM
az vm run-command invoke \
  --resource-group myResourceGroup \
  --name myVM \
  --command-id RunShellScript \
  --scripts "sudo apt-get update && sudo apt-get install -y nginx"

# Create VM scale set
az vmss create \
  --resource-group myResourceGroup \
  --name myScaleSet \
  --image UbuntuLTS \
  --upgrade-policy-mode automatic \
  --instance-count 3 \
  --admin-username azureuser \
  --generate-ssh-keys \
  --load-balancer myLoadBalancer

# Configure autoscale
az monitor autoscale create \
  --resource-group myResourceGroup \
  --resource myScaleSet \
  --resource-type Microsoft.Compute/virtualMachineScaleSets \
  --name autoscale \
  --min-count 2 \
  --max-count 10 \
  --count 3

az monitor autoscale rule create \
  --resource-group myResourceGroup \
  --autoscale-name autoscale \
  --condition "Percentage CPU > 75 avg 5m" \
  --scale out 1
```

## ARM Templates

### Complete Infrastructure Template

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "environment": {
      "type": "string",
      "defaultValue": "production",
      "allowedValues": [
        "development",
        "staging",
        "production"
      ]
    },
    "appServicePlanSku": {
      "type": "string",
      "defaultValue": "P1v2"
    },
    "dockerImage": {
      "type": "string",
      "metadata": {
        "description": "Docker image for the web app"
      }
    },
    "registryUrl": {
      "type": "string",
      "defaultValue": "https://myregistry.azurecr.io"
    },
    "registryUsername": {
      "type": "string"
    },
    "registryPassword": {
      "type": "securestring"
    }
  },
  "variables": {
    "appServicePlanName": "[concat(parameters('environment'), '-plan')]",
    "webAppName": "[concat(parameters('environment'), '-webapp-', uniqueString(resourceGroup().id))]",
    "appInsightsName": "[concat(parameters('environment'), '-insights')]"
  },
  "resources": [
    {
      "type": "Microsoft.Web/serverfarms",
      "apiVersion": "2022-03-01",
      "name": "[variables('appServicePlanName')]",
      "location": "[resourceGroup().location]",
      "sku": {
        "name": "[parameters('appServicePlanSku')]"
      },
      "kind": "linux",
      "properties": {
        "reserved": true
      }
    },
    {
      "type": "Microsoft.Insights/components",
      "apiVersion": "2020-02-02",
      "name": "[variables('appInsightsName')]",
      "location": "[resourceGroup().location]",
      "kind": "web",
      "properties": {
        "Application_Type": "web",
        "Request_Source": "rest"
      }
    },
    {
      "type": "Microsoft.Web/sites",
      "apiVersion": "2022-03-01",
      "name": "[variables('webAppName')]",
      "location": "[resourceGroup().location]",
      "dependsOn": [
        "[resourceId('Microsoft.Web/serverfarms', variables('appServicePlanName'))]",
        "[resourceId('Microsoft.Insights/components', variables('appInsightsName'))]"
      ],
      "kind": "app,linux,container",
      "properties": {
        "serverFarmId": "[resourceId('Microsoft.Web/serverfarms', variables('appServicePlanName'))]",
        "siteConfig": {
          "linuxFxVersion": "[concat('DOCKER|', parameters('dockerImage'))]",
          "appSettings": [
            {
              "name": "WEBSITES_ENABLE_APP_SERVICE_STORAGE",
              "value": "false"
            },
            {
              "name": "DOCKER_REGISTRY_SERVER_URL",
              "value": "[parameters('registryUrl')]"
            },
            {
              "name": "DOCKER_REGISTRY_SERVER_USERNAME",
              "value": "[parameters('registryUsername')]"
            },
            {
              "name": "DOCKER_REGISTRY_SERVER_PASSWORD",
              "value": "[parameters('registryPassword')]"
            },
            {
              "name": "APPINSIGHTS_INSTRUMENTATIONKEY",
              "value": "[reference(resourceId('Microsoft.Insights/components', variables('appInsightsName'))).InstrumentationKey]"
            },
            {
              "name": "NODE_ENV",
              "value": "[parameters('environment')]"
            }
          ],
          "alwaysOn": true,
          "http20Enabled": true,
          "minTlsVersion": "1.2",
          "ftpsState": "Disabled"
        },
        "httpsOnly": true
      }
    }
  ],
  "outputs": {
    "webAppUrl": {
      "type": "string",
      "value": "[concat('https://', reference(resourceId('Microsoft.Web/sites', variables('webAppName'))).defaultHostName)]"
    },
    "webAppName": {
      "type": "string",
      "value": "[variables('webAppName')]"
    }
  }
}
```

### Parameters File

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentParameters.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "environment": {
      "value": "production"
    },
    "appServicePlanSku": {
      "value": "P1v2"
    },
    "dockerImage": {
      "value": "myregistry.azurecr.io/myapp:latest"
    },
    "registryUrl": {
      "value": "https://myregistry.azurecr.io"
    },
    "registryUsername": {
      "value": "myregistry"
    },
    "registryPassword": {
      "value": "password-here"
    }
  }
}
```

### Deploy ARM Template

```bash
# Validate template
az deployment group validate \
  --resource-group myResourceGroup \
  --template-file template.json \
  --parameters @parameters.json

# Deploy template
az deployment group create \
  --resource-group myResourceGroup \
  --template-file template.json \
  --parameters @parameters.json

# Deploy with inline parameters
az deployment group create \
  --resource-group myResourceGroup \
  --template-file template.json \
  --parameters environment=production dockerImage=myapp:v2

# Show deployment
az deployment group show \
  --resource-group myResourceGroup \
  --name <deployment-name>

# Delete deployment
az deployment group delete \
  --resource-group myResourceGroup \
  --name <deployment-name>
```

## Bicep

### Main Bicep File

```bicep
// main.bicep
@description('Environment name')
@allowed([
  'development'
  'staging'
  'production'
])
param environment string = 'production'

@description('Location for all resources')
param location string = resourceGroup().location

@description('App Service Plan SKU')
param appServicePlanSku string = 'P1v2'

@description('Docker image')
param dockerImage string

@description('Container Registry URL')
param registryUrl string = 'https://myregistry.azurecr.io'

@description('Container Registry username')
param registryUsername string

@secure()
@description('Container Registry password')
param registryPassword string

// Variables
var appServicePlanName = '${environment}-plan'
var webAppName = '${environment}-webapp-${uniqueString(resourceGroup().id)}'
var appInsightsName = '${environment}-insights'

// App Service Plan
resource appServicePlan 'Microsoft.Web/serverfarms@2022-03-01' = {
  name: appServicePlanName
  location: location
  sku: {
    name: appServicePlanSku
  }
  kind: 'linux'
  properties: {
    reserved: true
  }
}

// Application Insights
resource appInsights 'Microsoft.Insights/components@2020-02-02' = {
  name: appInsightsName
  location: location
  kind: 'web'
  properties: {
    Application_Type: 'web'
    Request_Source: 'rest'
  }
}

// Web App
resource webApp 'Microsoft.Web/sites@2022-03-01' = {
  name: webAppName
  location: location
  kind: 'app,linux,container'
  properties: {
    serverFarmId: appServicePlan.id
    siteConfig: {
      linuxFxVersion: 'DOCKER|${dockerImage}'
      appSettings: [
        {
          name: 'WEBSITES_ENABLE_APP_SERVICE_STORAGE'
          value: 'false'
        }
        {
          name: 'DOCKER_REGISTRY_SERVER_URL'
          value: registryUrl
        }
        {
          name: 'DOCKER_REGISTRY_SERVER_USERNAME'
          value: registryUsername
        }
        {
          name: 'DOCKER_REGISTRY_SERVER_PASSWORD'
          value: registryPassword
        }
        {
          name: 'APPINSIGHTS_INSTRUMENTATIONKEY'
          value: appInsights.properties.InstrumentationKey
        }
        {
          name: 'NODE_ENV'
          value: environment
        }
      ]
      alwaysOn: true
      http20Enabled: true
      minTlsVersion: '1.2'
      ftpsState: 'Disabled'
    }
    httpsOnly: true
  }
}

// Outputs
output webAppUrl string = 'https://${webApp.properties.defaultHostName}'
output webAppName string = webApp.name
output appInsightsKey string = appInsights.properties.InstrumentationKey
```

### Deploy Bicep Template

```bash
# Build Bicep to ARM
az bicep build --file main.bicep

# Deploy Bicep
az deployment group create \
  --resource-group myResourceGroup \
  --template-file main.bicep \
  --parameters \
    environment=production \
    dockerImage=myregistry.azurecr.io/myapp:latest \
    registryUsername=myregistry \
    registryPassword=<password>

# Deploy with parameters file
az deployment group create \
  --resource-group myResourceGroup \
  --template-file main.bicep \
  --parameters @parameters.json

# What-if analysis
az deployment group what-if \
  --resource-group myResourceGroup \
  --template-file main.bicep \
  --parameters @parameters.json
```

## Terraform on Azure

### Main Configuration

```hcl
# main.tf
terraform {
  required_version = ">= 1.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }

  backend "azurerm" {
    resource_group_name  = "terraform-state-rg"
    storage_account_name = "tfstate"
    container_name       = "tfstate"
    key                  = "production.terraform.tfstate"
  }
}

provider "azurerm" {
  features {}
}

# Resource Group
resource "azurerm_resource_group" "main" {
  name     = "${var.environment}-rg"
  location = var.location

  tags = {
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

# App Service Plan
resource "azurerm_service_plan" "main" {
  name                = "${var.environment}-plan"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  os_type             = "Linux"
  sku_name            = var.app_service_plan_sku
}

# Application Insights
resource "azurerm_application_insights" "main" {
  name                = "${var.environment}-insights"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  application_type    = "web"
}

# Container Registry
resource "azurerm_container_registry" "acr" {
  name                = "${var.environment}registry"
  resource_group_name = azurerm_resource_group.main.name
  location            = azurerm_resource_group.main.location
  sku                 = "Standard"
  admin_enabled       = true
}

# Linux Web App (Container)
resource "azurerm_linux_web_app" "main" {
  name                = "${var.environment}-webapp"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  service_plan_id     = azurerm_service_plan.main.id
  https_only          = true

  site_config {
    always_on         = true
    http2_enabled     = true
    minimum_tls_version = "1.2"
    ftps_state        = "Disabled"

    application_stack {
      docker_image     = var.docker_image
      docker_image_tag = var.docker_image_tag
    }
  }

  app_settings = {
    "WEBSITES_ENABLE_APP_SERVICE_STORAGE" = "false"
    "DOCKER_REGISTRY_SERVER_URL"          = "https://${azurerm_container_registry.acr.login_server}"
    "DOCKER_REGISTRY_SERVER_USERNAME"     = azurerm_container_registry.acr.admin_username
    "DOCKER_REGISTRY_SERVER_PASSWORD"     = azurerm_container_registry.acr.admin_password
    "APPINSIGHTS_INSTRUMENTATIONKEY"      = azurerm_application_insights.main.instrumentation_key
    "NODE_ENV"                            = var.environment
  }

  identity {
    type = "SystemAssigned"
  }
}

# AKS Cluster
resource "azurerm_kubernetes_cluster" "aks" {
  name                = "${var.environment}-aks"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  dns_prefix          = "${var.environment}-aks"
  kubernetes_version  = var.kubernetes_version

  default_node_pool {
    name                = "default"
    node_count          = var.node_count
    vm_size             = var.node_vm_size
    enable_auto_scaling = true
    min_count           = var.min_node_count
    max_count           = var.max_node_count
    os_disk_size_gb     = 100
  }

  identity {
    type = "SystemAssigned"
  }

  network_profile {
    network_plugin    = "azure"
    network_policy    = "calico"
    load_balancer_sku = "standard"
  }

  oms_agent {
    log_analytics_workspace_id = azurerm_log_analytics_workspace.main.id
  }

  tags = {
    Environment = var.environment
  }
}

# Log Analytics Workspace
resource "azurerm_log_analytics_workspace" "main" {
  name                = "${var.environment}-logs"
  location            = azurerm_resource_group.main.location
  resource_group_name = azurerm_resource_group.main.name
  sku                 = "PerGB2018"
  retention_in_days   = 30
}

# Attach ACR to AKS
resource "azurerm_role_assignment" "aks_acr" {
  principal_id                     = azurerm_kubernetes_cluster.aks.kubelet_identity[0].object_id
  role_definition_name             = "AcrPull"
  scope                            = azurerm_container_registry.acr.id
  skip_service_principal_aad_check = true
}

# Outputs
output "webapp_url" {
  value       = "https://${azurerm_linux_web_app.main.default_hostname}"
  description = "Web App URL"
}

output "aks_cluster_name" {
  value       = azurerm_kubernetes_cluster.aks.name
  description = "AKS Cluster Name"
}

output "acr_login_server" {
  value       = azurerm_container_registry.acr.login_server
  description = "Container Registry Login Server"
}
```

### Variables

```hcl
# variables.tf
variable "environment" {
  description = "Environment name"
  type        = string
}

variable "location" {
  description = "Azure region"
  type        = string
  default     = "eastus"
}

variable "app_service_plan_sku" {
  description = "App Service Plan SKU"
  type        = string
  default     = "P1v2"
}

variable "docker_image" {
  description = "Docker image name"
  type        = string
}

variable "docker_image_tag" {
  description = "Docker image tag"
  type        = string
  default     = "latest"
}

variable "kubernetes_version" {
  description = "Kubernetes version"
  type        = string
  default     = "1.27.7"
}

variable "node_count" {
  description = "Initial number of nodes"
  type        = number
  default     = 3
}

variable "node_vm_size" {
  description = "VM size for nodes"
  type        = string
  default     = "Standard_DS2_v2"
}

variable "min_node_count" {
  description = "Minimum number of nodes"
  type        = number
  default     = 2
}

variable "max_node_count" {
  description = "Maximum number of nodes"
  type        = number
  default     = 10
}
```

### Deploy with Terraform

```bash
# Initialize
terraform init

# Plan
terraform plan -var-file=production.tfvars

# Apply
terraform apply -var-file=production.tfvars

# Get AKS credentials
az aks get-credentials \
  --resource-group $(terraform output -raw resource_group_name) \
  --name $(terraform output -raw aks_cluster_name)

# Destroy
terraform destroy -var-file=production.tfvars
```

## Best Practices

### Security

1. **Managed Identities**: Use system-assigned or user-assigned managed identities
2. **Key Vault**: Store secrets in Azure Key Vault
3. **Network Security**: Use NSGs and Azure Firewall
4. **HTTPS Only**: Enforce HTTPS for all web applications
5. **RBAC**: Implement role-based access control

### High Availability

1. **Availability Zones**: Deploy across multiple zones
2. **Load Balancing**: Use Azure Load Balancer or Application Gateway
3. **Auto-scaling**: Configure autoscaling for all services
4. **Health Probes**: Implement comprehensive health checks
5. **Geo-redundancy**: Use geo-redundant storage and Traffic Manager

### Cost Optimization

1. **Reserved Instances**: Purchase reservations for predictable workloads
2. **Spot VMs**: Use spot instances for fault-tolerant workloads
3. **Auto-shutdown**: Configure auto-shutdown for dev/test VMs
4. **Right-sizing**: Monitor and adjust resource sizes
5. **Azure Hybrid Benefit**: Use existing licenses

### Monitoring

1. **Application Insights**: Monitor application performance
2. **Azure Monitor**: Set up comprehensive monitoring
3. **Log Analytics**: Centralize logging
4. **Alerts**: Configure alerts for critical metrics
5. **Diagnostics**: Enable diagnostic settings

## Related Documentation

- [Docker Guide](docker.md)
- [Kubernetes Guide](kubernetes.md)
- [GitHub Actions CI/CD](../cicd/github-actions.md)
