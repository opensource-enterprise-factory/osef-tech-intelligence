---
title: "OSEF-WATCH-20261227-LINUX — Linux : preuve d'exploitation après correctif"
stream: "global-open-source"
status: "draft"
published_at: "2026-12-23"
event_date: "2026-12-23"
verified_at: "2026-12-27"
source_url: "https://status.osuosl.org/pages/maintenance/526712bf10cd4e587b000014/6b29904e2c2e9e03ae1d442c"
source_organization: "Oregon State University Open Source Lab"
tags: ["linux","sécurité","exploitation","maintenance"]
---

# OSEF-WATCH-20261227-LINUX — Linux : preuve d'exploitation après correctif

**Date de vérification :** 27/12/2026 | **Statut :** brouillon soumis à relecture via PR ; pas de fusion automatique | **Dépôt transversal :** [osef-tech-intelligence](https://github.com/opensource-enterprise-factory/osef-tech-intelligence).

- **Décision OSEF :** P0 conditionnel pour les systèmes concernés — ADVISE / OPERATE.
- **Clé de déduplication :** `Linux/CVE-2026-145930/OSUOSL-maintenance-2026-12-23`.
- **Période de veille :** 26/12 08:43 → 27/12 08:43 UTC ; extension au 20/12 08:43 UTC.
- **Statut :** DOCUMENTED (brouillon GitHub) / NOT_RUN / NOT_SOLD. Labs et Meetups à valider ; aucun résultat ni engagement présumé.
- **Déduplication :** contrôles ciblés des issues/PR, fichiers existants et recherche code de l'organisation ; veilles spécialisées complètes pas toutes accessibles.

**Identifiant :** WATCH-20261227-LINUX. **Famille :** systèmes / sécurité défensive / continuité. **Besoin métier :** démontrer que le correctif d'un noyau d'infrastructure est réellement actif, y compris dans les machines virtuelles.

## Faits vérifiés et sources primaires

La vulnérabilité CVE-2026-145930 a été publiée le 16/12 (hors période) ; fiche Ubuntu revérifiée le 27/12 (dernière mise à jour affichée : 27/12) ; le 23/12, OSU Open Source Lab a documenté le redémarrage de ses VM gérées dans sa maintenance annoncée à 18h UTC, puis leur retour sur noyau corrigé et la clôture vers 19h10 (message de 19h15). Les VM gérées par les projets ne sont pas mises à jour par cette intervention ; les hôtes des VM et plusieurs services d'infrastructure ne sont pas redémarrés lors de cette maintenance. Il s'agit d'un retour d'exploitation, pas d'une nouvelle CVE ni d'un nouveau tag. OSUOSL cite les noyaux corrigés AlmaLinux publiés du 16 au 18/12 et préinstallés sur ses serveurs ; version de paquet exacte, branche AlmaLinux et cartographie de distribution par VM non indiquées : je ne peux pas les confirmer. Ubuntu publie les états par variante de paquet et distribution ; certains restent vulnérables selon la fiche, donc pas de version universelle à recommander. Sources : [Ubuntu CVE](https://ubuntu.com/security/CVE-2026-145930) (mise à jour du 27/12), [Red Hat CVE](https://access.redhat.com/security/cve/cve-2026-145930), [OSUOSL, compte rendu de la maintenance du 23/12](https://status.osuosl.org/pages/maintenance/526712bf10cd4e587b000014/6b29904e2c2e9e03ae1d442c), [COPYING Linux à la révision 80a1419](https://github.com/torvalds/linux/blob/80a141905909ae1f46938180e7fb8c7291363c9a/COPYING), [correctif upstream référencé par Ubuntu](https://github.com/torvalds/linux/commit/80a141905909ae1f46938180e7fb8c7291363c9a). Le noyau est GPL-2.0-only avec exception syscall précisée dans COPYING ; ni les services de support du distributeur ni les distributions complètes ne sont assimilés à une licence unique.

## Maturité, édition et limites

Production documentée pour l'intervention OSUOSL, pas démonstration de la conformité de toutes leurs VM. Correctif à appliquer selon statut du fournisseur et périmètre exact. Les correctifs backportés peuvent différer de l'identifiant upstream. Support et disponibilité dépendent des contrats, branches supportées, architecture, bootloader, modules et contraintes HA. Coût et impact SLA locaux non confirmés.

## 1. Ce qui change

Le retour illustre l'intérêt d'un processus qui sépare systèmes sous responsabilité de l'opérateur et de ses clients, et constate la version effectivement démarrée. Il ne prouve pas l'absence de vulnérabilités résiduelles.

## 2. Intérêt pour l'Afrique francophone

Hébergeurs, banques et administrations peuvent transformer une liste de CVE en preuve de maintenance et responsabilité par tenant ; dans un environnement multi-sites, prévoir fenêtre, lien distant de secours et accès console, disponibilité du miroir et redémarrage échelonné lorsque HA permet. Ce sont des recommandations, pas des mesures régionales.

## 3. Action OSEF

ADVISE : matrice parc/criticité/propriétaire/paquet/support ; OPERATE : runbook patch + reboot + preuve de non-régression. Proposer une extension du [COSS-LAB-008 Linux Patch Management #297](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/297) et du [meetup Linux en production #104](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/104), et réutilisation du [support #243](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/243) et des travaux Financial DevSecOps [#154](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/154) / [#155](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/155) ; confirmer les périmètres avant tout rattachement. Pas d'exploitation de la faille.

## 4. Lab à construire

« Patch & reboot evidence » : extension proposée du Lab #297, ajuster le scénario aux trois VM prévues par ce Lab si réutilisé. Objectif : garantir qu'un noyau corrigé est actif sans perte de service inattendue sur un environnement de test. Prérequis : hyperviseur et deux VM Linux de distribution supportée, inventaire distinct hôte/VM, avis fournisseur applicable, backup restaurable, console, sonde HTTP et fenêtre. Étapes : relever packages et noyau démarré, vérifier statut fournisseur, sauvegarder puis déployer le paquet corrigé sur un clone, redémarrer, contrôler l'identifiant du noyau actif et les services, simuler indisponibilité d'un nœud sans attaque, documenter plan de retour sécurisé et répartition des responsabilités. Critère de succès proposé : 100 % des nœuds du lab concernés vérifiés sur paquet/noyau corrigé selon le bulletin fournisseur, sondes et restaurabilité validées, aucune exception silencieuse ; mesurer durée d'interruption plutôt que promettre 99,99 %. Ne pas remettre un nœud vulnérable en service en guise de rollback.

## 5. Meetup afférent

« De la CVE à la preuve d'exploitation : patcher Linux sans perdre la maîtrise du SI » : séquence proposée pour le meetup existant #104. DSI, SRE, SOC et cloud providers ; 60 min étude de maintenance, démonstration sur 2 VM (noyau démarré, sonde, inventaire et preuves), discussion SLA/tenants. Pas de démonstration d'attaque.

## Opportunité de contribution Open Source

Suivre l'avis Ubuntu/Red Hat et le correctif amont référencé ; remonter anonymement une incohérence documentaire reproductible à la distribution si constatée. Aucun ticket OSEF upstream nouveau n'est établi ici.

## Réserves et éléments non confirmés

**Contrôle avant publication :** déduplication par projet/révision/événement, relecture des sources et rattachements, PR-only, aucune fusion automatique. Les Labs/Meetups sont des propositions.
