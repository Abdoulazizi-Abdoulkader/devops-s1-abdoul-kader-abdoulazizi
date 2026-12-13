# Retour d'expérience — Activité S1 : Git collaboratif

*(Texte à adapter à votre propre expérience : 150 à 250 mots.)*

**Difficulté rencontrée.** La principale difficulté a été de comprendre le
rôle du dépôt central bare. Après le premier `git push`, j'ai cherché le
fichier README.md dans le dossier `central/` sans le trouver, et j'ai d'abord
cru que la publication avait échoué. J'ai aussi hésité sur le découpage des
commits : il était tentant d'écrire toute la charte en un seul commit.

**Méthode de résolution.** J'ai vérifié le dépôt central sans y travailler,
avec `git --git-dir=... log --oneline main` puis `git ls-tree -r --name-only main`.
Les fichiers apparaissaient bien : un dépôt bare stocke les objets Git, pas un
répertoire de travail. Le clone de vérification l'a confirmé. Pour les commits,
j'ai séparé la charte en deux intentions (règles de branches et de commits, puis
revue, conflits et Definition of Done), en contrôlant chaque étape avec
`git status` et `git diff --cached`.

**Pratique DevOps retenue.** Je retiens le flux branche courte, revue, puis fusion
contrôlée avec `--no-ff`. La branche `main` reste stable, la revue permet de
partager les connaissances, et le graphe de l'historique montre clairement qui
a changé quoi et pourquoi. Le clone de vérification est une bonne habitude :
il prouve qu'une autre personne peut reproduire le travail sans accès à mon poste.
