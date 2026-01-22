
## 📬 Le service de messagerie électronique  
Un service de messagerie électronique est une plateforme qui permet aux utilisateurs de transmettre et de recevoir des messages écrits et des documents via Internet. Ces services intègrent des technologies de bureautique et de messagerie informatisée pour transmettre des messages de manière plus efficace. Ils simplifient le processus d'envoi et de réception des messages, rendant les échanges rapides, fiables et accessibles partout dans le monde.   

On distingue deux éléments principaux : Un **serveur** de messagerie et un **client** de messagerie  

Un **serveur de messagerie électronique** est un logiciel serveur de courrier électronique. Il a pour vocation de transférer les messages électroniques d'un serveur à un autre. Un utilisateur n'est jamais en contact direct avec ce serveur mais utilise soit un client de messagerie installé sur son terminal (_ordinateur ou smartphone_), soit une messagerie web, qui se charge de contacter le serveur pour envoyer ou recevoir les messages. On parle dans le premier cas de _client lourd_, dans le deuxième cas de _client léger_.
La plupart des serveurs de messagerie actuels disposent des fonctions d'envoi et de réception, mais elles sont indépendantes, et peuvent être dissociées physiquement.  

![messagerie](https://i.ibb.co/CsPdzmT0/file-20251112113002352.png)

**Envoi**  
L'envoi d'un courrier électronique de l'utilisateur au premier serveur de messagerie s'effectue généralement via le protocole SMTP. Ensuite ce serveur envoie le message au serveur du destinataire (serveur MX), cette fonction est appelée Mail Transfer Agent (MTA).  

Pour combattre l'envoi de spam depuis des ordinateurs infectés par des virus, les fournisseurs d'accès à Internet (FAI) bloquent généralement les connexions sortantes vers le port 25 (port officiel du protocole SMTP) et il est alors demandé à l'internaute de n'utiliser que le serveur SMTP de son FAI. Mais pour assurer la mobilité du client de messagerie (Mail User Agent ou MUA), certains FAI permettent d'utiliser leurs serveurs SMTP depuis n'importe quel point d'accès moyennant une authentification SMTP et ce généralement sur une connexion SSL/TLS.  

**Livraison**  
La livraison d'un courrier électronique se déroule elle aussi en deux temps. Le serveur reçoit le message du serveur de l'expéditeur, il doit donc gérer des problèmes comme un disque plein ou une corruption de la boîte aux lettres et signaler au serveur expéditeur toute erreur dans la livraison. Il communique avec ce dernier par l'intermédiaire des canaux d'entrée/sortie standard ou à l'aide d'un protocole spécialisé comme LMTP. Cette fonction de livraison est appelée Mail Delivery Agent (MDA).  

Finalement, lorsque le destinataire désire accéder à ses messages, il envoie une requête au serveur, qui en retour lui transmet ses messages, généralement via le protocole POP ou IMAP. La plupart des clients de messagerie peuvent être configurés de manière à interroger régulièrement le serveur de messagerie (par exemple toutes les 10 minutes), ce qui rend l'étape 3 de l'acheminement du courrier complètement transparente pour le destinataire.  

**Fonctionnalités supplémentaires**  
Un serveur de messagerie électronique implémente généralement des fonctionnalités supplémentaires, telles l'élimination du spam et la désinfection des messages contenant un virus.  



## ⛓️ Qu’est-ce qu’un protocole de messagerie ?  

Depuis la création de l’email dans les années 1970, on peut dire que l’email a connu une évolution significative.
Les protocoles de messagerie représentent les règles et directives de base que les serveurs et les clients de messagerie utilisent pour envoyer, recevoir et stocker des e-mails. Si les protocoles ne sont pas correctement configurés et mis en œuvre, les messages ne parviendront pas à être envoyés ni reçus. Le processus échouera à chaque fois.  

Un protocole de messagerie permet de définir qui parle à qui, à quel taux et de quelle façon il parle, pendant combien de temps il parle et si ce qu’il dit est chiffré. Il détermine donc des nombreux éléments essentiels au transfert d’un message.  

La messagerie électronique nécessite un système en place pour faciliter la communication entre les très nombreux fournisseurs de services d’email (ESP).  

Les trois principaux protocoles utilisés à l’heure actuelle sont SMTP, IMAP et POP3, chacun ayant un rôle spécifique dans l'envoi ou la réception des messages, et le comportement que le client ou le serveur doit adopter.  

**SMTP** est utilisé par tous les serveurs et clients de messagerie pour l’envoi d’emails. C’est le protocole standard pour la transmission des messages.
**IMAP** est favorisé par ceux qui ont besoin d’accéder à leurs emails depuis plusieurs appareils, tels que des professionnels en déplacement ou des utilisateurs avec plusieurs appareils.  
**POP** est souvent utilisé dans des contextes où l’accès hors ligne est critique, ou pour les utilisateurs qui préfèrent gérer leurs emails localement, par exemple dans des environnements où la connexion internet est faible. 
 
SMTP, IMAP, et POP sont les **trois piliers fondamentaux du fonctionnement des emails**. Chacun a son propre rôle : 
**SMTP pour l’envoi, IMAP et POP pour la réception**.  

Comprendre leurs différences vous permet de choisir la configuration la plus adaptée à vos besoins en matière de messagerie. Vous pouvez alors préférer une gestion centralisée sur un serveur, ou opter pour un accès simplifié sur un seul dispositif.  


## 📧 POP3
POP signifie **[Post Office Protocol](https://fr.wikipedia.org/wiki/Post_Office_Protocol)**. Ce protocole a été inventé au milieu des années 1980 et est dédié au rapatriement des emails depuis un serveur de messagerie. Et le trois dans cette abréviation représente la version.  
C'est le protocole le plus utilisé par les clients de messagerie car il offre plusieurs avantages :  
- Les e-mails sont téléchargés sur votre ordinateur et sont accessibles même hors ligne. Une fois téléchargé, il est supprimé du serveur, libérant de l'espace de stockage sur le serveur de messagerie.  
- POP est un protocole unidirectionnel (plus rapide) et télécharge les messages qu'une seule fois  

Néanmoins, ce protocole a aussi des inconvénients :  
- Avec POP, un utilisateur ne peut accéder à la boite de messagerie depuis un seul appareil à la fois.   
- POP ne permet pas de récupérer le même e-mail s'il avait déjà été téléchargé sur un certain appareil (dans le comportement par défaut du serveur, le message, une fois téléchargé, est supprimé du serveur).  
- POP ne permet pas aux utilisateurs d'organiser (créer, supprimer, renommer, marquer) les mails dans leur boîte aux lettres sur le serveur.  

![POP3](https://i.ibb.co/Ps7k1HwL/How-POP3-works-1024x410-8775f553.png)


D'un point de vue sécurité, les utilisateurs qui ont un contrôle renforcé sur leur confidentialité favoriseraient POP car les messages seraient accessibles et téléchargés sur un seul appareil. Il est plus facile de protéger un seul appareil par opposition à plusieurs appareils.	Comme IMAP a été conçu pour permettre aux utilisateurs d'accéder à leurs e-mails depuis plusieurs appareils, les copies de messages sont stockées sur le serveur. Cela pose de plus grands risques de sécurité et nécessite des mesures de sécurité plus strictes.  

POP3 est généralement le protocole pour les clients de messagerie de bureau -   


## 📩 IMAP  
IMAP signifie **Internet Message Access Protocol**. Ce protocole a été inventé au milieu des années 1980 et est dédié à l'accès aux emails depuis un serveur de messagerie. 

C'est le protocole le plus utilisé par les clients de messagerie sur mobile car il offre plusieurs avantages :

- Les e-mails sont stockés sur le serveur, ce qui permet d'accéder aux messages depuis plusieurs appareils.
- IMAP est un protocole bidirectionnel (plus lent) et synchronise les messages entre le serveur et les appareils.
- IMAP permet aux utilisateurs d'organiser (créer, supprimer, renommer, marquer) les mails dans leur boîte aux lettres sur le serveur.

Néanmoins, ce protocole a aussi des inconvénients :

- IMAP nécessite plus de bande passante et de stockage sur le serveur.
- IMAP peut être plus lent que POP3, surtout avec de grandes boîtes aux lettres.
- IMAP nécessite des mesures de sécurité plus strictes pour protéger les données stockées sur le serveur.

D'un point de vue sécurité, les utilisateurs qui ont besoin d'accéder à leurs e-mails depuis plusieurs appareils favoriseraient IMAP. Cependant, les copies de messages stockées sur le serveur posent de plus grands risques de sécurité.

IMAP est généralement le protocole pour les clients de messagerie sur mobile.

![IMAP](https://i.ibb.co/hFLByy5T/How-IMAP-works-1024x410-8775f553.png)

## 📤 SMTP  

SMTP signifie **Simple Mail Transfer Protocol**. Ce protocole a été inventé au milieu des années 1980 et est dédié à l'envoi des emails depuis un serveur de messagerie. 

C'est le protocole le plus utilisé pour l'envoi des emails car il offre plusieurs avantages :

- SMTP est un protocole simple et efficace pour l'envoi des messages.
- SMTP est un protocole asynchrone, ce qui signifie qu'il n'attend pas de confirmation de réception pour envoyer le message suivant.
- SMTP est un protocole standardisé, ce qui facilite l'interopérabilité entre différents serveurs de messagerie.

Néanmoins, ce protocole a aussi des inconvénients :

- SMTP ne permet pas de recevoir des messages, il est uniquement dédié à l'envoi.
- SMTP ne fournit pas de confirmation de livraison, ce qui peut rendre difficile le suivi des messages envoyés.
- SMTP peut être utilisé pour envoyer des spams ou des e-mails non sollicités, ce qui nécessite des mesures de sécurité supplémentaires.

D'un point de vue sécurité, SMTP nécessite des mesures de sécurité strictes pour protéger contre les spams et les e-mails non sollicités. Les utilisateurs doivent veiller à ne pas divulguer leurs informations de connexion SMTP pour éviter les accès non autorisés.

SMTP est généralement le protocole pour l'envoi des emails.

![SMTP](https://i.ibb.co/F41wxSWB/How-SMTP-wotks-with-POP3-1024x41.png)


# 📩 Les e-mails  
## 🧠 Les en-têtes  


L’en-tête, ou « email header », fait partie des trois principaux éléments que l’on trouve dans un email. Il accompagne le corps, soit le texte principal, ainsi que l’enveloppe, à savoir les informations non visibles pour l’expéditeur et le destinataire, permettant le transfert du message d’un serveur à un autre. L’en-tête pour sa part, contient des informations sur l’expéditeur du message, sur le destinataire, et sur l’acheminement du courrier électronique (_serveurs, FAI, etc._). Ces informations sont essentielles pour la délivrabilité de l’email.  

L’en-tête comprend une partie visible qui s’affiche immédiatement, avec l’émetteur du message, le ou les destinataires, la ligne d’objet et la date, voire parfois un bref aperçu de l’email. Cette partie permet au destinataire d’avoir une idée générale de ce que contient le courrier et de décider de l’ouvrir ou pas.  

Un en-tête d’e-mail (email header en anglais) est un élément de code caché dans un e-mail qui contient des informations   

En revanche, l’en-tête contient également une partie non visible **contenant des informations détaillées sur l’expéditeur, le destinataire et la manière dont le message a été acheminé et authentifié**. Ces données sont particulièrement utiles si l’on souhaite s’assurer que l’email est sécurisé et qu’il n’a subi aucune modifications durant son parcours.  

![Header](https://i.ibb.co/cX7vvvwJ/example-full-email-header-324774.png)

## 📑 Comment accéder à l’ensemble des éléments de l’en-tête ?  

Ces informations plus techniques, non visibles, sont disponibles et peuvent tout à fait s’afficher si vous le souhaitez. Le principe est à peu près le même sur les différents serveurs de messagerie. Voici comment faire pour les principaux :  

**Hotmail**  
Dans votre boîte de réception, faites un clic droit sur l’en-tête du message concerné, sélectionnez « Afficher la source », puis « Afficher la source du message ».  

**Gmail**  
Dans votre boîte de réception, ouvrez le message concerné, cliquez sur les trois petits points en haut à droite, puis sélectionnez « Afficher l’original ».  

**Yahoo! Mail**  
Dans votre boîte de réception, ouvrez le message concerné, cliquez sur les trois petits points en haut, puis sélectionnez « Afficher le message en texte brut ».  

**Apple Mail**  
Dans votre boîte de réception, ouvrez le message concerné, cliquez sur « Présentation » dans le menu du haut, sélectionnez « Message », puis « Tous les en-têtes ».  

## 🗒️ Les différentes parties de l’en-tête d’email  

Les parties principales et celles qui sont directement visibles sont le nom d’expéditeur (« De » ou « From »), le ou les destinataires (« À » ou « To ») de l’email, ainsi que la date d’envoi.  
Viennent ensuite les éléments plus techniques que vous irez chercher comme décrit ci-dessus :  

**La ligne d’objet** (« Objet » ou « Subject ») ;  
**Le chemin de retour** (Return-Path) qui permettra de renvoyer le mail à une adresse indiquée (expéditeur ou autre) en cas d’erreur ou de non livraison dans la boîte de réception ;  
La partie « **Received** » qui indique l’email de la personne qui a reçu le message, le serveur, l’adresse IP ainsi que le protocole d’identification (signature DKIM, SPF) ;  
Le **Message-ID**, soit l’empreinte numérique unique pour chaque message ;  
La **MIME-version**, un standard permettant d’insérer divers types de documents dans l’email (video, audio, images, etc.) ;  
Le **Content-type** qui permet de voir les différents types de contenus intégrés dans le message (texte, image JPEG, etc.).  
Les **résultats d'authentification** (Authentication-Results) affichent les informations destinées à déterminer si le message provient bien de l’expéditeur indiqué  

## Pourquoi ces informations sont-elles importantes ?  
Le fait d’avoir une vue détaillée sur la totalité du parcours de votre message est un sérieux atout en termes de délivrabilité, car cela vous permet de pouvoir identifier clairement d’éventuels problèmes et de les résoudre plus facilement. C’est aussi un excellent moyen pour les destinataires de vérifier la légitimité de l’email reçu.

Il est ainsi possible de :
- **Identifier l’expéditeur et les destinataires**  
  Si un hacker peut falsifier les noms d’affichage d’un e-mail, l’en-tête de l’e-mail vous permet de retrouver son adresse e-mail d’origine et les détails de l’envoi. Vous pouvez donc vérifier si l’expéditeur est légitime et le bloquer si nécessaire.

- **Retracer l’acheminement du message**  
  Chaque fois que vous envoyez un e-mail, il passe par différents serveurs ou agents de transfert de courrier ou de message (MTA pour Mail Transfer Agent ou Message Transfer Agent). Chaque MTA ajoute un en-tête Received avec son adresse IP(nouvelle fenêtre) et d’autres informations sur le parcours du message jusqu’au destinataire. En consultant l’en-tête, vous pouvez vérifier si l’acheminement est suspect.

- **Afficher l’authentification du message**  
  À la réception d’un message, vous devez vous assurer de l’authenticité de l’expéditeur. Les en-têtes e-mail indiquent généralement si le message a passé les contrôles d’authentification comme SPF, DKIM et DMARC (voir ci-dessous pour plus d’informations).

- **Repérer les spams et le phishing**  
  Les services de messagerie électronique utilisent les informations contenues dans les en-têtes des e-mails pour déterminer si un message est un spam (message indésirable) ou une attaque de phishing (hameçonnage). En général, les résultats des filtres anti-spam sont aussi inclus dans les en-têtes d’e-mail.

---

💻 **Exercice n°1**  
🔗 Lien vers l'exercice 1 : [Analyse des en-têtes de mails](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/TP-n%C2%B01-:-Analyse-des-en%E2%80%90t%C3%AAtes-de-mails)

---


Pour résumer, les en-têtes permettent surtout de :

- **Vérifier un e-mail suspect**  
  Si vous recevez un message qui ressemble à un spam ou à un phishing, vous pouvez vérifier l’en-tête pour savoir s’il est légitime. La recherche de l’adresse de l’expéditeur, de son domaine, de son adresse IP et d’autres informations peut vous aider à savoir s’il s’agit d’un message authentique ou d’une tentative de phishing.  

- **Rechercher une falsification d’e-mail**  
  Si vous craignez qu’une personne intercepte vos messages ou accède à votre compte, vérifier les en-têtes d’e-mail peut vous aider à en savoir plus. En vérifiant la source du message et chacun des serveurs de messagerie par lesquels il est passé, vous pouvez retracer toute interception ou tout accès non autorisé.  

- **Identifier les problèmes de distribution d’un e-mail**  
  Si vous rencontrez des problèmes pour envoyer ou recevoir des messages, vérifier les en-têtes peut vous aider à en trouver la cause. Par exemple, les en-têtes peuvent contenir des messages d’erreur ou indiquer que les filtres anti-spam ont rejeté un message que vous avez envoyé.  



🧠 **Peut-on falsifier les en-têtes d’e-mail ?**  
Il n’est pas possible de falsifier entièrement un en-tête, mais il est possible de falsifier des champs précis de l’en-tête. Les hackers peuvent utiliser un serveur SMTP pour modifier de nombreux champs d’en-tête, notamment **From**, **Reply-To** ou **Return-Path**, pour faire passer un message frauduleux pour un message provenant d’un expéditeur légitime.  

---

💻 **Exercice n°2**  
🔗 Lien vers l'exercice 2 : [Falsification des en-têtes de mails](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/TP-n%C2%B02-%E2%80%90-Comprendre-l'int%C3%A9r%C3%AAt-de-s%C3%A9curiser-en-usurpant-un-domaine-de-messagerie)

---