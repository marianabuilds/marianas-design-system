# Rally Client Pipeline / CRM Framework

Paste this into **Google Sheets**, **Excel**, or a **Notion database**. One row = one company (or one opportunity if you track multiple deals per company).

---

## Columns (copy header row)

| A | B | C | D | E | F | G | H | I | J | K | L | M | N | O | P | Q | R |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Company | Website | Industry notes | Project type | Contact status | Deal stage notes | Key player 1 name | Key player 1 role | Key player 1 LinkedIn/email | Key player 2 name | Key player 2 role | Key player 2 LinkedIn/email | Last contact date | Next action | Next action date | Est. value (USD) | Source | Internal notes |

---

## Field definitions

### Contact status (single select)
Use exactly these values:

| Status | Meaning |
|--------|---------|
| `not contacted` | On list; no outreach yet |
| `contacted` | Email/DM/intro sent; awaiting reply |
| `Zoom booked` | Discovery call scheduled |
| `Zoom done` | Discovery completed |
| `proposal sent` | SOW / proposal out |
| `onboarded` | Agreement signed; onboarding started |
| `active` | Work in flight |
| `closed` | Won & completed, or lost / paused — note which in Deal stage notes |

### Project type (single select)
`redesign` | `zero-to-one` | `workflow redesign` | `design system` | `other`

### Industry notes
Short bias toward fintech/intratech is fine. Examples: *neobank, payments, lending, wealth, B2B SaaS for banks, compliance tooling, Toronto fintech, SF series A*.

### Deal stage notes
Free text: why now, budget signal, competitor, blockers, warm intro path.

### Next action
Concrete verb + channel. Bad: “follow up.” Good: “Send LinkedIn note re: BMO workflow case → book 20-min Zoom.”

---

## Notion property mapping (optional)

| Property | Type |
|----------|------|
| Company | Title |
| Website | URL |
| Industry notes | Text |
| Project type | Select |
| Contact status | Select (statuses above) |
| Deal stage notes | Text |
| Key players | Text (or relation to People DB) |
| Last contact date | Date |
| Next action | Text |
| Next action date | Date |
| Est. value | Number |
| Source | Select: warm intro / LinkedIn / conference / inbound / Toronto network / other |
| Internal notes | Text |

**Views that help:** Kanban by Contact status · Table sorted by Next action date · Filter `active` + `onboarded`.

---

## Example rows (fictional prospects)

### Row 1 — active outreach

| Field | Value |
|-------|-------|
| Company | **Ledgerline Payments** |
| Website | https://ledgerline.example |
| Industry notes | B2B payments for mid-market retailers; Series A; SF HQ; needs clearer merchant onboarding UX |
| Project type | `workflow redesign` |
| Contact status | `Zoom booked` |
| Deal stage notes | Intro via Toronto fintech meetup. VP Product wants to cut KYC drop-off. Budget conversation next call. |
| Key player 1 | Priya Shah · VP Product · linkedin.com/in/priya-shah-example / priya@ledgerline.example |
| Key player 2 | Marcus Chen · Head of Growth · marcus@ledgerline.example |
| Last contact date | 2026-08-01 |
| Next action | Prep KYC funnel teardown slides; join Zoom |
| Next action date | 2026-08-07 |
| Est. value | 28000 |
| Source | Toronto network |
| Internal notes | Lead with Intuit clarity + BMO zero-to-one story. Don’t pitch full DS yet. |

### Row 2 — proposal stage

| Field | Value |
|-------|-------|
| Company | **Northshore Wealth** |
| Website | https://northshorewealth.example |
| Industry notes | Digital wealth / robo-advisor; Toronto; compliance-heavy; redesigning advisor + client portals |
| Project type | `redesign` |
| Contact status | `proposal sent` |
| Deal stage notes | Liked discovery. Concerned about timeline before Q4 launch. Proposal: 8-week UI redesign + component foundation. |
| Key player 1 | Elena Rossi · CPO · elena@northshorewealth.example |
| Key player 2 | James Okonkwo · Design lead (internal) · james@northshorewealth.example |
| Last contact date | 2026-08-03 |
| Next action | Nudge Elena Wed if no reply; offer 15-min SOW walkthrough |
| Next action date | 2026-08-06 |
| Est. value | 45000 |
| Source | LinkedIn |
| Internal notes | They have a junior designer — position Rally as lead + system, not body shop. |

### Row 3 — not contacted (pipeline filler)

| Field | Value |
|-------|-------|
| Company | **Clearvault Compliance** |
| Website | https://clearvault.example |
| Industry notes | Intratech — AML/KYC tooling for credit unions; US + Canada |
| Project type | `zero-to-one` |
| Contact status | `not contacted` |
| Deal stage notes | New product surface for examiner dashboard rumored on job posts. |
| Key player 1 | Dana Whitfield · Founder/CEO · linkedin.com/in/dana-whitfield-example |
| Key player 2 | — |
| Last contact date | — |
| Next action | Personalized LinkedIn note referencing examiner UX pain |
| Next action date | 2026-08-08 |
| Est. value | 35000 |
| Source | LinkedIn |
| Internal notes | Warm with fintech + regulated UX language. |

---

## Weekly CRM ritual (15 min)

1. Update Last contact + Contact status for anyone touched.
2. Clear or reschedule overdue Next action dates.
3. Move `proposal sent` >7 days with no reply → explicit nudge or `closed` (lost).
4. Add 2–3 new `not contacted` rows from your network.
