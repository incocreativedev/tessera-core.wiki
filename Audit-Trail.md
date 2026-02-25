The audit module provides an immutable log of every token submission, aggregation, and compliance-relevant event. It's designed for regulatory compliance and forensic traceability.

---

## AuditLog

```python
from tessera import AuditLog, AuditEventType

log = AuditLog()

# Record a token submission
log.record_token_submission(token)

# Record a custom event
log.record(
    event_type=AuditEventType.ROUND_COMPLETED,
    details={"round_id": "round_042", "contributors": 5},
)

# Query the log
entries = log.entries()
```

---

## AuditEntry

Each entry in the log contains:

| Field | Description |
|-------|-------------|
| `event_type` | What happened (token submitted, round completed, etc.) |
| `timestamp` | When it happened (ISO 8601) |
| `details` | Event-specific metadata dict |

When a signed token is submitted, the entry automatically includes `signed`, `signature_valid`, and `public_key_hex` in the details.

---

## Event types

| AuditEventType | When recorded |
|----------------|---------------|
| `TOKEN_SUBMITTED` | A token is submitted to a round |
| `ROUND_COMPLETED` | A swarm round finishes aggregation |
| `POLICY_VIOLATION` | A token or round fails a policy check |

---

## AI Bill of Materials

Generate a machine-readable record of all models and data involved:

```python
from tessera import generate_ai_bom

bom = generate_ai_bom(audit_log)
# Returns a structured dict with model lineage, data provenance, and privacy budgets
```

---

## Compliance packaging

Export everything needed for regulatory review:

```python
from tessera import export_compliance_package

package = export_compliance_package(
    audit_log=log,
    output_dir="./compliance_export",
)
```

This creates a self-contained archive with the full audit trail, AI-BOM, privacy budget summaries, and signature verification results. Useful for GDPR, EU AI Act, or internal governance reviews.

---

## Retention

```python
from tessera import DEFAULT_RETENTION_DAYS

print(f"Default retention: {DEFAULT_RETENTION_DAYS} days")
```

---

## Next steps

- [[Token Signing]] — signature data in audit entries
- [[Differential Privacy]] — privacy budget tracking
- [[Policy & Acceptance]] — policy violations in the log
