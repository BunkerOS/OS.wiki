# Introduction
Le ProcessManager (ou gestionnaire de tâches) est la base de BunkerOS et de tout OS. Il permet de gérer les processus en marche et aussi ceux qui sont arrêtés. Le gestionnaire de processus de BunkerOS est représenté par la classe ProcessManager du fichier "/system/process_manager.py". Elle permet d'avoir accès n'importe où dans le système aux processus et à leurs états. Dans BunkerOS, un processus est représenté par la classe Window accessible dans le fichier "/system/window.py".

# I. États des processus
Chaque processus possède un état variable qui peut actuellement posséder 5 valeurs : actif, inactif et ne répond pas. Ces états sont regroupés dans une classe WStates présente dans le fichier "/system/utils.py". 

**WStates.ACTIVE** : Correspond à l'entier 0, cette valeur indique que le processus est lancé et actif.

**WStates.UNACTIVE** : Correspond à l'entier 1, cette valeur indique que le processus est arrêté et donc non visible à l'écran.

**WStates.NOT_RESPONDING**: Correspond à l'entier 2, cette valeur indique que le processus renvoie une erreur ou qu'il est rentré dans une boucle infinie.

# II.Données d'executions
La classe ProcessManager possède un attribut "executions_data" accessible grâce à la fonction "ProcessManager.executions_data()". C'est un dictionnaire qui possède en mémoire chaque informations des processus lancés. Ce dictionnaire possède plusieurs informations:

**exc_times**: Liste contenant les dix derniers temps de mise à jour du processus, en millisecondes.

**draw_times**: Liste contenant les dix derniers temps d'affichage du processus, en millisecondes.