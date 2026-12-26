---
title: "OSEF-WATCH-20261226-TALOS — Talos Linux 1.15.0 / Hypervisor GA"
stream: "global-open-source"
status: "draft"
published_at: "2026-12-23"
event_date: "2026-12-23"
verified_at: "2026-12-26"
source_url: "https://github.com/siderolabs/talos/releases/tag/v1.15.0"
source_organization: "Sidero Labs"
tags: ["talos","virtualisation","infrastructure"]
---

# OSEF-WATCH-20261226-TALOS — Talos Linux 1.15.0 / Hypervisor GA

- Date de qualification : 26/12/2026
- Famille : Infrastructure / virtualisation
- État : brouillon soumis à relecture GitHub ; non fusionné
- Décision : P0 conditionnel si 1.14 installée / P1 tester
- Clé de déduplication proposée : `Talos/v1.15.0/GA-hypervisor`
- Point d'entrée : [osef-tech-intelligence](https://github.com/opensource-enterprise-factory/osef-tech-intelligence)
- Rattachement métier à vérifier : https://github.com/opensource-enterprise-factory/osef-support-enterprise
- Fenêtre prioritaire : 25/12 08:54–26/12 08:54 UTC ; extension au 19/12 08:54 UTC.
- Référentiel accessible : bulletin du 22/12 ; éditions 23–25 non retrouvées et veilles du jour non intégralement accessibles. Pas de garantie de déduplication totale ; les sources sont celles de l'événement, pas un déploiement OSEF.

## Faits et sources primaires — Talos Linux 1.15.0 — hyperviseur déclaratif, pas encore un cloud HA

- **Besoin métier :** gérer le cycle de vie de VM classiques localement, standardiser les hôtes et réduire les interventions hors gestion de configuration.
- **Fait daté :** tag v1.15.0 publié le 23/12/2026 à 13:56:08 UTC ; annonce officielle GA. Les VM sont définies en configuration déclarative et administrées via API, avec le composant libvirt/QEMU et accélération KVM. Pas besoin de Kubernetes pour ce mode. Le support communautaire de 1.14 s'arrête le 23/12 ; la matrice prévoit le remplacement de 1.15 à la sortie de 1.16 (avril 2027 indicatif).
- **Preuves :** [release v1.15.0](https://github.com/siderolabs/talos/releases/tag/v1.15.0), [LICENSE au tag](https://github.com/siderolabs/talos/blob/v1.15.0/LICENSE), [annonce GA](https://www.siderolabs.com/blog/talos-hypervisor-is-generally-available), [documentation Hypervisor](https://docs.siderolabs.com/hypervisor/overview/what-is-talos-hypervisor), [matrice de support](https://docs.siderolabs.com/talos/v1.15/getting-started/support-matrix).
- **Licence et édition :** Talos Linux MPL-2.0 ; vérifier séparément QEMU/libvirt, extensions et images. Talos Director est une offre commerciale distincte : gestion multi-hôtes, HA et migration à chaud annoncées dans cette offre ; licence du code Director non confirmée, ne pas l'inclure dans le périmètre libre vérifié. Talos Enterprise Linux : support commercial 24/7 pour priorités P0/P1, délais CVE et attestations signées selon offre ; tarification non confirmée.
- **Maturité / limites :** GA pour VM par hôte ; candidat production pour besoins limités, pas de déploiement client de cette révision vérifié. Pas de migration à chaud, snapshots, HA multi-hôtes, PCI passthrough ou vTPM dans l'offre autonome étudiée. Vérifier matériel x86/ARM64, images QCOW2/raw, pont réseau, espace disque, API et certificats ; pas d'accès SSH/shell ordinaire. Export des disques et restauration indépendante à démontrer. Coût total : serveurs, stockage, support, formation, opérations et interruption ; aucun chiffre confirmé.

## 1. Ce qui change
 Le système d'exploitation déclaratif étend son périmètre aux VM autonomes. L'échéance 1.14 est plus urgente que la nouveauté hyperviseur pour un client déjà équipé.

## 2. Intérêt pour l’Afrique francophone
 Hôte en data center local ou edge administrable de façon reproductible ; hypothèse d'intérêt pour petites plateformes non critiques et cloud providers. Vérifier accès distant sécurisé malgré coupures réseau, matériel compatible, disponibilité de compétences KVM/API et procédure locale de secours. Aucune conclusion de remplacement d'OpenStack, Incus ou plateforme HA.

## 3. Action OSEF
 ADVISE : matrice de décision VM (Talos autonome / Incus / OpenStack et besoins HA) et inventaire support des versions. BUILD : POC bare metal ; OPERATE seulement après définition de sauvegarde, restauration, supervision et SLA. P0 uniquement si 1.14 en exploitation ; pas de déploiement 1.15 sans recette.

## 4. Lab à construire
 Objectif : VM reproductible et récupérable. Prérequis proposés : hôte compatible KVM ou virtualisation imbriquée explicitement autorisée, réseau isolé, poste talosctl 1.15 compatible, image invitée libre et sauvegarde externe, accès console hors bande. Étapes : (1) installer et vérifier image/extension, (2) déclarer bridge, volume, VM dans Git, (3) démarrer et tester accès réseau, (4) redémarrer l'hôte et contrôler état, (5) arrêter la VM, sauvegarder disque/config puis restaurer sur hôte propre et mesurer RTO/RPO. Succès : configuration relisible, service invité opérationnel après reboot et restauration, preuve d'accès limité et rapport des fonctions absentes. Ne pas simuler une migration à chaud comme fonctionnalité native.

## 5. Meetup afférent
 « Virtualisation déclarative : que peut réellement Talos Hypervisor ? » — SRE, architectes cloud, hébergeurs ; 60 min ; démo création VM par déclaration, panne/reboot et restauration, tableau des exclusions GA. Piste upstream : proposer retour reproductible ou amélioration de la documentation depuis le [dépôt officiel](https://github.com/siderolabs/talos), pas de ticket ouvert par OSEF à ce stade.


## Critères de validation avant PR

- [ ] Revalider le tag/commit, la licence, les composants et l'état de support.
- [ ] Dédupliquer les WATCH par projet/version/événement et rechercher les Labs/Meetups existants.
- [ ] Définir périmètre, profils, charge et coût de lab ; aucune charge ni marge approuvée.
- [ ] Produire résultats reproductibles, rapport de limites et plan de retour arrière.
- [ ] Relecture ADVISE puis BUILD/OPERATE ; publication uniquement après validation explicite, PR-only.

## Relecture préalable à la soumission — 26/12/2026

Tag v1.15.0, date de publication et licence MPL-2.0 vérifiés dans GitHub. Les détails de l’offre commerciale et de la matrice de support restent à revalider avant approbation.

Recherche de doublons : aucune correspondance exacte trouvée dans les issues accessibles de l’organisation ni dans les fichiers du dépôt transversal recherchés ; les éditions et branches non indexées ne sont pas garanties couvertes. Les autres liens et hypothèses restent soumis à la relecture technique. Les labs et meetups ci-dessus sont des propositions, non des tickets nouveaux ni des travaux réalisés.
