![banner](https://i.ibb.co/DPgFW2mD/banner2.png)

# 🖥️ Exercice n°3 : Comprendre le cheminement d'un mail

*****



### 👨‍🏫 Présentation
Voici un en-tête de mail.  
Analysez-le et déterminez le chemin parcouru par le mail en faisant ressortir les éléments d'intérêt pour répondre aux questions  


### 🎯 Objectifs
Analyser des en-têtes de mail complexes et déterminer le cheminement d'un mail à travers les MX traversés.  
🛡️ **Objectif de défense :** Vérifier si des sécurités ont été mises en œuvre lors du transfert du mail et déterminer leur efficacité.  
⚔️ **Objectif d'attaque :** Repérer les éléments d'intérêt qui permettrait à un attaquant d'obtenir des informations sur l'architecture réseau  

⏱️**Durée de l'exercice** : 1 heure  

### ✅ Validation des résultats  
**Cet exercice est soumis à la validation de vos résultats.**  
Vous devez renseigner vos réponses dans un formulaire dédié accessible [ici](https://docs.google.com/forms/d/e/1FAIpQLScjSSLrjqnpuw43_ZiKS2OZRht42O18Kd7cNNzo7p4Zl_M1MQ/viewform)  


### 📚 Enoncé

```
Received: from PA4PR04CU001.outbound.protection.outlook.com
 (mail-francecentralazon11023137.outbound.protection.outlook.com
 [40.107.162.137]) by relay.mimecast.com with ESMTP with STARTTLS
 (version=TLSv1.3, cipher=TLS_AES_256_GCM_SHA384) id
 uk-mta-322-2EKaVVrbOomubI7QPjkmNQ-1; Wed, 12 Nov 2025 08:02:47 +0000
X-MC-Unique: 2EKaVVrbOomubI7QPjkmNQ-1
X-Mimecast-MFC-AGG-ID: 2EKaVVrbOomubI7QPjkmNQ_1762934567
Received: from AS2PR07MB9002.eurprd07.prod.outlook.com (2603:10a6:20b:555::5)
 by AM9PR07MB7075.eurprd07.prod.outlook.com (2603:10a6:20b:2c0::22) with
 Microsoft SMTP Server (version=TLS1_2,
 cipher=TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384) id 15.20.9320.16; Wed, 12 Nov 2025 08:02:40 +0000
Received: from AS2PR07MB9002.eurprd07.prod.outlook.com
 ([fe80::e50:79a7:ad46:a4b0]) by AS2PR07MB9002.eurprd07.prod.outlook.com
 ([fe80::e50:79a7:ad46:a4b0%6]) with mapi id 15.20.9320.013; Wed, 12 Nov 2025
 08:02:40 +0000
From: Edward Malfort <edward.malfort@cnrs.org>
To: Alfred Hawking <alfred.hawking@aperturelaboratories.org>
CC: Gaetan Newton <gaetan.newton@aperturesciences.org>, Susan Copernic
	<susan.copernic@aperturesciences.org>, Robyn Marie Curie
	<RobynMarie.curie@aperturesciences.org>
Subject: Re: Flight alteration - Board Control
Thread-Topic: Flight alteration - Board Control
Thread-Index: AQHcU5Ly4J52lneEpU168eedac6j7Tup6TAgAAGhfc=
Date: Wed, 12 Nov 2025 08:02:40 +0000
Message-ID: <AS2PR07MB9002D38560F8836D344A2D5A8DCCA@AS2PR07MB9002.eurprd07.prod.outlook.com>
References: <AS2PR07MB90026CC2BC8401D9036B2B2F8DCCA@AS2PR07MB9002.eurprd07.prod.outlook.com>
 <DU0PR04MB93957D226448C1FD5C578DB2EFCCA@DU0PR04MB9395.eurprd04.prod.outlook.com>
In-Reply-To: <DU0PR04MB93957D226448C1FD5C578DB2EFCCA@DU0PR04MB9395.eurprd04.prod.outlook.com>
Accept-Language: en-GB, en-US
X-MS-Has-Attach: yes
X-MS-TNEF-Correlator: 
x-ms-reactions: allow
x-xink-handled: Yes
x-ms-publictraffictype: Email
x-ms-traffictypediagnostic: AS2PR07MB9002:EE_|AM9PR07MB7075:EE_
x-ms-office365-filtering-correlation-id: 1afe921b-a7c4-4e3f-c6cd-08de21c1da07
x-ms-exchange-senderadcheck: 1
x-ms-exchange-antispam-relay: 0
x-microsoft-antispam: BCL:0;ARA:13230040|376014|366016|1800799024|38070700021|7053199007|13003099007|8096899003|4013099003|4053099003
x-microsoft-antispam-message-info: =?Windows-1252?Q?x0fpqqTt+Aes4R2bVkgFWewWcqPrOnoH8mEQSEUR9Gc49KoFtQvqIOUQ?=
x-forefront-antispam-report: CIP:255.255.255.255;CTRY:;LANG:en;SCL:1;SRV:;IPV:NLI;SFV:NSPM;H:AS2PR07MB9002.eurprd07.prod.outlook.com;PTR:;CAT:NONE;SFS:(13230040)(376014)(366016)(1800799024)(38070700021)(7053199007)(13003099007)(8096899003)(4013099003)(4053099003);DIR:OUT;SFP:1102
x-ms-exchange-antispam-messagedata-chunkcount: 1
x-ms-exchange-antispam-messagedata-0: =?Windows-1252?Q?GY2558z19BMv3H9EiLjKbPfhgraHs2cM2hAV/108+JWKletUjc80wYN6?=
MIME-Version: 1.0
X-OriginatorOrg: cnrs.org
X-MS-Exchange-CrossTenant-AuthAs: Internal
X-MS-Exchange-CrossTenant-AuthSource: AS2PR07MB9002.eurprd07.prod.outlook.com
X-MS-Exchange-CrossTenant-Network-Message-Id: 1afe921b-a7c4-4e3f-c6cd-08de21c1da07
X-MS-Exchange-CrossTenant-originalarrivaltime: 12 Nov 2025 08:02:40.3002
 (UTC)
X-MS-Exchange-CrossTenant-fromentityheader: Hosted
X-MS-Exchange-CrossTenant-id: e139b7de-6f11-4f71-8402-22937c54e94e
X-MS-Exchange-CrossTenant-mailboxtype: HOSTED
X-MS-Exchange-CrossTenant-userprincipalname: TWe37YSCV+hOZ8iIWbJkaQqDjryB7yaMwr3BlYD7ryan8K7QHMSZuuQQRHorSjtzyt7kLW5fGezK7RTy4K+31IcHZfFdw0WBmXqpGwe1Z/NnLZq5ColD5xeCtrtE1
X-MS-Exchange-Transport-CrossTenantHeadersStamped: AM9PR07MB7075
X-Mimecast-Spam-Score: 0
X-Mimecast-MFC-PROC-ID: zDnstZPwj9r-7-iNaml3hkk0_YQC_CrFm4eak5-n4lI_1762934567
X-Mimecast-Originator: cnrs.org
Content-Language: en-GB
Content-Type: multipart/related;
	boundary="_008_AS2PR07MB9002D38560F8836D344A2D5A8DCCAAS2PR07MB9002eurp_";
	type="multipart/alternative"

```


### ❓ Questions ouvertes

* **Qui est l'expéditeur de ce mail et où travaille t-il ?**
* **Indiquez le ou les destinataires de ce mail, ainsi que le ou les domaines associés**
* **Quels protocoles ont été utilisés pour faire circuler ce message ?**
* **Quelle est la version de TLS utilisée par le serveur de messagerie ? Est-ce la version la plus sécurisée ?**
* **Par combien de serveur le mail a transité ?** **Quel est le dernier serveur sur lequel le message est stocké ?**
* **Quel éditeur et quelle(s) technologie(s) est/sont utilisée(s) par les MX ?**
* **A quoi correspond le contenu de la ligne suivante (chaque élément est à décomposer) :**  
`x-forefront-antispam-report: CIP:255.255.255.255;CTRY:;LANG:en;SCL:1;SRV:;IPV:NLI;SFV:NSPM;H:AS2PR07MB9002.eurprd07.prod.outlook.com;PTR:;CAT:NONE;SFS:(13230040)(376014)(366016)(1800799024)(38070700021)(7053199007)(13003099007)(8096899003)(4013099003)(4053099003);DIR:OUT;SFP:1102`
 


### 🔮 Annexes

Quelques éléments de compréhension


| Elément technique | Signification |
| ----------------- | ------------- |
|                   |               |
| DKIM signature	| Une signature DKIM (Domain Keys Identified Mail) est une méthode d’authentification qui vérifie de manière cryptographique que le message n’a pas été modifié depuis qu’il a été signé par DKIM, ce qui permet de détecter les messages falsifiés. Le champ Authentication-Results doit se lire dkim=pass avec l’en-tête d=[domaine de l’expéditeur].
| SPF |	SPF (Sender Policy Framework) est un protocole d’authentification qui vérifie qu’un e-mail a été envoyé à partir d’une adresse IP autorisée. Comme pour DKIM, le champ Authentication-Results doit indiquer spf=pass.
| DMARC	| DMARC (Domain-based Message Authentication Reporting and Conformance) est un protocole d’authentification qui empêche l’usurpation d’adresse e-mail en combinant les résultats des vérifications DKIM et SPF. DMARC permet aux expéditeurs de définir ce qui arrive à leurs messages électroniques s’ils échouent aux contrôles DKIM et SPF.
| Authentication-Results (résultats d’authentification)	| Il s’agit des résultats des vérifications d’authentification comme DKIM, SPF et DMARC (voir plus haut).
| ARC-Authentication-Results	| ARC est un moyen de conserver les résultats d’authentification (DKIM, SPF et DMARC) d’un message électronique quand il est transféré. L’ARC doit afficher dkim, spf et dmarc=pass.
| Message-ID |	Il s’agit d’un identifiant unique créé pour chaque message électronique.
| Spam-Action/Spam-Status/Spamscore	| Il s’agit de différents classements des spams (messages indésirables) en fonction de la plateforme utilisée pour lutter contre les spams. Par exemple, le champ _Spam-Action_ peut afficher inbox (boite de réception, pour le non-spam), spam ou phishing.

