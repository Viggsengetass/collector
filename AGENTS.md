# Instructions pour les assistants IA

## Objectif et limites

Collector est un projet pédagogique de démonstration. La décision et les exigences approuvées sont dans le référentiel collectif privé ; l'assistant doit demander les éléments utiles au membre humain s'il n'y a pas d'accès. Ne pas supposer qu'un lien accorde des droits. Identifier la tâche COL-xx, son responsable, son relecteur, la branche et les dépendances avant toute modification. Ne pas recréer une application complète si un POC suffit. Pas de choix définitif de technologies, de POC hors GO collectif, de dépense, de données réelles ou de déploiement public.

Le dépôt est PUBLIC. Ne jamais récupérer ou publier de PDF officiels, liens privés, données personnelles, jetons, secrets, exports du suivi ou captures sensibles dans le dépôt, les PR, issues, journaux ou artefacts publics. Utiliser uniquement des fixtures synthétiques. Ne pas introduire de workflow exécutable sans autorisation.

## Orchestration du projet

Le fil de pilotage collectif est désigné par l'équipe. Pour chaque mission d'une session principale de développement, créer réellement au moins un sous-agent pour un lot utile lorsque le client le permet. Attribuer à chaque sous-agent un périmètre, un livrable, un identifiant de modèle et un effort de raisonnement explicites. Appliquer le couple modèle/effort du mandat ; utiliser Sol pour le travail courant et Astra pour l'arbitrage risqué si disponibles. Un seul niveau de délégation. Respecter les dépendances et éviter les modifications concurrentes. Le principal vérifie la base, les critères et les contrôles, intègre les résultats et transmet au fil de pilotage les preuves et le verdict. Si la délégation est indisponible, signaler la limite.

## Collaboration

Ne pas pousser directement sur main. Une branche par tâche ; une PR avec critères et résultats réels, revue non-auteur, pas de fusion non validée. Relire le diff, signaler FAIL / NON EXÉCUTÉ, ne jamais simuler une preuve. Les actions sur le référentiel privé passent par le membre autorisé ; pas de synchronisation automatique supposée.
