# Multi-Tenancy

## Overview

Multi-tenancy enables a single instance of the application to serve multiple independent organizations (tenants) while ensuring complete data isolation, security, and customization capabilities. This architecture provides cost efficiency, simplified maintenance, and scalability for enterprise deployments.

## Table of Contents

- [Tenant Isolation](#tenant-isolation)
- [Organization Management](#organization-management)
- [Resource Limits](#resource-limits)
- [Tenant Provisioning](#tenant-provisioning)
- [Data Partitioning](#data-partitioning)
- [Cross-Tenant Operations](#cross-tenant-operations)
- [Monitoring and Analytics](#monitoring-and-analytics)
- [Best Practices](#best-practices)

## Tenant Isolation

### Database Isolation Models

#### 1. Separate Database per Tenant

**Use Case**: Maximum isolation, regulatory compliance requirements

```sql
-- Tenant database creation
CREATE DATABASE tenant_acme_corp
    WITH OWNER = tenant_admin
    ENCODING = 'UTF8'
    LC_COLLATE = 'en_US.UTF-8'
    LC_CTYPE = 'en_US.UTF-8'
    TEMPLATE = template_tenant
    TABLESPACE = ts_tenant_data;

-- Grant permissions
GRANT CONNECT ON DATABASE tenant_acme_corp TO tenant_acme_corp_user;
GRANT USAGE ON SCHEMA public TO tenant_acme_corp_user;
```

**Advantages**:
- Complete data isolation
- Easy backup and restore per tenant
- Independent scaling and performance tuning
- Simplified compliance auditing

**Disadvantages**:
- Higher infrastructure costs
- More complex database management
- Schema migration overhead

#### 2. Shared Database with Separate Schemas

**Use Case**: Moderate isolation, cost optimization

```sql
-- Create tenant schema
CREATE SCHEMA tenant_acme;
CREATE SCHEMA tenant_globex;

-- Create tables within tenant schema
CREATE TABLE tenant_acme.users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Row-level security policy
ALTER TABLE tenant_acme.users ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation_policy ON tenant_acme.users
    USING (true)
    WITH CHECK (true);

-- Grant schema access
GRANT USAGE ON SCHEMA tenant_acme TO acme_app_user;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA tenant_acme TO acme_app_user;
```

#### 3. Shared Database with Tenant Column

**Use Case**: High tenant density, cost-sensitive deployments

```sql
-- Shared table with tenant_id column
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id UUID NOT NULL,
    email VARCHAR(255) NOT NULL,
    name VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT NOW(),
    CONSTRAINT unique_email_per_tenant UNIQUE (tenant_id, email),
    CONSTRAINT fk_tenant FOREIGN KEY (tenant_id) REFERENCES tenants(id) ON DELETE CASCADE
);

-- Index for tenant-based queries
CREATE INDEX idx_users_tenant_id ON users(tenant_id);

-- Row-level security
ALTER TABLE users ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation_policy ON users
    USING (tenant_id = current_setting('app.current_tenant_id')::UUID);

-- Set tenant context
SET app.current_tenant_id = '123e4567-e89b-12d3-a456-426614174000';
```

### Application-Level Isolation

```python
# Python/Django middleware example
class TenantMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        # Extract tenant from subdomain or header
        tenant_identifier = self.get_tenant_identifier(request)

        # Load tenant configuration
        tenant = Tenant.objects.get(identifier=tenant_identifier)

        # Set tenant context
        request.tenant = tenant

        # Set database connection for this tenant
        with tenant_context(tenant):
            response = self.get_response(request)

        return response

    def get_tenant_identifier(self, request):
        # From subdomain: acme.example.com
        host = request.get_host().split(':')[0]
        subdomain = host.split('.')[0]

        # Or from custom header
        if 'X-Tenant-ID' in request.headers:
            return request.headers['X-Tenant-ID']

        return subdomain

# Tenant context manager
from contextvars import ContextVar

_tenant_context = ContextVar('tenant_context', default=None)

@contextmanager
def tenant_context(tenant):
    token = _tenant_context.set(tenant)
    try:
        # Switch database connection
        connections['default'].settings_dict['OPTIONS'] = {
            'options': f'-c search_path=tenant_{tenant.id}'
        }
        yield
    finally:
        _tenant_context.reset(token)
        connections['default'].settings_dict['OPTIONS'] = {}
```

### Network Isolation

```yaml
# Kubernetes NetworkPolicy for tenant isolation
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: tenant-isolation-policy
  namespace: tenant-acme
spec:
  podSelector:
    matchLabels:
      tenant: acme
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          tenant: acme
    - podSelector:
        matchLabels:
          tenant: acme
  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          tenant: acme
    - podSelector:
        matchLabels:
          tenant: acme
  - to:
    - namespaceSelector:
        matchLabels:
          name: kube-system
    ports:
    - protocol: UDP
      port: 53
```

## Organization Management

### Organization Structure

```typescript
interface Organization {
  id: string;
  name: string;
  slug: string;
  domain: string;
  status: 'active' | 'suspended' | 'trial' | 'churned';
  plan: 'starter' | 'professional' | 'enterprise';
  settings: OrganizationSettings;
  metadata: Record<string, any>;
  createdAt: Date;
  updatedAt: Date;
}

interface OrganizationSettings {
  // Branding
  logo?: string;
  primaryColor?: string;
  customDomain?: string;

  // Features
  features: {
    sso: boolean;
    auditLogs: boolean;
    customRoles: boolean;
    apiAccess: boolean;
    advancedReporting: boolean;
  };

  // Security
  security: {
    mfaRequired: boolean;
    passwordPolicy: PasswordPolicy;
    sessionTimeout: number;
    ipWhitelist?: string[];
  };

  // Limits
  limits: {
    maxUsers: number;
    maxProjects: number;
    maxStorage: number;
    maxApiCalls: number;
  };
}
```

### Organization API

```javascript
// Create organization
POST /api/v1/organizations
Content-Type: application/json
Authorization: Bearer <admin_token>

{
  "name": "Acme Corporation",
  "slug": "acme-corp",
  "domain": "acme.com",
  "plan": "enterprise",
  "settings": {
    "features": {
      "sso": true,
      "auditLogs": true,
      "customRoles": true
    },
    "limits": {
      "maxUsers": 1000,
      "maxProjects": 100,
      "maxStorage": 1099511627776
    }
  },
  "adminUser": {
    "email": "admin@acme.com",
    "name": "John Doe"
  }
}

// Response
{
  "id": "org_2eYWvD9f8Gx1",
  "name": "Acme Corporation",
  "slug": "acme-corp",
  "status": "active",
  "apiKey": "ak_live_abc123...",
  "webhookSecret": "whsec_xyz789...",
  "createdAt": "2024-01-15T10:30:00Z"
}
```

```javascript
// Update organization
PATCH /api/v1/organizations/org_2eYWvD9f8Gx1
Content-Type: application/json
Authorization: Bearer <admin_token>

{
  "settings": {
    "security": {
      "mfaRequired": true,
      "sessionTimeout": 3600,
      "ipWhitelist": ["203.0.113.0/24", "198.51.100.0/24"]
    }
  }
}
```

```javascript
// Suspend organization
POST /api/v1/organizations/org_2eYWvD9f8Gx1/suspend
Content-Type: application/json
Authorization: Bearer <admin_token>

{
  "reason": "Payment failed",
  "notifyUsers": true
}
```

### Organization Hierarchy

```typescript
// Multi-level organization structure
interface OrganizationHierarchy {
  parent?: string;  // Parent organization ID
  children: string[]; // Child organization IDs
}

// Example: Enterprise with subsidiaries
{
  "id": "org_parent",
  "name": "Global Corp Holdings",
  "type": "parent",
  "children": [
    {
      "id": "org_child_us",
      "name": "Global Corp US",
      "parent": "org_parent",
      "inheritSettings": true
    },
    {
      "id": "org_child_eu",
      "name": "Global Corp EU",
      "parent": "org_parent",
      "inheritSettings": true
    }
  ]
}
```

## Resource Limits

### Quota Management

```typescript
interface ResourceQuota {
  organizationId: string;
  limits: {
    users: QuotaLimit;
    projects: QuotaLimit;
    storage: QuotaLimit;
    apiCalls: QuotaLimit;
    bandwidth: QuotaLimit;
  };
  usage: {
    users: number;
    projects: number;
    storage: number;
    apiCalls: number;
    bandwidth: number;
  };
}

interface QuotaLimit {
  max: number;
  used: number;
  resetPeriod?: 'hourly' | 'daily' | 'monthly';
  resetAt?: Date;
  softLimit?: number;  // Warning threshold
  hardLimit: number;   // Enforcement threshold
}
```

### Quota Enforcement

```python
class QuotaEnforcer:
    def __init__(self, tenant):
        self.tenant = tenant
        self.redis_client = redis.Redis()

    def check_quota(self, resource_type: str, amount: int = 1) -> bool:
        """Check if tenant has quota for resource."""
        quota = self.get_quota(resource_type)
        current_usage = self.get_usage(resource_type)

        if current_usage + amount > quota.hard_limit:
            raise QuotaExceededError(
                f"Quota exceeded for {resource_type}. "
                f"Limit: {quota.hard_limit}, Current: {current_usage}"
            )

        if current_usage + amount > quota.soft_limit:
            self.send_quota_warning(resource_type, current_usage)

        return True

    def increment_usage(self, resource_type: str, amount: int = 1):
        """Increment resource usage counter."""
        key = f"quota:{self.tenant.id}:{resource_type}"

        if resource_type in ['api_calls', 'bandwidth']:
            # Use sliding window for time-based quotas
            now = time.time()
            self.redis_client.zadd(key, {str(now): now})

            # Remove old entries outside window
            window_start = now - self.get_window_seconds(resource_type)
            self.redis_client.zremrangebyscore(key, '-inf', window_start)

            # Set expiry
            self.redis_client.expire(key, self.get_window_seconds(resource_type))
        else:
            # Simple counter for persistent resources
            self.redis_client.incr(key, amount)

    def get_usage(self, resource_type: str) -> int:
        """Get current usage for resource."""
        key = f"quota:{self.tenant.id}:{resource_type}"

        if resource_type in ['api_calls', 'bandwidth']:
            return self.redis_client.zcard(key)
        else:
            value = self.redis_client.get(key)
            return int(value) if value else 0

# Usage in API endpoint
@app.post('/api/v1/projects')
@require_tenant
def create_project(request):
    enforcer = QuotaEnforcer(request.tenant)

    # Check quota before creating resource
    enforcer.check_quota('projects')

    project = Project.create(**request.json)

    # Increment usage counter
    enforcer.increment_usage('projects')

    return jsonify(project)
```

### Rate Limiting

```python
from functools import wraps
from flask import request, jsonify

def rate_limit(max_calls: int, period: int = 3600):
    """Rate limit decorator for tenant API calls."""
    def decorator(f):
        @wraps(f)
        def wrapped(*args, **kwargs):
            tenant = request.tenant
            key = f"rate_limit:{tenant.id}:{f.__name__}"

            # Get current call count
            current = redis_client.get(key)

            if current and int(current) >= max_calls:
                return jsonify({
                    'error': 'Rate limit exceeded',
                    'limit': max_calls,
                    'period': period,
                    'retry_after': redis_client.ttl(key)
                }), 429

            # Increment counter
            pipe = redis_client.pipeline()
            pipe.incr(key)
            pipe.expire(key, period)
            pipe.execute()

            return f(*args, **kwargs)
        return wrapped
    return decorator

# Usage
@app.get('/api/v1/reports/generate')
@rate_limit(max_calls=10, period=3600)  # 10 calls per hour
def generate_report():
    # Heavy operation
    return generate_complex_report()
```

### Storage Quotas

```python
class StorageQuotaManager:
    def __init__(self, tenant):
        self.tenant = tenant

    def check_upload_quota(self, file_size: int) -> bool:
        """Check if tenant can upload file."""
        current_usage = self.get_storage_usage()
        max_storage = self.tenant.settings.limits.max_storage

        if current_usage + file_size > max_storage:
            raise StorageQuotaExceededError(
                f"Storage quota exceeded. "
                f"Available: {max_storage - current_usage} bytes, "
                f"Requested: {file_size} bytes"
            )

        return True

    def get_storage_usage(self) -> int:
        """Calculate total storage usage for tenant."""
        from django.db.models import Sum

        total = File.objects.filter(
            tenant_id=self.tenant.id
        ).aggregate(
            total_size=Sum('size')
        )['total_size']

        return total or 0

    def cleanup_old_files(self, days: int = 90):
        """Remove files older than specified days if quota exceeded."""
        if self.is_quota_exceeded():
            threshold = timezone.now() - timedelta(days=days)

            old_files = File.objects.filter(
                tenant_id=self.tenant.id,
                created_at__lt=threshold,
                is_archived=False
            ).order_by('created_at')

            for file in old_files:
                if not self.is_quota_exceeded():
                    break
                file.delete()
```

## Tenant Provisioning

### Automated Provisioning Workflow

```python
from celery import chain
from typing import Dict, Any

class TenantProvisioner:
    @staticmethod
    def provision_new_tenant(org_data: Dict[str, Any]) -> str:
        """Provision a new tenant with all required resources."""

        # Create provisioning workflow
        workflow = chain(
            create_organization_task.s(org_data),
            create_database_schema_task.s(),
            setup_storage_buckets_task.s(),
            configure_dns_task.s(),
            create_admin_user_task.s(),
            send_welcome_email_task.s(),
            notify_provisioning_complete_task.s()
        )

        result = workflow.apply_async()

        return result.id

@celery_app.task
def create_organization_task(org_data):
    """Create organization record."""
    org = Organization.objects.create(
        name=org_data['name'],
        slug=org_data['slug'],
        plan=org_data['plan'],
        status='provisioning'
    )

    return {
        'org_id': str(org.id),
        'org_data': org_data
    }

@celery_app.task
def create_database_schema_task(context):
    """Create dedicated database schema for tenant."""
    org_id = context['org_id']

    with connection.cursor() as cursor:
        # Create schema
        cursor.execute(f"CREATE SCHEMA IF NOT EXISTS tenant_{org_id}")

        # Run migrations for schema
        cursor.execute(f"SET search_path TO tenant_{org_id}")

        # Create tables from template
        for table in TENANT_TABLES:
            cursor.execute(table.create_sql())

    context['database_schema'] = f"tenant_{org_id}"
    return context

@celery_app.task
def setup_storage_buckets_task(context):
    """Create S3 buckets for tenant."""
    org_id = context['org_id']

    import boto3
    s3_client = boto3.client('s3')

    bucket_name = f"tenant-{org_id}-data"

    # Create bucket
    s3_client.create_bucket(
        Bucket=bucket_name,
        CreateBucketConfiguration={
            'LocationConstraint': 'us-west-2'
        }
    )

    # Configure bucket policy
    bucket_policy = {
        "Version": "2012-10-17",
        "Statement": [{
            "Sid": "TenantAccess",
            "Effect": "Allow",
            "Principal": {"AWS": f"arn:aws:iam::ACCOUNT:role/tenant-{org_id}"},
            "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject"],
            "Resource": f"arn:aws:s3:::{bucket_name}/*"
        }]
    }

    s3_client.put_bucket_policy(
        Bucket=bucket_name,
        Policy=json.dumps(bucket_policy)
    )

    # Enable versioning
    s3_client.put_bucket_versioning(
        Bucket=bucket_name,
        VersioningConfiguration={'Status': 'Enabled'}
    )

    # Enable encryption
    s3_client.put_bucket_encryption(
        Bucket=bucket_name,
        ServerSideEncryptionConfiguration={
            'Rules': [{
                'ApplyServerSideEncryptionByDefault': {
                    'SSEAlgorithm': 'aws:kms',
                    'KMSMasterKeyID': f'tenant-{org_id}-key'
                }
            }]
        }
    )

    context['storage_bucket'] = bucket_name
    return context

@celery_app.task
def configure_dns_task(context):
    """Configure custom domain DNS."""
    org_data = context['org_data']

    if 'customDomain' in org_data:
        domain = org_data['customDomain']

        import boto3
        route53 = boto3.client('route53')

        # Create DNS record
        route53.change_resource_record_sets(
            HostedZoneId='Z1234567890ABC',
            ChangeBatch={
                'Changes': [{
                    'Action': 'CREATE',
                    'ResourceRecordSet': {
                        'Name': domain,
                        'Type': 'CNAME',
                        'TTL': 300,
                        'ResourceRecords': [{
                            'Value': 'app.example.com'
                        }]
                    }
                }]
            }
        )

        context['custom_domain'] = domain

    return context

@celery_app.task
def create_admin_user_task(context):
    """Create initial admin user."""
    org_id = context['org_id']
    admin_data = context['org_data']['adminUser']

    user = User.objects.create(
        email=admin_data['email'],
        name=admin_data['name'],
        organization_id=org_id,
        role='admin'
    )

    # Generate temporary password
    temp_password = generate_secure_password()
    user.set_password(temp_password)
    user.save()

    context['admin_user'] = {
        'email': user.email,
        'temp_password': temp_password
    }

    return context

@celery_app.task
def send_welcome_email_task(context):
    """Send welcome email to admin."""
    admin = context['admin_user']
    org_data = context['org_data']

    send_email(
        to=admin['email'],
        subject=f"Welcome to {org_data['name']}",
        template='tenant_welcome',
        context={
            'org_name': org_data['name'],
            'login_url': f"https://{org_data['slug']}.example.com",
            'temp_password': admin['temp_password']
        }
    )

    return context

@celery_app.task
def notify_provisioning_complete_task(context):
    """Mark provisioning complete and notify."""
    org_id = context['org_id']

    org = Organization.objects.get(id=org_id)
    org.status = 'active'
    org.save()

    # Send webhook notification
    if org.webhook_url:
        requests.post(org.webhook_url, json={
            'event': 'tenant.provisioned',
            'organization_id': org_id,
            'timestamp': timezone.now().isoformat()
        })

    return {'success': True, 'org_id': org_id}
```

## Data Partitioning

### Horizontal Partitioning (Sharding)

```sql
-- Range-based partitioning by tenant_id
CREATE TABLE events (
    id BIGSERIAL,
    tenant_id UUID NOT NULL,
    event_type VARCHAR(50),
    data JSONB,
    created_at TIMESTAMP DEFAULT NOW()
) PARTITION BY RANGE (tenant_id);

-- Create partitions for tenant ranges
CREATE TABLE events_partition_1 PARTITION OF events
    FOR VALUES FROM ('00000000-0000-0000-0000-000000000000')
    TO ('40000000-0000-0000-0000-000000000000');

CREATE TABLE events_partition_2 PARTITION OF events
    FOR VALUES FROM ('40000000-0000-0000-0000-000000000000')
    TO ('80000000-0000-0000-0000-000000000000');

CREATE TABLE events_partition_3 PARTITION OF events
    FOR VALUES FROM ('80000000-0000-0000-0000-000000000000')
    TO ('ffffffff-ffff-ffff-ffff-ffffffffffff');

-- Indexes on partitions
CREATE INDEX idx_events_p1_tenant ON events_partition_1(tenant_id, created_at);
CREATE INDEX idx_events_p2_tenant ON events_partition_2(tenant_id, created_at);
CREATE INDEX idx_events_p3_tenant ON events_partition_3(tenant_id, created_at);
```

### Vertical Partitioning

```sql
-- Separate frequently accessed data from large blobs
CREATE TABLE documents (
    id UUID PRIMARY KEY,
    tenant_id UUID NOT NULL,
    title VARCHAR(255),
    created_at TIMESTAMP,
    metadata JSONB,
    FOREIGN KEY (tenant_id) REFERENCES tenants(id)
);

CREATE TABLE document_content (
    document_id UUID PRIMARY KEY,
    content TEXT,
    FOREIGN KEY (document_id) REFERENCES documents(id) ON DELETE CASCADE
);
```

## Cross-Tenant Operations

### Super Admin Operations

```python
class SuperAdminService:
    """Operations that work across all tenants."""

    @require_super_admin
    def get_platform_metrics(self) -> Dict:
        """Get aggregated metrics across all tenants."""
        return {
            'total_tenants': Organization.objects.count(),
            'active_tenants': Organization.objects.filter(status='active').count(),
            'total_users': User.objects.count(),
            'storage_used': self._calculate_total_storage(),
            'api_calls_today': self._get_api_calls_today()
        }

    @require_super_admin
    def search_across_tenants(self, query: str) -> List[Dict]:
        """Search for users across all tenants."""
        results = []

        for tenant in Organization.objects.all():
            with tenant_context(tenant):
                users = User.objects.filter(
                    Q(email__icontains=query) | Q(name__icontains=query)
                )

                for user in users:
                    results.append({
                        'tenant_id': tenant.id,
                        'tenant_name': tenant.name,
                        'user': user.to_dict()
                    })

        return results

    @require_super_admin
    def migrate_tenant_data(self, from_tenant_id: str, to_tenant_id: str):
        """Migrate data from one tenant to another."""
        from_tenant = Organization.objects.get(id=from_tenant_id)
        to_tenant = Organization.objects.get(id=to_tenant_id)

        # Begin transaction
        with transaction.atomic():
            # Copy users
            with tenant_context(from_tenant):
                users = User.objects.all()

            with tenant_context(to_tenant):
                for user in users:
                    user.pk = None  # Create new record
                    user.tenant_id = to_tenant_id
                    user.save()
```

## Monitoring and Analytics

### Tenant Metrics

```python
class TenantMetricsCollector:
    def __init__(self, tenant):
        self.tenant = tenant

    def collect_usage_metrics(self):
        """Collect usage metrics for tenant."""
        return {
            'tenant_id': self.tenant.id,
            'timestamp': timezone.now(),
            'metrics': {
                'active_users': self._count_active_users(),
                'storage_usage': self._get_storage_usage(),
                'api_calls': self._get_api_call_count(),
                'database_size': self._get_database_size(),
                'active_sessions': self._count_active_sessions()
            }
        }

    def _count_active_users(self, days=30):
        """Count users active in last N days."""
        threshold = timezone.now() - timedelta(days=days)
        return User.objects.filter(
            tenant_id=self.tenant.id,
            last_login__gte=threshold
        ).count()

    def export_metrics_to_prometheus(self):
        """Export metrics in Prometheus format."""
        from prometheus_client import Gauge

        active_users = Gauge(
            'tenant_active_users',
            'Number of active users',
            ['tenant_id', 'tenant_name']
        )
        active_users.labels(
            tenant_id=self.tenant.id,
            tenant_name=self.tenant.name
        ).set(self._count_active_users())
```

### Health Checks

```python
@app.get('/health/tenant/<tenant_id>')
@require_super_admin
def tenant_health_check(tenant_id):
    """Check health of specific tenant."""
    tenant = Organization.objects.get(id=tenant_id)

    checks = {
        'database': check_database_connectivity(tenant),
        'storage': check_storage_access(tenant),
        'cache': check_cache_connectivity(tenant),
        'quotas': check_quota_usage(tenant)
    }

    status = 'healthy' if all(checks.values()) else 'unhealthy'

    return jsonify({
        'tenant_id': tenant_id,
        'status': status,
        'checks': checks,
        'timestamp': timezone.now().isoformat()
    })
```

## Best Practices

### 1. Security

- **Always validate tenant context**: Never trust client-provided tenant identifiers
- **Use row-level security**: Enforce tenant isolation at the database level
- **Encrypt tenant data**: Use tenant-specific encryption keys
- **Audit cross-tenant operations**: Log all super admin actions
- **Regular security audits**: Test for tenant data leakage

### 2. Performance

- **Index tenant_id columns**: Essential for query performance
- **Cache tenant configurations**: Reduce database queries
- **Use connection pooling**: Per-tenant database connections
- **Monitor query patterns**: Identify slow queries per tenant
- **Partition large tables**: Use tenant-based partitioning

### 3. Scalability

- **Design for horizontal scaling**: Add capacity by adding servers
- **Use async provisioning**: Don't block on tenant creation
- **Implement circuit breakers**: Prevent one tenant from affecting others
- **Queue-based processing**: Handle spiky workloads
- **Auto-scaling policies**: Scale based on tenant metrics

### 4. Maintenance

- **Automated backups**: Per-tenant backup schedules
- **Schema migration strategy**: Test on isolated tenant first
- **Tenant lifecycle management**: Handle suspensions, deletions gracefully
- **Documentation**: Keep tenant architecture well-documented
- **Runbooks**: Procedures for common tenant operations

### 5. Compliance

- **Data residency**: Store tenant data in specified regions
- **Data retention policies**: Per-tenant retention rules
- **Audit trails**: Complete audit logs for compliance
- **Right to deletion**: Ability to completely remove tenant data
- **Data export**: Provide tenant data export capabilities

### 6. Cost Management

- **Track per-tenant costs**: Allocate infrastructure costs accurately
- **Implement showback/chargeback**: Bill based on actual usage
- **Resource optimization**: Identify and optimize resource-heavy tenants
- **Tiered pricing**: Align features with infrastructure costs
- **Cost alerts**: Notify when tenant usage exceeds thresholds

## Troubleshooting

### Common Issues

#### Tenant Context Not Set

```python
# Problem: Queries returning data from wrong tenant
# Solution: Ensure middleware sets context properly

def verify_tenant_context(request):
    if not hasattr(request, 'tenant'):
        raise TenantContextMissing("Tenant context not set")

    # Verify database search_path
    with connection.cursor() as cursor:
        cursor.execute("SHOW search_path")
        current_path = cursor.fetchone()[0]
        expected_path = f"tenant_{request.tenant.id}"

        if expected_path not in current_path:
            raise TenantContextError(
                f"Database search_path mismatch. "
                f"Expected: {expected_path}, Got: {current_path}"
            )
```

#### Quota Exceeded Errors

```python
# Problem: Users hitting quota limits unexpectedly
# Solution: Implement soft limits with warnings

def handle_quota_exceeded(tenant, resource_type):
    # Notify admins
    send_notification(
        tenant.admin_emails,
        subject=f"Quota exceeded for {resource_type}",
        template='quota_exceeded'
    )

    # Temporarily increase quota if on growth plan
    if tenant.plan == 'growth':
        increase_quota_temporarily(tenant, resource_type, duration_hours=24)
```

#### Data Isolation Breach

```python
# Problem: Data leaking between tenants
# Solution: Add tenant validation layer

def validate_tenant_access(user, resource):
    """Ensure user can only access resources in their tenant."""
    if not hasattr(resource, 'tenant_id'):
        raise ValueError(f"{resource.__class__} missing tenant_id")

    if resource.tenant_id != user.tenant_id:
        logger.critical(
            f"SECURITY: Cross-tenant access attempt! "
            f"User {user.id} (tenant {user.tenant_id}) "
            f"tried to access resource {resource.id} "
            f"(tenant {resource.tenant_id})"
        )
        raise PermissionDenied("Access denied")
```
