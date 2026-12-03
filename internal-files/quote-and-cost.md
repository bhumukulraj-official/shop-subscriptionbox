# Cost — SubscriptionBox

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹29,500
- Total in paise for payment APIs: 2950000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹5,900 | 590000 |
| Implement the approved pilot workflow | ₹16,225 | 1622500 |
| Acceptance tests and defect corrections | ₹4,425 | 442500 |
| Deployment instructions and handover | ₹2,950 | 295000 |
| **Total** | **₹29,500** | **2950000** |

## Payment schedule
- Advance, on accepted quote: ₹14,750 (1475000 paise)
- Final, on the agreed review gate: ₹14,750 (1475000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Automated route optimization, driver app, production auto-debit, multiple cities. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| SB-01 plan frequency/pricing/delivery days/paid-period activation | Client service operator | Open — blocker | M1; blocks plans/subscriptions |
| SB-02 cutoff time/time zone/skip/credit/operator override | Client service operator | Open — blocker | M1; blocks skip/credit |
| SB-03 pause/resume/expiry/schedule regeneration/credit carry-forward | Client service operator | Open — blocker | M1; blocks schedule/credits |
| SB-04 delivery status/delivered marking/export fields/grouping/retention | Client service operator | Open — blocker | M2; blocks delivery export |
| SB-05 manual/UPI reference uniqueness/receipt/duplicate/refund | Client service operator + accountant | Open — blocker | M1; blocks payment/receipt |
| SB-06 locality/service-area limits/subscriber access/fixtures/acceptance signatory | Client owner | Open — blocker | M2/M3; blocks acceptance |
| SB-07 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
