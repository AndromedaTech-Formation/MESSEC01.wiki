![banner](https://i.ibb.co/DPgFW2mD/banner2.png)

# 🖥️ Exercice n°4 (phase 2) ‐ Attaque par rétrogradation (_downgrade attack_)



### 👨‍🏫 Présentation  
Les attaques par rétrogradation (ou _downgrade attack_) consistent à forcer un équipement (serveur, client, ...) à utiliser une version moins sécurisée d'un protocole, souvent laissé fonctionnelle pour permettre la rétrocompatibilité.
Dans le contexte de **SMTP avec STARTTLS**, cela signifie **forcer une connexion chiffrée à basculer en texte clair**.
Nous allons voir dans cet exercice qu'un serveur de messagerie avec une configuration permissive mais pourtant sécurisée peut permettre la communication en clair à l'insu de l'utilisateur. Nous observerons également le comportement client <-> serveur, et les limitations techniques de SMTP.



### 🎯 Objectifs  multiples
- Observer le comportement du client avec le serveur, et le modifier
- Envoyer des emails sans authentification, en modifiant les en-têtes
- Contourner STARTTLS en utilisant une attaque par rétrogradation pour intercepter en clair le contenu des emails.



🛡️ **Objectif de défense :** constater les limitations des protocoles et s'assurer de maintenir une configuration la plus saine possible pour éviter ce type d'attaque      
⚔️ **Objectif d'attaque :** Comprendre le comportement des spammeurs et les vulnérabilités critiques des protocoles de messagerie quand la sécurité est trop permissive (pour des raisons de rétrocompatibilité)  



### ✅ Validation des résultats  
**Cet exercice est soumis à la validation de vos résultats.**  
Vous devez renseigner vos réponses dans un formulaire dédié accessible [ici](https://docs.google.com/forms/d/e/1FAIpQLSdFlvv_IgJNvzSH-o-LkPxCjunr3xCafAnAFskPxymNyhfsdA/viewform)  



### 📚 Enoncé

Commencez par prendre connaissance de l'[annexe dédiée aux attaques par rétrogradation](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/TP-n%C2%B04-%28phase-2%29-%E2%80%90-Attaque-par-r%C3%A9trogradation-%28downgrade-attack%29/_edit#-annexes), qui vous donnera tous les détails vu précédemment pendant le cours

Pour rappel, une **attaque par rétrogradation** (ou _downgrade attack_) est une technique où un attaquant force une connexion sécurisée à utiliser une version moins sécurisée d’un protocole. _[Wikipedia](https://fr.wikipedia.org/wiki/Attaque_par_repli)_




### 🔍 Analyse de capture réseau

Analysez avec Wireshark les captures réseau téléchargeables [ici](https://github.com/AndromedaTech-Formation/MESSEC01/tree/main/Ressources/TP4)
```
apt-get update && apt-get install wireshark
# Choisissez "Oui" à la question qui vous sera posée

sudo wireshark
# Wireshark ne doit pas être exécuté depuis le compte root
```

***

### 📧 Devenir un spammeur anonyme

Commençons par envoyer des emails à notre serveur. Pour cela nous allons utiliser **swaks**

> **Swaks** est un outil en ligne de commande conçu pour tester et interagir avec les serveurs SMTP. Vous trouverez toutes les informations utiles dans l'[annexe dédiée](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/TP-n%C2%B04-(phase-2)-%E2%80%90-Attaque-par-r%C3%A9trogradation#fonctionnalit%C3%A9s-cl%C3%A9s-de-swaks)

Pour l'installer :
```
apt-get update && apt-get install swaks -y
```

Grâce aux informations de l'annexe, effectuez les tâches suivantes :

- Vérifiez les capacités du serveur EHLO du serveur SMTP de Vault-tec
```
swaks --server core.vault-tec.tech --port 25 --ehlo vault-tec.tech
```

- envoyez un email à votre [superviseur@vault-tec.tech](mailto:superviseur@vault-tec.tech) avec l'expéditeur de votre choix, avec chiffrement tls  
- Si vous êtes sur une plate forme virtuelle commune, envoyez un email au superviseur d'un autre abri (celui d'un ou une de vos camarades)  
- Observez le comportement du serveur et du client avec Wireshark lorsque vous utilisez TLS et quand vous l'enlevez.  

**Vers l'infini et au-delà !**   
Vous vous souvenez de Mailinator que vous avez découvert au TP n°3 ?   
Crééz une adresse mail sur Mailinator.com et envoyez un mail en utilisant Swaks.   
Est-ce que cela fonctionne ?   
Essayez plusieurs options de swaks avec l'envoi de pièce jointe, l'utilisation de tls, ...     



**Validation du TP :**
Envoyez **la capture réseau PCAP** d'un email envoyé avec swaks avec les paramètres suivants :  
* expéditeur : [superviseur@abriXX.tech](mailto:superviseur@abriXX.tech)  
* destinataire :  [superviseur@vault-tec.tech](mailto:superviseur@vault-tec.tech)  
* sur le serveur de Vault-tec, via le port de votre choix (25, 587, ...) avec TLS désactivé et contenant un message secret de votre choix  



## 🔮 Annexes  

### Annexe sur les attaques par rétrogradation


Une **attaque par rétrogradation** (ou _downgrade attack_) est une technique où un attaquant force une connexion sécurisée à utiliser une version moins sécurisée d’un protocole. 
Dans le contexte de **SMTP avec STARTTLS**, cela signifie **forcer une connexion chiffrée à basculer en texte clair**.


### Contexte des attaques par downgrade dans SMTP liées à la rétrocompatibilité

Le protocole **SMTP**, conçu à l’origine dans les années 1980 (RFC 821), a été développé à une époque où la sécurité des communications n’était pas une priorité. Pour assurer une **rétrocompatibilité** avec les anciens systèmes et serveurs, les extensions modernes comme **STARTTLS** (introduite en 2002 via le RFC 3207) ont été conçues comme des mécanismes **opportunistes** plutôt qu’obligatoires. Cela signifie qu’une connexion SMTP peut commencer en clair, puis basculer vers TLS _si les deux parties le supportent_. Cependant, cette flexibilité crée une faille exploitable : un attaquant positionné en **man-in-the-middle** (MITM) peut **supprimer ou modifier** les réponses du serveur pour masquer la prise en charge de STARTTLS (par exemple, en retirant la ligne 250-STARTTLS de la réponse EHLO). Le client, croyant que le serveur ne supporte pas TLS, poursuivra alors la communication **en clair**, exposant les données (e-mails, identifiants, etc.) à l’interception ou à la modification.

Cette vulnérabilité persiste car de nombreux serveurs SMTP maintiennent une compatibilité avec des **clients ou relais obsolètes** qui ne supportent pas TLS. Bien que des solutions comme **MTA-STS** (RFC 8461) ou **DANE** (RFC 7672) permettent d’imposer le chiffrement, leur adoption reste partielle, laissant une grande partie du trafic SMTP mondial vulnérable aux attaques par downgrade. Ce compromis entre **interopérabilité** et **sécurité** illustre les défis posés par l’héritage technique d’Internet.


### 🔑 EHLO et STARTTLS

**EHLO** (_Extended Hello_) est utilisée par un **client SMTP** (par exemple, un serveur de messagerie ou un logiciel comme Outlook) pour **s’identifier auprès d’un serveur SMTP** et **négocier les fonctionnalités supportées** avant l’envoi d’un e-mail.
Contrairement à HELO (qui se limite à une simple présentation), EHLO permet au serveur de **lister ses extensions** (comme STARTTLS, AUTH, ou SIZE), ce qui rend la communication plus flexible et sécurisée.
Sans EHLO, un client ne peut pas savoir si le serveur supporte le chiffrement (négociation de STARTTLS). La commande est donc **indispensable** pour sécuriser la connexion.
Sans EHLO, SMTP est limité à ses fonctionnalités de base (comme en 1982), sans chiffrement, authentification, ou support des pièces jointes volumineuses. Cette commande incarne l’évolution du protocole vers plus de **sécurité** et de **flexibilité**, tout en maintenant une compatibilité avec les systèmes hérités.




Le mécanisme **STARTTLS** (pour _Start Transport Layer Security_) est une extension du protocole **SMTP** (Simple Mail Transfer Protocol) qui permet de sécuriser une connexion initialement non chiffrée en la basculant vers une communication chiffrée via **TLS/SSL**. 

Voici son fonctionnement détaillé :

![STARTTLS](https://github.com/AndromedaTech-Formation/MESSEC01/blob/main/Ressources/TP5/STARTTLS.png)

**1. Établissement de la connexion initiale**

- Le client SMTP (par exemple, un serveur de messagerie ou un logiciel comme Thunderbird) initie une connexion **en clair** (non chiffrée) avec le serveur SMTP sur le **port 25** (par défaut pour SMTP) ou le **port 587** (pour la soumission de courriers avec authentification).

- Exemple de commande initiale :
    EHLO client.example.com



**2. Négociation STARTTLS**

- Le serveur répond avec une liste de ses capacités, incluant **STARTTLS** s’il le supporte. 

Exemple de réponse du serveur :
```
250-server.example.com Hello client.example.com
250-STARTTLS
250-AUTH LOGIN PLAIN
250 SIZE 104857600

``` 
- La ligne 250-STARTTLS indique que le serveur prend en charge le chiffrement.
- Le client envoie alors la commande **STARTTLS** pour demander le basculement vers TLS : `STARTTLS`
- Le serveur répond par un code **220** pour confirmer qu’il est prêt à chiffrer la connexion : `220 Ready to start TLS`



**3. Handshake TLS**

- Une **négociation TLS** (handshake) s’engage entre le client et le serveur pour :
    - **Authentifier le serveur** (via un certificat SSL/TLS valide, signé par une autorité de confiance comme Let’s Encrypt).
    - **Négocier un algorithme de chiffrement** (par exemple, AES-256-GCM, ChaCha20-Poly1305).
    - **Échanger des clés** pour établir une session chiffrée (via des protocoles comme RSA ou ECDHE).
- Si le certificat du serveur est invalide (expiré, auto-signé, ou émis par une autorité non reconnue), le client peut **rompre la connexion** ou afficher un avertissement (selon sa configuration).



**4. Reprise de la session SMTP en mode chiffré**

- Une fois le handshake TLS terminé, **toutes les communications suivantes sont chiffrées**.
- Le client **réinitialise la session SMTP** (car le contexte de connexion a changé) avec un nouvel EHLO :
```
    EHLO client.example.com
```  
- Le serveur répond à nouveau avec ses capacités, mais cette fois **sans proposer STARTTLS** (car la connexion est déjà chiffrée) :
```
    250-server.example.com Hello client.example.com
    250-AUTH LOGIN PLAIN
    250 SIZE 104857600
``` 
- La suite de l’échange (authentification, envoi de l’e-mail, etc.) se déroule **de manière sécurisée**.


Vous pouvez observer ce comportement en analysant une capture réseau PCAP (avec Wireshark)
Pour aller plus loin, vous pouvez consulter [Wikipédia](https://fr.wikipedia.org/wiki/Attaque_par_repli) et trouver différents exemples d'attaques courantes sur Internet.

---

### 🔧 Fonctionnement de Swaks


Swaks (Swiss Army Knife for SMTP) est un outil en ligne de commande conçu pour tester et interagir avec les serveurs SMTP. Il est particulièrement utile pour :
- **Envoyer des emails de manière contrôlée** (pour des tests ou du débogage).
- **Simuler des scénarios SMTP** (comme des attaques, des configurations spécifiques, ou des tests de sécurité).
- **Analyser les réponses des serveurs SMTP** (codes de retour, fonctionnalités supportées comme STARTTLS, AUTH, etc.).

#### Fonctionnalités clés de Swaks
Envoi d'emails personnalisés :
- Permet de spécifier l'expéditeur (_--from_), le destinataire (_--to_), le sujet (_--header "Subject: ..."_), et le corps du message (_--body_).
- Supporte les pièces jointes (_--attach_).

Tests de configurations SMTP :
- Vérification du support de STARTTLS (chiffrement opportuniste).
- Tests d'authentification (_--auth LOGIN/PLAIN/CRAM-MD5_).
- Simulation de connexions sur différents ports (_25, 465, 587_).

Débogage et analyse :
- Affichage détaillé des échanges SMTP (_--protocol-log_).
- Possibilité de forcer ou désactiver TLS (_--tls / --no-tls_).
- Simulation d'une attaque downgrade en désactivant STARTTLS manuellement.

Compatibilité :
- Fonctionne avec la plupart des serveurs SMTP (_Postfix, Exim, Exchange, etc._).
- Prend en charge IPv4/IPv6.

Bref, vous l'aurez compris, un véritable _couteau Suisse_, d'où son nom !



**1. Options de base (Connexion SMTP)**
| Option | Description |
|--------|-------------|
| `-s, --server <host[:port]>` | Serveur SMTP cible (ex: `smtp.example.com:587`) |
| `-p, --port <port>` | Port SMTP (par défaut : `25`, `465` pour SSL, `587` pour STARTTLS) |
| `-t, --to <email>` | Destinataire (peut être répété) |
| `-f, --from <email>` | Expéditeur (obligatoire) |
| `-a, --auth <type>` | Méthode d'authentification (`LOGIN`, `PLAIN`, `CRAM-MD5`, etc.) |
| `-au, --auth-user <user>` | Nom d'utilisateur pour l'authentification |
| `-ap, --auth-password <pass>` | Mot de passe pour l'authentification |
| `--auth-optional` | Ignore les erreurs d'authentification |
| `--auth-hide-password` | Masque le mot de passe dans les logs |

---

**2. Options de sécurité (SSL/TLS)**
| Option | Description |
|--------|-------------|
| `-tlsc, --tls-on-connect` | Utilise SSL/TLS dès la connexion (port `465`) |
| `-tls, --tls` | Active STARTTLS (port `587`) |
| `--tls-verify` | Vérifie le certificat du serveur |
| `--tls-ca-path <path>` | Chemin vers le certificat CA |
| `--tls-cert <file>` | Fichier de certificat client |
| `--tls-key <file>` | Fichier de clé privée client |
| `--tls-protocol <protocol>` | Force un protocole TLS (`TLSv1_2`, `TLSv1_3`, etc.) |
| `--no-tls` | Désactive l'utilisation de TLS | 

---

**3. Options de contenu (Email)**
| Option | Description |
|--------|-------------|
| `-d, --data <file>` | Fichier contenant le corps de l'email (remplace `-m`) |
| `-m, --body <text>` | Corps du message (texte brut) |
| `-M, --body-file <file>` | Fichier contenant le corps du message |
| `-h, --header <header>` | Ajoute un en-tête personnalisé (ex: `Subject: Test`) |
| `-H, --header-file <file>` | Fichier contenant des en-têtes |
| `--attach <file>` | Fichier à joindre (peut être répété) |
| `--attach-type <type>` | Type MIME de la pièce jointe (ex: `application/pdf`) |
| `--attach-name <name>` | Nom de la pièce jointe |
| `--attach-inline` | Marque la pièce jointe comme "inline" |
| `--attach-disposition <disposition>` | Disposition (`attachment` ou `inline`) |

---

**4. Options de test et débogage**
| Option | Description |
|--------|-------------|
| `-n, --dry-run` | Simulation (ne envoie pas l'email) |
| `-v, --verbose` | Mode verbeux (peut être répété pour plus de détails) |
| `--dump` | Affiche les données brutes de la transaction SMTP |
| `--dump-as-body` | Affiche les données brutes dans le corps de l'email |
| `--dump-as-attach` | Enregistre les données brutes dans un fichier joint |
| `--show-time` | Affiche les temps de réponse du serveur |
| `--show-raw` | Affiche les réponses brutes du serveur |
| `--show-raw-body` | Affiche le corps brut de l'email |
| `--show-raw-headers` | Affiche les en-têtes bruts |
| `--show-raw-attachments` | Affiche les pièces jointes brutes |
| `--show-raw-all` | Affiche tout en brut |
| `--show-timeout` | Affiche les délais d'expiration |

---

**5. Options avancées (Comportement SMTP)**
| Option | Description |
|--------|-------------|
| `-q, --quit` | Quitte après la transaction SMTP (sans envoyer `QUIT`) |
| `--ehlo <domain>` | Domaine pour l'EHLO/HELO (par défaut : nom d'hôte local) |
| `--helo <domain>` | Force l'utilisation de HELO au lieu de EHLO |
| `--lhlo` | Utilise LHLO (pour LMTP) |
| `--protocol <protocol>` | Force un protocole (`SMTP`, `LMTP`) |
| `--timeout <seconds>` | Délai d'expiration (par défaut : `30s`) |
| `--connect-timeout <seconds>` | Délai d'expiration pour la connexion |
| `--pipeline` | Active le pipelining SMTP |
| `--xclient` | Active l'extension XCLIENT |
| `--xforward` | Active l'extension XFORWARD |
| `--dsn` | Active les notifications de statut de livraison (DSN) |
| `--dsn-ret <ret>` | Paramètre `RET` pour DSN (`FULL` ou `HDRS`) |
| `--dsn-envid <envid>` | Paramètre `ENVID` pour DSN |
| `--dsn-notify <notify>` | Paramètre `NOTIFY` pour DSN (ex: `SUCCESS,FAILURE`) |

---

**6. Options de sortie et logs**
| Option | Description |
|--------|-------------|
| `-o, --output <file>` | Enregistre la sortie dans un fichier |
| `-l, --log <file>` | Enregistre les logs dans un fichier |
| `--log-raw <file>` | Enregistre les données brutes dans un fichier |
| `--log-raw-body <file>` | Enregistre le corps brut dans un fichier |
| `--log-raw-headers <file>` | Enregistre les en-têtes bruts dans un fichier |
| `--log-raw-attachments <file>` | Enregistre les pièces jointes brutes dans un fichier |
| `--log-raw-all <file>` | Enregistre tout en brut dans un fichier |
| `--log-time` | Ajoute un timestamp aux logs |
| `--log-level <level>` | Niveau de log (`debug`, `info`, `warn`, `error`) |

---

**7. Options de proxy et relais**
| Option | Description |
|--------|-------------|
| `--proxy <host[:port]>` | Utilise un proxy SOCKS (ex: `socks5://proxy.example.com:1080`) |
| `--proxy-user <user>` | Nom d'utilisateur pour le proxy |
| `--proxy-password <pass>` | Mot de passe pour le proxy |
| `--relay <host[:port]>` | Relaye l'email via un autre serveur SMTP |

---

**8. Options de personnalisation**
| Option | Description |
|--------|-------------|
| `--domain <domain>` | Domaine pour les en-têtes (par défaut : domaine de l'expéditeur) |
| `--message-id <id>` | ID du message personnalisé |
| `--date <date>` | Date personnalisée (format : `YYYY-MM-DD HH:MM:SS`) |
| `--charset <charset>` | Jeu de caractères (par défaut : `UTF-8`) |
| `--content-type <type>` | Type de contenu (`text/plain`, `text/html`, etc.) |
| `--content-transfer-encoding <encoding>` | Encodage du contenu (`7bit`, `8bit`, `base64`, etc.) |

---

**9. Options de test spécifiques**
| Option | Description |
|--------|-------------|
| `--test-connect` | Teste uniquement la connexion SMTP |
| `--test-auth` | Teste uniquement l'authentification |
| `--test-mail` | Teste uniquement la commande `MAIL FROM` |
| `--test-rcpt` | Teste uniquement la commande `RCPT TO` |
| `--test-data` | Teste uniquement la commande `DATA` |
| `--test-quit` | Teste uniquement la commande `QUIT` |
| `--test-all` | Teste toutes les étapes (équivalent à `--test-connect --test-auth --test-mail --test-rcpt --test-data --test-quit`) |

---

**10. Options diverses**
| Option | Description |
|--------|-------------|
| `-h, --help` | Affiche l'aide |
| `--version` | Affiche la version de Swaks |
| `--config <file>` | Fichier de configuration personnalisé |
| `--no-cc` | Désactive l'ajout automatique des en-têtes `Cc` |
| `--no-bcc` | Désactive l'ajout automatique des en-têtes `Bcc` |
| `--no-date` | Désactive l'ajout automatique de l'en-tête `Date` |
| `--no-message-id` | Désactive l'ajout automatique de l'en-tête `Message-ID` |
| `--no-mime-version` | Désactive l'ajout automatique de l'en-tête `MIME-Version` |
| `--no-x-mailer` | Désactive l'ajout automatique de l'en-tête `X-Mailer` |

---

**Exemples d'utilisation**  
**Envoi basique**  
```
swaks --to user@example.com --from test@example.com --server smtp.example.com
```
**Avec authentification**
```
swaks --to user@example.com --from test@example.com --server smtp.example.com --auth LOGIN --auth-user me --auth-password pass
```
**Avec STARTTLS**
```
swaks --to user@example.com --from test@example.com --server smtp.example.com:587 --tls
```
**Avec pièce jointe**
```
swaks --to user@example.com --from test@example.com --server smtp.example.com --attach /path/to/file.pdf
```
**Test de connexion**
```
swaks --to user@example.com --from test@example.com --server smtp.example.com --test-connect
```
**Mode verbeux**
```
swaks -v -v --to user@example.com --from test@example.com --server smtp.example.com
```