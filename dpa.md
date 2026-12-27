---
title: Data Processing Agreement (DPA)
company: OudyWorks OÜ
lastUpdated: "2026-12-27"
description: GDPR Article 28 Data Processing Agreement between business customers (Controllers) and OudyWorks OÜ (Processor).
---

# Data Processing Agreement (DPA)

**Effective Date / Last Updated:** December 27, 2026

This Data Processing Agreement ("**DPA**") forms part of the [OudyWorks OÜ Terms of Service](./terms-of-service.md) and any supplemental product-specific terms (together, the "**Agreement**") between **OudyWorks OÜ** (Registry Code `14849503`, Lasnamäe linnaosa, Sepapaja tn 6, Tallinn, Harju 15551, Estonia; "**Processor**") and the business customer agreeing to the Agreement ("**Customer**" or "**Controller**").

This DPA applies only to the extent that OudyWorks OÜ processes Personal Data on behalf of Customer as a Processor under Regulation (EU) 2016/679 ("**GDPR**") or comparable data protection laws.

## 1. Definitions

Terms such as "**Personal Data**", "**Processing**", "**Controller**", "**Processor**", "**Data Subject**", "**Sub-Processor**", and "**Personal Data Breach**" have the meanings given to them in the GDPR.

## 2. Scope & Documented Instructions

OudyWorks OÜ shall process Personal Data solely on documented instructions from Customer (including as initiated through Customer's configuration of the Services, API calls, integrations, webhooks, and MCP authorizations), unless required to do so by applicable EU or Member State law. OudyWorks OÜ will promptly inform Customer if, in its opinion, an instruction infringes the GDPR or other applicable data protection law.

## 3. Confidentiality & Personnel

OudyWorks OÜ ensures that all personnel authorized to process Personal Data are bound by contractual or statutory obligations of confidentiality and receive appropriate access strictly on a need-to-know basis.

## 4. Security Measures

OudyWorks OÜ implements and maintains appropriate technical and organizational measures as required by GDPR Article 32 and described in **Annex II** below.

## 5. Sub-Processors

Customer provides general written authorization for OudyWorks OÜ to engage the Sub-Processors listed in **Annex III** below.

- OudyWorks OÜ binds each Sub-Processor to written data protection obligations no less protective than those in this DPA.
- OudyWorks OÜ remains liable for the performance of its Sub-Processors' data protection obligations.
- OudyWorks OÜ will provide reasonable advance notice (**at least 30 days** before authorizing a new Sub-Processor to process Customer Personal Data). Customer may object on reasonable data protection grounds within that notice period by emailing [privacy@oudy.works](mailto:privacy@oudy.works). If the parties cannot resolve the objection in good faith, Customer may discontinue the affected Service feature or terminate the affected Service.

## 6. Assistance With Data Subject Rights

Taking into account the nature of the Processing, OudyWorks OÜ shall provide reasonable technical and organizational assistance (including self-service integration disconnect and deletion workflows, or responding to Customer instructions sent to [privacy@oudy.works](mailto:privacy@oudy.works)) to enable Customer to fulfill its obligations to respond to Data Subject requests under GDPR Chapter III.

If an end customer submits a privacy request directly to OudyWorks OÜ concerning data controlled by Customer, OudyWorks OÜ may direct the Data Subject to Customer and coordinate with Customer as required.

## 7. Personal Data Breach Notification

OudyWorks OÜ shall notify Customer without undue delay after becoming aware of a confirmed Personal Data Breach affecting Customer Personal Data, and provide reasonable information available to assist Customer in fulfilling its obligations under GDPR Articles 33 and 34. Notification does not constitute an admission of fault or liability.

## 8. Return & Deletion Upon Termination

Upon termination of the Services or Customer's verified written request, OudyWorks OÜ shall delete or return all Customer Personal Data in its active systems within **30 days**, except where retention is required by applicable EU, Estonian, or other law. Residual copies in encrypted backups expire automatically on a rolling schedule.

## 9. Audits & Information

OudyWorks OÜ shall make available to Customer reasonable information necessary to demonstrate compliance with this DPA and GDPR Article 28, and allow for and contribute to reasonable audits conducted by Customer (or an independent auditor mandated by Customer) no more than once per 12 months, subject to reasonable advance notice, confidentiality commitments, and non-disruption of multi-tenant operations (and at Customer's expense unless an audit reveals material non-compliance).

## 10. International Transfers

Where Customer Personal Data is transferred outside the European Economic Area (EEA) to a country not recognized as providing an adequate level of protection, OudyWorks OÜ relies on valid transfer mechanisms including:

- European Commission Adequacy Decisions;
- The **EU–U.S. Data Privacy Framework (DPF)** (for certified recipients); or
- The European Commission's **Standard Contractual Clauses (SCCs)** (Commission Implementing Decision (EU) 2021/914, Module Two: Controller-to-Processor), incorporated by reference where required.

## 11. Contact

Data protection notices and DPA inquiries should be sent to **[privacy@oudy.works](mailto:privacy@oudy.works)**.

---

## Annex I — Details of Processing

- **Subject Matter & Duration:** Provision of OudyWorks OÜ's cloud SaaS Services (including Reqas) for the duration of Customer's active workspace plus any applicable post-termination deletion window.
- **Nature & Purpose:** Ingesting, storing, organizing, transmitting, moderating, automating, and (where enabled by Customer) AI-assisting customer communications, comments, mentions, reviews, support tickets, orders, and shortlink/biolink attribution metrics solely to deliver the Services requested by Customer.
- **Categories of Data Subjects:** Customer's end customers, leads, reviewers, commenters, website visitors, and authorized workspace team members/agents.
- **Categories of Personal Data:** Names, handles, avatars, email addresses, phone numbers, messaging platform IDs, messages, comments, reviews, attachments, order/commerce records, shipping addresses, support tickets, IP addresses, click/attribution metadata, and any optional fields submitted by Customer or its end customers.
- **Special Category Data (GDPR Art. 9):** The Services are **not designed** as regulated healthcare record systems and do not include a HIPAA Business Associate Agreement unless separately executed. If Customer chooses to enable optional intake tools (such as Reqas's `clinicIntake` tool) or otherwise collect health or other special category data, **Customer is solely responsible** for establishing a valid GDPR Article 9 legal basis (e.g., explicit consent) and complying with applicable healthcare and privacy laws.

## Annex II — Technical & Organizational Security Measures

- **Encryption:** TLS encryption for data in transit; encryption at rest for cloud databases, object storage, and backups.
- **Secrets Management:** Third-party OAuth access tokens, refresh tokens, and API keys are stored in encrypted cloud secrets management (Google Cloud Secret Manager) and never exposed to client browsers.
- **Tenant Isolation & Access Control:** Multi-tenant logical separation enforced via server-side authentication, Firebase Auth custom claims, workspace-scoped security rules, and role-based access control.
- **Application Protection:** Abuse prevention via Firebase App Check (Google reCAPTCHA v3), webhook cryptographic signature verification, rate limiting, and audit logging.
- **Operational Hygiene:** Least-privilege internal access, short-lived webhook deduplication/diagnostic logs, and automated secret/token purge upon channel disconnect or workspace deletion.

## Annex III — Authorized Sub-Processors

| Sub-Processor | Purpose | Primary Region / Transfer Basis | Applicability |
| --- | --- | --- | --- |
| **Google Cloud Platform / Firebase** (Google Ireland Ltd. / Google LLC) | Cloud hosting, Firestore, Realtime Database, Auth, Cloud Functions, Cloud Tasks, Cloud Storage, Secret Manager, FCM, Remote Config, App Check (reCAPTCHA v3) | `europe-west1` (Belgium, EU); EU–U.S. DPF / SCCs where applicable | Always |
| **Google Gemini API** (Google LLC) | AI reply generation, suggested review replies, automation generation, and FAQ embeddings | Google Cloud / EU–U.S. DPF / SCCs | Only when workspace AI features are used |
| **Cloudflare, Inc.** | Edge routing and KV cache (7-day TTL) for `l.reqas.io` shortlinks | Global edge; EU–U.S. DPF / SCCs | When link tracking / shortlinks are enabled |
| **Finma** (`api.fin.ma`) | Biolink page hosting and attribution analytics | External API (configured per workspace) | Only when Biolinks app is enabled |
| **U.S. National Library of Medicine (NIH Clinical Tables API)** | Stateless ICD-10-CM symptom lookup (`clinicaltables.nlm.nih.gov`) | United States (public API, no persistent customer identifiers sent by default) | Only when AI `clinicIntake` tool is enabled |
