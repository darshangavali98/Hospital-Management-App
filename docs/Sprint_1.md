---
title: "Sprint 1 — Foundation, App Setup & Patient Module"
sprint: 1
sdd_version: "5.2"
sdd_sections: "§4, §5, §6, §7.1, §9.1 (Patient rules), §14.1 (Clinic_Configuration CMT), §18"
status: "Ready for execution"
---

# Sprint 1 — Foundation, App Setup & Patient Module

## Sprint Goal

Set up the entire development environment (Salesforce Dev Org, SFDX CLI, Git, VS Code), create the HMS Lightning App with a placeholder Home tab and Patients tab, build the `Patient__c` custom object with all three Record Types (General, Pediatric, Maternity), wire up validation rules, create the first Permission Set, seed the first Custom Metadata Type record, and deliver two working LWC components (`patientCard` and `patientSearchBar`). By the end of this sprint, the doctor can open the app, register a patient, and search for them by phone number.

## SDD Sections Implemented

| SDD Section | What it covers |
|---|---|
| §4 | Day 0 Salesforce Setup — org-level config (currency INR, locale, timezone) |
| §5 (Sprint 1 parts) | Lightning App creation — Home + Patients tabs only |
| §6 | Data Model — Account-as-Family design decision |
| §7.1 | Patient__c full field specification |
| §9.1 (Patient rules) | Validation rules: DOB_Not_Future, DOB_Not_Too_Old, Pediatric_Guardian_Required, Maternity_LMP_Required |
| §9.2 (Patient formulas) | Formula fields: Age__c, EDD__c |
| §14.1 | Clinic_Configuration__mdt — the "Default" record |
| §18 | Naming conventions, Git conventions, SFDX folder structure |

## Prerequisites

Before starting any task in this sprint:
- Darshan has a Salesforce Developer Edition org (free sign-up at https://developer.salesforce.com/signup)
- VS Code is installed
- Internet access for SFDX CLI download

---

## Feature 1: Day 0 — Org Configuration & Dev Environment

> **SDD Reference:** §4 (entire section), §18.4 (SFDX structure)
> **Concepts to teach:** Salesforce org settings, SFDX CLI, Git basics, VS Code Salesforce Extension Pack
> **Estimated time:** 2–3 hours

### 1.1 Org-Level Settings

Navigate: Setup → Company Information → Edit

| Setting | Set To |
|---|---|
| Default Locale | English (India) |
| Default Language | English |
| Default Time Zone | (GMT+05:30) India Standard Time (Asia/Kolkata) |
| Currency Locale | Indian Rupee – INR |
| First Day of Week | Monday |

**⚠️ CRITICAL:** Currency Locale MUST be set to INR **before** creating any Currency-type field. If a field is created under USD and currency is later changed, existing data does not auto-convert.

### 1.2 User-Level Settings

Navigate: Setup → Users → click your user → Edit

| Setting | Set To |
|---|---|
| Locale | English (India) |
| Language | English |
| Time Zone | (GMT+05:30) India Standard Time (Asia/Kolkata) |

Do this for **both** users if wife's user already exists.

### 1.3 Enable Required Features

| Feature | Path |
|---|---|
| My Domain | Setup → My Domain → check it's deployed (should be by default on new orgs) |
| Field History Tracking | Will be enabled per-object when creating Patient__c |

### 1.4 Install SFDX CLI

```bash
# Windows — download installer from:
# https://developer.salesforce.com/tools/salesforcecli

# After install, verify:
sf --version
# Should print something like: @salesforce/cli/2.x.x

# Authorize Dev Org:
sf org login web -a hms-dev
# Browser opens → login → grant access → CLI confirms authorization
```

### 1.5 Git & GitHub Setup

```bash
# Verify Git:
git --version

# Create GitHub repo (do this on github.com first — name: hms-salesforce, private):

# Clone locally:
git clone https://github.com/<your-username>/hms-salesforce.git
cd hms-salesforce
```

### 1.6 Initialize SFDX Project

```bash
# Inside the cloned repo:
sf project generate --name hms-salesforce --template standard --output-dir .

# This creates the folder structure per SDD §18.4:
# force-app/main/default/classes/
# force-app/main/default/lwc/
# force-app/main/default/objects/
# etc.
```

Create additional folders manually:
```bash
mkdir -p scripts/apex
mkdir -p docs
mkdir -p config
```

Copy the SDD into `docs/`:
```
docs/HMS_Solution_Design_Document_v5.2.md
```

### 1.7 VS Code Extensions

Install **Salesforce Extension Pack** from VS Code Marketplace. This gives you:
- Apex Language Server (syntax highlighting, autocomplete)
- LWC intellisense
- SFDX command palette integration
- Org Browser

### 1.8 Create Branch

```bash
git checkout -b sprint-1-patient-foundation
```

### 1.9 Day 0 Verification Checklist

Before moving to Feature 2, confirm ALL of the following:

- [ ] Org currency reads "Indian Rupee (INR)" in Setup → Company Information
- [ ] Time zone reads "(GMT+05:30) Asia/Kolkata"
- [ ] My Domain is deployed
- [ ] User profile shows English (India) locale
- [ ] `sf --version` works in terminal
- [ ] `sf org login web -a hms-dev` succeeded
- [ ] `git --version` works
- [ ] GitHub repo `hms-salesforce` created (private)
- [ ] SFDX project initialized in repo
- [ ] VS Code Salesforce Extension Pack installed
- [ ] On branch `sprint-1-patient-foundation`

**🛑 STOP. Do not proceed to Feature 2 until every checkbox above is checked.**

---

## Feature 2: Lightning App — HMS Hospital Management

> **SDD Reference:** §5.1, §5.3, §5.8
> **Concepts to teach:** Lightning App vs Classic App, App Manager, Navigation items, Permission Set assignment
> **Estimated time:** 30 minutes

### 2.1 Create the App

Navigate: Setup → App Manager → **New Lightning App**

| Field | Value |
|---|---|
| App Name | `HMS — Hospital Management` |
| API Name | `HMS_Hospital_Management` (auto-generated) |
| Description | Solo OPD clinic management — patients, appointments, prescriptions, billing |
| Image | (Skip for now — or upload a simple medical icon) |
| Primary Colour (Hex) | `#1976D2` |

### 2.2 Choose Navigation Style

Select: **Standard Navigation**

### 2.3 Add Tabs (Sprint 1 — ONLY these two)

| Tab | Source |
|---|---|
| Home | Standard Home tab |
| Patients | Will add AFTER creating Patient__c object in Feature 4 |

> **Important:** You can only add the Patients tab to the app AFTER the Patient__c object and its tab exist. Come back to this step after Feature 4 is complete. For now, just add "Home" and save the app. We'll add Patients tab later in this sprint.

### 2.4 Assign to Profiles/Permission Sets

For now, select "System Administrator" profile. We'll properly assign via Permission Set Group in Feature 7.

### 2.5 Verify

- [ ] Click the App Launcher (9-dot grid) → search "HMS" → app appears
- [ ] Clicking it shows the Home tab with standard Salesforce home content

---

## Feature 3: Custom Metadata Type — Clinic_Configuration__mdt

> **SDD Reference:** §14.1
> **Concepts to teach:** Custom Metadata Types vs Custom Settings, why config lives in metadata not code, deployability
> **Estimated time:** 45 minutes

### 3.1 Why Custom Metadata?

Key concept for the developer: **Custom Metadata Types are deployable configuration.** Unlike Custom Settings (which are data), CMT records travel with your metadata deployment via SFDX. This means when you deploy this app to another doctor's org, the configuration goes with it.

### 3.2 Create the CMT

Navigate: Setup → Custom Metadata Types → **New Custom Metadata Type**

| Field | Value |
|---|---|
| Label | Clinic Configuration |
| Plural Label | Clinic Configurations |
| Object Name | `Clinic_Configuration` (auto → `Clinic_Configuration__mdt`) |
| Description | Org-level clinic settings (working hours, slot duration, thresholds) |

### 3.3 Add Fields to Clinic_Configuration__mdt

| Field Label | API Name | Type | Details |
|---|---|---|---|
| Morning Start | `Morning_Start__c` | Text(5) | Default "10:00" |
| Morning End | `Morning_End__c` | Text(5) | Default "13:00" |
| Evening Start | `Evening_Start__c` | Text(5) | Default "18:00" |
| Evening End | `Evening_End__c` | Text(5) | Default "21:00" |
| Working Days | `Working_Days__c` | Text(50) | Default "Mon,Tue,Wed,Thu,Fri,Sat" |
| Slot Duration Minutes | `Slot_Duration_Minutes__c` | Number(3,0) | Default 15 |
| Late Threshold Minutes | `Late_Threshold_Minutes__c` | Number(3,0) | Default 10 |
| Default Consultation Fee | `Default_Consultation_Fee__c` | Number(8,2) | Default 200 |
| Online Booking Enabled | `Online_Booking_Enabled__c` | Checkbox | Default false (Phase 1) |
| SMS Enabled | `SMS_Enabled__c` | Checkbox | Default false (Phase 1) |

> **Note on Time fields:** We use Text(5) for time values like "10:00" instead of Time type because CMT Time fields have limited UI support. Text works cleanly with `DateTimeUtility` parsing in Sprint 2.

### 3.4 Create the "Default" Record

Navigate: Setup → Custom Metadata Types → Clinic Configuration → **Manage Records** → **New**

| Field | Value |
|---|---|
| Label | Default |
| Clinic Configuration Name | `Default` |
| Morning Start | 10:00 |
| Morning End | 13:00 |
| Evening Start | 18:00 |
| Evening End | 21:00 |
| Working Days | Mon,Tue,Wed,Thu,Fri,Sat |
| Slot Duration Minutes | 15 |
| Late Threshold Minutes | 10 |
| Default Consultation Fee | 200 |
| Online Booking Enabled | ☐ (unchecked) |
| SMS Enabled | ☐ (unchecked) |

### 3.5 Pull to Local Project

```bash
sf project retrieve start -m "CustomMetadata:Clinic_Configuration.Default" -o hms-dev
```

This creates files under `force-app/main/default/customMetadata/`.

### 3.6 Git Commit

```bash
git add .
git commit -m "feat(config): add Clinic_Configuration__mdt with Default record"
```

### 3.7 Verify

- [ ] Setup → Custom Metadata Types → Clinic Configuration → "Default" record exists with correct values
- [ ] File exists at `force-app/main/default/customMetadata/Clinic_Configuration.Default.md-meta.xml`

---

## Feature 4: Patient__c Custom Object

> **SDD Reference:** §7.1 (complete field spec), §6 (Account-as-Family), §9.2 (formula fields)
> **Concepts to teach:** Custom Objects, field types (Text, Number, Date, Picklist, Formula, Long Text Area, Phone, Checkbox, Auto-Number), Lookup relationships, Record Types, Page Layouts, Field History Tracking, OWD
> **Estimated time:** 4–5 hours (largest feature in this sprint)

### 4.1 Account-as-Family Understanding

Before building Patient__c, understand the data model (SDD §6):

```
Account: "Joshi Family"
├── Contact: Sudhir Joshi (father)    → Patient__c (RT: General)
├── Contact: Aboli Joshi (mother)     → Patient__c (RT: General)
├── Contact: Pranav Joshi (8yr son)   → Patient__c (RT: Pediatric)
└── Contact: Anita Joshi (5yr dtr)    → Patient__c (RT: Pediatric)
```

For solo patients:
```
Account: "Rahul Patil"
└── Contact: Rahul Patil → Patient__c (RT: General)
```

**Key rule:** Every Patient__c links to a Contact via `Contact__c` lookup. Every Contact sits under an Account. PII (name, phone, address) lives on Contact. Medical data lives on Patient__c.

### 4.2 Create the Object

Navigate: Setup → Object Manager → **Create** → Custom Object

| Field | Value |
|---|---|
| Label | Patient |
| Plural Label | Patients |
| Object Name | `Patient` (auto → `Patient__c`) |
| Record Name | Patient Number |
| Data Type | **Auto Number** |
| Display Format | `P-{00000}` |
| Starting Number | 1 |
| Allow Reports | ✅ |
| Allow Activities | ✅ |
| Track Field History | ✅ |
| Allow Search | ✅ |
| Deployment Status | Deployed |
| Allow Sharing | ✅ |
| Allow Bulk API Access | ✅ |
| Allow Streaming API Access | ✅ |

**OWD:** After object creation → Setup → Sharing Settings → set Patient__c Internal Access to **Private**

### 4.3 Create Fields (in this exact order)

> **Why order matters:** Formula fields that reference other fields must be created AFTER those referenced fields exist.

**Phase A — Core fields (create first):**

| # | Label | API Name | Type | Details |
|---|---|---|---|---|
| 1 | Contact | `Contact__c` | Lookup(Contact) | Required ☑. Child Relationship Name: `Patients`. Don't cascade delete. |
| 2 | Date of Birth | `Date_of_Birth__c` | Date | Required ☑ |
| 3 | Gender | `Gender__c` | Picklist | Values: Male, Female, Other. Required ☑ |
| 4 | Blood Group | `Blood_Group__c` | Picklist | Values: A+, A-, B+, B-, AB+, AB-, O+, O-, Unknown |
| 5 | Allergies | `Allergies__c` | Long Text Area(2000) | Enable Field History Tracking ☑ |
| 6 | Known Case Of | `Known_Case_Of__c` | Long Text Area(2000) | Help text: "K/C/O — e.g., DM Type 2, HTN, Hypothyroid". Enable Field History Tracking ☑ |
| 7 | Emergency Contact Name | `Emergency_Contact_Name__c` | Text(80) | |
| 8 | Emergency Contact Phone | `Emergency_Contact_Phone__c` | Phone | |
| 9 | Preferred Language | `Preferred_Language__c` | Picklist | Values: English, Hindi, Marathi |
| 10 | Referral Source | `Referral_Source__c` | Picklist | Values: Walk-in, Online, Reference, Existing Patient |
| 11 | Status | `Status__c` | Picklist | Values: Active, Inactive, Deceased. Default: Active. Required ☑. Enable Field History Tracking ☑ |
| 12 | Last Visit Date | `Last_Visit_Date__c` | Date | (Populated by trigger in Sprint 4, leave blank for now) |
| 13 | Total Visits | `Total_Visits__c` | Number(8,0) | Default: 0 |

**Phase B — Pediatric-specific fields:**

| # | Label | API Name | Type | Details |
|---|---|---|---|---|
| 14 | Guardian Name | `Guardian_Name__c` | Text(80) | |
| 15 | Guardian Relationship | `Guardian_Relationship__c` | Picklist | Values: Parent, Grandparent, Sibling, Other |
| 16 | Birth Weight (kg) | `Birth_Weight_Kg__c` | Number(4,2) | |

**Phase C — Maternity-specific fields:**

| # | Label | API Name | Type | Details |
|---|---|---|---|---|
| 17 | LMP Date | `LMP_Date__c` | Date | Help text: "Last Menstrual Period date" |
| 18 | Gravida | `Gravida__c` | Number(2,0) | Help text: "Total pregnancies including current" |
| 19 | Para | `Para__c` | Number(2,0) | Help text: "Number of live births" |

**Phase D — Formula fields (create AFTER Phase A–C):**

| # | Label | API Name | Type | Formula | Settings |
|---|---|---|---|---|---|
| 20 | Age | `Age__c` | Formula(Number, 0 decimal) | `FLOOR((TODAY() - Date_of_Birth__c) / 365.25)` | Treat blank fields as: **Blanks** |
| 21 | EDD | `EDD__c` | Formula(Date) | `IF( ISBLANK(LMP_Date__c), null, LMP_Date__c + 280 )` | Treat blank fields as: **Blanks** |

> **🚨 CRITICAL:** For both formula fields, when the wizard asks "Blank Field Handling", select **"Treat blank fields as blanks"** — NOT "Treat blank fields as zeroes". This prevents null inputs from being coerced to 0, which would break the IF-guard logic.

**Phase E — System/utility fields:**

| # | Label | API Name | Type | Details |
|---|---|---|---|---|
| 22 | Public Visit Summary Token | `Public_Visit_Summary_Token__c` | Text(40) | External ID ☑, Unique ☑, Case-Sensitive ☑. (Will be populated by trigger in Sprint 8. Blank for now.) |
| 23 | Is Archived | `Is_Archived__c` | Checkbox | Default: unchecked |
| 24 | Archived Date | `Archived_Date__c` | Date | |
| 25 | External Patient ID | `External_Patient_ID__c` | Text(50) | External ID ☑, Unique ☑ |

### 4.4 Enable Field History Tracking

Navigate: Object Manager → Patient → **Fields & Relationships** → **Set History Tracking**

Check the boxes for:
- [x] Allergies
- [x] Known Case Of
- [x] Status
- [x] Date of Birth (track changes)

### 4.5 Create Record Types

Navigate: Object Manager → Patient → **Record Types** → New

**Record Type 1: General**

| Field | Value |
|---|---|
| Record Type Label | General |
| Record Type Name | `General` |
| Active | ☑ |
| Description | Standard adult patient |
| Enable for profile | System Administrator ☑ |
| Make default | ☑ |

**Record Type 2: Pediatric**

| Field | Value |
|---|---|
| Record Type Label | Pediatric |
| Record Type Name | `Pediatric` |
| Active | ☑ |
| Description | Child patient (under 18) — shows guardian and growth fields |

**Record Type 3: Maternity**

| Field | Value |
|---|---|
| Record Type Label | Maternity |
| Record Type Name | `Maternity` |
| Active | ☑ |
| Description | Pregnancy tracking — shows LMP, EDD, Gravida, Para |

### 4.6 Configure Page Layouts

Create THREE page layouts — one per Record Type. Each hides fields irrelevant to that type:

**General Patient Layout:**
- Show: All Phase A fields, Phase E fields
- Hide: Guardian_Name, Guardian_Relationship, Birth_Weight_Kg (Pediatric), LMP_Date, EDD, Gravida, Para (Maternity)

**Pediatric Patient Layout:**
- Show: All Phase A fields, Phase B fields (Guardian, Birth Weight), Phase E fields
- Hide: LMP_Date, EDD, Gravida, Para (Maternity)

**Maternity Patient Layout:**
- Show: All Phase A fields, Phase C fields (LMP, EDD, Gravida, Para), Phase E fields
- Hide: Guardian_Name, Guardian_Relationship, Birth_Weight_Kg (Pediatric)

**Assign layouts to Record Types:**
Navigate: Object Manager → Patient → Page Layouts → **Page Layout Assignment** → Edit Assignment → Map each RT to its layout.

### 4.7 Create Compact Layout

Navigate: Object Manager → Patient → **Compact Layouts** → New

| Field | Value |
|---|---|
| Label | Patient Compact |
| Fields (in order) | Contact__c, Age__c, Gender__c, Blood_Group__c, Status__c |

Set as the **Primary Compact Layout** via Compact Layout Assignment.

### 4.8 Create Custom Tab

Navigate: Setup → Tabs → **New Custom Object Tab**

| Field | Value |
|---|---|
| Object | Patient |
| Tab Style | Pick any medical-related icon (e.g., first-aid cross) |
| Profiles | Default On for System Administrator |

### 4.9 Add Patients Tab to Lightning App

Now go back to the Lightning App created in Feature 2:
- Setup → App Manager → find `HMS — Hospital Management` → Edit
- Navigation Items: add "Patients" tab
- Save

### 4.10 Pull Metadata to Local

```bash
sf project retrieve start -m "CustomObject:Patient__c" -o hms-dev
sf project retrieve start -m "CustomTab:Patient__c" -o hms-dev
sf project retrieve start -m "Layout:Patient__c-*" -o hms-dev
```

### 4.11 Git Commit

```bash
git add .
git commit -m "feat(patient): add Patient__c object with General, Pediatric, Maternity record types

- 25 custom fields per SDD §7.1
- 3 record types with dedicated page layouts
- Auto-number P-{00000}
- Formula fields: Age__c, EDD__c
- Field History Tracking on Allergies, K/C/O, Status
- OWD: Private"
```

### 4.12 Verify

- [ ] Object Manager → Patient shows all 25 custom fields
- [ ] Three Record Types visible (General, Pediatric, Maternity)
- [ ] Creating a new Patient shows RT selection dialog
- [ ] Auto-number generates P-00001
- [ ] Age formula calculates correctly (enter DOB → check Age field)
- [ ] EDD formula shows correctly for Maternity patients with LMP entered
- [ ] EDD is blank when LMP is blank (not Jan 1 1900)
- [ ] Pediatric layout shows Guardian fields, hides Maternity fields
- [ ] Maternity layout shows LMP/EDD, hides Guardian fields
- [ ] Patient tab visible in HMS app

---

## Feature 5: Validation Rules

> **SDD Reference:** §9.1 (Patient validation rules)
> **Concepts to teach:** Validation Rules, formula syntax (TODAY, ISBLANK, AND, OR, ISNEW, RecordType.DeveloperName)
> **Estimated time:** 1–1.5 hours

### 5.1 Create Validation Rules on Patient__c

Navigate: Object Manager → Patient → **Validation Rules** → New

---

**Rule 1: DOB_Not_Future**

| Field | Value |
|---|---|
| Rule Name | `DOB_Not_Future` |
| Active | ☑ |
| Error Condition Formula | `Date_of_Birth__c > TODAY()` |
| Error Message | Date of Birth cannot be in the future. |
| Error Location | Field: Date_of_Birth__c |

---

**Rule 2: DOB_Not_Too_Old**

| Field | Value |
|---|---|
| Rule Name | `DOB_Not_Too_Old` |
| Active | ☑ |
| Error Condition Formula | `Date_of_Birth__c < (TODAY() - 365 * 120)` |
| Error Message | Date of Birth cannot be more than 120 years ago. |
| Error Location | Field: Date_of_Birth__c |

---

**Rule 3: Pediatric_Guardian_Required**

| Field | Value |
|---|---|
| Rule Name | `Pediatric_Guardian_Required` |
| Active | ☑ |
| Error Condition Formula | `AND( RecordType.DeveloperName = "Pediatric", Age__c < 18, ISBLANK(Guardian_Name__c) )` |
| Error Message | Guardian Name is required for pediatric patients. |
| Error Location | Field: Guardian_Name__c |

---

**Rule 4: Maternity_LMP_Required**

| Field | Value |
|---|---|
| Rule Name | `Maternity_LMP_Required` |
| Active | ☑ |
| Error Condition Formula | `AND( RecordType.DeveloperName = "Maternity", ISBLANK(LMP_Date__c) )` |
| Error Message | LMP date is required for maternity patients. |
| Error Location | Field: LMP_Date__c |

---

### 5.2 Test Each Rule

| Test | Action | Expected |
|---|---|---|
| DOB future | Create Patient, DOB = tomorrow | ❌ Blocked with error message |
| DOB too old | Create Patient, DOB = 1800-01-01 | ❌ Blocked |
| DOB valid | Create Patient, DOB = 1990-05-15 | ✅ Saves |
| Pediatric no guardian | Create Pediatric Patient (age < 18), leave Guardian blank | ❌ Blocked |
| Pediatric with guardian | Create Pediatric Patient, fill Guardian Name | ✅ Saves |
| Maternity no LMP | Create Maternity Patient, leave LMP blank | ❌ Blocked |
| Maternity with LMP | Create Maternity Patient, enter LMP date | ✅ Saves, EDD auto-calculates |

### 5.3 Git Commit

```bash
sf project retrieve start -m "ValidationRule:Patient__c.*" -o hms-dev
git add .
git commit -m "feat(patient): add 4 validation rules — DOB, Guardian, LMP

- DOB_Not_Future, DOB_Not_Too_Old
- Pediatric_Guardian_Required
- Maternity_LMP_Required
All per SDD §9.1"
```

---

## Feature 6: Permission Set & Permission Set Group

> **SDD Reference:** §11.2, §11.3
> **Concepts to teach:** Permission Sets vs Profiles, Permission Set Groups, CRUD/FLS, OWD interaction
> **Estimated time:** 45 minutes

### 6.1 Why Permission Sets (Not Profiles)?

Key concept: Permission Sets are **additive** and **portable**. Profiles are **rigid** and org-specific. When you deploy this app to another doctor's org, Permission Sets travel with the metadata. Profile-based permissions do not.

SDD Principle #6: "Permission Sets, never Profile-locked."

### 6.2 Create Permission Set: HMS_Doctor

Navigate: Setup → Permission Sets → **New**

| Field | Value |
|---|---|
| Label | HMS Doctor |
| API Name | `HMS_Doctor` |
| Description | Full access to all HMS objects for the doctor |
| License | -- None -- |

**Object Permissions → Patient__c:**

| Permission | Granted |
|---|---|
| Read | ☑ |
| Create | ☑ |
| Edit | ☑ |
| Delete | ☑ |
| View All | ☑ |
| Modify All | ☑ |

**Field-Level Security → Patient__c:** Grant Read + Edit access on ALL custom fields.

> **Note:** In Sprint 1, Patient__c is the only HMS object. In later sprints, as each object is built, it will be added to this Permission Set. This is why the SDD says "All HMS objects: CRUD" — that's the end state.

### 6.3 Create Permission Set Group: HMS_Doctor_Group

Navigate: Setup → Permission Set Groups → **New**

| Field | Value |
|---|---|
| Label | HMS Doctor Group |
| API Name | `HMS_Doctor_Group` |
| Description | Bundles HMS_Doctor + HMS_Front_Desk (Phase 1: wife does everything) |

**Permission Sets in Group:** Add `HMS_Doctor`.

> HMS_Front_Desk will be created in a later sprint and added to this group.

### 6.4 Assign to Wife's User

Navigate: Setup → Users → find wife's user → **Permission Set Assignments** → Edit → Add `HMS_Doctor_Group`

If wife doesn't have a user yet, assign to Darshan's System Admin user for now.

### 6.5 Update Lightning App Assignment

Navigate: Setup → App Manager → `HMS — Hospital Management` → Edit → User Profiles → add `System Administrator` AND under Permission Set Assignments, search and add `HMS_Doctor_Group`.

### 6.6 Git Commit

```bash
sf project retrieve start -m "PermissionSet:HMS_Doctor" -o hms-dev
sf project retrieve start -m "PermissionSetGroup:HMS_Doctor_Group" -o hms-dev
git add .
git commit -m "feat(security): add HMS_Doctor permission set and HMS_Doctor_Group

- Full CRUD on Patient__c
- All FLS granted for doctor role
- PSG bundles for future Front Desk addition"
```

---

## Feature 7: LWC — patientSearchBar

> **SDD Reference:** §3.1 (LWC Layer), §18.5 (LWC convention)
> **Concepts to teach:** LWC basics (HTML template, JS controller, meta XML), @wire vs imperative Apex, @AuraEnabled, lightning-input, lightning-datatable
> **Estimated time:** 2–3 hours

### 7.1 What This Component Does

A search bar that takes a phone number (from Contact) and returns matching Patient records. This is the doctor's primary way to find returning patients.

### 7.2 Create Apex Controller

**File:** `force-app/main/default/classes/PatientController.cls`

This is the first Apex class in the project. The Claude helping with this sprint should teach:
- `with sharing` keyword and why (SDD §11.4)
- `@AuraEnabled(cacheable=true)` for wire-compatible read methods
- SOQL relationship queries (Patient → Contact)
- The Selector pattern (for Sprint 1, inline SOQL is OK; the formal Selector class comes in Sprint 2)

**Method signature:**
```apex
@AuraEnabled(cacheable=true)
public static List<Patient__c> searchByPhone(String phoneNumber)
```

**SOQL should query:**
```sql
SELECT Id, Name, Contact__r.Name, Contact__r.Phone,
       Date_of_Birth__c, Age__c, Gender__c, Blood_Group__c, Status__c
FROM   Patient__c
WHERE  Contact__r.Phone LIKE :('%' + phoneNumber + '%')
  AND  Is_Archived__c = false
LIMIT  20
```

> **Important:** The `Is_Archived__c = false` filter must be present in EVERY query across the entire project (SDD §11.6, S9).

**Test class:** `PatientControllerTest.cls` — at minimum one positive test (phone match found) and one negative test (no match).

### 7.3 Create the LWC

**File structure:**
```
force-app/main/default/lwc/patientSearchBar/
├── patientSearchBar.html
├── patientSearchBar.js
├── patientSearchBar.js-meta.xml
└── patientSearchBar.css
```

**Behaviour:**
- Text input for phone number
- "Search" button (or debounced search on keyup)
- Results displayed in a `lightning-datatable` showing: Patient Number, Name (from Contact), Phone, Age, Gender, Status
- Clicking a row navigates to the Patient record page

**Meta XML — expose to Lightning App pages:**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<LightningComponentBundle xmlns="http://xmlns.salesforce.com/2006/04/metadata">
    <apiVersion>60.0</apiVersion>
    <isExposed>true</isExposed>
    <targets>
        <target>lightning__AppPage</target>
        <target>lightning__RecordPage</target>
        <target>lightning__HomePage</target>
    </targets>
</LightningComponentBundle>
```

### 7.4 Git Commit

```bash
git add .
git commit -m "feat(patient): add patientSearchBar LWC + PatientController

- Search patients by phone number via Contact lookup
- Results in lightning-datatable
- PatientController with sharing, cacheable
- Test class with positive + negative cases"
```

---

## Feature 8: LWC — patientCard

> **SDD Reference:** §7.1 (compact layout fields), §6 (family context)
> **Concepts to teach:** LWC record pages, @wire getRecord, lightning-record-view-form, conditional rendering
> **Estimated time:** 1.5–2 hours

### 8.1 What This Component Does

A summary card placed on the Patient record detail page. Shows key info at a glance: name, age, gender, blood group, allergies, K/C/O, status. For Pediatric patients, also shows Guardian. For Maternity, shows EDD.

### 8.2 Design

Use `lightning-record-view-form` or `@wire(getRecord)` to fetch and display fields. Use conditional rendering (`if:true`) to show/hide sections based on Record Type.

**Fields displayed:**
- Always: Patient Number, Contact Name, Age, Gender, Blood Group, Status, Allergies, K/C/O
- Pediatric only: Guardian Name, Guardian Relationship, Birth Weight
- Maternity only: LMP Date, EDD, Gravida, Para
- Footer: Last Visit Date, Total Visits

### 8.3 Place on Record Page

After deploying the LWC:
1. Navigate to any Patient record
2. Click the gear icon → **Edit Page** (Lightning App Builder)
3. Drag `patientCard` component to the top of the record page
4. Save and Activate as org default for Patient__c

### 8.4 Git Commit

```bash
git add .
git commit -m "feat(patient): add patientCard LWC for record detail page

- Displays key patient info at a glance
- Conditional sections for Pediatric and Maternity record types
- Placed on Patient record page via Lightning App Builder"
```

---

## Feature 9: End-to-End Testing & Sample Data

> **Concepts to teach:** Manual testing discipline, creating test Account → Contact → Patient chains
> **Estimated time:** 1 hour

### 9.1 Create Sample Data — Family

**Step 1:** Create Account
- Account Name: "Joshi Family"

**Step 2:** Create Contact under Account
- First Name: Sudhir
- Last Name: Joshi
- Phone: 9876543210
- Account: Joshi Family
- Mailing Street: 123 MG Road
- Mailing City: Pimpri
- Mailing State: Maharashtra
- Mailing Postal Code: 411018
- Mailing Country: India

**Step 3:** Create Patient (General)
- Record Type: General
- Contact: Sudhir Joshi
- Date of Birth: 1985-03-15
- Gender: Male
- Blood Group: B+
- Status: Active

**Verify:** Age calculates correctly. Patient number is P-00001.

### 9.2 Create Sample Data — Pediatric

- Create Contact: Pranav Joshi (under Joshi Family Account)
- Phone: (use parent's phone)
- Create Patient: Record Type = Pediatric
- DOB: 2018-06-20 (age ~8)
- Gender: Male
- Guardian Name: Sudhir Joshi
- Guardian Relationship: Parent
- Birth Weight: 3.20

**Test:** Try saving WITHOUT Guardian Name → validation blocks. Add Guardian Name → saves.

### 9.3 Create Sample Data — Maternity

- Create Contact: Priya Sharma (new Account: "Priya Sharma")
- Create Patient: Record Type = Maternity
- DOB: 1995-08-10
- Gender: Female

**Test:** Try saving WITHOUT LMP → validation blocks. Add LMP (e.g., 2026-03-01) → saves. EDD auto-calculates to ~2026-12-05.

### 9.4 Create Sample Data — Single Patient

- Create Account: "Rahul Patil"
- Create Contact: Rahul Patil, Phone: 9123456789
- Create Patient (General), DOB: 1990-01-01

### 9.5 Test patientSearchBar

- Open HMS app → navigate to Home
- If `patientSearchBar` is placed on the Home page, search "9876" → should return Sudhir Joshi (and Pranav if same phone)
- Search "9123" → should return Rahul Patil
- Search "0000" → should return no results

### 9.6 Test patientCard

- Open Sudhir Joshi's Patient record → patientCard shows General fields
- Open Pranav Joshi's → shows Guardian section
- Open Priya Sharma's → shows EDD section

---

## Sprint 1 Acceptance Criteria (Final Checklist)

Every item must be checked before the sprint is considered complete:

- [ ] **Org Setup:** Currency reads INR; Time zone reads IST; Locale reads English (India)
- [ ] **Dev Environment:** `sf --version` works; `sf org login web -a hms-dev` authorises successfully; Git repo exists with SFDX project structure
- [ ] **Lightning App:** "HMS — Hospital Management" appears in App Launcher with Home + Patients tabs only; clicking it shows the Home tab
- [ ] **Custom Metadata:** `Clinic_Configuration__mdt` exists with "Default" record containing correct working hours
- [ ] **Patient Object:** Patient__c has all 25 custom fields, 3 Record Types, 3 Page Layouts
- [ ] **General Patient:** Create end-to-end via UI → auto-number P-XXXXX, Age formula works
- [ ] **Pediatric Patient:** Creation without Guardian Name is blocked by validation. With Guardian, saves successfully
- [ ] **Maternity Patient:** Creation without LMP is blocked. With LMP, EDD auto-calculates (LMP + 280 days)
- [ ] **DOB Validation:** Future DOB is blocked. 120+ year old DOB is blocked
- [ ] **Permission Set:** `HMS_Doctor` exists with full CRUD on Patient__c; `HMS_Doctor_Group` exists
- [ ] **patientSearchBar:** Searching by phone returns correct Patient(s); no results for non-matching phone
- [ ] **patientCard:** Shows correct conditional sections per Record Type on Patient detail page
- [ ] **Code in GitHub:** All metadata + Apex + LWC committed with conventional commit messages on `sprint-1-patient-foundation` branch

---

## Sprint Review — Interview Reinforcement Questions

When the sprint is complete, the Claude helping should ask these 5 questions:

1. **"Why did we use a Lookup from Patient__c to Contact instead of putting Name and Phone directly on Patient__c?"**
   Expected: PII isolation. Contact holds personal data (standard object, portable). Patient holds medical data. Separation supports packaging and GDPR/DPDPA compliance.

2. **"What's the difference between Custom Metadata Types and Custom Settings? Why did we use CMT for clinic config?"**
   Expected: CMT records are deployable metadata (travel with `sf project deploy`). Custom Settings are data (need Data Loader). For config that should be consistent across deployments → CMT. For per-user preferences → Hierarchy Custom Setting.

3. **"Why is Patient__c OWD set to Private?"**
   Expected: PII protection. Each patient's medical data should only be visible to users who are explicitly granted access via Permission Sets, sharing rules, or role hierarchy. Private is the most restrictive default.

4. **"What does `Is_Archived__c = false` in every query prevent?"**
   Expected: Soft-deleted records appearing in the UI. The backup strategy (Sprint 11) marks old records as archived. Every LWC query must exclude them. This is a project-wide engineering rule.

5. **"Why Auto-Number (P-00001) instead of letting the doctor type a patient ID?"**
   Expected: Auto-number is unique, sequential, no human error, no duplicates. The doctor identifies patients by name (from Contact), not by ID. The ID is internal for system use.

---

## Git: Sprint Close

When all acceptance criteria pass:

```bash
# Ensure everything is committed
git status  # should show "nothing to commit"

# Push to GitHub
git push origin sprint-1-patient-foundation

# Merge to main (via GitHub PR or locally)
git checkout main
git merge sprint-1-patient-foundation
git push origin main
```

**Sprint 1 is complete.** Return to master Claude account and request `Sprint_2.md`.

---

## Quick Reference: What We Built in Sprint 1

| Artifact | Count |
|---|---|
| Custom Object | 1 (Patient__c) |
| Custom Fields | 25 |
| Record Types | 3 (General, Pediatric, Maternity) |
| Page Layouts | 3 |
| Validation Rules | 4 |
| Formula Fields | 2 (Age, EDD) |
| Custom Metadata Type | 1 (Clinic_Configuration__mdt) |
| CMT Record | 1 ("Default") |
| Permission Set | 1 (HMS_Doctor) |
| Permission Set Group | 1 (HMS_Doctor_Group) |
| Lightning App | 1 (HMS — Hospital Management) |
| Custom Tab | 1 (Patients) |
| Apex Classes | 2 (PatientController + PatientControllerTest) |
| LWC Components | 2 (patientSearchBar, patientCard) |
| Git Commits | ~7 |

---

**End of Sprint 1**
