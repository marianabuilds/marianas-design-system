# Client Portal Architecture — Rally (Notion-ready)

Duplicate this structure for every client. Share as a Notion page with **guest access** for sponsor + day-to-day contacts.

**Portal name:** `Rally × [CLIENT] — [PROJECT SHORT NAME]`

---

## How portal relates to Google Drive

| | **Notion portal** | **Google Drive** |
|--|-------------------|------------------|
| Role | Working home: plans, decisions, meeting notes, status | File vault: exports, PDFs, brand assets, final packages |
| Best for | Living docs, checklists, timelines, reports | Versioned binaries, zip handoffs, client uploads |
| Rule | Link to Drive folders from portal pages — don’t dump large files only in Notion | Put “final” and “client-provided” assets in Drive; link back |

See `05-fulfillment/drive-structure.md` for folder names.

---

## Top-level structure

```
Rally × [CLIENT]
├── 00 Home
├── 01 Discovery
├── 02 Workflows          ← product-design track (was “Automation” in ops metaphor)
├── 03 UI / Build out
├── 04 Design system      ← optional workstream
├── 05 Email marketing    ← optional; include if SOW covers lifecycle/CRM
├── 06 Meetings
├── 07 Timeline & deliverables
└── 08 Monthly reports
```

**Mapping note:** Ops-style workstreams (Discovery → Automation → Build out → Email) map to product design as **Discovery → Workflows → UI/Build → Design system**, with Email only when relevant.

---

## Page purposes

| Section | Purpose |
|---------|---------|
| **00 Home** | Welcome, links, who’s who, how to give feedback, SOW summary |
| **01 Discovery** | Research, insights, opportunity areas, open questions |
| **02 Workflows** | Current/future flows, service blueprints, prioritization |
| **03 UI / Build out** | Screens, prototypes, critique links (Figma) |
| **04 Design system** | Tokens, components, usage notes |
| **05 Email marketing** | Campaigns, ESP notes, calendar (if in scope) |
| **06 Meetings** | Log + notes for consultation through final |
| **07 Timeline & deliverables** | Dates, status, acceptance |
| **08 Monthly reports** | KPI traffic lights |

Seed copy for each page lives in `04-portal/pages/`.

---

## Permissions

- Client: **Can edit** comments / their checklist; or **Can view** + comment-only if you prefer tighter control.
- Hide internal pages (pricing, CRM notes) — keep those in a private Rally workspace, not the shared portal.

## Template checklist when spinning up a client

- [ ] Duplicate this architecture from `_Rally Client Template`
- [ ] Fill Home + Timeline from SOW
- [ ] Link Drive + Figma
- [ ] Invite guests
- [ ] Archive unused workstreams (e.g., hide Email if N/A)
