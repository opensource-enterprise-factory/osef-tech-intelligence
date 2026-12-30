# OSEF — Registre transversal des fiches WATCH

Date d'inventaire : 21 décembre 2026. **Consolidation documentaire, PR à relire**. Objectif : un point d'entrée, sans déplacer les fiches déjà canoniques ni créer de doublons de Labs/Meetups/SKU. Aucune recette nouvelle, validation technique, vente, certification ou revalidation des sources externes n'est revendiquée ici. Un fichier peut contenir plusieurs fiches ; une issue et un fichier peuvent couvrir le même événement : les nombres de références ne constituent pas un nombre de signaux uniques.

## Règles
- Clé de déduplication : projet/autorité + version, commit ou identifiant de signal + sujet/date ; des versions distinctes et des décisions distinctes restent séparées.
- CANONICAL_MAIN : fichier présent sur main ; ISSUE : référence existante ; PROPOSED_BRANCH : fichier sur branche/PR non fusionnée ; MISSING_SOURCE : original indisponible ; une présence GitHub ne garantit pas une vérification upstream.
- Toute écriture future via PR avec relecture, sans fusion automatique ; conserver liens Labs, Meetups, offres et limites/sources. Les prix ne sont pas modifiés.
- Périmètre : dépôts publics OSEF inspectés. Les ressources privées restent dans leurs dépôts et ne sont pas répliquées dans ce registre public. Recherche d'issues limitée aux résultats retournés (pagination/indexation non exhaustive) ; aucun résultat négatif ne prouve une absence absolue.

## Éditions importées lors de cette consolidation

### Open Source d'entreprise — neuf fiches

- [2026-12-16-enterprise-watch.md](../global-open-source/2026/2026-12-16-enterprise-watch.md) — OSEF-WATCH-20261216-PLAKAR-PROXMOX-1.1.0, OSEF-WATCH-20261216-GLPI-AGENT-1.22, OSEF-WATCH-20261216-ALPINE-3.25.1 — contenu relu à l'identique sur la branche.
- [2026-12-17-enterprise-watch.md](../global-open-source/2026/2026-12-17-enterprise-watch.md) — OSEF-WATCH-20261217-ZULIP, OSEF-WATCH-20261217-PATRONI, OSEF-WATCH-20261217-MOJALOOP — contenu relu à l'identique sur la branche.
- [2026-12-18-enterprise-watch.md](../global-open-source/2026/2026-12-18-enterprise-watch.md) — OSEF-WATCH-20261218-NIST-IR8536, OSEF-WATCH-20261218-CEPH, OSEF-WATCH-20261218-PHP — contenu relu à l'identique sur la branche.

### Digital Twin — neuf fiches (PR ouverte, non fusionnée)

- [PR Digital Twin #2](https://github.com/opensource-enterprise-factory/osef-digital-twin-simulation-engineering/pull/2)
- [DT-WATCH-20261220-01](https://github.com/opensource-enterprise-factory/osef-digital-twin-simulation-engineering/blob/watch/consolidation-20261221/technology-watch/2026/12/DT-WATCH-20261220-01.md) — PROPOSED_BRANCH, relecture exacte.
- [DT-WATCH-20261220-02](https://github.com/opensource-enterprise-factory/osef-digital-twin-simulation-engineering/blob/watch/consolidation-20261221/technology-watch/2026/12/DT-WATCH-20261220-02.md) — PROPOSED_BRANCH, relecture exacte.
- [DT-WATCH-20261220-03](https://github.com/opensource-enterprise-factory/osef-digital-twin-simulation-engineering/blob/watch/consolidation-20261221/technology-watch/2026/12/DT-WATCH-20261220-03.md) — PROPOSED_BRANCH, relecture exacte.
- [DT-WATCH-20261220-04](https://github.com/opensource-enterprise-factory/osef-digital-twin-simulation-engineering/blob/watch/consolidation-20261221/technology-watch/2026/12/DT-WATCH-20261220-04.md) — PROPOSED_BRANCH, relecture exacte.
- [DT-WATCH-20261220-05](https://github.com/opensource-enterprise-factory/osef-digital-twin-simulation-engineering/blob/watch/consolidation-20261221/technology-watch/2026/12/DT-WATCH-20261220-05.md) — PROPOSED_BRANCH, relecture exacte.
- [DT-WATCH-20261220-06](https://github.com/opensource-enterprise-factory/osef-digital-twin-simulation-engineering/blob/watch/consolidation-20261221/technology-watch/2026/12/DT-WATCH-20261220-06.md) — PROPOSED_BRANCH, relecture exacte.
- [DT-WATCH-20261221-01](https://github.com/opensource-enterprise-factory/osef-digital-twin-simulation-engineering/blob/watch/consolidation-20261221/technology-watch/2026/12/DT-WATCH-20261221-01.md) — PROPOSED_BRANCH, relecture exacte.
- [DT-WATCH-20261221-02](https://github.com/opensource-enterprise-factory/osef-digital-twin-simulation-engineering/blob/watch/consolidation-20261221/technology-watch/2026/12/DT-WATCH-20261221-02.md) — PROPOSED_BRANCH, relecture exacte.
- [DT-WATCH-20261221-03](https://github.com/opensource-enterprise-factory/osef-digital-twin-simulation-engineering/blob/watch/consolidation-20261221/technology-watch/2026/12/DT-WATCH-20261221-03.md) — PROPOSED_BRANCH, relecture exacte.

## Rapprochement des éditions récentes déjà présentes

| Édition | Sujet | Référence canonique |
|---|---|---|
| 14/12 | CloudStack, Moby | [PR #444](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/pull/444) (non fusionnée) |
| 14/12 | Nextcloud | Fiche de maintenance dans dépôt spécialisé privé, non répliquée ici |
| 15/12 | Checkmk (deux fichiers source, une fiche de référence) | [#448](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/448) |
| 15/12 | Linux, ERPNext, Apache Doris, LedgerSMB | [#449](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/449), [#450](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/450), [#451](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/451), [#452](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/452) |
| 19/12 | Incus, OpenBao, Mattermost | [#466](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/466), [#467](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/467), [#468](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/468) |
| 20/12 | CKAN, Fineract, SeaTunnel/Typesense | [#473](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/473), [#474](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/474), [#475](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/475) |
| 19–20/12 | Fintech/monétique | [#140](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/140), [#141](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/141), [#142](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/142), [#145](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/145) |
| 15/12 | RegTech COMP-01 et COMP-02 | [Finance #139](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/139), [Compliance #76](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/76). COMP-03 à 12 : publication non confirmée, rechercher éditions originales avant import. |
| 20/12 | RegTech COMP-01 à 10 | [PR #77](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/pull/77) fusionnée |

## Fichiers documentaires sur main — 178 références

### osef-circular-electronics-engineering (2 fichiers sources)

- [watch/2026/12/CEE-WATCH-20261217-01-ReLiBatt.md](https://github.com/opensource-enterprise-factory/osef-circular-electronics-engineering/blob/main/watch/2026/12/CEE-WATCH-20261217-01-ReLiBatt.md)
- [watch/2026/12/CEE-WATCH-20261217.md](https://github.com/opensource-enterprise-factory/osef-circular-electronics-engineering/blob/main/watch/2026/12/CEE-WATCH-20261217.md)

### osef-ai-engineering (22 fichiers sources)

- [watch/2026/11/2026-11-21-baseline.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/11/2026-11-21-baseline.md)
- [watch/2026/11/AI-WATCH-20261121-01.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/11/AI-WATCH-20261121-01.md)
- [watch/2026/11/AI-WATCH-20261121-02.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/11/AI-WATCH-20261121-02.md)
- [watch/2026/11/AI-WATCH-20261121-03.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/11/AI-WATCH-20261121-03.md)
- [watch/2026/11/AI-WATCH-20261122-01.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/11/AI-WATCH-20261122-01.md)
- [watch/2026/11/AI-WATCH-20261122-02.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/11/AI-WATCH-20261122-02.md)
- [watch/2026/11/AI-WATCH-20261122-03.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/11/AI-WATCH-20261122-03.md)
- [watch/2026/11/AI-WATCH-20261123-01.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/11/AI-WATCH-20261123-01.md)
- [watch/2026/11/AI-WATCH-20261123-02.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/11/AI-WATCH-20261123-02.md)
- [watch/2026/11/AI-WATCH-20261123-03.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/11/AI-WATCH-20261123-03.md)
- [watch/2026/11/AI-WATCH-20261124-01.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/11/AI-WATCH-20261124-01.md)
- [watch/2026/11/AI-WATCH-20261124-02.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/11/AI-WATCH-20261124-02.md)
- [watch/2026/11/AI-WATCH-20261124-03.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/11/AI-WATCH-20261124-03.md)
- [watch/2026/11/AI-WATCH-20261128-01.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/11/AI-WATCH-20261128-01.md)
- [watch/2026/11/AI-WATCH-20261128-02.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/11/AI-WATCH-20261128-02.md)
- [watch/2026/11/AI-WATCH-20261128-03.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/11/AI-WATCH-20261128-03.md)
- [watch/2026/12/2026-12-04-kiro-crew-local-data-security.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/12/2026-12-04-kiro-crew-local-data-security.md)
- [watch/2026/12/2026-12-04-visionpsy2-edge.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/12/2026-12-04-visionpsy2-edge.md)
- [watch/2026/12/2026-12-04-voice-agent-multilingual.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/12/2026-12-04-voice-agent-multilingual.md)
- [watch/2026/12/AI-WATCH-20261208-01.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/12/AI-WATCH-20261208-01.md)
- [watch/2026/12/AI-WATCH-20261208-02.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/12/AI-WATCH-20261208-02.md)
- [watch/2026/12/AI-WATCH-20261208-03.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/main/watch/2026/12/AI-WATCH-20261208-03.md)

### osef-digital-investigation-engineering (6 fichiers sources)

- [watch/WATCH-001.md](https://github.com/opensource-enterprise-factory/osef-digital-investigation-engineering/blob/main/watch/WATCH-001.md)
- [watch/WATCH-002.md](https://github.com/opensource-enterprise-factory/osef-digital-investigation-engineering/blob/main/watch/WATCH-002.md)
- [watch/WATCH-003.md](https://github.com/opensource-enterprise-factory/osef-digital-investigation-engineering/blob/main/watch/WATCH-003.md)
- [watch/WATCH-004.md](https://github.com/opensource-enterprise-factory/osef-digital-investigation-engineering/blob/main/watch/WATCH-004.md)
- [watch/WATCH-005.md](https://github.com/opensource-enterprise-factory/osef-digital-investigation-engineering/blob/main/watch/WATCH-005.md)
- [watch/WATCH-006.md](https://github.com/opensource-enterprise-factory/osef-digital-investigation-engineering/blob/main/watch/WATCH-006.md)

### osef-compliance-engineering (5 fichiers sources)

- [intelligence/2026/11/27.md](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/blob/main/intelligence/2026/11/27.md)
- [intelligence/2026/12/03-watch-095-116.md](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/blob/main/intelligence/2026/12/03-watch-095-116.md)
- [intelligence/2026/12/08-watch-170-185.md](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/blob/main/intelligence/2026/12/08-watch-170-185.md)
- [intelligence/2026/12/20-comp-01-10.md](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/blob/main/intelligence/2026/12/20-comp-01-10.md)
- [intelligence/2026/watch-013-064.md](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/blob/main/intelligence/2026/watch-013-064.md)

### osef-open-source-payment-banking-labs (22 fichiers sources)

- [docs/veille/2026-11-18/FINOS-HACKATHON-CONTRIBUTION.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/docs/veille/2026-11-18/FINOS-HACKATHON-CONTRIBUTION.md)
- [docs/veille/2026-11-18/MOJALOOP-NIMBAPAY-CASE-STUDY.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/docs/veille/2026-11-18/MOJALOOP-NIMBAPAY-CASE-STUDY.md)
- [docs/veille/2026-11-18/OFTA-FRAUD-INTEROPERABILITY.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/docs/veille/2026-11-18/OFTA-FRAUD-INTEROPERABILITY.md)
- [docs/veille/2026-11-19/FIN-20261119-01-OFTA.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/docs/veille/2026-11-19/FIN-20261119-01-OFTA.md)
- [docs/veille/2026-11-19/FIN-20261119-02-FINOS-FDC3.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/docs/veille/2026-11-19/FIN-20261119-02-FINOS-FDC3.md)
- [docs/veille/2026-11-19/FIN-20261119-03-LFDT-EBSI.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/docs/veille/2026-11-19/FIN-20261119-03-LFDT-EBSI.md)
- [docs/veille/2026-11-19/FIN-20261119-04-MOJALOOP.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/docs/veille/2026-11-19/FIN-20261119-04-MOJALOOP.md)
- [docs/veille/2026-11-22/fiches/FIN-20261122-01.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/docs/veille/2026-11-22/fiches/FIN-20261122-01.md)
- [docs/veille/2026-11-22/fiches/FIN-20261122-02.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/docs/veille/2026-11-22/fiches/FIN-20261122-02.md)
- [docs/veille/2026-11-22/fiches/FIN-20261122-03.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/docs/veille/2026-11-22/fiches/FIN-20261122-03.md)
- [docs/veille/2026-11-22/fiches/FIN-20261122-04.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/docs/veille/2026-11-22/fiches/FIN-20261122-04.md)
- [docs/veille/2026-11-22/fiches/FIN-20261122-05.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/docs/veille/2026-11-22/fiches/FIN-20261122-05.md)
- [docs/veille/2026-11-22/fiches/FIN-20261122-06.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/docs/veille/2026-11-22/fiches/FIN-20261122-06.md)
- [docs/veille/2026-11-24/fiches/FIN-20261124-01-MOJALOOP.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/docs/veille/2026-11-24/fiches/FIN-20261124-01-MOJALOOP.md)
- [docs/veille/2026-11-24/fiches/FIN-20261124-02-LIF-BCEAO.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/docs/veille/2026-11-24/fiches/FIN-20261124-02-LIF-BCEAO.md)
- [docs/veille/2026-11-24/fiches/FIN-20261124-03-BAD-DATA.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/docs/veille/2026-11-24/fiches/FIN-20261124-03-BAD-DATA.md)
- [docs/veille/2026-11-24/fiches/FIN-20261124-04-TECH-REGISTRY.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/docs/veille/2026-11-24/fiches/FIN-20261124-04-TECH-REGISTRY.md)
- [veille/2026/2026-11-21/FIN-20261121-01.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/veille/2026/2026-11-21/FIN-20261121-01.md)
- [veille/2026/2026-11-21/FIN-20261121-02.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/veille/2026/2026-11-21/FIN-20261121-02.md)
- [veille/2026/2026-11-21/FIN-20261121-03.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/veille/2026/2026-11-21/FIN-20261121-03.md)
- [veille/2026/2026-11-21/FIN-20261121-04.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/veille/2026/2026-11-21/FIN-20261121-04.md)
- [veille/2026/2026-11-21/FIN-20261121-05.md](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/blob/main/veille/2026/2026-11-21/FIN-20261121-05.md)

### osef-tech-intelligence (121 fichiers sources)

- [africa-opportunities/2026-11-10-agent-observability-training.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/africa-opportunities/2026-11-10-agent-observability-training.md)
- [africa-opportunities/2026-11-10-kubecon-contribution-cncf.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/africa-opportunities/2026-11-10-kubecon-contribution-cncf.md)
- [africa-opportunities/2026-11-10-mcp-nairobi.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/africa-opportunities/2026-11-10-mcp-nairobi.md)
- [africa-opportunities/2026-11-10-openssf-security-contribution.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/africa-opportunities/2026-11-10-openssf-security-contribution.md)
- [africa-opportunities/2026-11-13-osi-open-source-ai-salon-francophone-africa.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/africa-opportunities/2026-11-13-osi-open-source-ai-salon-francophone-africa.md)
- [cloud-native/2026/2026-10-27-kubernetes-workload-conformance.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-10-27-kubernetes-workload-conformance.md)
- [cloud-native/2026/2026-11-03-keycloak-opentelemetry.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-03-keycloak-opentelemetry.md)
- [cloud-native/2026/2026-11-03-linkerd-documentaire.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-03-linkerd-documentaire.md)
- [cloud-native/2026/2026-11-05-openkruise-agents-sandbox.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-05-openkruise-agents-sandbox.md)
- [cloud-native/2026/2026-11-05-openshell-agent-security.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-05-openshell-agent-security.md)
- [cloud-native/2026/2026-11-06-otel-js-sdk-3.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-06-otel-js-sdk-3.md)
- [cloud-native/2026/2026-11-08-green-kubernetes-efficiency.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-08-green-kubernetes-efficiency.md)
- [cloud-native/2026/2026-11-08-llm-inference-cold-start.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-08-llm-inference-cold-start.md)
- [cloud-native/2026/2026-11-09-kubecon-contributions.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-09-kubecon-contributions.md)
- [cloud-native/2026/2026-11-10-lima-v2-3.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-10-lima-v2-3.md)
- [cloud-native/2026/2026-11-10-vm-cloud-native-ai.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-10-vm-cloud-native-ai.md)
- [cloud-native/2026/2026-11-11-ckne-certification.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-11-ckne-certification.md)
- [cloud-native/2026/2026-11-11-kubevirt-graduation.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-11-kubevirt-graduation.md)
- [cloud-native/2026/2026-11-11-ocm-incubating.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-11-ocm-incubating.md)
- [cloud-native/2026/2026-11-12-adyen-cncf-fintech.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-12-adyen-cncf-fintech.md)
- [cloud-native/2026/2026-11-12-cncf-user-groups.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-12-cncf-user-groups.md)
- [cloud-native/2026/2026-11-12-meta-gitops-argo-kargo.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-12-meta-gitops-argo-kargo.md)
- [cloud-native/2026/2026-11-13-cncf-community-awards-contribution.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-13-cncf-community-awards-contribution.md)
- [cloud-native/2026/2026-11-16-opentelemetry-collector-batch-migration.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-16-opentelemetry-collector-batch-migration.md)
- [cloud-native/2026/2026-11-17-kubernetes-v1-38-code-freeze.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-17-kubernetes-v1-38-code-freeze.md)
- [cloud-native/2026/2026-11-17-otel-community-awards-2026.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-17-otel-community-awards-2026.md)
- [cloud-native/2026/2026-11-17-otel-genai-agent-harness.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-17-otel-genai-agent-harness.md)
- [cloud-native/2026/2026-11-19-kyverno-cel-performance.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-19-kyverno-cel-performance.md)
- [cloud-native/2026/2026-11-22-argocd-self-heal-migration-risk.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-22-argocd-self-heal-migration-risk.md)
- [cloud-native/2026/2026-11-22-kcd-istanbul-community-lessons.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-22-kcd-istanbul-community-lessons.md)
- [cloud-native/2026/2026-11-22-kyverno-v120-policy-migration-alert.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-22-kyverno-v120-policy-migration-alert.md)
- [cloud-native/2026/2026-11-23-kubernetes-customer-managed-support.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-23-kubernetes-customer-managed-support.md)
- [cloud-native/2026/2026-11-23-openshell-secure-agent-runtime.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-23-openshell-secure-agent-runtime.md)
- [cloud-native/2026/2026-11-24-flux-v2101-identity-validation.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-24-flux-v2101-identity-validation.md)
- [cloud-native/2026/2026-11-24-kubernetes-v138-upgrade-readiness.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-24-kubernetes-v138-upgrade-readiness.md)
- [cloud-native/2026/2026-11-24-kueue-v021-rc1-ai-compute.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/cloud-native/2026/2026-11-24-kueue-v021-rc1-ai-compute.md)
- [docs/ai-infrastructure/2026-11-05-ai-job-orchestration.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/docs/ai-infrastructure/2026-11-05-ai-job-orchestration.md)
- [docs/ai-infrastructure/2026-11-06-ai-infrastructure-challenges.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/docs/ai-infrastructure/2026-11-06-ai-infrastructure-challenges.md)
- [docs/cloud-native/2026-11-05-kpt-1-0.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/docs/cloud-native/2026-11-05-kpt-1-0.md)
- [docs/cloud-native/2026-11-07-kubernetes-sustainability.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/docs/cloud-native/2026-11-07-kubernetes-sustainability.md)
- [docs/fintech/2026-11-05-finos-workspace.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/docs/fintech/2026-11-05-finos-workspace.md)
- [docs/security/2026-11-06-sylva-openssf-supply-chain.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/docs/security/2026-11-06-sylva-openssf-supply-chain.md)
- [docs/security/2026-11-09-openssf-ai-security.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/docs/security/2026-11-09-openssf-ai-security.md)
- [docs/security/2026-11-09-zarf-airgap.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/docs/security/2026-11-09-zarf-airgap.md)
- [global-open-source/2026-11-11-nlnet-restack-open-call.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-11-nlnet-restack-open-call.md)
- [global-open-source/2026-11-11-openeuler-agentic-infra-summit.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-11-openeuler-agentic-infra-summit.md)
- [global-open-source/2026-11-11-openssf-ai-dependency-security.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-11-openssf-ai-dependency-security.md)
- [global-open-source/2026-11-12-apache-sourcelume-ai-provenance.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-12-apache-sourcelume-ai-provenance.md)
- [global-open-source/2026-11-12-lf-research-2027.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-12-lf-research-2027.md)
- [global-open-source/2026-11-12-zarf-airgap-delivery.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-12-zarf-airgap-delivery.md)
- [global-open-source/2026-11-13-cncf-community-contribution.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-13-cncf-community-contribution.md)
- [global-open-source/2026-11-13-osi-open-source-ai-salons.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-13-osi-open-source-ai-salons.md)
- [global-open-source/2026-11-14-coscon-openkylin-ai-native-os.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-14-coscon-openkylin-ai-native-os.md)
- [global-open-source/2026-11-14-mcp-dev-summit-nairobi-i18n.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-14-mcp-dev-summit-nairobi-i18n.md)
- [global-open-source/2026-11-15-apache-httpd-security.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-15-apache-httpd-security.md)
- [global-open-source/2026-11-15-openkylin-3-0-sp1.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-15-openkylin-3-0-sp1.md)
- [global-open-source/2026-11-15-rust-1-100-supply-chain.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-15-rust-1-100-supply-chain.md)
- [global-open-source/2026-11-16-agent-name-service.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-16-agent-name-service.md)
- [global-open-source/2026-11-16-lf-energy-grid-open-source.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-16-lf-energy-grid-open-source.md)
- [global-open-source/2026-11-17-openkylin-international-community.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-17-openkylin-international-community.md)
- [global-open-source/2026-11-22-apache-arrow-java-20.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-22-apache-arrow-java-20.md)
- [global-open-source/2026-11-22-monai-label-security-advisory.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-22-monai-label-security-advisory.md)
- [global-open-source/2026-11-22-ofta-financial-fraud-interoperability.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-22-ofta-financial-fraud-interoperability.md)
- [global-open-source/2026-11-23-cluster-api-external-etcd-pr.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-23-cluster-api-external-etcd-pr.md)
- [global-open-source/2026-11-23-nlnet-codesupply-grants.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-23-nlnet-codesupply-grants.md)
- [global-open-source/2026-11-23-psf-github-actions-triggers.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-11-23-psf-github-actions-triggers.md)
- [global-open-source/2026-12-03-osi-board-governance-reform.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026-12-03-osi-board-governance-reform.md)
- [global-open-source/2026/2026-11-01-apache-spark-4-3-0.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-01-apache-spark-4-3-0.md)
- [global-open-source/2026/2026-11-01-openbao-2-7-2.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-01-openbao-2-7-2.md)
- [global-open-source/2026/2026-11-01-tarmac-qwen-agents.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-01-tarmac-qwen-agents.md)
- [global-open-source/2026/2026-11-02-eclipse-babel-revue.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-02-eclipse-babel-revue.md)
- [global-open-source/2026/2026-11-02-openeuler-stratovirt-sandbox.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-02-openeuler-stratovirt-sandbox.md)
- [global-open-source/2026/2026-11-03-openanolis-skillhub-postgresql.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-03-openanolis-skillhub-postgresql.md)
- [global-open-source/2026/2026-11-03-qoder-evaluation-agents.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-03-qoder-evaluation-agents.md)
- [global-open-source/2026/2026-11-04-openkylin-rapport-octobre.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-04-openkylin-rapport-octobre.md)
- [global-open-source/2026/2026-11-04-qwen-memory-agent.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-04-qwen-memory-agent.md)
- [global-open-source/2026/2026-11-04-yocto-lfd460.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-04-yocto-lfd460.md)
- [global-open-source/2026/2026-11-05-hicache-inference.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-05-hicache-inference.md)
- [global-open-source/2026/2026-11-05-openssf-php-securite.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-05-openssf-php-securite.md)
- [global-open-source/2026/2026-11-05-rustup-1-29-3.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-05-rustup-1-29-3.md)
- [global-open-source/2026/2026-11-06-aftershock-agents.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-06-aftershock-agents.md)
- [global-open-source/2026/2026-11-06-aftershock.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-06-aftershock.md)
- [global-open-source/2026/2026-11-06-airflow-3-4.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-06-airflow-3-4.md)
- [global-open-source/2026/2026-11-06-airflow-summit.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-06-airflow-summit.md)
- [global-open-source/2026/2026-11-06-apache-httpd-2-4-70.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-06-apache-httpd-2-4-70.md)
- [global-open-source/2026/2026-11-06-python-wasi-builds.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-06-python-wasi-builds.md)
- [global-open-source/2026/2026-11-06-python-wasi.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-06-python-wasi.md)
- [global-open-source/2026/2026-11-06-skywalking-apm-11-1.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-06-skywalking-apm-11-1.md)
- [global-open-source/2026/2026-11-07-alibaba-sls-agent-native.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-07-alibaba-sls-agent-native.md)
- [global-open-source/2026/2026-11-07-kubescape-security-slam.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-07-kubescape-security-slam.md)
- [global-open-source/2026/2026-11-07-sylva-sigstore-cra.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-07-sylva-sigstore-cra.md)
- [global-open-source/2026/2026-11-08-apache-httpd-2-4-70.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-08-apache-httpd-2-4-70.md)
- [global-open-source/2026/2026-11-08-openkylin-rv-eai.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-08-openkylin-rv-eai.md)
- [global-open-source/2026/2026-11-08-openssf-scored-community-day.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-08-openssf-scored-community-day.md)
- [global-open-source/2026/2026-11-09-kubecon-contribfest.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-09-kubecon-contribfest.md)
- [global-open-source/2026/2026-11-09-mcp-dev-summit-nairobi.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-09-mcp-dev-summit-nairobi.md)
- [global-open-source/2026/2026-11-10-apache-skywalking-11-1.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-10-apache-skywalking-11-1.md)
- [global-open-source/2026/2026-11-10-openssf-ai-security.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/global-open-source/2026/2026-11-10-openssf-ai-security.md)
- [linux-foundation/2026-11-10-lf-energy-financement-reseaux-electriques.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026-11-10-lf-energy-financement-reseaux-electriques.md)
- [linux-foundation/2026-11-11-lf-research-programme-2027.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026-11-11-lf-research-programme-2027.md)
- [linux-foundation/2026-11-16-lf-energy-wieos-mentorship.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026-11-16-lf-energy-wieos-mentorship.md)
- [linux-foundation/2026-11-17-lf-energy-energnn.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026-11-17-lf-energy-energnn.md)
- [linux-foundation/2026-11-22-finos-calm-graduation.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026-11-22-finos-calm-graduation.md)
- [linux-foundation/2026-11-22-lfdt-four-projects.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026-11-22-lfdt-four-projects.md)
- [linux-foundation/2026-11-22-openssf-fosdem-2027-cfp.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026-11-22-openssf-fosdem-2027-cfp.md)
- [linux-foundation/2026-11-23-elisa-linux-zephyr-xen.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026-11-23-elisa-linux-zephyr-xen.md)
- [linux-foundation/2026-11-23-lfenergy-powsybl-interconnection.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026-11-23-lfenergy-powsybl-interconnection.md)
- [linux-foundation/2026-11-23-zephyr-fosdem-2027-cfp.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026-11-23-zephyr-fosdem-2027-cfp.md)
- [linux-foundation/2026-11-24-dpdk-26-11-network-performance.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026-11-24-dpdk-26-11-network-performance.md)
- [linux-foundation/2026-11-24-onnx-critical-systems-validation.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026-11-24-onnx-critical-systems-validation.md)
- [linux-foundation/2026-11-24-sylva-telco-cloud.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026-11-24-sylva-telco-cloud.md)
- [linux-foundation/2026-12-03-cncf-otel-ebpf-performance.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026-12-03-cncf-otel-ebpf-performance.md)
- [linux-foundation/2026-12-03-lf-open-governance-contribution-economics.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026-12-03-lf-open-governance-contribution-economics.md)
- [linux-foundation/2026/2026-11-05-kubescape-security-slam.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026/2026-11-05-kubescape-security-slam.md)
- [linux-foundation/2026/2026-11-06-openssf-community-day-scored.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026/2026-11-06-openssf-community-day-scored.md)
- [linux-foundation/2026/2026-11-06-sylva-sigstore-cra.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026/2026-11-06-sylva-sigstore-cra.md)
- [linux-foundation/2026/2026-11-09-ai-security-maintenance-gap.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026/2026-11-09-ai-security-maintenance-gap.md)
- [linux-foundation/2026/2026-11-09-kubecon-contribfest.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026/2026-11-09-kubecon-contribfest.md)
- [linux-foundation/2026/2026-11-09-mcp-dev-summit-nairobi.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026/2026-11-09-mcp-dev-summit-nairobi.md)
- [linux-foundation/2026/2026-11-09-openssf-ai-security.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026/2026-11-09-openssf-ai-security.md)
- [linux-foundation/2026/2026-11-10-lf-energy-open-grid.md](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/blob/main/linux-foundation/2026/2026-11-10-lf-energy-open-grid.md)

## Issues WATCH / VEILLE recensées — 159 références

### osef-compliance-engineering (13 issues)

- [#2](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/2) — OSEF-REG-WATCH-001 — Open Finance — responsabilités et supervision
- [#3](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/3) — OSEF-REG-WATCH-002 — Risque de contrepartie — surveillance continue
- [#4](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/4) — OSEF-REG-WATCH-003 — Wazuh 4.14.11 — preuves techniques
- [#5](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/5) — OSEF-REG-WATCH-004 — Prowler 5.52.0 — Cloud Compliance
- [#6](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/6) — OSEF-REG-WATCH-005 — CISO Assistant 4.3.4 — GRC et IA
- [#7](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/7) — OSEF-REG-WATCH-006 — OneTrust — gouvernance continue
- [#8](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/8) — OSEF-REG-WATCH-007 — OPA 1.22.4 — sécurité du moteur
- [#9](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/9) — OSEF-REG-WATCH-008 — Kyverno 1.20.0 — Kubernetes Compliance
- [#10](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/10) — OSEF-REG-WATCH-009 — Compliance Trestle 5.2.1 — OSCAL
- [#11](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/11) — OSEF-REG-WATCH-010 — BCEAO — API Business PI-SPI homologuées
- [#12](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/12) — OSEF-REG-WATCH-011 — BCEAO — Laboratoire d’Innovation Financière
- [#13](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/13) — OSEF-REG-WATCH-012 — PCI SSC — IA dans les paiements
- [#76](https://github.com/opensource-enterprise-factory/osef-compliance-engineering/issues/76) — COMP-20261215-02 — Wazuh — autorisations déléguées

### osef-open-source-payment-banking-labs (12 issues)

- [#121](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/121) — FIN-20261127-01 — Flink : images reconstruites et contrôle des digests
- [#122](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/122) — FIN-20261127-02 — Fineract : QueryDSL et non-régression multidevises
- [#123](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/123) — FIN-20261127-03 — Mojaloop : qualification de l'activité upstream
- [#124](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/124) — BIZ-20261127-01 — BCEAO : transformation institutionnelle des IMF
- [#130](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/130) — FIN-20261128-01 — Mojaloop Central Ledger : autorisations inter-schémas et callbacks
- [#131](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/131) — FIN-20261128-02 — TIPS : qualification des changements de schémas ISO 20022
- [#132](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/132) — FIN-20261128-03 — Besu : préparation du fork Amsterdam sur Hoodi
- [#139](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/139) — COMP-20261215-01 — OpenSanctions — migration temporelle et compatibilité
- [#140](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/140) — [WATCH][FIN-20261219-01] FINOS — accélération des contributions open source dans la finance
- [#141](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/141) — [WATCH][FIN-20261219-02] EMVCo — monétique, paiements agentiques et évolution des spécifications
- [#142](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/142) — [WATCH][FIN-20261219-03] Onafriq–Stellar — interopérabilité wallets et réseaux de paiement africains
- [#145](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/145) — [WATCH][FIN-20261220-01] PI-SPI — 52 inscriptions API Business homologuées

### osef-tech-intelligence (134 issues)

- [#211](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/211) — [VEILLE][2026-11-23] OFTA — interopérabilité des typologies de fraude
- [#212](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/212) — [VEILLE][2026-11-23] E-GATE — commerce numérique et IA pour PME ouest-africaines
- [#213](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/213) — [VEILLE][2026-11-23] NATS — graduation CNCF et messaging résilient
- [#214](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/214) — [VEILLE][2026-11-23] OpenSSF — sécurité du code assisté par IA
- [#215](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/215) — [VEILLE][2026-11-23] FINOS Workspace — poste de travail bancaire ouvert
- [#221](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/221) — COSS-WATCH-001 — Analyse du State of COSS 2026
- [#222](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/222) — COSS-WATCH-002 — Acquisition annoncée d’Applied Compute
- [#223](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/223) — COSS-WATCH-003 — IA souveraine Atos–MariaDB
- [#252](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/252) — [VEILLE][2026-11-24] GLM-5.4 / AutoClaw — qualification des agents IA
- [#253](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/253) — [VEILLE][2026-11-24] BCEAO — API Business PI-SPI et intégration marchande
- [#254](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/254) — [VEILLE][2026-11-24] OpenSSF / PyPI — attestations et provenance des packages
- [#255](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/255) — [VEILLE][2026-11-24] CNCF / Kueue — allocation des ressources GPU Kubernetes
- [#256](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/256) — [VEILLE][2026-11-24] Zarf 1.0 — déploiement Kubernetes hors ligne
- [#270](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/270) — [COSS][VEILLE][2026-11-26] PNUD — Centre national IA : amendement du volet infrastructure
- [#271](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/271) — [COSS][VEILLE][2026-11-26] PNUD — Centre national IA : gouvernance et modèle économique
- [#272](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/272) — [COSS][VEILLE][2026-11-26] Ubuntu — avis de sécurité et maintenance Linux commerciale
- [#273](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/273) — [COSS][VEILLE][2026-11-26] Eclipse Enclave — sécurisation des agents IA
- [#274](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/274) — [COSS][VEILLE][2026-11-26] System76 — Pop!_OS 26.04 LTS et poste de travail ouvert
- [#275](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/275) — [COSS][VEILLE][2026-11-26] Chainguard — Athena Partner API et supply chain
- [#276](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/276) — [COSS][VEILLE][2026-11-26] NeoCloudCon Europe 2027 — CFP et partenariats
- [#277](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/277) — [COSS][VEILLE][2026-11-26] Eclipse OCX 2027 — CFP et écosystème commercial
- [#278](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/278) — [COSS][VEILLE][2026-11-24] Cisco–OpenAI : protection Linux dynamique
- [#279](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/279) — [COSS][VEILLE][2026-11-24] OVHcloud Olala : inférence IA à coût maîtrisé
- [#280](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/280) — [COSS][VEILLE][2026-11-24] Nextcloud ExApps : applications métiers commerciales
- [#281](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/281) — [COSS][VEILLE][2026-11-24] Mojaloop et NimbaPay : économie des paiements interopérables
- [#282](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/282) — [COSS][VEILLE][2026-11-24] EDB–Altinity : acquisition et services data
- [#283](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/283) — [COSS][VEILLE][2026-11-24] TODO Group : économie des couches IA
- [#284](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/284) — [COSS][VEILLE][2026-11-24] BCEAO : qualification marché WAF UBIKA
- [#285](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/285) — [COSS][VEILLE][2026-11-24] Nextcloud ISV : partenariat éditeur
- [#286](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/286) — [COSS][VEILLE][2026-11-24] CNCF Europe 2027 : bourses et déplacement
- [#287](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/287) — [COSS][VEILLE][2026-11-25] LibreOffice : politique de contribution assistée par IA
- [#288](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/288) — [COSS][VEILLE][2026-11-25] LibreOffice — politique IA
- [#289](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/289) — [COSS][VEILLE][2026-11-25] VAST Takeoff — économie Cloud IA
- [#290](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/290) — [COSS][VEILLE][2026-11-25] PostgreSQL 19 — migration et support
- [#291](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/291) — [COSS][VEILLE][2026-11-25] OSI Licensing 101
- [#292](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/292) — [COSS][VEILLE][2026-11-25] GitLab 19.6 — agents IA et crédits
- [#293](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/293) — [COSS][VEILLE][2026-11-25] FOSDEM PGDay — CFP et sponsoring
- [#294](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/294) — [COSS][VEILLE][2026-11-25] Open Compliance Summit — OSPO
- [#295](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/295) — [COSS][VEILLE][2026-11-25] Mojaloop — activité upstream
- [#312](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/312) — [COSS][VEILLE][2026-11-28] Adfinis–Crypto4A — OpenBao et gestion souveraine des secrets
- [#313](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/313) — [COSS][VEILLE][2026-11-28] Apache NiFi — intégration et gouvernance des flux data
- [#314](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/314) — [COSS][VEILLE][2026-11-28] PNUD UNIvoire — plateforme digitale des OSC
- [#315](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/315) — [COSS][VEILLE][2026-11-28] UNICEF — hébergement et services managés R Shiny
- [#316](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/316) — [COSS][VEILLE][2026-11-28] Nextcloud Enterprise Day Paris — développement commercial
- [#317](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/317) — [COSS][VEILLE][2026-11-28] CNCF Maintainer Summit Europe 2027 — qualification CFP
- [#321](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/321) — [VEILLE][2026-11-28] Backstage — correctifs de sécurité 1.57.4, 1.56.7 et 1.54.13
- [#322](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/322) — [VEILLE][2026-11-28] Crossplane 2.5 — fin de support 1.20 et gestion du cycle de vie
- [#323](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/323) — [VEILLE][2026-11-28] Longhorn 1.10.5 — fiabilité du stockage persistant
- [#327](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/327) — [COSS][VEILLE][2026-12-01] ClickHouse–AWS — accord stratégique et économie des services DATA
- [#328](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/328) — [COSS][VEILLE][2026-12-01] ClickHouse House Mates — programme de partenariat
- [#329](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/329) — [COSS][VEILLE][2026-12-01] OOAS — marché équipements, réseaux et calcul IA (8 lots)
- [#330](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/330) — [COSS][VEILLE][2026-12-01] npm Staged Publishing Plans — publication sécurisée
- [#331](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/331) — [COSS][VEILLE][2026-12-01] GitHub Code Quality — corrections de configuration et facturation
- [#332](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/332) — [COSS][VEILLE][2026-12-01] PNUD Burkina Faso — consultant DATA, finance et investissement
- [#334](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/334) — [VEILLE][2026-12-03] Trivy 0.77.0 — SBOM, empreintes et CBOM
- [#335](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/335) — [VEILLE][2026-12-03] OpenTofu 1.13.11 — Vérification SSH via bastion
- [#336](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/336) — [VEILLE][2026-12-03] Tekton Pipeline 1.19.0 — Observabilité OTLP des pipelines
- [#347](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/347) — [CEE-WATCH-001] Prix internationaux des métaux — novembre 2026
- [#348](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/348) — [CEE-WATCH-002] Ghana — Enquête sur les retours électriques britanniques
- [#349](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/349) — [CEE-WATCH-003] Nigeria — Logistique inverse via le réseau postal
- [#350](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/350) — [CEE-WATCH-004] Ghana — Infrastructure, collecte et financement DEEE
- [#351](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/351) — [CEE-WATCH-005] Bénin — Structuration réglementaire et traçabilité DEEE
- [#352](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/352) — [CEE-WATCH-006] Conventions de Bâle et Bamako — Contrôles transfrontaliers
- [#353](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/353) — [CEE-WATCH-007] ITAD — NIST SP 800-88 Rev. 2 et preuves d'effacement
- [#354](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/354) — [CEE-WATCH-008] Financement, achats circulaires et déchets solaires
- [#355](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/355) — [CEE-WATCH-009] Union européenne — Évolution WEEE et Circular Economy Act
- [#356](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/356) — [CEE-WATCH-010] Global E-waste Monitor 2024 — Base statistique mondiale
- [#357](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/357) — [CEE-WATCH-011] Côte d’Ivoire — PADCI et traçabilité des DEEE télécoms
- [#358](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/358) — [CEE-WATCH-012] Togo — Campagne de collecte AGRH
- [#359](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/359) — [CEE-WATCH-013] Sénégal — Filière pilote SONAGED–Enabel
- [#360](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/360) — [CEE-WATCH-014] Horizon Europe — BATT4EU recyclage des batteries
- [#361](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/361) — [CEE-WATCH-015] Japon — Osaka, collecte des batteries et prévention des incendies
- [#362](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/362) — [CEE-WATCH-016] Union européenne — Consultation sur la réparabilité
- [#379](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/379) — [COSS-WATCH-20261206-01] LocalAI 5.2.0 — Sovereign Agent Operations
- [#380](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/380) — [COSS-WATCH-20261206-02] PaddleOCR-VL-1.8 — Intelligent Document Processing
- [#381](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/381) — [COSS-WATCH-20261206-03] MCP Inspector 2.18.0 — sécurité et licences mixtes
- [#382](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/382) — [COSS-WATCH-20261206-04] Pipecat 1.18.0 — Enterprise Voice AI
- [#383](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/383) — [COSS-WATCH-20261206-05] Salesforce SOV-Omni-1-Mini — comparateur Voice AI
- [#384](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/384) — [COSS-WATCH-20261206-06] BAD CRFA 2.0 — intelligence géospatiale
- [#385](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/385) — [CEE-WATCH-017] Bénin — Projet 3R et structuration des déchets solaires
- [#386](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/386) — [CEE-WATCH-018] UIT — Vivier de consultants économie circulaire Afrique
- [#387](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/387) — [CEE-WATCH-019] ONUDI — Global Electronics Management Program GEM
- [#388](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/388) — [CEE-WATCH-020] UIT Academy — Formation REP pour les DEEE
- [#389](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/389) — [CEE-WATCH-021] Bénin — BloLab et BeDigital, collecte nationale et réemploi informatique
- [#390](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/390) — [CEE-WATCH-022] Brésil — UIT/ANATEL et gouvernance des indicateurs environnementaux TIC
- [#391](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/391) — [CEE-WATCH-023] PNUE — Batteries de mobilité électrique en fin de vie
- [#392](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/392) — [CEE-WATCH-024] Éthiopie — Inter Ethiopia et projet industriel de Kilinto
- [#393](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/393) — [CEE-WATCH-025] Angleterre — Guide des installations de traitement des batteries
- [#402](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/402) — [COSS][VEILLE][2026-12-03] Cloudflare–Varlock — gouvernance des secrets
- [#403](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/403) — [COSS][VEILLE][2026-12-03] Ai2 MolmoWeb 2 — agents visuels
- [#404](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/404) — [COSS][VEILLE][2026-12-03] Ai2 DR Tulu 2 — recherche documentaire
- [#405](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/405) — [COSS][VEILLE][2026-12-03] KubeVirtBMC — migration de virtualisation
- [#406](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/406) — [COSS][VEILLE][2026-12-03] Circle–Luno — exploration paiements africains
- [#407](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/407) — [COSS][VEILLE][2026-12-03] Data for Good Work 2027 — hackathon
- [#413](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/413) — [CEE-WATCH-026] Union européenne — Classification des déchets de batteries
- [#414](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/414) — [CEE-WATCH-027] États-Unis — Financement Ace Green Recycling
- [#415](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/415) — [CEE-WATCH-028] Royaume-Uni — Collecte municipale différenciée des batteries à Broxtowe
- [#416](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/416) — [VEILLE][2026-12-09][P0] OSEF-WATCH-20261209-K8S-SEC — Kubernetes CVE-2026-124275
- [#417](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/417) — [VEILLE][2026-12-09][P1] OSEF-WATCH-20261209-RUNTIME — Runtime Lifecycle Governance
- [#419](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/419) — [COSS-WATCH-20261209-01] Velox — Data Acceleration
- [#420](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/420) — [COSS-WATCH-20261209-02] Open Data Spaces — échanges fédérés
- [#421](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/421) — [COSS-WATCH-20261209-03] vLLM 0.35.0 — inference souveraine
- [#422](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/422) — [COSS-WATCH-20261209-04] Cohere Transcribe 2 — Speech AI
- [#423](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/423) — [COSS-WATCH-20261209-05] Open WebUI 0.14.0 — AI Workplace
- [#424](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/424) — [COSS-WATCH-20261209-06] Maintenance sécurité — Mozilla Ubuntu Drupal
- [#425](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/425) — [COSS-WATCH-20261209-07] OSPO — valeur économique open source au Japon
- [#426](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/426) — [COSS-WATCH-20261209-08] Mauritanie SNDE — CRM institutionnel
- [#428](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/428) — [OSEF-WATCH-20261210-OTEL-001][P0] OpenTelemetry Collector 0.167.0 — Migration Readiness
- [#429](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/429) — [OSEF-WATCH-20261210-ARGO-001][P0] Argo CD — GitOps Reliability
- [#430](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/430) — [OSEF-WATCH-20261210-ZTT-001][P1] Zero-Trust Telemetry Governance
- [#431](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/431) — [COSS-WATCH-20261210-01] Odoo Investment & Open Core
- [#432](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/432) — [COSS-WATCH-20261210-02] Valkey Security & Managed Data
- [#433](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/433) — [COSS-WATCH-20261210-03] Argo CD Release Qualification
- [#434](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/434) — [COSS-WATCH-20261210-04] Agentic AI Foundation & MCPCon
- [#435](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/435) — [COSS-WATCH-20261210-05] BCEAO SGCB — SupTech Architecture
- [#436](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/436) — [COSS-WATCH-20261210-06] Grafana Observability — Upgrade Readiness
- [#437](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/437) — [COSS-WATCH-20261210-07] CrowdSec Managed Application Security
- [#438](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/438) — [OSEF-WATCH-20261213-KEDA-001][P0] Kubernetes Identity & Autoscaling Governance
- [#439](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/439) — [OSEF-WATCH-20261213-CNB-001][P0] Trusted Application Build Golden Path
- [#440](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/440) — [OSEF-WATCH-20261213-FLATCAR-001][P0] Immutable Kubernetes Node Lifecycle
- [#448](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/448) — [OSEF-WATCH-20261215-CHECKMK-001] Checkmk Community 2.5.0p24 — sécuriser la supervision et vérifier la provenance des correctifs
- [#449](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/449) — [OSEF-WATCH-20261215-LINUX-001] Linux 7.3.9 — Du changement upstream à la recette d’un hôte
- [#450](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/450) — [OSEF-WATCH-20261215-ERPNEXT-001] ERPNext 16.63.0 — Recetter les droits sur les rapports multi-sociétés
- [#451](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/451) — [OSEF-WATCH-20261215-DORIS-001] Apache Doris 4.2.0 — vérifier la portabilité SQL sur Apache Paimon
- [#452](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/452) — [OSEF-WATCH-20261215-LEDGERSMB-001] LedgerSMB 1.12 — traiter l’échéance de support communautaire
- [#463](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/463) — [VEILLE][2026-12-18][P1] OSEF-WATCH-20261218-OPENTOFU — OpenTofu 1.13.12 / 1.12.14 — Correctifs de sécurité
- [#464](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/464) — [VEILLE][2026-12-18][P1] OSEF-WATCH-20261218-CAPI — Cluster API 1.15.1 — Compatibilité Kubernetes 1.38
- [#465](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/465) — [VEILLE][2026-12-18][P1] OSEF-WATCH-20261218-KUEUE — Kueue 0.21.2 — Admission, quotas et préemption
- [#466](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/466) — [VEILLE][2026-12-19][P0] OSEF-WATCH-20261219-INCUS — Incus 7.8 — correctifs et mise à niveau de cluster
- [#467](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/467) — [VEILLE][2026-12-19][P0] OSEF-WATCH-20261219-OPENBAO — OpenBao 2.7.4 — durcissement des politiques et secrets
- [#468](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/468) — [VEILLE][2026-12-19][P0] OSEF-WATCH-20261219-MATTERMOST — Correctifs de sécurité multi-branches
- [#473](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/473) — [VEILLE][2026-12-20][P0 SI EXPOSÉ] OSEF-WATCH-20261220-01 — CKAN 2.12.2 / 2.11.8 : protéger les portails de données
- [#474](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/474) — [VEILLE][2026-12-20][P1] OSEF-WATCH-20261220-02 — Apache Fineract : exactitude des écritures lors d'un charge-off
- [#475](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/475) — [VEILLE][2026-12-20][P1/P2] OSEF-WATCH-20261220-03 — Apache SeaTunnel et Typesense : fiabiliser l'export de collection

## AI Engineering — branche historique (non fusionnée)

30 fichiers supplémentaires identifiés par comparaison des chemins avec main, à conserver en place. Ce n'est pas un audit de divergence de contenu des chemins communs.

- [watch/2026/11/AI-WATCH-20261125-01.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/11/AI-WATCH-20261125-01.md)
- [watch/2026/11/AI-WATCH-20261125-02.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/11/AI-WATCH-20261125-02.md)
- [watch/2026/11/AI-WATCH-20261125-03.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/11/AI-WATCH-20261125-03.md)
- [watch/2026/11/AI-WATCH-20261126-01.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/11/AI-WATCH-20261126-01.md)
- [watch/2026/11/AI-WATCH-20261126-02.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/11/AI-WATCH-20261126-02.md)
- [watch/2026/11/AI-WATCH-20261126-03.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/11/AI-WATCH-20261126-03.md)
- [watch/2026/11/AI-WATCH-20261129-01.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/11/AI-WATCH-20261129-01.md)
- [watch/2026/11/AI-WATCH-20261129-02.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/11/AI-WATCH-20261129-02.md)
- [watch/2026/11/AI-WATCH-20261129-03.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/11/AI-WATCH-20261129-03.md)
- [watch/2026/11/AI-WATCH-20261130-01.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/11/AI-WATCH-20261130-01.md)
- [watch/2026/11/AI-WATCH-20261130-02.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/11/AI-WATCH-20261130-02.md)
- [watch/2026/11/AI-WATCH-20261130-03.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/11/AI-WATCH-20261130-03.md)
- [watch/2026/12/AI-WATCH-20261201-01.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/12/AI-WATCH-20261201-01.md)
- [watch/2026/12/AI-WATCH-20261201-02.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/12/AI-WATCH-20261201-02.md)
- [watch/2026/12/AI-WATCH-20261201-03.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/12/AI-WATCH-20261201-03.md)
- [watch/2026/12/AI-WATCH-20261202-01.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/12/AI-WATCH-20261202-01.md)
- [watch/2026/12/AI-WATCH-20261202-02.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/12/AI-WATCH-20261202-02.md)
- [watch/2026/12/AI-WATCH-20261202-03.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/12/AI-WATCH-20261202-03.md)
- [watch/2026/12/AI-WATCH-20261203-01.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/12/AI-WATCH-20261203-01.md)
- [watch/2026/12/AI-WATCH-20261203-02.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/12/AI-WATCH-20261203-02.md)
- [watch/2026/12/AI-WATCH-20261203-03.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/12/AI-WATCH-20261203-03.md)
- [watch/2026/12/AI-WATCH-20261205-01.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/12/AI-WATCH-20261205-01.md)
- [watch/2026/12/AI-WATCH-20261205-02.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/12/AI-WATCH-20261205-02.md)
- [watch/2026/12/AI-WATCH-20261205-03.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/12/AI-WATCH-20261205-03.md)
- [watch/2026/12/AI-WATCH-20261206-01.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/12/AI-WATCH-20261206-01.md)
- [watch/2026/12/AI-WATCH-20261206-02.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/12/AI-WATCH-20261206-02.md)
- [watch/2026/12/AI-WATCH-20261206-03.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/12/AI-WATCH-20261206-03.md)
- [watch/2026/12/AI-WATCH-20261207-01.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/12/AI-WATCH-20261207-01.md)
- [watch/2026/12/AI-WATCH-20261207-02.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/12/AI-WATCH-20261207-02.md)
- [watch/2026/12/AI-WATCH-20261207-03.md](https://github.com/opensource-enterprise-factory/osef-ai-engineering/blob/watch/historical-consolidation-20261209/watch/2026/12/AI-WATCH-20261207-03.md)

## PR documentaires ouvertes signalées

- [osef-circular-electronics-engineering — CEE — Dossier de collaboration BloLab et veille du 14 décembre](https://github.com/opensource-enterprise-factory/osef-circular-electronics-engineering/pull/2) — revue et décision requises.
- [osef-circular-electronics-engineering — CEE — Veille mondiale du 13 décembre 2026](https://github.com/opensource-enterprise-factory/osef-circular-electronics-engineering/pull/1) — revue et décision requises.
- [osef-digital-investigation-engineering — DFIR — Veille 2026-12-09 : Exchange, Crush et IRMind](https://github.com/opensource-enterprise-factory/osef-digital-investigation-engineering/pull/16) — revue et décision requises.
- [osef-digital-investigation-engineering — DFIR — Veille 2026-12-08 : MobSF, FQLite et programme WIFS](https://github.com/opensource-enterprise-factory/osef-digital-investigation-engineering/pull/15) — revue et décision requises.
- [osef-digital-investigation-engineering — DFIR — Veille mondiale 2026-12-07 : SGCB, WIFS et Velociraptor](https://github.com/opensource-enterprise-factory/osef-digital-investigation-engineering/pull/14) — revue et décision requises.
- [osef-digital-investigation-engineering — DFIR — Veille mondiale du 6 décembre 2026](https://github.com/opensource-enterprise-factory/osef-digital-investigation-engineering/pull/13) — revue et décision requises.
- [osef-digital-investigation-engineering — DFIR — Veille 2026-12-05 : fraude logistique, restauration et ALEAPP](https://github.com/opensource-enterprise-factory/osef-digital-investigation-engineering/pull/12) — revue et décision requises.
- [osef-digital-investigation-engineering — DFIR — Veille 2026-12-04 : Zeek, intégrité des preuves et IA](https://github.com/opensource-enterprise-factory/osef-digital-investigation-engineering/pull/11) — revue et décision requises.
- [osef-digital-investigation-engineering — DFIR — Veille 2026-12-03 : AML/KYB, coopération et DFRWS](https://github.com/opensource-enterprise-factory/osef-digital-investigation-engineering/pull/10) — revue et décision requises.
- [osef-open-source-payment-banking-labs — docs(veille): audit du test 10 domaines Finance & Fintech du 22 novembre](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/pull/106) — revue et décision requises.
- [osef-tech-intelligence — docs(veille): CloudStack et Moby — 14 décembre 2026](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/pull/444) — revue et décision requises.

## Suites
1. Revue humaine des deux PR de consolidation, contrôles de sources et licences avant merge.
2. Achever le contrôle exhaustif par pagination des issues, fichiers non datés et branches de veille ; qualifier les correspondances inter-dépôts par clé d'événement et non par titre seul.
3. Retrouver les originaux COMP-20261215-03 à 12 et éditions historiques non confirmées ; publier uniquement après vérification et déduplication.
4. Mettre à jour ce registre à chaque nouvelle veille, sans inventer les statuts. 


## Actualisation du 25 décembre 2026 — reprise du registre

Les PR #478 (Tech Intelligence) et #2 (Digital Twin) étaient ouvertes et non fusionnées lors de la reprise. Les documents suivants enrichissent leurs branches de travail sans réécriture des fiches précédentes.

### Six fiches WATCH du 22 décembre

- [Édition Open Source d’entreprise du 22/12](../global-open-source/2026/2026-12-22-enterprise-watch.md) : Vaultwarden 1.38.0, Semaphore UI (bfc3bd1b), Open5GS (b22cfa34, 76ed0be1, b9717ee9). Le signal Vaultwarden complète une analyse de décision existante dans le dépôt privé Digital Workplace ; aucune nouvelle étude comparative ni nouveau Lab n'est ouvert. Les liens internes du dépôt privé ne sont pas reproduits.
- [DT-WATCH-20261222-01](https://github.com/opensource-enterprise-factory/osef-digital-twin-simulation-engineering/blob/watch/consolidation-20261221/technology-watch/2026/12/DT-WATCH-20261222-01.md) — Batfish (ab7dd5b1), DT-LAB-003.
- [DT-WATCH-20261222-02](https://github.com/opensource-enterprise-factory/osef-digital-twin-simulation-engineering/blob/watch/consolidation-20261221/technology-watch/2026/12/DT-WATCH-20261222-02.md) — Eclipse Kura (0a294774), DT-LAB-002.
- [DT-WATCH-20261222-03](https://github.com/opensource-enterprise-factory/osef-digital-twin-simulation-engineering/blob/watch/consolidation-20261221/technology-watch/2026/12/DT-WATCH-20261222-03.md) — Kafka KAFKA-21049 (4f214d37), DT-LAB-008.

Les six fiches ont été relues après écriture (quatre fichiers, comparaison exacte du contenu adapté). Relecture du 25/12 : la release Vaultwarden, les sept commits amont et les six fichiers LICENSE correspondant aux six fiches ont été consultés. Prix, versions stables contenant les commits, dépendances et résultats de recette restent à qualifier. Les notes de l'édition originale ont été conservées en dehors des références privées et des mentions historiques de publication adaptées. Total cumulé des fiches importées dans les deux PR : 24 (12 entreprise et 12 Digital Twin), non fusionnées.

### Fintech, Finance, Banking & Monétique — quatre références déjà publiées

- [#146](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/146) — [WATCH][FIN-20261223-01] Mojaloop 21.0.8 — intégrité des conversions FX et délais — ISSUE existante, non recopiée.
- [#147](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/147) — [WATCH][FIN-20261223-02] Hyperswitch v1.132.1 — proxy et chiffrement des connecteurs — ISSUE existante, non recopiée.
- [#148](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/148) — [WATCH][FIN-20261224-01] Formance Ledger RC.7 — compatibilité et migration — ISSUE existante, non recopiée.
- [#149](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/149) — [WATCH][FIN-20261224-02] Apache Fineract — QueryDSL, résultats SQL et cohérence du cache — ISSUE existante, non recopiée.

Le registre initial recensait 159 issues ; ces quatre références additionnelles portent le total documentaire à 163 issues recensées, et non 163 événements uniques.

### Audit paginé des issues publiques

Les 20 pages de 50 éléments maximum ont été parcourues en date du 25/12. Chaque dépôt se termine par une page de moins de 50 éléments ; 790 URL distinctes au total, y compris 91 PR et 699 issues. Le rapprochement des titres WATCH/VEILLE/FIN/BIZ/COMP datés a ajouté les quatre références ci-dessus. Les résultats ne garantissent pas l'identification de signaux dont le titre est atypique, ni l'exhaustivité des fichiers sur toutes les branches.

| Dépôt | Pages | Issues | PR |
|---|---:|---:|---:|
| osef-tech-intelligence | 10 | 465 | 13 |
| osef-open-source-payment-banking-labs | 3 | 114 | 35 |
| osef-compliance-engineering | 2 | 66 | 16 |
| osef-ai-engineering | 2 | 46 | 14 |
| osef-digital-investigation-engineering | 1 | 8 | 8 |
| osef-circular-electronics-engineering | 1 | 0 | 3 |
| osef-digital-twin-simulation-engineering | 1 | 0 | 2 |

COMP-20261215-03 à 12 : aucune issue correspondante n'a été identifiée lors de cet inventaire public et aucune fiche source n'a été retrouvée par recherche de titre dans les fichiers sauvegardés. Ne pas fabriquer de contenu manquant. Inventaire des branches historiques et dépôts privés à traiter séparément. Aucun prix, SLA, Lab, Meetup ou SKU modifié, aucune fusion.
