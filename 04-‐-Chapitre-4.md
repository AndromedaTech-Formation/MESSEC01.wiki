# Chapitre 4 : Les protocoles de nouvelle génération (SPF, DKIM, DMARC)


Nous avons vu que les différents protocoles de messagerie n'ont pas tellement évolués au fil du temps. Il a donc fallu rajouter des couches de sécurité autour de ces protocoles.

Pour empêcher les spammeurs, les hameçonneurs et autres acteurs malveillants d'usurper des noms de domaine, d'autres protocoles ont fait leur apparition : **DMARC, DKIM et SPF**.

**DKIM et SPF aident à démontrer la légitimité des échanges tandis que DMARC est plutôt une politique de filtrage s'appuyant sur les deux premiers.**

Ces trois protocoles s'appuient sur un protocole unique : **DNS**


### ▶️ SPF (Sender Policy Framework)
Le Sender Policy Framework (SPF) est un moyen pour un domaine de répertorier tous les serveurs à partir desquels il envoie des e-mails. Il s'agit d'une liste publique, consultable par tous les serveurs de messagerie, des serveurs du domaine vous appartenant. 

Les enregistrements SPF répertorient toutes les adresses IP de tous les serveurs qui sont autorisés à envoyer des courriels à partir du domaine. Ainsi, les serveurs de messagerie qui reçoivent un message électronique peuvent le comparer à l'enregistrement SPF avant de le transmettre à la boîte de réception du destinataire, s'assurant que la "source" est correcte



### ▶️ DKIM (DomainKeys Identified Mail)
DomainKeys Identified Mail (DKIM) permet aux propriétaires de domaines de signer automatiquement les mails provenant de leur domaine, tout comme la signature d'un chèque permet de confirmer l'identité de son auteur. La signature DKIM est une signature numérique qui utilise la cryptographie pour vérifier mathématiquement que le courriel provient du domaine.

Plus précisément, DKIM utilise la cryptographie à clé publique :

- Un enregistrement DKIM stocke la clé publique du domaine, et les serveurs de messagerie qui reçoivent des e-mails du domaine peuvent vérifier cet enregistrement pour obtenir la clé publique.
- La clé privée est gardée secrète par l'expéditeur, qui signe l'en-tête du courriel avec cette clé
- Les serveurs de messagerie qui reçoivent le courrier électronique peuvent vérifier que la clé privée de l'expéditeur a été utilisée en appliquant la clé publique.



### ▶️ DMARC (Domain-based Message Authentication Reporting and Conformance)
Le système DMARC (Domain-based Message Authentication Reporting and Conformance) indique au serveur de messagerie récepteur ce qu'il doit faire en fonction des résultats de la vérification de SPF et DKIM. La politique DMARC d'un domaine peut être définie de différentes manières : elle peut demander aux serveurs de messagerie de mettre en quarantaine les courriels qui ne répondent pas aux critères SPF ou DKIM (ou les deux), de les rejeter ou de les distribuer.

Les politiques DMARC sont stockées dans des enregistrements DMARC. Un enregistrement DMARC peut également contenir des instructions permettant d'envoyer des rapports aux administrateurs de domaines sur les courriels qui passent ou échouent ces contrôles. Les rapports DMARC fournissent aux administrateurs les informations dont ils ont besoin pour décider de l'ajustement de leurs politiques DMARC (par exemple, que faire si des e-mails légitimes sont marqués par erreur comme spam).



### ❓ Où sont stockés les enregistrements SPF, DKIM et DMARC ?
Les enregistrements SPF, DKIM et DMARC sont stockés dans le système de noms de domaine (DNS) , qui est accessible au public. 
La principale utilité du DNS est de faire correspondre les adresses web aux adresses IP, afin que les ordinateurs puissent trouver les bons serveurs pour charger du contenu sur l'internet sans que les utilisateurs humains aient à mémoriser de longues adresses alphanumériques. Le DNS peut également stocker une variété d'enregistrements associés à un domaine, y compris des noms alternatifs pour ce domaine (CNAME records), des adresses IPv6 (AAAA records), et des enregistrements DNS inversés pour la recherche de domaines (PTR records).

Les enregistrements DKIM, SPF et DMARC sont tous stockés sous forme d'enregistrements TXT DNS. Un enregistrement DNS TXT stocke le texte qu'un propriétaire de domaine veut associer à son domaine. Cet enregistrement peut être utilisé de diverses manières, puisqu'il peut contenir n'importe quel texte arbitraire. DKIM, SPF et DMARC sont trois des nombreuses applications des enregistrements TXT du DNS.


### 🔏 Comment vérifier si un courriel est passé par SPF, DKIM et DMARC ?

L'analyse des en-tête d'email permet d'obtenir de nombreuses informations concernant ces protocoles, et les résultats après chacun de leur traitement.

`arc=pass (i=1 spf=pass spfdomain=example.com dkim=pass dkdomain=example.com dmarc=pass fromdomain=example.com) ;`

L'apparition du mot "pass" dans le texte ci-dessus indique que l'e-mail a passé un contrôle d'authentification. "_spf=pass_," par exemple, signifie que l'e-mail n'a pas échoué au SPF ; il provient d'un serveur autorisé dont l'adresse IP figure dans l'enregistrement SPF du domaine.

Dans cet exemple, l'e-mail a passé les trois tests SPF, DKIM et DMARC, et le serveur de messagerie a pu confirmer qu'il provenait bien de example.com et non d'un imposteur.



**⚠️ Important**

Il est important de noter que ces enregistrements ne permettent pas d'appliquer les politiques du domaine ou d'authentifier les e-mails. Les serveurs de messagerie doivent les vérifier et les appliquer correctement pour que les enregistrements aient un quelconque effet.

Il est également important de noter que les propriétaires de domaines doivent eux-mêmes configurer correctement leurs enregistrements SPF, DKIM et DMARC, à la fois pour empêcher le spam de leur domaine et pour s'assurer que les courriels légitimes provenant de leur domaine ne sont pas marqués comme spam. Les services d'hébergement Web ne le font pas nécessairement de manière automatique. Même les domaines qui n'envoient pas d'e-mails devraient au moins avoir des enregistrements DMARC afin que les spammeurs ne puissent pas prétendre envoyer des e-mails depuis ce domaine.



### 📇 Les enregistrements DNS
Un enregistrement SPF (Sender Policy Framework) est un type d’enregistrement TXT DNS qui répertorie tous les serveurs autorisés à envoyer des e-mails à partir d’un domaine particulier. Un enregistrement DNS TXT (« texte ») permet à un administrateur de domaine d’entrer du texte arbitraire dans le système de noms de domaine (DNS). Les enregistrements TXT ont été initialement créés dans le but d’inclure des avis importants concernant le domaine, mais ont depuis évolué pour servir à d’autres fins.

Les enregistrements SPF ont été créés à l’origine, car le protocole standard utilisé pour les e-mails, le protocole SMTP (_Simple Mail Transfer Protocol_), n’authentifie pas intrinsèquement l’adresse « de » dans un e-mail. **Cela signifie que sans SPF ou autres enregistrements d’authentification, un attaquant peut facilement se faire passer pour un expéditeur et inciter le destinataire à prendre des mesures ou à partager des informations qu’il n’aurait pas pu faire autrement**.

Considérez les enregistrements SPF comme une liste d’invités gérée par un portier. Si quelqu’un n’est pas sur la liste, le portier ne le laissera pas entrer. De même, si un enregistrement SPF n’a pas l’adresse IP ou le domaine d’un expéditeur dans sa liste, le serveur de réception (portier) ne livrera pas ces e-mails ou les marquera comme spam.

Les enregistrements SPF ne sont qu’un des nombreux mécanismes basés sur le DNS qui peuvent aider les serveurs de messagerie à confirmer si un e-mail provient d’une source fiable. DMARC (_Domain-based Message Authentication Reporting and Conformance_) et DKIM (_DomainKeys Identified Mail_) sont deux autres mécanismes utilisés pour l’authentification des e-mails.

Il convient de noter qu’à un moment donné, les enregistrements SPF avaient un type d’enregistrement DNS dédié. Le type d’enregistrement dédié a depuis été déprécié et seuls les enregistrements TXT doivent être utilisés.


### ❓ Comment un serveur de messagerie vérifie-t-il un enregistrement SPF ?
Les serveurs de messagerie suivent un processus relativement simple lors de la vérification d’un enregistrement SPF :

Le serveur de l'expéditeur envoie un e-mail. Son adresse IP est 192.0.2.0 et le chemin de retour utilisé par l’e-mail est email@returnpath.com. (Une adresse de chemin de retour est différente de l’adresse « de » et est utilisée spécifiquement pour la collecte et le traitement des messages rejetés.)
Le serveur de messagerie qui reçoit le message (serveur du destinataire) prend le domaine return-path et recherche son enregistrement SPF.
Si le serveur du destinataire trouve un enregistrement SPF pour le domaine du chemin de retour, il recherche l’adresse IP du serveur de l'expéditeur dans l’enregistrement SPF dans sa liste d’expéditeurs autorisés. Si l’adresse IP est répertoriée dans l’enregistrement SPF, la vérification SPF réussit et l’e-mail est traité. Si l’adresse IP n’est pas répertoriée dans l’enregistrement SPF, la vérification SPF échoue. Dans ce cas, l’e-mail sera rejeté ou marqué comme spam.


### ❓ À quoi ressemble un enregistrement SPF ?
Les enregistrements SPF doivent respecter certaines normes pour que le serveur comprenne comment interpréter son contenu. Voici un exemple des principaux composants d’un enregistrement SPF :

`v=spf1 ip4:192.0.2.0 ip4:192.0.2.1 include:examplesender.email -all`

Cet exemple permet au serveur de savoir de quel type d’enregistrement il s’agit, d’indiquer les adresses IP approuvées et un tiers pour ce domaine, et d’indiquer au serveur ce qu’il doit faire des e-mails non conformes. 

Voyons comment les différents composants y parviennent :
- `v=spf1` indique au serveur qu’il contient un enregistrement SPF. **Chaque enregistrement SPF doit commencer par cette chaîne**.  
- Vient ensuite la partie « liste d’invités » de l’enregistrement SPF ou la liste des adresses IP autorisées. Dans cet exemple, l’enregistrement SPF indique que les serveurs `ip4:192.0.2.0` et `ip4:192.0.2.1` sont autorisés à envoyer des e-mails au nom du domaine.   
- `include:examplesender.net` est un exemple de balise _include_, qui indique au serveur quelles organisations tierces sont autorisées à envoyer des e-mails au nom du domaine. Cette balise signale que le contenu de l’enregistrement SPF pour le domaine inclus (examplesender.net) doit être vérifié et que les adresses IP qu’il contient doivent également être considérées comme autorisées. Plusieurs domaines peuvent être inclus dans un enregistrement SPF, mais cette balise ne fonctionnera que pour les domaines valides.  
- Enfin, `-all` indique au serveur que les adresses non répertoriées dans l’enregistrement SPF **ne sont pas autorisées à envoyer des e-mails et doivent être rejetées**.  

Les options alternatives incluent 
- `~all`, qui indique que les e-mails non répertoriés seront marqués comme non sécurisés ou spam, mais toujours acceptés, et  
- moins fréquemment, `+all`, qui signifie que n’importe quel serveur peut envoyer des e-mails au nom de votre domaine.   


Bien que l’exemple utilisé soit assez simple, les enregistrements SPF peuvent parfois être plus complexes. Voici quelques points à garder à l’esprit pour vous assurer que les enregistrements SPF sont valides :

- **Il ne peut pas y avoir plus d’un enregistrement SPF associé à un domaine**.
- L’enregistrement doit se terminer par le composant `all`ou inclure un composant `redirect=` (ce qui indique que l’enregistrement SPF est hébergé par un autre domaine).
- **Un enregistrement SPF ne peut pas contenir de majuscules**.


🔖 **Référence**
> La RFC de référence est la **RFC7208**, consultable à partir de ce lien : https://datatracker.ietf.org/doc/html/rfc7208


### ❓ Pourquoi utilise-t-on les enregistrements SPF ?
Il existe de nombreuses raisons pour lesquelles les opérateurs de domaine utilisent des enregistrements SPF :

- **Prévention des risques** : Si les e-mails ne sont pas authentifiés, les entreprises et les destinataires sont exposés à des attaques de phishing, des spams et des usurpations d’identité. Avec les enregistrements SPF, il est plus difficile pour les attaquants d’imiter un domaine, ce qui réduit la probabilité de ces attaques.
- **Améliorer la délivrabilité des emails** : Les domaines sans enregistrement SPF publié peuvent voir leurs e-mails rebondir ou être marqués comme spam. Au fil du temps, les e-mails rejetés ou marqués comme spam peuvent nuire à la capacité d’un domaine à atteindre les boîtes de réception de son public, compromettant ainsi les efforts de communication avec les clients, les employés et d’autres entités.
- **Conformité DMARC** : DMARC est un système de validation des e-mails qui permet de s’assurer que les e-mails sont envoyés uniquement par des utilisateurs autorisés. Les politiques DMARC dictent ce que les serveurs doivent faire avec les e-mails qui échouent aux vérifications SPF et DKIM. Conformément aux instructions de la politique DMARC, ces e-mails seront soit marqués comme spam, soit rejetés, soit livrés normalement. Les administrateurs de domaine reçoivent des rapports sur leur activité de messagerie qui les aident à ajuster leur politique.


### ❓ Qu’est-ce que DKIM ?
DomainKeys Identified Mail (DKIM) est une méthode d’authentification des e-mails qui permet d’empêcher les spammeurs et autres parties malveillantes d’usurper l’identité d’un domaine légitime.

**Toutes les adresses e-mail ont un domaine** (c'est la partie de l’adresse qui se trouve après le symbole « @ »). Les spammeurs et les attaquants peuvent essayer de se faire passer pour un domaine lorsqu’ils envoient des e-mails pour mener des attaques de phishing ou d’autres escroqueries.

Supposons que Chuck veuille piéger Alice, qui travaille pour example.com, pour qu’elle lui envoie des informations confidentielles sur l’entreprise. Il pourrait lui envoyer un e-mail qui semble provenir de « bob@example.com » pour lui faire croire qu’il travaille aussi pour example.com.

DKIM, ainsi que _Sender Policy Framework_ (SPF) et DMARC (_Domain-based Message Authentication Reporting and Conformance_), rendent beaucoup plus difficile pour les attaquants d’usurper l’identité de domaines de cette manière. Les e-mails qui ne passent pas DKIM et SPF sont marqués comme « spam » ou ne sont pas livrés par les serveurs de messagerie. Dans notre exemple, si **example.com** a configuré DKIM, SPF et DMARC pour son domaine, Alice ne verra probablement même jamais l’e-mail malveillant de Chuck, car il ira soit dans son dossier spam, soit sera rejeté par le serveur de messagerie.


### ❓ Comment fonctionne DKIM ?
Il existe deux aspects principaux de DKIM : **l’enregistrement DKIM**, qui est stocké dans les enregistrements DNS (_Domain Name System_) du domaine, et **l’en-tête DKIM**, qui est joint à tous les e-mails du domaine.

DKIM utilise des schémas de signature numérique basés sur la cryptographie à clé publique pour authentifier l’origine d’un e-mail, et ainsi prouver qu’il provient réellement d’un serveur autorisé à envoyer des e-mails à partir de ce domaine. **Une paire de clés cryptographiques est utilisée** : une **clé privée** pour que l’expéditeur signe les messages et une **clé publique** pour que le destinataire vérifie les signatures. Un récepteur ne peut pas utiliser la clé publique pour signer des messages, et vice versa.

Le fournisseur de messagerie génère la clé publique et la clé privée. Il transmet ensuite la clé publique au propriétaire du domaine, qui la stocke dans un enregistrement DNS accessible au public. **C'est l’enregistrement DKIM**.

Tous les e-mails envoyés à partir de ce domaine incluent un en-tête DKIM, qui contient une section de données signée avec la clé privée : c’est ce qu’on appelle une **« signature numérique »**. Un serveur de messagerie peut vérifier l’enregistrement DNS DKIM, obtenir la clé publique et utiliser la clé publique pour vérifier la signature numérique.

**Ce processus permet également de s’assurer que l’adresse e-mail n’a pas été modifiée en transit**. La signature numérique ne sera pas vérifiée si les en-têtes ou le corps de l’e-mail ont été modifiés, comme un sceau inviolable sur une lettre cachetée.



### Enregistrement DKIM
Un enregistrement DKIM stocke la clé publique DKIM, une chaîne de caractères aléatoire utilisée pour vérifier tout ce qui est signé avec la clé privée. Les serveurs de messagerie interrogent les enregistrements DNS du domaine pour voir l’enregistrement DKIM et afficher la clé publique.

Un enregistrement DKIM est en réalité un enregistrement DNS TXT (« texte »). Les enregistrements TXT peuvent être utilisés pour stocker tout texte qu’un administrateur de domaine souhaite associer à son domaine. DKIM est l’une des nombreuses utilisations de ce type d’enregistrement DNS. (Dans certains cas, les domaines ont stocké leurs enregistrements DKIM en tant qu’enregistrements CNAME qui pointent vers la clé à la place ; cependant, la RFC officielle exige que ces enregistrements soient TXT.)

Voici un exemple d’enregistrement DNS TXT DKIM :

| Nom                              | Type | Contenu                                                                     | TTL  |
| -------------------------------- | ---- | --------------------------------------------------------------------------- | ---- |
| `big-email._domainkey.example.com` | TXT | v=DKIM1; p=76E629F05F709EF665853333EEC3F5ADE69A2362BECE40658267AB2FC3CB6CBE | 6000 |


#### Nom
Contrairement à la plupart des enregistrements DNS TXT, les enregistrements DKIM sont stockés sous un nom spécialisé, et pas seulement le nom du domaine. Les noms d’enregistrement DKIM suivent le format suivant :

`[selector]._domainkey.[domain]`

`selector` est une valeur spécialisée émise par le fournisseur de services de messagerie utilisé par le domaine. Elle est inclue dans l’en-tête DKIM pour permettre à un serveur de messagerie d’effectuer la recherche DKIM requise dans le DNS. Le domaine `domain` correspond au nom de domaine de l’e-mail. L'élément `._domainkey.`est inclus dans tous les noms d’enregistrements DKIM.

Pour rechercher l’enregistrement DKIM, les serveurs de messagerie utilisent le sélecteur DKIM fourni par le fournisseur de services de messagerie, et pas seulement le nom de domaine. Supposons que example.com utilise **Big Mail** comme fournisseur de services de messagerie et qu'il utilise le sélecteur DKIM. La plupart des enregistrements DNS de example.com seraient nommés, mais leur enregistrement DNS DKIM serait sous le nom `big-email._domainkey.example.com`, qui est répertorié dans l’exemple ci-dessus.

#### Contenu
Il s’agit de la partie de l’enregistrement DNS DKIM qui répertorie la clé publique. Dans l’exemple ci-dessus, `v=DKIM1` indique que cet enregistrement TXT doit être interprété comme DKIM et que la clé publique est tout ce qui se trouve après `p=`.

#### 📄 Type d’enregistrement et durée de vie
Il s’agit de champs standard dans les enregistrements DNS. `TXT` indique qu’il s’agit d’un enregistrement TXT DNS. « TTL » est l’abréviation de _time to live_ (mesuré en secondes), et il indique combien de temps cet enregistrement doit être considéré comme valide avant de devoir être actualisé. Les enregistrements DKIM ont généralement une durée de vie de plusieurs minutes.

#### Qu’est-ce qu’un en-tête DKIM ? Comment fonctionne une signature DKIM ?
Le serveur de messagerie expéditeur crée sa signature numérique à l’aide des en-têtes d’e-mail, du corps de l’e-mail (en fait un hachage du corps de l’e-mail - on verra cela plus tard) et de sa clé privée. Cette signature numérique est jointe à l’e-mail dans le cadre de l’en-tête DKIM.

L’en-tête DKIM est l’un des nombreux en-têtes joints à un e-mail. La plupart des applications de messagerie n’affichent pas l’en-tête lors de l’affichage d’un e-mail, sauf si l’utilisateur sélectionne certaines options. Dans Gmail, par exemple, les utilisateurs peuvent afficher l’en-tête d’un e-mail en cliquant sur les trois points verticaux en haut à droite de l’e-mail, puis en cliquant sur « Afficher l’original ».

Voici un exemple d’en-tête DKIM :

`v=1;a=rsa-sha256;d=example.com;s=bigemail;h=from:to:subject;bh=uMixy0BsCqhbru4fqPZQdeZY5Pq865sNAnOAxNgUS0s=;b=LiIvJeRyqMo0gngiCygwpiKphJjYezb5kXBKCNj8DqRVcCk7obK6OUg4o+EufEbBtRYQfQhgIkx5m70IqA6dP+DBZUcsJyS9C+vm2xRK7qyHi2hUFpYS5pkeiNVoQk/Wk4wZG4tu/g+OA49mS7VX+64FXr79MPwOMRRmJ3lNwJU=`


`v=` indique quelle version de DKIM est utilisée.  
`a=` est l’algorithme utilisé pour calculer la signature numérique, ou `bh`, ainsi que pour générer le hachage du corps de l’e-mail, ou . Dans cet exemple, RSA-SHA-256 est utilisé (RSA utilisant SHA-256 comme fonction de hachage pour la signature numérique et SHA-256 pour le hachage du corps).  
`d=` est le nom de domaine de l’expéditeur.  
`s=` est le sélecteur que le serveur de réception doit utiliser pour rechercher l’enregistrement DNS.  
`h=` répertorie les champs d’en-tête utilisés pour créer la signature numérique, ou . Dans ce cas, les en-têtes from, to et subject sont utilisés. Si Bob a envoyé un e-mail à Alice en utilisant le domaine example.com et que la ligne d’objet était « Recette de cheesecake », le contenu utilisé ici serait « bob@example.com » + « alice@example.com » + « Recette de cheesecake ». (Ce contenu serait également canonisé – mis dans un format standardisé.)  
`bh=` est le hachage du corps de l’e-mail. Un hachage est le résultat d’une fonction mathématique spécialisée appelée fonction de hachage. Ceci est inclus pour que le serveur de messagerie récepteur puisse calculer la signature avant le chargement de l’ensemble du corps de l’e-mail, car les corps des e-mails peuvent être de n’importe quelle longueur et leur chargement peut prendre beaucoup de temps dans certains cas.  
`b=` est la **signature numérique**, générée à partir de `h` et `bh` et signée avec la clé privée.  
La signature numérique `b=` permet au serveur récepteur de s'**authentifier le serveur d’envoi** et de **s'assurer de l’intégrité** (que l’e-mail n’a pas été altéré).  

Pour ce faire, le serveur du destinataire prend le même contenu que celui répertorié dans `h=` et dans le hachage du corps du mail `bh=`  et utilise la clé publique de l’enregistrement DKIM pour vérifier si la signature numérique est valide. **Si la bonne clé privée a été utilisée et si le contenu (en-têtes et corps) n’a pas été modifié, l’e-mail passe le contrôle DKIM**.  

#### 🔄 Quel est le lien entre DKIM et DMARC ?  
DMARC est une méthode d’authentification des e-mails basée sur DKIM et SPF. DMARC décrit ce qu’il faut faire avec un e-mail qui échoue à SPF et DKIM. Ensemble, SPF, DKIM et DMARC contribuent à prévenir le spam et l’usurpation d’identité par e-mail. À l’instar des enregistrements DKIM, les politiques DMARC sont stockées sous forme d’enregistrements DNS TXT.


#### Qu’est-ce que DMARC ?
DMARC (_Domain-based Message Authentication Reporting and Conformance_) est **une méthode d’authentification des messages électroniques**. Une politique DMARC indique à un serveur de messagerie récepteur ce qu’il doit faire après avoir vérifié les enregistrements SPF (_Sender Policy Framework_) et DKIM (_DomainKeys Identified Mail_) d’un domaine, qui sont des méthodes d’authentification de courrier électronique supplémentaires.

Ensemble, DMARC, DKIM et SPF fonctionnent comme une vérification des antécédents des expéditeurs d’e-mails, pour s’assurer qu’ils sont vraiment bien ceux qu’ils prétendent être.

Par exemple, imaginez qu’un spammeur envoie un e-mail à partir de l’adresse « trustworthy@example.com », alors qu’il n’est pas autorisé à envoyer des e-mails à partir du domaine « example.com ». Le spammeur le ferait en remplaçant l’en-tête « De » dans l’e-mail par « trustworthy@example.com » - il n’enverrait pas d’e-mail à partir du serveur de messagerie example.com réel. Les serveurs de messagerie qui reçoivent cet e-mail peuvent utiliser DMARC, SPF et DKIM pour découvrir qu’il s’agit d’un e-mail non autorisé, et ils peuvent marquer le message comme spam ou refuser de le remettre.


#### Fonctionnement de la politique DMARC
Une politique DMARC détermine ce qu’il advient d’un e-mail une fois qu’il a été vérifié par rapport aux enregistrements SPF et DKIM. Un e-mail réussit ou échoue SPF et DKIM. La politique DMARC détermine si l’échec entraîne le marquage de l’e-mail comme spam, son blocage ou sa livraison à son destinataire. (Les serveurs de messagerie peuvent toujours marquer les e-mails comme spam s’il n’y a pas d’enregistrement DMARC, mais DMARC fournit des instructions plus claires sur le moment de le faire.)

La politique de domaine d'exemple.com peut être la suivante :

		« Si un e-mail échoue aux tests DKIM et SPF, marquez-le comme spam. »

Ces politiques ne sont pas enregistrées sous forme de phrases lisibles par l’homme, mais plutôt sous forme de commandes lisibles par machine afin que les services de messagerie puissent les interpréter automatiquement. Cette politique DMARC ressemblerait en fait à :

`v=DMARC1; p=quarantine; adkim=s; aspf=s;`

**Qu’est-ce que cela signifie ?**

`v=DMARC1` indique que cet enregistrement TXT contient une politique DMARC et doit être interprété comme tel par les serveurs de messagerie.  
`p=quarantine` indique que les serveurs de messagerie doivent « mettre en quarantaine » les e-mails qui échouent à DKIM et SPF, en les considérant comme potentiellement du spam. D’autres paramètres sont possibles :  
- `p=none` qui autorise les e-mails qui ne passent pas quand même, et   
- `p=reject`, qui indique aux serveurs de messagerie de bloquer les e-mails qui échouent.  
`adkim=s` signifie que les contrôles DKIM sont « stricts ». Il peut également être défini sur « détendu » en remplaçant le `s` par un `r`, comme `adkim=r`.  
`aspf=s` est la même chose que `adkim=s`, mais pour SPF  

**🧨 Note**
Notez que `aspf`et `adkim` sont facultatifs. L’attribut `p=` est ce qui indique l'action que les serveurs de messagerie doivent réaliser avec les e-mails qui échouent à SPF et DKIM.


Si l’administrateur du domaine _example.com_ voulait rendre cette politique encore plus stricte et signaler plus fortement aux serveurs de messagerie de considérer les messages non autorisés comme spam, ils ajusteraient l’attribut « p= » comme suit :

`v=DMARC1; p=reject; adkim=s; aspf=s;`

Une traduction littérale serait : « _Si un e-mail échoue aux tests DKIM et SPF, ne le livrez pas_ ».



#### Les rapports DMARC  
Les politiques DMARC peuvent contenir des instructions pour envoyer des rapports sur les e-mails qui réussissent ou échouent DKIM ou SPF. En règle générale, les administrateurs configurent des rapports à envoyer à un service tiers qui les réduit à une forme plus digeste, afin qu’ils ne soient pas submergés d’informations. Les rapports DMARC sont extrêmement importants car ils fournissent aux administrateurs les informations dont ils ont besoin pour décider comment ajuster leurs politiques DMARC - par exemple, si leurs e-mails légitimes échouent SPF et DKIM, ou si un spammeur essaie d’envoyer des e-mails illégitimes.  

L’administrateur d'_example.com_ ajouterait la partie `rua` de cette politique pour envoyer ses rapports DMARC à un service tiers (avec une adresse e-mail de « example@third-party-example.com »)  

`v=DMARC1; p=reject; adkim=s; aspf=s; rua=mailto:example@third-party-example.com;`  



#### L'enregistrement DMARC  
Un enregistrement DMARC stocke la politique DMARC d’un domaine. Les enregistrements DMARC sont stockés dans le système de noms de domaine (DNS) en tant qu’enregistrements DNS TXT. Nous avons vu précédemment qu'un enregistrement DNS TXT peut contenir presque n’importe quel texte qu’un administrateur de domaine souhaite associer à son domaine. DMARC ne fait pas exception  


**🧨 Note**
Notez qu’un enregistrement DMARC est un enregistrement TXT DNS qui contient une politique DMARC, et non un type d’enregistrement DNS spécialisé.



La politique DMARC du domaine _example.com_ pourrait ressembler à ceci :


| Nom                              | Type | Contenu                                                                     | TTL  |
| -------------------------------- | ---- | --------------------------------------------------------------------------- | ---- |
| `_dmarc.example.com` | TXT | v=DMARC1; p=quarantine; adkim=r; aspf=r; rua=mailto:example@third-party-example.com | 32600 |
Dans cet enregistrement TXT, la politique DMARC est contenue dans le champ « Contenu ».

#### Et pour les domaines qui n'envoient pas d'emails ?
Nous avons vu qu'il est tout à fait possible de configurer notre serveur mail en réception uniquement. Cela n'empêche pas d'avoir un enregistrement DMARC pour appliquer une politique de filtrage (rejette tous les e-mails qui échouent à SPF et DKIM, c’est-à-dire tous les e-mails envoyés par ce domaine).

En d’autres termes, si example.com n’était pas configuré pour envoyer des e-mails, tous les e-mails échoueraient à SPF et DKIM et seraient rejetés.
