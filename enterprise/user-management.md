# User Management

## Overview

Enterprise user management provides comprehensive controls for managing users, roles, permissions, teams, and audit logging. This system supports fine-grained access control, delegation of administrative tasks, and complete visibility into user activities.

## Table of Contents

- [User Roles](#user-roles)
- [Permission System](#permission-system)
- [User Lifecycle](#user-lifecycle)
- [Team Management](#team-management)
- [User Provisioning](#user-provisioning)
- [Session Management](#session-management)
- [Audit Logging](#audit-logging)
- [Delegation and Impersonation](#delegation-and-impersonation)
- [Best Practices](#best-practices)

## User Roles

### Built-in Roles

```typescript
enum UserRole {
  SUPER_ADMIN = 'super_admin',    // Platform-wide admin
  ORG_ADMIN = 'admin',              // Organization administrator
  EDITOR = 'editor',                // Can create and edit
  VIEWER = 'viewer',                // Read-only access
  BILLING_ADMIN = 'billing_admin',  // Billing and subscription management
  AUDITOR = 'auditor',              // Audit log access only
  GUEST = 'guest'                   // Limited temporary access
}

interface User {
  id: string;
  email: string;
  name: string;
  organizationId: string;
  role: UserRole;
  customRoles: string[];
  teams: string[];
  status: 'active' | 'inactive' | 'suspended' | 'pending';
  metadata: UserMetadata;
  createdAt: Date;
  updatedAt: Date;
  lastLoginAt?: Date;
}

interface UserMetadata {
  department?: string;
  jobTitle?: string;
  location?: string;
  phoneNumber?: string;
  manager?: string;
  employeeId?: string;
  hireDate?: Date;
}
```

### Role Capabilities Matrix

```typescript
const ROLE_PERMISSIONS = {
  super_admin: {
    organizations: ['create', 'read', 'update', 'delete'],
    users: ['create', 'read', 'update', 'delete', 'impersonate'],
    billing: ['read', 'update'],
    settings: ['read', 'update'],
    audit_logs: ['read', 'export'],
    api_keys: ['create', 'read', 'delete']
  },
  admin: {
    organizations: ['read', 'update'],
    users: ['create', 'read', 'update', 'delete'],
    teams: ['create', 'read', 'update', 'delete'],
    projects: ['create', 'read', 'update', 'delete'],
    billing: ['read', 'update'],
    settings: ['read', 'update'],
    audit_logs: ['read'],
    api_keys: ['create', 'read', 'delete']
  },
  editor: {
    projects: ['create', 'read', 'update'],
    documents: ['create', 'read', 'update', 'delete'],
    comments: ['create', 'read', 'update', 'delete'],
    teams: ['read'],
    users: ['read']
  },
  viewer: {
    projects: ['read'],
    documents: ['read'],
    comments: ['read'],
    teams: ['read'],
    users: ['read']
  },
  billing_admin: {
    billing: ['read', 'update'],
    invoices: ['read', 'download'],
    payment_methods: ['create', 'read', 'update', 'delete']
  },
  auditor: {
    audit_logs: ['read', 'export'],
    users: ['read'],
    organizations: ['read']
  },
  guest: {
    projects: ['read'],    // Limited to specific projects
    documents: ['read']    // Limited to shared documents
  }
};
```

### Custom Roles

```typescript
interface CustomRole {
  id: string;
  organizationId: string;
  name: string;
  description: string;
  permissions: Permission[];
  inheritsFrom?: UserRole;  // Base role to extend
  createdBy: string;
  createdAt: Date;
}

interface Permission {
  resource: string;      // e.g., 'projects', 'documents'
  actions: Action[];     // e.g., ['read', 'create', 'update']
  conditions?: Condition[];
}

interface Condition {
  field: string;
  operator: 'equals' | 'not_equals' | 'in' | 'not_in' | 'contains';
  value: any;
}

// Example: Custom role for project managers
const projectManagerRole: CustomRole = {
  id: 'role_pm_123',
  organizationId: 'org_abc',
  name: 'Project Manager',
  description: 'Can manage projects and team members',
  inheritsFrom: UserRole.EDITOR,
  permissions: [
    {
      resource: 'projects',
      actions: ['create', 'read', 'update', 'delete']
    },
    {
      resource: 'teams',
      actions: ['read', 'update'],
      conditions: [
        {
          field: 'project_id',
          operator: 'in',
          value: '${user.managed_projects}'
        }
      ]
    },
    {
      resource: 'users',
      actions: ['read', 'invite']
    }
  ],
  createdBy: 'user_admin_1',
  createdAt: new Date('2024-01-15')
};
```

## Permission System

### Permission Checking

```python
class PermissionChecker:
    def __init__(self, user: User):
        self.user = user
        self.permissions = self._load_permissions()

    def _load_permissions(self) -> Set[str]:
        """Load all permissions for user."""
        permissions = set()

        # Add base role permissions
        if self.user.role in ROLE_PERMISSIONS:
            for resource, actions in ROLE_PERMISSIONS[self.user.role].items():
                for action in actions:
                    permissions.add(f"{resource}:{action}")

        # Add custom role permissions
        for custom_role_id in self.user.custom_roles:
            custom_role = CustomRole.objects.get(id=custom_role_id)
            for permission in custom_role.permissions:
                for action in permission.actions:
                    permissions.add(f"{permission.resource}:{action}")

        return permissions

    def can(self, action: str, resource: str, obj=None) -> bool:
        """Check if user has permission."""
        permission = f"{resource}:{action}"

        # Check direct permission
        if permission not in self.permissions:
            return False

        # Check conditional permissions
        if obj:
            return self._check_conditions(resource, action, obj)

        return True

    def _check_conditions(self, resource: str, action: str, obj) -> bool:
        """Check conditional permissions."""
        for custom_role_id in self.user.custom_roles:
            custom_role = CustomRole.objects.get(id=custom_role_id)

            for permission in custom_role.permissions:
                if permission.resource != resource:
                    continue
                if action not in permission.actions:
                    continue

                # Check all conditions
                if permission.conditions:
                    for condition in permission.conditions:
                        if not self._evaluate_condition(condition, obj):
                            return False

        return True

    def _evaluate_condition(self, condition: Condition, obj) -> bool:
        """Evaluate a single condition."""
        field_value = getattr(obj, condition.field, None)

        if condition.operator == 'equals':
            return field_value == condition.value
        elif condition.operator == 'not_equals':
            return field_value != condition.value
        elif condition.operator == 'in':
            return field_value in condition.value
        elif condition.operator == 'not_in':
            return field_value not in condition.value
        elif condition.operator == 'contains':
            return condition.value in field_value

        return False

# Usage
@app.post('/api/v1/projects/<project_id>/delete')
def delete_project(project_id):
    user = get_current_user()
    project = Project.objects.get(id=project_id)

    checker = PermissionChecker(user)

    if not checker.can('delete', 'projects', project):
        return jsonify({'error': 'Permission denied'}), 403

    project.delete()
    return jsonify({'success': True})
```

### Decorator-based Authorization

```python
from functools import wraps
from flask import request, jsonify

def require_permission(resource: str, action: str):
    """Decorator to require specific permission."""
    def decorator(f):
        @wraps(f)
        def wrapped(*args, **kwargs):
            user = get_current_user()
            checker = PermissionChecker(user)

            if not checker.can(action, resource):
                return jsonify({
                    'error': 'Permission denied',
                    'required_permission': f"{resource}:{action}"
                }), 403

            return f(*args, **kwargs)
        return wrapped
    return decorator

def require_role(*roles):
    """Decorator to require specific role."""
    def decorator(f):
        @wraps(f)
        def wrapped(*args, **kwargs):
            user = get_current_user()

            if user.role not in roles and user.role != UserRole.SUPER_ADMIN:
                return jsonify({
                    'error': 'Insufficient privileges',
                    'required_roles': roles
                }), 403

            return f(*args, **kwargs)
        return wrapped
    return decorator

# Usage
@app.post('/api/v1/users')
@require_role(UserRole.ORG_ADMIN)
def create_user():
    # Only admins can create users
    pass

@app.delete('/api/v1/projects/<project_id>')
@require_permission('projects', 'delete')
def delete_project(project_id):
    # Check project-level permission
    pass
```

### Resource-Level Permissions

```python
class ResourcePermission(models.Model):
    """Fine-grained permissions on specific resources."""
    resource_type = models.CharField(max_length=50)  # 'project', 'document'
    resource_id = models.CharField(max_length=255)
    user = models.ForeignKey(User, on_delete=models.CASCADE, null=True)
    team = models.ForeignKey(Team, on_delete=models.CASCADE, null=True)
    role = models.CharField(max_length=50)  # 'owner', 'editor', 'viewer'
    permissions = models.JSONField()  # Specific actions allowed

    class Meta:
        unique_together = [
            ['resource_type', 'resource_id', 'user'],
            ['resource_type', 'resource_id', 'team']
        ]

# Example: Grant user access to specific project
ResourcePermission.objects.create(
    resource_type='project',
    resource_id='proj_123',
    user=user,
    role='editor',
    permissions=['read', 'update']
)

# Check resource permission
def can_access_project(user, project_id, action):
    """Check if user has permission on specific project."""
    # Check direct user permission
    user_perm = ResourcePermission.objects.filter(
        resource_type='project',
        resource_id=project_id,
        user=user
    ).first()

    if user_perm and action in user_perm.permissions:
        return True

    # Check team permissions
    user_teams = user.teams.all()
    team_perms = ResourcePermission.objects.filter(
        resource_type='project',
        resource_id=project_id,
        team__in=user_teams
    )

    for perm in team_perms:
        if action in perm.permissions:
            return True

    return False
```

## User Lifecycle

### User Creation

```python
class UserService:
    @staticmethod
    def create_user(org_id: str, user_data: dict) -> User:
        """Create a new user."""
        # Validate email uniqueness
        if User.objects.filter(
            organization_id=org_id,
            email=user_data['email']
        ).exists():
            raise UserExistsError("User with this email already exists")

        # Create user
        user = User.objects.create(
            email=user_data['email'],
            name=user_data['name'],
            organization_id=org_id,
            role=user_data.get('role', UserRole.VIEWER),
            status='pending'
        )

        # Generate invitation token
        token = generate_invitation_token(user)

        # Send invitation email
        send_invitation_email(user, token)

        # Audit log
        AuditLog.objects.create(
            organization_id=org_id,
            actor=get_current_user(),
            action='user.created',
            resource_type='user',
            resource_id=user.id,
            details={'email': user.email, 'role': user.role}
        )

        return user

    @staticmethod
    def activate_user(token: str, password: str) -> User:
        """Activate user account with invitation token."""
        # Verify token
        user = verify_invitation_token(token)

        if not user:
            raise InvalidTokenError("Invalid or expired invitation token")

        # Set password
        user.set_password(password)
        user.status = 'active'
        user.save()

        # Revoke token
        InvitationToken.objects.filter(user=user).delete()

        # Audit log
        AuditLog.objects.create(
            organization_id=user.organization_id,
            actor=user,
            action='user.activated',
            resource_type='user',
            resource_id=user.id
        )

        return user
```

### User Invitation API

```javascript
// Send user invitation
POST /api/v1/users/invite
Content-Type: application/json
Authorization: Bearer <admin_token>

{
  "email": "alice@acme.com",
  "name": "Alice Johnson",
  "role": "editor",
  "teams": ["team_engineering", "team_product"],
  "metadata": {
    "department": "Engineering",
    "jobTitle": "Senior Engineer"
  },
  "sendEmail": true,
  "expiresIn": 604800  // 7 days in seconds
}

// Response
{
  "id": "user_xyz789",
  "email": "alice@acme.com",
  "status": "pending",
  "invitationUrl": "https://app.example.com/invite/token123...",
  "expiresAt": "2024-01-22T10:30:00Z"
}
```

### Bulk User Import

```python
import csv
from typing import List

class BulkUserImporter:
    def __init__(self, organization_id: str):
        self.organization_id = organization_id
        self.results = {
            'success': [],
            'failed': [],
            'skipped': []
        }

    def import_from_csv(self, file_path: str) -> dict:
        """Import users from CSV file."""
        with open(file_path, 'r') as csvfile:
            reader = csv.DictReader(csvfile)

            for row in reader:
                try:
                    self._import_user(row)
                except Exception as e:
                    self.results['failed'].append({
                        'email': row.get('email'),
                        'error': str(e)
                    })

        return self.results

    def _import_user(self, row: dict):
        """Import a single user."""
        email = row['email']

        # Check if user exists
        if User.objects.filter(
            organization_id=self.organization_id,
            email=email
        ).exists():
            self.results['skipped'].append({
                'email': email,
                'reason': 'User already exists'
            })
            return

        # Create user
        user = User.objects.create(
            email=email,
            name=row.get('name', ''),
            organization_id=self.organization_id,
            role=row.get('role', 'viewer'),
            status='pending',
            metadata={
                'department': row.get('department'),
                'jobTitle': row.get('job_title'),
                'location': row.get('location')
            }
        )

        # Add to teams
        team_names = row.get('teams', '').split(';')
        for team_name in team_names:
            if team_name:
                team = Team.objects.get(
                    organization_id=self.organization_id,
                    name=team_name.strip()
                )
                user.teams.add(team)

        # Send invitation
        token = generate_invitation_token(user)
        send_invitation_email(user, token)

        self.results['success'].append({
            'email': email,
            'id': user.id
        })

# Usage
importer = BulkUserImporter(organization_id='org_abc')
results = importer.import_from_csv('users.csv')

print(f"Imported: {len(results['success'])}")
print(f"Failed: {len(results['failed'])}")
print(f"Skipped: {len(results['skipped'])}")
```

### User Deactivation and Deletion

```python
class UserService:
    @staticmethod
    def deactivate_user(user_id: str, reason: str = None):
        """Deactivate user account."""
        user = User.objects.get(id=user_id)

        # Deactivate user
        user.status = 'inactive'
        user.save()

        # Revoke all active sessions
        Session.objects.filter(user=user).delete()

        # Revoke API keys
        ApiKey.objects.filter(user=user).update(revoked=True)

        # Audit log
        AuditLog.objects.create(
            organization_id=user.organization_id,
            actor=get_current_user(),
            action='user.deactivated',
            resource_type='user',
            resource_id=user.id,
            details={'reason': reason}
        )

    @staticmethod
    def delete_user(user_id: str, transfer_ownership_to: str = None):
        """Delete user account."""
        user = User.objects.get(id=user_id)

        # Transfer ownership of resources
        if transfer_ownership_to:
            new_owner = User.objects.get(id=transfer_ownership_to)

            # Transfer projects
            Project.objects.filter(owner=user).update(owner=new_owner)

            # Transfer documents
            Document.objects.filter(created_by=user).update(
                created_by=new_owner
            )

        # Remove from teams
        user.teams.clear()

        # Remove resource permissions
        ResourcePermission.objects.filter(user=user).delete()

        # Audit log before deletion
        AuditLog.objects.create(
            organization_id=user.organization_id,
            actor=get_current_user(),
            action='user.deleted',
            resource_type='user',
            resource_id=user.id,
            details={
                'email': user.email,
                'transferred_to': transfer_ownership_to
            }
        )

        # Delete user
        user.delete()
```

## Team Management

### Team Structure

```typescript
interface Team {
  id: string;
  organizationId: string;
  name: string;
  description: string;
  members: TeamMember[];
  settings: TeamSettings;
  createdAt: Date;
  updatedAt: Date;
}

interface TeamMember {
  userId: string;
  role: 'lead' | 'member';
  joinedAt: Date;
}

interface TeamSettings {
  visibility: 'public' | 'private';
  allowMembersToInvite: boolean;
  defaultProjectRole: 'editor' | 'viewer';
}
```

### Team Operations

```python
class TeamService:
    @staticmethod
    def create_team(org_id: str, team_data: dict) -> Team:
        """Create a new team."""
        team = Team.objects.create(
            organization_id=org_id,
            name=team_data['name'],
            description=team_data.get('description', ''),
            settings=team_data.get('settings', {})
        )

        # Add creator as team lead
        creator = get_current_user()
        TeamMember.objects.create(
            team=team,
            user=creator,
            role='lead'
        )

        return team

    @staticmethod
    def add_member(team_id: str, user_id: str, role: str = 'member'):
        """Add user to team."""
        team = Team.objects.get(id=team_id)
        user = User.objects.get(id=user_id)

        # Check if user already in team
        if TeamMember.objects.filter(team=team, user=user).exists():
            raise AlreadyMemberError("User is already a team member")

        # Add member
        TeamMember.objects.create(
            team=team,
            user=user,
            role=role
        )

        # Grant team-level permissions
        for permission in team.permissions.all():
            ResourcePermission.objects.create(
                resource_type=permission.resource_type,
                resource_id=permission.resource_id,
                user=user,
                permissions=permission.permissions
            )

        # Audit log
        AuditLog.objects.create(
            organization_id=team.organization_id,
            actor=get_current_user(),
            action='team.member_added',
            resource_type='team',
            resource_id=team.id,
            details={'user_id': user_id, 'role': role}
        )

    @staticmethod
    def remove_member(team_id: str, user_id: str):
        """Remove user from team."""
        team = Team.objects.get(id=team_id)
        user = User.objects.get(id=user_id)

        # Remove member
        TeamMember.objects.filter(team=team, user=user).delete()

        # Revoke team-level permissions
        ResourcePermission.objects.filter(
            team=team,
            user=user
        ).delete()

        # Audit log
        AuditLog.objects.create(
            organization_id=team.organization_id,
            actor=get_current_user(),
            action='team.member_removed',
            resource_type='team',
            resource_id=team.id,
            details={'user_id': user_id}
        )
```

### Team API

```javascript
// Create team
POST /api/v1/teams
Content-Type: application/json
Authorization: Bearer <token>

{
  "name": "Engineering",
  "description": "Core engineering team",
  "settings": {
    "visibility": "private",
    "allowMembersToInvite": false
  }
}

// Add team members
POST /api/v1/teams/team_123/members
Content-Type: application/json

{
  "members": [
    {"userId": "user_abc", "role": "lead"},
    {"userId": "user_def", "role": "member"},
    {"userId": "user_ghi", "role": "member"}
  ]
}

// Get team members
GET /api/v1/teams/team_123/members

// Response
{
  "team": {
    "id": "team_123",
    "name": "Engineering",
    "memberCount": 15
  },
  "members": [
    {
      "userId": "user_abc",
      "name": "Alice Johnson",
      "email": "alice@acme.com",
      "role": "lead",
      "joinedAt": "2024-01-10T08:00:00Z"
    },
    // ...
  ]
}
```

## User Provisioning

### SCIM 2.0 Integration

```python
from scim2_filter_parser.parser import SCIMParser

class SCIMUserEndpoint:
    """SCIM 2.0 user provisioning endpoint."""

    @app.post('/scim/v2/Users')
    def create_user(self):
        """Create user via SCIM."""
        data = request.json

        user = User.objects.create(
            email=data['userName'],
            name=data['name']['formatted'],
            organization_id=get_tenant_from_request(),
            status='active',
            external_id=data.get('externalId')
        )

        return jsonify(self._scim_user_response(user)), 201

    @app.get('/scim/v2/Users/<user_id>')
    def get_user(self, user_id):
        """Get user via SCIM."""
        user = User.objects.get(id=user_id)
        return jsonify(self._scim_user_response(user))

    @app.put('/scim/v2/Users/<user_id>')
    def update_user(self, user_id):
        """Update user via SCIM."""
        data = request.json
        user = User.objects.get(id=user_id)

        # Update fields
        user.email = data.get('userName', user.email)
        user.name = data['name']['formatted']
        user.status = 'active' if data.get('active', True) else 'inactive'
        user.save()

        return jsonify(self._scim_user_response(user))

    @app.delete('/scim/v2/Users/<user_id>')
    def delete_user(self, user_id):
        """Delete user via SCIM."""
        user = User.objects.get(id=user_id)
        user.delete()
        return '', 204

    @app.get('/scim/v2/Users')
    def list_users(self):
        """List users with filtering via SCIM."""
        # Parse SCIM filter
        filter_query = request.args.get('filter')
        start_index = int(request.args.get('startIndex', 1))
        count = int(request.args.get('count', 100))

        users = User.objects.filter(
            organization_id=get_tenant_from_request()
        )

        if filter_query:
            # Parse and apply SCIM filter
            # Example: filter=userName eq "alice@acme.com"
            users = self._apply_scim_filter(users, filter_query)

        # Pagination
        total = users.count()
        users = users[start_index-1:start_index-1+count]

        return jsonify({
            'schemas': ['urn:ietf:params:scim:api:messages:2.0:ListResponse'],
            'totalResults': total,
            'startIndex': start_index,
            'itemsPerPage': len(users),
            'Resources': [self._scim_user_response(u) for u in users]
        })

    def _scim_user_response(self, user: User) -> dict:
        """Format user as SCIM response."""
        return {
            'schemas': ['urn:ietf:params:scim:schemas:core:2.0:User'],
            'id': user.id,
            'externalId': user.external_id,
            'userName': user.email,
            'name': {
                'formatted': user.name,
                'givenName': user.name.split()[0] if user.name else '',
                'familyName': ' '.join(user.name.split()[1:]) if user.name else ''
            },
            'emails': [{
                'value': user.email,
                'primary': True
            }],
            'active': user.status == 'active',
            'meta': {
                'resourceType': 'User',
                'created': user.created_at.isoformat(),
                'lastModified': user.updated_at.isoformat()
            }
        }
```

## Session Management

### Session Configuration

```python
SESSION_CONFIG = {
    'timeout': 28800,  # 8 hours
    'idle_timeout': 3600,  # 1 hour
    'max_concurrent_sessions': 5,
    'remember_me_duration': 2592000,  # 30 days
    'require_mfa_renewal': 86400  # Re-verify MFA after 24 hours
}

class Session(models.Model):
    id = models.UUIDField(primary_key=True, default=uuid.uuid4)
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    token = models.CharField(max_length=255, unique=True)
    ip_address = models.GenericIPAddressField()
    user_agent = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)
    last_activity = models.DateTimeField(auto_now=True)
    expires_at = models.DateTimeField()
    mfa_verified_at = models.DateTimeField(null=True)

    def is_valid(self) -> bool:
        """Check if session is still valid."""
        now = timezone.now()

        # Check expiration
        if now > self.expires_at:
            return False

        # Check idle timeout
        idle_seconds = (now - self.last_activity).total_seconds()
        if idle_seconds > SESSION_CONFIG['idle_timeout']:
            return False

        # Check MFA renewal
        if self.user.mfa_enabled:
            mfa_age = (now - self.mfa_verified_at).total_seconds()
            if mfa_age > SESSION_CONFIG['require_mfa_renewal']:
                return False

        return True

    def refresh(self):
        """Refresh session activity."""
        self.last_activity = timezone.now()
        self.save()
```

### Session Management API

```javascript
// Get active sessions
GET /api/v1/users/me/sessions

// Response
{
  "sessions": [
    {
      "id": "sess_abc123",
      "current": true,
      "ipAddress": "203.0.113.42",
      "userAgent": "Mozilla/5.0...",
      "location": "San Francisco, CA",
      "lastActivity": "2024-01-15T14:30:00Z",
      "createdAt": "2024-01-15T10:00:00Z"
    },
    {
      "id": "sess_def456",
      "current": false,
      "ipAddress": "198.51.100.10",
      "userAgent": "Chrome Mobile...",
      "location": "New York, NY",
      "lastActivity": "2024-01-15T12:00:00Z",
      "createdAt": "2024-01-14T09:00:00Z"
    }
  ]
}

// Revoke session
DELETE /api/v1/users/me/sessions/sess_def456

// Revoke all other sessions
DELETE /api/v1/users/me/sessions?except=current
```

## Audit Logging

### Audit Log Schema

```typescript
interface AuditLog {
  id: string;
  organizationId: string;
  timestamp: Date;
  actor: {
    userId: string;
    email: string;
    ipAddress: string;
    userAgent: string;
  };
  action: string;
  resourceType: string;
  resourceId: string;
  details: Record<string, any>;
  result: 'success' | 'failure';
  errorMessage?: string;
}

// Common audit actions
enum AuditAction {
  // User actions
  USER_CREATED = 'user.created',
  USER_UPDATED = 'user.updated',
  USER_DELETED = 'user.deleted',
  USER_LOGIN = 'user.login',
  USER_LOGOUT = 'user.logout',
  USER_PASSWORD_CHANGED = 'user.password_changed',
  USER_MFA_ENABLED = 'user.mfa_enabled',
  USER_MFA_DISABLED = 'user.mfa_disabled',

  // Permission actions
  PERMISSION_GRANTED = 'permission.granted',
  PERMISSION_REVOKED = 'permission.revoked',
  ROLE_ASSIGNED = 'role.assigned',
  ROLE_REMOVED = 'role.removed',

  // Team actions
  TEAM_CREATED = 'team.created',
  TEAM_MEMBER_ADDED = 'team.member_added',
  TEAM_MEMBER_REMOVED = 'team.member_removed',

  // Settings actions
  SETTINGS_UPDATED = 'settings.updated',
  SSO_CONFIGURED = 'sso.configured',

  // Security actions
  API_KEY_CREATED = 'api_key.created',
  API_KEY_REVOKED = 'api_key.revoked',
  SESSION_REVOKED = 'session.revoked',
  LOGIN_FAILED = 'login.failed'
}
```

### Audit Logging Implementation

```python
class AuditLogger:
    @staticmethod
    def log(action: str, resource_type: str, resource_id: str, details: dict = None):
        """Log an audit event."""
        request_context = get_request_context()

        log_entry = AuditLog.objects.create(
            organization_id=request_context.organization_id,
            timestamp=timezone.now(),
            actor_user_id=request_context.user_id,
            actor_email=request_context.user_email,
            actor_ip_address=request_context.ip_address,
            actor_user_agent=request_context.user_agent,
            action=action,
            resource_type=resource_type,
            resource_id=resource_id,
            details=details or {},
            result='success'
        )

        # Also log to external SIEM if configured
        if settings.SIEM_ENABLED:
            send_to_siem(log_entry)

        return log_entry

    @staticmethod
    def log_failure(action: str, error: str, details: dict = None):
        """Log a failed action."""
        request_context = get_request_context()

        AuditLog.objects.create(
            organization_id=request_context.organization_id,
            timestamp=timezone.now(),
            actor_user_id=request_context.user_id,
            actor_email=request_context.user_email,
            actor_ip_address=request_context.ip_address,
            actor_user_agent=request_context.user_agent,
            action=action,
            resource_type='unknown',
            resource_id='',
            details=details or {},
            result='failure',
            error_message=error
        )

# Usage in views
@app.post('/api/v1/users/<user_id>/role')
def update_user_role(user_id):
    user = User.objects.get(id=user_id)
    old_role = user.role
    new_role = request.json['role']

    user.role = new_role
    user.save()

    # Audit log
    AuditLogger.log(
        action='role.assigned',
        resource_type='user',
        resource_id=user_id,
        details={
            'old_role': old_role,
            'new_role': new_role
        }
    )

    return jsonify({'success': True})
```

### Audit Log Queries

```python
class AuditLogService:
    @staticmethod
    def get_user_activity(user_id: str, days: int = 30):
        """Get all activity for a user."""
        since = timezone.now() - timedelta(days=days)

        return AuditLog.objects.filter(
            actor_user_id=user_id,
            timestamp__gte=since
        ).order_by('-timestamp')

    @staticmethod
    def get_resource_history(resource_type: str, resource_id: str):
        """Get all changes to a resource."""
        return AuditLog.objects.filter(
            resource_type=resource_type,
            resource_id=resource_id
        ).order_by('-timestamp')

    @staticmethod
    def get_security_events(org_id: str, days: int = 7):
        """Get security-related events."""
        since = timezone.now() - timedelta(days=days)
        security_actions = [
            'login.failed',
            'user.mfa_disabled',
            'api_key.created',
            'permission.granted',
            'session.revoked'
        ]

        return AuditLog.objects.filter(
            organization_id=org_id,
            timestamp__gte=since,
            action__in=security_actions
        ).order_by('-timestamp')

    @staticmethod
    def export_audit_logs(org_id: str, start_date: date, end_date: date) -> str:
        """Export audit logs to CSV."""
        logs = AuditLog.objects.filter(
            organization_id=org_id,
            timestamp__date__gte=start_date,
            timestamp__date__lte=end_date
        )

        import csv
        import tempfile

        temp_file = tempfile.NamedTemporaryFile(mode='w', delete=False, suffix='.csv')

        writer = csv.writer(temp_file)
        writer.writerow([
            'Timestamp', 'Actor', 'Action', 'Resource Type',
            'Resource ID', 'Result', 'IP Address', 'Details'
        ])

        for log in logs:
            writer.writerow([
                log.timestamp.isoformat(),
                log.actor_email,
                log.action,
                log.resource_type,
                log.resource_id,
                log.result,
                log.actor_ip_address,
                json.dumps(log.details)
            ])

        temp_file.close()
        return temp_file.name
```

### Audit Log API

```javascript
// Query audit logs
GET /api/v1/audit-logs?startDate=2024-01-01&endDate=2024-01-31&action=user.login

// Response
{
  "logs": [
    {
      "id": "log_123",
      "timestamp": "2024-01-15T10:30:00Z",
      "actor": {
        "userId": "user_abc",
        "email": "alice@acme.com",
        "ipAddress": "203.0.113.42"
      },
      "action": "user.login",
      "resourceType": "user",
      "resourceId": "user_abc",
      "result": "success",
      "details": {
        "mfaUsed": true,
        "location": "San Francisco, CA"
      }
    }
  ],
  "totalCount": 1250,
  "page": 1,
  "pageSize": 50
}

// Export audit logs
POST /api/v1/audit-logs/export
Content-Type: application/json

{
  "startDate": "2024-01-01",
  "endDate": "2024-01-31",
  "format": "csv"
}

// Response
{
  "exportId": "export_xyz",
  "status": "processing",
  "downloadUrl": null
}

// Check export status
GET /api/v1/audit-logs/export/export_xyz

// Response (when ready)
{
  "exportId": "export_xyz",
  "status": "completed",
  "downloadUrl": "https://exports.example.com/audit-logs-2024-01.csv",
  "expiresAt": "2024-01-16T10:30:00Z"
}
```

## Delegation and Impersonation

### Admin Impersonation

```python
class ImpersonationService:
    @staticmethod
    @require_role(UserRole.ORG_ADMIN, UserRole.SUPER_ADMIN)
    def start_impersonation(admin_user: User, target_user_id: str) -> str:
        """Start impersonating another user."""
        target_user = User.objects.get(id=target_user_id)

        # Check permission
        if not admin_user.role == UserRole.SUPER_ADMIN:
            # Org admins can only impersonate users in their org
            if target_user.organization_id != admin_user.organization_id:
                raise PermissionDenied("Cannot impersonate user from different organization")

        # Create impersonation session
        impersonation = ImpersonationSession.objects.create(
            admin_user=admin_user,
            target_user=target_user,
            started_at=timezone.now(),
            expires_at=timezone.now() + timedelta(hours=1)
        )

        # Audit log
        AuditLogger.log(
            action='impersonation.started',
            resource_type='user',
            resource_id=target_user_id,
            details={
                'admin_user_id': admin_user.id,
                'admin_email': admin_user.email
            }
        )

        # Generate impersonation token
        token = generate_impersonation_token(impersonation)

        return token

    @staticmethod
    def end_impersonation(token: str):
        """End impersonation session."""
        impersonation = verify_impersonation_token(token)

        impersonation.ended_at = timezone.now()
        impersonation.save()

        # Audit log
        AuditLogger.log(
            action='impersonation.ended',
            resource_type='user',
            resource_id=impersonation.target_user_id,
            details={
                'admin_user_id': impersonation.admin_user_id,
                'duration_seconds': (
                    impersonation.ended_at - impersonation.started_at
                ).total_seconds()
            }
        )

# Middleware to handle impersonation
class ImpersonationMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        # Check for impersonation token
        imp_token = request.headers.get('X-Impersonation-Token')

        if imp_token:
            impersonation = verify_impersonation_token(imp_token)

            if impersonation and impersonation.is_valid():
                # Set both real user and impersonated user
                request.real_user = impersonation.admin_user
                request.user = impersonation.target_user
                request.is_impersonating = True

        response = self.get_response(request)

        # Add impersonation header to response
        if hasattr(request, 'is_impersonating'):
            response['X-Impersonating'] = 'true'
            response['X-Impersonating-User'] = request.user.email

        return response
```

## Best Practices

### 1. Role Assignment

- **Principle of least privilege**: Grant minimum permissions needed
- **Regular access reviews**: Audit user permissions quarterly
- **Time-bound access**: Use temporary elevated permissions for sensitive operations
- **Separation of duties**: No single user should have complete control
- **Document role definitions**: Clear description of each role's capabilities

### 2. Permission Management

- **Use groups/teams**: Assign permissions to teams, not individual users
- **Resource-based permissions**: Implement fine-grained resource access control
- **Permission inheritance**: Allow teams to inherit organization-level permissions
- **Regular cleanup**: Remove unused permissions and custom roles
- **Test permission changes**: Verify permissions in staging before production

### 3. Audit Logging

- **Log all sensitive operations**: Especially permission changes and data access
- **Immutable logs**: Prevent tampering with audit logs
- **Retention policy**: Define how long logs are kept (typically 1-7 years)
- **Regular review**: Monitor for suspicious activity
- **Export capability**: Enable compliance teams to extract logs

### 4. User Lifecycle

- **Automated provisioning**: Use SCIM or similar for user sync
- **Onboarding checklist**: Ensure new users have correct access
- **Offboarding process**: Immediate access revocation when users leave
- **Suspended users**: Don't delete immediately, suspend first
- **Transfer ownership**: Always transfer resources before deleting users

### 5. Session Security

- **Absolute and idle timeouts**: Implement both types
- **Concurrent session limits**: Prevent credential sharing
- **Device tracking**: Log devices for each session
- **Suspicious activity detection**: Flag unusual login patterns
- **Secure session storage**: Use HTTP-only, secure cookies

### 6. Delegation

- **Limited duration**: Impersonation sessions should be time-limited
- **Audit everything**: Log all impersonation activities
- **Notify users**: Alert when their account is being impersonated
- **Restricted actions**: Some actions (like password changes) should not be allowed while impersonating
- **Clear indication**: UI should clearly show when impersonating
