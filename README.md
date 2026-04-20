# Tap Cover — WhatsApp Customer Journey Mockup

Interactive prototype showing how the Tap Cover customer experience will look on WhatsApp, with a live view of what the orchestration layer is doing behind the scenes.

**Prepared by FCB.ai for Botswana Life · April 2026**

---

## 🔗 Live demo

Once GitHub Pages is enabled on this repo, the mockup is viewable at:
`https://<your-username>.github.io/<repo-name>/`

Alternatively, download `index.html` and open it locally in any browser — the file is fully self-contained (no network dependencies).

## What you're looking at

**Left side — phone frame:** WhatsApp-accurate UI running the customer conversation. Customers type text or numbers to navigate (matching the production service-template reality — no interactive buttons, no list messages).

**Right side — "Behind the scenes" panel:** current step, identity state (PROSPECT / LEGACY / TAPCOVER / BOTH), latest architecture event, policy state as it progresses, and a terminal-style event log colour-coded by event type (intent · identity · PAS call · compliance · consolidation).

**Top bar:** switch between three scenarios and restart the active one.

## The three scenarios

| Scenario | What it shows |
|----------|---------------|
| **PROSPECT** | Brand-new customer — not in THITO, not in the new PAS. Full capture flow: age gate → name → Omang → DOB → phone verify → NBFIRA Key Facts → tier selection → createPolicy → DPO payment → activation → beneficiary capture |
| **LEGACY** | Existing Mosako Funeral Plan holder — found in THITO only. Reduced capture: name pre-fills from THITO, only DOB and age gate needed. At the end, identity state flips to BOTH |
| **BOTH** | Cross-system customer with a Mosako policy (THITO) AND a Tap Cover policy (new PAS). Demonstrates the unified "View My Policies" consolidation and the in-channel Tap Cover beneficiary update |

## Copy provenance

- **Canonical copy (verbatim from the existing Master Classifier and Policy Management Agent):** main greeting, AI disclaimer, phone-verify step, Omang/Passport prompt, age gate, full-name prompt, policy list template, payment-link message, payment confirmation
- **New Tap Cover copy (illustrative, pending Product + Compliance sign-off):** NBFIRA Key Facts Statement, tier pricing, activation messaging, beneficiary capture prompts

Each new-copy bubble is flagged in the event log.

## Important caveats

This is a **visual prototype** for conceptual review, not final UX.

- WhatsApp quick-reply buttons do **not** exist in the current production solution — it uses plain text service templates. The purple "DEMO →" suggestion strip above the WhatsApp input is a **demo convenience only** to let you advance the flow with one click.
- NBFIRA disclosure wording requires Compliance sign-off before build.
- The DPO-hosted payment page shown is a mock. The real DPO page is at `secure.3gdirectpay.com/payv2.php?ID={token}` and its appearance depends on BL's DPO account configuration (which methods are enabled — see Open Question #23 in the proposal).
- All policy numbers, names, amounts, and timestamps are demo data.

## Contact

- **FCB.ai** — Kylie Denysschen — kylie@fcb.ai
- **Botswana Life** — Sebele M. Tlhabiwe — stlhabiwe@blil.co.bw
