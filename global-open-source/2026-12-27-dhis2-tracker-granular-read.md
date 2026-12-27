---
title: "OSEF-WATCH-20261227-DHIS2 — DHIS2 Tracker : contrôle de lecture fin"
stream: "global-open-source"
status: "draft"
published_at: "2026-12-23"
event_date: "2026-12-23"
verified_at: "2026-12-27"
source_url: "https://github.com/dhis2/dhis2-core/commit/1417a8f5dbc11ad71de2088c056d8b5c9bd296c9"
source_organization: "DHIS2 / HISP Centre, University of Oslo"
tags: ["dhis2","santé","tracker","iam"]
---

# OSEF-WATCH-20261227-DHIS2 — DHIS2 Tracker : contrôle de lecture fin

**Date de vérification :** 27/12/2026 | **Statut :** brouillon soumis à relecture via PR ; pas de fusion automatique | **Dépôt transversal :** [osef-tech-intelligence](https://github.com/opensource-enterprise-factory/osef-tech-intelligence).

- **Décision OSEF :** P1 — Tester en lab ; attendre tag stable. ADVISE / BUILD.
- **Clé de déduplication :** `DHIS2/1417a8f5dbc11ad71de2088c056d8b5c9bd296c9/granular-read`.
- **Période de veille :** 26/12 08:43 → 27/12 08:43 UTC ; extension au 20/12 08:43 UTC.
- **Statut :** DOCUMENTED (brouillon GitHub) / NOT_RUN / NOT_SOLD. Labs et Meetups à valider ; aucun résultat ni engagement présumé.
- **Déduplication :** contrôles ciblés des issues/PR, fichiers existants et recherche code de l'organisation ; veilles spécialisées complètes pas toutes accessibles.

**Identifiant :** WATCH-20261227-DHIS2. **Famille :** santé numérique, données sectorielles, IAM. **Besoin métier :** contrôler l'accès à chaque entité suivie (patient/bénéficiaire) au-delà du rôle applicatif usuel.

## Faits vérifiés et sources primaires

Commit [1417a8f5dbc11ad71de2088c056d8b5c9bd296c9](https://github.com/dhis2/dhis2-core/commit/1417a8f5dbc11ad71de2088c056d8b5c9bd296c9), 23/12 09:24. Le contrôle de lecture additionnel est derrière une option désactivée par défaut. Il s'applique aux non-superusers selon les droits par entité (utilisateur, groupe, public) tout en conservant les contrôles existants. Autorité F_MANAGE_TRACKER_GRANULAR_ACCESS pour gérer ces droits ; champ PostgreSQL de permissions vide par défaut, donc pas d'accord explicite par ce mécanisme. Migration créant un index GIN ; le commentaire upstream avertit du risque de blocage des écritures sur grosses tables et suggère de préparer l'index de manière concurrente dans une opération maîtrisée si nécessaire. Les contrôles d'écriture/suppression propres à ce nouveau mécanisme sont explicitement à venir (DHIS2-22718). [PR upstream #26719](https://github.com/dhis2/dhis2-core/pull/26719), [pom de la révision](https://github.com/dhis2/dhis2-core/blob/1417a8f5dbc11ad71de2088c056d8b5c9bd296c9/dhis-2/pom.xml) : 2.44-SNAPSHOT ; [LICENSE à la révision](https://github.com/dhis2/dhis2-core/blob/1417a8f5dbc11ad71de2088c056d8b5c9bd296c9/LICENSE) BSD-3-Clause. [Documentation](https://docs.dhis2.org/), [HISP network](https://dhis2.org/hisp-network/), [DHIS2 Academy](https://dhis2.org/academy/). Différent des commits DHIS2 du 22/12 dans le registre historique.

## Maturité, édition et limites

Pilote (fonction en développement, opt-in) ; DHIS2 est un projet établi, mais pas de production documentée pour cette fonctionnalité. Le code étudié est dans Core libre ; hébergement, accompagnement et support des partenaires ne sont pas inclus dans cette licence. Aucun tarif de support local ni benchmark vérifié. Dépendances : Java/runtime selon version, PostgreSQL, migrations, règles d'organisation, API Tracker, rôles, groupes/autorités, applications clientes et sauvegarde. Ne pas assimiler ce contrôle de lecture à une conformité réglementaire ou à un chiffrement.

## 1. Ce qui change

Possibilité de définir des droits de lecture à l'échelle des entités suivies, optionnelle et en complément des autorisations habituelles. Un déploiement exige le peuplement préalable des droits, une vérification des endpoints et la préparation de la migration. Restrictions d'écriture/suppression non garanties par ce changement.

## 2. Intérêt pour l'Afrique francophone

Piste concrète pour les réseaux de santé et programmes de suivi multi-organisations, où les données sensibles doivent être accessibles au strict périmètre requis. Le réseau HISP et les formations DHIS2 sont des points d'appui à examiner, pas une certification automatique de conformité locale. Prévoir hébergement local ou conforme à la gouvernance, compétences PostgreSQL, supervision et procédures de secours pour sites intermittents.

## 3. Action OSEF

ADVISE : cartographie des droits de lecture Tracker et analyse d'impact de migration ; BUILD : matrice de tests et runbook clone/rollback. Rattachement transversal à osef-tech-intelligence et au registre data ; aucun dépôt sectoriel santé OSEF dédié confirmé. Piste commerciale hypothétique : qualification des droits et accompagnement d'une équipe santé/HISP, sans prospect contacté ni affirmation d'éligibilité.

## 4. Lab à construire

« Tracker — cloisonnement par entité ». Objectif : vérifier le refus/autorisation en lecture pour plusieurs organisations sur données exclusivement fictives. Prérequis : clone DHIS2 et DB PostgreSQL synthétique, rôles standard/superuser, groupes, couples utilisateur-entité, option désactivée puis activée, sauvegarde ; environnement isolé. Étapes : définir les cas d'accès attendus, peupler les permissions, mesurer la migration et son impact sur écritures, tester option off/on, listes/détails/relations/API/exports et groupes/public/absence de grant/superuser, contrôler que les accès historiques autorisés restent conformes, tester restauration. Critère proposé : 100 % des cas de lecture attendus concordent, aucun accès non autorisé dans les scénarios définis, durée de migration mesurée et procédure de retour testée ; documenter explicitement la non-couverture de l'écriture/suppression par cette fonction nouvelle.

## 5. Meetup afférent

« Gouvernance des données de santé : qui peut lire quoi dans DHIS2 Tracker ? ». Responsables SI santé, data stewards, DSI secteur public, ingénieurs ; 60–75 min, démonstration sur bénéficiaires fictifs avec deux groupes, contrôle d'accès et plan de migration. Aucune donnée réelle.

## Opportunité de contribution Open Source

 [PR #26719](https://github.com/dhis2/dhis2-core/pull/26719) et TODO DHIS2-22718 dans le code. Proposer retour documenté sur migration/lecture ou cas de tests manquant après vérification ; ne pas promettre une correction ni ouvrir de ticket sans validation.

## Réserves et éléments non confirmés

**Contrôle avant publication :** déduplication par projet/révision/événement, relecture des sources et rattachements, PR-only, aucune fusion automatique. Les Labs/Meetups sont des propositions.
