# Taxonomie GOSTL v0.2.0-proposal — WP02

> [GOSTL-WP02 #499](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/499) · proposition documentaire, non adoptée, 2027-01-02.
> Référentiel extensible à couverture initiale des 30 branches; la structure est mondiale dans son intention, mais ne prétend pas inventorier exhaustivement toutes les technologies, normes ou initiatives du monde. Aucun nouveau dépôt, produit, offre, affectation, engagement, qualification ou adoption.

## Livrables
- [Catalogue lisible](CATALOGUE.md) : 30 branches, 150 sous-domaines et catégories technologiques, cas d'usage illustratifs, compétences et références ciblées.
- [Branches CSV](BRANCHES.csv) et [sous-domaines CSV](SUBDOMAINS.csv) : données canoniques de cette proposition, UTF-8, séparateur virgule, toutes les cellules entre guillemets; import tableur, portail, qualification. Le catalogue est une vue dérivée; mettre à jour les deux dans une même PR.
- [Sources primaires](SOURCES.md) : 32 références documentaires, nature et portée; pas audit normatif.
- [Familles de compétences](SKILL-FAMILIES.md) : 33 codes transverses, sans validation pédagogique.
- [Dossier de recette](REVIEW.md) : décision, contrôles, limites et critères d'acceptation.

## 1. Modèle de classement
Hiérarchie : famille F01–F06 (5 branches chacune) → branche GOSTL-01…GOSTL-30 (ID existant) → sous-domaine GOSTL-NN.MM (MM deux chiffres, 01–05 initialement). Un sous-domaine est une capacité ou un objet analytique stable, pas une technologie, entreprise, offre ou organisation. Catégories technologiques génériques regroupent les types d'outils ou protocoles; l'inventaire par technologie/version et les fiches qualifiées sont WP04. Cas d'usage = hypothèses d'exercice ou de besoins, pas projets réalisés. Les familles de compétences sont des tags transversaux; les références normatives sont des liens orientatifs.

Identité stable : préserver les six familles, noms anglais canoniques, 30 IDs et horizons de [v0.1.0](../README.md). Une traduction, un synonyme ou une correction orthographique ne crée pas un ID. Pour ajouter un sous-domaine, prendre le prochain numéro libre dans la branche; jamais recycler un identifiant retiré. Fusion/scission, remplacement ou transfert inter-branche : RFC/ADR C2 (WP01), cartographier anciens/nouveaux IDs, compatibilité, impact sur fiches/portefeuille et migration; conserver l'ancien en état DEPRECATED avec successeur(s) et date, pas de suppression silencieuse. Toute addition/révision demeure PROPOSED tant que non validée. Aucune migration de la matrice ou fiche existante par WP02.

## 2. Règles de rattachement et déduplication
1. Définir le besoin, capacité principale, objet, périmètre, version/édition et public visé avant classement.
2. Chercher fiche upstream/ID/titre/synonymes, branches, issues, Labs et offres existants; ne pas dupliquer les actifs. Une fiche canonique par objet upstream + édition/variante à qualifier, versions tracées. Les alias pointent vers la fiche, sans nouvelle fiche pour le seul synonyme.
3. Choisir une branche et un sous-domaine principaux cohérents avec la fonction dominante et le périmètre du profil; motiver par une phrase. Le même moteur générique peut être relié secondairement à des cas sectoriels. Un assemblage sectoriel a sa propre fiche d'architecture si périmètre distinct, référence les composants plutôt que recopier les fiches.
4. Rattacher liens secondaires par identifiants uniquement et justifier pertinence. Compter une fiche une fois selon sa branche principale; compter les associations secondaires séparément. Couverture D/P/U par branche reste distincte des sous-domaines, Q0–Q5 et maturité G0–G5.
5. Si hésitation réelle, marquer CLASSEMENT À REVOIR et conserver les options; FL/BS proposent, CO escalade suivant [WP01](../governance/DECISION-PLAYBOOK.md). Pas de réaffectation sans PR, revue indépendante et décision compétente. S'il manque l'autorité, différer.
6. Références : respecter confidentialité, date, disponibilité et droits. Aucun nom/URL/SHA de dépôt privé ni données personnelles dans ce dépôt. Une référence publique n'est pas une qualification de licence; logiciel OSI, matériel, données, standard, modèle à poids ouverts, source-available et propriétaire sont types distincts (WP04/05, Q2).
7. Technologies non classables : proposer une extension sous identifiant provisoire seulement dans l'issue/PR C2; ne pas créer une 31e branche sans processus formel. Remonter les exclusions comme écarts, sans forcer un classement.

## 3. Exemples de classement (hypothétiques, pas nouveaux inventaires)

| Objet / contexte | Principal | Secondaire candidat | Justification |
|---|---|---|---|
| Orchestration de conteneurs générique | GOSTL-02.02 | GOSTL-03.02, GOSTL-01.02 | La capacité dominante est l'orchestration, pas la livraison du code. |
| Pipeline de livraison avec scanner intégré | GOSTL-03.02 | GOSTL-03.04, GOSTL-08.03 | Le pipeline est l'objet; le scanner autonome aurait plutôt 08.03. |
| IAM fédéré réutilisable | GOSTL-10.01 | GOSTL-24.01 | Le service d'identité est transversal, contrairement à un registre citoyen. |
| Système agronomique exploitant capteurs | GOSTL-21.03 | GOSTL-16.02, GOSTL-23.03 | Le résultat attendu porte sur l'agriculture et l'eau, non le broker générique. |
| Simulateur de trafic urbain | GOSTL-27.02 | GOSTL-26.01, GOSTL-16.05 | Le résultat principal est l'analyse de mobilité. |
| Modèle de détection de fraude bancaire assemblé | GOSTL-15.01 | GOSTL-06.01, GOSTL-14.02 | Le contrôle antifraude est la finalité; le framework IA seul relève de 06. |
| Format de données cliniques | GOSTL-22.03 | GOSTL-07.04 | L'interopérabilité santé domine; aucune aptitude clinique implicite. |
| Registre comptable classique | GOSTL-14.01 | GOSTL-07.01 | Un ledger n'est pas forcément une blockchain. |

## 4. Interfaces avec autres chantiers
- WP03 : associer organisations et fondations primaires aux branches (aucune affiliation présumée).
- WP04 : inventaire technologique canonique, versions, types et preuves de Q0/Q1; remplacer les candidats génériques par fiches et qualification.
- WP05 : approfondir les références à la granularité utile, versions, licences, obligations, risques, tests; compléter « À qualifier ».
- WP06 : vérifier couverture documentaire dépôt par dépôt avec preuves et visibilité; ne pas réviser D/P/U sur le seul nombre de sous-domaines.
- WP07 : relier les Labs, Meetups et contributions existants sans prétendre à leur réalisation.
- WP08 : associer résultats observables, prérequis et preuves à University sans données privées; aucune certification implicite.
- WP09/10 : approfondir cas d'usage et hypothèses ADVISE/BUILD/OPERATE, pas de SKU automatique.
- WP11 : consommer CSV, valider schéma, afficher niveaux et sources; pas de publication externe automatique.
- WP12 : révision trimestrielle et évènementielle, indicateurs séparant objets catalogués et vérifiés.

## 5. Critères d'acceptation
30 IDs de branche existants et uniques; 150 nouveaux IDs de sous-domaines uniques et parents valides; 6 familles et horizons préservés; tous sous-domaines munis catégorie/cas/compétence; références ciblées ou mention « À qualifier »; 33 codes compétence résolus; 32 références publiques vérifiées quant à leur existence et portée générale; rattachements secondaires et frontières documentés; import CSV et liens valides; revue humaine indépendante puis décision de fusion séparée. Aucun transfert d'autorité ni adoption officielle.
