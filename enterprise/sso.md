# Single Sign-On (SSO)

## Overview

Single Sign-On (SSO) enables users to authenticate once and gain access to multiple applications without re-entering credentials. This enterprise feature improves security, reduces password fatigue, and centralizes user management through identity providers.

## Table of Contents

- [Supported Protocols](#supported-protocols)
- [SAML 2.0](#saml-20)
- [OAuth 2.0 / OpenID Connect](#oauth-20--openid-connect)
- [LDAP Integration](#ldap-integration)
- [Custom SSO](#custom-sso)
- [Just-in-Time Provisioning](#just-in-time-provisioning)
- [SSO Configuration Management](#sso-configuration-management)
- [Testing and Troubleshooting](#testing-and-troubleshooting)
- [Best Practices](#best-practices)

## Supported Protocols

### Protocol Comparison

| Protocol | Use Case | Complexity | Enterprise Support |
|----------|----------|------------|-------------------|
| SAML 2.0 | Enterprise SSO | High | Excellent |
| OAuth 2.0 | API Authorization | Medium | Good |
| OpenID Connect | Modern SSO | Medium | Excellent |
| LDAP | Directory Integration | Medium | Good |
| Custom | Legacy Systems | Varies | Limited |

## SAML 2.0

### SAML Overview

SAML (Security Assertion Markup Language) is an XML-based protocol for exchanging authentication and authorization data between an Identity Provider (IdP) and Service Provider (SP).

### SAML Configuration

```typescript
interface SAMLConfiguration {
  organizationId: string;
  enabled: boolean;

  // Identity Provider settings
  idp: {
    entityId: string;          // IdP entity ID
    ssoUrl: string;            // Single Sign-On URL
    sloUrl?: string;           // Single Logout URL
    certificate: string;       // X.509 certificate
    certificateFingerprint?: string;
    signRequests: boolean;
    wantAssertionsSigned: boolean;
  };

  // Service Provider settings
  sp: {
    entityId: string;          // SP entity ID
    assertionConsumerServiceUrl: string;  // ACS URL
    singleLogoutServiceUrl?: string;
    certificate?: string;      // SP certificate for signing
    privateKey?: string;       // SP private key
  };

  // Attribute mapping
  attributeMapping: {
    email: string;             // SAML attribute for email
    firstName: string;         // SAML attribute for first name
    lastName: string;          // SAML attribute for last name
    groups?: string;           // SAML attribute for groups
  };

  // Advanced settings
  advanced: {
    nameIdFormat?: string;
    authnContextClassRef?: string;
    allowUnsolicitedResponse: boolean;
    wantNameId: boolean;
    requestedAuthnContext: string[];
  };
}
```

### SAML Implementation

```python
from onelogin.saml2.auth import OneLogin_Saml2_Auth
from onelogin.saml2.settings import OneLogin_Saml2_Settings
from onelogin.saml2.utils import OneLogin_Saml2_Utils

class SAMLService:
    def __init__(self, organization: Organization):
        self.organization = organization
        self.config = organization.sso_config

    def get_saml_settings(self) -> dict:
        """Build SAML settings from configuration."""
        return {
            'strict': True,
            'debug': settings.DEBUG,
            'sp': {
                'entityId': self.config['sp']['entityId'],
                'assertionConsumerService': {
                    'url': self.config['sp']['assertionConsumerServiceUrl'],
                    'binding': 'urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST'
                },
                'singleLogoutService': {
                    'url': self.config['sp'].get('singleLogoutServiceUrl', ''),
                    'binding': 'urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect'
                },
                'NameIDFormat': self.config['advanced'].get(
                    'nameIdFormat',
                    'urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress'
                ),
                'x509cert': self.config['sp'].get('certificate', ''),
                'privateKey': self.config['sp'].get('privateKey', '')
            },
            'idp': {
                'entityId': self.config['idp']['entityId'],
                'singleSignOnService': {
                    'url': self.config['idp']['ssoUrl'],
                    'binding': 'urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect'
                },
                'singleLogoutService': {
                    'url': self.config['idp'].get('sloUrl', ''),
                    'binding': 'urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect'
                },
                'x509cert': self.config['idp']['certificate']
            },
            'security': {
                'nameIdEncrypted': False,
                'authnRequestsSigned': self.config['idp']['signRequests'],
                'logoutRequestSigned': self.config['idp']['signRequests'],
                'logoutResponseSigned': self.config['idp']['signRequests'],
                'signMetadata': True,
                'wantMessagesSigned': False,
                'wantAssertionsSigned': self.config['idp']['wantAssertionsSigned'],
                'wantNameId': self.config['advanced']['wantNameId'],
                'wantNameIdEncrypted': False,
                'wantAssertionsEncrypted': False,
                'signatureAlgorithm': 'http://www.w3.org/2001/04/xmldsig-more#rsa-sha256',
                'digestAlgorithm': 'http://www.w3.org/2001/04/xmlenc#sha256',
                'requestedAuthnContext': self.config['advanced'].get('requestedAuthnContext', [])
            }
        }

    def initiate_login(self, request) -> str:
        """Initiate SAML login flow."""
        auth = OneLogin_Saml2_Auth(
            self._prepare_request(request),
            self.get_saml_settings()
        )

        # Generate and return SSO URL
        return auth.login(return_to=request.GET.get('RelayState'))

    def handle_callback(self, request) -> User:
        """Handle SAML callback and authenticate user."""
        auth = OneLogin_Saml2_Auth(
            self._prepare_request(request),
            self.get_saml_settings()
        )

        # Process SAML response
        auth.process_response()

        # Check for errors
        errors = auth.get_errors()
        if errors:
            error_reason = auth.get_last_error_reason()
            raise SAMLAuthenticationError(f"SAML authentication failed: {error_reason}")

        # Verify authentication
        if not auth.is_authenticated():
            raise SAMLAuthenticationError("User not authenticated")

        # Get user attributes
        attributes = auth.get_attributes()
        name_id = auth.get_nameid()

        # Map SAML attributes to user data
        user_data = self._map_attributes(attributes, name_id)

        # Get or create user
        user = self._get_or_create_user(user_data)

        # Audit log
        AuditLogger.log(
            action='user.sso_login',
            resource_type='user',
            resource_id=user.id,
            details={
                'provider': 'saml',
                'idp_entity_id': self.config['idp']['entityId'],
                'name_id': name_id
            }
        )

        return user

    def _map_attributes(self, attributes: dict, name_id: str) -> dict:
        """Map SAML attributes to user data."""
        mapping = self.config['attributeMapping']

        email = name_id
        if mapping.get('email') and mapping['email'] in attributes:
            email = attributes[mapping['email']][0]

        first_name = ''
        if mapping.get('firstName') and mapping['firstName'] in attributes:
            first_name = attributes[mapping['firstName']][0]

        last_name = ''
        if mapping.get('lastName') and mapping['lastName'] in attributes:
            last_name = attributes[mapping['lastName']][0]

        groups = []
        if mapping.get('groups') and mapping['groups'] in attributes:
            groups = attributes[mapping['groups']]

        return {
            'email': email,
            'first_name': first_name,
            'last_name': last_name,
            'name': f"{first_name} {last_name}".strip() or email,
            'groups': groups
        }

    def _get_or_create_user(self, user_data: dict) -> User:
        """Get existing user or create new one (JIT provisioning)."""
        try:
            user = User.objects.get(
                email=user_data['email'],
                organization_id=self.organization.id
            )

            # Update user attributes
            user.name = user_data['name']
            user.last_login = timezone.now()
            user.save()

        except User.DoesNotExist:
            # Just-in-Time provisioning
            if not self.config.get('jitProvisioning', {}).get('enabled', False):
                raise UserNotProvisionedError(
                    f"User {user_data['email']} not provisioned. "
                    "JIT provisioning is disabled."
                )

            # Create new user
            user = User.objects.create(
                email=user_data['email'],
                name=user_data['name'],
                organization_id=self.organization.id,
                role=self.config['jitProvisioning'].get('defaultRole', 'viewer'),
                status='active',
                auth_method='saml'
            )

            # Assign to teams based on groups
            self._assign_teams_from_groups(user, user_data.get('groups', []))

            # Audit log
            AuditLogger.log(
                action='user.jit_provisioned',
                resource_type='user',
                resource_id=user.id,
                details={
                    'email': user.email,
                    'groups': user_data.get('groups', [])
                }
            )

        return user

    def _assign_teams_from_groups(self, user: User, groups: list):
        """Assign user to teams based on SAML groups."""
        group_mapping = self.config.get('jitProvisioning', {}).get('groupMapping', {})

        for group in groups:
            if group in group_mapping:
                team_name = group_mapping[group]
                team = Team.objects.filter(
                    organization_id=self.organization.id,
                    name=team_name
                ).first()

                if team:
                    TeamMember.objects.get_or_create(
                        team=team,
                        user=user,
                        defaults={'role': 'member'}
                    )

    def initiate_logout(self, request, user: User) -> str:
        """Initiate SAML logout flow."""
        auth = OneLogin_Saml2_Auth(
            self._prepare_request(request),
            self.get_saml_settings()
        )

        return auth.logout(name_id=user.email)

    def get_metadata(self) -> str:
        """Get SAML SP metadata XML."""
        settings = OneLogin_Saml2_Settings(self.get_saml_settings())
        metadata = settings.get_sp_metadata()

        errors = settings.validate_metadata(metadata)
        if errors:
            raise SAMLConfigurationError(f"Invalid metadata: {errors}")

        return metadata

    def _prepare_request(self, request):
        """Prepare request data for SAML library."""
        return {
            'https': 'on' if request.is_secure() else 'off',
            'http_host': request.get_host(),
            'script_name': request.path,
            'server_port': request.get_port(),
            'get_data': request.GET.copy(),
            'post_data': request.POST.copy()
        }

# Django views for SAML
@app.route('/auth/saml/login')
def saml_login():
    """Initiate SAML login."""
    org_slug = request.args.get('org')
    organization = Organization.objects.get(slug=org_slug)

    saml_service = SAMLService(organization)
    sso_url = saml_service.initiate_login(request)

    return redirect(sso_url)

@app.route('/auth/saml/acs', methods=['POST'])
def saml_acs():
    """SAML Assertion Consumer Service endpoint."""
    # Identify organization from relay state or subdomain
    org_slug = request.form.get('RelayState') or request.host.split('.')[0]
    organization = Organization.objects.get(slug=org_slug)

    saml_service = SAMLService(organization)
    user = saml_service.handle_callback(request)

    # Create session
    session = create_session(user, request)

    # Redirect to application
    return redirect('/dashboard')

@app.route('/auth/saml/metadata')
def saml_metadata():
    """SAML SP metadata endpoint."""
    org_slug = request.args.get('org')
    organization = Organization.objects.get(slug=org_slug)

    saml_service = SAMLService(organization)
    metadata_xml = saml_service.get_metadata()

    return Response(metadata_xml, mimetype='application/xml')

@app.route('/auth/saml/logout')
def saml_logout():
    """Initiate SAML logout."""
    user = get_current_user()
    organization = user.organization

    saml_service = SAMLService(organization)
    logout_url = saml_service.initiate_logout(request, user)

    # Destroy local session
    destroy_session(request)

    return redirect(logout_url)
```

### SAML Provider Examples

#### Okta Configuration

```python
okta_saml_config = {
    'idp': {
        'entityId': 'http://www.okta.com/exk1234567890',
        'ssoUrl': 'https://acme.okta.com/app/acme_app_1/exk1234567890/sso/saml',
        'sloUrl': 'https://acme.okta.com/app/acme_app_1/exk1234567890/slo/saml',
        'certificate': '''-----BEGIN CERTIFICATE-----
MIIDpDCCAoygAwIBAgIGAXvWw...
-----END CERTIFICATE-----''',
        'signRequests': True,
        'wantAssertionsSigned': True
    },
    'attributeMapping': {
        'email': 'email',
        'firstName': 'firstName',
        'lastName': 'lastName',
        'groups': 'groups'
    }
}
```

#### Azure AD Configuration

```python
azure_ad_saml_config = {
    'idp': {
        'entityId': 'https://sts.windows.net/tenant-id/',
        'ssoUrl': 'https://login.microsoftonline.com/tenant-id/saml2',
        'certificate': '''-----BEGIN CERTIFICATE-----
MIIDBTCCAe2gAwIBAgIQY4RNIR0...
-----END CERTIFICATE-----''',
        'signRequests': False,
        'wantAssertionsSigned': True
    },
    'attributeMapping': {
        'email': 'http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress',
        'firstName': 'http://schemas.xmlsoap.org/ws/2005/05/identity/claims/givenname',
        'lastName': 'http://schemas.xmlsoap.org/ws/2005/05/identity/claims/surname',
        'groups': 'http://schemas.microsoft.com/ws/2008/06/identity/claims/groups'
    }
}
```

#### Google Workspace Configuration

```python
google_workspace_saml_config = {
    'idp': {
        'entityId': 'https://accounts.google.com/o/saml2?idpid=C01234567',
        'ssoUrl': 'https://accounts.google.com/o/saml2/idp?idpid=C01234567',
        'certificate': '''-----BEGIN CERTIFICATE-----
MIIDdDCCAlygAwIBAgIGAXvWx...
-----END CERTIFICATE-----''',
        'signRequests': False,
        'wantAssertionsSigned': True
    },
    'attributeMapping': {
        'email': 'email',
        'firstName': 'first_name',
        'lastName': 'last_name'
    }
}
```

## OAuth 2.0 / OpenID Connect

### OIDC Configuration

```typescript
interface OIDCConfiguration {
  organizationId: string;
  enabled: boolean;

  provider: {
    name: string;              // 'google', 'github', 'custom'
    issuer: string;            // OIDC issuer URL
    authorizationEndpoint: string;
    tokenEndpoint: string;
    userInfoEndpoint: string;
    jwksUri: string;           // JSON Web Key Set URI
  };

  client: {
    clientId: string;
    clientSecret: string;
    redirectUri: string;
    scopes: string[];          // ['openid', 'email', 'profile']
  };

  claims: {
    email: string;
    name: string;
    givenName?: string;
    familyName?: string;
    picture?: string;
  };
}
```

### OIDC Implementation

```python
from authlib.integrations.requests_client import OAuth2Session
from authlib.jose import jwt
import requests

class OIDCService:
    def __init__(self, organization: Organization):
        self.organization = organization
        self.config = organization.sso_config

    def get_authorization_url(self, state: str, nonce: str) -> str:
        """Generate authorization URL for OIDC flow."""
        oauth = OAuth2Session(
            client_id=self.config['client']['clientId'],
            redirect_uri=self.config['client']['redirectUri'],
            scope=self.config['client']['scopes']
        )

        authorization_url, _ = oauth.create_authorization_url(
            self.config['provider']['authorizationEndpoint'],
            state=state,
            nonce=nonce
        )

        return authorization_url

    def handle_callback(self, code: str, state: str, nonce: str) -> User:
        """Handle OIDC callback and authenticate user."""
        # Exchange code for tokens
        token_data = self._exchange_code(code)

        # Verify ID token
        user_claims = self._verify_id_token(token_data['id_token'], nonce)

        # Get additional user info if needed
        if 'access_token' in token_data:
            user_info = self._get_user_info(token_data['access_token'])
            user_claims.update(user_info)

        # Map claims to user data
        user_data = self._map_claims(user_claims)

        # Get or create user
        user = self._get_or_create_user(user_data)

        # Audit log
        AuditLogger.log(
            action='user.sso_login',
            resource_type='user',
            resource_id=user.id,
            details={
                'provider': 'oidc',
                'issuer': self.config['provider']['issuer']
            }
        )

        return user

    def _exchange_code(self, code: str) -> dict:
        """Exchange authorization code for tokens."""
        response = requests.post(
            self.config['provider']['tokenEndpoint'],
            data={
                'grant_type': 'authorization_code',
                'code': code,
                'redirect_uri': self.config['client']['redirectUri'],
                'client_id': self.config['client']['clientId'],
                'client_secret': self.config['client']['clientSecret']
            }
        )

        if response.status_code != 200:
            raise OIDCAuthenticationError(f"Token exchange failed: {response.text}")

        return response.json()

    def _verify_id_token(self, id_token: str, nonce: str) -> dict:
        """Verify and decode ID token."""
        # Get JWKS
        jwks_response = requests.get(self.config['provider']['jwksUri'])
        jwks = jwks_response.json()

        # Verify token
        claims = jwt.decode(
            id_token,
            jwks,
            claims_options={
                'iss': {'essential': True, 'value': self.config['provider']['issuer']},
                'aud': {'essential': True, 'value': self.config['client']['clientId']},
                'nonce': {'essential': True, 'value': nonce}
            }
        )

        claims.validate()

        return claims

    def _get_user_info(self, access_token: str) -> dict:
        """Get user info from UserInfo endpoint."""
        response = requests.get(
            self.config['provider']['userInfoEndpoint'],
            headers={'Authorization': f'Bearer {access_token}'}
        )

        if response.status_code == 200:
            return response.json()

        return {}

    def _map_claims(self, claims: dict) -> dict:
        """Map OIDC claims to user data."""
        claim_mapping = self.config['claims']

        email = claims.get(claim_mapping['email'], '')
        name = claims.get(claim_mapping['name'], '')
        given_name = claims.get(claim_mapping.get('givenName', 'given_name'), '')
        family_name = claims.get(claim_mapping.get('familyName', 'family_name'), '')
        picture = claims.get(claim_mapping.get('picture', 'picture'), '')

        return {
            'email': email,
            'name': name or f"{given_name} {family_name}".strip(),
            'first_name': given_name,
            'last_name': family_name,
            'picture': picture
        }

    def _get_or_create_user(self, user_data: dict) -> User:
        """Get existing user or create new one (JIT provisioning)."""
        try:
            user = User.objects.get(
                email=user_data['email'],
                organization_id=self.organization.id
            )

            # Update user attributes
            user.name = user_data['name']
            user.last_login = timezone.now()
            user.save()

        except User.DoesNotExist:
            # Just-in-Time provisioning
            if not self.config.get('jitProvisioning', {}).get('enabled', False):
                raise UserNotProvisionedError(
                    f"User {user_data['email']} not provisioned. "
                    "JIT provisioning is disabled."
                )

            # Create new user
            user = User.objects.create(
                email=user_data['email'],
                name=user_data['name'],
                organization_id=self.organization.id,
                role=self.config['jitProvisioning'].get('defaultRole', 'viewer'),
                status='active',
                auth_method='oidc'
            )

        return user

# Django views for OIDC
@app.route('/auth/oidc/login')
def oidc_login():
    """Initiate OIDC login."""
    org_slug = request.args.get('org')
    organization = Organization.objects.get(slug=org_slug)

    # Generate state and nonce
    state = secrets.token_urlsafe(32)
    nonce = secrets.token_urlsafe(32)

    # Store in session
    session['oidc_state'] = state
    session['oidc_nonce'] = nonce
    session['org_id'] = organization.id

    # Get authorization URL
    oidc_service = OIDCService(organization)
    auth_url = oidc_service.get_authorization_url(state, nonce)

    return redirect(auth_url)

@app.route('/auth/oidc/callback')
def oidc_callback():
    """OIDC callback endpoint."""
    # Verify state
    if request.args.get('state') != session.get('oidc_state'):
        return jsonify({'error': 'Invalid state'}), 400

    # Get authorization code
    code = request.args.get('code')
    if not code:
        return jsonify({'error': 'No authorization code'}), 400

    # Get organization
    organization = Organization.objects.get(id=session['org_id'])

    # Process callback
    oidc_service = OIDCService(organization)
    user = oidc_service.handle_callback(
        code,
        session['oidc_state'],
        session['oidc_nonce']
    )

    # Clear session data
    session.pop('oidc_state', None)
    session.pop('oidc_nonce', None)
    session.pop('org_id', None)

    # Create session
    create_session(user, request)

    return redirect('/dashboard')
```

### Popular OAuth Provider Configurations

#### Google OAuth

```python
google_oidc_config = {
    'provider': {
        'name': 'google',
        'issuer': 'https://accounts.google.com',
        'authorizationEndpoint': 'https://accounts.google.com/o/oauth2/v2/auth',
        'tokenEndpoint': 'https://oauth2.googleapis.com/token',
        'userInfoEndpoint': 'https://openidconnect.googleapis.com/v1/userinfo',
        'jwksUri': 'https://www.googleapis.com/oauth2/v3/certs'
    },
    'client': {
        'clientId': 'your-client-id.apps.googleusercontent.com',
        'clientSecret': 'your-client-secret',
        'redirectUri': 'https://app.example.com/auth/oidc/callback',
        'scopes': ['openid', 'email', 'profile']
    },
    'claims': {
        'email': 'email',
        'name': 'name',
        'givenName': 'given_name',
        'familyName': 'family_name',
        'picture': 'picture'
    }
}
```

#### GitHub OAuth

```python
github_oauth_config = {
    'provider': {
        'name': 'github',
        'authorizationEndpoint': 'https://github.com/login/oauth/authorize',
        'tokenEndpoint': 'https://github.com/login/oauth/access_token',
        'userInfoEndpoint': 'https://api.github.com/user'
    },
    'client': {
        'clientId': 'your-github-client-id',
        'clientSecret': 'your-github-client-secret',
        'redirectUri': 'https://app.example.com/auth/oauth/callback',
        'scopes': ['user:email']
    }
}
```

## LDAP Integration

### LDAP Configuration

```typescript
interface LDAPConfiguration {
  organizationId: string;
  enabled: boolean;

  server: {
    url: string;               // ldap://ldap.example.com:389
    startTLS: boolean;
    certificate?: string;      // For LDAPS
  };

  bind: {
    dn: string;                // Bind DN for search
    password: string;          // Bind password
  };

  search: {
    baseDN: string;            // ou=users,dc=example,dc=com
    filter: string;            // (uid={username})
    scope: 'base' | 'one' | 'sub';
    attributes: string[];      // ['mail', 'cn', 'sn', 'givenName']
  };

  attributeMapping: {
    username: string;
    email: string;
    firstName: string;
    lastName: string;
    groups?: string;
  };

  sync: {
    enabled: boolean;
    schedule: string;          // Cron expression
    deleteOnMissing: boolean;
  };
}
```

### LDAP Implementation

```python
import ldap
from ldap.filter import escape_filter_chars

class LDAPService:
    def __init__(self, organization: Organization):
        self.organization = organization
        self.config = organization.ldap_config

    def authenticate(self, username: str, password: str) -> User:
        """Authenticate user against LDAP."""
        # Connect to LDAP server
        conn = self._connect()

        try:
            # Find user DN
            user_dn, attributes = self._find_user(conn, username)

            if not user_dn:
                raise LDAPAuthenticationError("User not found")

            # Bind as user to verify password
            try:
                conn.simple_bind_s(user_dn, password)
            except ldap.INVALID_CREDENTIALS:
                raise LDAPAuthenticationError("Invalid credentials")

            # Map LDAP attributes to user data
            user_data = self._map_attributes(attributes)

            # Get or create user
            user = self._get_or_create_user(user_data, user_dn)

            # Audit log
            AuditLogger.log(
                action='user.ldap_login',
                resource_type='user',
                resource_id=user.id,
                details={
                    'ldap_dn': user_dn,
                    'ldap_server': self.config['server']['url']
                }
            )

            return user

        finally:
            conn.unbind_s()

    def _connect(self) -> ldap.ldapobject.LDAPObject:
        """Connect to LDAP server."""
        conn = ldap.initialize(self.config['server']['url'])

        # Set options
        conn.set_option(ldap.OPT_PROTOCOL_VERSION, ldap.VERSION3)
        conn.set_option(ldap.OPT_REFERRALS, 0)

        # Start TLS if configured
        if self.config['server'].get('startTLS', False):
            conn.start_tls_s()

        # Bind for search
        conn.simple_bind_s(
            self.config['bind']['dn'],
            self.config['bind']['password']
        )

        return conn

    def _find_user(self, conn, username: str) -> tuple:
        """Search for user in LDAP directory."""
        # Build search filter
        filter_template = self.config['search']['filter']
        search_filter = filter_template.format(
            username=escape_filter_chars(username)
        )

        # Search
        result = conn.search_s(
            self.config['search']['baseDN'],
            ldap.SCOPE_SUBTREE,
            search_filter,
            self.config['search']['attributes']
        )

        if not result:
            return None, None

        # Return first result
        dn, attributes = result[0]
        return dn, attributes

    def _map_attributes(self, attributes: dict) -> dict:
        """Map LDAP attributes to user data."""
        mapping = self.config['attributeMapping']

        def get_attr(attr_name: str) -> str:
            if attr_name in attributes:
                value = attributes[attr_name]
                if isinstance(value, list):
                    return value[0].decode('utf-8') if isinstance(value[0], bytes) else value[0]
                return value.decode('utf-8') if isinstance(value, bytes) else value
            return ''

        email = get_attr(mapping['email'])
        first_name = get_attr(mapping['firstName'])
        last_name = get_attr(mapping['lastName'])

        groups = []
        if mapping.get('groups'):
            group_attr = attributes.get(mapping['groups'], [])
            groups = [g.decode('utf-8') if isinstance(g, bytes) else g for g in group_attr]

        return {
            'email': email,
            'first_name': first_name,
            'last_name': last_name,
            'name': f"{first_name} {last_name}".strip() or email,
            'groups': groups
        }

    def _get_or_create_user(self, user_data: dict, ldap_dn: str) -> User:
        """Get existing user or create new one."""
        try:
            user = User.objects.get(
                email=user_data['email'],
                organization_id=self.organization.id
            )

            # Update user attributes
            user.name = user_data['name']
            user.last_login = timezone.now()
            user.ldap_dn = ldap_dn
            user.save()

        except User.DoesNotExist:
            # Create new user
            user = User.objects.create(
                email=user_data['email'],
                name=user_data['name'],
                organization_id=self.organization.id,
                role='viewer',
                status='active',
                auth_method='ldap',
                ldap_dn=ldap_dn
            )

        return user

    def sync_users(self):
        """Sync all users from LDAP directory."""
        if not self.config.get('sync', {}).get('enabled', False):
            return

        conn = self._connect()

        try:
            # Search for all users
            results = conn.search_s(
                self.config['search']['baseDN'],
                ldap.SCOPE_SUBTREE,
                self.config['search']['filter'].replace('{username}', '*'),
                self.config['search']['attributes']
            )

            synced_dns = set()

            for dn, attributes in results:
                # Map attributes
                user_data = self._map_attributes(attributes)

                # Get or create user
                user = self._get_or_create_user(user_data, dn)
                synced_dns.add(dn)

            # Delete users not in LDAP
            if self.config['sync'].get('deleteOnMissing', False):
                User.objects.filter(
                    organization_id=self.organization.id,
                    auth_method='ldap'
                ).exclude(
                    ldap_dn__in=synced_dns
                ).update(status='inactive')

        finally:
            conn.unbind_s()

# Django view for LDAP authentication
@app.route('/auth/ldap/login', methods=['POST'])
def ldap_login():
    """LDAP login endpoint."""
    username = request.json.get('username')
    password = request.json.get('password')
    org_slug = request.json.get('org')

    organization = Organization.objects.get(slug=org_slug)

    ldap_service = LDAPService(organization)
    user = ldap_service.authenticate(username, password)

    # Create session
    session_token = create_session(user, request)

    return jsonify({
        'token': session_token,
        'user': user.to_dict()
    })

# Celery task for periodic sync
@celery_app.task
def sync_ldap_users():
    """Sync users from LDAP for all organizations with LDAP enabled."""
    orgs = Organization.objects.filter(
        ldap_config__enabled=True,
        ldap_config__sync__enabled=True
    )

    for org in orgs:
        ldap_service = LDAPService(org)
        ldap_service.sync_users()
```

## Custom SSO

### Custom Authentication Provider

```python
from abc import ABC, abstractmethod

class CustomAuthProvider(ABC):
    """Base class for custom authentication providers."""

    @abstractmethod
    def authenticate(self, credentials: dict) -> dict:
        """Authenticate user and return user data."""
        pass

    @abstractmethod
    def validate_token(self, token: str) -> dict:
        """Validate authentication token."""
        pass

class CustomJWTProvider(CustomAuthProvider):
    """Custom JWT-based authentication provider."""

    def __init__(self, organization: Organization):
        self.organization = organization
        self.config = organization.custom_auth_config

    def authenticate(self, credentials: dict) -> dict:
        """Authenticate with external service."""
        # Call external authentication API
        response = requests.post(
            self.config['authEndpoint'],
            json=credentials,
            headers={
                'API-Key': self.config['apiKey']
            }
        )

        if response.status_code != 200:
            raise AuthenticationError("Authentication failed")

        auth_data = response.json()

        # Validate JWT token
        user_data = self.validate_token(auth_data['token'])

        return user_data

    def validate_token(self, token: str) -> dict:
        """Validate JWT token from external provider."""
        # Decode JWT
        payload = jwt.decode(
            token,
            self.config['publicKey'],
            algorithms=['RS256'],
            audience=self.config['audience']
        )

        return {
            'email': payload['email'],
            'name': payload['name'],
            'external_id': payload['sub']
        }

class CustomAPIKeyProvider(CustomAuthProvider):
    """API key-based authentication provider."""

    def __init__(self, organization: Organization):
        self.organization = organization
        self.config = organization.custom_auth_config

    def authenticate(self, credentials: dict) -> dict:
        """Authenticate using API key."""
        api_key = credentials.get('api_key')

        # Verify API key with external service
        response = requests.get(
            f"{self.config['validateEndpoint']}/{api_key}",
            headers={
                'Authorization': f"Bearer {self.config['serviceToken']}"
            }
        )

        if response.status_code != 200:
            raise AuthenticationError("Invalid API key")

        user_data = response.json()

        return {
            'email': user_data['email'],
            'name': user_data['name'],
            'external_id': user_data['id']
        }

    def validate_token(self, token: str) -> dict:
        """Not applicable for API key auth."""
        raise NotImplementedError()

# Factory for custom providers
class CustomAuthFactory:
    providers = {
        'jwt': CustomJWTProvider,
        'api_key': CustomAPIKeyProvider
    }

    @classmethod
    def create(cls, organization: Organization) -> CustomAuthProvider:
        """Create custom auth provider for organization."""
        provider_type = organization.custom_auth_config.get('type')

        if provider_type not in cls.providers:
            raise ValueError(f"Unknown provider type: {provider_type}")

        return cls.providers[provider_type](organization)
```

## Just-in-Time Provisioning

### JIT Configuration

```typescript
interface JITProvisioningConfig {
  enabled: boolean;
  defaultRole: UserRole;
  defaultStatus: 'active' | 'pending';
  requireEmailVerification: boolean;

  groupMapping: {
    [idpGroup: string]: string;  // IDP group -> team name
  };

  roleMapping: {
    [idpRole: string]: UserRole;  // IDP role -> app role
  };

  attributeMapping: {
    department?: string;
    jobTitle?: string;
    location?: string;
    manager?: string;
  };

  restrictions: {
    allowedDomains?: string[];    // Only provision users from these domains
    requiredGroups?: string[];    // User must be in one of these groups
    denyGroups?: string[];        // Deny provisioning for these groups
  };
}
```

### JIT Provisioning Implementation

```python
class JITProvisioningService:
    def __init__(self, organization: Organization):
        self.organization = organization
        self.config = organization.jit_provisioning_config

    def provision_user(self, identity_data: dict) -> User:
        """Provision user based on identity provider data."""
        # Validate restrictions
        self._validate_restrictions(identity_data)

        # Map identity data to user attributes
        user_attrs = self._map_identity_to_user(identity_data)

        # Create user
        user = User.objects.create(
            email=user_attrs['email'],
            name=user_attrs['name'],
            organization_id=self.organization.id,
            role=user_attrs['role'],
            status=self.config['defaultStatus'],
            auth_method=identity_data['auth_method'],
            metadata=user_attrs.get('metadata', {})
        )

        # Assign to teams
        self._assign_teams(user, identity_data.get('groups', []))

        # Send verification email if required
        if self.config['requireEmailVerification']:
            send_verification_email(user)

        # Audit log
        AuditLogger.log(
            action='user.jit_provisioned',
            resource_type='user',
            resource_id=user.id,
            details={
                'email': user.email,
                'role': user.role,
                'groups': identity_data.get('groups', []),
                'auth_method': identity_data['auth_method']
            }
        )

        return user

    def _validate_restrictions(self, identity_data: dict):
        """Validate provisioning restrictions."""
        email = identity_data['email']
        groups = identity_data.get('groups', [])

        # Check allowed domains
        if self.config.get('restrictions', {}).get('allowedDomains'):
            domain = email.split('@')[1]
            if domain not in self.config['restrictions']['allowedDomains']:
                raise ProvisioningDeniedError(
                    f"Domain {domain} not in allowed domains"
                )

        # Check required groups
        if self.config.get('restrictions', {}).get('requiredGroups'):
            if not any(g in groups for g in self.config['restrictions']['requiredGroups']):
                raise ProvisioningDeniedError(
                    "User not in any required groups"
                )

        # Check deny groups
        if self.config.get('restrictions', {}).get('denyGroups'):
            if any(g in groups for g in self.config['restrictions']['denyGroups']):
                raise ProvisioningDeniedError(
                    "User in denied group"
                )

    def _map_identity_to_user(self, identity_data: dict) -> dict:
        """Map identity provider data to user attributes."""
        # Determine role
        role = self.config['defaultRole']
        if self.config.get('roleMapping'):
            for idp_role, app_role in self.config['roleMapping'].items():
                if idp_role in identity_data.get('roles', []):
                    role = app_role
                    break

        # Map custom attributes
        metadata = {}
        if self.config.get('attributeMapping'):
            for app_attr, idp_attr in self.config['attributeMapping'].items():
                if idp_attr in identity_data:
                    metadata[app_attr] = identity_data[idp_attr]

        return {
            'email': identity_data['email'],
            'name': identity_data['name'],
            'role': role,
            'metadata': metadata
        }

    def _assign_teams(self, user: User, groups: list):
        """Assign user to teams based on group mapping."""
        if not self.config.get('groupMapping'):
            return

        for idp_group in groups:
            if idp_group in self.config['groupMapping']:
                team_name = self.config['groupMapping'][idp_group]

                team, created = Team.objects.get_or_create(
                    organization_id=self.organization.id,
                    name=team_name
                )

                TeamMember.objects.get_or_create(
                    team=team,
                    user=user,
                    defaults={'role': 'member'}
                )
```

## SSO Configuration Management

### Configuration API

```javascript
// Configure SAML SSO
POST /api/v1/organizations/org_abc/sso/saml
Content-Type: application/json
Authorization: Bearer <admin_token>

{
  "enabled": true,
  "idp": {
    "entityId": "http://www.okta.com/exk123",
    "ssoUrl": "https://acme.okta.com/app/acme_app/exk123/sso/saml",
    "certificate": "-----BEGIN CERTIFICATE-----\n..."
  },
  "sp": {
    "entityId": "https://app.example.com",
    "assertionConsumerServiceUrl": "https://app.example.com/auth/saml/acs"
  },
  "attributeMapping": {
    "email": "email",
    "firstName": "firstName",
    "lastName": "lastName"
  },
  "jitProvisioning": {
    "enabled": true,
    "defaultRole": "viewer",
    "groupMapping": {
      "Engineering": "team_engineering",
      "Sales": "team_sales"
    }
  }
}

// Test SSO configuration
POST /api/v1/organizations/org_abc/sso/test
Content-Type: application/json

{
  "provider": "saml",
  "testCredentials": {
    "username": "test@acme.com"
  }
}

// Response
{
  "success": true,
  "user": {
    "email": "test@acme.com",
    "name": "Test User",
    "attributes": {
      "firstName": "Test",
      "lastName": "User"
    }
  },
  "warnings": []
}

// Get SSO metadata
GET /api/v1/organizations/org_abc/sso/saml/metadata

// Response (XML)
<?xml version="1.0"?>
<md:EntityDescriptor xmlns:md="urn:oasis:names:tc:SAML:2.0:metadata"
                     entityID="https://app.example.com">
  ...
</md:EntityDescriptor>
```

## Testing and Troubleshooting

### SSO Testing Checklist

```python
class SSOTester:
    def __init__(self, organization: Organization):
        self.organization = organization
        self.results = []

    def run_tests(self) -> dict:
        """Run comprehensive SSO tests."""
        tests = [
            self.test_metadata_validity,
            self.test_idp_connectivity,
            self.test_certificate_validity,
            self.test_attribute_mapping,
            self.test_jit_provisioning,
            self.test_signature_verification
        ]

        for test in tests:
            try:
                test()
                self.results.append({
                    'test': test.__name__,
                    'status': 'passed'
                })
            except Exception as e:
                self.results.append({
                    'test': test.__name__,
                    'status': 'failed',
                    'error': str(e)
                })

        return {
            'total': len(tests),
            'passed': len([r for r in self.results if r['status'] == 'passed']),
            'failed': len([r for r in self.results if r['status'] == 'failed']),
            'results': self.results
        }

    def test_metadata_validity(self):
        """Test SAML metadata validity."""
        saml_service = SAMLService(self.organization)
        metadata = saml_service.get_metadata()

        # Parse and validate XML
        from xml.etree import ElementTree
        root = ElementTree.fromstring(metadata)

        assert root.tag.endswith('EntityDescriptor')

    def test_idp_connectivity(self):
        """Test IdP endpoint connectivity."""
        config = self.organization.sso_config
        response = requests.get(config['idp']['ssoUrl'], timeout=10)

        assert response.status_code in [200, 302, 405]  # Endpoint accessible

    def test_certificate_validity(self):
        """Test certificate validity and expiration."""
        from cryptography import x509
        from cryptography.hazmat.backends import default_backend

        config = self.organization.sso_config
        cert_pem = config['idp']['certificate']

        cert = x509.load_pem_x509_certificate(
            cert_pem.encode(),
            default_backend()
        )

        # Check expiration
        now = datetime.utcnow()
        assert cert.not_valid_before <= now <= cert.not_valid_after, \
            "Certificate expired or not yet valid"

    def test_attribute_mapping(self):
        """Test attribute mapping configuration."""
        config = self.organization.sso_config
        mapping = config.get('attributeMapping', {})

        assert 'email' in mapping, "Email attribute mapping required"

    def test_jit_provisioning(self):
        """Test JIT provisioning configuration."""
        config = self.organization.jit_provisioning_config

        if config.get('enabled'):
            assert 'defaultRole' in config, "Default role required for JIT"

    def test_signature_verification(self):
        """Test signature verification settings."""
        config = self.organization.sso_config

        if config['idp'].get('wantAssertionsSigned'):
            assert 'certificate' in config['idp'], \
                "Certificate required for signature verification"
```

### Common Issues and Solutions

```python
class SSOTroubleshooter:
    @staticmethod
    def diagnose_login_failure(error: str, context: dict) -> dict:
        """Diagnose SSO login failure."""
        solutions = {
            'invalid_signature': [
                'Verify IdP certificate is correct',
                'Check certificate format (PEM, no extra whitespace)',
                'Ensure clock sync between IdP and SP',
                'Verify signature algorithm compatibility'
            ],
            'expired_assertion': [
                'Check clock skew between servers',
                'Verify assertion validity duration',
                'Check NotBefore and NotOnOrAfter timestamps'
            ],
            'invalid_audience': [
                'Verify SP entity ID matches IdP configuration',
                'Check case sensitivity in entity IDs',
                'Ensure trailing slashes match'
            ],
            'invalid_destination': [
                'Verify ACS URL matches IdP configuration',
                'Check for URL encoding issues',
                'Ensure protocol (HTTP/HTTPS) matches'
            ],
            'user_not_provisioned': [
                'Enable JIT provisioning',
                'Manually provision user',
                'Check email domain restrictions'
            ],
            'missing_attributes': [
                'Verify attribute mapping configuration',
                'Check IdP sends required attributes',
                'Review IdP attribute release policy'
            ]
        }

        error_type = SSOTroubleshooter._classify_error(error)

        return {
            'error': error,
            'error_type': error_type,
            'context': context,
            'solutions': solutions.get(error_type, ['Contact support'])
        }

    @staticmethod
    def _classify_error(error: str) -> str:
        """Classify error type from error message."""
        if 'signature' in error.lower():
            return 'invalid_signature'
        elif 'expired' in error.lower() or 'assertion' in error.lower():
            return 'expired_assertion'
        elif 'audience' in error.lower():
            return 'invalid_audience'
        elif 'destination' in error.lower():
            return 'invalid_destination'
        elif 'not provisioned' in error.lower():
            return 'user_not_provisioned'
        elif 'attribute' in error.lower():
            return 'missing_attributes'
        else:
            return 'unknown'
```

## Best Practices

### 1. Security

- **Use HTTPS everywhere**: All SSO endpoints must use HTTPS
- **Validate signatures**: Always verify SAML assertions and OIDC tokens
- **Check certificate expiration**: Monitor IdP certificate expiration
- **Implement state/nonce**: Prevent replay attacks in OAuth/OIDC
- **Short assertion validity**: SAML assertions should expire quickly (5-10 minutes)
- **Secure credential storage**: Encrypt IdP credentials and certificates

### 2. Configuration

- **Test in staging first**: Always test SSO changes in non-production
- **Document attribute mapping**: Clearly document expected attributes
- **Provide metadata endpoint**: Expose SP metadata for easy IdP configuration
- **Versioned configurations**: Keep history of SSO configuration changes
- **Separate configs per environment**: Different configs for dev/staging/prod

### 3. User Experience

- **Clear error messages**: User-friendly error messages for login failures
- **Fallback authentication**: Provide alternative login method if SSO fails
- **Login hints**: Pre-fill username from SSO provider if available
- **Session timeout**: Align session timeout with IdP timeout
- **Logout everywhere**: Implement SLO (Single Logout) properly

### 4. Provisioning

- **Enable JIT carefully**: Understand security implications
- **Role mapping**: Map IdP groups to appropriate application roles
- **Domain restrictions**: Only auto-provision from verified domains
- **Deprovisioning**: Handle user removal from IdP
- **Group sync**: Keep team memberships in sync with IdP groups

### 5. Monitoring

- **Track SSO metrics**: Monitor login success/failure rates
- **Certificate expiration alerts**: Alert 30 days before expiration
- **Audit SSO access**: Log all SSO authentication attempts
- **Performance monitoring**: Track SSO login latency
- **Error aggregation**: Aggregate and analyze SSO errors

### 6. Compliance

- **Data minimization**: Only request necessary attributes
- **Audit trails**: Maintain complete audit logs of SSO activity
- **Right to deletion**: Handle user deletion requests properly
- **Data sovereignty**: Consider where user data is processed
- **Privacy policy**: Document SSO data handling in privacy policy

### 7. Maintenance

- **Regular testing**: Test SSO flow monthly
- **Certificate rotation**: Plan for certificate updates
- **Provider updates**: Stay informed about IdP changes
- **Backup authentication**: Always have admin backdoor access
- **Documentation**: Maintain up-to-date SSO documentation
- **Runbooks**: Document troubleshooting procedures
