# Charte de collaboration

Cette charte fixe les règles communes de travail sur le dépôt. Elle vise
un historique lisible, des revues utiles et des intégrations sans surprise.

## 1. Convention de nommage des branches

- `main` : branche principale, toujours stable et livrable. Aucun commit direct.
- Branches courtes, créées depuis `main` à jour, format `type/description-courte` :
  - `feature/...` : nouvelle fonctionnalité (ex. `feature/charte-collaboration`)
  - `fix/...` : correction d'anomalie (ex. `fix/lien-readme`)
  - `docs/...` : documentation seule
  - `chore/...` : maintenance (configuration, dépendances)
- Minuscules, mots séparés par des tirets, sans accent ni espace.
- Une branche = un seul sujet ; elle est supprimée après fusion.

## 2. Règles de commits

- **Atomique** : un commit = une intention. On ne mélange pas correction et nouveauté.
- **Message explicite** à l'impératif, 50 caractères maximum pour le titre :
  `Ajouter la section sur les conflits`, et non `modifs` ou `update`.
- Si nécessaire, un corps de message après une ligne vide explique le *pourquoi*.
- Vérifier avant de committer : `git status` puis `git diff --cached`.
- Aucun secret (mot de passe, token, clé) ni fichier généré dans un commit.
- On ne réécrit jamais l'historique d'une branche partagée (`push --force` interdit sur `main`).
