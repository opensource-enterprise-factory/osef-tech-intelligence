---
title: "Apache CloudStack 4.22.2.0 — Qualifier l’import de VM sur Ceph RBD"
stream: "global-open-source"
status: "draft"
published_at: "2026-12-14"
event_date: "2026-12-14"
verified_at: "2026-12-14"
source_url: "https://cloudstack.apache.org/blog/cloudstack-4.22.2.0-release/"
source_organization: "Apache CloudStack"
tags: ["CloudStack","Ceph","cloud-prive"]
---

# Apache CloudStack 4.22.2.0 — Qualifier l’import de VM sur Ceph RBD

Édition OSEF Open Source d’entreprise du 14 décembre 2026. Source vérifiée le 14 décembre. Domaine cloud privé et virtualisation. Statut upstream de la version : maintenance LTS. Décision OSEF proposée : pilote comparatif.

## Fait vérifié

Apache CloudStack a annoncé le 14 décembre la version 4.22.2.0 de sa branche LTS 4.22. Elle permet d’importer des VM KVM à partir de disques présents sur un stockage primaire Ceph RBD. Le modèle des SystemVM passe à Debian 12.15. Le projet distribue CloudStack sous Apache-2.0. Vérifier le LICENSE, le NOTICE et l’intégrité de l’archive exacte avant le pilote.

Sources : [Annonce Apache](https://cloudstack.apache.org/blog/cloudstack-4.22.2.0-release/) · [Notes 4.22.2.0](https://docs.cloudstack.apache.org/en/4.22.2.0/releasenotes/about.html) · [Dépôt officiel et licence](https://github.com/apache/cloudstack)

## 1. Ce qui change

L’import de VM s’étend aux disques KVM sur Ceph RBD, que le projet prenait déjà en charge pour l’import de volumes de données. Le caractère supporté du parcours de mise à niveau dépend de la version de départ et de la configuration de la zone.

## 2. Intérêt pour l’Afrique francophone

Les cloud providers et ESN qui exploitent Ceph peuvent évaluer un parcours de reprise de charges existantes avec leur propre matériel. La disponibilité des compétences KVM/Ceph, la capacité de sauvegarde et le temps de transfert doivent entrer dans le chiffrage. Coûts et performances locales à mesurer. Comparer ce parcours avec un scénario de référence OpenStack/Ceph si ce socle est déjà exploité.

## 3. Action OSEF

ADVISE et BUILD. Produire une matrice de compatibilité, un relevé des durées et un compte rendu de réversibilité. Si un écart à la documentation apparaît, proposer upstream une correction ou un rapport minimal fondé sur les résultats du lab.

## 4. Lab à construire

Objectif : importer deux VM de test et valider la marche arrière. Prérequis : zone CloudStack de test, hôte KVM, pool Ceph RBD, réserves de stockage et images synthétiques. Capturer l’état initial et les empreintes, importer, démarrer, vérifier réseau et services, puis restaurer l’état initial sur une copie. Critères proposés : deux démarrages réussis, intégrité des fichiers témoins, durée et interruption mesurées, restauration vérifiée.

## 5. Meetup afférent

« Reprendre des VM sur un cloud privé avec Ceph RBD ». Public : DSI, cloud providers et ingénieurs infra. Format : démonstration d’un import suivie de la lecture du rapport de réversibilité. Démonstration conditionnée au résultat du lab.

Destination proposée : opensource-enterprise-factory/osef-tech-intelligence. Brouillon pour relecture.
