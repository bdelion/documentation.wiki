# GitFlow

## Pose de release
Utiliser le plugin Maven gitflow :
1. Préparer la version de release à faire présente dans le `pom.xml`
   ```bash
   mvn gitflow:release-start
   ```
2. La commande positionne le project sur la branche `release/{M.m.r}`
3. Pousser la branche de release sur le repo distant
4. Attendre la fin du build de la branche de release
5. Si build OK, faire (Ne pas faire de `git pull` ou `git checkout` ou `git fetch` ou autres cmd avant) :
   ```bash
   mvn gitflow:release-finish
   ```