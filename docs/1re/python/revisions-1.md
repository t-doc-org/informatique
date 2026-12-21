% Copyright 2025 Caroline Blank <caro@c-space.org>
% SPDX-License-Identifier: CC-BY-NC-SA-4.0

```{defaults} exec
:editor-config: store: 'cloud'
```

# Révisions 1

## Compréhension de programmes

### Exercice {nump}`exercice`

Sans l'exécuter, qu'affiche ce programme si:

{.lower-alpha-paren}
1. `nombre_km = 55`?
2. `nombre_km = 45`?
3. `nombre_km = 50`?

Ensuite, exécutez le programme pour vérifier votre réponse.

```{exec} python
:editor:
nombre_km = ...
if nombre_km <= 50:
  prix_location = 100 + nombre_km * 0.5
else:
   prix_location = 100 + nombre_km * 0.4
print(nombre_km, prix_location)
```

```{solution}
{.lower-alpha-paren}
1. 55 122 (passage dans le else)
2. 45 122.5 (passage dans le if)
3. 50 125 (passage dans le if)
```

### Exercice {nump}`exercice`

Sans exécuter le programme, répondez aux questions.

{.lower-alpha-paren}
1. Quelle est la valeur stockée dans la variable `n` à la fin du programme?
2. Qu'est-ce que le programme affiche?

Ensuite, exécutez le programme pour vérifier vos réponses.

```{exec} python
:editor:
n = 4
for _ in range(3):
  n = n + 5
print(n+1)
```

```{solution}
{.lower-alpha-paren}
1. n = 19
2. 20
```

### Exercice {nump}`exercice`

Sans l'exécuter, qu'est-ce que le programme suivant affiche.

Ensuite, exécutez le programme pour vérifier votre réponse.

```{exec} python
:editor:
n = 6
n *= 3
for _ in range(4):
  n = n + 2
  n = n / 2
n = n - 5
print(n)
```

```{solution}
-2.0
```

### Exercice {nump}`exercice`

Sans exécuter le programme,

{.lower-alpha-paren}
1. Indiquez l'ordre dans lequel les instructions seront exécutées (numéros de lignes).
2. Notez ce qui sera affiché sur la console.

Ensuite, exécutez le programme pour vérifier votre réponse.

```{exec} python
:editor:
nom = "Bob"
age = 16
print("Bonjour", nom, "vous avez", age + 1, "ans!")
```

```{solution}
{.lower-alpha-paren}
1. 1 - 2 - 3
2. Bonjour Bob vous avez 17 ans!
```

### Exercice {nump}`exercice`

Sans exécuter le programme,

{.lower-alpha-paren}
1. Indiquez l'ordre dans lequel les instructions seront exécutées.
(numéros de lignes).
2. Notez ce qui sera affiché sur la console.

Ensuite, exécutez le programme pour vérifier votre réponse.

{.lower-alpha-paren}
3. Même question si on remplace la ligne 1 par `nombre = -8`
4. Même question si on remplace la ligne 1 par `nombre = 0`

```{exec} python
:editor:
nombre = 25
if nombre < 0:
  print("Ce nombre est nul.")
elif nombre == 0:
  print("Ce nombre est positif.")
else:
  print("Ce nombre est négatif.")
```

```{solution}
{.lower-alpha-paren}
1. 1 - 2 - 4 -  6 - 7
2. Ce nombre est négatif.
3. 1 - 2 - 3 / Ce nombre est nul.
4. 1 - 2 - 4 - 5 / Ce nombre est positif.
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
n = 0
s = 3
for _ in range(2):
  n += 2
  s + 1
print("n =", n, "et s =", s)
```

```{solution}
{.lower-alpha-paren}
1. 1 - 2 - 3 - 4 - 5 - 3 - 4 - 5 - 6
2. n = 4 et s = 3

```

## Écriture de programmes

### Exercice {nump}`exercice`

Écrivez un programme qui correspond à l'algorithme suivant:

- Demandez à l'utilisateur la longueur de la base d’un triangle.
- La hauteur de ce triangle vaut 4.55.
- Calculez et affichez l’aire du triangle

```{exec} python
:editor: 4ecb5ecf-33a6-4d4d-b800-445e049bc6fd
# Écrivez le code ici...
```

````{solution}
```{exec} python
:linenos:
# Définition des données
base = float(input("Longueur de la base du triangle: "))
hauteur = 4.55

# Calcul de l'aire du triangle
aire = (base * hauteur) / 2

# Affichage du résultat
print("L'aire du triangle est :", aire)
```
````

### Exercice {nump}`exercice`

Écrivez un programme qui correspond à l'algorithme suivant:

- Demandez à l'utilisateur son âge.
- Calculez et affichez son âge dans 22 ans.

```{exec} python
:editor: 436b7b77-c7d6-4d7a-84a3-726a80257f26
# Écrivez le code ici...
```

````{solution}
```{exec} python
:linenos:
# Définition des données
age = int(input("Quel est votre âge?"))

# Affichage du résultat
print("Dans 22 ans, vous aurez:", age + 22)
```
````

### Exercice {nump}`exercice`

Écrivez un programme qui correspond à l'algorithme suivant:

Demandez à l'utilisateur sa température corporelle. Si la température est
supérieure ou égale à 38, affichez qu'il a de la fièvre. Sinon, affichez que sa
température est normale.

```{exec} python
:editor: 535ee123-269c-4686-a94f-75c017c08342
# Écrivez le code ici...
```

````{solution}
```{exec} python
:linenos:
# Demander la température à l'utilisateur
temperature = float(input("Entrez votre température corporelle : "))

# Vérifier si l'utilisateur a de la fièvre
if temperature >= 38:
    print("Vous avez de la fièvre.")
else:
    print("Votre température est normale.")
```
````

### Exercice {nump}`exercice`

Écrivez un programme qui correspond à l'algorithme suivant:

Demandez à l'utilisateur d'entrer un nombre. Si ce nombre est égal à 0, affichez
"Le nombre est nul". Sinon, affichez "Le nombre est non nul".

```{exec} python
:editor: 4aac6856-855e-4072-a0d2-14d11d5d174a
# Écrivez le code ici...
```

````{solution}
```{exec} python
:linenos:
# Demander un nombre à l'utilisateur
nombre = float(input("Entrez un nombre : "))

# Vérifier si le nombre est nul ou non
if nombre == 0:
    print("Le nombre est nul.")
else:
    print("Le nombre est non nul.")
```
````

### Exercice {nump}`exercice`

Écrivez un programme qui correspond à l'algorithme suivant:

Demandez la vitesse (en km/h) à l'utilisateur. Si la vitesse est inférieure ou
égale à 50, affichez "Vous êtes en dessous de la limite de vitesse". Si la
vitesse est strictement supérieure à 50 et inférieure ou égale à 80, affichez
"Vous roulez à une vitesse raisonnable". Sinon, affichez "Vous dépassez la
limite de vitesse".

```{exec} python
:editor: 497db88e-edeb-400b-a0b7-3121d2e3ba66
# Écrivez le code ici...
```

````{solution}
```{exec} python
:linenos:
# Demander la vitesse à l'utilisateur
vitesse = float(input("Entrez votre vitesse en km/h : "))

# Vérifier les différentes limites de vitesse
if vitesse <= 50:
    print("Vous êtes en dessous de la limite de vitesse.")
elif vitesse <= 80:
    print("Vous roulez à une vitesse raisonnable.")
else:
    print("Vous dépassez la limite de vitesse.")
```
````

### Exercice {nump}`exercice`

Écrivez un programme qui correspond à l'algorithme suivant:

Demandez la température à l'utilisateur. Si la température est inférieure à 0,
affichez "Il fait très froid". Si la température est comprise entre 0 et 20
(inclus), affichez "Il fait frais". Sinon, affichez "Il fait chaud".

```{exec} python
:editor: 47ec7cb4-2863-4f03-a73d-882792a5d77d
# Écrivez le code ici...
```

````{solution}
```{exec} python
:linenos:
# Demander la température à l'utilisateur
temperature = float(input("Entrez la température en degrés Celsius : "))

# Vérifier les différentes conditions de température
if temperature < 0:
    print("Il fait très froid.")
elif temperature <= 20:
    print("Il fait frais.")
else:
    print("Il fait chaud.")
```
````

### Exercice {nump}`exercice`

Écrivez un programme qui affiche les nombres de 5 à 43 (inclus).


```{exec} python
:editor: 9cd50b1e-fdb2-417d-b3c0-eac24389a7ba
# Écrivez le code ici...
```

````{solution}
Il y a deux solutions possibles:

```{exec} python
:linenos:
# Afficher les nombres de 5 à 43 (inclus)
for i in range(39):
    print(i + 5)
```

```{exec} python
:linenos:
# Afficher les nombres de 5 à 43 (inclus)
for i in range(5, 44):
    print(i)
```
````

### Exercice {nump}`exercice`

Écrivez un programme qui affiche les nombres pairs de 0 à 30 (inclus).


```{exec} python
:editor: b40e8f5c-8dc4-4945-9dcc-86aa6cf6ec89
# Écrivez le code ici...
```

````{solution}
Il y a deux solutions possibles:

```{exec} python
:linenos:
# Il y a 15 nombres pairs
for i in range(15):
    print((i+1) * 2)
```

```{exec} python
:linenos:
# Il y a 15 nombres pairs
for i in range(1, 16):
    print(i * 2)
```
````


