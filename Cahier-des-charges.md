# Cahier des charges 
Ciamala Kombe Greg Mukendi<br>
15 août 2024

***

## Description du client
Monsieur Martin Dupond travaille dans la police depuis plus de 15 ans, il se spécialise dans les enquêtes criminelles. Son rôle consiste à résoudre les enquêtes et à enregistrer toutes les informations qui y sont liées.

***

## Présentation du Projet et de la problématique
L'enquêteur Dupond se trouve submergé par une quantité considérable de documents d'enquêtes. Il est donc très difficile d'organiser et de retrouver les éléments nécessaires pour une enquête, ce qui lui coûte énormément de temps qui pourrait être utilisé à d'autres activités.

Monsieur Dupond souhaite disposer d'un outil facilitant la gestion d'enquêtes, y compris leur enregistrement, leurs informations, le tout dans le but de réduire la quantité de documents papier

***

## Objectif du client
Dans le cadre de son travail et pour gagner d'avantage de temps à consacrer à d'autres activités, Mr.Dupond voudrais être en possession d'une application de gestion spécialisé dans le travail d'enquêteur; un logiciel permettant d'enregistrer, analyser, modifier et effacer les enquêtes ainsi que tout ses éléments. Il offrirait la capacité de se renseigné sur n'importe quelle enquête en très peu de temps.

L'objectif final est de pouvoir obtenir et optimiser son temps, pouvant être réattribuer à d'autres activités.

***

## Les intervenants
Du coté client nous avons M.Dupond qui est un enquêteur de police.<br>

Le prestataire est le groupe 2TL2-1, représenté par C.Martin, C.K.Greg et Z.Wilfried. 

***

## Les utilisateurs et public cible
Le programme sera exploité par M.Dupond et l'ensemble de ses collègues travaillant sur les enquêtes.  

***

## Planification et organisation
Les intervenants se sont accordés sur une réunion de feedback en début, milieu et fin de projet. Le projet sera réalisé sans contrainte de temps. La présentation sera réalisée par le groupe 2TL2-1 pour M.Dupond qui pourra évaluer l'avancée du projet et s'il y a des modifications a faire.

En ce qui concerne le MVP il regroupera les fonctionnalités de base comme l'enregistrement d'enquêtes et la visualisation de ses informations. M.Dupond devra validé l'adéquation des services sur base du prototype du point de vue fonctionnel.

***

## Demandes fonctionnelles

### Objectifs principaux
Le client souhaite un logiciel développé en python avec la possibilité de créer, se connecter sur plusieurs profils et lui permettant de centraliser les différents enquêtes et de les catégoriser par état (toujours en cours ou terminée). Elles devront être regroupées sur une interface graphique ainsi que les différentes informations qui les concernent, telles que:
* La liste des suspects
* Les différents lieux concernés
* Les preuves (empreintes, analyse d'ADN, enregistrement audio et visuel, etc)
* Un indicateur du taux de criminalité par rapport au nombre d'enquête pour un lieu donné

### Implémentation supplémentaire pour les preuves

M.Dupond souhaiterait avoir la possibilité de voir les lieux du crime d'un point de vue satellitaire à l'aide d'une interface, l'enqueteur voudrait aussi l'ajout d'enregistrement audio (intérrogatoire).

### Outils complémentaire

Le client souhaite un algorithme lui permettant de voir les probabilités qu'un suspect soit potentiellement coupable ou non. Il voudrait aussi la possibilité de pouvoir afficher une ligne temporelle sur les activités d'un suspect comme par exemple où se trouvait le suspect à une date et heure donnée.Pour se détendre avec ses collègues M.Dupond aimerait avoir un blog (chat textuel) où il pourrait plaisanter avec les autres enquêteurs. Pour pouvoir améliorer l'organisation des enquêtes il souhaiterait la création d'un agenda commun entre collègues.

***

## Exigences non fonctionnel

Etant donné que le client travail pour la police les interfaces et différents visuel du programme doivent être sobre et en conformité avec son métier. Il voudrait aussi que le programme soit réalisé en python et l'utilisation d'une classe générique pour les dossiers criminels. 

***

### Système de notification

Le client pourrait avoir la possibilité de recevoir des notifications sous forme SMS ou sous format mail pour la mise à jour de l'état d'une enquête. Cependant il devra être paramètrable comme par exemple pour les week-ends, les soirées ou encore les vacances.

***

### Gestion de la maintenance 
Le client souhaite que l'on prenne en main la maintenance et qu'on lui fasse un suivit tout les mois pour les potentiels modifications.

***

## MVP
Un programme qui va gérer plusieurs enquêtes en les regroupant et en les catégorisant par rapport à la gravité des faits et à la date de l’enquête. Chaque enquête sera implémentée avec différentes catégories comme le type d’enquête (infraction, délit, crime), la liste des suspects, le lieu du crime, la date ou encore les preuves et les témoins.

***

## Le coût du projet 
Estimation du temps de travail: 50 heures  
tarif par heure: 52€/h

***