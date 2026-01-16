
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




# Pour aller plus loin ...



### Le champ _Received_

Le champ **"Received"** dans l'en-tête d'un email est un enregistrement technique ajouté par chaque serveur de messagerie (MTA, _Mail Transfer Agent_) qui traite le message lors de son acheminement. Il permet de tracer le parcours de l'email depuis son expéditeur jusqu'à son destinataire.

#### **Structure typique d'un champ "Received"**

Un champ "Received" contient généralement les informations suivantes :
```

Received: from [nom_du_serveur_émetteur] (IP: [adresse_IP])
          by [nom_du_serveur_récepteur] (IP: [adresse_IP])
          with [protocole_utilisé, ex: ESMTP/ESMTPS]
          id [ID_du_message];
          [date_et_heure] [fuseau_horaire]
```

Exemple concret :
```
Received: from mail.example.com (192.0.2.1)
          by mx.google.com (203.0.113.5)
          with ESMTPS id AB12345XYZ;
          Fri, 16 Jan 2026 14:30:00 +0100
```
#### **Rôle du champ "Received"**

1. **Traçabilité** : Il permet de suivre le chemin emprunté par l'email à travers les différents serveurs (MTA).
2. **Détection des spams et usurpations** :
    - Si un email prétend provenir d'un domaine mais que le champ "Received" montre une IP suspecte, cela peut indiquer une tentative de phishing ou de spoofing.
    - Les filtres anti-spam (comme SpamAssassin) analysent ces en-têtes pour détecter les anomalies.
3. **Diagnostic des problèmes de livraison** :
    - En cas de non-livraison, les administrateurs peuvent identifier à quel serveur le message s'est arrêté.
4. **Authentification** :
    - Les mécanismes comme **SPF**, **DKIM** et **DMARC** (détaillés ci-dessous) utilisent ces informations pour vérifier la légitimité de l'email.

---

---

## **Protocoles d'authentification des emails : DKIM, SPF et DMARC**

Ces trois protocoles travaillent ensemble pour **lutter contre l'usurpation d'identité (spoofing), le phishing et les spams**. Ils permettent aux serveurs récepteurs de vérifier que :

- L'email provient bien du domaine qu'il prétend représenter.
- Le message n'a pas été altéré pendant le transit.

---

### **1. SPF (Sender Policy Framework) – RFC 7208**

#### **Rôle**

SPF est un mécanisme d'authentification qui **vérifie si l'IP du serveur émetteur est autorisée à envoyer des emails pour un domaine donné**. Il empêche les attaquants d'usurper l'identité d'un domaine en envoyant des emails depuis des serveurs non autorisés.

#### **Fonctionnement**

1. **Configuration côté expéditeur** :
    
    - Le propriétaire du domaine publie un **enregistrement TXT** dans son DNS, listant les IPs ou serveurs autorisés à envoyer des emails pour ce domaine.
    - Exemple d'enregistrement SPF :
	        
        example.com. IN TXT "v=spf1 ip4:192.0.2.1 include:_spf.google.com ~all"
        
	- v=spf1 : Version du SPF.
        - ip4:192.0.2.1 : Autorise l'IP 192.0.2.1.
        - include:_spf.google.com : Inclut les serveurs autorisés par Google (utile si on utilise Gmail).
        - ~all : Politique par défaut ("SoftFail" – les emails non conformes sont marqués comme suspects mais pas rejetés).
        
1. **Vérification côté récepteur** :
    
    - Lorsqu'un email arrive, le serveur récepteur extrait le domaine de l'expéditeur (champ Return-Path ou HELO).
    - Il interroge le DNS pour récupérer l'enregistrement SPF du domaine.
    - Il compare l'IP du serveur émetteur avec les IPs autorisées dans l'enregistrement SPF.
    - Résultat possible :
        - **Pass** : L'IP est autorisée → email accepté.
        - **Fail** : L'IP n'est pas autorisée → email rejeté ou marqué comme spam.
        - **SoftFail (~all)** : L'IP n'est pas explicitement autorisée, mais le serveur peut accepter le message avec un avertissement.
        - **Neutral (?all)** : Aucune politique définie → le serveur décide seul.

#### **Limites de SPF**

- Ne vérifie que l'IP, pas le contenu du message (risque de modification en transit).
- Ne fonctionne pas si l'email est transféré (_forwarded_) par un autre serveur (l'IP change).
- Ne protège pas contre l'usurpation du champ From: (seulement Return-Path).

---

### **2. DKIM (DomainKeys Identified Mail) – RFC 6376**

#### **Rôle**

DKIM permet de **signer numériquement un email** pour :

- Garantir que le message n'a pas été altéré pendant le transit.
- Vérifier que l'email provient bien du domaine indiqué dans le champ From:.

#### **Fonctionnement**

1. **Configuration côté expéditeur** :
    
    - Le domaine génère une **paire de clés cryptographiques** (privée/publique).
    - La **clé privée** est utilisée par le serveur de messagerie pour signer les emails sortants.
    - La **clé publique** est publiée dans un **enregistrement TXT DNS** sous la forme :
        
        selector1._domainkey.example.com. IN TXT "v=DKIM1; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA..."
        
        - selector1 : Identifiant du sélecteur (permet de gérer plusieurs clés).
        - v=DKIM1 : Version de DKIM.
        - k=rsa : Algorithme de chiffrement (RSA).
        - p= : Clé publique encodée en Base64.
        
1. **Signature de l'email** :
    
    - Le serveur émetteur :
        - Sélectionne les champs de l'en-tête à signer (ex: From, To, Subject, Date).
        - Génère un **hash** de ces champs + du corps du message.
        - Signe ce hash avec la clé privée.
        - Ajoute une en-tête DKIM-Signature dans l'email :
            
            DKIM-Signature: v=1; a=rsa-sha256; d=example.com; s=selector1;
                            h=from:to:subject:date; bh=abc123...; b=xyz456...
            
            - d= : Domaine signataire.
            - s= : Sélecteur DKIM.
            - h= : Champs de l'en-tête signés.
            - bh= : Hash du corps du message.
            - b= : Signature encodée en Base64.
            
1. **Vérification côté récepteur** :
    
    - Le serveur récepteur :
        - Extrait le domaine (d=) et le sélecteur (s=) de l'en-tête DKIM-Signature.
        - Récupère la clé publique dans le DNS (selector1._domainkey.example.com).
        - Recalcule le hash des champs signés (h=).
        - Vérifie la signature avec la clé publique.
    - Résultat possible :
        - **Pass** : La signature est valide → email authentifié.
        - **Fail** : La signature est invalide (message modifié ou clé incorrecte) → email rejeté ou marqué comme suspect.

#### **Avantages de DKIM**

- Protège contre la modification du message en transit.
- Permet de lier le domaine From: à une signature cryptographique.
- Fonctionne même après un transfert (_forwarding_) de l'email.

#### **Limites de DKIM**

- Ne vérifie pas si l'IP est autorisée (contrairement à SPF).
- Une clé compromise peut permettre à un attaquant de signer des emails frauduleux.

---

### **3. DMARC (Domain-based Message Authentication, Reporting & Conformance) – RFC 7489**

#### **Rôle**

DMARC est un **protocole de politique et de reporting** qui :

- **Combine SPF et DKIM** pour une authentification plus robuste.
- **Définit une politique** pour les emails qui échouent à SPF ou DKIM (rejet, quarantaine, ou aucun traitement).
- **Fournit des rapports** aux expéditeurs sur les tentatives d'usurpation.

#### **Fonctionnement**

1. **Configuration côté expéditeur** :
    
    - Le domaine publie un **enregistrement TXT DNS** pour DMARC :
        
        _dmarc.example.com. IN TXT "v=DMARC1; p=reject; rua=mailto:dmarc-reports@example.com; ruf=mailto:dmarc-failures@example.com; pct=100"
        
        - v=DMARC1 : Version de DMARC.
        - p=reject : Politique pour les emails échouant SPF/DKIM (autres options : none, quarantine).
        - rua= : Adresse pour recevoir les **rapports agrégés** (statistiques).
        - ruf= : Adresse pour recevoir les **rapports forensiques** (détails sur les échecs).
        - pct=100 : Pourcentage d'emails soumis à DMARC (ici, 100%).
2. **Vérification côté récepteur** :
    
    - Le serveur récepteur :
        1. Vérifie **SPF** (alignement du domaine Return-Path avec From:).
        2. Vérifie **DKIM** (signature valide et alignement du domaine d= avec From:).
        3. Applique la **politique DMARC** si :
            - SPF **ou** DKIM échoue.
            - Les domaines ne sont pas alignés (ex: From: paypal.com mais SPF/DKIM pour fraud.com).
        4. Envoie un **rapport** à l'expéditeur (si configuré).
3. **Alignement des domaines (Key Concept)** :
    
    - DMARC exige que le domaine dans le champ From: **corresponde** à :
        - Le domaine SPF (Return-Path) **ou**
        - Le domaine DKIM (d= dans la signature).
    - Exemple :
        - Si From: user@example.com :
            - SPF doit passer pour example.com (ou un sous-domaine).
            - **Ou** DKIM doit avoir d=example.com.
4. **Politiques DMARC** :
    
    - p=none : Aucune action (mode surveillance, rapports seulement).
    - p=quarantine : Marquer comme spam les emails échouant.
    - p=reject : Rejeter les emails échouant.

#### **Exemple de flux DMARC**

1. Un email prétend venir de bank@example.com.
2. Le serveur récepteur vérifie :
    - SPF : Return-Path: bounce@fraud.com → **Échec** (domaine non aligné).
    - DKIM : d=fraud.com → **Échec** (domaine non aligné).
3. DMARC détecte que **ni SPF ni DKIM ne sont alignés** avec From: bank@example.com.
4. Politique p=reject → **L'email est rejeté**.

#### **Avantages de DMARC**

- Réduit fortement le phishing et l'usurpation d'identité.
- Fournit une **visibilité** sur les tentatives d'abus via les rapports.
- Permet une **transition progressive** (p=none → p=quarantine → p=reject).

#### **Limites de DMARC**

- Nécessite une **configuration correcte de SPF et DKIM**.
- Les **forwarders** (transféreurs d'emails) peuvent casser l'alignement SPF/DKIM.
- Certains services tiers (newsletters) peuvent ne pas être compatibles.



### **Pourquoi ces protocoles sont-ils essentiels ?**

- **Réduction du phishing** : Empêche les attaquants d'usurper des domaines légitimes (ex: support@paypal.com).
- **Amélioration de la délivrabilité** : Les emails authentifiés sont moins susceptibles d'être marqués comme spam.
- **Transparence** : Les rapports DMARC permettent de détecter les tentatives d'abus.
- **Conformité** : Certaines réglementations (comme le **RGPD** en Europe) encouragent l'utilisation de ces protocoles pour protéger les données.

---

### **Bonnes pratiques pour les administrateurs**

1. **Commencer par SPF** :
    - Lister toutes les IPs autorisées à envoyer des emails pour le domaine.
    - Utiliser ~all en phase de test, puis passer à -all (Fail strict) en production.
2. **Configurer DKIM** :
    - Générer une paire de clés (RSA 2048 bits recommandé).
    - Publier la clé publique dans le DNS.
    - Tester la signature avec des outils comme [MXToolbox](https://mxtoolbox.com/).
3. **Déployer DMARC progressivement** :
    - Commencer avec p=none et analyser les rapports.
    - Corriger les problèmes (ex: services tiers non couverts par SPF/DKIM).
    - Passer à p=quarantine puis p=reject.
4. **Surveiller les rapports** :
    - Les rapports DMARC (rua) montrent quels emails passent/échouent.
    - Identifier les sources légitimes non couvertes (ex: services de marketing).
5. **Gérer les forwarders** :
    - Certains services (comme les listes de diffusion) modifient les emails, cassant DKIM.
    - Solutions :
        - Utiliser des **sous-domaines** pour les newsletters (ex: news.example.com).
        - Configurer des **exceptions DMARC** pour certains expéditeurs.





### **Exemple concret d'en-têtes avec SPF, DKIM et DMARC**

```plaintext
Return-Path: <bounce@news.example.com>
Received: from mail.example.com (192.0.2.1) by mx.google.com (203.0.113.5) with ESMTPS id AB123;
          Fri, 16 Jan 2026 14:30:00 +0100
DKIM-Signature: v=1; a=rsa-sha256; d=example.com; s=selector1;
                h=from:to:subject:date; bh=abc123...; b=xyz456...
From: "Example Team" <noreply@example.com>
To: user@gmail.com
Subject: Your monthly newsletter
Authentication-Results: mx.google.com;
       dkim=pass (2048-bit key) header.i=@example.com;
       spf=pass (google.com: domain of bounce@news.example.com designates 192.0.2.1 as permitted sender);
       dmarc=pass (p=reject sp=reject) d=example.com
```

---

### **Conclusion**

- **SPF** vérifie **qui** peut envoyer des emails pour un domaine.
- **DKIM** vérifie **l'intégrité** du message et son origine.
- **DMARC** **combine les deux** et définit une politique claire pour les échecs.

En implémentant ces trois protocoles, les organisations peuvent **réduire drastiquement les risques de phishing, améliorer la délivrabilité de leurs emails et renforcer la confiance dans leurs communications**. Une configuration progressive (en commençant par p=none dans DMARC) est recommandée pour éviter les perturbations.


























Le **DNS (Domain Name System)** joue un rôle **central et indispensable** dans le fonctionnement des protocoles de messagerie (SMTP, POP3, IMAP) et des mécanismes d'authentification (SPF, DKIM, DMARC). Sans le DNS, ces protocoles ne pourraient pas fonctionner correctement, car il sert de **base de données distribuée** pour la configuration, la routage et la vérification des emails.

---

## **1. Rôle du DNS dans les protocoles de messagerie classiques**

### **a) SMTP (Simple Mail Transfer Protocol) – RFC 5321**

Le DNS est **essentiel** pour :

1. **Résolution des noms de domaine en IPs** :
    
    - Lorsqu'un serveur SMTP (ex: mx.google.com) doit envoyer un email à @example.com, il interroge le DNS pour trouver :
        - **L'enregistrement MX (Mail eXchange)** :
            
            Plaintext
            
            ```plaintext
            example.com. IN MX 10 mail1.example.com.
            example.com. IN MX 20 mail2.example.com.
            ```
            
            - Ces enregistrements indiquent **quels serveurs acceptent les emails** pour example.com.
            - La priorité est définie par le nombre (10 = priorité plus haute que 20).
        - **L'enregistrement A/AAAA** des serveurs MX :
            
            Plaintext
            
            ```plaintext
            mail1.example.com. IN A 192.0.2.1
            mail2.example.com. IN A 192.0.2.2
            ```
            
            - Convertit mail1.example.com en une **IPv4 (A)** ou **IPv6 (AAAA)**.
2. **Vérification de l'existence du domaine** :
    
    - Avant d'accepter un email, un serveur SMTP peut vérifier si le domaine de l'expéditeur (@example.com) existe via un **enregistrement SOA (Start of Authority)** ou **A/AAAA**.
3. **Reverse DNS (PTR) pour l'anti-spam** :
    
    - Les serveurs récepteurs vérifient que **l'IP du serveur émetteur** a un **enregistrement PTR** (Pointer) qui pointe vers un nom de domaine valide.
    - Exemple :
        
        Plaintext
        
        ```plaintext
        1.2.0.192.in-addr.arpa. IN PTR mail1.example.com.
        ```
        
    - Une **correspondance entre l'IP, le PTR et le nom du serveur** (HELO/EHLO) est souvent exigée pour éviter d'être marqué comme spam.
4. **Extensions SMTP (ESMTP) et DNS** :
    
    - Certains mécanismes comme **DANE (DNS-based Authentication of Named Entities, RFC 6698)** utilisent le DNS pour publier des **certificats TLS** (via des enregistrements **TLSA**), permettant une connexion SMTP sécurisée et authentifiée.

---

### **b) POP3 (Post Office Protocol) et IMAP (Internet Message Access Protocol)**

Le DNS intervient principalement pour :

1. **Résolution des serveurs de réception** :
    
    - Les clients email (Outlook, Thunderbird) utilisent le DNS pour trouver :
        - Le serveur **POP3/IMAP** via un **enregistrement A/AAAA** :
            
            Plaintext
            
            ```plaintext
            pop.example.com. IN A 192.0.2.3
            imap.example.com. IN A 192.0.2.4
            ```
            
        - Ou via un **enregistrement SRV** (moins courant mais possible) :
            
            Plaintext
            
            ```plaintext
            _imap._tcp.example.com. IN SRV 0 1 993 imap.example.com.
            ```
            
2. **Authentification et sécurité** :
    
    - Les connexions **POP3S/IMAPS** (versions sécurisées avec TLS) peuvent utiliser **DANE** (via des enregistrements TLSA) pour valider les certificats SSL/TLS du serveur.

---

## **2. Rôle du DNS dans les protocoles d'authentification (SPF, DKIM, DMARC)**

Ces protocoles **dépendent entièrement du DNS** pour publier leurs règles et clés de vérification.

### **a) SPF (Sender Policy Framework)**

- **Mécanisme** : SPF utilise un **enregistrement TXT** dans le DNS pour lister les IPs/serveurs autorisés à envoyer des emails pour un domaine.
- **Exemple d'enregistrement DNS** :
    
    Plaintext
    
    ```plaintext
    example.com. IN TXT "v=spf1 ip4:192.0.2.1 include:_spf.google.com ~all"
    ```
    
- **Processus de vérification** :
    1. Le serveur récepteur extrait le domaine du Return-Path (ex: bounce@example.com).
    2. Il interroge le DNS pour récupérer l'enregistrement TXT de example.com.
    3. Il compare l'IP du serveur émetteur avec les règles SPF.
- **Dépendance au DNS** :
    - **Sans DNS, impossible de récupérer la politique SPF** → tous les emails seraient considérés comme non authentifiés.
    - **Latence DNS** : Un DNS lent peut retarder la vérification SPF (d'où l'importance des **timeouts DNS** dans les serveurs SMTP).

---

### **b) DKIM (DomainKeys Identified Mail)**

- **Mécanisme** : DKIM utilise le DNS pour publier la **clé publique** nécessaire à la vérification de la signature.
- **Exemple d'enregistrement DNS** :
    
    Plaintext
    
    ```plaintext
    selector1._domainkey.example.com. IN TXT "v=DKIM1; k=rsa; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8..."
    ```
    
    - Le selector1 permet de gérer plusieurs clés (rotation, différents services).
- **Processus de vérification** :
    1. Le serveur récepteur extrait le selector et le domaine (d=) de l'en-tête DKIM-Signature.
    2. Il construit le nom DNS : selector1._domainkey.example.com.
    3. Il récupère la clé publique via une requête **TXT**.
    4. Il vérifie la signature avec la clé publique.
- **Dépendance au DNS** :
    - **La clé publique doit être accessible** : Si le DNS ne répond pas, DKIM échoue.
    - **Taille des enregistrements** : Les clés DKIM (surtout RSA 2048 bits) peuvent être longues → risque de troncature si le DNS ne supporte pas les grandes réponses (problème rare avec DNS moderne).
    - **Délai de propagation** : Une mise à jour de clé DKIM peut prendre jusqu'à 48h pour se propager (TTL à configurer judicieusement).

---

### **c) DMARC (Domain-based Message Authentication, Reporting & Conformance)**

- **Mécanisme** : DMARC publie sa politique via un **enregistrement TXT** sur _dmarc.example.com.
- **Exemple d'enregistrement DNS** :
    
    Plaintext
    
    ```plaintext
    _dmarc.example.com. IN TXT "v=DMARC1; p=reject; rua=mailto:dmarc-reports@example.com; ruf=mailto:dmarc-failures@example.com"
    ```
    
- **Processus de vérification** :
    1. Le serveur récepteur extrait le domaine du champ From: (ex: @example.com).
    2. Il interroge _dmarc.example.com pour récupérer la politique.
    3. Il applique les règles SPF/DKIM et la politique DMARC (p=reject, p=quarantine, etc.).
- **Dépendance au DNS** :
    - **Disponibilité critique** : Si le DNS ne répond pas, DMARC ne peut pas être appliqué (comportement par défaut souvent permissif).
    - **Rapports DMARC** : Les adresses rua/ruf doivent être valides et accessibles via DNS (enregistrement MX pour les emails de rapport).

---

## **3. Autres protocoles et extensions liés au DNS**

### **a) DANE (DNS-based Authentication of Named Entities) – RFC 6698**

- **Rôle** : Permet de lier un **certificat TLS** à un nom de domaine via un **enregistrement TLSA** dans le DNS.
    - Utilisé pour sécuriser SMTP (SMTPS), IMAP (IMAPS), etc.
- **Exemple d'enregistrement DNS** :
    
    Plaintext
    
    ```plaintext
    _25._tcp.mail.example.com. IN TLSA 3 1 1 86B4... (empreinte du certificat)
    ```
    
- **Avantages** :
    - Évite les attaques **MITM (Man-in-the-Middle)** en vérifiant le certificat via le DNS (alternative aux autorités de certification traditionnelles).
- **Inconvénients** :
    - Complexité de gestion (nécessite des mises à jour DNS à chaque renouvellement de certificat).
    - Peu déployé en pratique (sauf pour des usages spécifiques comme le **SMTP sécurisé**).

---

### **b) MTA-STS (SMTP MTA Strict Transport Security) – RFC 8461**

- **Rôle** : Similaire à **HTTPS (HSTS)**, mais pour SMTP. Force le chiffrement TLS pour les emails.
- **Mécanisme DNS** :
    - Publie une politique via un **enregistrement TXT** :
        
        Plaintext
        
        ```plaintext
        _mta-sts.example.com. IN TXT "v=STSv1; id=20230815T000000Z;"
        ```
        
    - Le fichier de politique est hébergé sur https://mta-sts.example.com/.well-known/mta-sts.txt.
- **Dépendance au DNS** :
    - Le DNS pointe vers l'emplacement de la politique (via un enregistrement TXT initial).
    - Nécessite un **DNS sécurisé (DNSSEC)** pour éviter les attaques de spoofing.

---

### **c) DNSSEC (DNS Security Extensions) – RFC 4033**

- **Rôle** : Sécurise les réponses DNS avec des **signatures cryptographiques**, empêchant les attaques comme le **DNS spoofing** ou le **cache poisoning**.
- **Impact sur la messagerie** :
    - **SPF/DKIM/DMARC** : Si un attaquant modifie une réponse DNS (ex: remplacer la clé DKIM), DNSSEC détecte la falsification.
    - **DANE/MTA-STS** : Ces protocoles **exigent DNSSEC** pour être pleinement sécurisés.
- **Exemple d'enregistrement DNSSEC** :
    
    Plaintext
    
    ```plaintext
    example.com. IN RRSIG TXT 8 2 3600 20260215000000 20251217000000 12345 example.com. abcdef...
    ```
    
    - RRSIG : Signature de l'enregistrement TXT (ex: SPF/DKIM/DMARC).

---

## **4. Problèmes courants liés au DNS dans la messagerie**

|Problème|Cause possible|Impact|Solution|
|---|---|---|---|
|**DNS non résolu**|Serveur DNS indisponible, mauvaise config|Échec de livraison (SMTP), échec SPF/DKIM/DMARC|Vérifier la connectivité DNS, utiliser des serveurs DNS redondants.|
|**Propagation lente**|TTL trop élevé, changements récents|Retards dans la mise à jour des enregistrements (ex: nouvelle IP SPF)|Réduire le TTL avant une mise à jour, puis le remettre à une valeur haute.|
|**Enregistrements manquants**|Oubli de configurer MX, SPF, DKIM, etc.|Emails rejetés ou marqués comme spam|Auditer les enregistrements DNS avec dig, nslookup, ou des outils comme MXToolbox.|
|**Taille des réponses DNS**|Clés DKIM trop longues|Troncature des enregistrements → échec DKIM|Utiliser des clés RSA 1024 bits (ou 2048 bits avec un DNS moderne).|
|**DNSSEC mal configuré**|Signatures invalides ou expirées|Échec de validation DANE/MTA-STS|Vérifier les signatures avec delv ou [DNSViz](https://dnsviz.net/).|
|**Reverse DNS missing/mismatch**|Pas d'enregistrement PTR pour l'IP SMTP|Emails rejetés ou spam (politique anti-spam stricte)|Configurer un PTR valide pour les IPs des serveurs SMTP.|
|**Blacklisting DNS (DNSBL)**|IP listée dans une liste noire (ex: Spamhaus)|Rejet des emails par les serveurs récepteurs|Demander une délestation, corriger la source du spam.|

---

## **5. Outils pour diagnostiquer les problèmes DNS liés à la messagerie**

|Outil|Description|Exemple de commande/URL|
|---|---|---|
|**dig**|Interroge le DNS pour récupérer des enregistrements (MX, TXT, etc.).|dig TXT example.com|
|**nslookup**|Alternative à dig pour les requêtes DNS.|nslookup -type=MX example.com|
|**MXToolbox**|Outil en ligne pour vérifier SPF, DKIM, DMARC, blacklists.|[https://mxtoolbox.com/](https://mxtoolbox.com/)|
|**DNSViz**|Analyse DNSSEC et visualise la chaîne de confiance.|[https://dnsviz.net/](https://dnsviz.net/)|
|**Google Admin Toolbox**|Vérifie les enregistrements MX, SPF, DKIM, DMARC.|[https://toolbox.googleapps.com/](https://toolbox.googleapps.com/)|
|**delv**|Outil avancé pour déboguer DNSSEC.|delv @8.8.8.8 selector1._domainkey.example.com TXT|
|**Postmark DMARC Analyzer**|Analyse les rapports DMARC.|[https://dmarc.postmarkapp.com/](https://dmarc.postmarkapp.com/)|

---

## **6. Bonnes pratiques pour optimiser l'utilisation du DNS en messagerie**

1. **Utiliser des TTL adaptés** :
    - **TTL court (300-600s)** avant une mise à jour (ex: changement d'IP SPF).
    - **TTL long (86400s)** en production pour réduire la charge DNS.
2. **Sécuriser le DNS avec DNSSEC** :
    - Empêche les attaques de spoofing sur les enregistrements SPF/DKIM/DMARC.
3. **Monitorer les enregistrements critiques** :
    - Surveiller les changements non autorisés (ex: modification malveillante d'un enregistrement MX).
    - Outils : [DNS Check by SolarWinds](https://www.solarwinds.com/free-tools/dns-check), [UptimeRobot](https://uptimerobot.com/).
4. **Éviter les enregistrements DNS trop longs** :
    - Pour DKIM, privilégier des clés **RSA 1024 bits** (ou 2048 bits avec un DNS moderne).
    - Fractionner les enregistrements SPF complexes avec des include.
5. **Configurer correctement le Reverse DNS (PTR)** :
    - Assurer que l'IP du serveur SMTP a un PTR valide pointant vers son nom (ex: mail.example.com).
6. **Tester les changements avant déploiement** :
    - Utiliser des outils comme [DNS Checker](https://dnschecker.org/) pour vérifier la propagation.
    - Valider SPF/DKIM/DMARC avec des services comme [Mail-Tester](https://www.mail-tester.com/).
7. **Externaliser le DNS si nécessaire** :
    - Utiliser des fournisseurs DNS fiables (Cloudflare, AWS Route 53, Google Cloud DNS) pour une haute disponibilité.

---

## **7. Exemple complet : Flux d'un email avec interactions DNS**

1. **Envoi de l'email** (user@example.com → dest@domain.com) :
    
    - Le client SMTP (ex: Gmail) résout le **MX de domain.com** via DNS :
        
        Plaintext
        
        ```plaintext
        domain.com. IN MX 10 mail.domain.com.
        mail.domain.com. IN A 203.0.113.10
        ```
        
    - Il se connecte à 203.0.113.10 (port 25) pour envoyer l'email.
2. **Réception et vérifications** :
    
    - Le serveur de domain.com : a. **Vérifie SPF** :
        - Extrait Return-Path: bounce@example.com.
        - Interroge le DNS pour example.com TXT → récupère la politique SPF.
        - Compare l'IP de l'émetteur (192.0.2.1) avec les IPs autorisées. b. **Vérifie DKIM** :
        - Extrait d=example.com et selector1 de l'en-tête DKIM-Signature.
        - Interroge selector1._domainkey.example.com TXT → récupère la clé publique.
        - Vérifie la signature. c. **Applique DMARC** :
        - Interroge _dmarc.example.com TXT → récupère la politique (p=reject).
        - Vérifie l'alignement SPF/DKIM avec From: user@example.com.
        - Si tout passe, l'email est accepté. Sinon, il est rejeté/quarantiné.
3. **Livraison à l'utilisateur final** :
    
    - Le destinataire utilise **IMAP/POP3** pour récupérer l'email :
        - Résolution DNS de imap.domain.com (enregistrement A/AAAA).
        - Connexion sécurisée (IMAPS) avec validation du certificat (éventuellement via DANE).

---

## **8. Conclusion : Le DNS comme pierre angulaire de la messagerie**

- **Sans DNS, aucun protocole de messagerie ne fonctionne** :
    - **SMTP** : Impossible de trouver les serveurs MX pour acheminer les emails.
    - **POP3/IMAP** : Impossible de localiser les serveurs de réception.
    - **SPF/DKIM/DMARC** : Impossible de récupérer les politiques ou clés de vérification.
- **Le DNS doit être** :
    - **Disponible** (redondance, TTL adaptés).
    - **Sécurisé** (DNSSEC, protection contre les attaques).
    - **Correctement configuré** (enregistrements MX, TXT, PTR valides).
- **Les bonnes pratiques** :
    - Auditer régulièrement les enregistrements DNS (outils comme dig, MXToolbox).
    - Surveiller les changements (DNSSEC, alertes).
    - Tester les configurations avant déploiement (sandbox, outils de validation).

---

### **Résumé visuel des dépendances**

Mermaid

```mermaid
graph TD
    A[Email envoyé via SMTP] -->|Résout MX| B[DNS]
    B -->|Retourne IP du serveur| C[Connexion SMTP]
    C -->|Vérifie| D[SPF via DNS TXT]
    C -->|Vérifie| E[DKIM via DNS TXT]
    C -->|Applique| F[DMARC via DNS TXT]
    D & E & F -->|Résultat| G[Email accepté/rejeté]
    H[Client IMAP/POP3] -->|Résout A/AAAA| B
    B -->|Retourne IP| I[Connexion IMAP/POP3]
```

En résumé, le DNS est **le système nerveux de la messagerie électronique**, sans lequel aucun des protocoles mentionnés ne pourrait fonctionner de manière fiable et sécurisée. Une **bonne gestion du DNS** est donc essentielle pour assurer la **délivrabilité**, la **sécurité** et la **fiabilité** des emails.






