![banner](https://i.ibb.co/LD9L4Dwz/Pasted-image-20251215142034.png)

# 🖥️ Exercice n°5 (phase 2) : Contournement de la MFA  





### 👨‍🏫 Présentation  
Vous avez installé et configuré la MFA sur votre serveur Web, et effectué les corrections adéquates pour sécuriser un minimum votre serveur. Nous allons maintenant voir qu'il est possible de la contourner...   

### 🎯 Objectifs  
Utilisez un script Python pour exploiter la vulnérabilité _[CVE-2024-10924](https://duckduckgo.com/?q=CVE-2024-10924&atb=v470-1&ia=web)_ et contourner ainsi la MFA de votre serveur Web.   
🛡️ **Objectif de défense :** Se rendre compte que les fichiers journaux sont essentiels pour détecter une attaque, et que la mise à jour des composants est primordial         
⚔️ **Objectif d'attaque :** <u>Dans un cadre pédagogique uniquement</u> : exploiter la vulnérabilité précitée sur votre serveur (et uniquement sur celui-ci !)           


### 📚 Enoncé

Suivez les instructions données par ce dépot Github :  
https://github.com/m3ssap0/wordpress-really-simple-security-authn-bypass-exploit   










### ❓ Questions ouvertes  

 
* **Voyez-vous des traces suspectes dans les fichiers journaux ?**

* **Que pourriez-vous mettre en place pour limiter ce risque ?**


>[!NOTE]
>Vous avez contourné l'authentification 2FA, et l'authentification classique, en exploitant une vulnérabilité sur un plugin dont le rôle est justement d'améliorer la sécurité !  
>Même en ayant correctement sécurisé votre serveur, un simple composant vulnérable peut mettre à mal l'ensemble de l'infrastructure.   
>La notion de défense en profondeur, pour permettre une vue globale de l'ensemble de l'architecture SI, prend ici tout son sens.    


### 🔮 Annexes  

Pour stopper Docker, utilisez la commande suivante : `docker compose down`  
Vous pouvez relancer les containers en réexécutant le script `up.sh`  