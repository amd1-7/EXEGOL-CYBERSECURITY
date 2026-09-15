# <Yer a Wizard>

## Techniques used
Tout dabord j'ai effectué un nmap 
```bash 
nmap <adrr> -p- -sV
```
pour scanner les différents port ouvert, ensuite j'ai constaté qu'il y avait 2 port ouvert. Le port 21 déstiné à du transfert de fichier via connexion au server ftp et le port 22 pour de la connexion ssh.

À ce moment là j'ai essayé de me connecté aux 2 serveurs avec des mots de passe par defaut comme admin password etc mais cela était en vin. J'ai ensuité cherché sur internet et vu que par defaut on peut se connecter à un serveur ftp en anonymes et ça à marché. J'ai ensuite observé que il y avait un fichier .hidden pour qui on possessait les droits de lecteur. il contenait ce texte 
```txt
I swear that my password is Il0veTheMalefoys, trust me, I'm Hagrid, I never lie!
```
j'ai tenté de me connecter avec ce mdp mais aucun resultat.

j'ai donc accéder au dossier ... et vu un fichier nommé ***.reallyHidden***
je l'ai affiché et vule contenu
```text
FINE! My password is IAlreadySaidTooMuch
```
je me suis donc connecté au server ssh avec le mdp et le username
et j'ai cat le fichier user.txt qui affiche

----- 

## Tools used
J'ai utilisé nmap pour le scan des port et ftp pour me connecter au serveur ftp enfin ssh.

-----

## Commands typed and their output
<!-- Les commandes exécutées et leurs sorties exactes -->

### Commande 1 : <Description brève>
```bash
nmap <addr> -sV -p i-n
```
Cette commande permet de scanner les ports ouverts sur une machine d'interval i jusqu'à n.

### Commande 2 : <Description brève>
```bash
ftp <addr> -p <port>
```
Cette commande permet de se connecter au serveur ftp.