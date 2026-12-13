# Retour d'expérience

## Difficulté rencontrée

Le support de l'atelier présente les manipulations sous Windows, avec Git Bash et des chemins commençant par `/c/`. Sur Ubuntu, ces chemins ne sont pas adaptés. J'ai aussi dû comprendre pourquoi le dépôt central « bare » ne montre aucun fichier du projet, alors que le push avait réussi.

## Méthode de résolution

J'ai remplacé les chemins Windows par des dossiers situés dans mon répertoire personnel (`~/devops-s1`). Pour contrôler le dépôt bare, je n'ai pas cherché les fichiers dans son dossier : j'ai interrogé Git avec `git log` et `git ls-tree`, puis j'ai cloné le dépôt dans un nouveau répertoire. Le clone a restitué les fichiers et l'historique, ce qui confirmait la synchronisation.

## Pratique DevOps retenue

Je retiens la branche courte relue avant fusion. Elle isole le travail en cours, garde `main` stable et laisse une trace vérifiable : qui a changé quoi, pourquoi et après quel contrôle. Associée à des commits atomiques, elle facilite le retour rapide d'information et la correction d'une erreur sans bloquer l'équipe.
