# Foire aux Questions (et leurs réponses!)

[English Version](FAQ)

### Pourquoi WowOpenBox?

Blizzard a changé les règles pour éliminer les mauvais acteurs du multiboxing, ce qui rend difficile de jouer mon passe-temps (tout en laissant les robots et les farmers endémiques!). J'avais l'habitude d'utiliser ISBoxer (mais pas ce que je considérais comme les fonctionnalités d'automatisation comme les minuteries ou faire plus d'une action par pression de touche contrairement à la plupart des configurations "pro") mais avec les nouvelles règles, j'ai décidé que cela suffisait et nous avons besoin du meilleur logiciel possible pour être ouvert et qu'une certaine concurrence ne peut qu'améliorer l'espace.

### Comparez WowOpenBox avec une autre solution

Voir la page [comparaison](Compare).

### J'ai entendu dire que WOB est plus sûr que JMB, comment ça?

WOB est plus sûr car il ne nécessite pas d'être exécuté en tant qu'administrateur, ne lance pas les jeux, n'intercepte pas leur sortie 3D, n'a pas de hook d'entrée souris/clavier, ne contacte pas de serveur de licence, n'est pas lié à innerspace, ne vous force pas à taper votre mot de passe de jeu pendant qu'il regarde.

La chaîne Clavier -> OS-> Jeux -> OS-> Ecran n'est en aucun cas touchée par WOB / OMB, vos touches vont directement au jeu, la 3D va directement à votre écran; Contrairement à la concurrence, WOB n'intercepte ni ne manipule jamais quoi que ce soit destiné au jeu - il positionne simplement les fenêtres et vous permet de sélectionner celle qui reçoit l'entrée clavier.

De plus, tout le monde peut vérifier le code source de WOB, alors que personne ne peut voir ce qu'il y a dans JMB.

### Le multiboxing est-il bannable / reportable dans World of Warcraft?

**Non** ce n'est pas le cas. Source: https://us.battle.net/support/en/article/24258

### Quelque chose n'a-t-il pas changé à propos du multiboxing dans World of Warcraft en novembre 2020?

**Oui** Blizzard a dit que vous ne pouvez plus utiliser les logiciels qui envoient des touches (envoyer des actions à plus d'un wow à la fois)

### Quelque chose n'a-t-il pas encore changé en mai 2021, puis en juillet 2025?

Oui, Blizzard a ajouté que toute « simplification » (streamlining) pourrait ne pas être autorisée. Par précaution, nous avions recommandé de ne plus utiliser l'option Round Robin (à l'époque un exécutable séparé). Malheureusement, alors que cela ne posait pas de problème depuis 4 ans, il semble que l'exe RR ait été brièvement signalé (à tort?) - il a depuis été entièrement supprimé et si vous avez encore une ancienne version, veuillez la supprimer (comme l'indique maintenant l'avertissement quand vous lancez les anciennes versions).

### Est-ce que Wow Open Box est conforme aux nouvelles règles?

Oui, c'est le but exact, avoir quelque chose de conforme de manière vérifiable. WOB n'envoie rien au jeu, il aide simplement au positionnement des fenêtres et à la gestion du focus et vous permet d'échanger les fenêtres / changer le focus / activer le mode où le focus suit la souris, et toutes les fonctionnalités intéressantes ....

Notez que votre comportement individuel (perturber ou abuser du jeu) peut vous faire bannir, ne vous cachez pas derrière des logiciels ou des addons, ils ne sont pas un bouclier.

Voir aussi [#134](https://github.com/WowOpenBox/WowOpenBox/issues/134) (si vous connaissez quelqu'un chez Blizzard, aidez-nous à confirmer nos hypothèses)

### Les addons WoW comme `followme`, etc. sont t ils contre les règles? Puis-je être banni parce que j'utilise des addons Wow?

Des addons tels que https://github.com/mooreatv/MAMA-multiboxing utilisent l'API sandbox LUA fournie par le jeu et ne peuvent donc faire que ce que cette API permet. Si Blizzard n'aime pas certaines fonctionnalités, ils se débarrassent généralement de la fonctionnalité (la protègent) et ne bannissent pas les joueurs.

Notez que votre comportement individuel (perturber ou abuser du jeu) peut vous faire bannir, ne vous cachez pas derrière des addons.

### J'obtiens "Accès refusé" en essayant de capturer ma fenêtre World of Warcraft

Assurez-vous de quitter complètement l'application battle.net et de la redémarrer, mais pas en tant qu'administrateur
Si vous rencontrez toujours des problèmes, allez sur [discord](https://discord.gg/SMGvEeb)

### J'obtiens l'accès refusé en essayant de capturer ma fenêtre SWTOR

SWTOR lui-même fonctionne en tant qu'administrateur, vous devez donc cliquer avec le bouton droit de la souris sur "Exécuter en tant qu'administrateur" sur OpenMultiBoxing.exe

### Lorsque je change de fenêtre, ma petite fenêtre reste pixélisée / basse résolution

Vous pouvez soit vous assurer que votre fenêtre est définie sur "Plein écran (fenêtré)" avant de la capturer (le meilleur moyen est de la lancer avec l'application bnet, de la définir comme ci-dessous et de quitter pour l'enregistrer)

![Paramètres graphiques Wow](https://user-images.githubusercontent.com/46745059/103143565-69129e80-46cd-11eb-8fb3-6cf4f4602e15.png)

Et la taille de la fenêtre est définie sur Par défaut

![Paramètres graphiques Wow - taille de la fenêtre](https://user-images.githubusercontent.com/46745059/103143637-2d78d400-46cf-11eb-9f1a-a977b4ca0902.png)

Ou vous pouvez être en mode fenêtré mais la taille affichée doit être la bonne (indiquée en WOB) et **l'échelle de rendu doit être `100%`**

### Puis-je changer la couleur, la position et la transparence de la superposition?

Oui, cliquez sur "Overlay Config" pour une interface utilisateur afin de configurer ces paramètres (depuis la [version 1.15.3](https://github.com/WowOpenBox/WowOpenBox/releases/tag/1.15.3))

### Mes comptes sont sur plusieurs battle.net, comment puis-je lancer mes fenêtres WoW?

Vous pouvez ouvrir plusieurs applications bnet et les lancer à partir de n'importe quel numéro, sans avoir à retaper votre mot de passe, puis capturer les fenêtres avec WOB

![Paramètres de l'application Battle.net](https://user-images.githubusercontent.com/46745059/103160210-d9312b00-4786-11eb-9cc7-869f5df851c9.png)

assurez-vous que la dernière case à cocher ^ est cochée afin que vous puissiez en avoir plus d'une ouverte à la fois

### Je ne veux pas utiliser bnet, je veux que toutes mes fenêtres wow démarrent tout de suite

Téléchargez https://github.com/WowOpenBox/WowOpenBox/blob/main/launchwow.bat et modifiez le nombre de fenêtres, le chemin wow, le classic ou le retail, etc. (vous pouvez faire plusieurs copies pour une configuration différente)

Puis double-cliquez pour lancer et utiliser et maintenir la touche de raccourci WOB Capture pour placer toutes vos fenêtres à la fois: `Ctrl-Shift-C` par défaut

La première fois, cela copiera votre WTF \ Config.wtf dans Config-WOB1.wtf, Config-WOB2.wtf ... afin que vous puissiez enregistrer les paramètres individuels par fenêtre (y compris enregistrer l'adresse e-mail du compte et l'ID de licence).

Assurez-vous que cette case est cochée:

![Mémoriser les paramètres du compte](https://user-images.githubusercontent.com/46745059/111082189-34d89e00-84c4-11eb-973a-93f9aa21c230.png)

### Je veux changer un raccourci clavier ou en supprimer un complètement

Il y a maintenant une interface dans le menu `File` pour modifier les raccourcis (Hotkeys)! Utilisez-la!

### Le raccourci ne fonctionne pas. J'ai un clavier international

Les codes devraient être gérés automatiquement quand vous utilisez le panneau Hotkeys, donc ceci ne devrait plus être nécessaire, mais au cas où:

Par exemple sur un clavier français, vous ne pouvez pas utiliser `Ctrl-Shift-&` (la touche du `1`), vous devez utiliser le code de la touche à la place, donc `Ctrl-Shift-0x31`

Vérifiez d'abord si la [touche a un nom ci-dessous](#quels-noms-de-touches-puis-je-utiliser-dans-la-liste-des-touches) et utilisez-le, sinon vous pouvez trouver les codes des touches sur https://docs.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes

### J'obtiens une erreur indiquant que le raccourci est déjà pris

Vérifiez que vous n'avez pas de programmes en cours d'exécution qui ont enregistré ce raccourci, par exemple AMD/ATI Radeon Software est connu pour prendre des raccourcis très basiques comme `Ctrl-Shift-C` que WOB/OMB utilise par défaut, vous pouvez désactiver cela dans ses paramètres.

### Quels noms de touches puis-je utiliser dans la liste des touches?

Pour les raccourcis clavier (c'était aussi le cas pour le RR, désormais supprimé):

En plus de n'importe quel caractère, vous pouvez entrer l'un des noms suivants:

ACCEPT ADD ALT APPS BACK BACKSPACE BKSP BREAK BROWSER_BACK BROWSER_FAVORITES BROWSER_FORWARD BROWSER_HOME BROWSER_REFRESH BROWSER_SEARCH BROWSER_STOP BS CAPITAL CAPSLOCK CLEAR CONTROL CONVERT DECIMAL DEL DELETE DIVIDE DOWN END ENTER ESC ESCAPE EXECUTE F1 F10 F11 F12 F13 F14 F15 F16 F17 F18 F19 F2 F20 F21 F22 F23 F24 F3 F4 F5 F6 F7 F8 F9 FINAL HANGEUL HANGUL HANJA HELP HOME INS INSERT JUNJA KANA KANJI LALT LAUNCH_APP1 LAUNCH_APP2 LAUNCH_MAIL LAUNCH_MEDIA_SELECT LCONTROL LEFT LMENU LSHIFT LWIN MEDIA_NEXT_TRACK MEDIA_PLAY_PAUSE MEDIA_PREV_TRACK MEDIA_STOP MENU MODECHANGE MULTIPLY NEXT NONCONVERT NUMLOCK NUMPAD0 NUMPAD1 NUMPAD2 NUMPAD3 NUMPAD4 NUMPAD5 NUMPAD6 NUMPAD7 NUMPAD8 NUMPAD9 PAUSE PGDN PGUP PRINT PRIOR PRTSC RALT RCONTROL RETURN RIGHT RMENU RSHIFT RWIN SCROLL SCROLLLOCK SELECT SEPARATOR SHIFT SLEEP SNAPSHOT SPACE SUBTRACT TAB UP VOLUME_DOWN VOLUME_MUTE VOLUME_UP

### J'ai plus de 10 fenêtres, comment configurer leurs raccourcis?

Par défaut, WOB ne met que des exemples de raccourcis utilisant F1-F10 pour le focus et l'échange des fenêtres individuelles. Mais vous pouvez modifier les paramètres et ajouter
```
	hk11,focus	some-key-sequence
	hk11,swap	another-key-sequence
```
etc. pour 12, 13... selon vos besoins
(notez que les paramètres sont triés par ordre alphabétique, donc les paramètres de la fenêtre 10 se trouvent entre 1 et 2, et pas après hk9 comme on pourrait s'y attendre en cherchant dans le fichier)

### C'était quoi le champ "direct keys" du RR?

Voir les [notes de version de la v4.6.3](https://github.com/WowOpenBox/WowOpenBox/releases/tag/v4.6.3) où c'est expliqué en détail. Si vous avez encore besoin d'aide, demandez sur [discord](https://discord.gg/SMGvEeb).

### Mes jeux rament

Assurez-vous de vérifier et de définir un FPS maximum pour chacune de vos fenêtres de jeu (si vous jouez à Wow, le mieux est de lancer un seul wow, de faire tous les réglages et de quitter pour qu'il les enregistre dans `config.wtf` qui sera ensuite utilisé par toutes vos fenêtres)

Pour un changement de fenêtre le plus rapide possible, utilisez la même valeur pour le FPS max au premier plan et en arrière-plan, avec des réglages graphiques suffisamment bas pour atteindre ce FPS cible sur toutes les fenêtres tout le temps ou presque. En particulier, vérifiez que vous n'avez pas d'anticrénelage (Anti Aliasing) coûteux ni d'échelle de rendu au-dessus de 100%, pas de MSAA etc. dans les paramètres avancés. Essayez aussi DX11 et DX12, selon votre machine l'un peut être plus fluide que l'autre. Vérifiez dans le moniteur de performances que vous n'atteignez jamais 100% sur le GPU, le CPU ou la mémoire, sinon ça va ramer.

Pendant vos tests, faites `Ctrl-R` sur toutes les fenêtres pour voir les FPS en jeu.

![](https://user-images.githubusercontent.com/46745059/109690460-38bb0680-7b3b-11eb-8f96-31a4dea1fe70.png)

### Mon jeu autorise l'envoi de touches (broadcasting), avez-vous une solution?

Oui, voir le projet frère https://github.com/OpenMultiBoxing/OpenMultiBoxing#openmultiboxing
(Support complet de l'envoi de touches ainsi que des clics gauche et droit)

### Y a-t-il des vidéos?

Oui:

Tutoriel/démo par l'auteur principal https://youtu.be/s4sCBdkXqUk

La configuration personnalisée de Confessor pour les instances classic: https://youtu.be/InHlFNRqTBc

La comparaison de Furyswipes et un boss mythique de Shadowlands vaincu: https://youtu.be/pwnpqsBt8rU?t=492

### D'autres questions?

Voir aussi la [FAQ](FAQ) en anglais.
