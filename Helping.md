# Téléchargement, installation et lancement
## Windows :

1. En cliquant sur le bouton 'Télécharger le Nytuo Launcher' sur la page du site concernant le Nytuo-Launcher, Télécharger sur Github le fichier vous convenant.

Note : Pour une installation Classique sur votre ordinateur, choisissez, le "Nytuo-Launcher-Setup-[dernière version].exe", pour une version portable choisissez, le "Nytuo-Launcher-[dernière version]-win.zip" et allez voir la section "Portable Edition"

(Uniquement pour ce qui ont choisi le ".exe" )

2. Lancer l'installeur, toute est automatique !

3. Windows : Après l'installation, le Nytuo launcher s'ouvre automatiquement. Un raccourcie a également était créé sur le bureau.

Lors du premier lancement du launcher vous serez invité à sélectionner un dossier où stocker les jeux (ce dossier doit être dédier et exclusif. Il peut provenir d'une autre installation et déjà contenir les jeux (en respectant la hiérarchisation)). Vous devrez également choisir une langue (Français, Anglais ou Espagnol)

## Linux :
1. En cliquant sur le bouton 'Télécharger le Nytuo Launcher' sur la page du site concernant le Nytuo-Launcher, Télécharger sur Github le fichier vous convenant.

Note : Pour une utilisation classique sur votre ordinateur, choissisez,"Nytuo-Launcher-Setup-[dernière version].AppImage". Pour une version portable, choisissez,"nytuolauncher-[dernière version].zip" et allez voir la section "Portable Edition"

2. Clic droit sur le ".appimage" puis "proprieties". Cocher dans "permissions" la case "Executer comme une application". Doubles cliques sur le fichier ".appimage" pour l'executer.

Lors du premier lancement du launcher vous serez invité à sélectionner un dossier où stocker les jeux (ce dossier doit être dédier et exclusif. Il peut provenir d'une autre installation et déjà contenir les jeux (en respectant la hiérarchisation)). Vous devrez également choisir une langue (Français, Anglais ou Espagnol)

# Dossier des jeux

Pour que vous soyez plus libre, le dossier des jeux est dynamique, c'est à vous de le choisir lors de la première utilisation ou dans les paramètres pour le changer. Il peut provenir d'une autre installation et déjà contenir les jeux (en respectant la hiérarchisation (Games\[ID]\[Game files]))).

# Backup des jeux

Dans le cadre d'une sauvegarde des jeux manuellement,
1. Dans les paramètres se trouve l'emplacement du dossier "Games" contenant les jeux. Suivez cet emplacement dans l'explorateur de fichier.
2. Copier et coller le dossier "Games" ailleurs sur votre machine.
* Note : Le dossier "Games" se trouve en cas d'erreur dans vos Documents sur Linux ou au dossier précédent le dossier du Nytuo-Launcher sur Windows. Ce dossier étant attribué dynamiquement (c'est à vous de déterminer son emplacement lors de la première utilisation), il est difficile de pouvoir vous aider plus...


Mettre à jour le Nytuo Launcher

## Sur Windows: Si une mise à jour est disponible, le Nytuo Launcher la télécharge au démarrage, se ferme et lance un Batch (fichier en .bat lançant une invite de commandes (CMD)) de manière à lancer le programme de mise à jour de manière différé et que le launcher puisse se fermer correctement.
## Sur Linux: La mise à jour, si disponible se télécharge et sera accessible directement sur le bureau Linux. Vous pourrez alors la déplacée et même supprimer l'autre version manuellement
* Note : Vous pouvez forcer la mise à jour du launcher depuis les paramètres
* Note II : en mode portable, les mises à jour sont désactivées, le guide pour mettre à jour le launcher en mode portable se trouve dans la section "portable".


# Désinstallation

La désinstallation se fait en trois temps :

## Sur Windows:
*  (Seulement si vous souhaiter également supprimer les jeux)
Aller dans le Nytuo Launcher, dans les paramètres, regardé la ligne concernant l'emplacement du dossier des jeux. Fermer le launcher et aller à cet emplacement et supprimer-le.

1. Désinstaller le logiciel comme n'importe qu'elle autres, dans les paramètres.
2. Dans le dossier "Local" de "Appdata", trouver le dossier "nytuolauncher" et "nytuolauncher_data" et supprimer les.
3. Vous pouvez effectuer un redémarrage au besoin
**Vous venez de supprimer le Launcher de votre machine**

## Sur Linux :
(Seulement si vous souhaiter également supprimer les jeux)
Aller dans le Nytuo Launcher, dans les paramètres, regardé la ligne concernant l'emplacement du dossier des jeux. Fermer le launcher et aller à cet emplacement et supprimer-le.
1. Supprimer le .appimage du Nytuo Launcher
2. Supprimer dans le dossier "Documents", le dossier "nytuolauncher_data".
3. Redémarrer l'ordinateur pour enlever toutes traces locales.
Vous venez de supprimer le Launcher de votre machine

Pour les versions Portable :
Mettez le dossier contenant les jeux, le launcher et le nytuolauncher_data à la corbeille et videz-là.


# Portable Edition
Le Nytuo Launcher existe en version portable. Elle ne nécessite donc pas installation. Cependant, les mises à jour automatiques sont désactivées et le dossier des jeux ne peut être choisi.

1. Pour obtenir la version portable du launcher, télécharger depuis GitHub le zip : "Nytuo-Launcher-[dernière version]-win.zip" pour windows et le zip : "nytuolauncher-[dernière version].zip" pour Linux. Où [dernière version] correspond à la dernière version du launcher.

2. Créer un dossier "Nytuo" pour accueillir le tout (le nom de ce dossier n'a pas d'importance mais c'est logique). Dans ce dossier créer un dossier "Nytuo-Launcher"(encore une fois, le nom n'a pas d'importance) puis extrayez le contenu de l'archive dans ce dossier.

3. Aller dans le dossier "Nytuo-Launcher" puis aller dans : "Resources/app/", ouvrez le fichier "portable.txt" et modifier le "false" en "true". Cela permet d'activer les fonctionnalités portables. Sinon le launcher fonctionnera mais les mises à jour causeront problèmes et le dossier des jeux ne sera pas portable.

4. Par la suite vous avez juste, dans le dossier "Nytuo-Launcher" a lancé le "Nytuo-Launcher.exe"

Pour les mises à jour, supprimer le contenu du dossier "Nytuo-Launcher" (mais pas le dossier) et refaite les étapes depuis la I sans créer de nouveau dossiers et en utilisant ceux existants.
Pour désinstaller le launcher, vous devez mettre le dossier "Nytuo" à la corbeille et la vider, si vous voulez garder les jeux ne supprimer que les dossier "Nytuo-Launcher" et "nytuolauncher_data".

* Note : Si vous devez déplacer le logiciel, vous devez déplacer le dossier "Nytuo" en entier.
* Note II : le launcher va créer deux nouveaux dossiers dans le dossier "Nytuo". Un pour les jeux, l'autre pour les paramètres externes.

# En cas d'erreurs
Visiter la section "FeedBack" du site ou rendez-vous sur GitHub et créé une nouvelle "issue"
Je corrige les bugs quand je les connais au plus vite...

# Notes

1. Sous Linux, pendant l'exécution d'un jeu le launcher ne fonctionne pas ! Vous devez fermer le jeu pour retrouver l'accès au launcher.

2. Sous Linux, Pour lancer le launcher dans le cas où, celui-ci ne se lance pas, veuillez à cocher la case dans l'onglet "permissions" des "propriétés" du fichier et réessayer. Si l'erreur persiste, envoyer un feedback.