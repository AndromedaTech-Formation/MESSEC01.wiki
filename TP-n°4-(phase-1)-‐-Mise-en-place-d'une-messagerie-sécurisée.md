![banner](https://i.ibb.co/DPgFW2mD/banner2.png)

# 🖥️ Exercice n°4 (phase 1) : mise en place d'un serveur de messagerie

![maintp4](https://github.com/AndromedaTech-Formation/MESSEC01/blob/main/Ressources/TP4/superviseur-advise2.jpg)


### 🎯 Objectifs
Mettre en place et configurer votre propre serveur de messagerie pour en comprendre tous les mécanismes.    
🛡️ **Objectif de défense :** S'assurer que votre configuration sera correcte pour empêcher votre serveur de devenir une passoire     
⚔️ **Objectif d'attaque :** Mieux comprendre les mécanismes d'authentification et de filtrage, pour mieux les appréhender    

⏱️**Durée de l'exercice** : 5 heures  

### 📚 Enoncé  

Votre lab virtuel est composé de deux machines virtuelles : **core.vault-tec.tech** et **abriXX.tech**
* **core-vault-tec** est le serveur de messagerie principal, il est déjà configuré et vous n'avez pas les droits root dessus (_imaginez qu'il est à distance et que vous n'êtes pas censé y avoir accès_)  
* **abriXX.tech** est la machine que vous allez configurer. Il s'agit d'une Debian 13.1.0.amd64 fraîchement installée sur laquelle vous allez installer et configurer un serveur de messagerie Postfix/Dovecot complet afin d'envoyer et recevoir des emails. L'adresse à contacter est superviseur@vault-tec.tech sur le serveur **core.vault-tec.tech**  


💻 Les caractéristiques de votre machine sont les suivantes :  
* Disque dur en format **VMDK de 40 Go**  
* **2 cœurs virtuels, 2go de RAM**  
* **Important** : au moment de l'importation, **décochez Importer les disques durs comme VDI** pour éviter des ralentissements aléatoires de votre VM [(voir ici pour plus de détails).](https://github.com/AndromedaTech-Formation/MESSEC01/blob/main/Ressources/TP4/disques_vdi.png)     
Vous pouvez la télécharger directement en cliquant sur ce lien : [LAB Stagiaire](https://drive.google.com/drive/folders/1M8YX85ozTqmqt4E4lqovFs2GMm4wmtuK?usp=sharing)
* **2** cartes réseau : chaque machine virtuelle dispose de deux cartes réseau : **enp0s3** et **enp0s8**      
* **enp0s3** est dédiée à la liaison directe entre les deux machines virtuelles. Sur VirtualBox, il s'agit de l'**adapter 1**   
* **enp0s8** est votre carte réseau externe : Wifi ou filaire. Elle dépend de votre machine hôte. Il s'agit de l'**adapter 2** dans VirtualBox   

**Configuration VirtualBox**

| Configuration VirtualBox      | Adapter 1       | Adapter 2                        | Observations                                               |
| ----------------------------- | --------------- | -------------------------------- | ---------------------------------------------------------- | 
| Mode d'accès réseau           | Réseau interne  | Accès par pont (ou NAT)          | Utilisez le NAT si l'_accès par pont_ ne fonctionne pas    |
| Name                          | MESSEC          | _le nom de votre carte réseau (Wifi)_     |                                                            |
| Advanced -> Mode Promiscuité  | Allow All       | Refuser                          |                     |  
 

Les machines virtuelles fournies disposent déjà des fichiers préconfigurés, et des addons invités de VirtualBox.    

Pour que votre serveur fonctionne correctement, vous devrez installer deux applications essentielles : **Postfix** pour le SMTP/SMTPS et **Dovecot** pour le IMAP/IMAPS.   

Pour rappel, le protocole SMTP (_Simple Mail Transfer Protocol_) gère l’envoi et le routage des e-mails entre serveurs, tandis que le protocole IMAP (_Internet Message Access Protocol_) permet aux clients de messagerie d’accéder à leurs boîtes mail et de les synchroniser sur plusieurs appareils. En plus de gérer la réception des messages, Dovecot assure l’authentification des utilisateurs et peut organiser automatiquement les courriels dans des dossiers. Par exemple, vous pouvez définir une règle pour déplacer tous les messages reçus de la part d'un autre superviseur dans un dossier spécifique.  

Lorsque vous envoyez un message depuis votre client **SMTP** — par exemple **Mozilla Thunderbird** — celui-ci est d’abord transmis au service **Postfix** de votre serveur, qui se charge ensuite de l’acheminer jusqu’à sa destination finale.  

Le protocole **IMAP**, quant-à lui est utilisé pour synchroniser les e-mails et les dossiers entre le serveur **Dovecot** et le client de messagerie. Il permet aux utilisateurs d’accéder à leurs boîtes aux lettres depuis plusieurs appareils tout en conservant la synchronisation en temps réel de tous les messages et dossiers — tels que _Boîte de réception_, _Envoyés_ ou _Brouillons_.  


**Suivez la procédure Vault-Tec pour mettre en place votre serveur :**  

### 💫 Identifiants du LAB  

| Login | Password | Observations                    |
| ----- | -------- | ------------------------------- |
| root  | toor     | _super-user_                     |
| user  | resu     | user fait partie du groupe sudo |

**Nota :** Vous n'avez pas accès au compte root sur **core.vault-tec.tech**.   


**Pour plus de facilité, considérez que toutes les commandes qui suivront seront à exécuter avec les droits root**

### 📚 Phases de déploiement de votre serveur :
![phasestp4](https://github.com/AndromedaTech-Formation/MESSEC01/blob/main/Ressources/TP4/Menu-TP4.jpg)




___
## 📑 Phase 1 : Configuration de base
___

Commencez par choisir **un numéro d'abri**.   
Celui-ci doit être compris entre 1 et 100 (_exemple : abri1, abri2, ...abri99, abri100._)   
Vous pouvez vous inspirer de [la liste des abris de Vault-tec](https://fallout-wiki.com/Abri_Vault-Tec#Liste_des_abris)   
Ce numéro devra être unique pour tous les étudiants.   

Configurez le réseau pour pouvoir joindre le serveur central de Vault-Tec à l'adresse : 10.20.30.250  
Une modification du fichier **/etc/hosts** est nécessaire.   

La première interface **enp0s3** est déjà préconfigurée pour joindre le réseau de Vault-Tec : **10.20.30.X/24** (_**X** correspond au numéro de votre abri_).  
La seconde interface **enp0s8** est normalement configurée pour joindre le réseau Internet (réseau DHCP de la salle de formation).  

Voici a quoi devrait ressembler le fichier **/etc/network/interfaces** (le fichier est prérempli):  
```
# This file describes the network interfaces available on your system
# and how to activate them. For more information, see interfaces(5).

source /etc/network/interfaces.d/*

# The loopback network interface
auto lo
iface lo inet loopback

#INTERFACE enp0s3 vers RESEAU VAULT-TEC
auto enp0s3
allow-hotplug enp0s3
iface enp0s3 inet static
 address 10.20.30.XX   # REMPLACEZ LE DERNIER OCTET PAR VOTRE NUMERO D'ABRI
 netmask 255.255.255.0
 dns-domain abriXX.tech  # REMPLACEZ BIEN LE NOM ET LES XX PAR VOTRE NUMERO D'ABRI
 dns-nameservers 10.20.30.250 127.0.0.1

# INTERFACE enp0s8 vers RESEAU EXTERNE en DHCP
auto enp0s8
allow-hotplug enp0s8
iface enp0s8 inet dhcp
```

Changez le nom d'hôte de votre système : `hostnamectl set-hostname mail`  
Ajoutez votre hôte à votre fichier **/etc/hosts** : `echo "127.0.0.1 mail.abriXX.tech mail" >> /etc/hosts`  
Ajoutez le serveur principal de Vault-Tec à votre fichier hosts : `echo "10.20.30.250 core.vault-tec.tech vault-tec" >> /etc/hosts`  
Ajoutez votre nom de domaine au système via la commande `sudo domainname abriXX.tech`  
Astuce :  
`dns-nameservers` : En laissant ce paramètre vide, on ignore les DNS poussés par le DHCP      
`dns-ignore-auto` : permet d'ignorer les DNS automatiques (IPv6 inclus)   

Désactivez l'IPv6 car nous ne l'utiliserons pas dans ce lab.    
  Les commandes sont les suivantes :   
```
echo 'net.ipv6.conf.all.disable_ipv6 = 1' >> /etc/sysctl.conf
echo 'net.ipv6.conf.default.disable_ipv6 = 1' >> /etc/sysctl.conf
echo 'net.ipv6.conf.all.autoconf = 0' >> /etc/sysctl.conf
echo 'net.ipv6.conf.default.autoconf = 0' >> /etc/sysctl.conf
```
Appliquez les nouveaux paramètres : `sysctl -p`  
Et appliquez-les automatiquement au démarrage en activant le service sysctl : `systemctl enable systemd-sysctl`   
 

Vous l'aurez compris, votre serveur aura pour FQDN : **mail.abriXX.tech**  

Nous allons forcer toutes les requêtes DNS à passer vers notre service Bind, plutôt que d'être envoyées vers le résolveur DNS de notre réseau externe (DHCP)  
Installez le service **resolvconf** avec la commande `apt-get install resolvconf`  
Modifiez le fichier _/etc/resolvconf/resolv.conf.d/head_ en rajoutant les lignes suivantes :  
```bash
domain abriXX.tech
nameserver 10.20.30.XX
nameserver 127.0.0.1
nameserver 10.20.30.250
```
_On force les requêtes à être résolues par notre service local, et si besoin, vers le serveur DNS de Vault-Tec.tech (10.20.30.250)_  

Une fois le fichier modifié, actualisez la configuration de resolvconf avec la commande suivante : `resolvconf -u`


>[!IMPORTANT]
> #### ✅ Validation de la phase 1  
>- La commande `hostname` doit afficher votre nom de machine : **mail**  
>- La commande `hostname -f` doit afficher votre FQDN : **mail.abriXX.tech**    
>- Un **ping** de votre FQDN "mail.abriXX.tech" doit pointer vers votre loopback (_64 bytes from localhost (127.0.0.1): icmp_seq=1 ttl=64 time=0.054 ms_).   
>- Un **ping** de core.vault-tec.tech doit afficher l'IP 10.20.30.250  
>- Un `dig vault-tec.tech` doit vous indiquer un résultat avec un hôte (**A**) égal à **core.vault-tec.tech** en tant que **serveur d'autorité (SOA)**  
>- Vous devez pouvoir communiquer avec Internet (un ping vers google.com suffira)  
>
>Quelques commandes utiles :   
>`hostname --short`  
>`hostname --domain`  
>`hostname --fqdn`  
>`hostname --ip-address`  



>[!CAUTION]
> **🥤 Il est temps de sauvegarder...**  
>Avant de continuer, faîtes un instantané de votre machine virtuelle (Ctrl+Shift+T)  
>Pour ne pas vous perdre, nommez-le "**Phase 1**"


____
## 📑 Phase 2 : Installation du service DNS Bind9
____

Un serveur **DNS** est un serveur de noms qui effectue **la traduction** entre **les noms de domaine** et **les adresses IP**.   
Ce protocole est indispensable, que ce soit pour naviguer sur Internet ou contacter les ressources sur un réseau local.  
Dans le cas d'un réseau local, il est recommandé d'utiliser les noms complets des machines pour les connexions, par l'intermédiaire de ce que l'on appelle le **FQDN**. Ainsi, sur un serveur DNS privé, l'administrateur pourra créer une zone DNS correspondant à son espace de noms afin d'y référencer ses hôtes et ses ressources. 
La zone DNS pourra contenir des enregistrements DNS pour les serveurs, les ordinateurs ou encore les applications.  
Un serveur DNS contient des zones DNS, il peut s'agir de **zone de recherche directe** ou de **zone de recherche inversée**. Dans le premier cas, nous pouvons obtenir l'adresse IP de l'hôte à partir de son nom, tandis que dans le second cas, c'est l'inverse.  

Enfin, terminons par un rappel sur les types d'enregistrements principaux, puisqu'ils ont chacun un rôle différent :  

* **NS (Name Server)** : sert à définir le ou les serveurs **DNS** qui font autorité sur l'espace de noms (zone).
* **A** : enregistrement d'un hôte ayant une adresse IPv4 (32 bits).
* **AAAA** : enregistrement d'un hôte ayant une adresse IPv6 (128 bits).
* **CNAME (Canonical Name)** : enregistrement qui sert d'alias à un enregistrement d'un hôte existant.
* **MX** : sert à définir le ou les serveurs **SMTP** à utiliser pour l'envoi des e-mails sur ce domaine, selon un ordre de priorité défini dans l'enregistrement.
* **TXT** : enregistrement textuel pouvant être utilisé dans différents contextes, notamment le SPF, la validation du domaine avec certains outils, etc.


Installez le service de résolution de noms Bind9  
```
sudo apt-get update && apt install bind9 dnsutils -y
```

Les fichiers de configuration de Bind se trouvent dans le répertoire **/etc/bind**  
Par défaut, ce répertoire contient déjà un ensemble de fichiers de configuration.   

En détail :   
Les fichiers **db.nom** correspondent aux fichiers de zones intégrés par défaut dans **Bind**. Vous pouvez vous en inspirer en tant que modèle pour la création de vos fichiers de zones.  
Le fichier **named.conf** est le fichier de configuration principal de Bind9. Il contient des directives "**include**" pour charger 3 autres fichiers :    
    - "**named.conf.options**" contient les options de configuration de Bind   
    - "**named.conf.local**" sert à déclarer des zones   
    - "**named.conf.default-zones**" contient la définition des zones incluses par défaut avec Bind.   


Par sécurité, vous pouvez effectuer une copie des 2 fichiers de Bind (**named.conf.options** et **named.conf.local**) qui sont susceptibles d'être modifiés lors de la mise en place du **DNS**. Pour cela, utilisez les commandes suivantes :  

```
cd /etc/bind  
cp named.conf.options named.conf.options.bkp  
cp named.conf.local named.conf.local.bkp
```

En cas de problème, il sera plus facile de revenir en arrière.  

Comme dit précédemment, les options de configuration de Bind sont définies dans le fichier "**named.conf.options**".  

Dans ce fichier, vous allez devoir définir plusieurs options, notamment pour permettre la résolution des noms externes, via les DNS publics de Cloudflare (1.1.1.1) et Quad9 (9.9.9.9), que vous pouvez remplacer par d'autres IP. Il convient aussi de mettre en écoute le serveur DNS.  

Voici la configuration finale du fichier **named.conf.options**:  
```bash
// ACL : Autoriser uniquement le réseau local à solliciter ce DNS
acl "lan" {
	10.20.30.0/24;
	localhost;
	localnets;
};

options {
	//Répertoire de travail de Bind
	directory "/var/cache/bind";

	// Redirecteurs DNS (résolveurs externes)
	forwarders {
		10.20.30.250;
	};

	// Mode récursif pour résoudre les noms externes
	recursion yes;
	forward only;

	// Désactive la validation DNSSEC pour vérifier l'authenticité des réponses DNS signées (nous ne l'utiliserons pas dans ce TP)
	dnssec-validation no;

	// Ecouter sur toutes les interfaces réseau en IPv4 et IPv6
	listen-on { any; };
	listen-on-v6 { none; };

	// Autoriser les requêtes pour les hôtes de l'ACL "lan"
	allow-query { lan; };
};
```


La mise en place d'une ACL est nécessaire pour limiter la communication de votre serveur DNS au seul réseau de Vault-Tec. Ainsi, **seules les machines du LAN Vault-Tec peuvent contacter ce serveur DNS**. Ainsi, nous autorisons "**10.20.30.0/24**", le serveur lui-même (**localhost**) et en dernier recours, les réseaux auxquels il est connecté, soit "**le réseau de la salle de formation**" (**localnets**).  

Et on redémarre le service Bind9 : `systemctl restart named.service` et on en profite pour l'activer au démarrage : `systemctl enable named.service`  

>[!IMPORTANT]  
> #### ✅ Validation de la phase 2  
>- La commande `named-checkconf` permet de vérifier la configuration des fichiers named.conf.*  
>  Si la commande n'affiche aucun retour, c'est qu'aucune erreur n'a été détectée !  
>
>- La commande `systemctl status bind9` doit montrer le service activé, sans erreurs.  


> [!CAUTION]
>  **🥤 Il est temps de sauvegarder...**  
> Avant de continuer, faîtes un instantané de votre machine virtuelle (Ctrl+Shift+T)   
> Pour ne pas vous perdre, nommez-le "**Phase 2**"  

____
## 📑 Phase 3 : Déclaration de la zone DNS de votre abri et configuration des zones DNS  
____


Vous devez déclarer la nouvelle zone DNS de votre abri. Pour cela, éditez le fichier de configuration : **/etc/bind/named.conf.local**  

Nous allons créer la zone DNS "**abriXX.tech**" et sa zone de recherche inversée, et le fichier de zone sera "**/etc/bind/db.abriXX.tech**".  
L'instruction "**allow-update { 10.20.30.250; };**" permet de refuser les mises à jour des enregistrements DNS par un tiers non autorisé, sauf par core.vault-tec.tech.  

```bash
//
// Do any local configuration here
//

zone "abriXX.tech" {
        type master;
        file "/etc/bind/db.abriXX.tech";
        allow-update {10.20.30.250; };
        allow-transfer { 127.0.0.1; 10.20.30.250; };
        notify yes;
        forwarders {10.20.30.250; };
};


zone "30.20.10.in-addr.arpa" {
        type master;
        file "/etc/bind/db.reverse.abriXX.tech";
        allow-update {10.20.30.250; };
};
zone "vault-tec.tech" {
        type slave;
        file "/var/cache/bind/vault-tec.tech";
        masters { 10.20.30.250; };
};
logging {
     category default { default_syslog; default_debug; };
     category unmatched { null; };
};
```


Vous remarquerez que le nom de la zone pour la résolution inversée est « **30.20.10.in-addr.arpa** ». Tout d’abord, on indique, dans l’ordre inverse, les 3 octets de l’adresse IP de la zone représentant le réseau, donc pour le réseau « **10.20.30.0** » cela donnera « **30.20.10** ». Ensuite, nous ajoutons « **in-addr.arpa** » qui est un espace de noms réservé et utilisé mondialement pour la résolution inverse.  

**Quelques explications :**  
- Le bloc **zone "abriXX.tech"** indique que votre serveur est maître de la zone. Les informations seront stockées dans le fichier db.abriXX.tech.   
Les mises à jour seront autorisées par 10.20.30.250 et la zone pourra également être transférée à la même adresse (le serveur Vault-Tec sera configuré comme esclave de votre zone)   
- **Notify** permet de notifier au serveur esclave de votre zone d'être prévenu en cas de changement de configuration, et le **forwarder** indique que les requêtes qui ne seront pas résolues par votre serveur seront transférées au serveur de Vault-Tec. C'est indispensable pour éviter que vous ayez à configurer l'intégralité de toutes les zones de chaque abri Vault-Tec...  
- Le bloc **zone "30.20.10.in-addr.arpa"** permet la résolution de nom inversée. Le format inversé _in-addr.arpa_ est défini par la [RFC 5855](https://www.rfc-editor.org/rfc/rfc5855.html) qui indique l'association d'un nom à une adresse IP dans un sous-arbre spécifique **.arpa**.  

**Point particulier :** une zone de recherche de noms inversée <u>ne contient que des pointeurs (PTR)</u>, contrairement à la zone de recherche de noms qui <u>contient des enregistrements de type MX, A, AAAA ou CNAME</u>.  



Quand c'est fait, enregistrez et fermez le fichier.  

Maintenant, nous allons créer notre **fichier de zone**. 
Un fichier de zone est un fichier de configuration qui définit les enregistrements DNS pour un domaine ou une zone DNS spécifique. Il contient les informations nécessaires pour résoudre les noms de domaine en adresses IP (et inversement), ainsi que d'autres types d'enregistrements DNS.  

**Structure d'un fichier de zone**

Un fichier de zone suit une syntaxe spécifique et contient généralement :

* **Un en-tête (_SOA - Start of Authority_)**, qui définit les paramètres globaux de la zone (serveur primaire, contact, durée de rafraîchissement, etc.).   
Voici un exemple :     
```
@   IN  SOA  ns1.example.com. admin.example.com. (
                2024050101 ; Serial (date + incrément)
                3600       ; Refresh (1 heure)
                1800       ; Retry (30 minutes)
                604800     ; Expire (1 semaine)
                86400      ; Minimum TTL (1 jour)
)
```
**@** : Représente le nom de la zone (ex: example.com).   
**IN** : Classe Internet (par défaut).   
**SOA** : Type d'enregistrement.   
**ns1.example.com.** : Serveur DNS primaire.    
**admin.example.com.** : Email de contact (remplace @ par .).    
_Les valeurs entre parenthèses sont des paramètres de synchronisation._    


* **Les enregistrements de ressources (_RR - Resource Records_)** contenant :  

**NS (_Name Server_)** : Serveurs DNS autoritaires pour la zone, _exemple :_ `@   IN  NS  ns1.example.com.`  
**A (Address)** : Associe un nom d'hôte à une IPv4, _exemple :_ `www IN  A  192.0.2.1`    
**AAAA** : Associe un nom d'hôte à une IPv6, _exemple :_ `www IN  AAAA  2001:db8::1`    
**CNAME (_Canonical Name_)** : Alias vers un autre nom, _exemple :_ `blog IN  CNAME  www.example.com.`  
**MX (_Mail Exchange_)** : Serveurs de messagerie pour le domaine, _exemple :_ `@   IN  MX  10 mail.example.com.`  
**TXT** : Informations textuelles, utilisées pour déclarer d'autres éléments comme SPF, DKIM ou DMARC, _exemple :_ `@   IN  TXT  "v=spf1 include:_spf.example.com ~all"`  
**PTR** : Résolution inverse (IP → nom).  
**SRV** : Services spécifiques (ex: VoIP, XMPP).  
**SOA** : Déjà vu dans l'en-tête.  

* **Quelques directives optionnelles :**   
**$ ORIGIN** : Définit le domaine de base (ex: example.com.).   
**$ TTL** : Durée de vie par défaut des enregistrements (en secondes).   

**Exemple complet d'un fichier de zone**   
```
$ORIGIN example.com.
$TTL 86400

@   IN  SOA  ns1.example.com. admin.example.com. (
            2024050101 ; Serial
            3600       ; Refresh
            1800       ; Retry
            604800     ; Expire
            86400      ; Minimum TTL
)

; Serveurs DNS
@       IN  NS  ns1.example.com.
@       IN  NS  ns2.example.com.

; Adresses des serveurs DNS
ns1     IN  A   192.0.2.1
ns2     IN  A   192.0.2.2

; Enregistrements pour le domaine
@       IN  A   192.0.2.10
www     IN  A   192.0.2.10
mail    IN  A   192.0.2.20

; Enregistrement MX
@       IN  MX  10 mail.example.com.

; Alias
ftp     IN  CNAME www.example.com.
```


Après toutes ces explications, vous pouvez créer votre fichier de zone pour l'adapter à vos besoins. Il se nommera **db.abriXX.tech** dans **/etc/bind/**.     

Après modifications, voici le fichier de zone "**abriXX.tech**" tel qu'il devrait ressembler sur votre serveur. Il permet de déclarer le serveur local, à savoir **mail**, comme serveur faisant autorité sur la zone. Nous déclarons également un enregistrement A avec l'adresse IP de votre serveur DNS, à savoir "**10.20.30.XXX**".    

```bash
;
; BIND data file POUR L ABRI XX
;
$TTL	604800
@	IN	SOA	mail.abriXX.tech. admin.abriXX.tech.localhost. (
			      1		; Serial
			    120		; Refresh
			    360		; Retry
			2419200		; Expire
			 604800 )	; Negative Cache TTL
;
@	IN	NS	mail.abriXX.tech.
mail	IN	A	10.20.30.XX
dns	IN	CNAME	mail
@	IN	MX	10	mail.abriXX.tech.
```

Quelques explications :  
-  "**$TTL 604800**" correspond à la durée de vie des informations fournies et donc la durée pendant laquelle elles sont gardées en cache par les autres serveurs **DNS**. Par défaut, ce temps est défini sur 24 heures (86400 secondes).
- **@** : désigne la racine de la zone, c'est-à-dire **abriXX.tech**.
-  "**SOA**" signifie **Start Of Authority**, soit les paramètres principaux de la zone. Il indique le serveur qui a autorité sur la zone, puis l’adresse e-mail du contact technique dont le caractère « **@** » est remplacé par un «.». La valeur "**mail.abriXX.tech.**" sert à indiquer le serveur DNS primaire (le point final indique un FQDN complet).
-  **Serial "1"** : numéro de série de la zone. À incrémenter chaque fois que le fichier de zone est modifié pour notifier les serveurs secondaires d'une mise à jour.
-  **Refresh "120"** : c’est le délai de rafraichissement pour la synchronisation des configurations entre plusieurs serveurs **DNS**. (pour le TP, nous choisissons un délai très court : 2 minutes).
-  **Retry "360"** : c’est le délai au bout duquel un serveur **DNS** secondaire devra retenter une synchronisation si celle qu'il a faite au bout du temps "**refresh**" a échoué (ici, 5 minutes).
-  **Expire "2419200"** : si toutes les tentatives de synchronisation échouent, un serveur **DNS** secondaire considérera qu'il ne peut plus répondre aux requêtes concernant cette zone une fois que le temps est écoulé. Par défaut, le temps est de "**2419200**" secondes, soit 28 jours.
- **Negative Cache TTL "86400"** : durée de conservation dans le cache de l'information "**NXDOMAIN**" lorsqu'un incident se produit (échec de résolution).

Concernant les enregistrements :  
- **@	IN	NS	mail.abriXX.tech.** : ajoute l'enregistrement NS (Name Server) au FQDN mail.abriXX.tech  
- **mail	IN	A	10.20.30.XX** : ajoute l'enregistrement d'**hôte** (A) permettant la correspondance entre le nom **mail** et l'IP **10.20.30.XX**  
- **dns	IN	CNAME	mail** : Ajout d'un alias pour faire correspondre **dns** à **mail**. Ainsi, si on cherche à joindre **dns.abriXX.tech**, c'est **mail.abriXX.tech** qui répondra car il héberge le service de résolution de noms.  
- **@	IN	MX	10	mail.abriXX.tech.** : Enregistrement **MX** déclarant notre serveur de messagerie **mailabriXX.tech** au sein de notre zone.  

**Note** : dans le fichier, tout ce qui est après un point virgule n'est pas pris en compte par **Bind**. Pour cause, ce sont des commentaires.  


Pour finir, nous allons créer le fichier dédié à la zone de recherche inversée pour le réseau "10.20.30.0/24", correspondant au réseau local de Vault-Tec. Ceci permettra d'obtenir un nom d'hôte à partir d'une adresse IP, soit l'inverse du fonctionnement d'une zone de recherche directe.  

En commence en copiant le fichier de la zone de recherche directe déjà créé précédemment :
`sudo cp /etc/bind/db.abriXX.tech /etc/bind/db.reverse.abriXX.tech`  
Et éditez-le avec l'éditeur de votre choix.  

Le fichier de zone inversée doit ressembler à ceci :  
```sh
;
; BIND data file POUR LA ZONE DE RECHERCHE INVERSEE DE L ABRIXX.TECH
;
$TTL	604800
@	IN	SOA	mail.abriXX.tech. admin.abriXX.tech.localhost. (
			      1		; Serial
			    120		; Refresh
			    360		; Retry
			2419200		; Expire
			 604800 )	; Negative Cache TTL
;
@	IN	NS	mail.abriXX.tech.
XX	IN	PTR	mail.abriXX.tech.
```

Vous remarquerez l'absence d'enregistrement A, AAAA ou encore CNAME. Cela n'existe pas dans une zone inversée. À la place, nous utilisons des enregistrements PTR (pointeur) où l'on indique l'adresse IP de l'hôte (le dernier octet), et à droite, le nom d'hôte.  

Redémarrez maintenant votre service de résolution de noms Bind9 : `systemctl restart bind9`  

>[!IMPORTANT]
> #### ✅ Validation de la phase 3   
>
>- La commande `systemctl status bind9` doit montrer le service activé, sans erreurs.  
>
>- Vérifiez que la syntaxe de votre fichier soit correcte avec la commande `named-checkzone abriXX.tech /etc/bind/db.abriXX.tech`
 > Le résultat devrait être ceci :
>```bash
>named-checkzone abriXX.tech /etc/bind/db.abriXX.tech 
>zone abriXX.tech/IN: loaded serial 1 
>OK
>```
>
>- Même chose pour la résolution de noms inversée, la commande
>```
>named-checkzone 30.20.10.in-addr.arpa /etc/bind/db.reverse.abriXX.tech
>```
  >devrait donner ce résultat :
>   ```
>named-checkzone 30.20.10.in-addr.arpa /etc/bind/db.reverse.abriXX.tech
>zone 30.20.10.in-addr.arpa/IN: loaded serial 1
>OK
>   ```
>
>
>- **Tests de la résolution de noms**
>  
>La commande : `nslookup mail.abriXX.tech`
>doit faire apparaître :
>```
>Server:         127.0.0.1
>Address:        127.0.0.1#53
>
>Name:   mail.abriXX.tech
>Address: 10.20.30.XX
>```
>La commande : `nslookup dns.abrixx.tech`
>doit faire apparaître :
>```
>Server:         127.0.0.1
>Address:        127.0.0.1#53
>
>dns.abriXX.tech  canonical name = mail.abriXX.tech.
>Name:   mail.abriXX.tech
>Address: 10.20.30.XX
>```
>
>
>La commande `nslookup 10.20.30.XX`, pour tester la résolution inversée doit faire apparaître 
>```
>XX.30.20.10.in-addr.arpa        name = mail.abriXX.tech.
>```
>**Note :** la commande `host -t PTR 10.20.30.XX` doit donner un résultat similaire   
>
>Grâce à la configuration mise en place, vous devriez pouvoir également joindre des noms publics. La commande `nslookup debian.org` doit résoudre et afficher plusieurs serveurs tels que (les IP peuvent être différentes) :
>```
>Server:         127.0.0.1
>Address:        127.0.0.1#53
>
>Non-authoritative answer:
>Name:   debian.org
>Address: 151.101.194.132
>Name:   debian.org
>Address: 151.101.130.132
>Name:   debian.org
>Address: 151.101.2.132
>Name:   debian.org
>Address: 151.101.66.132
>Name:   debian.org
>Address: 2a04:4e42:600::644
>Name:   debian.org
>Address: 2a04:4e42:400::644
>Name:   debian.org
>Address: 2a04:4e42::644
>Name:   debian.org
>Address: 2a04:4e42:200::644
>```
>
>Au final, vous devez pouvoir joindre le DNS racine de Vault-tec avec les commandes suivantes :  
>
>`host -t ns vault-tec.tech`
>```
>root@mail:~# host -t ns vault-tec.tech
>vault-tec.tech name server core.vault-tec.tech.
>```
>
>`nslookup dns.vault-tec.tech`
>```
>root@mail:~# nslookup dns.vault-tec.tech
>Server:         127.0.0.1
>Address:        127.0.0.1#53
>
>Non-authoritative answer:
>dns.vault-tec.tech      canonical name = core.vault-tec.tech.
>Name:   core.vault-tec.tech
>Address: 10.20.30.250
>```

**🔮 Documentation et sources :**  
https://bind9.readthedocs.io/en/latest/#  
https://www.it-connect.fr/dns-avec-bind-9/#I_Presentation   




> [!CAUTION]
> **🥤 Il est temps de sauvegarder...**  
> Avant de continuer, faîtes un instantané de votre machine virtuelle (Ctrl+Shift+T)    
> Pour ne pas vous perdre, nommez-le "**Phase 3**"  


___
## 📑 Phase 4 : Installation et configuration de Postfix
____


**Postfix** est un serveur (MTA) SMTP dont la première version date de 1998, qui a pour but de s'occuper de l'envoi et de la réception des emails.  
Postfix écoute sur trois ports différents, chacun ayant un rôle spécifique. 
- Le premier, le port **25/tcp**, est utilisé pour la communication entre serveurs de messagerie — par exemple pour recevoir des messages provenant de serveurs externes ou pour délivrer des e-mails vers d’autres domaines.  
- Les deux autres, **465/tcp** (TLS implicite) et **587/tcp** (STARTTLS), sont réservés aux clients authentifiés, tels que les applications de messagerie ou les appareils mobiles, afin d’envoyer des e-mails de manière sécurisée via notre serveur.  

Installer Postfix : `apt-get install postfix -y`  
- Lors de l’installation, lorsque le programme vous demande de choisir le type de configuration, sélectionnez l’option **Aucune configuration** (no configuration). Cela nous permettra de configurer manuellement Postfix par la suite selon la structure personnalisée de votre serveur de messagerie fournie par Vault-Tec.  

![|400](https://i.ibb.co/Cd7drYd/postfix-installation-no-configuration.png)


La configuration de Postfix est principalement centralisée dans trois fichiers :  
- **/etc/postfix/master.cf** : est le fichier de configuration du programme principal (`master`) de Postfix. Il contient des règles relatives à des protocoles ou des modes de transport du courrier, et les commandes à appliquer pour chacun de ces protocoles.  
- **/etc/postfix/main.cf** : contient la configuration de Postfix proprement dite. Ses options de configuration sont décrites dans la page de manuel de [postconf](http://www.postfix.org/postconf.5.html)  
- **/etc/aliases** : contient les déclarations des redirections des users locaux et autres scripts.  


**Configuration du fichier **main.cf** de Postfix**  

>**Note :** nous allons utiliser la fonctionnalité de **boîtes aux lettres virtuelles** (via le paramètre `virtual_alias_maps`), ce qui signifie que les adresses e-mail ne seront pas liées à des comptes utilisateurs Linux dans `/etc/passwd`.  

Créez ou éditez le fichier `/etc/postfix/main.cf`, puis adaptez la configuration à votre **nom d’hôte** et à votre **nom de domaine**. Les directives suivantes doivent être ajustées en fonction de votre propre environnement.   

Pour plus de simplicité, le fichier a été nettoyé. Seules les lignes utiles ont été conservées :  

```bash
myorigin = /etc/mailname
myhostname = mail.abriXX.tech

smtpd_banner = \$myhostname ESMTP \$mail_name (Debian/GNU)
biff = no

# appending .domain is the MUA's job.
append_dot_mydomain = no

# See http://www.postfix.org/COMPATIBILITY_README.html -- default to 3.6 on
# fresh installs.
compatibility_level = 3.6

# ---- TLS (server side, SMTP port 25) ----
# Opportunistic TLS on SMTP (port 25). This is the right default for MX traffic.
smtpd_tls_security_level=may

# Disable legacy protocols; allow TLSv1.2/1.3.
smtpd_tls_protocols = !SSLv2,!SSLv3,!TLSv1,!TLSv1.1
smtpd_tls_mandatory_protocols = !SSLv2,!SSLv3,!TLSv1,!TLSv1.1

# Small, safe TLS hardening and visibility.
smtpd_tls_loglevel = 1
smtpd_tls_session_cache_database = btree:\${data_directory}/smtpd_scache

smtpd_tls_CAfile = /etc/ssl/cacert.pem
smtpd_tls_cert_file = /etc/ssl/certs/abriXX.tech.crt
smtpd_tls_key_file = /etc/ssl/private/abriXX.tech.key
smtpd_tls_security_level = may
smtp_tls_security_level = may
smtp_tls_CAfile = /etc/ssl/cacert.pem
smtp_tls_CApath = /etc/ssl/certs
smtp_tls_cert_file = /etc/ssl/certs/abriXX.tech.crt
smtp_tls_key_file = /etc/ssl/private/abriXX.tech.key
smtpd_tls_received_header = yes
smtpd_tls_ask_ccert = yes
smtpd_tls_loglevel = 1
tls_random_source = dev:/dev/urandom


# ---- TLS (client side, outbound) -----
smtp_tls_loglevel = 1

# ---- Relay policy ----
# Allow SASL-authenticated users to relay; reject others (prevents open relay).
smtpd_relay_restrictions = permit_sasl_authenticated, reject_unauth_destination

# ---- Local delivery & networking -----
mydestination = \$myhostname, localhost.localdomain, localhost 
relayhost = 
mynetworks = 10.20.30.0/24
mailbox_size_limit = 0
#recipient_delimiter = +
inet_interfaces = all
inet_protocols = all

# ---- Virtual domains & Dovecot LMTP ----
alias_maps = 
alias_database = 
virtual_mailbox_domains = abriXX.tech
virtual_alias_maps = hash:/etc/postfix/virtual
virtual_mailbox_base = /mails/
# IMPORTANT: verify recipients; use a map (hash/sql/ldap) or you'll accept unknown users.
# might be worth activating in the future:
# virtual_mailbox_maps = hash:/etc/postfix/virtual_mailbox
virtual_uid_maps = static:7200
virtual_gid_maps = static:7200
virtual_minimum_uid = 7200

# Hand off mail to Dovecot via LMTP (fast and robust).
virtual_transport = lmtp:unix:private/dovecot-lmtp

# ---- Authentication (SASL via Dovecot) ----
smtpd_sasl_auth_enable = yes
smtpd_sasl_security_options = noanonymous
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_tls_auth_only = yes
smtpd_helo_required = yes


# Hide user enumeration via SMTP VRFY.
disable_vrfy_command = yes


# ---- Misc ----
# ~25 MB per message (reasonable default).
message_size_limit = 25480000
maillog_file = /var/log/postfix.log
maillog_file_permissions = 0644
```

**Quelques explications :**  
La configuration reste basique, nous n'allons modifier que les directives adéquates pour l'adapter à nos besoins.  

Pour qu'un serveur de messagerie fonctionne, il faut que la structure de base soit correcte. Il est nécessaire de configurer au minimum ces variables :  

- `myhostname` : Nom d'hôte complet (FQDN) du serveur (exemple : _myhostname = mail.abriXX.tech_)  
→ Doit correspondre à un enregistrement DNS valide (A/AAAA).  
- `mydomain` : Domaine principal du serveur (si différent de myhostname) exemple : _mydomain = abriXX.tech_   
→ Utilisé pour générer des adresses e-mail par défaut.  
- `myorigin` : Domaine utilisé pour les e-mails sortants (si non spécifié, _myhostname_ ou _$mydomain_ est utilisé) exemple : _myorigin = $mydomain_  
→ Important pour éviter les erreurs de type "Sender address rejected".  
- `inet_interfaces` : Interfaces sur lesquelles Postfix écoute.  
→ Pour écouter sur toutes les interfaces : _inet_interfaces = all_  
→ Pour écouter uniquement sur localhost (ex: relais local) : inet_interfaces = loopback-only (Par défaut, Postfix écoute sur localhost uniquement).  
- `mydestination` : Liste des domaines pour lesquels Postfix accepte les e-mails en local (livraison locale ou relais) exemple : _mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain_ 
- `mynetworks` : Liste des réseaux autorisés à relayer des e-mails sans authentification. Exemple : _mynetworks = 127.0.0.0/8, [::1]/128, 192.168.1.0/24_   
→ Restreignez cette liste pour éviter les relais ouverts.  

Pour les configurations compatibles avec plusieurs domaines, il faut aussi `virtual_alias_domains` et `virtual_alias_maps` pour le configurer. Ainsi, plusieurs domaines peuvent être exploités sur le même serveur sans avoir besoin d'une instance séparée pour chaque domaine. La configuration principale reste la même ; Il faut seulement définir quels domaines sont résolus vers quels utilisateurs système locaux ou adresses externes.  

Vous remarquerez aussi des directives commençant par `smtp_` et `smtpd_`. La différence est importante :  
- **smtp** correspond au processus démon SMTP permettant d'envoyer le courrier électronique.  
- **smtpd** correspond au processus démon SMTP chargé de gérer le courrier entrant et de l'acheminer vers l'emplacement interne approprié  

Cette différence est importante dans la résolution des problèmes qui peuvent survenir dans la réception, le traitement, et l'envoi des emails, via l'exploitation des [fichiers journaux de postfix](https://webhosting.de/fr/analyse-des-logs-postfix-guide-doptimisation-du-fichier-journal-du-serveur-de-messagerie/)  

Les directives débutant par "**smtp_**" concernent le trafic **SMTP sortant**. Les directives débutant par "**smtpd_**" concernent le trafic **SMTP entrant**.    
  
`smtp[d]_tls_protocols` :Chiffrement TLS pour SMTPs non-obligatoire : Désactive le SSLv2 et SSLv3 (obsolètes) et active le TLS    
`smtp[d]_tls_mandatory_protocols` : Chiffrement TLS pour SMTPs obligatoire : Désactive le SSLv2 et SSLv3 (obsolètes) et active le TLS  
  
`smtp[d]_tls_ciphers` : Méthode de cryptographie sécurisées pour SMTPs non-obligatoire  
`smtp[d]_tls_mandatory_ciphers` : Méthode de cryptographie sécurisées pour SMTPs obligatoire  
  
`smtp[d]_tls_security_level`: La valeur may (peut) permet d'activer STARTTLS. Le TLS ne sera pas obligatoire (important : surtout pour le SMTP entrant)  
`tls_high_cipherlist` : Définies les méthodes de cryptographie sécurisées.  
  
`smtpd_tls_cert_file` : Spécifiez le chemin vers la chaine de certification complète de votre certificat SSL (bundle).  
`smtpd_tls_key_file` : Spécifiez le chemin vers la clé privée associée au certificat SSL de votre hôte SMTP que vous avez généré.  
`smtpd_tls_CAfile` : Spécifiez le chemin vers le certificat SSL intermédiaire.  

**pour le moment, nous n'avons pas encore généré nos certificats**  

Les dernières lignes `maillog_file` vous indiquent l'emplacement des fichiers journaux de Postfix.  

D'autres informations détaillées sur la structure du fichier sont consultables [sur ce site](https://webhosting.de/fr/postfix-parametres-guide-astuces-serveur-de-messagerie-configuration-email-securite-maildir/))  


**Configuration du fichier **master.cf** de Postfix**   
le fichier **master.cf** permet de configurer les services actifs de Postfix.  

Voici le fichier tel qu'il doit être configuré :  
```
# ========== Public SMTP (port 25) ==========
smtp      inet  n       -       y       -       1       postscreen
smtpd      pass  -       -       y       -       -       smtpd
dnsblog   unix  -       -       y       -       0       dnsblog
tlsproxy  unix  -       -       y       -       0       tlsproxy
proxymap  unix  -       -       n       -       -       proxymap
# Choose one: enable submission for loopback clients only, or for any client.
#127.0.0.1:submission inet n -   y       -       -       smtpd

# ========== Submission (port 587) ==========
submission inet n       -       y       -       -       smtpd
  -o syslog_name=postfix/submission
  -o smtpd_tls_security_level=encrypt
  -o smtpd_tls_protocols=!SSLv2,!SSLv3,!TLSv1,!TLSv1.1
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_helo_required=yes
  -o milter_macro_daemon_name=ORIGINATING
  -o smtpd_relay_restrictions=permit_sasl_authenticated,reject
  -o smtpd_client_restrictions=

# ========== SMTPS (port 465) ==========
smtps     inet  n       -       y       -       -       smtpd
  -o syslog_name=postfix/smtps
  -o smtpd_tls_wrappermode=yes
  -o smtpd_tls_protocols=!SSLv2,!SSLv3,!TLSv1,!TLSv1.1
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_helo_required=yes
  -o milter_macro_daemon_name=ORIGINATING
  -o smtpd_relay_restrictions=permit_sasl_authenticated,reject
  -o smtpd_client_restrictions=
postlog   unix-dgram n  -       n       -       1       postlogd
tlsmgr    unix  -       -       n       1000?   1       tlsmgr

pickup    unix  n       -       n       60      1       pickup
cleanup   unix  n       -       n       -       0       cleanup
qmgr      unix  n       -       n       300     1       qmgr
#qmgr     unix  n       -       n       300     1       oqmgr
tlsmgr    unix  -       -       n       1000?   1       tlsmgr
rewrite   unix  -       -       n       -       -       trivial-rewrite
bounce    unix  -       -       n       -       0       bounce
defer     unix  -       -       n       -       0       bounce
trace     unix  -       -       n       -       0       bounce
verify    unix  -       -       n       -       1       verify
flush     unix  n       -       n       1000?   0       flush
proxymap  unix  -       -       n       -       -       proxymap
proxywrite unix -       -       n       -       1       proxymap
smtp      unix  -       -       n       -       -       smtp
relay     unix  -       -       n       -       -       smtp
        -o syslog_name=postfix/$service_name
#       -o smtp_helo_timeout=5 -o smtp_connect_timeout=5
showq     unix  n       -       n       -       -       showq
error     unix  -       -       n       -       -       error
retry     unix  -       -       n       -       -       error
discard   unix  -       -       n       -       -       discard
local     unix  -       n       n       -       -       local
virtual   unix  -       n       n       -       -       virtual
lmtp      unix  -       -       n       -       -       lmtp
anvil     unix  -       -       n       -       1       anvil
scache    unix  -       -       n       -       1       scache
postlog   unix-dgram n  -       n       -       1       postlogd

```

**Quelques explications :**  
On peut voir que le fichier contient trois grands groupes :    
- `# ========== Public SMTP (port 25) ==========`   
- `# ========== Submission (port 587) ==========`   
- `# ========== SMTPS (port 465) ==========`   

Pour chacun des groupes, il est possible de configurer les sous services (modules) de Postfix qui devront être utilisés dans le traitement des mails.  

Correspondance des colonnes :  
![colonns](https://i.ibb.co/d4njm3FQ/Pasted-image-20251216125640.png)  

Quelques liens utiles pour mieux comprendre :  
https://postfix.traduc.org/index.php/BASIC_CONFIGURATION_README.html  
https://htyp.org/Postfix/master.cf  



**🏃 Création d'un utilisateur dédié à Postfix**

Cet utilisateur sera propriétaire de tous les répertoires et fichiers de messagerie. Il s'agit d'une mesure de sécurité classique de cloisonnement, pour dédier des comptes de services à certaines applications.  
Utilisez les commandes suivantes :  
```
groupadd -g 7200 vmail
useradd -r -u 7200 -g 7200 -d /mails -m -s /usr/sbin/nologin vmail
```

Et on rajoute notre nom de domaine au fichier **/etc/mailname**  
```
echo "abriXX.tech" > /etc/mailname
```

Redémarrage de Postfix  
```
service postfix restart
```


> [!IMPORTANT]
> #### ✅ Validation de la phase 4  
>
>Vérifiez l'état du service Postfix avec la commande `service postfix status`  
>ne tenez pas compte des avertissements concernant smtpd_use_tls  
>```ne tenez pas compte des avertissements concernant smtpd_use_tls  
>/usr/sbin/postconf: warning: /etc/postfix/main.cf: support for parameter "smtpd_use_tls">  
>```
>
>Vérifiez le journal d'évènement de Postfix :  `tail -f /var/log/postfix.log`  
>
>D'autres sources pour vous aider à débugger si nécessaire :  
>- https://easyengine.io/tutorials/mail/postfix-debugging/  
>- https://www.postfix.org/DEBUG_README.html  



> [!CAUTION]
> **🥤 Il est temps de sauvegarder...**   
> Avant de continuer, faîtes un instantané de votre machine virtuelle (Ctrl+Shift+T)    
> Pour ne pas vous perdre, nommez-le "**Phase 4**"  




____
## 📑 Phase 5 : Installation de Dovecot et configuration des boites mails virtuelles
____


**Dovecot** est un serveur IMAP/POP3 open source, conçu pour permettre aux utilisateurs d'accéder à leurs emails stockés sur un serveur. Il permet à des clients (comme Thunderbird, Outlook...) de récupérer et gérer leurs emails via les protocoles IMAP (synchronisation complète) ou POP3 (téléchargement simple) et prend en charge le stockage des emails (format Maildir ou mbox) et leur indexation pour une recherche rapide.  


Installation de Dovecot  
```
apt-get update && apt-get install dovecot-imapd dovecot-lmtpd dovecot-core dovecot-sieve -y
```

- Lors de l’installation de **Dovecot**, plusieurs fichiers de configuration sont créés par défaut.   

```
ls /etc/dovecot/conf.d/

10-auth.conf	 10-master.conf   15-lda.conf	     20-lmtp.conf	  90-fts.conf		     90-sieve.conf	   auth-oauth2.conf.ext      auth-static.conf.ext
10-logging.conf  10-metrics.conf  15-mailboxes.conf  30-dict-server.conf  90-quota.conf		     auth-deny.conf.ext    auth-passwdfile.conf.ext  auth-system.conf.ext
10-mail.conf	 10-ssl.conf	  20-imap.conf	     90-acl.conf	  90-sieve-extprograms.conf  auth-master.conf.ext  auth-sql.conf.ext
```

- Pour rendre la configuration plus claire et plus facile à maintenir, vous pouvez supprimer ces fichiers par défaut et créer un seul fichier de configuration centralisant tous les paramètres nécessaires.   
```
rm /etc/dovecot/conf.d/*
```

- Créez ensuite le fichier principal de configuration à l’emplacement `/etc/dovecot/conf.d/dovecot.conf` :  

```
#/etc/dovecot/conf.d/10-ssl.conf
ssl = yes
# Preferred permissions: root:root 0444
ssl_server_cert_file = /etc/dovecot/private/dovecot.pem
# Preferred permissions: root:root 0400
ssl_server_key_file = /etc/dovecot/private/dovecot.key

ssl_server_dh_file = /usr/share/dovecot/dh.pem

ssl_min_protocol = TLSv1.2
ssl_server_prefer_ciphers = server
auth_allow_cleartext = no

protocols = lmtp imap

service lmtp {
        unix_listener /var/spool/postfix/private/dovecot-lmtp {
                mode = 0600
                user  = postfix
                group = postfix
        }
}

listen = *
service imap-login {
        inet_listener imaps {
                port = 993
        }
}

#Authentication postfix :
service auth {
  unix_listener /var/spool/postfix/private/auth {
    mode = 0666
    user = postfix
    group = postfix
  }
}

#/etc/dovecot/conf.d/auth-passwdfile.conf.ext
passdb passwd-file {
        driver = passwd-file
        passwd_file_path = /etc/dovecot/passwd
        auth_username_format = %{user | username}
}

userdb passwd-file {
        driver = passwd-file
        auth_username_format = %{user | username}
        passwd_file_path = /etc/dovecot/passwd
}

#sieve
protocol lmtp {
  mail_plugins = sieve
}
sieve_script personal {
  path = ~/.dovecot.sieve
}

#/etc/dovecot/conf.d/10-mail.conf
mail_driver = maildir
mail_home = /mails/%{user | domain}/%{user | username}
mail_path = %{home}/Maildir
mail_uid = vmail
mail_gid = vmail

# To further reduce iops on the metacache volume when using zlib or mail_crypt; point the dovecot temp directory to a tmpfs volume. Source : https://doc.dovecot.org/configuration_manual/os/
mail_temp_dir = /dev/shm/
```


- Créez le répertoire principal `/mails/abriXX.tech` destiné à stocker toutes les boîtes aux lettres virtuelles, puis appliquez les bons droits d’accès :     

```
root@debian:~# mkdir -p /mails/abriXX.tech
root@debian:~# chown -R vmail:vmail /mails/abriXX.tech
```


- Créez la structure des boites mails qui sera utilisée par Dovecot (ici, nous préparons pour notre utilisateur **superviseur**):   
```
install -d -m 700 -o vmail -g vmail /mails/abriXX.tech/superviseur
sudo -u vmail maildirmake.dovecot /mails/abriXX.tech/superviseur/Maildir
sudo -u vmail maildirmake.dovecot /mails/abriXX.tech/superviseur/Maildir/.Drafts
sudo -u vmail maildirmake.dovecot /mails/abriXX.tech/superviseur/Maildir/.Sent
sudo -u vmail maildirmake.dovecot /mails/abriXX.tech/superviseur/Maildir/.Trash
sudo -u vmail maildirmake.dovecot /mails/abriXX.tech/superviseur/Maildir/.Junk
```

**👮 Création de notre utilisateur "superviseur"**  
- Créez le fichier `/etc/dovecot/passwd`, qui contiendra les informations d’authentification des utilisateurs :  

```
touch /etc/dovecot/passwd
```

- Appliquez ensuite les bonnes **permissions** afin de sécuriser ce fichier :  

```
chown root:dovecot /etc/dovecot/passwd
chmod 640 /etc/dovecot/passwd
```


Nous devons d’abord générer un mot de passe chiffré pour notre utilisateur de messagerie. Pour cela, nous allons utiliser la commande `doveadm`, un outil en ligne de commande fourni avec **Dovecot** qui permet d'administrer et de gérer les comptes utilisateurs, les boîtes aux lettres, et les configurations de Dovecot de manière centralisée.  
Nous allons générer un mot de passe chiffré que nous ajouterons ensuite au fichier `/etc/dovecot/passwd` qui sera la base de données de nos utilisateurs.  

💡 **Remarque :** l’algorithme de hachage **ARGON2ID** est plus sécurisé que **SHA512-CRYPT**. Cependant, si votre système ne prend pas en charge Argon2, vous pouvez utiliser `doveadm pw -s SHA512-CRYPT` sans crainte — cette méthode offre déjà une excellente protection.

- Utilisez la commande `doveadm pw` pour générer le hachage de votre mot de passe (évitez d’utiliser un exemple aussi faible que le mien 😉), puis copiez le **hachage** obtenu :  

```
doveadm pw -s ARGON2ID

Enter new password:  MonSuperMotDePasse
Retype new password:   MonSuperMotDePasse
{ARGON2ID}$argon2id$v=19$m=65536,t=3,p=1$4IPe7Nj3kTZJ54f5sKnc0Q$1rIsKMMkz5wOeuIWZmHmk+aUBBvtiBAZTFtckKKsnfg[...]
```
Conservez bien votre mot de passe, vous en aurez besoin au moment de la configuration de votre client de messagerie Thunderbird  


Modifiez le fichier `/etc/dovecot/passwd` et ajoutez la ligne suivante pour créer l’utilisateur `superviseur@abriXX.tech` :  

```
superviseur:{ARGON2ID}$argon2id$v=19$m=65536,t=3,p=1$4IPe7Nj3kTZJ54f5sKnc0Q$1rIsKMMkz5wOeuIWZmHmk+aUBBvtiBAZTFtckKKsnfg::::::
```

Vous remarquerez les `::::::` après le mot de passe chiffré. Ces champs sont optionnels, mais voici ce que chacun représente et comment les utiliser :   

* **username** : le nom d’utilisateur — dans cet exemple, `superviseur`.  
* **{ARGON2ID}$argon2id** : le hachage du mot de passe généré avec la commande `doveadm pw`.  
* **UID:GID** : (optionnel) les identifiants utilisateur et groupe Unix. Comme nous utilisons un système de messagerie virtuelle, nous pouvons définir `7200:7200`.  
* **home** : (optionnel) le chemin vers la boîte mail de l’utilisateur, par exemple `/mails/abriXX.tech/superviseur`.  
* **shell** : (optionnel) définit le shell de l’utilisateur, si nécessaire.  
* **extra_fields** : (optionnel) permet d’ajouter des paramètres supplémentaires, tels que des quotas. Exemple : `userdb_mail=maildir:/mails/%d/%n, userdb_quota_rule=*:storage=5G`.  

**❗ Attention :** les champs sont optionnels, mais les `::::::` sont eux, obligatoires !  

- Créez le fichier `/etc/postfix/virtual` pour définir les alias de messagerie :  

```
root                    superviseur@abriXX.tech
admin@abriXX.tech       superviseur@abriXX.tech
dmarc-reports@abriXX.tech    superviseur@abriXX.tech
dmarc-fails@abriXX.tech      superviseur@abriXX.tech
```
Les **alias de messagerie** permettent de rediriger les emails envoyés à une adresse vers une ou plusieurs autres boîtes, **sans créer de compte utilisateur dédié**. Cela permet de simplifier la gestion des adresses et de masquer les adresses réelles  (typiquement, les mails envoyés à l'adresse postmaster@abriXX.tech peuvent être transférés automatiquement à superviseur@abriXX.tech )  

Dans le cas présent, les messages internes destinés à l'utilisateur **root** seront envoyés à **superviseur@abriXX.tech**.   
Les mails envoyés à **admin@abriXX.tech**, **dmarc-reports@abriXX.tech** et **dmarc-fails@abriXX.tech** seront envoyés également à **superviseur@abriXX.tech**.   

- Appliquer la nouvelle configuration avec la commande :  
```
postmap /etc/postfix/virtual
```

- Redémarrez maintenant le service Dovecot  
```
systemctl restart dovecot.service
```

>[!IMPORTANT]
> #### ✅ Validation de la phase 5  
>
>Vérifiez le statut du service Dovecot pour vous assurer qu'il n'y a pas d'erreur : `systemctl status dovecot.service`  
>
>Le reste de la vérification s'effectuera au moment de la configuration du client de messagerie Thunderbird.  


> [!CAUTION]
> **🥤 Il est temps de sauvegarder...**   
> Avant de continuer, faîtes un instantané de votre machine virtuelle (Ctrl+Shift+T)  
> Pour ne pas vous perdre, nommez-le "**Phase 5**"  




_______
## 📑 Phase 6 : Configuration d'un certificat auto-signé pour activer le chiffrement dans Postfix
_______

Première phase dans la sécurité des échanges, la mise en place du chiffrement grâce à un certificat TLS est indispensable pour assurer l'intégrité et la confidentialité. Pour l'exercice, nous utiliserons un certificat auto-signé que nous allons générer. Nous serons aussi notre propre autorité de certification (CA). Nous verrons quelques alertes de sécurité s'afficher dans notre client de messagerie, mais cela n'entravera en rien l'accès à la messagerie.  

- Commençons par générer une clé privée de 2048 bits  
  A chaque fois, nous aurons besoin de choisir une passphrase. Je vous conseille de prendre quelque chose de simple car vous devrez la réécrire plusieurs fois (exemple : 1234)   
```
openssl genrsa -des3 -out /etc/ssl/private/abriXX.tech.key 2048
```

- Nous générons maintenant **une demande** de signature de certificat à partir de notre clé privée  
  _.csr correspond à Certificate Signing Request_
```
openssl req -new -key /etc/ssl/private/abriXX.tech.key -out /etc/ssl/certs/abriXX.tech.csr -subj "/C=FR/ST=BRETAGNE/L=VANNES/CN=mail/emailAddress=admin@abriXX.tech"
```

- Générons maintenant **un certificat** x509 SSL/TLS auto-signé  
  _.crt pour Certificate_
```
openssl x509 -req -days 365 -in /etc/ssl/certs/abriXX.tech.csr -signkey /etc/ssl/private/abriXX.tech.key -out /etc/ssl/certs/abriXX.tech.crt
```


- Regénérons notre clé privée pour l'intégrer dans Postfix  
  Enlever la passphrase d’une clé privée est **nécessaire** pour intégrer cette clé dans Postfix, car le service doit pouvoir démarrer **automatiquement** sans intervention manuelle. La commande `openssl rsa -in ... -out ...` permet de créer une copie **sans passphrase** de la clé privée.  
```
openssl rsa -in /etc/ssl/private/abriXX.tech.key -out /etc/ssl/private/abriXX.tech.key.nopass
```

- Et on remplace notre clé par la version sans passphrase   
```
mv /etc/ssl/private/abriXX.tech.key.nopass /etc/ssl/private/abriXX.tech.key
```

- Nous allons créer notre propre autorité de certification  
```
openssl req -new -x509 -extensions v3_ca -keyout /etc/ssl/cakey.pem -out /etc/ssl/cacert.pem -days 3650 -subj "/C=FR/ST=BRETAGNE/L=VANNES/CN=mail/emailAddress=superviseur@abriXX.tech"
```


- Sécurisons maintenant nos fichiers en appliquant les droits nécessaires  
```
chmod 600 /etc/ssl/private/abriXX.tech.key
chown root:root /etc/ssl/private/abriXX.tech.key
```

- Et on redémarre le service Postfix  
```
systemctl restart postfix.service
```



>[!IMPORTANT]
> #### ✅ Validation de la phase 6  
>
>Affichez le contenu 
>- de la demande de signature : `cat /etc/ssl/certs/abriXX.tech.csr`  
>- du certificat : `cat /etc/ssl/certs/abriXX.tech.crt`  
>- du certificat racine de votre autorité de certification : `cat /etc/ssl/cacert.pem`  
>
>Vérifiez les droits sur vos fichiers de clés : `ls -lia /etc/ssl/private/abriXX.tech.key`  
>
>Affichez le statut de Postfix pour voir si aucune erreur n'est remontée : `systemctl status postfix.service`   

> [!CAUTION]
> **🥤 Il est temps de sauvegarder...**  
> Avant de continuer, faîtes un instantané de votre machine virtuelle (Ctrl+Shift+T)   
> Pour ne pas vous perdre, nommez-le "**Phase 6**"  






____
## 📑 Phase 7 : Configuration du client de messagerie Thunderbird et envoi des premiers mails  
_____


Ouvrez **Thunderbird** depuis votre dash (déjà installé sur votre machine virtuelle)  

Voici la configuration a appliquer pour vous connecter à votre serveur :  
``` 
Your full name / votre nom complet : **Superviseur AbriXX**  
Email address / votre adresse email : superviseur@abriXX.tech  
Password / mot de passe : le mot de passe que vous avez choisi à l'étape 5 avec la commande doveadm  

Cliquez ensuite sur **Configure manually / Configuration manuelle**  

##### INCOMING SERVER / SERVEUR ENTRANT  
- Protocol/Protocole : **IMAP**  
- Hostname / Nom d'hôte : **mail.abriXX.tech**  
- Port : **993**  
- Connection security / Sécurité de la connexion : **SSL/TLS**  
- Authentication method / Méthode d'authentification : **Normal password**  
- Username / Nom d'utilisateur : superviseur@abriXX.tech  

##### OUTGOING SERVER / SERVEUR SORTANT  
- Hostname / Nom d'hôte : **mail.abriXX.tech**  
- Port : **587**  
- Connection security / Sécurité de la connexion : **STARTTLS**  
- Authentication method / Méthode d'authentification : **Normal password**  
- Username / Nom d'utilisateur : superviseur@abriXX.tech  

 **NE CLIQUEZ PAS SUR LE BOUTON** Re-test  
 **Done / Terminer**  
```


Ce message s'affichera :
![5139](https://i.ibb.co/FLrGjyww/Pasted-image-20251204125139.png)

C'est tout à fait normal : Thunderbird nous informe que le certificat que nous utilisons pour chiffrer nos communications est auto-signé.   
Cliquez sur **OK** et **confirmez l'exception de sécurité**  
![0842](https://i.ibb.co/cc473612/Pasted-image-20251203150842.png)


>[!IMPORTANT]
> #### ✅ Validation de la phase 7  
>
>Envoyez-vous un mail (de votre abri vers votre abri) pour vous assurer que votre serveur fonctionne correctement en local.  
>Envoyez vos premiers mails vers `superviseur@vault-tec.tech` et vérifiez la bonne réception en ouvrant la boite mail de _superviseur@vault-tec.tech_ depuis la vm de core.vault-tec.tech. (vous pouvez aussi configurer depuis votre VM AbriXX le compte mail de superviseur@vault-tec.tech, le mot de passe est `supersuperviseur` et le serveur de mail est `core.vault-tec.tech`).          


_______
## 📑 Phase 8 : Configurer le SPF (_Sender Policy Framework_)
________

> [!NOTE]
> **Rappel du cours...**  
> Le **SPF** est un protocole d’authentification des emails qui permet de **vérifier qu’un serveur SMTP est autorisé à envoyer des emails pour un domaine donné**. Il permet de lutter contre l’**usurpation d’identité (spoofing)** en publiant dans le **DNS** une liste des serveurs IP autorisés à envoyer des emails pour ce domaine.  

**C'est donc dans le DNS (et Bind9) que la majorité de la configuration va s'effectuer**  

Commençons par construire notre enregistrement SPF. Son format général est le suivant :  
```
nom_de_domaine.  IN  TXT  "v=spf1 [mécanismes] [modificateurs]"
```
**Notre politique :**
Nous souhaitons recevoir les e-mails provenant de d'autres entités (d'autres abris), et permettre une livraison des mails même considérés comme suspects.  

**Composants principaux :**

**v=spf1** _(obligatoire)_
Indique qu'il s'agit d'une version SPF (toujours spf1).  

**Mécanismes (autorisations/restrictions)**  
    - **ip4:** ou **ip6:** → Autorise une IP ou un réseau spécifique. Exemple : ip4:192.0.2.0/24  
    - **mx** → Autorise les serveurs listés dans les enregistrements MX du domaine.  
    - **a** → Autorise les adresses IP associées au nom de domaine (enregistrement A).  
    - **include:** → Inclut la politique SPF d'un autre domaine. Exemple : include:_spf.google.com  
    - **exists:** → Vérifie si un nom de domaine existe (peu utilisé).  
    - **all** → Correspond à toutes les adresses IP (généralement utilisé avec un qualificateur).  

**Qualificateurs (optionnels, par défaut +)**      
    - **+** (Pass) → Autorise explicitement.  
    - **-** (Fail) → Rejette explicitement.  
    - **~** (SoftFail) → Marque comme suspect mais n'empêche pas la livraison.  
    - **?** (Neutral) → Aucune position.  
 
 **Modificateurs (optionnels)**  
    - **redirect=** → Redirige vers un autre enregistrement SPF. Exemple : redirect=_spf.example.com  
    - **exp=** → Message d'explication en cas d'échec (peu utilisé).  



Pour votre serveur, l'enregistrement sera :  
```
@	IN	TXT	"v=spf1 mx include:mail.abriXX.tech ip4:10.20.30.XX ~all"
```

vous devez l'inclure dans votre fichier de zone dans Bind9 : `/etc/bind/db.abriXX.tech`  

**Pensez à incrémenter le serial de votre fichier de zone !**  

Redémarrez Bind9 : `systemctl restart bind9`  

Forcez la synchronisation des DNS en effectuant manuellement un transfert de zone entre les serveurs DNS : `rndc retransfer vault-tec.tech`  

Affichez le statut du service Bind9 pour voir si le transfert s'est bien effectué : `systemctl status bind9`  


**📬 Intégration dans Postfix**

Pour appliquer la configuration, l'installation d'un package est nécessaire.  

>[!NOTE]
>**postfix-policyd-spf** est un **module de politique (policyd) pour Postfix** qui permet d'intégrer la **vérification SPF (Sender Policy Framework)** directement dans le serveur de messagerie. Il agit comme un filtre pour rejeter ou marquer les e-mails dont l'adresse IP source ne correspond pas à la politique SPF du domaine expéditeur.  
>
>Il en existe deux versions : une version Python (_postfix-policyd-spf-python_) et une version Perl (postfix-policyd-spf-perl). La seule différence réside dans le fait que la version Python est minutieusement paramétrable. La version Perl est prête et ne nécessite qu'un module déjà prêt pour la majorité des cas d'usage. **C'est la version Perl que nous utiliserons dans ce TP** (pour éviter les désagréments dus à l'environnement Python)  

Installez le package avec la commande : `apt install postfix-policyd-spf-perl -y`  

Ensuite, activez les modules de dépendance avec la commande suivante : `cpan install Mail::SPF NetAddr::IP Sys::Hostname::Long`  
Cette commande est utilisée pour installer des modules Perl nécessaires à l'utilisation de **postfix-policyd-spf** (version Perl)  

**Mail::SPF** est l'implémentation Perl de la vérification SPF (_Sender Policy Framework_) qui vérifie si une adresse IP est autorisée à envoyer des e-mails pour un domaine donné, interroge les enregistrements SPF dans le DNS et gère les mécanismes SPF (ip4, ip6, mx, a, include, etc.).  
**NetAddr::IP** sert à la manipulation et la validation des adresses IP et des plages réseau. Il convertit les adresses IP en objets manipulables et vérifie si une adresse IP est valide (en fonction de sa plage réseau)  
**Sys::Hostname::Long** quant à lui récupère le nom de domaine complet (FQDN) de l'hôte, et permet les vérifications SPF locales. Il peut être utile pour personnaliser les logs ou les règles de politique.  

Nous ne personnaliserons pas plus les configurations de ces modules. Ils sont déjà prêts à l'usage avec leur configuration par défaut, ce qui est suffisant pour le TP.  


Pour finir, nous allons copier les fichiers du package directement dans le dossier des librairies de Postfix afin de lui fournir les données nécessaires  
Pour cela, utilisez les commandes suivantes :  
```bash
wget https://raw.githubusercontent.com/AndromedaTech-Formation/MESSEC01/main/Ressources/postfix-policyd-spf-perl-2.010.tar.gz -P /tmp
tar xvfz /tmp/postfix-policyd-spf-perl-2.010.tar.gz -C /tmp
cp /tmp/postfix-policyd-spf-perl-2.010/postfix-policyd-spf-perl /usr/lib/postfix/postfix-policyd-spf-perl
```

Occupons-nous de Postfix. Il faut ajouter certains éléments à la configuration de Postfix pour qu'il prenne ces nouveaux éléments.  
D'abord, dans le fichier de configuration principal **master.cf**, situé dans _/etc/postfix/_  
Rajoutez ces lignes en bas du fichier :  
```
policyd-spf  unix  -       n       n       -       0       spawn
     user=policyd-spf argv=/usr/lib/postfix/postfix-policyd-spf-perl
```
Attention : les espaces au début de la seconde ligne sont importants. **Conservez-les !**  


Maintenant, dans la configuration de Postfix dans le fichier **main.cf**, situé dans _/etc/postfix/_ , ajoutez les lignes suivantes :  
```
policyd-spf_time_limit = 3600
smtpd_recipient_restrictions =
   permit_sasl_authenticated,
   reject_unauth_destination,
   check_policy_service unix:private/policyd-spf
```
Cette configuration par défaut permet à Postfix de prendre en charge le module **policyd-spf** afin d'appliquer une politique de filtrage (_check_policy_)  

En détail, cela donne :  
* **policyd-spf_time_limit = 3600** : Définit le **délai maximal** (en secondes) pour que le service policyd-spf réponde à une requête (par défaut, 3600 secondes soit 1 heure. Cela empêche que le serveur Postfix ne reste bloqué indéfiniment en attendant une réponse de policyd-spf. C'est utile si le serveur DNS est lent ou si policyd-spf doit effectuer de nombreuses requêtes DNS.  
* **smtpd_recipient_restrictions** : Définit une liste de restrictions appliquées aux destinataires des e-mails. Cela permet de contrôler qui peut recevoir des e-mails sur le serveur et de rejeter ou d'accepter des e-mails en fonction de critères spécifiques.  
L'argument **permit_mynetworks** existant dans la configuration par défaut est volontairement supprimé afin de forcer le serveur à utiliser les règles SPF avec des serveurs appartenant au même réseau (Pour le TP, nous sommes sur le même réseau, ce qui n'aurait aucun effet)  
* **permit_sasl_authenticated** : Autorise les utilisateurs authentifiés via SASL (Simple Authentication and Security Layer) à recevoir des e-mails. Cela permet aux utilisateurs connectés (ex: via une application de messagerie) de recevoir des e-mails sans restrictions supplémentaires. SASL est souvent utilisé pour les comptes locaux ou les utilisateurs autorisés.  
* **reject_unauth_destination** : Rejette les e-mails dont le **destinataire n'est pas local** (non géré par le serveur Postfix). Cela empêche le serveur de devenir un relais ouvert (spam relay). Ainsi, seuls les domaines configurés dans _mydestination_ ou _virtual_mailbox_domains_ peuvent recevoir des e-mails.  
* **check_policy_service unix:private/policyd-spf** : Vérifie les e-mails via le service policyd-spf. Permet d'appliquer les règles SPF pour rejeter ou marquer les e-mails suspects et intègre la vérification SPF dans le flux de traitement des e-mails.  

Réferez-vous aux ressources suivantes pour plus d'informations :  
- [Documentation Postfix : policyd-spf_time_limit](http://www.postfix.org/postconf.5.html#policyd-spf_time_limit)
- [Documentation Postfix : smtpd_recipient_restrictions](http://www.postfix.org/postconf.5.html#smtpd_recipient_restrictions)
- [Documentation Postfix : check_policy_service](http://www.postfix.org/postconf.5.html#check_policy_service)


Redémarrez enfin Postfix : `systemctl restart postfix`  


>[!IMPORTANT]
> #### ✅ Validation de la phase 8  
>
>Vérifiez si l'enregistrement SPF du domaine Vault-tec.tech apparaît bien, avec les commandes :   
>	`host -t txt vault-tec.tech`   
>	`dig vault-tec.tech txt +short`   
>
>Vérifiez si votre enregistrement a bien été publié sur votre serveur local avec les commandes :   
>	`host -t txt abriXX.tech`   
>	`dig abriXX.tech txt +short`   
>	
>	Ces commandes devraient vous répondre l'exact enregistrement que vous venez d'enregistrer dans votre fichier de zone.   
>	   
>	Concernant Postfix   
>	La commande `id policyd-spf`  affichera les informations concernant l'utilisateur **policyd-spf** dédié au service SPF local. Cet utilisateur doit exister.   
>	
>	Vérifiez le statut des services **Bind9** (`systemctl status bind9`) et **Postfix** (`systemctl status postfix`) pour vous assurer qu'aucune erreur n'est présente dans les logs.   

> [!CAUTION]
> **🥤 Il est temps de sauvegarder...**  
> Avant de continuer, faîtes un instantané de votre machine virtuelle (Ctrl+Shift+T)    
> Pour ne pas vous perdre, nommez-le "**Phase 8**"   






_______
## 📑 Phase 9 : Configurer DKIM (_DomainKeys Identified Mail_)
________

> [!NOTE]  
> **Rappel du cours...**  
> **DKIM (DomainKeys Identified Mail)** est une méthode d'authentification des e-mails qui permet aux destinataires de vérifier que les messages qu'ils reçoivent n'ont pas été altérés en transit et qu'ils proviennent bien du domaine qu'ils prétendent représenter. Pour cela, ce protocole utilise une signature numérique générée à partir d'une clé privée qui sera ajoutée à l'en-tête de l'email et la clé publique publiée dans les enregistrements DNS sera accessible par le destinataire.  


Quelques ressources supplémentaires :  
- [RFC 6376 (DKIM)](https://tools.ietf.org/html/rfc6376)
- [Documentation OpenDKIM](https://opendkim.org/)
- [Guide DKIM par Postfix](http://www.postfix.org/DKIM_README.html)


Commençons par installer les packages d'OpenDKIM pour Debian  
```
apt install opendkim opendkim-tools -y
```

L'installation du package va créer un utilisateur **opendkim** qui devra être le seul à accéder à la configuration mais également à la clé privée, pour assurer la confidentialité.  
La clé sera de _1024 bits_, stockée dans _/etc/dkimkeys_ pour votre domaine dont le sélecteur sera nommé _default_

```
sudo -u opendkim opendkim-genkey -b 1024 -D /etc/dkimkeys -d abriXX.tech -s default
```


Dans le dossier _/etc/dkimkeys/_, vous retrouverez deux fichiers :  
- **default.private** qui est votre clé privée
- **default.txt** qui est votre clé publique

Il est important de limiter les droits sur la clé privée. Nous avons déjà créé la clé avec l'utilisateur opendkim dédié, rajoutons les droits pour en limiter la lecture, y compris pour root :  
```
chmod 600 /etc/dkimkeys/default.private
```

Vérifiez alors les permissions :  
```
ls -la /etc/dkimkeys/default.private

# La sortie doit ressembler à ceci :  
-rw------- 1 opendkim opendkim 1675 déc.  18 10:00 /etc/dkimkeys/default.private
```

Voyons maintenant la clé publique contenue dans le fichier _/etc/dkimkeys/default.txt_  
```
cat /etc/dkimkeys/default.txt
```

La clé a été disposée dans un format d'enregistrement DNS prêt à l'emploi. Nous allons intégrer ce fichier directement dans notre fichier de zone DNS.  
```
# Copie du fichier de sélecteur "default.txt" vers le dossier de travail de Bind (/etc/bind/)
cp /etc/dkimkeys/default.txt /etc/bind/default.txt

# Ajout du fichier de sélecteur "default.txt" dans le fichier de zone DNS en utilisant une balise "Include" qui permet d'inclure le fichier directement dans le fichier de zone
echo "\$INCLUDE /etc/bind/default.txt" >> /etc/bind/db.abriXX.tech

# ajout des droits pour autoriser Bind à accéder au fichier du sélecteur
chown bind:bind /etc/bind/default.txt
```

Passons maintenant à la configuration, elle s'effectue via le fichier de configuration d'OpenDKIM situé dans _/etc/opendkim.conf_
Voici le contenu du fichier :
```
Syslog                  yes
SyslogSuccess           yes
Canonicalization        relaxed/simple
OversignHeaders         From
Domain                  abriXX.tech
Selector                default
KeyFile                 /etc/dkimkeys/default.private
Socket                  local:/var/spool/postfix/opendkim/opendkim.sock
UserID                  opendkim
UMask                   007
PidFile                 /run/opendkim/opendkim.pid
#TrustAnchorFile         /usr/share/dns/root.key
Nameservers 127.0.0.1
```

> [!NOTE]
> **Quelques explications**  
> La mise en commentaire de la variable _TrustAnchorFile_ permet de bypasser la vérification par le DNS autoritaire (les DNS racine ou les TLD)      
la variable _Nameservers_ force OpenDKIM a utiliser le serveur local pour vérifier la signature    


Dernière partie, nous devons ajouter à la configuration de Postfix les éléments pour prendre en compte DKIM. Pour cela, nous devons ajouter à _/etc/postfix/main.cf_ les lignes suivantes :  
```bash
# ---- DKIM via milter ----
milter_default_action = accept
milter_protocol = 6
smtpd_milters = local:opendkim/opendkim.sock
non_smtpd_milters = $smtpd_milters
```

Explications :  
- **milter_default_action = accept** : Définit l'action par défaut à prendre si le Milter (OpenDKIM) ne répond pas ou si une erreur se produit.
- **milter_protocol = 6** : Spécifie la version du protocole Milter à utiliser (Utilise la version 6 du protocole Milter, qui est la plus récente et la plus stable).  
- **smtpd_milters = local:opendkim/opendkim.sock** : Définit les Milters à utiliser pour les connexions SMTP (e-mails entrants/sortants), en spécifiant un socket local (opendkim.sock) pour communiquer avec OpenDKIM.  
- **non_smtpd_milters = $smtpd_milters** : Définit les Milters à utiliser pour les connexions non-SMTP (ex: e-mails locaux). Assure que les e-mails locaux (ex: envoyés via sendmail) sont également signés par OpenDKIM.  


On ajoute le socks d'écoute d'OpenDKIM pour Postfix :  
```bash
install -d -m 770 -o opendkim -g opendkim /var/spool/postfix/opendkim/
# et on ajoute les droits de groupe permettant à Postfix d'utiliser les ressources d'OpenDKIM
usermod -aG opendkim postfix
```

On n'oublie pas d'incrémenter le _serial_ dans le fichier de zone Bind9 
La commande suivante va incrémenter automatiquement le _serial_ dans votre fichier de zone    
```bash
awk 'NR==6 { sub(/[0-9]+/, $0+1) } { print }' /etc/bind/db.abriXX.tech > /tmp/db && mv /tmp/db /etc/bind/db.abriXX.tech
```


Liens supplémentaires :  
- [Documentation Postfix : Milter](http://www.postfix.org/MILTER_README.html)
- [Documentation OpenDKIM : Intégration avec Postfix](https://opendkim.org/opendkim.conf.5.html#Milter)


Et on redémarre les services Postfix, OpenDKIM et Bind9 :  
```
systemctl restart postfix opendkim bind9
```





>[!IMPORTANT]
> #### ✅ Validation de la phase 9
>
> Commencez par vérifier si chacun des trois services redémarrés sont bien activé et fonctionnels : `systemctl status postfix opendkim bind9`
>
> Vérification de la validité de la clé DKIM via la commande opendkim-testkey : `opendkim-testkey -d abriXX.tech -s default -vvv`   
> Vous devriez obtenir le résultat suivant :   
> ```
> opendkim-testkey: using default configfile /etc/opendkim.conf   
> opendkim-testkey: checking key 'default.\_domainkey.abriXX.tech'   
> opendkim-testkey: key not secure   
> opendkim-testkey: **key OK**   
> ```
>
> Le message "key not secure" est normal : nous n'avons pas implémenté DNSSEC. La commande opendkim-testkey effectue d'abord un test en utilisant DNSSEC puis en DNS "classique".   
>    
> Vous pouvez faire apparaître le résultat d'une demande des enregistrements DNS de type texte sur votre domaine : `dig TXT default._domainkey.abriXX.tech +short`   
>
>   
> Vérifiez également si les enregistrements TXT DNS du domaine principal Vault-tec.tech sont bien joignables :     
> Test de la clé DKIM : `opendkim-testkey -d vault-tec.tech -s default -vvv`     
> Affichage des enregistrements DNS : `dig TXT default._domainkey.vault-tec.tech +short`     
>   
> Vérifiez si la configuration de Postfix est valide avec la commande `postfix check`  


> [!CAUTION]
> **🥤 Il est temps de sauvegarder...**   
> Avant de continuer, faîtes un instantané de votre machine virtuelle (Ctrl+Shift+T)   
> Pour ne pas vous perdre, nommez-le "**Phase 9**"   






_______
## 📑 Phase 10 : Configurer DMARC (_Domain-based Message Authentication, Reporting & Conformance_)
________

> [!NOTE]
> **Rappel du cours...**  
> **DMARC** est un protocole qui s'appuie sur SPF et DKIM pour authentifier les e-mails, définir une politique (_p=_) pour les e-mails échouant l'authentification (_ex: reject, quarantine, none_) et permet aux propriétaires de domaines de recevoir des rapports (_rua=_, _ruf=_) sur les tentatives d'usurpation.  

Comme pour les protocoles précédents, c'est dans le DNS (et Bind9) que la majorité de la configuration va s'effectuer  

Commençons par construire notre enregistrement DMARC en fonction de nos attentes. Son format général est le suivant :  
```
_v.dmarc.example.com. IN TXT "v=DMARC1; p=none; rua=mailto:dmarc-reports@example.com; ruf=mailto:dmarc-failures@example.com; pct=100; adkim=r; aspf=r"
```

Un enregistrement DMARC est composé de **paires clé-valeur** séparées par des points-virgules (;).   
Voici les balises les plus importantes :  
**1. Balises obligatoires**  
| **Balise** | **Valeur possible**          | **Description**                                              | **Exemple**  |
| ---------- | ---------------------------- | ------------------------------------------------------------ | ------------ |
| v          | DMARC1 (version obligatoire) | Version du protocole DMARC. **Doit toujours être présente.** | v=DMARC1     |
| p          | none \| quarantine \| reject | Politique à appliquer si SPF **ou** DKIM échoue.             | p=quarantine |

---

**2. Balises recommandées**  
|**Balise**|**Valeur possible**|**Description**|**Exemple**|
|---|---|---|---|
|rua|mailto:adresse@domaine.com|Adresse email pour recevoir des **rapports agrégés** (XML) sur les activités DMARC.|rua=mailto:reports@example.com|
|ruf|mailto:adresse@domaine.com|Adresse email pour recevoir des **rapports forensiques** (détails sur les échecs).|ruf=mailto:failures@example.com|
|pct|0 à 100 (par défaut : 100)|Pourcentage d'emails soumis à la politique p. Utile pour un déploiement progressif.|pct=50|
|adkim|r (relâché) \| s (strict)|Alignement DKIM : r (domaine parent acceptable) ou s (domaine exact requis).|adkim=r|
|aspf|r (relâché) \| s (strict)|Alignement SPF : r (domaine parent acceptable) ou s (domaine exact requis).|aspf=r|

Nous souhaitons construire notre enregistrement afin de bien recevoir les emails, mais de considérer ceux qui ne répondent pas à la politique SPF et DKIM comme du spam   

Voici l'enregistrement attendu :  
```
_dmarc.abriXX.tech. IN TXT "v=DMARC1; p=quarantine; rua=mailto:dmarc-reports@abriXX.tech; ruf=mailto:dmarc-fails@abriXX.tech; adkim=r; aspf=r"
```

 Explication des balises :  
- **v=DMARC1** : Version du protocole DMARC.  
- **p=quarantine** : Les emails échouant SPF ou DKIM seront mis en quarantaine (marqués comme spam).  
- **rua=mailto:dmarc-reports@abriXX.tech** : Adresse email pour recevoir les rapports agrégés (XML).  
- **ruf=mailto:dmarc-fails@abriXX.tech** : Adresse email pour recevoir les rapports forensiques (détails sur les échecs).  
- **adkim=r** : Alignement DKIM en mode relâché (domaine parent acceptable).  
- **aspf=r** : Alignement SPF en mode relâché (domaine parent acceptable).  

Cet enregistrement est à ajouter à votre fichier de zone DNS dans Bind9 : `/etc/bind9/db.abriXX.tech`  

N'oubliez pas d'incrémenter le _serial_ de votre fichier de zone pour propager la mise à jour des enregistrements  

Et on redémarre le service DNS  
```
systemctl restart bind9
```

Forcez la synchronisation des DNS en effectuant manuellement un transfert de zone entre les serveurs DNS :  
D'abord pour votre serveur DNS : `rndc reload`  
et pour le domaine Vault-tec.tech : `rndc retransfer vault-tec.tech`



>[!IMPORTANT]
> #### ✅ Validation de la phase 10  
>
> 
>
>Vérifiez si votre enregistrement DMARC est bien diffusé : `dig TXT _dmarc.abriXX.tech` et `nslookup -type=TXT _dmarc.abriXX.tech`    
>   
> Envoyez et recevez des emails vers Vault-tec (superviseur@vault-tec.tech), pour vérifier si les mails que vous recevez répondent à la politique DMARC de votre domaine ou non.  
> Les mails devraient arriver sans difficulté et afficher une réussite au SPF-Pass tandis que les autres devraient (théoriquement) arriver dans vos spams, car non conformes à la politique de sécurité et de filtrage, en fonction de la politique que vous avez choisie.  
> 


## 🔮 Annexes  

#### Comment fonctionne l'envoi d'un email  
**Le dialogue SMTP : la conversation entre deux serveurs**  
Pour comprendre pourquoi la configuration HELO/EHLO est si importante, il faut d'abord comprendre comment deux serveurs de messagerie communiquent entre eux. Ce dialogue obéit à un protocole standardisé, le protocole SMTP (_Simple Mail Transfer Protocol_), qui définit précisément la séquence d'échanges permettant à un serveur émetteur de remettre un message à un serveur destinataire.


Ce dialogue ressemble à une conversation formelle avec des étapes bien définies. Le serveur émetteur établit une connexion TCP sur le port 25 (ou 587 pour les clients), puis les deux serveurs s'échangent des commandes textuelles standardisées. Chaque étape de cet échange conditionne la suite : si l'une d'elles échoue ou génère une réponse négative, l'email est rejeté ou mis en quarantaine, souvent sans que l'expéditeur humain en soit informé de façon explicite.


**Le HELO/EHLO : la carte de visite de votre serveur**
La toute première commande qu'envoie un serveur émetteur après avoir établi la connexion est HELO (ou son successeur moderne EHLO, qui supporte les extensions SMTP). Cette commande est suivie d'un nom d'hôte : c'est littéralement la façon dont le serveur se présente. Par exemple : `EHLO mail.vault-tec.tech`.


Ce nom d'hôte déclaré dans le HELO/EHLO est ensuite croisé par le serveur destinataire avec plusieurs éléments vérifiables : l'adresse IP réelle d'où provient la connexion, l'enregistrement DNS de type A associé à ce nom d'hôte, et l'enregistrement PTR (reverse DNS) de l'adresse IP. Si ces trois éléments ne sont pas cohérents entre eux, le serveur destinataire dispose d'une raison solide de considérer l'émetteur comme non fiable. C'est précisément là que réside le problème dans la majorité des configurations par défaut des serveurs mutualisés ou mal paramétrés.


**SPF, DKIM et DMARC : les trois piliers de l'authentification email**  
Le HELO/EHLO n'est qu'une première couche d'identification. Il s'inscrit dans un écosystème d'authentification plus large que tout responsable technique ou responsable digital doit maîtriser pour évaluer la solidité de son infrastructure d'envoi. Les trois mécanismes complémentaires sont SPF, DKIM et DMARC.


Le SPF (_Sender Policy Framework_) est un enregistrement DNS qui liste les adresses IP autorisées à envoyer des emails au nom d'un domaine. Le DKIM (_DomainKeys Identified Mail_) ajoute une signature cryptographique à chaque email, permettant au destinataire de vérifier que le message n'a pas été altéré en transit. Le DMARC (_Domain-based Message Authentication, Reporting and Conformance_) définit quoi faire lorsque SPF ou DKIM échoue, et permet au propriétaire du domaine de recevoir des rapports sur les tentatives d'envoi en son nom.


Ces trois mécanismes sont devenus des prérequis de fait pour toute communication email professionnelle. Mais ils ne suffisent pas si le HELO/EHLO est mal configuré : un email peut passer les vérifications SPF et DKIM tout en étant rejeté ou pénalisé à cause d'une incohérence dans l'identification initiale du serveur. Les couches d'authentification fonctionnent en parallèle, pas en substitution.  


**Le problème du HELO mal configuré**  
_Quand la carte de visite ne correspond pas à l'expéditeur_   
Le scénario le plus fréquemment rencontré dans les environnements de serveurs mutualisés ou de VPS configurés sans attention particulière est le suivant : le serveur Postfix (ou Exim, ou sendmail) est installé avec un nom d'hôte générique attribué par le fournisseur d'hébergement, souvent de type vpsXXXXX.provider.com ou dedicated-server-XXX.datacenter.net. Ce nom d'hôte est celui que le serveur va utiliser dans sa commande HELO/EHLO, indépendamment du domaine depuis lequel les emails sont envoyés.


Concrètement, cela signifie qu'un email envoyé depuis superviseur@vault-tec.tech sera présenté par un serveur qui se déclare comme vps12345.hebergeur.com. Le serveur destinataire va alors effectuer une vérification : est-ce que l'IP de vps12345.hebergeur.com correspond bien à l'IP d'où provient la connexion ? Est-ce que le PTR de cette IP pointe bien vers vps12345.hebergeur.com ? Dans le meilleur des cas, ces vérifications passent mais génèrent un score de méfiance. Dans le pire des cas — et c'est fréquent — elles échouent, et l'email est rejeté.


**Les blacklists : Spamhaus et les autres**  
Une configuration HELO incohérente expose également le serveur à une inscription progressive dans les bases de données [antispam](https://www.sites-internet-easy.fr/2025/12/antispam.html) de référence. Spamhaus, Barracuda, SpamCop, SURBL, et une dizaine d'autres organismes maintiennent des listes d'adresses IP et de domaines dont le comportement d'envoi a été jugé suspect. Ces listes sont consultées en temps réel par les serveurs destinataires lors de chaque tentative de livraison.  


Un serveur qui se présente de façon incohérente, qui envoie des volumes inhabituels, ou dont le PTR reverse DNS est absent ou générique, va progressivement accumuler des signaux négatifs auprès de ces organismes. L'inscription sur une blacklist peut intervenir sans aucun comportement malveillant de la part de l'entreprise : il s'agit simplement d'une configuration technique insuffisante qui ressemble, aux yeux des algorithmes, à un comportement de spammeur.  


Le problème est que la sortie d'une blacklist — notamment Spamhaus — peut être longue et fastidieuse. Certaines blacklists exigent une procédure de délisting manuelle avec justification technique. D'autres appliquent des délais automatiques. Dans tous les cas, pendant la période d'inscription, une part significative des emails envoyés depuis ce serveur n'atteindra pas sa destination.  


**Exemple concret d'un message de rejet SMTP**  
Voici un exemple typique de message de rejet que l'on peut observer dans les logs d'un serveur Postfix mal configuré :

```
550 5.7.1 Service unavailable; Client host [82.XX.XX.XX] blocked using Spamhaus; https://www.spamhaus.org/query/ip/82.XX.XX.XX

```

Ou encore :

```
550-5.7.26 This message does not have authentication information or fails to pass authentication checks. To best protect our users from spam, the message has been blocked.

```

Ces messages, visibles uniquement dans les journaux techniques du serveur émetteur, sont rarement remontés au responsable de l'entreprise. L'email disparaît dans un silence technique. C'est pourquoi la surveillance proactive des logs de messagerie et la mise en place d'alertes sur les erreurs de livraison font partie des bonnes pratiques d'une [maintenance d'hébergement sérieuse](https://www.sites-internet-easy.fr/2025/11/hebergement-securise-maintenance-easy.html).


**La solution technique : aligner HELO, A record et PTR**  
_Comprendre l'alignement HELO / A record / PTR_  
La correction d'un problème de HELO mal configuré repose sur un principe simple : les trois éléments qui permettent d'identifier un serveur d'envoi doivent être cohérents entre eux. Ces trois éléments sont le nom d'hôte déclaré dans la commande HELO/EHLO, l'enregistrement DNS de type A de ce nom d'hôte (qui doit résoudre vers l'IP du serveur), et l'enregistrement PTR (reverse DNS) de cette IP (qui doit pointer vers le même nom d'hôte).


Prenons un exemple concret. Si le serveur d'envoi possède l'adresse IP 10.20.XX.XX et que l'on souhaite qu'il se présente comme mail.vault-tec.tech, la configuration correcte implique : que mail.vault-tec.tech possède un enregistrement A pointant vers 10.20.XX.XX, que l'IP 10.20.XX.XX possède un enregistrement PTR (configuré auprès du fournisseur d'hébergement ou de l'opérateur réseau) pointant vers mail.vault-tec.tech, et que la directive _myhostname_ dans la configuration Postfix soit définie sur mail.vault-tec.tech.  


Lorsque ces trois éléments sont correctement alignés, le serveur destinataire peut effectuer une vérification forward-confirmed reverse DNS (FCrDNS), considérée comme l'un des indicateurs les plus fiables de la légitimité d'un serveur d'envoi.  


**Configuration Postfix multi-domaines avec smtp_helo_name**  
Dans les environnements de serveurs dédiés hébergeant plusieurs domaines, la question de la configuration HELO se complexifie. Postfix, le serveur de messagerie open source le plus utilisé dans les environnements Linux professionnels, offre plusieurs directives pour gérer cette situation.  


La directive `smtp_helo_name` dans main.cf permet de définir le nom d'hôte utilisé dans la commande EHLO lors des connexions sortantes. Elle prend par défaut la valeur de _$myhostname_. Dans un contexte multi-domaines, il est recommandé de définir _myhostname_ sur le nom d'hôte principal du serveur (celui pour lequel le PTR est configuré), et de s'assurer que ce nom d'hôte principal est bien celui utilisé pour toutes les connexions sortantes, indépendamment du domaine émetteur.  


Une configuration type dans /etc/postfix/main.cf pourrait ressembler à :

```
myhostname = mail.monserveur.fr
smtp_helo_name = $myhostname
myorigin = /etc/mailname

```

Il convient également de vérifier les directives **mydomain**, **mynetworks**, et **inet_interfaces** pour s'assurer qu'elles n'entrent pas en conflit avec la configuration du nom d'hôte. Une modification de _myhostname_ nécessite un rechargement de Postfix (postfix reload) pour prendre effet.


**Vérification et validation de la configuration**
Une fois la configuration modifiée, la vérification doit être méthodique. En ligne de commande, on peut tester la résolution DNS directe et inverse avec les commandes `dig core.vault-tec.tech A` (qui doit retourner l'IP du serveur) et `dig -x 10.20.30.250` (qui doit retourner **core.vault-tec.tech**). La correspondance entre ces deux résultats confirme l'alignement FCrDNS.


Pour tester manuellement la commande EHLO telle que la voit le serveur destinataire, on peut utiliser telnet ou openssl depuis un serveur externe :    
`openssl s_client -starttls smtp -connect mail.destinataire.fr:25`   
Cette commande permet d'observer en temps réel le dialogue SMTP et de vérifier que le serveur destinataire accepte bien l'identification EHLO sans retourner d'erreur.  


_Consultez [la source](https://www.sites-internet-easy.fr/2026/03/delivrabilite-email-configuration-helo-ehlo-serveur-postfix.html) de cette annexe pour obtenir plus d'informations_  


********

### Problèmes fréquemment rencontrés pendant le TP   

**Problème de DNS**   
L'IPv6 s'active malgré les configurations appliquées avec sysctl -p    

Ajoutez ces lignes dans le fichier `/etc/sysctl.conf` :    
```
net.ipv6.conf.all.disable_ipv6 = 1
net.ipv6.conf.default.disable_ipv6 = 1
net.ipv6.conf.lo.disable_ipv6 = 1
net.ipv6.conf.all.autoconf = 0
net.ipv6.conf.default.autoconf = 0
```
- Appliquez les changements immédiatement : `sudo sysctl -p`   
- Vérifiez que les changements ont bien été pris en compte avec la commande `cat /proc/sys/net/ipv6/conf/all/disable_ipv6`qui doit retourner la valeur `1`.     
- Redémarrez le service réseau : `systemctl restart networking.service`  



**Erreur OpenDKIM**   
Pour afficher les logs étendus, utilisez la commande : `journalctl -u opendkim --no-pager`      
Dans les logs du service OpenDKIM, la ligne suivante apparaît :      
```
/etc/dkimkeys/default.private: key data is not secure: opendkim is in group 121 which has multiple users (e.g. postfix)  
```

Le problème peut venir de deux choses :  
- OpenDKIM (généralement exécuté sous l'utilisateur _opendkim_) fait partie du **groupe 121** (qui peut correspondre à opendkim ou un autre groupe comme postfix).    
- Le fichier _default.private_ est accessible par plusieurs utilisateurs du même groupe, ce qui pose un risque de sécurité (_une clé DKIM privée doit être strictement protégée_).   

**Solution 1 : Changer les permissions du fichier de clé**    
Vérifiez le groupe propriétaire du fichier :    
```
ls -l /etc/dkimkeys/default.private
```
Exemple de sortie :  
```
-rw-r----- 1 opendkim opendkim 887 Jun 10 10:00 /etc/dkimkeys/default.private
```
Si le groupe est opendkim (ou un autre groupe avec plusieurs utilisateurs), modifiez-le.  

**Changez le groupe et les permissions :**  
```
sudo chown opendkim:opendkim /etc/dkimkeys/default.private  
sudo chmod 600 /etc/dkimkeys/default.private  # Seul l'utilisateur opendkim peut lire/écrire    
``` 
Vérifiez que OpenDKIM est bien dans le groupe opendkim :   
```
id opendkim
```
Si ce n'est pas le cas, ajoutez-le : `sudo usermod -aG opendkim opendkim`   

Redémarrez OpenDKIM : `sudo systemctl restart opendkim`   

**Solution 2 : Créer un groupe dédié pour OpenDKIM**   
Si le groupe opendkim n'existe pas ou est partagé avec d'autres services (comme Postfix) :   

Créez un groupe dédié :  
```
sudo groupadd dkim
sudo usermod -aG dkim opendkim
```

Modifiez les permissions du fichier de clé :    
```
sudo chown opendkim:dkim /etc/dkimkeys/default.private
sudo chmod 640 /etc/dkimkeys/default.private  # Seul opendkim peut écrire, le groupe dkim peut lire  
```

Redémarrez OpenDKIM : `sudo systemctl restart opendkim`    

**Solution 3 : Désactiver la vérification de sécurité**    
Vous pouvez forcer OpenDKIM à ignorer cette vérification en ajoutant dans _/etc/opendkim.conf_ la ligne :  `RequireSafeKeys false`  
Puis redémarrez OpenDKIM : `sudo systemctl restart opendkim`    


**Erreur Dovecot**    
Le client Thunderbird ne parvient pas à se connecter au serveur : login ou mot de passe incorrect !    
Dans les logs :     
```
mars 31 11:16:40 mail dovecot[7396]: imap-login: Login aborted: Internal login failure (pid=7419 id=1) (internal failure, 1/1 successful auths in 0 secs) (i>
mars 31 11:16:40 mail dovecot[7396]: auth(superviseur@mail.abriXX.tech,127.0.0.1,sasl:plain)<7//TbE5O7OR/AAAB>: Error: user not found from any userdbs
mars 31 11:16:40 mail dovecot[7396]: imap(7424): Error: auth-master: login: request [1837760513]: Login auth request failed: Authenticated user not found fr>
``` 
Cette erreur signifie que Dovecot a réussi à authentifier l'utilisateur (via passdb), mais ne trouve pas ses informations utilisateur (UID, GID, répertoire mail, etc.) dans les userdbs configurées.    

- Vérifiez que le fichier de configuration _/etc/dovecot/conf.d/dovecot.conf_ est bien complet et ne comporte pas d'erreur.    
- Vérifiez la présence du fichier _/etc/dovecot/passwd_ contenant le mot de passe de votre utilisateur **superviseur** (sans oublier les `::::::`à la fin de la ligne).    
- Vérifiez que l'arborescence des dossiers de boite aux lettres existe sous le dossier `/mails/abriXX.tech/superviseur`.  
- Testez la configuration de Dovecot : `dovecot -n`  
- Testez le mot de passe de votre superviseur : `doveadm auth test superviseur@abriXX.tech monmotdepasseenclair`   


