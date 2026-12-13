# Charte de collaboration

## 1. Nommage des branches

`main` reste toujours stable. Tout changement passe par une branche courte, nommée `type/description-courte`, en minuscules et avec des tirets.

| Préfixe | Usage | Exemple |
| --- | --- | --- |
| `feature/` | Nouvelle fonctionnalité | `feature/charte-collaboration` |
| `fix/` | Correction | `fix/lien-readme` |
| `docs/` | Documentation | `docs/retour-experience` |

## 2. Règles de commits

- Un commit correspond à une seule intention.
- Format : `type: description`, par exemple `docs: ajouter les criteres de revue`.
- Types admis : `feat`, `fix`, `docs`, `test`, `chore`.
- Première ligne de 72 caractères au maximum.
- Aucun mot de passe, token ou fichier d'identifiants dans le dépôt.

## 3. Critères de revue

Toute fusion dans `main` passe par une Pull Request. Le relecteur vérifie que :

- [ ] le changement répond au besoin annoncé ;
- [ ] les fichiers sont lisibles et compréhensibles par un tiers ;
- [ ] les commits sont atomiques et bien nommés ;
- [ ] aucun secret ni fichier inutile n'est ajouté.

En travail individuel, l'auteur relit le diff avec cette liste et consigne le résultat dans la Pull Request.

## 4. Traitement des conflits

1. Mettre `main` à jour : `git switch main && git pull`.
2. Intégrer `main` dans la branche : `git switch ma-branche && git merge main`.
3. Résoudre les marqueurs `<<<<<<<`, `=======`, `>>>>>>>` après concertation avec l'auteur concerné.
4. Vérifier le résultat, puis `git add` et `git commit`.
5. Ne jamais forcer un push sur une branche partagée.

## 5. Definition of Done

Un travail est terminé lorsque :

- [ ] le besoin est couvert et vérifié ;
- [ ] la documentation est à jour ;
- [ ] la revue est faite et ses remarques traitées ;
- [ ] la branche est fusionnée dans `main` et publiée ;
- [ ] un clone neuf restitue les fichiers et l'historique.
