# ARP Cache Poisoning
## Laboratoire de Sécurité Réseau

**Auteur :** Dierickx Simon  
**Formation :** BAC 3 - EPHEC Louvain-La-Neuve  
**Date :** 20 novembre 2025

---

## Objectif de l'attaque

L'objectif de ce laboratoire est de démontrer la vulnérabilité du protocole ARP (Address Resolution Protocol). Ce protocole permet d'associer une adresse IP (ex: `10.1.0.1`) à une adresse MAC (physique).

**Le problème de sécurité :**

Le protocole ARP est "sans état" (stateless) et ne possède pas de mécanisme d'authentification. Une machine accepte aveuglément une réponse ARP, même si elle n'a jamais fait de requête.

---

## Infrastructure de test

![Infrastructure](https://github.com/user-attachments/assets/ffe091cc-3d1f-4b4d-b044-1542ede515c4)

> *Schéma tiré du cours de Sécurité de Laurent Schalkwijk (2025)*

---

## 1. Vérification avant l'attaque

### 1.1. Test de connectivité sur la victime

On va commencer par vérifier si internet est bien disponible sur la machine victime **IT-01** :

```bash
ping 1.1.1.1
```

![Ping IT-01](https://github.com/user-attachments/assets/6dba6534-6e4c-4ecc-b681-906adb01cc39)

La machine ping bien le 1.1.1.1

### 1.2. Vérification de la table ARP

On va maintenant vérifier que la table ARP est propre :

```bash
ip neigh show
```

![Table ARP propre](https://github.com/user-attachments/assets/75ef13ba-a714-4185-94d5-ea72d8378a4d)

> Ici, l'adresse MAC associée au routeur (10.1.0.254) est bien l'originale : `c2:01:fa:6a:00:00`

### 1.3. Vérification sur l'attaquant

Ensuite sur la machine attaquante **RED-01**, on va vérifier qu'internet est fonctionnel :

```bash
ping 1.1.1.1
```

![Ping RED-01](https://github.com/user-attachments/assets/d98234db-0b6e-42e9-98e9-a4e482e2fc94)

Tout comme sur IT-01, les pings passent bien.

### 1.4. Récupération de l'adresse MAC de l'attaquant

Ensuite, on récupère son adresse MAC :

```bash
ip addr show eth0
```

![MAC RED-01](https://github.com/user-attachments/assets/ae148435-d1de-42c0-bc71-f93422ad85e1)

L'adresse MAC de RED-01 est : `02:42:53:f0:25:00`

---

## 2. Phase de l'attaque

### 2.1. Activation de l'IP Forwarding

On se rend sur la machine attaquante **RED-01** afin d'activer le routage (IP Forwarding). Cette étape est importante car sinon, la victime perd la connexion internet et se rendra compte de l'attaque.

```bash
sysctl -w net.ipv4.ip_forward=1
```

![IP Forwarding](https://github.com/user-attachments/assets/38fbdc82-a840-437a-8ea2-3ac41c7832fd)

> La confirmation du `1` nous indique bien que le forwarding est activé

### 2.2. Lancement de l'ARP Spoofing

On lance l'ARP Spoofing vers notre victime. Le but de cette attaque est de se faire passer pour le routeur R1 alors que nous sommes la machine attaquante RED-01. Mais on va également lancer l'attaque sur le routeur R1 en se faisant passer pour la victime IT-01.

```bash
arpspoof -i eth0 -t 10.1.0.1 10.1.0.254 & arpspoof -i eth0 -t 10.1.0.254 10.1.0.1
```

![ARP Spoofing](https://github.com/user-attachments/assets/8e0faad0-df43-411b-bdd8-e5be661524b7)

> On voit bien via les lignes qu'on infecte le réseau :
> - `arp reply 10.1.0.254 is-at ...` : On dit à la victime que nous sommes le routeur
> - `arp reply 10.1.0.1 is-at ...` : On dit au routeur que nous sommes la victime

### 2.3. Capture du trafic

Pour capturer l'attaque il faut également lancer un `tcpdump -i eth0 icmp` sur l'attaquant et lancer un `ping 1.1.1.1` sur la machine victime (IT-01).

![Capture tcpdump](https://github.com/user-attachments/assets/4fe32ebc-1842-4721-a839-bd5538db68e8)

> On voit passer les requêtes (request) et les réponses (reply) ICMP au travers de la machine attaquante

### 2.4. Vérification de l'infection

Dans cette partie on va tout simplement vérifier si l'attaquant a bien infecté les différents services en tapant la commande `ip neigh show` sur la victime :

```bash
ip neigh show
```

![Table ARP infectée](https://github.com/user-attachments/assets/55ed183f-ebff-46fe-bc21-039b46a79dd7)

> Nous constatons que l'adresse IP du routeur (`10.1.0.254`) est désormais associée à l'adresse MAC de notre machine attaquante (`02:42:53:f0:25:00`).
> Le statut `REACHABLE` confirme que l'entrée est active. La victime enverra donc tout son trafic vers nous.

---

## 3. Comment se protéger (Contre-mesures)

L'attaque ARP Poisoning exploite l'absence d'authentification du protocole ARP. Voici les solutions pour s'en prémunir :

### 1. Dynamic ARP Inspection (DAI) - Solution Switch (Entreprise)

C'est la méthode la plus robuste. Sur des switchs administrables (ex: Cisco), on active le **DAI**.

- **Fonctionnement :** Le switch surveille les échanges DHCP (DHCP Snooping) et construit une base de données de confiance (IP X = MAC Y sur le Port Z).
- **Protection :** Si un paquet ARP arrive et contredit cette base de données (ex: un utilisateur tente de s'approprier l'IP du routeur), le switch bloque immédiatement le paquet et désactive le port de l'attaquant.

### 2. Entrées ARP Statiques - Solution locale

On peut configurer manuellement la table ARP d'une machine pour qu'elle n'accepte pas de mise à jour dynamique pour certaines IP critiques (comme la passerelle).

- **Commande :** `arp -s <IP> <MAC>`
- **Limite :** C'est très lourd à gérer. Si on change le routeur physiquement, il faut reconfigurer manuellement tous les PC du réseau. C'est viable uniquement pour des serveurs critiques.

### 3. Chiffrement des données - Mitigation

Le chiffrement ne bloque pas l'attaque ARP, mais il la rend **inutile**.

- **HTTPS / SSH / VPN :** Si l'attaquant intercepte le trafic grâce au MITM, il ne récoltera que des données chiffrées illisibles. C'est pourquoi l'utilisation de protocoles sécurisés (TLS) est impérative aujourd'hui.

### 4. Surveillance (Monitoring)

Des outils comme **Arpwatch** ou **XArp** surveillent le réseau et envoient une alerte aux administrateurs si une adresse MAC change pour une adresse IP donnée. Cela permet de détecter l'attaque, mais pas forcément de la bloquer instantanément.

---

**Document réalisé dans le cadre du cours de Sécurité Réseau - EPHEC Louvain-La-Neuve**