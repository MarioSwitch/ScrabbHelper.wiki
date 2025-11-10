> [!IMPORTANT]
> **Éditions Larousse** (pour **L'Officiel du jeu Scrabble**), **Collins** (pour **Collins Scrabble Words**) et **NASPA** (pour **NASPA Word List**) ne fournissent pas de listes numériques libres comportant l'intégralité des mots jouables.
>
> Par conséquent, les [fichiers utilisés par l'application](https://github.com/MarioSwitch/ScrabbHelper/tree/master/app/src/main/assets) ne proviennent **PAS** de sources officielles !

# Dictionnaires
## 🇫🇷 ODS (_Officiel du jeu Scrabble_)
### ODS9
Dictionnaire basé sur l'ODS8, en ajoutant les nouveaux mots de cette version[<sup>[1]</sup>](#refs), et en retirant les mots supprimés[<sup>[2]</sup>](#refs).

D'après la page Wikipédia (bien que la section concernée soit marquée comme contenant un travail inédit), cette 9ᵉ édition contient 407 128 entrées, ce qui est cohérent avec les fichiers récupérés : 402 325 (entrées de l'ODS8) + 4 868 (nouvelles entrées) - 65 (entrées à rayer) = 407 128.

Cependant, le mot "zootechnicie" présent dans la liste des entrées à rayer, n'est déjà pas dans l'ODS8, et ne peut donc pas être retiré.
Par conséquent, l'ODS9 utilisé possède 407 129 entrées au lieu de 407 128.

### ODS8

La liste complète[<sup>[3]</sup>](#refs) contient 411 430 mots au lieu de 402 325 (d'après la même page Wikipédia), puisqu'elle contient des mots de 16 lettres et plus.

En retirant ces mots (l'ODS8 ne contenant que des mots de 15 lettres et moins), la liste n'est alors plus composée que de 402 325 mots.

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

<a name="refs"></a>
# Sources (liens externes)
1. https://github.com/patquoi/RadStudio/blob/master/Duplicata/ods9/bin/Mots%20nouveaux.txt
2. https://github.com/patquoi/RadStudio/blob/master/Duplicata/ods9/bin/Mots%20retir%C3%A9s.txt
3. https://github.com/Thecoolsim/French-Scrabble-ODS8/blob/main/French%20ODS%20dictionary.txt
5. https://gist.github.com/scrabblewords/6b7d99f608cd428efe2a21228c62a788
6. https://en.wikipedia.org/w/index.php?title=Collins_Scrabble_Words&oldid=1215979096
7. https://github.com/scrabblewords/scrabblewords/
8. https://github.com/katielin019/zyzzyva/blob/main/zyzzyva_3.4.1.txt
9. https://www.scrabbleplayers.org/w/NASPA_Zyzzyva:_The_Last_Word_in_Word_Study
10. https://en.wikipedia.org/w/index.php?title=NASPA_Word_List&oldid=1227691810

https://fr.wikipedia.org/wiki/L%27Officiel_du_jeu_Scrabble
https://en.wikipedia.org/wiki/Collins_Scrabble_Words
https://en.wikipedia.org/wiki/NASPA_Word_List