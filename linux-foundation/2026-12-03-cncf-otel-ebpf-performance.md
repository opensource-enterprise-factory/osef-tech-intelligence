# CNCF — OpenTelemetry et coût de l'observabilité eBPF

**Veille :** 3 décembre 2026. **Publication :** 2 décembre 2026.
**Source primaire :** https://www.cncf.io/blog/2026/12/02/lessons-from-production-scaling-opentelemetry-and-measuring-ebpf-overhead/
**Statut :** transcription de la veille du jour, validation éditoriale avant fusion.

## Faits rapportés dans la veille
STCLab décrit des travaux d'optimisation de l'observabilité. La veille rapporte un passage de 58 844 à environ 1 200 séries métriques pour une dimension étudiée et un surcoût CPU d'environ 25 % par requête pour une configuration OBI particulière. Ces mesures ne sont pas des références universelles ; vérifier les conditions exactes dans l'article avant diffusion.

## Ce qui change
Un retour d'expérience souligne le coût de l'instrumentation et de la cardinalité et la nécessité de les mesurer.

## Intérêt pour l’Afrique francophone
Réduire les dépenses de calcul et de stockage et protéger les performances des applications critiques.

## Action OSEF
Enrichir les travaux OpenTelemetry #139, #140 et #47 plutôt que dupliquer les parcours généralistes. Livrable : benchmark et politique de budget d'observabilité. Prévoir un livrable PECI distinct.

## Lab à construire
LAB-OTEL-EBPF-PERFORMANCE-001 — avancé, extension proposée.
Objectif : quantifier les coûts d'instrumentation.
Prérequis : Linux, Kubernetes, OpenTelemetry, tests de charge.
Technologies candidates : OTel Collector, OBI, Prometheus, Grafana, k6.
Étapes : déployer une application synthétique ; établir une référence sans instrumentation ; tester séparément SDK et eBPF à charge comparable ; mesurer CPU, RAM, latence p50/p95/p99, débit, cardinalité et stockage ; vérifier privilèges et données sensibles ; documenter configurations et résultats.
Succès : benchmark reproductible, hypothèses explicites, budget et politique d'instrumentation.

## Meetup afférent
Observabilité Kubernetes : combien coûte réellement ce que vous mesurez ?
Public : SRE, DevOps, Platform Engineers, FinOps. Format : 90 minutes, démonstration comparative et discussion.

## Impact opérationnel et opportunité commerciale
Observability Performance & Cost Assurance : audit, optimisation, exploitation et suivi des coûts.

## Contribution upstream
Tests de performance, documentation et configurations reproductibles.

## Limites
Résultats propres à STCLab, non revérifiés indépendamment lors du dépôt. Aucun benchmark OSEF réalisé ; compatibilité noyau, privilèges et licences à qualifier. Lab et meetup non programmés.
