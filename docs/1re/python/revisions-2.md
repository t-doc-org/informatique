% Copyright 2025 Caroline Blank <caro@c-space.org>
% SPDX-License-Identifier: CC-BY-NC-SA-4.0

```{defaults} exec
:editor-config: store: 'cloud'
```

# Révisions 2

## Compréhension de programmes

### Exercice {nump}`exercice`

Sans l'exécuter, qu'affiche ce programme:

{.lower-alpha-paren}
1. si `n = 0`?
2. si `n = 5`?
3. si `n = 9`?

Ensuite, exécutez le programme pour vérifier votre réponse.

```{exec} python
:editor:
n = ...
while n <= 5:
  print(n)
  n = n + 1
```

```{solution}
{.lower-alpha-paren}
1. 0\
   1\
   2\
   3\
   4\
   5
2. 5
3. /
```

### Exercice {nump}`exercice`

Sans l'exécuter, qu'affiche ce programme si:

{.lower-alpha-paren}
1. si `n = 0`?
2. si `n = 5`?
3. si `n = 9`?

Ensuite, exécutez le programme pour vérifier votre réponse.

```{exec} python
:editor:
n = ...
while n <= 5:
  n = n + 1
  print(n)
```

```{solution}
{.lower-alpha-paren}
1. 1\
   2\
   3\
   4\
   5\
   6
2. 6
3. /
```

### Exercice {nump}`exercice`

Sans l'exécuter, qu'affiche ce programme si:

{.lower-alpha-paren}
1. si `n = 0`?
2. si `n = 5`?
3. si `n = 9`?

Ensuite, exécutez le programme pour vérifier votre réponse.

```{exec} python
:editor:
n = ...
while n <= 5:
  n = n + 1
print(n)
```

```{solution}
{.lower-alpha-paren}
1. 6
2. 6
3. 9
```

### Exercice {nump}`exercice`

Sans l'exécuter, qu'affiche ce programme si:

{.lower-alpha-paren}
1. `n = 0`?
2. `n = 9`?

Ensuite, exécutez le programme pour vérifier votre réponse.

```{exec} python
:editor:
n = ...
while n <= 5:
  print(n)
  n + 1
```

```{solution}
{.lower-alpha-paren}
1. une infinité de 0
2. \
```

### Exercice {nump}`exercice`

Sans exécuter le programme,

{.lower-alpha-paren}
1. Indiquez l'ordre dans lequel les instructions seront exécutées.
(numéros de lignes).
2. Notez ce qui sera affiché sur la console.

Ensuite, exécutez le programme pour vérifier votre réponse.

```{exec} python
:editor:
n = 6
while n <= 10:
  print(n)
  n += 2
print("J'ai fini!")
```

```{solution}
{.lower-alpha-paren}
1. 1 - 2 - 3 - 4 - 2 - 3 - 4 - 2 - 3 - 4 - 5
2. 6\
   8\
   10\
   J'ai fini!
```

### Exercice {nump}`exercice`

Nous aimerions programmer l'algorithme de Syracuse:

```{code-block} text
Choisir un nombre entier.
Si le nombre est pair, le diviser par 2.
S'il est impair, le multiplier par 3 et lui ajouter 1.
Afficher le nombre.
Répéter ces opérations jusqu'à obtenir 1.
```

Remarque: Cet algorithme se termine toujours par le suite 4, 2, 1.

Voici la liste des instructions, remettez-les dans l'ordre et indentez
correctement le code.


```{exec} python
:editor: 482350f9-9a38-450e-b71c-3ca6a4cd93a5
nombre = nombre / 2
while nombre != 1:
print(nombre)
else:
print("L'algorithme de Syracuse est terminé et il se termine bien par 4, 2 et 1!")
if nombre % 2 == 0:
nombre = int(input("Choisissez un nombre entier: "))
nombre = 3 * nombre + 1
```

````{solution}
```{exec} python
nombre = int(input("Choisissez un nombre entier: "))
while nombre != 1:
  if nombre % 2 == 0:
    nombre = nombre / 2
  else:
    nombre = 3 * nombre + 1
  print(nombre)
print("L'algorithme de Syracuse est terminé et il se termine bien par 4, 2 et 1!")
```
````

### Exercice {nump}`exercice`

Transformez le code suivant afin d'utiliser une boucle `while` à la place de la
boucle `for`.

```{exec} python
:editor: 980739d4-bf30-4e06-bb59-2b90639364a6
for i in range(20):
  print(i ** 2)
```

````{solution}
```{exec} python
n = 0
while n < 20:
  print(n ** 2)
  n += 1
```
````

### Exercice {nump}`exercice`

Transformez le code suivant afin d'utiliser une boucle `for` à la place de la
boucle `while`.

```{exec} python
:editor: 82aad8ac-8844-4a6a-adc0-413dc679fa00
n = 4
while n <= 10:
  print(2 * n)
  n += 1
```

````{solution}
```{exec} python
for i in range(4, 11):
  print(2 * i)
```
````

## Écriture de programmes


### Exercice {nump}`exercice`

Écrivez un programme qui correspond à l'algorithme suivant:

Une boutique a initialement 200 produits en stock. Chaque jour, 40 produits sont
vendus.
- Affichez le nombre de produits restants chaque jour.
- Affichez "Stock épuisé!" lorsque tous les produits ont été vendus.


```{exec} python
:editor: 2e37947f-c6f8-456e-915e-f8c30b3678c2
# Écrivez le code ici...
```

````{solution}
```{exec} python
:linenos:
# Initialisation du nombre de produits en stock
produits_en_stock = 200

# Tant qu'il y a des produits en stock
while produits_en_stock > 0:
    # Réduire le stock de 40 produits chaque jour
    produits_en_stock -= 40

    # Afficher le nombre de produits restants
    print(produits_en_stock)

# Afficher que le stock est épuisé une fois que la boucle est terminée
print("Stock épuisé!")
```
````

### Exercice {nump}`exercice`

Un jeune souhaite s'acheter un nouvel ordinateur qui coûte 1000 CHF. Il peut
mettre de côté chaque semaine 15 CHF de son argent de poche.

Écrivez un programme qui correspond à l'algorithme suivant:

- Initialisez une variable montant_epargne à 0 CHF.
- Initialisez une variable versement_hebdomadaire à 15 CHF.
- Tant que le montant_epargne est inférieur à 1000 CHF, ajoutez le versement_hebdomadaire au montant_epargne.
- Affichez le nombre de semaines nécessaires pour atteindre l'objectif d'épargne.

```{exec} python
:editor: 15410054-aac5-472f-bf50-4a180f514719
# Écrivez le code ici...
```

````{solution}
```{exec} python
:linenos:
# Initialisation des variables
montant_epargne = 0
versement_hebdomadaire = 15
nb_semaines = 0

# Tant que le montant_epargne est inférieur à 1000 CHF
while montant_epargne < 1000:
    # ajout du versement_hebdomadaire au montant_epargne
    montant_epargne += versement_hebdomadaire
    # compte le nombre de semaines
    nb_semaines += 1

# Affichage du nombre de semaines nécessaires
print(nb_semaines)
```
````
