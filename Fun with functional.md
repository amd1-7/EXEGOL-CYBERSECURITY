# <Fun with functional>
J'ai d'abord identifié le point d'entrée du challenge : une page web permettant d'uploader un programme Haskell. J'ai donc créé un fichier .hs avec un simple hello world pour vérifier que le code était bien exécuté. Une fois validé, j'ai tenté de lire le fichier cible avec readFile "user.txt", mais le programme a renvoyé une erreur does not exist, ce qui m'a indiqué que le fichier ne se trouvait pas dans le dossier courant de l'exécution (/var/www/html/uploads/).

J'ai donc écrit un petit programme Haskell utilisant System.Directory pour lister le contenu du dossier courant et de la racine /. Cela m'a permis de confirmer que je tournais dans un conteneur Docker et de voir l'arborescence classique d'un système Linux. J'ai ensuite listé le dossier /home, où j'ai trouvé un dossier prof. J'ai alors modifié mon code pour lire directement /home/prof/user.txt, et le contenu du fichier (le flag) s'est affiché dans la sortie du programme. J'ai soumis ce contenu pour valider le challenge.

# Tools used
Tout dabord j'ai effecté un scan avec nmap pour trouver la serveur web.
Ensuite j'ai utilisé un simple navigateur web pour accéder à la plateforme, ainsi que le langage Haskell (via l'éditeur de la plateforme) pour exécuter du code et lire des fichiers.

### Commande 1 : <Description brève>
```bash
nmap <addr> --rate-min -T4 -p-
```

### Commande 2 : <Description brève>
```bash
curl <addr>
```

# script de recuperation 
```haskell
import System.IO

main = do
    contents <- readFile "prof/user.txt"
    putStrLn contents
```
