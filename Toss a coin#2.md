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

---------
après cela j'ai cherché via le plugin linpeas.sh comment faire une escalade de privilège. j'ai trouvé que jaskier pouvait executer un script en tant que yan le script python toss-a-coin.py j'ai simplement supprimé le fichier déjà existant et crée un nouveau qui ouvre un terminal en tant que yan.
```bash
rm -fr toss-a-coin.py
echo "import os; os.system('/bin/bash')" > toss-a-coin.py
sudo -u yen python3 toss-a-coin.py
```

après cela j'ai un un executable en tant que geralt en regardant les string à linterieur de celui ci on voit quil appelle une commande date jessaye de la detourner en modifiant le PATH de lexecution 
```bash
echo "/bin/bash" > date
chmod +x date
export PATH=.:$PATH
./portal
```
maintenant en etant geralt je dois devenir root et le linpeas.txt me dit que je peux devenir root via cette commande
```bash
 sudo /usr/bin/perl -e 'exec "/bin/bash";'
```
je suis maintenant root je peux cat le root.txt