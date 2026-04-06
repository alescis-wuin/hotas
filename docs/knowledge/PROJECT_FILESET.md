# Fichiers à importer dans le projet ChatGPT

## Import minimal dans le projet
Importer en priorité :
- `docs/knowledge/PROJECT_INSTRUCTIONS_CHEF.md`
- `docs/knowledge/PROJECT_CHARTER.md`
- `docs/knowledge/LEARNING_ROADMAP.md`
- `docs/knowledge/NOTATION_CANONIQUE.md`
- `docs/knowledge/NOTATION_CROSSWALK.md`
- `docs/knowledge/WORKFLOW_ANALYSE_RECHERCHE.md`
- `docs/knowledge/DOCUMENTATION_RULES.md`
- `docs/knowledge/QUESTION_TEMPLATE.md`

## Import conseillé dans les GPTs spécialistes
Chaque GPT peut recevoir en plus :
- son propre fichier d'instructions (`docs/specialists/*.md`)
- un sous-ensemble de la base de connaissances utile à son rôle
- éventuellement un mini glossaire propre

## Principe
- Les **règles de comportement** vont dans les instructions.
- Les **contenus de référence** vont dans les fichiers de connaissance.
- Les **historisations de travail** restent dans les chats et dans Git.
