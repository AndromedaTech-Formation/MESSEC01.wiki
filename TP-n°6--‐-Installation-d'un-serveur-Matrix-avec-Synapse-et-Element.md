
![banner](https://i.ibb.co/DPgFW2mD/banner2.png)

# 🖥️ Exercice n°6 : Installation d'un serveur Matrix avec Synapse et Element




### 👨‍🏫 Présentation  
Découvrir le fonctionnement d'un serveur Matrix et du client Element

### 🎯 Objectifs    
Installer et configurer un serveur Matrix, avec Synapse, et  à travers le client Element  

🛡️ **Objectif de défense :** Découvrir son fonctionnement et la robustesse de sa sécurité (fonctionnelle et protocolaire)  
⚔️ **Objectif d'attaque :** (Uniquement théorique) présentation de plusieurs scénarios pouvant affecter gravement la sécurité des échanges  


### 📚 Enoncé

>[!CAUTION]
> **🥤 Avant de commencer...**  
>Faîtes un instantané de votre machine virtuelle (Ctrl+Shift+T)  

#### ⚙️ Installation de Matrix  

Installez **docker** et **docker-compose** s'ils ne sont pas déjà installés
```
# Rappel, on imagine que les commandes sont lancées depuis l'utilisateur root ou depuis user avec la commande sudo
apt-get update
apt install docker-ce docker-compose-plugin
systemctl enable docker
systemctl start docker
```
Assurez-vous que Docker et docker-compose sont bien installés :
```
docker --version
docker compose version
```

Créez un dossier **matrix-server** qui vous servira de dossier de travail
```
mkdir -p ~/matrix-server
cd ~/matrix-server
```

Créez le fichier **docker-compose.yml** dans le dossier **~\matrix-server** et adaptez son contenu à votre configuration  
_Vous pouvez également le télécharger directement depuis le dossier [Ressources (TP6)](https://github.com/AndromedaTech-Formation/MESSEC01/tree/main/Ressources/TP6)_
```
version: "3"

services:

  synapse:
    image: matrixdotorg/synapse:latest
    container_name: matrix-synapse
    restart: unless-stopped
    volumes:
      - ./synapse:/data
    ports:
      - "8008:8008"
    environment:
      - SYNAPSE_SERVER_NAME=abriXX.tech
      - SYNAPSE_REPORT_STATS=no

  element:
    image: vectorim/element-web:latest
    container_name: element-web
    restart: unless-stopped
    ports:
      - "8080:80"
    volumes:
      - ./config.json:/app/config.json
```


Créez le fichier **config.json** dans le dossier **~\matrix-server** et adaptez son contenu à votre configuration. Il sera utilisé par le client Element.   
_Vous pouvez également le télécharger directement depuis le dossier [Ressources (TP6)](https://github.com/AndromedaTech-Formation/MESSEC01/tree/main/Ressources/TP6)_

```
{
  "default_server_config": {
    "m.homeserver": {
      "base_url": "http://abriXX.tech:8008",
      "server_name": "abriXX.tech"
    }
  }
}
```


Il vous reste à générer la configuration de Synapse (en prenant soin de l'adapter à votre domaine)  
```
docker run -it --rm -v $(pwd)/synapse:/data -e SYNAPSE_SERVER_NAME=abriXX.tech -e SYNAPSE_REPORT_STATS=no matrixdotorg/synapse:latest generate
```

Et finalement, **démarrez les conteneurs** :  
`docker compose up -d && docker ps -a`
 

| Votre serveur Synapse | Element (Web) |
|--------|-------------|
| http://localhost:8008 (ou http://abriXX.tech:8008)| http://localhost:8080 (ou http://abriXX.tech:8080) |
| ![alt](https://github.com/AndromedaTech-Formation/MESSEC01/blob/main/Ressources/TP6/matrix_01.png) _[Agrandir](https://github.com/AndromedaTech-Formation/MESSEC01/blob/main/Ressources/TP6/matrix_01.png)_| ![alt](https://github.com/AndromedaTech-Formation/MESSEC01/blob/main/Ressources/TP6/matrix_02.png) _[Agrandir](https://github.com/AndromedaTech-Formation/MESSEC01/blob/main/Ressources/TP6/matrix_02.png)_| 



#### 👨‍💻 Création d'un utilisateur  

Pour créer un utilisateur sur votre serveur, vous devez l'ajouter manuellement (par défaut, Matrix ne permet pas l'ajout de nouveaux utilisateurs, mais seulement la connexion d'utilisateurs déjà existants au sein du réseau)  
Vous devez donc créer votre compte utilisateur, qui sera l'administrateur de votre serveur  
Utilisez la commande suivante : `docker exec -it matrix-synapse register_new_matrix_user -c /data/homeserver.yaml http://localhost:8008`  
Il vous sera demandé de lui donner un nom, un mot de passe, et de choisir son rôle (admin ou utilisateur)

Vous pouvez automatiser la création de votre utilisateur en paramétrant directement la commande avec les bons arguments :  
![newuser](https://github.com/AndromedaTech-Formation/MESSEC01/blob/main/Ressources/TP6/matrix_03.png)

> -u : nom de l'utilisateur  
> -p : mot de passe de l'utilisateur  
> -a : administrateur (si non spécifié, utilisateur "simple")  


### ❓ Actions à réaliser

* **Donnez des accès à plusieurs de vos camarades en créant autant de comptes que nécessaire**  
* **Créez un salon de discussion public ou privé**  
* **Testez les fonctionnalités de votre serveur**  
* **[BONUS] Autoriser les inscriptions libres sur votre serveur** en suivant la procédure [dans les annexes](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/TP-n%C2%B06--%E2%80%90-Installation-d'un-serveur-Matrix-avec-Synapse-et-Element#r%C3%A9solution-de-probl%C3%A8mes)  



### 🔮 Annexes  

Pour stopper Docker, utilisez la commande suivante : `docker compose down`  
Vous pouvez relancer les containers en réexécutant le script `up.sh` 
D'autres commandes Docker [sont disponibles plus bas](https://github.com/AndromedaTech-Formation/MESSEC01/wiki/TP-n%C2%B06--%E2%80%90-Installation-d'un-serveur-Matrix-avec-Synapse-et-Element#-commandes-docker)

### 🚨Résolution de problèmes

Vous pouvez rencontrer plusieurs problèmes, dont voici quelques solutions :


**Message :** 
```
Attente du verrou du cache : Impossible d'obtenir le verrou /var/lib/dpkg/lock-frontend. Il est occupé par le processus 1588 (packagekitd)
```

**Explications :** packagekitd bloque la mise à jour avec APT
Cela vient du système de mise à jour automatique de Debian qui empèche l'utilisation d'APT pendant le téléchargement.

**Solution :** 
Stoppez packagekit : `systemctl stop packagekit`  
et désactivez le (sinon il se relancera tout seul): `systemctl disable packagekit`  

---

**Message :**
```
Confirmer votre identité afin de vérifier cet appareil pour configurer votre messagerie sécurisée"
```

**Explications :** Vérification des appareils  

Ce message vient de la vérification des appareils pour le chiffrement E2EE (Cross‑Signing). Element l’impose pour sécuriser les messages chiffrés. On ne peut pas totalement la “désactiver” côté Element pour un compte existant, mais on peut éviter qu’elle apparaisse.

**Solutions :**
Ignorer le message en cliquant sur la croix (fermer)  
**ou**
Désactiver le chiffrement par défaut dans Synapse.  
Dans _homeserver.yaml_, ajoutez la ligne `encryption_enabled_by_default_for_room_type: off` puis redémarrez Synapse : `docker restart matrix-synapse`  


---

**Problèmes avec Docker**  

pour démarrer les conteneurs, utilisez la commande `docker compose up` à partir du dossier `~/matrix-server` (ou le dossier contenant le _docker-compose.yml_)  
pour stopper les conteneurs, utilisez la commande `docker compose down`  
pour afficher les logs d'un conteneur : `docker logs -f <nom conteneur>` (par exemple _docker logs -f matrix-synapse_)  
pour d'autres commandes, se référer à la documentation Docker  

---


**Permettre l'inscription de n'importe quel client sur le serveur**  

Par défaut, chaque utilisateur doit exister au sein du réseau Matrix. Sinon, vous devez les créer manuellement.  
Vous pouvez autoriser la création de nouveau compte utilisateur sans validation (évidemment, hors d'un lab virtuel, c'est fortement déconseillé !)  

Consiste à ajouter trois lignes au fichier `homeserver.yaml`de Synapse :  
```
enable_registration: true
registration_requires_token: false
enable_registration_without_verification: true
```

Une commande pour les intégrer toutes : `docker exec -it matrix-synapse sh -c 'echo -e "\nenable_registration: true\nregistration_requires_token: false\nenable_registration_without_verification: true" >> /data/homeserver.yaml'`  

Pour vérifier que les commandes sont bien présentes dans le homeserver.yaml du docker Synapse : `docker exec -it matrix-synapse grep -n registration /data/homeserver.yaml` doit faire apparaître :  

```
30:registration_shared_secret: "..."
40:enable_registration: true
41:enable_registration: true
42:registration_requires_token: false
```
Le conteneur doit être redémarré : `docker restart matrix-synapse`  
Vérifiez les logs pour vous assurer qu'il n'y a pas de problème : `docker logs -f matrix-synapse`    

Désormais, n'importe quel utilisateur peut s'inscrire sur votre serveur et intégrer ou créer un salon de discussion      
_Lors d'une nouvelle inscription, il faut un mot de passe robuste (1 chiffre, Une lettre, Une majuscule, un caractère spécial)_   

![alt](https://github.com/AndromedaTech-Formation/MESSEC01/blob/main/Ressources/TP6/matrix_05.png)  

***

### Installer Docker  
```
apt-get update & apt-get install ca-certificates curl -y
install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
chmod a+r /etc/apt/keyrings/docker.asc
```

**ajout du sources.list Docker**
Contenu du fichier _/etc/apt/sources.list.d/docker.sources_ (a créer)  
```
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
```

**Au final, pour installer Docker :**
```
apt-get update && apt-get install docker-ce -y
```


***

### 🪓 Commandes Docker  

**🐳 Gestion des conteneurs**

**Voir les conteneurs en cours**

```bash
docker ps
```

**Voir tous les conteneurs (même arrêtés)**

```bash
docker ps -a
```

**Lancer un conteneur**

```bash
docker run nginx
```

**Lancer un conteneur en arrière‑plan**

```bash
docker run -d nginx
```

**Donner un nom au conteneur**

```bash
docker run -d --name mon-nginx nginx
```

**Arrêter un conteneur**

```bash
docker stop nom_conteneur
```

**Démarrer un conteneur arrêté**

```bash
docker start nom_conteneur
```

**Redémarrer**

```bash
docker restart nom_conteneur
```

**Supprimer un conteneur**

```bash
docker rm nom_conteneur
```

**Supprimer un conteneur en cours d'exécution**

```bash
docker rm -f nom_conteneur
```

---

**🖥️ Accéder à un conteneur**

**Ouvrir un shell**

```bash
docker exec -it nom_conteneur bash
```

ou

```bash
docker exec -it nom_conteneur sh
```

---

**📜 Logs**

**Voir les logs**

```bash
docker logs nom_conteneur
```

**Logs en temps réel**

```bash
docker logs -f nom_conteneur
```

---

**📦 Images**

**Voir les images**

```bash
docker images
```

**Télécharger une image**

```bash
docker pull nginx
```

**Supprimer une image**

```bash
docker rmi nginx
```

---

**💾 Volumes**

**Voir les volumes**

```bash
docker volume ls
```

**Créer un volume**

```bash
docker volume create mon_volume
```

**Supprimer un volume**

```bash
docker volume rm mon_volume
```

---

**🌐 Réseaux**

**Voir les réseaux**

```bash
docker network ls
```

**Créer un réseau**

```bash
docker network create mon_reseau
```

---

**📊 Infos système**

**Infos Docker**

```bash
docker info
```

**Utilisation disque**

```bash
docker system df
```

---

**🧹 Nettoyage**

**Supprimer conteneurs arrêtés**

```bash
docker container prune
```

**Supprimer images inutilisées**

```bash
docker image prune
```

**Nettoyage complet**

```bash
docker system prune
```

---

**⚙️ Docker Compose**

**Lancer les services**

```bash
docker compose up -d
```

**Arrêter les services**

```bash
docker compose down
```

**Voir les conteneurs**

```bash
docker compose ps
```

**Voir les logs**

```bash
docker compose logs -f
```

**Redémarrer un service**

```bash
docker compose restart
```

---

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

