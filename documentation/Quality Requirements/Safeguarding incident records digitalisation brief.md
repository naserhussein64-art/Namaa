# Namaa Safeguarding Incident Records Digitalisation Brief

## 1. Document control

| Field | Entry |
| --- | --- |
| Project | Namaa |
| Document status | Draft technical requirements brief; no system is approved, built, tested, operational, or authorised for real data |
| Version | 0.3 |
| Responsible authority | YISA governing body for safeguarding and legal data-governance decisions; Namaa project leadership for bounded preparation |
| Safeguarding process owner | Formally appointed Safeguarding Lead — appointment pending |
| Planned technical preparation team | Fouad and Fareed — assigned now to requirements and paper design; executable synthetic-data prototyping begins only after formal Phase-0 completion and approval of the exact requirements version |
| Responsible entity or entities and applicable data-accountability roles | Open; controller, joint-controller, processor, representative and other roles must be determined from the actual facts where applicable |
| Independent privacy and security reviewer | Open |
| Created | 19 August 2026 |
| Related procedure | [Namaa Safeguarding Reporting and Response Procedure](Safeguarding%20reporting%20and%20response%20procedure.md) |
| Phase-0 workbook | [Namaa Safeguarding Incident Records Phase 0 Requirements Package](Safeguarding%20incident%20records%20Phase%200%20requirements%20package.md) |
| Access | This requirements brief may be public; source secrets, architecture-security details, local contacts, user lists, audit logs, and all live records are restricted |
| Current boundary | Fouad's and Fareed's present authority is limited to requirements, process diagrams, architecture options, and non-executable paper or interface design using invented examples. An executable prototype is not yet authorised and may begin only after Phase 0 is formally completed; it may then use synthetic data only. Neither person receives automatic access to a safeguarding case, child data, production environment, controller decision, case decision, or safeguarding authority. |

## 2. Purpose

The intended system would support the minimum secure creation, routing, protection, review, retention, and authorised closure of YISA safeguarding incident records. It must implement an already approved safeguarding process; it must not decide what is safe, determine credibility or guilt, investigate a child-protection concern, replace an emergency route, or provide child-protection case management.

Digitalisation is optional. YISA must compare the proposed system with a simpler secure controlled alternative. No production system may be used unless it reduces risk and can be operated lawfully, securely, reliably, and with sufficient competent support.

## 3. Minimum functional scope

If approved, the system should provide only the functions justified by the final process and data plan:

- protected submission of the minimum initial safeguarding report;
- a non-identifying case or report reference that does not expose a child's name in titles, notifications, or filenames;
- conflict-aware routing to the approved focal point, alternate, Safeguarding Lead, or independent bypass;
- secure receipt confirmation without sending sensitive content through ordinary email or messaging;
- controlled risk, action, referral, review, decision, and closure entries for authorised safeguarding roles;
- a separate access and audit record showing who viewed, created, changed, exported, or deleted information and when;
- controlled retention, legal hold where applicable, deletion, export, and transfer at role or provider change;
- safe operational monitoring without exposing case content; and
- de-identified trend output only after disclosure-risk review and minimum-cell or suppression rules are approved.

Attachments, images, recordings, identity documents, free-text exports, mobile offline copies, cross-border access, and automated notifications are disabled by default and require a separate necessity and risk decision.

## 4. Explicit non-functions

The system must not:

- score risk, truthfulness, a child, reporter, witness, or accused person automatically;
- use AI to triage, summarise, translate, classify, recommend a referral, or make a safeguarding decision on live case information;
- become a general participant, attendance, MEL, HR, complaint, or donor database;
- conduct an investigation or replace qualified safeguarding and legal judgement;
- publish a child, reporter, witness, subject, location, or referral contact;
- allow shared accounts, anonymous administrator activity, silent record alteration, or uncontrolled downloads;
- place live records, backups, exports, logs, screenshots, credentials, or service contacts in GitHub; or
- give project leaders, board members, funders, partners, developers, or IT administrators routine case access merely because of their general role.

## 5. Role and access separation

| Function | Planned or required role | Permitted scope | Prohibited by default |
| --- | --- | --- | --- |
| Requirements, design, and later synthetic prototype | Fouad and Fareed | During Phase 0, prepare requirements, process diagrams, architecture options, and non-executable designs with invented examples. After formal Phase-0 completion and requirements approval, build and correct the smallest segregated executable prototype using synthetic data only. | Executable prototyping before Phase-0 completion; live or copied case data; production access; case, controller, or safeguarding decisions; or self-approval of security |
| Safeguarding process ownership | Formally appointed Safeguarding Lead or conflict-free substitute | Approve process logic, role routing, minimum fields, access need, case workflow, and safeguarding acceptance evidence | Sole technical-security approval or access where personally implicated |
| Data-governance decision | Responsible entity or entities and the fact-based applicable data-accountability roles, with qualified data-protection input | Approve purpose, lawful basis, notices, rights, sharing, jurisdiction, retention, deletion, and breach handling within their authority | Assuming one entity holds every role or delegating the legal decision to the developers |
| Production administration | Named competent administrator under an approved access and emergency-access procedure | Maintain availability and configuration with minimum privilege | Routine ability to read case content; unlogged emergency access |
| Independent privacy and security review | Competent person not responsible for building the reviewed version | Test architecture, access, logging, transfer, backup, deletion, incident response, and residual risk | Approving their own implementation work |
| Case users | Individually authorised safeguarding roles | Access only the cases and functions currently needed for their assigned duty | Bulk access, unrelated cases, unrestricted export, or shared credentials |
| Management assurance | Naser and authorised governance roles | Receive safe aggregate assurance and blocking issues needed for decisions | Routine child-level or case-level access merely through management status |

If the small team cannot preserve these boundaries technically and operationally, the system must not process real case data.

## 6. Minimum security, privacy, and safeguarding requirements

Before production, the approved design must document and test:

- the responsible entity, purpose, lawful basis, applicable jurisdictions, data categories, source, recipients, child and reporter rights, notices, and information-sharing rules;
- data minimisation, structured fields, restricted free text, separate identity mapping where feasible, and protection from identifiers in alerts, URLs, filenames, and logs;
- individual accounts, role-based least privilege, strong authentication including multi-factor authentication for privileged and case-access roles, account lifecycle, and rapid access removal;
- encryption in transit and at rest, controlled key and secret management, secure device and session rules, and no credentials in source control;
- tamper-evident audit logging, monitored privileged activity, time synchronisation, and a documented route for correcting errors without silently rewriting history;
- secure, tested backup and restoration with the same or stronger access, retention, encryption, and deletion controls as the live system;
- approved hosting, provider, data location, cross-border access, availability, support, subcontractor, exit, and secure-export arrangements;
- retention, review, legal hold, deletion, backup expiry, and evidence-preservation rules for each record type;
- a breach and security-incident process connected to the safeguarding route where child harm is possible;
- protection against unauthorised export, screenshots where controllable, bulk download, ordinary email, personal messaging, personal cloud, removable media, and uncontrolled printing;
- availability and safe fallback arrangements so a technical outage cannot block urgent reporting or emergency action;
- accessibility and safe reporting design for authorised reporters without exposing the system or child to additional risk; and
- independent threat modelling, privacy and safeguarding risk assessment, security testing, permissions testing, recovery testing, and remediation of every blocking finding.

The exact controls must be adapted to the final hosting, users, volume, law, local connectivity, and threat context. Listing a control is not evidence that it exists or works.

## 7. Development and activation sequence

### Phase 0A — Necessity and alternatives screen

- Use Workbook A of the [Phase 0 Requirements Package](Safeguarding%20incident%20records%20Phase%200%20requirements%20package.md) to compare the same approved safeguarding use case across a controlled non-digital option, a minimal digital option, and any justified alternative.
- Use a conflict-free Namaa decision owner, safeguarding input, and sufficient technical input to make the comparison without sensitive information. Add qualified legal or data-protection input if the screen itself raises a material issue in that domain.
- Record one exact outcome: continue into detailed digital requirements, select the controlled non-digital option and stop digital work, or defer because the evidence is insufficient.
- A stop or defer outcome does not require the full Phase-0B role structure and does not authorise a prototype.

**Permitted data:** public source material and invented examples only.

### Phase 0B — Detailed requirements, only if Phase 0A retains a digital option

- Complete the remaining [Phase 0 Requirements Package](Safeguarding%20incident%20records%20Phase%200%20requirements%20package.md) for the exact proposed use case and requirements version.
- Appoint the safeguarding process owner, qualified data-protection input, independent reviewer, and decision owner; identify the responsible entity or entities and determine the applicable data-accountability roles from the actual facts.
- Finalise the reporting procedure, roles, conflict routes, minimum fields, local legal duties, data flow, access matrix, provider and hosting review, security requirements, retention, breach route, fallback, verification plan, and exact transition decision.
- Close every blocking Phase-0B design or review finding before Phase 1 can be authorised.

**Permitted data:** public source material and invented examples only. Phase 0B remains requirements and non-executable design work.

### Phase 1 — Synthetic-data prototype

- Phase 1 may start only after detailed Phase 0B is formally complete and the exact Section 16 outcome expressly authorises Phase 1 for the recorded requirements version.
- Fouad and Fareed may design and build the smallest prototype against an approved requirements version.
- All people, cases, contacts, services, identifiers, attachments, and credentials used for testing must be invented and visibly labelled synthetic.
- Development and test environments must contain no copied production information.

**Permitted data:** synthetic data only. This phase is not a pilot with children and is not production readiness.

### Phase 2 — Independent verification

- Conduct safeguarding workflow and conflict-bypass tests.
- Conduct privacy, permissions, threat, security, backup, restoration, deletion, audit, availability, and incident-response tests.
- Record findings, owners, corrections, evidence, retest results, unresolved risk, and the exact reviewed version.

**Permitted data:** synthetic data only. Live, copied, pseudonymised, de-identified, or historical real case data must not be used to prove the prototype or test environment.

### Phase 3 — Production decision

Real data may be enabled only after:

- the policy, procedure, roles, channels, local referral annex, and data plan are adopted and operational;
- the responsible entity, hosting, contracts, permissions, legal positions, access, retention, breach, support, and exit arrangements are approved;
- every blocking privacy, security, safeguarding, and recovery finding is closed and independently verified;
- users are trained, individually authorised, and tested;
- a safe non-digital or alternative fallback is active; and
- the competent governing, safeguarding, and data roles issue their required domain decisions or sign-offs, followed by the single applicable Namaa gate owner passing NQ-G0.5 or NQ-G3 for the exact child-contact or data activity.

A production approval alone does not authorise child contact, collection, intake, or use of real child or safeguarding information.

### Phase 4 — Controlled operation and review

- Monitor access, security events, failures, reports, user understanding, provider changes, and control effectiveness.
- Reassess after a relevant incident, material change, new user group, new integration, hosting or jurisdiction change, legal change, or scheduled review.
- Pause intake or access where safety, confidentiality, integrity, availability, or lawful operation cannot be protected.

## 8. Minimum acceptance evidence

| Area | Required evidence before real-data use | Current status |
| --- | --- | --- |
| Approved safeguarding process | Adopted exact procedure, workflow, roles, conflict bypass, and fallback | Open |
| Legal and data governance | Responsible entity or entities and a fact-based map of applicable controller, joint-controller, processor, representative and other roles; qualified legal and data-protection review; purposes, bases, notices, rights, sharing, hosting, transfers, retention, and breach route | Open |
| Technical specification | Versioned requirements, architecture, data flow, threat model, access matrix, audit design, backup, deletion, availability, and exit plan | Open |
| Technical implementation | Exact version deployed in approved environments with secrets and access controlled | Not built |
| Independent verification | Safeguarding, privacy, security, permissions, recovery, deletion, and incident tests with closed blocking findings | Not performed |
| Operational ownership | Named system owner, administrator, support, safeguarding users, substitute, and escalation route | Open |
| Training and access | Individual authorisation, understanding check, minimum access, and removal procedure | Open |
| Final decision | Required domain decisions, written production approval, and the separate single applicable NQ-G0.5 or NQ-G3 decision for the exact version, users, data, hosting, location, activity, and period | Not issued |

## 9. Open decisions

- Whether a digital system is necessary for the first Namaa programme.
- The responsible entity or entities, fact-based applicable data-accountability roles, German and Syrian requirements, and any project-carrier or host responsibilities.
- The safeguarding process owner, production system owner, administrator, data-protection role, and independent privacy and security reviewer.
- Hosting provider and jurisdiction, cross-border access, connectivity, support, backup, exit, and cost.
- Exact fields, access roles, retention and deletion periods, attachments, notification channels, fallback, and reporting outputs.
- Whether Fouad and Fareed will proceed from present requirements and paper design into Phase-1 synthetic prototyping and, later, beyond it; each transition requires the written terms, supervision, conflicts, access, and independent review applicable to that phase.

## 10. Standards basis and status boundary

This brief applies the safe-record, need-to-know, confidentiality, data, technology, reporting, response, and accountability principles in the [Keeping Children Safe International Child Safeguarding Standards, 2024](Keeping%20Children%20Safe/KCS-ICS-Standards-EN-2024.pdf), the [KCS facilitator's guide, 2024](Keeping%20Children%20Safe/KCS-Developing-CS-policy-and-procedures-EN-2024.pdf), and the existing YISA safeguarding policy.

Where European data-protection law applies, the exact design must also be reviewed against the official [General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj), including data protection by design, security, sensitive and criminal-offence data, breach, impact-assessment, transfer, and processor requirements as applicable. The reference does not determine that every GDPR provision applies to YISA's final model or establish compliance.

This is a project design brief, not a legal opinion, security certification, privacy approval, system acceptance, or authority to collect or process real information.

## 11. Change history

| Version | Date | Change | Status |
| --- | --- | --- | --- |
| 0.1 | 19 August 2026 | Recorded Fouad and Fareed as the planned technical preparation team; limited present authority to requirements and paper design; placed any executable synthetic-data prototype after formal Phase-0 completion and requirements approval; and defined the system purpose, non-functions, separation of duties, minimum controls, development sequence, acceptance evidence, and open decisions. | Draft preparation brief only; no executable prototype, system, live data, access, legal basis, role appointment, test, approval, or production authority |
| 0.2 | 19 August 2026 | Linked the controlled Phase-0 requirements workbook and made its completion for the exact use case and requirements version part of the Phase-0 sequence. | Draft alignment only; the workbook is blank and no Phase-0 completion, executable prototype, system, real data, access, test, approval, or production authority exists |
| 0.3 | 19 August 2026 | Separated the limited Phase 0A necessity screen from detailed Phase 0B requirements; separated fact-based data-accountability roles from appointment language; and clarified that required governing, safeguarding and data-domain decisions are followed by one applicable Namaa NQ-G0.5 or NQ-G3 decision, while production approval alone does not authorise child contact or real-data intake. | Draft governance alignment only; no responsible data role, Phase 0B, gate, production system, real data, access, test, or operational authority is approved |
