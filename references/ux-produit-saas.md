# UX produit SaaS: de la découverte à l’usage récurrent

## Cadrer le travail réel

- Identifier rôles, objectifs, fréquence, données, droits, contraintes et coût d’une erreur. Distinguer l’acheteur, l’administrateur et l’utilisateur quotidien; leurs objectifs et leur définition de la valeur peuvent diverger.
- Décrire une tâche complète avec entrée, résultat utile, prochaine action et conditions exceptionnelles; repérer les étapes sans valeur. Choisir les fonctionnalités selon la tâche et leur fréquence, plutôt que reproduire le menu du concurrent.
- Pour une refonte, conserver les repères utiles, raccourcis, paramètres et fonctions existantes; inventorier les dépendances et prévoir la transition. Tester les nouveaux et anciens utilisateurs séparément.

## Onboarding continu (chap. 1, p. PDF 15–173)

| Étape | But | Vérification |
| --- | --- | --- |
| Découverte / aha | Comprendre comment le produit répond à son problème | L’utilisateur peut expliquer le bénéfice et le prochain pas |
| Activation | Obtenir un premier résultat réel | Événement d’activation défini par rôle: devis généré, première mesure enregistrée, etc. |
| Adoption | Intégrer les tâches habituelles dans le produit | Répétition de l’action utile à la cadence adaptée au métier |
| Rétention | Continuer à obtenir de la valeur | Cohortes et motifs d’abandon; ne pas assimiler toute inactivité à un échec |
| Expansion | Découvrir une fonction ou offre complémentaire réellement utile | Utilisation durable, sans imposer achat ni promotion intrusive |

- Réduire la configuration initiale aux données indispensables; fournir des valeurs par défaut sûres et des exemples clairement fictifs. Proposer des modèles, imports ou démonstrations quand ils évitent une page vide. Permettre de passer, reprendre ou retrouver les aides; les tutoriels ne doivent pas empêcher la tâche.
- Donner des indications contextuelles et une progression réelle pour les étapes nécessaires. Montrer la valeur tôt, demander les préférences au bon moment, différer intégrations et options avancées jusqu’à leur utilité. Expliquer les permissions, les données demandées et pourquoi.
- Prévoir l’accompagnement des utilisateurs existants lors des changements, la découverte des fonctions nouvelles et l’assistance en autonomie. Les récompenses, badges, notifications et recommandations personnalisées sont optionnels: tester leur utilité, éviter la pression, permettre de les désactiver. Ne pas obliger une communauté, un profil complété ou une démonstration si cela ne sert pas le travail.
- Mesurer la première valeur par action métier et par rôle, pas par nombre de clics sur un tutoriel; examiner les abandons par étape (voir ux-mesure-et-roi.md).

## Architecture de l’information (chap. 2, p. PDF 174–236)

- Construire le vocabulaire à partir des objets et tâches du métier; utiliser les mêmes libellés dans menus, actions, recherche, aide et notifications. Grouper par fonction et non par organisation interne du code. Donner un emplacement stable aux actions principales et indiquer la section active.
- Préférer des menus courts et cohérents, des liens contextuels entre objets liés, des raccourcis pour les tâches fréquentes et des options avancées visibles au moment pertinent. Ne pas cacher les actions essentielles derrière des icônes ambiguës. Associer texte aux icônes peu familières; position et couleur ne suffisent pas.
- Recherche adaptée aux objets avec filtre, tri, résultats pertinents, absence de résultat, effacement des filtres et récupération des erreurs; conserver le contexte lors d’un aller-retour entre liste et détail. Tester les termes métier, variantes et données volumineuses. Préserver les permissions sur tous les résultats.
- Vérifier chaque rôle sur desktop et mobile avec une tâche réelle: trouver, comprendre, agir, revenir sans perdre le contexte. Adapter les interactions au périphérique au lieu de réduire simplement la maquette.

## UI, microcopy et design system (chap. 3, p. PDF 237–394)

- Appliquer les principes des références historiques: proximité, similarité et continuité regroupent les informations; contraste, alignement, espaces et typographie rendent la tâche dominante visible. Faire des cibles d’action facilement atteignables, suffisamment grandes et espacées; tester clavier, souris et toucher.
- Définir des composants et leurs états avec tokens de couleur, taille, typographie et espacement, libellés cohérents, focus, retour visuel et règles d’usage. Garder les actions récurrentes prévisibles sur les appareils; adapter la densité quand nécessaire. Préserver les conventions de plateforme utiles.
- Distinguer informations, actions, statuts et exceptions. Réserver les animations aux transitions ou retours utiles, permettre leur réduction; éviter images génériques, ornement et interactions qui ralentissent la tâche. Evaluer les signes et symboles selon le public et sa culture.
- Rédiger les textes d’interface pour guider une action: verbe + objet, labels persistants, format attendu, résultat et prochaine étape. Ex. « Générer le devis PDF » plutôt que « OK »; « Aucun contact ne correspond à ces filtres. Effacer les filtres » plutôt qu’un écran vide; confirmation explicite pour une action irréversible. Adapter le ton au contexte, sans infantiliser ni promettre un résultat non réalisé.

## Personnalisation et états utilisateur (chap. 7, p. PDF 594–621; chap. 3, p. 375 et suiv.)

- Définir un socle utile dès la première utilisation: paramètres par défaut raisonnables, modèles adaptés aux rôles, options avancées repliées, aide explicative et possibilité de réinitialiser ses préférences. Permettre la prévisualisation avant application si l’effet est important.
- Adapter raccourcis, densité, colonnes et widgets aux besoins réels; offrir des options contrôlables et limitées. Garder le menu, les termes et les actions essentielles stables. Préférer la personnalisation déclarée à une inférence opaque; ne pas traiter une préférence comme un droit d’accès.
- Prévoir les états nouveau, connecté, déconnecté, invité, expérimenté, compte restreint et données partielles. Documenter les différences par rôle et contexte; ne jamais rendre des informations d’un autre tenant visibles lors du changement de compte.

## Applications métier (adaptations du skill)

- CRM: nouveau commercial → premier contact qualifié et prochaine action; manager → opportunités bloquées et prévision; admin → rôles et qualité des données. Filtres persistants, recherche, actions lot avec prévisualisation, confirmation et état de chaque résultat.
- Calculateur de devis: choisir prestation, unités, surface et paramètres, vérifier le total et les hypothèses, sauvegarder, produire un PDF; permettre de reprendre un brouillon et de distinguer PDF généré, transmis et accepté. Ne pas déduire l’envoi d’un export réussi.
- Spatial-IQ: trouver bâtiment/étage, se déplacer, effectuer mesure ou tag, comprendre provenance et état de validation, sauvegarder et retrouver le résultat. Vérifier la cohérence entre panorama, plan et modèle; prévoir alternative aux interactions spatiales non accessibles et dégradation claire si une couche est indisponible.

**Source:** Penumarthy (2024), chapitres 1, 2, 3, 7; renvois en pages PDF. Les applications métier, règles de reprise et exemples de microcopy sont des adaptations, pas des citations ni des preuves de résultats. Les anecdotes, benchmarks, IA et gamification sont à évaluer par l’usage observé.
