# Gouvernance des 30 branches / 30-branch governance

> WP01 #498 — v0.1.0 — 2027-01-02 — PROPOSITION / DRAFT, not adopted.
> Toutes les fonctions sont NON POURVUES dans ce modèle; aucune équipe, délégation, nomination ou modification de droits. All roles are UNFILLED in this model; no team, delegation, appointment or permission change.

[FR](CHARTER.fr.md) · [EN](CHARTER.en.md) · [Playbook](DECISION-PLAYBOOK.md) · [Taxonomy](../README.md) · [Coverage matrix](../PORTFOLIO-MATRIX.md)

## 1. Modèle fédéré / Federated model

- Niveau stratégique / Strategic level: CO coordinates the portfolio under a future explicit OGEF mandate; no new council. / CO coordonne le portefeuille sous futur mandat explicite OGEF; aucune instance supplémentaire.
- Niveau famille / Family level: one functional FL template per F01–F06, aligning priorities, dependencies and duplicate resolution. / Un modèle de référent FL par famille, alignement des priorités, dépendances et doublons.
- Niveau branche / Branch level: one BS function per ID, accountable for the branch record, source freshness, backlog and reporting; CT prepares evidence; TR, BR and RR review independently. / Une fonction BS par ID, responsable de la fiche de branche, des sources, du backlog et du reporting; CT prépare, TR/BR/RR contrôlent indépendamment.
- Niveau projets / Project level: existing repositories remain authoritative for their artifacts, release and operations; link rather than copy. / Les dépôts existants font foi sur leurs actifs, releases et exploitation; relier plutôt que copier.
- Compatible roles can be shared across branches based on capacity; 30 branches do not imply 30 people or 30 squads. / Les rôles compatibles peuvent être mutualisés selon capacité; trente branches n'impliquent pas trente personnes ou squads.
- Each proposed owner below denotes a functional slot, not a GitHub user, team or established assignment. No role can approve its own work; if no independent reviewer or competent authority is available, defer. / Chaque propriétaire est un emplacement fonctionnel, non une affectation; sans indépendance ou autorité, différer.

| Family / Famille | Scope / Périmètre | Proposed coordination / Coordination proposée |
|---|---|---|
| F01 | Infrastructure / Infrastructure | FL-F01; systems architecture and reliability / architecture et fiabilité |
| F02 | Intelligence & trust / Intelligence et confiance | FL-F02; data, AI, security, identity / données, IA, sécurité, identité |
| F03 | Enterprise & finance / Entreprise et finance | FL-F03; workplace, business processes, regulated finance / processus, finance régulée |
| F04 | Industry / Industrie | FL-F04; physical systems and hardware / systèmes physiques et matériel |
| F05 | Society / Société | FL-F05; public-interest and sector applications / intérêt public et usages sectoriels |
| F06 | Mobility & emerging / Mobilité et émergence | FL-F06; spatial, transport, distributed, creative and science / spatial, transport, distribué, création et science |

## 2. Branch register / Registre des branches

Canonical names and horizons are inherited from the GOSTL baseline, not a new taxonomy. Review focus is proposed, not evidence of staffing or availability. All steward slots BS-01–BS-30 are unfilled. / Noms et horizons hérités du référentiel initial. Contrôles proposés, sans preuve de disponibilité. Tous les emplacements BS-01 à BS-30 sont non pourvus.

| ID | Family | Branch | Horizon | Steward slot | Review focus (FR / EN) | Secondary links candidates |
|---|---|---|---|---|---|---|
| GOSTL-01 | F01 | Systems & Infrastructure | 2027 | BS-01 | Reprise, capacité, automatisation / recovery, capacity, automation | 02,03,05 |
| GOSTL-02 | F01 | Cloud & Cloud Native | 2027 | BS-02 | Isolation, portabilité, résilience / isolation, portability, resilience | 01,03,08 |
| GOSTL-03 | F01 | Platform & DevSecOps | 2027 | BS-03 | Chaîne logicielle, CI/CD, traçabilité / supply chain, CI/CD, traceability | 02,04,08 |
| GOSTL-04 | F01 | Software & Applications | 2028 | BS-04 | API, qualité, maintenance / APIs, quality, maintenance | 03,07,10 |
| GOSTL-05 | F01 | Network & Telecom | 2028 | BS-05 | Interopérabilité, disponibilité, autorisations / interoperability, availability, permissions | 01,02,16 |
| GOSTL-06 | F02 | Artificial Intelligence | 2027 | BS-06 | Droits modèles/données, évaluation, biais / model/data rights, evaluation, bias | 07,08,17 |
| GOSTL-07 | F02 | Enterprise Data | 2027 | BS-07 | Qualité, provenance, accès / quality, provenance, access | 06,10,25 |
| GOSTL-08 | F02 | Cybersecurity | 2027 | BS-08 | Tests autorisés, divulgation responsable / authorized tests, responsible disclosure | 03,09,10 |
| GOSTL-09 | F02 | Digital Investigation | 2027 | BS-09 | Intégrité, chaîne de preuve, périmètre autorisé / integrity, custody, authorized scope | 08,10,15 |
| GOSTL-10 | F02 | Identity & Compliance | 2027 | BS-10 | Identité, minimisation, audit / identity, minimization, audit | 08,14,24 |
| GOSTL-11 | F03 | Digital Workplace | 2027 | BS-11 | Données, collaboration, continuité / data, collaboration, continuity | 02,10,13 |
| GOSTL-12 | F03 | Enterprise Management | 2027 | BS-12 | Processus, intégration, séparation des droits / processes, integration, segregation of duties | 04,07,13 |
| GOSTL-13 | F03 | ITSM & Governance | 2027 | BS-13 | SLA, actifs, incidents, preuve de restauration / SLA, assets, incidents, restore evidence | 01,03,11 |
| GOSTL-14 | F03 | FinTech & Banking | 2027 | BS-14 | Intégrité transactionnelle, conformité et confidentialité / transaction integrity, compliance, privacy | 07,10,15 |
| GOSTL-15 | F03 | Financial Crime & RegTech | 2027 | BS-15 | Faux positifs, audit, données synthétiques / false positives, audit, synthetic data | 06,09,14 |
| GOSTL-16 | F04 | IoT & Edge | 2028 | BS-16 | Télémétrie, accès, déconnexion / telemetry, access, disconnection | 05,08,19 |
| GOSTL-17 | F04 | Robotics & Physical AI | 2029–2030 | BS-17 | Simulation, sûreté physique, validation expert / simulation, physical safety, expert validation | 06,16,19 |
| GOSTL-18 | F04 | Open Hardware & Semiconductor | 2029–2030 | BS-18 | Licence design/fichiers, fabrication, traçabilité / design/file rights, manufacturing, traceability | 17,19,20 |
| GOSTL-19 | F04 | Industrial Manufacturing | 2029–2030 | BS-19 | Isolation OT, sûreté, interopérabilité / OT isolation, safety, interoperability | 16,17,18 |
| GOSTL-20 | F04 | Circular Electronics | 2027 | BS-20 | Diagnostic, effacement, réemploi sûr / diagnostics, sanitization, safe reuse | 01,18,19 |
| GOSTL-21 | F05 | AgriTech & FoodTech | 2028 | BS-21 | Qualité terrain, hypothèses, traçabilité / field quality, assumptions, traceability | 16,23,26 |
| GOSTL-22 | F05 | HealthTech | 2028 | BS-22 | Données fictives, validation clinique/réglementaire / synthetic data, clinical/regulatory review | 07,10,24 |
| GOSTL-23 | F05 | Energy, Water & Climate | 2028 | BS-23 | Calibration, sûreté, limites modèle / calibration, safety, model limitations | 16,19,26 |
| GOSTL-24 | F05 | GovTech & DPI | 2027 | BS-24 | Interopérabilité, droits citoyens, audit / interoperability, citizen rights, audit | 07,10,14 |
| GOSTL-25 | F05 | EdTech & Research | 2028 | BS-25 | Accessibilité, pédagogie, reproductibilité / accessibility, learning, reproducibility | 06,07,30 |
| GOSTL-26 | F06 | GeoTech & SpaceTech | 2028 | BS-26 | Licences géodonnées, précision, restrictions / geodata rights, accuracy, restrictions | 21,23,27 |
| GOSTL-27 | F06 | Mobility & Logistics | 2029–2030 | BS-27 | Simulation, flux, sûreté / simulation, flows, safety | 16,23,26 |
| GOSTL-28 | F06 | Blockchain | 2028 | BS-28 | Menaces, gouvernance, confidentialité, finalité / threats, governance, privacy, finality | 08,10,14 |
| GOSTL-29 | F06 | Media & Gaming | 2029–2030 | BS-29 | Droits actifs, accessibilité, performance / asset rights, accessibility, performance | 04,06,25 |
| GOSTL-30 | F06 | Quantum & Advanced Science | 2029–2030 | BS-30 | Hypothèses, reproductibilité, expertise / assumptions, reproducibility, expertise | 06,07,25 |

Secondary links are hypotheses for WP02, not coverage claims. / Liens secondaires hypothétiques pour WP02, non des preuves de couverture.

## 3. Role cards / Fiches de rôles NAWA

| Code | Function / Fonction | Expected output / Livrable | Independence and limits / Indépendance et limites |
|---|---|---|---|
| CO | Program coordinator / Coordinateur | Portfolio, risks, consolidated roadmap, escalation / portefeuille, risques, feuille de route, escalade | No institutional, contractual or budget authority / aucun pouvoir institutionnel, contractuel, budgétaire |
| FL | Family lead / Référent famille | Cross-branch arbitration proposal, dependency map, family review / proposition d'arbitrage, dépendances, revue | Cross-branch conflicts go to CO; no self-approval / conflits vers CO; pas d'auto-approbation |
| BS | Branch steward / Gardien de branche | Canonical branch record, backlog, evidence and review date / fiche, backlog, preuves et revue | Proposes classification and gate; no unilateral release or merge / propose, sans release ou fusion unilatérale |
| CT | Contributor / Contributeur | WATCH, profile, Lab, translation, test or correction / veille, fiche, Lab, traduction, test, correction | Author cannot be independent reviewer of same change / auteur distinct du réviseur |
| TR | Technical reviewer / Réviseur technique | Reproduction, architecture, quality, technical limits / reproduction, architecture, qualité, limites | Competence in scope, independent review / compétence et indépendance |
| BR | Business/domain reviewer / Réviseur métier | Use case, impact, TCO assumptions and sector constraints / usages, impact, TCO, contraintes | No approval of own offer; escalates regulated domains / pas d'auto-validation d'offre, escalade secteur réglementé |
| RR | Risk/license reviewer / Référent risques/licences | Evidence of license, data, security and confidentiality review / revue licences, données, sécurité, confidentialité | Blocking concerns escalated; no legal opinion implied / blocage remonté, pas d'avis juridique implicite |
| UL | University liaison / Liaison University | Shareable skills and assessment mapping / correspondance compétences et évaluations publiable | No learner data, educational authority or enrollment / aucune donnée apprenant, autorité pédagogique ou inscription |
| MA | Authorized maintainer / Mainteneur habilité | PR merge logistics, SHA/control check and post-merge read / contrôle, fusion et relecture | Only explicit authorization and existing rights; no appointing or permission changes / autorisation et droits préexistants |

Skills needed: relevant domain, source verification, Git/PR, evidence and safe data handling according to role; transparent criteria and demonstrated proof, not titles. / Compétences : domaine, vérification sources, Git/PR, preuves et traitement sûr selon rôle; critères transparents et preuves, pas titres.
Workflow for future assignment: documented need → opt-in and availability → demonstrated criteria → authorization under OGEF-005/004 → handover and minimal rights; withdrawal/transfer without penalty for unavailability. / Besoin → consentement et disponibilité → critères démontrés → autorisation selon OGEF-005/004 → transfert et droits minimaux; retrait sans sanction liée à l'indisponibilité.

## 4. RACI — same for each branch / commun à chaque branche

R = réalise/Responsible, A = garant de l'étape documentaire/Accountable for documentary step, C = consulté/Consulted, I = informé/Informed, — = no routine involvement/sans intervention habituelle. Each row has exactly one A. The A is not an institutional approval, and separate authorized reviewers remain necessary. / Un seul A par ligne, sans pouvoir institutionnel implicite.

| Process / Processus | CO | FL | BS | CT | TR | BR | RR | UL | MA |
|---|---|---|---|---|---|---|---|---|---|
| Portfolio & WP roadmap / Feuille de route | A | R | C | I | C | C | C | C | I |
| Family dependencies / Dépendances famille | C | A | R | I | C | C | C | I | I |
| Branch record and taxonomy proposal / Fiche branche | I | C | A | R | C | C | C | I | I |
| WATCH & profile Q0–Q1 / Veille et fiche | I | C | A | R | C | C | C | I | I |
| License gate Q2 / Licence | I | I | R | R | C | C | A | I | I |
| Lab evidence Q3 / Preuve Lab | I | C | A | R | R | C | C | I | I |
| Technical review Q4 / Revue technique | I | C | C | I | A | C | C | I | I |
| Business review Q4 / Revue métier | I | C | C | I | C | A | C | C | I |
| Risk/confidentiality Q4 / Revue risques | I | C | C | I | C | C | A | I | I |
| Synthesis Q5 recommendation / Synthèse Q5 | A | R | R | I | C | C | C | C | I |
| Skills handoff / Transmission compétences | I | C | R | R | C | C | C | A | I |
| Duplicate resolution / Déduplication | I | A | R | R | C | C | I | I | I |
| Public PR quality & authorized merge / Contrôle et fusion autorisée | C | C | R | R | C | C | C | I | A |
| Post-merge verification / Relecture après fusion | I | I | R | C | R | I | C | I | A |
| Quarterly branch review / Revue trimestrielle | A | R | R | C | C | C | C | C | I |
| Exposure escalation (restricted) / Escalade fuite (restreinte) | C | I | R | R | C | I | A | I | C |

Independent approval is a prerequisite irrespective of RACI; TR cannot review own Lab, and RR/BR cannot sign their own materials. If MA authored a change, another authorized maintainer is needed for independent handling; if unavailable, stop. / Indépendance impérative; en absence de rôles distincts, différer. Q5 A=CO owns recommendation, not approval of industrialization, which stays with competent authority. / CO porte la recommandation, non l'approbation d'industrialisation.

## 5. OGEF handoff / Interface institutionnelle

| Decision / Décision | GOSTL output / Sortie | Proposed OGEF recipient, subject to mandate / Destinataire sous réserve de mandat |
|---|---|---|
| Strategic prioritization or budget / Stratégie-budget | Evidence-based alternatives, capacity, risks / alternatives, capacité, risques | Governing Board via Executive Committee |
| Cross-family execution / Coordination | Dependencies, backlog and constraints / dépendances, backlog, contraintes | Executive Committee |
| Architecture, standards, project maturity / Maturité | Q evidence, risks, recommendation, project owner input / preuves Q, risques, avis projet | TSC / relevant PMC |
| Offer, partner, commercial action / Offre | Need, rights, TCO and capacity hypotheses / besoin, droits, TCO, capacité | BSC, finance authority where needed / autorité financière si nécessaire |
| NAWA & skills / Contribution et compétences | Consent/capacity handled restricted; publishable skill gaps / consentement réservé; lacunes publiables | CNC, University for educational review |
| Risk or conflict / Risque/conflit | Sanitized conclusion or restricted evidence via authorized channel / conclusion expurgée ou preuve restreinte | ERC; independent appeal route to be specified / recours à spécifier |

No recipient is confirmed as established or delegated. / Aucun destinataire n'est confirmé comme institué ou délégataire.
