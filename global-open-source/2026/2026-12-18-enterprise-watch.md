# OSEF — Veille Open Source d’entreprise — 18 décembre 2026

Trois fiches sources consolidées, chacune conservée ci-dessous. Import documentaire du 21/12/2026 ; les vérifications mentionnées sont celles de l'édition originale, et les sources doivent être revues avant qualification. Ni recette ni déploiement ni offre nouvelle ne sont confirmés. Les Labs et offres évoqués restent des propositions à rattacher aux références existantes.

## Fiche source : OSEF-WATCH-20261218-NIST-IR8536

### OSEF WATCH · NIST IR 8536 — relier des preuves de traçabilité industrielle

**Signal** — Publication de l’implémentation de référence le 16 décembre 2026. **Vérification** — 18 décembre 2026.  
**Révision examinée** — `3473784a95161ecd9f79cd17dca9e080b860d038`.  
**Décision proposée** — Tester les échanges de preuves en laboratoire.  
**Dépôt proposé** — `osef-tech-intelligence`, avec fiche métier proposée dans `osef-circular-electronics-engineering`.

## Besoin, faits et limites

Un fabricant, un intégrateur puis un acquéreur doivent relier un équipement à l’historique d’un composant sans imposer un ERP commun aux partenaires. L’implémentation de référence publiée par le NIST et développée avec MITRE illustre les liens entre événements à l’aide de trois écosystèmes fictifs. Le dépôt prévoit un stockage par fichiers et une option NoSQL. Le rapport NIST IR 8536 définit un méta-cadre technologique neutre.

**Édition et licences** — Code de recherche identifiable par commit, sans tag de publication confirmé. Déclaration de licence logicielle NIST à la révision contrôlée et licences tierces distinctes. Le fichier de dépendances documente FastAPI et CouchDB, entre autres, sans tenir lieu d’inventaire complet. **Maturité** — Expérimental selon le dépôt. Je ne peux pas confirmer un usage de production, une certification, un SLA ou un coût de déploiement.

[Annonce NIST](https://www.nist.gov/news-events/news/2026/12/nist-open-source-reference-implementation-supply-chain-traceability-meta) · [Dépôt](https://github.com/usnistgov/ir8536-reference-implementation) · [Licence à la révision étudiée](https://github.com/usnistgov/ir8536-reference-implementation/blob/3473784a95161ecd9f79cd17dca9e080b860d038/LICENSE.md) · [Dépendances tierces](https://github.com/usnistgov/ir8536-reference-implementation/blob/main/THIRD_PARTY_LICENSES.md)

## Ce qui change

Le code rend possible une recette des échanges inter-organisations. Tester quelles preuves sont nécessaires pour suivre un composant, comment identifier une étape manquante et comment conserver la provenance à l’export.

## Intérêt pour l’Afrique francophone

Hypothèse de pilote pour une filière de reconditionnement électronique : relier une pièce reçue à l’équipement réparé, puis vérifier sa provenance après échange entre un atelier et un acquéreur. Mesurer l’effet d’un réseau intermittent sur la complétude des événements. Les conditions de partage et de conservation restent à définir avec les opérateurs de la filière.

## Action OSEF

**ADVISE**, puis **BUILD** pour le prototype. Livrer un dictionnaire des événements, un jeu de traces synthétiques et une procédure de vérification par un second outil. Prévoir la gestion des droits de lecture et le traitement des données manquantes avant tout pilote avec de vraies organisations.

## Lab à construire

**Objectif** — Reconstituer la chaîne d’un composant avec uniquement les preuves échangées.  
**Prérequis** — Révision fixe, environnement Python isolé, trois acteurs fictifs, stockage par fichiers et données de démonstration.  
**Étapes** — Générer un cycle réception, assemblage et transfert. Exporter les enregistrements, les relire dans un second outil, puis retirer une étape et vérifier que la rupture est signalée.  
**Succès** — L’auditeur retrouve la provenance complète du cas nominal et identifie la rupture du second cas sans ouvrir la base privée du fournisseur.

## Meetup afférent

**Suivre un composant entre trois organisations.** Atelier de 35 minutes pour qualiticiens, équipes data, intégrateurs et filière électronique. Démonstration du parcours nominal puis d’un lot dont une étape manque.

## Piste upstream

Remonter un retour de reproductibilité ou de documentation via le groupe de travail public du projet. [Communauté d’intérêt NCCoE](https://www.nccoe.nist.gov/projects/supply-chain-traceability-principles-manufacturing-meta-framework)

---

## Fiche source : OSEF-WATCH-20261218-CEPH

### OSEF WATCH · Ceph Umbrella 21.2.1 — qualifier la provenance des images et la reprise RBD

**Signal** — 16 décembre 2026. **Vérification** — 18 décembre 2026.  
**Décision proposée** — Tester l’édition communautaire sur une grappe de recette avant sa mise en exploitation.  
**Dépôt proposé** — `osef-tech-intelligence`, avec extension du [Lab CloudStack/Ceph #445](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/445).

## Besoin, faits et limites

Ceph 21.2.1 corrige le marquage de version et le choix de l’image par défaut de `cephadm` dans 21.2.0, qui pointait vers l’image CI principale. La version corrige aussi l’application de la configuration OSD aux OSD nouvellement créés. Le projet documente que les rétrogradations, y compris les rétrogradations de maintenance, ne sont pas prises en charge. Les builds officiels x86 d’Umbrella nécessitent x86-64-v3.

**Édition et licences** — Ceph upstream Umbrella 21.2.1. Le fichier COPYING au tag donne LGPL-2.1 ou LGPL-3 par défaut et liste les exceptions par fichier. Les fonctions examinées figurent dans la version communautaire. Les conditions de support contractuel relèvent du fournisseur. **Maturité** — Correctif stable, candidat à l’exploitation après validation des clients et de la restauration. Je ne peux pas confirmer un déploiement exact, un coût local ou un SLA.

[Annonce](https://www.ceph.io/en/news/blog/2026/v21-2-1-umbrella-released/) · [COPYING au tag](https://github.com/ceph/ceph/blob/v21.2.1/COPYING) · [Guide cephadm Umbrella](https://docs.ceph.com/en/umbrella/cephadm/upgrade/)

## Ce qui change

Vérifier l’image réellement utilisée par chaque daemon et son digest. Pour un déploiement existant, qualifier le chemin de mise à niveau de sa propre branche et contrôler la compatibilité des CPU et clients. Documenter une restauration indépendante avant d’autoriser la bascule.

## Intérêt pour l’Afrique francophone

Les hébergeurs privés peuvent repérer les hôtes dont le CPU empêche l’emploi des builds officiels et mesurer le débit de restauration intersite disponible avant de chiffrer le renouvellement du matériel et l’astreinte.

## Action OSEF

**BUILD**, puis **OPERATE** après recette. Produire la matrice CPU, versions et clients, un procès-verbal de contrôle des images et un scénario de restauration RBD sur une grappe indépendante.

## Lab à construire

**Objectif** — Démontrer la provenance des images et la récupération d’une VM sur RBD.  
**Prérequis** — Grappe isolée, hôtes CPU compatibles, manifeste des images, client compatible et sauvegarde externe testable.  
**Étapes** — Relever versions et digests, établir un état de référence, mettre à niveau le canari et valider la santé de la grappe. Créer un OSD de test conforme à sa spécification, écrire des données témoins et restaurer la VM sur une cible séparée.  
**Succès** — Les daemons utilisent les images approuvées, l’OSD reprend la configuration attendue, et les données restaurées concordent dans le délai convenu.

## Meetup afférent

**Changer de version Ceph sans dépendre d’une rétrogradation.** Démonstration de 35 minutes pour équipes stockage, SRE et clouds privés. Suivre une image jusqu’à son digest, puis restaurer une VM.

## Piste upstream

Soumettre une clarification de la documentation cephadm si une ambiguïté du chemin de migration ou de la vérification des images est reproduite. [Guide de contribution](https://docs.ceph.com/en/latest/dev/developer_guide/)

---

## Fiche source : OSEF-WATCH-20261218-PHP

### OSEF WATCH · PHP — corriger le runtime et préparer la sortie de PHP 8.2

**Signal** — 17 décembre 2026. **Vérification** — 18 décembre 2026.  
**Décision proposée** — Opérer la mise à jour dans chaque branche prise en charge, puis préparer la migration des applications en 8.2.  
**Dépôts proposés** — Point d’entrée `osef-tech-intelligence`. Application au workplace dans `osef-essentiel-digital-workplace` et à l’exploitation dans `osef-support-enterprise` selon l’inventaire.

## Besoin, faits et limites

Le runtime PHP peut être livré par le système, une image ou un fournisseur d’hébergement. La branche déclarée par l’application ne suffit pas à identifier le binaire qui sert le trafic. L’amont a publié cinq versions de sécurité le 17 décembre : 8.2.37, 8.3.38, 8.4.29, 8.5.14 et 8.6.1. Les correctifs touchent notamment le module PHP pour Apache et OPcache/JIT selon la branche. Le support de sécurité upstream de PHP 8.2 se termine le 31 décembre 2026.

**Éditions et licences** — Runtime upstream. Les tags 8.2.37 à 8.5.14 vérifiés contiennent PHP License 3.01. Le projet documente pour PHP 8.6 le passage à PHP License 4 et Zend Engine License 3.0, dont les conditions équivalent à BSD-3-Clause. Les extensions et images de tiers ont leurs propres conditions. **Maturité** — Correctifs stables. La date de publication d’une image dérivée, son support, son coût et le déploiement chez un opérateur donné restent à établir.

[Annonce PHP](https://www.php.net/archive/2026.php) · [Journal officiel](https://www.php.net/ChangeLog-8.php) · [Calendrier de support](https://www.php.net/supported-versions.php) · [Licences PHP et Zend](https://www.php.net/license/) · [8.2.37](https://github.com/php/php-src/blob/php-8.2.37/LICENSE) · [8.3.38](https://github.com/php/php-src/blob/php-8.3.38/LICENSE) · [8.4.29](https://github.com/php/php-src/blob/php-8.4.29/LICENSE) · [8.5.14](https://github.com/php/php-src/blob/php-8.5.14/LICENSE) · [8.6.1](https://github.com/php/php-src/blob/php-8.6.1/LICENSE)

## Ce qui change

Séparer les fenêtres opérationnelles. Appliquer la version corrigée de la branche exploitée ou le rétroportage attesté par le fournisseur. Préparer ensuite une branche de destination officiellement supportée par chaque application encore en 8.2. Examiner la version du processus web, l’image et les extensions, en plus du CLI.

## Intérêt pour l’Afrique francophone

Une ESN qui maintient des applications chez plusieurs hébergeurs peut utiliser une matrice commune pour obtenir les preuves de correctif. Repérer les sites dont le débit et la fenêtre de maintenance rendent nécessaire la mise en cache des images signées ou la préparation du paquet en amont.

## Action OSEF

**OPERATE** pour le correctif et **ADVISE** pour la sortie de 8.2. Livrer une matrice application, hébergeur, version du runtime, SAPI, image ou paquet, preuve fournisseur, branche cible et responsable. Formaliser la procédure canari et la restauration sur une image prise en charge.

## Lab à construire

**Objectif** — Vérifier le moteur réellement exécuté et démontrer la continuité d’une application.  
**Prérequis** — Copie isolée, base et fichiers synthétiques, images ou paquets de la branche retenue, extensions et dépendances applicatives documentées.  
**Étapes** — Inventorier le runtime web et les extensions. Rejouer connexion, tâches planifiées et dépôt de fichier. Mettre à niveau sur canari, rejouer les contrôles et restaurer une image de référence prise en charge dans un environnement distinct.  
**Succès** — Preuve provenant du processus web ou du fournisseur, tests métier réussis, restauration chronométrée et branche de sortie de 8.2 confirmée pour l’application.

## Meetup afférent

**Quel PHP répond vraiment à vos utilisateurs ?** Atelier de 30 minutes pour exploitants, ESN et équipes workplace. Montrer le passage de l’inventaire d’une image à la preuve d’exécution et de restauration.

## Piste upstream

Relire les guides de migration et proposer une correction documentaire si une incompatibilité reproductible manque dans le guide. [Migrations PHP](https://www.php.net/supported-versions.php) · [Dépôt amont](https://github.com/php/php-src)
