# Méthodes de la classe File
## __ str __ (self)
surcharge et réécrit l'appelle d'écriture de la classe (par exemple lors d'un print()) 
PRE : -  
POST : retourne une string composée des données de l'objet.

## *GETTER* nom (self)
renvoie le l'attribut nom de l'objet classe.  
PRE : -  
POST : Fournit le nom du fichier qui a été sélectionné

## *GETTER* date de création (self)
renvoie le l'attribut de la date de création de l'objet classe.  
PRE : -  
POST : Fournit la date de création exacte du fichier qui a été sélectionné

## *GETTER* date de modification (self)
renvoie le l'attribut de la date de modification de l'objet classe.  
PRE : -  
POST : Fournit la dernière date où le fichier en question a été modifié

## *GETTER* taille (self)
renvoie le l'attribut taille de l'objet classe.  
PRE : -  
POST : Fournit la taille en octets exacte du fichier qui a été sélectionné

## *SETTER* nom (self, new_nom)
encode la nouvelle sélection de 'nom' dans l'attribut correspondant de l'objet classe.  
PRE : -  
POST : le paramètre **new_nom** sera affecter à l'attribut nom de l'objet classe.

## *SETTER* date de création (self, new_datec)
change la date de création du fichier dans l'attribut correspondant de l'objet classe.  
PRE : -  
POST : le paramètre **new_datec** sera affecter à l'attribut datec de l'objet classe.

## *SETTER* date de modification (self, new_datem)
change la date de la dernière modification du fichier dans l'attribut correspondant de l'objet classe.  
PRE : -  
POST : le paramètre **new_datem** sera affecter à l'attribut datec de l'objet classe.

## *SETTER* taille (self, new_taille)
encode la nouvelle sélection de 'taille' dans l'attribut correspondant de l'objet classe.  
PRE : -  
POST : le paramètre **new_taille** sera affecter à l'attribut taille de l'objet classe.

# Méthodes de la classe Pervision

## do_pervision (self, arg)
demande l'utilisation d'argument pour d'analyser le répertoire ou d'afficher les données des fichiers. analysée.  
PRE : -  
POST : l'argument donnée sera comparer pour lancer l'une des options possibles.

## do_ls (self, _(arg)_)
permet d'afficher le répertoire sur la console. L'argument ne doit pas être donner mais est nécessaire au bon fonctionnement de la méthode.  
PRE : -  
POST : print le répertoire en console via un appel en ligne de commande.

## do_cls (self, _(arg)_)
permet d'effacer le contenu écrit en console. Une fonction est appeler qui se charge de faire l'appel en ligne de commande. L'argument ne doit pas être donner mais est nécessaire au bon fonctionnement de la méthode.  
PRE : -  
POST : efface le contenu afficher en console via un appel en ligne de commande.

## do_fermer (self, _(arg)_)
fermer l'interface en ligne de command et met fin au programme. L'argument ne doit pas être donner mais est nécessaire au bon fonctionnement de la méthode.  
PRE : -  
POST : écrit en console un message d'aurevoir et retourne le `Boolean` 'true' pour mettre fin à la boucle de l'application.
