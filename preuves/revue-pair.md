# Fiche de relecture — feature/charte-collaboration

- **Auteur** : Abdoul-Kader ABDOULAZIZI
- **Relecteur** : Zabeirou Mahamane Kadi
- **Date** : 13/12/2026
- **Élément relu** : `git diff main..feature/charte-collaboration` (preuves/revue-diff.txt)

## Grille de vérification

| Critère | Résultat | Commentaire |
|---|---|---|
| Objectif : les 5 parties sont présentes | OK | Branches, commits, revue, conflits et Definition of Done présents. |
| Exactitude : règles et commandes justes | À revoir | Commandes Git correctes, mais deux règles contredisent l'historique réel du dépôt (remarques 1 et 2). |
| Risque : aucun secret ni info sensible | OK | Aucun mot de passe, token ou adresse privée dans le diff. |
| Lisibilité : texte clair | OK | Texte clair et bien structuré, exemples utiles. |

## Remarques du relecteur

1. **Ligne 14** : « Aucun commit direct » sur main, alors que le commit initial et les preuves sont commités directement sur main. Préciser les exceptions.
2. **Ligne 26** : « 50 caractères maximum » pour le titre, alors que le commit « Ajouter les criteres de revue, conflits et Definition of Done » en fait 61. Assouplir la règle (50 conseillés, 72 maximum).
3. **Ligne 70** : la DoD demande de supprimer la branche après fusion, mais elle doit rester visible pour les preuves de l'activité. Préciser ce cas.

**Décision initiale** : Modification demandée

## Suite donnée par l'auteur

Les 3 remarques sont corrigées dans le commit « Corriger la charte suite a la revue », poussé sur la branche feature/charte-collaboration :

1. Ligne 14 : les exceptions sur main sont précisées (commit d'initialisation et ajout des preuves).
2. Ligne 26 : la règle devient « 50 caractères conseillés (72 au maximum) ».
3. Ligne 70 : la branche est conservée comme preuve de l'activité, puis supprimée une fois la fusion vérifiée.

## Décision finale

Vérification après correction (13/12/2026) : les 3 remarques sont prises en compte.

- [x] Approuvé pour fusion