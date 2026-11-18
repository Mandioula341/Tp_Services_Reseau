# Rapport de TP : Mise en place du protocole SSH

**DGI-ESP / UCAD, année universitaire 2026-2027**  
**Licence 3 GLSI, Services Réseaux Avancés**  
**Enseignant : Dr. GUEYE**  
**Réalisé par : Fatoumata Mandioula Diallo et Aïcha Diouf (binôme)**  
**Date : 18 novembre 2026**

## Sommaire

- [1. Introduction](#1-introduction)
- [2. Environnement de travail](#2-environnement-de-travail)
- [3. Étape 1 : Installation du serveur SSH](#3-étape-1--installation-du-serveur-ssh)
- [4. Étape 2 : Connexion SSH depuis le client](#4-étape-2--connexion-ssh-depuis-le-client)
- [5. Étape 3 : Configuration des clés SSH](#5-étape-3--configuration-des-clés-ssh)
- [6. Étape 4 : Tunnel SSH en ligne de commande](#6-étape-4--tunnel-ssh-en-ligne-de-commande)
- [7. Étape 4 (suite) : Tunnel SSH vers la base de données](#7-étape-4-suite--tunnel-ssh-vers-la-base-de-données)
- [8. Difficultés rencontrées](#8-difficultés-rencontrées)
- [9. Remarques de sécurité](#9-remarques-de-sécurité)
- [10. Conclusion](#10-conclusion)
- [Annexe : Récapitulatif des commandes](#annexe--récapitulatif-des-commandes)


## 1. Introduction

SSH (Secure Shell) est un protocole qui permet d'ouvrir une session à distance sur une machine, de transférer des fichiers et de faire transiter d'autres protocoles, le tout à travers un canal chiffré. Contrairement à Telnet ou FTP, qui envoient les données en clair, SSH chiffre la communication, authentifie le serveur (par son empreinte de clé d'hôte) et authentifie l'utilisateur (par mot de passe ou par clé). Il utilise par défaut le port TCP 22.

L'objectif de ce TP est de comprendre comment utiliser SSH pour sécuriser l'accès à une machine distante. Nous avons réalisé les quatre étapes demandées : l'installation du serveur SSH, la connexion depuis un client, la configuration de l'authentification par clés et la mise en place de tunnels SSH (vers un serveur web puis vers une base de données).


## 2. Environnement de travail


### 2.1 Machines utilisées

- **Serveur SSH** : machine virtuelle Ubuntu 25.10 sous VirtualBox (nom d'hôte `fatoumata-mandioula-VirtualBox`, noyau Linux 6.17.0-41-generic).
- **Client Windows** : un PC Windows 11, qui utilise le client OpenSSH intégré à PowerShell.
- **Client Linux** : faute de seconde machine Linux, ce rôle est tenu par la même machine virtuelle, qui se connecte à l'adresse du serveur comme le ferait un poste distant.


### 2.2 Connectivité réseau avec Tailscale

Le sujet suppose deux machines sur le même réseau local (serveur en 192.168.1.169). Nos machines n'étant pas sur le même réseau, nous avons utilisé Tailscale, un réseau privé virtuel qui attribue à chaque machine une adresse en 100.x.x.x et permet de les joindre directement. Le serveur SSH est donc joignable à l'adresse **100.79.148.69**, qui remplace l'adresse 192.168.1.169 du sujet.

```bash
sudo tailscale up
tailscale ip -4
tailscale status
```

![Figure 1 : Les machines du réseau Tailscale : le serveur Linux (VirtualBox) et le client Windows](images/0.png)

*Figure 1 : Les machines du réseau Tailscale : le serveur Linux (VirtualBox) et le client Windows*

![Figure 2 : Activation de Tailscale sur le serveur (tailscale up, ip -4, status) ; la suite de la capture montre l'installation d'openssh-server, voir l'étape 1](images/1_1.png)

*Figure 2 : Activation de Tailscale sur le serveur (tailscale up, ip -4, status) ; la suite de la capture montre l'installation d'openssh-server, voir l'étape 1*

Les interfaces réseau du serveur confirment la présence de l'interface `tailscale0` avec l'adresse 100.79.148.69, à côté des deux interfaces VirtualBox (`enp0s3` et `enp0s8`).

```bash
ip a
```

![Figure 3 : Interfaces réseau du serveur : tailscale0 porte l'adresse 100.79.148.69](images/1_4.png)

*Figure 3 : Interfaces réseau du serveur : tailscale0 porte l'adresse 100.79.148.69*


### 2.3 Test de connectivité

Depuis le client Windows, un ping vers le serveur confirme que les deux machines communiquent : 4 paquets envoyés, 4 reçus, 0 % de perte.

```bash
ping 100.79.148.69
```

![Figure 4 : Ping du client Windows vers le serveur (0 % de perte)](images/1.png)

*Figure 4 : Ping du client Windows vers le serveur (0 % de perte)*


## 3. Étape 1 : Installation du serveur SSH

Sur la machine Linux qui joue le rôle de serveur, nous avons installé le paquet `openssh-server`, puis activé le service au démarrage et lancé le service. Le paquet était déjà présent dans sa version la plus récente (1:10.0p1-5ubuntu5.4) ; apt l'indique simplement.

```bash
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable ssh
sudo systemctl start ssh
```

![Figure 5 : Activation et démarrage du service ssh, version installée (apt policy) et état du service (systemctl status)](images/1_2.png)

*Figure 5 : Activation et démarrage du service ssh, version installée (apt policy) et état du service (systemctl status)*

Le service apparaît `enabled` (lancé automatiquement au démarrage) et `active (running)`. On remarque la ligne `TriggeredBy: ssh.socket` : sur Ubuntu récent, le démarrage de sshd peut être déclenché par une socket systemd en écoute sur le port 22.

Pour vérifier que le port 22 est ouvert, le sujet utilise `netstat`, fournie par le paquet `net-tools`. Nous avons installé ce paquet et utilisé la commande `ss`, présente par défaut et qui donne la même information.

```bash
sudo apt install net-tools -y
sudo ss -tlnp | grep :22
```

![Figure 6 : Installation de net-tools et vérification de l'écoute du port 22](images/1_3.png)

*Figure 6 : Installation de net-tools et vérification de l'écoute du port 22*

Le résultat montre que le processus `sshd` écoute sur le port 22 pour toutes les adresses IPv4 (`0.0.0.0:22`) et IPv6 (`[::]:22`). Le serveur SSH est donc opérationnel.


## 4. Étape 2 : Connexion SSH depuis le client

Depuis le client Windows, nous avons d'abord vérifié la version du client OpenSSH, puis ouvert une session sur le serveur avec la syntaxe `ssh utilisateur@adresse_ip_du_serveur`.

```bash
ssh -V
ssh fatoumata-mandioula@100.79.148.69
```

![Figure 7 : Version du client OpenSSH sous Windows (OpenSSH_for_Windows_9.5p2)](images/2.png)

*Figure 7 : Version du client OpenSSH sous Windows (OpenSSH_for_Windows_9.5p2)*

![Figure 8 : Première connexion du client Windows au serveur SSH](images/3.png)

*Figure 8 : Première connexion du client Windows au serveur SSH*

Lors de la première connexion, le client affiche un avertissement : l'authenticité de l'hôte ne peut pas être établie, car sa clé (de type ED25519) n'est pas encore connue. Après confirmation par `yes`, l'empreinte du serveur est enregistrée dans le fichier `known_hosts` du client. Aux connexions suivantes, le client comparera l'empreinte reçue à celle enregistrée, ce qui permet de détecter une usurpation du serveur (attaque de type « homme du milieu »). Le premier mot de passe saisi a été refusé (`Permission denied, please try again`) ; la seconde saisie a été acceptée et la session s'est ouverte sur le serveur.


## 5. Étape 3 : Configuration des clés SSH

L'authentification par clés remplace le mot de passe par une paire de clés : une clé privée, qui reste secrète sur la machine de l'utilisateur, et une clé publique, qui est copiée sur la machine à laquelle on veut se connecter. Le serveur vérifie, par un échange cryptographique, que le client possède bien la clé privée correspondante, sans que celle-ci ne circule sur le réseau.


### 5.1 Génération de la paire de clés

Nous avons généré la paire de clés avec `ssh-keygen -t rsa`, en acceptant l'emplacement par défaut et sans phrase secrète (passphrase vide). La clé RSA générée fait 3072 bits.

```bash
ssh-keygen -t rsa
```

![Figure 9 : Génération de la paire de clés RSA avec ssh-keygen](images/2_1.png)

*Figure 9 : Génération de la paire de clés RSA avec ssh-keygen*

Nous avons ensuite vérifié la présence du dossier `.ssh`, listé son contenu puis affiché la clé publique.

```bash
ls -a ~
cd ~/.ssh
ls
cat id_rsa.pub
```

![Figure 10 : Présence du dossier .ssh dans le répertoire personnel](images/2_2.png)

*Figure 10 : Présence du dossier .ssh dans le répertoire personnel*

![Figure 11 : Contenu du dossier .ssh (id_rsa et id_rsa.pub) et affichage de la clé publique](images/2_3.png)

*Figure 11 : Contenu du dossier .ssh (id_rsa et id_rsa.pub) et affichage de la clé publique*

Le fichier `id_rsa` est la clé privée et ne doit jamais être partagé. Le fichier `id_rsa.pub` est la clé publique, qui peut être transmise librement.


### 5.2 Préparation du compte client `bousso`

Le sujet prévoit d'envoyer la clé publique dans le répertoire `/home/bousso` de la machine cliente. Nous avons donc créé l'utilisateur `bousso`, puis, en nous connectant sous ce compte, créé son dossier `~/.ssh` avec les permissions 700 (accès réservé au propriétaire), car ce dossier n'existait pas encore : la commande `cd ~/.ssh` renvoie d'abord l'erreur « Aucun fichier ou dossier de ce nom ».

```bash
sudo adduser bousso
su bousso
cd ~/.ssh
cd ~
mkdir -p ~/.ssh
chmod 700 ~/.ssh
ls -ld ~/.ssh
exit
```

![Figure 12 : Création de l'utilisateur bousso et de son dossier ~/.ssh (permissions 700)](images/creat_bousso.png)

*Figure 12 : Création de l'utilisateur bousso et de son dossier ~/.ssh (permissions 700)*

Lors de la création du compte, `adduser` signale que le mot de passe choisi contient le nom d'utilisateur ; il s'agit d'un simple avertissement, le mot de passe a bien été enregistré (`passwd : mot de passe mis à jour avec succès`).


### 5.3 Copie de la clé publique

Depuis la machine qui détient la paire de clés, nous avons envoyé la clé publique dans le répertoire personnel de `bousso` avec `scp` (copie de fichiers par SSH). Le mot de passe de `bousso` est demandé, car l'authentification par clé n'est pas encore en place. La présence du fichier a ensuite été vérifiée.

```bash
cd ~/.ssh
scp id_rsa.pub bousso@100.79.148.69:/home/bousso
sudo ls -l /home/bousso
```

![Figure 13 : Envoi de la clé publique avec scp et vérification de sa présence dans /home/bousso](images/3_1.png)

*Figure 13 : Envoi de la clé publique avec scp et vérification de sa présence dans /home/bousso*


### 5.4 Autorisation de la clé

Pour que le serveur SSH accepte la clé, il faut ajouter son contenu au fichier `~/.ssh/authorized_keys` de l'utilisateur cible. Nous avons donc, sous le compte `bousso`, ajouté la clé publique à ce fichier, puis restreint ses permissions à 600 (lecture et écriture réservées au propriétaire), condition exigée par sshd.

```bash
su - bousso
cat ~/id_rsa.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
cat ~/.ssh/authorized_keys
exit
```

![Figure 14 : Ajout de la clé publique au fichier authorized_keys de bousso](images/autor_bousso.png)

*Figure 14 : Ajout de la clé publique au fichier authorized_keys de bousso*


### 5.5 Test de connexion sans mot de passe

Nous nous sommes ensuite connectés au compte `bousso` : la session s'ouvre sans demande de mot de passe.

```bash
ssh bousso@100.79.148.69
```

![Figure 15 : Connexion au compte bousso sans mot de passe](images/3_2.png)

*Figure 15 : Connexion au compte bousso sans mot de passe*

Pour confirmer que l'authentification s'est bien faite par clé et non par mot de passe, nous avons relancé la connexion en mode détaillé (`-v`) en filtrant les lignes utiles. La sortie indique que le client propose la clé publique `id_rsa` et que l'authentification réussit avec la méthode `publickey`.

```bash
ssh -v bousso@100.79.148.69 exit 2>&1 | grep -i "offering public key\|authenticated to"
```

![Figure 16 : Preuve de l'authentification par clé publique (Authenticated ... using "publickey")](images/3_3.png)

*Figure 16 : Preuve de l'authentification par clé publique (Authenticated ... using "publickey")*


## 6. Étape 4 : Tunnel SSH en ligne de commande


### 6.1 Principe

Un tunnel SSH consiste à faire passer le trafic d'un autre protocole (HTTP, FTP, MySQL...) à l'intérieur d'une connexion SSH chiffrée. Le trafic traverse ainsi le réseau par un seul port autorisé, le port 22, et il est protégé même si le protocole d'origine ne chiffre pas ses échanges. Nous utilisons la redirection de port locale :

```bash
ssh -L port_local:hôte_distant:port_distant utilisateur@serveur
```

Dans `ssh -L 1024:127.0.0.1:80 mame@100.79.148.69`, tout ce qui est envoyé sur le port 1024 de la machine locale est transporté par la connexion SSH jusqu'au serveur, qui le transmet à `127.0.0.1:80`, c'est-à-dire au port 80 du serveur lui-même (le serveur web). Le compte `mame` doit exister sur le serveur. Tant que la session SSH reste ouverte, le tunnel est actif.


### 6.2 Préparation du serveur

Avant de tester, il faut un service à atteindre à travers le tunnel. Nous avons installé le serveur web Apache et la base de données MariaDB sur le serveur, puis activé et démarré les deux services. Le compte `mame`, utilisé pour les tunnels, a été créé sur le serveur.

```bash
sudo adduser mame
sudo apt update
sudo apt install apache2 mariadb-server -y
sudo systemctl enable --now apache2
sudo systemctl enable --now mariadb
systemctl status apache2 --no-pager
```

![Figure 17 : Installation d'Apache et de MariaDB](images/4_1_1.png)

*Figure 17 : Installation d'Apache et de MariaDB*

![Figure 18 : Activation des services et état d'Apache (active running)](images/4_1_2.png)

*Figure 18 : Activation des services et état d'Apache (active running)*

Un petit site statique (pages `Accueil.html`, `apropos.html` et `contact.html`) est servi par Apache.


### 6.3 Tunnel vers le serveur web depuis le client Windows

```bash
ssh -L 1024:127.0.0.1:80 mame@100.79.148.69
```

![Figure 19 : Création du tunnel depuis le client Windows (port local 1024 vers le port 80 du serveur)](images/4.png)

*Figure 19 : Création du tunnel depuis le client Windows (port local 1024 vers le port 80 du serveur)*

La session reste ouverte pendant toute la durée du test. Dans le navigateur du client, l'adresse `http://localhost:1024` affiche bien le contenu du serveur web distant.

![Figure 20 : Accès à la page du serveur web à travers le tunnel depuis le navigateur du client Windows (http://localhost:1024)](images/5.png)

*Figure 20 : Accès à la page du serveur web à travers le tunnel depuis le navigateur du client Windows (http://localhost:1024)*


### 6.4 Tunnel vers le serveur web depuis le client Linux

Le même test a été fait depuis le client Linux.

```bash
ssh -L 1024:127.0.0.1:80 mame@100.79.148.69
```

![Figure 21 : Création du tunnel depuis le client Linux](images/4_2_1.png)

*Figure 21 : Création du tunnel depuis le client Linux*

![Figure 22 : Page d'index du serveur web affichée par Firefox sur http://localhost:1024](images/4_2_2.png)

*Figure 22 : Page d'index du serveur web affichée par Firefox sur http://localhost:1024*

![Figure 23 : Affichage de la page Accueil.html à travers le tunnel (http://localhost:1024/Accueil.html)](images/4_2_3.png)

*Figure 23 : Affichage de la page Accueil.html à travers le tunnel (http://localhost:1024/Accueil.html)*


## 7. Étape 4 (suite) : Tunnel SSH vers la base de données


### 7.1 Vérification de MariaDB

Nous avons vérifié que MariaDB fonctionne et sur quelle adresse elle écoute.

```bash
sudo systemctl status mariadb --no-pager
sudo ss -tlnp | grep 3306
```

![Figure 24 : État du service MariaDB et écoute du port 3306](images/5_1_3.png)

*Figure 24 : État du service MariaDB et écoute du port 3306*

MariaDB écoute uniquement sur `127.0.0.1:3306` : la base n'est pas accessible directement depuis un autre poste du réseau, ce qui est justement le cas où un tunnel SSH est utile.


### 7.2 Création d'un utilisateur de test

Nous avons créé un utilisateur `test` dans MariaDB. Il est défini en `'test'@'localhost'` : à travers le tunnel, la connexion arrive sur le serveur depuis l'adresse locale 127.0.0.1, ce qui correspond à cet utilisateur. Le mot de passe est volontairement remplacé ici par un espace réservé.

```bash
sudo mysql
DROP USER IF EXISTS 'test'@'localhost';
CREATE USER 'test'@'localhost' IDENTIFIED BY '<mot_de_passe>';
GRANT ALL PRIVILEGES ON *.* TO 'test'@'localhost';
FLUSH PRIVILEGES;
SELECT user, host FROM mysql.user;
SHOW GRANTS FOR 'test'@'localhost';
EXIT;
```

![Figure 25 : Création de l'utilisateur test et liste des utilisateurs MariaDB](images/5_2.png)

*Figure 25 : Création de l'utilisateur test et liste des utilisateurs MariaDB*

![Figure 26 : Privilèges accordés à l'utilisateur test](images/5_2_1.png)

*Figure 26 : Privilèges accordés à l'utilisateur test*


### 7.3 Création du tunnel et connexion à la base

Le port local 3306 est déjà occupé par le MariaDB de la machine virtuelle, qui joue aussi le rôle de client. Nous avons donc choisi le port local 3307 pour le tunnel, qui redirige vers le port 3306 du serveur.

```bash
ssh -L 3307:127.0.0.1:3306 mame@100.79.148.69
```

![Figure 27 : Création du tunnel vers MariaDB (port local 3307). Le message « Address already in use » indique que le port 3307 était déjà utilisé par un tunnel ouvert plus tôt dans un autre terminal ; ce tunnel reste utilisable](images/5_1_1.png)

*Figure 27 : Création du tunnel vers MariaDB (port local 3307). Le message « Address already in use » indique que le port 3307 était déjà utilisé par un tunnel ouvert plus tôt dans un autre terminal ; ce tunnel reste utilisable*

Dans un second terminal, nous nous sommes connectés à la base à travers le tunnel. L'option `-h 127.0.0.1` force une connexion TCP vers le port local (3307) plutôt que par la socket locale, et c'est ce qui fait passer la requête dans le tunnel. La commande `SHOW DATABASES;` liste les bases du serveur : `information_schema`, `mysql`, `performance_schema` et `sys`.

```bash
mysql -h 127.0.0.1 -P 3307 -u test -p
SHOW DATABASES;
```

![Figure 28 : Connexion à MariaDB à travers le tunnel et liste des bases de données](images/5_1.png)

*Figure 28 : Connexion à MariaDB à travers le tunnel et liste des bases de données*

![Figure 29 : Les deux terminaux : le tunnel ouvert à gauche, le client mysql à droite. La première commande « SHOW DATABASE » est rejetée (erreur de syntaxe 1064), « SHOW DATABASES; » fonctionne](images/5_1_2.png)

*Figure 29 : Les deux terminaux : le tunnel ouvert à gauche, le client mysql à droite. La première commande « SHOW DATABASE » est rejetée (erreur de syntaxe 1064), « SHOW DATABASES; » fonctionne*


## 8. Difficultés rencontrées

- **Dossier `.ssh` inexistant pour `bousso`** : la copie de la clé ne pouvait pas fonctionner tant que le dossier n'existait pas ; il a été créé avec `mkdir -p ~/.ssh` et protégé par `chmod 700`.
- **Mot de passe refusé à la première saisie** lors de certaines connexions (`Permission denied, please try again`) : simple erreur de saisie, résolue à la seconde tentative.
- **Port local 3307 déjà utilisé** (`bind: Address already in use`) : un tunnel était déjà ouvert sur ce port, nous l'avons réutilisé.
- **Erreur SQL 1064** : la commande `SHOW DATABASE;` est incorrecte, la bonne commande est `SHOW DATABASES;`.
- **Message de fin de support d'Ubuntu** : la connexion affiche « Your Ubuntu release is not supported anymore » pour Ubuntu 25.10. Une mise à niveau vers la version 26.04 LTS est recommandée, mais n'a pas été faite dans le cadre de ce TP.


## 9. Remarques de sécurité

- Les clés ED25519 (`ssh-keygen -t ed25519`) sont plus courtes et plus modernes que les clés RSA ; le sujet autorise l'un ou l'autre choix.
- Nous avons laissé la phrase secrète vide pour simplifier le TP. En pratique, protéger la clé privée par une phrase secrète est recommandé.
- Une fois l'authentification par clé validée, on peut désactiver l'authentification par mot de passe dans `/etc/ssh/sshd_config` (`PasswordAuthentication no`) et interdire la connexion directe de `root` (`PermitRootLogin no`), puis relancer le service.
- L'utilisateur MariaDB `test` a tous les privilèges (`ALL PRIVILEGES ON *.*`), ce qui convient pour un test mais pas pour un usage réel, où l'on accorde seulement les droits nécessaires.


## 10. Conclusion

Ce TP nous a permis de mettre en pratique les principales fonctions de SSH. Nous avons installé et vérifié un serveur OpenSSH, ouvert une session depuis un client Windows, mis en place l'authentification par clé publique (génération, copie, autorisation et test avec une trace détaillée), puis utilisé des tunnels SSH pour atteindre un serveur web (Apache) et une base de données (MariaDB) à travers un canal chiffré. Nous avons aussi vu l'importance des permissions des fichiers (`700` et `600`), de la vérification de l'empreinte du serveur et du choix des ports locaux pour les tunnels. L'utilisation de Tailscale a permis de réaliser le TP avec des machines situées sur des réseaux différents.


## Annexe : Récapitulatif des commandes

```bash
# Réseau
sudo tailscale up
tailscale ip -4
ping 100.79.148.69

# Étape 1 : serveur SSH
sudo apt update
sudo apt install openssh-server -y
sudo systemctl enable ssh
sudo systemctl start ssh
sudo systemctl status ssh
sudo ss -tlnp | grep :22

# Étape 2 : connexion depuis le client
ssh fatoumata-mandioula@100.79.148.69

# Étape 3 : clés SSH
ssh-keygen -t rsa
scp id_rsa.pub bousso@100.79.148.69:/home/bousso
cat ~/id_rsa.pub >> ~/.ssh/authorized_keys
chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys
ssh bousso@100.79.148.69

# Étape 4 : tunnels
ssh -L 1024:127.0.0.1:80 mame@100.79.148.69
ssh -L 3307:127.0.0.1:3306 mame@100.79.148.69
mysql -h 127.0.0.1 -P 3307 -u test -p
```
