## COMMANDES DE BASE

Il existe beaucoup de documentation sur Internet et plusieurs tutoriaux GIT (ex: [http://rogerdudler.github.io/git-guide/](http://rogerdudler.github.io/git-guide/)). Cependant, voici un rappel des commandes principales.

### Voir le status du répertoire local
```
git status 
```

### Ajouter un fichier dans la liste de changement
```
git add NOM_DU_FICHIER
```
### Ajouter tous les fichiers dans la liste de changement
```
git add *
```

### Soumettre la liste de changement en local avec une description détaillant le changement
```
git commit -m "mon texte qui explique le changement"
```

### Soumettre les changements locaux à distance
```
git push -u origin master
```

### Chercher tous les changements à distance
```
git pull
```


## INSTALLER GIT SUR WINDOWS

Vous pouvez installer l'utilitaire GIT pour Windows ici: [https://git-scm.com/download/win](https://git-scm.com/download/win).
Une fois l'installation effectuée, vous pouvez créer un répertoire qui va contenir le projet FIRST2017. Par exemple sur votre disque dur "C:\Courvilloise".
Vous pouvez maintenant ouvrir une fenêtre ligne de commande en appuyant sur la _**TOUCHE WINDOWS + R**_ et tappez **_cmd_** puis _**ENTER**_. Allez ensuite dans le répertoire en question via la commande _**cd\Courvilloise**_.

### Initialiser GIT
Voici quelques commandes qui permettront à GIT de vous identifier.

```
git config --global user.name "VOTRE NOM"
git config --global user.email "VOTRE COURRIEL"
```

### Configurer votre répertoire pour GIT
Vous devez maintenant préparer le répertoire à gérer les fichiers avec GIT. Pour cela il faut lancer la commande suivante qui va créer un répertoire invisible contenant l'information de GIT (.git).

```
git init
```

### Connecter votre répertoire local avec le dépôt distant
Vous pouvez maintenant connecter le projet FIRST2017 avec votre répertoire local en tappant la commande suivante qui va créer un dossier FIRST2017 et télécharger le contenu.

```
git clone https://github.com/Courvilloise/FIRST2017
```

