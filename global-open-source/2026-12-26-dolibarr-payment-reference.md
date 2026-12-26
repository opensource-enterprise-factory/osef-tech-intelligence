---
title: "OSEF-WATCH-20261226-DOLIBARR — Dolibarr b629f652 : intégrité des références de paiement"
stream: "global-open-source"
status: "draft"
published_at: "2026-12-25"
event_date: "2026-12-25"
verified_at: "2026-12-26"
source_url: "https://github.com/Dolibarr/dolibarr/commit/b629f6520353245ab63042efbc882f71284cef92"
source_organization: "Dolibarr"
tags: ["dolibarr","erp","integrite"]
---

# OSEF-WATCH-20261226-DOLIBARR — Dolibarr b629f652 : intégrité des références de paiement

- Date de qualification : 26/12/2026
- Famille : ERP / finance
- État : brouillon soumis à relecture GitHub ; non fusionné
- Décision : P1 tester migration clone
- Clé de déduplication proposée : `Dolibarr/b629f6520353245ab63042efbc882f71284cef92/payment-ref`
- Point d'entrée : [osef-tech-intelligence](https://github.com/opensource-enterprise-factory/osef-tech-intelligence)
- Rattachement métier à vérifier : Dépôt ERP dédié non confirmé
- Fenêtre prioritaire : 25/12 08:54–26/12 08:54 UTC ; extension au 19/12 08:54 UTC.
- Référentiel accessible : bulletin du 22/12 ; éditions 23–25 non retrouvées et veilles du jour non intégralement accessibles. Pas de garantie de déduplication totale ; les sources sont celles de l'événement, pas un déploiement OSEF.

## Faits et sources primaires — Dolibarr — unicité des références de paiement à la migration

- **Besoin métier :** réconcilier les encaissements et conserver des références de paiement non ambiguës dans un ERP multi-entités.
- **Fait daté :** commit b629f6520353245ab63042efbc882f71284cef92, fusion le 25/12/2026 23:01:01 UTC ; migration 24→25 renseigne les références absentes avec l'identifiant, corrige certains doublons en suffixant des caractères b à h, puis impose une contrainte unique (ref, entity). La stabilité du jeu de données migré doit être vérifiée, surtout avec grands groupes de doublons et collisions de suffixes.
- **Preuves :** [commit et diff SQL](https://github.com/Dolibarr/dolibarr/commit/b629f6520353245ab63042efbc882f71284cef92), [COPYING à la révision](https://github.com/Dolibarr/dolibarr/blob/b629f6520353245ab63042efbc882f71284cef92/COPYING), [PR #44839](https://github.com/Dolibarr/dolibarr/pull/44839), [issue #38627](https://github.com/Dolibarr/dolibarr/issues/38627), [distribution officielle](https://sourceforge.net/projects/dolibarr/files/Dolibarr%20ERP-CRM/), [guide upgrade](https://wiki.dolibarr.org/index.php?title=Installation_-_Upgrade).
- **Licence / édition :** cœur communautaire GPL-3.0-or-later selon en-tête SQL et COPYING ; modules tiers du marketplace et hébergement/support séparés, vérifier licence de chaque module. Aucun supplément payant identifié pour la contrainte de ce commit. Version sémantique exacte non confirmée, script 24→25 sur branche de développement. Version 24.0.4 référencée le 25/11, antérieure au signal.
- **Maturité / limites :** pilote uniquement, tag stable incluant ce commit non confirmé. Une contrainte unique n'est ni une idempotence métier ni une garantie contre le double paiement. Dépendances PHP/base SQL, version et compatibilité du moteur (MySQL/MariaDB/PostgreSQL selon installation), extensions, sauvegarde de base/documents/conf. Export table de correspondance avant/après et audit des références externes indispensables ; ne modifier aucune facture réelle pour tester. Coût support/migration non confirmé.

## 1. Ce qui change
 L'intégrité des références devient une contrainte de données, plutôt qu'une simple convention de nommage ; la migration elle-même exige une recette de qualité des données.

## 2. Intérêt pour l’Afrique francophone
 Les PME multi-sites, commerces et intégrateurs utilisant des rapprochements de virements/mobile money peuvent évaluer une meilleure traçabilité. Hypothèse, pas de connecteur mobile money validé. Tester les écritures hors ligne et réimportations après coupure : l'unicité seule ne les sécurise pas.

## 3. Action OSEF
 ADVISE : audit intégrité des références et cartographie des systèmes externes. BUILD : jeu de tests de migration et plan de réconciliation. OPERATE : sauvegarde, fenêtre contrôlée, procédure de rollback et rapprochement post-upgrade ; attendre une version stable appropriée.

## 4. Lab à construire
 Prérequis : deux instances de test dont une version 24, commit cible sur clone isolé, DB et client PHP supportés, dataset fictif avec refs vides, doublons dans une entité, même ref dans deux entités, cas de suffixe déjà occupé, plusieurs doublons, montant/devise/mode de paiement. Étapes : exporter mapping et totaux, sauvegarder DB/documents/conf, migrer clone, comparer contraintes et échecs, tenter deux écritures concurrentes, contrôler rapprochement, restaurer intégralement la sauvegarde. Succès : zéro doublon résiduel par entité dans jeu supporté ou échec maîtrisé avant usage, totaux inchangés, trace old/new validée, restauration démontrée. Traiter toute collision avant recommandation.

## 5. Meetup afférent
 « ERP open source : une référence de paiement fiable, un rapprochement fiable ? » — DAF, intégrateurs ERP, DBA, DSI ; 45 min atelier ; démontrer migration d'une copie fictive, contrainte et rapport avant/après. Piste upstream vérifiable : [issue #38627](https://github.com/Dolibarr/dolibarr/issues/38627), [PR #44839](https://github.com/Dolibarr/dolibarr/pull/44839) ; proposer un test de migration sur cas limites si non couvert, sans données réelles.


## Critères de validation avant PR

- [ ] Revalider le tag/commit, la licence, les composants et l'état de support.
- [ ] Dédupliquer les WATCH par projet/version/événement et rechercher les Labs/Meetups existants.
- [ ] Définir périmètre, profils, charge et coût de lab ; aucune charge ni marge approuvée.
- [ ] Produire résultats reproductibles, rapport de limites et plan de retour arrière.
- [ ] Relecture ADVISE puis BUILD/OPERATE ; publication uniquement après validation explicite, PR-only.

## Relecture préalable à la soumission — 26/12/2026

SHA, date, diff SQL MySQL de migration 24→25, index unique et licence GPL-3.0-or-later (en-tête du SQL) vérifiés dans GitHub. Aucun tag de livraison contenant le commit confirmé.

Recherche de doublons : aucune correspondance exacte trouvée dans les issues accessibles de l’organisation ni dans les fichiers du dépôt transversal recherchés ; les éditions et branches non indexées ne sont pas garanties couvertes. Les autres liens et hypothèses restent soumis à la relecture technique. Les labs et meetups ci-dessus sont des propositions, non des tickets nouveaux ni des travaux réalisés.
