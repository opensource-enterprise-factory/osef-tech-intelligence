# WP01 — Dossier de traçabilité et recette / Traceability and acceptance

> Draft v0.1.0, 2027-01-02, [issue #498](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/498). Documentation proposal only; independent human review and separate adoption outstanding. / Proposition documentaire, revue humaine indépendante et adoption distincte non réalisées.

## 1. Scope and traceability / Périmètre et traçabilité

| Requirement / Exigence | Artifact / Livrable | Acceptance / Critère |
|---|---|---|
| Strategic mandate FR/EN | [FR](CHARTER.fr.md), [EN](CHARTER.en.md), art. 1–4, 9, 14–15 | 15 paired articles, 2027–2030, clear non-effects |
| 30 branches and RACI | [Branch register](BRANCH-GOVERNANCE.md), §§1–4 | 30 IDs, 6 families, 30 unfilled steward slots, horizon continuity, one A per RACI row |
| NAWA roles | Charters art. 5, 7; [role cards](BRANCH-GOVERNANCE.md) | Consent, compatible availability, handover, independent review, no appointments |
| Decision process | [Playbook](DECISION-PLAYBOOK.md), §§1–3,5 | Classes, gates, escalation, template, distinction merge/adoption, unresolved institutional thresholds |
| Contribution | Charters art. 12; playbook §§2,6 | Issue deduplication, PR-only, reviews, explicit authorization, re-read |
| Confidentiality | Charters art. 13; playbook §4 | Public-only link/diff, restricted evidence stays restricted, no sensitive report in public issues |
| Governance / OGEF | Charters art. 6; branch register §5 | Six proposed OGEF functions, separation of mandates, Q vs G gates, no duplicate norms |
| University | Charters art. 10; playbook §7 | Skills handoff, anonymized feedback, no student record, curricula/admission authority remains with University |
| Reuse / no duplication | Index and [WP register](../WORK-PACKAGES.md) | Existing #498 retained, new docs only, no repositories or SKU |

## 2. Verified documentary sources / Sources documentaires relues

Checked via GitHub on 2027-01-02. The OGEF documents are draft, not adopted; the source of institutional authority is not presumed. Links point to public documents, not private systems. The source blobs are recorded for traceability, not as an attestation.

| Source | Public link | Blob SHA read |
|---|---|---|
| GOSTL baseline | [README](../README.md) (baseline before WP01) | 9cee65ac206be5746b95824118848e217e979221 |
| GOSTL profile & gates | [template](../templates/technology-profile.md) | 80d358bebd70c1aa769d5a69faa2ae250b27f70c |
| GOSTL matrix and register | [PR #510](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/pull/510) (merged documentation) | matrix dd7a3c2fb78a3ba9e16f43fab89f8c01f2d90482; WP b27686d36f9a645c97e4225c9b55b571e47a201a |
| OGEF overview | [README](https://github.com/opensource-enterprise-factory/osef-governance/blob/main/README.md) | 8c82755e6f3002719089d02b4003ba3b85904797 |
| OGEF founding charter FR | [FR](https://github.com/opensource-enterprise-factory/osef-governance/blob/main/01-institutional-governance/FOUNDING_CHARTER.fr.md) | fe77bcd425af714ce9c707fc3d1d747854e28a6d |
| OGEF founding charter EN | [EN](https://github.com/opensource-enterprise-factory/osef-governance/blob/main/01-institutional-governance/FOUNDING_CHARTER.en.md) | 1b9bc2b2b428038b10f0894b886277c59c5ab24e |
| OGEF institution | [Institutional governance](https://github.com/opensource-enterprise-factory/osef-governance/tree/main/01-institutional-governance) | see README source |
| OGEF community | [NAWA](https://github.com/opensource-enterprise-factory/osef-governance/blob/main/02-community-nawa/README.md) | 8e56c28cb600062729acbfe12ca85fb765035a61 |
| OGEF engineering | [Governance](https://github.com/opensource-enterprise-factory/osef-governance/blob/main/03-engineering-governance/README.md) | 3fadc011901de8eef1ea130e6e18b7ea6f5e2768 |
| OGEF intellectual property | [IP and upstream](https://github.com/opensource-enterprise-factory/osef-governance/blob/main/07-intellectual-property/README.md) | 135c3952f4c225e5a5a05a2b6e4de6ae65a69742 |
| OGEF ethics & conduct | [Risk and compliance](https://github.com/opensource-enterprise-factory/osef-governance/blob/main/06-ethics-risk-compliance/README.md) | 230eed6dc2d1ee1fdb4c1d9ae6e949ec5309530b |

University interface is proposed based on GOSTL's declared training purpose and OGEF founding charter art. 5, 7–9; no internal source, restricted link, private detail or confirmed assent used. Its agreement and operational interface are open decisions. / Interface University proposée d'après la finalité de formation GOSTL et les art. 5, 7–9 de la charte OGEF; aucun contenu interne ni assentiment présumé. Son accord et son interface effective restent à définir.

## 3. Review protocol / Protocole de recette

Perform the following desk checks on the PR and record actual results in the PR before any merge. Do not claim independent human approval from author-side checks.

| Test | Expected outcome / Résultat attendu |
|---|---|
| T01 | FR/EN article numbers 1–15, aligned topics and equivalent limits; independent bilingual reader checks semantic parity. |
| T02 | 30 unique branch IDs, 6 families of 5, 15/9/6 horizons matching README; no rename of canonical branch. |
| T03 | 30 unique functional BS slots, all unfilled; every RACI row exactly one A, plus independence rule and escalation. |
| T04 | Six qualification gates and six OGEF maturity stages explicitly distinct; D/P/U separate. |
| T05 | Required local links resolve on PR head, public external documents re-read, no restricted URLs or evidence. |
| T06 | PR only changes WP01 documents/index; issue #498 still open until accepted, no duplicate, no access/appointment/operation changes. |
| T07 | Independent reviewer considers the four scenarios below and records corrections; human merge authorization separate. |
| T08 | After any future authorized merge, re-read main versions and recheck links, IDs and decision status. Pending merge today. |

### Tabletop scenarios — expected behavior, NOT performed / Scénarios à jouer, non exécutés
1. A single IoT and smart farm candidate appears in two branches. One canonical profile with justified primary branch and links; family resolution, no duplication, WP02 review if taxonomy changes.
2. A license is unknown or version changes after a Lab proposal. Stop Q2/Q3, document regression, request RR/TR review; no production or sale.
3. A contributor inadvertently links a restricted artifact in a proposed public PR. Stop sharing, contain/escalate through authorized restricted means, redact final text and assess historical exposure; no guarantee of erasure; no sensitive public comment.
4. University asks to recognize a Lab as a credential or a regulated sector asks for a production pilot. Provide synthetic reproducible evidence, defer to University or competent OGEF/project authority; no certification, operation or commercial commitment.

## 4. Open decisions / Décisions ouvertes

| Topic / Sujet | Dependency / Dépendance | Status |
|---|---|---|
| Institutional competent authority, quorum, voting, delegation, recusal and appeal | OGEF-004 #4, OGEF-010 #10 | Unresolved, not operative |
| NAWA role allocation, onboarding/offboarding, recognition | OGEF-005 #5 | No appointments |
| Evidence and industrialization maturity, release authorization | OGEF-006 #6 | No automatic equivalence or deployment |
| Commercial and financial governance | OGEF-007 #7, OGEF-008 #8 | No offers, contracts or commitments |
| IP, upstream licensing and approved disclosure/incident channel | OGEF-009 #9, OGEF-003 #3, OGEF-010 #10 | Separate review required |
| University interface and feedback mechanism | GOSTL-WP08 #505 and University review | Proposal only |
| Taxonomy, evidence and indicators | WP02 #499, WP06 #503, WP12 #509 | Not completed by WP01 |
| Adoption and rollout | OGEF-011/012; competent authority | No adoption, effective date or policy propagation |

## 5. NAWA effort / Charge indicative

Existing #498 allocation: 8 h (not recorded time or scheduled work). Proposed split: mandate/source alignment 1.5 h; bilingual drafting 2 h; branch register/RACI and role cards 1.5 h; decision/confidentiality/University interfaces 1.5 h; independent review and corrections 1.5 h. No assignment, no declaration of worked hours.

## 6. Acceptance status / État de l'acceptation

Author-side documentary draft prepared for submission. Actual branch/PR verification and remaining checks are reported in the PR. Independent human review, formal institutional alignment and adoption are explicitly pending; issue #498 must not be closed on mere submission. / Projet documentaire prêt à soumettre; contrôles GitHub et écarts consignés dans la PR; revue humaine, alignement institutionnel formel et adoption en attente. Ne pas clôturer #498 sur simple soumission.
