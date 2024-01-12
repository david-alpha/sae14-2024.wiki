Première étape : créer la clé SSH

Avoir ou créer, le cas échéant, un compte github. ([https://www.github.com](https://www.github.com))

Dans votre invite de commande taper la commande : ssh-keygen -t ed25519 -C "bonjour"

un fichier va être créer dans le répertoire : C:\Users\admin/.ssh/id_ed25519

Attention le terme admin peut être modifié selon votre appareil.

Dans le répertoire ouvrez le dossier id_ed25519.pub.

A l’intérieur du fichier vous avez cette ligne : ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIC/XC7OwNmrIUgaAtN8Mh5tskFELrWortMbHB2c3Olu7 david

vous récupérer la première partie : ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIC/XC7OwNmrIUgaAtN8Mh5tskFELrWortMbHB2c3Olu7

Puis sur GITHUB : 
1. cliquer sur votre profil en haut à droite 
2. cliquer sur Settings
3. dans le menu de gauche cliquer sur SSH and GPG keys 
4. cliquer sur **new SSH Key**


***
Deuxième étape : synchroniser le dossier local avec le repository créé

Une fois la clé SSH créée vous devrez sur votre poste, en invite de commande vous positionné à la racine de votre répertoire et exécuter les commandes proposées par github 
 