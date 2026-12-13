# devops-s1-abdoul-kader-abdoulazizi

Dépôt de l'activité n°1 du cours DevOps : mise en place d'une culture de
collaboration avec Git (branches, revue, fusion contrôlée).

## Contenu

| Chemin | Rôle |
|---|---|
| `docs/charte-collaboration.md` | Règles de travail de l'équipe (branches, commits, revue, conflits, DoD) |
| `docs/retour-experience.md` | Retour d'expérience sur l'activité |
| `preuves/` | Captures d'écran permettant de vérifier le travail |

## Prérequis

- Git 2.28 ou plus récent (`git --version`)
- Un terminal : Git Bash sous Windows, Terminal sous Linux/macOS
- Un éditeur de texte (VS Code, Notepad++, etc.)

## Démarrage

```bash
# Récupérer le projet
git clone <url-ou-chemin-du-depot> devops-s1-abdoul-kader-abdoulazizi
cd devops-s1-abdoul-kader-abdoulazizi

# Créer une branche pour une nouvelle contribution
git switch -c feature/ma-contribution

# Enregistrer et publier son travail
git add <fichiers>
git commit -m "Décrire le changement"
git push -u origin feature/ma-contribution
```

Toute contribution suit la charte : `docs/charte-collaboration.md`.

## Contributeurs

- Abdoul-Kader ABDOULAZIZI (auteur)
- makaza (relecture)
