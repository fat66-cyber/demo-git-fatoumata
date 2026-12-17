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



**Etape 9:**

Création d'une deuxième copie du dépôt avec la commande git clone.

Poste A : demo-git-fatoumata.

Poste B : demo-git-B.



**Étape 10**:

Modification du fichier README.md sur le poste A.

Création et publication du commit docs : modifier le README sur A.

Sur le poste B, exécution de git pull pour récupérer les modifications du poste A.

Résultat : avance rapide réussie.



**Etape 11:**

Message de rejet



To https://github.com/fat66-cyber/demo-git-fatoumata.git

&#x20;! \[rejected]        main -> main (non-fast-forward)

error: failed to push some refs to '**https://github.com/fat66-cyber/demo-git-fatoumata.git**'

hint: Updates were rejected because the tip of your current branch is behind

hint: its remote counterpart. If you want to integrate the remote changes,

hint: use 'git pull' before pushing again.

hint: See the 'Note about fast-forwards' in 'git push --help' for details.



**Etape 12**:

Création du fichier IDEES.md sur le poste B.

Création du commit cda4aea docs : ajouter des idées.

Publication réussie sur GitHub avec git push.



**Etape 13** :

Prédiction: Je prévois que git push --force-with-lease va refuser la publication, car le poste B a publié un nouveau commit que le poste A ne connaît pas encore.

Prédiction confirmée. Git a refusé le push avec le message (stale info), car origin/main ne correspond plus à la référence distante sur GitHub.

**To https://github.com/fat66-cyber/demo-git-fatoumata.git**

&#x20;**! \[rejected]        main -> main (stale info)**

**error: failed to push some refs to 'https://github.com/fat66-cyber/demo-git-fatoumata.git'**



**Étape 14:**

Prédiction: Après git fetch, si je relance git push --force-with-lease, le push sera refusé car B1 est maintenant connu dans origin/main. Le commit B1 sera conservé.

Résultat du graphe :

origin/main pointe vers cda4aea (commit B1).

main pointe vers abff5a4 (commit amendé sur le poste A).



\*   **b7d6033 (refs/stash) On main: sauvegarde du journal avant rebase**

**|\\**

**| \* 7452e52 index on main: abff5a4 docs : corriger le message du README sur A**

**|/**

**\* abff5a4 docs : corriger le message du README sur A**

**| \* cda4aea (HEAD -> main, origin/main, origin/HEAD) docs : ajouter des idées**

**| \* d1748b3 docs : modifier le README sur A**

**|/**

**\* a4f0e47 docs : ajout du journal du TP05**

**\* 4b2320d Le README modifié encore**

**\* d4dfc89 Le README modifié depuis GitHub**

**\* a51fdf0 docs : ajouter le README**

**\* e608ef4 initialisation du dépôt**



**Etape 15:**



Commande exécutée : **git rebase origin/main**

Résultat :

**warning: skipped previously applied commit abff5a4**

**hint: use --reapply-cherry-picks to include skipped commits**

**Successfully rebased and updated refs/heads/main.**



Git a ignoré le commit amendé car il considérait que son contenu avait déjà été appliqué. La modification du message n'a donc pas été conservée.

Commande suivante : **git push**



Il fallait corriger le message du commit avant sa première publication, et non après avec git commit --amend.



**Etape 16:**

Création de l'issue #1 sur GitHub.

**Titre** : Améliorer la documentation du TP05.

**Description** : Ajouter et améliorer les informations du README .

**Label** : documentation.

**Milestone** : TP 05.



L'issue a été créée pour suivre la tâche et permettre sa fermeture automatique après la publication du commit associé.



**Etape 17:** 

Création du commit avec le message docs : compléter la documentation Closes #1.

Publication du commit sur GitHub avec git push.

Le mot-clé Closes #1 permet de fermer automatiquement l'issue numéro 1 après la publication sur la branche principale.

Commit publié : **46baabb**.



**Etape 18**: Traçabilité

URL du commit : **https://github.com/fat66-cyber/demo-git-fatoumata/commit/46baabb2c0c5ed9c1f7ad76a73c71b9c865df857**



URL de l'Issue : **https://github.com/fat66-cyber/demo-git-fatoumata/issues/1**



