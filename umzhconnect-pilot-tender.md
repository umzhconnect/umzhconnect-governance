# UMZH Connect Pilot Tender: Digital Referrals from General Practice

**Scope:** Call for technology providers to implement and pilot digital referrals according to the UMZH Connect Implementation Guide, with part-funding by UMZH Connect.
**Status:** Draft / v0.3 — for Steering Committee review
**Date:** 2026-12-17
**Issuer:** UMZH Connect Steering Committee · **Procedure owner:** Technical Office

---

## Table of Contents

1. [Summary](#1-summary)
2. [Background](#2-background)
3. [Scope of the pilot](#3-scope-of-the-pilot)
4. [Who can apply](#4-who-can-apply)
5. [Funding](#5-funding)
6. [Approval requirements](#6-approval-requirements)
7. [Award criteria](#7-award-criteria)
8. [Selection procedure](#8-selection-procedure)
9. [Compliance](#9-compliance)
10. [Obligations of funded pilots](#10-obligations-of-funded-pilots)
11. [Application package](#11-application-package)

---

## 1. Summary

| | |
|---|---|
| **What** | Pilot implementations of digital referrals from general practice to UMZH Connect members, built on the [UMZH Connect Implementation Guide](https://build.fhir.org/ig/umzhconnect/umzhconnect-ig/) (Clinical Order Workflow). |
| **Who** | Technology providers, such as practice information systems (PIS), GP network platforms and integrators, applying together with at least one general practitioner or associated organization and at least one receiving UMZH Connect member. |
| **Phase I** | **Referral by API:** the GP side sends referrals to a UMZH Connect member through the IG's APIs and the shared services. Live operation with real patient data. |
| **Phase II** | **Closed loop:** the GP side reads the outputs of the referral (appointments, clinical reports) as structured FHIR data. |
| **Funding** | Part-funding of **CHF 20,000 per phase** and pilot, paid against milestones. Phase II funding requires an opt-in, at the latest 3 months before the Phase I deadline, and a completed Phase I. |
| **Budget** | Total **CHF 200,000**, so up to **5 pilots** can be funded (5 × CHF 40,000). |

> **On "general practice":** throughout this tender, *general practitioner / general practice* stands representatively for the wider range of **referrers** the standard serves — for example specialist practices, outpatient and ambulatory clinics, and other referring care providers such as rehabilitation clinics or nursing and home-care services. General practice is the pilot's deliberate starting point, as the highest-volume sending side; the IG and shared services are not limited to it. For this pilot, however, hospitals on a cantonal hospital list are excluded as senders ([§4](#4-who-can-apply)).

---

## 2. Background

UMZH Connect replaces manual re-entry between healthcare providers with standardized, automated data exchange. One data contract, the FHIR Implementation Guide (IG) based on the international Clinical Order Workflow (COW), defines the use cases, data structures, API operations and security. Patient data stays with the treating provider. The shared services provide discovery (the mCSD registry) and machine-to-machine authorization (OAuth 2.0 / SMART on FHIR).

The university hospitals are on board as receivers of referrals. The pilot tender brings the **sending side, general practice,** onto the standard. It proves the workflow end to end in live operation and builds the installed base in the PIS market that a national standard needs.

---

## 3. Scope of the pilot

### 3.1 Phase I — Referral by API

The applicant implements the **Placer** role for the referral use case of the IG:

> **Data focus of Phase I:** the **patient master data** (demographics and administrative/referral context) and the **reason for referral** are the mandatory core. **Referenced clinical resources** (findings, reports, attachments) are **optional** and may be included where the GP system already holds them structured.

- Create and send referrals from the GP system to a UMZH Connect member (the **Fulfiller**) through the IG's API operations and data structures, built on CH Core and the related Swiss IGs.
- Use the **shared services**: find the receiver's endpoint in the mCSD registry, and authenticate through the UMZH Connect authorization server.
- Track the status of the referral on the shared task, as defined by the IG.
- Integrate into the GP's everyday workflow, push-button and without re-entering data.
- Operate the implementation **in production with real patient data** for the pilot period.

### 3.2 Phase II — Closed loop

The applicant extends the implementation to **read the outputs** of a referral back into the GP system as structured FHIR data, as defined by the IG:

- **Appointments** scheduled by the receiver.
- **Clinical reports**, such as the discharge or consultation report, as structured FHIR resources rather than PDF attachments only.
- Display the outputs and, where the GP system supports it, import them, linked to the original referral.

### 3.3 Out of scope

- Implementing the Fulfiller role, or changes to the receiving hospitals' systems.
- Proprietary extensions that bypass the IG or the shared services.
- Use cases other than referral, such as lab or radiology orders. These may follow in later calls.

---

## 4. Who can apply

- **Lead applicant:** a technology provider that develops or operates the sending system. This can be a PIS vendor, a GP network platform or an integrator.
- **Pilot partner (mandatory):** at least one **general practitioner or associated organization**, such as a group practice, health center or GP network, that commits to piloting in live operation.
- **Receiving member (mandatory):** at least one **UMZH Connect member**, including Insel Spital, that confirms in writing its readiness to receive the referrals in the pilot period.
- **Excluded:** hospitals listed on an official cantonal hospital list (Spitalliste) cannot apply as lead applicant or pilot partner.

One technology provider may submit one application. It may name several pilot partners and receiving members.

---

## 5. Funding

- **Amount:** CHF 20,000 per phase and funded pilot, so at most CHF 40,000 per pilot.
- **Total budget:** CHF 200,000, so **at most 5 pilots** are funded. Phase II funds of pilots that did not opt in, or did not complete Phase I, are not passed on to other applicants. They remain with the Steering Committee for a later call.
- **Part-funding:** the funding covers part of the implementation effort. The applicant discloses the total effort and bears the remainder. There is no legal claim to funding.
- **Milestone-based payment:**

| Phase | Milestone | Evidence | Share |
|---|---|---|---|
| I | M1 — Conformance | Sandbox integration and the conformance suite passed for the Placer role | 30% |
| I | M2 — Go-live | Mandatory security and data-protection review passed, then registry entry and production credentials issued, first live referral sent | 30% |
| I | M3 — Stable operation | At least 20 live referrals over at least 8 weeks, plus a pilot report | 40% |
| II | M4 — Conformance | Conformance suite passed for reading appointments and clinical reports | 40% |
| II | M5 — Closed loop live | At least 10 completed loops in production, plus a pilot report | 60% |

- **Deadlines:** Phase I must reach M3 within 9 months of the funding agreement. Phase II starts once Phase I is completed (M3) and the opt-in is confirmed, and must reach M5 within 6 months of its start. The Steering Committee may extend a deadline once if the delay was not caused by the applicant, for example if the receiver is not ready.
- **Phase II opt-in:** applicants may opt in to Phase II at application or later, at the latest **3 months before the Phase I deadline**. If the Phase I deadline is extended, the opt-in deadline moves with it. A later opt-in is declared in writing to the Technical Office together with a Phase II plan, and the Technical Office confirms it.
- **Phase II release:** Phase II funding is released only to pilots that opted in **and** completed Phase I.

---

## 6. Approval requirements

An application is approved only if it meets **all** of the following mandatory requirements. They are assessed pass/fail before scoring.

| # | Requirement | Evidence in the application |
|---|---|---|
| R1 | **Technical implementation that adheres to the IG** for the Placer role of the referral use case, with no proprietary deviations | Technical concept mapped to the IG's profiles and operations; commitment to pass the conformance suite |
| R2 | **Commitment to pilot with productive, real-life data** in Phase I | Signed letter of intent by the pilot partner(s), with a planned go-live date |
| R3 | **Referrals from a general practitioner** (or associated organization) **to a UMZH Connect member** (including Insel Spital) | Letters of intent by the pilot partner and the receiving member |
| R4 | **Usage of the shared services**: mCSD registry for discovery and the authorization server for access | Technical concept; acceptance of the onboarding pipeline |
| R5 | **Opt-in for Phase II funding**: a declaration whether the applicant applies for Phase II; the opt-in can be made at application or later, at the latest 3 months before the Phase I deadline | Signed declaration; plan for Phase II if opted in at application (a later opt-in submits the plan with the opt-in, see [§5](#5-funding)) |

We further recommend these additional mandatory requirements, to be confirmed by the Steering Committee:

| # | Requirement | Rationale |
|---|---|---|
| R6 | **Data protection and security:** a data-protection concept, a processing agreement with the pilot partner, hosting in Switzerland or a country with adequate protection, and compliance with the security baseline of the [reference architecture](reference-architecture.md) | Live patient data from day one; mandatory security review ([Governance Blueprint §10](governance-blueprint.md#10-security-privacy--compliance-governance)) |
| R7 | **Open contribution:** generic fixes and improvements to the shared artifacts are contributed back. The applicant's own product remains its property. | Openness principle ([Governance Blueprint §12](governance-blueprint.md#12-intellectual-property-licensing--openness)) |
| R8 | **Transparency of the future licensing/cost model:** the applicant discloses at application the intended pricing and licensing model for productive use after the pilot — e.g. licence fees, per-practice or per-transaction charges, and support/maintenance terms — so participants can assess total cost of ownership | No lock-in and predictable cost before the network scales ([Governance Blueprint §12](governance-blueprint.md#12-intellectual-property-licensing--openness)) |

---

## 7. Award criteria

Applications that meet all requirements are scored from 0 to 5 per criterion. If more than five applications qualify, the five with the highest weighted scores are funded. The next-ranked applications form a waiting list for the case that a funded pilot withdraws before M1.

| Criterion | Weight | What scores well |
|---|---|---|
| **Technical approach and IG adherence** | 30% | A clear mapping to the IG, a sound architecture, use of the sandbox and party stack, a realistic test approach |
| **Pilot readiness** | 25% | Committed partners on both sides, a concrete plan to go live, a credible timeline, an experienced team |
| **Reach and scalability** | 20% | Installed base among GPs, a path from the pilot to general availability in the product, the number of practices that can follow |
| **Data protection and security** | 15% | Quality of the data-protection concept, hosting, access control, incident handling |
| **Value for money** | 10% | Co-financing share, plausibility of the effort, an opt-in to Phase II at application, and a transparent, fair future licensing/cost model (R8) |

**Diversity of the portfolio:** when scores are close, the Steering Committee may prefer a mix of systems, vendors and receiving members over several pilots on the same stack. This rule is published with the call.

---

## 8. Selection procedure

| Step | What happens | Responsible | Indicative timing |
|---|---|---|---|
| 1. **Publication** | Call, criteria, templates and timeline are published on the UMZH Connect website and announced to PIS vendors, GP networks and associations | Technical Office | 31.12.2026 |
| 2. **Information session and Q&A** | One online information session; written questions are collected, and all answers are published anonymously to all interested parties | Technical Office | 31.1.2027 |
| 3. **Submission** | Applications are submitted electronically by the deadline; late submissions are not accepted | Applicants | 28.2.2027 |
| 4. **Formal check** | Completeness and mandatory requirements (R1–R8) checked; one short deadline to fix purely formal gaps | Technical Office | 1.3.–5.3.2027 |
| 5. **Evaluation** | Each panel member scores independently, then the panel reaches a consensus score. The Governance & Data-Protection representative may veto an application on compliance grounds. | Evaluation panel | 8.3.–12.3.2027 |
| 6. **Technical presentation** | Shortlisted applicants demonstrate their approach and answer questions (optional, at the panel's discretion) | Evaluation panel | 15.3.2027 |
| 7. **Award decision** | The Steering Committee decides on the panel's recommendation; the decision and its reasons are minuted | Steering Committee | 19.3.2027 |
| 8. **Notification and agreement** | All applicants receive a written decision with brief reasons; funded pilots sign the funding agreement and the participation agreement | Technical Office | 26.3.2027 |
| 9. **Kick-off and monitoring** | Pilots start onboarding; milestone evidence is reviewed by the Technical Office before each payment | Technical Office | 5.4.2027 |

**Evaluation panel:** 3–5 members appointed by the Steering Committee for this call: the Technical Office lead (chair), one representative each of the Use-Case & IG WG and of the Governance & Data-Protection WG (who holds the compliance veto), one clinical representative from general practice and, optionally, one independent external expert.

**Conflicts of interest:** panel and Steering Committee members declare their interests for this call. Members with ties to an applicant, or who represent a receiving member named in an application, recuse themselves from the evaluation and decision on that application. Recusals are minuted.

**Reconsideration:** unsuccessful applicants may request reconsideration once, in writing, within 10 days. Requests can only be based on procedural errors, not on the scoring. The Steering Committee decides finally.

---

## 9. Compliance

### 9.1 Funding and procurement law

UMZH and its member institutions are public bodies. The part-funding is designed as a **subsidy** (Staatsbeitrag): the applicant co-finances the work, keeps the rights to its product and serves its own customers, and UMZH Connect buys no service for its own use. The amounts are below the thresholds for open procurement.

The call follows the principles of **transparency, equal treatment and non-discrimination**:

- The criteria and weights are published in advance.
- All applicants receive the same information.
- There is no exclusivity, and no funded vendor receives preferential treatment in onboarding or in the standard.

### 9.2 Data protection

The GP is the controller of the patient data and the technology provider acts as its processor under a processing agreement, bound by the Federal Act on Data Protection (nDSG) and medical professional secrecy (Art. 321 StGB), and before go-live both complete a data-protection impact assessment using the UMZH Connect DSFA blueprint in [`datenschutz/`](datenschutz/).

### 9.3 Information security

- The provider meets the security baseline of the [reference architecture](reference-architecture.md): client credentials and key management, encrypted transport, audit logging and patch management.

### 9.4 Regulatory

- The applicant self-assesses whether its implementation qualifies as a medical device (MepV / MDR) and remains responsible for that. Pure communication software usually does not qualify.
- The pilot does not replace or interfere with the electronic patient record (EPD).

### 9.5 Funding conditions

- The [General Terms and Conditions for ICT Services (AGB für IKT-Leistungen), edition March 2025, of Digitale Verwaltung Schweiz](https://www.digitale-verwaltung-schweiz.ch/application/files/6417/4198/0050/AGB-IKT-Leistungen-2025-DE.pdf) form part of the funding agreement and apply where this tender and the funding agreement do not provide otherwise. By way of exception, clauses 27.2 and 27.3 (rights to work results and custom software) do not apply: the applicant keeps the rights to its product ([§9.1](#91-funding-and-procurement-law), R7).
- The funds may be used only for the described implementation and pilot.
- The Technical Office may review milestone evidence and, for cause, effort records.
- Funding is **reclaimed** in full or in part if:
  - statements in the application were false;
  - the pilot is abandoned after payment;
  - funded results are used to bypass the standard;
  - the same work is funded twice.
- Funded pilots may be named publicly. The pilot reports and lessons learned are published, after removing confidential business information.

---

## 10. Obligations of funded pilots

- Complete the onboarding pipeline and productive run conformant to a supported IG version
- Delegate a contact to the Use-Case & IG WG for the pilot period. Raise IG issues through the change-request process.
- Report pilot metrics monthly, without personal data:
  - number of referrals and completed loops;
  - error and rejection rates;
  - time to go-live;
  - feedback from users on both sides.
- Deliver a pilot report per phase: technical lessons learned, workflow impact and change requests for the IG.

---

## 11. Application package

1. **Applicant profile:** organization, product(s), installed base among GPs, team and references.
2. **Partners:**
   - letter(s) of intent by the pilot partner(s) (R2, R3);
   - letter(s) of intent by the receiving member(s) (R3).
3. **Technical concept:** architecture, mapping to the IG for Phase I and, if opted in, Phase II, use of the shared services, test approach.
4. **Plan:** milestones M1–M5 with dates, dependencies and risks.
5. **Budget and cost model:** total effort and co-financing on the budget template ([§5](#5-funding)), and the intended future licensing/cost model (R8).
6. **Data protection and security:** data-protection concept, hosting, processing agreement template, security measures.
7. **Declarations:**
   - opt-in for Phase II, or that the applicant will decide later (R5);
   - acceptance of the funding conditions ([§9.5](#95-funding-conditions)) and of the obligations of funded pilots, including the onboarding pipeline ([§10](#10-obligations-of-funded-pilots));
   - no double funding of the same work ([§9.5](#95-funding-conditions)).

> **Form of the application — keep it lean.** We expect a **compact slide deck** that covers the topics above (applicant profile, partners, technical concept and IG mapping, plan and milestones, budget and co-financing, data protection and security, and the future licensing/cost model), rather than a long prose document. The letters of intent, the budget and the declarations are attached separately on the provided templates. Clarity and conciseness count, not length.

