# OSEF ADVISE — Guide d’entretien DG & DSI : Stratégie Open Source 2027

**Version 1.0 — 27 décembre 2026 | Lionel SAKITI — OSEF | DOCUMENTED / TO_VALIDATE.**
Guide de découverte de 30 minutes à l’intention des DG, DSI et responsables de transformation des institutions financières africaines : banques, IMF/SFD, établissements de paiement, fintechs. Support de qualification, pas un audit, une certification ou un devis. [PDF A4 remplissable (7 pages, 33 champs)](./Guide_entretien_DG_DSI_Strategie_Open_Source_2027_OSEF.pdf).

## 1. Conduite de l’entretien (30 min)

| Minutes | Objectif | Résultat |
|---|---|---|
| 00–03 | Installer la confiance | Cadrer et préciser le rôle de l’interlocuteur |
| 03–08 | Écouter les enjeux | Priorités métier, financières et IT |
| 08–18 | Diagnostiquer | Examiner les 8 axes et noter les preuves |
| 18–25 | Argumenter | Relier 2 ou 3 bénéfices aux enjeux exprimés |
| 25–30 | Conclure | Reformuler, proposer un cadrage et convenir de la suite |

**Ouverture :** « Mon objectif n’est pas de remplacer tous vos logiciels propriétaires. Je souhaite comprendre vos priorités et identifier où l’Open Source peut contribuer à la performance, à la résilience et à l’autonomie de votre institution, tout en maîtrisant les risques. » Écouter avant de proposer ; ne pas promettre d’économies, de conformité ou de migration sans diagnostic.

## 2. Questions de découverte

**DG — valeur, risques et stratégie**
- Quelles sont vos trois grandes priorités stratégiques pour 2027 ?
- Quels investissements numériques doivent produire des résultats mesurables ?
- Où les coûts technologiques ou les renouvellements de contrats pèsent-ils le plus ?
- Quelles dépendances fournisseurs limitent votre pouvoir de négociation ou votre autonomie ?
- Quels délais de lancement de services constituent un frein business ?

**DSI — architecture et capacité d’exécution**
- Quels chantiers de modernisation sont prioritaires : paiements, core banking, data, cloud ou cybersécurité ?
- Quels composants Open Source utilisez-vous déjà, y compris dans les solutions éditeurs ?
- Quels services sont les plus critiques en matière de disponibilité et de reprise ?
- Disposez-vous de compétences internes, d’un support contractuel et de procédures de mise à jour ?
- Comment gérez-vous les licences, les dépendances logicielles et la sécurité de la chaîne d’approvisionnement ?

**DG et DSI**
- Qui arbitre les choix technologiques et qui porte la responsabilité métier ?
- Quel résultat concret justifierait un pilote ou l’élaboration d’une stratégie ?
- Quels impératifs de conformité, d’hébergement ou d’audit faut-il examiner localement ?

Relancer : « Pouvez-vous me donner un exemple récent, son impact et la manière dont vous le mesurez ? »

## 3. Grille exploratoire de maturité

0 = absent ; 1 = informel ; 2 = partiel ; 3 = structuré et mesuré ; N/E = non évalué. Noter une preuve ou un écart, jamais une impression.

| Axe | Question / preuve recherchée | Note | Observation |
|---|---|---|---|
| Stratégie | Politique Open Source formalisée et alignée sur le plan stratégique ? | | |
| Inventaire | Composants, versions, dépendances et propriétaires connus ? | | |
| Gouvernance | Rôles, décisions et validations définis ? | | |
| Économie | Comparaison des coûts complets, support et alternatives ? | | |
| Sécurité | Vulnérabilités, mises à jour, SBOM et risques supply chain suivis ? | | |
| Licences | Obligations de licence et redistribution contrôlées ? | | |
| Compétences | Savoir-faire, formation et maintenance planifiés ? | | |
| Contribution | Politique de collaboration et contribution aux communautés ? | | |

Total : ___ / 24 ; axes notés : ___ / 8. Interpréter seulement si les huit axes sont notés : 0–6 initial ; 7–12 émergent ; 13–18 structuré ; 19–24 stratégique. Si N/E : diagnostic incomplet, compléter avant tout classement. Seuils internes proposés, ni norme ni benchmark sectoriel.

## 4. Arguments adaptés à la direction

| Levier | Argument / condition de réussite | Indicateurs à définir avec l’institution |
|---|---|---|
| Maîtrise des coûts | Comparer licences, intégration, hébergement, exploitation, sécurité, compétences et sortie | TCO 3 ans, coûts évités nets |
| Innovation et rapidité | Réutiliser les briques éprouvées et automatiser les livraisons ; vérifier qualité et maintenabilité | Délai de mise en production, fréquence de livraison |
| Autonomie | Standards ouverts, portabilité, réversibilité et alternatives à la dépendance | Sorties testées, dépendances critiques documentées |
| Sécurité et résilience | Gouverner inventaire, CVE, mises à jour, SBOM, reprise et support ; visibilité du code insuffisante à elle seule | Délai de correction, tests de restauration réussis |
| Compétences et écosystème | Formation, intégration locale et contribution encadrée ; capacité d’exploitation durable | Compétences validées, support interne |

Repères indiqués dans l’infographie fournie *The 2026 State of Open Source in Financial Services*, The Linux Foundation, novembre 2026 : 88 % valeur pour l’avenir de leur organisation ; 88 % mise sur le marché plus rapide ; 87 % productivité améliorée ; 58 % ont mis en place un OSPO. Données globales, non spécifiques à l’Afrique, non vérifiées indépendamment ici ; ne pas utiliser comme promesse de résultat client.

## 5. Objections et réponses

| Objection | Réponse |
|---|---|
| L’Open Source est moins sécurisé | Évaluer gouvernance, maintenance, contrôles et support pour chaque composant. |
| Nous utilisons déjà Linux ou PostgreSQL | Cartographier les usages, vérifier stratégie, règles et indicateurs. |
| Qui garantit le support ? | Évaluer prestataires, engagements contractuels, compétences et escalade. |
| Est-ce conforme à la réglementation ? | Faire valider les exigences applicables par les fonctions risque/conformité ; aucune garantie liée au modèle de licence. |
| Nous n’avons pas les compétences | Transfert, périmètre pilote et support réaliste. |
| Risque de perdre le support éditeur | Vérifier contrats, certifications et compatibilités ; conserver les briques nécessaires. |
| Maintenance trop chère | Comparer les coûts complets à périmètre, durée et niveau de service identiques. |
| Nous ne changerons pas le core banking | Pas nécessaire ; commencer par observabilité, API, tests ou périphérie. |
| Nous avons déjà une stratégie digitale | Y intégrer achats, risques, architecture, compétences et mesure de valeur Open Source. |
| Pas de budget | Cadrer à faible périmètre et chiffrer avant décision d’investissement. |

## 6. Suite ADVISE : trajectoire indicative (90 jours)

| Phase | Travaux | Livrable |
|---|---|---|
| J1–30 | Inventaire, criticité, risques, contrats, licences, maturité, coûts, compétences | État des lieux et enjeux priorisés |
| J31–60 | Objectifs, principes, gouvernance/OSPO, politique, indicateurs et rôles | Stratégie et modèle de gouvernance |
| J61–90 | Cas d’usage, pilotes, budget, ressources, jalons, compétences | Feuille de route et décision de lancement |

OSPO : fonction transverse adaptable (DSI, sécurité, achats, juridique, conformité, métiers), pas nécessairement un service distinct. Trajectoire à cadrer, pas engagement de durée, devis ou nouvelle offre/SKU.

**Conclusion :** « Si je résume, vos priorités sont [A], [B] et [C]. Nous pourrions cadrer une stratégie Open Source adaptée à votre contexte, sans perturber vos systèmes critiques. Seriez-vous disposé à réunir les responsables concernés pour définir le périmètre du diagnostic ? »

Obtenir le besoin/résultat, le sponsor et les fonctions à associer, le périmètre et les informations nécessaires, puis une action, un responsable et une date. Faire valider livrables et modalités avant toute mission.

## 7. Fiche de compte rendu — modèle vierge

**À remplir exclusivement en privé. Ne jamais publier une fiche complétée ou joindre des données client/prospect à cette issue ou ce dépôt public.**

| Champ | À renseigner |
|---|---|
| Institution / pays-zone | |
| Interlocuteur / fonction / date | |
| Trois priorités stratégiques exprimées | |
| Maturité /24 (ou incomplet), axes à approfondir / preuves manquantes | |
| Cas d’usage et bénéfice attendu | |
| Freins, risques, contraintes réglementaires à vérifier | |
| Sponsor / fonctions à associer | |
| Budget / décision (à qualifier) | |
| Statut : à approfondir, cadrage convenu, reporté, non intéressé | |
| Prochaine action et responsable | |
| Date du prochain échange / atelier, accord et suivi convenu | |

## 8. Rattachements commerciaux (complément au PDF)

- Méthode [OSPO-METHOD-003 #166](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/166) ; catalogue [Open Source Advisory #170](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/170) ; acquisition et pilotes [#171](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/171) ; catalogue central [#251](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/251) et transformation commerciale [#487](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/487).
- Qualification transversale : [COSS-OFFER-001 Audit TCO et stratégie #242](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/242) ; si gouvernance licences/SBOM documentée, [COSS-OFFER-006 OSPO Compliance & SBOM #247](https://github.com/opensource-enterprise-factory/osef-tech-intelligence/issues/247).
- Secteur financier, selon besoin réellement exprimé : [#126 Financial DevSecOps](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/126) (sécurité supply chain), [#127 Payment Reliability](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/127) (fiabilité des transactions), [#128 Open Core Banking](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/128) (architecture/moteur/API), [#129 Microfinance Transformation](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/129) (diagnostic SI et gouvernance de migration). Pas d’affectation automatique, pas de double facturation des diagnostics ou livrables communs.
- [Registre de 50 comptes cibles UEMOA/CEMAC #137](https://github.com/opensource-enterprise-factory/osef-open-source-payment-banking-labs/issues/137) : réutiliser l’identifiant existant ; revalider identité et rôle, autorisation et besoin ; aucun nouveau compte, score prérempli, contact ou changement de statut. Les 50 comptes ne constituent pas des leads qualifiés. Conserver les comptes rendus dans un CRM privé, avec minimisation des données.
- Les étapes : découverte consentie → besoin et sponsor qualifiés → diagnostic ADVISE cadré selon catalogue → proposition puis éventuels BUILD/OPERATE distincts selon preuves, validation et contrat. Ne pas compter l’entretien comme vente. Les SKU, tarifs, coûts, SLA, prévisions et gates historiques restent inchangés.

**Validation :** modèle documentaire à relire et tester sur un cas simulé anonymisé avant usage contractuel ; aucune mise en œuvre, mission, contact, nouveau Lab ou Meetup n’est revendiqué.
