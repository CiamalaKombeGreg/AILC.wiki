# Cahier des charges 
Ciamala Kombe Greg Mukendi<br>
15 août 2024

***

## Description du client
[Nom du client] est un gestionnaire d'informatique d'une entreprise de comptabilité qui s'occupe de la gestion d'un système de fichier en ligne permettant de déposer des factures et justificatifs pour ses clients.

***

## Présentation du Projet et de la problématique
Dans le cadre de son travaille, [Nom du client] se retrouve obligé de notifier personnellement les employées en cas de changements sur le système de gestion, ce qui lui fait perdre un temps conséquents et rend sa présence dans l'entreprise impératif en cas de modification du système.

***

## Objectif du client
Pour pouvoir simplifier les manœuvres de modifications du système, [Nom du client] aimerait disposer d'une application de surveillance permettant de notifier les autres employés des changements éventuels dans le répertoire du système de gestion afin d'automatiquement modifier les métadonnées inscrites dans un fichier CSV mais aussi de garder une liste des logs dans un fichier approprié. 

***

## Les intervenants
| Client  | Préstataire |
| ------------- | ------------- |
| [Nom du client]  | Ciamala Kombe Greg  |

***

## Les utilisateurs et public cible
Ce système sera exploitée pour tous employées de l'entreprise utilisant le système de gestion de notre client (compris). 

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

## Le coût du projet 
Estimation du temps de travail: 50 heures  
tarif par heure: 52€/h

***