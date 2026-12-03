# LAB-AGENT-QA-001-research-extension — Extension recherche documentaire et validation des livrables DeerFlow

**Veille :** 3 décembre 2026. **Niveau / charge proposée :** P1 — avancé — 12–16 h. **Statut :** backlog non exécuté.

Source : https://github.com/bytedance/deer-flow/pulls (signaux #8905, #8902, #8899, #8889 de la veille, statut à confirmer).
Rattachement #31 (QA), #27 (audit multi-agents) et #47 (traces) ; pas de nouveau lab généraliste.
## Objectif et architecture
Corpus HTTP local daté → agent DeerFlow (si version et licence validées) → collecte des sources → validation JSON Schema → journal de provenance → évaluateur pytest.
## Technologies et justification
Python/pytest pour assertions déterministes ; JSON Schema pour contrats ; serveur HTTP local pour vérité terrain ; OpenTelemetry pour traces sans secrets ; Docker Compose pour isolation.
## Prérequis
Python, HTTP, JSON, agents IA, Docker ; ressources estimées 4 vCPU/8 Go hors modèle ; modèle local ou API approuvée et budget borné.
## Étapes
1. Créer 20 documents fictifs avec URL, dates, doublons et réponses attendues.
2. Définir liste de domaines autorisés et schéma de livrable (source, date, citation, statut).
3. Exécuter les recherches et comparer résultats à la vérité terrain ; tester sources absentes, anciennes et non autorisées.
4. Injecter des sorties de sous-agents invalides et vérifier rejet explicite.
5. Répéter trois fois, mesurer couverture, précision de citations, doublons, coûts et latence sur corpus complet.
6. Tracer erreurs et décisions, consigner version et configuration ; produire rapport.
## Critères de validation
- [ ] Toutes les citations retenues résolvent vers le corpus autorisé.
- [ ] Sorties invalides rejetées ; omissions et erreurs explicitement comptées.
- [ ] Résultats bruts de trois runs et métriques calculées sur dénominateur connu.
- [ ] Aucune publication automatique ni accès à des données réelles.
## Contribution upstream
Tests de traçabilité, validation de contrats et documentation ; vérifier statut des PR avant contribution.

## Gouvernance et preuves
Issue → branche → PR → CI → revue humaine → fusion. Aucun changement manuel de production. Données synthétiques, secrets exclus, versions et licences vérifiées avant exécution. Fournir README, scripts/manifests, architecture, résultats bruts, rapport de recette, limites, nettoyage et piste upstream. Aucune exécution ni performance acquise. Les sources sont reprises de la veille du 3 décembre et restent à revérifier avant exécution. Référence éditoriale : https://github.com/opensource-enterprise-factory/osef-tech-intelligence/pull/344.
