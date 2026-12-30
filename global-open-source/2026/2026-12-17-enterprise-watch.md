# OSEF — Veille Open Source d’entreprise — 17 décembre 2026

Trois fiches sources consolidées, chacune conservée ci-dessous. Import documentaire du 21/12/2026 ; les vérifications mentionnées sont celles de l'édition originale, et les sources doivent être revues avant qualification. Ni recette ni déploiement ni offre nouvelle ne sont confirmés. Les Labs et offres évoqués restent des propositions à rattacher aux références existantes.

## Fiche source : OSEF-WATCH-20261217-ZULIP

### OSEF-WATCH-20261217 — Zulip Server 13.5 · maintenir une messagerie auto-hébergée

**Statut proposé** — Opérer la mise à jour des installations concernées après contrôle de la sauvegarde. Recette à exécuter.  
**Vérification** — 17 décembre 2026. Publications upstream le 11 décembre.  
**Dépôt proposé** — Index dans `osef-tech-intelligence`, fiche dans `osef-essentiel-digital-workplace`.

## Besoin et preuve

Maintenir la messagerie et l’historique d’équipe pendant une mise à jour de sécurité. Les versions 13.5 et 12.7 remplacent la bibliothèque JSON `orjson` par le fork correctif `meteorjson`. La maintenance de 12.x fait l’objet d’un rétroportage exceptionnel. L’éditeur indique que 11.x et les versions antérieures ont quitté le support. Zulip déclare avoir appliqué les améliorations à son Cloud, sans fournir dans l’annonce une preuve de déploiement d’un parc tiers. [Annonce 13.5](https://blog.zulip.com/2026/12/11/zulip-server-13-5-security-release/) · [Annonce 12.7](https://blog.zulip.com/2026/12/11/zulip-server-12-7-security-release/)

## Édition, maturité et limites

Serveur auto-hébergé sous Apache-2.0 aux tags 13.5 et 12.7. Le serveur auto-hébergé conserve les fonctions du produit d’après la grille officielle. Les plans Business et Enterprise ajoutent notamment une assistance commerciale pour les mises à niveau, et les offres Cloud proposent un hébergement. Confirmer les coûts, la capacité de l’équipe à exploiter PostgreSQL et Redis et les conditions d’assistance. Vérifier séparément les licences des dépendances livrées. [LICENSE 13.5](https://github.com/zulip/zulip/blob/13.5/LICENSE) · [LICENSE 12.7](https://github.com/zulip/zulip/blob/12.7/LICENSE) · [Plans](https://zulip.com/plans/) · [Prérequis](https://zulip.readthedocs.io/en/stable/production/requirements.html)

## Ce qui change

Inventorier les versions et l’exposition selon l’avis upstream. Cibler 13.5. Utiliser 12.7 comme étape si la migration de 12.x ne peut pas être achevée immédiatement. Pour 11.x et antérieures, préparer le passage vers une branche maintenue. [Avis de maintenance](https://blog.zulip.com/2026/12/11/zulip-server-12-7-security-release/)

## Intérêt pour l’Afrique francophone

Pour une ESN exploitant plusieurs espaces d’équipe, prévoir une fenêtre de mise à jour avec accès aux paquets, sauvegardes restaurables et appui de l’équipe IAM. Mesurer le temps de synchronisation après reconnexion mobile depuis le réseau du pilote.

## Action OSEF

**OPERATE**. Livrer une procédure d’inventaire, un calendrier de migration, une checklist pour l’éditeur SSO et un procès-verbal de restauration. Le support commercial, si requis, fait partie du chiffrage d’exploitation.

## Lab à construire

**Objectif** — Vérifier la continuité fonctionnelle d’un serveur d’essai lors de la mise à jour.  
**Prérequis** — Hôte pris en charge, sauvegarde comprenant l’état applicatif et les pièces jointes, comptes fictifs, une intégration webhook et un fournisseur SSO de test si le parc en utilise.  
**Étapes** — Sauvegarder, restaurer sur un hôte isolé, appliquer la mise à jour officielle, vérifier l’authentification et les droits, rechercher des messages, contrôler les pièces jointes et les webhooks ordinaires, puis mesurer une reconnexion en débit limité.  
**Succès** — Les cas fonctionnels et la restauration réussissent dans la fenêtre convenue. La version installée, le résultat de contrôle de la dépendance et les écarts de temps sont consignés. [Guide de sauvegarde et restauration](https://zulip.readthedocs.io/en/stable/production/export-and-import.html)

## Meetup afférent

**Une messagerie redémarrée, puis restaurée**. Démonstration de 30 minutes pour administrateurs workplace, ESN et responsables IAM. Restaurer une copie de test, ouvrir une session et vérifier historique, pièces jointes et notifications.

## Piste upstream

Remonter, si une lacune est constatée en recette, une amélioration du guide de mise à jour ou de restauration via la communauté de développement que l’avis officiel indique. [Avis upstream et canal communautaire](https://blog.zulip.com/2026/12/11/zulip-server-13-5-security-release/)

---

## Fiche source : OSEF-WATCH-20261217-PATRONI

### OSEF-WATCH-20261217 — Patroni 5.0.0 · choisir le comportement de PostgreSQL entre deux sites

**Statut proposé** — Tester. Recette à exécuter.  
**Vérification** — 17 décembre 2026. Publication upstream le 16 décembre.  
**Dépôt proposé** — `osef-tech-intelligence` comme entrée transversale, avec rattachement au chantier de haute disponibilité PostgreSQL choisi par OSEF.

## Besoin et preuve

Choisir où bascule une base PostgreSQL et déterminer dans quelles conditions les écritures continuent en cas de coupure entre sites. Patroni 5.0.0 ajoute la préférence de site au clonage et au basculement, ainsi que des politiques de sélection des réplicas synchrones entre sites. La préférence de basculement est conditionnelle à l’éligibilité des candidats. En mode synchrone strict, le repli générique disparaît. Les automatisations lisant l’état de promotion doivent tenir compte de la valeur transitoire `promoted`. [Annonce datée](https://www.postgresql.org/about/news/patroni-500-released-3494/) · [Notes de version](https://patroni.github.io/latest/releases.html#version-5-0-0) · [Documentation multisite](https://patroni.github.io/latest/ha_multi_dc.html)

## Édition, maturité et limites

Patroni upstream 5.0.0 est sous MIT, vérifié au tag. Les composants PostgreSQL et de coordination ont leurs propres versions, licences et modalités de support. Les fonctions examinées figurent dans la version upstream. Support contractuel, coûts locaux, gains de latence et déploiement exact de cette version en production à confirmer. Candidat à la production après recette, avec charge et réseau représentatifs. [LICENSE au tag](https://github.com/patroni/patroni/blob/v5.0.0/LICENSE)

## Ce qui change

Mettre à jour tous les membres avant d’activer `site`, puis redémarrer les membres concernés par l’ajout du paramètre. Vérifier les consommateurs de l’API et les slots logiques sur PostgreSQL 17+ lorsqu’ils font partie du périmètre. Une stratégie stricte peut suspendre les validations d’écriture si aucune réplique admissible ne répond. [Notes de mise à jour](https://patroni.github.io/latest/releases.html#version-5-0-0)

## Intérêt pour l’Afrique francophone

Pour un hébergeur ou une DSI disposant de deux sites, mesurer le compromis entre latence des transactions et continuité. Avant de chiffrer, relever la latence et la gigue sur les liens réellement disponibles, le coût de la capacité de secours et la couverture d’astreinte. Vérifier la disponibilité d’un troisième domaine indépendant pour le quorum de coordination.

## Action OSEF

**BUILD**, puis **OPERATE** après recette. Livrer une matrice de panne, un tableau RPO/RTO et latence p95, des preuves sur les transactions acquittées, et un guide de migration et restauration. Faire relire la matrice par les équipes DBA et réseau.

## Lab à construire

**Objectif** — Reproduire le comportement d’un cluster multisite lors d’une panne du primaire et d’une coupure du lien.  
**Prérequis** — PostgreSQL compatible, Patroni 5.0.0, DCS à quorum indépendant des deux sites de données, sauvegarde restaurable, client SQL instrumenté et charge synthétique.  
**Étapes** — Comparer les politiques de réplica local et distant. Mesurer les écritures en régime nominal. Simuler la perte de site et une partition, puis rétablir la liaison. Vérifier l’unicité du primaire et exercer la restauration isolée.  
**Succès** — Un seul primaire accepte les écritures. Les transactions acquittées, délais de rétablissement et temps de blocage respectent les seuils convenus pour la politique retenue.

## Meetup afférent

**Perdre un site sans perdre le fil des transactions**. Démonstration de 40 minutes pour DBA, SRE et cloud providers. Comparer sur le même scénario la latence d’écriture, le choix du primaire et le rétablissement selon la politique synchrone.

## Piste upstream

Si la recette révèle une ambiguïté reproductible, proposer une amélioration de la documentation multisite avec les observations et la topologie simplifiée. [Guide de contribution](https://patroni.github.io/latest/CONTRIBUTING.html)

---

## Fiche source : OSEF-WATCH-20261217-MOJALOOP

### OSEF-WATCH-20261217 — Mojaloop central-ledger 21.0.5 · confirmations des paiements par lot

**Statut proposé** — Tester en environnement isolé. Recette à exécuter.  
**Vérification** — 17 décembre 2026. Publication upstream le 16 décembre.  
**Dépôt proposé** — Index dans `osef-tech-intelligence`, fiche dans `osef-open-source-payment-banking-labs`, extension du [Lab Finance #44](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/44).

## Besoin et preuve

Un opérateur de paiement doit rapprocher l’état final d’un lot entre le hub, le participant payeur et le participant bénéficiaire. Le ticket amont décrit une régression observée à partir de central-ledger 20.1.0 sur les chemins de finalisation, d’annulation et d’expiration. Les états internes évoluaient, avec absence de notification finale aux deux parties. La version 21.0.5 rétablit cet envoi et actualise le SBOM. Le tag couvre le composant central-ledger sous Apache-2.0. Il faut vérifier séparément les licences et les versions du chart, des adaptateurs et des services déployés. [Release v21.0.5](https://github.com/mojaloop/central-ledger/releases/tag/v21.0.5) · [Ticket amont #4664](https://github.com/mojaloop/project/issues/4664) · [LICENSE au tag](https://github.com/mojaloop/central-ledger/blob/v21.0.5/LICENSE.md)

## Maturité et limites

Correctif stable du composant, candidat à la production après validation de l’ensemble déployé. Aucun déploiement de ce tag, résultat de recette, SLA ou coût local n'a été confirmé. Choisir un chart compatible et relever les versions des adaptateurs DFSP et des dépendances de stockage et de transport. Examiner les conditions de mise à niveau et de restauration avant de changer l’image ou le schéma. [Documentation de déploiement](https://docs.mojaloop.io/technical/technical/deployment-guide/)

## Ce qui change

Faire vérifier les notifications de lot aux deux parties en plus de l’état interne du hub. Le changement doit être qualifié sur une matrice explicite de statuts et dans le périmètre des gestionnaires bulk activés. [Release v21.0.5](https://github.com/mojaloop/central-ledger/releases/tag/v21.0.5)

## Intérêt pour l’Afrique francophone

Dans un bac à sable bancaire ou fintech, simuler un lien instable et rapprocher les statuts sur les trois parties. Cela permet d’évaluer le coût de support d’une confirmation manquante et de documenter la reprise sans supposer l’usage de Mojaloop dans un réseau donné.

## Action OSEF

**BUILD**, puis **OPERATE** si la recette passe. Livrer des collections synthétiques et un guide de rapprochement avec identifiants de corrélation, contrôle de l’idempotence métier, surveillance des notifications manquantes et procédure de retour à un environnement restauré.

## Lab à construire

**Objectif** — Valider la visibilité de l’état final d’un lot.  
**Prérequis** — Cluster isolé, Helm/chart compatibles, Mojaloop Testing Toolkit et deux DFSP simulés, données synthétiques.  
**Étapes** — Figer les versions et seuils de délai. Rejouer un lot accepté, un lot annulé et un lot expiré sur la référence puis sur le candidat. Simuler le rejeu dans le bac à sable, rapprocher les notifications reçues et les écritures. Restaurer la référence dans une instance isolée.  
**Succès** — Pour chaque cas, les deux parties reçoivent dans le délai convenu un état métier cohérent avec celui du hub. Le rejeu conserve une seule écriture métier par transfert et les preuves révèlent les écarts de notification.

## Meetup afférent

**Quand un lot est terminé, qui le sait ?** Atelier de 35 minutes pour intégrateurs, exploitants de paiements et équipes support. Démonstration sur deux DFSP fictifs, avec rapprochement des états hub/payeur/bénéficiaire après une interruption simulée.

## Piste upstream

Si la recette établit un cas complémentaire, proposer une amélioration de la collection bulk ou de sa documentation via le [guide de contribution](https://docs.mojaloop.io/community/) en citant le [ticket #4664](https://github.com/mojaloop/project/issues/4664). Le [retour d’expérience YouthTechSG du 14 décembre](https://mojaloop.io/youthtechsg-2026/) documente séparément un parcours de mentorat et constitue une piste pour former de futurs contributeurs.
