# Labo 5 : CDP Flooding (Reconnaissance & DoS)

**Auteur :** Dierickx Simon, étudiant en BAC 3 à l'EPHEC de Louvain-La-Neuve.
**Date :** 21 novembre 2025

## But de l'attaque :

Cette attaque exploite le protocole **CDP (Cisco Discovery Protocol)**, activé par défaut sur les équipements Cisco.
Elle a deux objectifs :
1.  **Reconnaissance (Information Gathering) :** En écoutant ou en provoquant des paquets CDP, l'attaquant récupère des informations critiques sur le matériel réseau (Modèle, Version d'IOS, Adresse IP de management, VLAN Natif).
2.  **Déni de Service (DoS) :** En inondant le commutateur de fausses annonces de voisins (CDP Flooding), on sature la table des voisins et on surcharge le processeur (CPU) du switch, ce qui peut entraîner un ralentissement ou un plantage du réseau.

### Infrastructure :

<img width="566" height="375" alt="image" src="https://github.com/user-attachments/assets/d89d289f-8d66-4b03-9bf8-7bfa47ec6950" />

## 1) Vérifier la connectivité sur RED-1 :
Pour cette étape, on a besoin de vérifier la connectivité sur RED-1. Pour ça, il faut taper la commande suivante : `ping linux.org`

<img width="505" height="217" alt="image" src="https://github.com/user-attachments/assets/3adc2641-b3e4-4c1a-880a-d22c50f87111" />
> On observe bien que les pings vers l'adresse _linux.org_ fonctionnent bien.

## 2) Lancer une trace wireshark pour pouvoir suivre le trafic : 
Pour réaliser cette étape, il suffit de faire un clic droit sur le lien qui se trouve entre le Switch _SW-01_ et _RED-1_ :

<img width="265" height="165" alt="image" src="https://github.com/user-attachments/assets/f5510e41-19d3-466c-b9c1-b6b6321657ae" />
> Ensuite cliquez sur _Start capture_

Continuez en lançant une attaque CDP via RED-1 en exécutant la commande : `yersinia cdp -attack 0 -interface eth0`

<img width="406" height="56" alt="image" src="https://github.com/user-attachments/assets/f5349bd2-5075-486b-b2cd-5b4991c1cde1" />

La Capture nous renvoie des informations concernant l'attaque CDP qui à été effectuée. On peut observer la première attaque ci dessous : 

<img width="272" height="90" alt="image" src="https://github.com/user-attachments/assets/7c3d059f-000a-46f8-a21a-e924d2f84ecb" />
> On constate qu'il s'agit de la trame cdp qui a été envoyé par le logiciel malveillant.

<img width="272" height="227" alt="image" src="https://github.com/user-attachments/assets/75dd9b1d-e561-4571-8c62-41966b800c8d" />
> Et que cette photo, est une réponse de notre Switch.

### Constat :
On peut observer que la trame qui a été envoyé par l'attaque _yersinia_. On sait donc par la réception que le protocole est activé sur le switch.
Mais nous détenons également ses noms d'hôte et de domaine, sa version IOS, son unique adresse IP (gestion), l'interface reliée à RED-01 ainsi que le VLAN natif. C'est une méthode d'énumération très simple mais assez efficace.

## 3) Relancer une attaque _CDP Flooding_ :
Pour réaliser cette attaque, vous devez taper cette commande dans votre terminal RED-1 : `yersinia cdp -attack 1 -interface eth0`

Il y a une surcharge du CPU dés le lancement de l'attaque, pour ça il suffit de taper cette commande sur votre Switch pour l'observer :

<img width="660" height="561" alt="image" src="https://github.com/user-attachments/assets/62b1bf79-3a0e-45ca-bd31-956de334fc47" />
> On peut observer une surcharge du CPU
