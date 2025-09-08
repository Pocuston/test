# Project Context

#PROJECT# (#PROJECT#) is embarking on a critical architectural transformation to address significant challenges stemming from rapid growth and a fragmented, "hacky" system built incrementally over time. The goal is to evolve into a scalable, efficient, and innovative platform capable of supporting ambitious growth targets and leadership in the telehealth industry.

## Business Domain and Business Model

#PROJECT# operates as a **white-labeled telehealth platform** specializing in **non-acute conditions** such as medical weight loss, testosterone replacement, and erectile dysfunction. They offer a comprehensive suite of clinical solutions, including providing licensed clinicians, healthcare professionals, and support staff across all 50 states.

**Key Aspects:**

- **Market Focus:** Primarily serves the rapidly growing medical weight loss market (e.g., GLP1 products) and other non-acute conditions. Clients include medical health companies and marketing agencies driving patient traffic.

- **Scale and Growth:** Processes **6,000 to 18,000 booking requests daily**, with potential to double in a year. Generates ~$40M/month in recurring revenue. Handles ~500,000 sync/async visits per month. Scaling from 100 to 1,000 clients.

- **Revenue Model:** Acts as both an "Amazon" (prescribing meds) and an "Uber" (contracting 20,000 clinicians, mostly via agencies). Owns pharmacies, generating revenue from **subscriptions and medication fulfillment**. Clinicians are paid per engagement, not hourly.

- **Strategic Goals:** Targeting **$10B+ annual revenue**. Needs tech transformation from bottleneck to strategic asset. Focus on **AI-First**, speed, and simplicity. Expanding into new pillars (employer health benefits, HeyRevia offerings to practices/insurers).

- **Core Challenge:** Moving from a one-to-one-to-one model (company-medication) to one company with multiple pathways and dozens of meds. Requires standardization with client-specific flexibility.

## Current Architecture

Built incrementally under rapid growth, resulting in **technical debt**. Primarily **Event-Driven and Serverless**, with **AWS EventBridge** as the central bus.

**Key Components & Integrations:**

- **EHR:** **Healthie** SaaS with Org/Sub-org model → silos patients, difficult multi-tenancy. **Major pain point**.

- **Workflow:** **Zoho Desk/Flow** manage medication, billing, orders. Used as SoT for orders & billing (not intended purpose).

- **Client App:** React SPA (Clinic App) abstracts Healthie with GraphQL (AppSync). Provides medication ordering UI.

- **Prescribing:** **DoseSpot** (med history) & **Photon** (pay-per-script).

- **Communication & AI:** **Hey Revia** (subsidiary). Real-time comms + **ACE** (AI Clinical Engine) as care plan orchestrator, backed by Medplum. Powers millions of daily tasks.

- **3rd Parties:** **Planbase** (workforce). **Doxy** (video, being replaced by Amazon Connect + Chime). **Stripe/ChargeB** (payments).

- **Data Handling:** Patient data in Healthie charting notes. RX ordering service in AWS for pharmacies.

## Pain Points

**Scalability/Performance:**

- System cannot scale with growth.

- Healthie limitations block scale.

- Scheduling sync delays (20 min) cause double bookings.

- Medication ordering overly complex → blocks new programs.

- Zoho Desk mapping (ticket ↔ formulary) limits multiple meds.

- Daily ops calls for issue resolution are unsustainable.

**Reliability/Stability:**

- Zoho Desk/Flow barely work; unreliable at scale.

- Permissions, versioning, rollback missing.

- System acts like a **stateless machine**; tracking hard.

- Proof-of-concepts shipped fast → debt & fragility.

**Data Management/Integrity:**

- No single source of truth (esp. scheduling).

- Healthie Org/Sub-org → duplicate patient accounts, legal risk.

- Inconsistent payment models, unclear fulfillment.

- Zoho misused as SoR for billing.

- 13% payments fail, manual matching required.

- Healthie lacks structured encounter/care plan data.

**Workflows/User Experience:**

- Excessive manual ops (onboarding, availability).

- Click-intensive provider management.

- Context switching in Healthie is painful.

- Clinic App UX poor → longer visits, attrition.

- Disjointed patient journey (booking, refills).

- No universal order/shipping tracking.

- Medication selection confusing, provider-unfriendly.

**Maintainability/Extensibility:**

- "Hacky" solutions, hard to improve.

- No standardized rules/docs.

- Config buried in Zoho Flows.

- Sales-led programs sold before tech assessed.

- Form template updates manual/messy.

- Pharmacy integrations complex; EHR swap won’t fix all.

**Orchestration Challenges:**

- Hey Revia’s exact orchestration unclear.

- Trade-offs: rapid changeability vs locked-down reliability.

- Hard to define rules engine parameterization.

- Orchestration → main challenge for FHIR backend integration.

## Stakeholders & Mandates

**#PROJECT# Leadership:**

- **Steve (CPO, #PROJECT#) – Project Sponsor:** Drives overall strategy, vision (5 years vs. 5 months).

- **Curtis (CTO, #PROJECT#) – Architecture Lead:** Accountable for TO-BE design, decommissioning Healthie.

- **Christian (COO, #PROJECT#):** Pushes for rapid Medplum MVP, sometimes rushing implementation.

- **Devin (Medication Management, #PROJECT#):** Expert in ordering, Zoho flows, pain points.

**Oaks Lab Team:**

- **Tonda (PM, Oak’s Lab) – Project Lead:** Responsible for day-to-day delivery, coordinating dependencies.

- **Jakub (@kuba, SWA, Oak’s Lab):** Responsible for Data Architecture, TO-BE design, partnering with Curtis.

- **Jamie (Product Manager, Oak’s Lab):** Organizes pain points, scope, stakeholders.

- **Vilem, Noah:** Scheduling, call-out processes.

**Hey Revia:**

- **David:** FHIR + Medplum POC, AI orchestration (Accountable).

- **Shaun:** System architecture, AI integration, orchestration (Accountable).

- **Gloria:** AI Orchestration (Responsible).

**Medplum:**

- **Madeleine:** Workshops, FHIR mapping, data modeling.

- **Rahul:** Core team, FHIR architecture patterns.

- **Finn:** Multi-tenancy and access policies.

**Other Internal Teams:** Patient Support, Clinical, Billing, Pharmacy, Solutions (AWS RX).

**External Vendors/Partners:** Healthie, Zoho, Planbase, DoseSpot, Photon, Stripe/ChargeB, Junction, Telescope, Amazon Connect partner.

## RACI – Roles & Responsibilities

| Workstream                 | Responsible            | Accountable              |
| :------------------------- | :--------------------- | :----------------------- |
| **Project Lead**           | Tonda (PM, Oak’s Lab)  | Steve (CPO, #PROJECT#)   |
| **Data Architecture**      | Jakub (SWA, Oak’s Lab) | Curtis (CTO, #PROJECT#)  |
| **Clinician Experience**   | Lakshmi                | –                        |
| **AI Orchestration**       | Gloria                 | David / Shaun (HeyRevia) |
| **Payments & Fulfillment** | Jamie                  | Jack / Devin             |

## Other Relevant Information

- **Strategic Medplum Transformation:** Replace fragmented tools with proprietary FHIR-compliant platform. Medplum is foundation but needs custom dev. POC underway.

- **AI-First Mentality:**
  - AI for intake data validation, pre-charting, predictive analytics, compliance monitoring.

  - FHIR adoption → AI agents 10x more productive.

- **Care Pathways & Multi-Tenancy:** Must support 100+ pathways per client. Medplum Org/OrgAffiliation & access policies offer better multi-tenancy.

- **Project Approach & Urgency:** Tension between fast MVP (co-founder push) vs long-term scalable design. Deliverables include: problem report, PRD, data dictionary, workflow/gap analysis, strategic plan for payments/fulfillment.

## Domains and Areas

- **Patient & Clinical Data**
  - Patient demography
  - Intake forms
  - Clinical notes
  - Charting
  - Patient-submitted data
  - Patient Lifecycle

- **Organization & Clients management**
  - Multi-tenancy
  - Organization onboarding
  - Hierarchy
  - Custom Configuration
  - Business rules

- **Practitioners**
  - Practitioners Onboarding
  - Credentialing
  - Licenses
  - Assignment to Organizations
  - Trainings
  - Practitioner Lifecycle

- **Products & Healthcare Services**
  - Clinical protocols
  - Definition of programs
  - Patient Eligibility
  - Products in programs

- **Medicine Formulary Management**
  - Formularies definitions
  - Compounds

- **Availability and Scheduling**
  - Availability management
  - Slots generation
  - Practitioner selection
  - Appointments
  - Encounters

- **Payment Models**
  - Payment Processors Integration
  - Refill logic & Subscription
  - Linking Orders
  - Add ons
  - Bundles
  - Accounting

- **Medicine & Service Ordering**
  - Compound Orders
  - Non-compound orders
  - Lab Orders
  - Order Lifecycle (fulfillment events)

- **Fulfilment & Shipping**
  - Orders to Pharmacies
  - Shipment tracking

- **User Management**
  - Users
  - Roles
  - Groups
  - Permissions
