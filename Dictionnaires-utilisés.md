_L'Officiel du jeu Scrabble_ et les autres éditeurs de dictionnaires de Scrabble ne proposent pas de fichiers comportant l'intégralité des mots jouables.

Par conséquent, les [fichiers utilisés](https://github.com/MarioSwitch/ScrabbHelper/tree/master/app/src/main/assets) pour rechercher des mots ne sont **PAS** des listes officielles !

# Détails

## 🇫🇷 ODS (_Officiel du jeu Scrabble_)

### ODS9

Basé sur l'ODS8 (version non-étendue), en ajoutant les nouveaux mots de cette version [1], et en retirant les mots présents dans la version 8, mais pas dans celle-ci [2].

D'après la page Wikipédia [3] (même si marquée comme étant sans aucune source, et donc à prendre avec beaucoup de précautions), cette 9ᵉ édition contient 407 128 entrées, ce qui est cohérent avec les fichiers récupérés : 402 325 (entrées de l'ODS8) + 4 868 (nouvelles entrées) - 65 (entrées à rayer) = 407 128.

Cependant, le mot "Zootechnicie" présent dans la liste des entrées à rayer, n'est déjà pas dans l'ODS8, et ne peut donc pas être retiré.
Par conséquent, l'ODS9 utilisé possède 407 129 entrées au lieu de 407 128.

### ODS8 et ODS8 étendu

La liste présente dans ce dépôt [4] contient 411 430 mots au lieu de 402 325 (d'après la même page Wikipédia [3]) puisqu'elle contient des mots de 16 lettres et plus.

La version "étendue" de l'ODS8 correspond au document entier (411 430 entrées), tandis que l'ODS8 classique (non étendu) contient effectivement 402 325 mots. Cette version est simplement une version modifiée de l'ODS8 étendu, dans laquelle tous les mots de 16 lettres et plus ont été retirés.

## 🇬🇧 CSW (_Collins Scrabble Words_)

### CSW21/22

**Note :** Certains sites appellent cette liste de mots "CSW21" tandis que d'autres l'appellent "CSW22". Cette même liste est nommée "CSW21/22" dans l'application et correspond au fichier ``csw21.txt``.

Liste provenant de ce _gist_ [5]. D'après la page Wikipédia [6], la seule différence entre le CSW19 et le CSW21/22 est le retrait de 419 mots jugés offensants. Ce nombre est effectivement retrouvé : 279 496 (entrées du CSW19) - 279 077 (entrées du CSW21/22) = 419.

### CSW19

Liste provenant de ce dépôt [7]. Le nombre de mots (279 496) correspond, d'après la même page Wikipédia [6].

## 🇺🇸 NWL (_NASPA Word List_)

### NWL2023

Liste provenant de ce dépôt [8]. **Zyzzyva** est un "programme d'étude de mots, écrit initialement par Michael Thelen, et désormais maintenu par le Comité Zyzzyva" [9].

La version 3.4.1 de ce logiciel (publiée le 11 mars 2024) utilise bien le dictionnaire NWL2023. De plus, le nombre de mots (196 601) correspond avec les données de la page Wikipédia [10].

### NWL2020

Liste provenant du même dépôt que le CSW19 [7].

# Sources (liens externes)

1. https://github.com/patquoi/RadStudio/blob/master/Duplicata/ods9/bin/Mots%20nouveaux.txt 
2. https://github.com/patquoi/RadStudio/blob/master/Duplicata/ods9/bin/Mots%20retir%C3%A9s.txt 
3. https://fr.wikipedia.org/w/index.php?title=L%27Officiel_du_jeu_Scrabble&oldid=215831975 
4. https://github.com/Thecoolsim/French-Scrabble-ODS8 
5. https://gist.github.com/scrabblewords/6b7d99f608cd428efe2a21228c62a788
6. https://en.wikipedia.org/w/index.php?title=Collins_Scrabble_Words&oldid=1215979096
7. https://github.com/scrabblewords/scrabblewords/
8. https://github.com/katielin019/zyzzyva/blob/main/zyzzyva_3.4.1.txt
9. https://www.scrabbleplayers.org/w/NASPA_Zyzzyva:_The_Last_Word_in_Word_Study
10. https://en.wikipedia.org/w/index.php?title=NASPA_Word_List&oldid=1227691810