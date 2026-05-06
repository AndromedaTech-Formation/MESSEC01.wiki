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


Sur votre machine virtuelle AbriXX.tech, exécutez le script **/var/tp5.launcher.sh** en **root** 
```sh
cd /var/
sudo bash tp5.launcher.sh
```  

Ce script va préparer votre VM pour l'exercice.  
Il va installer Docker automatiquement, avec des containers contenant un WordPress préconfiguré et un SGBD MySQL. Le temps d'installation dépendra principalement de la vitesse de votre connexion à Internet.  

Une fois que le script sera arrivé au bout de ses actions, vous pourrez ouvrir votre navigateur pour vous rendre sur votre site à configurer (un message vous signalera que l'installation est terminée).  
     
**🪛 Configurez alors votre site (_http://localhost:1337_) :**  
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
Vous pouvez relancer les containers en réexécutant le script `tp5.launcher.sh`  

### 🪓 Commandes Docker    

Catégorie | Action | Commande
-- | -- | --
🐳 Gestion des conteneurs | Voir les conteneurs en cours | docker ps
  | Voir tous les conteneurs | docker ps -a
  | Lancer un conteneur | docker run nginx
  | Lancer en arrière-plan | docker run -d nginx
  | Nommer un conteneur | docker run -d --name mon-nginx nginx
  | Arrêter un conteneur | docker stop nom_conteneur
  | Démarrer un conteneur | docker start nom_conteneur
  | Redémarrer un conteneur | docker restart nom_conteneur
  | Supprimer un conteneur | docker rm nom_conteneur
  | Forcer la suppression | docker rm -f nom_conteneur
🖥️ Accès conteneur | Ouvrir un shell (bash) | docker exec -it nom_conteneur bash
  | Ouvrir un shell (sh) | docker exec -it nom_conteneur sh
📜 Logs | Voir les logs | docker logs nom_conteneur
  | Logs en temps réel | docker logs -f nom_conteneur
📦 Images | Lister les images | docker images
  | Télécharger une image | docker pull nginx
  | Supprimer une image | docker rmi nginx
💾 Volumes | Lister les volumes | docker volume ls
  | Créer un volume | docker volume create mon_volume
  | Supprimer un volume | docker volume rm mon_volume
🌐 Réseaux | Lister les réseaux | docker network ls
  | Créer un réseau | docker network create mon_reseau
📊 Infos système | Infos Docker | docker info
  | Utilisation disque | docker system df
🧹 Nettoyage | Supprimer conteneurs arrêtés | docker container prune
  | Supprimer images inutilisées | docker image prune
  | Nettoyage complet | docker system prune
⚙️ Docker Compose | Lancer les services | docker compose up -d
  | Arrêter les services | docker compose down
  | Lister les conteneurs | docker compose ps
  | Voir les logs | docker compose logs -f
  | Redémarrer un service | docker compose restart


✅ **Commandes que tu utiliseras le plus souvent (90% du temps)** :

```bash
docker ps
docker logs -f container
docker exec -it container bash
docker restart container
docker compose up -d
docker compose down
docker compose logs -f
```

