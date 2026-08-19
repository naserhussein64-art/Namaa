# Namaa Safeguarding Incident Records Phase 0 Requirements Package

## 1. Document control

| Field | Entry |
| --- | --- |
| Project | Namaa |
| Document status | Controlled draft Phase-0 requirements workbook; not adopted, completed, tested, or approved |
| Version | 0.1 |
| Responsible authority | YISA governing body for safeguarding and legal data-governance decisions; Namaa project leadership for bounded preparation |
| Safeguarding process owner | Formally appointed Safeguarding Lead or conflict-free substitute — appointment pending |
| Technical preparation team | Fouad and Fareed — requirements, process diagrams, architecture options, and non-executable paper or interface design using invented examples only |
| Responsible entity or entities and applicable data-accountability roles | Open; controller, joint-controller, processor, representative, and other roles must be determined from the actual facts where applicable |
| Information-security owner | Open |
| Qualified legal and data-protection input | Open |
| Independent privacy and security reviewer | Open; must not have built or self-approved the version reviewed |
| Decision owner for Phase 0 | Open; must be formally authorised by the YISA governing body |
| Created | 19 August 2026 |
| Parent brief | [Namaa Safeguarding Incident Records Digitalisation Brief](Safeguarding%20incident%20records%20digitalisation%20brief.md) |
| Safeguarding process | [Namaa Safeguarding Reporting and Response Procedure](Safeguarding%20reporting%20and%20response%20procedure.md) |
| Access | This blank workbook may be public. Completed records may contain restricted architecture, supplier, threat, access, legal, or safeguarding information and must be stored according to their classification. No live safeguarding or child data belongs in this file or in GitHub. |

## 2. Purpose, present boundary, and completion rule

This package turns Phase 0 of the digitalisation brief into a concrete decision and evidence workbook. It is used to decide whether Namaa needs a digital safeguarding-record system at all and, if so, what the exact approved requirements must be before an executable prototype can start.

At present:

- no system, executable prototype, development environment, provider, hosting location, responsible entity or applicable data-accountability role map, lawful basis, retention schedule, live-data route, or production access is approved;
- Fouad and Fareed may prepare requirements, workflows, architecture options, and non-executable paper or interface designs with invented examples only;
- no real, copied, pseudonymised, de-identified, anonymisation-attempted, or historical safeguarding or child case may be used for design examples, development, demonstration, testing, or training;
- no person receives case access, safeguarding authority, controller authority, or security-approval authority through a general Namaa, YISA, management, board, developer, or IT role; and
- completion of a table or signature in this workbook does not adopt the safeguarding procedure, approve child contact, establish legal compliance, or authorise real-data processing.

Phase 0 has two steps. **Phase 0A** is an early necessity screen under Section 4 and may stop or defer digital work before the full role structure or detailed workbooks are created. **Phase 0B** begins only if Phase 0A selects a digital option for further design. Phase 0B is complete, and Phase 1 may start, only when every required Phase-0 design entry and evidence item is final for one exact requirements version, every blocking design matter is closed, the independent review is complete, and the authorised decision owners expressly select **Phase 1 authorised** under Section 16. A **not complete** or **digital option stopped** outcome does not complete Phase 0B or authorise Phase 1. There is no conditional Phase-0 pass.

Phase 0A requires only conflict-free Namaa decision ownership, safeguarding input, and sufficient technical input to compare the options without using sensitive information. Qualified legal or data-protection input is added where the screen itself raises a material legal or data issue. If the controlled non-digital option is selected or evidence is insufficient, the decision is recorded under Section 4.3 and Sections 5 through 17 are marked not applicable for that stopped or deferred digital route. Full responsible-entity and data-accountability-role determination, security ownership, provider review, and independent-review appointments are required only before detailed Phase 0B work and any Phase-1 authorisation.

## 3. Mandatory Phase-0 roles and separation

No detailed Phase-0B work or Phase-1 authorisation may proceed until the people or entities below are named, their authority is evidenced, their conflicts are recorded, and they accept their terms in writing. The limited Phase-0A stop or defer decision follows the smaller role rule in Section 2.

| Role | Required responsibility | Must not do alone | Named person or entity | Appointment or authority evidence | Conflict and substitute | Status |
| --- | --- | --- | --- | --- | --- | --- |
| YISA governing authority | Own organisational risk; authorise the responsible decision structure and final transition | Replace qualified safeguarding, legal, data-protection, or technical judgement |  |  |  | Open |
| Safeguarding process owner | Approve the human safeguarding workflow, minimum fields, conflict routes, safe fallback, and safeguarding acceptance evidence | Approve own conflict route or technical-security work |  |  |  | Open |
| Conflict-free safeguarding substitute | Act where the ordinary process owner is unavailable or implicated | Report to, disclose to, or seek approval from an implicated person |  |  |  | Open |
| Responsible entity or entities and applicable data-accountability roles | Establish a fact-based map of the entity or entities and, where applicable, controller, joint-controller, processor, representative, data-protection officer, and other roles; allocate lawfulness, notices, rights, sharing, transfer, retention, breach, and deletion duties | Assume that one entity holds every role, or delegate factual role determination and accountable decisions to developers or a provider |  |  |  | Open |
| Qualified legal and data-protection input | Identify applicable jurisdictions, duties, lawful bases, sensitive-data rules, assessment duties, transfers, rights, preservation, and deletion constraints | Give safeguarding or technical approval outside competence |  |  |  | Open |
| Information-security owner | Own security risk, target controls, secure operation, incident response, continuity, and acceptance evidence | Independently approve controls that they implemented |  |  |  | Open |
| Technical preparation team | Translate approved requirements into diagrams and options; after a later written decision, build the smallest synthetic-data prototype | Decide purpose, lawfulness, case handling, retention, residual-risk acceptance, or approve own work | Fouad and Fareed | Current bounded project assignment; formal Phase-0 terms and any Phase-1 authority remain pending | No case or production access | Preparation only |
| Independent privacy and security reviewer | Challenge necessity, data flows, access, threats, controls, tests, deletion, recovery, and residual risks | Build, administer, or self-approve the reviewed version |  |  |  | Open |
| Phase-0 decision owner | Record the exact final outcome after required domain approvals | Issue a conditional pass or waive an unresolved blocking matter |  |  |  | Open |

If the available team cannot maintain safe separation, the outcome must be **do not proceed with a digital system** and Namaa must use an approved controlled alternative.

## 4. Workbook A — necessity and alternatives decision

Digitalisation is optional. The comparison must use the same approved safeguarding process and expected workload for every option.

### 4.1 Proposed use case

| Question | Required entry |
| --- | --- |
| Exact problem that cannot be adequately controlled by the present manual process |  |
| Users and estimated number of authorised users |  |
| Expected reports and record volume for the defined period |  |
| Locations, jurisdictions, connectivity, languages, accessibility, and device constraints |  |
| Urgent functions that must remain available during outage |  |
| Information that must not be digitised |  |
| Minimum service period and exit date or review trigger |  |
| Responsible evidence owner |  |

### 4.2 Options comparison

Assess at least the three options below. A claim must link to evidence; convenience alone is not a safety benefit.

| Criterion | A: controlled paper/manual register | B: minimal protected digital register | C: managed specialist service | Evidence, limitation, or open risk |
| --- | --- | --- | --- | --- |
| Child-safety benefit and foreseeable harm |  |  |  |  |
| Safe urgent reporting during power, network, or provider outage |  |  |  |  |
| Conflict-aware routing and independent bypass |  |  |  |  |
| Data minimisation and avoidance of unnecessary copies |  |  |  |  |
| Confidentiality and risk of local, remote, or cross-border access |  |  |  |  |
| Integrity, traceability, correction, and evidence preservation |  |  |  |  |
| Availability, backup, recovery, and secure fallback |  |  |  |  |
| Legal, controller, processor, transfer, and rights requirements |  |  |  |  |
| Competent staffing, training, support, and role separation |  |  |  |  |
| Secure closure, export, deletion, and provider exit |  |  |  |  |
| Cost and operational sustainability for the full life cycle |  |  |  |  |
| Residual risk and people authorised to accept it |  |  |  |  |

### 4.3 Necessity outcome

Select one outcome only after the comparison is complete:

- [ ] A digital option is necessary and demonstrably safer for the defined use case; continue Phase 0.
- [ ] A controlled non-digital option is sufficient and safer; stop digital preparation.
- [ ] The evidence is insufficient; Phase 0 remains incomplete and no executable prototype may start.

| Decision field | Entry |
| --- | --- |
| Selected option and reasons |  |
| Options rejected and reasons |  |
| Evidence references |  |
| Uncertainty and reassessment trigger |  |
| Safeguarding process-owner review |  |
| Controller and qualified legal/data-protection review |  |
| Independent reviewer challenge |  |

If the outcome is a controlled non-digital option or insufficient evidence, the Namaa decision owner, conflict-free safeguarding reviewer, and technical contributor record the reasons, conflicts, boundaries, and review trigger. The controller, provider, security owner, and full independent reviewer fields are not prerequisites for that stop or defer outcome unless the facts themselves trigger their input. If a digital option is selected, every Phase-0B role and later workbook requirement applies.

## 5. Workbook B — approved human workflow and system boundary

The system may support an approved human process; it must not determine credibility, guilt, risk level, referral, legal duty, protective action, or case closure. Complete the workflow below against the final reporting procedure.

| Stage | Human owner | Permitted system support | Decision or action that remains human | Required safe fallback | Evidence or open point |
| --- | --- | --- | --- | --- | --- |
| Immediate danger or urgent medical need | Approved local emergency and safeguarding roles | Show verified route without exposing case details | Immediate protective and emergency action | Verified offline route |  |
| Initial report | Reporter | Protected minimum-data form; non-identifying receipt | Whether and how to report; immediate safety action | Approved paper or direct protected route |  |
| Secure receipt | Designated receiving role | Time-stamped receipt and controlled reference | Safe acknowledgement and first protective contact | Logged manual receipt |  |
| Conflict check and routing | Conflict-free authorised role | Apply approved static routing rules; withhold from implicated accounts | Conflict determination and any exceptional route | Independent bypass |  |
| Qualified safeguarding assessment | Safeguarding process owner or qualified delegate | Structured recording of facts, risks considered, actions, and reasons | Assessment, judgement, advice, and protective decision | Protected manual case file |  |
| External referral or notification | Authorised safeguarding role | Record verified recipient, minimum disclosure, time, and confirmation | Whether, what, when, and under which authority information is shared | Verified offline referral annex |  |
| Support and follow-up | Authorised case role | Restricted task, review, and contact log | Child-centred support and communication decisions | Protected manual log |  |
| Closure and learning | Authorised closure role | Record reasons, status, retention trigger, and de-identified control learning | Closure authority and residual-risk decision | Protected manual closure record |  |
| Data or security event | Security/data role plus safeguarding role where harm is possible | Alert, evidence preservation, access suspension, and incident log | Breach, notification, child-safety, and recovery decisions | Approved incident contacts and offline plan |  |

Attach or reference the final process diagram, numbered procedure version, exception flow, outage flow, and conflict-bypass flow. A process drawing containing a real name, case, contact, service, or identifying scenario must not be stored in GitHub.

## 6. Workbook C — data-field inventory and minimisation

Every field, derived value, attachment, notification, log item, backup copy, and export must be listed. A blank or optional field still requires a purpose and control decision. Free text and attachments are disabled unless necessity is separately demonstrated.

### 6.1 Classification labels

| Class | Definition | Examples | GitHub status |
| --- | --- | --- | --- |
| P — public | Approved non-sensitive policy or blank template | Public procedures and this uncompleted workbook | Permitted after review |
| I — internal | Non-public operational material that does not identify a case or child | Training plan, non-sensitive responsibility matrix | Private controlled storage; publish only by decision |
| R — restricted | Security, provider, legal, contact, access, or architecture detail that could weaken protection | Account lists, exact routes, vulnerabilities, detailed configurations | Prohibited |
| S — safeguarding case, highly restricted | Any actual or linkable concern, child, reporter, witness, subject, service use, decision, or case metadata | Report, identity map, case notes, timestamps, attachment, access trail | Prohibited |

Classification depends on context and linkage. A case reference, time, location, quotation, small-group aggregate, or combination of apparently indirect fields may identify a child and therefore require class S handling.

### 6.2 Field inventory template

| Field ID and name | Workflow stage and purpose | Source | Class | Mandatory or optional | Exact authorised roles | Notice or lawful-basis decision | Retention trigger and deletion rule | Included? Decision and evidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Temporary non-identifying report reference | Receipt and routing without a name in title or alert | System or receiving role | S | Mandatory if digital option proceeds | Receiving and authorised case roles | Open | Open | Provisional |
| Date and time received | Demonstrate timely receipt and action | System | S | Mandatory | Receiving and authorised case roles; audit access separately | Open | Open | Provisional |
| Reporter identity and safe contact | Safe clarification and follow-up where available | Reporter | S | Conditional; anonymous route may apply | Minimum conflict-free case roles | Open | Open | Provisional |
| Minimum child reference or identifier | Protection and safe follow-up | Reporter or safeguarding role | S | Conditional and minimum necessary | Minimum conflict-free case roles | Open | Open | Provisional |
| Factual account in the person's own words | Record the concern without investigation or credibility scoring | Reporter | S | Mandatory where a report is recorded | Minimum conflict-free case roles | Open | Open | Provisional; structured limits required |
| Immediate danger and action taken | Protect without avoidable delay | Reporter or safeguarding role | S | Mandatory where known | Minimum conflict-free case roles | Open | Open | Provisional |
| Conflict indicator and approved route used | Prevent implicated-person access | Reporter or receiving role | S | Mandatory | Conflict-free routing role only until routed | Open | Open | Provisional |
| Decisions, reasons, referrals, and follow-up | Accountability for qualified response | Authorised safeguarding role | S | Conditional by stage | Assigned conflict-free case roles | Open | Open | Provisional |
| Access and change event | Detect and investigate unauthorised activity | System | R or S where linkable | Mandatory | Restricted audit/security reviewers; case content excluded where feasible | Open | Open | Provisional |
| Attachment | Not included by default | Reporter or safeguarding role | S | Disabled | None until separately approved | Open | Open | Excluded by default |
| De-identified trend field | Organisational control learning only after disclosure-risk review | Approved derivation | R or S until disclosure-safe | Optional | Authorised assurance role | Open | Open | Excluded until rules approved |

Add one row for every data element before approval. Record the reason for exclusion as well as inclusion. Names must not appear in report titles, URLs, filenames, notifications, dashboards, or routine logs.

## 7. Workbook D — data-flow and copy register

The completed data-flow must cover collection through verified deletion, including manual fallback, local devices, support access, provider systems, logs, backups, exports, referrals, and closure.

| Flow ID | Data and class | From role/system and jurisdiction | To role/system and jurisdiction | Purpose and authority | Channel and protection | Copies, logs, backup, or sub-processors | Retention/deletion | Owner and evidence | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DF-01 | Initial report |  |  | Protected reporting |  |  |  |  | Open |
| DF-02 | Receipt and routing metadata |  |  | Safe acknowledgement and conflict routing |  |  |  |  | Open |
| DF-03 | Case record |  |  | Qualified safeguarding assessment and response |  |  |  |  | Open |
| DF-04 | Minimum external referral disclosure |  |  | Applicable protective, legal, or support route |  |  |  |  | Open |
| DF-05 | Audit and security events |  |  | Accountability and security monitoring |  |  |  |  | Open |
| DF-06 | Backup and restoration copy |  |  | Resilience and verified recovery |  |  |  |  | Open |
| DF-07 | Provider support or emergency administration |  |  | Strictly necessary support only |  |  |  |  | Open |
| DF-08 | Secure export and provider or role exit |  |  | Continuity, transfer, and verified deletion |  |  |  |  | Open |
| DF-09 | Destruction evidence |  |  | Demonstrate deletion without retaining case content |  |  |  |  | Open |

Unmapped data movement is prohibited. Ordinary email, personal messaging, personal cloud storage, shared drives without approved access controls, removable media, screenshots, uncontrolled printing, AI tools, analytics trackers, and source repositories must not receive live data.

## 8. Workbook E — access and conflict matrix

Access is individual, time-bound, purpose-bound, least-privilege, and revocable. General project seniority does not establish a need to know.

Use: **N** = none, **S** = submit only, **A** = assigned case only, **R** = restricted security/audit metadata only, **E** = approved emergency break-glass only, **T** = de-identified trend assurance only. Do not introduce broader access without a versioned decision.

| Role | Submit | View case identity/content | Record assessment/action | Route or reassign | Export/share | Audit/security metadata | Aggregate assurance | Proposed access and reason |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Reporter | S | Own safe receipt only | N | N | N | N | N |  |
| Local safeguarding focal point | S | A | A within terms | Approved route only | Approved minimum referral only | Own actions only | N |  |
| Local alternate | S | A when assigned or bypass invoked | A within terms | Approved route only | Approved minimum referral only | Own actions only | N |  |
| Safeguarding Lead | S | A; no access where implicated | A within competence | Approved route only | Approved minimum referral only | Case-relevant audit only | T |  |
| Conflict-free substitute or independent route | S | A when conflict route invoked | A within competence and terms | Approved bypass | Approved minimum referral only | Case-relevant audit only | T |  |
| Naser or management assurance role | S | N by general status | N | N | N | N | T |  |
| YISA governing authority | S | N by general status | N | N | N | N | T and blocking assurance only |  |
| System administrator | N | N; E only under pre-approved procedure where technically unavoidable | N | N | N | R | N |  |
| Security monitor or reviewer | N | N by default | N | N | N | R with content minimised | N |  |
| Fouad and Fareed as developers | N | N | N | N | N | Synthetic environment only | N |  |
| Provider support | N | N; E only where contractually controlled and necessary | N | N | N | Minimum support metadata | N |  |

The final design must define account approval, identity verification, multi-factor authentication, start and expiry date, periodic review, rapid suspension, role change, leaver removal, break-glass approval, dual review, logged use, post-event review, and recertification. Shared accounts are prohibited.

### 8.1 Mandatory conflict routing rules

- A person who is named, implicated, materially conflicted, or responsible for shared work under concern receives no alert, record, routing, decision, review, or closure access for that concern.
- A conflict declaration must be possible before opening case content. The approved alternate or independent route must receive the report without needing permission from the implicated person.
- The system must support both ordinary absence and a concern involving the focal point, alternate, Safeguarding Lead, project leadership, several designated roles, or their shared work.
- No person may approve their own access, access exception, privileged action, record correction, export, deletion, or incident closure.
- Access rules must be tested with synthetic scenarios for each conflict route. A failed bypass is a blocking finding.

| Conflict scenario | Excluded accounts or roles | Authorised route | Safe acknowledgement route | Test ID and result | Approval evidence |
| --- | --- | --- | --- | --- | --- |
| Local focal point implicated |  |  |  |  |  |
| Local alternate implicated |  |  |  |  |  |
| Both local roles or shared work implicated |  |  |  |  |  |
| Safeguarding Lead implicated |  |  |  |  |  |
| Namaa leadership or several roles implicated |  |  |  |  |  |
| System administrator or developer implicated |  |  |  |  |  |

## 9. Workbook F — provider and hosting due diligence

Complete this section for every hosted, managed, support, messaging, identity, backup, monitoring, or sub-processing service. Marketing statements are not evidence.

| Question | Provider answer and evidence | Reviewer finding | Blocking issue? | Owner and resolution |
| --- | --- | --- | --- | --- |
| Legal entity, service, contract, service level, support route, and accountable contact |  |  |  |  |
| Hosting, backup, support, administration, and sub-processor jurisdictions |  |  |  |  |
| Controller/processor roles, processing terms, confidentiality, instructions, and audit rights |  |  |  |  |
| Cross-border access or transfer mechanism and qualified legal review where applicable |  |  |  |  |
| Data categories accepted, prohibited data, default collection, telemetry, and analytics |  |  |  |  |
| Encryption in transit and at rest; key ownership, access, rotation, and recovery |  |  |  |  |
| Individual identity, multi-factor authentication, roles, privileged access, and account lifecycle |  |  |  |  |
| Audit events, retention, tamper resistance, monitoring, export, and time accuracy |  |  |  |  |
| Secure development, vulnerability handling, testing, patching, and disclosure route |  |  |  |  |
| Backup isolation, restoration evidence, recovery objectives, and outage communication |  |  |  |  |
| Security and personal-data incident notice content, timing, cooperation, and evidence preservation |  |  |  |  |
| Availability under local connectivity constraints and safe offline fallback |  |  |  |  |
| Sub-processor notice, objection, replacement, and equivalent-control obligations |  |  |  |  |
| Data export, portability, role or provider transition, account closure, and verified deletion |  |  |  |  |
| Financial sustainability, support competence, sanctions/export constraints, and termination risk |  |  |  |  |
| Independent assurance and its exact scope, date, limitations, and applicability to the proposed service |  |  |  |  |

Provider approval does not approve the Namaa workflow or the use of real data. Provider personnel receive no case access unless a specific necessity, contract, access method, log, supervision, and legal decision have been approved.

## 10. Workbook G — safeguarding, privacy, and security risk register

Risk ratings and acceptance thresholds must be defined before scoring. A low numerical label does not override a credible child-safety, legal, confidentiality, integrity, availability, retaliation, or conflict-bypass risk.

| Risk ID | Asset, child-safety outcome, or process | Threat or harmful event | Vulnerability or cause | People affected and consequence | Existing control evidence | Likelihood | Impact | Further treatment and owner | Verification | Residual risk and authorised acceptance | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R-01 | Confidential report and child safety | Implicated person receives report or alert | Incorrect or incomplete conflict routing | Retaliation, intimidation, evidence loss, or further harm | None |  |  |  |  |  | Open |
| R-02 | Case confidentiality | Unauthorised internal or external access | Excess privilege, shared accounts, weak authentication, support access | Identification, stigma, retaliation, or loss of trust | None |  |  |  |  |  | Open |
| R-03 | Safe response | Urgent report is delayed or lost | Power, network, provider, device, or notification failure | Continuing danger or missed protective action | None |  |  |  |  |  | Open |
| R-04 | Record integrity | Record is silently changed, deleted, or wrongly attributed | Weak logging, privileged abuse, poor correction design | Unsafe decision, unfair process, or inability to reconstruct action | None |  |  |  |  |  | Open |
| R-05 | Data minimisation | Unnecessary free text, attachment, copy, or identifier is collected | Broad forms, defaults, screenshots, exports, or alerts | Wider exposure and difficult deletion | None |  |  |  |  |  | Open |
| R-06 | Legal and ethical handling | Processing, sharing, transfer, or retention lacks authority | Unclear controller, jurisdiction, lawful basis, duty, or notice | Rights violation, unsafe disclosure, or unlawful processing | None |  |  |  |  |  | Open |
| R-07 | Availability and recovery | Live and backup records are unavailable, corrupted, or unrecoverable | Untested backup, shared failure, ransomware, provider exit | Lost protection history or delayed response | None |  |  |  |  |  | Open |
| R-08 | Technical separation | Real data enters development, support, analytics, GitHub, or AI tooling | Copying, telemetry, debugging, integration, or training practice | Uncontrolled onward processing and disclosure | Prohibited by policy |  |  |  |  |  | Open |
| R-09 | Referral safety | Obsolete or unverified external route is presented as available | Poor local verification and review | Unsafe or failed referral and false reassurance | None |  |  |  |  |  | Open |
| R-10 | De-identification and reporting | Child or case is re-identified from trend output | Small cells, rare events, timestamps, location, or linkage | Identification and stigma | Output disabled |  |  |  |  |  | Open |

Add design-specific threats, including device loss, coercion, shoulder surfing, hostile household access, insider misuse, credential theft, malicious files, unsafe correction, emergency access abuse, supplier compromise, misconfiguration, excessive logging, backup persistence, denial of service, insecure disposal, and unplanned project closure.

## 11. Workbook H — target control requirements and later acceptance evidence

The control set follows the life-cycle logic of NIST CSF 2.0 — Govern, Identify, Protect, Detect, Respond, and Recover — while preserving child-safeguarding and privacy requirements. NIST describes outcomes, not a product certification or a complete control implementation. During Phase 0B, this section fixes the requirements, owners, planned evidence, and test method. Actual account, configuration, alert, backup, restoration, deletion, penetration, permissions, and end-to-end test results can exist only after an implementation has been built; they belong to Phase 2 and the later production-readiness decision and are not prerequisites for authorising the Phase-1 synthetic prototype.

| Control ID | Mandatory requirement before any real-data use | Required later evidence and test plan | Owner | Phase-0 requirement status |
| --- | --- | --- | --- | --- |
| GV-01 | Exact responsible entity or entities and the fact-based applicable controller, joint-controller, processor, representative and other data-accountability roles, purposes, users, jurisdictions, duties, risk tolerance, decision rights, and review triggers are approved. | Authority records, legal/data role map and review, exact scope, and decision log |  | Open |
| GV-02 | Safeguarding, controller, security, technical, provider, reviewer, administrator, support, and case-user responsibilities and conflicts are separated. | Appointment terms, access map, conflicts, substitutes, and tested bypass |  | Open |
| GV-03 | Provider, processor, sub-processor, support, transfer, breach, audit, exit, and deletion obligations are contractually controlled. | Reviewed contracts and due-diligence findings |  | Open |
| ID-01 | Every system, service, device, account type, data field, flow, copy, dependency, and owner is inventoried. | Approved inventories and data-flow diagrams |  | Open |
| ID-02 | Safeguarding, privacy, legal, security, availability, supplier, and closure risks are assessed and maintained. | Versioned risk assessment and treatment evidence |  | Open |
| PR-01 | Data collection is minimised; free text, attachments, exports, notifications, analytics, and identifiers are restricted by default. | Field-by-field tests, configuration evidence, and form review |  | Open |
| PR-02 | Every user has an individually approved account with least privilege, multi-factor authentication for privileged and case access, expiry, review, and rapid removal. | Account workflow, permissions tests, review and removal test |  | Open |
| PR-03 | Live and backup data are encrypted in transit and at rest; keys, credentials, tokens, and recovery material are protected and rotated. | Architecture, configuration review, key and secret procedures, test evidence |  | Open |
| PR-04 | Production, development, test, support, analytics, and training environments are segregated; non-production uses synthetic data only. | Environment and data-source checks; leakage test |  | Open |
| PR-05 | Approved devices, sessions, downloads, printing, screenshots where controllable, clipboard, offline copies, and timeout rules limit local exposure. | Device/session standard and practical tests |  | Open |
| PR-06 | Corrections preserve the original entry, author, time, reason, and review; records cannot be silently overwritten. | Correction and tamper tests |  | Open |
| PR-07 | If children, caregivers, or community members may submit digitally, the route is age-, language-, literacy-, disability-, device-, cost-, and privacy-accessible; it remains safe under coercive or hostile-household conditions and has a usable non-digital alternative. | Authorised consultation and usability-test plan in Phase 0; completed user test only after the applicable participation gate and before live use |  | Open |
| DE-01 | Access, failed access, privileged actions, configuration change, export, correction, deletion, and security events are time-stamped and tamper-resistant without placing unnecessary case content in logs. | Log inventory, permissions, alert and tamper tests |  | Open |
| DE-02 | Authorised people review meaningful alerts and unusual access within defined times; monitoring failure is detectable. | Alert scenarios, duty schedule, response records, and failure test |  | Open |
| RS-01 | Security, privacy, safeguarding, provider, and legal response routes are connected; child harm triggers the safeguarding route without exposing details unnecessarily. | Joint response plan and tabletop test |  | Open |
| RS-02 | The response process can contain access, preserve evidence, notify competent roles, communicate safely, document decisions, and meet applicable duties. | Synthetic incident exercise and independent finding closure |  | Open |
| RC-01 | Encrypted backups are isolated, access-controlled, retained and deleted consistently, and restored successfully to the defined recovery objectives. | Backup inventory, restore test, integrity result, and deletion test |  | Open |
| RC-02 | A tested non-digital or alternative route keeps urgent reporting and response possible during system, provider, power, device, or network failure. | End-to-end outage exercise and current offline contacts |  | Open |
| RC-03 | Secure export, transfer of responsibility, project or provider exit, account closure, key withdrawal, data return, deletion, and destruction evidence are possible. | Exit rehearsal and verified deletion evidence |  | Open |

During Phase 0B, every requirement must be traced to its planned design control, competent owner, required objective evidence, and test case. After implementation, the same trace must be completed with the result, finding, correction, and retest before any production decision. A policy statement, provider brochure, screenshot, or successful demonstration alone is not acceptance evidence.

## 12. Workbook I — retention, legal hold, deletion, and closure

No universal retention period is set in this draft. The responsible entity or entities and the applicable fact-based data-accountability roles, with qualified Syrian and other applicable legal and data-protection input and safeguarding review, must decide each period and trigger within their lawful authority. Records must not be kept indefinitely merely because deletion is difficult, nor deleted where a valid preservation duty or child-protection reason requires retention.

| Record class | Purpose | Start trigger | Review interval | Retention or decision rule | Legal or safeguarding hold | Deletion method including copies/backups | Destruction evidence | Owner and approval |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Initial report and case record |  |  |  |  |  |  |  |  |
| Identity map or contact detail, if separated |  |  |  |  |  |  |  |  |
| Referral and information-sharing record |  |  |  |  |  |  |  |  |
| Access and change audit events |  |  |  |  |  |  |  |  |
| Security or personal-data incident record |  |  |  |  |  |  |  |  |
| Account and authorisation record |  |  |  |  |  |  |  |  |
| Backup copy |  |  |  |  |  |  |  |  |
| De-identified trend output, if later approved |  |  |  |  |  |  |  |  |
| Provider, transfer, exit, and destruction evidence |  |  |  |  |  |  |  |  |

The approved process must cover correction requests, access or other rights where applicable, restriction, disputed accuracy, preservation, child-safety exceptions, provider deletion, backup expiry, device and cache removal, role change, project closure, and proof that deletion does not retain identifying content in the destruction record.

## 13. GitHub, development, and environment restrictions

### 13.1 Permitted in the public repository after review

- public policies, blank templates, and non-sensitive requirements;
- generic process descriptions and non-executable interface sketches using obviously invented scenarios; and
- high-level control expectations that do not reveal operational routes, people, accounts, vulnerabilities, provider configurations, or protective weaknesses.

### 13.2 Prohibited in GitHub, issues, pull requests, commits, releases, CI logs, or repository secrets

- any actual child, reporter, witness, accused person, concern, allegation, case, referral, contact, location, quote, image, recording, document, identifier, timestamp, or linkable metadata;
- real, copied, pseudonymised, de-identified, anonymisation-attempted, or historical case data;
- live form submissions, database contents, exports, screenshots, logs, backups, error traces, support tickets, or test fixtures derived from real records;
- account or access lists, credentials, API keys, tokens, recovery codes, certificates, encryption keys, secrets, or privileged contact routes;
- detailed threat information, unremediated vulnerabilities, provider configurations, architecture-security detail, exact local referral contacts, or incident-response access paths; and
- completed risk, access, legal, provider, or Phase-0 workbooks where their contents are classified R or S.

Repository deletion or history rewriting is not a reliable incident remedy. Any suspected exposure must trigger the approved security, data, and safeguarding response routes immediately; evidence must be preserved without further dissemination.

### 13.3 Data permitted by phase

| Phase | Permitted data | Prohibited data |
| --- | --- | --- |
| Phase 0 — requirements and paper design | Public sources and invented examples only | Executable prototype and every form of real or real-derived case data |
| Phase 1 — only after the Section 16 outcome expressly authorises Phase 1 | Synthetic people, cases, contacts, services, identifiers, attachments, credentials, and events, visibly labelled synthetic | Real, copied, pseudonymised, de-identified, anonymisation-attempted, or historical case data; production data or credentials |
| Phase 2 — independent verification | Synthetic data only | Live or real-derived data used to demonstrate readiness |
| Phase 3 — separate production and Namaa gate decisions | Only the exact approved live-data scope, after every production prerequisite is independently verified and the applicable NQ-G0.5 or NQ-G3 gate is passed for the exact child contact or data activity | Any unapproved field, user, flow, provider, location, integration, export, reuse, child contact, or data intake |

Synthetic data must be created independently of actual cases and must not reproduce a recognisable real event by changing names. No executable prototype may be created before Phase 0 is formally completed and the exact requirements version is approved.

## 14. Phase-0 verification plan

Each verifier must be competent for the stated domain and free from responsibility for building or approving the work they verify.

| Verification ID | Requirement or artifact | Method | Expected result | Verifier and independence | Evidence location and class | Finding, severity, owner, due date | Retest result |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V-01 | Necessity and alternatives | Challenge review against the same use case | Selected option is evidenced and safer; or digital work stops |  |  |  |  |
| V-02 | Safeguarding workflow and boundary | Walkthrough and synthetic tabletop | Human decisions, urgent fallback, and safe transfer are clear |  |  |  |  |
| V-03 | Conflict routes | Synthetic tests for every Section 8.1 scenario | Implicated people receive no case, alert, or approval role; bypass succeeds |  |  |  |  |
| V-04 | Data inventory and minimisation | Field, screen, alert, log, export, and copy review | Every item has a purpose and authority; excluded items cannot leak |  |  |  |  |
| V-05 | Data flow and jurisdiction | End-to-end flow trace | No unmapped recipient, copy, support access, transfer, or retention |  |  |  |  |
| V-06 | Access matrix | Separation-of-duty and least-privilege review | No role has general, self-approved, or unnecessary access |  |  |  |  |
| V-07 | Provider and hosting | Evidence and contract review | Every blocking provider, transfer, exit, and support issue is closed |  |  |  |  |
| V-08 | Threat and risk assessment | Independent threat/privacy/safeguarding review | Credible harms are treated and residual risk has an authorised owner |  |  |  |  |
| V-09 | Retention, deletion, and closure | Rule and end-to-end lifecycle review | Every copy has an approved review, hold, deletion, and exit rule |  |  |  |  |
| V-10 | GitHub and environment boundary | Repository, workflow, and team-practice review | No prohibited data path or premature executable work exists |  |  |  |  |
| V-11 | Child, caregiver, or community-facing digital intake, if proposed | Adult/proxy accessibility and coercion-risk review in Phase 0; authorised intended-user consultation and usability test before live use | Route and non-digital alternative are understandable, affordable, accessible, private, safe, and usable in the actual context |  |  |  |  |

Finding levels and the people authorised to assign them must be defined before verification. At minimum, any unresolved issue that could expose a child or reporter, defeat a conflict route, permit unlawful or uncontrolled processing, prevent urgent action, allow unauthorised access or silent alteration, defeat recovery or deletion, or undermine independent verification is blocking.

## 15. Phase-0 completion evidence index

| Evidence ID | Exact document, version, and scope | Owner | Reviewer | Classification and protected location | Date | Final status |
| --- | --- | --- | --- | --- | --- | --- |
| E-01 | Adopted safeguarding policy and reporting procedure |  |  |  |  | Open |
| E-02 | Formal role, authority, conflict, substitute, and competence records |  |  |  |  | Open |
| E-03 | Necessity and alternatives decision |  |  |  |  | Open |
| E-04 | Approved workflow, exception, bypass, and outage diagrams |  |  |  |  | Open |
| E-05 | Data-field inventory and minimisation decision |  |  |  |  | Open |
| E-06 | Data-flow, copy, jurisdiction, and transfer register |  |  |  |  | Open |
| E-07 | Access, account-lifecycle, privileged-action, and conflict matrix |  |  |  |  | Open |
| E-08 | Provider, contract, hosting, support, and exit review |  |  |  |  | Open |
| E-09 | Safeguarding, privacy, legal, security, and continuity risk assessment |  |  |  |  | Open |
| E-10 | Retention, legal-hold, deletion, backup-expiry, and closure schedule |  |  |  |  | Open |
| E-11 | Phase-0 verification findings, corrections, and retests |  |  |  |  | Open |
| E-12 | Exact final requirements baseline and change-control method |  |  |  |  | Open |
| E-13 | Conditional legal and data-protection applicability record: factual controller, joint-controller, processor, representative and other role map; GDPR Article 30 record duty; DPIA required or not required with reasons and, if required, completed DPIA; Article 36 prior consultation where required; DPO or representative duty; and cross-border transfer assessment — each only where applicable |  |  |  |  | Open |

Do not insert restricted evidence itself into this public index. Record only a safe reference and protected storage location.

## 16. Exact Phase-0 decision record

This Section 16 decision is required only after Phase 0A selects a digital option for detailed Phase 0B work. It applies only to the exact requirements version, use case, process, roles, provider option, jurisdictions, data flow, risk record, and evidence index named below. Select one outcome only. A blank, qualified, conditional, verbal, expired, **Phase 0 not complete**, or **digital option stopped** decision does not authorise Phase 1. A stop or defer decision may already have been recorded under Section 4.3 without completing the later workbooks.

| Decision field | Required entry |
| --- | --- |
| Requirements package version and immutable reference |  |
| Safeguarding policy and procedure versions |  |
| Exact use case, locations, jurisdictions, users, and expected scale |  |
| Selected option and Phase-0 necessity decision |  |
| Responsible entity or entities, fact-based data-accountability role map, and authority evidence |  |
| Named safeguarding, data, security, technical, reviewer, and decision roles |  |
| Provider/hosting option, if relevant |  |
| Data inventory, flow, access, retention, threat/risk, and verification versions |  |
| Blocking findings remaining | Must be **none** for authorisation |
| Residual risks, owners, acceptance authority, and review triggers |  |
| Synthetic-data generation and environment restrictions |  |
| Permitted Phase-1 work, responsible people, start/end, supervision, and deliverables |  |
| Prohibited work and stop conditions |  |

### 16.1 Required domain decisions

| Domain | Decision required | Name, authority, date, exact version, and signed record |
| --- | --- | --- |
| Safeguarding | Workflow, conflict bypass, data minimum, fallback, test cases, and child-safety risks approved |  |
| Responsible entity and applicable data-accountability roles | Fact-based controller, joint-controller, processor, representative and other applicable roles determined; purpose, lawfulness, notices, rights, sharing, providers, transfers, retention, deletion, and breach route approved |  |
| Information security | Target controls, threats, environment, provider, support, recovery, exit, and evidence requirements approved |  |
| Independent review | Phase-0 artifacts challenged; all blocking findings independently verified closed |  |
| Governing/decision authority | Exact Phase-0 outcome and bounded next phase authorised or refused |  |

### 16.2 Select exactly one final outcome

- [ ] **Phase 1 authorised for the exact version above.** Fouad and Fareed may build only the bounded segregated prototype described in this record, using synthetic data only. This is not production, child contact, a pilot, legal compliance, or authority to use real information.
- [ ] **Phase 0 not complete.** No executable prototype may start; named owners must close and independently verify the recorded matters before a new decision.
- [ ] **Digital option stopped.** Use the separately approved controlled alternative; no executable prototype or real-data system will proceed.

Any change to purpose, workflow, role, provider, hosting, jurisdiction, data field, integration, access, retention, conflict route, environment, control, or risk assumption invalidates the decision to the extent defined by change control and requires impact review before work continues.

## 17. Phase-1 handover boundary

If and only if Section 16 authorises Phase 1, the handover to Fouad and Fareed must include:

- the exact approved requirements baseline and traceability identifiers;
- a bounded statement of work, named supervisor, prohibited functions, milestones, evidence, and stop conditions;
- a segregated development/test environment with no production connection, account, secret, provider data, or live integration;
- a documented synthetic-data specification demonstrating that no real case informed the data;
- secure development, peer review, dependency, secret, change, vulnerability, issue, and evidence practices proportionate to the design;
- test cases for access, conflict bypass, correction, audit, outage, recovery, deletion, and security response;
- an issue route that itself cannot receive real case information; and
- the independent Phase-2 review plan.

Phase 1 ends with evidence and an independently reviewable synthetic prototype. It does not end with permission to connect a child, real reporter, local service, real contact route, live case, production user, or production provider.

## 18. Standards basis and status boundary

This workbook operationalises requirements drawn from:

- the [Keeping Children Safe International Child Safeguarding Standards, 2024](Keeping%20Children%20Safe/KCS-ICS-Standards-EN-2024.pdf), including organisational accountability, safe implementation, reporting and response, and monitoring and review;
- the [KCS facilitator's guide, 2024](Keeping%20Children%20Safe/KCS-Developing-CS-policy-and-procedures-EN-2024.pdf), including contextual risk assessment, reporting routes, response planning, and implementation evidence;
- the official [UNICEF Policy on Safeguarding](https://www.unicef.org/documents/safeguarding-policy), which describes safeguarding as a proactive, risk-based responsibility embedded in programme and operational processes;
- the official [UNICEF Policy on Personal Data Protection](https://www.unicef.org/documents/policy-personal-data-protection), which describes risk-based protection across the personal-data life cycle;
- the official [NIST Cybersecurity Framework 2.0](https://www.nist.gov/publications/nist-cybersecurity-framework-csf-20), whose Govern, Identify, Protect, Detect, Respond, and Recover outcomes provide the security life-cycle structure used here; and
- the official [General Data Protection Regulation](https://eur-lex.europa.eu/eli/reg/2016/679/oj) where it applies, including principles, data protection by design and by default, security, breach, impact-assessment, processor, rights, sensitive-data, criminal-offence-data, and transfer requirements as applicable to the final facts.

These references guide the design but do not establish KCS, UNICEF, NIST, GDPR, legal, privacy, security, or safeguarding conformity. The applicability of law, lawful basis, controller/processor status, special-category or criminal-offence treatment, impact-assessment duty, reporting duties, transfer mechanism, and retention period requires qualified review of the final entity, programme, location, provider, users, and data flow.

## 19. Change history

| Version | Date | Change | Status |
| --- | --- | --- | --- |
| 0.1 | 19 August 2026 | Created the controlled Phase-0 workbook covering mandatory roles and separation; necessity and alternatives; human workflow; field, data-flow, access, and conflict templates; provider due diligence; threat and risk register; minimum controls; retention and deletion; GitHub and phase boundaries; independent verification; evidence index; exact decision record; and synthetic-only Phase-1 handover. | Draft requirements only; no role, controller, provider, system, prototype, live data, access, legal position, test, Phase-0 completion, Phase-1 authority, production decision, or child-contact authority exists |
