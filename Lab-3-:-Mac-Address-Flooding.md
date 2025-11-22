# Labo 3 : MAC Address Flooding

**Auteur :** Dierickx Simon, étudiant en BAC 3 à l'EPHEC de Louvain-La-Neuve.
**Date :** 21 novembre 2025

## But de l'attaque :

L'objectif est de saturer la table d'adresses MAC (table CAM) du commutateur (Switch).
Un switch possède une mémoire limitée pour stocker les correspondances [Port <-> Adresse MAC]. Si un attaquant inonde le switch avec des milliers de fausses adresses MAC, la table se remplit complètement.

**Le problème de sécurité :**
Une fois la table pleine, le switch ne peut plus apprendre de nouvelles adresses. Pour ne pas perdre de trafic, il entre en mode **"Fail-Open"** : il se comporte comme un **Hub**.
Cela signifie qu'il diffuse (Broadcast) toutes les trames qu'il reçoit sur tous les ports. L'attaquant peut alors intercepter tout le trafic du réseau sans avoir besoin de faire de l'ARP Spoofing.

### Infrastructure :

<img width="616" height="321" alt="image" src="https://github.com/user-attachments/assets/a974b7f8-06bf-4bc6-9925-1387ead8a7c6" />

## 1) Vérifier si le RED-1 si tout fonctionne bien : 
Pour réaliser cette vérification, il faut éxécuter la commande suivante : `ping Linux.org` et vous devriez avoir ça comme réponse : 

<img width="491" height="203" alt="image" src="https://github.com/user-attachments/assets/db0fcfcc-6763-4cd5-b6a2-6273e1ab8cdc" />
> On voit bien que mes pings sont bien reçus par Linux.org

## 2) Vérifier sur le switch SW-01, sa table d'adresses MAC :
Pour réaliser celle-ci, il suffit de taper la commande suivante : `sh mac address-table dynamic` et vous devriez avoir cette réponse : 

<img width="360" height="200" alt="image" src="https://github.com/user-attachments/assets/f7a45b37-3364-4354-b391-449dfd8aa5d9" />
> Dans ce screen, on peut observer que 3 MAC adresses disponibles dans le réseau.

Pour continuer on peut afficher le nombre MAC Address distribuée. Pour ça, il faut taper : `sh mac addresse-table count` et vous devriez avoir ça :

<img width="372" height="199" alt="image" src="https://github.com/user-attachments/assets/1a918831-6a93-44e5-aa53-e7489e33c2f5" />

## 3) Utilisation de la commande _macof_ pour réaliser une tentavie d'attaque de type DHCP 
Pour réaliser cette commande il faut taper la commande : `macof -i eth0`

<img width="644" height="420" alt="image" src="https://github.com/user-attachments/assets/277dc803-5e73-487c-b4f2-023e81a6465b" />
> Le nombre de commande est interminable

### C'est quoi cette attaque DHCP Starvation : 

1. L'attaquant inonde le serveur DHCP légitime de milliers de fausses requêtes DISCOVER en utilisant des adresses MAC aléatoires.

2. Le serveur, ne vérifiant pas l'identité des demandeurs, alloue une adresse IP à chaque requête jusqu'à épuisement de son stock.

3. Une fois la zone de réservation (pool) saturée, le serveur ne peut plus fournir d'adresses aux clients légitimes.

4. Cela provoque un Déni de Service (DoS) empêchant les nouvelles machines de rejoindre le réseau.

5. Cette saturation permet souvent d'introduire ensuite un serveur DHCP pirate (Rogue) qui prendra le relais pour intercepter le trafic.


Et voici la preuve que l'attaque à fonctionner, il suffit de retaper la commande `sh mac address-table count` pour voir le nombre de mac adresses qui à énromément augmenté : 

<img width="359" height="167" alt="image" src="https://github.com/user-attachments/assets/05dea9f3-d573-4b3d-acc0-8407d2a80900" />
> Passer de 3 à 6235 en 10 secondes ce qui prouve que l'attaque a bien fonctionnée.

Le débit de qui est envoyé par RED-1 n'est pas asser puissant pour remplir la table des mac adresses complètement. Mais on peut observer une nette augmentation de l'utilisation du cpu grâce à cette commande : `sh processes cpu history`

<img width="574" height="351" alt="image" src="https://github.com/user-attachments/assets/33bf79ca-ee89-4cc6-b88a-6953d6e81400" />

## 4) Comment se protéger de cette attaque : 
Les switches modernes peuvent implémenter la port-security, qui permet d'empêcher partiellement ce type d'attaque. Il est également possible de limiter la quantité de MAC addresses acceptées par interface réseau, et de segmenter le réseau en VLANs pour limiter l'étendue de l'impact.
