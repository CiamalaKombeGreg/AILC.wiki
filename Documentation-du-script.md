# Documentation du script

***

## Description
### Générale
L'application fonctionne via l'utilisation de trois fichiers principale:  
1. le fichier main.py où sera initialisé l'interface en ligne de commande, le module de surveillance et la gestion du lancement de l'application.  

2. le fichier pervision.py où sera placer le "blueprint" de la classe 'File' ainsi que le variable contenant tous les objets 'File' enregistrés. Des fonctions permettant de manipuler cette variable et les fichiers seront également définit dans ce fichier.  

3. le fichier log utilisée par **Watchdog**, ici en l'occurrence _watchdog.log_.

### Fichier main.py
![image](https://github.com/user-attachments/assets/8619ef1f-e443-4b5b-ae3c-f16bf662c711)

Bien sûr, les librairies importées sont d'importance primaire. Nous en utilisons 8 dans ce cas là avec 1 import visant le fichier pervision.py.

* `import os` : principalement pour faire des appel en console  
* `import cmd` : classe qui nous permet d'initialiser l'interface en ligne de commande  
* `import sys` : utilisé pour récuperer les arguments envoyé lors du lancement du programme  
* `import logging` : utilisé pour configurer la façon dont les logs créés par Watchdog seront encodés  
* `import argparse` : pour créer le système d'argument lors du lancement de l'application  
* `from watchdog.observers import Observer` : on importe l'observateur charger de surveiller le répertoire  
* `from watchdog.events import LoggingEventHandler` : on importe le module permettant de manipuler les évènements détecter  
* `from pervision import analyse, afficher` : on importe deux fonctions permettant d'analyser le répertoire et d'afficher les données récupérer sur les fichiers de ce dernier  

Deux fonctions importants sont rajouter juste avant l'initialisation de la class Pervision: `cls()` et `any_event()`.

La première est utilisée par l'une des méthode de la classe **Pervision**, elle permet d'appeler en console la commande charger d'effacer le contenu affiché.

La seconde est utilisée par la méthode de même nom comprise dans le module charger de manipuler les évènements détecter. Elle est importante car c'est elle qui permet d'automatiquement mettre à jour les donner du fichier **meta.csv** ainsi que la variable contenant les objets 'File'.

Nous avons ensuite la classe **Pervision** initier avec ces méthodes (voir [ici](https://github.com/CiamalaKombeGreg/AILC/wiki/Sp%C3%A9cification-des-m%C3%A9thodes#m%C3%A9thodes-de-la-classe-pervision)) ainsi que les paramètre pour personnaliser notre interface: une intro pour présentez l'application, une prompt pour simuler l'interface en shell et même un fichier pour être lier si nécessaire.

**Par la suite, nous arrivons l'appel principale du fichier où commence l'application.**

![image](https://github.com/user-attachments/assets/e5eb7cf4-bb92-46ba-b83f-7daab731d328)

Le module **argparse** est utilisé juste ici pour forcer l'utilisation d'un argument pour lancer le programme.

![image](https://github.com/user-attachments/assets/8c9a7b52-7bb4-428c-b799-91757a112982)

Le **Logging** permettant de personnaliser la structure des logs de Watchdog est configurer juste après.

![image](https://github.com/user-attachments/assets/ef870240-9740-427f-81ea-61b55bf824cd)

Pour finir, une superposition de condition sont utilisées pour vérifier le type d'argument reçu. On le rappelle, on demande ici un répertoire existant.

Dans le cas où toutes les conditions sont respecter, l'observateur et le module de manipulation d'évènements seront initier et la boucle pour lancer l'interface sera appelée.

### Fichier pervision.py

![image](https://github.com/user-attachments/assets/23e5845d-c113-4b84-8b14-6045a192b44b)

Dans le même cas que le fichier précédent, quelques modules sont importés pour utiliser l'application a bon escient, une petite différence est le rajout du module **datetime** et **csv** permettant de gérer les dates analysé sur les fichiers et le second d'y écrire des données.

![image](https://github.com/user-attachments/assets/5a1accdc-a1cc-4e73-81c6-417e205f215f)

La classe 'File' est utilisé comme plan de structure de chaque objet contenant les métadonnées d'un fichier. Ici, l'on encadre uniquement le nom, la date de création, la date de modification et la taille en octets du fichier analysé.

Pour ce qui est des méthodes, elles sont principalement utilisées pour récupérer et changer les attribut d'instance de l'objet (informez vous [ici](https://github.com/CiamalaKombeGreg/AILC/wiki/Sp%C3%A9cification-des-m%C3%A9thodes#m%C3%A9thodes-de-la-classe-file)). A notez que les méthodes pour modifier le nom et la date de création sont inutiles et ne sont présent que pour des tests supplémentaire.

![image](https://github.com/user-attachments/assets/739b8a4b-bc0c-4ca4-8a7c-65856ed6dea1)

On arrive maintenant dans la fonction **analyser** qui s'occupe de la récupération des métadonnées des fichiers présent dans le répertoire choisi, cette définition ne reçoit qu'un argument qui est le chemin d'accès du répertoire.

Dans l'image ci-dessus, un teste est effectuer pour vérifier que le répertoire existe toujours en cas de suppression accidentelle (quel idiot...). Elle permet stopper la continuation de la fonction et efface le contenu du fichier **meta.csv** qui pour savoir, contient les dernières métadonnées enregistrés de façon permanente. De plus, elle permet de vider la variable contenant les objets 'File', comme pour dire, mieux vaut éviter de supprimer le répertoire en question.

Pour ce faire, on ouvre le fichier _meta.csv _en écriture (m). Cela efface le contenu du fichier que nous refermons par la suite. Une exception est utiliser au cas où un problème surviendrait lors de l'ouverture du fichier (ce qui ne devrait normalement jamais arriver).

![image](https://github.com/user-attachments/assets/dfe8d409-b982-4099-b6de-733d8091af15)

C'est dans cette section du code que les données sont récupérer, nous avons ici une nouvelle utilisation du module **os** qui nous permet de "fetch" les métadonnées de chaque fichier du répertoire.

Par la suite, les données sont soit utilisées pour changer un objet 'File' qui correspondrait au nom du fichier ou dans un autre cas, un nouvelle objet sera créer pour correspondre à ce dernier.

![image](https://github.com/user-attachments/assets/f0604bdb-584b-495d-be5c-2b46dd283409)

On peut voir que directement après, une fonction n'ayant pour but que de vider et effacer les fichiers n'existant plus de la variable les contenant est appelée.

![image](https://github.com/user-attachments/assets/902237d2-dc3a-41ec-be04-918c7feefd4c)

Cette fonction n'est pas conséquente et ne fait que supprimer les objet de la classe qui ne sont pas retrouvé dans le répertoire. A notez que la fonction reçoit deux ensembles en paramètre qui sont les clés des chaque objet et la liste des noms de fichiers retrouver.

![image](https://github.com/user-attachments/assets/95009dbf-db26-455a-bada-3a79a41b4655)

La dernière section de la définition permet d'écrire nos métadonnées directement dans le fichier via un appelle d'écriture. Une méthode d'exception est utilisée en cas possible de problème lors de l'ouverture du fichier.

Nous pouvons voir ici l'utilité du module **csv** finalement utilisé pour pour écrire dans le fichier _meta.csv_.

![image](https://github.com/user-attachments/assets/86524366-2d2b-430e-85b1-0c0a5786e54f)

La dernière fonction présente ne sert qu'à afficher le contenu de la variable _files_ contenant l'ensemble des objet 'File'. Ci-dessus, on essaie de créer un tableau pour afficher cela en forme.

![image](https://github.com/user-attachments/assets/2267e702-6819-4276-8dbc-063c39e7e88e)

Un dictionnaire est utilisées pour encoder la largeur de chaque colonnes.

***

## Test
### Test de création

![image](https://github.com/user-attachments/assets/68354bca-6b9f-4ed1-8bf7-41307ba84595)

Pour le teste de création, nous initions un objet 'File' avec des données hard codées.

![image](https://github.com/user-attachments/assets/bc5f1b98-522a-48a8-ab9d-5545266bf2ea)

On utilise ici la classe 'File' importer du fichier pervision.py pour tester ci les méthode fonctionne.

![image](https://github.com/user-attachments/assets/3f8f431d-0a49-46f1-aa42-7aa61cd8e45c)

On teste ensuite les méthodes setter de la classe.

![image](https://github.com/user-attachments/assets/a8f98ccf-8d8f-4520-ab6d-a0b98118827c)

Une méthode se basant sur analyse est crée pour tester les conditions ainsi que le "fetch" des métadonnées.

![image](https://github.com/user-attachments/assets/0764b535-729f-4e29-b209-5e06190119f2)

En fonction du path et fichier, le retour correspondra à l'une des valeurs demandées.

![image](https://github.com/user-attachments/assets/538e5665-85a8-456a-ba3e-91a9fab8e81a)

Le dernier teste portera sur la suppression des objet non pertinent, on a ici une fonction similaire à celle du fichier pervision.py, sauf qu'elle renvoie une valeur.

![image](https://github.com/user-attachments/assets/0ca41023-5dc6-4cdd-b5f1-050cd95ea543)

L'ensemble renvoyé doit correspondre à celle demander. Il faut noter qu'il est impossible que la variable contenant les objets 'File' se retrouve avec un fichier manquant, une seule exception est lors de l'ouverture du fichier où la variable est vide.

![image](https://github.com/user-attachments/assets/d7423564-3da8-42a7-b3a6-27a0b54579ae)

Voici le coverage finale...
