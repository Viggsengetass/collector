# Collector — espace de démonstration

Projet pédagogique collaboratif : préparation de l'architecture logicielle, de la qualité, du DevSecOps et de démonstrations comparatives. Ce dépôt public contient uniquement les éléments techniques autorisés à être publiés. Il ne contient pas les documents du référentiel de travail interne.

## Structure

- `docs/` : documentation technique publique validée.
- `poc/cicd/a/` et `poc/cicd/b/` : emplacements des deux démonstrations CI/CD (solutions à arbitrer).
- `poc/app/a/` et `poc/app/b/` : emplacements des deux POC applicatifs (technologies à arbitrer).
- `fixtures/` : données exclusivement fictives.
- `scripts/` : scripts de reproduction après validation.
- `evidence/` : preuves techniques assainies et autorisées à la publication.
- `AGENTS.md` et `.github/copilot-instructions.md` : règles de collaboration avec les assistants IA.

## Démarrage

```bash
git clone https://github.com/Viggsengetass/collector.git
cd collector
git switch main
git pull --ff-only
```

Puis créer une branche dédiée à la tâche validée, par exemple `feat/COL-xx-description`. Voir [CONTRIBUTING.md](CONTRIBUTING.md).

Les décisions, les échéances et les documents d'évaluation restent dans le référentiel collectif privé. Aucun POC, choix technique, workflow CI/CD exécutable ou déploiement n'est livré à ce stade.

**Public ne signifie pas libre de droits : aucune licence de réutilisation n'est décidée à cette étape.** Ne publier que les contenus dont vous détenez les droits ou dont la publication est autorisée.
