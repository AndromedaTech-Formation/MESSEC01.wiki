![banner](https://i.ibb.co/DPgFW2mD/banner2.png)

# 🖥️ Exercice n°5 : Mise en place de la MFA sur un serveur Web

*****



### 👨‍🏫 Présentation  
L'authentification multifactorielle (_MFA ou Multi-Factor Authentication_) peut s'implémenter sur n'importe quel équipement ou système récent compatible. Dans cet exercice, il s'agira de le mettre en place sur un serveur Web de type WordPress via un plugin dédié.  

### 🎯 Objectifs  
Mettre en œuvre une MFA et en comprendre les mécanismes  
🛡️ **Objectif de défense :** Comprendre le fonctionnement d'une MFA, en adapter sa stratégie et voir les traces exploitables dans les journaux d'évènements      
⚔️ **Objectif d'attaque :** L'utilisation d'un module _clé en main_ peut faciliter la tâche d'un attaquant, si la configuration n'est pas optimale      


### 📚 Enoncé


_Sur la version 1.1 du lab_    
Sur votre machine virtuelle, rendez-vous dans le dossier **/var/tpwpmfa**  
Ensuite, exécutez la commande suivante **en root**  :  
```sh
bash up.sh
```

_Sur la version 1.2 du lab_    
Sur votre machine virtuelle AbriXX.tech, exécutez le script **/var/tp5.launcher.sh** en **root**    


Ce script va préparer votre VM pour l'exercice.  
Il va installer Docker automatiquement, avec des containers contenant un WordPress préconfiguré et un SGBD MySQL. Le temps d'installation dépendra principalement de la vitesse de connexion à Internet.  

Une fois que le script sera arrivé au bout de ses actions, vous pourrez ouvrir votre navigateur pour vous rendre sur votre site à configurer (un message vous signalera que l'installation est terminée)  

**🪛 Configurez alors votre site :**  
- Choisissez la langue **"Français"**  
- Choisissez un **titre**  
- Choisissez un **identifiant**  
- Configurez un **mot de passe** (vous pouvez le générer mais prenez garde à bien le conserver)  
- Mettez le **mail de votre superviseur**  
**Installer WordPress**  

Une fois l'installation terminée, connectez vous sur le [panneau d'administration](http://localhost:1337/wp-admin).  

🔧 Nous allons configurer la MFA via un plugin dédié, nommé _Really Simple Security_  
- Rendez-vous dans le menu **Extensions**  
- Choisissez le plugin _Really Simple Security_ et cliquez sur **Activer**  
- Dans la popup qui s'ouvre vous proposant d'activer la détection SSL, cliquez sur **Cancel**  
- Cliquez ensuite sur **Settings** en haut de la page, puis sur le sous-menu **Login Protection** puis sur **Two-Factor Authentication**  
- Activez maintenant l'authentification multifacteur en cliquant sur **Enable Two-Factor Authentication**  
- N'oubliez pas de cliquer sur **Save**   

⚠️ **Attention :** Ne mettez pas à jour le plugin ou même WordPress ! Ce n'est pas nécessaire pour l'exercice et cela risque d'entraver la phase suivante.  

Vous pouvez maintenant créer un utilisateur, lui configurer une adresse mail et faire des tests du bon fonctionnement de la MFA.  








### ❓ Questions ouvertes  

 
* **Quels sont les avantages et les inconvénients de disposer d'un service "clé en main" comme WordPress ?**  

* **Avez-vous compris le fonctionnement du plugin** _Really Simple Security_ **?** Il est assez simple et pratique à configurer mais comprenez-vous réellement son fonctionnement ?     

* **Où sont stockés les journaux de connexion ? Sont-ils exploitables facilement ?**  


### 🔮 Annexes  

Pour installer Docker, utilisez le script automatique avec la commande :   
```
curl -fsSL https://get.docker.com -o get-docker.sh && sh get-docker.sh
```
Pour stopper Docker, utilisez la commande suivante : `docker compose down`  
Vous pouvez relancer les containers en réexécutant le script `up.sh`  