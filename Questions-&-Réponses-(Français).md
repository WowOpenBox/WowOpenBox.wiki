# Foire aux Questions (et leur réponses!)

### Pourquoi WowOpenBox?

Blizzard a changé les règles pour éliminer les mauvais acteurs du mutiboxing, ce qui rend difficile de jouer mon passe-temps (tout en laissant les robots et les farmers endémiques!). J'avais l'habitude d'utiliser ISBoxer (mais pas ce que je considérais comme les fonctionnalités d'automatisation comme les minuteries ou faire plus d'une action par pression de touche contrairement à la plupart des configurations "pro") mais avec les nouvelles règles, j'ai décidé que cela suffisait et nous avons besoin du meilleur logiciel possible pour être ouvert et qu'une certaine concurrence ne peut qu'améliorer l'espace.

### Comparez WowOpenBox avec une autre solution

Voir la page [comparaison] (comparaison).

### J'ai entendu dire que WOB est plus sûr que JMB, comment ça?

WOB est plus sûr car il ne nécessite pas d'être exécuté en tant qu'administrateur, ne lance pas les jeux, n'intercepte pas leur sortie 3D, n'a pas de hook d'entrée souris/clavier, ne contacte pas de serveur de licence, n'est pas lié à innerspace, ne vous force pas a taper votre mot de passe de jeu pendant qu'il regarde.

La chaîne Keyboard-> OS-> Game-> OS-> Display n'est en aucun cas touchée par WOB / OMB, vos touches vont directement au jeu, la 3D va directement à votre écran; Contrairement à la concurrence, WOB n'intercepte ni ne manipule jamais quoi que ce soit destiné au jeu - il positionne simplement les fenêtres et vous permet de sélectionner celle qui reçoit l'entrée clavier.

### Le multiboxing est-il bannable / reportable dans World of Warcraft?

**Non** ce n'est pas le cas. Source: https://us.battle.net/support/en/article/24258

### Quelque chose n'a-t-il pas changé à propos du multiboxing dans World of Warcraft en novembre 2020?

**Oui** Blizzard a dit que vous ne pouvez plus utiliser les logiciels qui envoient des touches (envoyer des actions à plus d'un wow à la fois)

### Est-ce que Wow Open Box est conforme aux nouvelles règles?

Oui, c'est le but exact, avoir quelque chose de conforme de manière vérifiable. WOB n'envoie rien au jeu, il aide simplement les fenêtres et la gestion de la mise au point et vous permet d'échanger les fenêtres / changer la mise au point / régler la souris en mode de mise au point, et toutes les fonctionnalités intéressantes ....

Notez que votre comportement individuel (perturber ou abuser du jeu) peut vous faire bannir, ne vous cachez pas derrière des logiciels ou des addons, ils ne sont pas un bouclier.

### Les addons WoW font-ils Suivez-moi, etc. contre les règles? Puis-je être banni parce que j'utilise des addons Wow?

Des addons tels que https://github.com/mooreatv/MAMA-multiboxing utilisent l'API sandbox LUA fournie par le jeu et ne peuvent donc faire que ce que cette API permet. Si Blizzard n'aime pas certaines fonctionnalités, ils se débarrassent généralement de la fonctionnalité (la protègent) et n'interdisent pas les joueurs.

Notez que votre comportement individuel (perturber ou abuser du jeu) peut vous faire bannir, ne vous cachez pas derrière des addons.

### J'obtiens "Accès refusé" en essayant de capturer ma fenêtre World of Warcraft

Assurez-vous de quitter complètement l'application battle.net et de ne pas la redémarrer en tant qu'administrateur
Si vous rencontrez toujours des problèmes, allez sur [discord] (https://discord.gg/SMGvEeb)

### J'obtiens l'accès refusé en essayant de capturer ma fenêtre SWTOR

SWTOR lui-même fonctionne en tant qu'administrateur, vous devez donc cliquer avec le bouton droit de la souris sur "Exécuter en tant qu'administrateur" sur OpenMultiBoxing.exe

### Lorsque je change de fenêtre, ma petite fenêtre reste pixélisée / basse résolution

Vous pouvez soit vous assurer que votre fenêtre est définie sur "Plein écran (fenêtré)" avant de la capturer (le meilleur moyen est de la lancer avec l'application bnet, de la définir comme ci-dessous et de quitter pour l'enregistrer)

! [Paramètres graphiques Wow] (https://user-images.githubusercontent.com/46745059/103143565-69129e80-46cd-11eb-8fb3-6cf4f4602e15.png)

Et la taille de la fenêtre est définie sur Par défaut

! [Paramètres graphiques Wow - taille de la fenêtre] (https://user-images.githubusercontent.com/46745059/103143637-2d78d400-46cf-11eb-9f1a-a977b4ca0902.png)

Ou vous pouvez être en mode fenêtré mais la taille affichée doit être la bonne (indiquée en WOB) et ** l'échelle de rendu doit être `` 100% '' **

### Puis-je changer la couleur, la position et la transparence de la superposition?

Oui, cliquez sur "Overlay Config" pour une interface utilisateur afin de configurer ces paramètres (depuis la [version 1.15.3] (https://github.com/WowOpenBox/WowOpenBox/releases/tag/1.15.3))

### Mes comptes sont sur plusieurs battle.net, comment puis-je lancer mes fenêtres WoW?

Vous pouvez ouvrir plusieurs applications bnet et les lancer à partir de n'importe quel numéro, sans avoir à retaper votre mot de passe, puis capturer les fenêtres avec WOB

! [Paramètres de l'application Battle.net] (https://user-images.githubusercontent.com/46745059/103160210-d9312b00-4786-11eb-9cc7-869f5df851c9.png)

assurez-vous que la dernière case à cocher ^ est cochée afin que vous puissiez en avoir plus d'une ouverte à la fois

### Je ne veux pas utiliser bnet, je veux que toutes mes fenêtres wow démarrent tout de suite

Téléchargez https://github.com/WowOpenBox/WowOpenBox/blob/main/launchwow.bat et modifiez le nombre de fenêtres, le chemin wow, le classique vs le commerce de détail, etc. (vous pouvez faire plusieurs copies pour une configuration différente)

Puis double-cliquez pour lancer et utiliser et maintenir la touche de raccourci WOB Capture pour placer toutes vos fenêtres à la fois: `Ctrl-Shift-C` par défaut

La première fois, cela copiera votre WTF \ Config.wtf dans Config-WOB1.wtf, Config-WOB2.wtf ... afin que vous puissiez enregistrer les paramètres individuels par fenêtre (y compris enregistrer l'adresse e-mail du compte et l'ID de licence).

Assurez-vous que cette case est cochée:

! [Mémoriser les paramètres du compte] (https://user-images.githubusercontent.com/46745059/111082189-34d89e00-84c4-11eb-973a-93f9aa21c230.png)

