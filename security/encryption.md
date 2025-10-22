# Encryption

## Overview

Encryption is fundamental to data security, protecting data both at rest and in transit. This document covers encryption algorithms, key management, implementation patterns, and best practices for enterprise-grade encryption.

## Table of Contents

- [Encryption Types](#encryption-types)
- [Data at Rest Encryption](#data-at-rest-encryption)
- [Data in Transit Encryption](#data-in-transit-encryption)
- [Key Management](#key-management)
- [Application-Level Encryption](#application-level-encryption)
- [End-to-End Encryption](#end-to-end-encryption)
- [Encryption Standards](#encryption-standards)
- [Best Practices](#best-practices)

## Encryption Types

### Encryption Algorithms

| Algorithm | Type | Key Size | Use Case | Security Level |
|-----------|------|----------|----------|----------------|
| AES-256 | Symmetric | 256 bits | Data at rest | High |
| ChaCha20 | Symmetric | 256 bits | Mobile devices | High |
| RSA-4096 | Asymmetric | 4096 bits | Key exchange | High |
| ECC (P-256) | Asymmetric | 256 bits | Signatures | High |
| HMAC-SHA256 | MAC | 256 bits | Integrity | High |

### Symmetric vs Asymmetric

```python
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.primitives.asymmetric import rsa, padding
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.backends import default_backend
import os

class EncryptionService:
    """Encryption service supporting both symmetric and asymmetric encryption."""

    # Symmetric Encryption (AES-256-GCM)
    @staticmethod
    def encrypt_symmetric(plaintext: bytes, key: bytes) -> dict:
        """Encrypt data using AES-256-GCM."""
        # Generate random nonce
        nonce = os.urandom(12)  # 96 bits for GCM

        # Create cipher
        cipher = Cipher(
            algorithms.AES(key),
            modes.GCM(nonce),
            backend=default_backend()
        )

        # Encrypt
        encryptor = cipher.encryptor()
        ciphertext = encryptor.update(plaintext) + encryptor.finalize()

        return {
            'ciphertext': ciphertext,
            'nonce': nonce,
            'tag': encryptor.tag  # Authentication tag
        }

    @staticmethod
    def decrypt_symmetric(ciphertext: bytes, key: bytes, nonce: bytes, tag: bytes) -> bytes:
        """Decrypt data using AES-256-GCM."""
        # Create cipher
        cipher = Cipher(
            algorithms.AES(key),
            modes.GCM(nonce, tag),
            backend=default_backend()
        )

        # Decrypt
        decryptor = cipher.decryptor()
        plaintext = decryptor.update(ciphertext) + decryptor.finalize()

        return plaintext

    # Asymmetric Encryption (RSA)
    @staticmethod
    def generate_rsa_keypair(key_size: int = 4096) -> tuple:
        """Generate RSA key pair."""
        private_key = rsa.generate_private_key(
            public_exponent=65537,
            key_size=key_size,
            backend=default_backend()
        )
        public_key = private_key.public_key()

        return private_key, public_key

    @staticmethod
    def encrypt_asymmetric(plaintext: bytes, public_key) -> bytes:
        """Encrypt data using RSA public key."""
        ciphertext = public_key.encrypt(
            plaintext,
            padding.OAEP(
                mgf=padding.MGF1(algorithm=hashes.SHA256()),
                algorithm=hashes.SHA256(),
                label=None
            )
        )
        return ciphertext

    @staticmethod
    def decrypt_asymmetric(ciphertext: bytes, private_key) -> bytes:
        """Decrypt data using RSA private key."""
        plaintext = private_key.decrypt(
            ciphertext,
            padding.OAEP(
                mgf=padding.MGF1(algorithm=hashes.SHA256()),
                algorithm=hashes.SHA256(),
                label=None
            )
        )
        return plaintext

    # Hybrid Encryption (RSA + AES)
    @staticmethod
    def encrypt_hybrid(plaintext: bytes, public_key) -> dict:
        """Encrypt large data using hybrid encryption (RSA + AES)."""
        # Generate random AES key
        aes_key = os.urandom(32)  # 256 bits

        # Encrypt data with AES
        encrypted_data = EncryptionService.encrypt_symmetric(plaintext, aes_key)

        # Encrypt AES key with RSA
        encrypted_key = EncryptionService.encrypt_asymmetric(aes_key, public_key)

        return {
            'encrypted_data': encrypted_data,
            'encrypted_key': encrypted_key
        }

    @staticmethod
    def decrypt_hybrid(encrypted_data: dict, encrypted_key: bytes, private_key) -> bytes:
        """Decrypt hybrid encrypted data."""
        # Decrypt AES key with RSA
        aes_key = EncryptionService.decrypt_asymmetric(encrypted_key, private_key)

        # Decrypt data with AES
        plaintext = EncryptionService.decrypt_symmetric(
            encrypted_data['ciphertext'],
            aes_key,
            encrypted_data['nonce'],
            encrypted_data['tag']
        )

        return plaintext
```

## Data at Rest Encryption

### Database Encryption

#### Column-Level Encryption

```python
from cryptography.fernet import Fernet
import base64

class DatabaseEncryption:
    """Encrypt sensitive database columns."""

    def __init__(self, encryption_key: bytes):
        self.fernet = Fernet(encryption_key)

    def encrypt_field(self, value: str) -> str:
        """Encrypt a database field."""
        if not value:
            return value

        encrypted = self.fernet.encrypt(value.encode())
        return base64.b64encode(encrypted).decode()

    def decrypt_field(self, encrypted_value: str) -> str:
        """Decrypt a database field."""
        if not encrypted_value:
            return encrypted_value

        encrypted = base64.b64decode(encrypted_value.encode())
        decrypted = self.fernet.decrypt(encrypted)
        return decrypted.decode()

# Django model with encrypted fields
from django.db import models

class EncryptedTextField(models.TextField):
    """Custom field type for encrypted text."""

    def __init__(self, *args, **kwargs):
        self.encryption_service = DatabaseEncryption(
            settings.DATABASE_ENCRYPTION_KEY
        )
        super().__init__(*args, **kwargs)

    def from_db_value(self, value, expression, connection):
        """Decrypt when reading from database."""
        if value is None:
            return value
        return self.encryption_service.decrypt_field(value)

    def get_prep_value(self, value):
        """Encrypt when writing to database."""
        if value is None:
            return value
        return self.encryption_service.encrypt_field(value)

# Usage in model
class User(models.Model):
    email = models.EmailField()
    ssn = EncryptedTextField()  # Encrypted field
    credit_card = EncryptedTextField()  # Encrypted field
    created_at = models.DateTimeField(auto_now_add=True)
```

#### Full Disk Encryption

```python
# PostgreSQL with encryption
"""
Enable pgcrypto extension:
CREATE EXTENSION pgcrypto;

Encrypt data:
INSERT INTO users (email, ssn)
VALUES ('user@example.com', pgp_sym_encrypt('123-45-6789', 'encryption_key'));

Decrypt data:
SELECT email, pgp_sym_decrypt(ssn::bytea, 'encryption_key') as ssn
FROM users;
"""

# Transparent Data Encryption (TDE) configuration
TDE_CONFIG = {
    'postgresql': {
        'encryption_method': 'pgcrypto',
        'key_rotation_days': 90
    },
    'mysql': {
        'encryption_method': 'InnoDB',
        'tablespace_encryption': True
    },
    'mongodb': {
        'encryption_method': 'WiredTiger',
        'key_management': 'KMIP'
    }
}
```

### File System Encryption

```python
import os
from pathlib import Path

class FileEncryption:
    """Encrypt files on disk."""

    def __init__(self, encryption_key: bytes):
        self.encryption_service = EncryptionService()
        self.key = encryption_key

    def encrypt_file(self, input_path: str, output_path: str = None):
        """Encrypt a file."""
        if not output_path:
            output_path = f"{input_path}.encrypted"

        # Read file
        with open(input_path, 'rb') as f:
            plaintext = f.read()

        # Encrypt
        encrypted_data = self.encryption_service.encrypt_symmetric(
            plaintext,
            self.key
        )

        # Write encrypted file
        with open(output_path, 'wb') as f:
            # Write format version
            f.write(b'v1')

            # Write nonce length and nonce
            f.write(len(encrypted_data['nonce']).to_bytes(2, 'big'))
            f.write(encrypted_data['nonce'])

            # Write tag length and tag
            f.write(len(encrypted_data['tag']).to_bytes(2, 'big'))
            f.write(encrypted_data['tag'])

            # Write ciphertext
            f.write(encrypted_data['ciphertext'])

        return output_path

    def decrypt_file(self, input_path: str, output_path: str = None):
        """Decrypt a file."""
        if not output_path:
            output_path = input_path.replace('.encrypted', '')

        # Read encrypted file
        with open(input_path, 'rb') as f:
            # Read format version
            version = f.read(2)
            if version != b'v1':
                raise ValueError("Unsupported file format")

            # Read nonce
            nonce_len = int.from_bytes(f.read(2), 'big')
            nonce = f.read(nonce_len)

            # Read tag
            tag_len = int.from_bytes(f.read(2), 'big')
            tag = f.read(tag_len)

            # Read ciphertext
            ciphertext = f.read()

        # Decrypt
        plaintext = self.encryption_service.decrypt_symmetric(
            ciphertext,
            self.key,
            nonce,
            tag
        )

        # Write decrypted file
        with open(output_path, 'wb') as f:
            f.write(plaintext)

        return output_path

    def encrypt_directory(self, directory: str):
        """Encrypt all files in directory."""
        for root, dirs, files in os.walk(directory):
            for file in files:
                if not file.endswith('.encrypted'):
                    file_path = os.path.join(root, file)
                    self.encrypt_file(file_path)
                    # Optionally delete original
                    # os.remove(file_path)

# S3 Server-Side Encryption
import boto3

class S3Encryption:
    """Manage S3 encryption."""

    def __init__(self):
        self.s3_client = boto3.client('s3')

    def upload_encrypted_file(
        self,
        file_path: str,
        bucket: str,
        key: str,
        kms_key_id: str = None
    ):
        """Upload file with server-side encryption."""
        encryption_args = {
            'ServerSideEncryption': 'aws:kms' if kms_key_id else 'AES256'
        }

        if kms_key_id:
            encryption_args['SSEKMSKeyId'] = kms_key_id

        self.s3_client.upload_file(
            file_path,
            bucket,
            key,
            ExtraArgs=encryption_args
        )

    def enable_bucket_encryption(self, bucket: str, kms_key_id: str = None):
        """Enable default encryption for S3 bucket."""
        encryption_config = {
            'Rules': [{
                'ApplyServerSideEncryptionByDefault': {
                    'SSEAlgorithm': 'aws:kms' if kms_key_id else 'AES256'
                }
            }]
        }

        if kms_key_id:
            encryption_config['Rules'][0]['ApplyServerSideEncryptionByDefault']['KMSMasterKeyID'] = kms_key_id

        self.s3_client.put_bucket_encryption(
            Bucket=bucket,
            ServerSideEncryptionConfiguration=encryption_config
        )
```

## Data in Transit Encryption

### TLS/SSL Configuration

```python
# Flask with strong TLS configuration
from flask import Flask
import ssl

app = Flask(__name__)

# Create SSL context
context = ssl.SSLContext(ssl.PROTOCOL_TLS_SERVER)

# Load certificates
context.load_cert_chain('server.crt', 'server.key')

# Strong cipher configuration
context.set_ciphers('ECDHE+AESGCM:ECDHE+CHACHA20:DHE+AESGCM:DHE+CHACHA20:!aNULL:!MD5:!DSS')

# TLS 1.3 only (or minimum TLS 1.2)
context.minimum_version = ssl.TLSVersion.TLSv1_3
context.maximum_version = ssl.TLSVersion.TLSv1_3

# Client certificate verification (mutual TLS)
context.verify_mode = ssl.CERT_REQUIRED
context.load_verify_locations('ca.crt')

# Run with TLS
if __name__ == '__main__':
    app.run(ssl_context=context, host='0.0.0.0', port=443)
```

### NGINX TLS Configuration

```nginx
server {
    listen 443 ssl http2;
    server_name example.com;

    # Certificates
    ssl_certificate /etc/ssl/certs/example.com.crt;
    ssl_certificate_key /etc/ssl/private/example.com.key;

    # Strong SSL configuration
    ssl_protocols TLSv1.3 TLSv1.2;
    ssl_ciphers 'ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305';
    ssl_prefer_server_ciphers on;

    # HSTS
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;

    # OCSP Stapling
    ssl_stapling on;
    ssl_stapling_verify on;
    ssl_trusted_certificate /etc/ssl/certs/ca-chain.crt;

    # Session configuration
    ssl_session_cache shared:SSL:50m;
    ssl_session_timeout 1d;
    ssl_session_tickets off;

    # Diffie-Hellman parameter
    ssl_dhparam /etc/ssl/certs/dhparam.pem;

    location / {
        proxy_pass http://backend;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
```

### API Client with TLS

```python
import requests
from requests.adapters import HTTPAdapter
from urllib3.util.ssl_ import create_urllib3_context

class SecureAPIClient:
    """API client with strong TLS configuration."""

    def __init__(self, base_url: str, client_cert: tuple = None):
        self.base_url = base_url
        self.session = requests.Session()

        # Configure TLS
        adapter = HTTPAdapter(max_retries=3)

        # Use strong cipher suite
        ctx = create_urllib3_context()
        ctx.set_ciphers('ECDHE+AESGCM:ECDHE+CHACHA20:!aNULL:!MD5')
        ctx.minimum_version = ssl.TLSVersion.TLSv1_2

        adapter.init_poolmanager(ssl_context=ctx)
        self.session.mount('https://', adapter)

        # Client certificate for mutual TLS
        if client_cert:
            self.session.cert = client_cert

        # Verify server certificate
        self.session.verify = True

    def get(self, endpoint: str, **kwargs):
        """Make GET request."""
        url = f"{self.base_url}{endpoint}"
        return self.session.get(url, **kwargs)

    def post(self, endpoint: str, **kwargs):
        """Make POST request."""
        url = f"{self.base_url}{endpoint}"
        return self.session.post(url, **kwargs)

# Usage
client = SecureAPIClient(
    'https://api.example.com',
    client_cert=('client.crt', 'client.key')
)

response = client.get('/api/v1/data')
```

## Key Management

### Key Generation

```python
import secrets
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.backends import default_backend

class KeyManagement:
    """Cryptographic key generation and management."""

    @staticmethod
    def generate_key(key_size: int = 32) -> bytes:
        """Generate cryptographically secure random key."""
        return secrets.token_bytes(key_size)

    @staticmethod
    def derive_key_from_password(
        password: str,
        salt: bytes = None,
        iterations: int = 100000
    ) -> tuple:
        """Derive encryption key from password using PBKDF2."""
        if salt is None:
            salt = secrets.token_bytes(16)

        kdf = PBKDF2HMAC(
            algorithm=hashes.SHA256(),
            length=32,
            salt=salt,
            iterations=iterations,
            backend=default_backend()
        )

        key = kdf.derive(password.encode())
        return key, salt

    @staticmethod
    def rotate_key(old_key: bytes, new_key: bytes, encrypted_data: dict) -> dict:
        """Rotate encryption key by re-encrypting data."""
        # Decrypt with old key
        plaintext = EncryptionService.decrypt_symmetric(
            encrypted_data['ciphertext'],
            old_key,
            encrypted_data['nonce'],
            encrypted_data['tag']
        )

        # Encrypt with new key
        new_encrypted = EncryptionService.encrypt_symmetric(plaintext, new_key)

        return new_encrypted
```

### Key Storage

```python
class KeyStorage:
    """Secure key storage using environment variables and KMS."""

    @staticmethod
    def store_key_in_env(key: bytes, name: str):
        """Store key in environment variable (development only)."""
        import base64
        encoded_key = base64.b64encode(key).decode()
        os.environ[name] = encoded_key

    @staticmethod
    def get_key_from_env(name: str) -> bytes:
        """Retrieve key from environment variable."""
        import base64
        encoded_key = os.environ.get(name)
        if not encoded_key:
            raise ValueError(f"Key {name} not found in environment")
        return base64.b64decode(encoded_key)

    @staticmethod
    def store_key_in_kms(key: bytes, key_id: str) -> str:
        """Store key in AWS KMS."""
        import boto3

        kms_client = boto3.client('kms')

        # Encrypt key with KMS
        response = kms_client.encrypt(
            KeyId=key_id,
            Plaintext=key
        )

        # Store encrypted key
        encrypted_key = response['CiphertextBlob']
        return base64.b64encode(encrypted_key).decode()

    @staticmethod
    def get_key_from_kms(encrypted_key: str) -> bytes:
        """Retrieve and decrypt key from AWS KMS."""
        import boto3

        kms_client = boto3.client('kms')

        # Decrypt key
        response = kms_client.decrypt(
            CiphertextBlob=base64.b64decode(encrypted_key)
        )

        return response['Plaintext']

    @staticmethod
    def store_key_in_vault(key: bytes, path: str):
        """Store key in HashiCorp Vault."""
        import hvac

        client = hvac.Client(url='https://vault.example.com')
        client.token = os.environ['VAULT_TOKEN']

        # Store key
        client.secrets.kv.v2.create_or_update_secret(
            path=path,
            secret={'key': base64.b64encode(key).decode()}
        )

    @staticmethod
    def get_key_from_vault(path: str) -> bytes:
        """Retrieve key from HashiCorp Vault."""
        import hvac

        client = hvac.Client(url='https://vault.example.com')
        client.token = os.environ['VAULT_TOKEN']

        # Retrieve key
        secret = client.secrets.kv.v2.read_secret_version(path=path)
        encoded_key = secret['data']['data']['key']

        return base64.b64decode(encoded_key)
```

### Key Rotation

```python
class KeyRotationService:
    """Automated key rotation."""

    def __init__(self, kms_client):
        self.kms_client = kms_client

    def rotate_data_encryption_key(self, organization_id: str):
        """Rotate organization's data encryption key."""
        # Generate new key
        new_key = KeyManagement.generate_key()

        # Get old key
        org = Organization.objects.get(id=organization_id)
        old_key = self._get_decryption_key(org.encryption_key_id)

        # Re-encrypt all data
        self._reencrypt_organization_data(org, old_key, new_key)

        # Store new key in KMS
        encrypted_new_key = KeyStorage.store_key_in_kms(
            new_key,
            settings.KMS_KEY_ID
        )

        # Update organization
        old_key_id = org.encryption_key_id
        org.encryption_key_id = self._store_key_metadata(encrypted_new_key)
        org.encryption_key_rotated_at = timezone.now()
        org.save()

        # Archive old key
        self._archive_old_key(old_key_id)

        # Audit log
        AuditLogger.log(
            action='encryption.key_rotated',
            resource_type='organization',
            resource_id=organization_id,
            details={
                'old_key_id': old_key_id,
                'new_key_id': org.encryption_key_id
            }
        )

    def _reencrypt_organization_data(
        self,
        org: Organization,
        old_key: bytes,
        new_key: bytes
    ):
        """Re-encrypt all organization data with new key."""
        # Re-encrypt user data
        users = User.objects.filter(organization_id=org.id)
        for user in users:
            if user.encrypted_data:
                user.encrypted_data = KeyManagement.rotate_key(
                    old_key,
                    new_key,
                    user.encrypted_data
                )
                user.save()

        # Re-encrypt documents
        documents = Document.objects.filter(organization_id=org.id)
        for doc in documents:
            if doc.encrypted_content:
                doc.encrypted_content = KeyManagement.rotate_key(
                    old_key,
                    new_key,
                    doc.encrypted_content
                )
                doc.save()

    def schedule_key_rotation(self):
        """Schedule automatic key rotation."""
        # Rotate keys older than 90 days
        threshold = timezone.now() - timedelta(days=90)

        orgs = Organization.objects.filter(
            encryption_key_rotated_at__lt=threshold
        )

        for org in orgs:
            try:
                self.rotate_data_encryption_key(org.id)
            except Exception as e:
                logger.error(f"Key rotation failed for org {org.id}: {e}")
```

### Envelope Encryption

```python
class EnvelopeEncryption:
    """Envelope encryption pattern using master and data keys."""

    def __init__(self, kms_key_id: str):
        self.kms_key_id = kms_key_id
        self.kms_client = boto3.client('kms')

    def encrypt(self, plaintext: bytes) -> dict:
        """Encrypt data using envelope encryption."""
        # Generate data encryption key (DEK)
        response = self.kms_client.generate_data_key(
            KeyId=self.kms_key_id,
            KeySpec='AES_256'
        )

        dek_plaintext = response['Plaintext']
        dek_encrypted = response['CiphertextBlob']

        # Encrypt data with DEK
        encrypted_data = EncryptionService.encrypt_symmetric(
            plaintext,
            dek_plaintext
        )

        # Clear DEK from memory
        del dek_plaintext

        return {
            'encrypted_data': encrypted_data,
            'encrypted_dek': base64.b64encode(dek_encrypted).decode()
        }

    def decrypt(self, envelope: dict) -> bytes:
        """Decrypt data using envelope encryption."""
        # Decrypt DEK
        response = self.kms_client.decrypt(
            CiphertextBlob=base64.b64decode(envelope['encrypted_dek'])
        )

        dek_plaintext = response['Plaintext']

        # Decrypt data with DEK
        plaintext = EncryptionService.decrypt_symmetric(
            envelope['encrypted_data']['ciphertext'],
            dek_plaintext,
            envelope['encrypted_data']['nonce'],
            envelope['encrypted_data']['tag']
        )

        # Clear DEK from memory
        del dek_plaintext

        return plaintext

# Usage
envelope_encryption = EnvelopeEncryption(kms_key_id='arn:aws:kms:...')

# Encrypt
envelope = envelope_encryption.encrypt(b"sensitive data")

# Store envelope in database
document.encrypted_content = envelope

# Decrypt
plaintext = envelope_encryption.decrypt(document.encrypted_content)
```

## Application-Level Encryption

### Field-Level Encryption

```python
class FieldEncryption:
    """Encrypt specific fields in application layer."""

    def __init__(self, organization: Organization):
        self.organization = organization
        self.key = self._get_organization_key()

    def _get_organization_key(self) -> bytes:
        """Get organization-specific encryption key."""
        encrypted_key = self.organization.encryption_key
        return KeyStorage.get_key_from_kms(encrypted_key)

    def encrypt_pii(self, user_data: dict) -> dict:
        """Encrypt personally identifiable information."""
        encrypted_data = user_data.copy()

        # Fields to encrypt
        pii_fields = ['ssn', 'passport', 'credit_card', 'bank_account']

        for field in pii_fields:
            if field in encrypted_data and encrypted_data[field]:
                encrypted = EncryptionService.encrypt_symmetric(
                    encrypted_data[field].encode(),
                    self.key
                )
                encrypted_data[field] = {
                    'encrypted': True,
                    'ciphertext': base64.b64encode(encrypted['ciphertext']).decode(),
                    'nonce': base64.b64encode(encrypted['nonce']).decode(),
                    'tag': base64.b64encode(encrypted['tag']).decode()
                }

        return encrypted_data

    def decrypt_pii(self, encrypted_data: dict) -> dict:
        """Decrypt personally identifiable information."""
        decrypted_data = encrypted_data.copy()

        for field, value in encrypted_data.items():
            if isinstance(value, dict) and value.get('encrypted'):
                plaintext = EncryptionService.decrypt_symmetric(
                    base64.b64decode(value['ciphertext']),
                    self.key,
                    base64.b64decode(value['nonce']),
                    base64.b64decode(value['tag'])
                )
                decrypted_data[field] = plaintext.decode()

        return decrypted_data

# Usage in API
@app.post('/api/v1/users')
def create_user():
    user_data = request.json

    # Encrypt PII before saving
    field_encryption = FieldEncryption(get_current_organization())
    encrypted_data = field_encryption.encrypt_pii(user_data)

    user = User.objects.create(**encrypted_data)
    return jsonify(user.to_dict())

@app.get('/api/v1/users/<user_id>')
def get_user(user_id):
    user = User.objects.get(id=user_id)

    # Decrypt PII before returning
    field_encryption = FieldEncryption(user.organization)
    user_data = field_encryption.decrypt_pii(user.to_dict())

    return jsonify(user_data)
```

### Searchable Encryption

```python
import hashlib

class SearchableEncryption:
    """Encrypt data while maintaining searchability."""

    def __init__(self, encryption_key: bytes):
        self.encryption_key = encryption_key

    def encrypt_with_index(self, plaintext: str) -> dict:
        """Encrypt data and create searchable index."""
        # Encrypt full data
        encrypted = EncryptionService.encrypt_symmetric(
            plaintext.encode(),
            self.encryption_key
        )

        # Create searchable hash
        search_hash = hashlib.sha256(
            (plaintext.lower() + settings.SEARCH_SALT).encode()
        ).hexdigest()

        return {
            'encrypted_data': encrypted,
            'search_hash': search_hash
        }

    def search_encrypted(self, query: str) -> str:
        """Generate search hash for querying."""
        return hashlib.sha256(
            (query.lower() + settings.SEARCH_SALT).encode()
        ).hexdigest()

# Usage
searchable = SearchableEncryption(encryption_key)

# Encrypt and store
data = searchable.encrypt_with_index("john.doe@example.com")
User.objects.create(
    email_encrypted=data['encrypted_data'],
    email_search_hash=data['search_hash']
)

# Search
search_hash = searchable.search_encrypted("john.doe@example.com")
users = User.objects.filter(email_search_hash=search_hash)
```

## End-to-End Encryption

### Client-Side Encryption

```javascript
// Client-side encryption with Web Crypto API
class ClientEncryption {
  // Generate key pair
  static async generateKeyPair() {
    const keyPair = await window.crypto.subtle.generateKey(
      {
        name: 'RSA-OAEP',
        modulusLength: 4096,
        publicExponent: new Uint8Array([1, 0, 1]),
        hash: 'SHA-256'
      },
      true,
      ['encrypt', 'decrypt']
    );

    return keyPair;
  }

  // Export public key
  static async exportPublicKey(publicKey) {
    const exported = await window.crypto.subtle.exportKey('spki', publicKey);
    return btoa(String.fromCharCode(...new Uint8Array(exported)));
  }

  // Import public key
  static async importPublicKey(pemKey) {
    const binaryKey = Uint8Array.from(atob(pemKey), c => c.charCodeAt(0));

    return await window.crypto.subtle.importKey(
      'spki',
      binaryKey,
      {
        name: 'RSA-OAEP',
        hash: 'SHA-256'
      },
      true,
      ['encrypt']
    );
  }

  // Encrypt message
  static async encrypt(message, publicKey) {
    const encoder = new TextEncoder();
    const data = encoder.encode(message);

    // Generate symmetric key for data
    const aesKey = await window.crypto.subtle.generateKey(
      { name: 'AES-GCM', length: 256 },
      true,
      ['encrypt', 'decrypt']
    );

    // Encrypt data with AES
    const iv = window.crypto.getRandomValues(new Uint8Array(12));
    const encryptedData = await window.crypto.subtle.encrypt(
      { name: 'AES-GCM', iv: iv },
      aesKey,
      data
    );

    // Export AES key
    const exportedKey = await window.crypto.subtle.exportKey('raw', aesKey);

    // Encrypt AES key with RSA
    const encryptedKey = await window.crypto.subtle.encrypt(
      { name: 'RSA-OAEP' },
      publicKey,
      exportedKey
    );

    return {
      encryptedData: btoa(String.fromCharCode(...new Uint8Array(encryptedData))),
      encryptedKey: btoa(String.fromCharCode(...new Uint8Array(encryptedKey))),
      iv: btoa(String.fromCharCode(...new Uint8Array(iv)))
    };
  }

  // Decrypt message
  static async decrypt(envelope, privateKey) {
    // Decrypt AES key
    const encryptedKey = Uint8Array.from(atob(envelope.encryptedKey), c => c.charCodeAt(0));
    const aesKeyData = await window.crypto.subtle.decrypt(
      { name: 'RSA-OAEP' },
      privateKey,
      encryptedKey
    );

    // Import AES key
    const aesKey = await window.crypto.subtle.importKey(
      'raw',
      aesKeyData,
      { name: 'AES-GCM' },
      true,
      ['decrypt']
    );

    // Decrypt data
    const encryptedData = Uint8Array.from(atob(envelope.encryptedData), c => c.charCodeAt(0));
    const iv = Uint8Array.from(atob(envelope.iv), c => c.charCodeAt(0));

    const decryptedData = await window.crypto.subtle.decrypt(
      { name: 'AES-GCM', iv: iv },
      aesKey,
      encryptedData
    );

    const decoder = new TextDecoder();
    return decoder.decode(decryptedData);
  }
}

// Usage
(async () => {
  // Generate key pair
  const keyPair = await ClientEncryption.generateKeyPair();

  // Export public key to send to server
  const publicKeyPem = await ClientEncryption.exportPublicKey(keyPair.publicKey);

  // Encrypt message
  const message = "Sensitive data";
  const encrypted = await ClientEncryption.encrypt(message, keyPair.publicKey);

  // Send encrypted data to server
  await fetch('/api/v1/messages', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(encrypted)
  });

  // Decrypt message
  const decrypted = await ClientEncryption.decrypt(encrypted, keyPair.privateKey);
  console.log(decrypted); // "Sensitive data"
})();
```

## Encryption Standards

### Compliance Standards

```python
class EncryptionCompliance:
    """Ensure encryption meets compliance standards."""

    STANDARDS = {
        'FIPS_140_2': {
            'algorithms': ['AES-256', 'RSA-2048', 'SHA-256'],
            'key_size_min': {'AES': 256, 'RSA': 2048},
            'require_validated_modules': True
        },
        'PCI_DSS': {
            'algorithms': ['AES-256', 'RSA-2048'],
            'key_rotation_days': 365,
            'tls_version_min': 'TLSv1.2'
        },
        'HIPAA': {
            'encryption_required': True,
            'key_management': 'dedicated',
            'audit_trail': True
        },
        'GDPR': {
            'encryption_recommended': True,
            'pseudonymization': True,
            'right_to_erasure': True
        }
    }

    @staticmethod
    def verify_compliance(standard: str, config: dict) -> dict:
        """Verify encryption configuration meets standard."""
        requirements = EncryptionCompliance.STANDARDS.get(standard)
        if not requirements:
            raise ValueError(f"Unknown standard: {standard}")

        issues = []

        # Check algorithm
        if 'algorithms' in requirements:
            if config.get('algorithm') not in requirements['algorithms']:
                issues.append(f"Algorithm must be one of: {requirements['algorithms']}")

        # Check key size
        if 'key_size_min' in requirements:
            algo_type = config.get('algorithm', '').split('-')[0]
            min_size = requirements['key_size_min'].get(algo_type)
            if min_size and config.get('key_size', 0) < min_size:
                issues.append(f"Key size must be at least {min_size} bits")

        # Check TLS version
        if 'tls_version_min' in requirements:
            if config.get('tls_version') < requirements['tls_version_min']:
                issues.append(f"TLS version must be at least {requirements['tls_version_min']}")

        return {
            'compliant': len(issues) == 0,
            'standard': standard,
            'issues': issues
        }
```

## Best Practices

### 1. Algorithm Selection

- Use AES-256-GCM for symmetric encryption
- Use RSA-4096 or ECC P-256 for asymmetric encryption
- Use SHA-256 or higher for hashing
- Avoid deprecated algorithms (MD5, SHA-1, DES, 3DES)
- Stay updated on cryptographic recommendations

### 2. Key Management

- Generate keys with cryptographically secure random generators
- Use dedicated key management systems (AWS KMS, HashiCorp Vault)
- Rotate keys regularly (90 days minimum)
- Never hardcode keys in source code
- Use envelope encryption for large datasets
- Implement key versioning

### 3. Encryption at Rest

- Encrypt all sensitive data
- Use database-level encryption when possible
- Implement field-level encryption for PII
- Encrypt backups
- Secure key storage
- Test restore procedures

### 4. Encryption in Transit

- Use TLS 1.3 (minimum TLS 1.2)
- Strong cipher suites only
- Valid SSL certificates
- HSTS enabled
- Certificate pinning for mobile apps
- Mutual TLS for service-to-service communication

### 5. Performance Considerations

- Use hardware acceleration when available
- Cache encryption keys appropriately
- Batch encryption operations
- Consider compression before encryption
- Monitor encryption overhead
- Profile and optimize hot paths

### 6. Key Storage

- Never store keys in code or config files
- Use environment variables only in development
- Production keys in KMS or Vault
- Separate key management permissions
- Audit key access
- Implement key backup and recovery

### 7. Compliance

- Understand regulatory requirements
- Document encryption implementation
- Regular compliance audits
- Maintain audit trails
- Data residency considerations
- Right to erasure support

### 8. Testing

- Unit test encryption/decryption
- Test key rotation
- Verify compliance
- Performance testing
- Security testing
- Disaster recovery testing

### 9. Monitoring

- Track key usage
- Alert on key expiration
- Monitor encryption failures
- Performance metrics
- Audit log analysis
- Compliance reporting

### 10. Disaster Recovery

- Key backup procedures
- Key recovery process
- Encrypted backup restoration
- Multi-region key replication
- Business continuity planning
- Regular DR testing
