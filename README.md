# AFM / POS Dealer Pipeline Dashboard

Leadership and sales pipeline tracker for After Market (AFM) and Point of Sale (POS) dealer integrations — from first contact through fully onboarded.

---

## Tabs

| Tab | Purpose |
|-----|---------|
| 📊 Dashboard | Leadership view — pipeline summary, conversion rates, rep performance, AFM vs POS split, overdue alerts |
| 🏢 Dealer Directory | One row per dealer — all fields, stage tracking, activity summary |
| 📋 Activity Log | One row per outreach event — feeds Last Activity back to Dealer Directory automatically |
| 📝 Change Log | Design decisions and open flags from the planning session |

---

## How to Use

### Adding a Dealer
1. Open **🏢 Dealer Directory**
2. Add a new row at the bottom
3. Fill in: Dealer Name, Brand, Sales Rep, Source, AFM/POS/Both, Dealer Contacted, Pipeline Stage
4. Set **Onboarding Complete** to `Not Started` initially

### Logging Activity
1. Open **📋 Activity Log**
2. Add a new row: Dealer Name (must match exactly), Date, Method, Rep, Notes
3. Optionally set a **Follow-Up Date** for the next outreach
4. The Dealer Directory will automatically show the most recent activity date and method

### Pipeline Stages (column K in Dealer Directory)
| Stage | Meaning |
|-------|---------|
| New / No Action Yet | Dealer identified, not yet contacted |
| Sent to Journey | Contacted and handed off to Journey team for meeting |
| Meeting Scheduled | Meeting on calendar or completed, active discussion |
| Onboarding Complete | See Onboarding Complete field for detail |

### Onboarding Complete (column Q)
| Value | Meaning |
|-------|---------|
| Not Started | No onboarding activity yet |
| AFM Complete | AFM campaigns set up and running |
| POS Complete | Full POS integration live |
| Fully Complete | Both AFM and POS complete |

### Next Action (column T)
Use to capture what happens after the last interaction:
- `Schedule Meeting`
- `2nd Meeting Needed`
- `Waiting on Dealer (Assets/Data)`
- `Waiting on Journey`
- `Ready to Onboard`
- `No Further Action`

---

## Open Flags (see 📝 Change Log for full details)

- **FLAG-01** — Pipeline stage ordering may need to be revised in v2
- **FLAG-02** — Follow-Up Date exists in two places (Dealer Directory + Activity Log); no tiebreaker defined yet
- **FLAG-03** — External rep data entry workflow (AIG/Salesforce, IWS/Zoho) not yet decided — needs outside input
- **FLAG-04** — Lead Count (Potential vs Actual) definition and prioritization logic needs deeper discussion

---

## Data Sources
- AIG reps use Salesforce
- IWS reps use Zoho
- Current intake: manual entry — see FLAG-03 for planned improvement

---

*For questions, contact the Journey team.*
