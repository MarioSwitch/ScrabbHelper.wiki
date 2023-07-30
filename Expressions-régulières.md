Les expressions régulières sont utilisées dans le mode "Filtre" de l'application. Ce sont des textes comportant des métacaractères, permettant de chercher efficacement des parties de texte dans un texte plus grand (ici, des mots dans le dictionnaire).

## Liste des principaux métacaractères

* `^` signifie le début du mot. Par exemple, `^et` liste tous les mots commençant par "et".

* `$` signifie la fin du mot. Par exemple, `et$` liste tous les mots finissant par "et".

* `.` remplace n'importe quel caractère (joker). Par exemple, `d.b` liste tous les mots contenant un "d", suivi par n'importe quelle lettre, puis un "b".

* `{1,4}` (exemple) : répète le caractère (ou le groupe) précédent entre 1 et 4 fois. Par exemple, `d.{1,4}b` liste tous les mots contenant un "d", suivi de 1 à 4 caractères (n'importe lesquelles), puis un "b".

* Les parenthèses permettent de créer un groupe. Ces groupes permettent, notamment, de répéter plusieurs caractères plusieurs fois grâce à la syntaxe ci-dessus.

* `|` ou `[]` permettent de saisir plusieurs possibilités. Par exemple, `(a|b)` ou `[ab]` liste tous les mots contenant un "a" ou un "b".

* `[^]` permet de saisir des lettres à exclure. Par exemple, `d[^ab]n` liste tous les mots contenant un "d", suivi de n'importe quelle lettre sauf "a" et "b", puis un "n".

Évidemment, plusieurs métacaractères peuvent être utilisées dans une même expression régulière.

Pour une liste plus complète et détaillée, rendez-vous sur la [page Wikipédia](https://fr.wikipedia.org/wiki/Expression_r%C3%A9guli%C3%A8re).

## Exemple difficile et détaillé

`^d.{3}[^abc].{0,2}$`

Mots commençant par "d" (`^d`), suivi de 3 lettres (`.{3}`), suivi d'une lettre qui n'est pas "a", "b", ou "c" (`[^abc]`), suivi de 0 à 2 lettres (`.{0,2}`) et qui se termine ici (`$`).