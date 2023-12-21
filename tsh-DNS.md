# Troubelshooting DNS

## Situation 1 
Dans cette situation l’employée se plaint qu’il ne peut pas avoir accès a internet.
### 1.	Outils utilisé : 
ifconfig : commande a utilisé sur un client pour savoir son adresse IP 
ping : établissement d’un contact depuis la machine ou il est exécuter jusque l’adresse IP sur lequel est représenter une machine
nslookup :permet d’avoir un adresse IP qui correspond a un nom de domaine ou inversement 
dig : même principe que nslookup 
Wireshark : application qui permet d’avoir un visuel sur les communication qu’il y a dans un réseaux
### 2.	Vérification du problème

Pour vérifier le problème nous allons démarrer le DNS et DHCP . Ensuite utiliser la commande « ifconfig » pour savoir si le client-1  a bien un IP.

![image](https://github.com/hneut202216/admin-/assets/147071100/9d8bd3e7-9d3e-4f0a-a456-bd355f4b824d)

Le client a bien reçu un IP donc nous allons regarder si il a accès a internet avec la commande « ping 8.8.8.8 ». 

![image](https://github.com/hneut202216/admin-/assets/147071100/37665e06-6e97-45c9-aa9c-622e4f4cfe86)

Le client arrive a accéder a internet , vérifions si ce n’est pas un problème de DNS en utilisant la commande « ping www.google.com ».

![image](https://github.com/hneut202216/admin-/assets/147071100/22432dc3-8dd5-4ba2-82d9-62d3596bc8d7)

Malheureusement le client ne peut pas y accéder ce qui veut dire qu’il y a un problème sur le nom de domaine. 
Dans ce cas plusieurs option vient a nous , la première est que le DNS n’est pas allumé (déjà allumé donc pas cette option) , la deuxième est que le DNS est mal configuré et la dernière est que le DHCP n’a pas transmit d’information au client a propos du DNS ou alors a propos d’un autre DNS qui n’est pas validé ou activé .

Pour la deuxième option pour regarder que le DNS soit bien configurer il faut utiliser la commande « nslookup [www.google.com](http://www.google.com/) 192.168.0.1 ».

![image](https://github.com/hneut202216/admin-/assets/147071100/ed9803c9-40bc-434c-b166-0687ddd5f282)

Nous remarquons que la configuration du DNS n’a aucun problème. Donc la 3 ème option est surement la bonne . pour vérifier i faut d’abord aller voir a quel DNS le client est connecter . on peut retrouver cette information dans le fichier « etc/resolv.conf » . il n’y a rien du tout dedans ce qui veut dire que le DHCP n’a pas préciser de server DNS au client. Pour le vérifier lancer Wireshark. Cette application permet de voir les différentes requête et réponse dans un réseaux , il permet aussi de voir si une information a bien été envoyer ou si il y a des erreurs. Dans ce cas la nous allons faire une nouvelle demande d’IP au DHCP avec « dhclient -r » pour retirer l’IP et « dhclient » pour en avoir une nouvelle adresse IP.

![image](https://github.com/hneut202216/admin-/assets/147071100/97747f6c-35d8-40a1-ad21-de51cc966bf6)

Nous voyons bien qu’il n’y a aucune information sur le server DNS.

### 3.	Solution :

Pour résoudre le problème il faut ouvrir le fichiers « etc/dhcp/dhcpd.conf » qui se trouve sur la machine DHCP  et lui ajouter une nouvelle ligne de code pour le DNS.
La ligne a ajouter sera option « domain-name-servers 192.168.0.1 ; ».
Après avoir changer ca relancer le DHCP te faites une nouvelle demande d’IP.
Ouvrez Wireshark et vous pouvez constater que le DHCP a envoyer l’IP du DNS au client ce qui va permettre de d’avoir accès au DNS et faire une requête sur internet 

![image](https://github.com/hneut202216/admin-/assets/147071100/a59b32a3-c17f-49ea-bcec-350b82a4738c)

Pour vérifier il faut faire un ping a google et il marche ce qu’il veut dire que le  problème est résolu.

![image](https://github.com/hneut202216/admin-/assets/147071100/47875ca8-0147-40ce-bd34-3ca2d6c75f61)

## Situation 2

### 1.	Outils utilisé :
 ifconfig : commande a utilisé sur un client pour savoir son adresse IP 
ping : établissement d’un contact depuis la machine ou il est exécuter jusque l’adresse IP sur lequel est représenter une machine
nslookup :permet d’avoir un adresse IP qui correspond a un nom de domaine ou inversement 
dig : même principe que nslookup 
Wireshark : application qui permet d’avoir un visuel sur les communication qu’il y a dans un réseaux
### 2.	Vérification du problème :
L’employée dis qu'il n'arrive pas a accéder au site intranet de l'entreprise mais a tout de même accès a internet.
Pour vérifier cela nous allons lancer le DNS , DHCP et le SOA. par la suite il faut utiliser la commande ifconfig pour regarder si le DHCP donne une adresse IP.

![image](https://github.com/hneut202216/admin-/assets/147071100/bc7e1424-fecd-4a8c-8404-a49f843d7a87)

Par la suite il faut vérifier que le pc sache accéder a internet donc il faut utiliser la commande "ping [www.google.com](http://www.google.com/)".

![image](https://github.com/hneut202216/admin-/assets/147071100/df02dcfc-362a-43ab-b46b-14ab9c8b9633)

le ping mache bien donc essayons de pinger le site [www.formation.lab](http://www.formation.lab/) .

![image](https://github.com/hneut202216/admin-/assets/147071100/cf6424dd-552e-4eeb-9270-cf48e673c6f1)

Malheureusement le client avait raison nous ne pouvons pas avoir accès au site de l’entreprise. 
Tout d’abord nous allons lancer Wireshark pour regarder les différentes communication sur le réseaux et refaire un "ping www.formation.lab" .

![image](https://github.com/hneut202216/admin-/assets/147071100/c7d61553-6e35-4555-a5ad-8595902edc34)

les réponse du DNS indique qu'il ne trouve rien mais renvoie des information a propos du DNS qui ne convient pas au formation.lab (problème au DNS).

La prochaine étape est de vérifier que le SOA marche correctement avec le commande « nslookup [www.formation.lab](http://www.formation.lab/) 192.168.0.2 » (requête itérative).

![image](https://github.com/hneut202216/admin-/assets/147071100/00015c7c-9800-4f91-a742-4701c8282e19)

Ce qui veut dire que le SOA n’a aucun problème.  Lee problème vient donc du DNS car il n’arrive pas a accéder au SOA quand il fait une demande intranet.

![image](https://github.com/hneut202216/admin-/assets/147071100/3ba8b27f-e658-432c-b8bd-78cf724e664b)

Nous pouvons conclure que le serveur DNS n’a pas accès au SOA et ne peut donc pas interagir avec le site intranet de l’entreprise.
### 3. La solution

Pour pouvoir accéder au site www.formation.lab il faut changer les configuration du résolveur. Il faut ouvrir le fichier etc/bind/named.conf et rajoute cette suite de ligne :
zone "formation.lab" IN {
        type forward;
        forwarders {192.168.0.2;};
        forward only;
};
ensuite relancer toutes les machines pour pouvoir utiliser le site formation.lab. il est aussi possible de faire une vérification en faisant un ping www.formation.lab

![image](https://github.com/hneut202216/admin-/assets/147071100/502b60b3-d6b0-45ec-a3c5-33e6bf44c0da)


## Situation 3
### 1.	Outils utilisé :
ifconfig : commande a utilisé sur un client pour savoir son adresse IP 
ping : établissement d’un contact depuis la machine ou il est exécuter jusque l’adresse IP sur lequel est représenter une machine
nslookup :permet d’avoir un adresse IP qui correspond a un nom de domaine ou inversement 
dig : même principe que nslookup 
Wireshark : application qui permet d’avoir un visuel sur les communication qu’il y a dans un réseaux

### 2.	Vérification du problème :
L’employée nous dis qu’il y a un problème avec l’intranet de l’entreprise mais qu’il a accès a internet.

Tout d’abord il faut lancer le DNS , le DHCP et le SOA. En démarrant le SOA , il indique un message d’erreur sur le fichiers formation.lab , ce fichiers renferme les différents IP associer au machine de l’intranet.
Ce messsage d’erreur indique le fichier formation.lab a un problème de FQDN(fully query domain name) , on peut le remarqué grâce au  soa.formation.lab.formation.lab , car il y a une repetition du nom de domaine.



![image](https://github.com/hneut202216/admin-/assets/147071100/9c3f6adb-6a46-4db0-a1e1-cf62cf5185d9)

### 3.	Solution :

Nous pouvons donc ouvrir le fichiers formation.lab qui se trouve dans la machine SOA.  Corriger le fichiers qui n’a pas utiliser de FQDN(fully query domaine name) .

![image](https://github.com/hneut202216/admin-/assets/147071100/813f19ff-da8c-474f-a46b-b98624b629e4)

Relancer le SOA et exécuter un ping [www.formation.lab](http://www.formation.lab/) qui marchera car le fichier de zone est bien configuré.

![image](https://github.com/hneut202216/admin-/assets/147071100/c46bbfd4-4650-4e80-bd82-71ca37ba1d7e)
