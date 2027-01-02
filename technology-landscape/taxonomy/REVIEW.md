# WP02 — Dossier de recette et décisions ouvertes

> Issue [#499](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/499), v0.2.0-proposal, 2027-01-02. Revue documentaire de préparation, pas approbation humaine ni adoption officielle.

## Prérequis et sources internes (publiques)
- [PR WP01 #511](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/pull/511) : fusion documentaire confirmée dans main, commit `90ee8e0613f71084d46d35d3c239cf04097e4520`. Six fichiers relus dans main; leurs blobs correspondent à la version relue sur la PR. L'issue #498 reste ouverte, aucune approbation humaine indépendante ni adoption officielle confirmée.
- [Taxonomie initiale](../README.md), blob avant WP02 `870519a04d4cafd86648f15bdf5d464daf1a62a1`, 30 branches, six familles et horizons.
- [Charte FR](../governance/CHARTER.fr.md), [EN](../governance/CHARTER.en.md), [RACI](../governance/BRANCH-GOVERNANCE.md), [playbook](../governance/DECISION-PLAYBOOK.md) : identifiants stables, revue, confidentialité, changements C2.
- [Matrice de couverture](../PORTFOLIO-MATRIX.md) : ne pas confondre classement et preuves de couverture. [Chantiers](../WORK-PACKAGES.md) : WP02 dépend de WP01, WP04/05/06/08/11 restent distincts.
- [Sources primaires](SOURCES.md) : 32 publications/index officiels consultés, ciblage explicite; source et date, type et portée. Ni texte normatif intégral payant audité ni conformité déclarée.

## Recette de structure (préparation)
| Test | Résultat mesuré avant publication de la PR | Attendu en relecture |
|---|---|---|
| T01 | 30 IDs uniques et noms anglais/horizons identiques à la base | Aucun renommage canonique |
| T02 | 6 familles × 5 branches; horizons 15/9/6 | Aucun changement de périmètre principal |
| T03 | 150 IDs uniques, 5 par branche, 150 parents/familles valides | Pas d'ID orphelin ou recyclé |
| T04 | 150 libellés FR et EN distincts; catégorie FR/EN, cas et compétence complétés | Contrôler la pertinence sémantique, corriger doublons conceptuels |
| T05 | 33 codes compétences, toutes références valides | WP08 approfondira, aucun titre attribué |
| T06 | 32 IDs de sources distincts, 30 branches avec au moins une référence; 66 sous-domaines reliés; 84 à qualifier WP05 | Vérifier portée et édition, ajouter preuves utiles, aucune conformité déduite |
| T07 | 150 lignes dans la vue Markdown, cohérence avec CSV à vérifier après écriture | Vérifier import/parsing, liens, contenu et PR |
| T08 | 8 cas hypothétiques de classement, frontières explicites pour 30 branches | Faire jouer les cas par un pair indépendant et traiter les désaccords |
| T09 | Aucune URL de dépôt privé dans les nouveaux livrables; données génériques/synthétiques | Relecture indépendante du diff et de la confidentialité |
| T10 | Recherche de PR WP02 sans doublon de livrable; #499 ouverte | Vérifier état post-PR, ne pas clôturer avant acceptation |

Les résultats sont des contrôles de structure de l'auteur. La relecture de fond FR/EN, la pertinence de toutes les correspondances, le test indépendant des cas et la revue humaine restent à effectuer. Les contrôles après écriture et PR seront tracés dans la PR.

## Choix et limites
- Granularité initiale de 5 sous-domaines par branche : choix de démarrage équilibré, pas exhaustivité universelle. Les extensions sont possibles suivant le protocole C2. Les frontières de certaines branches sont nécessairement transversales : rattachement unique principal et associations secondaires motivées.
- Le périmètre exact des produits, normes, versions, licences, fondations, preuves par dépôt, scénarios africains détaillés, certifications et offres est hors WP02. Les 84 sous-domaines sans correspondance directe restent à qualifier en WP05. Aucun résultat ou capacité industrielle inventé.
- Le catalogue est bilingue pour libellés et catégories; périmètres, cas et règles en français. Une traduction complète du texte de méthode pourra faire l'objet d'une proposition distincte si souhaitée.
- Autorité institutionnelle et rôles non pourvus; pas de nouvelle équipe, dépôt, offre ou activité opérationnelle. Aucun changement de statut des 30 branches ni des WP. WP01 fusionné ne signifie pas adopté.

## Charge NAWA proposée (16 h, non consommées ni affectées)
| Tâche | h indicatives |
|---|---:|
| Relecture WP01 et base, modèle et frontières | 2 |
| Décomposition des 30 branches et cas | 6 |
| Repérage des sources primaires et limites | 3 |
| Compétences et formats CSV/catalogue | 2 |
| Contrôles, relecture humaine et corrections | 3 |
| Total | 16 |

## GO / NO-GO documentaire
GO proposé seulement après contrôle de la PR, vérification des 30/150 IDs, absence de doublon non résolu et de données réservées, revue humaine indépendante de la structure et des frontières, résolution des retours et autorisation explicite de fusion. NO-GO si ID déplacé sans migration, source non vérifiable présentée comme preuve, conflit de classement non documenté, données réservées, relecture ou autorité manquante. La fusion documentaire reste distincte de l'adoption. Après fusion future, comparer les fichiers main et liens; aucune fusion automatique.
