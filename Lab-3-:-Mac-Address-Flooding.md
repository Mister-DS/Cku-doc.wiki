# MAC Address Flooding
## Laboratoire de Sécurité Réseau

**Auteur :** Dierickx Simon  
**Formation :** BAC 3 - EPHEC Louvain-La-Neuve  
**Date :** 21 novembre 2025

---

## Objectif de l'attaque

L'objectif est de saturer la table d'adresses MAC (table CAM) du commutateur (Switch).

Un switch possède une mémoire limitée pour stocker les correspondances [Port <-> Adresse MAC]. Si un attaquant inonde le switch avec des milliers de fausses adresses MAC, la table se remplit complètement.

**Le problème de sécurité :**

Une fois la table pleine, le switch ne peut plus apprendre de nouvelles adresses. Pour ne pas perdre de trafic, il entre en mode **"Fail-Open"** : il se comporte comme un **Hub**.

Cela signifie qu'il diffuse (Broadcast) toutes les trames qu'il reçoit sur tous les ports. L'attaquant peut alors intercepter tout le trafic du réseau sans avoir besoin de faire de l'ARP Spoofing.

---

## Infrastructure de test

![Infrastructure](https://github.com/user-attachments/assets/a974b7f8-06bf-4bc6-9925-1387ead8a7c6)

---

## 1. Vérifier si le RED-01 fonctionne bien

Pour réaliser cette vérification, il faut exécuter la commande suivante :

```bash
ping Linux.org
```

![Ping Linux.org](https://github.com/user-attachments/assets/db0fcfcc-6763-4cd5-b6a2-6273e1ab8cdc)

> On voit bien que mes pings sont bien reçus par Linux.org

---

## 2. Vérifier sur le switch SW-01 sa table d'adresses MAC

Pour réaliser celle-ci, il suffit de taper la commande suivante :

```cisco
sh mac address-table dynamic
```

![Table MAC](https://github.com/user-attachments/assets/f7a45b37-3364-4354-b391-449dfd8aa5d9)

> Dans ce screen, on peut observer que 3 adresses MAC sont disponibles dans le réseau

Pour continuer on peut afficher le nombre de MAC addresses distribuées. Pour ça, il faut taper :

```cisco
sh mac address-table count
```

![MAC Count](https://github.com/user-attachments/assets/1a918831-6a93-44e5-aa53-e7489e33c2f5)

---

## 3. Utilisation de la commande macof pour réaliser une tentative d'attaque

Pour réaliser cette commande il faut taper :

```bash
macof -i eth0
```

![Macof Attack](https://github.com/user-attachments/assets/277dc803-5e73-487c-b4f2-023e81a6465b)

> Le nombre de commandes est interminable

### C'est quoi cette attaque DHCP Starvation :

1. L'attaquant inonde le serveur DHCP légitime de milliers de fausses requêtes DISCOVER en utilisant des adresses MAC aléatoires.

2. Le serveur, ne vérifiant pas l'identité des demandeurs, alloue une adresse IP à chaque requête jusqu'à épuisement de son stock.

3. Une fois la zone de réservation (pool) saturée, le serveur ne peut plus fournir d'adresses aux clients légitimes.

4. Cela provoque un Déni de Service (DoS) empêchant les nouvelles machines de rejoindre le réseau.

5. Cette saturation permet souvent d'introduire ensuite un serveur DHCP pirate (Rogue) qui prendra le relais pour intercepter le trafic.

Et voici la preuve que l'attaque a fonctionné, il suffit de retaper la commande `sh mac address-table count` pour voir le nombre de mac adresses qui a énormément augmenté :

![MAC Count après attaque](https://github.com/user-attachments/assets/05dea9f3-d573-4b3d-acc0-8407d2a80900)

> Passer de 3 à 6235 en 10 secondes ce qui prouve que l'attaque a bien fonctionné

Le débit qui est envoyé par RED-01 n'est pas assez puissant pour remplir la table des mac adresses complètement. Mais on peut observer une nette augmentation de l'utilisation du CPU grâce à cette commande :

```cisco
sh processes cpu history
```

![CPU Usage](https://github.com/user-attachments/assets/33bf79ca-ee89-4cc6-b88a-6953d6e81400)

---

## 4. Comment se protéger de cette attaque

Les switches modernes peuvent implémenter la port-security, qui permet d'empêcher partiellement ce type d'attaque. Il est également possible de limiter la quantité de MAC addresses acceptées par interface réseau, et de segmenter le réseau en VLANs pour limiter l'étendue de l'impact.