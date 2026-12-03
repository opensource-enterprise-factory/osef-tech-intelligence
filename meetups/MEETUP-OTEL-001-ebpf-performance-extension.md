# MEETUP-OTEL-001-ebpf-performance-extension — Observabilité Kubernetes : combien coûte ce que vous mesurez ?

Veille : 3 décembre 2026. Rattachement : #140, #144.
Source : https://www.cncf.io/blog/2026/12/02/lessons-from-production-scaling-opentelemetry-and-measuring-ebpf-overhead/
Lab associé : LAB-OTEL-EBPF-PERFORMANCE-001 (PR #345).

## Public et enjeux
SRE, DevOps, Platform Engineers, FinOps, RSSI. Objectif : Observabilité Kubernetes : combien coûte ce que vous mesurez ?

## Programme proposé
90 min : 10 contexte STCLab et limites ; 15 architecture SDK/OBI/Collector ; 25 comparaison baseline/SDK/eBPF ; 15 cardinalité et batching ; 15 budget et privilèges ; 10 questions

## Démonstration
k6, service synthétique, Prometheus/Grafana et cgroups ; trois répétitions à charge identique ; CPU/requête, p95, débit, erreurs, séries ; aucun chiffre STCLab assimilé à OSEF

## Intervenants potentiels (profils non confirmés)
Auteur STCLab via canal officiel, mainteneur OTel/OBI, SRE bancaire, FinOps et ingénieur PECI/OSEF

## Opportunités commerciales
ADVISE audit coût/cardinalité ; BUILD optimisation Collector ; OPERATE budgets et SLO ; banques, fintechs, cloud. Proposer un échange de découverte volontaire et mesurer les demandes qualifiées, sans revenu garanti.

## Livrables et succès
Benchmark, politique de budget, grille comparative.

## Préparation et validation
- [ ] Relire les sources, dates, licences et statut upstream.
- [ ] Confirmer responsable, intervenants, modérateur et consentements avant annonce.
- [ ] Répéter la démo isolée et prévoir un atelier de secours.
- [ ] Relire slides, scripts et README par PR ; valider accessibilité et code de conduite.
- [ ] Valider date, lieu, budget, inscriptions avant publication.
- [ ] Après tenue : RETEX, présence et satisfaction agrégées, suivi commercial avec consentement.
## Gouvernance
Proposition non programmée ; sources reprises de la veille et non revérifiées indépendamment. Aucun intervenant contacté, partenaire, sponsor, résultat ou contrat confirmé. PR-only, données synthétiques. Références : https://github.com/opensource-enterprise-factory/osef-tech-intelligence/pull/344 et https://github.com/opensource-enterprise-factory/osef-tech-intelligence/pull/345 (guides proposés).
