# Rapport de TP : Configuration et utilisation de Remote Desktop Protocol (RDP)

**DGI-ESP / UCAD, année universitaire 2026-2027**  
**Licence 3 GLSI, Services Réseaux Avancés**  
**Enseignant : Dr. GUEYE**  
**Réalisé par : Fatoumata Mandioula Diallo**  
**Date : 3 décembre 2026**

## Sommaire

- [1. Introduction](#1-introduction)
- [2. Environnement de travail](#2-environnement-de-travail)
- [3. Partie 1 : Activer le Bureau à distance sur le serveur Windows](#3-partie-1--activer-le-bureau-à-distance-sur-le-serveur-windows)
- [4. Partie 2 : Connexion depuis un client Windows](#4-partie-2--connexion-depuis-un-client-windows)
- [5. Partie 3 : Connexion depuis un client Linux](#5-partie-3--connexion-depuis-un-client-linux)
- [6. Partie 4 : Activation du RDP sous VirtualBox](#6-partie-4--activation-du-rdp-sous-virtualbox)
- [7. Difficultés rencontrées](#7-difficultés-rencontrées)
- [8. Remarques de sécurité](#8-remarques-de-sécurité)
- [9. Conclusion](#9-conclusion)
- [Annexe : Récapitulatif des commandes](#annexe--récapitulatif-des-commandes)

## 1. Introduction

RDP (Remote Desktop Protocol) est le protocole de Microsoft qui permet d'afficher et de contrôler à distance le bureau complet d'un ordinateur Windows, comme si l'on était devant la machine. Il utilise par défaut le port TCP 3389. Les échanges sont chiffrés et l'utilisateur doit s'authentifier avec un compte autorisé sur la machine distante.

L'objectif de ce TP est de configurer et d'utiliser RDP pour accéder à un ordinateur Windows à distance de manière sécurisée. Nous avons réalisé les quatre parties demandées : l'activation du Bureau à distance sur un serveur Windows, la connexion depuis un client Windows, la connexion depuis un client Linux (Remmina), puis l'activation d'un accès RDP vers une machine virtuelle VirtualBox.

## 2. Environnement de travail

### 2.1 Machines utilisées

- **Serveur RDP** : un PC Windows 11 Professionnel, connecté au réseau Wi-Fi `Sisters`, d'adresse IP **192.168.1.6**.
- **Client Windows** : mon ordinateur Windows 11 Famille, d'adresse IP **192.168.1.10**, utilisé uniquement comme client.
- **Client Linux** : une machine virtuelle Ubuntu 25.10 sous VirtualBox, en accès par pont, d'adresse IP **192.168.1.11**.

Les trois machines sont sur le même réseau local (192.168.1.0/24).

### 2.2 Limite de Windows 11 Famille

Le sujet demande une machine Windows Pro, Enterprise ou Education pour jouer le rôle de serveur, car l'édition Famille ne peut pas être serveur RDP. C'est le cas de mon ordinateur : la page Paramètres > Système > Bureau à distance affiche le message « Votre édition Famille de Windows 11 ne prend pas en charge le Bureau à distance ».

![Figure 1 : Message de Windows 11 Famille : le Bureau à distance n'est pas pris en charge](images/Non_bureau_dist.png)

*Figure 1 : Message de Windows 11 Famille : le Bureau à distance n'est pas pris en charge*

![Figure 2 : Informations système de mon ordinateur : édition Windows 11 Famille](images/famille.png)

*Figure 2 : Informations système de mon ordinateur : édition Windows 11 Famille*

La mise à niveau vers Windows Pro étant payante, la partie 1 (serveur) a été réalisée sur un PC Windows 11 Professionnel. Mon ordinateur a servi de client Windows (partie 2) et d'hôte de la machine virtuelle (parties 3 et 4).

## 3. Partie 1 : Activer le Bureau à distance sur le serveur Windows

### 3.1 Vérification de la version de Windows

Dans Paramètres > Système > Informations système, nous avons vérifié l'édition du PC serveur : **Windows 11 Professionnel**, ce qui convient pour un serveur RDP.

![Figure 3 : Informations système du PC serveur : édition Windows 11 Professionnel](images/1.jpeg)

*Figure 3 : Informations système du PC serveur : édition Windows 11 Professionnel*

### 3.2 Préparation du PC serveur

Pour que le PC reste joignable pendant le TP, nous avons désactivé sa mise en veille, puis affiché le profil de la connexion réseau. Le réseau `Sisters` (interface `Wi-Fi`) était en catégorie **Public**, un profil qui bloque la plupart des connexions entrantes.

```powershell
powercfg /change standby-timeout-ac 0
powercfg /change standby-timeout-dc 0
Get-NetConnectionProfile
```

![Figure 4 : Désactivation de la mise en veille et profil du réseau Sisters (catégorie Public)](images/1_1.jpeg)

*Figure 4 : Désactivation de la mise en veille et profil du réseau Sisters (catégorie Public)*

Nous l'avons donc passé en catégorie **Privée** :

```powershell
Set-NetConnectionProfile -Name "Sisters" -NetworkCategory Private
```

La commande a aussi fonctionné avec le nom de l'interface (`-InterfaceAlias "Wi-Fi"`) :

![Figure 5 : Passage du profil réseau en catégorie Privée avec -InterfaceAlias "Wi-Fi"](images/1_2.jpeg)

*Figure 5 : Passage du profil réseau en catégorie Privée avec -InterfaceAlias "Wi-Fi"*


### 3.3 Activation du Bureau à distance

Dans Paramètres > Système > Bureau à distance, nous avons activé l'option **Bureau à distance** et confirmé. Cette page affiche aussi le nom du PC, utilisable à la place de l'adresse IP pour se connecter.

![Figure 6 : Paramètres > Système > Bureau à distance avant activation (interrupteur sur Désactivé)](images/1_4.jpeg)

*Figure 6 : Paramètres > Système > Bureau à distance avant activation (interrupteur sur Désactivé)*

![Figure 7 : Bureau à distance activé, avec le nom du PC (Admin) affiché](images/1_5.jpeg)

*Figure 7 : Bureau à distance activé, avec le nom du PC (Admin) affiché*

### 3.4 Relevé de l'adresse IP

L'adresse IP du serveur (**192.168.1.6**) et son nom ont été relevés avec :

```powershell
ipconfig
hostname
```

![Figure 8 : Adresse IPv4 du serveur (192.168.1.6) et nom de la machine (Admin)](images/1_6.jpeg)

*Figure 8 : Adresse IPv4 du serveur (192.168.1.6) et nom de la machine (Admin)*

### 3.5 Accès des utilisateurs

Par défaut, seuls les administrateurs peuvent se connecter en RDP, et un compte sans mot de passe est refusé. Nous avons donc utilisé un compte local de test, `tpuser`, protégé par un mot de passe, ajouté au groupe « Utilisateurs du Bureau à distance » (équivalent de **Sélectionner les utilisateurs pouvant utiliser le Bureau à distance** dans les paramètres).

```powershell
net user tpuser <mot_de_passe> /add
net localgroup "Remote Desktop Users" tpuser /add
```

![Figure 9 : Création du compte tpuser et ajout au groupe Remote Desktop Users](images/1_7.jpeg)

*Figure 9 : Création du compte tpuser et ajout au groupe Remote Desktop Users*

![Figure 10 : Fenêtre « Utilisateurs du Bureau à distance » avec le compte tpuser](images/1_8.jpeg)

*Figure 10 : Fenêtre « Utilisateurs du Bureau à distance » avec le compte tpuser*

### 3.6 Pare-feu Windows

Dans le Pare-feu Windows Defender, les règles **Bureau à distance** (TCP-In et UDP-In) doivent être activées. Elles peuvent être vérifiées et activées en ligne de commande :

```powershell
Get-NetFirewallRule -DisplayGroup "Bureau à distance" | Select-Object DisplayName, Enabled, Direction
Enable-NetFirewallRule -DisplayGroup "Bureau à distance"
```

![Figure 11 : Pare-feu Windows Defender : Bureau à distance autorisé (profils Privé et Public)](images/1_9.jpeg)

*Figure 11 : Pare-feu Windows Defender : Bureau à distance autorisé (profils Privé et Public)*

![Figure 12 : Règles Bureau à distance activées (TCP-In, TCP entrant, UDP entrant)](images/1_10.jpeg)

*Figure 12 : Règles Bureau à distance activées (TCP-In, TCP entrant, UDP entrant)*

## 4. Partie 2 : Connexion depuis un client Windows

### 4.1 Test de la connexion réseau

Depuis mon ordinateur (192.168.1.10), nous avons testé que le port 3389 du serveur répond. Le résultat `TcpTestSucceeded : True` confirme que le serveur est joignable et que le pare-feu laisse passer RDP.

```powershell
Test-NetConnection -ComputerName 192.168.1.6 -Port 3389
```

![Figure 13 : Test du port 3389 du serveur 192.168.1.6 depuis le client Windows (TcpTestSucceeded : True)](images/2_1.png)

*Figure 13 : Test du port 3389 du serveur 192.168.1.6 depuis le client Windows (TcpTestSucceeded : True)*

### 4.2 Connexion avec l'outil Bureau à distance

Nous avons lancé l'outil **Connexion Bureau à distance** avec la commande `mstsc`, puis saisi l'adresse IP du serveur dans le champ **Ordinateur**. Les identifiants du compte autorisé sont demandés à la connexion. L'option **Afficher les options** permet de régler l'affichage (résolution, profondeur de couleur), les ressources locales (son, presse-papiers, lecteurs) et la qualité de la connexion.

```powershell
mstsc
```

![Figure 14 : Connexion Bureau à distance avec l'adresse du serveur 192.168.1.6](images/2_2.png)

*Figure 14 : Connexion Bureau à distance avec l'adresse du serveur 192.168.1.6*

<!-- Capture à ajouter si disponible : bureau du serveur affiché dans la session mstsc -->

## 5. Partie 3 : Connexion depuis un client Linux

### 5.1 Installation de Remmina

Dans la machine virtuelle Ubuntu, nous avons installé le client Remmina et son plugin RDP.

```bash
sudo apt update
sudo apt install remmina remmina-plugin-rdp -y
```

![Figure 15 : Installation de Remmina et du plugin RDP sur la machine virtuelle](images/2_3.png)

*Figure 15 : Installation de Remmina et du plugin RDP sur la machine virtuelle*

### 5.2 Réseau de la machine virtuelle

La machine virtuelle est en accès par pont : elle doit avoir une adresse du même réseau que le serveur (192.168.1.x). Or sa carte `enp0s3` avait gardé une adresse fixe d'un ancien réseau (192.168.50.254), et la route par défaut passait par la carte NAT (`enp0s8`, 10.0.3.x). Nous avons remis la carte en pont en configuration automatique (DHCP) :

```bash
nmcli device status
CON=$(nmcli -g GENERAL.CONNECTION device show enp0s3)
sudo nmcli connection modify "$CON" ipv4.method auto ipv4.addresses "" ipv4.gateway ""
sudo nmcli connection down "$CON"; sudo nmcli connection up "$CON"
ip a show enp0s3
ip route
```

![Figure 16 : Remise de la carte en pont en DHCP : la VM obtient l'adresse 192.168.1.11](images/2_4.png)

*Figure 16 : Remise de la carte en pont en DHCP : la VM obtient l'adresse 192.168.1.11*

La carte `enp0s3` possède maintenant l'adresse **192.168.1.11/24**, passerelle 192.168.1.1, sur le même réseau que le serveur.

### 5.3 Test de connectivité vers le serveur

Le premier `ping` vers le serveur n'a reçu aucune réponse (100 % de perte), alors que le test du port 3389 avec `nc` réussit et que le serveur apparaît `REACHABLE` dans la table des voisins. Le pare-feu Windows bloque en effet par défaut les requêtes de ping (ICMP) : la machine est bien joignable, seul le ping est filtré.

```bash
ping -c 4 192.168.1.6
nc -zv 192.168.1.6 3389
ip neigh show 192.168.1.6
```

![Figure 17 : Ping sans réponse, mais port 3389 ouvert (nc : succeeded) et serveur REACHABLE](images/2_5.png)

*Figure 17 : Ping sans réponse, mais port 3389 ouvert (nc : succeeded) et serveur REACHABLE*

Après avoir autorisé les requêtes de ping sur le pare-feu du serveur, le ping aboutit : 4 paquets reçus, 0 % de perte (TTL 128, valeur typique d'une machine Windows).

![Figure 18 : Ping vers le serveur après autorisation de l'ICMP sur le pare-feu (0 % de perte)](images/3_0.png)

*Figure 18 : Ping vers le serveur après autorisation de l'ICMP sur le pare-feu (0 % de perte)*

### 5.4 Connexion avec Remmina

Nous avons lancé Remmina depuis le terminal. Les messages affichés (avertissement sur `libayatana-appindicator`) sont sans conséquence.

```bash
remmina
```

![Figure 19 : Lancement de Remmina depuis le terminal de la machine virtuelle](images/3_0_1.png)

*Figure 19 : Lancement de Remmina depuis le terminal de la machine virtuelle*

Dans la fenêtre de connexion, nous avons choisi le protocole **RDP - Remote Desktop Protocol**, saisi l'adresse du serveur (`192.168.1.6`), le nom d'utilisateur `tpuser` et son mot de passe, puis cliqué sur **Enregistrer et se connecter**.

![Figure 20 : Profil de connexion Remmina : protocole RDP, serveur 192.168.1.6, utilisateur tpuser](images/3_1.png)

*Figure 20 : Profil de connexion Remmina : protocole RDP, serveur 192.168.1.6, utilisateur tpuser*

La connexion s'établit et le bureau Windows du serveur s'affiche dans Remmina : nous contrôlons le PC Windows depuis la machine Linux.

![Figure 21 : Bureau Windows du serveur 192.168.1.6 affiché dans Remmina](images/3_2.png)

*Figure 21 : Bureau Windows du serveur 192.168.1.6 affiché dans Remmina*

## 6. Partie 4 : Activation du RDP sous VirtualBox

### 6.1 Activation du serveur de bureau à distance de la VM

VirtualBox peut exposer une machine virtuelle en RDP (fonction VRDE). Dans **Configuration de la VM > Affichage > Bureau à distance**, nous avons coché **Activer le serveur** avec le port **3389**. La méthode d'authentification est réglée sur **Aucune** (Null) et le délai d'authentification sur 5000 ms. Cette fonction nécessite l'Extension Pack de VirtualBox.

![Figure 22 : Configuration de VirtualBox : serveur de bureau à distance activé sur le port 3389](images/4_1.png)

*Figure 22 : Configuration de VirtualBox : serveur de bureau à distance activé sur le port 3389*

### 6.2 Adresse IP de la machine physique

Pour se connecter à la VM, il suffit de connaître l'adresse IP de la machine physique. La bonne carte est la carte Wi-Fi : **192.168.1.10**.

```powershell
ipconfig
```

![Figure 23 : Adresse IP de la machine physique sur la carte Wi-Fi (192.168.1.10)](images/4_2.png)

*Figure 23 : Adresse IP de la machine physique sur la carte Wi-Fi (192.168.1.10)*

### 6.3 Vérification de l'écoute du port 3389

Une fois la VM démarrée, le port 3389 de la machine physique est en écoute sur toutes les interfaces (`0.0.0.0` et `[::]`). Mon ordinateur étant sous Windows Famille, il n'a pas de serveur RDP Windows : ce port est celui du serveur de bureau à distance de VirtualBox.

```powershell
netstat -ano | findstr 3389
```

![Figure 24 : Port 3389 en écoute (LISTENING) sur la machine physique](images/4_3.png)

*Figure 24 : Port 3389 en écoute (LISTENING) sur la machine physique*

### 6.4 Test avec un client RDP

Depuis un autre poste du réseau, l'outil `mstsc` se connecte à l'adresse **192.168.1.10** (celle de la machine physique) et affiche l'écran de la machine virtuelle. Le serveur RDP de VirtualBox n'est pas celui de Windows : la VM est donc accessible même depuis une édition Famille. Pour autoriser cette connexion, une règle de pare-feu doit laisser entrer le port TCP 3389 :

```powershell
New-NetFirewallRule -DisplayName "VirtualBox VRDE 3389" -Direction Inbound -Protocol TCP -LocalPort 3389 -Action Allow -Profile Any
Test-NetConnection -ComputerName 192.168.1.10 -Port 3389
mstsc
```

<!-- Captures à ajouter si disponibles : mstsc vers 192.168.1.10, avertissement de certificat, bureau de la VM affiché -->

## 7. Difficultés rencontrées

- **Windows 11 Famille ne peut pas être serveur RDP** : le message de la figure 1 l'indique. La partie 1 a été faite sur un PC Windows 11 Professionnel, mon ordinateur servant de client.
- **Erreur avec `Set-NetConnectionProfile`** : la commande avec `-InterfaceAlias "Sisters"` a échoué, car `Sisters` est le nom du réseau (SSID) et non celui de l'interface. Il faut utiliser `-Name "Sisters"` (ou `-InterfaceAlias "Wi-Fi"`).

  ![Figure 25 : Erreur de Set-NetConnectionProfile avec -InterfaceAlias "Sisters"](images/1_3.jpeg)

  *Figure 25 : Erreur de Set-NetConnectionProfile avec -InterfaceAlias "Sisters"*

- **Machine virtuelle dans un autre réseau** : la carte en pont avait une adresse fixe de l'ancien réseau (192.168.50.254) et la route par défaut passait par la carte NAT. Elle a été remise en DHCP (figure 16).
- **Ping sans réponse** : le pare-feu Windows bloque l'ICMP par défaut. La connectivité a été validée avec `nc -zv` sur le port 3389, puis le ping a fonctionné après avoir autorisé l'ICMP (figures 17 et 18).
- **Captures d'écran prises dans la session distante** : en session RDP en plein écran, les raccourcis de capture s'appliquent au PC distant. Il faut passer la session en fenêtre ou copier les fichiers par le partage du lecteur local.

## 8. Remarques de sécurité

- Le port 3389 ne doit jamais être exposé directement sur Internet : les serveurs RDP sont une cible très fréquente d'attaques par force brute. Il vaut mieux passer par un VPN ou un tunnel SSH.
- Les comptes autorisés doivent avoir un mot de passe robuste. Le compte de test `tpuser` doit être supprimé à la fin du TP (`net user tpuser /delete`), comme la règle de pare-feu éventuellement ajoutée pour VirtualBox (`Remove-NetFirewallRule -DisplayName "VirtualBox VRDE 3389"`).
- Dans VirtualBox, l'authentification **Aucune** laisse n'importe quel poste du réseau afficher l'écran de la VM : ce réglage convient pour un test en réseau local, mais pas pour un usage réel. Il faut alors utiliser l'authentification `External` ou `Guest`.
- Le sujet laisse les règles de pare-feu Bureau à distance ouvertes pour les profils Privé et Public. Sur un réseau public, il est préférable de limiter l'accès au profil Privé.

## 9. Conclusion

Ce TP nous a permis de mettre en pratique RDP sous ses différentes formes. Nous avons préparé un serveur Windows 11 Professionnel (Bureau à distance, compte autorisé, pare-feu), nous y sommes connectés depuis un client Windows avec `mstsc` puis depuis un client Linux avec Remmina, et nous avons exposé une machine virtuelle VirtualBox en RDP. Nous avons aussi rencontré et résolu des problèmes concrets : édition Famille de Windows incompatible avec le rôle de serveur, réseau de la machine virtuelle et blocage du ping par le pare-feu.

## Annexe : Récapitulatif des commandes

```powershell
# Serveur Windows Pro : préparation et activation
powercfg /change standby-timeout-ac 0
powercfg /change standby-timeout-dc 0
Get-NetConnectionProfile
Set-NetConnectionProfile -Name "Sisters" -NetworkCategory Private
ipconfig
hostname
net user tpuser <mot_de_passe> /add
net localgroup "Remote Desktop Users" tpuser /add
Enable-NetFirewallRule -DisplayGroup "Bureau à distance"

# Client Windows
Test-NetConnection -ComputerName 192.168.1.6 -Port 3389
mstsc

# VirtualBox (machine physique)
ipconfig
netstat -ano | findstr 3389
New-NetFirewallRule -DisplayName "VirtualBox VRDE 3389" -Direction Inbound -Protocol TCP -LocalPort 3389 -Action Allow -Profile Any
```

```bash
# Client Linux (machine virtuelle Ubuntu)
sudo apt update
sudo apt install remmina remmina-plugin-rdp -y
ip a show enp0s3
ip route
ping -c 4 192.168.1.6
nc -zv 192.168.1.6 3389
remmina
```
