# UX: fiabilité, accessibilité et confiance

## Concevoir les états avant de livrer (chap. 3 et 5, p. PDF 237–394, 453–496)

| État | Réponse attendue |
| --- | --- |
| Initial / vide | Expliquer le prochain pas; modèle ou création si pertinent |
| Aucun résultat | Distinguer absence de données et filtre trop restrictif; réinitialisation |
| Chargement | Indiquer le travail réel, conserver les repères, permettre annulation si possible |
| Succès | Confirmer ce qui a effectivement été fait; afficher résultat ou lien de reprise |
| Erreur de saisie | Indiquer champ, cause compréhensible, correction; conserver valeurs valides |
| Erreur serveur / réseau | Expliquer ce qui reste intact ou incertain; reprise, support et référence d’incident |
| Succès partiel | Montrer les éléments réussis/échoués et les options de reprise sans doublons |
| Accès refusé / session expirée | Expliquer la prochaine étape sans divulguer de données; préserver le brouillon si sûr |
| Action destructive | Montrer objet et conséquences; préférer annulation/restauration si réalisable |

- Prévenir les erreurs dès la saisie: formats et unités, limites, validation compréhensible, actions incompatibles désactivées avec explication. Ne pas effacer les données à la suite d’une erreur. Privilégier les sauvegardes réversibles, brouillons, historique et annulation selon le risque; montrer clairement sauvegarde en cours, réussie ou échouée. Prévenir les soumissions répétées et tester la reprise après interruption.
- Harmoniser les erreurs dans tous les composants: expliquer problème, conséquence et solution en termes utilisateur. Ne pas exposer pile technique, identifiants sensibles ou secrets. Journaliser séparément les erreurs utiles au diagnostic; partager une référence de support non sensible. Traiter fréquence, gravité, utilisateurs bloqués et pertes de données dans les priorités.
- Pendant un incident, expliquer les fonctionnalités touchées, l’état connu et les prochaines informations sans inventer d’heure de rétablissement. Fournir un canal d’assistance accessible; relier bugs signalés, diagnostic, correction et retour utilisateur.

## Performance vécue (chap. 6, p. PDF 497–593)

- Définir un budget de chargement, de réponse et de stabilité adapté aux tâches, appareils, réseau et volumes réels; mesurer avant/après dans des conditions comparables. Ne pas inventer de temps de chargement ou de gains. Vérifier rendu initial, filtre, recherche, enregistrement, export et changements de vue; distinguer temps serveur et temps perçu.
- Charger d’abord les données et éléments nécessaires à l’action; différer ce qui est secondaire, optimiser images et requêtes, paginer ou virtualiser si le volume le justifie; éviter doublons d’appels et rendu client superflu. Utiliser cache avec stratégie de fraîcheur et isolation des données; tester déconnexion, changement de compte et données modifiées. Ne pas cacher de données privées dans un cache partagé.
- Privilégier des retours de progression fidèles, annulation et reprise pour les traitements longs. Conserver l’interface utilisable pendant les opérations indépendantes. Tester lacunes, réseaux lents et charge représentative; mettre à jour les dépendances en vérifiant la compatibilité. Diagnostiquer avant d’imposer une technologie particulière.

## Accessibilité (chap. 8, p. PDF 622–708)

- Vérifier les standards applicables au moment du projet. Tester les tâches essentielles avec clavier seul et focus visible; ordre logique, absence de piège, accès aux commandes, restauration du focus après fermeture des dialogues, alternative aux interactions uniquement au survol ou au glisser-déposer.
- Utiliser HTML sémantique et composants natifs si possible, noms accessibles, titres et régions logiques, libellés associés aux champs, instructions et erreurs reliées. Les états dynamiques importants doivent être annoncés de façon pertinente sans saturer le lecteur d’écran. Tester avec technologie d’assistance plutôt que déduire la conformité du code.
- Vérifier contraste du texte, des contrôles et du focus; ne pas dépendre de la couleur seule pour statuts, erreurs ou graphiques. Images informatives: alternative textuelle pertinente; décor: ne pas ajouter de bruit. Pour médias, fournir sous-titres/transcription ou alternative selon contenu. Texte et liens descriptifs, langage concret, zoom, changement de taille, reflow, orientation et réglages système. Respecter réduction de mouvement, préférences d’affichage et cibles tactiles.
- Pour un dashboard, fournir valeurs et unités accessibles, alternative tabulaire quand utile, commandes au clavier et annonces ciblées. Pour une visionneuse spatiale, prévoir parcours et informations textuelles accessibles autant que possible et documenter les limites vérifiées. Ne pas déclarer une conformité complète sur inspection visuelle ou contrôle automatique seul.

## Confidentialité et sécurité comme expérience (chap. 9, p. PDF 709–768)

- Collecter uniquement les données nécessaires à la tâche; expliquer les accès, partage, intégrations, paramètres et conséquences. Concevoir l’interface de connexion, récupération et session pour une utilisation sûre et compréhensible. Prévoir expiration, réauthentification et reprise du travail lorsque possible sans exposer de données.
- Concevoir la matrice rôle × objet × action × périmètre (tenant, projet, portefeuille). Les contrôles côté serveur doivent imposer les permissions; masquer un bouton ne constitue pas une autorisation. Tester lecture, écriture, export, recherche, URL directe et changement de compte pour les rôles pertinents. Par défaut, limiter les accès nécessaires et permettre une revue des droits.
- Ne pas afficher les secrets dans les erreurs, journaux, analytics ou interfaces. Vérifier les protections actuelles de l’authentification, chiffrement, sessions, stockage et intégrations auprès des références techniques officielles. Proposer des mécanismes de récupération, sauvegarde/restauration, audit et communication d’incident avec les responsables techniques. Ne pas présumer que la sécurité est garantie par la conception graphique.

## Contrôle de livraison

Choisir tâches critiques et rôles, tester état normal et dégradé, clavier/mobile, volume réaliste, données restreintes et reprise. Enregistrer attendu/observé/preuve et gravité. Bloquer livraison si perte de données non maîtrisée, accès non autorisé, tâche principale impossible ou action annoncée mais non exécutée. Déclarer les tests non effectués et l’écart, sans attribuer un score de conformité fictif.

**Source:** Penumarthy (2024), chap. 3, 5, 6, 8, 9. Les recommandations de mise en œuvre et les états détaillés sont une synthèse adaptée au skill; vérifier les pratiques, normes et protections actuelles, ne pas reprendre les anecdotes ni les affirmations chiffrées comme preuves.
