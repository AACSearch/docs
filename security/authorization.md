# Authorization

## Overview

Authorization determines what authenticated users are allowed to do. This document covers Role-Based Access Control (RBAC), Attribute-Based Access Control (ABAC), resource permissions, and best practices for implementing secure authorization systems.

## Table of Contents

- [Authorization Models](#authorization-models)
- [Role-Based Access Control (RBAC)](#role-based-access-control-rbac)
- [Attribute-Based Access Control (ABAC)](#attribute-based-access-control-abac)
- [Resource-Level Permissions](#resource-level-permissions)
- [Permission Inheritance](#permission-inheritance)
- [Policy Enforcement](#policy-enforcement)
- [Dynamic Authorization](#dynamic-authorization)
- [Best Practices](#best-practices)

## Authorization Models

### Model Comparison

| Model | Complexity | Flexibility | Scalability | Use Case |
|-------|-----------|-------------|-------------|----------|
| RBAC | Low | Medium | High | Standard enterprise apps |
| ABAC | High | High | Medium | Complex policy requirements |
| ACL | Low | Low | Medium | Simple file systems |
| ReBAC | High | High | High | Social networks, graphs |

### Authorization Flow

```mermaid
graph TD
    A[Request] --> B[Authenticate User]
    B --> C[Extract Context]
    C --> D[Load Policies]
    D --> E{Evaluate Permissions}
    E -->|Allowed| F[Process Request]
    E -->|Denied| G[Return 403]
    F --> H[Audit Log]
    G --> H
```

## Role-Based Access Control (RBAC)

### RBAC Architecture

```typescript
interface Role {
  id: string;
  name: string;
  description: string;
  permissions: Permission[];
  inherits?: string[];  // Parent roles
  priority: number;     // For conflict resolution
}

interface Permission {
  resource: string;     // e.g., 'projects', 'users'
  actions: Action[];    // e.g., ['read', 'write', 'delete']
  scope?: Scope;        // Optional scope restriction
}

type Action = 'create' | 'read' | 'update' | 'delete' | 'list' | 'execute';

interface Scope {
  type: 'organization' | 'team' | 'own' | 'all';
  conditions?: Condition[];
}

interface Condition {
  field: string;
  operator: 'eq' | 'ne' | 'in' | 'nin' | 'gt' | 'lt' | 'contains';
  value: any;
}
```

### Role Hierarchy

```python
class RoleHierarchy:
    """Manage role inheritance and hierarchy."""

    def __init__(self):
        self.roles = {}
        self._build_hierarchy()

    def _build_hierarchy(self):
        """Build role hierarchy with inheritance."""
        # Define roles
        self.roles = {
            'super_admin': Role(
                name='super_admin',
                permissions=['*:*'],  # All permissions
                priority=100
            ),
            'org_admin': Role(
                name='org_admin',
                permissions=[
                    'users:*',
                    'teams:*',
                    'projects:*',
                    'settings:read,update',
                    'billing:*'
                ],
                inherits=[],
                priority=90
            ),
            'editor': Role(
                name='editor',
                permissions=[
                    'projects:create,read,update',
                    'documents:*',
                    'comments:*'
                ],
                inherits=[],
                priority=50
            ),
            'viewer': Role(
                name='viewer',
                permissions=[
                    'projects:read',
                    'documents:read',
                    'comments:read'
                ],
                inherits=[],
                priority=10
            ),
            'project_manager': Role(
                name='project_manager',
                permissions=[
                    'teams:read,update'  # Additional permissions
                ],
                inherits=['editor'],  # Inherits from editor
                priority=60
            )
        }

    def get_all_permissions(self, role_name: str) -> set:
        """Get all permissions including inherited ones."""
        role = self.roles.get(role_name)
        if not role:
            return set()

        permissions = set(role.permissions)

        # Add inherited permissions
        for parent_role_name in role.inherits:
            permissions.update(self.get_all_permissions(parent_role_name))

        return permissions

    def has_permission(self, role_name: str, resource: str, action: str) -> bool:
        """Check if role has specific permission."""
        permissions = self.get_all_permissions(role_name)

        # Check wildcard permissions
        if '*:*' in permissions:
            return True

        # Check resource wildcard
        if f'{resource}:*' in permissions:
            return True

        # Check specific permission
        permission = f'{resource}:{action}'
        if permission in permissions:
            return True

        # Check action in comma-separated list
        for perm in permissions:
            if ':' in perm:
                perm_resource, perm_actions = perm.split(':', 1)
                if perm_resource == resource:
                    if action in perm_actions.split(','):
                        return True

        return False
```

### RBAC Implementation

```python
from functools import wraps
from typing import List, Optional

class RBACService:
    """Role-Based Access Control service."""

    def __init__(self):
        self.role_hierarchy = RoleHierarchy()

    def check_permission(
        self,
        user: User,
        resource: str,
        action: str,
        obj: Optional[object] = None
    ) -> bool:
        """Check if user has permission for action on resource."""

        # Check base role permissions
        if self.role_hierarchy.has_permission(user.role, resource, action):
            # Check scope restrictions
            if obj:
                return self._check_scope(user, resource, action, obj)
            return True

        # Check custom role permissions
        for custom_role_id in user.custom_roles:
            custom_role = CustomRole.objects.get(id=custom_role_id)
            if self._check_custom_role(custom_role, resource, action, obj):
                return True

        # Check resource-specific permissions
        if obj:
            return self._check_resource_permission(user, resource, action, obj)

        return False

    def _check_scope(self, user: User, resource: str, action: str, obj: object) -> bool:
        """Check scope restrictions on permission."""
        # Get scope from role definition
        role_config = self._get_role_config(user.role)
        permission = self._find_permission(role_config, resource, action)

        if not permission or not permission.get('scope'):
            return True  # No scope restriction

        scope = permission['scope']

        # Check scope type
        if scope['type'] == 'organization':
            # Can only access resources in their organization
            return getattr(obj, 'organization_id', None) == user.organization_id

        elif scope['type'] == 'team':
            # Can only access resources in their teams
            obj_teams = getattr(obj, 'teams', [])
            user_teams = user.teams.all()
            return any(team in user_teams for team in obj_teams)

        elif scope['type'] == 'own':
            # Can only access their own resources
            return getattr(obj, 'owner_id', None) == user.id

        elif scope['type'] == 'all':
            return True

        # Check custom conditions
        if 'conditions' in scope:
            return self._evaluate_conditions(scope['conditions'], obj, user)

        return True

    def _check_custom_role(
        self,
        custom_role: CustomRole,
        resource: str,
        action: str,
        obj: Optional[object]
    ) -> bool:
        """Check custom role permissions."""
        for permission in custom_role.permissions:
            if permission['resource'] == resource:
                if action in permission['actions']:
                    # Check conditions
                    if obj and permission.get('conditions'):
                        return self._evaluate_conditions(
                            permission['conditions'],
                            obj,
                            custom_role.user
                        )
                    return True
        return False

    def _check_resource_permission(
        self,
        user: User,
        resource_type: str,
        action: str,
        obj: object
    ) -> bool:
        """Check resource-specific permissions."""
        resource_id = getattr(obj, 'id', None)
        if not resource_id:
            return False

        # Check direct user permission
        user_perm = ResourcePermission.objects.filter(
            resource_type=resource_type,
            resource_id=resource_id,
            user=user
        ).first()

        if user_perm and action in user_perm.permissions:
            return True

        # Check team permissions
        for team in user.teams.all():
            team_perm = ResourcePermission.objects.filter(
                resource_type=resource_type,
                resource_id=resource_id,
                team=team
            ).first()

            if team_perm and action in team_perm.permissions:
                return True

        return False

    def _evaluate_conditions(
        self,
        conditions: List[dict],
        obj: object,
        user: User
    ) -> bool:
        """Evaluate permission conditions."""
        for condition in conditions:
            field_value = getattr(obj, condition['field'], None)

            # Handle dynamic values
            condition_value = condition['value']
            if isinstance(condition_value, str) and condition_value.startswith('$user.'):
                attr_name = condition_value[6:]  # Remove '$user.'
                condition_value = getattr(user, attr_name, None)

            # Evaluate condition
            if not self._evaluate_condition_operator(
                field_value,
                condition['operator'],
                condition_value
            ):
                return False

        return True

    @staticmethod
    def _evaluate_condition_operator(field_value, operator: str, condition_value) -> bool:
        """Evaluate condition operator."""
        if operator == 'eq':
            return field_value == condition_value
        elif operator == 'ne':
            return field_value != condition_value
        elif operator == 'in':
            return field_value in condition_value
        elif operator == 'nin':
            return field_value not in condition_value
        elif operator == 'gt':
            return field_value > condition_value
        elif operator == 'lt':
            return field_value < condition_value
        elif operator == 'contains':
            return condition_value in field_value
        return False

# Decorators for permission checking
def require_permission(resource: str, action: str):
    """Decorator to require specific permission."""
    def decorator(f):
        @wraps(f)
        def wrapped(*args, **kwargs):
            user = get_current_user()
            rbac = RBACService()

            # Get resource object if available
            obj = None
            if 'id' in kwargs or 'resource_id' in kwargs:
                resource_id = kwargs.get('id') or kwargs.get('resource_id')
                obj = get_resource_by_id(resource, resource_id)

            if not rbac.check_permission(user, resource, action, obj):
                return jsonify({
                    'error': 'Permission denied',
                    'required_permission': f'{resource}:{action}'
                }), 403

            # Store object in request context
            if obj:
                request.resource = obj

            return f(*args, **kwargs)
        return wrapped
    return decorator

def require_role(*roles):
    """Decorator to require specific role."""
    def decorator(f):
        @wraps(f)
        def wrapped(*args, **kwargs):
            user = get_current_user()

            if user.role not in roles:
                return jsonify({
                    'error': 'Insufficient privileges',
                    'required_roles': list(roles)
                }), 403

            return f(*args, **kwargs)
        return wrapped
    return decorator

# Usage examples
@app.get('/api/v1/projects/<project_id>')
@require_permission('projects', 'read')
def get_project(project_id):
    """Get project (requires read permission)."""
    project = request.resource  # Set by decorator
    return jsonify(project.to_dict())

@app.delete('/api/v1/projects/<project_id>')
@require_permission('projects', 'delete')
def delete_project(project_id):
    """Delete project (requires delete permission)."""
    project = request.resource
    project.delete()
    return jsonify({'success': True})

@app.post('/api/v1/users')
@require_role('admin', 'org_admin')
def create_user():
    """Create user (requires admin role)."""
    user_data = request.json
    user = User.objects.create(**user_data)
    return jsonify(user.to_dict())
```

## Attribute-Based Access Control (ABAC)

### ABAC Policy Structure

```typescript
interface ABACPolicy {
  id: string;
  name: string;
  description: string;
  effect: 'allow' | 'deny';
  priority: number;
  target: {
    subjects: SubjectMatch[];    // Who this applies to
    resources: ResourceMatch[];  // What resources
    actions: string[];           // What actions
    environment?: EnvironmentMatch[];  // When/where
  };
  condition?: string;  // Expression to evaluate
}

interface SubjectMatch {
  attribute: string;  // e.g., 'user.role', 'user.department'
  operator: string;   // e.g., 'equals', 'in'
  value: any;
}

interface ResourceMatch {
  attribute: string;  // e.g., 'resource.type', 'resource.sensitivity'
  operator: string;
  value: any;
}

interface EnvironmentMatch {
  attribute: string;  // e.g., 'time.hour', 'request.ip'
  operator: string;
  value: any;
}
```

### ABAC Implementation

```python
from typing import Dict, Any
import re

class ABACEngine:
    """Attribute-Based Access Control engine."""

    def __init__(self):
        self.policies = []
        self._load_policies()

    def _load_policies(self):
        """Load ABAC policies from database."""
        self.policies = ABACPolicy.objects.filter(
            active=True
        ).order_by('-priority')

    def evaluate(
        self,
        subject: Dict[str, Any],
        resource: Dict[str, Any],
        action: str,
        environment: Dict[str, Any]
    ) -> bool:
        """Evaluate ABAC policies."""

        decisions = []

        for policy in self.policies:
            # Check if policy applies
            if not self._matches_target(policy.target, subject, resource, action, environment):
                continue

            # Evaluate condition
            if policy.condition:
                if not self._evaluate_condition(policy.condition, subject, resource, environment):
                    continue

            # Record decision
            decisions.append(policy.effect)

            # Stop at first explicit deny
            if policy.effect == 'deny':
                return False

        # Allow if any policy allows
        return 'allow' in decisions

    def _matches_target(
        self,
        target: dict,
        subject: dict,
        resource: dict,
        action: str,
        environment: dict
    ) -> bool:
        """Check if policy target matches."""

        # Check subject matches
        if target.get('subjects'):
            if not self._matches_attributes(target['subjects'], subject):
                return False

        # Check resource matches
        if target.get('resources'):
            if not self._matches_attributes(target['resources'], resource):
                return False

        # Check action matches
        if target.get('actions'):
            if action not in target['actions']:
                return False

        # Check environment matches
        if target.get('environment'):
            if not self._matches_attributes(target['environment'], environment):
                return False

        return True

    def _matches_attributes(self, matchers: list, attributes: dict) -> bool:
        """Check if attributes match criteria."""
        for matcher in matchers:
            attr_value = self._get_nested_attribute(attributes, matcher['attribute'])

            if not self._evaluate_operator(
                attr_value,
                matcher['operator'],
                matcher['value']
            ):
                return False

        return True

    def _evaluate_condition(
        self,
        condition: str,
        subject: dict,
        resource: dict,
        environment: dict
    ) -> bool:
        """Evaluate policy condition expression."""
        # Build evaluation context
        context = {
            'subject': subject,
            'resource': resource,
            'environment': environment
        }

        # Simple expression evaluation
        # In production, use a proper expression evaluator
        try:
            # Replace variables in condition
            evaluated_condition = condition

            # Replace subject attributes
            for match in re.finditer(r'subject\.(\w+)', condition):
                attr_name = match.group(1)
                value = subject.get(attr_name)
                evaluated_condition = evaluated_condition.replace(
                    f'subject.{attr_name}',
                    repr(value)
                )

            # Replace resource attributes
            for match in re.finditer(r'resource\.(\w+)', condition):
                attr_name = match.group(1)
                value = resource.get(attr_name)
                evaluated_condition = evaluated_condition.replace(
                    f'resource.{attr_name}',
                    repr(value)
                )

            # Evaluate
            return eval(evaluated_condition)

        except Exception as e:
            # Log error and deny by default
            logger.error(f"Error evaluating condition: {e}")
            return False

    @staticmethod
    def _get_nested_attribute(obj: dict, path: str) -> Any:
        """Get nested attribute value using dot notation."""
        keys = path.split('.')
        value = obj

        for key in keys:
            if isinstance(value, dict):
                value = value.get(key)
            else:
                value = getattr(value, key, None)

            if value is None:
                return None

        return value

    @staticmethod
    def _evaluate_operator(value, operator: str, expected) -> bool:
        """Evaluate comparison operator."""
        if operator == 'equals':
            return value == expected
        elif operator == 'not_equals':
            return value != expected
        elif operator == 'in':
            return value in expected
        elif operator == 'not_in':
            return value not in expected
        elif operator == 'contains':
            return expected in value
        elif operator == 'starts_with':
            return str(value).startswith(str(expected))
        elif operator == 'ends_with':
            return str(value).endswith(str(expected))
        elif operator == 'greater_than':
            return value > expected
        elif operator == 'less_than':
            return value < expected
        elif operator == 'regex':
            return re.match(expected, str(value)) is not None
        return False

# Example ABAC policies
EXAMPLE_POLICIES = [
    {
        'name': 'Allow managers to read team documents',
        'effect': 'allow',
        'priority': 100,
        'target': {
            'subjects': [
                {'attribute': 'role', 'operator': 'equals', 'value': 'manager'}
            ],
            'resources': [
                {'attribute': 'type', 'operator': 'equals', 'value': 'document'}
            ],
            'actions': ['read']
        },
        'condition': 'subject.department == resource.department'
    },
    {
        'name': 'Deny access to sensitive documents outside business hours',
        'effect': 'deny',
        'priority': 200,
        'target': {
            'resources': [
                {'attribute': 'sensitivity', 'operator': 'equals', 'value': 'high'}
            ]
        },
        'condition': 'environment.hour < 8 or environment.hour > 18'
    },
    {
        'name': 'Allow resource owner full access',
        'effect': 'allow',
        'priority': 150,
        'target': {
            'actions': ['read', 'update', 'delete']
        },
        'condition': 'subject.id == resource.owner_id'
    }
]

# Usage
abac = ABACEngine()

# Prepare attributes
subject = {
    'id': 'user_123',
    'role': 'manager',
    'department': 'engineering',
    'location': 'us-west'
}

resource = {
    'id': 'doc_456',
    'type': 'document',
    'department': 'engineering',
    'sensitivity': 'medium',
    'owner_id': 'user_123'
}

environment = {
    'hour': 14,
    'day': 'monday',
    'ip': '203.0.113.42',
    'location': 'us-west'
}

# Evaluate permission
allowed = abac.evaluate(subject, resource, 'read', environment)
```

## Resource-Level Permissions

### Ownership Model

```python
class ResourceOwnership:
    """Manage resource ownership and permissions."""

    @staticmethod
    def set_owner(resource: object, user: User):
        """Set resource owner."""
        resource.owner_id = user.id
        resource.save()

        # Grant owner full permissions
        ResourcePermission.objects.create(
            resource_type=resource.__class__.__name__.lower(),
            resource_id=resource.id,
            user=user,
            role='owner',
            permissions=['read', 'update', 'delete', 'share', 'transfer']
        )

    @staticmethod
    def transfer_ownership(resource: object, from_user: User, to_user: User):
        """Transfer resource ownership."""
        # Verify current owner
        if resource.owner_id != from_user.id:
            raise PermissionDeniedError("Only owner can transfer ownership")

        # Update owner
        resource.owner_id = to_user.id
        resource.save()

        # Update permissions
        ResourcePermission.objects.filter(
            resource_type=resource.__class__.__name__.lower(),
            resource_id=resource.id,
            user=from_user,
            role='owner'
        ).delete()

        ResourcePermission.objects.create(
            resource_type=resource.__class__.__name__.lower(),
            resource_id=resource.id,
            user=to_user,
            role='owner',
            permissions=['read', 'update', 'delete', 'share', 'transfer']
        )

        # Audit log
        AuditLogger.log(
            action='resource.ownership_transferred',
            resource_type=resource.__class__.__name__.lower(),
            resource_id=resource.id,
            details={
                'from_user_id': from_user.id,
                'to_user_id': to_user.id
            }
        )
```

### Sharing Permissions

```python
class ResourceSharing:
    """Manage resource sharing."""

    @staticmethod
    def share_with_user(
        resource: object,
        owner: User,
        target_user: User,
        permissions: list,
        expires_at: datetime = None
    ):
        """Share resource with specific user."""
        # Verify owner has share permission
        if not ResourceOwnership.can_share(resource, owner):
            raise PermissionDeniedError("User cannot share this resource")

        # Create permission
        ResourcePermission.objects.create(
            resource_type=resource.__class__.__name__.lower(),
            resource_id=resource.id,
            user=target_user,
            role='shared',
            permissions=permissions,
            granted_by=owner,
            expires_at=expires_at
        )

        # Notify user
        send_notification(
            target_user,
            'resource_shared',
            {
                'resource_type': resource.__class__.__name__,
                'resource_name': getattr(resource, 'name', 'Unnamed'),
                'shared_by': owner.name,
                'permissions': permissions
            }
        )

        # Audit log
        AuditLogger.log(
            action='resource.shared',
            resource_type=resource.__class__.__name__.lower(),
            resource_id=resource.id,
            details={
                'shared_with': target_user.id,
                'permissions': permissions,
                'expires_at': expires_at.isoformat() if expires_at else None
            }
        )

    @staticmethod
    def share_with_team(
        resource: object,
        owner: User,
        team: Team,
        permissions: list
    ):
        """Share resource with team."""
        ResourcePermission.objects.create(
            resource_type=resource.__class__.__name__.lower(),
            resource_id=resource.id,
            team=team,
            role='shared',
            permissions=permissions,
            granted_by=owner
        )

    @staticmethod
    def revoke_access(resource: object, owner: User, target_user: User):
        """Revoke user access to resource."""
        ResourcePermission.objects.filter(
            resource_type=resource.__class__.__name__.lower(),
            resource_id=resource.id,
            user=target_user
        ).delete()

        # Audit log
        AuditLogger.log(
            action='resource.access_revoked',
            resource_type=resource.__class__.__name__.lower(),
            resource_id=resource.id,
            details={'revoked_from': target_user.id}
        )

    @staticmethod
    def get_shared_users(resource: object) -> list:
        """Get list of users with access to resource."""
        permissions = ResourcePermission.objects.filter(
            resource_type=resource.__class__.__name__.lower(),
            resource_id=resource.id
        ).exclude(role='owner')

        users = []
        for perm in permissions:
            if perm.user:
                users.append({
                    'user': perm.user.to_dict(),
                    'permissions': perm.permissions,
                    'role': perm.role,
                    'expires_at': perm.expires_at
                })
            elif perm.team:
                # Include team members
                for member in perm.team.members.all():
                    users.append({
                        'user': member.to_dict(),
                        'permissions': perm.permissions,
                        'role': 'team_member',
                        'team': perm.team.name
                    })

        return users
```

### Access Control Lists (ACL)

```python
class ACLService:
    """Access Control List implementation."""

    @staticmethod
    def get_acl(resource: object) -> dict:
        """Get ACL for resource."""
        acl = {
            'owner': None,
            'users': [],
            'teams': [],
            'public': False
        }

        # Get owner
        if hasattr(resource, 'owner_id'):
            acl['owner'] = resource.owner_id

        # Get user permissions
        user_perms = ResourcePermission.objects.filter(
            resource_type=resource.__class__.__name__.lower(),
            resource_id=resource.id,
            user__isnull=False
        )

        for perm in user_perms:
            acl['users'].append({
                'user_id': perm.user_id,
                'permissions': perm.permissions,
                'role': perm.role
            })

        # Get team permissions
        team_perms = ResourcePermission.objects.filter(
            resource_type=resource.__class__.__name__.lower(),
            resource_id=resource.id,
            team__isnull=False
        )

        for perm in team_perms:
            acl['teams'].append({
                'team_id': perm.team_id,
                'permissions': perm.permissions,
                'role': perm.role
            })

        # Check public access
        if hasattr(resource, 'is_public'):
            acl['public'] = resource.is_public

        return acl

    @staticmethod
    def set_acl(resource: object, acl: dict):
        """Set ACL for resource."""
        # Clear existing permissions (except owner)
        ResourcePermission.objects.filter(
            resource_type=resource.__class__.__name__.lower(),
            resource_id=resource.id
        ).exclude(role='owner').delete()

        # Set user permissions
        for user_perm in acl.get('users', []):
            ResourcePermission.objects.create(
                resource_type=resource.__class__.__name__.lower(),
                resource_id=resource.id,
                user_id=user_perm['user_id'],
                permissions=user_perm['permissions'],
                role=user_perm.get('role', 'shared')
            )

        # Set team permissions
        for team_perm in acl.get('teams', []):
            ResourcePermission.objects.create(
                resource_type=resource.__class__.__name__.lower(),
                resource_id=resource.id,
                team_id=team_perm['team_id'],
                permissions=team_perm['permissions'],
                role=team_perm.get('role', 'shared')
            )

        # Set public access
        if hasattr(resource, 'is_public'):
            resource.is_public = acl.get('public', False)
            resource.save()
```

## Permission Inheritance

### Hierarchical Permissions

```python
class PermissionInheritance:
    """Handle permission inheritance in hierarchical structures."""

    @staticmethod
    def get_effective_permissions(user: User, resource: object) -> set:
        """Get effective permissions considering inheritance."""
        permissions = set()

        # Direct permissions on resource
        direct_perms = ResourcePermission.objects.filter(
            resource_type=resource.__class__.__name__.lower(),
            resource_id=resource.id,
            user=user
        ).first()

        if direct_perms:
            permissions.update(direct_perms.permissions)

        # Inherited permissions from parent resources
        if hasattr(resource, 'parent_id') and resource.parent_id:
            parent = resource.__class__.objects.get(id=resource.parent_id)
            parent_perms = PermissionInheritance.get_effective_permissions(user, parent)
            permissions.update(parent_perms)

        # Team permissions
        for team in user.teams.all():
            team_perms = ResourcePermission.objects.filter(
                resource_type=resource.__class__.__name__.lower(),
                resource_id=resource.id,
                team=team
            ).first()

            if team_perms:
                permissions.update(team_perms.permissions)

        # Organization-level permissions
        if hasattr(user, 'organization_id'):
            org_perms = OrganizationPermission.objects.filter(
                organization_id=user.organization_id,
                role=user.role,
                resource_type=resource.__class__.__name__.lower()
            ).first()

            if org_perms:
                permissions.update(org_perms.permissions)

        return permissions

    @staticmethod
    def propagate_permissions(resource: object, permissions: dict):
        """Propagate permissions to child resources."""
        if not hasattr(resource, 'children'):
            return

        for child in resource.children.all():
            # Copy permissions to child
            for user_id, perms in permissions.items():
                ResourcePermission.objects.update_or_create(
                    resource_type=child.__class__.__name__.lower(),
                    resource_id=child.id,
                    user_id=user_id,
                    defaults={'permissions': perms}
                )

            # Recursively propagate to grandchildren
            PermissionInheritance.propagate_permissions(child, permissions)
```

## Policy Enforcement

### Policy Enforcement Point (PEP)

```python
class PolicyEnforcementPoint:
    """Enforce authorization policies."""

    def __init__(self):
        self.rbac = RBACService()
        self.abac = ABACEngine()

    def authorize(
        self,
        user: User,
        action: str,
        resource: object,
        context: dict = None
    ) -> bool:
        """Authorize action using multiple policy engines."""

        # Build authorization context
        subject = {
            'id': user.id,
            'email': user.email,
            'role': user.role,
            'organization_id': user.organization_id,
            'department': user.metadata.get('department'),
            'teams': [t.id for t in user.teams.all()]
        }

        resource_attrs = {
            'id': getattr(resource, 'id', None),
            'type': resource.__class__.__name__.lower(),
            'owner_id': getattr(resource, 'owner_id', None),
            'organization_id': getattr(resource, 'organization_id', None),
            'sensitivity': getattr(resource, 'sensitivity', 'low')
        }

        environment = {
            'timestamp': timezone.now().isoformat(),
            'hour': timezone.now().hour,
            'day': timezone.now().strftime('%A').lower(),
            'ip': context.get('ip_address') if context else None,
            'user_agent': context.get('user_agent') if context else None
        }

        # Try RBAC first (faster)
        if self.rbac.check_permission(
            user,
            resource_attrs['type'],
            action,
            resource
        ):
            return True

        # Try ABAC for complex policies
        if self.abac.evaluate(subject, resource_attrs, action, environment):
            return True

        return False

    def authorize_batch(
        self,
        user: User,
        action: str,
        resources: list,
        context: dict = None
    ) -> dict:
        """Authorize action on multiple resources."""
        results = {}

        for resource in resources:
            resource_id = getattr(resource, 'id', None)
            results[resource_id] = self.authorize(user, action, resource, context)

        return results

    def filter_authorized(
        self,
        user: User,
        action: str,
        resources: list,
        context: dict = None
    ) -> list:
        """Filter resources to only those user is authorized to access."""
        authorized = []

        for resource in resources:
            if self.authorize(user, action, resource, context):
                authorized.append(resource)

        return authorized

# Middleware for authorization
@app.before_request
def enforce_authorization():
    """Enforce authorization on API requests."""
    # Skip auth check for public endpoints
    if request.path in ['/health', '/api/v1/auth/login']:
        return

    # Get authenticated user
    user = get_current_user()
    if not user:
        return jsonify({'error': 'Authentication required'}), 401

    # Determine action from HTTP method
    action_map = {
        'GET': 'read',
        'POST': 'create',
        'PUT': 'update',
        'PATCH': 'update',
        'DELETE': 'delete'
    }
    action = action_map.get(request.method, 'read')

    # Determine resource type from path
    resource_type = extract_resource_type_from_path(request.path)

    if not resource_type:
        return  # Skip authorization for non-resource endpoints

    # Load resource if ID in path
    resource = None
    resource_id = extract_resource_id_from_path(request.path)
    if resource_id:
        resource = load_resource(resource_type, resource_id)

    # Check authorization
    pep = PolicyEnforcementPoint()
    context = {
        'ip_address': get_client_ip(),
        'user_agent': get_user_agent()
    }

    if not pep.authorize(user, action, resource or resource_type, context):
        AuditLogger.log(
            action='authorization.denied',
            resource_type=resource_type,
            resource_id=resource_id,
            details={
                'user_id': user.id,
                'action': action,
                'reason': 'insufficient_permissions'
            }
        )

        return jsonify({
            'error': 'Permission denied',
            'required_permission': f'{resource_type}:{action}'
        }), 403
```

## Dynamic Authorization

### Context-Aware Authorization

```python
class ContextAwareAuthorization:
    """Authorization based on dynamic context."""

    @staticmethod
    def check_time_based_access(user: User, resource: object) -> bool:
        """Check if user can access resource at current time."""
        # Get time restrictions
        restrictions = resource.access_restrictions.get('time', {})

        if not restrictions:
            return True

        now = timezone.now()
        current_hour = now.hour
        current_day = now.strftime('%A').lower()

        # Check allowed hours
        if 'hours' in restrictions:
            start_hour, end_hour = restrictions['hours']
            if not (start_hour <= current_hour < end_hour):
                return False

        # Check allowed days
        if 'days' in restrictions:
            allowed_days = [d.lower() for d in restrictions['days']]
            if current_day not in allowed_days:
                return False

        return True

    @staticmethod
    def check_location_based_access(user: User, resource: object, ip_address: str) -> bool:
        """Check if user can access resource from current location."""
        # Get location restrictions
        restrictions = resource.access_restrictions.get('location', {})

        if not restrictions:
            return True

        # Get user location from IP
        user_location = get_location_from_ip(ip_address)

        # Check allowed countries
        if 'countries' in restrictions:
            allowed_countries = restrictions['countries']
            if user_location['country'] not in allowed_countries:
                return False

        # Check IP whitelist
        if 'ip_whitelist' in restrictions:
            if not any(
                ip_address_in_network(ip_address, network)
                for network in restrictions['ip_whitelist']
            ):
                return False

        # Check IP blacklist
        if 'ip_blacklist' in restrictions:
            if any(
                ip_address_in_network(ip_address, network)
                for network in restrictions['ip_blacklist']
            ):
                return False

        return True

    @staticmethod
    def check_device_based_access(user: User, resource: object, user_agent: str) -> bool:
        """Check if user can access resource from current device."""
        # Get device restrictions
        restrictions = resource.access_restrictions.get('device', {})

        if not restrictions:
            return True

        # Parse user agent
        device_info = parse_user_agent(user_agent)

        # Check allowed device types
        if 'types' in restrictions:
            if device_info['type'] not in restrictions['types']:
                return False

        # Check trusted devices only
        if restrictions.get('trusted_only', False):
            device_id = get_device_id_from_request()
            if not TrustedDevice.objects.filter(
                user=user,
                device_id=device_id,
                revoked=False
            ).exists():
                return False

        return True

    @staticmethod
    def check_conditional_access(
        user: User,
        resource: object,
        context: dict
    ) -> dict:
        """Check all conditional access policies."""
        results = {
            'allowed': True,
            'conditions': []
        }

        # Time-based check
        if not ContextAwareAuthorization.check_time_based_access(user, resource):
            results['allowed'] = False
            results['conditions'].append('time_restriction')

        # Location-based check
        if not ContextAwareAuthorization.check_location_based_access(
            user, resource, context.get('ip_address')
        ):
            results['allowed'] = False
            results['conditions'].append('location_restriction')

        # Device-based check
        if not ContextAwareAuthorization.check_device_based_access(
            user, resource, context.get('user_agent')
        ):
            results['allowed'] = False
            results['conditions'].append('device_restriction')

        # Risk-based check
        risk_score = calculate_risk_score(user, context)
        if risk_score > 0.7:  # High risk
            results['allowed'] = False
            results['conditions'].append('high_risk')

        return results
```

## Best Practices

### 1. Principle of Least Privilege

- Grant minimum permissions needed
- Default deny, explicit allow
- Regular permission audits
- Time-bound elevated permissions
- Separate read/write permissions

### 2. Role Design

- Keep roles simple and focused
- Avoid role explosion (max 10-15 roles)
- Use role hierarchy to reduce duplication
- Document each role's purpose
- Regular role reviews

### 3. Permission Management

- Use groups/teams for permission assignment
- Avoid individual user permissions when possible
- Implement permission inheritance carefully
- Document permission dependencies
- Test permission changes thoroughly

### 4. Policy Enforcement

- Enforce at multiple layers (API, service, database)
- Fail closed (deny by default)
- Log all authorization decisions
- Performance-test authorization checks
- Cache permission checks appropriately

### 5. Resource Permissions

- Clear ownership model
- Explicit sharing mechanism
- Time-bound access grants
- Audit permission changes
- Revocation process

### 6. Context-Aware Authorization

- Consider time, location, device
- Risk-based access decisions
- Adaptive authentication
- Continuous monitoring
- Anomaly detection

### 7. Testing

- Unit test permission logic
- Integration test authorization flows
- Test edge cases (inheritance, overlapping policies)
- Load test authorization checks
- Security test for bypass attempts

### 8. Monitoring and Auditing

- Log all authorization decisions
- Monitor permission changes
- Track access patterns
- Alert on suspicious activity
- Regular access reviews

### 9. Performance

- Cache permission checks (with TTL)
- Batch authorization checks
- Index permission tables properly
- Optimize policy evaluation
- Monitor authorization latency

### 10. Compliance

- Document authorization model
- Maintain audit trails
- Regular compliance reviews
- Support regulatory requirements
- Privacy-preserving authorization
