---
title: "OSEF-WATCH-20261227-SEATUNNEL — Apache SeaTunnel : complétude JDBC"
stream: "global-open-source"
status: "draft"
published_at: "2026-12-26"
event_date: "2026-12-26"
verified_at: "2026-12-27"
source_url: "https://github.com/apache/seatunnel/commit/bc99d10c841a5a40d71676b31868e45d3894b3c6"
source_organization: "Apache Software Foundation / Apache SeaTunnel"
tags: ["seatunnel","jdbc","data","qualité"]
---

# OSEF-WATCH-20261227-SEATUNNEL — Apache SeaTunnel : complétude JDBC

**Date de vérification :** 27/12/2026 | **Statut :** brouillon soumis à relecture via PR ; pas de fusion automatique | **Dépôt transversal :** [osef-tech-intelligence](https://github.com/opensource-enterprise-factory/osef-tech-intelligence).

- **Décision OSEF :** P1 — Tester en lab ; attendre tag stable. ADVISE / BUILD.
- **Clé de déduplication :** `SeaTunnel/bc99d10c841a5a40d71676b31868e45d3894b3c6/JDBC-null`.
- **Période de veille :** 26/12 08:43 → 27/12 08:43 UTC ; extension au 20/12 08:43 UTC.
- **Statut :** DOCUMENTED (brouillon GitHub) / NOT_RUN / NOT_SOLD. Labs et Meetups à valider ; aucun résultat ni engagement présumé.
- **Déduplication :** contrôles ciblés des issues/PR, fichiers existants et recherche code de l'organisation ; veilles spécialisées complètes pas toutes accessibles.

**Identifiant :** WATCH-20261227-SEATUNNEL. **Famille :** data integration, ETL/ELT, qualité. **Besoin métier :** prévenir un transfert incomplet d'une source JDBC partitionnée, en particulier pour les réconciliations financières et les référentiels.

## Faits vérifiés et sources primaires

Commit [bc99d10c841a5a40d71676b31868e45d3894b3c6](https://github.com/apache/seatunnel/commit/bc99d10c841a5a40d71676b31868e45d3894b3c6), 26/12 16:59:53. Le premier split dynamique intègre le cas où la colonne de partition est NULL ; tests de génération de SQL PostgreSQL et tests de lecture de lignes SQLite avec filtres et identifiants. Ce n'est pas le même changement que la dernière fiche SeaTunnel de l'édition 20/12 ([WATCH #475](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/475), autre événement : reprise du connecteur Typesense, commit 10b529d). [pom.xml de la révision](https://github.com/apache/seatunnel/blob/bc99d10c841a5a40d71676b31868e45d3894b3c6/pom.xml) : 3.1.1-SNAPSHOT, cible Java 11 ; [LICENSE à la révision](https://github.com/apache/seatunnel/blob/bc99d10c841a5a40d71676b31868e45d3894b3c6/LICENSE) Apache-2.0. [PR upstream #13312](https://github.com/apache/seatunnel/pull/13312), [documentation JDBC 3.1.0](https://seatunnel.apache.org/docs/3.1.0/connectors/source/Jdbc/), [changements incompatibles](https://seatunnel.apache.org/docs/introduction/concepts/incompatible-changes/). Les règles de sélection automatique d'index/colonnes nullable décrites ailleurs ne sont pas assimilées à ce correctif ; vérifier le mode effectivement configuré.

## Maturité, édition et limites

Pilote sur commit de développement, pas de tag stable contenant ce correctif confirmé. Maintenu par Apache ; aucun support commercial ni coût confirmé pour cette révision. Le code concerné n'est pas un module payant identifié. Dépendances : JVM supportée, moteur SeaTunnel et connecteur JDBC, pilote DB, source/target, droits de lecture, réseau. La consistance du snapshot dépend de la base, de l'isolement et du mode d'intégration ; la correction ne garantit pas l'exactly-once ni la qualité des autres connecteurs.

## 1. Ce qui change

Le split initial traite les lignes à clé NULL dans le chemin testé. Un transfert apparemment réussi peut autrement ne pas être complet si ce chemin est concerné. Préférer l'audit de complétude aux seuls compteurs de jobs réussis.

## 2. Intérêt pour l'Afrique francophone

Les équipes data de banques, fintechs, administrations et PME peuvent prioriser la fiabilité des reprises et des synchronisations quand une fenêtre réseau est courte ou que les traitements s'exécutent de nuit. Les économies éventuelles restent une hypothèse à mesurer sur leurs propres données.

## 3. Action OSEF

BUILD : matrice de régression JDBC, script de rapprochement source/staging/cible et guide de qualification avant upgrade. Proposer extension, sans nouveau Lab par défaut, des [travaux COSS #318 — NiFi](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/318), [meetup #320](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/320) et de l'[offre data #309](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/309). ADVISE : cartographier les jobs partitionnés et qualifier l'impact réel ; ne recharger que les jeux avérés incomplets après plan de réconciliation.

## 4. Lab à construire

« JDBC completeness contract ». Objectif : prouver l'exhaustivité d'une ingestion sur clé partitionnée nullable. Prérequis : PostgreSQL de test, SeaTunnel baseline et build isolé du SHA, JDBC driver, tables synthétiques avec NULL, valeurs limites, doublons métier, filtres et lots ; cible staging, script de rapprochement. Étapes : générer un référentiel source, exécuter baseline puis candidat en mode partition dynamique, comparer nombre de lignes, clés, NULL et checksum métier, répéter avec filtrage, simuler interruption réseau bénigne puis reprise, tester idempotence et restauration de la cible staging avant promotion. Critère proposé : écarts source/cible justifiés à 100 %, aucune omission des NULL ni duplication inattendue sur corpus, scripts reproductibles et trace de reprise. Ne pas utiliser un build SNAPSHOT en production sans politique d'exception.

## 5. Meetup afférent

« Mon pipeline est vert : mes données sont-elles complètes ? ». DSI data, DBA, ingénieurs ETL et métiers de réconciliation ; 60 min avec démonstration source → split → staging → contrôles, comparaison baseline/candidat sur données synthétiques. Rattacher si pertinent au meetup COSS existant #320.

## Opportunité de contribution Open Source

 [PR #13312](https://github.com/apache/seatunnel/pull/13312). Proposition de contribuer un cas de régression multi-SGBD si une lacune reproductible et non déjà couverte est confirmée ; relire les tests existants avant PR.

## Réserves et éléments non confirmés

**Contrôle avant publication :** déduplication par projet/révision/événement, relecture des sources et rattachements, PR-only, aucune fusion automatique. Les Labs/Meetups sont des propositions.
