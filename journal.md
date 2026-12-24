# Journal TP 05

## Étape 3 - 17:07pm(
- Prédiction : ça doit retourner main, parce que j'ai relie le branch main sur mon laptop avec le branch origin main sur github
- returned:
  ```
  MINGW64 ~/Desktop/ESAIP/devOps/TP-05/demo-git-totov (main)  
$ git remote -v  
origin  https://github.com/Theguyonthestage/demo-git-totov.git (fetch)  
origin  https://github.com/Theguyonthestage/demo-git-totov.git (push)  
  
Toshiba@DESKTOP-R60LSV4 MINGW64 ~/Desktop/ESAIP/devOps/TP-05/demo-git-totov (main)  
$ git branch -vv  
* main ce53703 [origin/main] chore: ajouter le .gitignore
  ```
- Écart - je note que origin/main est l'idée que mon laptop a du main sur GitHub - mais ce n'est pas vraiment le main de GitHub. Mais maintenant, ils sont appariés.


## 7. Prédiction (18:10) - fast forward. Quand je fais `git pull` git va apporter les dernier changements depuis GitHub sur mon laptop, il va pousser mon branch jusqu'au point du nouveau commit et il va metre au jour les nouveau fichiers.


```
Toshiba@DESKTOP-R60LSV4 MINGW64 ~/Desktop/ESAIP/devOps/TP-05/demo-git-totov (main)  
$ git pull  
remote: Enumerating objects: 5, done.  
remote: Counting objects: 100% (5/5), done.  
remote: Compressing objects: 100% (3/3), done.  
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)  
Unpacking objects: 100% (3/3), 1.04 KiB | 40.00 KiB/s, done.  
From https://github.com/Theguyonthestage/demo-git-totov  
   215ea6b..c4aec3a  main       -> origin/main  
Updating 215ea6b..c4aec3a  
Fast-forward  
 README.md | 1 +  
 1 file changed, 1 insertion(+)
```


## 8. Prédiction (18:20) - ça va télécharger l'information depuis GitHub, mais pas changer les fichiers sur mon laptop. Je pourrais comparer les differences.



```
$ git fetch  
remote: Enumerating objects: 5, done.  
remote: Counting objects: 100% (5/5), done.  
remote: Compressing objects: 100% (3/3), done.  
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)  
Unpacking objects: 100% (3/3), 1.07 KiB | 45.00 KiB/s, done.  
From https://github.com/Theguyonthestage/demo-git-totov  
   8e8c98d..87dc603  main       -> origin/main  
  
Toshiba@DESKTOP-R60LSV4 MINGW64 ~/Desktop/ESAIP/devOps/TP-05/demo-git-totov (main)  
$ git log --oneline --all --graph  
* 87dc603 (origin/main, origin/HEAD) Update README with additional modification line  
* 8e8c98d (HEAD -> main) docs: Ajouter journal.md, etape 7  
* c4aec3a Update README with GitHub change note  
* 215ea6b docs: ajouter le README  
* a9e12b7 docs: journal, ecart de l'etape 3  
* 487bbe8 docs: journal, etapes 3 et 4  
* ce53703 chore: ajouter le .gitignore
```