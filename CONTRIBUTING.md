# Contribuer

## Avant toute tâche

1. Vérifier le référentiel privé, la tâche COL-xx, ses critères, dépendances, son responsable et son relecteur ; demander la réservation au responsable humain.
2. Actualiser le dépôt local et partir de `main`.
3. Travailler dans une branche par tâche, sans modifier la zone d'un autre auteur.

```bash
git switch main
git pull --ff-only
git switch -c feat/COL-xx-description
# Modifier uniquement les fichiers du lot autorisé.
git add <fichiers-valides>
git diff --cached
git commit -m "docs(COL-xx): decrire le changement"
git push -u origin feat/COL-xx-description
```

Utiliser le modèle de Pull Request, demander une revue non-auteur, traiter les remarques, conserver la preuve de contrôle. Intégrer de préférence par squash après revue ; ne pas pousser directement sur main. Ne pas ajouter de compte, de secret, de pipeline payant ou de déploiement sans autorisation. Aucune dépense additionnelle.

## Publication

Ce dépôt est visible publiquement, y compris les commits, branches, PR, issues, commentaires et journaux. Ne publier ni document d'évaluation interne, ni lien Drive privé, ni identifiant personnel, ni secret, ni jeu de données réel, ni log avec information confidentielle. Le contenu d'une branche non fusionnée est également public. Ne pousser que des fichiers explicitement destinés au dépôt public ; lire le diff avant push. L'absence de fichier suivi par .gitignore ne constitue pas un contrôle de confidentialité suffisant.

Si un secret est exposé, arrêter les pushes, le révoquer ou le faire révoquer immédiatement et prévenir le responsable par canal privé. Ne jamais le reproduire dans un ticket.
