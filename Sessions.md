# Introduction
La plupart des OS possèdent un système de session, ce qui permet à chaque utilisateur d'avoir ses propres fichiers, ses propres applications, ect... La session se caractérise par un nom d'utilisateur et par un mot de passe. L'écran d'accueil des sessions est contenu dans le fichier "/system/connect.py", et les données des sessions sont contenues dans le fichier "/system/datas/sessions.bad".

## I. Caractéristiques des sessions
Le fichier "/system/datas/sessions.bad", contient la valeur des caractéristiques de sessions.

**name**: Nom d'utilisateur, affiché sur l'écran de connection.

**avatar**: Image de profil de l'utilisateur, contenue dans "/system/resx/connect". 

**password**: Mot de passe de la session, crypté en BAD 4096 (cryptage présent dans "/system/bad_4096.py").

#