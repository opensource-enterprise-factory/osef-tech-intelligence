# Catalogue des 30 branches et 150 sous-domaines / Branch and subdomain catalogue

> WP02 #499 · v0.2.0-proposal · 2027-01-02 · NON ADOPTÉ / NOT ADOPTED.
> Les sous-domaines, catégories, cas d'usage et compétences sont des propositions OSEF, non un inventaire universel, une qualification ou une affirmation de couverture. Aucun Lab réalisé ni norme satisfaite n'est déduit. Les libellés FR/EN et catégories sont bilingues; périmètres, cas d'usage et notes de classement sont en français.

[Method](README.md) · [Branch CSV](BRANCHES.csv) · [Subdomain CSV](SUBDOMAINS.csv) · [Public references](SOURCES.md) · [Skill families](SKILL-FAMILIES.md)

## F01 — Infrastructure / Infrastructure

### GOSTL-01 — Systems & Infrastructure / Systèmes et infrastructures

**Périmètre :** Infrastructure physique/virtuelle et exploitation de base; hors orchestration cloud (02) et pipelines (03).

**Frontière :** Compute, stockage, sauvegarde, exploitation de base; 02 si fourniture de services cloud.

Horizon indicatif : 2027. Références : [GOSTL-REF-01-01](SOURCES.md#gostl-ref-01-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-01.01 | Systèmes d'exploitation / Operating systems | Distributions et systèmes serveur / Linux server platforms | Standardiser un parc serveur | INF, SEC | À qualifier WP05 |
| GOSTL-01.02 | Virtualisation et calcul / Virtualization and compute | Hyperviseurs et gestion de VM / Hypervisors and VM management | Consolider des charges hétérogènes | INF, REL | [GOSTL-REF-01-01](SOURCES.md#gostl-ref-01-01) |
| GOSTL-01.03 | Stockage et fichiers / Storage and file systems | Stockage bloc, objet, fichier / Block, object, file storage | Mettre en place un stockage redondant | INF, REL | À qualifier WP05 |
| GOSTL-01.04 | Automatisation système / Systems automation | Configuration, inventaire et provisioning / Configuration, inventory and provisioning | Reproduire une configuration serveur | INF, AUT | [GOSTL-REF-01-01](SOURCES.md#gostl-ref-01-01) |
| GOSTL-01.05 | Sauvegarde et supervision / Backup and monitoring | Collecte métriques, sauvegarde, restauration / Metrics, backup and recovery | Vérifier une restauration et un seuil de capacité | INF, REL | [GOSTL-REF-01-01](SOURCES.md#gostl-ref-01-01) |

### GOSTL-02 — Cloud & Cloud Native / Cloud et cloud native

**Périmètre :** Services de cloud, orchestrateurs et plateformes de conteneurs; hors OS/hyperviseur seul (01) et chaîne CI/CD (03).

**Frontière :** 02 pour service cloud et orchestration; 01 pour ressource de base, 03 pour livraison.

Horizon indicatif : 2027. Références : [GOSTL-REF-02-01](SOURCES.md#gostl-ref-02-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-02.01 | Cloud IaaS et PaaS / IaaS and PaaS cloud | Plans de contrôle cloud et self-service / Cloud control planes and self-service | Fournir un environnement de calcul isolé | CLD, INF | À qualifier WP05 |
| GOSTL-02.02 | Conteneurs et orchestration / Containers and orchestration | Runtime, scheduler et registres / Runtime, scheduler and registries | Déployer une application portable | CLD, AUT | [GOSTL-REF-02-01](SOURCES.md#gostl-ref-02-01) |
| GOSTL-02.03 | Infrastructure as Code / Infrastructure as Code | Provisioning déclaratif et state management / Declarative provisioning and state management | Créer un environnement reproductible | CLD, AUT | À qualifier WP05 |
| GOSTL-02.04 | Réseaux et stockage cloud / Cloud networking and storage | CNI, CSI, service mesh / CNI, CSI, service mesh | Isoler flux et persister les volumes | CLD, NET | À qualifier WP05 |
| GOSTL-02.05 | Cloud multi-sites et résilience / Multi-site cloud and resilience | Distribution, fédération, DR / Distribution, federation, disaster recovery | Simuler la perte d'un site | CLD, REL | À qualifier WP05 |

### GOSTL-03 — Platform & DevSecOps / Plateformes et DevSecOps

**Périmètre :** Fabrication et livraison logicielle, ingénierie de plateforme; hors développement applicatif (04) et SOC général (08).

**Frontière :** 03 pour pipeline et SDLC; 08 pour un contrôle de sécurité autonome.

Horizon indicatif : 2027. Références : [GOSTL-REF-03-01](SOURCES.md#gostl-ref-03-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-03.01 | Gestion de code et collaboration / Source control and collaboration | Git, revue de code, artefacts / Git, code review, artifacts | Gérer des modifications par PR | DEV, AUT | À qualifier WP05 |
| GOSTL-03.02 | CI/CD et GitOps / CI/CD and GitOps | Orchestration pipelines, déploiement déclaratif / Pipeline orchestration and declarative deployment | Livrer une version testée | AUT, REL | [GOSTL-REF-03-01](SOURCES.md#gostl-ref-03-01) |
| GOSTL-03.03 | Ingénierie de plateforme / Platform engineering | Portails développeurs, catalogues, templates / Developer portals, catalogs, templates | Créer un parcours de livraison standard | DEV, CLD | À qualifier WP05 |
| GOSTL-03.04 | Sécurité de la chaîne logicielle / Software supply-chain security | SBOM, signature, provenance, scans / SBOM, signing, provenance, scanning | Vérifier provenance d'un artefact | SEC, AUT | [GOSTL-REF-03-01](SOURCES.md#gostl-ref-03-01) |
| GOSTL-03.05 | Observabilité et SRE / Observability and SRE | Traces, métriques, logs, SLO / Traces, metrics, logs, SLOs | Mesurer disponibilité et latence d'un service | REL, CLD | À qualifier WP05 |

### GOSTL-04 — Software & Applications / Logiciels et applications

**Périmètre :** Développement de logiciels génériques, interfaces, intégration; hors domaine métier principal (12–30).

**Frontière :** 04 pour framework réutilisable; branche métier pour application spécialisée.

Horizon indicatif : 2028. Références : [GOSTL-REF-04-01](SOURCES.md#gostl-ref-04-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-04.01 | Langages et runtimes / Languages and runtimes | Compilateurs, interpréteurs, bibliothèques / Compilers, interpreters, libraries | Construire un service portable | DEV | À qualifier WP05 |
| GOSTL-04.02 | Frameworks web et mobile / Web and mobile frameworks | Frontend, backend, clients mobiles / Frontend, backend, mobile clients | Livrer une interface accessible | DEV, UX | À qualifier WP05 |
| GOSTL-04.03 | API et intégration / APIs and integration | API gateways applicatives, RPC, contrats / Application gateways, RPC, contracts | Exposer un service documenté | DEV, NET | [GOSTL-REF-04-01](SOURCES.md#gostl-ref-04-01) |
| GOSTL-04.04 | Qualité et tests logiciels / Software testing and quality | Tests unitaires, intégration, accessibilité / Unit, integration, accessibility tests | Établir une régression automatisée | DEV, AUT | À qualifier WP05 |
| GOSTL-04.05 | Architecture distribuée / Distributed architecture | Microservices, messaging applicatif, workflows / Microservices, application messaging, workflows | Découpler un traitement asynchrone | DEV, REL | À qualifier WP05 |

### GOSTL-05 — Network & Telecom / Réseaux et télécommunications

**Périmètre :** Connectivité, protocoles, téléphonie et cœur télécom; hors réseau spécifique cloud (02) ou IoT (16).

**Frontière :** 05 pour transport/protocole réseau; 16 pour télémétrie de terrain.

Horizon indicatif : 2028. Références : [GOSTL-REF-05-01](SOURCES.md#gostl-ref-05-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-05.01 | Routage et commutation / Routing and switching | Routeurs logiciels, protocoles IP / Software routers, IP protocols | Simuler un plan de routage redondant | NET, REL | [GOSTL-REF-05-01](SOURCES.md#gostl-ref-05-01) |
| GOSTL-05.02 | SDN et NFV / SDN and NFV | Contrôleurs réseau et fonctions virtualisées / Network controllers and virtualized functions | Déployer un réseau segmenté de test | NET, CLD | À qualifier WP05 |
| GOSTL-05.03 | Télécom mobile / Mobile telecommunications | Cœur réseau mobile et RAN candidat / Mobile core and candidate RAN | Simuler un réseau mobile en environnement autorisé | NET, REG | À qualifier WP05 |
| GOSTL-05.04 | VoIP et communications temps réel / VoIP and real-time communications | SIP, PBX, média temps réel / SIP, PBX, real-time media | Tester une téléphonie interne fictive | NET, REL | [GOSTL-REF-05-01](SOURCES.md#gostl-ref-05-01) |
| GOSTL-05.05 | Gestion et sécurité réseau / Network management and security | Inventaire, DNS, VPN, mesure / Inventory, DNS, VPN, measurement | Cartographier un réseau de Lab | NET, SEC | [GOSTL-REF-05-01](SOURCES.md#gostl-ref-05-01) |

## F02 — Intelligence et confiance / Intelligence & trust

### GOSTL-06 — Artificial Intelligence / Intelligence artificielle

**Périmètre :** Modèles, entraînement, inférence et applications IA; hors plateforme de données seule (07) et robotique physique (17).

**Frontière :** 06 si la capacité principale est l'IA; rattacher secteur comme secondaire ou inversement selon but.

Horizon indicatif : 2027. Références : [GOSTL-REF-06-01](SOURCES.md#gostl-ref-06-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-06.01 | Apprentissage automatique / Machine learning | Frameworks ML, classification, régression / ML frameworks, classification, regression | Comparer deux modèles sur données fictives | AI, DAT | À qualifier WP05 |
| GOSTL-06.02 | IA générative et modèles de langue / Generative AI and language models | LLM, inférence locale, modèles ouverts à qualifier / LLMs, local inference, models to qualify | Prototyper une recherche documentaire | AI, DAT | À qualifier WP05 |
| GOSTL-06.03 | Vision, audio et perception / Vision, audio and perception | Vision par ordinateur, ASR, TTS / Computer vision, ASR, TTS | Évaluer une extraction sur images synthétiques | AI, DAT | À qualifier WP05 |
| GOSTL-06.04 | Agents, RAG et orchestration / Agents, RAG and orchestration | Récupération, vectorisation, agents / Retrieval, embeddings, agents | Répondre à partir d'un corpus public | AI, DEV | À qualifier WP05 |
| GOSTL-06.05 | MLOps et IA responsable / MLOps and responsible AI | Tracking, évaluation, serving, gouvernance / Tracking, evaluation, serving, governance | Tester dérive et reproductibilité | AI, REL, REG | [GOSTL-REF-06-01](SOURCES.md#gostl-ref-06-01) |

### GOSTL-07 — Enterprise Data / Données d'entreprise

**Périmètre :** Cycle de données, intégration, analyse, gouvernance; hors modélisation IA (06) et métier propriétaire (12–30).

**Frontière :** 07 pour infrastructure de données; secteur secondaire selon usage.

Horizon indicatif : 2027. Références : [GOSTL-REF-07-01](SOURCES.md#gostl-ref-07-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-07.01 | Bases de données / Databases | Relationnel, NoSQL, séries temporelles / Relational, NoSQL, time series | Concevoir un stockage transactionnel de test | DAT, INF | À qualifier WP05 |
| GOSTL-07.02 | Ingestion et streaming / Ingestion and streaming | ETL/ELT, CDC, bus événements / ETL/ELT, CDC, event streams | Ingérer des événements synthétiques | DAT, DEV | À qualifier WP05 |
| GOSTL-07.03 | Lakehouse et analytique / Lakehouse and analytics | Formats colonnes, moteurs SQL, traitement distribué / Columnar formats, SQL engines, distributed processing | Comparer traitements analytiques | DAT, CLD | [GOSTL-REF-07-01](SOURCES.md#gostl-ref-07-01) |
| GOSTL-07.04 | Gouvernance et qualité / Data governance and quality | Catalogue, lineage, tests qualité, métadonnées / Catalog, lineage, quality tests, metadata | Tracer un jeu de données public | DAT, REG | À qualifier WP05 |
| GOSTL-07.05 | BI et data products / BI and data products | Visualisation, sémantique, data products / Visualization, semantics, data products | Composer des indicateurs reproductibles | DAT, UX | À qualifier WP05 |

### GOSTL-08 — Cybersecurity / Cybersécurité

**Périmètre :** Protection, détection et réponse technique; hors investigation probatoire (09), IAM centrée identité (10), sécurité pipeline (03).

**Frontière :** 08 pour détection/protection; 09 pour preuve et reconstruction.

Horizon indicatif : 2027. Références : [GOSTL-REF-08-01](SOURCES.md#gostl-ref-08-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-08.01 | Gestion des vulnérabilités / Vulnerability management | Inventaire, scanners, priorisation / Inventory, scanners, prioritization | Identifier correctifs dans un Lab autorisé | SEC, INF | [GOSTL-REF-08-01](SOURCES.md#gostl-ref-08-01) |
| GOSTL-08.02 | SOC et détection / SOC and detection | SIEM, NIDS, EDR candidats, règles / SIEM, NIDS, candidate EDR, rules | Détecter un événement synthétique | SEC, DAT | À qualifier WP05 |
| GOSTL-08.03 | Sécurité applicative / Application security | SAST/DAST, dépendances, secrets / SAST/DAST, dependencies, secrets | Corriger une faille d'application de test | SEC, DEV | [GOSTL-REF-08-01](SOURCES.md#gostl-ref-08-01) |
| GOSTL-08.04 | Cryptographie et gestion de secrets / Cryptography and secrets management | Bibliothèques crypto, coffre, PKI / Crypto libraries, vault, PKI | Planifier rotation d'un secret fictif | SEC, REG | À qualifier WP05 |
| GOSTL-08.05 | Résilience et réponse à incident / Resilience and incident response | Runbooks, automatisation, restauration / Runbooks, automation, recovery | Exercer un scénario d'incident isolé | SEC, REL | [GOSTL-REF-08-01](SOURCES.md#gostl-ref-08-01) |

### GOSTL-09 — Digital Investigation / Investigation numérique

**Périmètre :** Préservation, acquisition autorisée, analyse forensique et rapport; hors détection SOC (08) et surveillance transactionnelle (15).

**Frontière :** 09 pour preuve et chaîne de conservation; 08 pour réponse sécurité.

Horizon indicatif : 2027. Références : [GOSTL-REF-09-01](SOURCES.md#gostl-ref-09-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-09.01 | Acquisition et préservation / Acquisition and preservation | Imagerie, empreintes, inventaire probatoire / Imaging, hashes, evidence inventory | Vérifier l'intégrité d'une image de test | FOR, SEC | [GOSTL-REF-09-01](SOURCES.md#gostl-ref-09-01) |
| GOSTL-09.02 | Forensique disque et fichier / Disk and file forensics | Systèmes de fichiers, métadonnées / File systems, metadata | Reconstituer des modifications fictives | FOR, INF | À qualifier WP05 |
| GOSTL-09.03 | Forensique mémoire et endpoint / Memory and endpoint forensics | Analyse mémoire, artefacts hôtes / Memory analysis, host artifacts | Analyser une capture synthétique | FOR, SEC | À qualifier WP05 |
| GOSTL-09.04 | Forensique réseau et cloud / Network and cloud forensics | Captures, journaux et chronologies / Captures, logs and timelines | Corréler événements d'un Lab isolé | FOR, NET | À qualifier WP05 |
| GOSTL-09.05 | Reporting et conservation / Reporting and preservation | Dossiers, validation, traçabilité / Case management, validation, traceability | Produire un rapport fictif reproductible | FOR, REG | [GOSTL-REF-09-01](SOURCES.md#gostl-ref-09-01) |

### GOSTL-10 — Identity & Compliance / Identité et conformité

**Périmètre :** Gestion des identités et accès, politiques et preuves de conformité transverses; hors identité citoyenne métier (24).

**Frontière :** 10 pour IAM/policy réutilisable; 24 pour service public; 15 pour KYC/AML métier.

Horizon indicatif : 2027. Références : [GOSTL-REF-10-01](SOURCES.md#gostl-ref-10-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-10.01 | IAM et fédération / IAM and federation | IdP, SSO, OIDC, SAML / IdP, SSO, OIDC, SAML | Fédérer deux applications de Lab | SEC, IAM | [GOSTL-REF-10-01](SOURCES.md#gostl-ref-10-01) |
| GOSTL-10.02 | Identités machines et workloads / Machine and workload identity | Identité de service, certificats, attestations / Service identity, certificates, attestations | Authentifier des services de test | IAM, CLD | À qualifier WP05 |
| GOSTL-10.03 | Autorisation et policy as code / Authorization and policy as code | RBAC, ABAC, moteurs politiques / RBAC, ABAC, policy engines | Tester une matrice d'accès | IAM, DEV | À qualifier WP05 |
| GOSTL-10.04 | GRC et audit / GRC and audit | Registres risques, contrôles, preuves / Risk registers, controls, evidence | Tracer un contrôle de conformité fictif | REG, SEC | À qualifier WP05 |
| GOSTL-10.05 | Protection des données et privacy / Data protection and privacy | Minimisation, anonymisation, gestion consentement / Minimization, anonymization, consent management | Vérifier des données synthétiques minimisées | REG, DAT | À qualifier WP05 |

## F03 — Entreprise et finance / Enterprise & finance

### GOSTL-11 — Digital Workplace / Collaboration numérique

**Périmètre :** Collaboration employés, documents, communication interne; hors ERP/CRM (12) et support (13).

**Frontière :** 11 pour productivité collective; 04 pour framework générique.

Horizon indicatif : 2027. Références : [GOSTL-REF-11-01](SOURCES.md#gostl-ref-11-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-11.01 | Gestion documentaire / Document management | Fichiers, versionnement, GED / Files, versioning, document management | Partager un dossier avec historique | WRK, SEC | [GOSTL-REF-11-01](SOURCES.md#gostl-ref-11-01) |
| GOSTL-11.02 | Bureautique collaborative / Collaborative office | Éditeurs collaboratifs et formats documentaires / Collaborative editors and document formats | Coéditer un document de test | WRK, UX | [GOSTL-REF-11-01](SOURCES.md#gostl-ref-11-01) |
| GOSTL-11.03 | Messagerie et agenda / Mail and calendar | Courrier, calendriers, contacts / Mail, calendars, contacts | Synchroniser un agenda fictif | WRK, NET | À qualifier WP05 |
| GOSTL-11.04 | Communication unifiée / Unified communications | Chat, visioconférence, communautés / Chat, videoconferencing, communities | Organiser une réunion de Lab | WRK, NET | À qualifier WP05 |
| GOSTL-11.05 | Connaissances et intranet / Knowledge and intranet | Wikis, portails, recherche documentaire / Wikis, portals, document search | Publier une base de connaissances | WRK, UX | À qualifier WP05 |

### GOSTL-12 — Enterprise Management / Gestion d'entreprise

**Périmètre :** Applications de gestion de processus généraux; hors banque et paiements (14), ITSM (13).

**Frontière :** 12 pour processus de gestion interne non sectoriel; 14 pour services financiers spécialisés.

Horizon indicatif : 2027. Références : [GOSTL-REF-12-01](SOURCES.md#gostl-ref-12-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-12.01 | ERP et comptabilité / ERP and accounting | Comptabilité, achats, stocks / Accounting, purchasing, inventory | Simuler un cycle achat-facture | BIZ, REG | À qualifier WP05 |
| GOSTL-12.02 | CRM et relation client / CRM and customer relationships | Prospection simulée, suivi et service client / Simulated lead and customer tracking | Tester un pipeline commercial fictif | BIZ, UX | À qualifier WP05 |
| GOSTL-12.03 | Ressources humaines / Human resources | RH, temps, compétences, paie à qualifier / HR, time, skills, candidate payroll | Modéliser un processus RH sans données réelles | BIZ, REG | À qualifier WP05 |
| GOSTL-12.04 | Processus et projets / Processes and projects | BPM, gestion de projets, workflow / BPM, project management, workflow | Automatiser un circuit d'approbation fictif | BIZ, DEV | À qualifier WP05 |
| GOSTL-12.05 | Commerce et chaîne d'approvisionnement / Commerce and supply chain | Catalogue, commandes, logistique de gestion / Catalog, orders, business logistics | Tracer une commande de test | BIZ, LOG | [GOSTL-REF-12-01](SOURCES.md#gostl-ref-12-01) |

### GOSTL-13 — ITSM & Governance / ITSM et gouvernance SI

**Périmètre :** Gestion des services TI, actifs, demandes, niveaux de service et pilotage; hors moteur technique de supervision (01/03).

**Frontière :** 13 pour gestion du service; 01/03 pour l'observabilité technique.

Horizon indicatif : 2027. Références : [GOSTL-REF-13-01](SOURCES.md#gostl-ref-13-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-13.01 | Service desk et demandes / Service desk and requests | Tickets, catalogue de service, SLA / Tickets, service catalogs, SLAs | Simuler un cycle de demande | ITSM, WRK | [GOSTL-REF-13-01](SOURCES.md#gostl-ref-13-01) |
| GOSTL-13.02 | Incidents et problèmes / Incidents and problems | Escalades, problèmes, base erreurs / Escalations, problems, error knowledge | Analyser un incident fictif | ITSM, REL | [GOSTL-REF-13-01](SOURCES.md#gostl-ref-13-01) |
| GOSTL-13.03 | Changements et configurations / Change and configuration | CMDB, changement, configuration service / CMDB, change, service configuration | Tracer un changement autorisé | ITSM, INF | [GOSTL-REF-13-01](SOURCES.md#gostl-ref-13-01) |
| GOSTL-13.04 | Actifs et inventaire / Assets and inventory | ITAM, inventaire, cycle de vie / ITAM, inventory, lifecycle | Rapprocher actifs et services fictifs | ITSM, INF | [GOSTL-REF-13-01](SOURCES.md#gostl-ref-13-01) |
| GOSTL-13.05 | Pilotage et niveaux de service / Service governance and levels | KPI, capacité, amélioration continue / KPIs, capacity, continual improvement | Calculer un SLA fictif sur événements | ITSM, BIZ | [GOSTL-REF-13-01](SOURCES.md#gostl-ref-13-01) |

### GOSTL-14 — FinTech & Banking / FinTech et banque

**Périmètre :** Core banking, monétique, paiement, finance digitale; hors détection AML/fraude (15) et ERP (12).

**Frontière :** 14 pour transaction/tenue de compte; 15 pour contrôle financier crime; 28 pour registre distribué générique.

Horizon indicatif : 2027. Références : [GOSTL-REF-14-01](SOURCES.md#gostl-ref-14-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-14.01 | Core banking et ledger / Core banking and ledgers | Comptes, écritures, crédits, ledger / Accounts, postings, credit, ledgers | Tester équilibre d'écritures fictives | FIN, DAT | À qualifier WP05 |
| GOSTL-14.02 | Paiements et interopérabilité / Payments and interoperability | Switch, clearing, règlement, messages / Switch, clearing, settlement, messages | Simuler un paiement interopérable | FIN, NET | [GOSTL-REF-14-01](SOURCES.md#gostl-ref-14-01) |
| GOSTL-14.03 | Monétique et cartes / Card payments and processing | Acquisition, émission, processing candidat / Acquiring, issuing, candidate processing | Simuler une autorisation carte sans donnée réelle | FIN, SEC | À qualifier WP05 |
| GOSTL-14.04 | Canaux digitaux et open banking / Digital channels and open banking | Wallet, API banque, consentement / Wallets, banking APIs, consent | Simuler une consultation via API | FIN, DEV | À qualifier WP05 |
| GOSTL-14.05 | Réconciliation et trésorerie / Reconciliation and treasury | Rapprochement, liquidité, reporting / Reconciliation, liquidity, reporting | Comparer deux journaux de test | FIN, DAT | [GOSTL-REF-14-01](SOURCES.md#gostl-ref-14-01) |

### GOSTL-15 — Financial Crime & RegTech / Criminalité financière et RegTech

**Périmètre :** Fraude, AML/CFT/CPF, KYC, surveillance et traitement des alertes; hors transaction de base (14) et investigation technique (09).

**Frontière :** 15 pour contrôle financier; 10 pour IAM générique; 09 pour analyse probatoire numérique.

Horizon indicatif : 2027. Références : [GOSTL-REF-15-01](SOURCES.md#gostl-ref-15-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-15.01 | Fraude transactionnelle / Transaction fraud | Règles temps réel, scoring, alertes / Real-time rules, scoring, alerts | Tester une règle sur transactions synthétiques | FIN, SEC | À qualifier WP05 |
| GOSTL-15.02 | KYC et diligence / KYC and due diligence | Onboarding, identité, vérification candidate / Onboarding, identity, candidate verification | Simuler vérification documentaire fictive | FIN, REG | [GOSTL-REF-15-01](SOURCES.md#gostl-ref-15-01) |
| GOSTL-15.03 | AML/CFT/CPF et filtrage / AML/CFT/CPF and screening | Surveillance, screening, typologies / Monitoring, screening, typologies | Comparer scénarios sur données fictives | FIN, REG | [GOSTL-REF-15-01](SOURCES.md#gostl-ref-15-01) |
| GOSTL-15.04 | Gestion des alertes et dossiers / Alert and case management | Workflow d'alertes, revue, traçabilité / Alert workflows, review, traceability | Analyser une file d'alertes synthétiques | FIN, FOR | [GOSTL-REF-15-01](SOURCES.md#gostl-ref-15-01) |
| GOSTL-15.05 | Reporting réglementaire et audit / Regulatory reporting and audit | Indicateurs, preuves, export contrôlé / Indicators, evidence, controlled exports | Préparer un rapport fictif, non réglementaire | FIN, REG | [GOSTL-REF-15-01](SOURCES.md#gostl-ref-15-01) |

## F04 — Industrie / Industry

### GOSTL-16 — IoT & Edge / IoT et edge

**Périmètre :** Capteurs, connectivité terrain, traitement local et gestion d'objets; hors réseau transport générique (05) et OT industriel (19).

**Frontière :** 16 pour device/télémétrie; 21/23/19 pour application sectorielle principale.

Horizon indicatif : 2028. Références : [GOSTL-REF-16-01](SOURCES.md#gostl-ref-16-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-16.01 | Capteurs et acquisition / Sensors and acquisition | Drivers, protocoles capteurs, acquisition / Drivers, sensor protocols, acquisition | Lire un capteur simulé | IOT, NET | À qualifier WP05 |
| GOSTL-16.02 | Messagerie et télémétrie / Messaging and telemetry | MQTT, brokers, séries temporelles / MQTT, brokers, time series | Acheminer une mesure fictive | IOT, DAT | [GOSTL-REF-16-01](SOURCES.md#gostl-ref-16-01) |
| GOSTL-16.03 | Edge computing / Edge computing | Runtime local, filtrage, synchronisation / Local runtime, filtering, synchronization | Continuer en mode déconnecté | IOT, CLD | À qualifier WP05 |
| GOSTL-16.04 | Gestion des équipements / Device management | Provisioning, inventaire, mises à jour / Provisioning, inventory, updates | Mettre à jour un équipement simulé | IOT, SEC | À qualifier WP05 |
| GOSTL-16.05 | Jumeaux numériques génériques / Generic digital twins | État, modèles, événements, simulation / State, models, events, simulation | Synchroniser un actif fictif | IOT, SIM | À qualifier WP05 |

### GOSTL-17 — Robotics & Physical AI / Robotique et IA physique

**Périmètre :** Robots, perception/action, planification et simulation; hors CAO/PLC industriel (19), IA sans interaction physique (06).

**Frontière :** 17 pour boucle perception-action; 19 pour système de production industriel.

Horizon indicatif : 2029–2030. Références : [GOSTL-REF-17-01](SOURCES.md#gostl-ref-17-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-17.01 | Middleware robotique / Robotics middleware | Bus robot, composants, messages / Robot buses, components, messages | Échanger des états de robot simulé | ROB, DEV | [GOSTL-REF-17-01](SOURCES.md#gostl-ref-17-01) |
| GOSTL-17.02 | Perception et localisation / Perception and localization | Fusion capteurs, cartographie, vision / Sensor fusion, mapping, vision | Estimer une position virtuelle | ROB, AI | [GOSTL-REF-17-01](SOURCES.md#gostl-ref-17-01) |
| GOSTL-17.03 | Planification et contrôle / Planning and control | Trajectoires, contrôle, cinématique / Trajectories, control, kinematics | Vérifier une trajectoire simulée | ROB, SIM | [GOSTL-REF-17-01](SOURCES.md#gostl-ref-17-01) |
| GOSTL-17.04 | Simulation robotique / Robotics simulation | Environnements physiques virtuels / Virtual physics environments | Comparer scénarios virtuels sûrs | ROB, SIM | [GOSTL-REF-17-01](SOURCES.md#gostl-ref-17-01) |
| GOSTL-17.05 | Intégration et sûreté robotique / Robotics integration and safety | Interfaces, validation, simulation de pannes / Interfaces, validation, fault simulation | Évaluer une limite en simulation | ROB, REG | À qualifier WP05 |

### GOSTL-18 — Open Hardware & Semiconductor / Matériel ouvert et semi-conducteurs

**Périmètre :** Conception électronique, EDA, FPGA/ASIC, fichiers de fabrication; hors reconditionnement (20) et procédés industriels (19).

**Frontière :** 18 pour conception matérielle; 20 pour durée de vie et réemploi.

Horizon indicatif : 2029–2030. Références : [GOSTL-REF-18-01](SOURCES.md#gostl-ref-18-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-18.01 | CAO électronique / Electronic design automation | Schémas, routage PCB, bibliothèques / Schematics, PCB layout, libraries | Préparer un schéma pédagogique | HARD, DEV | À qualifier WP05 |
| GOSTL-18.02 | FPGA et logique numérique / FPGA and digital logic | HDL, synthèse, test logique / HDL, synthesis, logic testing | Simuler un circuit numérique simple | HARD, SIM | À qualifier WP05 |
| GOSTL-18.03 | ASIC et flux silicium / ASIC and silicon flows | Conception, placement-routage, vérification / Design, place-and-route, verification | Exercer un flux de conception virtuel | HARD, SIM | À qualifier WP05 |
| GOSTL-18.04 | Microcontrôleurs et firmware / Microcontrollers and firmware | SDK, boot, embarqué / SDKs, boot, embedded software | Exécuter un firmware de Lab | HARD, IOT | À qualifier WP05 |
| GOSTL-18.05 | Documentation et fabrication ouverte / Open documentation and fabrication | BOM, fichiers design, licences matérielles / BOM, design files, hardware licenses | Documenter les droits d'un prototype | HARD, REG | [GOSTL-REF-18-01](SOURCES.md#gostl-ref-18-01) |

### GOSTL-19 — Industrial Manufacturing / Fabrication industrielle

**Périmètre :** CAO mécanique, automatisation OT et systèmes de production; hors robot générique (17), matériel électronique (18).

**Frontière :** 19 pour fabrication et OT; 16 pour télémétrie générique.

Horizon indicatif : 2029–2030. Références : [GOSTL-REF-19-01](SOURCES.md#gostl-ref-19-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-19.01 | CAO/CAM et ingénierie mécanique / CAD/CAM and mechanical engineering | Modélisation, fabrication numérique / Modeling, digital manufacturing | Construire un modèle de pièce fictive | IND, SIM | À qualifier WP05 |
| GOSTL-19.02 | Automatisation et contrôle / Automation and control | PLC, SCADA, HMI candidats / PLC, SCADA, candidate HMI | Tester une chaîne de contrôle simulée | IND, SEC | [GOSTL-REF-19-01](SOURCES.md#gostl-ref-19-01) |
| GOSTL-19.03 | Interopérabilité industrielle / Industrial interoperability | OPC UA, modèles d'actifs, interfaces / OPC UA, asset models, interfaces | Échanger données machine fictives | IND, IOT | [GOSTL-REF-19-01](SOURCES.md#gostl-ref-19-01) |
| GOSTL-19.04 | MES et maintenance / MES and maintenance | Planification, exécution, maintenance / Planning, execution, maintenance | Simuler un ordre de fabrication | IND, BIZ | À qualifier WP05 |
| GOSTL-19.05 | Simulation et jumeaux industriels / Industrial simulation and twins | Modèles physiques, simulation processus / Physical models, process simulation | Comparer scénarios de production fictifs | IND, SIM | À qualifier WP05 |

### GOSTL-20 — Circular Electronics / Électronique circulaire

**Périmètre :** Diagnostic, réparation, réemploi, fin de vie électronique; hors conception initiale (18) et gestion générale des actifs IT (13).

**Frontière :** 20 pour remise en état et circularité; 13 pour ITAM de service.

Horizon indicatif : 2027. Références : [GOSTL-REF-20-01](SOURCES.md#gostl-ref-20-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-20.01 | Diagnostic matériel / Hardware diagnostics | Tests mémoire, stockage, composants / Memory, storage and component tests | Construire une recette diagnostic | HARD, INF | À qualifier WP05 |
| GOSTL-20.02 | Effacement et reconditionnement / Sanitization and refurbishment | Effacement contrôlé, réinstallation / Controlled sanitization, reinstallation | Tester un effacement de média fictif | HARD, SEC | À qualifier WP05 |
| GOSTL-20.03 | Réparation et pièces / Repair and parts | Documentation réparation, pièces, inventaire / Repair documentation, parts, inventory | Documenter une réparation pédagogique | HARD, CIRC | À qualifier WP05 |
| GOSTL-20.04 | Traçabilité du réemploi / Reuse traceability | Inventaire, historique, contrôle qualité / Inventory, history, quality checks | Tracer un lot reconditionné fictif | CIRC, BIZ | [GOSTL-REF-20-01](SOURCES.md#gostl-ref-20-01) |
| GOSTL-20.05 | Recyclage et impact / Recycling and impact | Suivi flux, indicateurs cycle de vie / Flow tracking, lifecycle metrics | Calculer un indicateur sur hypothèses | CIRC, REG | [GOSTL-REF-20-01](SOURCES.md#gostl-ref-20-01) |

## F05 — Société / Society

### GOSTL-21 — AgriTech & FoodTech / AgriTech et FoodTech

**Périmètre :** Agriculture, irrigation, chaînes alimentaires, aide à décision agricole; hors IoT générique (16) et SIG général (26).

**Frontière :** 21 pour usage agricole/agroalimentaire; 16 pour télémétrie générique.

Horizon indicatif : 2028. Références : [GOSTL-REF-21-01](SOURCES.md#gostl-ref-21-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-21.01 | Gestion agricole / Farm management | Parcelles, travaux, intrants, récoltes / Fields, activities, inputs, harvests | Suivre une exploitation fictive | AGR, BIZ | À qualifier WP05 |
| GOSTL-21.02 | Agriculture de précision / Precision agriculture | Capteurs, télédétection, cartographie / Sensors, remote sensing, mapping | Cartographier une parcelle synthétique | AGR, GEO | [GOSTL-REF-21-01](SOURCES.md#gostl-ref-21-01) |
| GOSTL-21.03 | Irrigation et agronomie numérique / Irrigation and digital agronomy | Modèles eau-sol-culture, aide à décision / Water-soil-crop models, decision support | Comparer scénarios d'irrigation simulés | AGR, SIM | [GOSTL-REF-21-01](SOURCES.md#gostl-ref-21-01) |
| GOSTL-21.04 | Traçabilité alimentaire / Food traceability | Lots, provenance, chaîne du froid / Lots, provenance, cold chain | Tracer un lot fictif de la ferme au marché | AGR, LOG | À qualifier WP05 |
| GOSTL-21.05 | Marchés et réseaux alimentaires / Food markets and networks | Catalogue, circuits courts, information marché / Catalogs, short supply chains, market information | Tester une commande alimentaire fictive | AGR, BIZ | À qualifier WP05 |

### GOSTL-22 — HealthTech / Santé numérique

**Périmètre :** Systèmes information santé, données cliniques, santé publique et télésanté; hors outils génériques données/IA (07/06).

**Frontière :** 22 pour finalité santé; ne pas inférer aptitude clinique ou réglementaire.

Horizon indicatif : 2028. Références : [GOSTL-REF-22-01](SOURCES.md#gostl-ref-22-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-22.01 | Dossier patient et SI hospitalier / Electronic health records and hospital IT | Dossier, parcours, gestion établissement / Records, care pathways, facility management | Simuler un parcours patient fictif | HLT, REG | [GOSTL-REF-22-01](SOURCES.md#gostl-ref-22-01) |
| GOSTL-22.02 | Santé publique et surveillance / Public health and surveillance | Collecte agrégée, indicateurs, reporting / Aggregate collection, indicators, reporting | Construire un tableau fictif agrégé | HLT, DAT | À qualifier WP05 |
| GOSTL-22.03 | Imagerie et interopérabilité / Imaging and interoperability | PACS, échanges, API santé / PACS, exchange, health APIs | Échanger des observations fictives | HLT, DEV | [GOSTL-REF-22-01](SOURCES.md#gostl-ref-22-01) |
| GOSTL-22.04 | Télésanté et accès / Telehealth and access | Communication, rendez-vous, mobilité / Communication, appointments, mobility | Simuler un rendez-vous sans patient réel | HLT, UX | À qualifier WP05 |
| GOSTL-22.05 | Recherche et aide à décision / Research and decision support | Données synthétiques, analyse et règles / Synthetic data, analytics, rules | Évaluer une règle non clinique en Lab | HLT, AI, REG | À qualifier WP05 |

### GOSTL-23 — Energy, Water & Climate / Énergie, eau et climat

**Périmètre :** Réseaux énergétiques, eau, modélisation climatique, données environnementales; hors OT générique (19), SIG générique (26).

**Frontière :** 23 pour système énergie/eau/climat; 19 pour composants OT transverses.

Horizon indicatif : 2028. Références : [GOSTL-REF-23-01](SOURCES.md#gostl-ref-23-01), [GOSTL-REF-23-02](SOURCES.md#gostl-ref-23-02), [GOSTL-REF-23-03](SOURCES.md#gostl-ref-23-03).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-23.01 | Réseaux électriques / Power grids | Modèles réseau, prévision, pilotage candidat / Grid models, forecasting, candidate control | Simuler un réseau électrique fictif | ENV, SIM | [GOSTL-REF-23-01](SOURCES.md#gostl-ref-23-01) |
| GOSTL-23.02 | Énergie renouvelable et bâtiments / Renewable energy and buildings | Modèles énergie, optimisation, efficacité / Energy models, optimization, efficiency | Comparer deux scénarios énergétiques fictifs | ENV, SIM | [GOSTL-REF-23-01](SOURCES.md#gostl-ref-23-01) |
| GOSTL-23.03 | Ressources en eau / Water resources | Hydraulique, réseau, observations hydrologiques / Hydraulics, networks, water observations | Simuler une distribution d'eau fictive | ENV, SIM | [GOSTL-REF-23-02](SOURCES.md#gostl-ref-23-02) |
| GOSTL-23.04 | Climat et données environnementales / Climate and environmental data | Séries climat, modèles, télédétection / Climate series, models, remote sensing | Analyser un jeu de données ouvert | ENV, GEO | [GOSTL-REF-23-03](SOURCES.md#gostl-ref-23-03) |
| GOSTL-23.05 | Mesure et reporting environnemental / Environmental measurement and reporting | Indicateurs, inventaire émissions, traçabilité / Indicators, emissions inventory, traceability | Calculer un scénario avec hypothèses explicites | ENV, REG | À qualifier WP05 |

### GOSTL-24 — GovTech & DPI / GovTech et infrastructures publiques numériques

**Périmètre :** Services publics numériques, DPI, identité citoyenne, échange interinstitutionnel et civic tech; hors IAM générique (10).

**Frontière :** 24 pour service public et DPI; 10 pour infrastructure IAM; 14 pour paiement spécialisé.

Horizon indicatif : 2027. Références : [GOSTL-REF-24-01](SOURCES.md#gostl-ref-24-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-24.01 | Identité publique et registres / Public identity and registries | Registres, identité numérique, authentification / Registries, digital identity, authentication | Simuler un registre avec identités factices | GOV, IAM | [GOSTL-REF-24-01](SOURCES.md#gostl-ref-24-01) |
| GOSTL-24.02 | Interopérabilité administrative / Government interoperability | Échange sécurisé, API publiques, événements / Secure exchange, public APIs, events | Échanger données synthétiques entre services | GOV, DEV | [GOSTL-REF-24-01](SOURCES.md#gostl-ref-24-01) |
| GOSTL-24.03 | Services numériques aux citoyens / Citizen digital services | Portails, formulaires, workflows accessibles / Portals, forms, accessible workflows | Prototyper une démarche fictive | GOV, UX | [GOSTL-REF-24-01](SOURCES.md#gostl-ref-24-01) |
| GOSTL-24.04 | Données ouvertes et transparence / Open data and transparency | Catalogues, publications, API data / Catalogs, publishing, data APIs | Publier un jeu fictif avec métadonnées | GOV, DAT | [GOSTL-REF-24-01](SOURCES.md#gostl-ref-24-01) |
| GOSTL-24.05 | Participation et infrastructures publiques / Participation and public infrastructure | Participation civique, briques DPI, consentement / Civic participation, DPI building blocks, consent | Tester une consultation fictive | GOV, REG | [GOSTL-REF-24-01](SOURCES.md#gostl-ref-24-01) |

### GOSTL-25 — EdTech & Research / EdTech et recherche

**Périmètre :** Enseignement numérique, formation, recherche reproductible et diffusion; hors IA/données génériques (06/07).

**Frontière :** 25 pour pédagogie ou processus recherche; 30 pour calcul scientifique spécialisé.

Horizon indicatif : 2028. Références : [GOSTL-REF-25-01](SOURCES.md#gostl-ref-25-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-25.01 | Plateformes d'apprentissage / Learning platforms | LMS, MOOC, contenus numériques / LMS, MOOCs, digital content | Créer un parcours pédagogique de test | EDU, UX | [GOSTL-REF-25-01](SOURCES.md#gostl-ref-25-01) |
| GOSTL-25.02 | Interopérabilité pédagogique / Learning interoperability | Intégration outils, contenus, évaluations / Tool, content, assessment integration | Relier outil pédagogique et LMS fictifs | EDU, DEV | [GOSTL-REF-25-01](SOURCES.md#gostl-ref-25-01) |
| GOSTL-25.03 | Évaluation et compétences / Assessment and skills | Exercices, référentiels, preuves / Exercises, skill frameworks, evidence | Évaluer une compétence sur un Lab fictif | EDU, REG | À qualifier WP05 |
| GOSTL-25.04 | Recherche ouverte / Open research | Notebooks, données et workflows reproductibles / Notebooks, data and reproducible workflows | Reproduire une analyse publique | EDU, SCI | À qualifier WP05 |
| GOSTL-25.05 | Bibliothèques et publication / Libraries and publishing | Dépôts contenus, archives, métadonnées / Content repositories, archives, metadata | Cataloguer une publication libre autorisée | EDU, DAT | À qualifier WP05 |

## F06 — Mobilité et émergence / Mobility & emerging technologies

### GOSTL-26 — GeoTech & SpaceTech / Géospatial et spatial

**Périmètre :** SIG, données spatiales, télédétection, analyse et missions spatiales; hors usage mobilité (27), eau/climat (23), agricole (21).

**Frontière :** 26 pour capacité géospatiale/mission; autre branche si résultat sectoriel principal.

Horizon indicatif : 2028. Références : [GOSTL-REF-26-01](SOURCES.md#gostl-ref-26-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-26.01 | SIG et cartographie / GIS and mapping | Édition, analyse et rendu géospatial / Geospatial editing, analysis and rendering | Construire une carte à données ouvertes | GEO, DAT | [GOSTL-REF-26-01](SOURCES.md#gostl-ref-26-01) |
| GOSTL-26.02 | Bases et services géospatiaux / Geospatial databases and services | Stockage spatial, tuiles, API / Spatial storage, tiles, APIs | Publier des entités spatiales fictives | GEO, DEV | [GOSTL-REF-26-01](SOURCES.md#gostl-ref-26-01) |
| GOSTL-26.03 | Télédétection et observation / Remote sensing and observation | Rasters, images et séries d'observations / Rasters, imagery and observation series | Comparer des images publiques autorisées | GEO, AI | À qualifier WP05 |
| GOSTL-26.04 | Positionnement et géodésie / Positioning and geodesy | Coordonnées, transformations, GNSS candidat / Coordinates, transforms, candidate GNSS | Vérifier un changement de projection | GEO, NET | À qualifier WP05 |
| GOSTL-26.05 | Simulation de mission spatiale / Space mission simulation | Orbites, trajectoires, planification simulée / Orbits, trajectories, simulated planning | Simuler une orbite à des fins pédagogiques | GEO, SCI, SIM | À qualifier WP05 |

### GOSTL-27 — Mobility & Logistics / Mobilité et logistique

**Périmètre :** Transport, mobilité, flottes, planification et systèmes logistiques; hors SIG de base (26), ERP de gestion (12).

**Frontière :** 27 pour résultat transport/logistique; 26 pour géospatial générique.

Horizon indicatif : 2029–2030. Références : [GOSTL-REF-27-01](SOURCES.md#gostl-ref-27-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-27.01 | Transports publics / Public transport | Horaires, itinéraires, information voyageurs / Schedules, routes, passenger information | Afficher des itinéraires fictifs | LOG, GEO | [GOSTL-REF-27-01](SOURCES.md#gostl-ref-27-01) |
| GOSTL-27.02 | Simulation et planification du trafic / Traffic simulation and planning | Microsimulation, scénarios, flux / Microsimulation, scenarios, flows | Comparer deux scénarios de circulation | LOG, SIM | À qualifier WP05 |
| GOSTL-27.03 | Flottes et télématique / Fleet and telematics | Suivi, événements, maintenance / Tracking, events, maintenance | Suivre une flotte entièrement fictive | LOG, IOT | À qualifier WP05 |
| GOSTL-27.04 | Logistique et distribution / Logistics and distribution | Optimisation tournées, entrepôts, livraison / Route optimization, warehouses, delivery | Optimiser des tournées synthétiques | LOG, BIZ | À qualifier WP05 |
| GOSTL-27.05 | Mobilité connectée et embarquée / Connected and embedded mobility | Logiciel embarqué, télémétrie, interfaces / Embedded software, telemetry, interfaces | Tester un flux virtuel sans véhicule réel | LOG, HARD, REG | À qualifier WP05 |

### GOSTL-28 — Blockchain / Blockchain et confiance distribuée

**Périmètre :** Registres distribués, contrats intelligents, identité décentralisée et protocoles P2P; hors ledger bancaire classique (14).

**Frontière :** 28 pour propriété distribuée et consensus; 14 pour résultat financier, 10 pour IAM générique.

Horizon indicatif : 2028. Références : [GOSTL-REF-28-01](SOURCES.md#gostl-ref-28-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-28.01 | Registres distribués / Distributed ledgers | DLT permissionné/public candidat, consensus / Candidate permissioned/public DLT, consensus | Comparer un registre distribué fictif | DLT, SEC | À qualifier WP05 |
| GOSTL-28.02 | Contrats intelligents / Smart contracts | Runtimes, langages, tests / Runtimes, languages, tests | Tester un contrat sans actif réel | DLT, DEV | À qualifier WP05 |
| GOSTL-28.03 | Identité décentralisée / Decentralized identity | DID, credentials vérifiables candidats / DIDs, candidate verifiable credentials | Simuler une preuve sans identité réelle | DLT, IAM | [GOSTL-REF-28-01](SOURCES.md#gostl-ref-28-01) |
| GOSTL-28.04 | Protocoles pair-à-pair / Peer-to-peer protocols | Découverte, stockage distribué, transport / Discovery, distributed storage, transport | Échanger des données de Lab | DLT, NET | À qualifier WP05 |
| GOSTL-28.05 | Traçabilité et gouvernance distribuées / Distributed traceability and governance | Preuves, audit, gouvernance réseau / Proofs, audit, network governance | Comparer avec une base non distribuée | DLT, REG | À qualifier WP05 |

### GOSTL-29 — Media & Gaming / Médias et jeux vidéo

**Périmètre :** Création numérique, audiovisuel, animation, jeu, formats et pipelines de production; hors applications génériques (04).

**Frontière :** 29 pour création/interaction multimédia; 17/19 pour simulation physique métier.

Horizon indicatif : 2029–2030. Références : [GOSTL-REF-29-01](SOURCES.md#gostl-ref-29-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-29.01 | Création graphique et 3D / Graphics and 3D creation | Modélisation, rendu, textures / Modeling, rendering, textures | Créer un actif 3D original | MED, UX | [GOSTL-REF-29-01](SOURCES.md#gostl-ref-29-01) |
| GOSTL-29.02 | Audio et vidéo / Audio and video | Montage, codecs, streaming, traitement / Editing, codecs, streaming, processing | Éditer un média original ou autorisé | MED, DEV | À qualifier WP05 |
| GOSTL-29.03 | Animation et effets visuels / Animation and visual effects | Rigging, animation, compositing / Rigging, animation, compositing | Animer une scène originale | MED, UX | À qualifier WP05 |
| GOSTL-29.04 | Moteurs de jeu et interactif / Game engines and interactive media | Moteurs, scripting, interactions / Engines, scripting, interaction | Créer un prototype de jeu original | MED, DEV | [GOSTL-REF-29-01](SOURCES.md#gostl-ref-29-01) |
| GOSTL-29.05 | Interopérabilité et pipeline créatif / Creative interoperability and pipeline | Formats d'actifs, versionnement, pipeline / Asset formats, versioning, pipelines | Échanger un modèle 3D autorisé | MED, AUT | [GOSTL-REF-29-01](SOURCES.md#gostl-ref-29-01) |

### GOSTL-30 — Quantum & Advanced Science / Quantique et sciences avancées

**Périmètre :** Calcul quantique, simulation scientifique, HPC spécialisé et calcul numérique; hors infrastructure généraliste (01/02) et notebooks pédagogiques (25).

**Frontière :** 30 pour algorithmes scientifiques/calcul quantique; 01/02 pour capacité infrastructure.

Horizon indicatif : 2029–2030. Références : [GOSTL-REF-30-01](SOURCES.md#gostl-ref-30-01).

| ID | Sous-domaine FR / EN | Catégories tech FR / EN | Cas d'usage illustratif | Compétences | Référence ciblée |
|---|---|---|---|---|---|
| GOSTL-30.01 | Calcul quantique / Quantum computing | SDK, langages de circuits, simulateurs / SDKs, circuit languages, simulators | Simuler un circuit quantique pédagogique | SCI, SIM | [GOSTL-REF-30-01](SOURCES.md#gostl-ref-30-01) |
| GOSTL-30.02 | Algorithmes hybrides / Hybrid algorithms | Optimisation, circuits paramétrés, calcul hybride / Optimization, parameterized circuits, hybrid computing | Comparer sur un problème jouet | SCI, AI | [GOSTL-REF-30-01](SOURCES.md#gostl-ref-30-01) |
| GOSTL-30.03 | Calcul haute performance / High-performance computing | MPI, bibliothèques numériques, ordonnanceurs spécialisés / MPI, numerical libraries, specialist schedulers | Comparer un calcul parallèle simulé | SCI, INF | À qualifier WP05 |
| GOSTL-30.04 | Simulation scientifique / Scientific simulation | Dynamique moléculaire, éléments finis, modèles / Molecular dynamics, finite elements, models | Reproduire un résultat pédagogique | SCI, SIM | À qualifier WP05 |
| GOSTL-30.05 | Validation et reproductibilité scientifique / Scientific validation and reproducibility | Provenance, tests numériques, workflows / Provenance, numerical tests, workflows | Documenter incertitude d'une simulation | SCI, DAT | À qualifier WP05 |
