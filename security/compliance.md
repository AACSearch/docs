# Compliance

## Overview

Compliance ensures that your application meets legal, regulatory, and industry standards for data protection, privacy, and security. This document covers major compliance frameworks including GDPR, CCPA, SOC 2, ISO 27001, HIPAA, and implementation guidance.

## Table of Contents

- [Compliance Frameworks](#compliance-frameworks)
- [GDPR Compliance](#gdpr-compliance)
- [CCPA Compliance](#ccpa-compliance)
- [SOC 2 Compliance](#soc-2-compliance)
- [ISO 27001 Compliance](#iso-27001-compliance)
- [HIPAA Compliance](#hipaa-compliance)
- [PCI DSS Compliance](#pci-dss-compliance)
- [Audit Trails](#audit-trails)
- [Data Protection](#data-protection)
- [Compliance Monitoring](#compliance-monitoring)

## Compliance Frameworks

### Framework Comparison

| Framework | Region | Scope | Industry | Certification Required |
|-----------|--------|-------|----------|------------------------|
| GDPR | EU/EEA | Data privacy | All | No |
| CCPA | California | Data privacy | All | No |
| SOC 2 | Global | Security controls | All | Yes |
| ISO 27001 | Global | Information security | All | Yes |
| HIPAA | USA | Health data | Healthcare | No |
| PCI DSS | Global | Payment data | Payment processing | Yes |

## GDPR Compliance

### Core Principles

```typescript
interface GDPRCompliance {
  // Article 5: Principles
  principles: {
    lawfulness: boolean;           // Lawful basis for processing
    fairness: boolean;            // Fair processing
    transparency: boolean;        // Transparent data use
    purposeLimitation: boolean;   // Specific purposes only
    dataMinimization: boolean;    // Collect only necessary data
    accuracy: boolean;            // Keep data accurate
    storageLimitation: boolean;   // Retain only as needed
    integrityConfidentiality: boolean;  // Security measures
    accountability: boolean;      // Demonstrate compliance
  };

  // Data subject rights
  rights: {
    access: boolean;              // Right to access (Art. 15)
    rectification: boolean;       // Right to rectification (Art. 16)
    erasure: boolean;             // Right to erasure (Art. 17)
    restriction: boolean;         // Right to restriction (Art. 18)
    portability: boolean;         // Right to portability (Art. 20)
    objection: boolean;           // Right to object (Art. 21)
    automatedDecisions: boolean;  // Rights related to automated decisions (Art. 22)
  };

  // Technical measures
  measures: {
    encryption: boolean;
    pseudonymization: boolean;
    accessControls: boolean;
    auditLogs: boolean;
    dataProtectionByDesign: boolean;
    dataProtectionByDefault: boolean;
  };
}
```

### GDPR Implementation

```python
from datetime import timedelta
from typing import List, Dict

class GDPRService:
    """Implement GDPR compliance requirements."""

    @staticmethod
    def record_consent(user: User, purposes: List[str], legal_basis: str):
        """Record user consent for data processing."""
        consent = ConsentRecord.objects.create(
            user=user,
            purposes=purposes,
            legal_basis=legal_basis,  # 'consent', 'contract', 'legal_obligation', etc.
            consent_given_at=timezone.now(),
            ip_address=get_client_ip(),
            user_agent=get_user_agent()
        )

        # Audit log
        AuditLogger.log(
            action='gdpr.consent_recorded',
            resource_type='user',
            resource_id=user.id,
            details={
                'purposes': purposes,
                'legal_basis': legal_basis
            }
        )

        return consent

    @staticmethod
    def withdraw_consent(user: User, consent_id: str):
        """Allow user to withdraw consent."""
        consent = ConsentRecord.objects.get(id=consent_id, user=user)
        consent.consent_withdrawn_at = timezone.now()
        consent.active = False
        consent.save()

        # Stop processing based on this consent
        GDPRService._stop_processing(user, consent.purposes)

        # Audit log
        AuditLogger.log(
            action='gdpr.consent_withdrawn',
            resource_type='user',
            resource_id=user.id,
            details={'consent_id': consent_id}
        )

    @staticmethod
    def export_user_data(user: User) -> dict:
        """Export all user data (Right to data portability - Article 20)."""
        data = {
            'personal_information': {
                'email': user.email,
                'name': user.name,
                'created_at': user.created_at.isoformat(),
                'metadata': user.metadata
            },
            'activity': [],
            'documents': [],
            'preferences': {},
            'consent_records': []
        }

        # Export activity
        activities = Activity.objects.filter(user=user)
        data['activity'] = [a.to_dict() for a in activities]

        # Export documents
        documents = Document.objects.filter(owner=user)
        data['documents'] = [d.to_dict() for d in documents]

        # Export preferences
        data['preferences'] = user.preferences

        # Export consent records
        consents = ConsentRecord.objects.filter(user=user)
        data['consent_records'] = [c.to_dict() for c in consents]

        # Audit log
        AuditLogger.log(
            action='gdpr.data_exported',
            resource_type='user',
            resource_id=user.id
        )

        return data

    @staticmethod
    def delete_user_data(user: User, reason: str = 'user_request'):
        """Delete user data (Right to erasure - Article 17)."""
        user_id = user.id
        user_email = user.email

        # Check if deletion is allowed
        if not GDPRService._can_delete_user_data(user):
            raise ComplianceError("Cannot delete data: legal obligation to retain")

        # Anonymize instead of delete if required for legal purposes
        if GDPRService._must_retain_for_legal_purposes(user):
            GDPRService._anonymize_user_data(user)
            return

        # Delete related data
        Document.objects.filter(owner=user).delete()
        Activity.objects.filter(user=user).delete()
        ConsentRecord.objects.filter(user=user).delete()

        # Audit log BEFORE deletion
        AuditLogger.log(
            action='gdpr.data_deleted',
            resource_type='user',
            resource_id=user_id,
            details={
                'email': user_email,
                'reason': reason
            }
        )

        # Delete user
        user.delete()

    @staticmethod
    def _anonymize_user_data(user: User):
        """Anonymize user data while retaining for legal purposes."""
        # Generate anonymous identifier
        anonymous_id = f"anonymous_{uuid.uuid4().hex[:12]}"

        # Anonymize personal information
        user.email = f"{anonymous_id}@anonymized.local"
        user.name = "Anonymized User"
        user.phone_number = None
        user.metadata = {}
        user.anonymized = True
        user.anonymized_at = timezone.now()
        user.save()

        # Delete or anonymize related data
        Document.objects.filter(owner=user).update(owner=None)
        ConsentRecord.objects.filter(user=user).delete()

    @staticmethod
    def _can_delete_user_data(user: User) -> bool:
        """Check if user data can be deleted."""
        # Check for legal obligations to retain
        # e.g., accounting records must be kept for 7 years
        return True

    @staticmethod
    def _must_retain_for_legal_purposes(user: User) -> bool:
        """Check if data must be retained for legal purposes."""
        # Check for active legal holds, accounting requirements, etc.
        return False

    @staticmethod
    def process_access_request(user: User) -> dict:
        """Process data access request (Right to access - Article 15)."""
        data = {
            'personal_data': GDPRService.export_user_data(user),
            'processing_purposes': GDPRService._get_processing_purposes(user),
            'data_categories': GDPRService._get_data_categories(user),
            'recipients': GDPRService._get_data_recipients(user),
            'retention_period': GDPRService._get_retention_period(user),
            'rights': GDPRService._get_data_subject_rights(),
            'data_source': 'user_provided'
        }

        # Audit log
        AuditLogger.log(
            action='gdpr.access_request_processed',
            resource_type='user',
            resource_id=user.id
        )

        return data

    @staticmethod
    def _get_processing_purposes(user: User) -> List[str]:
        """Get purposes for which user data is processed."""
        consents = ConsentRecord.objects.filter(user=user, active=True)
        purposes = []
        for consent in consents:
            purposes.extend(consent.purposes)
        return list(set(purposes))

    @staticmethod
    def _get_data_categories(user: User) -> List[str]:
        """Get categories of personal data being processed."""
        return [
            'Identity data (name, email)',
            'Contact data (phone, address)',
            'Usage data (activity logs)',
            'Technical data (IP address, device info)'
        ]

    @staticmethod
    def _get_data_recipients(user: User) -> List[str]:
        """Get recipients of personal data."""
        return [
            'Internal teams (support, engineering)',
            'Service providers (hosting, analytics)',
            'Legal authorities (when required by law)'
        ]

    @staticmethod
    def _get_retention_period(user: User) -> dict:
        """Get data retention periods."""
        return {
            'account_data': '7 years after account closure',
            'activity_logs': '2 years',
            'consent_records': '7 years',
            'financial_records': '7 years (legal requirement)'
        }

    @staticmethod
    def _get_data_subject_rights() -> List[str]:
        """Get list of data subject rights."""
        return [
            'Right to access (Article 15)',
            'Right to rectification (Article 16)',
            'Right to erasure (Article 17)',
            'Right to restriction of processing (Article 18)',
            'Right to data portability (Article 20)',
            'Right to object (Article 21)',
            'Rights related to automated decision making (Article 22)'
        ]

# API endpoints for GDPR
@app.post('/api/v1/gdpr/consent')
@require_auth
def record_consent():
    """Record user consent."""
    user = get_current_user()
    data = request.json

    consent = GDPRService.record_consent(
        user,
        purposes=data['purposes'],
        legal_basis=data.get('legal_basis', 'consent')
    )

    return jsonify({
        'consent_id': consent.id,
        'recorded_at': consent.consent_given_at.isoformat()
    })

@app.get('/api/v1/gdpr/export')
@require_auth
def export_data():
    """Export user data."""
    user = get_current_user()
    data = GDPRService.export_user_data(user)

    # Generate download link
    export_file = generate_export_file(data)

    return jsonify({
        'download_url': export_file.url,
        'expires_at': (timezone.now() + timedelta(days=7)).isoformat()
    })

@app.delete('/api/v1/gdpr/account')
@require_auth
def delete_account():
    """Delete user account and data."""
    user = get_current_user()

    try:
        GDPRService.delete_user_data(user)
        return jsonify({'success': True})
    except ComplianceError as e:
        return jsonify({'error': str(e)}), 400
```

### Data Processing Records

```python
class DataProcessingRecord(models.Model):
    """Record of processing activities (Article 30)."""

    organization = models.ForeignKey(Organization, on_delete=models.CASCADE)
    name = models.CharField(max_length=255)
    purposes = models.JSONField()  # List of processing purposes
    data_categories = models.JSONField()  # Categories of personal data
    data_subjects = models.JSONField()  # Categories of data subjects
    recipients = models.JSONField()  # Recipients of personal data
    transfers = models.JSONField(null=True)  # International transfers
    retention_period = models.CharField(max_length=255)
    security_measures = models.JSONField()  # Technical and organizational measures
    dpo_contact = models.CharField(max_length=255)  # Data Protection Officer
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

# Example record
processing_record = DataProcessingRecord.objects.create(
    organization=org,
    name="User account management",
    purposes=[
        "Provide service to users",
        "Communicate with users",
        "Improve service quality"
    ],
    data_categories=[
        "Identity data (name, email)",
        "Contact data (phone)",
        "Usage data (login history)"
    ],
    data_subjects=[
        "Registered users",
        "Trial users"
    ],
    recipients=[
        "Internal teams (engineering, support)",
        "Service providers (email, hosting)"
    ],
    transfers=[
        {
            "country": "USA",
            "safeguard": "Standard Contractual Clauses",
            "service": "AWS Cloud Services"
        }
    ],
    retention_period="7 years after account closure",
    security_measures=[
        "Encryption at rest and in transit",
        "Access controls",
        "Audit logging",
        "Regular security assessments"
    ],
    dpo_contact="dpo@example.com"
)
```

## CCPA Compliance

### CCPA Requirements

```python
class CCPAService:
    """Implement CCPA compliance requirements."""

    @staticmethod
    def disclose_data_collection(user: User) -> dict:
        """Disclose data collection practices."""
        return {
            'categories_collected': [
                'Identifiers (name, email)',
                'Commercial information (purchase history)',
                'Internet activity (browsing history)',
                'Geolocation data'
            ],
            'purposes': [
                'Provide and improve services',
                'Personalize user experience',
                'Detect fraud and security incidents',
                'Debug and repair errors'
            ],
            'sources': [
                'Directly from users',
                'From user devices',
                'From third-party analytics'
            ],
            'third_parties': [
                'Service providers (hosting, analytics)',
                'Marketing partners'
            ],
            'business_purposes': [
                'Operating and improving services',
                'Detecting security incidents',
                'Maintaining service quality'
            ]
        }

    @staticmethod
    def process_opt_out_request(user: User):
        """Process opt-out of sale request."""
        # Mark user as opted out of sale
        user.ccpa_opted_out = True
        user.ccpa_opted_out_at = timezone.now()
        user.save()

        # Stop any data sharing for sale
        CCPAService._stop_data_sharing(user)

        # Audit log
        AuditLogger.log(
            action='ccpa.opted_out',
            resource_type='user',
            resource_id=user.id
        )

    @staticmethod
    def process_deletion_request(user: User):
        """Process deletion request under CCPA."""
        # Similar to GDPR but with different legal basis
        # Check exceptions (e.g., complete transaction, detect security incidents)
        if CCPAService._has_deletion_exception(user):
            raise ComplianceError("Deletion request cannot be fulfilled due to legal exception")

        # Delete data
        GDPRService.delete_user_data(user, reason='ccpa_request')

    @staticmethod
    def _has_deletion_exception(user: User) -> bool:
        """Check if deletion request has an exception."""
        # Check for:
        # - Complete pending transactions
        # - Detect security incidents
        # - Debug and repair
        # - Legal obligations
        return False

    @staticmethod
    def _stop_data_sharing(user: User):
        """Stop sharing user data with third parties."""
        # Update data sharing preferences
        DataSharingPreference.objects.filter(user=user).update(
            sharing_enabled=False,
            updated_at=timezone.now()
        )

# CCPA API endpoints
@app.get('/api/v1/ccpa/disclosure')
def get_disclosure():
    """Get CCPA disclosure."""
    return jsonify(CCPAService.disclose_data_collection(None))

@app.post('/api/v1/ccpa/do-not-sell')
@require_auth
def opt_out_of_sale():
    """Opt out of data sale."""
    user = get_current_user()
    CCPAService.process_opt_out_request(user)
    return jsonify({'success': True})

@app.delete('/api/v1/ccpa/delete')
@require_auth
def delete_data():
    """Delete user data under CCPA."""
    user = get_current_user()

    try:
        CCPAService.process_deletion_request(user)
        return jsonify({'success': True})
    except ComplianceError as e:
        return jsonify({'error': str(e)}), 400
```

## SOC 2 Compliance

### Trust Services Criteria

```typescript
interface SOC2Criteria {
  // Security
  security: {
    accessControls: boolean;
    logicalAccess: boolean;
    systemOperations: boolean;
    changeManagement: boolean;
    riskMitigation: boolean;
  };

  // Availability
  availability: {
    performanceMonitoring: boolean;
    incidentManagement: boolean;
    backupRecovery: boolean;
    systemMonitoring: boolean;
  };

  // Processing Integrity
  processingIntegrity: {
    dataValidation: boolean;
    errorHandling: boolean;
    qualityAssurance: boolean;
  };

  // Confidentiality
  confidentiality: {
    dataClassification: boolean;
    encryption: boolean;
    accessRestrictions: boolean;
    dataDisposal: boolean;
  };

  // Privacy
  privacy: {
    notice: boolean;
    choice: boolean;
    collection: boolean;
    use: boolean;
    disclosure: boolean;
    quality: boolean;
    monitoring: boolean;
  };
}
```

### SOC 2 Implementation

```python
class SOC2Compliance:
    """Implement SOC 2 controls."""

    @staticmethod
    def access_control_review():
        """Review user access controls (CC6.1)."""
        report = {
            'users_with_access': [],
            'privileged_users': [],
            'inactive_users': [],
            'violations': []
        }

        # Review all users
        users = User.objects.all()

        for user in users:
            user_info = {
                'id': user.id,
                'email': user.email,
                'role': user.role,
                'last_login': user.last_login,
                'status': user.status
            }

            report['users_with_access'].append(user_info)

            # Flag privileged users
            if user.role in ['admin', 'super_admin']:
                report['privileged_users'].append(user_info)

            # Flag inactive users
            if user.last_login:
                days_inactive = (timezone.now() - user.last_login).days
                if days_inactive > 90:
                    report['inactive_users'].append({
                        **user_info,
                        'days_inactive': days_inactive
                    })

        return report

    @staticmethod
    def change_management_log():
        """Log system changes (CC8.1)."""
        changes = ChangeLog.objects.filter(
            timestamp__gte=timezone.now() - timedelta(days=30)
        ).order_by('-timestamp')

        return [
            {
                'id': change.id,
                'type': change.change_type,
                'description': change.description,
                'implemented_by': change.user.email,
                'timestamp': change.timestamp.isoformat(),
                'tested': change.tested,
                'approved': change.approved,
                'approver': change.approver.email if change.approver else None
            }
            for change in changes
        ]

    @staticmethod
    def backup_verification():
        """Verify backup procedures (A1.2)."""
        backups = Backup.objects.filter(
            created_at__gte=timezone.now() - timedelta(days=7)
        )

        report = {
            'total_backups': backups.count(),
            'successful_backups': backups.filter(status='success').count(),
            'failed_backups': backups.filter(status='failed').count(),
            'average_backup_size': backups.aggregate(Avg('size'))['size__avg'],
            'last_restore_test': None
        }

        # Get last restore test
        last_test = BackupRestoreTest.objects.order_by('-tested_at').first()
        if last_test:
            report['last_restore_test'] = {
                'tested_at': last_test.tested_at.isoformat(),
                'success': last_test.success,
                'duration_seconds': last_test.duration_seconds
            }

        return report

    @staticmethod
    def incident_response_log():
        """Log security incidents (CC7.3)."""
        incidents = SecurityIncident.objects.filter(
            detected_at__gte=timezone.now() - timedelta(days=90)
        )

        return [
            {
                'id': incident.id,
                'severity': incident.severity,
                'type': incident.incident_type,
                'detected_at': incident.detected_at.isoformat(),
                'resolved_at': incident.resolved_at.isoformat() if incident.resolved_at else None,
                'resolution_time_hours': incident.get_resolution_time_hours(),
                'impact': incident.impact,
                'actions_taken': incident.actions_taken
            }
            for incident in incidents
        ]

    @staticmethod
    def encryption_compliance():
        """Verify encryption controls (CC6.7)."""
        return {
            'data_at_rest': {
                'database_encryption': True,
                'file_storage_encryption': True,
                'backup_encryption': True,
                'algorithm': 'AES-256-GCM'
            },
            'data_in_transit': {
                'tls_version': 'TLSv1.3',
                'certificate_valid': True,
                'certificate_expires': '2025-12-31',
                'hsts_enabled': True
            },
            'key_management': {
                'kms_enabled': True,
                'key_rotation_enabled': True,
                'last_key_rotation': '2024-01-15',
                'key_backup': True
            }
        }

    @staticmethod
    def monitoring_controls():
        """Verify monitoring controls (CC7.2)."""
        return {
            'security_monitoring': {
                'intrusion_detection': True,
                'vulnerability_scanning': True,
                'log_aggregation': True,
                'alerting': True
            },
            'availability_monitoring': {
                'uptime_monitoring': True,
                'performance_monitoring': True,
                'capacity_monitoring': True,
                'health_checks': True
            },
            'metrics': {
                'average_response_time_ms': 150,
                'error_rate_percent': 0.01,
                'uptime_percent': 99.99
            }
        }
```

## ISO 27001 Compliance

### Information Security Controls

```python
class ISO27001Compliance:
    """Implement ISO 27001 controls."""

    # Annex A.5: Information security policies
    @staticmethod
    def information_security_policy():
        """Define information security policy."""
        return {
            'version': '2.0',
            'effective_date': '2024-01-01',
            'review_frequency': 'annual',
            'owner': 'CISO',
            'policies': [
                'Access Control Policy',
                'Acceptable Use Policy',
                'Data Classification Policy',
                'Incident Response Policy',
                'Business Continuity Policy'
            ]
        }

    # Annex A.9: Access control
    @staticmethod
    def access_control_policy():
        """Implement access control policy."""
        return {
            'user_registration': {
                'approval_required': True,
                'manager_approval': True,
                'background_check': True
            },
            'privilege_management': {
                'least_privilege': True,
                'privileged_access_review_frequency': 'quarterly',
                'separation_of_duties': True
            },
            'user_access_review': {
                'review_frequency': 'quarterly',
                'access_removal_process': True,
                'periodic_recertification': True
            },
            'password_policy': {
                'min_length': 14,
                'complexity_required': True,
                'expiry_days': 90,
                'history_count': 5,
                'mfa_required': True
            }
        }

    # Annex A.12: Operations security
    @staticmethod
    def operations_security():
        """Operations security controls."""
        return {
            'change_management': {
                'change_approval_required': True,
                'testing_required': True,
                'rollback_plan_required': True,
                'documentation_required': True
            },
            'capacity_management': {
                'monitoring_enabled': True,
                'capacity_planning': True,
                'performance_tuning': True
            },
            'malware_protection': {
                'antivirus_enabled': True,
                'updates_automatic': True,
                'scanning_frequency': 'daily'
            },
            'backup_procedures': {
                'backup_frequency': 'daily',
                'retention_period_days': 90,
                'offsite_storage': True,
                'restore_testing_frequency': 'monthly'
            }
        }

    # Annex A.18: Compliance
    @staticmethod
    def compliance_review():
        """Review compliance status."""
        return {
            'last_audit_date': '2024-01-15',
            'next_audit_date': '2025-01-15',
            'certifications': [
                {
                    'name': 'ISO 27001',
                    'status': 'active',
                    'expires': '2025-06-30'
                },
                {
                    'name': 'SOC 2 Type II',
                    'status': 'active',
                    'expires': '2024-12-31'
                }
            ],
            'compliance_frameworks': [
                'GDPR',
                'CCPA',
                'HIPAA'
            ],
            'pending_actions': [
                {
                    'action': 'Update incident response plan',
                    'due_date': '2024-03-31',
                    'owner': 'Security Team'
                }
            ]
        }
```

## HIPAA Compliance

### HIPAA Requirements

```python
class HIPAACompliance:
    """Implement HIPAA compliance for health data."""

    # Administrative Safeguards
    @staticmethod
    def administrative_safeguards():
        """Implement administrative safeguards."""
        return {
            'security_management_process': {
                'risk_analysis': True,
                'risk_management': True,
                'sanction_policy': True,
                'information_system_activity_review': True
            },
            'assigned_security_responsibility': {
                'security_officer_assigned': True,
                'security_officer': 'security@example.com'
            },
            'workforce_security': {
                'authorization_procedures': True,
                'clearance_procedures': True,
                'termination_procedures': True
            },
            'training': {
                'security_training_required': True,
                'training_frequency': 'annual',
                'last_training_date': '2024-01-15'
            }
        }

    # Physical Safeguards
    @staticmethod
    def physical_safeguards():
        """Implement physical safeguards."""
        return {
            'facility_access_controls': {
                'facility_security_plan': True,
                'access_control_procedures': True,
                'visitor_control': True
            },
            'workstation_security': {
                'workstation_use_policy': True,
                'workstation_security_policy': True,
                'screen_lock_timeout_minutes': 5
            },
            'device_controls': {
                'device_inventory': True,
                'device_encryption': True,
                'device_disposal_procedures': True
            }
        }

    # Technical Safeguards
    @staticmethod
    def technical_safeguards():
        """Implement technical safeguards."""
        return {
            'access_control': {
                'unique_user_identification': True,
                'emergency_access_procedure': True,
                'automatic_logoff': True,
                'encryption_and_decryption': True
            },
            'audit_controls': {
                'audit_logging_enabled': True,
                'log_review_frequency': 'weekly',
                'log_retention_years': 6
            },
            'integrity_controls': {
                'data_validation': True,
                'error_detection': True,
                'checksums': True
            },
            'transmission_security': {
                'encryption_in_transit': True,
                'integrity_controls': True,
                'tls_version': 'TLSv1.3'
            }
        }

    @staticmethod
    def phi_access_log(user: User, phi_record_id: str, action: str):
        """Log access to Protected Health Information."""
        PHIAccessLog.objects.create(
            user=user,
            phi_record_id=phi_record_id,
            action=action,
            timestamp=timezone.now(),
            ip_address=get_client_ip(),
            workstation_id=get_workstation_id()
        )

        # Alert on suspicious access
        if HIPAACompliance._is_suspicious_access(user, phi_record_id):
            send_alert(
                'Suspicious PHI access detected',
                {
                    'user': user.email,
                    'record': phi_record_id,
                    'action': action
                }
            )

    @staticmethod
    def _is_suspicious_access(user: User, phi_record_id: str) -> bool:
        """Detect suspicious PHI access patterns."""
        # Check for excessive access
        recent_access = PHIAccessLog.objects.filter(
            user=user,
            timestamp__gte=timezone.now() - timedelta(hours=1)
        ).count()

        if recent_access > 50:  # More than 50 records in 1 hour
            return True

        # Check for access outside normal hours
        current_hour = timezone.now().hour
        if current_hour < 6 or current_hour > 22:
            return True

        return False

    @staticmethod
    def breach_notification(breach: dict):
        """Handle data breach notification requirements."""
        # Determine if breach affects 500+ individuals
        affected_count = breach['affected_individuals_count']

        notification = BreachNotification.objects.create(
            breach_date=breach['discovery_date'],
            affected_count=affected_count,
            breach_description=breach['description'],
            actions_taken=breach['actions_taken']
        )

        # Notify individuals (within 60 days)
        for individual in breach['affected_individuals']:
            send_breach_notification_email(individual)

        # Notify HHS if 500+ individuals affected
        if affected_count >= 500:
            notify_hhs_breach(notification)

        # Notify media if 500+ individuals in same state/jurisdiction
        if affected_count >= 500:
            notify_media_breach(notification)

        return notification
```

## PCI DSS Compliance

### PCI DSS Requirements

```python
class PCIDSSCompliance:
    """Implement PCI DSS compliance for payment data."""

    @staticmethod
    def cardholder_data_environment():
        """Define and segment cardholder data environment."""
        return {
            'scope': {
                'in_scope_systems': [
                    'Payment processing API',
                    'Transaction database',
                    'Payment gateway'
                ],
                'out_of_scope_systems': [
                    'Marketing website',
                    'Blog platform'
                ]
            },
            'network_segmentation': {
                'segmentation_enabled': True,
                'firewalls_configured': True,
                'vlan_isolation': True
            }
        }

    @staticmethod
    def encrypt_cardholder_data(card_data: dict) -> dict:
        """Encrypt cardholder data (Requirement 3)."""
        # Never store sensitive authentication data after authorization
        # Only store PAN if necessary

        # Tokenize card number
        token = PaymentTokenService.tokenize(card_data['card_number'])

        # Truncate and mask
        last_four = card_data['card_number'][-4:]
        masked = f"****-****-****-{last_four}"

        return {
            'token': token,
            'masked_pan': masked,
            'card_type': card_data['card_type']
            # Never store CVV, PIN, full track data
        }

    @staticmethod
    def access_control():
        """Implement access controls (Requirement 7)."""
        return {
            'principle': 'least_privilege',
            'role_based_access': True,
            'privileged_user_ids': True,
            'access_review_frequency': 'quarterly',
            'default_deny': True
        }

    @staticmethod
    def track_and_monitor():
        """Track and monitor access (Requirement 10)."""
        # Log all access to cardholder data
        return {
            'logging_enabled': True,
            'events_logged': [
                'All individual user access',
                'All privileged user actions',
                'All access to audit logs',
                'Invalid access attempts',
                'Changes to authentication mechanisms',
                'Creation/deletion of accounts',
                'Actions by high-privilege accounts'
            ],
            'log_retention_days': 90,
            'log_review_frequency': 'daily',
            'time_synchronization': True,
            'ntp_configured': True
        }

    @staticmethod
    def vulnerability_management():
        """Maintain vulnerability management program (Requirement 6)."""
        return {
            'secure_development': {
                'sdlc_includes_security': True,
                'code_review_required': True,
                'security_testing': True
            },
            'patch_management': {
                'critical_patches_within_days': 30,
                'patch_testing_required': True,
                'inventory_maintained': True
            },
            'web_application_security': {
                'web_application_firewall': True,
                'code_review_or_app_scan': True,
                'owasp_top_10_addressed': True
            }
        }

    @staticmethod
    def regular_testing():
        """Regularly test security systems (Requirement 11)."""
        return {
            'vulnerability_scanning': {
                'frequency': 'quarterly',
                'after_significant_changes': True,
                'approved_scanning_vendor': True
            },
            'penetration_testing': {
                'frequency': 'annual',
                'after_infrastructure_changes': True,
                'external_and_internal': True
            },
            'intrusion_detection': {
                'ids_ips_deployed': True,
                'traffic_monitored': True,
                'alerts_configured': True
            },
            'file_integrity_monitoring': {
                'fim_enabled': True,
                'critical_files_monitored': True,
                'alerts_on_changes': True
            }
        }
```

## Audit Trails

### Comprehensive Audit Logging

```python
class ComplianceAuditLog:
    """Comprehensive audit logging for compliance."""

    @staticmethod
    def log_event(
        event_type: str,
        user: User,
        resource_type: str,
        resource_id: str,
        action: str,
        result: str,
        details: dict = None
    ):
        """Log compliance-relevant event."""

        log_entry = AuditLog.objects.create(
            # Who
            user_id=user.id if user else None,
            user_email=user.email if user else None,
            user_role=user.role if user else None,

            # What
            event_type=event_type,
            resource_type=resource_type,
            resource_id=resource_id,
            action=action,

            # Result
            result=result,  # 'success' or 'failure'
            error_message=details.get('error') if details else None,

            # When
            timestamp=timezone.now(),

            # Where
            ip_address=get_client_ip(),
            user_agent=get_user_agent(),
            geolocation=get_geolocation(get_client_ip()),

            # Context
            session_id=get_session_id(),
            request_id=get_request_id(),

            # Additional details
            details=details or {}
        )

        # Forward to SIEM if configured
        if settings.SIEM_ENABLED:
            forward_to_siem(log_entry)

        return log_entry

    @staticmethod
    def query_audit_logs(filters: dict) -> list:
        """Query audit logs with compliance filters."""
        logs = AuditLog.objects.all()

        # Filter by user
        if 'user_id' in filters:
            logs = logs.filter(user_id=filters['user_id'])

        # Filter by date range
        if 'start_date' in filters:
            logs = logs.filter(timestamp__gte=filters['start_date'])
        if 'end_date' in filters:
            logs = logs.filter(timestamp__lte=filters['end_date'])

        # Filter by event type
        if 'event_type' in filters:
            logs = logs.filter(event_type=filters['event_type'])

        # Filter by resource
        if 'resource_type' in filters:
            logs = logs.filter(resource_type=filters['resource_type'])

        # Filter by result
        if 'result' in filters:
            logs = logs.filter(result=filters['result'])

        return logs.order_by('-timestamp')

    @staticmethod
    def generate_compliance_report(
        start_date: date,
        end_date: date,
        compliance_type: str
    ) -> dict:
        """Generate compliance audit report."""

        logs = AuditLog.objects.filter(
            timestamp__gte=start_date,
            timestamp__lte=end_date
        )

        report = {
            'period': {
                'start': start_date.isoformat(),
                'end': end_date.isoformat()
            },
            'compliance_type': compliance_type,
            'statistics': {
                'total_events': logs.count(),
                'successful_events': logs.filter(result='success').count(),
                'failed_events': logs.filter(result='failure').count(),
                'unique_users': logs.values('user_id').distinct().count()
            },
            'events_by_type': {},
            'security_events': [],
            'data_access_events': [],
            'administrative_events': []
        }

        # Aggregate by event type
        from django.db.models import Count
        events_by_type = logs.values('event_type').annotate(
            count=Count('id')
        ).order_by('-count')

        report['events_by_type'] = {
            item['event_type']: item['count']
            for item in events_by_type
        }

        # Security events
        security_events = logs.filter(
            event_type__in=[
                'authentication.failed',
                'authorization.denied',
                'mfa.failed',
                'suspicious_activity'
            ]
        )

        report['security_events'] = [
            {
                'timestamp': event.timestamp.isoformat(),
                'event_type': event.event_type,
                'user': event.user_email,
                'ip_address': event.ip_address,
                'details': event.details
            }
            for event in security_events[:100]  # Limit to 100
        ]

        # Data access events (GDPR/HIPAA)
        data_access_events = logs.filter(
            event_type__in=[
                'data.accessed',
                'data.exported',
                'data.deleted'
            ]
        )

        report['data_access_events'] = [
            {
                'timestamp': event.timestamp.isoformat(),
                'user': event.user_email,
                'resource_type': event.resource_type,
                'resource_id': event.resource_id,
                'action': event.action
            }
            for event in data_access_events[:100]
        ]

        return report
```

## Data Protection

### Data Classification

```python
class DataClassification:
    """Classify and protect data based on sensitivity."""

    CLASSIFICATION_LEVELS = {
        'public': {
            'level': 0,
            'encryption_required': False,
            'access_control': 'none',
            'retention_days': 365
        },
        'internal': {
            'level': 1,
            'encryption_required': True,
            'access_control': 'authenticated',
            'retention_days': 730
        },
        'confidential': {
            'level': 2,
            'encryption_required': True,
            'access_control': 'role_based',
            'retention_days': 2555,  # 7 years
            'audit_required': True
        },
        'restricted': {
            'level': 3,
            'encryption_required': True,
            'access_control': 'need_to_know',
            'retention_days': 2555,
            'audit_required': True,
            'mfa_required': True
        }
    }

    @staticmethod
    def classify_data(data_type: str) -> str:
        """Classify data based on type."""
        classification_map = {
            'email': 'internal',
            'name': 'internal',
            'ssn': 'restricted',
            'credit_card': 'restricted',
            'health_record': 'restricted',
            'financial_data': 'confidential',
            'public_profile': 'public'
        }

        return classification_map.get(data_type, 'confidential')

    @staticmethod
    def apply_protection(data: dict, classification: str) -> dict:
        """Apply protection based on classification."""
        requirements = DataClassification.CLASSIFICATION_LEVELS[classification]

        protected_data = data.copy()

        # Apply encryption if required
        if requirements['encryption_required']:
            for key, value in protected_data.items():
                if isinstance(value, str):
                    protected_data[key] = encrypt_value(value)

        # Add metadata
        protected_data['_classification'] = classification
        protected_data['_protected_at'] = timezone.now().isoformat()

        return protected_data

    @staticmethod
    def check_access_requirements(classification: str, user: User) -> bool:
        """Check if user meets access requirements."""
        requirements = DataClassification.CLASSIFICATION_LEVELS[classification]

        # Check MFA if required
        if requirements.get('mfa_required') and not user.mfa_enabled:
            return False

        # Check access control level
        access_control = requirements['access_control']

        if access_control == 'none':
            return True
        elif access_control == 'authenticated':
            return user.is_authenticated
        elif access_control == 'role_based':
            return user.role in ['admin', 'editor']
        elif access_control == 'need_to_know':
            # Implement need-to-know check
            return check_need_to_know(user)

        return False
```

## Compliance Monitoring

### Automated Compliance Monitoring

```python
class ComplianceMonitor:
    """Monitor compliance status."""

    @staticmethod
    def run_compliance_checks() -> dict:
        """Run automated compliance checks."""
        results = {
            'timestamp': timezone.now().isoformat(),
            'checks': []
        }

        # Check encryption
        results['checks'].append(
            ComplianceMonitor._check_encryption()
        )

        # Check access controls
        results['checks'].append(
            ComplianceMonitor._check_access_controls()
        )

        # Check audit logging
        results['checks'].append(
            ComplianceMonitor._check_audit_logging()
        )

        # Check data retention
        results['checks'].append(
            ComplianceMonitor._check_data_retention()
        )

        # Check backup procedures
        results['checks'].append(
            ComplianceMonitor._check_backups()
        )

        # Calculate overall compliance score
        total_checks = len(results['checks'])
        passed_checks = sum(1 for check in results['checks'] if check['status'] == 'pass')
        results['compliance_score'] = (passed_checks / total_checks) * 100

        return results

    @staticmethod
    def _check_encryption() -> dict:
        """Check encryption compliance."""
        issues = []

        # Check database encryption
        if not settings.DATABASE_ENCRYPTION_ENABLED:
            issues.append("Database encryption not enabled")

        # Check TLS configuration
        if settings.TLS_VERSION < 'TLSv1.2':
            issues.append("TLS version below minimum requirement")

        # Check key rotation
        last_rotation = get_last_key_rotation_date()
        if (timezone.now() - last_rotation).days > 90:
            issues.append("Encryption keys not rotated in 90 days")

        return {
            'check': 'encryption',
            'status': 'pass' if len(issues) == 0 else 'fail',
            'issues': issues
        }

    @staticmethod
    def _check_access_controls() -> dict:
        """Check access control compliance."""
        issues = []

        # Check for users without MFA
        users_without_mfa = User.objects.filter(
            role__in=['admin', 'super_admin'],
            mfa_enabled=False
        ).count()

        if users_without_mfa > 0:
            issues.append(f"{users_without_mfa} privileged users without MFA")

        # Check for inactive users
        threshold = timezone.now() - timedelta(days=90)
        inactive_users = User.objects.filter(
            last_login__lt=threshold,
            status='active'
        ).count()

        if inactive_users > 0:
            issues.append(f"{inactive_users} inactive users not disabled")

        return {
            'check': 'access_controls',
            'status': 'pass' if len(issues) == 0 else 'fail',
            'issues': issues
        }

    @staticmethod
    def _check_audit_logging() -> dict:
        """Check audit logging compliance."""
        issues = []

        # Check log retention
        oldest_log = AuditLog.objects.order_by('timestamp').first()
        if oldest_log:
            log_age_days = (timezone.now() - oldest_log.timestamp).days
            if log_age_days < 365:
                issues.append(f"Audit logs only retained for {log_age_days} days (minimum 365)")

        # Check log completeness
        recent_logs = AuditLog.objects.filter(
            timestamp__gte=timezone.now() - timedelta(hours=1)
        ).count()

        if recent_logs == 0:
            issues.append("No audit logs in past hour - possible logging failure")

        return {
            'check': 'audit_logging',
            'status': 'pass' if len(issues) == 0 else 'fail',
            'issues': issues
        }

    @staticmethod
    def schedule_compliance_checks():
        """Schedule regular compliance checks."""
        # Run daily
        from celery.schedules import crontab

        @celery_app.task
        def daily_compliance_check():
            results = ComplianceMonitor.run_compliance_checks()

            # Alert if compliance score below threshold
            if results['compliance_score'] < 95:
                send_alert(
                    'Compliance score below threshold',
                    {
                        'score': results['compliance_score'],
                        'issues': [
                            check['issues']
                            for check in results['checks']
                            if check['status'] == 'fail'
                        ]
                    }
                )

            # Store results
            ComplianceCheckResult.objects.create(
                timestamp=timezone.now(),
                compliance_score=results['compliance_score'],
                results=results
            )

        # Schedule
        celery_app.conf.beat_schedule = {
            'daily-compliance-check': {
                'task': 'daily_compliance_check',
                'schedule': crontab(hour=2, minute=0)  # Run at 2 AM daily
            }
        }
```

## Best Practices

### 1. Documentation

- Maintain up-to-date compliance documentation
- Document all policies and procedures
- Keep records of processing activities
- Document security controls
- Maintain audit trails

### 2. Regular Reviews

- Quarterly access reviews
- Annual policy reviews
- Regular compliance audits
- Penetration testing
- Vulnerability assessments

### 3. Training

- Security awareness training for all staff
- Specialized training for security team
- Compliance training for relevant roles
- Annual refresher training
- Document training completion

### 4. Incident Response

- Documented incident response plan
- Regular IR drills
- Breach notification procedures
- Post-incident reviews
- Continuous improvement

### 5. Data Protection

- Data classification scheme
- Encryption for sensitive data
- Data retention policies
- Secure data disposal
- Privacy by design

### 6. Monitoring

- Automated compliance monitoring
- Real-time alerting
- Regular compliance reporting
- Metrics and dashboards
- Continuous improvement

### 7. Third-Party Management

- Vendor risk assessments
- Data processing agreements
- Regular vendor audits
- Contract requirements
- Exit procedures

### 8. Change Management

- Documented change procedures
- Security impact assessment
- Testing requirements
- Approval workflows
- Rollback procedures
