# PalletBishop API Reference — External Freight Forwarder Integration

**Version:** 2.3.1 (last updated June 18 2026, bleary-eyed at god knows what hour)
**Base URL:** `https://api.palletbishop.io/v2`
**Auth:** Bearer token in Authorization header. Don't forget it. We WILL reject you.

> NOTE: v1 is deprecated as of March 2026 but Torsten's team at NordFracht is still using it so we haven't killed it yet.
> See [migration guide](./v1_migration.md) — TODO: actually finish writing that doc

---

## Authentication

All requests require:

```
Authorization: Bearer <your_api_token>
Content-Type: application/json
```

Get your token from the dashboard under Settings → Integrations. If you lost it, rotate it there too. We can't retrieve it for you, it's hashed, yes we know that's annoying.

**Test credentials** (staging only — do NOT use in prod, Yusuf I am looking at you):

```
staging_token = "pb_stg_v2_f9Kx2mN8pQ4rT6wL0jB3cA7hE1dG5yR"
staging_base  = "https://staging.api.palletbishop.io/v2"
```

---

## Rate Limits

- 120 requests/minute per token
- 5000 requests/day
- Burst: up to 30 req/sec for ≤3 seconds, then we start dropping

If you hit limits you get `429`. Back off exponentially. Please. We had one forwarder DoS us at 3am, not doing that again. (#441)

---

## Shipments

### `POST /shipments`

Create a new shipment record. This kicks off document validation.

**Request body:**

```json
{
  "reference_id": "string (your internal ref, max 64 chars)",
  "origin_port": "string (UN/LOCODE)",
  "destination_port": "string (UN/LOCODE)",
  "commodity_code": "string (HS-6 minimum, HS-10 preferred)",
  "gross_weight_kg": "number",
  "container_count": "integer",
  "incoterm": "string (EXW | FOB | CIF | DAP | DDP — we validate this)",
  "declared_value_usd": "number",
  "notify_webhooks": "boolean (default true)"
}
```

**Response `201`:**

```json
{
  "shipment_id": "pb_shp_01HXYZ...",
  "status": "pending_documents",
  "created_at": "2026-06-18T23:14:02Z",
  "document_checklist": ["phytosanitary", "heat_treatment_cert", "packing_list", "commercial_invoice"]
}
```

---

### `GET /shipments/{shipment_id}`

Returns full shipment state including document status and any customs holds.

**Response fields of note:**

| field | what it actually means |
|---|---|
| `status` | see status enum below |
| `customs_hold_reason` | populated only when status is `customs_hold` — read this carefully |
| `ht_cert_verified` | boolean. This is the whole point of this product. |
| `estimated_clearance` | ISO8601 datetime, rough estimate, don't sue us |

**Shipment status enum:**

```
pending_documents
documents_received
under_validation
validation_failed
customs_submitted
customs_hold          ← where your nightmares live
cleared
delivered
archived
cancelled
```

---

### `PATCH /shipments/{shipment_id}`

Update mutable fields before customs submission. Once status hits `customs_submitted` most fields lock.

Fields you can still update after submission: `notify_webhooks`, `reference_id`. That's it. No, we can't change the HS code after submission. File a correction through your customs broker.

---

### `DELETE /shipments/{shipment_id}`

Soft delete. Sets status to `cancelled`. Only works if status is `pending_documents` or `validation_failed`. You cannot cancel a shipment mid-customs. Obviously.

---

## Documents

### `POST /shipments/{shipment_id}/documents`

Upload a document. Multipart form-data.

```
Content-Type: multipart/form-data

fields:
  document_type  string  (see type enum below)
  file           binary  (PDF only, max 20MB — larger than 20MB and you're doing something wrong)
  issuing_body   string  (optional but we strongly recommend it for certs)
  issue_date     string  (ISO8601 date)
  expiry_date    string  (ISO8601 date, required for phytosanitary certs)
```

**Document type enum:**

```
heat_treatment_cert       ← ISPM 15 compliant, this is non-negotiable
phytosanitary_cert
fumigation_cert
commercial_invoice
packing_list
bill_of_lading
certificate_of_origin
customs_entry_form
dg_declaration            (dangerous goods)
msds                      (material safety data sheet)
import_permit
export_license
other
```

**Response `200`:**

```json
{
  "document_id": "pb_doc_01HYAB...",
  "document_type": "heat_treatment_cert",
  "upload_status": "processing",
  "ocr_queued": true
}
```

OCR takes 15-90 seconds depending on load. Poll `GET /documents/{document_id}` or use webhooks (please use webhooks).

---

### `GET /documents/{document_id}`

```json
{
  "document_id": "pb_doc_01HYAB...",
  "document_type": "heat_treatment_cert",
  "validation_status": "valid | invalid | needs_review | processing",
  "validation_errors": [],
  "extracted_fields": {
    "treatment_method": "MB | HT",
    "temperature_celsius": 56,
    "duration_minutes": 30,
    "mark": "IPPC",
    "issuing_nppo": "string"
  },
  "flagged_for_review": false,
  "reviewed_by": null
}
```

If `validation_status` is `invalid`, check `validation_errors`. Each error has a `code` and `message`. The codes map to the customs error codes below. Cross-referenced with USDA APHIS, CFIA, and EU DG SANTE requirements as of Q1 2026. Will need updating when the new EU regs drop (Fatima is tracking this — CR-2291).

---

## Customs Error Codes

This is the section everyone actually wants. These are every error code we've seen customs throw, mapped to our internal validation so you can catch them before submission.

> Real talk: most of these we learned from shipments that actually got held. Every code below has a war story. Some of them are Marisol's war stories. Ask her some time.

### Document / Certificate Errors

| Code | Name | Description |
|---|---|---|
| `E1001` | `HT_CERT_MISSING` | No heat treatment certificate uploaded. This will get you held in basically every market. Upload one. |
| `E1002` | `HT_CERT_EXPIRED` | HT cert expiry date is past. Most authorities want cert issued within 30 days of loading. |
| `E1003` | `HT_CERT_TREATMENT_TEMP_LOW` | Temperature recorded on cert is below 56°C core temperature. ISPM 15 minimum. Non-negotiable. |
| `E1004` | `HT_CERT_DURATION_SHORT` | Treatment duration insufficient. Must be ≥30 min at 56°C. If you're seeing this, your treatment provider messed up. |
| `E1005` | `HT_CERT_NO_IPPC_MARK` | IPPC mark not detected on cert or associated packing material documentation. |
| `E1006` | `HT_CERT_TREATMENT_METHOD_INVALID` | Treatment method listed as something other than HT or MB. Yes, we've seen people submit certs that say "sun dried". |
| `E1007` | `HT_CERT_ISSUER_UNRECOGNIZED` | Issuing body not in our recognized NPPO list. Could be legit — flag for manual review via `PATCH /documents/{id}/flag`. |
| `E1008` | `HT_CERT_MARK_FORGED_SUSPECTED` | Our OCR flagged inconsistencies in the IPPC mark. Escalated to human review automatically. Don't freak out, it's often a scan artifact. |
| `E1009` | `PHYTO_CERT_MISSING` | Phytosanitary certificate required for this commodity/destination but not uploaded. |
| `E1010` | `PHYTO_CERT_EXPIRED` | Phytosanitary certs have short validity windows. Check destination country requirements. Australia is 21 days, fwiw. |
| `E1011` | `PHYTO_CERT_COMMODITY_MISMATCH` | Commodity on phyto cert doesn't match declared HS code. |
| `E1012` | `PHYTO_CERT_TREATMENT_NOT_ENDORSED` | Treatment not endorsed on phyto cert (some destinations require NPPO endorsement of HT). |
| `E1013` | `FUMIGATION_CERT_MB_REQUIRED` | Destination requires methyl bromide fumigation specifically (some countries, some commodities). MB is being phased out under Montreal Protocol but some markets still require it — 本当に面倒くさい |
| `E1014` | `COO_MISSING` | Certificate of origin required but not uploaded. |
| `E1015` | `COO_COUNTRY_MISMATCH` | Country on COO doesn't match origin_port country. |
| `E1016` | `INVOICE_VALUE_MISMATCH` | Commercial invoice declared value differs from `declared_value_usd` by more than 5%. Customs hates this. |
| `E1017` | `INVOICE_MISSING` | No commercial invoice. Somehow people still forget this. |
| `E1018` | `PACKING_LIST_MISSING` | No packing list. |
| `E1019` | `PACKING_LIST_CONTAINER_COUNT_MISMATCH` | Container count on packing list doesn't match shipment record. |
| `E1020` | `BL_NOT_UPLOADED` | Bill of lading not uploaded before customs submission attempt. |
| `E1021` | `BL_CONSIGNEE_MISMATCH` | Consignee on B/L doesn't match shipment record. Fix the B/L or update the shipment. |
| `E1022` | `IMPORT_PERMIT_REQUIRED` | Commodity/destination combination requires import permit but none uploaded. |
| `E1023` | `IMPORT_PERMIT_EXPIRED` | Import permit expiry predates estimated arrival. |
| `E1024` | `EXPORT_LICENSE_REQUIRED` | Origin country/commodity requires export license. |
| `E1025` | `DG_DECLARATION_MISSING` | Commodity is flagged as potentially dangerous goods, DG declaration required. |
| `E1026` | `MSDS_MISSING` | Material safety data sheet required for this commodity classification. |

### HS Code / Classification Errors

| Code | Name | Description |
|---|---|---|
| `E2001` | `HS_CODE_INVALID` | HS code doesn't exist in the HS 2022 nomenclature. |
| `E2002` | `HS_CODE_DESTINATION_PROHIBITED` | This HS code is prohibited in destination country. Full stop. |
| `E2003` | `HS_CODE_RESTRICTED` | Restricted commodity, additional permits required. |
| `E2004` | `HS_CODE_CITES_REQUIRED` | CITES documentation required (endangered species / controlled wood). |
| `E2005` | `HS_CODE_DUAL_USE` | Potential dual-use classification, export control review triggered. |
| `E2006` | `HS_CODE_PACKING_WOOD_REQUIRED` | This commodity HS code triggers mandatory ISPM 15 compliance regardless of packing type. |
| `E2007` | `HS_CODE_CHAPTER_97_ART` | Fine art declaration requirements apply. Different rules entirely. Marisol handles these manually. |

### Customs Valuation Errors

| Code | Name | Description |
|---|---|---|
| `E3001` | `VALUATION_UNDERREPORTED_SUSPECTED` | Declared value is significantly below market benchmarks for this HS code. Flagged for customs review. |
| `E3002` | `VALUATION_TRANSFER_PRICE_QUERY` | Related-party transaction detected, transfer pricing documentation may be required. |
| `E3003` | `DUTY_CALCULATION_ANTIDUMPING` | Anti-dumping duties apply. Current rates vary — check `GET /tariffs/{hs_code}?destination={locode}`. |
| `E3004` | `DUTY_SAFEGUARD_MEASURE` | Safeguard measure in effect for this origin/HS combination. Rates change. We try to keep `/tariffs` updated but we're not a tariff SaaS, use WCO TradeWeb for authoritative rates. |
| `E3005` | `GSP_CLAIM_COO_REQUIRED` | GSP preference claimed but COO not uploaded or doesn't meet GSP rules of origin. |

### Sanctions / Compliance Errors

| Code | Name | Description |
|---|---|---|
| `E4001` | `SANCTIONS_ORIGIN_MATCH` | Origin country under active trade sanctions (OFAC/EU/UN). We will not process this shipment. |
| `E4002` | `SANCTIONS_ENTITY_MATCH` | Consignee, shipper, or notify party matched against sanctions list. |
| `E4003` | `SANCTIONS_PARTIAL_MATCH` | Fuzzy match against a sanctioned entity name. Human review required. Expect delays. |
| `E4004` | `DUAL_USE_LICENSE_REQUIRED` | Dual-use export control license required and not provided. |
| `E4005` | `RESTRICTED_PARTY_MATCH` | Entity matched against restricted party list (distinct from sanctions — less severe but still a hold). |

### Destination-Specific Errors

These are the ones that will make you want to cry. Every country has its own thing.

| Code | Name | Description |
|---|---|---|
| `E5001` | `AUS_DAFF_BIOSECURITY_HOLD` | Australian biosecurity authority hold. Common with wood packing. Inspection required. Budget 3-10 days. |
| `E5002` | `AUS_TREATED_TIMBER_CERT_REQUIRED` | Australia requires treated timber certificate separate from standard ISPM15 HT cert for certain commodities. Yes, on top of the HT cert. Yes, really. |
| `E5003` | `NZ_MPI_HOLD` | New Zealand MPI biosecurity hold. Similar to AUS but different paperwork because of course. |
| `E5004` | `USA_APHIS_PPQ_HOLD` | USDA APHIS Plant Protection and Quarantine hold. See their 7CFR Part 319 for the commodity-specific requirements — wir haben keinen Überblick über alle Permutationen so check yourself |
| `E5005` | `USA_FDA_PRIOR_NOTICE` | FDA prior notice required for food/feed commodities into USA. Must be filed 2-8 hours before arrival depending on mode. |
| `E5006` | `USA_CBP_EXAM_SELECTED` | CBP selected for examination (CET or ISF-related). Not an error per se, just a delay. Nothing you can do. |
| `E5007` | `EU_PHYTO_POINT_OF_ENTRY` | High-risk plant/plant product — must enter through designated EU point of entry with inspection facilities. |
| `E5008` | `EU_EBPM_REQUIRED` | Electronic Biopesticide Product Movement form required. Brexit made this complicated for UK<>EU flows. |
| `E5009` | `CN_CIQ_REGISTRATION_REQUIRED` | Exporter/product not registered with Chinese CIQ. Common gotcha for food products. Registration takes weeks, not something we can fix in API. |
| `E5010` | `CN_LABEL_NONCOMPLIANT` | Chinese customs label requirements not met. GB standard label required in simplified Chinese. |
| `E5011` | `IN_FSSAI_REQUIRED` | FSSAI import clearance required for food products into India. |
| `E5012` | `IN_BIS_CERTIFICATION` | BIS certification required for certain electronics/goods into India. |
| `E5013` | `BR_ANVISA_REQUIRED` | Brazilian ANVISA approval required. Famously slow. Allow significant lead time. |
| `E5014` | `BR_SISCOMEX_ERROR` | SISCOMEX system error on the Brazilian side. Not your fault. Retry is usually the answer, if not escalate to your customs broker in BR. |
| `E5015` | `ZA_ITAC_PERMIT_REQUIRED` | South African ITAC import permit required for certain goods. |
| `E5016` | `KSA_SASO_COC_REQUIRED` | Saudi SASO Certificate of Conformity required. Get this well before shipment — it takes time. |
| `E5017` | `AE_CUSTOMS_DECLARATION_INCOMPLETE` | UAE customs declaration incomplete. Usually a missing field in the manifest. |
| `E5018` | `JP_QUARANTINE_PLANT` | Japan Plant Quarantine hold. Japan is strict about wood packing even with HT cert. Allow 1-5 working days. |
| `E5019` | `JP_QUARANTINE_ANIMAL` | Japan Animal Quarantine hold. |
| `E5020` | `CA_CFIA_HOLD` | Canadian CFIA hold. Similar to USDA APHIS. Check CFIA's Automated Import Reference System (AIRS) for requirements. |

---

## Webhooks

Register endpoints via `POST /webhooks`. We'll POST to your URL on every status change.

```json
{
  "url": "https://your-system.example.com/pb-webhook",
  "secret": "your_signing_secret",
  "events": ["shipment.status_changed", "document.validated", "customs.hold_raised", "customs.cleared"]
}
```

We sign every webhook payload with HMAC-SHA256 using your `secret`. Verify it. Please. JIRA-8827 exists because someone didn't and processed a spoofed clearance notification.

Webhook payload example:

```json
{
  "event": "customs.hold_raised",
  "shipment_id": "pb_shp_01HXYZ...",
  "timestamp": "2026-06-18T23:44:11Z",
  "data": {
    "hold_reason": "E1003",
    "hold_description": "HT cert temperature below 56°C threshold",
    "customs_authority": "DAFF",
    "estimated_resolution": null
  }
}
```

---

## Tariff Lookup (read-only)

### `GET /tariffs/{hs_code}`

Query params: `?origin=LOCODE&destination=LOCODE&incoterm=CIF`

Returns applicable duty rates, VAT/GST, and any special measures (antidumping, safeguards, quotas). 

**This is informational only.** We pull from a third-party tariff data provider and update weekly. Do not use for formal duty calculation. Customs broker for final numbers, always.

---

## Support / Errors

Generic API errors (not customs-specific):

| HTTP Status | Meaning |
|---|---|
| `400` | Bad request — check your JSON |
| `401` | Bad or missing token |
| `403` | Token valid but lacks permission for this resource |
| `404` | Resource not found |
| `409` | Conflict — usually trying to upload duplicate document type |
| `413` | File too large (>20MB) |
| `422` | Validation error — response body will tell you what field |
| `429` | Rate limited |
| `500` | Our fault. Sorry. Page us. |
| `503` | Maintenance window or we're having a moment |

For 5xx errors open a ticket at support@palletbishop.io or ping the #freight-api channel in the partner Slack.

Production API key reference (do NOT share this externally, moving to vault next sprint — TODO Dmitri):

```
pb_prod_internal_ref = "pb_live_9mX4kQ2pR7tN1wJ8vA5cB3hL6yE0dF"
```

---

*Last meaningful update: June 2026. If you're reading this and something's wrong, file an issue or email the API team. We wrote this at 2am and there are probably mistakes in the Australia section.*