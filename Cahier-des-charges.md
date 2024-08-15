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
Le client souhaite une application fonctionnelle permettant de surveiller et notifier les employées et utilitaires du système de gestion de tout changement apporté au répertoire regroupant factures et justificatifs, cet application doit être capable de :
* extraire les métadonnées de chaque fichier d'un répertoire compris par nom, date de création, date de modification et taille
* stockées ces métadonnées dans un fichier CSV
* surveiller tout changement apporté aux fichiers de ce répertoire (suppression, ajout ou modification) via l'utilisation du module Watchdog
* inscrire les évènements et changement dans un fichier log
* modifier dans le fichier CSV la ligne de métadonnées concernée en cas de modification du fichier correspondant.

### Fichier log

Chaque évènements apportées aux fichiers du répertoires (Suppression, création et modification) doivent être encodée dans un fichier log adaptée. Chaque retranscription doit comprendre les métadonnées concernés ainsi que le type d'évènements.

***

## Exigences non fonctionnel

L'application devra comprendre une interface en ligne de commande et devra . Le client voudrait aussi que le programme soit réalisé en python. 

***

### Watchdog

Le client voudrait que nous utilisions le module Watchdog pour ce qui concerne le monitoring des fichiers du répertoire contenant les fichiers ciblés.

***

## Le coût du projet 
Estimation du temps de travail: 20 heures  
tarif par heure: 34€/h

***