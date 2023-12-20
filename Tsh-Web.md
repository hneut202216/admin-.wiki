# Troubleshootings Web 

## Situation 1 

Dans cette situation  le site interne d’une entreprise qui se consulte sous l’adresse ip 192 .168.0.4 ou  le nom d edomaine [www.formation.lab](http://www.formation.lab/)  n’est pas accessible .il faut faire un troubleshooting pour découvrir le problème et le réglé.

### 1. Outils utilisé :
Wireshark : Application qui permet d’avoir un aperçu sur toutes les communication sur un réseaux.

Links : Commande a utiliser en ligne de commande qui permet d’afficher le site Apache.
### 2. Détection du problème :
Tout d’abord j’ai lancer le DNS , le DHCP et le SOA . J’ai voulu lancer Apache2 grâce a la commande « apache2ctl start » mais j’ai reçu un message d’erreur.

![image](https://github.com/hneut202216/admin-/assets/147071100/267fee8a-09a1-4066-a522-46c046d4556a)

 
Pour réglé ce message d’erreur j’ai tout d’abord regarder si le html et les logs étaient bien présent (dans le Tp9 il fallait tout le temps le recréer). Le html et les logs sont bien présent ce qui veut dire que le problème viens d’autre part.

Par la suite j’ai été dans le dossiers d’Apache2 qui se trouve sur le chemin « etc/apache2 » . J’ai remarqué que il y a des dossiers indispensable au démarrage du site qui ne sont pas présent.

![image](https://github.com/hneut202216/admin-/assets/147071100/a9de7786-7821-4d8d-9ab7-9861f3275197)

 
Le  dossiers manquant était le mods-enabled. Ce dossiers contient des liens vers les fichiers des extensions spécifiques au serveur. 
Pour crée ce dossiers il faut utiliser la commande « mkdir mods-enabled » et pour lui assigner le contenu voulu il faut utiliser ces trois command « a2enmod authz_core » , « a2enmod mpm_prefork »  et « a2enmod dir ».

Maintenant si le fichiers principal est correct Apache devrai se lancer grâce avec la command « apache2ctl start ».
 
![image](https://github.com/hneut202216/admin-/assets/147071100/fd535bbb-a969-47b8-a2c8-f19ab7bcd700)

Pour vérifier que le service est bien lancé il faut utiliser « ps  -A » , cette commande permet de savoir tout les processus en cours(autre possibilité est d’utiliser nmap sur la machine client ou netstat sur la machine serveur)
Il n’y a plus d’erreur , il faut maintenant teste le site avec la command « links http://www.formation.lab/  -force-html» sur la machine du client 
 
![image](https://github.com/hneut202216/admin-/assets/147071100/daedda64-2934-43a4-9929-cf670322f978)

Il y a encore un message d’erreur . J’ai lancé Wireshark puis relancer le site et j’ai remarqué qu’il y a avait une interruption brusque (flag rst). 
 
![image](https://github.com/hneut202216/admin-/assets/147071100/aa3b8b51-da07-4a94-a581-9e55ce67e40f)

Il y a donc surement un problème dans le fichiers d’apache . il faut donc l’ouvrir grâce a la command « nano /etc/apache2/apache2.conf ».  

### 3. Solution :
Dans le fichiers il est inscrit que le site s’ouvre avec le port 8080 alors que le client lui souhaite l’ouvrir grâce au port 80 (le port 80 est présent pour elle protocole HTTP et les port 8080 sert a effectuer des connexion des périphérique.).
Par après il faut relancer Apache et afficher le site sur la machine client en utilisant « links http://www.formation.lab -force-html »
 
![image](https://github.com/hneut202216/admin-/assets/147071100/699b6a28-81de-42df-a162-5a9d2fa9e0bb)




## Situation2 
Le client a un problème car il n’arrive pas a accéder au site par défaut de « [www.formation.lab](http://www.formation.lab/) » mais sait y accéder si il ajoute le chemin du fichier html qui est « /index.html », il a le même cas avec les adresse IP.
### 1. Outils utilisé :
Wireshark : Application qui permet d’avoir un aperçu sur toutes les communication sur un réseaux.

Links : Commande a utiliser en ligne de commande qui permet d’afficher le site Apache.


### 2. Détection du problème : 

Comme dans la situation précédente je démarre tout les serveurs sans problème sauf Apache qui n’a pas de dossier mods-enabled (mkdir mods-enabled), il faut le créer et ajouter les données dont il a besoin grâce aux command a2enmod dir , a2enmod authz_core et a2enmod mpm_prefork .

Par après lancer Apache et aller sur la machine du client pour faire un test grâce a « links http://formation.lab » . Grâce a Wireshark nous pouvons regarder le problème.

![image](https://github.com/hneut202216/admin-/assets/147071100/91d810bd-25fc-4186-805e-00b1db49f2f9)

Wireshark nous indique une erreur « 404 not found » , ce qui veut dire que le html n’est pas trouver par default.  La configuration de Apache n’a pas de fichiers html par default .

### 3. Solution :
Pour résoudre le problème il faut il faut que le fichiers index.html soit le fichiers par défaut . Il faut donc ouvrir le fichiers Apache et ajouter les lignes suivantes.
 
![image](https://github.com/hneut202216/admin-/assets/147071100/61111b8e-caab-4712-8e54-daf2c5690091)

Par après relancer Apache et utiliser la commande « links http://www.formation/.lab » pour vérifier que le site marche correctement

![image](https://github.com/hneut202216/admin-/assets/147071100/1be37aee-5215-40f8-9e56-1a83a25f8f9a)
