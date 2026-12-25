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
| **Day 2** | Custom Object & Fields (`Job_Opening__c`) | • Created the `Job_Opening__c` custom object with `Job Title` (Text) as Record Name and launched a custom **Job Openings** tab.<br>• Enabled Reports, Activities, and Search.<br>• Added `Client__c` (Lookup to Account), `Status__c` (Picklist: `Open` [default], `On Hold`, `Closed`), and `Min_Experience__c` (`Number(2,1)`).<br>• Created 3 sample roles (Salesforce Developer, QA Engineer, Java Lead), built the **Open Jobs** filtered list view, and verified related lists on **Nimbus Software**. | A Lookup relationship automatically adds a **Job Openings** related list onto the parent **Account** record, giving recruiters a single view of every active and closed role per client. |
| **Day 3** | Junction Object & Roll-Up Summary (`Candidate__c`, `Application__c`) | • Created **Candidate** (`Candidate__c`) with `Email__c`, `Phone__c`, and `Total_Experience__c` (`Number(2,1)`).<br>• Built the **Application** (`Application__c`) junction object with `APP-{0000}` Auto Number, dual **Master-Detail** relationships to `Job_Opening__c` and `Candidate__c`, and `Stage__c` picklist (`Applied` default).<br>• Added an **Applicant Count** (`COUNT`) Roll-Up Summary field on **Job Opening**.<br>• Created Priya Sharma, Arjun Reddy, and Sneha Rao, submitted 3 applications, and verified **QA Engineer** shows `Applicant Count = 2`. | Modeling many-to-many relationships via a junction object with Master-Detail links enables declarative **Roll-Up Summary** fields on parent records, automatically aggregating child application counts without custom automation. |
| **Day 4** | Validation Rules & Cross-Object Formula | • Created `Experience_Not_Negative` validation rule on **Candidate** (`Total_Experience__c < 0`) with field-level error message.<br>• Created `Job_Must_Be_Open` validation rule on **Application** (`AND(ISNEW(), ISPICKVAL(Job_Opening__r.Status__c, "Closed"))`) and verified Sneha Rao's test application to **Java Lead** (Closed) was blocked.<br>• Added **Meets Experience** Checkbox Formula on **Application** (`Candidate__r.Total_Experience__c >= Job_Opening__r.Min_Experience__c`) and verified Priya (True), Arjun (True), and Sneha (False). | Clients describe messy data problems, not formulas. Pairing `ISNEW()` with cross-object `__r` references protects data integrity on creation without locking down updates to historical records. |
| **Day 5** | FLS & Permission Sets (`TB Hiring Manager`, `TB Recruiter`) | • Created the **Hiring Manager** test user (`Standard User` profile).<br>• Set **Application > Stage (`Stage__c`)** Field-Level Security to **Visible + Read-Only** for Standard User.<br>• Built **TB Hiring Manager** permission set (`Read` on Job Opening, Candidate, Application) and assigned it.<br>• Built **TB Recruiter** permission set (`Read/Create/Edit` on all 3 objects + `Edit` on `Stage__c`), tested as the user both before and after assignment, then removed `TB Recruiter`. | Testing directly as the user via **Login Access Policies** confirms how base **Profiles** and **FLS** pair with layered **Permission Sets**—giving targeted users extra access without cloning or modifying everyone else’s profile. Companies prefer Permission Sets over creating many Profiles because you can keep a few simple base Profiles and add extra access only to the users who need it, making permissions much easier to manage.|
| **Day 6** | Record-Triggered Flow (`Interview Reminder`) | • Built a **Record-Triggered Flow** on `Application__c` triggering only when `Stage__c` is updated to meet **Equals `Interview`** (`Actions and Related Records`).<br>• Added **Create Records** to create a High-priority `Task` (`Schedule interview`) linked to `{!$Record.Id}`, assigned to `{!$Record.Job_Opening__r.OwnerId}`, with due date `TODAY() + 2`.<br>• Verified on **Priya Sharma's** application (Task created once; re-saving did not duplicate) and debugged **Arjun Reddy's** application (`Applied`). | Tick "Allow Activities" when creating an object—without that one checkbox, the automated interview Task wouldn't have had anywhere to show up on the Application record. |
| **Day 7** | Bulk Apex Import & Partial Success (`Database.insert`) | • Enabled **Developer Console** via `Setup > Web Console`.<br>• Ran Execute Anonymous Apex to insert **Rahul Verma** (`2`), **Anita Das** (`4`), and **Kiran Kumar** (`-1`).<br>• Saw `insert people;` fail completely due to Day 4's `Experience_Not_Negative` rule.<br>• Updated to `Database.insert(people, false)` with `Database.SaveResult[]` to log bad rows, save valid candidates, and create Applications for **Salesforce Developer** (`Applicant Count = 3`).<br>• Manually added **Kiran Kumar** with the corrected `1` year of experience. | Standard Apex DML (`insert`) is **all-or-none**, whereas `Database.insert(list, false)` enables **partial success**—saving valid records while reporting failed rows via `SaveResult` so you can fix and re-enter bad data cleanly. |
| **Day 8** | Apex Lists, Sets & Maps (`CandidateDuplicates`) | • Created a duplicate **Candidate** (`Priya S`) using Priya Sharma's email in CAPITALS.<br>• Built the `CandidateDuplicates` Apex class with `byEmail()` (`Map<String, List<Candidate__c>>`) and `duplicateEmails()` (`Set<String>`), normalizing keys via `trim().toLowerCase()` and guarding blank values with `String.isBlank()`.<br>• Verified via Execute Anonymous Apex that Priya's email logged once, then deleted **Priya S** to prep for Day 10. | Grouping records by a shared key with a **Map** (`Map<Key, List<Record>>`) is far cleaner and faster than nested loops over a **List**, and returning a **Set** guarantees each duplicate key is listed only once. |
| **Day 9** | SOQL Queries, Subqueries & Aggregates | • Ran `Job_Opening__c` query for open roles with `Applicant_Count__c = 0` and two-hop `__r` query (`Job_Opening__r.Client__r.Name`) for `Interview` applications.<br>• Ran parent-to-child subquery using `Applications__r`.<br>• Ran `AggregateResult` (`GROUP BY Stage__c`, `COUNT(Id)`) in Execute Anonymous Apex.<br>• Tested bind variable `:minYears` (`Decimal minYears = 2;`) on `Candidate__c`. | Multi-level `__r` paths and child relationship subqueries reduce round trips, while `AggregateResult` belongs in Apex—and bind variables (`:var`) prevent SOQL injection compared to dynamic string concatenation. |
| **Day 10** | Apex DML: Upsert, Update, Delete & Undelete | • Marked `Candidate__c.Email__c` as an **External ID**.<br>• Ran `Database.upsert(sheet, Candidate__c.Email__c, false)` to update **Rahul Verma** (`2` → `2.5`) and create **Meena Iyer** (`5`).<br>• Bulk-updated `Applied` **QA Engineer** applications to `Screening` (one query, one loop, one `update` using fresh `Application__c(Id = app.Id, Stage__c = 'Screening')` instances to avoid relationship-field DML errors).<br>• Deleted **Meena Iyer**, verified in Recycle Bin, and restored her via `undelete` using `ALL ROWS`. | `upsert` lets you insert new records and update existing ones at the same time, provided each Email__c matches only one record. |
| **Day 11** | Governor Limits & Bulkification | • Bulk-loaded 301 records (`1` Job Opening, `150` Candidates, `150` Applications) in **3 DML statements**.<br>• Reproduced `System.LimitException: Too many SOQL queries: 101` from querying `Candidate__c` inside a `for` loop.<br>• Fixed with a single `Candidate__r.Total_Experience__c` relationship query (`Queries used: 1 of 100`).<br>• Bonus: Rewrote using `Set<Id>` + `Map<Id, Candidate__c>`. | Keep SOQL and DML outside loops—use `__r` relationship queries when reading parent fields, and `Set` + `Map` in triggers (`Trigger.new`) or when modifying parent records. |
| **Day 12** | Apex Triggers & Handler Pattern | • Created `ApplicationTriggerHandler` with bulk-safe `blockDuplicates()` (using `Set<Id>` + `Set<String>` composite key) and `closeFilledJobs()` (comparing `Stage__c` with `oldMap`).<br>• Created logicless `ApplicationTrigger` (`before insert, after update`) on `Application__c`.<br>• Verified **Arjun** duplicate on **QA Engineer** was blocked via `addError`, and **Priya** moving to `Hired` closed **Salesforce Developer**. | Keep triggers thin and delegate logic to a bulkified handler class; compare against `Trigger.oldMap` on updates to avoid unnecessary DML. |
---

## Bonus Challenge Notes

### Day 1: Storage Usage & Limits
- **Setup Path:** `Setup > Quick Find ("Storage Usage") > Data > Storage Usage`
- **Org Limits (Developer Edition):**
  - **Data Storage:** 5 MB
  - **File Storage:** 20 MB
- **Why a recruitment agency cares:** Recruitment agencies ingest thousands of candidate profiles, job applications, interview notes, and email logs (Data Storage), alongside PDF/DOCX resumes and cover letters (File Storage). Without archiving policies or external file storage strategies, an agency can rapidly exhaust org limits and block new candidate intake.

---

### Day 2: Field Label vs. API Name
- **Field Label:** The display text shown to end users on record pages, list views, and reports (can be renamed anytime for clarity).
- **API Name:** The unique programmatic identifier (e.g., `Min_Experience__c`) referenced by Apex, Flows, validation rules, and integrations—kept stable so UI wording changes do not break backend logic.
- 
### Day 3: Why Account Cannot Have a Roll-Up Summary of Job Openings
- **One-line reason:** Native Roll-Up Summary fields require a **Master-Detail** relationship, whereas `Job_Opening__c` is linked to `Account` via a **Lookup** relationship (`Client__c`).
- 
### Day 4: Why `Job_Must_Be_Open` Uses `ISNEW()`
- **Reason:** Without `ISNEW()`, the validation rule fires on both record creation and updates. Once a **Job Opening** is set to `Closed`, recruiters would be blocked from updating existing applications (e.g., changing `Stage__c` to `Hired` or `Rejected`).
### Day 5: Login Access Policies & Permission Sets vs. Profiles
- **Setup Path:** `Setup > Quick Find ("Login Access Policies") > Security > Login Access Policies` → Enable **Administrators Can Log in as Any User**.
- **Why Permission Sets > Many Profiles:** Companies keep a minimal set of base profiles and layer extra permissions via modular permission sets, avoiding profile sprawl and making access easier to grant, revoke, and audit.
### Day 6: Flow Debug on Arjun's Application (`Stage: Applied`)
- **Why no task was created:** The Flow's entry condition (`Stage__c Equals Interview`) evaluated to **False** for Arjun's record (`Applied`), so the Flow skipped execution and created zero records.
### Day 7: Incident Note — Bulk Candidate Import
- **What failed:** Bulk import failed on **Kiran Kumar** (`Total_Experience__c = -1`), which violated the Day 4 `Experience_Not_Negative` validation rule.
- **Why nothing was saved:** Standard `insert people;` executes in **all-or-none** mode, so one invalid row rolled back the entire batch.
- **What changed:** Switched to `Database.insert(people, false)` with `Database.SaveResult[]` error logging so **Rahul Verma** and **Anita Das** were saved and applied automatically (`2 applications created`), then added Kiran manually with `1` year of experience.
### Day 8: Normalization (`toLowerCase` / `trim`) & `Set` vs `List`
- **Why `toLowerCase()` and `trim()`:** They remove leading/trailing whitespace and standardize casing so `PRIYA@EXAMPLE.COM` and `priya@example.com` collapse into the same Map key.
- **Why return a `Set`:** A `Set` enforces uniqueness automatically, so each duplicate email appears once even if there are 3+ duplicate records.
### Day 9: SOQL Bind Variables vs. Dynamic Strings
- **Query:** `[SELECT Id, Name, Total_Experience__c FROM Candidate__c WHERE Total_Experience__c >= :minYears]` with `Decimal minYears = 2;`.
- **Why safer:** Bind variables keep values parameterized and type-checked instead of concatenating raw strings into SOQL, protecting against SOQL injection.
### Day 10: Duplicate External ID on `upsert`
- **Test:** Recreated **Priya S** with the same `Email__c` as **Priya Sharma** and ran an `upsert` matching on `Email__c`.
- **Error:** `System.DmlException: Duplicate external id specified` (`DUPLICATE_VALUE`).
- **Why:** An `upsert` requires the External ID value to match **at most one** record; when two records share the same email, Salesforce cannot tell which record to update. Deleted **Priya S** again afterward.
### Day 11: `Set<Id>` + `Map<Id, Candidate__c>` vs. Relationship Query
- **Pattern:** Collect `Candidate__c` Ids into a `Set<Id>`, run one SOQL query into a `Map<Id, Candidate__c>`, and look up each candidate via `candidateMap.get(a.Candidate__c)`.
- **When to use instead of `__r`:** When working with records already in memory (like `Trigger.new`, where `__r` fields are not populated), when you need to update the parent records directly, or when joining objects without a lookup/master-detail relationship.
### Day 12: Logicless Triggers & `Trigger.oldMap`
- **Handler pattern:** Separating trigger routing from handler logic makes code easier to maintain, reuse, and unit test.
- **`oldMap` check:** Comparing `a.Stage__c == 'Hired' && oldMap.get(a.Id).Stage__c != 'Hired'` ensures `Job_Opening__c` is updated only when an application newly moves to `Hired`.
