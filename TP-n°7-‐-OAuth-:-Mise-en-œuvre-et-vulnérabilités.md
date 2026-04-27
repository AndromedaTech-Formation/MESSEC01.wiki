![banner](https://i.ibb.co/DPgFW2mD/banner2.png)

# 🖥️ Exercice n°7 : OAuth : Mise en œuvre et vulnérabilités

*****



### 👨‍🏫 Présentation  
Le protocole OAuth permet de sécuriser les authentifications via des codes et des jetons d'accès. Mais comme tous les protocoles, la sécurité dépend de la configuration mise en place.    

### 🎯 Objectifs  
Découvrir les vulnérabilités courantes d'un serveur d'authentification OAuth     
🛡️ **Objectif de défense :** Comprendre le fonctionnement d'un serveur d'authentification OAuth et le mécanisme de vérification des codes et des échanges de jetons.         
⚔️ **Objectif d'attaque :** Exploiter la vulnérabilité Open Redirect _redirect_uri_, courante sur les serveurs OAuth      


### 📚 Enoncé
    

>[!CAUTION]
> **🥤 Il est temps de sauvegarder...**  
>Avant de commencer, faîtes un instantané de votre machine virtuelle (Ctrl+Shift+T)  
>Pour ne pas vous perdre, nommez-le "**TP7 Start**"

Téléchargez le script de mise en route du Lab TP n°7 disponible ici et exécutez le sur votre VM.    
Cela va télécharger un lab Docker pour utiliser un serveur OAuth + un client.

Pour le rendre exécutable (en root) :   
```   
chmod +x tp7.sh   
```    

Vous aurez également besoin d'utiliser l'outil **Burp Suite _Community edition_** [disponible ici](https://portswigger.net/burp/releases/professional-community-2026-3-3?requestededition=community&requestedplatform=)     
Vous pouvez suivre les étapes d'installation en suivant ce lien : [console-linux.com](https://fr.console-linux.com/?p=12232)     
Ou suivre les informations données dans les annexes du TP



Votre objectif principal est d'exploiter la vulnérabilité **_Open Redirect_** du serveur d'authentification OAuth. .   
Vous utiliserez Burp (ou n'importe quel outil de votre choix) pour analyser les requêtes échangées entre votre client et le serveur d'authentification et modifier le comportement du serveur grâce à vos requêtes personnalisées.         

Procédez par étape :     
- Rendez-vous sur [https://client-02.oauth.labs](https://client-02.oauth.labs)     
- Créez un nouveau compte utilisateur   (Utilisez un nom d'utilisateur et un mot de passe faciles à retenir)       
- Une fois votre compte créé, déconnectez vous         
- Retournez sur [https://client-02.oauth.labs](https://client-02.oauth.labs) et observez le comportement du bouton "Login with OAuth"   
- vérifiez si certains paramètres sont vulnérables.    



### Exercice n°1    
**Observez les requêtes et interceptez le code de l'utilisateur**    

Utilisez Burp en mode proxy passif pour analyser les requêtes pendant que vous vous connectez avec votre utilisateur. Vous devriez voir le code échangé.
Le résultat attendu est sous la forme :      
```  
?code=[...]        
exemple :     
?code=iUjpsNEDN15rNDvrxB8tdl2uPi38if9aA2n4QeOhabw    
```   



### Exercice n°2
**Forcer la redirection de l'utilisateur vers un site tier**     


    
**Obtenez le code de l'utilisateur**    

Nous allons usurper le compte client (dans notre exemple : toto) que vous venez de créer.     







### ❓ Questions ouvertes  

 [...]



### 🔮 Annexes 


#### Guide d'installation de Burp Suite Community Edition    

Suivez les étapes suivantes pour automatiser l'installation de Burp en ligne de commande   

**Etape 1 : Téléchargement de Burp Suite**   

```   
wget -O burpsuite_community.sh "https://portswigger.net/burp/releases/download?product=community&type=Linux"   
```   
**Etape 2 : Rendre le script exécutable**   

```   
chmod +x burpsuite_community.sh   
```   

**Etape 3 : Exécuter l'installation**    

```    
sudo ./burpsuite_community.sh    
```    

**Note:** L'installation se lancera par défaut en mode graphique. Pour utiliser le mode console, utilisez l'argument **-c** :    

```    
sudo ./burpsuite_community.sh -c    
```    

**Etape 4 : Vérifiez que Burp est correctement installé :**    

```    
ls -la /usr/local/BurpSuiteCommunity/    
```     

Le dossier d'installation doit contenir :      
- `BurpSuiteCommunity` (le programme)      
- `burpsuite_community.jar`   
- dossier `burpbrowser/`      
- dossier `jre/`    

** Pour exécuter Burp Suite Community Edition : **      

```bash    
/usr/local/BurpSuiteCommunity/BurpSuiteCommunity    
```    

**Créer un lien symbolique pour faciliter l'exécution :**    

```   
sudo ln -s /usr/local/BurpSuiteCommunity/BurpSuiteCommunity /usr/local/bin/burpsuite   
```   

**Pour exécuter Burp depuis le terminal :**
```   
burpsuite   
```   


**Désinstallation de Burp Suite**    
```    
sudo /usr/local/BurpSuiteCommunity/uninstall   
```   



******

#### Commandes utiles pour le lab     
**Relancer le lab**   
Placez-vous dans le dossier oauth-labs\ et exécutez la commande : `make lab02`    






