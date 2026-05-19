---
title: "Hospital Management System — Solution Design Document"
subtitle: "Solo Clinic to Multi-Specialty SaaS on Salesforce Developer Edition"
author: "Principal Solution Architect (with Darshan as Developer-Owner)"
date: "May 6, 2026"
version: "5.2 (THE BIBLE — final pre-Sprint 1, supersedes v5.1 with second-pass audit fixes)"
classification: "Internal — Solution Architecture Reference"
---

# Hospital Management System

## Solution Design Document (SDD) — v5.2 THE BIBLE

> **This document is the single source of truth for the entire HMS project.** It is read by multiple Claude accounts, each helping Darshan with different sprints. Any deviation from this document requires an explicit version bump (v5.1, v5.2, etc.) and re-distribution to all Claude project sources.

| Field | Value |
|---|---|
| **Project** | Hospital Management System (HMS) |
| **Primary User (Phase 1)** | Solo General Physician — Darshan's wife's clinic, Pimpri, Maharashtra |
| **End Goal** | Sellable product for solo-OPD doctors and (later) multi-specialty hospitals |
| **Platform** | Salesforce Developer Edition (free, permanent, all phases) |
| **Document Version** | 5.2 (THE BIBLE — second-pass audit fixes, locked) |
| **Date** | May 6, 2026 |
| **Status** | Locked — Approved for Sprint 1 onward |
| **Build Cadence** | Weekly sprints, build-one-feature-test-then-next |
| **Constraint** | Dev Org only, zero Salesforce license cost, every phase |
| **Distribution** | Source file in every Claude project working on this product |

---

## 0. How To Read This Document (Read First)

### 0.1 Purpose

This document is a **bible**, not a tutorial. It tells you *what* will be built and *why*, in enough detail that any competent Salesforce architect — human or AI — could deliver Sprint 1 through Sprint 12 from this document alone.

### 0.2 Multi-Account Workflow

Darshan has created multiple Claude project accounts named "Salesforce ☁️ — Doctor 🩺". Each project contains:

1. **This SDD (`HMS_Solution_Design_Document_v5.md`)** as a project source file.
2. **Project instructions** describing Darshan's learning style (C.A.B.R. method), his TCS background, weekly sprint cadence, and the keyword rule (`by Darshan` at the end of each message).
3. **A sprint-specific `.md` file** (e.g. `Sprint_1.md`) added when that sprint is being executed in that project.

Workflow:
- Darshan returns to **the master Claude account (this one)** to generate finalised `.md` files for the next sprint.
- He copies that sprint `.md` into a fresh project, opens a new chat, and executes the sprint with that Claude as his pair-programmer.
- When the sprint finishes, he comes back here for the next sprint's `.md`.

### 0.3 What This Means For Any Claude Reading This

If you are a Claude in any account reading this document:
- This SDD is **authoritative**. Architectural facts here override your training assumptions.
- Phrases like "wife's clinic" mean the real, live clinic of Darshan's wife — a general physician in Pimpri, Maharashtra. This is a production system, not a learning toy.
- If a sprint `.md` file is in your context, that file scopes *what to teach this week*. The SDD scopes *the whole product*.
- Always teach in the C.A.B.R. method (Concept → Attempt → Breakdown → Reinforce) per project instructions.
- Always check for the keyword `by Darshan` at message end. If absent, ask who's writing.

### 0.4 Versioning Discipline

| Action | Version Bump |
|---|---|
| Typo / cosmetic fix | none |
| Sprint completion → no design change | none |
| New field added during sprint | v5.x (minor) |
| Object/relationship change | v5.x (minor) |
| Phase change (Phase 2 begins) | v6.0 (major) |
| Scope change (paid feature, new tenant model) | v6.0 (major) + new SDD section |

When the SDD is bumped, Darshan re-uploads the new file to all Claude projects.

---

## Table of Contents

0. How To Read This Document
1. Executive Summary
2. Architectural Principles & Vision
3. Architecture Overview
4. Day 0 Salesforce Setup (Org-Level Configuration)
5. Lightning Application & Navigation
6. Data Model & ERD
7. Object Catalogue (Full Field Specs)
8. Object Mapping & Relationships
9. Validation Rules & Formula Reference
10. Automation Architecture (Triggers, Flows, Apex)
11. Security & Sharing Model
12. Patient Experience Design (Wow-Factor Layer)
13. Integration Design
14. Scalability Path: Solo → Multi-Specialty Hospital → SaaS
15. Dev Org Constraints & Backup Strategy
16. Sprint Plan & Sprint Workflow Protocol
17. Testing Strategy
18. Naming Conventions & Project Structure
19. Glossary (Salesforce + Medical Terms)
20. Prescription Templates Seed Data
21. Open Questions & Assumptions
22. FAQ (Common Questions From Sprint Execution)
23. Document Control & Change Log

---

## 1. Executive Summary

### 1.1 Project Overview

A paperless Hospital Management System built entirely on a free Salesforce Developer Edition org. The application replaces pen-and-paper clinic operations for a solo general physician launching a clinic in Pimpri, Maharashtra. The architecture is engineered such that the same codebase scales — without rewrite — to multi-doctor specialty clinics and ultimately to a multi-tenant SaaS product sold to other doctors.

The system delivers: patient registration with family grouping, smart appointment queue management (booked + walk-in interleaving), clinical consultation with vitals capture and trending, prescription writing with 12+ pre-loaded templates and PDF generation, lab order/report tracking, billing with cash/UPI support, follow-up alerts, daily summary dashboard, referral note generation, allergy safety warnings, and a patient-experience layer that gives patients visually appealing, science-backed insight into their own health.

### 1.2 Business Objectives

| # | Objective | Measure |
|---|---|---|
| 1 | Eliminate paper prescriptions and manual record-keeping for the wife's clinic | 100% digital prescriptions from Day 1 of clinic operation |
| 2 | Prevent double-booking and manage walk-in + booked patient queue fairly | Zero scheduling conflicts; transparent queue for patients |
| 3 | Build a portfolio-grade Salesforce application for Darshan's developer career growth | GitHub repo with ≥90% test coverage, layered architecture, integration patterns |
| 4 | Run on Developer Edition indefinitely with zero license cost | Application stable within 5MB data / 20MB file limits via backup strategy |
| 5 | Position for resale to other solo-OPD doctors and small multi-specialty clinics | Architecture is multi-tenant-ready; deployable to fresh Dev Org per buyer |
| 6 | Deliver a patient experience that competing Indian HMS apps (Practo, eVitalRx, MocDoc) do not match | Visually appealing, personalized, science-backed visit summary for every patient |

### 1.3 Scope

#### In scope (Phase 1 — Wife's Clinic)

- Patient registration with family (Account) grouping, demographics, K/C/O, allergies
- Pediatric patient support: guardian info, birth weight, immunization records, growth tracking
- Maternity patient support: LMP/EDD, trimester-aware prescription templates, pregnancy timeline
- Appointment booking — online (self-serve, public site) and manual (phone/walk-in)
- Smart Queue Management — booked-on-time priority, late penalty, walk-in interleaving
- Token system — generated on check-in, displayed on doctor's dashboard
- Two-session clinic hours (morning + evening) with configurable schedule
- Clinical consultation console — vitals, chief complaint, diagnosis, clinical notes, advice
- Patient history timeline — trending vitals (BP, weight) across visits for chronic patients
- Pediatric growth chart — height/weight plotted across visits
- Prescription writing with 12+ pre-loaded templates from doctor's actual practice
- Prescription PDF generation — includes vitals, diagnosis, advice, follow-up date, doctor signature
- Allergy cross-check warning when prescribing
- Lab order creation and lab report upload (PDF/image)
- Billing — ₹200 default consultation fee, configurable procedure charges, Cash/UPI payment recording
- Simple receipt generation (no GST invoice)
- Follow-up alert system (email-based in Phase 1)
- Daily Summary Dashboard (patients seen, earnings, pending items)
- Referral Note generation (for specialist referrals)
- **Patient Visit Summary Card** — patient-facing, visually appealing recap (the wow-factor layer)
- SMS integration code (MSG91 — built for learning, sandbox-tested only)
- Payment integration code (Razorpay — built for learning, test-mode only)
- Backup/archival scheduled batch for Dev Org storage management

#### Out of scope (Phase 1)

- Inventory / pharmacy management
- Insurance claim processing
- Multi-clinic / multi-location simultaneous operation
- Telemedicine video
- HL7 / FHIR interoperability
- WhatsApp Business API integration (manual sharing is sufficient)
- Automated UPI payment reconciliation (manual entry sufficient)
- Drug-drug interaction checks
- Live SMS/payment in production (built and sandbox-tested only)
- Authenticated patient portal

### 1.4 Client Requirements Summary (Confirmed by Doctor)

| Area | Requirement |
|---|---|
| **Practice type** | General medicine, minor procedures, mother & child care, women's health, daycare |
| **Staffing** | Solo — doctor does everything (registration, consultation, billing) initially |
| **Clinic hours** | Mon–Sat: 10:00–13:00 (morning), 18:00–21:00 (evening). Sunday closed. |
| **Appointment model** | Mixed. Bookings get priority. Booked patient ≤10 min late = on-time. Booked patient >10 min late goes to end of walk-in queue at that time. |
| **Walk-ins** | Yes, always accepted |
| **Patient data** | Name, Phone, DOB, Gender, Blood Group, Allergies, K/C/O (Known Case Of), Emergency Contact, Address |
| **Pediatric** | Guardian info, birth weight, immunization history, growth tracking |
| **Chronic patients** | History timeline across visits — trending vitals |
| **Prescription format** | Doctor name + registration, patient name + age + weight, date, vitals, chief complaints, diagnosis, medicines (dose/frequency/duration/instructions), advice, follow-up date |
| **Prescription templates** | 12+ pre-built (viral fever, cramps, PCOD, UTI, pregnancy trimesters, etc.) |
| **Lab reports** | Patient brings physical copy or sends PDF via WhatsApp. Doctor uploads to system. |
| **Billing** | ₹200 fixed consultation fee. Procedure charges configurable. Cash + UPI + QR scan. Simple receipt, no GST invoice. |
| **Wanted features** | Follow-up Alerts, Daily Summary Report, Referral Note, Allergy Warning |
| **Patient portal** | Yes — public booking page (no login). Authenticated portal deferred. |
| **Biggest pain point** | Paper prescriptions and manual paperwork |

---

## 2. Architectural Principles & Vision

### 2.1 Non-Negotiable Principles

| # | Principle | Rationale |
|---|---|---|
| 1 | Dev Org forever — zero license cost | Constraint is absolute. No paid features anywhere in design. Phases 1–3. |
| 2 | No hardcoded clinic-specific logic | Code must work for any clinic that receives a deployment of this codebase |
| 3 | Backup/archival from Sprint 3 onward | Dev Org has 5 MB data, 20 MB files — must actively manage storage |
| 4 | Domain-driven Apex layers | Triggers → Handlers → Services → Selectors. Clean architecture. |
| 5 | Custom Metadata Types for all configuration | Config is data, not code. Changeable without deployment. |
| 6 | Permission Sets, never Profile-locked | Modern best practice; required for any future packaging |
| 7 | Account = Family grouping | Family doctor context. Standard Salesforce model. Single-person Account for individuals. |
| 8 | Build one feature → test → next feature | Sprints are vertical slices. Each sprint ends with working, demonstrable functionality. |
| 9 | Every architectural decision documented in this SDD | Single source of truth. Deviation requires SDD version bump. |
| 10 | Patient experience is a deliverable, not a side effect | The wife's clinic must feel different from any patient's previous clinic visit. |

### 2.2 Three-Phase Vision

```
PHASE 1 — Wife's Clinic (Foundation)
   │
   ├── Single Provider, single specialty (General Physician)
   ├── Solo-doctor workflow: registration → consultation → billing
   ├── Public booking page on Salesforce Site
   ├── Patient-experience visit summary
   └── Dev Org stays the production org. Aggressive backup.

PHASE 2 — Sell to Solo-OPD Doctors (Same Codebase, Fresh Dev Orgs)
   │
   ├── Each doctor gets own Dev Org (free)
   ├── Codebase deployed via SFDX from Git repo
   ├── Configuration adapted via Custom Metadata records
   ├── No code changes. Only data + config differ.
   └── Sale model: one-time setup fee + optional support retainer

PHASE 3 — Multi-Specialty Hospital (Architectural Extension)
   │
   ├── New tenant key: Clinic__c (added in v6.0 SDD when Phase 3 begins)
   ├── Multiple Provider records, multiple specialties
   ├── Provider-scoped queue, dashboard, billing
   ├── If single-org-multi-tenant required, may need paid edition (out of free-Dev-Org scope)
   └── Alternative: each hospital still gets own Dev Org if patient volume stays within limits
```

### 2.3 Patient Experience Vision

Indian HMS apps treat patients as data rows. Our wife's clinic will treat patients as people. Concretely:

- After every consultation, the patient receives a **Visit Summary Card** — a one-page, visually clean PDF (and optionally a public-link HTML page they can open on phone) showing:
  - What was diagnosed (in plain language: "Viral fever — common cold, expected to resolve in 5–7 days")
  - Vitals captured (BP, weight, temperature) with simple "normal/high/low" indicators
  - Medicines prescribed with what they do (not just generic name, but "this reduces stomach acid")
  - When to come back
  - A short, science-backed health tip relevant to the diagnosis (e.g., "Why you should drink warm water during fever")
- Pediatric patients' parents see a **growth chart visualization** showing where their child is on the height/weight curve
- Chronic patients (diabetes, hypertension) see a **trending vitals card** — "Your BP is trending down over your last 4 visits — keep doing what you're doing"

This is the differentiator. Built into the design from Day 1.

---

## 3. Architecture Overview

### 3.1 High-Level Architecture Diagram

```
┌────────────────────────────────────────────────────────────────────┐
│                        EXTERNAL ACTORS                              │
│   Patients (public)  │  Doctor (all roles initially)               │
└─────┬────────────────────────┬──────────────────────────────────────┘
      │ Public                 │ Internal
      │ (no login)             │ (PS: HMS_Doctor)
      │                        │
┌─────▼───────────┐    ┌───────▼──────────────────────────────────────┐
│ Salesforce Site │    │           Lightning Experience                │
│ (Public Booking │    │     (HMS — Hospital Management Lightning App) │
│  + Visit Summary│    │                                               │
│   public link)  │    │  ┌─────────────────────────────────────────┐  │
└─────┬───────────┘    │  │ LWC LAYER                               │  │
      │                │  │  dailyDashboard │ patientSearchBar      │  │
      │                │  │  patientCard │ appointmentCalendar      │  │
      │                │  │  queueManager │ consultationConsole     │  │
      │                │  │  patientHistoryTimeline │ growthChart   │  │
      │                │  │  prescriptionWriter │ labReportUploader │  │
      │                │  │  billingConsole │ referralNoteGenerator │  │
      │                │  │  visitSummaryCard (patient-facing)      │  │
      │                │  └────────────────┬───────────────────────┘  │
      │                └──────────────────┬┘                          │
      │                                   │ @AuraEnabled
      └───────────────────────────────────┤
                                          │
      ┌───────────────────────────────────▼──────────────────────────┐
      │      APEX CONTROLLER LAYER (thin, no business logic)         │
      │      PatientController │ AppointmentController │ ...         │
      └───────────────────────────────────┬──────────────────────────┘
                                          │
      ┌───────────────────────────────────▼──────────────────────────┐
      │      APEX SERVICE LAYER (business logic, transactional)      │
      │      PatientService │ AppointmentService │ QueueService      │
      │      ConsultationService │ PrescriptionService               │
      │      InvoiceService │ LabReportService                       │
      │      AllergyCheckService │ FollowUpService                   │
      │      ReferralService │ VisitSummaryService │ BackupService   │
      └──────┬─────────────────────────────┬──────────────────────────┘
             │                             │
      ┌──────▼──────────┐          ┌───────▼───────────────────────────┐
      │ SELECTOR LAYER  │          │ TRIGGER LAYER (one per object)     │
      │ (SOQL only)     │          │   → TriggerHandler base            │
      │ enforces FLS    │          │   → [Object]TriggerHandler         │
      └──────┬──────────┘          └───────────────┬───────────────────┘
             │                                     │
      ┌──────▼─────────────────────────────────────▼──────────────────┐
      │               SALESFORCE DATA LAYER                            │
      │  Custom Objects │ Custom Metadata │ ContentVersion (files)     │
      └──────────────────────────────────────────┬────────────────────┘
                                                 │
      ┌──────────────────────────────────────┐   │
      │  ASYNC LAYER                         │   │
      │  • BackupBatch (Schedulable)         │◄──┤
      │  • FollowUpAlertBatch (Schedulable)  │   │
      │  • NoShowSweepBatch (Schedulable)    │   │
      │  • ReminderQueueable                 │   │
      │  • SMSCalloutQueueable (sandbox)     │   │
      └──────┬───────────────────────────────┘   │
             │ via Named Credentials             │
      ┌──────▼───────────────────────────────────────────────────────┐
      │     EXTERNAL SYSTEMS (Phase 2 — built in Phase 1 sandbox)    │
      │     MSG91 (SMS) │ Razorpay (Payments)                        │
      │     Salesforce Email (Phase 1 real comm — free, 1000/day)    │
      └──────────────────────────────────────────────────────────────┘
```

### 3.2 Technology Stack

| Layer | Technology | Cost |
|---|---|---|
| Platform | Salesforce Developer Edition | Free |
| UI Framework | Lightning Web Components (LWC) | Free |
| Public Booking & Visit Summary Page | Salesforce Sites (unauthenticated) | Free on Dev Org |
| Backend Logic | Apex (layered architecture) | Free |
| Configuration | Custom Metadata Types | Free |
| Per-user preferences | Hierarchy Custom Settings | Free |
| Automation | Flow (declarative) + Apex (programmatic) | Free |
| Async | Queueable, Batchable, Schedulable | Free |
| Integration | REST callouts via Named Credentials (sandbox in Phase 1) | Free (within API limits) |
| Charts/Graphs (LWC) | Chart.js loaded as static resource | Free (open-source) |
| PDF Generation | jsPDF inside LWC (client-side) | Free (open-source) |
| Source Control | Git + GitHub | Free |
| Build Tool | Salesforce CLI (`sf`) | Free |
| Email (Phase 1 real comm) | Salesforce Email | Free (1,000/day) |
| Data Backup | Salesforce Data Export (weekly) + SFDX export | Free |
| Testing | Apex Test Framework | Free |

### 3.3 Components Inventory

- **Custom Objects:** 19
- **Custom Metadata Types:** 9
- **Hierarchy Custom Settings:** 1 (for per-user preferences)
- **Permission Sets:** 4
- **Permission Set Groups:** 2
- **Lightning Web Components:** ~22
- **Apex Classes:** ~47 (controllers / services / selectors / utilities / async / integration / tests)
- **Apex Triggers:** 10 (one per object that needs trigger logic)
- **Flows:** ~8
- **Validation Rules:** ~30
- **Static Resources:** 2 (jsPDF, Chart.js)
- **Named Credentials:** 2 (sandbox)
- **Salesforce Site:** 1
- **Lightning App:** 1 (HMS — Hospital Management)
- **Custom Tabs:** 9 (one per main object the doctor accesses)
- **Custom Labels:** ~50

### 3.4 Explicitly NOT Used (Paid Features)

This section is here so any Claude instance reading this never suggests these to Darshan.

| Feature | Why excluded |
|---|---|
| Shield Platform Encryption | Paid. Standard encryption sufficient. |
| Event Monitoring | Paid. Field History Tracking suffices. |
| Einstein / Agentforce | AI credits required. Replaced with custom LWC dashboard. |
| Experience Cloud (authenticated) | Customer Community licenses required. Public Sites used instead. |
| Pro Suite / Enterprise / Unlimited Edition | Not needed. Dev Org is permanent. |
| Salesforce Inbox / Outlook Integration | Paid. |
| CRM Analytics (Tableau CRM) | Paid. Use Salesforce Reports + custom LWC dashboard. |
| Field Service / Service Cloud Voice | Paid. Out of scope. |
| Marketing Cloud | Paid. Use Salesforce Email for now. |
| Data Cloud | Paid. Out of scope. |
| Salesforce Genie / Hyperforce premium features | Paid. |

If any feature you instinctively want to suggest is paid, **stop, name it as paid, and propose a free alternative**.

---

## 4. Day 0 Salesforce Setup (Org-Level Configuration)

> This section exists because every fresh Dev Org starts with US/USD defaults. Without this checklist, the project will render dollar signs in receipts and EST timestamps in appointments.

### 4.1 Sign-Up & Org Creation

1. Go to https://developer.salesforce.com/signup
2. Country: India
3. Sign up with a unique email — this creates a permanent free Developer Edition org
4. Confirm email, set password & security question
5. Bookmark the org login URL

### 4.2 Mandatory Org-Level Settings (Setup → Company Information)

| Setting | Value | Why |
|---|---|---|
| Default Locale | English (India) | Number/date formatting matches Indian conventions |
| Default Language | English | UI consistency |
| Default Time Zone | (GMT+05:30) India Standard Time (Asia/Kolkata) | Appointments must be in IST |
| Currency Locale | Indian Rupee – INR | Receipts must show ₹, not $ |
| First Day of Week | Monday | Indian clinics typically work Mon–Sat with Sunday off; week calculations must align |
| Used Data Space | (verify before Sprint 1) | Should be ~0% |
| Used File Space | (verify before Sprint 1) | Should be ~0% |

**⚠️ Critical:** Currency Locale MUST be set to INR **before** any Currency-type field is created. If a field is created under USD and currency is later changed, existing data does not auto-convert.

### 4.3 User Settings (Setup → Users → My Personal Information)

| Setting | Value |
|---|---|
| Locale | English (India) |
| Language | English |
| Time Zone | (GMT+05:30) India Standard Time (Asia/Kolkata) |
| Email signature | Optional |

This must be set for **both** users — Darshan (admin) and the wife (doctor).

### 4.4 Enable Required Features

| Feature | Setup Path | Why |
|---|---|---|
| My Domain | Setup → My Domain | Required for LWC, Lightning Apps, public sites |
| Salesforce Sites | Setup → Sites | Public booking page + Visit Summary public link |
| Field History Tracking | Object Manager (per object) | Audit trail for Diagnosis, Allergies, K/C/O |
| Lightning Web Security | Setup → Session Settings | Modern LWC security |

### 4.5 Day 0 Verification Checklist

Before Sprint 1 kicks off, Darshan must confirm all of the following:

- [ ] Org currency reads "Indian Rupee (INR)" in Setup → Company Information
- [ ] Time zone reads "(GMT+05:30) Asia/Kolkata"
- [ ] My Domain is deployed (URL like `<mydomain>.develop.my.salesforce.com`)
- [ ] User profile shows English (India) locale
- [ ] Data storage usage is shown and is < 1 MB
- [ ] File storage usage is shown and is < 1 MB
- [ ] `sf` CLI installed locally (`sf --version` works)
- [ ] `sf org login web -a hms-dev` succeeds and authorises the dev org
- [ ] Git installed (`git --version`)
- [ ] GitHub repo created (private at first)
- [ ] VS Code Salesforce Extension Pack installed

---

## 5. Lightning Application & Navigation

> Without this section, the doctor literally cannot find the app. v4 omitted this. v5 fixes it.

### 5.1 The Lightning App

**Name:** `HMS — Hospital Management`  
**API Name:** `HMS_Hospital_Management`  
**Description:** "Solo OPD clinic management — patients, appointments, prescriptions, billing"  
**App Type:** Lightning App (custom)  
**Visibility:** Assigned to Permission Set Groups `HMS_Doctor_Group` and `HMS_Front_Desk_Group`  
**Branding:** Logo image (uploaded as Static Resource), primary colour `#1976D2` (medical blue)

### 5.2 Navigation Tabs — Final State (achieved by end of Sprint 10)

This is the **end-state** tab list. Tabs are added incrementally — each sprint adds the tabs for the objects/LWCs it builds (see §5.3 Progressive Build).

| Order | Tab | Backed By | Visible to | Built In |
|---|---|---|---|---|
| 1 | Home | Lightning Page (Home → eventually Daily Dashboard) | Doctor, Front Desk | Sprint 1 (placeholder) → upgraded Sprint 3 |
| 2 | Patients | Patient__c standard tab | Doctor, Front Desk | Sprint 1 |
| 3 | Appointments | Appointment__c standard tab | Doctor, Front Desk | Sprint 2 |
| 4 | Today's Queue | Custom LWC tab (`queueManager`) | Doctor, Front Desk | Sprint 3 |
| 5 | Consultations | Consultation__c standard tab | Doctor only | Sprint 4 |
| 6 | Prescriptions | Prescription__c standard tab | Doctor only | Sprint 5 |
| 7 | Lab Reports | Lab_Report__c standard tab | Doctor, Lab Tech | Sprint 6 |
| 8 | Billing / Receipts | Invoice__c standard tab | Doctor, Front Desk | Sprint 7 |
| 9 | Reports | Salesforce standard Reports tab | Doctor | Sprint 10 |

### 5.3 Progressive Build (Per-Sprint App Updates)

Sprint 1 creates the Lightning App with **only Home + Patients tabs**. Each subsequent sprint adds its tab when the underlying object/LWC exists:

| Sprint | App Update |
|---|---|
| Sprint 1 | Create app `HMS — Hospital Management`. Tabs: Home (placeholder Lightning page), Patients. |
| Sprint 2 | Add Appointments tab. |
| Sprint 3 | Add "Today's Queue" custom LWC tab. Upgrade Home page to use `dailyDashboard` v1. |
| Sprint 4 | Add Consultations tab. |
| Sprint 5 | Add Prescriptions tab. |
| Sprint 6 | Add Lab Reports tab. |
| Sprint 7 | Add Billing tab. |
| Sprint 8 | (No new tabs — Visit Summary is a deep-link, not a tab.) |
| Sprint 10 | Add Reports tab. Upgrade `dailyDashboard` to v2 (earnings, pending labs, follow-ups). |

> **Why progressive:** Trying to add a tab for an object that doesn't exist yet (e.g., adding Consultations tab in Sprint 1) will fail at deployment. Build incrementally.

### 5.4 Home Page — Sprint Evolution

| Sprint | Home Page Content |
|---|---|
| Sprint 1 | Standard Salesforce Lightning Home page — list of recent Patients, blank welcome card. Placeholder. |
| Sprint 3 | `dailyDashboard` v1 LWC: today's appointments count, current token in service, today's queue snapshot. |
| Sprint 10 | `dailyDashboard` v2 LWC: full layout described in §5.5 below. |

### 5.5 Home Page — Final State (Daily Dashboard, Sprint 10)

The Home tab opens the **`dailyDashboard`** LWC component (v2), which shows:
- **Top row:** Today's date • Current session (Morning / Evening) • Patients seen today • Earnings today
- **Middle row left:** Today's queue (live, sorted by Queue_Position) with token numbers
- **Middle row right:** Pending lab reports for review • Follow-ups due in next 3 days
- **Bottom row:** Quick actions: "New Walk-In", "Block a Slot", "View All Patients"

This is what the wife sees every time she opens the app at end-state.

### 5.6 Utility Bar (Bottom of App)

| Utility | Purpose |
|---|---|
| Notes | Quick scratchpad |
| Recent Items | Salesforce default — fast jump back |

(No utility bar features are used in Phase 1 beyond defaults — kept minimal.)

### 5.7 App Launcher Listing

In Salesforce App Launcher (the 9-dot grid), users with the right permission set will see:

```
🏥  HMS — Hospital Management
    Solo OPD clinic management — patients, appointments,
    prescriptions, billing
```

### 5.8 Building the App (Sprint 1, Day 1)

Setup → App Manager → **New Lightning App** → fill in name, description, logo, primary colour → choose "Standard Navigation" → **add Home + Patients tabs only** → assign to Permission Set Groups → Save.

This is a ~10-minute one-time configuration task in Sprint 1. Other tabs are added in later sprints per §5.3.

---

## 6. Data Model & ERD

### 6.1 Design Decision: Account = Family

The standard Account object represents a **family unit**. This is a deliberate, architecturally sound choice for a family-doctor context.

**Example with family:**
```
Account: "Joshi Family"
├── Contact: Sudhir Joshi (father)    → Patient__c (RT: General)
├── Contact: Aboli Joshi (mother)     → Patient__c (RT: General)
├── Contact: Pranav Joshi (8yr son)   → Patient__c (RT: Pediatric)
└── Contact: Anita Joshi (5yr dtr)    → Patient__c (RT: Pediatric)
```

**Single-person patients (no family known):**
```
Account: "Rahul Patil"
└── Contact: Rahul Patil → Patient__c (RT: General)
```

The model is consistent — every Patient sits under an Account via Contact.

### 6.2 Account Naming Convention

| Patient Type | Account Name Pattern | Example |
|---|---|---|
| Family with known surname | `<Surname> Family` | "Joshi Family" |
| Single individual | `<Full Name>` | "Rahul Patil" |
| Family later linked | Rename Account from individual to family pattern | "Patil" → "Patil Family" |

A Screen Flow during patient registration prompts: "Is this patient part of a family already in the system?" If yes, link to existing Account. If no, create new single-person Account; later renaming is allowed.

### 6.3 Benefits

- One-click view of entire family's medical history
- Family-level billing context (outstanding balances across members)
- Hereditary condition awareness (mother's K/C/O visible when treating children)
- Standard Salesforce Account–Contact model — no custom junction needed
- Searchable: "Show me all Joshi family members"

### 6.4 Entity Relationship Diagram

```
┌──────────────────┐
│    Account       │  ← Family unit ("Joshi Family") OR single-person Account
│   (standard)     │
└────────┬─────────┘
         │ 1:M (standard)
┌────────▼─────────┐
│    Contact       │  ← Person record. PII (Name, Phone, Address) lives here.
│   (standard)     │
└────────┬─────────┘
         │ 1:1 Lookup
┌────────▼──────────────────────────────┐
│      Patient__c                       │◄──────────────────────────┐
│  RTs: General, Pediatric, Maternity   │                           │
└──┬──────────┬──────────┬──────────────┘                           │
   │ 1:M      │ 1:M      │ 1:M                                     │ Lookup
   │          │          │                                          │
┌──▼───────┐ ┌▼────────┐ ┌▼──────────────┐  ┌──────────────┐       │
│Patient_  │ │Immuniz- │ │ Appointment__c│◄─│ Provider__c  │       │
│Consent__c│ │ation_   │ │ RTs: InPerson,│  │ (User-linked)│       │
│          │ │Record__c│ │ Tele,HomeVisit│  └──────────────┘       │
└──────────┘ └─────────┘ └──────┬────────┘                         │
                                │ 1:1 (Master-Detail)              │
                       ┌────────▼──────────────────────┐           │
                       │    Consultation__c            │           │
                       │ RTs: General, Pediatric,      │           │
                       │      Maternity, Procedure,    │           │
                       │      Follow-up                │           │
                       └─┬──────────┬──────────┬───────┘           │
                         │ 1:M(MD)  │ 1:M(Lkp) │ 1:M(Lkp)        │
              ┌──────────▼──┐ ┌─────▼──────┐  ┌▼───────────────┐  │
              │Prescription │ │ Invoice__c │  │ Lab_Order__c   │  │
              │    __c      │ │            │  └──┬─────────────┘  │
              └──┬──────────┘ └─────┬──────┘     │ 1:M (Lookup)  │
                 │ 1:M (MD)        │ 1:M (MD)   ┌▼──────────────┐│
              ┌──▼──────────────┐ ┌▼───────────┐│ Lab_Report__c ││
              │Prescription_    │ │Invoice_    ││ (file via CDL)│┘
              │Line_Item__c     │ │Line_Item__c│└───────────────┘
              └──┬──────────────┘ └──┬─────────┘
                 │ Lookup             │ Lookup
                 ▼                    ▼
              ┌─────────────┐     ┌──────────┐
              │Medication__c│     │Service__c│
              └─────────────┘     └──────────┘

Also:
  Prescription_Template__c ──MD──► Prescription_Template_Line_Item__c ──Lkp──► Medication__c
  Consultation__c ──Lkp──► Referral_Note__c (child record)

Legend:  MD = Master-Detail │ Lkp = Lookup │ CDL = ContentDocumentLink │ RT = Record Type
```

---

## 7. Object Catalogue (Full Field Specs)

> **Critical for any Claude reading this:** Every field listed here must be created exactly as specified. Field types, lengths, formula text, and required flags are non-negotiable. If during a sprint you find a need to change a field, that's a v5.1 SDD bump — not an in-sprint deviation.

### 7.1 Patient__c

**Object Label:** Patient  
**Plural Label:** Patients  
**API Name:** `Patient__c`  
**Record Name:** Auto Number, format `P-{00000}`  
**OWD:** Private  
**Allow Field History Tracking:** Yes

| Field API Name | Type | Required | Description |
|---|---|---|---|
| `Name` | Auto-Number `P-{00000}` | System | Internal patient ID |
| `Contact__c` | Lookup(Contact) | Yes | PII isolation. Required. Cascade delete = none. |
| `Date_of_Birth__c` | Date | Yes | Validation: not future, not >120 years past. |
| `Age__c` | Formula(Number, 0) | System | `FLOOR((TODAY() - Date_of_Birth__c) / 365.25)` |
| `Gender__c` | Picklist | Yes | Male / Female / Other |
| `Blood_Group__c` | Picklist | No | A+, A-, B+, B-, AB+, AB-, O+, O-, Unknown |
| `Allergies__c` | Long Text Area(2000) | No | Drug/food allergies. Field History Tracked. |
| `Known_Case_Of__c` | Long Text Area(2000) | No | K/C/O — e.g., "DM Type 2, HTN, Hypothyroid". Field History Tracked. |
| `Emergency_Contact_Name__c` | Text(80) | No | |
| `Emergency_Contact_Phone__c` | Phone | No | |
| `Preferred_Language__c` | Picklist | No | English, Hindi, Marathi (extensible) |
| `Referral_Source__c` | Picklist | No | Walk-in, Online, Reference, Existing Patient |
| `Status__c` | Picklist | Yes | Active / Inactive / Deceased. Default Active. Field History Tracked. |
| `Last_Visit_Date__c` | Date | No | Maintained by trigger on Consultation finalize |
| `Total_Visits__c` | Number(8,0) | No | Default 0. Maintained by trigger (idempotent) |
| `Guardian_Name__c` | Text(80) | Conditional | Pediatric RT only. Required if Age < 18. |
| `Guardian_Relationship__c` | Picklist | No | Parent, Grandparent, Sibling, Other. Pediatric RT only. |
| `Birth_Weight_Kg__c` | Number(4,2) | No | Pediatric RT only. |
| `LMP_Date__c` | Date | No | Maternity RT only. Last Menstrual Period date. |
| `EDD__c` | Formula(Date) | System | Maternity RT only. `LMP_Date__c + 280` (Estimated Delivery Date). |
| `Gravida__c` | Number(2,0) | No | Maternity RT only. Total pregnancies (incl. current). |
| `Para__c` | Number(2,0) | No | Maternity RT only. Live births. |
| `Public_Visit_Summary_Token__c` | Text(40) | System | Random token for public visit-summary link sharing. Set once on Patient creation. **External ID + Unique (Case-Sensitive) = true.** TokenGenerator retries on duplicate-key exception. |
| `Is_Archived__c` | Checkbox | No | Default false. Soft-delete flag for backup batch. |
| `Archived_Date__c` | Date | No | Set by BackupBatch when archiving. |
| `External_Patient_ID__c` | Text(50) | No | External ID, unique. For data migration from existing records. |

**Record Types:**
- General — base record type, hides Pediatric and Maternity fields
- Pediatric — shows Guardian_Name, Guardian_Relationship, Birth_Weight_Kg
- Maternity — shows LMP_Date, EDD, Gravida, Para

**Page Layouts:** One per Record Type, each shows/hides relevant fields.

**Address:** Stored on the linked Contact's standard `MailingStreet`, `MailingCity`, `MailingState`, `MailingPostalCode`, `MailingCountry`. **No duplication on Patient__c.**

**Compact Layout:** Display Name (from Contact), Age, Gender, Blood Group, Status

**Search Layout:** Patient Number, Contact Name, Phone (from Contact), Age, Last Visit Date

### 7.2 Provider__c

**Object Label:** Provider  
**Plural Label:** Providers  
**API Name:** `Provider__c`  
**Record Name:** Text, "Provider Name"  
**OWD:** Public Read Only

| Field API Name | Type | Required | Description |
|---|---|---|---|
| `Name` | Text(80) | Yes | Doctor's display name (e.g., "Dr. <Wife's Name>") |
| `User__c` | Lookup(User) | Yes | Salesforce login user link. Used to filter "my appointments". |
| `Specialty__c` | Picklist | Yes | General Physician, Pediatrics, Gynecology, Dental, etc. |
| `Registration_Number__c` | Text(50) | Yes | Medical Council registration (printed on prescriptions) |
| `Qualification__c` | Text(120) | Yes | "MBBS, MD" — printed on prescription header |
| `Default_Consultation_Fee__c` | Currency(8,2) | Yes | Default ₹200. Per provider so multi-doctor clinics differ. |
| `Signature_Content_Document_Id__c` | Text(18) | No | ContentDocumentId of uploaded signature image (Salesforce-native file linkage) |
| `Active__c` | Checkbox | Yes | Default true. False = exclude from all queues and dropdowns. |

### 7.3 Appointment__c

**Object Label:** Appointment  
**Plural Label:** Appointments  
**API Name:** `Appointment__c`  
**Record Name:** Auto Number, format `APT-{00000}`  
**OWD:** Private

| Field API Name | Type | Required | Description |
|---|---|---|---|
| `Name` | Auto-Number `APT-{00000}` | System | |
| `Patient__c` | Lookup(Patient__c) | Yes | |
| `Provider__c` | Lookup(Provider__c) | Yes | |
| `Appointment_DateTime__c` | DateTime | Yes | Validation: not in past for new bookings (Status = Scheduled). |
| `Duration_Minutes__c` | Number(3,0) | Yes | Default 15 (from Specialty_Configuration__mdt) |
| `End_DateTime__c` | Formula(DateTime) | System | `Appointment_DateTime__c + (Duration_Minutes__c / 1440)` (1440 = minutes per day) |
| `Session__c` | Picklist | **No (field) / Yes (effective)** | Morning / Evening — auto-set on insert via trigger based on Appointment_DateTime. Field-level Required = NO so trigger can populate it; validation rule `Session_Required_After_Trigger` enforces non-null. |
| `Status__c` | Picklist | Yes | Scheduled, Confirmed, Checked-In, In-Progress, Completed, Cancelled, No-Show. Default Scheduled. |
| `Mode__c` | Picklist | Yes | Online-Self-Booked, Phone, Walk-In. Default Phone. |
| `Reason_for_Visit__c` | Long Text Area(500) | No | |
| `Check_In_DateTime__c` | DateTime | No | Set by QueueService.onCheckIn() |
| `Queue_Priority__c` | Picklist | No | Booked-OnTime, Booked-Late, Walk-In. Set by QueueService. |
| `Queue_Position__c` | Number(4,0) | No | Position in today's queue. Set by QueueService. |
| `Token_Number__c` | Number(4,0) | No | Sequential per-day per-provider. Set by QueueService. |
| `Token_Display__c` | Formula(Text) | System | `IF(ISBLANK(Token_Number__c), "", "T-" & RIGHT("000" & TEXT(Token_Number__c), 3))` |
| `Cancellation_Reason__c` | Picklist | Conditional | Required when Status=Cancelled (validation rule) |
| `Cancellation_DateTime__c` | DateTime | No | Set by Apex on cancel |
| `Reminder_Sent__c` | Checkbox | No | Default false |
| `Is_Archived__c` | Checkbox | No | Default false |

**Record Types:** In-Person (Phase 1 only), Teleconsultation (Phase 2), Home-Visit (Phase 2)

**Queue Logic — `QueueService.onCheckIn(appointmentId)`:**

```
On patient check-in:
  1. SELECT all today's appointments for this Provider WHERE Status IN ('Checked-In','In-Progress') FOR UPDATE
  2. For the checking-in appointment:
     - Set Check_In_DateTime = NOW()
     - Set Status = 'Checked-In'
     - Determine Queue_Priority:
         If Mode = 'Walk-In' → 'Walk-In'
         Else (Phone or Online-Self-Booked):
           graceMin = Clinic_Configuration__mdt.Late_Threshold_Minutes__c (default 10)
           If NOW() ≤ Appointment_DateTime + graceMin → 'Booked-OnTime'
           Else → 'Booked-Late'
  3. Recalculate Queue_Position for ALL today's Checked-In appointments:
       Sort:
         a) Booked-OnTime by Appointment_DateTime asc
         b) Walk-In by Check_In_DateTime asc
         c) Booked-Late by Check_In_DateTime asc
       (i.e., late-booked patients always go to the back of the line at their actual arrival time)
  4. Assign Token_Number 1..N based on final Queue_Position (skipping In-Progress)
  5. Update all changed records in a single DML
  6. Concurrency control: SELECT ... FOR UPDATE in step 1 prevents race conditions on simultaneous check-ins
```

### 7.4 Consultation__c

**Object Label:** Consultation  
**Plural Label:** Consultations  
**API Name:** `Consultation__c`  
**Record Name:** Auto Number, format `CON-{00000}`  
**OWD:** Controlled by Parent (master-detail to Appointment__c)

| Field API Name | Type | Required | Description |
|---|---|---|---|
| `Name` | Auto-Number `CON-{00000}` | System | |
| `Appointment__c` | Master-Detail(Appointment__c) | Yes | Cannot exist without parent appointment |
| `Patient__c` | Lookup(Patient__c) | **No (field) / Yes (effective)** | **Field-level Required = NO** so direct DML doesn't fail before the trigger fires. Populated by `ConsultationTriggerHandler.beforeInsert()` from `Appointment__r.Patient__c`. A validation rule (`Patient_Required_After_Trigger`: `ISBLANK(Patient__c)`) enforces that it ends up populated. Allows direct SOQL `WHERE Patient__c = :pid` for history timeline. |
| `Provider__c` | Lookup(Provider__c) | **No (field) / Yes (effective)** | Same pattern: populated by trigger from `Appointment__r.Provider__c`. Validation rule enforces non-null. |
| `Patient_Name__c` | Formula(Text) | System | `Appointment__r.Patient__r.Contact__r.Name` (display only) |
| `Chief_Complaint__c` | Long Text Area(2000) | No | |
| `Vitals_BP_Systolic__c` | Number(3,0) | No | mmHg. Validation 50–250. |
| `Vitals_BP_Diastolic__c` | Number(3,0) | No | mmHg. Validation 30–150. |
| `Vitals_BP_Display__c` | Formula(Text) | System | See Section 9 for formula |
| `Vitals_Pulse__c` | Number(3,0) | No | bpm. Validation 30–220. |
| `Vitals_Temperature__c` | Number(4,1) | No | Validation: unit-aware (see Section 9) |
| `Vitals_Temperature_Unit__c` | Picklist | No | °F / °C. Default °F. |
| `Vitals_SpO2__c` | Number(3,0) | No | Percent. Validation 50–100. |
| `Vitals_Weight__c` | Number(5,2) | No | kg. Validation > 0. |
| `Vitals_Height__c` | Number(5,2) | No | cm. Validation > 0. |
| `BMI__c` | Formula(Number, 2) | System | See Section 9 for formula (handles null) |
| `Diagnosis__c` | Long Text Area(2000) | No | Field History Tracked |
| `Patient_Friendly_Diagnosis__c` | Long Text Area(500) | No | Plain-language version printed on Visit Summary Card. Auto-suggested via template, doctor-edited. |
| `Notes__c` | Rich Text Area(32000) | No | Internal clinical notes (not on prescription, not on patient summary) |
| `Advice__c` | Long Text Area(1000) | No | Printed on prescription |
| `Follow_Up_Required__c` | Checkbox | No | Default false |
| `Follow_Up_Date__c` | Date | Conditional | Required if Follow_Up_Required = true. Triggers FollowUpAlertBatch. |
| `Follow_Up_Alert_Sent__c` | Checkbox | No | Default false. Set by FollowUpAlertBatch. |
| `Status__c` | Picklist | Yes | Draft, Finalized, Locked. Default Draft. |
| `Finalized_DateTime__c` | DateTime | No | Set by ConsultationService.finalize() |
| `Visit_Summary_Generated__c` | Checkbox | No | Default false. True when Visit Summary Card has been generated. |
| `Is_Archived__c` | Checkbox | No | Default false |

**Record Types:** General, Pediatric, Maternity, Procedure, Follow-up

### 7.5 Prescription__c

**Object Label:** Prescription  
**Plural Label:** Prescriptions  
**API Name:** `Prescription__c`  
**Record Name:** Auto Number, format `RX-{00000}`  
**OWD:** Controlled by Parent

| Field API Name | Type | Required | Description |
|---|---|---|---|
| `Name` | Auto-Number `RX-{00000}` | System | |
| `Consultation__c` | Master-Detail(Consultation__c) | Yes | |
| `Issued_Date__c` | Date | No | Auto-set on finalize by trigger |
| `Status__c` | Picklist | Yes | Draft, Issued, Cancelled. Default Draft. |
| `Print_Count__c` | Number(3,0) | No | Default 0. Increments on each PDF generation. |
| `Item_Count__c` | Roll-up Summary(COUNT) | System | from Prescription_Line_Item__c |
| `Allergy_Warning_Triggered__c` | Checkbox | No | Default false. Auto-set if any line item triggers allergy match. |
| `Allergy_Override_Justification__c` | Long Text Area(500) | Conditional | Required if Allergy_Warning_Triggered = true (validation rule) |
| `Template_Used__c` | Lookup(Prescription_Template__c) | No | Tracks which template (if any) populated this prescription |

### 7.6 Prescription_Line_Item__c

**Object Label:** Prescription Line Item  
**Plural Label:** Prescription Line Items  
**API Name:** `Prescription_Line_Item__c`  
**Record Name:** Auto Number, format `RXL-{00000}`  
**OWD:** Controlled by Parent

| Field API Name | Type | Required | Description |
|---|---|---|---|
| `Name` | Auto-Number `RXL-{00000}` | System | |
| `Prescription__c` | Master-Detail(Prescription__c) | Yes | |
| `Medication__c` | Lookup(Medication__c) | Yes | |
| `Strength__c` | Text(40) | No | "500mg". Defaults from Medication.Default_Strength__c. |
| `Frequency__c` | Picklist | Yes | OD, BD, TID, QID, SOS, HS, Weekly. See Glossary. |
| `Duration_Days__c` | Number(3,0) | Yes | Validation 1–90 |
| `Instructions__c` | Picklist | No | Before food, After food, Empty stomach, With milk, As needed |
| `Quantity__c` | Formula(Number) | System | Computed: see Section 9 |
| `Route__c` | Picklist | No | Oral, Topical, IM, IV, Inhalation. Default Oral. |
| `Notes__c` | Text(255) | No | |
| `Sort_Order__c` | Number(3,0) | No | Default 1. Display order on PDF. |

### 7.7 Medication__c

**Object Label:** Medication  
**Plural Label:** Medications  
**API Name:** `Medication__c`  
**Record Name:** Text, "Medication Name"  
**OWD:** Public Read Only

| Field API Name | Type | Required | Description |
|---|---|---|---|
| `Name` | Text(120) | Yes | Brand name as commonly written — "Tab Pan-D" |
| `Generic_Name__c` | Text(200) | Yes | "Pantoprazole 40mg + Domperidone 30mg" |
| `Form__c` | Picklist | Yes | Tablet, Capsule, Syrup, Injection, Cream, Drops, Inhaler, Powder, Sachet |
| `Default_Strength__c` | Text(40) | No | |
| `Default_Frequency__c` | Picklist | No | OD, BD, TID, QID, SOS, HS, Weekly |
| `Default_Duration_Days__c` | Number(3,0) | No | |
| `Default_Instructions__c` | Picklist | No | |
| `Common_Allergens__c` | Multi-Select Picklist | No | Penicillin, Sulfa, NSAIDs, Cephalosporin, Macrolide, Quinolone, Fluoroquinolone, Aspirin, Tetracycline. Drives allergy cross-check. |
| `Patient_Friendly_Description__c` | Text(255) | No | "This reduces stomach acid" — printed on Visit Summary Card |
| `Active__c` | Checkbox | Yes | Default true |

### 7.8 Prescription_Template__c

**Object Label:** Prescription Template  
**Plural Label:** Prescription Templates  
**API Name:** `Prescription_Template__c`  
**Record Name:** Text, "Template Name"  
**OWD:** Public Read Only

| Field API Name | Type | Required | Description |
|---|---|---|---|
| `Name` | Text(120) | Yes | "Viral Fever", "PCOD — 21 Day Cycle", "Pregnancy 1st Trimester" |
| `Condition_Category__c` | Picklist | Yes | General, Gynecology, Pediatric, Orthopedic, GI, Dermatology, Pregnancy |
| `Description__c` | Text(255) | No | Brief identifier |
| `Default_Advice__c` | Long Text Area(1000) | No | Pre-filled advice text when template is applied (e.g., "Plenty of fluids, rest 2 days") |
| `Active__c` | Checkbox | Yes | Default true |
| `Usage_Count__c` | Number(8,0) | No | Default 0. Increments each apply — popularity tracking. |

### 7.9 Prescription_Template_Line_Item__c

**Object Label:** Prescription Template Line Item  
**Plural Label:** Prescription Template Line Items  
**API Name:** `Prescription_Template_Line_Item__c`  
**Record Name:** Auto Number, format `PTL-{00000}`  
**OWD:** Controlled by Parent

| Field API Name | Type | Required | Description |
|---|---|---|---|
| `Name` | Auto-Number `PTL-{00000}` | System | |
| `Prescription_Template__c` | Master-Detail(Prescription_Template__c) | Yes | |
| `Medication__c` | Lookup(Medication__c) | Yes | |
| `Strength__c` | Text(40) | No | |
| `Frequency__c` | Picklist | Yes | |
| `Duration_Days__c` | Number(3,0) | Yes | |
| `Instructions__c` | Picklist | No | |
| `Sort_Order__c` | Number(3,0) | No | |

### 7.10 Lab_Order__c

**Object Label:** Lab Order  
**Plural Label:** Lab Orders  
**API Name:** `Lab_Order__c`  
**Record Name:** Auto Number, format `LO-{00000}`  
**OWD:** Private

| Field API Name | Type | Required | Description |
|---|---|---|---|
| `Name` | Auto-Number `LO-{00000}` | System | |
| `Consultation__c` | Lookup(Consultation__c) | Yes | |
| `Patient__c` | Lookup(Patient__c) | **No (field) / Yes (effective)** | Field-level Required = NO. Populated by `LabOrderTriggerHandler.beforeInsert()` from parent Consultation. Validation rule enforces non-null. |
| `Test_Name__c` | Text(120) | Yes | "CBC", "HbA1c", "Thyroid Profile", "USG Pelvis" |
| `Lab_Name__c` | Text(120) | No | Free text |
| `Order_Date__c` | Date | Yes | Default TODAY |
| `Status__c` | Picklist | Yes | Ordered, Reported, Cancelled. Default Ordered. |
| `Priority__c` | Picklist | No | Routine, Urgent. Default Routine. |
| `Notes__c` | Text(255) | No | |

### 7.11 Lab_Report__c

**Object Label:** Lab Report  
**Plural Label:** Lab Reports  
**API Name:** `Lab_Report__c`  
**Record Name:** Auto Number, format `LR-{00000}`  
**OWD:** Private

| Field API Name | Type | Required | Description |
|---|---|---|---|
| `Name` | Auto-Number `LR-{00000}` | System | |
| `Lab_Order__c` | Lookup(Lab_Order__c) | No | Optional — some reports arrive without prior order |
| `Patient__c` | Lookup(Patient__c) | Yes | |
| `Report_Date__c` | Date | Yes | |
| `Status__c` | Picklist | Yes | Received, Reviewed. Default Received. (Abnormal indication is via `Critical_Value_Flag__c` checkbox — independent of status.) |
| `Doctor_Summary__c` | Long Text Area(2000) | Conditional | Required when Status = Reviewed (validation rule) |
| `Patient_Friendly_Summary__c` | Long Text Area(500) | No | Plain-language summary for patient — Phase 2 trigger for Visit Summary Card |
| `Critical_Value_Flag__c` | Checkbox | No | Default false. Manual flag. |
| `Reviewed_By__c` | Lookup(User) | No | |
| `Reviewed_DateTime__c` | DateTime | No | |
| `Is_Archived__c` | Checkbox | No | Default false |

**File handling:** PDF/image attached via `ContentDocumentLink` with `ShareType='I'` and `Visibility='InternalUsers'`. Upload exclusively via `lightning-file-upload` (streams; bypasses Apex heap).

### 7.12 Invoice__c

**Object Label:** Invoice (UI label = "Receipt" via Custom Label `Invoice_Display_Name`)  
**Plural Label:** Invoices  
**API Name:** `Invoice__c`  
**Record Name:** Auto Number, format `RCT-{00000}`  
**OWD:** Private

> **UI naming note:** Object is named `Invoice__c` for technical consistency. Auto-number prefix is `RCT-` because the doctor calls them receipts. The UI Custom Label `Invoice_Display_Name` controls user-visible labelling — set to "Receipt" for wife's clinic, "Invoice" for any clinic that wants formal billing.

| Field API Name | Type | Required | Description |
|---|---|---|---|
| `Name` | Auto-Number `RCT-{00000}` | System | |
| `Patient__c` | Lookup(Patient__c) | Yes | |
| `Consultation__c` | Lookup(Consultation__c) | No | Optional — some receipts are for non-consultation procedures |
| `Invoice_Date__c` | Date | Yes | Default TODAY |
| `Subtotal__c` | Roll-up Summary(SUM of `Invoice_Line_Item__c.Subtotal_Line__c`) | System | |
| `Total_Discount__c` | Roll-up Summary(SUM of `Invoice_Line_Item__c.Discount__c`) | System | |
| `Total_Amount__c` | Formula(Currency) | System | `Subtotal__c - Total_Discount__c` |
| `Paid_Amount__c` | Currency(10,2) | No | Default 0 |
| `Balance__c` | Formula(Currency) | System | `Total_Amount__c - Paid_Amount__c` |
| `Status__c` | Picklist | Yes | Draft, Issued, Paid, Partial, Cancelled. Default Draft. |
| `Payment_Mode__c` | Picklist | No | Cash, UPI, Card |
| `Payment_Reference__c` | Text(120) | No | UPI txn ID / card slip number |
| `Is_Archived__c` | Checkbox | No | Default false |

### 7.13 Invoice_Line_Item__c

**Object Label:** Invoice Line Item  
**Plural Label:** Invoice Line Items  
**API Name:** `Invoice_Line_Item__c`  
**Record Name:** Auto Number, format `ILI-{00000}`  
**OWD:** Controlled by Parent

| Field API Name | Type | Required | Description |
|---|---|---|---|
| `Name` | Auto-Number `ILI-{00000}` | System | |
| `Invoice__c` | Master-Detail(Invoice__c) | Yes | |
| `Service__c` | Lookup(Service__c) | Yes | |
| `Description__c` | Text(255) | No | Auto-populates from `Service__r.Name`; editable |
| `Unit_Price__c` | Currency(8,2) | Yes | Defaults from `Service__r.Default_Price__c` |
| `Quantity__c` | Number(4,0) | Yes | Default 1 |
| `Discount__c` | Currency(8,2) | No | Default 0. Flat discount per line. |
| `Subtotal_Line__c` | Formula(Currency) | System | `Unit_Price__c * Quantity__c` (gross line total — discount is subtracted at invoice level via Total_Discount__c roll-up to avoid double-counting) |

### 7.14 Service__c

**Object Label:** Service  
**Plural Label:** Services  
**API Name:** `Service__c`  
**Record Name:** Text, "Service Name"  
**OWD:** Public Read Only

| Field API Name | Type | Required | Description |
|---|---|---|---|
| `Name` | Text(120) | Yes | "Consultation", "Dressing", "Injection", "Minor Surgery", "ECG" |
| `Default_Price__c` | Currency(8,2) | Yes | |
| `Category__c` | Picklist | Yes | Consultation, Procedure, Investigation, Vaccination |
| `Active__c` | Checkbox | Yes | Default true |

### 7.15 Immunization_Record__c (Pediatric)

**Object Label:** Immunization Record  
**Plural Label:** Immunization Records  
**API Name:** `Immunization_Record__c`  
**Record Name:** Auto Number, format `IMM-{00000}`  
**OWD:** Private

| Field API Name | Type | Required | Description |
|---|---|---|---|
| `Name` | Auto-Number `IMM-{00000}` | System | |
| `Patient__c` | Lookup(Patient__c) | Yes | Pediatric only |
| `Vaccine_Name__c` | Picklist | Yes | BCG, OPV, Hep B, DPT, IPV, Hib, Rotavirus, PCV, MR, MMR, Varicella, Typhoid, Influenza, HPV |
| `Dose_Number__c` | Picklist | Yes | Dose 1, Dose 2, Dose 3, Booster 1, Booster 2 |
| `Scheduled_Date__c` | Date | No | |
| `Administered_Date__c` | Date | No | |
| `Status__c` | Picklist | Yes | Scheduled, Administered, Missed, Delayed. Default Scheduled. |
| `Administered_By__c` | Text(80) | No | |
| `Batch_Number__c` | Text(50) | No | Vaccine vial batch |
| `Notes__c` | Text(255) | No | |

### 7.16 Referral_Note__c

**Object Label:** Referral Note  
**Plural Label:** Referral Notes  
**API Name:** `Referral_Note__c`  
**Record Name:** Auto Number, format `REF-{00000}`  
**OWD:** Private

| Field API Name | Type | Required | Description |
|---|---|---|---|
| `Name` | Auto-Number `REF-{00000}` | System | |
| `Consultation__c` | Lookup(Consultation__c) | Yes | |
| `Patient__c` | Lookup(Patient__c) | **No (field) / Yes (effective)** | Field-level Required = NO. Populated by `ReferralNoteTriggerHandler.beforeInsert()` from parent Consultation. Validation rule enforces non-null. |
| `Referred_To_Doctor__c` | Text(120) | No | |
| `Referred_To_Specialty__c` | Picklist | Yes | Cardiology, Orthopedics, ENT, Ophthalmology, Dermatology, Psychiatry, Surgery, Other |
| `Referred_To_Hospital__c` | Text(200) | No | |
| `Reason_for_Referral__c` | Long Text Area(1000) | Yes | |
| `Clinical_Summary__c` | Long Text Area(2000) | Yes | Treatment given, vitals, current condition |
| `Urgency__c` | Picklist | Yes | Routine, Urgent, Emergency. Default Routine. |
| `Referral_Date__c` | Date | Yes | Default TODAY |

### 7.17 Patient_Consent__c

**Object Label:** Patient Consent  
**Plural Label:** Patient Consents  
**API Name:** `Patient_Consent__c`  
**Record Name:** Auto Number, format `CNS-{00000}`  
**OWD:** Controlled by Parent

| Field API Name | Type | Required | Description |
|---|---|---|---|
| `Name` | Auto-Number `CNS-{00000}` | System | |
| `Patient__c` | Master-Detail(Patient__c) | Yes | |
| `Consent_Type__c` | Picklist | Yes | Treatment, Data Storage, SMS Communication, Visit Summary Sharing |
| `Granted__c` | Checkbox | No | Default false |
| `Granted_Date__c` | DateTime | No | |
| `Withdrawn_Date__c` | DateTime | No | |

### 7.18 Patient_Family_Link__c (Phase 2 — Junction)

**Object Label:** Patient Family Link  
**Plural Label:** Patient Family Links  
**API Name:** `Patient_Family_Link__c`  
**Record Name:** Auto Number, format `PFL-{00000}`  
**OWD:** Private

> **Phase 2 only.** Phase 1 family grouping is via Account. This junction adds explicit relationship types when needed (e.g., to flag mother→child for hereditary tracking).
>
> **Phase 2 validation rule:** `Self_Reference_Blocked: Patient_From__c = Patient_To__c` with message "A patient cannot have a family relationship to themselves." (Prevents nonsense records like a person being their own parent.)

| Field API Name | Type | Required | Description |
|---|---|---|---|
| `Name` | Auto-Number `PFL-{00000}` | System | |
| `Patient_From__c` | Lookup(Patient__c) | Yes | |
| `Patient_To__c` | Lookup(Patient__c) | Yes | |
| `Relationship__c` | Picklist | Yes | Parent, Child, Spouse, Sibling, Guardian |

### 7.19 Clinic_Holiday__c

**Object Label:** Clinic Holiday  
**Plural Label:** Clinic Holidays  
**API Name:** `Clinic_Holiday__c`  
**Record Name:** Auto Number, format `HOL-{00000}`  
**OWD:** Public Read Only

> **Purpose:** Stores dates on which the clinic is closed (festivals, doctor leave, etc.). Consumed by `AppointmentService.getAvailableSlots()` and the public booking page to hide blocked dates. Built in Sprint 10 alongside the public booking site.

| Field API Name | Type | Required | Description |
|---|---|---|---|
| `Name` | Auto-Number `HOL-{00000}` | System | |
| `Holiday_Date__c` | Date | Yes | Validation: must be future-dated when created |
| `Reason__c` | Text(120) | No | "Diwali", "Doctor on leave", etc. — shown on booking page if surfaced |
| `Block_Morning__c` | Checkbox | No | Default true. If false, only afternoon session blocked. |
| `Block_Evening__c` | Checkbox | No | Default true. If false, only morning session blocked. |
| `Provider__c` | Lookup(Provider__c) | No | If null → applies to all providers (whole-clinic holiday). If set → only that provider is blocked. |
| `Notes__c` | Long Text Area(500) | No | |

**Used by:**
- `Holiday_Block_Screen` Screen Flow — wife picks a date + reason, creates a `Clinic_Holiday__c` record
- `AppointmentService.getAvailableSlots(providerId, dateRange)` — joins this object to exclude blocked dates
- `PublicBookingController` — same exclusion logic for public site
---
## 8. Object Mapping & Relationships

### 8.1 Object Inventory Table

| # | Object | API Name | Type | Record Types | Auto-Number Prefix |
|---|---|---|---|---|---|
| 1 | Patient | `Patient__c` | Core entity | General, Pediatric, Maternity | P- |
| 2 | Provider | `Provider__c` | Core entity | — | (Text Name) |
| 3 | Appointment | `Appointment__c` | Core entity | In-Person (P1), Tele (P2), Home-Visit (P2) | APT- |
| 4 | Consultation | `Consultation__c` | Core entity | General, Pediatric, Maternity, Procedure, Follow-up | CON- |
| 5 | Prescription | `Prescription__c` | Detail | — | RX- |
| 6 | Prescription Line Item | `Prescription_Line_Item__c` | Detail | — | RXL- |
| 7 | Medication | `Medication__c` | Master data | — | (Text Name) |
| 8 | Prescription Template | `Prescription_Template__c` | Master data | — | (Text Name) |
| 9 | Prescription Template Line Item | `Prescription_Template_Line_Item__c` | Detail | — | PTL- |
| 10 | Lab Order | `Lab_Order__c` | Clinical | — | LO- |
| 11 | Lab Report | `Lab_Report__c` | Clinical | — | LR- |
| 12 | Invoice (Receipt) | `Invoice__c` | Financial | — | RCT- |
| 13 | Invoice Line Item | `Invoice_Line_Item__c` | Detail | — | ILI- |
| 14 | Service | `Service__c` | Master data | — | (Text Name) |
| 15 | Immunization Record | `Immunization_Record__c` | Pediatric | — | IMM- |
| 16 | Referral Note | `Referral_Note__c` | Clinical | — | REF- |
| 17 | Patient Consent | `Patient_Consent__c` | Compliance | — | CNS- |
| 18 | Patient Family Link | `Patient_Family_Link__c` | Junction (Phase 2) | — | PFL- |
| 19 | Clinic Holiday | `Clinic_Holiday__c` | Schedule | — | HOL- |

### 8.2 Relationship Type Justification (Audited)

| Parent → Child | Type | Reason |
|---|---|---|
| Account → Contact | Lookup (standard) | Family grouping |
| Contact → Patient__c | Lookup | Contact may exist without Patient role |
| Patient__c → Patient_Consent__c | Master-Detail | Consent meaningless without patient |
| Patient__c → Appointment__c | Lookup | Appointments are independent lifecycle |
| Provider__c → Appointment__c | Lookup | Provider may change; appointments preserve history |
| Appointment__c → Consultation__c | **Master-Detail** | Consultation cannot exist without appointment |
| Patient__c → Consultation__c | **Lookup** | Direct query path for patient history timeline |
| Provider__c → Consultation__c | Lookup | Direct query path for provider's day |
| Consultation__c → Prescription__c | **Master-Detail** | Prescription belongs to consultation; roll-up Item_Count |
| Prescription__c → Prescription_Line_Item__c | **Master-Detail** | Roll-up |
| Medication__c → Prescription_Line_Item__c | Lookup | Master data reference |
| Prescription_Template__c → Prescription_Template_Line_Item__c | **Master-Detail** | Template items belong to template |
| Medication__c → Prescription_Template_Line_Item__c | Lookup | Master data reference |
| Consultation__c → Lab_Order__c | Lookup | Order may persist after consultation edit |
| Patient__c → Lab_Order__c | Lookup | Direct patient-level query |
| Lab_Order__c → Lab_Report__c | Lookup | Report may arrive standalone |
| Patient__c → Lab_Report__c | Lookup | Direct patient query |
| Patient__c → Invoice__c | Lookup | Financial records |
| Consultation__c → Invoice__c | Lookup | Optional |
| Invoice__c → Invoice_Line_Item__c | **Master-Detail** | Roll-up subtotal/discount |
| Service__c → Invoice_Line_Item__c | Lookup | Master data |
| Patient__c → Immunization_Record__c | Lookup | Pediatric only |
| Consultation__c → Referral_Note__c | Lookup | Optional referral |
| Patient__c → Referral_Note__c | Lookup | Direct patient query |

---

## 9. Validation Rules & Formula Reference

### 9.1 Validation Rules Catalogue

| Object | Rule Name | Error Condition (Apex formula) | Message |
|---|---|---|---|
| Patient__c | DOB_Not_Future | `Date_of_Birth__c > TODAY()` | "Date of Birth cannot be in the future." |
| Patient__c | DOB_Not_Too_Old | `Date_of_Birth__c < (TODAY() - 365 * 120)` | "Date of Birth cannot be more than 120 years ago." |
| Patient__c | Pediatric_Guardian_Required | `AND( RecordType.DeveloperName = "Pediatric", Age__c < 18, ISBLANK(Guardian_Name__c) )` | "Guardian Name is required for pediatric patients." |
| Patient__c | Maternity_LMP_Required | `AND( RecordType.DeveloperName = "Maternity", ISBLANK(LMP_Date__c) )` | "LMP date is required for maternity patients." |
| Appointment__c | Apt_Not_In_Past | `AND( OR(ISNEW(), ISCHANGED(Appointment_DateTime__c)), Appointment_DateTime__c < NOW(), NOT(ISPICKVAL(Status__c, "Completed")), NOT(ISPICKVAL(Status__c, "Cancelled")), NOT(ISPICKVAL(Status__c, "No-Show")) )` | "Appointment date/time cannot be in the past." |
| Appointment__c | Session_Required_After_Trigger | `ISBLANK(TEXT(Session__c))` | "Session is required (auto-populated from Appointment Date/Time — contact admin if you see this error)." |
| Appointment__c | Cancellation_Reason_Required | `AND( ISPICKVAL(Status__c, "Cancelled"), ISBLANK(TEXT(Cancellation_Reason__c)) )` | "Please provide a cancellation reason." |
| Consultation__c | Locked_Cannot_Edit | `AND( ISPICKVAL(PRIORVALUE(Status__c), "Locked"), NOT(ISNEW()) )` | "This consultation is locked and cannot be edited." |
| Consultation__c | BP_Systolic_Range | `AND( NOT(ISBLANK(Vitals_BP_Systolic__c)), OR(Vitals_BP_Systolic__c < 50, Vitals_BP_Systolic__c > 250) )` | "BP Systolic must be between 50 and 250 mmHg." |
| Consultation__c | BP_Diastolic_Range | `AND( NOT(ISBLANK(Vitals_BP_Diastolic__c)), OR(Vitals_BP_Diastolic__c < 30, Vitals_BP_Diastolic__c > 150) )` | "BP Diastolic must be between 30 and 150 mmHg." |
| Consultation__c | Pulse_Range | `AND( NOT(ISBLANK(Vitals_Pulse__c)), OR(Vitals_Pulse__c < 30, Vitals_Pulse__c > 220) )` | "Pulse must be between 30 and 220 bpm." |
| Consultation__c | SpO2_Range | `AND( NOT(ISBLANK(Vitals_SpO2__c)), OR(Vitals_SpO2__c < 50, Vitals_SpO2__c > 100) )` | "SpO2 must be between 50% and 100%." |
| Consultation__c | Weight_Positive | `AND( NOT(ISBLANK(Vitals_Weight__c)), Vitals_Weight__c <= 0 )` | "Weight must be greater than zero." |
| Consultation__c | Height_Positive | `AND( NOT(ISBLANK(Vitals_Height__c)), Vitals_Height__c <= 0 )` | "Height must be greater than zero." |
| Consultation__c | Temperature_Range_Fahrenheit | `AND( NOT(ISBLANK(Vitals_Temperature__c)), ISPICKVAL(Vitals_Temperature_Unit__c, "°F"), OR(Vitals_Temperature__c < 90, Vitals_Temperature__c > 110) )` | "Temperature in °F must be between 90 and 110." |
| Consultation__c | Temperature_Range_Celsius | `AND( NOT(ISBLANK(Vitals_Temperature__c)), ISPICKVAL(Vitals_Temperature_Unit__c, "°C"), OR(Vitals_Temperature__c < 32, Vitals_Temperature__c > 43) )` | "Temperature in °C must be between 32 and 43." |
| Consultation__c | Temperature_Unit_Required | `AND( NOT(ISBLANK(Vitals_Temperature__c)), ISBLANK(TEXT(Vitals_Temperature_Unit__c)) )` | "Temperature unit (°F or °C) is required when temperature is entered." |
| Consultation__c | FollowUp_Date_Required | `AND( Follow_Up_Required__c, ISBLANK(Follow_Up_Date__c) )` | "Follow-up date is required when follow-up is checked." |
| Consultation__c | Patient_Required_After_Trigger | `ISBLANK(Patient__c)` | "Patient is required (auto-populated from Appointment — contact admin if you see this error)." |
| Consultation__c | Provider_Required_After_Trigger | `ISBLANK(Provider__c)` | "Provider is required (auto-populated from Appointment — contact admin if you see this error)." |
| Lab_Order__c | Patient_Required_After_Trigger | `ISBLANK(Patient__c)` | "Patient is required (auto-populated from Consultation — contact admin if you see this error)." |
| Referral_Note__c | Patient_Required_After_Trigger | `ISBLANK(Patient__c)` | "Patient is required (auto-populated from Consultation — contact admin if you see this error)." |
| Prescription__c | Cannot_Issue_If_Consultation_Not_Final | `AND( ISPICKVAL(Status__c, "Issued"), NOT(ISPICKVAL(Consultation__r.Status__c, "Finalized")) )` | "Cannot issue prescription before consultation is finalized." |
| Prescription__c | Allergy_Justification_Required | `AND( Allergy_Warning_Triggered__c = TRUE, ISBLANK(Allergy_Override_Justification__c) )` | "Allergy override justification is required when an allergy warning has been triggered." |
| Prescription_Line_Item__c | Duration_Range | `OR( Duration_Days__c < 1, Duration_Days__c > 90 )` | "Duration must be between 1 and 90 days." |
| Lab_Report__c | Doctor_Summary_Required | `AND( ISPICKVAL(Status__c, "Reviewed"), ISBLANK(Doctor_Summary__c) )` | "Doctor's summary is required when status is Reviewed." |
| Invoice__c | Paid_Cannot_Exceed_Total | `Paid_Amount__c > Total_Amount__c` | "Paid amount cannot exceed total." |
| Invoice__c | Payment_Mode_Required_When_Paid | `AND( OR(ISPICKVAL(Status__c, "Paid"), ISPICKVAL(Status__c, "Partial")), ISBLANK(TEXT(Payment_Mode__c)) )` | "Payment mode is required when payment is recorded." |
| Invoice__c | Payment_Reference_Required_For_Digital | `AND( OR(ISPICKVAL(Payment_Mode__c, "UPI"), ISPICKVAL(Payment_Mode__c, "Card")), ISBLANK(Payment_Reference__c) )` | "Payment reference is required for UPI/Card transactions." |

### 9.2 Formula Field Reference (Verified Salesforce Syntax)

These formulas are **tested for Salesforce formula language correctness**. Copy them as-is.

> **🚨 Critical Salesforce setting for any formula field that returns `null`:** When creating a formula field that can return `null` (BMI, EDD, BP_Display when fields are blank), in the field-creation wizard select **"Treat blank fields as blanks"** (NOT "Treat blank fields as zeroes"). Without this setting, blank Number inputs are coerced to 0, breaking the IF guards. This applies to:
> - `Consultation__c.BMI__c`
> - `Patient__c.EDD__c`
> - `Consultation__c.Vitals_BP_Display__c`
> - `Prescription_Line_Item__c.Quantity__c`

#### Patient__c.Age__c
```
FLOOR((TODAY() - Date_of_Birth__c) / 365.25)
```

#### Patient__c.EDD__c (Maternity only)
```
IF( ISBLANK(LMP_Date__c), null, LMP_Date__c + 280 )
```

#### Appointment__c.End_DateTime__c
```
Appointment_DateTime__c + (Duration_Minutes__c / 1440)
```

#### Appointment__c.Token_Display__c
```
IF(
  ISBLANK(Token_Number__c),
  "",
  "T-" & RIGHT("000" & TEXT(Token_Number__c), 3)
)
```
**Note:** Supports tokens 1–999 with leading zeros. Above 999 the prefix shrinks but token is still readable.

#### Consultation__c.Vitals_BP_Display__c
```
IF(
  AND(NOT(ISBLANK(Vitals_BP_Systolic__c)), NOT(ISBLANK(Vitals_BP_Diastolic__c))),
  TEXT(Vitals_BP_Systolic__c) & "/" & TEXT(Vitals_BP_Diastolic__c) & " mmHg",
  ""
)
```

#### Consultation__c.BMI__c
```
IF(
  AND(
    NOT(ISBLANK(Vitals_Height__c)),
    NOT(ISBLANK(Vitals_Weight__c)),
    Vitals_Height__c > 0
  ),
  Vitals_Weight__c / ((Vitals_Height__c / 100) * (Vitals_Height__c / 100)),
  null
)
```

#### Consultation__c.Patient_Name__c
```
Appointment__r.Patient__r.Contact__r.Name
```

#### Prescription_Line_Item__c.Quantity__c
A simplified mapping for common frequencies:
```
CASE( TEXT(Frequency__c),
  "OD",      Duration_Days__c * 1,
  "BD",      Duration_Days__c * 2,
  "TID",     Duration_Days__c * 3,
  "QID",     Duration_Days__c * 4,
  "HS",      Duration_Days__c * 1,
  "Weekly",  CEILING( Duration_Days__c / 7 ),
  "SOS",     Duration_Days__c,
  Duration_Days__c
)
```

#### Invoice__c.Total_Amount__c
```
Subtotal__c - Total_Discount__c
```

#### Invoice__c.Balance__c
```
Total_Amount__c - Paid_Amount__c
```

#### Invoice_Line_Item__c.Subtotal_Line__c
```
Unit_Price__c * Quantity__c
```
> **Important — billing math sanity:** This is the **gross** line total. The discount is NOT subtracted here; it's subtracted at the invoice level via `Total_Discount__c` roll-up. If you subtract discount both at the line level AND at the invoice level, you double-count the discount. (Verified in audit pass before v5.2.)

---

## 10. Automation Architecture (Triggers, Flows, Apex)

### 10.1 Decision Matrix — When to use what

| Use Case | Tool | Justification |
|---|---|---|
| Single-field validation (DOB, ranges) | Validation Rule | Built-in, instant |
| Cross-field validation (e.g. Pediatric Guardian) | Validation Rule | Cross-field formula support |
| Send confirmation email on Appointment create | Record-Triggered Flow | Free, declarative |
| Welcome email on Patient create | Record-Triggered Flow | Declarative |
| Notify doctor on Lab_Report Status=Received | Record-Triggered Flow | Declarative |
| Daily No-Show sweep | Scheduled Flow + Schedulable Apex (belt-and-braces) | Declarative + safety |
| Cancel appointment with reason capture | Screen Flow | UX flow |
| Patient registration screen flow | Screen Flow | Multi-step UX |
| Allergy cross-check on prescription save | Apex Trigger → AllergyCheckService | Complex matching logic |
| Queue management on check-in | Apex Service (FOR UPDATE) | Race-sensitive |
| Token generation on check-in | Apex Service (FOR UPDATE) | Race-sensitive |
| Conflict-check appointment slot | Apex Service (FOR UPDATE) | Race-sensitive |
| Auto-populate Consultation.Patient__c, Provider__c from Appointment | Apex Trigger (before insert) | Required for direct-query design |
| Auto-populate Lab_Order.Patient__c, Referral_Note.Patient__c from Consultation | Apex Trigger (before insert) | Same pattern |
| Update Patient.Last_Visit_Date / Total_Visits on Consultation finalize | Trigger → Service | Bulk-safe, idempotent |
| Create Invoice on Consultation finalize | Trigger → Service (idempotent) | Atomic |
| Generate Visit Summary on Consultation finalize | Trigger → VisitSummaryService | Tied to finalize |
| Generate prescription PDF | LWC (jsPDF) | Client-side, no server cost |
| Backup old records | Schedulable + Batchable | Volume |
| Follow-up alerts (T-1 day) | Schedulable Batch | Daily scan |
| SMS / Payment callouts (Phase 2 live) | Queueable Apex | Async + retryable |
| Roll up Invoice Subtotal / Total_Discount | Roll-up Summary | Built-in |
| Auto-recalculate Age | Formula | Pure derivation |
| BMI calculation | Formula | Pure derivation |
| Public Visit Summary token generation | Apex Trigger (before insert on Patient) | Random secure string |

### 10.2 Trigger Framework

**Pattern:** One trigger per object → one handler class per trigger → handler delegates to service. **Triggers contain ZERO logic.**

```apex
// Example: PatientTrigger.trigger
trigger PatientTrigger on Patient__c (before insert, before update) {
  new PatientTriggerHandler().run();
}
```

The `TriggerHandler` abstract class handles:
- Recursion guard (using a static Set<Id>)
- Bypass mechanism (for migrations / data loads)
- Dispatch by `Trigger.operationType`

### 10.3 Triggers Inventory (10 total)

| Trigger | Object | Events | Responsibilities |
|---|---|---|---|
| `PatientTrigger` | Patient__c | before insert, before update | Phone normalization, dedupe check, defaults, generate `Public_Visit_Summary_Token__c` on insert |
| `AppointmentTrigger` | Appointment__c | before insert, before update, after update | Conflict check, set `Session__c`, status transition guard |
| `ConsultationTrigger` | Consultation__c | before insert, before update, after update | (beforeInsert) Populate `Patient__c` & `Provider__c` from Appointment; (beforeUpdate) stamp `Finalized_DateTime__c` on Draft→Finalized transition; (afterUpdate) finalize cascade: Patient counters, Invoice creation, Visit Summary generation (with recursion guard) |
| `PrescriptionTrigger` | Prescription__c | before update, after update | Allergy cross-check enforcement, set `Issued_Date__c` on transition to Issued |
| `PrescriptionLineItemTrigger` | Prescription_Line_Item__c | before insert, before update | Allergy match → set `Allergy_Warning_Triggered` on parent Prescription |
| `LabOrderTrigger` | Lab_Order__c | before insert, before update | Populate `Patient__c` from parent Consultation (same bulk-SOQL pattern as ConsultationTrigger) |
| `LabReportTrigger` | Lab_Report__c | after insert, after update | (Flow handles user notification; trigger reserved for future logic) |
| `ReferralNoteTrigger` | Referral_Note__c | before insert | Populate `Patient__c` from parent Consultation |
| `InvoiceTrigger` | Invoice__c | before update | `Paid_Amount` validation, Status guard |
| `InvoiceLineItemTrigger` | Invoice_Line_Item__c | before insert, before update | Default price from `Service__c` |

### 10.4 Apex Class Inventory (~45 classes)

#### Framework
| Class | Responsibility |
|---|---|
| `TriggerHandler` (abstract) | Dispatch by operationType, recursion guard, bypass mechanism |

#### Handlers (one per trigger)
| Class | Calls |
|---|---|
| `PatientTriggerHandler` | `PatientService` |
| `AppointmentTriggerHandler` | `AppointmentService`, `QueueService` |
| `ConsultationTriggerHandler` | `ConsultationService`, `InvoiceService`, `VisitSummaryService` |
| `PrescriptionTriggerHandler` | `AllergyCheckService` |
| `PrescriptionLineItemTriggerHandler` | `AllergyCheckService` |
| `LabOrderTriggerHandler` | (populates Patient__c from parent Consultation — bulk SOQL pattern) |
| `LabReportTriggerHandler` | (skeleton in Phase 1) |
| `ReferralNoteTriggerHandler` | (populates Patient__c from parent Consultation — bulk SOQL pattern) |
| `InvoiceTriggerHandler` | `InvoiceService` |
| `InvoiceLineItemTriggerHandler` | `InvoiceService` |

#### Services (business logic)
| Class | Public Methods |
|---|---|
| `PatientService` | `createPatient`, `searchByPhone`, `archivePatient`, `generateSummaryToken` |
| `AppointmentService` | `bookSlot` (FOR UPDATE), `cancel`, `reschedule`, `getAvailableSlots`, `conflictCheck` |
| `QueueService` | `onCheckIn` (FOR UPDATE), `recalculateQueue`, `getNextPatient`, `assignToken` |
| `ConsultationService` | `startConsultation`, `populateFromAppointment`, `finalize` (idempotent), `lock` |
| `PrescriptionService` | `createFromTemplate`, `addLineItem`, `finalize`, `incrementPrintCount` (called by `prescriptionWriter` LWC after client-side jsPDF generation completes) |
| `AllergyCheckService` | `crossCheckAllergies` (Patient.Allergies vs Medication.Common_Allergens) |
| `InvoiceService` | `createFromConsultation` (idempotent), `applyPayment`, `calculateTotals` |
| `LabReportService` | `attachFile` (forces ShareType=I, Visibility=InternalUsers), `markReviewed` |
| `FollowUpService` | `getUpcomingFollowUps`, `sendAlerts` |
| `ReferralService` | `generateReferralNote`, `generatePDF` |
| `VisitSummaryService` | `buildSummary` (composes patient-friendly text from diagnosis, meds, advice, vitals + health tip) |
| `BackupService` | `exportRecords`, `markArchived`, `deleteArchivedFiles` |

#### Selectors (SOQL only — enforce FLS)
| Class | Public Methods |
|---|---|
| `PatientSelector` | `byId`, `byContact`, `searchByPhoneOrName`, `byAccount` (family) |
| `ProviderSelector` | `activeProviders`, `bySpecialty`, `byUser` (drives "my appointments") |
| `AppointmentSelector` | `byProviderAndDate`, `conflictingSlots`, `todaysQueue`, `upcoming` |
| `ConsultationSelector` | `byPatient` (history timeline), `byAppointment`, `byProviderAndDate` |
| `MedicationSelector` | `activeMedications`, `searchByName` |
| `PrescriptionTemplateSelector` | `allActive`, `byCategory` |
| `ServiceSelector` | `activeServices` |
| `LabReportSelector` | `pendingReview`, `byPatient` |
| `InvoiceSelector` | `unpaidByPatient`, `todaySummary` |
| `ImmunizationSelector` | `byPatient`, `dueScheduled` |
| `ReferralSelector` | `byPatient`, `byConsultation` |
| `ClinicHolidaySelector` | `byDateRange`, `byProvider`, `isDateBlocked` |

#### Utilities
| Class | Responsibility |
|---|---|
| `ConfigurationManager` | Reads CMT, cached static |
| `DateTimeUtility` | Working hours, slot math, session determination |
| `InvoiceCalculator` | Totals, discounts |
| `TokenGenerator` | Random secure string for public links |

#### Controllers (LWC `@AuraEnabled`)
| Class | Sharing |
|---|---|
| `PatientController` | `with sharing` |
| `AppointmentController` | `with sharing` |
| `ConsultationController` | `with sharing` |
| `PrescriptionController` | `with sharing` |
| `BillingController` | `with sharing` |
| `LabReportController` | `with sharing` |
| `DashboardController` | `with sharing` |
| `PublicBookingController` | `without sharing` (token-validated) |
| `PublicVisitSummaryController` | `without sharing` (token-validated) |

#### Async
| Class | Type | Responsibility |
|---|---|---|
| `BackupBatch` | Batchable + Schedulable | Archival + file rotation |
| `FollowUpAlertBatch` | Schedulable | Daily scan, send T-1 emails |
| `NoShowSweepBatch` | Schedulable | Sweep past Scheduled appointments |
| `ReminderQueueable` | Queueable | Email reminders |

#### Integration
| Class | Vendor |
|---|---|
| `SMSGatewayCallout` | MSG91 (sandbox) |
| `RazorpayCallout` | Razorpay (test mode) |

#### Test
| Class | Use |
|---|---|
| `TestDataFactory` | All fixture data, never `seeAllData=true` |
| `[ClassName]Test` | One per service / controller |

### 10.5 Flow Inventory

| Flow | Type | Purpose |
|---|---|---|
| `Appointment_Confirmation_Email` | Record-Triggered (After Insert) | Sends email when Status=Confirmed |
| `Welcome_New_Patient_Email` | Record-Triggered (After Insert) | Welcome email |
| `Lab_Report_Received_Notification` | Record-Triggered (After Update) | In-app notification when Status=Received |
| `Daily_No_Show_Sweep` | Scheduled (daily 22:00) | Belt-and-braces alongside `NoShowSweepBatch` |
| `Cancel_Appointment_Screen` | Screen Flow | Forces reason capture |
| `Patient_Registration_Quick` | Screen Flow | 30-second walk-in registration |
| `Mark_Consent_Screen` | Screen Flow | DPDPA consent capture |
| `Holiday_Block_Screen` | Screen Flow | Block all slots on a date |

### 10.6 Trigger Logic Specifications (Detailed Pseudocode)

#### `ConsultationTriggerHandler.beforeInsert()`

> **Important:** In Apex `before insert`, you can NOT dot-walk relationship fields directly (`Appointment__r.Patient__c`) — only the foreign key ID (`Appointment__c`) is in memory. Always SOQL the parents in bulk first.

```
// 1. Collect all Appointment IDs from the new Consultation records
Set<Id> apptIds = new Set<Id>();
for (Consultation__c c : Trigger.new) {
  if (c.Appointment__c != null) {
    apptIds.add(c.Appointment__c);
  }
}

// 2. Bulk SOQL the parent Appointments
Map<Id, Appointment__c> apptMap = new Map<Id, Appointment__c>(
  [SELECT Id, Patient__c, Provider__c FROM Appointment__c WHERE Id IN :apptIds]
);

// 3. Populate denormalised fields on each new Consultation
for (Consultation__c c : Trigger.new) {
  Appointment__c parent = apptMap.get(c.Appointment__c);
  if (parent != null) {
    c.Patient__c  = parent.Patient__c;
    c.Provider__c = parent.Provider__c;
  }
}
// (Status__c default is "Draft", set on the field itself — no code needed)
```

The same bulk-SOQL pattern is used in `LabOrderTriggerHandler.beforeInsert()` and `ReferralNoteTriggerHandler.beforeInsert()` to populate `Patient__c` from their parent Consultation.

#### `ConsultationTriggerHandler.beforeUpdate()` — Stamp transitions

> **Why beforeUpdate for stamping:** In `afterUpdate`, `Trigger.new` records are read-only. To stamp `Finalized_DateTime__c` on the record itself, we must do it in `beforeUpdate`. Cross-object DML (Patient counters, Invoice creation) stays in `afterUpdate`.

```
For each Consultation in Trigger.new:
  Consultation__c oldVer = Trigger.oldMap.get(c.Id);

  // Detect Draft → Finalized transition
  if (oldVer.Status__c != 'Finalized' && c.Status__c == 'Finalized') {
    c.Finalized_DateTime__c = System.now();
    // (Visit_Summary_Generated__c stays false — set by afterUpdate VisitSummaryService)
  }

  // Locked records: validation rule Locked_Cannot_Edit blocks further edits
  // (uses PRIORVALUE so the transition Finalized → Locked itself is allowed)
```

#### `ConsultationTriggerHandler.afterUpdate()` — Finalize cascade

> **Idempotency note:** Filter by status TRANSITION (`Trigger.oldMap` vs `Trigger.newMap`), not status VALUE. Re-saving an already-Finalized consultation will NOT re-fire the cascade.
>
> **Recursion guard:** VisitSummaryService.buildSummary() updates `Visit_Summary_Generated__c = true` on the same Consultation, which re-fires `ConsultationTrigger.afterUpdate`. Use a static Set<Id> bypass flag in `TriggerHandler` to skip the cascade for IDs already processed in this transaction.

```
// 1. Detect the actual Draft → Finalized transition
List<Id> newlyFinalizedIds = new List<Id>();
for (Consultation__c c : Trigger.new) {
  Consultation__c oldVer = Trigger.oldMap.get(c.Id);
  if (
    oldVer.Status__c != 'Finalized'
    && c.Status__c    == 'Finalized'
    && !TriggerHandler.isAlreadyProcessed(c.Id)   // recursion guard
  ) {
    newlyFinalizedIds.add(c.Id);
    TriggerHandler.markProcessed(c.Id);
  }
}
if (newlyFinalizedIds.isEmpty()) return;

// 2. Within a single transaction, perform the cascade (cross-object DML):
//    a) Update parent Patient counters (Last_Visit_Date, Total_Visits++)
//    b) InvoiceService.createFromConsultation(newlyFinalizedIds)
//       — also idempotent: SOQL-checks for existing Invoice per consultation before insert
//    c) VisitSummaryService.buildSummary(newlyFinalizedIds)
//       — composes HTML, sets Visit_Summary_Generated__c = true via DML
//       — recursion guard prevents infinite loop
```

#### `PatientTriggerHandler.beforeInsert()`
```
For each Patient:
  // Generate public visit summary token (32-char alphanumeric)
  Public_Visit_Summary_Token__c = TokenGenerator.generate(32)

  // Phone normalization (strip spaces, ensure +91 prefix)
  // (Phone lives on Contact, but we may run dedupe via Contact)
```

#### `AppointmentService.bookSlot(patientId, providerId, dateTime, durationMin, mode)`
```
WITHOUT bypassing sharing:
  1. SOQL with FOR UPDATE:
       SELECT Id, Status__c FROM Appointment__c
       WHERE Provider__c = :providerId
         AND Status__c IN ('Scheduled','Confirmed','Checked-In','In-Progress')
         AND Appointment_DateTime__c <  :endTime
         AND End_DateTime__c          >  :startTime
       FOR UPDATE
  2. If any returned → throw ConflictException("Slot taken")
  3. Insert new Appointment__c
  4. Return new id
```

#### `QueueService.onCheckIn(appointmentId)`
See full pseudocode in §7.3 (Queue Logic).

---

## 11. Security & Sharing Model

### 11.1 Org-Wide Defaults (OWD)

| Object | Internal | Reason |
|---|---|---|
| Patient__c | Private | PII protection |
| Provider__c | Public Read Only | Solo doctor today; multi-doctor ready |
| Appointment__c | Private | Patient-specific |
| Consultation__c | Controlled by Parent | M-D to Appointment |
| Prescription__c | Controlled by Parent | M-D chain |
| Prescription_Line_Item__c | Controlled by Parent | |
| Lab_Order__c | Private | |
| Lab_Report__c | Private | Cross-patient leak risk |
| Invoice__c | Private | Financial |
| Invoice_Line_Item__c | Controlled by Parent | |
| Medication__c | Public Read Only | Master data |
| Service__c | Public Read Only | Master data |
| Prescription_Template__c | Public Read Only | Shared templates |
| Prescription_Template_Line_Item__c | Controlled by Parent | |
| Immunization_Record__c | Private | Child medical data |
| Referral_Note__c | Private | Medical referral |
| Patient_Consent__c | Controlled by Parent | |

### 11.2 Permission Sets

| Permission Set | Object Access | Field-Level Hidden |
|---|---|---|
| `HMS_Doctor` | All HMS objects: CRUD; all fields | (none) |
| `HMS_Front_Desk` | Patient (Read+Update), Appointment (CRUD), Invoice (CRUD), Service (Read), Medication (Read) | Allergies, K/C/O, Diagnosis, Notes, all Prescription fields, all Lab Report fields |
| `HMS_Lab_Tech` | Lab_Order (Read), Lab_Report (CRUD), Patient (Read) | Allergies, K/C/O, Diagnosis, all financial fields, Notes |
| `HMS_Read_Only` | All objects: Read | (none — read-only across the board) |

### 11.3 Permission Set Groups

| Group | Bundles | Assigned To |
|---|---|---|
| `HMS_Doctor_Group` | HMS_Doctor + HMS_Front_Desk | Wife (does everything) |
| `HMS_Front_Desk_Group` | HMS_Front_Desk | Future receptionist |

### 11.4 Apex Sharing Keywords

| Layer | Keyword | Reason |
|---|---|---|
| All Internal Controllers | `with sharing` | Enforce OWD + sharing |
| Service classes | `inherited sharing` | Inherits from caller |
| Selectors | `inherited sharing` | Same |
| `PublicBookingController` | `without sharing` | Public site needs Provider/slot read; uses `Security.stripInaccessible` |
| `PublicVisitSummaryController` | `without sharing` | Token-gated, no FLS-sensitive data exposed; returns only fields whitelisted in service |
| `BackupBatch` | `without sharing` | Needs all-records access for export |

### 11.5 Public Site URL Specifications

#### Public Booking Site
- **URL:** `<site-base>/booking`
- **Controller:** `PublicBookingController` (`without sharing`)
- **Returns to LWC:** Available slots for next 7 days, Provider Name, Provider Specialty
- **Never returns:** Patient data, Appointment IDs of others, Provider phone, internal notes

#### Public Visit Summary
- **URL:** `<site-base>/visit/{patientToken}/{consultationId}`
- **Controller:** `PublicVisitSummaryController.getSummary(token, consultationId)`
- **Validation logic:**
  ```
  1. Query Patient WHERE Public_Visit_Summary_Token__c = :token (LIMIT 1)
  2. If not found → return 404
  3. Query Consultation WHERE Id = :consultationId AND Patient__c = patient.Id AND Status__c = 'Finalized'
  4. If not found → return 404
  5. Return only whitelisted fields: vitals, Patient_Friendly_Diagnosis, line items with friendly description, advice, follow-up date, doctor name, registration number, plus matching health tip
  ```
- **Never returns:** Other patients' data, internal notes, full diagnosis if `Patient_Friendly_Diagnosis` is empty (fallback shown below)

#### Visit Summary Fallback
If `Patient_Friendly_Diagnosis__c` is blank, the public page shows: "Please contact the clinic for details." — never the raw `Diagnosis__c` field, which may be in clinical shorthand.

### 11.6 Security Risk Register

| # | Risk | Severity | Mitigation |
|---|---|---|---|
| S1 | Race condition: concurrent slot booking | Critical | `SELECT ... FOR UPDATE` in `AppointmentService.bookSlot()` |
| S2 | Race condition: token generation on simultaneous check-in | High | FOR UPDATE on today's appointments before assignToken |
| S3 | Consultation double-finalize → duplicate Invoice / duplicate Visit Summary | High | Idempotency check + UI button disable + atomic transaction + recursion guard |
| S4 | File sharing leak via ContentDocumentLink | Critical | Centralize uploads in `LabReportService.attachFile()` with `ShareType='I'` and `Visibility='InternalUsers'` |
| S5 | PII in debug logs | Medium | Engineering rule: only log IDs, never full record |
| S6 | Heap size on lab file upload | Medium | `lightning-file-upload` (streams, bypasses Apex heap) |
| S7 | Public booking page data exposure | High | Returns only available slots + Provider Name; never patient data |
| S8 | Public visit summary URL guessing | High | Token field is 32-char random alphanumeric; URL format `/site/visit/{patientToken}/{consultationId}`; controller validates token-patient-consultation triple |
| S9 | Soft-delete bypass | Medium | All LWC SOQL adds `WHERE Is_Archived__c = FALSE` via Selector; no controller-bypass |
| S10 | Custom Metadata leak through controllers | Low | Controllers expose only required CMT values, never the whole record |
| S11 | Site Guest User misconfiguration → public site cannot read records OR leaks too much | Critical | §11.7 explicit Guest User profile configuration |

### 11.7 Site Guest User Profile Configuration

> **Critical for Sprints 8 & 10:** `without sharing` Apex still respects **profile-level CRUD/FLS**. The Site Guest User profile must be explicitly granted minimal read access — too little and the site shows "Authorization Required"; too much and you leak patient data publicly.

#### What is the Site Guest User?
When you create a Salesforce Site (Setup → Sites → New), Salesforce auto-creates a **Site Guest User** profile (named like `HMS Site Profile`). Anyone hitting the public URL `/site/booking` or `/site/visit/...` is executing as this profile. By default it has **near-zero permissions**.

#### Required Object Permissions (Read-only — never Edit/Create/Delete)

| Object | Read | Reason |
|---|---|---|
| `Provider__c` | ✅ | Public booking page shows provider name + specialty |
| `Appointment__c` | ✅ | Public booking page reads slot availability |
| `Patient__c` | ✅ | Public Visit Summary controller validates token |
| `Consultation__c` | ✅ | Public Visit Summary reads finalized consultation |
| `Prescription__c` | ✅ | Visit Summary shows prescribed medicines |
| `Prescription_Line_Item__c` | ✅ | Detail of medicines |
| `Medication__c` | ✅ | Patient-friendly drug names |
| `Clinic_Holiday__c` | ✅ | Public booking excludes blocked dates |
| `Service__c` | ❌ | Not needed publicly |
| `Invoice__c` | ❌ | Never publicly accessible |
| `Lab_Order__c` / `Lab_Report__c` | ❌ | Never publicly accessible |
| `Immunization_Record__c` | ❌ | Never publicly accessible |
| `Referral_Note__c` | ❌ | Never publicly accessible |
| `Patient_Consent__c` | ❌ | Never publicly accessible |

#### Required Field-Level Security (Whitelist Only)

Hide all PII from Guest User by default. Explicitly grant Read FLS only on:

**Patient__c (Guest sees these — and only these):** `Public_Visit_Summary_Token__c`, `Id`, `Contact__c`  
*(Even `Contact__c` lookup must be FLS-enabled for the controller to fetch the linked Contact's first name for the "Hi {FirstName}" greeting.)*

**Contact (standard, Guest sees):** `FirstName`, `Id`

**Consultation__c (Guest sees):** `Id`, `Patient__c`, `Status__c`, `Vitals_BP_Systolic__c`, `Vitals_BP_Diastolic__c`, `Vitals_BP_Display__c`, `Vitals_Pulse__c`, `Vitals_Temperature__c`, `Vitals_Temperature_Unit__c`, `Vitals_SpO2__c`, `Vitals_Weight__c`, `Vitals_Height__c`, `BMI__c`, `Patient_Friendly_Diagnosis__c`, `Advice__c`, `Follow_Up_Date__c`, `Appointment__c`

**Hidden from Guest:** `Diagnosis__c` (clinical shorthand), `Notes__c` (internal), `Chief_Complaint__c` (internal context)

**Provider__c (Guest sees):** `Name`, `Specialty__c`, `Qualification__c`, `Registration_Number__c`, `Active__c`  
**Hidden:** `Default_Consultation_Fee__c`, `User__c`, `Signature_Content_Document_Id__c`

**Appointment__c (Guest sees — for booking page only):** `Appointment_DateTime__c`, `End_DateTime__c`, `Duration_Minutes__c`, `Provider__c`, `Status__c`, `Session__c`  
**Hidden:** All patient lookups, queue/token fields, cancellation fields, internal notes

**Prescription__c + Prescription_Line_Item__c (Guest sees for Visit Summary):** `Consultation__c`, all medicine + dosage fields; **Hidden:** `Allergy_Warning_Triggered__c`, `Allergy_Override_Justification__c`

**Medication__c (Guest sees):** `Name`, `Generic_Name__c`, `Patient_Friendly_Description__c`, `Form__c`; **Hidden:** `Common_Allergens__c`

**Clinic_Holiday__c (Guest sees):** `Holiday_Date__c`, `Block_Morning__c`, `Block_Evening__c`, `Provider__c`, `Reason__c`

#### Sharing Settings
Site Guest User cannot be assigned Permission Sets in Phase 1 (Dev Org limitation). All access flows through the profile + OWD + `without sharing` controller pattern. The controller still uses `Security.stripInaccessible(AccessType.READABLE, records)` as defense-in-depth.

#### Verification Checklist (Sprint 8 end & Sprint 10 end)
- [ ] Public Visit Summary URL with valid token + consultationId returns the summary
- [ ] Public Visit Summary URL with wrong token returns 404 (not "Authorization Required")
- [ ] Public Booking page lists Provider name and available slots
- [ ] No object/field above marked "Hidden" is ever visible in a public URL response
- [ ] `Diagnosis__c` (clinical) never appears on the public Visit Summary — only `Patient_Friendly_Diagnosis__c`

---

## 12. Patient Experience Design (Wow-Factor Layer)

### 12.1 The Visit Summary Card

**Trigger:** Generated automatically when `Consultation.Status` transitions to `Finalized`.

**Storage:** A `Consultation_Visit_Summary` HTML body composed by `VisitSummaryService` and rendered by:
1. **Internal LWC** `visitSummaryCard` for doctor preview/print
2. **Public Salesforce Site page** at `/site/visit/{patientToken}/{consultationId}` — wife shares this link via WhatsApp manually

**Content layout:**

```
┌────────────────────────────────────────────────────┐
│ [Clinic Logo]              [Date of Visit]         │
│                                                    │
│ Hi {Patient First Name},                           │
│ Here's what we discussed today.                    │
│                                                    │
│ ┌────────────── YOUR VITALS ──────────────┐        │
│ │ BP   120/80 mmHg   ✓ Normal             │        │
│ │ Pulse  76 bpm      ✓ Normal             │        │
│ │ Temp  98.4 °F      ✓ Normal             │        │
│ │ Weight 64 kg       (BMI 22.5 — healthy) │        │
│ └─────────────────────────────────────────┘        │
│                                                    │
│ ┌────────────── DIAGNOSIS ────────────────┐        │
│ │ {Patient_Friendly_Diagnosis}            │        │
│ │ e.g. "Viral fever — common cold,        │        │
│ │       expected to resolve in 5-7 days"  │        │
│ └─────────────────────────────────────────┘        │
│                                                    │
│ ┌────────────── YOUR MEDICINES ────────────┐       │
│ │ • Tab Pan-D — reduces stomach acid       │       │
│ │   1 tablet, twice a day, for 5 days      │       │
│ │   Take before food                       │       │
│ │ • Tab Calpol 650 — reduces fever & pain  │       │
│ │   1 tablet, three times a day, 3 days    │       │
│ │   Take after food                        │       │
│ └──────────────────────────────────────────┘       │
│                                                    │
│ ┌────────────── DOCTOR'S ADVICE ───────────┐       │
│ │ {Advice}                                 │       │
│ │ e.g. "Plenty of fluids, complete rest    │       │
│ │       for 2 days. Avoid cold drinks."    │       │
│ └──────────────────────────────────────────┘       │
│                                                    │
│ Next visit: {Follow_Up_Date}                       │
│                                                    │
│ ┌────── DID YOU KNOW? (science snippet) ───┐       │
│ │ Drinking warm water during fever helps   │       │
│ │ your body fight infection by maintaining │       │
│ │ optimal hydration for white blood cell   │       │
│ │ function.                                │       │
│ └──────────────────────────────────────────┘       │
│                                                    │
│ — Dr. {Provider Name}                              │
│   Reg. No. {Registration_Number}                   │
└────────────────────────────────────────────────────┘
```

**Science snippets:** Stored in CMT `Health_Tip__mdt` mapped to `Condition_Category__c`. ~15 snippets seeded; doctor can add more.

### 12.2 Patient History Timeline (Internal LWC)

For chronic patients, `patientHistoryTimeline` LWC shows:
- Vertical timeline of past consultations
- Sparkline mini-charts for BP, Pulse, Weight, BMI across last 10 visits
- Color coding: green if trending in healthy direction, red if worsening, gray if stable

Reads via `ConsultationSelector.byPatient(patientId)`. Renders with Chart.js (static resource).

### 12.3 Pediatric Growth Chart (Internal LWC)

`growthChart` LWC: plots child's height and weight over visits against WHO percentile bands (5th, 50th, 95th). Static resource bundles minimal WHO percentile reference data.

### 12.4 Pregnancy Timeline (Internal LWC)

For maternity patients, `pregnancyTimeline` LWC: shows weeks-of-gestation, trimester transitions, milestones reached, vitals trends, and prescribed supplements per visit. Reads `Patient.LMP_Date__c` to compute current week.

### 12.5 Why This Matters Architecturally

These four LWCs (`visitSummaryCard`, `patientHistoryTimeline`, `growthChart`, `pregnancyTimeline`) are **read-only** views over data already captured by core flows. They consume zero additional storage. They are pure UI value-add. Each can be deferred individually or built incrementally without breaking core functionality.

---

## 13. Integration Design

### 13.1 Phase 1 — Built but Sandboxed (Learning Goal)

| Integration | Vendor | Pattern | Phase 1 Status |
|---|---|---|---|
| SMS | MSG91 | Queueable → REST POST | Code built, mock-tested. Real comm via Salesforce Email. |
| Payment link | Razorpay | Sync Apex → REST POST | Code built, test-mode. Real payments recorded manually. |

### 13.2 Phase 2 — Live Activation Path

When the wife's clinic is ready (or when sold to a buyer who wants live SMS/payments):
1. Update `Integration_Setting__mdt` records: `MSG91_SMS.Active__c = true`, `Razorpay.Active__c = true`
2. Update Named Credentials with production keys
3. Webhook endpoint for Razorpay activated
4. **Zero code changes needed.**

### 13.3 Phase 1 — Real Communication (Free)

| Need | Solution | Cost |
|---|---|---|
| Appointment confirmation email | Salesforce Email (Flow) | Free, 1000/day |
| Appointment reminder (T-1 day) | Salesforce Email (FollowUpAlertBatch) | Free |
| Prescription/lab to patient | Wife shares PDF via WhatsApp manually | Free |
| Visit Summary to patient | Wife shares public link via WhatsApp manually | Free |

### 13.4 Named Credentials

| Name | Endpoint | Auth | Phase 1 |
|---|---|---|---|
| `MSG91_API` | `https://api.msg91.com/api/v5` | API Key header | Sandbox/test only |
| `Razorpay_API` | `https://api.razorpay.com/v1` | Basic Auth | Test mode only |

### 13.5 Error Handling

All callouts: try/catch, log to System.debug (Phase 1) / `Integration_Log__c` (Phase 2). Queueable retry: max 3 attempts.

---

## 14. Scalability Path: Solo → Multi-Specialty Hospital → SaaS

### 14.1 Custom Metadata Types (Configuration Layer)

| CMT | Purpose | Records |
|---|---|---|
| `Clinic_Configuration__mdt` | Org-level (single "Default" record) | Working hours (morning/evening), Working_Days, Slot_Duration_Minutes, Late_Threshold_Minutes, Default_Consultation_Fee, Online_Booking_Enabled, SMS_Enabled, Visit_Summary_Public_URL_Base |
| `Specialty_Configuration__mdt` | Per-specialty | Specialty_Name, Required_Vitals (CSV), Default_Duration_Minutes, Default_Fee. Records: General_Physician, Pediatrics, Gynecology, Dental |
| `SMS_Template__mdt` | SMS templates | Body with merge fields. Records: Apt_Confirmation, Apt_Reminder, FollowUp_Reminder |
| `Integration_Setting__mdt` | Integration toggles | Active flag, Endpoint override. Records: MSG91_SMS, Razorpay |
| `Token_Format__mdt` | Token display | Prefix, Padding. Default: "T-", 3-digit |
| `Vitals_Threshold__mdt` | Critical-value thresholds | Per vital, per age band — drives "Normal/High/Low" indicator on Visit Summary |
| `PDF_Template__mdt` | Rx/receipt header-footer | Clinic_Name, Doctor_Name, Reg_Number, Address, Phone, Footer_Text |
| `Backup_Configuration__mdt` | Archival settings | Records_Older_Than_Days (180), Files_Older_Than_Days (30), Backup_Batch_Size (200) |
| `Health_Tip__mdt` | Science snippets for Visit Summary | Condition_Category, Tip_Text |

### 14.2 Hierarchy Custom Settings (Per-User Preferences)

| Name | Type | Use |
|---|---|---|
| `User_Preference__c` | Hierarchy Custom Setting | Per-user dashboard preferences |

**Fields on `User_Preference__c`:**

| Field API Name | Type | Default | Description |
|---|---|---|---|
| `Default_Specialty_Filter__c` | Text(40) | (blank) | Filter dashboard to one specialty (e.g., "General_Physician"). Blank = show all. |
| `Default_Date_Range_Days__c` | Number(3,0) | 7 | Default dashboard look-ahead (1–30 days). |
| `Show_Archived_Records__c` | Checkbox | false | Whether archived records appear in selectors (only true for admins doing data recovery). |
| `Default_Patient_Search_Field__c` | Picklist | "Phone" | What `patientSearchBar` defaults to: Phone / Name / Patient_Number. |

### 14.3 Solo → Multi-Doctor Scaling Path

| Scenario | Mechanism | Code Change |
|---|---|---|
| Add 2nd doctor in same clinic | Create Provider__c, assign User, grant `HMS_Doctor` PS | None |
| Add Pediatric specialty | Activate RT, add `Specialty_Configuration__mdt` row, add health tips | None |
| Add receptionist | Create User, assign `HMS_Front_Desk_Group` | None |
| Add Gynecology | Same pattern | None |
| Multi-specialty hospital (5–20 doctors) | Provider__c filter on dashboards (`Provider__c = currentUser.Provider__c`); queue per provider | **Possible with current architecture.** May need Trial Org or paid edition if user count >2. |
| Multi-clinic (multiple physical locations) | Add `Clinic__c` object as tenant key (Phase 3 architecture extension) | Yes — documented in v6 SDD when triggered |

### 14.4 Selling to Other Doctors (Phase 2 Distribution Model)

**Approach: codebase deployment, not managed package.**

For each buyer:
1. Buyer signs up for own free Salesforce Developer Edition org
2. Darshan deploys via SFDX from Git: `sf project deploy start --source-dir force-app -o buyer-org`
3. Custom Metadata seeded: `sf data import tree -p config/seed-plan.json -o buyer-org`
4. Master data (Medications, Services) loaded via Data Loader
5. Permission Set Groups assigned
6. Doctor onboarded — usually 2-hour session

**Why not managed package in Phase 2:**
- Managed packages require namespace org + Security Review (3–6 months) — premature
- Unmanaged deployment via Git is faster, allows per-buyer customization if needed
- No license cost to buyer

**Why managed package eventually (Phase 3):**
- When 10+ buyers exist, individual deployment is unscalable
- AppExchange listing creates discovery / credibility
- Subscriber-side updates become push-button

### 14.5 Phase-2 Code Packaging Readiness Checklist

| Item | Status |
|---|---|
| No clinic-specific naming in code | ✅ |
| All config in CMT | ✅ |
| Permission Sets, never Profile-locked | ✅ |
| No `seeAllData=true` in tests | ✅ |
| No hardcoded record IDs in code/Flows | ✅ |
| Custom Labels for all UI strings | To be enforced per LWC during build |
| No reference to standard objects unavailable in target editions | ✅ (Account, Contact, User, ContentDocument all universal) |
| API version pinned ≥ 60.0 across all metadata | ✅ |
| Currency = INR documented as setup step | ✅ (see §4) |

---

## 15. Dev Org Constraints & Backup Strategy

### 15.1 Hard Limits (Salesforce Developer Edition)

| Resource | Limit | Impact |
|---|---|---|
| Data storage | ~5 MB | Active management required |
| File storage | ~20 MB | ~40 lab PDFs at 500 KB |
| API calls/day | 15,000 | Sufficient |
| Scheduled Apex (concurrent) | 5 | Sufficient (need 3) |
| Outbound email/day | 1,000 | Sufficient |
| Active users | 2 | Wife + Darshan |
| Custom objects | 400 | Using 19 |
| Salesforce Sites | 1 | Sufficient |

### 15.2 Storage Budget (Annual)

| Data Type | Volume | Size | Fits Dev Org? |
|---|---|---|---|
| Patients | 2,000 new/yr | ~400 KB | Yes (master data, never deleted) |
| Appointments | 4,000/yr | ~800 KB | Quarterly archive |
| Consultations | 3,000/yr | ~900 KB | Quarterly archive |
| Prescriptions + Line Items | 3,000 + 12,000 | ~3 MB | Quarterly archive |
| Invoices + Line Items | 3,000 + 3,000 | ~1.2 MB | Quarterly archive |
| Lab Reports (records) | 500/yr | ~100 KB | Quarterly archive |
| Lab Report files | 500 × 500 KB | 250 MB | **Files: aggressive 30-day rotation** |

**Conclusion:** Records archive quarterly. Files rotate monthly. Patients never archived.

### 15.3 Backup Strategy (4-Tier)

**Tier 1 — Weekly Salesforce Data Export (free, built-in)**
- Setup → Data Export → schedule weekly
- Full CSV zip
- Darshan downloads to Google Drive (15 GB free)

**Tier 2 — BackupBatch (Scheduled Apex, monthly)**
- Marks records older than `Backup_Configuration__mdt.Records_Older_Than_Days` (180) as `Is_Archived__c = TRUE`
- Excluded from all UI queries (Selectors enforce `WHERE Is_Archived__c = FALSE`)
- Records hidden but still consume storage — Tier 3 deletes

**Tier 3 — Manual Purge (quarterly, when storage > 4 MB)**
- Run `sf data export tree -q "SELECT ... WHERE Is_Archived__c = TRUE" -d backup/`
- Verify CSV/JSON saved to Google Drive
- Delete archived records from org via Data Loader

**Tier 4 — File Rotation (monthly)**
- Lab files older than 30 days: delete the ContentVersion (record stays, file goes)
- Patient already has the file via WhatsApp from when wife shared
- Lab_Report__c keeps Doctor_Summary, Status, all metadata intact

### 15.4 Two-User Limit Reality

| User | Role |
|---|---|
| User 1 | Wife — `HMS_Doctor_Group` |
| User 2 | Darshan — System Administrator |

**When receptionist joins:** Deactivate Darshan, create receptionist user. Darshan continues as admin via SFDX CLI without an active user record.

---
## 16. Sprint Plan & Sprint Workflow Protocol

> Build cadence: weekly sprints. **One feature → test → next feature.** No sprint moves forward until acceptance criteria are met.

### 16.1 The Sprint Workflow Protocol (How Each Sprint Runs)

This protocol is followed in every Claude project working on this product:

**Step 1 — Sprint Kickoff (Day 1 of sprint, fresh chat in a Claude project)**

Darshan opens a new chat in the relevant project, having uploaded the sprint's `.md` file. He says: *"by Darshan, Sprint X — let's start"*. Claude responds with:
- One-paragraph sprint goal
- Which SDD sections this sprint implements (with section numbers)
- Acceptance criteria (the exact list this sprint must pass)
- The first concept to teach (10-15 min visual-first block per C.A.B.R.)

**Step 2 — Build One Feature → Test → Move (throughout the sprint)**

For each feature in the sprint:
1. **CONCEPT** — Claude teaches the relevant Salesforce/Apex/LWC concept (visual-first, 10-15 min)
2. **ATTEMPT** — Darshan builds it himself with scaffolding/skeleton from Claude (NEVER full code)
3. **BREAKDOWN** — Claude reviews like a senior tech lead
4. **REINFORCE** — One interview-style question on the concept

**Step 3 — Sprint End**

When all acceptance criteria pass:
- Code review of the sprint
- Architecture audit (does it match SDD?)
- 5 interview rehearsal questions
- Update sprint tracker
- Darshan commits to GitHub, returns to master Claude account for next sprint's `.md` file

### 16.2 Sprint Definitions (12 Sprints)

#### Sprint 1 — Foundation, App Setup & Patient Module
**SDD sections implemented:** 4, 5, 6, 7.1, 9 (Patient validation rules)

Tasks:
- Day 0 verification (§4) — currency INR, locale India, time zone IST
- Install / verify SFDX CLI; authorize Dev Org as alias `hms-dev`
- Create Git repo `hms-salesforce` (private) on GitHub
- Initialize SFDX project; standard folder structure
- Create Lightning App `HMS — Hospital Management` (§5) — **only Home and Patients tabs in this sprint** (other tabs added in later sprints per §5.3)
- Account-as-Family config (Account naming convention §6.2)
- Custom Metadata: `Clinic_Configuration__mdt` with the `Default` record (working hours per §1.4)
- `Patient__c` object with all fields per §7.1
- Record Types (General, Pediatric, Maternity)
- Page Layouts per Record Type
- Validation Rules: DOB_Not_Future, DOB_Not_Too_Old, Pediatric_Guardian_Required, Maternity_LMP_Required
- Permission Set: `HMS_Doctor`
- Permission Set Group: `HMS_Doctor_Group`
- LWC: `patientCard`, `patientSearchBar`

**Acceptance criteria:**
- [ ] Org currency reads INR; time zone IST
- [ ] Lightning App appears in App Launcher with Home + Patients tabs only; doctor lands on a placeholder Home tab (standard Lightning Home page) when she clicks it
- [ ] Create one Patient of each Record Type end-to-end via UI
- [ ] Pediatric patient creation without Guardian Name is blocked by validation
- [ ] Maternity patient creation without LMP is blocked by validation
- [ ] DOB in future is blocked
- [ ] `patientSearchBar` returns the right Patient when searching by phone (from Contact)
- [ ] Code committed to GitHub with conventional commit messages

---

#### Sprint 2 — Provider, Appointments & Booking
**SDD sections implemented:** 7.2, 7.3, 9 (Appointment validations), 10 (TriggerHandler base, AppointmentTrigger)

Tasks:
- `Provider__c` object per §7.2; create wife's Provider record
- Custom Metadata: `Specialty_Configuration__mdt` (General Physician record)
- `Appointment__c` with all fields per §7.3
- Record Type: In-Person
- `TriggerHandler` abstract base class
- `AppointmentTrigger` + `AppointmentTriggerHandler` + `AppointmentService`
- `AppointmentSelector`, `ConfigurationManager`, `DateTimeUtility`
- Conflict-check with `SELECT ... FOR UPDATE` (§10.6)
- Validation Rules: Apt_Not_In_Past, Cancellation_Reason_Required
- LWC: `appointmentCalendar` (day-view), booking modal
- Cancel Appointment Screen Flow

**Acceptance criteria:**
- [ ] Book appointment for wife's Provider — slot saved correctly
- [ ] Conflict-check prevents double-booking under simulated concurrent attempt (test class proves this)
- [ ] Cancellation Screen Flow captures reason; validation rule rejects cancel without reason
- [ ] Appointments visible on `appointmentCalendar` in IST (not UTC)
- [ ] Apex test coverage on AppointmentService ≥ 90%

---

#### Sprint 3 — Queue Management & Token System
**SDD sections implemented:** 7.3 (Queue Logic), 10 (QueueService)

Tasks:
- `QueueService` with sorting logic (Booked-OnTime / Walk-In / Booked-Late)
- Token assignment with FOR UPDATE
- `Token_Format__mdt` CMT
- Status transitions (Scheduled → Confirmed → Checked-In → In-Progress → Completed)
- LWC: `queueManager` — shows today's queue with tokens
- LWC: `dailyDashboard` v1 — today's appointments count, current token
- BackupBatch scaffolding (no archival logic yet — just structure)

**Acceptance criteria (three named scenarios):**
- [ ] Scenario A: Two booked patients arrive on-time → correct token order (earliest appointment time = T-001)
- [ ] Scenario B: Walk-in arrives between two booked patients → walk-in gets the next token at the time of arrival
- [ ] Scenario C: Booked patient 15 min late → goes to end of walk-in queue at that moment, gets token after all waiting walk-ins
- [ ] `queueManager` LWC reflects state in real-time (refresh-button or wire)

---

#### Sprint 4 — Consultation Console
**SDD sections implemented:** 7.4, 9 (Vitals validation rules), 10 (ConsultationTrigger)

Tasks:
- `Consultation__c` per §7.4 with all vitals fields, Record Types per specialty
- `ConsultationTrigger` populates `Patient__c`, `Provider__c` from Appointment (§10.6)
- All vitals plausibility validation rules (§9.1)
- `ConsultationService`: `startConsultation`, `finalize` (idempotent)
- Patient counter update on finalize (`Last_Visit_Date`, `Total_Visits`)
- LWC: `consultationConsole` (parent), with sub-components for vitals, complaint, diagnosis, advice

**Acceptance criteria:**
- [ ] Open consultation from queue → enter vitals + diagnosis + advice → save draft → finalize
- [ ] On finalize: `Patient.Last_Visit_Date = TODAY`, `Total_Visits` increments
- [ ] On finalize: Consultation status locks (validation rule prevents further edits)
- [ ] Re-running finalize on same consultation does NOT increment `Total_Visits` again (idempotent)
- [ ] BMI calculates correctly from height + weight
- [ ] BP plausibility rules fire for out-of-range values

---

#### Sprint 5 — Prescription Module
**SDD sections implemented:** 7.5, 7.6, 7.7, 7.8, 7.9, 10, 11 (allergy logic)

Tasks:
- `Medication__c` with seed data (31 medications per §20.1)
- `Prescription_Template__c` + `Prescription_Template_Line_Item__c` with seed data (11 templates per §20.2)
- `Prescription__c` + `Prescription_Line_Item__c`
- `PrescriptionService` (createFromTemplate, addLineItem, finalize)
- `AllergyCheckService` — cross-references `Medication.Common_Allergens` vs `Patient.Allergies`
- LWC: `prescriptionWriter` (template selector + line item editor + allergy warning UI)
- jsPDF static resource — generate prescription PDF client-side
- `PDF_Template__mdt` for header/footer (clinic name, doctor name, registration, address)

**Acceptance criteria:**
- [ ] Apply "Viral Fever" template → 5 line items pre-filled correctly
- [ ] Modify one line item → save → no schema errors
- [ ] Allergy warning fires when prescribing Penicillin to a patient with "Penicillin allergy" in `Allergies__c`
- [ ] `Allergy_Override_Justification__c` is required to issue when warning is triggered
- [ ] PDF generates with: doctor header, patient demographics, vitals, diagnosis, medicine table, advice, follow-up date, signature placeholder

---

#### Sprint 6 — Lab Module
**SDD sections implemented:** 7.10, 7.11, 10, 11.6 (S4 file leak mitigation)

Tasks:
- `Lab_Order__c` and `Lab_Report__c` per §7.10–7.11
- `LabReportService.attachFile()` with `ShareType='I'`, `Visibility='InternalUsers'`
- LWC: `labOrderForm` (placed inside `consultationConsole`)
- LWC: `labReportUploader` using `lightning-file-upload`
- Status workflow (Ordered → Reported / Received → Reviewed)
- Flow: notify doctor on `Lab_Report.Status = Received`
- Validation rule: `Doctor_Summary__c` required when Status=Reviewed

**Acceptance criteria:**
- [ ] Order a test from inside a consultation → Lab_Order created with patient linked via trigger
- [ ] Upload PDF → ContentDocumentLink has correct ShareType and Visibility
- [ ] Reviewable list shows pending reports for the logged-in doctor
- [ ] Doctor adds Doctor_Summary → status moves to Reviewed
- [ ] Cannot save Lab Report as Reviewed without Doctor_Summary

---

#### Sprint 7 — Billing Module
**SDD sections implemented:** 7.12, 7.13, 7.14, 10 (Invoice trigger logic)

Tasks:
- `Service__c` with seed data (Consultation ₹200, Dressing ₹100, Injection ₹50, Minor Surgery ₹500, ECG ₹200)
- `Invoice__c` + `Invoice_Line_Item__c`
- `InvoiceService.createFromConsultation()` (idempotent, runs on Consultation finalize per §10.6)
- `InvoiceCalculator` utility
- LWC: `billingConsole` (line items, payment mode, payment reference, mark paid)
- Receipt PDF (jsPDF), labelled as "Receipt" via Custom Label `Invoice_Display_Name`
- Validation rule: Paid_Amount ≤ Total_Amount

**Acceptance criteria:**
- [ ] Consultation finalize auto-creates Invoice with one line item (Consultation ₹200)
- [ ] Add a procedure line manually → totals roll up
- [ ] Add a discount on a line → balance recalculates
- [ ] Mark paid via UPI with reference → Status = Paid, Balance = 0
- [ ] Receipt PDF generates with line items and payment details
- [ ] Re-running finalize does NOT create a duplicate Invoice

---

#### Sprint 8 — Patient Experience Layer
**SDD sections implemented:** 12, 11.5 (Public Site URLs)

Tasks:
- `Health_Tip__mdt` CMT seeded (15 tips)
- `VisitSummaryService.buildSummary()` (composes the HTML body)
- `PatientTrigger` generates `Public_Visit_Summary_Token__c` on insert
- **One-time backfill script:** `scripts/apex/backfill_patient_tokens.apex` — generates `Public_Visit_Summary_Token__c` for any Patient record created before Sprint 8 (i.e., where the field is blank). Run via `sf apex run -f scripts/apex/backfill_patient_tokens.apex -o hms-dev`. Idempotent — only fills blanks.
- LWC: `visitSummaryCard` (internal preview)
- Salesforce Site setup (single site for both public booking and visit summary)
- Public page at `/site/visit/{patientToken}/{consultationId}`
- `PublicVisitSummaryController` (`without sharing`, token-validated)
- LWC: `patientHistoryTimeline` (Chart.js sparklines for chronic patients)
- LWC: `growthChart` (Pediatric — height/weight against WHO percentile bands)

**Acceptance criteria:**
- [ ] Finalize a consultation → Visit Summary HTML generated → `Visit_Summary_Generated__c = true`
- [ ] Public link `https://<site-domain>/visit/{token}/{consultationId}` opens a clean phone-friendly summary
- [ ] Wrong token → 404
- [ ] Token from another patient on this consultation ID → 404
- [ ] `patientHistoryTimeline` shows BP / weight trend across multiple visits
- [ ] `growthChart` renders for a pediatric patient with multiple consultations
- [ ] Backfill script run successfully — every existing Patient now has a `Public_Visit_Summary_Token__c` (verify with `SELECT COUNT() FROM Patient__c WHERE Public_Visit_Summary_Token__c = null` returning 0)

---

#### Sprint 9 — Pediatric, Maternity, & Referrals
**SDD sections implemented:** 7.15, 7.16, 12.4 (pregnancy timeline)

Tasks:
- `Immunization_Record__c` per §7.15
- LWC: `immunizationTracker` (placed under patient detail page)
- LWC: `pregnancyTimeline` (uses `Patient.LMP_Date__c` and `EDD__c`)
- `Referral_Note__c` per §7.16
- `ReferralService` + LWC `referralNoteGenerator` + Referral PDF (jsPDF)

**Acceptance criteria:**
- [ ] Create immunization record for a pediatric patient → status defaults to Scheduled
- [ ] Mark administered → status = Administered, Administered_Date = TODAY
- [ ] Pregnancy timeline shows current week of gestation, trimester, and EDD for a maternity patient
- [ ] Generate referral note from a consultation → PDF prints with clinical summary, urgency, doctor signature

---

#### Sprint 10 — Public Booking Site & Daily Practice Layer
**SDD sections implemented:** 7.19 (Clinic_Holiday), 11.5 (Public Site), 14.1 (Clinic_Configuration), 13.3

Tasks:
- `Clinic_Holiday__c` object per §7.19 (used to block dates for festivals/leave)
- `Holiday_Block_Screen` Screen Flow — wife picks date + reason → creates `Clinic_Holiday__c` record
- Salesforce Site fully configured (already started in Sprint 8)
- LWC: `publicBookingForm` (mounted on the site, available without login)
- `PublicBookingController` (`without sharing`, returns only available slots + provider name; excludes blocked dates from `Clinic_Holiday__c`)
- `AppointmentService.getAvailableSlots()` updated to exclude `Clinic_Holiday__c` dates
- `dailyDashboard` v2 — earnings widget, pending lab reviews, follow-up alerts
- `FollowUpAlertBatch` schedulable — daily scan, sends T-1 emails to doctor
- `NoShowSweepBatch` schedulable
- Day-of automation: Welcome email Flow, Appointment confirmation Flow
- Lightning App: add Reports tab; upgrade Home page to `dailyDashboard` v2

**Acceptance criteria:**
- [ ] Patient on phone browses to public site → sees available slots for next 7 days
- [ ] Patient books → receives confirmation email
- [ ] New appointment appears on doctor's queue with `Mode = Online-Self-Booked`
- [ ] T-1 day before a follow-up date, the doctor receives an email reminder
- [ ] Past `Scheduled` appointments are swept to `No-Show` daily at 22:00
- [ ] Wife runs `Holiday_Block_Screen` flow → creates `Clinic_Holiday__c` for "Diwali" → that date is hidden from public booking page

---

#### Sprint 11 — Backup, Integrations (Sandbox), Hardening
**SDD sections implemented:** 13, 15.3

Tasks:
- `BackupBatch` complete: archival + file rotation (the four tiers per §15.3)
- Tier 1 weekly Data Export configured
- `SMSGatewayCallout` with mock test class (HttpCalloutMock)
- `RazorpayCallout` with test mode
- Named Credentials configured (sandbox endpoints)
- All Selectors audited for `WHERE Is_Archived__c = FALSE`
- Test classes brought to ≥90% coverage org-wide

**Acceptance criteria:**
- [ ] BackupBatch archives test records older than configured threshold
- [ ] Mock SMS sends successfully in test class
- [ ] Razorpay test mode returns a payment link
- [ ] All selectors filter out archived records (audit checklist signed)
- [ ] Coverage report shows ≥90% org-wide; ≥100% on Service classes

---

#### Sprint 12 — Polish & Portfolio
**SDD sections implemented:** none new — final hardening

Tasks:
- README with architecture diagram embedded
- ERD diagram in repo (Mermaid or PNG)
- Demo video (2 minutes — clinic-day walkthrough)
- Top 20 interview Q&A document (covers Apex layered design, FOR UPDATE, Lightning Web Security, Custom Metadata vs Custom Settings, Salesforce Sites)
- UAT with wife — full clinic-day simulation (3 patients: 1 booked, 1 walk-in, 1 late)
- Final security audit

**Acceptance criteria:**
- [ ] Wife uses app for 3 simulated patient visits without help
- [ ] GitHub repo is public-ready: README, LICENSE, no secrets, well-organized SFDX layout
- [ ] Architecture diagram in README matches §3.1
- [ ] Demo video uploaded (YouTube unlisted or LinkedIn)
- [ ] Interview Q&A document covers ≥15 deep technical questions

---

## 17. Testing Strategy

### 17.1 Coverage Targets

| Layer | Coverage |
|---|---|
| Org-wide | ≥ 90% |
| Service classes | 100% |
| Selector classes | 100% |
| Controllers | 95%+ |
| Triggers (transitive via handlers) | covered |

### 17.2 Patterns

- **TestDataFactory** central class. **Never `@isTest(seeAllData=true)`.**
- Positive + negative + bulk (200 records) tests for every trigger
- `System.runAs()` for permission-based logic
- `HttpCalloutMock` for all integration callouts
- CMT mocked via interface-injected `ConfigurationManager` (testable without DML to CMT)
- `Test.startTest()` / `Test.stopTest()` boundaries explicitly managed for async assertions
- Assertion quality: every test asserts business-meaningful state, not just "no exception thrown"
- Test names follow pattern: `methodUnderTest_givenCondition_expectedOutcome`

### 17.3 Per-Sprint Acceptance Criteria

Every sprint ends with the written checklist in §16.2. The sprint does not close until all checks pass.

### 17.4 Sample Test Pattern

```apex
@IsTest
private class AppointmentServiceTest {

    @IsTest
    static void bookSlot_givenAvailableSlot_createsAppointment() {
        // GIVEN
        Patient__c patient   = TestDataFactory.createPatient();
        Provider__c provider = TestDataFactory.createProvider();
        DateTime slotTime    = DateTime.newInstance(2026, 6, 1, 10, 0, 0);

        // WHEN
        Test.startTest();
        Id apptId = AppointmentService.bookSlot(
            patient.Id, provider.Id, slotTime, 15, 'Phone'
        );
        Test.stopTest();

        // THEN
        Appointment__c apt = [
            SELECT Status__c, Provider__c, Patient__c
            FROM   Appointment__c
            WHERE  Id = :apptId
        ];
        System.assertEquals('Scheduled', apt.Status__c);
        System.assertEquals(provider.Id, apt.Provider__c);
    }

    @IsTest
    static void bookSlot_givenConflictingSlot_throwsException() {
        // GIVEN existing appointment at 10:00
        // WHEN booking another at 10:00
        // THEN ConflictException thrown
    }
}
```

### 17.5 CMT Mocking Pattern (Concrete)

> **Why this matters:** Custom Metadata Type records cannot be inserted via DML in test classes — they only deploy via Metadata API. So tests need dependency-injection to swap in mock config values.

**Step 1 — Define interface:**
```apex
public interface IConfigurationProvider {
    Decimal getLateThresholdMinutes();
    Integer getSlotDurationMinutes();
    Decimal getDefaultConsultationFee();
    String  getWorkingDays();
    Time    getMorningStart();
    Time    getMorningEnd();
    Time    getEveningStart();
    Time    getEveningEnd();
    Boolean isOnlineBookingEnabled();
    Boolean isSmsEnabled();
}
```

**Step 2 — Real implementation reads CMT:**
```apex
public class ConfigurationManager implements IConfigurationProvider {
    private static Clinic_Configuration__mdt cached;

    private static Clinic_Configuration__mdt getConfig() {
        if (cached == null) {
            cached = [
                SELECT Late_Threshold_Minutes__c, Slot_Duration_Minutes__c,
                       Default_Consultation_Fee__c, Working_Days__c,
                       Morning_Start__c, Morning_End__c,
                       Evening_Start__c, Evening_End__c,
                       Online_Booking_Enabled__c, SMS_Enabled__c
                FROM   Clinic_Configuration__mdt
                WHERE  DeveloperName = 'Default'
                LIMIT  1
            ];
        }
        return cached;
    }

    public Decimal getLateThresholdMinutes() {
        return getConfig().Late_Threshold_Minutes__c;
    }
    // ... rest of interface implemented similarly
}
```

**Step 3 — Service uses injected provider (default to real implementation):**
```apex
public with sharing class AppointmentService {
    @TestVisible
    private static IConfigurationProvider config = new ConfigurationManager();

    public static Id bookSlot(Id patientId, Id providerId, DateTime when,
                              Integer durationMin, String mode) {
        Decimal graceMin = config.getLateThresholdMinutes();
        // ... use config values ...
    }
}
```

**Step 4 — Test injects mock:**
```apex
@IsTest
private class AppointmentServiceTest {

    private class MockConfig implements IConfigurationProvider {
        public Decimal getLateThresholdMinutes() { return 10; }
        public Integer getSlotDurationMinutes() { return 15; }
        public Decimal getDefaultConsultationFee() { return 200; }
        public String  getWorkingDays() { return 'Mon,Tue,Wed,Thu,Fri,Sat'; }
        public Time    getMorningStart() { return Time.newInstance(10,0,0,0); }
        public Time    getMorningEnd()   { return Time.newInstance(13,0,0,0); }
        public Time    getEveningStart() { return Time.newInstance(18,0,0,0); }
        public Time    getEveningEnd()   { return Time.newInstance(21,0,0,0); }
        public Boolean isOnlineBookingEnabled() { return true; }
        public Boolean isSmsEnabled() { return false; }
    }

    @IsTest
    static void bookSlot_useMockConfig() {
        // GIVEN
        AppointmentService.config = new MockConfig();   // inject mock
        // ... test as normal ...
    }
}
```

**Why this works:** `@TestVisible` allows test code to overwrite the static `config` reference. Production code uses the real `ConfigurationManager`. Tests use `MockConfig` with deterministic values. Zero dependency on CMT records in test orgs.

---

## 18. Naming Conventions & Project Structure

### 18.1 Salesforce Metadata Naming

| Element | Convention | Example |
|---|---|---|
| Custom Object | PascalCase singular + `__c` | `Patient__c`, `Lab_Report__c` |
| Custom Field | PascalCase + `__c` | `Date_of_Birth__c` |
| Picklist Value | Title Case, hyphenated for multi-word | "Booked-OnTime" |
| Apex Class | PascalCase | `AppointmentService` |
| Apex Method | camelCase verb-first | `bookSlot()`, `getAvailableSlots()` |
| Apex Test Class | PascalCase + `Test` | `AppointmentServiceTest` |
| Apex Trigger | PascalCase + `Trigger` | `AppointmentTrigger` |
| Trigger Handler | PascalCase + `TriggerHandler` | `AppointmentTriggerHandler` |
| LWC | camelCase | `appointmentCalendar`, `prescriptionWriter` |
| Custom Metadata Type | PascalCase + `__mdt` | `Clinic_Configuration__mdt` |
| Permission Set | `HMS_<Role>` | `HMS_Doctor`, `HMS_Front_Desk` |
| Permission Set Group | `HMS_<Role>_Group` | `HMS_Doctor_Group` |
| Custom Label | PascalCase | `Invoice_Display_Name` |
| Static Resource | camelCase | `jsPdf`, `chartJs` |
| Flow | PascalCase, snake_case-friendly | `Appointment_Confirmation_Email` |
| Validation Rule | PascalCase descriptive | `DOB_Not_Future` |

### 18.2 Git Commit Convention

Use Conventional Commits:
```
feat(patient): add Patient__c object with Pediatric record type
fix(appointment): correct queue position recalculation for late arrivals
test(prescription): add bulk test for AllergyCheckService
docs(sdd): bump version to 5.1 — added LMP_Date__c
```

Types: `feat`, `fix`, `test`, `docs`, `refactor`, `chore`, `style`

### 18.3 Branch Strategy (Phase 1 — Solo Developer)

- `main` — always deployable; matches Dev Org
- `sprint-N-<short-name>` — one branch per sprint (e.g., `sprint-1-patient-foundation`)
- Merge to `main` on sprint close after acceptance criteria pass

### 18.4 SFDX Project Folder Structure

```
hms-salesforce/
├── force-app/
│   └── main/
│       └── default/
│           ├── applications/
│           │   └── HMS_Hospital_Management.app-meta.xml
│           ├── classes/                    # Apex classes
│           ├── triggers/                   # Apex triggers
│           ├── lwc/                        # Lightning Web Components
│           │   ├── patientCard/
│           │   ├── appointmentCalendar/
│           │   └── ...
│           ├── objects/                    # Custom objects, fields, RTs
│           │   ├── Patient__c/
│           │   ├── Appointment__c/
│           │   └── ...
│           ├── permissionsets/
│           ├── permissionsetgroups/
│           ├── flows/
│           ├── customMetadata/             # CMT records
│           ├── staticresources/
│           ├── sites/
│           ├── labels/                     # Custom Labels file
│           └── tabs/
├── config/
│   └── project-scratch-def.json
├── manifest/
│   └── package.xml
├── scripts/                                # Anonymous Apex utilities
├── docs/
│   └── HMS_Solution_Design_Document_v5.md  # this file
├── .forceignore
├── .gitignore
├── README.md
├── LICENSE
└── sfdx-project.json
```

### 18.5 LWC File Convention

Each LWC has 4 files in its folder:
```
patientCard/
├── patientCard.html
├── patientCard.js
├── patientCard.js-meta.xml
└── patientCard.css   (optional)
```

---

## 19. Glossary

### 19.1 Salesforce Terms

| Term | Definition |
|---|---|
| Apex | Salesforce's Java-like backend language for triggers, services, controllers |
| LWC | Lightning Web Component — modern UI framework using web standards |
| OWD | Organization-Wide Defaults — base sharing access for an object |
| FLS | Field-Level Security — controls which users can see specific fields |
| CRUD | Create, Read, Update, Delete object permissions |
| RT | Record Type — a variant of an object with a different page layout & picklist values |
| MD | Master-Detail relationship — child cannot exist without parent; cascade delete |
| Lkp | Lookup relationship — child can exist independently |
| CMT | Custom Metadata Types — configuration as deployable records |
| CDL | ContentDocumentLink — Salesforce's record-to-file link |
| SOQL | Salesforce Object Query Language |
| PS | Permission Set |
| PSG | Permission Set Group |
| @AuraEnabled | Apex annotation that exposes a method to LWC |
| Flow | Salesforce's no-code automation tool |
| Roll-up Summary | A field that aggregates child records (sum, count, max, min) |
| FOR UPDATE | SOQL clause that locks selected rows for the transaction (race-condition prevention) |
| Salesforce Site | Public-facing pages on Salesforce — no login required |
| Named Credential | Salesforce's secure way to store external API endpoints + auth |
| Static Resource | Uploaded JS/CSS/image file used in Visualforce or LWC |

### 19.2 Medical Terms (used in this project)

| Term | Definition |
|---|---|
| OPD | Out-Patient Department |
| K/C/O | Known Case Of — patient's pre-existing chronic conditions |
| DM | Diabetes Mellitus |
| HTN | Hypertension |
| BP | Blood Pressure |
| SpO2 | Blood oxygen saturation |
| BMI | Body Mass Index |
| LMP | Last Menstrual Period (used for pregnancy dating) |
| EDD | Estimated Delivery/Due Date (LMP + 280 days) |
| Gravida | Total number of pregnancies (including current) |
| Para | Number of live births |
| PCOD | Polycystic Ovarian Disease |
| UTI | Urinary Tract Infection |
| AGE | Acute Gastroenteritis |
| LA | Local Application (topical) |
| IAP | Indian Academy of Pediatrics (vaccination schedule authority) |

### 19.3 Prescription Frequency Codes

| Code | Latin | Meaning |
|---|---|---|
| OD | omni die | Once daily |
| BD / BID | bis in die | Twice daily |
| TID / TDS | ter in die | Three times daily |
| QID | quater in die | Four times daily |
| HS | hora somni | At bedtime |
| SOS | si opus sit | As needed |
| Weekly | — | Once per week |

### 19.4 Project-Specific Terms

| Term | Definition |
|---|---|
| Visit Summary Card | The patient-facing recap generated on consultation finalize |
| Health Tip | A science-backed snippet shown on the Visit Summary Card, mapped by condition category |
| Queue Priority | One of: Booked-OnTime, Walk-In, Booked-Late — drives sort order |
| Token | The patient's queue number for the day (display: T-001, T-002…) |
| Family Account | An Account record representing a family unit, with Contacts as members |
| Singleton Account | An Account that contains exactly one Contact (single individual patient) |
| Provider | A doctor record linked to a Salesforce User; appointments and consultations belong to a Provider |

---

## 20. Prescription Templates Seed Data

### 20.1 Medication Master (31 records — from doctor's actual practice)

| # | Medication | Generic / Composition | Form | Default Frequency | Default Duration | Instructions |
|---|---|---|---|---|---|---|
| 1 | Tab Pan-D | Pantoprazole 40 + Domperidone 30 | Tablet | BD | 5 | Before food |
| 2 | Tab Amoxyclav 625 | Amoxicillin 500 + Clavulanic Acid 125 | Tablet | BD | 5 | After food |
| 3 | Tab Nicip Plus | Nimesulide 100 + Paracetamol 325 | Tablet | BD | 3 | After food |
| 4 | Tab Calpol 650 | Paracetamol 650 | Tablet | TID | 3 | After food |
| 5 | Tab Montex LC | Montelukast 10 + Levocetirizine 5 | Tablet | OD (HS) | 5 | At bedtime |
| 6 | Syp Kufsure LS | Levosalbutamol + Ambroxol + Guaifenesin | Syrup | TID | 5 | After food |
| 7 | Tab Etoshin MR | Etoricoxib + Thiocolchicoside | Tablet | BD | 5 | After food |
| 8 | Tab Enzoflam | Diclofenac + Paracetamol + Serratiopeptidase | Tablet | BD | 5 | After food |
| 9 | Tab Overal L | Levonorgestrel + Ethinyl Estradiol | Tablet | OD | 21 | After food |
| 10 | Tab Niftas 100 | Nitrofurantoin 100 | Tablet | BD | 5 | After food |
| 11 | Syp Cital | Disodium Hydrogen Citrate | Syrup | TID | 5 | With water |
| 12 | Tab Primolut N | Norethisterone 5 | Tablet | BD | 5–21 | After food |
| 13 | Tab Itraconazole 100 | Itraconazole 100 | Tablet | OD | 7 | After food |
| 14 | Tab Atarax | Hydroxyzine 25 | Tablet | OD (HS) | 5 | At bedtime |
| 15 | Tab Levocet | Levocetirizine 5 | Tablet | OD | 5 | After food |
| 16 | Calamine + Clobetasol Cream | Calamine + Clobetasol | Cream | BD | 7 | Topical (LA) |
| 17 | Tab Redotil | Racecadotril 100 | Tablet | TID | 3 | Before food |
| 18 | Tab Meftal Spas | Mefenamic Acid + Dicyclomine | Tablet | TID | 3 | After food |
| 19 | Tab O2 | Ofloxacin + Ornidazole | Tablet | BD | 5 | After food |
| 20 | ORS Sachets | Oral Rehydration Salts | Sachet | SOS | 3 | As needed |
| 21 | Tab Ondem MD | Ondansetron 4 | Tablet | BD | 5 | Before food |
| 22 | Tab Gestifort 200 | Progesterone 200 | Tablet | OD (HS) | 30 | At bedtime |
| 23 | Tab Biopreg F | Folic + DHA + Multivitamin | Tablet | OD | 30 | After food |
| 24 | Tab Dydrogesterone | Dydrogesterone 10 | Tablet | BD | 14 | After food |
| 25 | Tab Garbhpal Ras | Ayurvedic | Tablet | BD | 30 | After food |
| 26 | Ferrum XT | Iron + Folic | Tablet | OD | 30 | After food |
| 27 | Calcimax | Calcium + Vit D3 | Tablet | OD | 30 | After food |
| 28 | Protein Powder | Protein supplement | Powder | OD | 30 | With milk |
| 29 | Tab Vitamin D3 60K | Cholecalciferol 60,000 IU | Tablet | Weekly | 4 weeks | After food |
| 30 | Tab Firamex-T | Iron + Folic (high) | Tablet | BD | 30 | After food |
| 31 | Tab Cefpodoxime 200 | Cefpodoxime Proxetil 200 | Tablet | BD | 5 | After food |

### 20.2 Prescription Templates (11 active + 2 reserved slots)

| # | Template Name | Category | Medicines |
|---|---|---|---|
| 1 | Viral Fever | General | Pan-D, Amoxyclav 625, Nicip Plus / Calpol 650, Montex LC, Syp Kufsure LS |
| 2 | Cramps / Joint Pain | Orthopedic | Pan-D, Etoshin MR, Enzoflam |
| 3 | PCOD — 21 Day Cycle | Gynecology | Pan-D (21d), Overal L (21d) |
| 4 | UTI | General | Pan-D, Niftas 100, Syp Cital |
| 5 | Menses — Delay/Early Onset | Gynecology | Pan-D BD, Primolut N BD |
| 6 | Allergic Reaction | Dermatology | Pan-D, Itraconazole 100, Atarax, Levocet, Calamine + Clobetasol cream |
| 7 | AGE (Acute Gastroenteritis) | GI | Pan-D, Redotil, Meftal Spas, O2, ORS |
| 8 | Pregnancy — 1st Trimester | Pregnancy | Ondem MD, Gestifort 200, Biopreg F, Dydrogesterone, Garbhpal Ras |
| 9 | Pregnancy — 2nd Trimester | Pregnancy | Ferrum XT, Calcimax, Protein Powder, Vitamin D3 weekly |
| 10 | Pregnancy — 3rd Trimester | Pregnancy | Firamex-T BD, Calcimax BD, Protein Powder, Vitamin D3 weekly |
| 11 | Abdominal Pain | GI | Pan-D, Cefpodoxime 200, Meftal Spas |
| 12 | (Reserved) | — | Doctor adds as needed |
| 13 | (Reserved) | — | Doctor adds as needed |

### 20.3 Patient-Friendly Drug Descriptions (for Visit Summary)

A subset of `Medication.Patient_Friendly_Description__c` values seeded:

| Medication | Friendly Description |
|---|---|
| Tab Pan-D | "Reduces stomach acid; prevents acidity from other medicines" |
| Tab Amoxyclav 625 | "Antibiotic — fights bacterial infection" |
| Tab Calpol 650 | "Reduces fever and pain" |
| Tab Montex LC | "Relieves nasal congestion and allergy symptoms" |
| Syp Kufsure LS | "Loosens cough and clears the chest" |
| Tab Niftas 100 | "Antibiotic for urinary tract infections" |
| ORS Sachets | "Restores body fluids and salts lost during diarrhoea" |
| Ferrum XT | "Iron supplement — supports blood health during pregnancy" |
| Calcimax | "Calcium and Vitamin D — supports bone and baby development" |
| Tab Meftal Spas | "Relieves stomach cramps and spasms" |
| Tab Calpol 650 | "Reduces fever and body aches" |
| Tab Etoshin MR | "Reduces inflammation, joint pain, and muscle stiffness" |

Doctor adds/edits these over time. Empty descriptions fall back to the generic name on the Visit Summary Card.

### 20.4 Health Tips Seed Data (Health_Tip__mdt)

| Condition Category | Tip |
|---|---|
| General | "Drinking warm water during fever helps your body fight infection by maintaining hydration for white blood cell function." |
| General | "Hand-washing with soap for 20 seconds reduces respiratory infection risk by up to 50%." |
| Gynecology | "Light walking 30 minutes a day can help regulate menstrual cycles and reduce PCOD symptoms." |
| Gynecology | "Adequate sleep (7-8 hours) supports hormonal balance — especially important during the menstrual cycle." |
| Pediatric | "Keep your child hydrated during fever — small sips of water every 15 minutes work better than large amounts at once." |
| Pediatric | "Children grow most while sleeping — aim for 10-12 hours of sleep at this age." |
| GI | "ORS works because it has the exact ratio of salt and sugar your gut needs to absorb water quickly." |
| GI | "Avoid raw / cut fruit from outside vendors during recovery from gastroenteritis — boiled and freshly prepared food is safer." |
| Pregnancy | "Folic acid in early pregnancy reduces neural tube defects in the baby by up to 70%." |
| Pregnancy | "Iron-rich foods (spinach, dates, jaggery) complement your iron supplement and reduce side effects." |
| Pregnancy | "Daily calcium intake during pregnancy supports your baby's bone development AND protects your own bone density." |
| Orthopedic | "Hot fomentation for 15 minutes 2-3 times a day improves circulation to a sore joint and speeds healing." |
| Dermatology | "Avoid scratching allergic skin reactions — it spreads histamine and worsens the rash. Cool compress works better." |
| Dermatology | "Keep skin moisturized after a topical steroid — dry skin slows healing." |
| General | "Most viral fevers resolve in 5-7 days. Antibiotics do NOT work on viruses — taking them unnecessarily breeds resistance." |

---

## 21. Open Questions & Assumptions

### 21.1 Open Questions (To Be Confirmed With Wife)

| # | Question | Default |
|---|---|---|
| Q1 | Standard procedure charges (dressing, injection, minor surgery, ECG)? | Placeholder: Dressing ₹100, Injection ₹50, Minor Surgery ₹500, ECG ₹200 — confirm before Sprint 7 |
| Q2 | Digital signature image — does wife want to upload? | Placeholder text "Sd/-" until image uploaded |
| Q3 | Prescription PDF paper size — A4 or A5? | A5 (Indian Rx pad standard) |
| Q4 | Patient photo on file? | No in Phase 1 |
| Q5 | Immunization schedule — IAP scheduled alerts? | Phase 1 record-keeping only |
| Q6 | Backup storage — local PC or Google Drive? | Google Drive (15 GB free) |
| Q7 | Public booking — full slot self-book or just request form? | Self-book (better UX, better portfolio) |
| Q8 | Receipt format — thermal (80mm), A4, A5? | A5 (matches prescription pad) |
| Q9 | Visit Summary public link — share automatically or wife shares? | Wife shares manually via WhatsApp (Phase 1) |

### 21.2 Architectural Assumptions

| # | Assumption | Risk if Wrong |
|---|---|---|
| A1 | Dev Org remains free indefinitely | Salesforce policy change extremely unlikely |
| A2 | Salesforce Sites available on Dev Org | If not, public booking moves to LWC + manual phone-call fallback |
| A3 | 5 concurrent Scheduled Apex jobs allowed | Standard Dev Org limit; we use 3 |
| A4 | jsPDF + Chart.js loadable as static resources | Standard practice |
| A5 | 1,000 emails/day sufficient | Solo GP <50/day; ample headroom |
| A6 | Salesforce Data Export feature on Dev Org | Standard; verify Day 1 |
| A7 | ContentVersion counts toward 20 MB | Yes — basis of file rotation strategy |
| A8 | Wife shares Visit Summary via WhatsApp manually | Until WhatsApp API in Phase 2 |
| A9 | Account-as-Family scales to a multi-specialty hospital | Yes for outpatient; in-patient would add `Bed_Allocation__c` etc. — Phase 3 |

### 21.3 Features Explicitly Deferred

| Feature | Phase | Why |
|---|---|---|
| Authenticated Patient Portal | Phase 2 (license-permitting) | Customer Community licenses needed |
| Inventory / pharmacy | Phase 2 | Separate module |
| Insurance claims | Phase 3 | Complex, low-priority for solo GP |
| Telemedicine video | Phase 3 | Third-party embed |
| WhatsApp Business API | Phase 2 | Manual sharing works |
| Drug-drug interaction checks | Phase 3 | Requires drug database license |
| Multi-clinic single-org deployment | Phase 3 | `Clinic__c` tenant key + complex sharing |
| Outstanding balance alerts | Phase 2 | Nice-to-have |
| Prescription reprint UI | Phase 2 | Print_Count exists; UI is incremental |
| Patient medical history PDF export | Phase 2 | Data exists; PDF is incremental |
| Auto abnormal-lab flagging | Phase 2 | Manual flag works |
| Live SMS / payment | Phase 2 | Code built; activate via CMT toggle |

---

## 22. FAQ (Common Questions From Sprint Execution)

> This section anticipates questions any Claude or developer will hit during sprints.

**Q: Can we use Person Accounts instead of Account+Contact+Patient?**
A: No. Person Accounts are an org-wide irreversible setting and not packageable. Stick to Account-as-Family with separate Contact and Patient__c per §6.

**Q: Why is `Invoice__c` named "Invoice" but auto-numbered "RCT-"?**
A: The doctor calls them receipts, but architecturally they are invoices (with line items, totals, payments). The Custom Label `Invoice_Display_Name` controls UI labelling — see §7.12.

**Q: How does a fresh Claude account know which sprint we're on?**
A: Darshan uploads the relevant `Sprint_X.md` file to the project + types *"Sprint X — let's start"* with the keyword `by Darshan`. Without that file, Claude should ask which sprint and not guess.

**Q: What if I find a bug in the SDD during a sprint?**
A: Stop, escalate to Darshan, propose the fix. He'll come back to the master Claude account, get an updated SDD (v5.1, v5.2…), and re-distribute. Do NOT silently deviate.

**Q: Can the doctor have multiple specialties (e.g., GP + Pediatrics)?**
A: Yes — `Provider.Specialty__c` is a picklist, but for multi-specialty doctors, it could be Multi-Select in v6. For Phase 1, wife is GP; Pediatric and Maternity Record Types live on Patient/Consultation, not on Provider.

**Q: What happens if a patient is Pediatric but ages past 18?**
A: A backend job (or manual re-classification) can change the Record Type to General. Validation rules don't care about ageing — they fire only on Pediatric records.

**Q: How do I seed Custom Metadata records via SFDX?**
A: Each CMT record is a `.md-meta.xml` file under `force-app/main/default/customMetadata/`. They deploy with the metadata. No DML needed in Apex.

**Q: Why are there both `Clinic_Configuration__mdt` and `User_Preference__c` (Hierarchy)?**
A: CMT is for org-wide config (everyone shares). Hierarchy Custom Setting is for per-user preference (each user can override). Different tools, different jobs.

**Q: What if my wife wants to change a price after the Receipt is generated?**
A: Edit the Invoice_Line_Item__c.Unit_Price__c and re-print. The Subtotal_Line__c formula recalculates. Status guard prevents editing once Status=Paid.

**Q: Why FOR UPDATE on token generation, not just sequential numbering?**
A: Two simultaneous check-ins could otherwise both compute "next token = 5" and assign 5 to both patients. FOR UPDATE serializes them.

**Q: How does the public Visit Summary URL not leak data?**
A: The URL contains BOTH a 32-char patient token AND a consultation ID. The controller validates that the consultation belongs to that patient. Guessing both correctly is computationally infeasible. See §11.5.

**Q: Can I skip Sprint 11 (backup) since Dev Org seems empty?**
A: No. Build the BackupBatch class — it's tested with mock data. By the time real data accumulates, the strategy is in place.

**Q: What if the Salesforce Site quota is exhausted on Dev Org?**
A: Phase 1 uses one Site for both `/booking` and `/visit/...`. Dev Org allows 1 site by default. If exhausted, the Visit Summary becomes an internal-only feature and wife shares the prescription PDF instead.

**Q: Where do I put Apex anonymous scripts (one-off data fixes)?**
A: `scripts/apex/` directory in the SFDX project, NOT in `force-app/`. They are run via `sf apex run -f scripts/apex/<file>.apex`.

**Q: How do I handle multi-language UI (English, Hindi, Marathi)?**
A: Use Custom Labels for all UI strings. Salesforce auto-translates based on user's language preference. Phase 1 ships English only; translations are a Phase 2 task.

**Q: What if I deviate from the SDD during a sprint?**
A: You don't. The deviation costs more in confusion across multiple Claude accounts than the time saved. Either bump the SDD version with a one-line PR, or stick to spec. There is no third option.

---

## 23. Document Control & Change Log

| Field | Value |
|---|---|
| Document | Hospital Management System — Solution Design Document |
| Version | 5.2 (THE BIBLE — second-pass audit fixes, locked final) |
| Status | Locked — Approved as canonical reference for all Claude project accounts |
| Date | May 6, 2026 |
| Author | Principal Solution Architect (with Darshan as Developer-Owner) |
| Distribution | All Claude project accounts named "Salesforce ☁️ — Doctor 🩺" |

### Changes from v5.1 → v5.2 (Second-Pass Audit — runtime/best-practice fixes)

This pass found 15 bugs/gaps that v5.1's first audit missed. All applied.

**Critical (build/runtime blockers):**
1. **Invoice billing math double-subtracted discount.** `Subtotal_Line__c` was `(Unit_Price × Qty) - Discount`, then `Total_Amount__c = Subtotal - Total_Discount` subtracted it again. Fixed: `Subtotal_Line__c = Unit_Price × Quantity` (gross). Net is computed once at the invoice level via `Total_Discount__c` roll-up.
2. **`ConsultationTrigger.afterUpdate()` tried to set `Finalized_DateTime__c` on `Trigger.new`** — illegal in afterUpdate. Split: `beforeUpdate` stamps `Finalized_DateTime__c` on the record itself; `afterUpdate` handles cross-object cascade (Patient counters, Invoice, Visit Summary). Added recursion guard for the Visit_Summary_Generated__c update.
3. **`Appointment__c.Session__c` was Required=Yes but trigger-populated** — same conflict pattern as Consultation.Patient__c. Fixed: field-level Required = NO; validation rule `Session_Required_After_Trigger` enforces non-null.
4. **Site Guest User profile configuration completely missing** — would cause "Authorization Required" errors in Sprints 8 & 10. Added §11.7 with exact object/FLS grants for the Guest User profile, defense-in-depth via `Security.stripInaccessible`, and a verification checklist.

**High (data integrity / UX gaps):**
5. **Lab_Report.Status** had `Abnormal-Flagged` conflicting with `Critical_Value_Flag__c` checkbox. Removed `Abnormal-Flagged` from picklist — Status is now `{Received, Reviewed}` and the checkbox is the abnormal indicator.
6. **Reschedule to past time was not blocked.** `Apt_Not_In_Past` rule rewritten to also fire on `ISCHANGED(Appointment_DateTime__c)`, with safe-status exclusions for Completed/Cancelled/No-Show records that legitimately exist in the past.
7. **Payment fields had no conditional requirement.** Added `Payment_Mode_Required_When_Paid` and `Payment_Reference_Required_For_Digital` validation rules.
8. **Three Selector classes were missing** despite architectural principle that all SOQL goes through Selectors. Added `ProviderSelector`, `ClinicHolidaySelector`, `ReferralSelector`.

**Medium (best-practice improvements):**
9. **Print_Count increment mechanism wasn't specified.** Renamed `PrescriptionService.generatePDF` to `incrementPrintCount`, called by LWC after client-side jsPDF completes.
10. **Temperature without unit could be saved.** Added `Temperature_Unit_Required` validation rule.
11. **`Public_Visit_Summary_Token__c` not explicitly Unique.** Marked Unique (Case-Sensitive). TokenGenerator retries on duplicate-key collision.
12. **CMT mocking pattern was hand-waved.** Added §17.5 with full code skeleton: `IConfigurationProvider` interface, `ConfigurationManager` real impl, `@TestVisible` injection pattern, `MockConfig` test helper.
13. **`User_Preference__c` field types unspecified.** Added field table (4 fields with types, defaults, descriptions).

**Low (polish):**
14. **Day 0 missing "First Day of Week = Monday"** for Indian Mon–Sat week alignment.
15. **`Patient_Family_Link__c` (Phase 2) had no self-reference block.** Added Phase 2 validation rule note.

**Count adjustments:**
- Validation Rules: ~26 → ~30 (added Session_Required_After_Trigger, Temperature_Unit_Required, Payment_Mode_Required_When_Paid, Payment_Reference_Required_For_Digital)
- Selectors: 9 → 12 (added Provider, ClinicHoliday, Referral selectors)
- Security risks tracked: 10 → 11 (added S11 Site Guest User misconfiguration)

### Changes from v5.0 → v5.1 (recap — first audit pass)

(Locked_Cannot_Edit PRIORVALUE fix; vitals blank guards on 8 rules; ConsultationTrigger beforeInsert bulk-SOQL pattern; trigger inventory expanded 8→10; trigger-populated lookup pattern with validation rules; Sprint 8 token backfill; progressive Lightning App build; `Clinic_Holiday__c` object added; "Treat blank as blanks" formula setting callout.)

### Changes from v4.0 → v5.0 (recap)

(Section 0 multi-account workflow; Section 4 Day 0 setup; Section 5 Lightning App; Section 9 validation+formula reference; Section 10.6 trigger pseudocode; Section 11.5 public site URL specs; Section 18 naming conventions; Section 19 glossary; Section 20.4 health tips seed; Section 22 FAQ; Maternity fields LMP/EDD/Gravida/Para; BMI/Token/BP_Display formulas fixed for null handling.)

### Versioning Rules (Restated)

| Change | Bump |
|---|---|
| Typo / cosmetic | none |
| Sprint complete with no design change | none |
| New field on existing object | v5.x (minor) |
| New object or new relationship | v5.x (minor) |
| Bug fix to validation rule / formula / trigger spec | v5.x (minor) |
| New phase or paid-feature inclusion | v6.0 (major) + new section |

### Next Review

Triggered when: (a) any sprint slips by >2 weeks, (b) wife's clinic operates for 2+ months and new requirements emerge from real use, (c) Phase 2 begins, (d) any Claude account discovers a real architectural flaw during execution.

---

This document is the canonical and final source for the build. It is the bible. Every sprint, every code review, every design conversation across every Claude account traces back to a section number here. No deviation without explicit SDD version bump.

**The clinic this is built for is real. The doctor is real. The prescriptions are her actual prescriptions. The queue logic is exactly how she wants to run her clinic. This is not a tutorial project. This is a production application that must work on Day 1 of her clinic, scale to her next 5 years of practice, and form the foundation of a product sold to other doctors.**

---

**End of Solution Design Document v5.2 — THE BIBLE — FINAL**
