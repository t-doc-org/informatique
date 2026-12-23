% Copyright 2025 Caroline Blank <caro@c-space.org>
% SPDX-License-Identifier: CC-BY-NC-SA-4.0

# Python 1

```{include} /_include/entete-examen.export.md
```
```{class} align-center
**Attention au soin. Calculatrice autorisée.**
```
---

## Question {nump}`question`{points}`3`

En fonction du programme ci-dessous, complétez le type de variables:

```{exec} python
:when:
nom = input("Quel est ton nom")
nombre = 45 / 3
marie = False
```

`marie` est une variable de type: {leader}`.`

`nom` est une variable de type: {leader}`.`

`nombre` est une variable de type: {leader}`.`

```{solution}
`marie` est une variable de type: bool ou booléen\
`nom` est une variable de type: str ou string\
`nombre` est une variable de type: float ou flottant
```

## Question {nump}`question`{points}`3`

Complétez le tableau d'états pour le progamme suivant.

````{list-grid} 1fr 1fr
-   ```{exec} python
    :when:
    :linenos:
    a = 7
    b = a / 2
    b += 3
    c = a < b
    d = 13 // 6
    a = 9 % 5
    d = a ** 2
    c = a < 4 or b > 3
    ```
-   ```{flex-table} function-table align-center
    |ligne|$\quad a\quad$|$\quad b\quad$|$\quad c\quad$|$\quad d\quad$
    |1||||
    |2||||
    |3||||
    |4||||
    |5||||
    |6||||
    |7||||
    |8||||
    ```
````

````{solution}
```{flex-table} function-table align-center
|ligne|$\quad a\quad$|$\quad b\quad$|$\quad c\quad$|$\quad d\quad$
|1|7|?|?|?
|2|7|3.5|?|?
|3|7|6.5|?|?
|4|7|6.5|False|?
|5|7|6.5|False|2
|6|4|6.5|False|2
|7|4|6.5|False|16
|8|4|6.5|True|16
```
````

## Question {nump}`question`{points}`1`

```{exec} python
:when:
:linenos:
prenom = "Bob"
age = 15
print("prenom", prenom, age, "age")
```

Qu'affiche le programme ci-dessus?
{vspace}`5lh`

````{solution}
```{code-block} text
prenom Bob 15 age
```
````

## Question {nump}`question`{points}`2`

```{exec} python
:when:
:linenos:
x = 5
for _ in range(3):
    print(x)
    x *= 4
print(x)
```

{.lower-alpha-paren}
1.  Qu'affiche le programme ci-dessus?
    {vspace}`5lh`
2.  Indiquez l'ordre dans lequel les instructions seront exécutées (numéros de
    lignes).
    {vspace}`3lh`

````{solution}
{.lower-alpha-paren}
1.  Le programme va afficher:
    ```{code-block} text
    5
    20
    80
    320
    ```
2. Ordre d'exécution de lignes: 1-2-3-4-2-3-4-2-3-4-5
````

## Question {nump}`question`{points}`2`

```{exec} python
:when:
:linenos:
x = 0
if x <= -1:
  y = 2 * x + 1
elif x <= 3:
  y = -x + 2
else:
  y = 2 * x - 5
print(y, x)
```

{.lower-alpha-paren}
1.  Qu'affiche le programme ci-dessus?
    {vspace}`5lh`
2.  Indiquez l'ordre dans lequel les instructions seront exécutées (numéros de
    lignes).
    {vspace}`3lh`


````{solution}
{.lower-alpha-paren}
1.  Le programme va afficher:
    ```{code-block} text
    2 0
    ```
2. Ordre d'exécution de lignes: 1-2-4-5-8
````

## Question {nump}`question`{points}`4`

Écrivez un programme qui demande à l'utilisateur combien il souhaite acheter de
de mangas dont le prix à l'unité est de 9 francs 60. Ensuite, le programme
calcule et affiche le prix.

L'algorithme est le suivant:
```{code-block} text
Initialiser la variable prix à 9 francs 60
Demander à l'utilisateur: Combien de mangas souhaites-tu acheter?
Calculer le prix_total
Afficher le prix_total
```

L'affichage sera le suivant:
```{code-block} text
Combien de mangas souhaites-tu acheter? 3
Pour 4 mangas, le prix sera de 38.4 CHF.
```

````{solution}
```{exec} python
:editor:
prix = 9.6
nb_mangas = int(input("Combien de mangas souhaites-tu acheter?"))
prix_total = prix * nb_mangas
print("Pour", nb_mangas, "mangas, le prix sera de ", prix_total, "CHF.")
```
````

## Question {nump}`question`{points}`5`

Un zoo pratique les tarifs suivants:
- Les enfants jusqu'à 16 ans révolus et les retraités à partir de 65 ans payent
  15 francs.
- Les jeunes entre 16 et 20 ans payent 22 francs.
- Les adultes à partir de 21 ans payent 28 francs.

Écrivez un programme qui demande son âge à l'utilisateur et affiche le prix à
payer.

````{solution}
```{exec} python
:editor:
age = int(input("Quel est votre âge?"))
if age < 16 or age >= 65:
  prix = 15
elif age <= 20:
  prix = 22
else:
  prix = 28
print("Vous devez payer", prix, "CHF.")
```
````

## Question {nump}`question`{points}`5`

Écrivez un programme qui affiche le texte suivant sans répétitions.

```{exec} python
:after: ex1
:when: load
:class: hidden
```

````{solution}
```{exec} python
:name: ex1
:editor:
print("Mon réveil sonne à 7h00 et je décide d'être un adulte responsable.")
for _ in range(4):
  print("Je clique sur Répéter dans 10 minutes.")
  print("Je me rendors instantanément avec la conscience tranquille.")
print("Il est 7h40, je n'ai plus le temps de me doucher et je pars en pyjama.")
```
````


