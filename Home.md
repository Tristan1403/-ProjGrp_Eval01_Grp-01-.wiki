# commande utiliser les commande dans le ProjGrp_Eval01_Grp-01
 1. git remote add origin LienDuGitHub git branch -M main git push -u origin main
    - relie le repot local au repot distant
2. git flow init
    - créer la branch develop et configure du git flow en local
3. git push --set-upstream origin develop
    - push la nouvelle branch develop sur le dept distant
4. git flow feature start "HelloWorld"
    - créer une nouvelle feature a partir de la branch develop
5. git add .
    - enregistre tous les fichiers modifier pour le futur commit
6. git commit -a -m "HelloWorld"
    - commit avec les fichiers enregistrer
7. git flow feature finish 
    - merge avec la branch develop, detruit la branch feature, nous mets sur la branch develop
8. git checkout main
    - nous deplace sur la branch main
9. git flow hotfix start "HelloWorld"
    - creer une branch de type hotfix depuis la main et se déplace dessus
10.git push --set-upstream origin hotfix/HelloWorld
    - push la branch hotfix/HelloWorld sur le depot distance
11. git add Story001/Program.cs
    - enregistre les changement sur Story001/Program.cs
12. git commit -a -m "Bug"
    - commit avec le commentaire "Bug"
13. git push
    - push sur le depot distant le commit