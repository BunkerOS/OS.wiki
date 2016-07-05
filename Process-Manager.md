# Introduction
Le ProcessManager (ou gestionnaire de tâches) est la base de BunkerOS et de tout OS. Il permet de gérer les processus en marche et aussi ceux qui sont arrêtés. Le gestionnaire de processus de BunkerOS est représenté par la classe ProcessManager du fichier "/system/process_manager.py". Elle permet d'avoir accès n'importe où dans le système aux processus et à leurs états. Dans BunkerOS, un processus est représenté par la classe Window accessible dans le fichier "/system/window.py". Chaque procéssus possède un ID fixe et des données d'executions.

# I. États des processus
Chaque processus possède un état variable qui peut actuellement posséder 5 valeurs : actif, inactif et ne répond pas. Ces états sont regroupés dans une classe WStates présente dans le fichier "/system/utils.py". 

**WStates.ACTIVE** : Correspond à l'entier 0, cette valeur indique que le processus est lancé et actif.

**WStates.UNACTIVE** : Correspond à l'entier 1, cette valeur indique que le processus est arrêté et donc non visible à l'écran.

**WStates.NOT_RESPONDING**: Correspond à l'entier 2, cette valeur indique que le processus renvoie une erreur ou qu'il est rentré dans une boucle infinie.

# II.Données d'executions
La classe ProcessManager possède un attribut "executions_datas" accessible grâce à la fonction "ProcessManager.executions_datas()". C'est un dictionnaire qui possède en mémoire chaque informations des processus lancés. Ce dictionnaire possède plusieurs informations:

**exc_times**: Liste contenant les dix derniers temps de mise à jour du processus, en millisecondes.

**draw_times**: Liste contenant les dix derniers temps d'affichage du processus, en millisecondes.

# III. Gestion des processus
## A. Accès aux processus
Les processus sont enregistrés dans une liste se nommant "_windows" accessible via la fonction "ProcessManager.windows()". Pour obtenir les processus dans l'ordre de création il faut faire appel à la fonction "ProcessManager.windows_ordered_by_date()", qui renvoi l'attribut "_adding_order" contenant les processus rangés par ordre de création. 

## B. Ajout de processus
On peut ajouter des processus grâce aux fonctions "ProcessManager.add_windows" et "ProcessManager.add_windows_and_init()".

**ProcessManager.add_windows(*news)**: Fonction qui prend en argument une liste de fenêtres et qui va les ajouter à "ProcessManager._windows" et "ProcessManager._adding_order" **sans** les initialisers. Ce qui veut dire qu'elles ne possederont pas les attributs "exc_times" et "draw_times" puisqu'elles n'auront pas été ajoutées au dictionnaire "_execution_data".

**ProcessManager.add_windows_and_init(window, *args)**: Fonction qui prend en argument une fenêtre et ses arguments d'initialisation. **ATTENTION**: Ces arguments **ne sont pas** les données d'executions, il s'agit d'arguments propres au processus.

## C. Arrêt de processus
On peut arrêter des processus grâce à la fonction "ProcessManager.remove_process()", cette fonction prend en argument l'ID du processus. Attention, cette fonction ne fait que passer l'état du processus en WStates.UNACTIVE, elle ne le supprime pas.
