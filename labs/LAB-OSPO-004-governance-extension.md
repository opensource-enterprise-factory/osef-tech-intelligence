# LAB-OSPO-004-governance-extension — Atelier gouvernance et prévention de la capture

**Veille :** 3 décembre 2026. **Niveau / charge proposée :** P1 — intermédiaire — 6–8 h. **Statut :** backlog non exécuté.

Source : https://opensource.org/blog/evolving-how-osi-is-supervised-an-update-from-the-board-governance-wg
Extension non logicielle #167, utile à OpenAwale ; pas de nouveau lab logiciel.
## Objectif et architecture
Membres fictifs → matrice de représentation → règles de nomination → simulation de votes et récusations → registre de décisions → charte à relire juridiquement.
## Technologies et justification
Markdown/Git pour versionner la charte et ses revues ; CSV ou tableur pour simuler sièges, votes et conflits ; Python facultatif pour vérifier les règles déterministes.
## Prérequis
Notions de gouvernance, conflits d'intérêts, licences ; animateur et participants jouant des rôles fictifs.
## Étapes
1. Relire l'annonce OSI, séparer règle adoptée et mise en œuvre prévue.
2. Définir catégories de membres et scénarios de financement.
3. Simuler nominations, renouvellements et concentration d'un groupe.
4. Tester récusation, quorum, publication des décisions et séparation financement/vote.
5. Documenter exceptions, désaccords et soumettre la charte à revue juridique locale.
## Critères de validation
- [ ] Trois scénarios dont capture et conflit d'intérêts.
- [ ] Matrice de représentation et registre de décisions traçables.
- [ ] Charte proposée, limites juridiques explicites ; aucune affiliation présumée.
## Contribution upstream
Partager un retour documenté via consultation publique si ouverte.

## Gouvernance et preuves
Issue → branche → PR → CI → revue humaine → fusion. Aucun changement manuel de production. Données synthétiques, secrets exclus, versions et licences vérifiées avant exécution. Fournir README, scripts/manifests, architecture, résultats bruts, rapport de recette, limites, nettoyage et piste upstream. Aucune exécution ni performance acquise. Les sources sont reprises de la veille du 3 décembre et restent à revérifier avant exécution. Référence éditoriale : https://github.com/opensource-enterprise-factory/osef-tech-intelligence/pull/344.
