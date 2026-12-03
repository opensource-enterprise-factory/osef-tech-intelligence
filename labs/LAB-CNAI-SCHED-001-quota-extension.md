# LAB-CNAI-SCHED-001-quota-extension — Extension Kueue quotas, priorités et performances

**Veille :** 3 décembre 2026. **Niveau / charge proposée :** P1 — avancé — 8–12 h. **Statut :** backlog non exécuté.

Source : https://github.com/kubernetes-sigs/kueue/pulls (signaux du 2 décembre à confirmer).
Extension #261, pas de nouveau lab Kueue.
## Objectif et architecture
Namespaces A/B → LocalQueues → ClusterQueues/Cohort → Kueue → Jobs CPU synthétiques → métriques Prometheus.
## Technologies et justification
Kubernetes et Kueue pour admission et quotas ; Prometheus pour latence et transitions ; scripts Python ou shell pour répétitions et collecte.
## Prérequis
Kubernetes, Kueue, Jobs, quotas, cluster isolé ; version stable et fonctionnalités disponibles vérifiées.
## Étapes
1. Épingler versions ; définir capacités et quotas.
2. Soumettre jobs concurrents, puis libérer quota et créer une classe de priorité selon API supportée.
3. Mesurer délais admission, transitions, refus, préemption si activée.
4. Répéter avec charge croissante, documenter latences du scheduler.
5. Comparer comportement attendu et observé, séparer fonctions stables des propositions upstream.
## Critères de validation
- [ ] Respect des quotas et résultats de trois répétitions.
- [ ] Transitions et latences documentées, aucune perte silencieuse dans les cas testés.
- [ ] Aucun résultat GPU/DRA inféré des tests CPU.
## Contribution upstream
Cas de tests de quotas et documentation des limites.

## Gouvernance et preuves
Issue → branche → PR → CI → revue humaine → fusion. Aucun changement manuel de production. Données synthétiques, secrets exclus, versions et licences vérifiées avant exécution. Fournir README, scripts/manifests, architecture, résultats bruts, rapport de recette, limites, nettoyage et piste upstream. Aucune exécution ni performance acquise. Les sources sont reprises de la veille du 3 décembre et restent à revérifier avant exécution. Référence éditoriale : https://github.com/opensource-enterprise-factory/osef-tech-intelligence/pull/344.
