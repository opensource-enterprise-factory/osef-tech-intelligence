# LAB-OSPO-CONTRIBUTION-ECONOMICS-001 — Économie des forks et contribution upstream

**Veille :** 3 décembre 2026. **Niveau / charge proposée :** P0 — intermédiaire — 12–16 h. **Statut :** backlog non exécuté.

Source : https://www.linuxfoundation.org/blog/navigating-ai-and-digital-sovereignty-through-open-governance-perspectives-on-the-2026-state-of-open-source-in-europe-report
Complète #29, #167 et #303 sans reproduire l'audit de santé ni la conformité des contributions.
## Objectif et architecture
Dépôt upstream fictif → fork avec patch métier → releases simulées → CI de réintégration → journal des heures → modèle TCO comparatif.
## Technologies et justification
Git pour historique et conflits ; Python/pytest pour reproduire les releases et tests ; CSV et LibreOffice Calc ou Python pour un TCO transparent, sans dépendance commerciale.
## Prérequis
Git, Python, notions de licences et TCO ; poste Linux 2 vCPU/4 Go (estimation), dépôt de test autorisé.
## Étapes
1. Créer upstream et fork synthétiques, versions v1 à v4, et patch local documenté.
2. Définir les mêmes exigences métier pour les deux scénarios.
3. Simuler trois mises à niveau avec changements compatibles puis conflictuels ; mesurer temps actif, échecs CI et retests.
4. Simuler une contribution acceptée, retardée et refusée ; inclure revue, adaptation, maintenance résiduelle.
5. Calculer TCO sur trois ans : heures × coût chargé + support + CI + migration ; séparer coûts observés et hypothèses.
6. Analyser sensibilité fréquence des releases, taux d'acceptation et coût horaire.
## Critères de validation
- [ ] Trois cycles rejouables et deux stratégies comparables.
- [ ] Journal des mesures et tests fonctionnels réussis après intégration.
- [ ] TCO recalculable et scénario de rejet inclus.
- [ ] Aucun ratio européen extrapolé à l'Afrique ; décision argumentée.
## Contribution upstream
Proposer une correction générique documentée si pertinente, sans présumer son acceptation.

## Gouvernance et preuves
Issue → branche → PR → CI → revue humaine → fusion. Aucun changement manuel de production. Données synthétiques, secrets exclus, versions et licences vérifiées avant exécution. Fournir README, scripts/manifests, architecture, résultats bruts, rapport de recette, limites, nettoyage et piste upstream. Aucune exécution ni performance acquise. Les sources sont reprises de la veille du 3 décembre et restent à revérifier avant exécution. Référence éditoriale : https://github.com/opensource-enterprise-factory/osef-tech-intelligence/pull/344.
