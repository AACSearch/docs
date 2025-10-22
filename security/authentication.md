# Authentication

## Overview

Authentication is the process of verifying the identity of a user or system. This document covers all authentication methods, implementation patterns, security best practices, and recommendations for building secure authentication systems.

## Table of Contents

- [Authentication Methods](#authentication-methods)
- [Password-Based Authentication](#password-based-authentication)
- [Multi-Factor Authentication](#multi-factor-authentication)
- [API Authentication](#api-authentication)
- [Token-Based Authentication](#token-based-authentication)
- [Biometric Authentication](#biometric-authentication)
- [Certificate-Based Authentication](#certificate-based-authentication)
- [Session Management](#session-management)
- [Security Best Practices](#security-best-practices)
- [Attack Prevention](#attack-prevention)

## Authentication Methods

### Comparison Matrix

| Method | Security Level | User Friction | Implementation Complexity | Use Case |
|--------|---------------|---------------|---------------------------|----------|
| Password | Medium | Low | Low | Standard user login |
| Password + MFA | High | Medium | Medium | Enhanced security |
| API Key | Medium | Low | Low | Service-to-service |
| JWT | Medium | Low | Medium | Stateless APIs |
| OAuth 2.0 | High | Medium | High | Third-party integration |
| Client Certificates | High | Low | High | Machine-to-machine |
| Biometric | High | Low | High | Mobile/physical access |

## Password-Based Authentication

### Password Requirements

```typescript
interface PasswordPolicy {
  minLength: number;              // Minimum 12 characters recommended
  maxLength: number;              // Maximum 128 characters
  requireUppercase: boolean;
  requireLowercase: boolean;
  requireNumbers: boolean;
  requireSpecialChars: boolean;
  preventCommon: boolean;         // Block common passwords
  preventUserInfo: boolean;       // Block passwords containing username/email
  preventReuse: number;           // Number of previous passwords to check
  expiryDays?: number;            // Optional password expiration
  minComplexity: number;          // Complexity score (0-4)
}

const ENTERPRISE_PASSWORD_POLICY: PasswordPolicy = {
  minLength: 14,
  maxLength: 128,
  requireUppercase: true,
  requireLowercase: true,
  requireNumbers: true,
  requireSpecialChars: true,
  preventCommon: true,
  preventUserInfo: true,
  preventReuse: 5,
  expiryDays: 90,
  minComplexity: 3
};
```

### Password Hashing

```python
import bcrypt
import hashlib
from argon2 import PasswordHasher
from typing import Tuple

class PasswordService:
    """Secure password hashing and verification."""

    # Use Argon2id - recommended by OWASP
    ph = PasswordHasher(
        time_cost=2,        # Number of iterations
        memory_cost=65536,  # Memory usage in KB (64 MB)
        parallelism=4,      # Number of threads
        hash_len=32,        # Hash length in bytes
        salt_len=16         # Salt length in bytes
    )

    @classmethod
    def hash_password(cls, password: str) -> str:
        """Hash password using Argon2id."""
        return cls.ph.hash(password)

    @classmethod
    def verify_password(cls, password: str, password_hash: str) -> bool:
        """Verify password against hash."""
        try:
            cls.ph.verify(password_hash, password)

            # Check if rehashing is needed (parameters changed)
            if cls.ph.check_needs_rehash(password_hash):
                # Rehash password with new parameters
                return True, cls.hash_password(password)

            return True, None
        except:
            return False, None

    @classmethod
    def check_password_strength(cls, password: str, user_data: dict = None) -> dict:
        """Check password strength and policy compliance."""
        policy = ENTERPRISE_PASSWORD_POLICY
        issues = []
        score = 0

        # Length check
        if len(password) < policy['minLength']:
            issues.append(f"Password must be at least {policy['minLength']} characters")
        else:
            score += 1

        # Character requirements
        if policy['requireUppercase'] and not any(c.isupper() for c in password):
            issues.append("Password must contain uppercase letters")
        else:
            score += 1

        if policy['requireLowercase'] and not any(c.islower() for c in password):
            issues.append("Password must contain lowercase letters")
        else:
            score += 1

        if policy['requireNumbers'] and not any(c.isdigit() for c in password):
            issues.append("Password must contain numbers")
        else:
            score += 1

        if policy['requireSpecialChars'] and not any(c in '!@#$%^&*()_+-=[]{}|;:,.<>?' for c in password):
            issues.append("Password must contain special characters")
        else:
            score += 1

        # Check against common passwords
        if policy['preventCommon'] and cls._is_common_password(password):
            issues.append("Password is too common")
            score = max(0, score - 2)

        # Check against user info
        if policy['preventUserInfo'] and user_data:
            if cls._contains_user_info(password, user_data):
                issues.append("Password cannot contain username or email")
                score = max(0, score - 1)

        # Calculate entropy
        entropy = cls._calculate_entropy(password)

        return {
            'valid': len(issues) == 0 and score >= policy['minComplexity'],
            'score': min(score, 5),
            'entropy': entropy,
            'issues': issues
        }

    @staticmethod
    def _is_common_password(password: str) -> bool:
        """Check if password is in common password list."""
        # In production, use a comprehensive password dictionary
        common_passwords = {
            'password', 'password123', '123456', 'qwerty',
            'admin', 'letmein', 'welcome', 'monkey'
        }
        return password.lower() in common_passwords

    @staticmethod
    def _contains_user_info(password: str, user_data: dict) -> bool:
        """Check if password contains user information."""
        password_lower = password.lower()

        # Check username
        if 'username' in user_data:
            if user_data['username'].lower() in password_lower:
                return True

        # Check email
        if 'email' in user_data:
            email_parts = user_data['email'].lower().split('@')
            if email_parts[0] in password_lower:
                return True

        # Check name
        if 'name' in user_data:
            name_parts = user_data['name'].lower().split()
            if any(part in password_lower for part in name_parts if len(part) > 2):
                return True

        return False

    @staticmethod
    def _calculate_entropy(password: str) -> float:
        """Calculate password entropy in bits."""
        charset_size = 0

        if any(c.islower() for c in password):
            charset_size += 26
        if any(c.isupper() for c in password):
            charset_size += 26
        if any(c.isdigit() for c in password):
            charset_size += 10
        if any(c in '!@#$%^&*()_+-=[]{}|;:,.<>?' for c in password):
            charset_size += 32

        import math
        entropy = len(password) * math.log2(charset_size) if charset_size > 0 else 0

        return round(entropy, 2)

# Usage
password_service = PasswordService()

# Hash password
password_hash = password_service.hash_password("SecureP@ssw0rd123!")

# Verify password
is_valid, new_hash = password_service.verify_password("SecureP@ssw0rd123!", password_hash)

if is_valid and new_hash:
    # Update stored hash
    user.password_hash = new_hash
    user.save()
```

### Password Reset Flow

```python
from datetime import timedelta
import secrets

class PasswordResetService:
    """Secure password reset implementation."""

    @staticmethod
    def initiate_reset(email: str) -> dict:
        """Initiate password reset flow."""
        try:
            user = User.objects.get(email=email)
        except User.DoesNotExist:
            # Don't reveal if user exists
            return {'success': True, 'message': 'If account exists, reset email sent'}

        # Generate secure token
        token = secrets.token_urlsafe(32)
        token_hash = hashlib.sha256(token.encode()).hexdigest()

        # Store token
        PasswordResetToken.objects.create(
            user=user,
            token_hash=token_hash,
            expires_at=timezone.now() + timedelta(hours=1)
        )

        # Send reset email
        reset_url = f"https://app.example.com/reset-password?token={token}"
        send_email(
            to=user.email,
            subject="Password Reset Request",
            template='password_reset',
            context={
                'user': user,
                'reset_url': reset_url,
                'expires_in': '1 hour'
            }
        )

        # Audit log
        AuditLogger.log(
            action='password.reset_requested',
            resource_type='user',
            resource_id=user.id,
            details={'email': user.email}
        )

        return {'success': True, 'message': 'If account exists, reset email sent'}

    @staticmethod
    def verify_reset_token(token: str) -> User:
        """Verify password reset token."""
        token_hash = hashlib.sha256(token.encode()).hexdigest()

        reset_token = PasswordResetToken.objects.filter(
            token_hash=token_hash,
            used=False,
            expires_at__gt=timezone.now()
        ).first()

        if not reset_token:
            raise InvalidTokenError("Invalid or expired reset token")

        return reset_token.user

    @staticmethod
    def complete_reset(token: str, new_password: str):
        """Complete password reset."""
        # Verify token
        user = PasswordResetService.verify_reset_token(token)

        # Check password strength
        password_check = PasswordService.check_password_strength(
            new_password,
            {'email': user.email, 'name': user.name}
        )

        if not password_check['valid']:
            raise WeakPasswordError(password_check['issues'])

        # Check password history
        if PasswordResetService._is_password_reused(user, new_password):
            raise PasswordReuseError("Cannot reuse recent passwords")

        # Update password
        old_hash = user.password_hash
        user.password_hash = PasswordService.hash_password(new_password)
        user.password_changed_at = timezone.now()
        user.save()

        # Add to password history
        PasswordHistory.objects.create(
            user=user,
            password_hash=old_hash,
            changed_at=timezone.now()
        )

        # Mark token as used
        token_hash = hashlib.sha256(token.encode()).hexdigest()
        PasswordResetToken.objects.filter(token_hash=token_hash).update(used=True)

        # Revoke all sessions
        Session.objects.filter(user=user).delete()

        # Send confirmation email
        send_email(
            to=user.email,
            subject="Password Changed",
            template='password_changed',
            context={'user': user}
        )

        # Audit log
        AuditLogger.log(
            action='password.changed',
            resource_type='user',
            resource_id=user.id,
            details={'method': 'reset'}
        )

    @staticmethod
    def _is_password_reused(user: User, new_password: str) -> bool:
        """Check if password was recently used."""
        recent_passwords = PasswordHistory.objects.filter(
            user=user
        ).order_by('-changed_at')[:5]

        for old_password in recent_passwords:
            is_match, _ = PasswordService.verify_password(
                new_password,
                old_password.password_hash
            )
            if is_match:
                return True

        return False

# API endpoints
@app.post('/api/v1/auth/password/reset')
def request_password_reset():
    """Request password reset."""
    email = request.json.get('email')
    result = PasswordResetService.initiate_reset(email)
    return jsonify(result)

@app.post('/api/v1/auth/password/reset/verify')
def verify_reset_token():
    """Verify reset token."""
    token = request.json.get('token')

    try:
        user = PasswordResetService.verify_reset_token(token)
        return jsonify({
            'valid': True,
            'email': user.email
        })
    except InvalidTokenError:
        return jsonify({'valid': False}), 400

@app.post('/api/v1/auth/password/reset/complete')
def complete_password_reset():
    """Complete password reset."""
    token = request.json.get('token')
    new_password = request.json.get('password')

    try:
        PasswordResetService.complete_reset(token, new_password)
        return jsonify({'success': True})
    except (InvalidTokenError, WeakPasswordError, PasswordReuseError) as e:
        return jsonify({'error': str(e)}), 400
```

## Multi-Factor Authentication

### MFA Methods

```typescript
enum MFAMethod {
  TOTP = 'totp',           // Time-based One-Time Password (Google Authenticator)
  SMS = 'sms',             // SMS verification code
  EMAIL = 'email',         // Email verification code
  WEBAUTHN = 'webauthn',   // Hardware security keys (YubiKey)
  BACKUP_CODES = 'backup_codes'  // One-time backup codes
}

interface MFAConfiguration {
  required: boolean;
  allowedMethods: MFAMethod[];
  gracePeriod?: number;    // Days before enforcement
  rememberDevice?: boolean;
  rememberDuration?: number;  // Days
}
```

### TOTP Implementation

```python
import pyotp
import qrcode
from io import BytesIO
import base64

class TOTPService:
    """Time-based One-Time Password authentication."""

    @staticmethod
    def setup_totp(user: User) -> dict:
        """Set up TOTP for user."""
        # Generate secret
        secret = pyotp.random_base32()

        # Store secret (encrypted)
        user.mfa_secret = encrypt_secret(secret)
        user.mfa_method = 'totp'
        user.mfa_enabled = False  # Enable after verification
        user.save()

        # Generate provisioning URI
        totp_uri = pyotp.totp.TOTP(secret).provisioning_uri(
            name=user.email,
            issuer_name='Your App Name'
        )

        # Generate QR code
        qr = qrcode.QRCode(version=1, box_size=10, border=5)
        qr.add_data(totp_uri)
        qr.make(fit=True)

        img = qr.make_image(fill_color="black", back_color="white")

        # Convert to base64
        buffer = BytesIO()
        img.save(buffer, format='PNG')
        qr_code_base64 = base64.b64encode(buffer.getvalue()).decode()

        return {
            'secret': secret,
            'qr_code': f"data:image/png;base64,{qr_code_base64}",
            'manual_entry': secret
        }

    @staticmethod
    def verify_totp(user: User, code: str) -> bool:
        """Verify TOTP code."""
        if not user.mfa_secret:
            return False

        # Decrypt secret
        secret = decrypt_secret(user.mfa_secret)

        # Verify code (with window for clock drift)
        totp = pyotp.TOTP(secret)
        is_valid = totp.verify(code, valid_window=1)

        if is_valid and not user.mfa_enabled:
            # First time verification, enable MFA
            user.mfa_enabled = True
            user.save()

            # Generate backup codes
            BackupCodeService.generate_codes(user)

            # Audit log
            AuditLogger.log(
                action='mfa.enabled',
                resource_type='user',
                resource_id=user.id,
                details={'method': 'totp'}
            )

        return is_valid

    @staticmethod
    def disable_totp(user: User, password: str):
        """Disable TOTP for user."""
        # Verify password
        is_valid, _ = PasswordService.verify_password(password, user.password_hash)
        if not is_valid:
            raise InvalidPasswordError("Invalid password")

        # Disable MFA
        user.mfa_enabled = False
        user.mfa_secret = None
        user.mfa_method = None
        user.save()

        # Revoke backup codes
        BackupCode.objects.filter(user=user).delete()

        # Audit log
        AuditLogger.log(
            action='mfa.disabled',
            resource_type='user',
            resource_id=user.id,
            details={'method': 'totp'}
        )

# Backup codes
class BackupCodeService:
    """One-time backup codes for MFA recovery."""

    @staticmethod
    def generate_codes(user: User, count: int = 10) -> list:
        """Generate backup codes."""
        # Delete existing codes
        BackupCode.objects.filter(user=user).delete()

        codes = []
        for _ in range(count):
            # Generate readable code (xxxx-xxxx format)
            code = f"{secrets.randbelow(10000):04d}-{secrets.randbelow(10000):04d}"
            code_hash = hashlib.sha256(code.encode()).hexdigest()

            BackupCode.objects.create(
                user=user,
                code_hash=code_hash
            )

            codes.append(code)

        return codes

    @staticmethod
    def verify_code(user: User, code: str) -> bool:
        """Verify and consume backup code."""
        code_hash = hashlib.sha256(code.encode()).hexdigest()

        backup_code = BackupCode.objects.filter(
            user=user,
            code_hash=code_hash,
            used=False
        ).first()

        if not backup_code:
            return False

        # Mark as used
        backup_code.used = True
        backup_code.used_at = timezone.now()
        backup_code.save()

        # Audit log
        AuditLogger.log(
            action='mfa.backup_code_used',
            resource_type='user',
            resource_id=user.id
        )

        return True

# SMS-based MFA
class SMSMFAService:
    """SMS-based MFA implementation."""

    @staticmethod
    def send_code(user: User) -> dict:
        """Send MFA code via SMS."""
        if not user.phone_number:
            raise NoPhoneNumberError("User has no phone number")

        # Generate 6-digit code
        code = f"{secrets.randbelow(1000000):06d}"
        code_hash = hashlib.sha256(code.encode()).hexdigest()

        # Store code
        SMSVerification.objects.create(
            user=user,
            code_hash=code_hash,
            expires_at=timezone.now() + timedelta(minutes=5)
        )

        # Send SMS
        send_sms(
            to=user.phone_number,
            message=f"Your verification code is: {code}. Valid for 5 minutes."
        )

        return {
            'sent': True,
            'phone': user.phone_number[-4:]  # Last 4 digits only
        }

    @staticmethod
    def verify_code(user: User, code: str) -> bool:
        """Verify SMS code."""
        code_hash = hashlib.sha256(code.encode()).hexdigest()

        verification = SMSVerification.objects.filter(
            user=user,
            code_hash=code_hash,
            used=False,
            expires_at__gt=timezone.now()
        ).first()

        if not verification:
            return False

        # Mark as used
        verification.used = True
        verification.save()

        return True

# WebAuthn (FIDO2) implementation
class WebAuthnService:
    """WebAuthn/FIDO2 authentication."""

    @staticmethod
    def begin_registration(user: User) -> dict:
        """Begin WebAuthn registration."""
        from webauthn import generate_registration_options

        options = generate_registration_options(
            rp_id='example.com',
            rp_name='Your App Name',
            user_id=user.id.encode(),
            user_name=user.email,
            user_display_name=user.name
        )

        # Store challenge
        WebAuthnChallenge.objects.create(
            user=user,
            challenge=options.challenge.decode(),
            expires_at=timezone.now() + timedelta(minutes=5)
        )

        return options

    @staticmethod
    def complete_registration(user: User, credential: dict) -> dict:
        """Complete WebAuthn registration."""
        from webauthn import verify_registration_response

        # Get challenge
        challenge_record = WebAuthnChallenge.objects.filter(
            user=user,
            expires_at__gt=timezone.now()
        ).first()

        if not challenge_record:
            raise InvalidChallengeError("Challenge expired or invalid")

        # Verify registration
        verification = verify_registration_response(
            credential=credential,
            expected_challenge=challenge_record.challenge.encode(),
            expected_origin='https://example.com',
            expected_rp_id='example.com'
        )

        # Store credential
        WebAuthnCredential.objects.create(
            user=user,
            credential_id=verification.credential_id,
            public_key=verification.credential_public_key,
            sign_count=verification.sign_count
        )

        # Delete challenge
        challenge_record.delete()

        return {
            'success': True,
            'credential_id': verification.credential_id.hex()
        }
```

### MFA Authentication Flow

```python
class AuthenticationService:
    """Complete authentication flow with MFA."""

    @staticmethod
    def login(email: str, password: str, mfa_code: str = None) -> dict:
        """Authenticate user with optional MFA."""
        # Step 1: Verify password
        try:
            user = User.objects.get(email=email)
        except User.DoesNotExist:
            raise AuthenticationError("Invalid credentials")

        is_valid, new_hash = PasswordService.verify_password(password, user.password_hash)

        if not is_valid:
            # Track failed attempt
            LoginAttempt.objects.create(
                email=email,
                success=False,
                ip_address=get_client_ip()
            )

            # Check for brute force
            recent_failures = LoginAttempt.objects.filter(
                email=email,
                success=False,
                timestamp__gte=timezone.now() - timedelta(minutes=15)
            ).count()

            if recent_failures >= 5:
                raise AccountLockedError("Too many failed attempts")

            raise AuthenticationError("Invalid credentials")

        # Update password hash if needed
        if new_hash:
            user.password_hash = new_hash
            user.save()

        # Step 2: Check MFA requirement
        if user.mfa_enabled:
            if not mfa_code:
                # Return MFA challenge
                return {
                    'mfa_required': True,
                    'mfa_method': user.mfa_method,
                    'temp_token': generate_temp_token(user)
                }

            # Verify MFA
            mfa_valid = False

            if user.mfa_method == 'totp':
                mfa_valid = TOTPService.verify_totp(user, mfa_code)
            elif user.mfa_method == 'sms':
                mfa_valid = SMSMFAService.verify_code(user, mfa_code)
            else:
                # Try backup code
                mfa_valid = BackupCodeService.verify_code(user, mfa_code)

            if not mfa_valid:
                raise InvalidMFACodeError("Invalid MFA code")

        # Step 3: Create session
        session = Session.objects.create(
            user=user,
            token=secrets.token_urlsafe(32),
            ip_address=get_client_ip(),
            user_agent=get_user_agent(),
            expires_at=timezone.now() + timedelta(hours=8)
        )

        # Update user
        user.last_login = timezone.now()
        user.save()

        # Track successful login
        LoginAttempt.objects.create(
            email=email,
            success=True,
            ip_address=get_client_ip()
        )

        # Audit log
        AuditLogger.log(
            action='user.login',
            resource_type='user',
            resource_id=user.id,
            details={
                'mfa_used': user.mfa_enabled,
                'method': user.mfa_method if user.mfa_enabled else 'password'
            }
        )

        return {
            'success': True,
            'token': session.token,
            'user': user.to_dict()
        }
```

## API Authentication

### API Keys

```python
class APIKeyService:
    """API key management."""

    @staticmethod
    def create_api_key(user: User, name: str, scopes: list = None) -> dict:
        """Create new API key."""
        # Generate key
        prefix = 'ak_live_' if settings.ENVIRONMENT == 'production' else 'ak_test_'
        key = prefix + secrets.token_urlsafe(32)

        # Hash key for storage
        key_hash = hashlib.sha256(key.encode()).hexdigest()

        # Store API key
        api_key = APIKey.objects.create(
            user=user,
            name=name,
            key_hash=key_hash,
            prefix=key[:12],  # Store prefix for identification
            scopes=scopes or ['read', 'write'],
            last_used=None
        )

        # Audit log
        AuditLogger.log(
            action='api_key.created',
            resource_type='api_key',
            resource_id=api_key.id,
            details={'name': name, 'scopes': scopes}
        )

        # Return key only once
        return {
            'id': api_key.id,
            'key': key,  # Only shown once
            'prefix': api_key.prefix,
            'name': name,
            'scopes': scopes,
            'created_at': api_key.created_at
        }

    @staticmethod
    def verify_api_key(key: str) -> APIKey:
        """Verify API key."""
        key_hash = hashlib.sha256(key.encode()).hexdigest()

        api_key = APIKey.objects.filter(
            key_hash=key_hash,
            revoked=False
        ).first()

        if not api_key:
            raise InvalidAPIKeyError("Invalid API key")

        # Check expiration
        if api_key.expires_at and api_key.expires_at < timezone.now():
            raise ExpiredAPIKeyError("API key expired")

        # Update last used
        api_key.last_used = timezone.now()
        api_key.save()

        return api_key

    @staticmethod
    def revoke_api_key(api_key_id: str):
        """Revoke API key."""
        api_key = APIKey.objects.get(id=api_key_id)
        api_key.revoked = True
        api_key.revoked_at = timezone.now()
        api_key.save()

        # Audit log
        AuditLogger.log(
            action='api_key.revoked',
            resource_type='api_key',
            resource_id=api_key_id
        )

# API key authentication middleware
@app.before_request
def authenticate_api_key():
    """Authenticate API key from request."""
    if request.path.startswith('/api/'):
        # Get API key from header
        api_key = request.headers.get('X-API-Key')

        if not api_key:
            return jsonify({'error': 'API key required'}), 401

        try:
            api_key_obj = APIKeyService.verify_api_key(api_key)
            request.user = api_key_obj.user
            request.api_key = api_key_obj
        except (InvalidAPIKeyError, ExpiredAPIKeyError) as e:
            return jsonify({'error': str(e)}), 401
```

## Token-Based Authentication

### JWT Implementation

```python
import jwt
from datetime import datetime, timedelta

class JWTService:
    """JWT token management."""

    SECRET_KEY = settings.JWT_SECRET_KEY
    ALGORITHM = 'HS256'
    ACCESS_TOKEN_EXPIRY = timedelta(minutes=15)
    REFRESH_TOKEN_EXPIRY = timedelta(days=30)

    @classmethod
    def generate_tokens(cls, user: User) -> dict:
        """Generate access and refresh tokens."""
        now = datetime.utcnow()

        # Access token payload
        access_payload = {
            'sub': user.id,
            'email': user.email,
            'role': user.role,
            'org_id': user.organization_id,
            'type': 'access',
            'iat': now,
            'exp': now + cls.ACCESS_TOKEN_EXPIRY
        }

        # Refresh token payload
        refresh_payload = {
            'sub': user.id,
            'type': 'refresh',
            'iat': now,
            'exp': now + cls.REFRESH_TOKEN_EXPIRY,
            'jti': secrets.token_urlsafe(16)  # Unique token ID
        }

        # Generate tokens
        access_token = jwt.encode(access_payload, cls.SECRET_KEY, algorithm=cls.ALGORITHM)
        refresh_token = jwt.encode(refresh_payload, cls.SECRET_KEY, algorithm=cls.ALGORITHM)

        # Store refresh token
        RefreshToken.objects.create(
            user=user,
            token_id=refresh_payload['jti'],
            expires_at=now + cls.REFRESH_TOKEN_EXPIRY
        )

        return {
            'access_token': access_token,
            'refresh_token': refresh_token,
            'token_type': 'Bearer',
            'expires_in': int(cls.ACCESS_TOKEN_EXPIRY.total_seconds())
        }

    @classmethod
    def verify_access_token(cls, token: str) -> dict:
        """Verify and decode access token."""
        try:
            payload = jwt.decode(
                token,
                cls.SECRET_KEY,
                algorithms=[cls.ALGORITHM],
                options={'require': ['exp', 'sub', 'type']}
            )

            if payload.get('type') != 'access':
                raise InvalidTokenError("Not an access token")

            return payload

        except jwt.ExpiredSignatureError:
            raise ExpiredTokenError("Token expired")
        except jwt.InvalidTokenError:
            raise InvalidTokenError("Invalid token")

    @classmethod
    def refresh_access_token(cls, refresh_token: str) -> dict:
        """Generate new access token using refresh token."""
        try:
            payload = jwt.decode(
                refresh_token,
                cls.SECRET_KEY,
                algorithms=[cls.ALGORITHM]
            )

            if payload.get('type') != 'refresh':
                raise InvalidTokenError("Not a refresh token")

            # Verify refresh token not revoked
            token_record = RefreshToken.objects.filter(
                token_id=payload['jti'],
                revoked=False,
                expires_at__gt=timezone.now()
            ).first()

            if not token_record:
                raise InvalidTokenError("Refresh token revoked or expired")

            # Get user
            user = User.objects.get(id=payload['sub'])

            # Generate new access token
            now = datetime.utcnow()
            access_payload = {
                'sub': user.id,
                'email': user.email,
                'role': user.role,
                'org_id': user.organization_id,
                'type': 'access',
                'iat': now,
                'exp': now + cls.ACCESS_TOKEN_EXPIRY
            }

            access_token = jwt.encode(access_payload, cls.SECRET_KEY, algorithm=cls.ALGORITHM)

            return {
                'access_token': access_token,
                'token_type': 'Bearer',
                'expires_in': int(cls.ACCESS_TOKEN_EXPIRY.total_seconds())
            }

        except jwt.ExpiredSignatureError:
            raise ExpiredTokenError("Refresh token expired")
        except jwt.InvalidTokenError:
            raise InvalidTokenError("Invalid refresh token")

    @classmethod
    def revoke_refresh_token(cls, token: str):
        """Revoke refresh token."""
        payload = jwt.decode(token, cls.SECRET_KEY, algorithms=[cls.ALGORITHM])

        RefreshToken.objects.filter(token_id=payload['jti']).update(
            revoked=True,
            revoked_at=timezone.now()
        )

# JWT authentication middleware
def jwt_required(f):
    """Decorator to require JWT authentication."""
    @wraps(f)
    def decorated(*args, **kwargs):
        auth_header = request.headers.get('Authorization')

        if not auth_header or not auth_header.startswith('Bearer '):
            return jsonify({'error': 'Missing or invalid authorization header'}), 401

        token = auth_header.split(' ')[1]

        try:
            payload = JWTService.verify_access_token(token)
            request.user_id = payload['sub']
            request.user_email = payload['email']
            request.user_role = payload['role']
            request.org_id = payload['org_id']
        except (ExpiredTokenError, InvalidTokenError) as e:
            return jsonify({'error': str(e)}), 401

        return f(*args, **kwargs)

    return decorated

# Token refresh endpoint
@app.post('/api/v1/auth/refresh')
def refresh_token():
    """Refresh access token."""
    refresh_token = request.json.get('refresh_token')

    try:
        tokens = JWTService.refresh_access_token(refresh_token)
        return jsonify(tokens)
    except (ExpiredTokenError, InvalidTokenError) as e:
        return jsonify({'error': str(e)}), 401
```

## Biometric Authentication

### Face ID / Touch ID (WebAuthn)

```typescript
// Client-side implementation
class BiometricAuth {
  static async register(): Promise<void> {
    // Check browser support
    if (!window.PublicKeyCredential) {
      throw new Error('WebAuthn not supported');
    }

    // Request registration options from server
    const optionsResponse = await fetch('/api/v1/auth/biometric/register', {
      method: 'POST',
      headers: { 'Authorization': `Bearer ${accessToken}` }
    });

    const options = await optionsResponse.json();

    // Create credential
    const credential = await navigator.credentials.create({
      publicKey: {
        challenge: Uint8Array.from(options.challenge, c => c.charCodeAt(0)),
        rp: {
          name: options.rp.name,
          id: options.rp.id
        },
        user: {
          id: Uint8Array.from(options.user.id, c => c.charCodeAt(0)),
          name: options.user.name,
          displayName: options.user.displayName
        },
        pubKeyCredParams: options.pubKeyCredParams,
        authenticatorSelection: {
          authenticatorAttachment: 'platform', // Use platform authenticator (Face ID/Touch ID)
          userVerification: 'required'
        },
        timeout: 60000,
        attestation: 'none'
      }
    }) as PublicKeyCredential;

    // Send credential to server
    await fetch('/api/v1/auth/biometric/register/complete', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${accessToken}`
      },
      body: JSON.stringify({
        credential: {
          id: credential.id,
          rawId: arrayBufferToBase64(credential.rawId),
          response: {
            clientDataJSON: arrayBufferToBase64(credential.response.clientDataJSON),
            attestationObject: arrayBufferToBase64(
              (credential.response as AuthenticatorAttestationResponse).attestationObject
            )
          },
          type: credential.type
        }
      })
    });
  }

  static async authenticate(): Promise<string> {
    // Request authentication options from server
    const optionsResponse = await fetch('/api/v1/auth/biometric/login');
    const options = await optionsResponse.json();

    // Get credential
    const assertion = await navigator.credentials.get({
      publicKey: {
        challenge: Uint8Array.from(options.challenge, c => c.charCodeAt(0)),
        allowCredentials: options.allowCredentials.map(cred => ({
          id: Uint8Array.from(atob(cred.id), c => c.charCodeAt(0)),
          type: 'public-key'
        })),
        timeout: 60000,
        userVerification: 'required'
      }
    }) as PublicKeyCredential;

    // Send assertion to server
    const response = await fetch('/api/v1/auth/biometric/login/complete', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        credential: {
          id: assertion.id,
          rawId: arrayBufferToBase64(assertion.rawId),
          response: {
            clientDataJSON: arrayBufferToBase64(assertion.response.clientDataJSON),
            authenticatorData: arrayBufferToBase64(
              (assertion.response as AuthenticatorAssertionResponse).authenticatorData
            ),
            signature: arrayBufferToBase64(
              (assertion.response as AuthenticatorAssertionResponse).signature
            ),
            userHandle: arrayBufferToBase64(
              (assertion.response as AuthenticatorAssertionResponse).userHandle!
            )
          },
          type: assertion.type
        }
      })
    });

    const data = await response.json();
    return data.access_token;
  }
}

function arrayBufferToBase64(buffer: ArrayBuffer): string {
  return btoa(String.fromCharCode(...new Uint8Array(buffer)));
}
```

## Certificate-Based Authentication

### Mutual TLS (mTLS)

```python
# Server configuration for mTLS
import ssl
from flask import Flask

app = Flask(__name__)

# Configure SSL context
context = ssl.SSLContext(ssl.PROTOCOL_TLSv1_2)
context.load_cert_chain('server.crt', 'server.key')
context.load_verify_locations('ca.crt')
context.verify_mode = ssl.CERT_REQUIRED

@app.before_request
def verify_client_certificate():
    """Verify client certificate."""
    if request.path.startswith('/api/secure/'):
        cert = request.environ.get('SSL_CLIENT_CERT')

        if not cert:
            return jsonify({'error': 'Client certificate required'}), 401

        # Extract certificate details
        subject = dict(x[0] for x in cert.get_subject().get_components())
        serial_number = cert.get_serial_number()

        # Verify certificate in database
        client_cert = ClientCertificate.objects.filter(
            serial_number=serial_number,
            revoked=False
        ).first()

        if not client_cert:
            return jsonify({'error': 'Invalid certificate'}), 401

        request.client = client_cert.client
        request.authenticated_via = 'certificate'

# Run server with mTLS
if __name__ == '__main__':
    app.run(ssl_context=context)
```

## Session Management

See [User Management - Session Management](/home/user/docs/enterprise/user-management.md#session-management) for detailed session management implementation.

## Security Best Practices

### 1. Password Security

- Use Argon2id for password hashing
- Minimum 12 characters, recommend 14+
- Enforce password complexity requirements
- Prevent common passwords
- Implement password history (prevent reuse of last 5-10 passwords)
- Never log or display passwords
- Hash passwords before transmission (client-side hashing not required with HTTPS)

### 2. MFA Best Practices

- Require MFA for privileged accounts
- Support multiple MFA methods
- Provide backup codes for recovery
- Allow users to manage MFA devices
- Prompt for MFA re-verification for sensitive operations
- Remember devices for 30 days maximum

### 3. Token Security

- Use short-lived access tokens (15 minutes)
- Use long-lived refresh tokens (30 days)
- Store tokens securely (HTTP-only cookies for web)
- Implement token rotation
- Revoke tokens on logout
- Monitor for token abuse

### 4. API Key Security

- Generate cryptographically random keys
- Store hashed keys, never plaintext
- Use key prefixes for identification
- Support key rotation
- Implement key expiration
- Scope keys to minimum required permissions

### 5. Session Security

- Use secure, HTTP-only cookies
- Implement absolute and idle timeouts
- Limit concurrent sessions
- Bind sessions to IP/user agent
- Regenerate session ID on authentication
- Clear sessions on logout

## Attack Prevention

### Brute Force Protection

```python
class BruteForceProtection:
    """Protect against brute force attacks."""

    @staticmethod
    def check_rate_limit(identifier: str, action: str) -> bool:
        """Check if request should be rate limited."""
        key = f"rate_limit:{action}:{identifier}"

        # Get attempt count
        attempts = redis_client.get(key)

        if attempts and int(attempts) >= 5:
            # Check if locked out
            ttl = redis_client.ttl(key)
            raise RateLimitError(f"Too many attempts. Try again in {ttl} seconds")

        # Increment attempt counter
        pipe = redis_client.pipeline()
        pipe.incr(key)
        pipe.expire(key, 900)  # 15 minutes
        pipe.execute()

        return True

    @staticmethod
    def record_success(identifier: str, action: str):
        """Clear rate limit on successful authentication."""
        key = f"rate_limit:{action}:{identifier}"
        redis_client.delete(key)

# Usage
@app.post('/api/v1/auth/login')
def login():
    email = request.json.get('email')

    # Check rate limit
    try:
        BruteForceProtection.check_rate_limit(email, 'login')
    except RateLimitError as e:
        return jsonify({'error': str(e)}), 429

    # Attempt authentication
    try:
        result = AuthenticationService.login(email, request.json.get('password'))
        BruteForceProtection.record_success(email, 'login')
        return jsonify(result)
    except AuthenticationError:
        return jsonify({'error': 'Invalid credentials'}), 401
```

### Credential Stuffing Prevention

```python
class CredentialStuffingProtection:
    """Detect and prevent credential stuffing attacks."""

    @staticmethod
    def check_suspicious_pattern(email: str, ip_address: str) -> bool:
        """Check for credential stuffing patterns."""
        # Check multiple accounts from same IP
        key_ip = f"login_attempts:ip:{ip_address}"
        unique_emails = redis_client.smembers(key_ip)

        if len(unique_emails) > 10:  # More than 10 different accounts
            raise SuspiciousActivityError("Suspicious login pattern detected")

        # Add current attempt
        redis_client.sadd(key_ip, email)
        redis_client.expire(key_ip, 3600)  # 1 hour

        # Check for rapid-fire attempts
        key_rate = f"login_rate:ip:{ip_address}"
        count = redis_client.incr(key_rate)
        redis_client.expire(key_rate, 60)  # 1 minute

        if count > 20:  # More than 20 attempts per minute
            raise SuspiciousActivityError("Too many login attempts")

        return True
```

### Account Takeover Prevention

```python
class AccountTakeoverProtection:
    """Detect and prevent account takeover."""

    @staticmethod
    def check_anomaly(user: User, ip_address: str, user_agent: str):
        """Check for anomalous login behavior."""
        # Get recent logins
        recent_logins = LoginAttempt.objects.filter(
            email=user.email,
            success=True,
            timestamp__gte=timezone.now() - timedelta(days=30)
        ).order_by('-timestamp')[:100]

        # Check for new location
        if not any(login.ip_address == ip_address for login in recent_logins):
            # New IP address, require additional verification
            send_security_alert(user, 'new_location', {
                'ip_address': ip_address,
                'location': get_location_from_ip(ip_address)
            })

            # Require MFA even if not normally required
            return {'require_verification': True, 'method': 'email'}

        # Check for new device
        if not any(login.user_agent == user_agent for login in recent_logins):
            send_security_alert(user, 'new_device', {
                'user_agent': user_agent,
                'ip_address': ip_address
            })

        return {'require_verification': False}
```

### Session Hijacking Prevention

```python
class SessionSecurityService:
    """Protect against session hijacking."""

    @staticmethod
    def validate_session(session: Session, request) -> bool:
        """Validate session security."""
        # Check IP binding (optional, can break with NAT)
        if settings.BIND_SESSION_TO_IP:
            if session.ip_address != get_client_ip(request):
                raise SessionHijackingError("IP address mismatch")

        # Check user agent binding
        if session.user_agent != get_user_agent(request):
            raise SessionHijackingError("User agent mismatch")

        # Check expiration
        if not session.is_valid():
            raise ExpiredSessionError("Session expired")

        # Update activity
        session.refresh()

        return True

    @staticmethod
    def rotate_session(user: User, old_session: Session) -> Session:
        """Rotate session ID after privilege escalation."""
        # Revoke old session
        old_session.delete()

        # Create new session
        new_session = Session.objects.create(
            user=user,
            token=secrets.token_urlsafe(32),
            ip_address=old_session.ip_address,
            user_agent=old_session.user_agent,
            expires_at=timezone.now() + timedelta(hours=8)
        )

        return new_session
```
