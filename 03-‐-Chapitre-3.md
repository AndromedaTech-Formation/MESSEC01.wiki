# Chapitre 3 : Les e-mails et leurs en-têtes  


## 🧩 De quoi est composé un email ?  

Un email est structuré en trois parties principales :  

**Un en-tête** (_Header_) qui contient les informations techniques et logiques et sert à l’acheminement, l’identification et la sécurité. Il est partiellement visible par l’utilisateur  

**Le corps du message** (_Body_) qui est le contenu rédigé par l’expéditeur (qui peut être du texte brut ou un format standard type HTML avec mise en forme, images et liens) et qui inclut souvent une signature  

**Les pièces jointes** (_Attachments_) qui sont les fichiers ajoutés au message (PDF, images, documents…), le plus souvent encodés pour être transmis via les protocoles email et qui peuvent représenter un risque de sécurité lorsqu'ils sont altérés ou malveillants.  

## 🧾  Qu’est-ce que l’en-tête d’un email ?  

L’en-tête est la carte d’identité et le journal de bord du message.  

Il permet :  
📍 d’identifier l’expéditeur et le destinataire  
🛣️ de retracer le chemin parcouru par l’email  
🛡️ de vérifier l’authenticité du message  
🧪 d’analyser les spams, fraudes et tentatives de phishing  
👉 Les en-têtes complets sont accessibles via l’option  
“Afficher la source” ou “Afficher l’original” dans les clients mail.  

## 🗂️  Que contient l’en-tête d’un email ?  

👁️ Champs visibles pour l’utilisateur  
**From** : expéditeur affiché  
**To** : destinataire(s)  
**Cc / Bcc** : copie / copie cachée  
**Subject** : objet du message  
**Date** : date et heure d’envoi  

⚙️ Champs techniques (souvent invisibles)  
**Message-ID** : identifiant unique du message  
**Received** : serveurs traversés (ordre chronologique inverse)  
**Return-Path** : adresse de retour en cas d’erreur  
**MIME-Version** : format du message  
**Content-Type** : type de contenu (texte, HTML, pièces jointes)  

**🔐 Champs liés à la sécurité**  
**SPF** : vérifie si le serveur est autorisé à envoyer pour le domaine  
**DKIM** : signature cryptographique du message  
**DMARC** : politique de gestion des échecs SPF/DKIM  
**Authentication-Results** : résultats des contrôles  


**Les X-Headers**  
Les X-headers sont des champs ajoutés aux en-têtes d’e-mail, en plus des en-têtes standards comme __From, To, Date__… 
Par exemple, les fournisseurs de messagerie ajoutent des X-headers pour inclure les résultats d’authentification et des informations sur le filtrage des spams.  

Les X-headers comme le champ **X-Originating-IP**, indique l’adresse IP de l’expéditeur, et aide à fournir des indications utiles en cas de message suspect (zone géographique, pays d'origine...)  

**X-Headers _customs_**  
La particularité des X-Headers est qu'ils sont implémentés par le serveur de messagerie par lequel les messages transitent. Ils sont ensuite interprétés par les différents serveurs si, et seulement si ils sont également connus.  
Ainsi, chaque fournisseur peut imposer ses propres X-Headers, mais ils ne seront pas forcément interprétés par les autres fournisseurs.  
Heureusement, il existe des X-Headers communs à l'ensemble des fournisseurs, notamment pour le filtrage des spams  
Vous pouvez consulter les deux sites suivants pour vous rendre compte de la nature des X-Headers personnalisés qui existent pour certains fournisseurs.  
- https://documentation.mailjet.com/hc/fr/articles/360042756034-En-t%C3%AAtes-des-emails-X-headers  
- https://surgemail.com/knowledge-base/list-of-x-headers-and-their-meanings   

**Définis par la RFC**  
Les X-Headers sont spécifiés dans les sections 4.7.4 et 4.7.5 de la [RFC822 "Standard for the Format of ARPA Internet Text Messages"](https://www.rfc-editor.org/rfc/rfc822#section-4.7), et un document plus récent, la [RFC6648 "Deprecating the "X-"" prefix and Similar Constructs in Application Protocols"](https://www.rfc-editor.org/rfc/rfc6648) donne plus de détails concernant leur usage.  

La liste de la plupart des champs communs existants est disponible ici : https://jkorpela.fi/headers.html   



**Les champs _Received_**
Quand vous envoyez un message électronique, il passe par différents serveurs ou agent de transfert de courrier (MTA pour Mail Transfer Agent) au cours d’une série de trajets. Le serveur SMTP de chaque MTA ajoute un nouveau champ _Received_ en haut de l’en-tête d’e-mail avec un horodatage et l’adresse IP du serveur.  

En commençant par le dernier en-tête Received, vous pouvez vérifier l’adresse e-mail de l’expéditeur et retracer chaque étape du parcours de l’e-mail.  


## 🔍  À quoi sert l’en-tête dans la pratique ?    

L’en-tête est indispensable pour :  

🕵️ détecter les emails frauduleux  
📉 analyser des problèmes de livraison  
🌍 identifier l’origine du message  
🧾 fournir des preuves techniques (enquête, audit, litige)  
🧑‍💻 aider les équipes IT et cybersécurité (debugging)  

## 🛠️  Moyens de falsification d’un en-tête  

🎭 1. Usurpation du champ _From_  
L’adresse affichée ne correspond pas au véritable expéditeur : Très courant dans le phishing  

 🖥️ 2. Utilisation de serveurs SMTP mal configurés  

Serveurs acceptant des emails sans vérification : Ajout manuel de champs falsifiés  

 📜 3. Scripts et outils de spoofing  

Scripts SMTP personnalisés : Outils automatisés d’envoi frauduleux  

⚠️ 4. Absence de protections SPF / DKIM / DMARC  

Facilite l’**usurpation de domaines légitimes**  
Problème fréquent dans les petites structures  

📌 À noter :  
Les champs **_Received_** sont très difficiles à falsifier complètement, car chaque serveur ajoute sa propre signature.  

## 🚨  Risques liés à la falsification des en-têtes  

😟 Pour les destinataires  
🎣 Phishing (vol d’identifiants)  
💳 Fraudes bancaires  
🦠 Virus, malwares, ransomwares  
🔓 Compromission de comptes  
🏢 Pour les organisations  
🧯 Atteinte à la réputation  
🪪 Usurpation d’identité  
⚖️ Risques juridiques  
📤 Fuites de données  
👮 Pour les attaquants  
🚓 Poursuites judiciaires  
🧵 Traçabilité via les logs et en-têtes  
🚫 Blocage par filtres anti-spam  




## Annexe 



| Elément technique                                     | Signification                                                                                                                                                                                                                                                                                                                                         |
| ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|                                                       |                                                                                                                                                                                                                                                                                                                                                       |
| DKIM signature                                        | Une signature DKIM (Domain Keys Identified Mail) est une méthode d’authentification qui vérifie de manière cryptographique que le message n’a pas été modifié depuis qu’il a été signé par DKIM, ce qui permet de détecter les messages falsifiés. Le champ Authentication-Results doit se lire dkim=pass avec l’en-tête d=[domaine de l’expéditeur]. |
| SPF                                                   | SPF (Sender Policy Framework) est un protocole d’authentification qui vérifie qu’un e-mail a été envoyé à partir d’une adresse IP autorisée. Comme pour DKIM, le champ Authentication-Results doit indiquer spf=pass.                                                                                                                                 |
| DMARC                                                 | DMARC (Domain-based Message Authentication Reporting and Conformance) est un protocole d’authentification qui empêche l’usurpation d’adresse e-mail en combinant les résultats des vérifications DKIM et SPF. DMARC permet aux expéditeurs de définir ce qui arrive à leurs messages électroniques s’ils échouent aux contrôles DKIM et SPF.          |
| Authentication-Results (résultats d’authentification) | Il s’agit des résultats des vérifications d’authentification comme DKIM, SPF et DMARC (voir plus haut).                                                                                                                                                                                                                                               |
| ARC-Authentication-Results                            | ARC est un moyen de conserver les résultats d’authentification (DKIM, SPF et DMARC) d’un message électronique quand il est transféré. L’ARC doit afficher dkim, spf et dmarc=pass.                                                                                                                                                                    |
| Message-ID                                            | Il s’agit d’un identifiant unique créé pour chaque message électronique.                                                                                                                                                                                                                                                                              |
| Spam-Action/Spam-Status/Spamscore                     | Il s’agit de différents classements des spams (messages indésirables) en fonction de la plateforme utilisée pour lutter contre les spams. Par exemple, le champ Spam-Action peut afficher inbox (boite de réception, pour le non-spam), spam ou phishing.                                                                                             |

