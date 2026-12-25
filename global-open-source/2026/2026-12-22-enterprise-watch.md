# OSEF — Veille Open Source d’entreprise — 22 décembre 2026

Trois fiches originales consolidées. Le comparatif de décision Vaultwarden est maintenu dans le domaine privé ; les références internes associées aux fiches sont écartées de cette édition publique. Les dates de vérification des éditions originales et les limites sont conservées. Les Labs et Meetups restent des extensions proposées.

## Fiche source : OSEF-WATCH-20261222-OPEN5GS

### OSEF-WATCH-20261222-OPEN5GS — Continuité des sessions 4G/5G privées

- Date de vérification : 22/12/2026 ; Open5GS upstream, version déclarée 2.8.0 dans meson.build au commit b9717ee96582bb5a93923eafecbb032567041a85. Pas de release contenant ces correctifs confirmée.
- Évènements regroupés : 22/12 04:46:27 UTC b22cfa34 ; 06:06:04 UTC 76ed0be1 ; 06:57:32 UTC b9717ee9.
- Famille : télécoms, edge, continuité de service. Décision P1 TESTER en banc privé ; ne pas déployer le commit sur un réseau d'abonnés.
- Dépôt transversal : [osef-tech-intelligence](https://github.com/opensource-enterprise-factory/osef-tech-intelligence). Aucun dépôt télécom OSEF spécifique vérifié.

## Besoin et faits
Les réseaux mobiles privés et services multi-APN/PDN ont besoin d'isoler une défaillance de session des autres communications. Trois commits distincts mais même parcours : le MME 4G conserve les autres connexions lorsqu'une connexion PDN supplémentaire échoue ; le SMF 5G préserve une session PDU existante lors d'une modification refusée et valide avant de modifier ; le SMF renvoie désormais un rejet approprié à l'AMF lorsque le décodage du message de gestion de session échoue, nettoyant les sessions initiales en attente sans supprimer inutilement un contexte existant. Les commentaires upstream font référence aux TS 3GPP 24.501, 29.502 et 29.274 ; aucune certification d'interopérabilité déduite de ces références. Aucun CVE annoncé pour ces changements.

## Qualification
- Licence : LICENSE version AGPL 3 et meson.build AGPL-3.0-or-later au commit final. Modèle double licence, option commerciale offerte par NewPlane pour intégrateurs souhaitant d'autres conditions ; prix non publié dans la source consultée, support sur contrat. Ne pas classer le composant libre comme source-available. Les simulateurs, radios, SIM, firmware, OSS/BSS, fonctions de facturation et dépendances ont leurs licences propres à vérifier.
- Maturité de la révision : pilote. Aucun tag stable embarquant les trois corrections ni preuve de production spécifique confirmés. Le projet documente des fonctions LTE/EPC et 5G SA ; liste officielle signale entre autres absence de NB-IoT, OCS/OFCS et appels d'urgence. Ne pas extrapoler un service d'opérateur complet.
- Dépendances : Linux, compilateur C/C++, Meson, DB abonnés (MongoDB dans quickstart), fonctions AMF/SMF/UPF, simulateur RAN/UE avec compatibilité démontrée. En radio réelle, autorisation spectre et matériel adéquat à vérifier avec autorités et opérateurs ; lab sans émission radio.
- Exploitation : journaux, alarmes de session, sauvegarde de config et base abonnés synthétiques, segmentation des interfaces admin/contrôle/données, validation interop et disponibilité. Aucun débit, dimensionnement, SLA ni coût commercial confirmé. Réversibilité via versionnage configurations et restauration du banc ; migration réelle nécessite recette équipementier.

## Ce qui change
Les refus de connexion ne devraient pas entraîner la perte d'une session indépendante déjà fonctionnelle. La correction se juge sur la persistance des services légitimes et la cohérence des contextes, pas sur le succès d'un simple attach.

## Intérêt pour l’Afrique francophone
Piste hypothétique pour campus, mines, zones industrielles et universités souhaitant expérimenter les réseaux privés à proximité du site. L'intérêt local est l'autonomie d'exploitation et l'acquisition de compétences 3GPP ; investissement radio, énergie, équipements, homologation et ingénierie restent à chiffrer. Aucune implantation commerciale africaine prouvée pour cette révision.

## Action OSEF
- ADVISE : matrice de fonctions, limites, licences et prérequis 3GPP ; cartographie des partenaires à qualifier sans les contacter.
- BUILD : banc de continuité avec scénarios synthétiques et documentation reproductible.
- OPERATE : seulement après recette, tag maintenu, plan de support et tests d'interop ; modèle de SLA à négocier. Aucune mise en service.

## Lab à construire
**Objectif** : vérifier que les erreurs d'établissement ou modification de session sont cloisonnées. **Prérequis** : deux VM ou réseau de lab isolé sans accès opérateur, versions figées, simulateur 4G/5G, abonnés de test, captures et métriques non sensibles.
1. Exécuter scénarios nominaux 4G/5G et enregistrer la continuité de flux de test.
2. Utiliser le banc de régression upstream pour reproduire les refus de sessions, comparer révision de référence et nouvelle révision.
3. Vérifier contextes déjà établis, état libéré des nouvelles sessions échouées, journaux et cohérence des fonctions.
4. Redémarrer et restaurer proprement le banc ; documenter limites et non-régression.
**Succès proposé** : chaque refus prévu est traité, le flux légitime du scénario reste actif, aucun contexte initial orphelin, aucune interruption de processus ; critères à mesurer. Pas de trafic sur réseau public ; aucun test exécuté.

## Meetup afférent
« 4G/5G privée en entreprise : de la démonstration à la résilience ». Ingénieurs télécoms, DSI industrie et cloud providers, format technique 75 min, simulation d'une seconde connexion refusée pendant un flux applicatif et observation de l'état des sessions.

## Upstream
Les commits renvoient aux issues [#5352](https://github.com/open5gs/open5gs/issues/5352), [#5357](https://github.com/open5gs/open5gs/issues/5357), [#5358](https://github.com/open5gs/open5gs/issues/5358). Piste à valider : soumettre résultats de non-régression anonymisés si manquants ; les corrections existent déjà.

## Sources
- [4G, 22/12](https://github.com/open5gs/open5gs/commit/b22cfa34edb34dcff9e34ce0eff89dbb88cd389a) ; [5G QoS, 22/12](https://github.com/open5gs/open5gs/commit/76ed0be15eea75f371e5c695bd310bcb6c860c5e) ; [5G SMF, 22/12](https://github.com/open5gs/open5gs/commit/b9717ee96582bb5a93923eafecbb032567041a85) ; [LICENSE](https://github.com/open5gs/open5gs/blob/b9717ee96582bb5a93923eafecbb032567041a85/LICENSE) ; [meson.build](https://github.com/open5gs/open5gs/blob/b9717ee96582bb5a93923eafecbb032567041a85/meson.build).
- [Quickstart, 21/12](https://open5gs.org/open5gs/docs/guide/01-quickstart/) ; [fonctions et limitations](https://open5gs.org/open5gs/features/) ; [support et licences](https://open5gs.org/open5gs/support/) consultés le 22/12.
- Recherche GitHub OSEF : aucun résultat retourné pour Open5GS. Le radar local du 21/12 recensait d'autres commits Open5GS ; pas de duplication de ces changements.

---

## Fiche source : OSEF-WATCH-20261222-SEMAPHORE

### OSEF-WATCH-20261222-SEMAPHORE — Restaurer l'automatisation, pas seulement la configuration

- Date de vérification : 22/12/2026. Semaphore UI, commit de développement bfc3bd1b70f2dc461bd916fc3d8d544a0a7c42c0, fusion PR #4536 le 21/12 à 22:44:34 UTC.
- Dernier tag stable rencontré : v2.20.26 publié le 16/12 ; inclusion du correctif dans un tag stable non confirmée. Version sémantique exacte de ce commit non confirmée. 
- Familles : automatisation, PRA, CI/CD. Décision **P1 tester, ne pas installer la branche de développement en production**, contrôler dès maintenant le runbook de l'édition déployée.
- Point d'entrée : OSEF Tech Intelligence ; rattachement aux comparatifs, Labs, Meetups et travaux PRA existants du Digital Workplace (références internes non reproduites).

## Besoin et faits
Si le serveur d'automatisation est perdu, restaurer un projet ne garantit pas la reprise des tâches planifiées. Le diff de la PR #4536 rafraîchit le pool des schedules lorsque la sauvegarde en contient. Le test ajouté vérifie qu'une tâche ponctuelle déjà échue devient inactive après restauration, ce qui démontre le rafraîchissement dans ce test. Aucun résultat CI ni exécution locale confirmés par OSEF. La documentation du projet précise que l'export JSON omet les valeurs des clés et les jetons d'alerte : ce n'est pas un backup complet du serveur.

## Qualification
- Cœur Community auto-hébergé : MIT vérifiée à la révision. **Open core** : la matrice officielle distingue Pro (workflows, stockage de secrets externe, runners par projet, journalisation structurée) et Enterprise (HA, RBAC étendu, exécuteur Kubernetes). Ces fonctions requièrent clé payante ; leur licence de code distincte n'a pas été confirmée. Ne pas généraliser la MIT à tous les composants. La documentation décrit export/import du projet et planification sans badge d'édition ; le test du correctif mentionne noLicense mais le binaire Community construit et son comportement ne sont pas vérifiés.
- Prix affiché par la page anglophone le 22/12 : configuration Pro minimale 20 USD/mois ou 199 USD/an HT (50 nœuds, 500 ressources, un utilisateur Pro, un runner projet, une instance). La page FR plus ancienne n'affiche pas le même montant ; demander confirmation avant tout devis. TCO local non établi ; Community sans licence payante déclarée.
- Maturité : pilote au commit, version stable antérieure à privilégier en production. Dépendances : Git, Ansible, DB Semaphore, runner, comptes sans root, secrets, DNS/TLS, fuseau horaire. Go 1.26.10 déclaré pour construire cette révision. Le JSON ne remplace pas les sauvegardes chiffrées DB/configuration ni les procédures de réinjection des secrets.
- Migration : garder les playbooks et inventaires versionnés, sauvegarde testée de la base et configuration, pas de suppression d'un projet réel ni de restauration avec schedules actifs pointant vers la production. Surveiller dernière exécution et prochaine échéance de chaque job ; risque de double lancement.

## Ce qui change
Le correctif vise l'état d'exécution des plans restaurés, pas simplement leur présence dans la base. La restauration opérationnelle doit inclure la reprise vérifiable des automatismes.

## Intérêt pour l’Afrique francophone
Pour une organisation opérant ses plateformes sur un VPS ou en cloud privé, les sauvegardes, contrôles et déploiements programmés sont critiques. Les équipes OSEF en horaires décalés peuvent standardiser une recette reproductible, avec un dépôt Git comme source de vérité et sans dépendre du poste d'un ingénieur.

## Action OSEF
- ADVISE : checklist sauvegarde complète vs export de projet, matrice Community/Pro/Enterprise.
- BUILD : compléter le Lab d’automatisation existant avec scénario PRA et tests de job programmé.
- OPERATE : ajouter alerte d'absence d'exécution, journal d'audit et preuve mensuelle de restauration après qualification. Proposer l'amendement aux travaux de sauvegarde et d’automatisation existants, ne pas créer un lab doublon. Maintenir règle PR-only et réinjection contrôlée des secrets.

## Lab à construire (extension)
**Objectif** : obtenir une reprise sûre des schedules. **Prérequis** : deux instances isolées, DB et sauvegarde fictives, dépôt Ansible de test, horaires UTC documentés, aucun accès à hôte réel.
1. Créer un job périodique inoffensif et un job ponctuel ; capturer la planification réelle.
2. Exporter, restaurer dans une nouvelle instance isolée, réinjecter uniquement des secrets fictifs.
3. Tester sur l'édition stable déployée puis, si nécessaire, sur le commit construit sans accès réseau de production ; observer le job périodique et le traitement du job échoué/échu.
4. Vérifier qu'un job ne se déclenche qu'une fois, et qu'aucun hôte réel n'est ciblé ; mesurer durée de reprise.
**Succès proposé** : reprise prouvée au moins deux cycles, aucune double exécution, job ponctuel expiré non exécuté, secrets réinjectés via procédure approuvée, journal complet. Aucun lab exécuté.

## Meetup afférent
Extension du Meetup comparatif existant : « Ansible & Semaphore : quand le planificateur doit redémarrer ». Ingénieurs BUILD/OPERATE, DSI, cloud providers, format 60 minutes ; export/reprise en sandbox, surveillance du prochain job. Pas d'événement supplémentaire sans validation.

## Upstream
[PR #4536](https://github.com/semaphoreui/semaphore/pull/4536) : correctif déjà fusionné. Proposer une amélioration documentaire ou un test sur Community uniquement si le résultat de laboratoire le justifie ; pas de nouvelle issue ouverte.

## Sources
- [Merge du 21/12](https://github.com/semaphoreui/semaphore/commit/bfc3bd1b70f2dc461bd916fc3d8d544a0a7c42c0) ; [LICENSE à cette révision](https://github.com/semaphoreui/semaphore/blob/bfc3bd1b70f2dc461bd916fc3d8d544a0a7c42c0/LICENSE) ; [go.mod](https://github.com/semaphoreui/semaphore/blob/bfc3bd1b70f2dc461bd916fc3d8d544a0a7c42c0/go.mod).
- [Releases](https://github.com/semaphoreui/semaphore/releases) ; [Settings](https://semaphoreui.com/docs/user-guide/projects/settings), [Schedules](https://semaphoreui.com/docs/user-guide/schedules), [Editions](https://semaphoreui.com/docs/editions), [tarifs](https://semaphoreui.com/pricing) consultés le 22/12.
- Rattachements internes conservés dans le dépôt spécialisé ; aucun détail d'issue privée reproduit.

---

## Fiche source : OSEF-WATCH-20261222-VAULTWARDEN

### OSEF-WATCH-20261222-VAULTWARDEN — Coffre de mots de passe : migration V2 et compatibilité des clients

- Date de vérification : 22/12/2026 ; édition auto-hébergée communautaire Vaultwarden 1.38.0.
- Fait : release publiée le 20/12 à 21:12:48 UTC (fenêtre élargie, hors 24 h). Tag signé selon GitHub ; non-prerelease.
- Famille : IAM, sécurité défensive, digital workplace. Décision : **P0 si une instance est déjà exploitée ; P1 pour une nouvelle adoption**. Proposition à valider ; pas de déploiement automatique.
- Dépôt transversal : OSEF Tech Intelligence. Rattachement au comparatif de coffres humains du Digital Workplace (référence interne non reproduite) ; ne pas confondre avec OpenBao (secrets machine).

## Besoin et faits primaires
Partage contrôlé des identifiants humains et révocation des accès lors des changements d'équipe. Le mainteneur identifie deux correctifs, relatifs à la gestion des rôles administratifs (GHSA-mjm7-vhfm-hjp7, score annoncé 6,8) et à l'inscription à la récupération de compte (GHSA-9f85-5g8x-mrr8, 5,7). Les deux avis restent privés au moment des notes : versions affectées, CVE et scénario précis non confirmés. Le serveur intègre le web vault 2026.11.5 ; les clients 2026.12.0+ nécessitent cette mise à jour, et les comptes nouveaux ou migrés en chiffrement V2 ne sont plus compatibles avec les clients antérieurs à 2026.10.1. La politique de récupération change de valeur par défaut. Connexion par passkey sur les clients indiqués par la release ; rôles personnalisés marqués expérimentaux. Ne pas promettre la compatibilité de chaque client.

## Qualification
- Licence du serveur : AGPL-3.0-only (LICENSE.txt + Cargo.toml au tag). Implémentation indépendante du serveur Bitwarden ; clients et web vault sont des composants distincts à inventorier avec leurs licences et versions propres, non vérifiées ici. Aucun droit au support officiel Bitwarden ; communauté Vaultwarden et éventuel contrat local distinct. Pas de module premium Vaultwarden identifié dans les notes ; ne pas assimiler aux éditions commerciales de Bitwarden. 
- Maturité : release stable, candidat production après recette ; rôles personnalisés expérimentaux ; aucune preuve de production pour ce tag.
- Dépendances : image vérifiée au digest, proxy HTTPS, base parmi SQLite/PostgreSQL/MySQL (manifeste Cargo), stockage persistant, SMTP pour les fonctions liées à l'email, clients compatibles. Clés/passkeys et accès d'urgence à tester.
- Risques : incompatibilités anciennes applications, changement de politique, perte d'accès en restauration, exposition du panneau d'administration, dépendance aux évolutions des clients. Sauvegarder base, pièces jointes, données persistantes et configuration ; restaurer en isolation avant de migrer. Vérifier procédure de migration V2 et possibilités de retour ; ne pas supposer qu'un downgrade est compatible. Prix de support, dimensionnement et TCO non confirmés.

## Ce qui change
Le changement de chiffrement rend la migration aussi importante que le patch. Il faut coordonner le parc serveur et clients et vérifier le parcours de récupération.

## Intérêt pour l’Afrique francophone
Un coffre auto-hébergé est une piste pour ESN, PME et équipes multi-sites ; tester impérativement les postes Windows, smartphones et télétravailleurs à connectivité intermittente. Aucune économie en FCFA démontrée.

## Action OSEF
- ADVISE : inventaire versions, matrice de compatibilité/récupération et analyse du modèle de menace.
- BUILD : recette en environnement isolé, sauvegarde restaurable et politique de gestion des comptes.
- OPERATE : seulement après validation ; runbook d'upgrade, contrôle des versions client, supervision et revue des accès. Piste commerciale hypothétique : service de gestion du coffre, pas une offre tarifée.

## Lab à construire
**Objectif** : reproduire une migration sans perte d'accès ni extension involontaire de privilèges. **Prérequis** : VM isolées, ancienne version réellement utilisée, 1.38.0, données et identifiants fictifs, clients représentatifs, SMTP de test, sauvegarde.
1. Documenter versions, digests et rôles ; exporter les éléments synthétiques et réaliser une sauvegarde.
2. Restaurer sur clone, vérifier récupération et droits, mettre à niveau le clone.
3. Tester connexion, synchronisation, partage, passkey, retrait d'un utilisateur et parcours V2 avec clients compatibles ; repérer les clients trop anciens sans modifier les postes réels.
4. Restaurer sauvegarde dans un environnement distinct et documenter le retour à l'état initial.
**Succès proposé** : tous les comptes et collections fictifs accessibles selon les droits attendus ; aucun droit supplémentaire ; preuve de restauration et aucun client du périmètre incompatible. Aucun test exécuté.

## Meetup afférent
« Coffres de mots de passe : mettre à niveau sans perdre l'accès ». DSI, RSSI, administrateurs et ESN. Atelier 60 minutes ; démonstration de la matrice de compatibilité, du parcours de récupération et de la restauration sur données fictives. Aucune date arrêtée.

## Upstream
[Discussions officielles](https://github.com/dani-garcia/vaultwarden/discussions) ; le README demande de signaler les problèmes au projet Vaultwarden, non au support Bitwarden. Proposer un rapport reproductible de compatibilité sans secrets ; aucune issue nouvelle ouverte.

## Sources
- [Release 1.38.0, 20/12/2026](https://github.com/dani-garcia/vaultwarden/releases/tag/1.38.0).
- [LICENSE.txt au tag](https://github.com/dani-garcia/vaultwarden/blob/1.38.0/LICENSE.txt) ; [Cargo.toml](https://github.com/dani-garcia/vaultwarden/blob/1.38.0/Cargo.toml) ; [README au tag](https://github.com/dani-garcia/vaultwarden/blob/1.38.0/README.md).
- [Politique et avis](https://github.com/dani-garcia/vaultwarden/security/advisories), consultés le 22/12.
- Rapprochement du 25/12 : la version 1.38.0 est également citée dans une analyse de décision Digital Workplace existante. Cette fiche WATCH documente le signal amont et les compléments de migration V2 ; elle ne crée aucun nouveau comparatif, Lab ou Meetup. Le lien détaillé demeure dans le périmètre privé.

---
Consolidation documentaire du 25/12/2026 : l’événement amont et le fichier de licence à la révision ont été relus de nouveau ; dates d’édition originales préservées. Références publiques uniquement. Aucun essai, déploiement, validation de production ni changement tarifaire OSEF. Les autres assertions (dont prix, dépendances et statut de support) restent à revalider avant décision.
