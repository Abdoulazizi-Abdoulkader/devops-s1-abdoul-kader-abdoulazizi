# Charte de collaboration

Cette charte fixe les règles communes de travail sur le dépôt. Elle vise
un historique lisible, des revues utiles et des intégrations sans surprise.

## 1. Convention de nommage des branches

- `main` : branche principale, toujours stable et livrable. Aucun développement direct : seuls le commit d'initialisation et l'ajout des preuves de l'activité y sont faits.
- Branches courtes, créées depuis `main` à jour, format `type/description-courte` :
  - `feature/...` : nouvelle fonctionnalité (ex. `feature/charte-collaboration`)
  - `fix/...` : correction d'anomalie (ex. `fix/lien-readme`)
  - `docs/...` : documentation seule
  - `chore/...` : maintenance (configuration, dépendances)
- Minuscules, mots séparés par des tirets, sans accent ni espace.
- Une branche = un seul sujet ; elle est supprimée après fusion.

## 2. Règles de commits

- **Atomique** : un commit = une intention. On ne mélange pas correction et nouveauté.
- **Message explicite** à l'impératif, titre de 50 caractères conseillés (72 au maximum) :
  `Ajouter la section sur les conflits`, et non `modifs` ou `update`.
- Si nécessaire, un corps de message après une ligne vide explique le *pourquoi*.
- Vérifier avant de committer : `git status` puis `git diff --cached`.
- Aucun secret (mot de passe, token, clé) ni fichier généré dans un commit.
- On ne réécrit jamais l'historique d'une branche partagée (`push --force` interdit sur `main`).

## 3. Critères de revue

Toute modification passe par une demande de fusion (Pull/Merge Request) ou,
à défaut, par la relecture du `git diff main..<branche>` par un pair.
Le relecteur vérifie :

- **Objectif** : le changement correspond au besoin annoncé, sans ajout hors sujet.
- **Exactitude** : le contenu est juste, les commandes fonctionnent.
- **Risque** : pas de régression, pas de secret, pas de fichier inutile.
- **Lisibilité** : noms clairs, documentation à jour, commits compréhensibles.
- **Taille** : changement assez petit pour être relu en moins de 30 minutes.

Les commentaires sont précis, respectueux et actionnables : on critique le
code, jamais la personne. L'auteur répond à chaque remarque avant la fusion.

## 4. Traitement des conflits

1. Mettre sa branche à jour souvent : `git fetch origin` puis
   `git merge origin/main` (ou `git rebase origin/main` sur une branche non partagée).
2. En cas de conflit, ouvrir les fichiers signalés par `git status`, choisir
   ou combiner le contenu entre `<<<<<<<`, `=======` et `>>>>>>>`, puis supprimer ces marqueurs.
3. Si le choix touche le travail d'un autre membre, en discuter avec lui avant de trancher.
4. Valider : `git add <fichier>` puis `git commit` (ou `git rebase --continue`).
5. Relire le résultat et relancer les vérifications avant de pousser.
6. En cas de doute : `git merge --abort` et demander de l'aide.

## 5. Definition of Done (DoD)

Une contribution est terminée lorsque :

- [ ] elle répond entièrement au besoin décrit ;
- [ ] les commits sont atomiques et leurs messages explicites ;
- [ ] la documentation (README, charte) est à jour ;
- [ ] la revue est faite et toutes les remarques sont traitées ;
- [ ] la branche est fusionnée dans `main` par `git merge --no-ff` et `main` est publiée ;
- [ ] un clone neuf restitue les fichiers et l'historique ;
- [ ] aucun secret ni fichier inutile n'est présent ;
- [ ] la branche de fonctionnalité est supprimée une fois la fusion vérifiée (conservée ici comme preuve de l'activité).
