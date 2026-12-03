# LAB-OTEL-EBPF-PERFORMANCE-001 — Benchmark OpenTelemetry et eBPF

**Veille :** 3 décembre 2026. **Niveau / charge proposée :** P1 — avancé — 16–24 h. **Statut :** backlog non exécuté.

Source : https://www.cncf.io/blog/2026/12/02/lessons-from-production-scaling-opentelemetry-and-measuring-ebpf-overhead/
Extension #139 (batching) et #47 (agents), distincte par son protocole de mesure. PECI : livrable séparé à traiter dans son dépôt.
## Objectif et architecture
k6 → service HTTP synthétique Kubernetes → instrumentation A aucune / B SDK / C OBI → Collector → Prometheus/Grafana ; mesures indépendantes via cgroups et générateur de charge.
## Technologies et justification
Kind ou cluster Linux dédié pour reproductibilité ; SDK OTel pour instrumentation explicite ; OBI pour instrumentation eBPF ; Collector pour pipeline ; Prometheus/Grafana pour séries et ressources ; k6 pour charge constante. Vérifier exigences noyau et privilèges OBI, isoler les nœuds.
## Prérequis
Linux compatible eBPF, Kubernetes, Helm, Docker, HTTP, statistiques de base ; 4–8 vCPU/16 Go estimés. Pas de données réelles.
## Étapes
1. Épingler images et versions, documenter kernel et quotas ; déployer service et charge.
2. Mesurer baseline avec surveillance minimale identique dans tous les scénarios.
3. Exécuter A/B/C séparément, même débit et durée, échauffement puis trois répétitions au minimum ; randomiser l'ordre si possible.
4. Collecter CPU par requête, RAM, p50/p95/p99, débit, erreurs, volume exporté, cardinalité ; distinguer coûts application et pipeline.
5. Introduire un label synthétique à forte cardinalité puis le supprimer/agréger ; comparer séries et stockage.
6. Étudier batching et panne du backend en lien #139 ; traces d'agents et masquage en lien #47.
7. Documenter seuils propres au lab, pertes et biais ; nettoyer les ressources.
## Critères de validation
- [ ] Trois configurations comparables, trois répétitions chacune et données brutes.
- [ ] Surcoût calculé relativement à baseline, débit et erreurs contrôlés.
- [ ] Cardinalité avant/après documentée ; aucun secret dans la télémétrie.
- [ ] Budget d'observabilité proposé, limites kernel et privilèges explicites.
## Contribution upstream
Tests de performance et configurations minimales reproductibles. Ne pas présenter les chiffres STCLab comme résultats du lab.

## Gouvernance et preuves
Issue → branche → PR → CI → revue humaine → fusion. Aucun changement manuel de production. Données synthétiques, secrets exclus, versions et licences vérifiées avant exécution. Fournir README, scripts/manifests, architecture, résultats bruts, rapport de recette, limites, nettoyage et piste upstream. Aucune exécution ni performance acquise. Les sources sont reprises de la veille du 3 décembre et restent à revérifier avant exécution. Référence éditoriale : https://github.com/opensource-enterprise-factory/osef-tech-intelligence/pull/344.
