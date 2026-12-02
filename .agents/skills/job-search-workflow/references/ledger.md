# Suggested private ledger

One row per normalized employer + requisition ID, falling back to its canonical official URL. Use `state/` or another ignored, private destination. Do not commit the actual ledger.

| Field | Meaning |
|---|---|
| `role_key`, `canonical_url` | Stable identity and source |
| `role_type`, `eligible_locations` | Officially listed role type and locations |
| `last_verified_at`, `listing_status` | When checked; open, closed, or unverified |
| `application_status` | Not started, drafted, blocked, submitted, interview, or rejected |
| `outreach_status` | Not contacted, drafted, sent, or replied |
| `evidence_ref` | Private receipt or ATS reference, if authorized |
| `last_reported_change` | Last significant change already delivered |

Do not treat today's unsuccessful lookup as evidence that a verified older posting is closed. Preserve the latest confirmed state separately from any current access failure. Keep notifications idempotent by role key and confirmed status change.
