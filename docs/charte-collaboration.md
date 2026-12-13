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
