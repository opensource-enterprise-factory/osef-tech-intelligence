# LAB-CHINA-XR-OPENXR-001 — Qualification openKylin XR / OpenXR

**Veille :** 3 décembre 2026. **Niveau / charge proposée :** P2 — avancé — 12–20 h hors matériel. **Statut :** backlog non exécuté.

Sources : https://www.openkylin.top/news/4254-en.html ; https://www.openkylin.top/news/4253-cn.html
Complète #32 (distribution) et #49 (RV-EAI), sans refaire l'installation Linux générale.
## Objectif et architecture
Registre composants/licences → VM ou QEMU → environnement XR si artefacts accessibles → runtime OpenXR/compositeur → application 3D synthétique → rapport de portabilité. Phase matérielle facultative après décision.
## Technologies et justification
QEMU pour exploration sans achat ; OpenXR pour interface XR standard ; Vulkan/Wayland si requis par les artefacts ; Blender ou FreeCAD pour scène synthétique, pas de présomption de compatibilité ; Git pour preuves.
## Prérequis
Linux, virtualisation, graphisme 3D ; 8 vCPU/16 Go estimés ; vérifier accès aux artefacts, architecture, pilotes, licences et exigences GPU.
## Étapes
1. Recenser dépôts, images, checksums, versions, licences et composants non publiés.
2. Vérifier disponibilité de l'émulation documentée et support réel ARM64/x86/RISC-V.
3. Installer uniquement selon procédure officielle dans VM isolée ; sinon documenter blocage et tester un exemple OpenXR indépendant, explicitement distinct.
4. Vérifier lancement, rendu et entrée simulée d'une scène simple ; enregistrer erreurs.
5. Mesurer ressources hôte et reproductibilité ; ne pas extrapoler performances matérielles.
6. Produire matrice go/no-go et prérequis d'une phase réelle.
## Critères de validation
- [ ] Inventaire vérifiable de chaque composant et licence ou statut inconnu.
- [ ] Procédure reproduite ou blocage démontré avec preuves.
- [ ] Matrice architectures/compatibilité et distinction simulation/matériel.
- [ ] Aucun achat ni usage industriel/médical validé par défaut.
## Contribution upstream
Documentation, rapports de portabilité et tests reproductibles auprès des projets concernés.

## Gouvernance et preuves
Issue → branche → PR → CI → revue humaine → fusion. Aucun changement manuel de production. Données synthétiques, secrets exclus, versions et licences vérifiées avant exécution. Fournir README, scripts/manifests, architecture, résultats bruts, rapport de recette, limites, nettoyage et piste upstream. Aucune exécution ni performance acquise. Les sources sont reprises de la veille du 3 décembre et restent à revérifier avant exécution. Référence éditoriale : https://github.com/opensource-enterprise-factory/osef-tech-intelligence/pull/344.
