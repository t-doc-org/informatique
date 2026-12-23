% Copyright 2024 Caroline Blank <caro@c-space.org>
% SPDX-License-Identifier: CC-BY-NC-SA-4.0

```{defaults} exec
:editor-config: store: 'cloud'
```

# Boucle while

## Répétition d'un bloc d'instructions

La boucle while (qui signifie "tant que" en anglais) permet de répéter un bloc
d'instructions tant qu'une condition est vraie.

```{exec} python
:when:
while condition:
  instruction 1
  instruction 2
  ...
```

````{list-grid} 1fr 1fr
- # Programme
  ```{exec} python
  :editor:
  nb_points = 0
  max = 10
  while nb_points < max:
    print("Points:", nb_points)
    nb_points += 3
  print("Bravo!")
  ```
- # Ordinogramme
  ```{figure} images/while.png
  :alt: Ordinogramme boucle for
  ```
````

La boucle `while` peut être utilisée comme une boucle `for`. Pour cela, il faut
définir un compteur qui va "compter" le nombre de répétitions.

````{list-grid} 1fr 1fr
- # Boucle for
  ```{exec} python
  :editor:
  for _ in range(10):
    print("Hello")
  ```
- # Boucle while
  ```{exec} python
  :editor:
  compteur = 0
  while compteur < 10:
    print("Hello")
    compteur += 1
  ```
````

```{important}
Il ne faut pas oublier d'incrémenter (augmenter) le compteur à chaque passage
dans la boucle, sinon la condition sera toujours vraie et la boucle ne
s'arrêtera jamais (boucle infinie). Cela fait "planter" le programme.
```

### Exercice {num2}`exercice`

Sans l'exécuter, qu'affiche le programme suivant?

```{exec} python
:editor:
n = 0
while n < 4:
  print(n)
  n += 1
```

### Exercice {num2}`exercice`

{.lower-alpha-paren}
1. Modifiez le programme ci-dessous pour qu'il affiche les nombres entiers de 0
    à 10.
2. Modifiez le programme ci-dessous pour qu'il affiche les nombres entiers de 1
    à 11.
3. Modifiez le programme ci-dessous pour qu'il affiche les nombres entiers de 4
    à 9.
4. Modifiez le programme ci-dessous pour qu'il affiche les nombres entiers de 1
    à 20 en comptant de 2 en 2 (1, 3, 5, ..., 19).
5. Modifiez le programme ci-dessous pour qu'il affiche les nombres entiers de 2
    à 30 en comptant de 3 en 3 (2, 5, 8, ..., 29).

```{exec} python
:editor:
n = 0
while n < 4:
  print(n)
  n += 1
```

````{solution}
Pour modifier la valeur de départ, modifiez la valeur de `n` à la ligne 1.<br>
Pour modifier la valeur d'arrivée, modifiez la condition de la ligne 2.<br>
Pour modifier le pas, modifiez l'incrémentation à la ligne 4.
````

### Exercice {num2}`exercice`

{.lower-alpha-paren}
1.  Écrivez un programme qui affiche les nombres entiers de 1 jusqu'à 100 et
    affiche à la fin "C'est long de compter jusqu'à 100!".
2.  Modifiez le programme pour demander à l'utilisateur jusqu'à combien il faut
    compter. N'oubliez pas d'adapter la dernière phrase.

```{exec} python
:editor: d9ce7741-30c3-4891-a481-0f84f99d4e9f
```

````{solution}
```{exec} python
:linenos:
n = 1
max = int(input("Jusqu'à combien veux-tu compter?"))
while n <= max:
  print(n)
  n += 1
print("C'est long de compter jusqu'à", max, "!")
```
````

### Exercice {num2}`exercice`

Écrivez un programme qui calcule et affiche la somme des dix premiers nombres
entiers plus grands que 0.

```{exec} python
:editor: 861f4829-841e-48f7-8597-91d4153f3cde
```

````{solution}
Il faut calculer: $1 + 2 + 3 + 4 + 5 + 6 + 7 + 8 + 9 + 10$

```{exec} python
:linenos:
somme = 0
n = 1
while n <= 10:
  somme += n
  n += 1
print(somme)
```
````

<!-- Modifiez cette exercice comme exercice de compréhension -->
### Exercice {num2}`exercice`

```{role} input(quiz-input)
:right: width: 10rem;
:check: json remove
```

````{quiz}
{.lower-alpha-paren}
1.  {input}`{"21": true}`
    Qu'affiche le progamme suivant?

    ```{exec} python
    :when:
    :linenos:
    s = 0
    n = 1
    while n < 7:
      s += n
      n += 1
    print(s)
    ```
2.  {input}`{"22": true}`
    Qu'affiche le progamme suivant?

    ```{exec} python
    :when:
    :linenos:
    a = 1
    n = 8
    while n > 5:
      a += n
      n -= 1
    print(a)
    ```
3.  {input}`{"120": true}`
    Qu'affiche le progamme suivant?

    ```{exec} python
    :when:
    :linenos:
    p = 1
    n = 1
    while n <= 5:
      p *= n
      n += 1
    print(p)
    ```
4.  {input}`{"4": true}`
    Qu'affiche le progamme suivant?
    ```{exec} python
    :when:
    :linenos:
    x = 0
    y = 10
    while x < y:
      y -= x * 2
      x = x + 2
    print(x + y)
    ```
````


### Exercice {num2}`exercice`

{.lower-alpha-paren}
1.  Sans l'exécuter, qu'affiche le programme suivant?
    ```{exec} python
    :editor:
    nombre = int(input("Choisissez un nombre: "))
    i = 1
    while i <= 5:
      print(i * nombre)
      i += 1
    ```
2.  Sans l'exécuter, qu'affiche le programme suivant?
    ```{exec} python
    :editor:
    n = 0
    while n < 50:
      n += 1
      if n % 2 == 0:
        print(n)
    ```

```{solution}
{.lower-alpha-paren}
1.  Le programme affiche les 5 premiers multiples du nombre donné par
    l'utilisateur.
2.  Le programme affiche les nombres paires de 1 à 50 compris.
```


### Exercice {num2}`exercice:py1-boom`

Nous souhaitons créer un programme qui compte le temps avant qu'une bombe
explose. Pour cela, un compte à rebours commencera à 10 et ira jusqu'à 1, puis
le programme affichera "BOOM".

Écrivez un programme qui correspond à l'algorithme suivant:

```{code-block} text
Initialisez une variable compte_a_rebours à 10
Tant que compte_a_rebours est plus grand que 0
    Affichez la valeur de compte_a_rebours
    Retirez 1 à compte_a_rebours
Affichez "BOOM"
```

Ce programme doit alors afficher:

```{code-block} text
10
9
8
7
6
5
4
3
2
1
BOOM
```

```{exec} python
:editor: fffa34af-43d1-40f0-ae0a-30c18ac2e5a0
```

````{solution}
```{exec} python
:linenos:
compte_a_rebours = 10
while compte_a_rebours > 0:
  print(compte_a_rebours)
  compte_a_rebours -= 1
print("BOOM")
```
````

### Exercice {num2}`exercice`

Complétez le programme pour qu'il demande à l'utilisateur la capitale de la
Suisse. Tant que la réponse n'est pas "Berne", le programme redemande une
nouvelle réponse.

Exemple d'exécution:

```{code-block} text
Quelle est la capitale de la Suisse?
Zurich
Faux, essaie encore!
Genève
Faux, essaie encore!
Berne
Bravo!
```

```{exec} python
:editor: c5bf6458-d3df-4458-bb42-6e6edeb8125c
capitale = input("Quelle est la capitale de la Suisse?")

# Complétez le programme ici
while ...:
  capitale = input("Faux, essaie encore!")
print("Bravo!")
```

````{solution}
```{exec} python
:linenos:
capitale = input("Quelle est la capitale de la Suisse?")

while capitale != "Berne":
  capitale = input("Faux, essaie encore!")
print("Bravo!")
```
````

### Exercice {num2}`exercice`

Tout d'abord, sans les exécuter, expliquez la différence entre les deux
programmes. Ensuite, testez-les pour vérifier votre réponse.

````{list-grid} 1fr 1fr
- # Programme 1
  ```{exec} python
  :editor:
  n = 5
  if n < 10:
    n += 1
    print(n)
  ```
- # Programme 2
  ```{exec} python
  :editor:
  n = 5
  while n < 10:
    n += 1
    print(n)
  ```
````

```{solution}
Le programme 1 affichera:
6

Le programme 2 affichera:
6
7
8
9
10

Avec un `if` le condition est testée une seule fois, le bloc d'instructions est
lui aussi exécuté une seule fois, alors qu'avec le `while`, le bloc
d'intructions sera exécuté tant que la condition `n < 10` est vérifiée.
```



### Exercice {num2}`exercice`

Écrivez un programme dans lequel l'utilisateur peut consécutivement entrer les
notes qu'il a faites dans une branche. À la fin, le programme affichera le
nombre de notes insuffisantes qui ont été entrées. Les notes invalides seront
simplement ignorées. Pour terminer le programme, l'utilisateur entrera la note
`99`.

Exemple d'exécution:

```{code-block} text
Entrez une note: 4.5
Entrez une note: 3.4
Entrez une note: 6
Entrez une note: 3.9
Entrez une note: 5.1
Entrez une note: 99
Vous avez fait 2 notes insuffisantes
```

```{exec} python
:editor: 931d1c5b-562f-4541-b9f9-9507cb6e4ed1
```

````{solution}
```{exec} python
:linenos:
nb_notes_insuf = 0
note = float(input("Entrez une note: "))
while note != 99:
  if note >= 1 and note < 4:
    nb_notes_insuf += 1
  note = float(input("Entrez une note: "))
print("Vous avez fait", nb_notes_insuf, "notes insuffisantes")
```
````

### Exercice {num2}`exercice`

Reprenez l'{numref}`exercice %s<exercice:py1-boom>` et modifiez-le pour qu'à
partir de 3, il affiche également "Fuyez!".

```{code-block} text
10
9
...
4
3 Fuyez!
2 Fuyez!
1 Fuyez!
BOOM
```

```{exec} python
:editor: 7ff640be-fd71-493b-bb0c-f7c495af9ac2
```

````{solution}
```{exec} python
:linenos:
compte_a_rebours = 10
while compte_a_rebours > 0:
  if compte_a_rebours <= 3:
    print(compte_a_rebours, "Fuyez!")
  else:
    print(compte_a_rebours)
  compte_a_rebours -= 1
print("BOOM")
```
````

### Exercice {num2}`exercice`

Bob souhaite construire une pyramide à base carrée comme sur la photo.

```{figure} images/pyramide.png
:alt: Pyramide
:width: 200px
:align: center
```

````{tab-set}
:sync-group: etape
```{tab-item} Étape 1
:sync: etape1
Écrivez un programme qui permet de calculer le nombre de billes nécessaires pour
construire la pyramide de l'image (elle a 7 étages). Utilisez une boucle.
```

```{tab-item} Étape 2
:sync: etape2
Modifiez le programme précédent pour calculer le nombre de billes nécessaires
pour construire une pyramide à 100 étages.
```

```{tab-item} Étape 3
:sync: etape3
Modifiez le programme pour que l'utilisateur puisse choisir le nombre d'étages.
```
````

```{exec} python
:editor: e71a7353-1236-4047-8c5b-2dcd42017bfa
```

````{solution}
Étape 1:

```{exec} python
:linenos:
nb_billes = 0
etage = 1
while etage <= 7:
  nb_billes += etage ** 2
  etage += 1
print(nb_billes)
```

Étape 2:

```{exec} python
:linenos:
nb_billes = 0
etage = 1
while etage <= 100:
  nb_billes += etage ** 2
  etage += 1
print(nb_billes)
```

Étape 3:

```{exec} python
:linenos:
nb_billes = 0
etage = 1
nb_etages = int(input("Choisissez le nombre d'étages: "))
while etage <= nb_etages:
  nb_billes += etage ** 2
  etage += 1
print(nb_billes)
```
````

### Exercice {num2}`exercice`

Vous empruntez 2'500 CHF à 7.9 % sous la forme d'un crédit à la consommation pour
vous offrir un scooter.

````{tab-set}
:sync-group: etape
```{tab-item} Étape 1
:sync: etape1
Calculez le montant d'intérêt à payer si vous remboursez l'entier de cette somme
dans 40 mois.
```

```{tab-item} Étape 2
:sync: etape2
Calculez le montant total à payer.
```

```{tab-item} Étape 3
:sync: etape3
Modifiez le programme pour que l'utilisateur puisse choisir le montant à
emprunter et la durée du crédit en mois et qu'il soit possible de changer le
taux d'intérêt facilement.
```
````

```{exec} python
:editor: ef2f4021-ec53-4db3-9679-39209bbcf6c1
```

````{solution}
Étape 1:

```{exec} python
:linenos:
dette = 1500
interets = dette * 7.9 / 100 * 40 / 12
print(interets)
```

Étape 2:

```{exec} python
:linenos:
dette = 1500
montant_total = dette + dette * 7.9 / 100 * 40 / 12
print(montant_total)
```

Étape 3:

```{exec} python
:linenos:
taux = 7.9 / 100
dette = float(input("Quel montant voulez-vous emprunter?"))
duree = float(input("Quelle est la durée de l'emprunt?"))
montant_total = dette + dette * taux * duree / 12
print(montant_total)
```
````

### Exercice {num2}`exercice`

Vous achetez une voiture à 15'000 CHF avec un crédit dont le taux est de 10.5%.
Vous pouvez rembourser 550 CHF par mois (intérêts compris).

Combien de mensualités sont nécessaires pour rembourser la totalité du montant?

```{exec} python
:editor: dca83242-8a76-44d3-8dee-46815635908a
```

````{solution}
```{exec} python
:linenos:
dette = 15000
taux = 10.5 / 100
remboursement = 550
nb_mensualites = 0
while dette > 0:
  dette += dette * taux * 1 / 12
  nb_mensualites += 1
  if dette >= remboursement:
    dette -= remboursement
    print("Après", nb_mensualites, "mois, la dette est de", dette, "CHF.")
  else:
    print("Le dernier versement sera de", dette, "CHF.")
    dette = 0
print("Nombre de mensualités nécessaires pour rembourser la dette:", nb_mensualites)
```
````
