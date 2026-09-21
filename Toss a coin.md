# <Tooz a coin>

## Techniques used
TJ'ai d'abord identifié le point d'entrée du challenge : une page web permettant d'uploader un programme Haskell. J'ai donc créé un fichier .hs avec un simple hello world pour vérifier que le code était bien exécuté. Une fois validé, j'ai tenté de lire le fichier cible avec readFile "user.txt", mais le programme a renvoyé une erreur does not exist, ce qui m'a indiqué que le fichier ne se trouvait pas dans le dossier courant de l'exécution (/var/www/html/uploads/).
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
gobuster dir -u <addr> -w
```
Cette commande permet de voir les sous fichier

ensuite j'ai trouvé un page http://10.10.0.44/t/o/s/s/_/a/_/c/o/i/n/_/t/o/_/y/o/u/r/_/w/i/t/c/h/e/r/_/o/h/_/v/a/l/l/e/y/_/o/f/_/p/l/e/n/t/y/ ou j'ai vu dans le htlm une clés user:password je l'ai etrée et ai trouvé le fichier user.txt

