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
**Forcer la redirection de l'utilisateur vers un site tiers**     

Pour notre TP, nous allons rediriger notre utilisateur vers le site **laposte.net** (site légitime du service de La Poste). Pour cela, après avoir analysé les échanges entre le client et le serveur, vous devrez modifier la requête de réponse du serveur pour changer le callback

Activez le proxy en mode interception et cliquez sur le bouton **Login with OAuth**.     
Interceptez la première requête :               
```
GET /oauth/authorize?client_id=482fa690-6e9c-4891-b27f-3834dc3d17ed&redirect_uri=https%3A%2F%2Fclient-02.oauth.labs%2Fcallback&response_type=code&scope=read%3Aprofile HTTP/2
Host: server-02.oauth.labs
Cookie: server-02=MTc3NzMyMjk2MXxia0RrSXUxSGIyNlY1eVJLMzJGcU1CdG13WnFYLTRUcmpQVUZkeFdfWFM2TmJROV96blZlV1N1YXlWZl9tR3Bha1gyLWZCTEptSmpCR3pEMzdDZ0hWa0QyeGpqTkFGNVd8Yx3LCfbLe7Ps4USIRctN7fhHTNEQuzQHs8HzEyNvSCU=
User-Agent: Mozilla/5.0 (X11; Linux x86_64; rv:140.0) Gecko/20100101 Firefox/140.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Language: fr,fr-FR;q=0.8,en-US;q=0.5,en;q=0.3
Accept-Encoding: gzip, deflate, br
Upgrade-Insecure-Requests: 1
Sec-Fetch-Dest: document
Sec-Fetch-Mode: navigate
Sec-Fetch-Site: same-site
Sec-Fetch-User: ?1
Priority: u=0, i
Te: trailers
```    
Dans cette première requête GET, modifiez le paramètre _redirect_uri=_ afin de rediriger le client vers le site https://laposte.net    
Attention à l'encodage !    

En acceptant les prochaines requêtes, vous verrez que vous serez redirigé vers le site, sans aucune action de la part de l'utilisateur.
Imaginez maintenant que le site sur laquelle le client est redirigé est malveillant et affiche une page similaire au site légitime ...     


### Exercice n°3    
**Forcer la redirection de l'utilisateur vers un site maitrisé**     

Nous allons utiliser un site web local pour récupérer le code sans utiliser Burp. Vous allez voir qu'un simple lien modifié suffit à contourner la demande de code.    

- Vous devez être déconnecté de votre compte utilisateur.    
- Burp doit avoir le proxy en mode passif (nous ne l'utiliserons pas).    


Ouvrez une fenêtre de terminal et lancez un serveur HTTP en Python :    
```    
python3 -m http.server 8000
```     

Rendez-vous sur https://client-02.oauth.labs et copiez le lien du bouton **Login with OAuth**     








### ❓ Questions ouvertes  

**EXERCICE 1**    
**- A quoi correspond ce code dans les échanges ? A quoi sert-il ?**      
**- A quel moment le code est échangé entre le serveur et le client ?** _(première requête ? avant authentification ? après authentification ? ...)_     



** 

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

**Configurer le proxy dans le navigateur Firefox**    

Par défaut, le proxy de Burp est **127.0.0.1:8080**   
Vous pouvez modifier ces paramètres dans _Burp/Proxy/Proxy settings/Proxy listeners_    
 
Ouvrez Firefox ESR et ouvrez la page des paramètres (**about:preferences#general**)     
Configuration manuelle du proxy : **127.0.0.1** Port **8080**        
Cocher la case **Utiliser également ce proxy pour HTTPS**    

Vérifiez ensuite que Burp intercepte correctement les requêtes.    


**Ajouter le certificat de Burp dans le navigateur**     
- Allez sur _http://burp_    
- Cliquez sur _CA certificate_ en haut à droite     
- Téléchargez le certificat (_cacert.der_)    
- Allez dans les paramètres de Firefox et ouvrez le gestionnaire de certificat (_Afficher les certificats_)      
- Cliquez sur _Importer ..._   
- Choisissez le certificat _cacert.der_    
- Cochez les deux cases _Confirmer cette AC..._ et validez    
Le certificat est maintenant opérationnel. Vous n'aurez plus l'avertissement de sécurité    






******

#### Commandes utiles pour le lab     
**Relancer le lab**   
Placez-vous dans le dossier oauth-labs\ et exécutez la commande : `make lab02`    






