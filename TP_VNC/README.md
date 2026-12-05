# Rapport de TP : Configuration et utilisation de VNC et noVNC

**DGI-ESP / UCAD, année universitaire 2026-2027**  
**Licence 3 GLSI, Services Réseaux Avancés**  
**Enseignant : Dr. GUEYE**  
**Réalisé par : Fatoumata Mandioula Diallo**  
**Date : 3 décembre 2026**

## Sommaire

- [1. Introduction](#1-introduction)
- [2. Environnement de travail](#2-environnement-de-travail)
- [3. TP VNC, partie 1 : Installation et configuration du serveur VNC](#3-tp-vnc-partie-1--installation-et-configuration-du-serveur-vnc)
- [4. TP VNC, partie 2 : Connexion depuis une machine cliente](#4-tp-vnc-partie-2--connexion-depuis-une-machine-cliente)
- [5. TP VNC, partie 3 : Sécurisation de la connexion avec un tunnel SSH](#5-tp-vnc-partie-3--sécurisation-de-la-connexion-avec-un-tunnel-ssh)
- [6. TP noVNC](#6-tp-novnc)
- [7. Difficultés rencontrées](#7-difficultés-rencontrées)
- [8. Remarques de sécurité](#8-remarques-de-sécurité)
- [9. Conclusion](#9-conclusion)
- [Annexe : Récapitulatif des commandes](#annexe--récapitulatif-des-commandes)

## 1. Introduction

VNC (Virtual Network Computing) permet de voir et de contrôler à distance le bureau graphique d'une machine, grâce au protocole RFB. Le serveur VNC d'affichage numéro N écoute sur le port TCP 5900 + N. Par défaut, VNC ne chiffre pas les échanges (hormis le mot de passe) : pour les protéger, on fait passer la connexion dans un tunnel SSH.

noVNC est un client VNC écrit en HTML5 et JavaScript, qui s'exécute dans un navigateur web. Comme un navigateur ne sait pas parler le protocole VNC, un composant intermédiaire, **Websockify**, convertit les connexions WebSocket du navigateur en connexions TCP vers le serveur VNC.

L'objectif de ce TP est de configurer un serveur VNC sur une machine Linux pour permettre une prise de contrôle distante sécurisée, puis d'y accéder depuis un navigateur avec noVNC. Nous avons réalisé trois étapes pour VNC (installation et configuration du serveur, connexion d'un client, tunnel SSH), puis la mise en place de noVNC avec son démarrage automatique.

## 2. Environnement de travail

- **Serveur VNC** : une machine virtuelle Ubuntu 25.10 sous VirtualBox, en accès par pont (nom d'hôte `fatoumata-mandioula-VirtualBox`, utilisateur `fatoumata-mandioula`, adresse IP **192.168.1.11**). Serveur TigerVNC et bureau XFCE.
- **Client** : mon ordinateur physique sous Windows 11 (adresse IP **192.168.1.10**), avec RealVNC Viewer, le client OpenSSH de PowerShell et un navigateur web.

**Numéro de display utilisé.** Le sujet utilise le display `:1` (port 5901). Dans notre cas, ce display était déjà occupé par la session graphique de la machine virtuelle (voir la section 3.3). Nous avons donc utilisé le display **`:2`, c'est-à-dire le port 5902**, dans tout le rapport.

## 3. TP VNC, partie 1 : Installation et configuration du serveur VNC

### 3.1 Mise à jour de la machine

```bash
sudo apt update && sudo apt upgrade -y
```

![Figure 1 : Mise à jour de la machine (un paquet mis à jour : tailscale)](images/1_1.png)

*Figure 1 : Mise à jour de la machine (un paquet mis à jour : tailscale)*

### 3.2 Installation de TigerVNC et de XFCE

Les paquets `tigervnc-standalone-server`, `xfce4` et `xfce4-goodies` étaient déjà installés dans leur version la plus récente : apt l'indique simplement. Nous avons ensuite tenté d'initialiser le serveur avec `vncserver :1`, comme dans le sujet.

```bash
sudo apt install tigervnc-standalone-server -y
sudo apt install xfce4 xfce4-goodies -y
vncserver :1
vncserver -list
ls /tmp/.X11-unix
```

![Figure 2 : Paquets déjà installés ; vncserver :1 répond « A X11 server is already running for display :1 »](images/1_2.png)

*Figure 2 : Paquets déjà installés ; vncserver :1 répond « A X11 server is already running for display :1 »*

### 3.3 Le display :1 est déjà occupé

Le message « A X11 server is already running for display :1 » signifie qu'un serveur X utilise déjà ce display, alors que `vncserver -list` ne montre aucune session TigerVNC. Nous avons cherché à quoi il correspond :

```bash
ps aux | grep -E "Xvnc|Xtigervnc|Xorg" | grep -v grep
ps aux | grep -i xwayland | grep -v grep
echo $XDG_SESSION_TYPE
ls -l /tmp/.X1-lock /tmp/.X11-unix/X1
```

![Figure 3 : Diagnostic : session Wayland (Xwayland sur :0) et fichiers /tmp/.X1-lock et X1 créés au démarrage de la session](images/1_3.png)

*Figure 3 : Diagnostic : session Wayland (Xwayland sur :0) et fichiers /tmp/.X1-lock et X1 créés au démarrage de la session*

Le bureau d'Ubuntu tourne sous **Wayland** (`XDG_SESSION_TYPE=wayland`). Les fichiers `/tmp/.X1-lock` et `/tmp/.X11-unix/X1` ont été créés à 02:26, l'heure du démarrage de la session graphique (le processus Xwayland a démarré à la même heure). Ils n'étaient pas des restes à supprimer : supprimer un display utilisé par la session aurait pu la fermer. Nous avons donc choisi le display **`:2`**.

### 3.4 Initialisation du serveur VNC sur le display :2

```bash
vncserver :2
```

Le mot de passe VNC est défini au premier lancement. Le serveur démarre sur le port 5902, mais la session s'arrête aussitôt avec l'erreur **`Can't exec '/home/fatoumata-mandioula/.config/tigervnc/xstartup': Permission denied`**. Sur cette version de TigerVNC, la configuration se trouve dans `~/.config/tigervnc/` et non dans `~/.vnc/` comme dans le sujet, et le fichier `xstartup` n'était pas exécutable. La commande `vncserver -kill :2` répond « No matching VNC server running » : la session s'était déjà arrêtée.

![Figure 4 : vncserver :2 : serveur lancé sur le port 5902, mais erreur « Permission denied » sur xstartup](images/1_4.png)

*Figure 4 : vncserver :2 : serveur lancé sur le port 5902, mais erreur « Permission denied » sur xstartup*

### 3.5 Personnalisation du fichier xstartup

Nous avons écrit le fichier `~/.config/tigervnc/xstartup` d'après le sujet, puis nous l'avons rendu exécutable.

```bash
cat > ~/.config/tigervnc/xstartup << 'EOF'
#!/bin/bash
xrdb $HOME/.Xresources
startxfce4 &
EOF
chmod +x ~/.config/tigervnc/xstartup
ls -l ~/.config/tigervnc/xstartup
```

![Figure 5 : Création de xstartup (version du sujet) et ajout du droit d'exécution](images/1_5.png)

*Figure 5 : Création de xstartup (version du sujet) et ajout du droit d'exécution*

### 3.6 La session s'arrête trop tôt

Avec `startxfce4 &` (lancement en arrière-plan), le script `xstartup` se termine immédiatement et TigerVNC considère la session comme terminée. Nous avons donc lancé XFCE avec `exec` (sans `&`) et créé le fichier `~/.Xresources`, dont l'absence provoquait l'avertissement de `xrdb`. Le serveur redémarre, mais la session s'arrête de nouveau : « cleanly exited too early (< 3 seconds) ».

![Figure 6 : Session arrêtée trop tôt : XFCE croit être dans une session Wayland (wlr_foreign_toplevel_manager_v1, Caller does not belong to any known session)](images/1_6.png)

*Figure 6 : Session arrêtée trop tôt : XFCE croit être dans une session Wayland (wlr_foreign_toplevel_manager_v1, Caller does not belong to any known session)*

Le journal donne la cause : lancé depuis le terminal du bureau Wayland, XFCE hérite des variables de cette session (`WAYLAND_DISPLAY`, bus de session D-Bus) et cherche à s'y enregistrer, ce qui échoue (messages `Your compositor does not support the wlr_foreign_toplevel_manager_v1 protocol` et `Caller does not belong to any known session`).

### 3.7 Correction : isoler la session VNC de la session Wayland

Le fichier `xstartup` est réécrit pour vider les variables de la session Wayland, forcer X11 et démarrer XFCE avec son propre bus de session D-Bus (`dbus-launch`).

```bash
sudo apt install dbus-x11 -y
cat > ~/.config/tigervnc/xstartup << 'EOF'
#!/bin/bash
unset WAYLAND_DISPLAY
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
export XDG_SESSION_TYPE=x11
export XDG_CURRENT_DESKTOP=XFCE
export XDG_SESSION_DESKTOP=xfce
xrdb $HOME/.Xresources
exec dbus-launch --exit-with-session startxfce4
EOF
chmod +x ~/.config/tigervnc/xstartup
```

![Figure 7 : Nouvelle version de xstartup : variables de la session Wayland vidées et XFCE lancé avec dbus-launch](images/1_7.png)

*Figure 7 : Nouvelle version de xstartup : variables de la session Wayland vidées et XFCE lancé avec dbus-launch*

Les essais précédents avaient lancé des composants XFCE sur le bureau graphique de la machine virtuelle (fenêtres d'erreur du démon de notification). Ils ont été arrêtés avec `pkill` avant de relancer le serveur.

```bash
vncserver -kill :2
pkill -u "$USER" -f xfce4
pkill -u "$USER" -f 'xfwm4|xfdesktop|xfsettingsd|Thunar|xfconfd'
sleep 2
ps -eo pid,cmd | grep -E 'xfce|xfwm|xfdesktop' | grep -v grep
```

![Figure 8 : Arrêt des processus XFCE restés sur le bureau de la machine virtuelle](images/1_8.png)

*Figure 8 : Arrêt des processus XFCE restés sur le bureau de la machine virtuelle*

Nous avons enfin ajouté `export GDK_BACKEND=x11` pour forcer les applications graphiques à utiliser X11, ce qui donne le fichier `xstartup` définitif :

```bash
#!/bin/bash
unset WAYLAND_DISPLAY
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
export GDK_BACKEND=x11
export XDG_SESSION_TYPE=x11
export XDG_CURRENT_DESKTOP=XFCE
export XDG_SESSION_DESKTOP=xfce
xrdb $HOME/.Xresources
exec dbus-launch --exit-with-session startxfce4
```

![Figure 9 : Fichier xstartup définitif (avec GDK_BACKEND=x11)](images/1_9.png)

*Figure 9 : Fichier xstartup définitif (avec GDK_BACKEND=x11)*

Cette fois, la session reste active : le processus `xfce4-session` tourne et le port 5902 est en écoute. Par défaut, TigerVNC n'écoute que sur `127.0.0.1` (localhost).

```bash
vncserver -kill :2
vncserver :2
sleep 5
ss -tlnp | grep 5902
ps -eo pid,cmd | grep xfce4-session | grep -v grep
```

![Figure 10 : Session :2 stable : xfce4-session actif et port 5902 en écoute sur 127.0.0.1](images/1_10.png)

*Figure 10 : Session :2 stable : xfce4-session actif et port 5902 en écoute sur 127.0.0.1*

### 3.8 Relance du serveur pour la connexion directe

Pour la connexion directe depuis le client (partie 2), le serveur doit accepter les connexions venant du réseau. Nous l'avons relancé avec l'option `-localhost no`. Le port 5902 écoute alors sur `0.0.0.0`, et le pare-feu `ufw` est inactif : aucun port n'est à ouvrir.

```bash
ip a show enp0s3
vncserver -kill :2
vncserver :2 -localhost no
vncserver -list
ss -tlnp | grep 5902
sudo ufw status
```

![Figure 11 : Serveur VNC relancé avec -localhost no : session :2 listée, port 5902 sur 0.0.0.0, pare-feu inactif](images/2_1.png)

*Figure 11 : Serveur VNC relancé avec -localhost no : session :2 listée, port 5902 sur 0.0.0.0, pare-feu inactif*

## 4. TP VNC, partie 2 : Connexion depuis une machine cliente

### 4.1 Installation du client RealVNC Viewer

Sur mon ordinateur Windows, l'installation avec `winget install RealVNC.VNCViewer` a échoué (erreur 404 : le lien de téléchargement de la source `winget` est cassé). La recherche montre une seconde entrée, issue du Microsoft Store, qui s'installe correctement.

```powershell
winget search "vnc viewer"
winget install --id XP99DVCPGKTXNJ --source msstore
```

![Figure 12 : Recherche winget : deux entrées pour RealVNC Viewer (msstore et winget)](images/2_3.png)

*Figure 12 : Recherche winget : deux entrées pour RealVNC Viewer (msstore et winget)*

![Figure 13 : Installation de RealVNC Viewer (version 8.6.2.18) depuis le Microsoft Store](images/2_4.png)

*Figure 13 : Installation de RealVNC Viewer (version 8.6.2.18) depuis le Microsoft Store*

La version installée (RealVNC Connect Viewer) a une interface différente de celle du sujet. Il n'est pas nécessaire de créer un compte ni d'utiliser les fonctions cloud : la connexion se fait avec **Établir une connexion directe**, ou en saisissant l'adresse dans la barre de recherche du haut.

![Figure 14 : Page d'accueil de RealVNC Connect Viewer avec l'option « Établir une connexion directe »](images/2_5.png)

*Figure 14 : Page d'accueil de RealVNC Connect Viewer avec l'option « Établir une connexion directe »*

### 4.2 Connexion au serveur VNC

Nous avons d'abord testé que le port 5902 du serveur répond :

```powershell
Test-NetConnection -ComputerName 192.168.1.11 -Port 5902
```

![Figure 15 : Test du port 5902 du serveur 192.168.1.11 depuis le client (TcpTestSucceeded : True)](images/2_2.png)

*Figure 15 : Test du port 5902 du serveur 192.168.1.11 depuis le client (TcpTestSucceeded : True)*

Dans RealVNC Viewer, nous avons saisi l'adresse `192.168.1.11:2` (adresse du serveur suivie du numéro de display). Le client avertit que la connexion ne sera pas chiffrée, ce qui est normal pour une connexion VNC directe : c'est le point que corrige le tunnel SSH de la partie 3. Nous avons cliqué sur **Continuer**.

![Figure 16 : Avertissement de RealVNC Viewer : la connexion à 192.168.1.11:5902 ne sera pas chiffrée](images/2_6.png)

*Figure 16 : Avertissement de RealVNC Viewer : la connexion à 192.168.1.11:5902 ne sera pas chiffrée*

Le client demande ensuite le **mot de passe VNC**, celui défini avec `vncserver` / `vncpasswd` (et non le compte RealVNC ni le mot de passe de la session Ubuntu).

![Figure 17 : Saisie du mot de passe VNC](images/2_7.png)

*Figure 17 : Saisie du mot de passe VNC*

### 4.3 Test de la connexion

Le bureau XFCE du serveur s'affiche dans RealVNC Viewer. Dans un terminal ouvert sur le bureau distant, la commande `ip a` affiche les interfaces de la machine virtuelle, ce qui confirme que nous contrôlons bien le serveur.

![Figure 18 : Bureau XFCE du serveur affiché dans RealVNC Viewer](images/2_8.png)

*Figure 18 : Bureau XFCE du serveur affiché dans RealVNC Viewer*

![Figure 19 : Terminal ouvert sur le bureau distant avec le résultat de la commande ip a](images/2_9.png)

*Figure 19 : Terminal ouvert sur le bureau distant avec le résultat de la commande ip a*

## 5. TP VNC, partie 3 : Sécurisation de la connexion avec un tunnel SSH

### 5.1 Préparation du serveur

Le serveur SSH est activé au démarrage et démarré. Le serveur VNC est relancé **sans** l'option `-localhost no` : il n'écoute plus que sur `127.0.0.1:5902`, et le tunnel SSH devient la seule voie d'accès depuis le réseau.

```bash
sudo systemctl enable --now ssh
sudo systemctl status ssh --no-pager
vncserver -kill :2
vncserver :2
ss -tlnp | grep 5902
```

![Figure 20 : Service ssh actif et serveur VNC relancé en écoute sur 127.0.0.1:5902 uniquement](images/3_1.png)

*Figure 20 : Service ssh actif et serveur VNC relancé en écoute sur 127.0.0.1:5902 uniquement*

### 5.2 Création du tunnel SSH

Sur le client, la commande suivante crée un tunnel : tout ce qui est envoyé sur le port local 5902 est transporté, chiffré, par la connexion SSH jusqu'au port 5902 du serveur. La fenêtre doit rester ouverte tant que le tunnel est utilisé.

```powershell
ssh -L 5902:localhost:5902 fatoumata-mandioula@192.168.1.11
```

![Figure 21 : Création du tunnel SSH depuis le client Windows et ouverture de la session sur le serveur](images/3_2.png)

*Figure 21 : Création du tunnel SSH depuis le client Windows et ouverture de la session sur le serveur*

### 5.3 Connexion VNC à travers le tunnel

Dans RealVNC Viewer, l'adresse utilisée est maintenant `localhost:5902` au lieu de l'adresse du serveur. RealVNC affiche toujours l'avertissement « connexion non chiffrée », car il ne voit que la connexion locale ; le chiffrement est en réalité assuré par le tunnel SSH.

![Figure 22 : RealVNC Viewer connecté à localhost:5902 (avertissement de chiffrement)](images/3_3.png)

*Figure 22 : RealVNC Viewer connecté à localhost:5902 (avertissement de chiffrement)*

![Figure 23 : Bureau du serveur affiché à travers le tunnel SSH](images/3_4.png)

*Figure 23 : Bureau du serveur affiché à travers le tunnel SSH*

### 5.4 Vérification du chiffrement

Les journaux du service SSH sur le serveur confirment que la connexion passe par SSH : une ligne `Accepted password for fatoumata-mandioula from 192.168.1.10` apparaît au moment de l'ouverture du tunnel.

```bash
sudo journalctl -u ssh --no-pager | tail -20
```

![Figure 24 : Journal SSH : « Accepted password for fatoumata-mandioula from 192.168.1.10 »](images/3_5.png)

*Figure 24 : Journal SSH : « Accepted password for fatoumata-mandioula from 192.168.1.10 »*

## 6. TP noVNC

### 6.1 Étape 1 : Installation de noVNC et de Websockify

Le serveur VNC (TigerVNC) étant déjà installé, nous avons installé `git` et `pip`, cloné le dépôt noVNC dans `/opt`, puis installé Websockify.

```bash
sudo apt install git python3-pip -y
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
cd /opt/noVNC
ls
```

![Figure 25 : Installation de git et de python3-pip](images/4_1.png)

*Figure 25 : Installation de git et de python3-pip*

Websockify est installé avec `apt` plutôt qu'avec `pip3` : sur Ubuntu récent, `pip3` refuse d'installer un paquet dans l'environnement géré par le système.

```bash
sudo apt install websockify -y
```

![Figure 26 : Clonage du dépôt noVNC, contenu de /opt/noVNC et installation de Websockify](images/4_2.png)

*Figure 26 : Clonage du dépôt noVNC, contenu de /opt/noVNC et installation de Websockify*

### 6.2 Étape 2 : Session VNC

La session VNC et le fichier `xstartup` sont ceux configurés dans la partie 1 : le serveur tourne sur le display `:2` (port 5902).

### 6.3 Étape 3 : Lancement de noVNC

Le proxy noVNC est lancé en indiquant le serveur VNC à joindre. Il écoute sur le port **6080**, sert les fichiers web de noVNC (`/opt/noVNC`) et relie le port 6080 au port 5902. Le message « No SSL/TLS support (no cert file) » indique que la connexion web n'est pas chiffrée.

```bash
vncserver -list
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5902
```

![Figure 27 : Session VNC active et lancement de novnc_proxy : écoute sur le port 6080, redirection vers localhost:5902](images/4_3.png)

*Figure 27 : Session VNC active et lancement de novnc_proxy : écoute sur le port 6080, redirection vers localhost:5902*

Depuis le navigateur du client, nous avons ouvert l'adresse suivante. Le navigateur signale que la page n'est pas sécurisée (HTTP sans chiffrement), puis la page noVNC propose le bouton **Connecter**.

```text
http://192.168.1.11:6080/vnc.html
```

![Figure 28 : Page noVNC dans le navigateur (http://192.168.1.11:6080/vnc.html)](images/4_4.png)

*Figure 28 : Page noVNC dans le navigateur (http://192.168.1.11:6080/vnc.html)*

Après saisie du mot de passe VNC, le bureau XFCE s'affiche dans le navigateur, sans aucun logiciel client installé. Un terminal ouvert dans cette session affiche le contenu du dossier personnel avec `ls`.

![Figure 29 : Bureau distant affiché dans le navigateur grâce à noVNC](images/4_5.png)

*Figure 29 : Bureau distant affiché dans le navigateur grâce à noVNC*

### 6.4 Étape 5 : Tunnel SSH pour noVNC

Pour sécuriser l'accès web, nous avons créé un tunnel SSH vers le port 6080 du serveur, puis ouvert noVNC à l'adresse `http://localhost:6080/vnc.html`.

```powershell
ssh -L 6080:localhost:6080 fatoumata-mandioula@192.168.1.11
```

![Figure 30 : Création du tunnel SSH vers le port 6080 depuis le client Windows](images/4_6.png)

*Figure 30 : Création du tunnel SSH vers le port 6080 depuis le client Windows*

![Figure 31 : noVNC affiché dans le navigateur à travers le tunnel (http://localhost:6080/vnc.html)](images/4_7.png)

*Figure 31 : noVNC affiché dans le navigateur à travers le tunnel (http://localhost:6080/vnc.html)*

### 6.5 Étape 6 : Démarrage automatique des services

Pour que VNC et noVNC démarrent seuls après un redémarrage, nous avons créé deux services systemd. Le service VNC est un modèle (`vncserver@.service`) : `vncserver@2` lance le display `:2`. Le service noVNC démarre après lui.

```bash
sudo tee /etc/systemd/system/vncserver@.service > /dev/null << 'EOF'
[Unit]
Description=TigerVNC server sur display %i
After=network.target

[Service]
Type=forking
User=fatoumata-mandioula
WorkingDirectory=/home/fatoumata-mandioula
ExecStartPre=-/usr/bin/vncserver -kill :%i
ExecStart=/usr/bin/vncserver :%i
ExecStop=/usr/bin/vncserver -kill :%i

[Install]
WantedBy=multi-user.target
EOF

sudo tee /etc/systemd/system/novnc.service > /dev/null << 'EOF'
[Unit]
Description=noVNC
After=network.target vncserver@2.service

[Service]
Type=simple
ExecStart=/opt/noVNC/utils/novnc_proxy --vnc localhost:5902
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF
```

![Figure 32 : Arrêt de la session manuelle et création des deux fichiers de service](images/4_8.png)

*Figure 32 : Arrêt de la session manuelle et création des deux fichiers de service*

Les services sont ensuite activés et démarrés, puis leur état est vérifié : les deux sont `enabled` et `active (running)`.

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now vncserver@2.service
sudo systemctl enable --now novnc.service
systemctl status vncserver@2.service novnc.service --no-pager
```

![Figure 33 : Activation des services et état du service vncserver@2 (active running)](images/5_1.png)

*Figure 33 : Activation des services et état du service vncserver@2 (active running)*

![Figure 34 : État du service novnc (active running) : proxy sur le port 6080 vers localhost:5902](images/5_2.png)

*Figure 34 : État du service novnc (active running) : proxy sur le port 6080 vers localhost:5902*

Après le redémarrage de la machine, les deux services se relancent automatiquement : les ports 5902 (VNC, sur localhost) et 6080 (noVNC) sont en écoute, et noVNC est de nouveau accessible depuis le navigateur du client.

```bash
sudo reboot
# après le redémarrage
systemctl status vncserver@2.service novnc.service --no-pager
ss -tlnp | grep -E '5902|6080'
```

![Figure 35 : Après redémarrage : ports 5902 et 6080 en écoute et adresse de la machine virtuelle](images/5_3.png)

*Figure 35 : Après redémarrage : ports 5902 et 6080 en écoute et adresse de la machine virtuelle*

![Figure 36 : noVNC accessible après le redémarrage (http://192.168.1.11:6080/vnc.html)](images/5_4.png)

*Figure 36 : noVNC accessible après le redémarrage (http://192.168.1.11:6080/vnc.html)*

### 6.6 Questions de réflexion

**Quelle est l'utilité de Websockify dans l'architecture de noVNC ?**

Un navigateur ne sait communiquer qu'en HTTP et en WebSocket, pas avec le protocole VNC (RFB) sur TCP. Websockify fait le pont : il reçoit les connexions WebSocket du navigateur et les convertit en connexions TCP vers le serveur VNC, et inversement. Il sert aussi les fichiers web de noVNC.

**Quelles sont les différences entre noVNC et les autres clients VNC standards ?**

noVNC est un client HTML5 et JavaScript qui s'exécute dans le navigateur, sans aucune installation côté client, mais qui nécessite Websockify côté serveur. Un client standard (RealVNC Viewer, TigerVNC Viewer) est une application native à installer, qui se connecte directement en TCP au serveur VNC.

**Quels sont les avantages et inconvénients de noVNC par rapport à une application VNC native ?**

- Avantages : aucun logiciel à installer, multiplateforme (PC, tablette, téléphone), un seul port web à ouvrir, pratique derrière un pare-feu.
- Inconvénients : performances et réactivité un peu inférieures, moins de fonctionnalités (transfert de fichiers, audio), composant supplémentaire (Websockify), pas de chiffrement par défaut en HTTP (le navigateur affiche d'ailleurs un avertissement) : il faut ajouter un tunnel SSH ou du TLS.

## 7. Difficultés rencontrées

- **Display `:1` déjà occupé** : il était utilisé par la session graphique Wayland de la machine virtuelle. Nous avons utilisé le display `:2` (port 5902).
- **Erreur « Permission denied » sur `xstartup`** : le fichier n'était pas exécutable (`chmod +x`). Cette version de TigerVNC utilise `~/.config/tigervnc/` au lieu de `~/.vnc/`.
- **Session arrêtée aussitôt (« exited too early »)** : `startxfce4 &` fait terminer le script, et XFCE héritait des variables de la session Wayland. Solution : `exec dbus-launch --exit-with-session startxfce4` avec les variables `WAYLAND_DISPLAY`, `SESSION_MANAGER` et `DBUS_SESSION_BUS_ADDRESS` vidées, et `GDK_BACKEND=x11`.
- **Serveur VNC en écoute seulement sur localhost** : les connexions depuis le client étaient impossibles. Pour la connexion directe, nous avons lancé `vncserver :2 -localhost no` ; pour le tunnel SSH, nous sommes revenus au mode localhost uniquement.
- **Mot de passe VNC inconnu** : nous l'avons redéfini avec la commande `vncpasswd`. Il est distinct du mot de passe de la session Ubuntu et de celui de SSH.
- **Installation de RealVNC Viewer avec `winget`** : erreur 404 sur la source `winget`, résolue avec la version du Microsoft Store.
- **Interface de RealVNC différente de celle du sujet** : la connexion se fait avec l'adresse saisie dans la barre du haut, sans passer par un compte.
- **Websockify avec `pip3`** : installé avec `apt`, car `pip3` est refusé sur Ubuntu récent (environnement géré par le système).

## 8. Remarques de sécurité

- Une connexion VNC directe n'est pas chiffrée : le client le signale (figure 16). Le tunnel SSH chiffre tout le trafic et permet de laisser le serveur VNC en écoute sur `localhost` uniquement, donc invisible depuis le réseau.
- noVNC lancé avec `novnc_proxy` sans certificat fonctionne en HTTP : le navigateur affiche un avertissement. Il faut le placer derrière un tunnel SSH ou lui fournir un certificat TLS (option `--cert`).
- Le mot de passe VNC est limité à 8 caractères et protège mal contre les attaques par force brute : il ne doit pas servir à exposer un serveur VNC sur Internet.
- Les services systemd tournent avec un utilisateur ordinaire (`fatoumata-mandioula`) et non avec `root`, ce qui limite les dégâts en cas de compromission.

## 9. Conclusion

Ce TP nous a permis de mettre en place une prise de contrôle à distance complète sous Linux. Nous avons installé un serveur VNC (TigerVNC) avec le bureau XFCE, nous nous y sommes connectés avec un client natif (RealVNC Viewer) depuis un ordinateur Windows, puis nous avons sécurisé la connexion avec un tunnel SSH. Nous avons ensuite rendu le bureau accessible depuis un simple navigateur grâce à noVNC et Websockify, avec un démarrage automatique par systemd. Les difficultés rencontrées (display occupé, session Wayland, droits d'exécution, écoute limitée à localhost) nous ont aussi appris à diagnostiquer un service qui ne démarre pas à partir de ses messages d'erreur et de ses journaux.

## Annexe : Récapitulatif des commandes

```bash
# Serveur (machine virtuelle Ubuntu)
sudo apt update && sudo apt upgrade -y
sudo apt install tigervnc-standalone-server xfce4 xfce4-goodies dbus-x11 -y
touch ~/.Xresources
chmod +x ~/.config/tigervnc/xstartup
vncpasswd
vncserver :2 -localhost no     # connexion directe
vncserver :2                   # tunnel SSH (localhost uniquement)
vncserver -list
vncserver -kill :2
ss -tlnp | grep -E '5902|6080'
sudo systemctl enable --now ssh

# noVNC
sudo apt install git python3-pip websockify -y
cd /opt && sudo git clone https://github.com/novnc/noVNC.git
cd /opt/noVNC && ./utils/novnc_proxy --vnc localhost:5902

# Services systemd
sudo systemctl daemon-reload
sudo systemctl enable --now vncserver@2.service
sudo systemctl enable --now novnc.service
systemctl status vncserver@2.service novnc.service --no-pager
```

```powershell
# Client Windows
Test-NetConnection -ComputerName 192.168.1.11 -Port 5902
winget install --id XP99DVCPGKTXNJ --source msstore
ssh -L 5902:localhost:5902 fatoumata-mandioula@192.168.1.11
ssh -L 6080:localhost:6080 fatoumata-mandioula@192.168.1.11
```
