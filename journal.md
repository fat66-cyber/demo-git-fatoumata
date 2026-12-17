**Etape 3**: édiction

Après git push -u origin main, git branch -vv affichera origin/main entre crochets. Cela désigne la branche distante suivie par ma branche locale.



**La sortie git remote -v :**

**origin  https://github.com/fat66-cyber/demo-git-fatoumata.git (fetch)**

**origin  https://github.com/fat66-cyber/demo-git-fatoumata.git (push)**



**La sortie git brach -vv:**

\* main e608ef4 \[origin/main] initialisation du dépôt



**Etape 4** : Deuxième remote

Ajout du remote ssh-origin pour utiliser le protocole SSH.

Vérification : les deux remotes (origin et ssh-origin) affichent chacun une URL de récupération et une URL de publication.



**origin  https://github.com/fat66-cyber/demo-git-fatoumata.git (fetch)**

**origin  https://github.com/fat66-cyber/demo-git-fatoumata.git (push)**

**ssh-origin      git@github.com:fat66-cyber/demo-git-fatoumata.git (fetch)**

**ssh-origin      git@github.com:fat66-cyber/demo-git-fatoumata.git (push)**



**Etape 5 :** Premier README

Création du fichier README.md avec le nom du projet et mon nom.

Commit : docs : ajouter le README

Publication du commit sur GitHub avec git push.



**Etape 6** : Modification en ligne

Modification du fichier README.md directement depuis l'interface GitHub.

Commit en ligne : docs : modifier le README depuis GitHub.



**Etape 7** :

Prédiction: Je prévois une avance rapide, car GitHub contient un nouveau commit et ma branche locale n'a pas de modification concurrente.

Résultat: Prédiction confirmée. Git a effectué un **Fast-forward** de **a51fdf0** vers **d4dfc89**.



remote: Enumerating objects: 5, done.

remote: Counting objects: 100% (5/5), done.

remote: Compressing objects: 100% (2/2), done.

remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)

Unpacking objects: 100% (3/3), 1.01 KiB | 38.00 KiB/s, done.

From https://github.com/fat66-cyber/demo-git-fatoumata

&#x20;  a51fdf0..d4dfc89  main       -> origin/main

Updating a51fdf0..d4dfc89

Fast-forward

&#x20;README.md | 1 +



**Etape 8:**

Prédiction: Après git fetch, le nouveau commit sera visible sur origin/main, mais pas encore sur ma branche locale main.

Prédiction confirmée : le nouveau commit 4b2320d apparaît sur origin/main, tandis que main reste sur d4dfc89. git fetch n'a pas intégré le commit dans ma branche locale.



\* 4b2320d (origin/main, origin/HEAD) Le README modifié encore

\* d4dfc89 (HEAD -> main) Le README modifié depuis GitHub

\* a51fdf0 docs : ajouter le README

\* e608ef4 initialisation du dépôt





