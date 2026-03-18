![banner](https://i.ibb.co/DPgFW2mD/banner2.png)

# 🖥️ Exercice n°4 (phase 2) ‐ Attaque par rétrogradation (_downgrade attack_)



### 👨‍🏫 Présentation  
Les attaques par rétrogradation (ou _downgrade attack_) consistent à forcer un équipement (serveur, client, ...) à utiliser une version moins sécurisée d'un protocole, souvent laissé fonctionnel pour permettre la rétrocompatibilité.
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
Vous devez renseigner vos réponses dans un formulaire dédié accessible [ici](https://docs.google.com/viewform)  

### 📚 Enoncé

Commencez par prendre connaissance de l'annexe dédiée aux attaques par rétrogradation, qui vous donnera tous les détails vu précédemment pendant le cours

Pour rappel, une **attaque par rétrogradation** (ou _downgrade attack_) est une technique où un attaquant force une connexion sécurisée à utiliser une version moins sécurisée d’un protocole. 

### Format des résultats
Vous devez répondre aux questions sur le formulaire Google Docs accessible ici : 



---

### Analyse de capture réseau

Analysez avec Wireshark les captures réseau téléchargeables ici
```
apt-get update && apt-get install wireshark
# Choisissez "Oui" à la question qui vous sera posée

sudo wireshark
# Wireshark ne doit pas être exécuté depuis le compte root
```


### ❓ Questions ouvertes  

**Que constatez vous ?**


**A quoi correspondent ces échanges ?**


### Devenir un spammeur anonyme

Commençons par envoyer des emails à notre serveur. Pour cela nous allons utiliser **swaks**

**Swaks** est un outil en ligne de commande conçu pour tester et interagir avec les serveurs SMTP. Vous trouverez toutes les informations utiles dans l'annexe dédiée

Pour l'installer :
```
apt-get update && apt-get install swaks -y
```

Grâce aux informations de l'annexe, effectuez les tâches suivantes :

- Vérifiez les capacités du serveur EHLO du serveur SMTP de Vault-tec
```
swaks --server core.vault-tec.tech --port 25 --ehlo vault-tec.tech
```

- envoyez un email à votre [superviseur@abriXX.tech](mailto:superviseur@abriXX.tech) avec l'expéditeur de votre choix, avec chiffrement tls
- envoyez un email au superviseur d'un autre abri (celui d'un ou une de vos camarades)
- Observez le comportement du serveur et du client avec Wireshark lorsque vous utilisez TLS et quand vous l'omettez


**Validation du TP :**
- envoyez la capture réseau PCAP d'un email envoyé avec swaks avec les paramètres suivants :
expéditeur : [superviseur@abriXX.tech](mailto:superviseur@abriXX.tech)
destinataire :  [superviseur@vault-tec.tech](mailto:superviseur@vault-tec.tech)
sur le serveur de Vault-tec, via le port 587 avec TLS désactivé
et contenant un message secret de votre choix

```
# correction :
--to superviseur@vault-tec.tech
--from superviseur@abriXX.tech
--server core.vault-tec.tech
--port 587
--no-tls
--body "Ceci n'est pas une pipe"
```





### ❓ Questions ouvertes  

- **A quoi correspond le port 587 ?**

* **Avez-vous besoin d'une authentification pour envoyer un mail sur un serveur de messagerie ?  

* **Malgré la mise en place de TLS et du chiffrement sur votre serveur, est-il possible d'envoyer des mails ?   

* **Si vous comparez Swaks au site Emker's, que pouvez-vous faire de plus avec Swaks ?**  

- **Un animal se cache dans les entrailles du serveur de messagerie Vault-Tec. L'avez-vous aperçu ?**


## 🔮 Annexes  

### Annexe sur les attaques par rétrogradation





Une **attaque par rétrogradation** (ou _downgrade attack_) est une technique où un attaquant force une connexion sécurisée à utiliser une version moins sécurisée d’un protocole. 
Dans le contexte de **SMTP avec STARTTLS**, cela signifie **forcer une connexion chiffrée à basculer en texte clair**.


### Contexte des attaques par downgrade dans SMTP liées à la rétrocompatibilité

Le protocole **SMTP**, conçu à l’origine dans les années 1980 (RFC 821), a été développé à une époque où la sécurité des communications n’était pas une priorité. Pour assurer une **rétrocompatibilité** avec les anciens systèmes et serveurs, les extensions modernes comme **STARTTLS** (introduite en 2002 via le RFC 3207) ont été conçues comme des mécanismes **opportunistes** plutôt qu’obligatoires. Cela signifie qu’une connexion SMTP peut commencer en clair, puis basculer vers TLS _si les deux parties le supportent_. Cependant, cette flexibilité crée une faille exploitable : un attaquant positionné en **man-in-the-middle** (MITM) peut **supprimer ou modifier** les réponses du serveur pour masquer la prise en charge de STARTTLS (par exemple, en retirant la ligne 250-STARTTLS de la réponse EHLO). Le client, croyant que le serveur ne supporte pas TLS, poursuivra alors la communication **en clair**, exposant les données (e-mails, identifiants, etc.) à l’interception ou à la modification.

Cette vulnérabilité persiste car de nombreux serveurs SMTP maintiennent une compatibilité avec des **clients ou relais obsolètes** qui ne supportent pas TLS. Bien que des solutions comme **MTA-STS** (RFC 8461) ou **DANE** (RFC 7672) permettent d’imposer le chiffrement, leur adoption reste partielle, laissant une grande partie du trafic SMTP mondial vulnérable aux attaques par downgrade. Ce compromis entre **interopérabilité** et **sécurité** illustre les défis posés par l’héritage technique d’Internet.


### EHLO et STARTTLS

**EHLO** (_Extended Hello_) est utilisée par un **client SMTP** (par exemple, un serveur de messagerie ou un logiciel comme Outlook) pour **s’identifier auprès d’un serveur SMTP** et **négocier les fonctionnalités supportées** avant l’envoi d’un e-mail.
Contrairement à HELO (qui se limite à une simple présentation), EHLO permet au serveur de **lister ses extensions** (comme STARTTLS, AUTH, ou SIZE), ce qui rend la communication plus flexible et sécurisée.
Sans EHLO, un client ne peut pas savoir si le serveur supporte le chiffrement (négociation de STARTTLS). La commande est donc **indispensable** pour sécuriser la connexion.
Sans EHLO, SMTP est limité à ses fonctionnalités de base (comme en 1982), sans chiffrement, authentification, ou support des pièces jointes volumineuses. Cette commande incarne l’évolution du protocole vers plus de **sécurité** et de **flexibilité**, tout en maintenant une compatibilité avec les systèmes hérités.




Le mécanisme **STARTTLS** (pour _Start Transport Layer Security_) est une extension du protocole **SMTP** (Simple Mail Transfer Protocol) qui permet de sécuriser une connexion initialement non chiffrée en la basculant vers une communication chiffrée via **TLS/SSL**. 

Voici son fonctionnement détaillé :