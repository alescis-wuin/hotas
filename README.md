# Projet ChatGPT — Base d'apprentissage progressive
Ce dépôt sert de base de connaissances versionnée pour un projet ChatGPT centré sur l'apprentissage progressif des mathématiques, de la physique, de la mécanique et de l'aéronautique.

## Objectifs
- Construire une base de connaissances stable, cumulative et versionnée.
- Utiliser ChatGPT Projects comme espace de travail vivant.
- Utiliser des GPTs spécialisés comme "rôles" appelables via `@`.
- Conserver une notation pédagogique stable, avec un document de correspondance vers les notations standard.
- Produire des explications accessibles, progressives, visuelles et reliées entre elles.

## Architecture recommandée
- **Canonique** : GitHub
  - source de vérité
  - historique Git
  - PR / revue
  - branches
- **Opérationnelle** : ChatGPT Project
  - instructions de projet
  - fichiers de référence importés
  - conversations
- **Spécialistes** : GPTs personnalisés
  - instructions propres
  - connaissances propres
  - invocation via `@nom_du_gpt`

## Démarrage rapide
1. Créer un dépôt GitHub privé.
2. Y déposer le contenu de cette archive.
3. Créer un **nouveau projet ChatGPT** dédié.
4. Activer de préférence la **mémoire uniquement du projet**.
5. Importer dans le projet les fichiers listés dans `docs/knowledge/PROJECT_FILESET.md`.
6. Copier le contenu de `docs/knowledge/PROJECT_INSTRUCTIONS_CHEF.md` dans les instructions du projet.
7. Créer les GPTs spécialistes à partir des fichiers de `docs/specialists/`.
8. Dans le projet, commencer les échanges avec le "Chef", puis utiliser `@nom` pour déléguer.

## Convention importante
- Le dépôt est la source de vérité.
- Le projet ChatGPT est l'espace de travail.
- Les GPTs spécialistes sont des interfaces spécialisées.
- La documentation doit être textuelle, claire, atomique et référençable.
