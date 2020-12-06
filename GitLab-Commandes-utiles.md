# Git & GitLab - Commandes utiles

## TOC

## Table des matières
- [Git & GitLab](#git--gitlab)
  - [Table des matières](#table-des-mati%c3%a8res)
  - [Documentation](#documentation)
  - [Synchroniser son local avec le distant](#synchroniser-son-local-avec-le-distant)
  - [Suppression de son local de tous les tags remote qui n'existent plus](#suppression-de-son-local-de-tous-les-tags-remote-qui-nexistent-plus)
  - [Merger une branche sur une autre](#merger-une-branche-sur-une-autre)
  - [Pour faire le pull sur toutes les branches](#pour-faire-le-pull-sur-toutes-les-branches)
  - [Corriger un commit incomplet ou en erreur](#corriger-un-commit-incomplet-ou-en-erreur)
  - [Rebase d'une branche](#rebase-dune-branche)
  - [Réécrire les commits précédents déjà pushés](#r%c3%a9%c3%a9crire-les-commits-pr%c3%a9c%c3%a9dents-d%c3%a9j%c3%a0-push%c3%a9s)
  - [Réécrire les commits précédents mais pas encore pushés](#r%c3%a9%c3%a9crire-les-commits-pr%c3%a9c%c3%a9dents-mais-pas-encore-push%c3%a9s)
  - [Recherche dans le patrimoine](#recherche-dans-le-patrimoine)
  - [Renommer une branche](#renommer-une-branche)
  - [Revenir en arrière sur le dépôt distant](#revenir-en-arri%c3%a8re-sur-le-d%c3%a9p%c3%b4t-distant)
  - [Synchronisation de l'ensemble du patrimoine](#synchronisation-de-lensemble-du-patrimoine)
  - [Synchronisation des versions de PROD](#synchronisation-des-versions-de-prod)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

## Documentation
- [Bien utiliser Git merge et rebase](https://delicious-insights.com/fr/articles/bien-utiliser-git-merge-et-rebase/)
- https://gitlab.com/gitlab-org/gitlab-foss/blob/master/doc/user/markdown.md

## Synchroniser son local avec le distant
Pour gagner en temps, les commandes suivantes ont été remplacées par des `alias` Git globaux :
```
[alias]
    psynchro =  "!f() { git fetch --all; git fetch --tags; git remote prune origin; }; f"
    bclean =  "!f() { git branch -vv | grep 'origin/.*: gone]' | awk '{print $1}' | xargs git branch -d; }; f"
```
   * Liste des branches locales
        ```bash
        git branch -vv
        ```
   * Filter la liste sur celles qui sont supprimés sur le distant
        ```bash
		git branch -vv | grep 'origin/.*: gone]'
        ```
   * Obtenir uniquement le nom des branches concernées
        ```bash
        git branch -vv | grep 'origin/.*: gone]' | awk '{print $1}'
        ```

1. récupérer toutes les données du repository remote, des tags du remote et suppression de toutes les branches remote qui n'existent plus
    ```bash
    git psynchro
    ```
2. récupération des évolutuions sur toutes les branches locales existantes
    ```bash
    git checkout xxx
    git pull
    ```
3. suppression des vieilles branches locales
    ```bash
    git bclean
    ```

## Suppression de son local de tous les tags remote qui n'existent plus
:information\_source: https://stackoverflow.com/questions/1841341/remove-local-git-tags-that-are-no-longer-on-the-remote-repository/16311126

## Merger une branche sur une autre
Pour réaliser un merge du `master` sur la branche `develop`
1. Checkout de la branche réceptrice
    ```bash
    git checkout develop
    ```
2. Faire le merge de la branche source
    ```bash
    git merge master
    ```
3. en cas de conflit
    ```bash
    git mergetool
    ```

## Pour faire le pull sur toutes les branches
:warning: [WIP]
1. 
    ```bash
    git branch -vv | grep 'origin/.*' | awk '{print $1}' | xargs git checkout | git pull
    ```

## Corriger un commit incomplet ou en erreur

https://about.gitlab.com/blog/2020/11/23/keep-git-history-clean-with-interactive-rebase/

```
git add {correction}
git commit --fixup {id du commit à corriger}
git rebase -i {id du commit précédent le commit à corriger} --autosquash
```

## Rebase d'une branche 
:warning: la branche que l'on cherche à rebaser ne doit pas avoir de tags ou release
1. checkout des 2 branches + pull
    ```bash
    git checkout feature/docker_nexus_immutable
    git pull

    git checkout feature/assembly
    git pull
    ```
2. checkout de la branche que l'on souhaite déplacer
    ```bash
    git checkout feature/docker_nexus_immutable
    ```
3. rebase interactif avec la branche cible
    ```bash
    git rebase -i feature/assembly
    ```
4. en cas de conflit
    ```bash
    git mergetool
    ```
    puis
    ```bash
    git rebase --continue
    ```
5. pour contrôler
    ```bash
    git log --graph --decorate
    ```
    ou
    ```bash
    git log --oneline -15
    ```
6. et pour publier, on pousse fort car c'est ma branche
    ```bash
    git push --force
    ```
	ou
    ```bash
    git push origin +feature/docker_nexus_immutable
    ```
7. et enfin un peu de ménage
    ```bash
    git clean -f
    ```

## Réécrire les commits précédents déjà pushés
:information\_source: https://stackoverflow.com/questions/5667884/how-to-squash-commits-in-git-after-they-have-been-pushed

Pour faire un retour sur 7 commits sur la branche `feature/issue-14` :
1. rebase interactif de la branche en question
    ```bash
    git rebase -i origin/feature/issue-14~7 feature/issue-14
    ```
2. pour contrôler
    ```bash
    git log --graph --decorate
    ```
    ou
    ```bash
    git log --oneline -15
    ```
3. et pour publier, on pousse fort car c'est ma branche
    ```bash
    git push origin +feature/issue-14
    ```
4. et enfin un peu de ménage
    ```bash
    git clean -f
    ```

## Réécrire les commits précédents mais pas encore pushés
Pour faire un retour sur 2 commits sur la branche courante :
1. rebase interactif de la branche en question
    ```bash
    git rebase -i HEAD~2
    ```
2. pour contrôler
    ```bash
    git log --graph --decorate
    ```
    ou
    ```bash
    git log --oneline -15
    ```

## Recherche dans le patrimoine
Pour faire une recherche sur tous les `pom.xml` du patrimoine contenant `reference` :
1. Aller dans `GitBash`
2. Exécuter la ligne de commande :
    ```bash
    find . -type f -name pom.xml -exec grep -E -Rn "elastic" {} \; -print > patrimoine-api_elastic.txt
    ```

## Renommer une branche
Pour renommer une branche localement qui existe déjà sur le dépôt distant
1. Renommer la branche localement
    ```bash
    git branch -m ‹old_branch› ‹new_branch›
    ```
2. Supprimer l'ancienne branche
    ```bash
    git push origin :‹old_branch›
    ```
3. Pusher la nouvelle branche et configurer la branche locale pour qu'elle la suive
    ```bash
    git push --set-upstream origin ‹new_branch›
    ```

## Revenir en arrière sur le dépôt distant
> :warning: WARNING Il faut faire très attention lors de l’exécution de ces commandes car on écrase le dépôt distant au final

1. Mettre à jour son dépôt local et son workspace sur la branche concernée
    ```bash
    git checkout ${branch}
    git pull
    ```
2. Chercher l'id du commit sur lequel on veut se repositionner
    ```bash
    git log --oneline -15
    ```
3. Revenir sur le commit souhaité
    ```bash
    git reset --hard ${id-commit}
    ```
4. :warning: Remonter dans le dépôt distant ce retour dans le passé en forçant :warning:
    ```bash
    git push -f
    ```

## Synchronisation de l'ensemble du patrimoine
> :information_source: INFO Le but est de redescendre l'ensemble des projects API dans le dossier `D:\git-api-reporting`.

1. Avoir un script bash qui boucle sur les projects dans un dossier patrimoine [`git-sync-patrimoine.sh`](http://gitlab-fabfonc.maif.local/74638t/documentation/blob/master/scripts/git-sync-patrimoine.sh)
2. Mettre la jour le fichier `D:\74638T\700 - Projets\190 - API & Java au Coeur\Activités récurrentes\api-fix-migration ES6\1 - Scripts\` à partir des infos du fichier `API v1.1 - Etat des lieux - v15.00.xlsm`
3. Enregistrer l'onglet `Clone Export` dans `D:\74638T\700 - Projets\190 - API & Java au Coeur\Activités récurrentes\api-fix-migration ES6\1 - Scripts\api-clone.csv`
4. Aller dans `Cmder`
5. Exécuter la ligne de commande :
    ```bash
    sh git-sync-patrimoine.sh
    ```

## Synchronisation des versions de PROD
> :information_source: INFO Le but est de redescendre l'ensemble des projects API dans le dossier `D:\git-prod-version`.

1. Avoir un script bash qui boucle sur les projects dans un dossier patrimoine [`git-sync-prod-version.sh`](http://gitlab-fabfonc.maif.local/74638t/documentation/blob/master/scripts/git-sync-prod-version.sh)
2. Mettre la jour le fichier [`api-clone-tag.xlsx`](http://gitlab-fabfonc.maif.local/74638t/documentation/blob/master/scripts/api-clone-tag.xlsx) à partir des infos du fichier `API v1.1 - Etat des lieux - v**.**.xlsm`
3. Enregistrer l'onglet `Clone PROD version` dans `api-clone-tag.csv`
4. Aller dans `Cmder`
5. Exécuter la ligne de commande :
    ```bash
    sh git-sync-prod-version.sh
    ```