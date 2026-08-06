# Google Drive Folder Structure — Rally

Create a shared Drive folder per client. Link it from the Notion portal Home.

**Root name:** `Rally × [CLIENT] — [PROJECT SHORT NAME]`

---

## Folder tree

```
Rally × [CLIENT] — [PROJECT]
├── 00_Admin
│   ├── Agreement_SOW_signed/
│   ├── Invoices/
│   └── NDAs/                    (if any)
├── 01_Client_Provided
│   ├── Brand/
│   ├── Research/
│   ├── Product_exports/
│   └── Email_examples/          (if relevant)
├── 02_Working
│   ├── Workshops/
│   ├── Exports_WIP/             (PDFs, PNGs mid-project)
│   └── Misc/
├── 03_Meetings
│   └── [YYYY-MM-DD_MeetingName]/
├── 04_Delivery                 ← client-facing “finals”
│   ├── Discovery/
│   ├── Flows/
│   ├── UI/
│   ├── Design_system/
│   └── Handoff/
└── 05_Reports
    └── YYYY-MM_Monthly_Report/
```

**Figma** remains source of truth for design files; Drive holds exports, brand intake, signed PDFs, and delivery zips.

---

## Portal ↔ Drive relationship

| Put in **Notion portal** | Put in **Drive** |
|--------------------------|------------------|
| Plans, decisions, status | Signed contracts, invoices |
| Meeting notes (summary) | Recordings (optional), slide PDFs |
| Timeline, KPIs | Final PDF/PNG packages, brand assets |
| Links to Figma + Drive | Client-uploaded source files |

**Naming:** `YYYY-MM-DD_DeliverableName_v01.pdf`  
**Finals:** only current approved files in `04_Delivery`; older versions → `02_Working/Exports_WIP` or version suffix.

---

## Sharing

- Share root with client as **Viewer** or **Commenter** by default; **Editor** on `01_Client_Provided` if they upload.
- Keep `00_Admin` restricted if it contains counterparty legal docs you don’t want broadly editable — or share whole root and trust the sponsor.
- Add link on portal Home the same day as Welcome email.

## Template library (your Drive)

Keep a master: `_Rally Templates / Client Folder Skeleton` and duplicate for each new client (onboarding checklist Phase 1).
