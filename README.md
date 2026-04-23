# Tap Cover — WhatsApp Customer Journey Mockup (v2)

Interactive HTML prototype showing how the Tap Cover customer experience looks on WhatsApp, with a live view of what the architecture is doing under the hood.

**Internal demo artefact** — not for client delivery. The client-facing deliverable is the proposal PDF (`../docs/Tap_Cover_Proposal_CLIENT.pdf`).

## What this is

One self-contained HTML file: `tap_cover_whatsapp_mockup.html`. No build step, no network dependencies. Opens directly in any modern browser.

## How to demo it

Double-click the file, or drag it into a browser window.

**Layout:**
- **Left** — phone frame running the WhatsApp conversation. Tap the purple "DEMO →" bar to advance the flow.
- **Right** — "Behind the scenes" panel showing current step, identity state, latest architecture event, policy state, and terminal-style event log.

**Top bar:** five scenario pills + ↻ Restart button.

## The five scenarios

### PROSPECT (default)
Brand-new customer, not in THITO or new PAS. Full digital-first self-serve capture flow. Demonstrates navigation via Buy Policy → Funeral Cover → 1 (Tap Cover), Identity Resolver firing INSIDE the sub-flow (not session start) with 30-day TTL, Canonical Adapter parallel fan-out, full customer capture, generic regulatory disclosure, Ebacloud createPolicy, DPO payment, beneficiary capture with mandatory Omang + mobile (per §4.3).

### LEGACY
Existing Mosako Funeral Plan holder. Identity Resolver finds them in THITO only. Shorter path (name pre-fills from THITO). Ends with customer holding both Mosako (legacy) and Tap Cover (new PAS).

### TAPCOVER (three-way branch)
Existing Tap Cover holder re-enters onboarding. Three-way branch: view existing / upgrade tier / explore family cover (cross-sell to Lore). Prevents duplicate policy creation. Demonstrates tier upgrade via PATCH Ebacloud.

### BOTH (unified policy view)
Customer holds Mosako (THITO) and Tap Cover (new PAS). Demonstrates Policy Management Agent (extended) calling 6 endpoints via Canonical Adapter, unified policy list normalised from both middlewares, per-policy sub-menu adapted to product type, in-channel Tap Cover beneficiary update (contrast: legacy products route to callback).

### CLAIMS (beneficiary-initiated, most sensitive)
Policyholder is deceased. Beneficiary lodges claim via NEW Claims Agent → NEW Lodge Claim workflow. Demonstrates:
- Three-stage progressive authentication per §4.3 Design Option 2 (recommended):
  - Stage 1: Policy lookup
  - Stage 2: Beneficiary match (Omang + mobile)
  - Stage 3: OTP via SMS to registered beneficiary mobile
- Claim capture + document upload + banking details → Ebacloud lodgeClaim
- **Return-visit demo**: beneficiary returns 2 days later, claimant session cache (30-day TTL) recognises them, Track Claim uses NEW beneficiary-authenticated path (distinct from legacy policyholder-auth) to show status without re-authentication

## Colour-coded event log

- 🔵 intent — Master Classifier routing
- 🟢 identity — Identity Resolver + session state
- 🟠 PAS call — middleware/backend interactions
- 🔴 compliance — disclosure, age gate, auth
- 🟣 consolidation — cross-system merge via canonical adapter

## Caveats

Visual prototype for conceptual review. Not production copy, not production UI.

- WhatsApp button/list limits simplified for demo clarity
- Regulatory disclosure copy illustrative (regulator TBC — Open Decision #6)
- Cover tier pricing illustrative (Open Decision #4)
- DPO payment page is mock (real behaviour per Open Decision #12)
- OTP code in CLAIMS is fake (SMS gateway TBC per Open Decision #11, conditional on #9)
- All policy numbers, names, amounts = demo data

## Mockup ↔ Proposal alignment

| Proposal element | Reflected in mockup |
|---|---|
| §2.2 Canonical Adapter | Shown in system log steps across scenarios |
| §2.2 Claims Agent parent-child | CLAIMS intent routing |
| §2.2 Track Claim dual auth paths | CLAIMS return-visit scene |
| §2.3 Identity Resolver in sub-flows | Explicit in PROSPECT annotations |
| §2.3 30-day TTL | System log on classification |
| §4.3 Beneficiary auth Option 2 | Full CLAIMS demonstration |
| §4.3 Mandatory beneficiary Omang | PROSPECT beneficiary capture |
| §4.4 OTP via SMS | Explicit in CLAIMS Stage 3 |

## v1 → v2 change log

- Added TAPCOVER + CLAIMS scenarios (was: 3 scenarios, now 5)
- Identity Resolver now fires inside sub-flows with 30-day TTL (was: session-start, 12h)
- Removed NBFIRA references; uses generic regulatory language
- Removed "OTP templates"; explicit SMS gateway
- Added Canonical Adapter + Claims Agent annotations throughout
- Beneficiary Omang now required (was: optional-with-nudge)
- Updated all architecture annotations to match current 17-pg client proposal
- v1 preserved as `tap_cover_whatsapp_mockup_v1_BACKUP.html`
