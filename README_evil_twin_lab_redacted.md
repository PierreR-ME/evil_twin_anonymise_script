# 🛡️ Script Evil Twin (lab pédagogique uniquement)

> ⚠️ **AVERTISSEMENT IMPORTANT**
>
> Ce document est fourni uniquement pour **documenter, expliquer et anonymiser** un script utilisé dans un **cadre légal et autorisé** :
>
> - laboratoire personnel
> - environnement de test contrôlé
> - mission de sécurité explicitement autorisée
>
> Il ne constitue **pas** un guide d’attaque réutilisable contre un réseau tiers.

---

## 🎯 Objectif

Ce dépôt a pour but de **présenter et documenter** un script de laboratoire permettant de simuler un environnement Wi-Fi de test afin d’étudier :

- le nettoyage d’un environnement réseau local
- la préparation d’une interface Wi-Fi
- le lancement de services réseau locaux
- la logique de redirection de trafic dans un cadre d’analyse
- les effets de bord sur la connectivité de la machine hôte

---

## ⚙️ Vue d’ensemble

Le script suit la logique suivante :

1. arrêt des services pouvant entrer en conflit
2. remise à zéro d’une partie de la configuration réseau locale
3. configuration de l’interface Wi-Fi de laboratoire
4. activation du transfert IPv4
5. démarrage d’un point d’accès de test
6. lancement d’un service DHCP/DNS local
7. démarrage d’un serveur web local
8. ajout de règles de redirection réseau
9. affichage d’un journal de surveillance

---

## 🔍 Explication détaillée

### 1. Nettoyage de l’environnement

Cette phase vise à éviter les conflits avec des services déjà actifs sur la machine.

Services stoppés ou nettoyés :

- `hostapd`
- `dnsmasq`
- `NetworkManager`
- `systemd-resolved`

Actions complémentaires :

- vidage des règles `iptables`
- libération du port DNS `53` en UDP et TCP

Effet recherché :

- repartir d’un état plus prévisible avant le lancement du lab

Attention :

- cette étape peut couper la connectivité réseau normale de la machine
- elle peut aussi perturber la résolution DNS tant que les services ne sont pas relancés

---

### 2. Configuration de l’interface Wi-Fi

Le script prépare ensuite une interface réseau dédiée au lab.

Actions réalisées :

- arrêt de processus susceptibles d’interférer avec la carte Wi-Fi
- déblocage éventuel via `rfkill`
- attribution d’une adresse IP locale statique
- activation de l’interface

But :

- disposer d’une interface locale utilisable par les services du lab

---

### 3. Activation du routage IPv4

Le script active le paramètre suivant :

```bash
net.ipv4.ip_forward=1
```

But :

- permettre au système de transférer des paquets entre différents flux réseau

Conséquence :

- tant que cette option reste active, le comportement réseau de la machine n’est plus celui d’un simple poste client classique

---

### 4. Démarrage du point d’accès de laboratoire

Le script lance `hostapd` à partir d’un fichier de configuration externe.

Rôle :

- faire jouer à la machine le rôle de point d’accès Wi-Fi dans le lab

Le contenu exact du fichier de configuration n’est pas reproduit ici afin d’éviter de publier des paramètres sensibles ou réutilisables.

---

### 5. Lancement du service DHCP/DNS

Le script démarre `dnsmasq` avec :

- une interface d’écoute dédiée
- une plage d’adresses IP locale
- des règles de résolution DNS redirigées vers la machine du lab

Rôle :

- attribuer automatiquement une adresse IP aux clients connectés dans l’environnement de test
- faire converger certaines requêtes vers l’hôte local pour l’observation du comportement des clients

---

### 6. Démarrage du serveur web

Le script lance ensuite un serveur web local via `apache2`.

Rôle :

- servir une page locale de test
- recevoir les connexions HTTP redirigées

---

### 7. Redirection du trafic

Des règles `iptables` sont ensuite ajoutées afin de rediriger une partie du trafic entrant vers le serveur web local.

Logique générale :

- autorisation du transfert
- acceptation du trafic entrant sur l’interface du lab
- redirection de certains flux TCP vers le serveur local
- activation d’une règle de type NAT masquerading

Cette section est volontairement décrite à haut niveau dans ce README.

---

### 8. Surveillance

Enfin, le script utilise un affichage périodique d’un fichier journal local.

Rôle :

- observer en temps réel ce qui est écrit dans un fichier de sortie du lab

---

## 🧾 Version anonymisée du script

Le script ci-dessous est une **version expurgée** destinée à la documentation.  
Toutes les données potentiellement sensibles ou trop spécifiques ont été remplacées par des marqueurs génériques.

```bash
#!/bin/bash

echo "[*] Nettoyage..."
sudo killall <SERVICE_AP> 2>/dev/null
sudo pkill <SERVICE_DHCP_DNS> 2>/dev/null
sudo systemctl stop <SERVICE_RESEAU_1>
sudo systemctl stop <SERVICE_RESEAU_2>
sudo iptables -t nat -F
sudo iptables -F FORWARD
sudo fuser -k 53/udp 2>/dev/null
sudo fuser -k 53/tcp 2>/dev/null

echo "[*] Configuration interface..."
sudo <OUTIL_PREPARATION_WIFI>
sudo rfkill unblock all
sudo ip addr add <IP_LAB>/24 dev <INTERFACE_WIFI>
sudo ip link set <INTERFACE_WIFI> up

echo "[*] Activation IP forwarding..."
sudo sysctl -w net.ipv4.ip_forward=1

echo "[*] Lancement point d'accès de lab..."
sudo <SERVICE_AP> <FICHIER_CONFIG_AP> &
sleep 3

echo "[*] Lancement DHCP/DNS..."
sudo <SERVICE_DHCP_DNS> --no-daemon \
  --interface=<INTERFACE_WIFI> \
  --dhcp-range=<PLAGE_IP> \
  --address=/#/<IP_LAB> \
  --address=/ <ENTREE_DNS_TEST_1> /<IP_LAB> \
  --address=/ <ENTREE_DNS_TEST_2> /<IP_LAB> &
sleep 2

echo "[*] Lancement serveur web..."
sudo systemctl start <SERVICE_WEB>
sleep 1

echo "[*] Redirection trafic..."
sudo iptables -P FORWARD ACCEPT
sudo iptables -A FORWARD -i <INTERFACE_WIFI> -j ACCEPT
sudo iptables -t nat -A PREROUTING -i <INTERFACE_WIFI> -p tcp --dport <PORT_HTTP> -j DNAT --to-destination <IP_LAB>:<PORT_HTTP_LOCAL>
sudo iptables -t nat -A POSTROUTING -o <INTERFACE_WIFI> -j MASQUERADE

echo "[+] Environnement de laboratoire actif"
watch -n 1 cat <FICHIER_LOG>
```

---

## 🔐 Éléments anonymisés

Les éléments suivants ont été retirés ou remplacés :

- nom exact de l’interface réseau
- adresse IP exacte
- plage DHCP exacte
- chemin du fichier de configuration
- éventuels domaines de test spécifiques
- nom du fichier journal
- détails d’implémentation trop directement réutilisables

---

## 🧯 Retour à un état réseau normal

Après exécution d’un tel script, il est fréquent de perdre l’accès réseau normal sur la machine hôte.

### Symptômes possibles

- plus d’accès à Internet
- résolution DNS cassée
- interface Wi-Fi dans un état incohérent
- NetworkManager inactif
- règles `iptables` toujours présentes

### Vérifications utiles

```bash
ip a
ip route
systemctl status NetworkManager
systemctl status systemd-resolved
sudo iptables -L
sudo iptables -t nat -L
```

### Remise en état classique

```bash
sudo iptables -F
sudo iptables -t nat -F
sudo sysctl -w net.ipv4.ip_forward=0
sudo systemctl restart systemd-resolved
sudo systemctl restart NetworkManager
```

Puis, si nécessaire, renouveler la configuration réseau :

```bash
sudo dhclient
```

Si l’interface conserve une adresse statique du lab, il peut aussi être nécessaire de la retirer avant de relancer proprement le réseau.

---

## ⚠️ Limites et points d’attention

- le script modifie fortement l’état réseau local
- une mauvaise remise à zéro peut laisser la machine sans Internet
- les services réseau système peuvent entrer en conflit
- certaines cartes Wi-Fi gèrent mal les changements répétés d’état
- l’environnement peut fonctionner partiellement même si une brique critique est mal initialisée

---

## 📚 Intérêt pédagogique

Ce type de script permet surtout d’étudier :

- l’interaction entre services réseau locaux
- les effets de `iptables` sur le trafic
- le rôle du DHCP et du DNS dans un environnement contrôlé
- les raisons pour lesquelles un poste perd sa connectivité après un test
- l’importance d’une procédure de restauration propre

---

## 👨‍💻 Notes

Ce README a été rédigé pour une **publication GitHub propre**, avec :

- suppression des données sensibles
- explication détaillée du rôle de chaque bloc
- conservation d’un niveau de détail compatible avec une documentation de lab
- retrait des éléments trop directement réutilisables
