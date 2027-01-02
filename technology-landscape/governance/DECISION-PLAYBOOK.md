# Processus de décision, contribution et confidentialité / Decision, contribution and confidentiality playbook

> GOSTL-WP01 #498 | v0.1.0 | 2027-01-02 | PROPOSITION / DRAFT — non adopté / not adopted. No authorizations or appointments.

[FR](CHARTER.fr.md) · [EN](CHARTER.en.md) · [RACI](BRANCH-GOVERNANCE.md) · [Review](REVIEW.md)

## 1. Decision classes / Classes de décision

| Class | Scope / Périmètre | Evidence / Preuves | Required review / Revue requise | Authority and route / Autorité et circuit |
|---|---|---|---|---|
| C0 | Editorial, translation, broken public link / rédaction, traduction, lien public | Diff, source, parity if relevant / diff, source, parité | Independent peer / pair indépendant | Authorized existing maintainer, human merge consent / mainteneur habilité, accord humain |
| C1 | Profile, WATCH, branch association, Q0–Q3 / fiche, rattachement, Q0–Q3 | Version, license, primary sources, test where applicable / version, licence, sources, test si applicable | TR + RR for license/risk; BS validates completeness / TR + RR si risque/licence; BS complétude | Documentary recommendation under approved mandate or defer / recommandation sous mandat ou report |
| C2 | Taxonomy changes, Q4–Q5 recommendation, cross-family architecture or contested scope / taxonomie, Q4–Q5, architecture transverse | RFC/ADR, alternatives, trade-offs, independent Q4 checks, impact on IDs/skills/projects / RFC/ADR, alternatives, impacts, revues | TR + BR + RR; consult affected BS/FL, UL when skills change / indépendants, consulter branches/familles | CO submits to TSC/PMC per OGEF-004/006; no industrialization without separate authority / CO transmet; pas d'industrialisation implicite |
| C3 | Strategy, governance, budget, appointment, access, production, commercial or educational approval / stratégie, gouvernance, budget, nomination, accès, production, vente, pédagogie | Separate decision dossier and authority proof / dossier et preuve d'autorité distincts | Relevant independent domain, risk and institutional reviews / revues adaptées | OGEF and relevant authorized owner; University for educational decisions; no implicit authorization in GOSTL / OGEF et autorité habilitée, University pour pédagogie |
| C4 | Security/confidentiality incident, ethics or conflict case / incident sécurité/confidentialité, éthique, conflit | Restricted record only / registre réservé | Authorized independent security/ethics review / revue habilitée | ERC or designated security owner when confirmed; never public issue / ERC ou propriétaire sécurité confirmé; jamais issue publique |

Classification follows the highest relevant risk; a spelling fix which reveals a private URL is C4, not C0. / Retenir le risque maximal; une correction révélant une URL privée relève de C4.
No C0–C2 documentary step overrides C3/C4 authority, laws, access, project ownership or an applicable control. / Aucune étape documentaire C0–C2 ne supplante les pouvoirs C3/C4 ni les contrôles applicables.

## 2. Decision workflow / Circuit de décision

| Step | FR | EN |
|---|---|---|
| 01 | Rechercher l'ID et les titres dans issues, PR et registre; réutiliser si présent; définir besoin, classe, périmètre et dépendances. | Search ID and titles in issues, PRs and register; reuse existing item; define need, class, scope and dependencies. |
| 02 | Collecter sources primaires datées, versions, hypothèses, risques; classer la confidentialité avant tout dépôt; éviter données réelles. | Collect dated primary sources, versions, assumptions and risks; classify before any upload; avoid real data. |
| 03 | Produire options y compris statu quo, impacts/coûts, recommandation et critères d'acceptation; ouvrir branche/PR reliée à l'issue. | Produce options including status quo, impacts/costs, recommendation and acceptance criteria; open issue-linked branch/PR. |
| 04 | Revue indépendante des pièces et de la parité FR/EN; recueillir avis de branches concernées; déclarer intérêts, récuser; ne pas publier détails personnels. | Independent evidence and FR/EN parity review; consult affected branches; disclose interests, recuse; do not publish personal details. |
| 05 | Chercher consensus; si absence d'accord, preuves manquantes, rôle non pourvu, compétence/autorité/quorum incertains : différer et escalader FL → CO → destinataire OGEF pertinent. | Seek consensus; if disagreement, missing evidence, unfilled role or uncertain competence/authority/quorum: defer and escalate FL → CO → appropriate OGEF recipient. |
| 06 | Documenter avis motivé et réserves, état proposé/retourné/différé/refusé/autorisé/remplacé. Autorité vérifiée avant toute décision effective; pas de vote ou silence valant accord sans règle adoptée. | Record rationale and reservations, proposed/returned/deferred/rejected/authorized/superseded state. Verify authority before any effective decision; neither vote nor silence equals consent without an adopted rule. |
| 07 | Vérifier bascule de base/main, SHA de tête, contrôles et revues; obtenir l'accord explicite de fusion documentaire sur périmètre exact; ne pas contourner la protection. | Check base/main drift, head SHA, checks and reviews; obtain explicit documentary merge consent for exact scope; do not bypass protection. |
| 08 | Après fusion : relire fichiers main, liens, registre et critères; corriger via nouvelle PR si écart; enregistrer décision expurgée, date de revue et suivi. | After merge: reread main files, links, register and criteria; fix drift via new PR; log redacted decision, review date and follow-up. |
| 09 | Adoption/nomination/déploiement/vente/formation = acte distinct, jamais déduit de la fusion. | Adoption/appointment/deployment/sales/education = separate act, never implied by merge. |

Target NAWA review windows (not SLA or commitment): acknowledge within next agreed work window; allow at least 7 calendar days for C2 consultation unless all necessary independent reviews are already complete; replan at 14 days if blocked, with no automatic approval. C4 containment/escalation without delay according to authorized procedures, not public discussion. / Fenêtres indicatives, non SLA : accusé au prochain créneau convenu; consultation C2 recommandée d'au moins 7 jours calendaires sauf revues indépendantes déjà complètes; replanifier à 14 jours si blocage, sans approbation automatique. C4 confinement et escalade sans attendre, selon procédure habilitée.

Quorum, voters, voting thresholds, terms, delegation and appeals are unresolved OGEF-004/010 matters. A possible future rule for discussion is majority of eligible, non-recused participants plus all mandatory independent risk reviews, with structural changes reserved to the competent authority; it is not operative and sets no actual quorum. Without formal rule or mandate, defer. / Quorum, électorat, seuils, mandats, recours restent OGEF-004/010. Piste à discuter : majorité des personnes habilitées non récusées et toutes revues de risque obligatoires, décisions structurantes réservées à l'autorité compétente; aucune règle effective, ni quorum fixé. En l'absence de règle et mandat, différer.

## 3. Qualification gate checklist / Grille des gates

| Gate | Evidence / Preuve minimale | Stop / Blocage | Review / Revue |
|---|---|---|---|
| Q0 Candidate | ID, problem, initial primary source / ID, besoin, source | Duplicate or unknown origin / doublon ou provenance inconnue | BS |
| Q1 Documented | Profile, upstream/version/edition, alternatives, date / fiche, upstream/version/édition, alternatives | Unsupported claims or incomplete identity / identité incomplète, affirmation non sourcée | TR + BS |
| Q2 License verified | LICENSE/source by component, SPDX where available, distribution/data/model terms, SBOM scope / licence par composant, SPDX si disponible, droits et périmètre SBOM | Unknown or incompatible rights for intended use / droits inconnus ou incompatibles | RR + TR |
| Q3 Repeatable Lab | Executed test with inputs, versions, instructions, results, tests, limitations and independently repeatable evidence / test exécuté reproductible, entrées, versions, résultats, limites | Only Lab proposal, real data unauthorized, no reproducible proof / proposition seule, donnée non autorisée, preuve absente | TR independent, BS |
| Q4 Business/security review | Need, cost assumptions, operational fit, security, privacy, sector expertise and risk mitigation / besoin, hypothèses coûts, exploitation, sécurité, confidentialité, expertise sectorielle | Critical gap, unsupported compliance or reviewer unavailable / lacune critique, conformité non démontrée, réviseur indisponible | TR + BR + RR independent |
| Q5 Industrialization decision | Q0–Q4 evidence, options, scope, risks, OGEF project maturity handoff and authorized decision reference if available / preuves Q0–Q4, options, périmètre, risques, articulation maturité OGEF et décision autorisée si existante | Unclear authority or unresolved risk; mark RECOMMENDATION ONLY, do not claim decision / autorité incertaine, risque non résolu; recommandation seule | CO synthesis; competent authority separate / synthèse CO; autorité distincte |

Status progression is scope/version-specific. Q5 pending authorization is never a promoted operational status. Reject, suspend or regress with reason, new review date and retained non-sensitive history. / Progression spécifique à la version et au périmètre; Q5 en attente n'est pas un statut opérationnel. Refuser, suspendre ou régresser avec motif, prochaine revue et historique non sensible.

## 4. Confidentiality and secure contribution / Confidentialité et contribution sûre

| Classification | Examples / Exemples | Handling / Traitement |
|---|---|---|
| PUBLIC validated | Official public upstream docs, synthetic tested evidence, approved sanitized findings / docs publiques, preuve synthétique testée, conclusion expurgée validée | Verify visibility and rights before linking; publish only minimum needed / vérifier visibilité et droits avant lien, minimiser |
| RESTRICTED INTERNAL | Nonpublic repository artifacts, internal planning and evidence, internal validation / éléments non publics, coordination et preuves | Retain in authorized original environment, least privilege; neutral public status only, no path, name, SHA or URL / conserver en espace autorisé, mention neutre sans chemin, nom, SHA, URL |
| SENSITIVE | Credentials, personal/client/learner data, regulated evidence, incident logs, conduct cases, vulnerabilities under embargo / secrets, données personnelles/client/apprenant, dossiers régulés et incidents | No public issue, PR, attachment, commit or log; authorized secure channel, minimize and restrict access; retention/deletion only under approved policy and applicable requirements / jamais public, canal sécurisé habilité, minimisation et conservation selon règles approuvées |

Before each upload: verify repository visibility and source license; inspect filename, diff, metadata, screenshots, attachments, logs, history and links; use synthetic data; scan for secrets and personal/contractual identifiers; identify any disclosure of internal names or topology; independent review; stop if uncertain. / Avant publication : vérifier visibilité et droits source; inspecter noms, diff, métadonnées, captures, pièces, logs, historique, liens; synthétique par défaut, rechercher secrets et identifiants; vérifier divulgation de noms internes ou topologie; revue indépendante; bloquer si doute.

Exposure response: stop sharing, do not reproduce restricted details, notify authorized security/owner through verified restricted means, preserve minimal restricted evidence, assess scope and rotation/revocation, request authorized remediation of affected history and cached references; verify final public tree separately; history erasure cannot be assumed. / En cas de fuite : stopper partage, ne rien répéter, notifier sécurité/propriétaire habilité par canal restreint vérifié, conserver preuve minimale réservée, évaluer périmètre et rotation/révocation, demander remédiation autorisée historique/caches; vérifier arbre public final séparément; aucun effacement garanti. Do not invent a reporting channel; if no verified channel, pause and seek the authorized owner confidentially. / Ne pas inventer un canal : différer et rechercher le propriétaire habilité confidentiellement.

Sector escalation: finance/monetics, health, critical infrastructure, robotics/OT, identity, forensics, security, telecom and other regulated applications require competent domain review and appropriate authorized isolated scope; no real operations, testing against third parties, clinical/financial claims or use of protected data based solely on GOSTL. / Secteurs réglementés ou critiques : revue compétente et périmètre isolé autorisé; aucune opération réelle, aucun test tiers ni affirmation clinique/financière ou usage de données protégées sur la seule base de GOSTL.

## 5. Copyable decision record / Modèle de décision à copier

Use existing issue and PR IDs, no new register system; store only sanitized record in a public PR/decision log. / Réutiliser issue et PR existantes, aucun nouveau système; conserver uniquement version expurgée dans PR/registre public.

~~~markdown
Decision ID / ID: GOSTL-DEC-YYYY-NNN (check uniqueness / vérifier unicité)
Issue / PR:
Branch IDs / Family:
Classification (C0–C4):
Version and scope / Périmètre:
Problem / Besoin:
Options (incl. status quo) / Alternatives:
Primary public sources and verification dates / Sources publiques et dates:
Evidence, limitations, risks / Preuves, limites, risques:
Restricted evidence? yes/no; no details / Preuve réservée? oui/non; aucun détail:
Independent review roles and outcomes / Rôles et résultats expurgés:
Conflict/recusal? status only / Conflit/récusation? statut seul:
Recommendation and rationale / Recommandation et motifs:
State: PROPOSED | RETURNED | DEFERRED | REJECTED | AUTHORIZED | SUPERSEDED
Competent authority verified? yes/no; document public authorization if permitted / Autorité vérifiée?
Merge authorization distinct? / Autorisation fusion distincte?
Expected effect and non-effects / Effets et non-effets:
Next review date and follow-up / Prochaine revue et suivi:
Supersedes / Remplace:
~~~

No sensitive evidence or personal conflict details in this template. / Aucune preuve sensible ni détail personnel dans ce modèle.

## 6. Contribution checklist / Checklist PR

- [ ] Existing issue and duplicate search; precise scope / Issue existante, déduplication, périmètre.
- [ ] Branch (no main write); source, date, edition/version, license, testing and limitations / Branche, source, date, édition/version, licence, tests et limites.
- [ ] FR/EN parity, IDs and relative links; update canonical profile rather than duplicate / Parité, IDs et liens; fiche canonique.
- [ ] Public-only minimum disclosure; inspect history/diff/attachments, no private URLs, secrets or personal data / Minimise, preuves publiques seules.
- [ ] Independent peer and scope-specific TR/BR/RR review; conflicts addressed / Pair indépendant et revues adaptées.
- [ ] Required existing checks and branch protection satisfied; verify exact SHA and explicit permission / Contrôles, SHA et autorisation explicite.
- [ ] No auto-merge; no nomination, production, commercial or educational launch / Sans fusion auto, nomination ni lancement.
- [ ] Reread after authorized merge, update review date, preserve audit trail and defer unresolved gaps / Relecture et date de revue, écarts tracés.

No check is deemed complete by the mere existence of this template. / Aucun contrôle réputé complété par l'existence de ce modèle.

## 7. University handoff / Fiche de transmission University

~~~markdown
GOSTL branch and profile ID:
Skill / Compétence:
Prerequisites / Prérequis:
Observable outcome / Résultat observable:
Synthetic exercise / Exercice synthétique:
Criteria and rubric proposal / Critères et barème proposés:
Reproducible public proof, version/license / Preuve publique reproductible:
Limitations and safety constraints / Limites:
Status: proposed for educational review, not certification or launch
~~~

University retains pedagogical decision rights; feedback is anonymized/aggregated and authorized only. Never publish learner records or refer to restricted artifacts. / University conserve les droits de décision pédagogique; retour agrégé/anonymisé et autorisé. Aucune donnée apprenant ou référence réservée.

## 8. Review cadence / Cadence

Proposed monthly family backlog check (duplicates, blocking reviews, capacity), quarterly portfolio review and event-driven regression (major release, license change, evidence expiry, critical risk); WP12 defines measurement and owners under mandate. / Revue mensuelle indicative de famille (doublons, blocages, capacité), trimestrielle du portefeuille et régression sur événement (version majeure, licence, preuve périmée, risque critique); WP12 définit mesures et responsables sous mandat.
