# sf30-talentbridge

# TalentBridge — PermiesIntelli 30-Day Salesforce Challenge

A 30-day hands-on Salesforce build log documenting configuration, data modeling, automation, and code for **TalentBridge**, a recruitment agency managing client companies, candidates, and job placements.

- **Challenge:** PermiesIntelli Salesforce 30-Day Challenge (`#PermiesIntelliSF30`)
- **Org Edition:** Salesforce Developer Edition
- **Time Zone:** `(GMT+05:30) India Standard Time (Asia/Kolkata)`

---

## Daily Build Log

| Day | Focus Area | What I Built & Configured | Key Learning / Takeaway |
| :--- | :--- | :--- | :--- |
| **Day 1** | Org Setup & Client Accounts | • Created a fresh Salesforce Developer Edition org.<br>• Set user locale and time zone to `Asia/Kolkata` (avoiding the `Asia/Colombo` duplicate)• Created TalentBridge's first two client Accounts (**Nimbus Software** and **Orbit Fintech**) with phone numbers and websites• Checked **Setup > Storage Usage** (5 MB Data Storage / 20 MB File Storage). | Developer Edition orgs have strict storage limits (5 MB data, 20 MB file). A recruitment agency must carefully manage high-volume candidate records, resumes, and activity logs to avoid hitting capacity limits. |
| **Day 2** | *Upcoming* | — | — |

---

## Bonus Challenge Notes

### Day 1: Storage Usage & Limits
- **Setup Path:** `Setup > Quick Find ("Storage Usage") > Data > Storage Usage`
- **Org Limits (Developer Edition):**
  - **Data Storage:** 5 MB
  - **File Storage:** 20 MB
- **Why a recruitment agency cares:** Recruitment agencies ingest thousands of candidate profiles, job applications, interview notes, and email logs (Data Storage), alongside PDF/DOCX resumes and cover letters (File Storage). Without archiving policies or external file storage strategies, an agency can rapidly exhaust org limits and block new candidate intake.

---

## Repository Structure (Upcoming)
- `README.md` — Daily progress log and architecture notes
- `/force-app` — Apex classes, triggers, and Lightning Web Components (Week 4+)
