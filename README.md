### requirements (ma config)

```
git -v
git version 2.56.1.windows.2

npm -v
11.21.3

pnpm -v
12.31.0
```

### Version modifier de bigfile upload

auteur originale :

https://github.com/ScattrdBlade/bigFileUpload

###

Comment on install ce bordel ?

par exemple sur Windows :

D'abord, on install vencord et on ne supprime pas à la fin du process car il sera utilisé tout le temps par Discord.

```
git clone https://github.com/Vendicated/Vencord.git
```

ensuite, vous créez un dossier userplugins dans Vencord\src\userplugins

```
X:\Vencord\src\userplugins
```

vous vous situez dans userplugins

```
git clone https://github.com/Pyracantharia/VencordForkBigFile.git
```

ensuite on retourne à la racine de vencord

```
pwd

X:\Vencord
```

```
pnpm install
```

```
pnpm build
```

```
pnpm inject
```

![](docimage\pnpminject.png)

ça va demander où se trouve Discord
vous dites oui s'il a trouvé le bon endroit
ça va relancer Discord

et ensuite il faudra aller dans paramètres utilisateur

![](docimage\parametre_utilisateur.png)

![alt text](docimage/image.png)

Faut aller chercher le token sur gofile https://gofile.io

![alt text](docimage/image-3.png)

copier le token

![alt text](docimage/image-4.png)

Inserer içi

![alt text](docimage/image-2.png)

Sélectionner le serveur et le channel dans lequel vous êtes susceptible d'envoyer des fichiers goFile
sachant que vous pouvez mettre une limite de taille pour automatiquement envoyer soit sur les serveurs
discord soit sur les serveurs Gofile avec les paramètres :

<strong>
Respect Discord File Size Limit
</strong>

perso je l'ai décoché pour utiliser tout le temps les serveurs de fichier discord sauf quand je poste dans le channel share pour l'exemple

![alt text](docimage/image-1.png)

La pratique :
on drag un fichier dans le channel qu'on a choisi
![alt text](docimage/image-5.png)
Vous créez un dossier sur gofile et récupérez les "properties"

![alt text](docimage/image-7.png)

![alt text](docimage/image-6.png)
On insère le nom du dossier ( attention à la casse)
et uuid
![alt text](docimage/image-8.png)

![alt text](docimage/image-9.png)

![alt text](docimage/image-10.png)
