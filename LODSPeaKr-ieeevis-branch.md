### What is first

* http://stackoverflow.com/questions/9069061/what-is-the-difference-between-git-merge-and-git-merge-no-ff

### What we will cover

http://ieeevis.tw.rpi.edu uses the [ieeevis-paper branch](https://github.com/alangrafu/lodspeakr/tree/ieeevis-paper) of LODSPeaKr which contains a few modules that Alvaro doesn't want in his [master branch](https://github.com/alangrafu/lodspeakr). As he makes changes to master, we need to merge those changes into our project-specific branch to keep getting the latest and greatest.

### Let's get to it

* `lebot@ieeevis:/var/www/lodspeakr$ git pull` outputs:

```
remote: Counting objects: 15, done.
remote: Compressing objects: 100% (4/4), done.
remote: Total 8 (delta 5), reused 7 (delta 4)
Unpacking objects: 100% (8/8), done.
From git://github.com/alangrafu/lodspeakr
   cd8439e..2517f97  ieeevis-paper -> origin/ieeevis-paper
   bcd6169..84791d4  master     -> origin/master
...
```

* `lebot@ieeevis:/var/www/lodspeakr$ sudo git merge master`


### What is next