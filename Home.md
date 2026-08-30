![banner](https://i.ibb.co/tMvJ1rBZ/banner.png)

# 📬 Messagerie sécurisée et contrôle d'accès   

Bienvenue sur le **Wiki de la formation**  
Ce Wiki est votre **fil conducteur tout au long de la formation**.  
Il vous accompagnera **chapitre par chapitre**, aussi bien pour les parties théoriques que pour les **travaux pratiques (TP)** et les **laboratoires techniques**.

---

## 🎯 Objectifs du Wiki

✔️ Centraliser l’ensemble des supports de formation  
✔️ Guider pas à pas les stagiaires durant les cours et TP  
✔️ Donner accès aux ressources techniques (labs, VM, fichiers)  
✔️ Servir de référence après la formation  

---

## 🧭 Comment utiliser ce Wiki ?

👉 Suivez les chapitres **dans l’ordre** indiqué  
👉 Chaque chapitre contient :
- 📘 Les notions théoriques clés
- 🔍 Des exemples et analyses
- 🧪 Des exercices et travaux pratiques guidés
- 📂 Les ressources associées

👉 Les TP sont conçus pour être **réalisés de manière progressive** afin d’atteindre un **niveau d’autonomie** en fin de formation.

Accédez dès maintenant à la formation sur >> [Google Docs](https://docs.google.com/presentation/d/1ADBrpYZX8iPYsgzkmAXNAbEUIm2fB9a66lv4MeCQQgw/edit?usp=sharing)   
---

## 📚 Parcours de formation

### 🧩 [Chapitre 1 : Introduction aux systèmes de messagerie](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/Chapitre-1-:-Introduction)
- Rôle et enjeux de la messagerie en entreprise
- Messagerie électronique vs messagerie instantanée
- Architecture générale d’un système de messagerie

---

### 🌐 [Chapitre 2 : Les fondamentaux de la messagerie](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/Chapitre-2-:-Les-fondamentaux-de-la-messagerie-%C3%A9lectronique) 
- SMTP : fonctionnement et flux d’envoi
- POP3 et IMAP : principes, différences et usages
- Différences avec protocoles de messagerie instantanée (XMPP, Matrix, ...)
- DNS et messagerie : MX, TXT, PTR

#### 🖥️ [TP n°1 : Analyse des en-têtes de mails](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/TP-n%C2%B01-:-Analyse-des-en%E2%80%90t%C3%AAtes-de-mails)
**Objectif :** Comprendre les mécanismes et protocoles mis en œuvre lors d'un transfert de mail, en analysant son en-tête

* Visualisation des échanges SMTP, POP3, IMAP
* Analyse des en-têtes de mails pour en déterminer le cheminement

---

### 🔍 [Chapitre 3 : Analyse et manipulation des e-mails](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/Chapitre-3-:-Les-e%E2%80%90mails-et-leurs-en%E2%80%90t%C3%AAtes)
* Structure d’un e-mail (RFC, MIME)
* Analyse détaillée des en-têtes
* Détection d’anomalies et d’usurpations

#### 🖥️ [TP  n°2 : Comprendre l'intérêt de sécuriser en usurpant un domaine de messagerie](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/TP-n%C2%B02-%E2%80%90-Comprendre-l'int%C3%A9r%C3%AAt-de-s%C3%A9curiser-en-usurpant-un-domaine-de-messagerie)
**Objectif :** Poursuivre l'analyse des en-têtes de mail et contourner certaines fonctionnalités des protocoles de messagerie

* Analyse fine d’en-têtes d’e-mails réels et complexes
* Falsification d’en-têtes à des fins pédagogiques avec des outils dédiés

#### 🖥️ [TP  n°3 : Comprendre le cheminement d'un mail](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/TP-n%C2%B03-%E2%80%90-Comprendre-le-cheminement-d'un-mail)
**Objectif :** Analyser des en-têtes de mail complexes et déterminer le cheminement d'un mail à travers les MX traversés

* Analyse d'un en-tête de mail complexe pour en comprendre le cheminement
* Déterminer les équipements et les technologies par lesquels le mail a transité

---

### 🔐 [Chapitre 4 : Le cadre juridique et les risques d'exposition des données](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/Chapitre-4-:-Le-cadre-juridique-et-les-risques-d'exposition-des-donn%C3%A9es) 
* Les réglementations clés (RGPD, CNIL, HIPAA, PIPL, LGPD...) 
* La réglementation spécifique de certains secteurs d'activité critiques 
* Les limites et les bonnes pratiques 
* Comparatif rapide des messageries sécurisées 

---

### 🛠️ [Chapitre 5 : Mécanismes de confiance et lutte contre l’usurpation](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/Chapitre-5-:-Les-protocoles-de-nouvelle-g%C3%A9n%C3%A9ration-(SPF,-DKIM,-DMARC))
* SPF : principes et configuration
* DKIM : signature et validation
* DMARC : politiques et reporting
* Authentification et contrôle d’accès
* TLS et chiffrement des communications
* Chiffrement de bout en bout (S/MIME, PGP – notions)
* Gestion des identités et des accès

#### 🖥️ [TP n°4 (phase 1) : Mise en place d'un serveur de messagerie sécurisé](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/TP-n%C2%B04-(phase-1)-%E2%80%90-Mise-en-place-d'une-messagerie-s%C3%A9curis%C3%A9e)
**Objectif :** Mise en place d'un serveur de messagerie Postfix avec Dovecot sur Debian 13

* Compréhension et mise en œuvre des protocoles de base (DNS, SMTP, IMAP, POP3)
* Configuration de Postfix, Dovecot et des composants clés d'un système de messagerie
* Configuration complète SPF / DKIM / DMARC pour sécuriser le domaine contre l'usurpation
* Vérification et tests de conformité

#### 🖥️ [TP n°4 (phase 2) : Attaque par rétrogradation _(downgrade attack)_](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/TP-n%C2%B04-(phase-2)-%E2%80%90-Attaque-par-r%C3%A9trogradation)
**Objectif:** Observer le comportement du client avec le serveur et le modifier pour contourner les protocoles de sécurité

* Installer et utiliser Wireshark pour analyser le flux réseau
* Prendre en main l'outil _swaks_ afin de modifier les en-têtes d'un mail et influer sur le comportement du serveur et de ses protocoles
* Comprendre et mettre en œuvre une attaque par rétrogradation

---


### 🔐 [Chapitre 6 : Garanties de sécurité des échanges avec le chiffrement de bout-en-bout](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/Chapitre-6-:-Le-chiffrement-de-bout%E2%80%90en%E2%80%90bout-(E2EE))  
* Confidentialité des données
* Intégrité des messages
* Découverte de Matrix et comparaison avec les autres logiciels de messagerie instantanée (_Whatsapp, Signal, Telegram..._)
* Différences entre chiffrement au repos, en transit et de bout-en-bout
* Découverte des mécanismes de négociation et de chiffrement
* Présentation d'Element et des clients alternatifs, avec la capacité d'auto-hébergement

#### 🖥️ [TP n°6 : Installation d'un serveur Matrix avec Synapse et Element](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/TP-n%C2%B06--%E2%80%90-Installation-d'un-serveur-Matrix-avec-Synapse-et-Element) 
**Objectif :** Installer et configurer un serveur Matrix avec Synapse et utilisation d'Element

* Mise en œuvre d'un serveur _Matrix_, avec _Synapse_ et _Element_ sous Docker
* Adaptation de la configuration pour l'intégration à un noeud Matrix, et application d'une sécurité renforcée

#### 🖥️ [TP n°7 : OAuth, mise en œuvre et vulnérabilités](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/TP-n%C2%B07-%E2%80%90-OAuth-:-Mise-en-%C5%93uvre-et-vuln%C3%A9rabilit%C3%A9s) 
**Objectif :** Découvrir les vulnérabilités courantes d'un serveur d'authentification OAuth

* Installer et configurer un serveur d'authentification OAuth
* Analyse de la configuration par défaut
* Analyse des échanges entre le serveur OAuth et un client (envoi de code, challenge, obtention de jeton...)
* Usurpation et exploitation des vulnérabilités du serveur OAuth dans sa configuration par défaut

---

#### 🧱 [Chapitre 7 : Défense en profondeur appliquée à la messagerie](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/Chapitre-7-:-La-gestion-des-droits-d'acc%C3%A8s) 
* Superposition des couches de sécurité
* Filtrage, détection et supervision
* Sensibilisation des utilisateurs
* Bonnes pratiques opérationnelles

#### 🖥️ [TP n°5 (phase 1) : Mise en place de la MFA sur un serveur Web](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/TP-n%C2%B05-(phase-1)-%E2%80%90-Mise-en-place-de-la-MFA-sur-un-serveur-Web)
**Objectif :** Mise en œuvre d'une authentification forte (MFA) sur un serveur Web préconfiguré

* Installation d'un site WordPress
* Installation et configuration du plugin Really Simple Security dédié à la mise en place simplifiée d'une MFA sur WordPress
* Tests et vérification de conformité

#### 🖥️ [TP n°5 (phase 2) : Contournement de la MFA](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/TP-n%C2%B05-(phase-2)-%E2%80%90-Contournement-de-la-MFA)
**Objectif :** Exploiter la vulnérabilité CVE-2024-10924 pour contourner la MFA de votre serveur Web

* Contournement de l'authentification forte (MFA) en exploitant une vulnérabilité sur un composant clé assurant la MFA

---

## 💻 Accès aux environnements de laboratoire

### 🖥️ Machines virtuelles & labs
📦 Accès aux environnements de test (VM, images, guides d’installation) :

🔗 **Google Drive – Machines virtuelles & Labs**  
👉 *[Cliquez ici pour accéder aux ressources en ligne](https://drive.google.com/drive/folders/1M8YX85ozTqmqt4E4lqovFs2GMm4wmtuK?usp=sharing)*

---

### 📂 Ressources pédagogiques
📑 Supports de cours, fichiers de configuration, scripts, captures réseau, notes utiles :

🔗 **Google Drive – Ressources & documents**  
👉 *[Cliquez ici pour accéder aux ressources en ligne](https://drive.google.com/drive/folders/1M8YX85ozTqmqt4E4lqovFs2GMm4wmtuK?usp=sharing)*

---

## 🧰 Outils utilisés durant la formation

- 🐧 Linux / Windows Server  
- 📡 Wireshark  
- ✉️ Serveurs SMTP / POP / IMAP  
- 🔑 Outils de gestion des identités  
- 🧪 Environnements virtualisés  

---

## 📌 Bonnes pratiques pour les stagiaires

✅ Lire le chapitre avant de commencer le TP  
✅ Suivre les consignes de sécurité des labs  
✅ Tester, analyser, documenter vos résultats  
✅ Utiliser ce Wiki comme **support de référence après la formation**

---

## 🎓 Validation & autonomie

À l’issue de la formation, vous serez en mesure de :
- Déployer et sécuriser une messagerie
- Analyser et protéger les échanges
- Appliquer une stratégie de défense en profondeur

---

## 🆘 Besoin d’aide ?

- 📖 Consultez la documentation du Wiki  
- 🧠 Relisez les chapitres précédents  
- 👨‍🏫 Contactez le formateur en cas de blocage

---

> 🛡️ *La sécurité de la messagerie est un pilier essentiel de la cybersécurité moderne.*  
> Ce Wiki est là pour vous accompagner vers l’autonomie. 🚀
