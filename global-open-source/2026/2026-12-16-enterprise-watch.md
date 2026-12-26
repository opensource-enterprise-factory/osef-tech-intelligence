# OSEF — Veille Open Source d’entreprise — 16 décembre 2026

Trois fiches sources consolidées, chacune conservée ci-dessous. Import documentaire du 21/12/2026 ; les vérifications mentionnées sont celles de l'édition originale, et les sources doivent être revues avant qualification. Ni recette ni déploiement ni offre nouvelle ne sont confirmés. Les Labs et offres évoqués restent des propositions à rattacher aux références existantes.

## Fiche source : OSEF-WATCH-20261216-PLAKAR-PROXMOX-1.1.0

### OSEF WATCH — Plakar / Proxmox 1.1.0 — Prouver la restauration d’une VM

**Annonce upstream** 11 décembre 2026 · **Vérification** 16 décembre 2026 · **Statut** proposition à valider, lab à exécuter.  
**Décision proposée** tester en environnement isolé après vérification des artefacts et de leurs conditions.  
**Dépôts proposés** [osef-tech-intelligence](https://github.com/opensource-enterprise-factory/osef-tech-intelligence), point d’entrée transversal. [osef-support-enterprise](https://github.com/opensource-enterprise-factory/osef-support-enterprise) pour le runbook de reprise.

## Besoin métier, édition et maturité

Restaurer une VM critique et connaître le temps de reprise et le volume à répliquer. Plakar annonce l’intégration Proxmox 1.1.0 avec un fournisseur de sauvegarde à installer sur chaque nœud et des tâches visibles dans Proxmox VE. La preuve disponible est une annonce et une démonstration fournisseur. Qualification OSEF **candidat à un pilote**.

Le moteur Plakar Community v1.1.8 publie une licence ISC au tag. La licence du moteur ne qualifie pas celle des autres paquets. L’annonce décrit l’inventaire par API et l’inclusion des nouvelles VM via politiques comme fonctions de l’édition Enterprise Control Plane. Je ne peux pas confirmer la licence du connecteur 1.1.0 ni celle du paquet `plakar-pve-provider`, leurs versions binaires compatibles, le tarif de Control Plane ou un retour de production indépendant pour cette intégration. Collecter le manifeste, la licence et la provenance du paquet fournisseur avant l’essai.

## Ce qui change

Les données de sauvegarde sont transmises à Plakar en flux. L’intégration cible une VM par instantané et retire les sélecteurs globaux `-pool` et `-all` du parcours CLI. La déduplication réduit ce qui doit être stocké et transféré selon l’éditeur, mais la lecture complète du disque demeure. Le suivi des blocs modifiés annoncé relève de travaux futurs.

## Intérêt pour l’Afrique francophone

Pour un opérateur avec un lien intersite contraint, mesurer les octets transférés sur un trajet plafonné et la charge de lecture sur l’hyperviseur. Dimensionner le dépôt et la fenêtre de sauvegarde à partir du débit et du volume observés. Fixer le RPO, le RTO et les responsabilités avant l’essai.

## Action OSEF

**BUILD puis OPERATE sous réserve de recette.** Livrable proposé comprenant un relevé des versions, licences et dépendances, une matrice de restauration, le temps de reprise, le trafic et le plan de retour arrière. Conserver la méthode précédente jusqu’à preuve de restauration d’un instantané antérieur et d’un instantané de la nouvelle génération. Vérifier l’accès d’administration minimal, la protection des secrets, la conservation des clés et le dépôt distant.

## Lab à construire

**Objectif** restaurer une VM témoin sur un hôte de secours et vérifier la disponibilité d’une ancienne sauvegarde.  
**Prérequis** Proxmox VE isolé, versions du fournisseur et du connecteur identifiées pour chaque nœud, dépôt Kloset distinct, clés de restauration, deux VM ou hôtes de test et données fictives. Prévoir un réseau de restauration isolé et un plafond de débit.  
**Étapes** vérifier les paquets et habilitations, sauvegarder la VM, modifier un volume connu, mesurer la seconde sauvegarde et les lectures du disque, puis restaurer sur l’hôte de secours. Contrôler la restauration d’un instantané antérieur ou consigner une procédure validée de maintien de l’ancien parcours.  
**Succès** démarrage et contrôle applicatif réussis, empreintes des fichiers témoins conformes, temps et point de restauration dans les objectifs définis au départ, avec preuve de récupération d’un jeu antérieur.

## Meetup afférent

**Sauvegardée hier, restaurée aujourd’hui ?** Atelier de 45 minutes pour hébergeurs, SRE, ESN et responsables PRA. Démontrer une restauration sur un autre hôte et montrer les chiffres de temps, de lecture disque et de transfert relevés pendant l’essai.

## Piste upstream

L’annonce renvoie vers le dépôt de documentation. Une fois les artefacts identifiés, utiliser ce canal pour proposer une matrice testée fournisseur–connecteur–Proxmox ou expliciter le parcours de restauration d’un ancien instantané.

## Sources primaires

- [Annonce du 11 décembre, parcours CLI et Control Plane](https://docs.plakar.io/posts/2026-12-11/proxmox-integration-v1-1-0/)
- [Licence du moteur Community v1.1.8](https://github.com/PlakarKorp/plakar/blob/v1.1.8/LICENSE)
- [Présentation de l’édition Control Plane](https://docs.plakar.io/solutions/control-plane/)

---

## Fiche source : OSEF-WATCH-20261216-GLPI-AGENT-1.22

### OSEF WATCH — GLPI Agent 1.22 — Fiabiliser l’inventaire IT multisite

**Publication upstream** 15 décembre 2026 · **Vérification** 16 décembre 2026 · **Statut** proposition à valider, lab à exécuter.  
**Décision proposée** tester en préproduction, puis opérer le correctif si le parc et les composants concernés sont confirmés.  
**Dépôts proposés** [osef-tech-intelligence](https://github.com/opensource-enterprise-factory/osef-tech-intelligence), point d’entrée transversal. [osef-support-enterprise](https://github.com/opensource-enterprise-factory/osef-support-enterprise) pour le runbook.

## Besoin métier, édition et maturité

Fiabiliser les données d’actifs dans GLPI pour que le support puisse identifier le bon poste, équipement ou composant. La release stable upstream correspond au tag `1.22`, commit signé `30b9e20`. Les paquets Linux, Windows et macOS sont publiés avec des sommes SHA-256. Les RPM sont signés. Qualification OSEF pour un parc existant **candidat production après recette**.

Le fichier LICENSE au tag contient la GPL v2. Le plugin serveur distinct GLPI Inventory 1.6.9 publie une licence AGPL v3. L’inventaire natif et les tâches upstream sont à distinguer de GLPI Network, qui commercialise du support et des plugins réservés aux abonnés. La collecte osquery dépend de `osqueryi` et d’un plugin serveur mis à jour. Je ne peux pas confirmer un tarif régional, une matrice universelle agent–serveur ou un déploiement africain documenté de cette version.

## Ce qui change

Le changelog corrige des inventaires Debian, Docker et SNMPv3, dont la disparition de composants lors de changements de contexte SNMPv3. Il rattache également des corrections de maintenance aux plugins Proxy, Inventory et Basic Authentication via GHSA-j4f6-7j59-f53g. Je ne peux pas confirmer la plage exacte de versions affectées à partir de l’avis lui-même. Inventorier les plugins actifs et utiliser les notes du tag pour préparer la maintenance.

## Intérêt pour l’Afrique francophone

Une ESN ou une DSI multisite peut tester une collecte locale par site et mesurer le trafic remontant ainsi que l’exactitude des actifs. En cas de débit contraint, stocker les installateurs vérifiés sur un miroir local. Enregistrer uniquement les attributs nécessaires au support et prévoir les heures de déploiement et de maintenance de l’agent, des certificats et des secrets de collecte.

## Action OSEF

**BUILD → OPERATE.** Livrable proposé comprenant la matrice de compatibilité, les écarts d’inventaire, la provenance des binaires, la liste des plugins actifs, une procédure de déploiement canari et un retour arrière. Conserver une sauvegarde du serveur et de ses règles d’identification, la configuration des agents et les paquets précédents.

## Lab à construire

**Objectif** comparer l’ancienne version à la 1.22 sur un petit parc isolé.  
**Prérequis** serveur GLPI de test avec réception TLS, agent précédent et paquets 1.22 vérifiés, poste Windows, hôte Debian avec Docker et équipement SNMPv3 si disponible. Le plugin et osquery restent optionnels pour la recette initiale.  
**Étapes** relever un inventaire étalon, déployer un groupe canari, rapprocher les actifs et interfaces, mesurer les volumes envoyés puis restaurer un agent et vérifier son réenregistrement. Garder les secrets SNMPv3 et les données réelles hors des captures.  
**Succès** chaque actif étalon apparaît une seule fois, les champs attendus sont corrects sur les plateformes testées et le retour arrière préserve l’identité du poste et la remontée TLS.

## Meetup afférent

**Pourquoi deux agents peuvent compter le même poste différemment**. Atelier de 30 minutes pour responsables ITSM, administrateurs de parc et ESN. Démonstration proposée après recette avec un inventaire Debian/Docker et un rapprochement avant-après dans GLPI.

## Piste upstream

Le README au tag sollicite les contributions à la documentation. Proposer une procédure reproductible d’inventaire hors site ou une clarification des prérequis, si le lab fait apparaître une lacune.

## Sources primaires

- [Release stable du 15 décembre](https://github.com/glpi-project/glpi-agent/releases/tag/1.22)
- [Changelog à la version 1.22](https://github.com/glpi-project/glpi-agent/blob/1.22/Changes)
- [LICENSE de l’agent au tag](https://github.com/glpi-project/glpi-agent/blob/1.22/LICENSE)
- [LICENSE de GLPI Inventory 1.6.9](https://github.com/glpi-project/glpi-inventory-plugin/blob/1.6.9/LICENSE)
- [README au tag, dépendances et documentation](https://github.com/glpi-project/glpi-agent/blob/1.22/README.md)
- [Projet de documentation GLPI Agent](https://github.com/glpi-project/doc-agent)

---

## Fiche source : OSEF-WATCH-20261216-ALPINE-3.25.1

### OSEF WATCH — Alpine Linux 3.25.1 — Préserver le redémarrage de PostgreSQL

**Publication upstream** 15 décembre 2026 · **Vérification** 16 décembre 2026 · **Statut** proposition à valider, lab à exécuter.  
**Décision proposée** tester puis opérer la mise à jour des VM ou hôtes Alpine 3.25 concernés.  
**Dépôts proposés** [osef-tech-intelligence](https://github.com/opensource-enterprise-factory/osef-tech-intelligence), point d’entrée transversal. [osef-support-enterprise](https://github.com/opensource-enterprise-factory/osef-support-enterprise) pour la recette d’exploitation.

## Besoin métier, édition et maturité

Appliquer une mise à jour d’OS sans interrompre la base de données après redémarrage. Alpine Linux 3.25.1 est une release stable de maintenance. La qualification porte sur la distribution communautaire et sur le script de démarrage empaqueté par Alpine. Au tag `v3.25.1`, le métapaquet `alpine-base` est sous MIT et le paquet `postgresql18` 18.7-r1 indique la licence PostgreSQL. La distribution agrège des composants sous leurs licences respectives.

Le projet affiche le 1er novembre 2028 pour la branche 3.25 et décrit un régime de support plus court pour le dépôt `community`, généralement jusqu’à la stable suivante. La recette doit vérifier les dépôts utilisés et le canal d’assistance. Je ne peux pas confirmer de SLA éditeur, de tarif de support local ou de production francophone pour cette version.

## Ce qui change

Le script de démarrage PostgreSQL ne crée plus les répertoires de sockets configurés en dehors de `/run/postgresql`. Les nouveaux clusters adoptent `peer` et `scram-sha-256` à la place de `trust` par défaut. Les règles d’authentification des clusters existants ne sont pas modifiées par ce nouveau défaut. L’annonce signale aussi cloud-init 26.2.1 avec correctif défensif. Le noyau 7.3.9 fait déjà l’objet de la [fiche OSEF #449](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/449).

## Intérêt pour l’Afrique francophone

Une agence, un hébergeur ou une ESN utilisant Alpine peut faire sa recette sur un hôte proche des services sous test. En cas de débit limité, conserver les paquets approuvés pour la fenêtre d’intervention. Vérifier le chemin de socket, la disponibilité de la console, les accès des clients existants et la sauvegarde avant redémarrage.

## Action OSEF

**OPERATE.** Livrable proposé comprenant la liste des hôtes et paquets concernés, une checklist OpenRC et PostgreSQL, les tests applicatifs et la procédure de restauration. Identifier le chemin configuré, son propriétaire, ses droits et la façon dont il est recréé après reboot. Maintenir la sauvegarde et un mécanisme de retour arrière cohérent avec l’état de la base.

## Lab à construire

**Objectif** démontrer qu’une instance utilisant un socket personnalisé redémarre et que ses clients se reconnectent.  
**Prérequis** deux VM Alpine 3.25 isolées avec OpenRC, un jeu de données fictif, un client local, un client TCP, une sauvegarde cohérente et les paquets approuvés.  
**Étapes** relever l’état et le chemin de socket, préparer sa création persistante, appliquer la mise à jour et redémarrer. Valider les connexions applicatives et les données. Sur une seconde VM, vérifier séparément les défauts d’authentification d’un cluster neuf et tester la restauration.  
**Succès** redémarrage réussi avec le socket personnalisé, contrôle d’accès conforme aux attentes, aucune perte du jeu témoin et restauration dans la fenêtre fixée avant l’essai.

## Meetup afférent

**Une mise à jour d’OS qui change le démarrage de votre base**. Segment de 20 minutes dans le [meetup Linux déjà proposé](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/459), pour SRE, administrateurs Linux et DBA. Montrer sur VM l’effet du répertoire absent et le contrôle automatisé après reboot.

## Piste upstream

Les liens de l’annonce permettent de rattacher une reproduction au changement d’empaquetage pertinent dans aports. Joindre la version du paquet, les conditions de démarrage et une configuration minimale expurgée si le retour terrain diffère de l’annonce.

## Sources primaires

- [Annonce upstream du 15 décembre](https://www.alpinelinux.org/posts/alpine-3.25.1-released/)
- [Calendrier officiel des branches et règles de support](https://alpinelinux.org/releases/)
- [APKBUILD du métapaquet alpine-base à v3.25.1](https://github.com/alpinelinux/aports/blob/v3.25.1/main/alpine-base/APKBUILD)
- [APKBUILD de PostgreSQL 18 à v3.25.1](https://github.com/alpinelinux/aports/blob/v3.25.1/main/postgresql18/APKBUILD)
