# Labo 4 : Sécurisation Switch (DHCP Snooping & DAI)

**Auteur :** Dierickx Simon, étudiant en BAC 3 à l'EPHEC de Louvain-La-Neuve.
**Date :** 21 novembre 2025

## Objectifs de la sécurisation :

Suite aux attaques réalisées précédemment, nous allons implémenter deux mécanismes de sécurité de couche 2 (Switch) pour durcir le réseau :

1.  **DHCP Snooping :**
    Cette fonctionnalité permet de distinguer les ports "de confiance" (liés aux serveurs DHCP légitimes) des ports "non fiables" (utilisateurs).
    * **Ports Trusted (Confiance) :** Autorisés à envoyer des réponses DHCP (`DHCPOFFER`, `DHCPACK`).
    * **Ports Untrusted :** Bloqués s'ils tentent d'envoyer des messages serveurs. Cela neutralise instantanément les **Rogue DHCP**.
    De plus, le switch construit une base de données (Binding Database) associant [MAC + IP + Port + VLAN] pour chaque client légitime.

2.  **Dynamic ARP Inspection (DAI) :**
    Cette sécurité utilise la base de données créée par le DHCP Snooping pour valider les paquets ARP.
    Si une machine annonce "Je suis l'IP 10.1.0.254" (ARP Spoofing), le switch vérifie dans sa base de données. Si l'association MAC/IP ne correspond pas, le paquet ARP est rejeté.

### Infrastructure :

<img width="574" height="351" alt="image" src="https://github.com/user-attachments/assets/c6e6397b-e87a-4ab3-b054-25a96bc5a597" />

## 1) Activer le Snooping sur le Switch 1 
Pour réaliser cette action, il suffit de taper cette suite de commande dans le SW-01 :
`SW-01(config)#ip dhcp snooping
SW-01(config)#no ip dhcp snooping information option
SW-01(config)#ip dhcp snooping vlan 1
SW-01(config)#int G3/3
SW-01(config-if)#ip dhcp snooping trust
SW-01(config-if)#ip dhcp snooping limit rate 5`

### Explication des commandes : 
* ip dhcp snooping : Active globalement la fonctionnalité de sécurité DHCP sur le switch.
* no ip dhcp snooping information option : Désactive l'option 82 pour garantir la compatibilité avec le serveur.
* ip dhcp snooping vlan 1 : Active la surveillance DHCP spécifiquement pour le VLAN 1.
* int g3/3 : Rentrer sur l'interface Giga3/3
* ip dhcp snooping trust : Autorise ce port à envoyer des réponses DHCP (serveur légitime).
* ip dhcp snooping limit rate 5 : Limite à 5 paquets par seconde pour empêcher l'inondation.


## 2) Vérifier si le DHCP sur le rogue est toujours fonctionnel :
Pour que le client IT-01 reçoive une addresse provenant de ROGUE-1, il faut désactiver le dhcp sur le R1 via cette commande : `no service dhcp`
et redémarrer le client IT-01 pour qui demande via un DISCOVER une adresse IP.

<img width="253" height="42" alt="image" src="https://github.com/user-attachments/assets/cd2a3ca1-faa1-47e4-9e67-9c7b9e2f7e9a" />

Lors du redémarrage du client, il perd sa connectivité, il nous indique que ROGUE-1 n'est plus capable de fournir des adresses, il suffit de réactiver le dhcp sur R1 via `service dhcp`

> Pourquoi ?

Le client fait bien des demandes DISCOVER, mais comme le _DHCP Snooping_ est activée, le switch ne fait confiance qu'à l'interface G3/3
Il faut libérer le binding DHCP sur le routeur légitime en exécutant la commande suivante : `clear ip dhcp binding *`

### Fonctionnement : 
Le switch se débarassera de tous les paquets DHCP OFFER/ACK provenant de ports autres que ceux qui ont été manuellement indiqués comme légitimes.

## 3) Vérification du DHCP Snooping :
Pour cette section, on va vérifier si le dhcp snooping à bien fonctionner en exécutant la commande : 

`sh ip dhcp snooping` et voici le résultat de la commande : 

<img width="593" height="381" alt="image" src="https://github.com/user-attachments/assets/5f3b8468-59bd-461f-ba75-89b160e1194f" />
> Dans ce screen on peut observer que le VLAN 1 est bien activé et que le switch ne trust que l'interface G3/3

`sh ip dhcp snooping binding vlan 1` et le voici : 

<img width="667" height="137" alt="image" src="https://github.com/user-attachments/assets/af2b7f02-d544-40f7-8160-9f88a5cdd8d4" />
> Cette commande permet d'afficher les adresses qui ont bien été donnée par le dhcp légitime.

## 4) Configuration du DAI :
> C'est quoi le DAI :
Le DAI (Dynamic ARP Inspection) est une sécurité qui valide chaque paquet ARP en le comparant à la base de données fiable du DHCP Snooping. Il rejette automatiquement les paquets falsifiés pour empêcher les attaques d'usurpation d'identité (ARP Spoofing) et d'interception (Man-in-the-Middle).

La configuration du DAI se réalise sur le Switch et voici les commandes : 
`SW-01(config)#ip arp inspection vlan 1
SW-01(config)#int G3/3
SW-01(config-if)#ip arp inspection trust`

###Explication des commandes : 
* ip arp inspection vlan 1 : Active l'inspection ARP dynamique pour sécuriser le VLAN 1.
* Int g3/3 : Sélectionne l'interface Gigabit 3/3 pour appliquer la configuration.
* ip arp inspection trust : Désactive la vérification ARP sur ce port jugé fiable.

## 5) Vérification de la connectivité sur RED-1 :
Toutes les trames originant de RED-01 sont rejetées par le switch. En effet, son adresse IP fixe (.100) ne provient pas du service DHCP de RT-01, ce qui cause le switch à ne pas faire confiance à RED-01.

On peut autoriser RED-1 avec son ip fixe grâce à ces commandes : 

`SW-01(config)#arp access-list VL1-MAC-ALLOWED
SW-01(config-arp-nacl)#permit ip host 10.1.0.100 mac host 0242.4d20.0f00
SW-01(config-arp-nacl)# exit
SW-01(config)# ip arp inspection filter VL1-MAC-ALLOWED vlan 1`

### Explication des commandes : 
* arp access-list VL1-MAC-ALLOWED : Crée une liste d'accès pour définir des règles ARP manuelles.
* permit ip host 10.1.0.100 mac host 0242.4d20.0f00 : Autorise explicitement ce couple IP/MAC (nécessaire pour une IP statique).
* exit : quitte le mode de config
* ip arp inspection filter VL1-MAC-ALLOWED vlan 1 : Applique cette liste statique comme exception prioritaire pour le VLAN 1.

