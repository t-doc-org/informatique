% Copyright 2024 Caroline Blank <caro@c-space.org>
% SPDX-License-Identifier: CC-BY-NC-SA-4.0

```{defaults} exec
:editor-config: store: 'cloud'
```

```{exec} python
:name: fonctions_dessin_svg
:class: hidden
:include: fonctions-dessin.py
:when:
creation_image(600, 400, "#FFFFFF")
```

```{exec} python
:name: rendu
:class: hidden
:include: fonctions-dessin.py
:when:
# Affiche l'image
render(img)
```

# Boucle for

## Répétition d'un bloc d'instructions

La boucle `for` permet de répéter un bloc d'instructions un nombre de fois connu
à l'avance.

```{exec} python
:when:
for _ in range(nb_repetitions):
  instruction 1
  instruction 2
  ...
```

### Exemple {num2}`exemple`

````{list-grid} 1fr 1fr
- # Programme
  ```{exec} python
  :editor:
  print("Voici ma punition:")
  for _ in range(10):
    print("Je dois faire mes devoirs.")
  print("J'ai fini.")
  ```
- # Ordinogramme
  ```{figure} images/boucle-for.png
  :alt: Ordinogramme boucle for
  ```
````

### Exercice {num2}`exercice`

Sans les exécuter, qu'affichent les programmes suivants?

Ensuite, testez vos réponses en les exécutant.

{.lower-alpha-paren}
1.  ```{exec} python
    :linenos:
    print("Lancer d'une pièce.")
    for _ in range(5):
      print("Pile")
    print("Fin du jeu")
    ```

2.  ```{exec} python
    :linenos:
    print("Lancer d'une pièce.")
    for _ in range(3):
      print("Pile")
      print("Face")
    print("Fin du jeu")
    ```

3.  ```{exec} python
    :linenos:
    print("Lancer d'une pièce.")
    for _ in range(2):
      print("Pile")
      print("Face")
      print("Pile")
    print("Fin du jeu")
    ```

4.  ```{exec} python
    :linenos:
    print("Lancer d'une pièce.")
    for _ in range(2):
      print("Pile")
      print("Face")
      print("Pile")
      print("Fin du jeu")
    ```

### Exercice {num2}`exercice`

`````{tab-set}
:sync-group: etape
````{tab-item} Étape 1
:sync: etape1
Que fait le programme suivant?
````

````{tab-item} Étape 2
:sync: etape2
Modifiez-le pour qu'il affiche 3 fois "Salut".
````

````{tab-item} Étape 3
:sync: etape3
Modifiez-le pour qu'il affiche:
```{code-block} text
Salut
Comment ça va?
Salut
Comment ça va?
Salut
Comment ça va?
```
````

````{tab-item} Étape 4
:sync: etape4
Modifiez-le pour qu'il affiche:
```{code-block} text
De bon matin, un perroquet rencontre un autre perroquet et dit:
Salut
Comment ça va?
Salut
Comment ça va?
Salut
Comment ça va?
Au revoir!
```
````

`````

```{exec} python
:editor: cdf06593-2fc5-4f68-af74-2a6113bec6dc
for _ in range(6):
  print("Salut")
```

````{solution}
```{exec} python
:linenos:
print("De bon matin, un perroquet rencontre un autre perroquet et dit:")
for _ in range(3):
  print("Salut")
  print("Comment ça va?")
print("Au revoir!")
```
````

### Exercice {num2}`exercice`

```{defaults} quiz-check
:randomize:
:class: grid-2
```

{.lower-alpha-paren}
1. Qu'affiche le progamme suivant?

    ```{exec} python
    :name: ex1.1
    :after: fonctions_dessin_svg
    :when:
    :linenos:
    x = 50
    y = 50
    largeur = 50
    hauteur = 100
    couleur = "green"

    for _ in range(3):
      rectangle(x, y, largeur, hauteur, couleur)

    ```
    `````{quiz}
    ````{quiz-check}
    - :
      ```{exec} python
      :after: ex1.1
      :when: load
      :then: rendu
      :class: hidden
      ```
    - ```{exec} python
      :when: load
      :class: hidden
      :after: fonctions_dessin_svg
      :then: rendu
      x = 50
      y = 50
      largeur = 50
      hauteur = 100
      couleur = "green"

      for _ in range(3):
        rectangle(x, y, largeur, hauteur, couleur)
        x += 150
      ```
    - ```{exec} python
      :when: load
      :class: hidden
      :after: fonctions_dessin_svg
      :then: rendu
      x = 50
      y = 50
      largeur = 50
      hauteur = 100
      couleur = "green"

      for _ in range(3):
        rectangle(x, y, largeur, hauteur, couleur)
        y += 100
      ```
    - ```{exec} python
      :when: load
      :class: hidden
      :after: fonctions_dessin_svg
      :then: rendu
      x = 50
      y = 50
      largeur = 50
      hauteur = 100
      couleur = "green"

      for _ in range(3):
        rectangle(x, y, largeur, hauteur, couleur)
        x += 150
        y += 100
      ```
    ````
    `````
2. Qu'affiche le progamme suivant?

    ```{exec} python
    :name: ex1.2
    :after: fonctions_dessin_svg
    :when:
    :linenos:
    x = 200
    y = 50
    largeur = 50
    hauteur = 100
    couleur = "blue"

    for _ in range(2):
      rectangle(x, y, largeur, hauteur, couleur)
      x += 80

    ```
    `````{quiz}
    ````{quiz-check}
    - :
      ```{exec} python
      :after: ex1.2
      :when: load
      :then: rendu
      :class: hidden
      ```
    - ```{exec} python
      :when: load
      :class: hidden
      :after: fonctions_dessin_svg
      :then: rendu
      x = 200
      y = 50
      largeur = 50
      hauteur = 100
      couleur = "blue"

      for _ in range(2):
        rectangle(x, y, largeur, hauteur, couleur)
        x -= 80
      ```
    - ```{exec} python
      :when: load
      :class: hidden
      :after: fonctions_dessin_svg
      :then: rendu
      x = 200
      y = 50
      largeur = 50
      hauteur = 100
      couleur = "blue"

      for _ in range(2):
        rectangle(x, y, largeur, hauteur, couleur)
        y += 120
      ```
    - ```{exec} python
      :when: load
      :class: hidden
      :after: fonctions_dessin_svg
      :then: rendu
      x = 200
      y = 50
      largeur = 50
      hauteur = 100
      couleur = "blue"

      for _ in range(2):
        rectangle(x, y, largeur, hauteur, couleur)
        x += 80
        y += 80
      ```
    ````
    `````
3. Qu'affiche le progamme suivant?

    ```{exec} python
    :name: ex1.3
    :after: fonctions_dessin_svg
    :when:
    :linenos:
    x = 300
    y = 100
    rayon = 50
    couleur = "magenta"

    for _ in range(4):
      cercle(x, y, rayon, couleur)
      x += 80
      y += 80

    ```
    `````{quiz}
    ````{quiz-check}
    - :
      ```{exec} python
      :after: ex1.3
      :when: load
      :then: rendu
      :class: hidden
      ```
    - ```{exec} python
      :when: load
      :class: hidden
      :after: fonctions_dessin_svg
      :then: rendu
      x = 300
      y = 100
      rayon = 50
      couleur = "magenta"

      for _ in range(4):
        cercle(x, y, rayon, couleur)
        y += 80
      ```
    - ```{exec} python
      :when: load
      :class: hidden
      :after: fonctions_dessin_svg
      :then: rendu
      x = 300
      y = 100
      rayon = 50
      couleur = "magenta"

      for _ in range(4):
        cercle(x, y, rayon, couleur)
        x += 80
      ```
    - ```{exec} python
      :when: load
      :class: hidden
      :after: fonctions_dessin_svg
      :then: rendu
      x = 300
      y = 100
      rayon = 50
      couleur = "magenta"

      for _ in range(4):
        cercle(x, y, rayon, couleur)
        x -= 80
        y += 80
      ```
    ````
    `````

### Exercice {num2}`exercice`

Le 1{sup}`er` janvier, les parents de Chrystel ont déposé sur son livret
d'épargne 15 000 CHF au taux de 0.5 %.

````{tab-set}
:sync-group: etape
```{tab-item} Étape 1
:sync: etape1
Écrivez un programme pour calculer le montant qu'elle aura après 1 an. Utilisez
une variable `montant`.
```

```{tab-item} Étape 2
:sync: etape2
Modifiez le programme précédent pour calculer le montant qu'elle aura dans 10
ans. Utilisez une boucle `for`.
```

```{tab-item} Étape 3
:sync: etape3
Modifiez le programme pour que l'utilisateur puisse choisir la durée (le nombre
d'années) et la montant initial. Utilisez une variable `duree`.
```

```{tab-item} Étape 4
:sync: etape4
Modifiez le programme pour que l'utilisateur puisse aussi choisir le taux
d'intérêt (en %). Utilisez une variable `taux`.
```
````

```{exec} python
:editor: b0e0d36f-ab70-423e-bcaa-ed4c8007fad2
```

````{solution}
Étape 1:

```{exec} python
:linenos:
montant = 15000
montant += 0.5 / 100 * montant
print(montant)
```

```{exec} python
:linenos:
montant = 15000
montant = 100.5 / 100 * montant
print(montant)
```

Étape 2:

```{exec} python
:linenos:
montant = 15000
for _ in range(10):
  montant += 0.5 / 100 * montant
print(montant)
```

```{exec} python
:linenos:
montant = 15000
for _ in range(10):
  montant = 100.5 / 100 * montant
print(montant)
```

Étape 3:
```{exec} python
:linenos:
montant = float(input("Montant déposé: "))
duree = int(input("Durée du placement: "))
for _ in range(duree):
  montant += 0.5 / 100 * montant
print(montant)
```

```{exec} python
:linenos:
montant = float(input("Montant déposé: "))
duree = int(input("Durée du placement: "))
for _ in range(duree):
  montant = 100.5 / 100 * montant
print(montant)
```

Étape 4:

```{exec} python
:linenos:
montant = float(input("Montant déposé: "))
duree = int(input("Durée du placement: "))
taux = float(input("Taux d'intérêt en %: "))
for _ in range(duree):
  montant += taux / 100 * montant
print(montant)
```

```{exec} python
:linenos:
montant = float(input("Montant déposé: "))
duree = int(input("Durée du placement: "))
taux = float(input("Taux d'intérêt en %: "))
for _ in range(duree):
  montant = (taux + 100) / 100 * montant
print(montant)
```
````

```{important}
La boucle `for` fait plus que juste répéter x fois un bloc d'instructions, elle
permet de parcourir un objet itérable (liste, ensemble, chaine de caractères).
Vous l'utiliserez en 2<sup>e</sup> année, lorsque vous traiterez les listes.
```

