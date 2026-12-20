# UX: feedback, analytics et valeur économique

## Relier recherche et décision (chap. 4, p. PDF 395–452)

- Combiner trois sources: retours déclarés (entretiens, sondages courts), comportement observé (tests de tâches, événements autorisés) et opération (tickets, erreurs, assistance). Une mesure comportementale indique ce qui arrive, pas nécessairement pourquoi. Rechercher les contradictions et valider les hypothèses auprès des personnes concernées.
- Demander un retour après un moment pertinent, sans bloquer le travail; éviter sondages répétitifs, questions orientées et récompenses qui biaisent les réponses. Inclure retours négatifs, utilisateurs peu actifs, novices et experts. Segmenter par rôle, tâche, contexte, ancienneté, appareil ou plan avec effectifs suffisants; éviter d’exposer les individus. Consigner le contexte, la gravité, fréquence et impact.
- Transformer le constat en hypothèse, proposition, responsable, métrique et test; prioriser sécurité, perte de travail, blocage, fréquence et valeur, puis friction et esthétique. Rendre visible la boucle de résolution aux utilisateurs si utile. Collecter le minimum de données, éviter les contenus de champs et secrets, respecter les paramètres de suivi et les règles applicables; ne pas installer d’outil de tracking sur une production sans autorisation.

## Définir les mesures (chap. 1 p. PDF 159–173; chap. 10 p. 769–788)

| Indicateur | Définition opérationnelle | Limite |
| --- | --- | --- |
| Activation | Utilisateurs éligibles d’une cohorte ayant atteint le premier résultat utile dans un délai défini / éligibles | Définir événement, fenêtre, rôle, unité |
| Time to value | Temps entre point de départ défini et premier résultat utile; médiane et distribution | Afficher aussi les non-activés et censures, éviter biais des seuls succès |
| Réussite tâche | Tâches menées à un résultat correct / tentatives observées | Préciser conditions, séparer abandon et erreur |
| Adoption | Utilisateurs ou comptes éligibles qui utilisent réellement une fonctionnalité sur la fenêtre | Distinguer essai et usage récurrent |
| Rétention | Cohorte initiale encore active selon un événement et une fenêtre définis / cohorte initiale éligible | Cadence du métier; séparer rétention compte et utilisateur, usage et abonnement |
| Churn | Comptes payants perdus pendant période / comptes payants au début, selon définition explicite | Distinguer annulation, non-renouvellement et usage faible |
| DAU / MAU | Utilisateurs uniques actifs par jour / par mois, événement significatif et convention de moyenne documentés | Pertinence selon fréquence d’usage; ne pas viser une fréquence artificielle |
| ARPU | Revenu de période / population définie sur la même période | Préciser compte/utilisateur, payant/actif, brut/net |
| Valeur vie client | Estimation du revenu ou de la marge sur la durée de relation, avec méthode et hypothèses | Éviter de confondre revenu et profit, incertitude élevée |
| NPS / CSAT | Satisfaction ou recommandation mesurée avec questionnaire et période explicites | Taille, biais de réponse, non-causalité |
| Engagement, croissance, durée session, rebond | Définir actions, population, période et dénominateur avant mesure | Durée élevée peut signifier difficulté; engagement ne vaut pas résultat métier |
| Incidents / support | Erreurs par tentative; tickets par utilisateur ou compte; temps de résolution | Séparer changement de volume, gravité et cause |

Ne pas imposer de seuils génériques (notamment activation 25–30 % citée par le livre). Choisir les métriques associées au besoin; comparer à une baseline interne et au résultat métier.

## Plan de mesure et expérimentation

1. Énoncer problème et hypothèse: « La duplication des champs surface ralentit le devis »; choisir événement de succès, garde-fous (erreurs, abandon, qualité et sécurité), segments et période.
2. Documenter événements, horodatage, identifiant pseudonyme, contexte minimal, dénominateur et exclusions; distinguer une intention (clic), une opération commencée et son succès confirmé. Vérifier instrumentation sur parcours de test sans données sensibles.
3. Établir la baseline et convenir d’un critère de réussite. Tester avec tâches et données représentatives; si expérimentation contrôlée possible, répartir de façon adaptée (compte ou utilisateur, attention aux effets inter-comptes), considérer taille d’échantillon et incertitude. Sinon, comparer avant/après en signalant les facteurs externes; ne pas attribuer causalité par défaut.
4. Examiner impact par rôle, appareil, ancienneté et volume. Documenter résultats, limites, compromis et prochaine décision; ne pas optimiser une métrique au détriment de la fiabilité ou de la liberté de choix.

## ROI du design (chap. 11, p. PDF 789–818)

- Définir horizon, référence, investissements (recherche, design, développement, QA, migration, formation, outils, maintenance et suivi) et bénéfices attribuables. Séparer mesurés, estimés et non monétisés; éviter double comptage.
- Conversion: trafic éligible × variation absolue du taux × contribution nette par conversion sur la période, avec conditions comparables. Ne pas multiplier directement le revenu existant par une hausse du taux de conversion. Rétention: comptes à risque × variation de rétention × marge future estimée (tenir compte des autres facteurs). Productivité: volume de tâches × minutes économisées / 60 × coût horaire chargé, en distinguant capacité libérée et économies encaissées. Support: variation de tickets × coût moyen pertinent; inclure coût de l’accompagnement.
- ROI = (bénéfices attribuables − coûts totaux) / coûts totaux × 100, avec coûts non nuls. Construire scénarios prudent, central et favorable et distinguer projection et constat. Documenter les effets qualitatifs sans leur attribuer une valeur monétaire arbitraire; tenir compte du coût d’opportunité, incertitude et horizon. Utiliser la marge ou contribution plutôt que confondre chiffre d’affaires et bénéfices.
- Exemple hypothétique: 500 devis/mois, 4 minutes économisées par devis, coût chargé 120 AED/h → 4 000 AED/mois de capacité libérée si le temps est réellement économisé. Pour un projet à 12 000 AED et 500 AED/mois de maintenance, sur 6 mois : bénéfices estimés 24 000 AED, coût 15 000 AED, ROI potentiel 60 %; si la capacité n’est pas valorisable, ne pas présenter ce montant comme gain de trésorerie. Tester temps, qualité du devis et adoption avant d’extrapoler.

## Application au métier (adaptation)

- Lead Gen: délai contact qualifié → action, tâches réussies, doublons et erreurs, utilisateurs actifs selon cadence commerciale; distinguer emails préparés des emails réellement transmis. Ne jamais optimiser volume d’envoi au mépris des autorisations.
- Costing Calculator: temps premier devis utilisable, taux de génération réussie, corrections de tarifs, reprises de brouillon, taux d’export; conversion devis → commande seulement si les données de vente le permettent.
- Spatial-IQ: première mesure ou asset retrouvé, temps de tâche, provenance comprise, reprise après problème réseau, utilisateurs actifs par portefeuille et valeur client; ne pas confondre précision réelle et satisfaction.
- Audit site B2B: visites éligibles → service/projet → formulaire → demande valide → lead qualifié, suivant le consentement et les données disponibles. Mesurer le parcours entier et la qualité des demandes.

**Source:** Penumarthy (2024), chap. 1, 4, 10, 11. Les formulations d’indicateurs et le modèle économique sont des adaptations; les nombres de l’exemple sont hypothétiques. L’exemple du livre p. 816 extrapole une hausse de conversion au revenu des abonnés existants; ne pas reprendre ce calcul sans modèle d’acquisition et période. Les anecdotes et benchmarks ne prouvent pas l’impact des changements.
