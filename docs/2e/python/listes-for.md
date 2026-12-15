% Copyright 2024 Caroline Blank <caro@c-space.org>
% SPDX-License-Identifier: CC-BY-NC-SA-4.0

```{defaults} exec
:editor-config: store: 'cloud'
```

# Listes - Boucles for

La boucle `for` permet d'accéder à tous les éléments d'une liste l'un après
l'autre.

## Par position

Dans ce cas, les éléments sont parcourus au moyen de leur index. Pour déterminer
l'index du dernier élément et éviter une erreur lors de l'exécution, nous
utilisons la fonction `len(liste)` qui retourne le nombre d'élément dans une
liste.

### Exemple {num2}`exemple`

```{exec} python
:editor:
notes = [5, 5.5, 4, 5.5, 6]

# Cette boucle parcourt tous les index de la liste de 0 à la longueur de la liste - 1
for i in range(len(notes)):
  print(notes[i])
```

## Par élément

En Python, il est possible de parcourir directement les éléments d'une liste.

### Exemple {num2}`exemple`

```{exec} python
:editor:
notes = [5, 5.5, 4, 5.5, 6]

# Cette boucle parcourt les éléments les uns après les autres
for note in notes:    # La variable note change de valeur à chaque itération
  print(note)
```

## Exercice {num2}`exercice`

Avant de les exécuter, déterminez ce que font les programmes suivants.

{.lower-alpha-paren}
1.  ```{exec} python
    :editor:
    itineraire = ["Bulle", "Riaz", "Marsens", "Echarlens", "Charmey"]
    print("Début de l'itinéraire")

    for ville in itineraire:
        print("Vas à", ville)

    print("Tu es arrivé!")
    ```

2.  ```{exec} python
    :editor:
    notes = [5.5, 3.8, 6, 6, 3.5, 4,5]
    nb_notes_insuf = 0

    for note in notes:
      if note < 4:
        nb_notes_insuf += 1

    print("Tu as fait", nb_notes_insuf, "notes insuffisantes.")
    ```

## Exercice {num2}`exercice`

{.lower-alpha-paren}
1. Écrivez une programme qui génère une liste de 50 nombres entiers tirés au
hasard entre 1 et 1000.
2. Déterminez le nombre de nombres strictement supérieurs à 850.
3. Définissez une fonction `sup(liste, limite)` qui prend en paramètre une liste
    et une limite et qui retourne le nombres de nombres de la `liste` qui sont
    supérieurs à la `limite` donnée.

```{exec} python
:editor: 51fa6ba6-954c-4728-ab9a-b264c595416f
# Écrivez le programme ici
```

````{solution}
```{exec} python
:linenos:
from random import randint

nombres = []

# Genère la liste de 50 nombres entiers
for _ in range(50):
  nombres.append(randint(1, 1000))

limite = 850
compteur = 0
for nombre in liste:
  if nombre > limite:
    compteur += 1

print("Il y a", compteur, "nombres supérieurs à", limite, ".")
print(nombres)
```
````

## Exercice {num2}`exercice`

Une liste de notes a été générée aléatoirement et sauvegardée dans la
variable `notes`.

{.lower-alpha-paren}
1. Déterminez le nombre de notes insuffisantes.
2. Déterminez la moyenne.
3. Déterminez la meilleure note obtenue.
4. Définissez 3 fonctions pour effectuer a), b) et c).

```{exec} python
:name: python-liste-notes
:class: hidden
from random import uniform, randint

def genere_liste_notes(nb_notes):
  notes = []
  for _ in range(nb_notes):
    notes.append(round(uniform(2, 6), 1))
  return notes

notes = genere_liste_notes(randint(7, 15))
```

```{exec} python
:after: python-liste-notes
:editor: 7b52a83c-340a-4748-8f66-4b415d06aef6
print(notes)

# Complétez le progamme à partir de là
nb_notes_insuffisantes =

moyenne =

meilleure_note =

print("Il y a ", nb_notes_insuffisantes, "notes insuffisantes.")
print("La moyenne est de", moyenne)
print("La meilleure note obtenue est", meilleure_note)
```

````{solution}
```{exec} python
:linenos:
:after: python-liste-notes
print(notes)
nb_notes_insuffisantes = 0
for note in notes:
    if note < 4:
        nb_notes_insuffisantes += 1
moyenne = sum(notes) / len(notes)

meilleure_note = 0
for note in notes:
    if note > meilleure_note:
        meilleure_note = note

print("Il y a", nb_notes_insuffisantes, "notes insuffisantes.")
print("La moyenne est de", moyenne)
print("La meilleure note obtenue est", meilleure_note)

```
````
