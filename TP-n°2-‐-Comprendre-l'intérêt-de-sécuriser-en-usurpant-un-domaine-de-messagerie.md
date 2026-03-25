![banner](https://i.ibb.co/DPgFW2mD/banner2.png)

# 🖥️ Exercice n°2 : Comprendre l'intérêt de sécuriser en usurpant un domaine de messagerie

*****

### 👨‍🏫 Présentation
Maintenant que vous avez compris le fonctionnement global d'un transfert de mail, vous allez voir qu'il est possible de contourner certaines fonctionnalités pour masquer son identité  


### 🎯 Objectifs
Poursuivre l'analyse des en-têtes de mail et contourner certaines fonctionnalités des protocoles de messagerie  
🛡️ **Objectif de défense :** se rendre compte qu'une messagerie est vulnérable si elle ne met pas en œuvre des contremesures  
⚔️ **Objectif d'attaque :** Tester et contourner les sécurités basiques des protocoles usuels de messagerie  

⏱️**Durée de l'exercice** : 1 heure   

### 📚 Enoncé

Restez sur le site Mailinator.com (https://www.mailinator.com) et ouvrez un nouvel onglet pour vous rendre en plus sur le site **Emkei's Fake Mailer** (https://emkei.cz)  
Le site Emkei's Fake Mailer est un serveur mail dédié à créer de faux mails, en contournant les champs usuels des en-têtes mails.  

 
- Envoyez-vous un mail depuis emkei.cz sur votre adresse mailinator, en usurpant volontairement un domaine (existant ou farfelu, exemple ensibs.com, elysee.fr, ...)  
 Rendez votre mail le plus vrai possible, en incluant un objet incitant le destinataire à cliquer, et un contenu attrayant ou véritable.  
   
 - Une fois votre mail envoyé, vérifiez que vous l'avez bien réceptionné et vérifiez l'en-tête du mail reçu  
 
_N'hésitez pas à en envoyer plusieurs en testant les combinaisons, et en profitant des options avancées_  

> [!TIP]
> Par mesure de sécurité, le site Emkei's Mailer peut empêcher volontairement l'ajout de code potentiellement malveillant (lien suspect, code PHP...) dans le corps du message. **Il s'agit d'un outil pédagogique**.  
> Néanmoins, ces actions sont possibles à partir de n'importe quel serveur mail sur lequel nous pouvons accéder à la configuration avec des droits d'administration mal paramétrés


### ❓ Questions ouvertes



* **Est-ce qu'un message d'avertissement s'affiche indiquant que le domaine ou l'expéditeur n'a pas pu être vérifié ?**


* **Est-ce qu'une sécurité (antispam, signature, ...) a été mise en œuvre pendant le cheminement du mail jusqu'au MX de Mailinator ?**


* **Pensez-vous qu'une personne moins avertie aurait cliqué sur un lien contenu dans le mail ?**

Si vous avez envoyé des mails sur d'autres services de messagerie

* **Vers quels fournisseurs avez-vous essayé d'envoyer des e-mails depuis Emkei's Fake Mailer ?** (Gmail, Yahoo, Outlook, ProtonMail, ...)  

* **Avez-vous constaté une augmentation du spamscore dans vos en-têtes ?**  