# Diagramme UML
![image](https://github.com/user-attachments/assets/092c19cb-8ce4-41a0-a597-0d047b856122)

## Explication
Les deux classes principales sont **File** et **Pervision**, par la suite, divers fichiers peuvent être incorporés.

La classe File est celle où seront créé chaque objet contenant les métadonnées des fichiers choisis. La classe fichier est donc une représentation des fichiers dont les les données sont importées. Les données importées ici sont le nom, la date de création, la date de la dernière modification et la taille du fichier représenté. Des méthodes GET et SET ont été définis pour pouvoir récupérer ces données.

La classe Pervision quand à elle, hérite de la classe **Cmd** dont je rappelle, est une interface en Shell. Plusieurs fonctions ont été rajouter pour pouvoir interagir avec la classe (cls, ls, etc.).

Question d'utilisation, **les méthodes affectant le nom et la date de création ne seront pas utilisez car elle ne devrait normalement pas changer.**

> [NOTE : La méthode SET taille ne renvoie rien (VOID) et la méthode GET taille renvoie un string et non pas un integer]
