# <Jormungandr>
d'emblée j'ai effectué un nmap pour scanner les ports de la machine. J'ai trouvé 3 ports sur la machine le premier un serveur FTP, le deuxième un serveur ssh et le dernier un serveur tcp que nmap n'arrive pas à identifier.

Ensuite je me suis connecté au serveur FTP j'ai constaté qu'il y avait 2 fichiers
```bash
ftp> ls -alt
229 Entering Extended Passive Mode (|||43016|)
150 Here comes the directory listing.
drwxr-xr-x    1 0        0            4096 Jul 23 13:42 ..
drwxr-xr-x    1 0        0            4096 Jul 23 13:42 .
-rw-r--r--    1 0        0             124 Jul 23 13:42 poem.txt
-rw-r--r--    1 0        0            5409 Jul 23 13:42 .yggdrasil.cache
226 Directory send OK.
```
le 1er est un poème le second est un fichier binaire. j'ai enregistré le binaire sur ma machine j'ai ensuité identifié que c'était à la base un fichier text en ASCII j'ai par conséquent essayé de transformer le binaire en texte en sachant que chaque charatère ASCII est codé sur 8bits j'ai du donc créé un petit programme python qui va recupérer chacque octet et le transformer en charactère
```python
import pickle
from bitstring import BitArray
from natsort import natsorted

with open('yggdrasil.cache', 'r') as f:
    contenu = f.read().strip()

flux = BitArray(bin=contenu)

donnees = pickle.loads(flux.bytes)
print(type(donnees))
print(natsorted(donnees,key=lambda x: x[0]))
```
ce qui donne
```bash
python3 binaireTostring.py
<class 'list'>
[('ssh_pass0', 'I'), ('ssh_pass21', 'n'), ('ssh_user0', 'f'), ('ssh_pass1', '_'), ('ssh_pass26', 'g'), ('ssh_pass11', '_'), ('ssh_pass12', 'o'), ('ssh_pass23', '_'), ('ssh_pass15', 'n'), ('ssh_pass2', 'w'), ('ssh_pass3', 'i'), ('ssh_pass6', '_'), ('ssh_pass17', 'd'), ('ssh_pass19', 'r'), ('ssh_pass16', '_'), ('ssh_pass10', 'l'), ('ssh_pass13', 'd'), ('ssh_pass18', 'u'), ('ssh_pass22', 'g'), ('ssh_pass25', 'a'), ('ssh_pass8', 'i'), ('ssh_pass27', 'n'), ('ssh_pass24', 'r'), ('ssh_user3', 'r'), ('ssh_pass5', 'l'), ('ssh_pass31', 'k'), ('ssh_user5', 'r'), ('ssh_user2', 'n'), ('ssh_user1', 'e'), ('ssh_user4', 'i'), ('ssh_pass29', 'r'), ('ssh_pass7', 'k'), ('ssh_pass4', 'l'), ('ssh_pass20', 'i'), ('ssh_pass9', 'l'), ('ssh_pass14', 'i'), ('ssh_pass28', 'a'), ('ssh_pass30', 'o')]
```
On a donc un ssh_user et un ssh_pass qui donne:

***user : fenrir***
***pass : I_will_kill_odin_during_ragnarok***

Par conséquent je me suis donc connecté en ssh à la machine et j'ai observer la présence de 2 users, le second est bloqué par mdp dans le dossier de l'user fenrir on a un fichier pyc, c'est un fichier python compilé on peut facilement le décompilé:
```bash
uncompyle6 <fichier.pyc> > <fichier.py>
```

On observe un script d'un serveur qui exécutait le input de l'utilisateur et qui pour se connecter vérifie des identifiants avec des données en clair. Par ces éléments j'ai donc compris que c'était le server TCP non identifié j'ai donc essayé de me connecté à ce serveur via nc et j'ai pu cat le fichier user.txt dans le dossier du second user. 


# Tools used
Tout dabord j'ai effecté un scan avec nmap pour trouver les serveurs.
Ensuite j'ai utilisé FTP, ssh et nc pour se connecter aux serveurs.

### Commande 1 : <Description brève>
```bash
nmap <addr> --rate-min -T4 -p-
```

### Commande 2 : <Description brève>
```bash
ftp <addr>
```
