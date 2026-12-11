% Copyright 2024 Caroline Blank <caro@c-space.org>
% SPDX-License-Identifier: CC-BY-NC-SA-4.0

```{defaults} exec
:editor-config: store: 'cloud'
```

# Listes - Élément appartenant à une liste

Il est possible de savoir si un élément appartient à une liste en utilisant
l'expression suivante `element in liste` qui revoie `True` si `element` est dans
`liste` et `False` sinon.

## Exemple {num2}`exemple`

```{exec} python
:editor:
notes = [5, 5.5, 4, 5.5, 6]

note = 5

if note in notes:
	print(note, "est dans la liste")
else:
	print(note, "n'est pas dans la liste")
```

## Exercice {num2}`exercice`

Le programme ci-dessous demande à l'utilisateur quel moyen de locomotion il
utilise pour se rendre au travail et affiche un message en conséquence.

- "C'est très écologique!" lorsque l'utilisateur entre la valeur "à pied",
"trottinette", "skateboard" ou "vélo"
- "C'est un bon geste!" lorsque l'utilisateur entre la valeur "bus", "train" ou
"tram"
- "C'est acceptable!" s'il entre la valeur "voiture", "moto", "scooter",
"sidecar" ou "vespa".
- "Sans commentaire." s'il entre la valeur "avion"
- "Sans avis." s'il entre une autre valeur

Utilisez pour cela la notation `if ... in ...` quand cela est nécessaire.

```{exec} python
:editor: 21b10226-a456-4ab1-b04d-df9cef3aaf81
locomotion = input("Quel moyen de locomotion utilises-tu pour te rendre au travail: ")

# Complétez le programme à partir de là
print("C'est très écologique!")
print("C'est un bon geste!")
print("C'est acceptable!")
print("Sans commentaire.")
print("Sans avis.")
```

````{solution}
```{exec} python
:linenos:
locomotion = input("Quel moyen de locomotion utilises-tu pour aller au travail: ")

if locomotion in ["à pied", "trottinette", "skateboard", "vélo"]:
	print("C'est très écologique!")
elif locomotion in ["bus", "train", "tram"]:
	print("C'est un bon geste!")
elif locomotion in ["voiture", "sidecar", "vespa", "moto", "scooter"]:
	print("C'est acceptable!")
elif locomotion == "avion":
	print("Sans commentaire.")
else:
	print("Sans avis.")
```
````

## Exercice {num2}`exercice`

Depuis la station de métro où l'utilisateur se trouve, il peut se rendre aux
arrêts qui se trouvent dans la liste `ligne_sud` et `ligne_nord`. Lorsque
celui-ci entre sa destination, affichez s'il doit prendre la ligne sud, la
ligne nord, ou s'il ne peut pas se rendre à sa destination.

```{exec} python
:editor: e77565d0-b927-412b-b3e5-e6e7e8a00c72
destination = input("Où veux-tu aller: ")

ligne_nord = ["Châtelet", "Opéra", "République", "Bastille"]
ligne_sud = ["Gare du Nord", "Gare de Lyon", "Saint-Michel Notre-Dame", "Auber", "Porte d'Italie"]

# Complétez le programme à partir de là
print("Prends la ligne nord.")
print("Prends la ligne sud.")
print("Tu ne peux pas te rendre à cet arrêt.")
```

````{solution}
```{exec} python
:linenos:
destination = input("Où veux-tu aller: ")

ligne_nord = ["Châtelet", "Opéra", "République", "Bastille"]
ligne_sud = ["Gare du Nord", "Gare de Lyon", "Saint-Michel Notre-Dame",
			 "Auber", "Porte d'Italie"]

if destination in ligne_nord:
	print("Prends la ligne nord.")
elif destination in ligne_sud:
	print("Prends la ligne sud.")
else:
	print("Tu ne peux pas te rendre à cet arrêt.")
```
````

## Exercice {num2}`exercice`

Complétez le programme ci-dessous afin que l'utilisateur puisse créer petit à
petit sa `playlist` en ajoutant des titres de chansons.

Cette liste ne doit jamais contenir de doublons! Si l'utilisateur essaie
d'ajouter un titre qui est déjà présent, le programme affichera "Erreur, ce
titre est déjà dans la playlist" et continuera ensuite normalement. Le programme
s'arrête quand l'utilisateur entre le mot "stop". À ce moment, la playlist est
simplement affichée.



```{exec} python
:editor: 61ad2b94-75ec-449a-9bb9-a9f5691fe626
# Complétez le programme
playlist = []
chanson = input("Entre le titre d'une chanson: ")

print("Erreur, ce titre est déjà dans la playlist.")

print(playlist)
```

````{solution}
```{exec} python
:linenos:
playlist = []
chanson = input("Entre le titre d'une chanson: ")

while chanson != "stop":
	if chanson in playlist:
		print("Erreur, ce titre est déjà dans la playlist.")
	else:
		playlist.append(chanson)
	chanson = input("Entre le titre d'une chanson: ")

print(playlist)
```
````

## Exercice {num2}`exercice`

Un algorithme sur Spotify a généré une liste des meilleures chansons d'Ed
Sheeran.

Complétez le programme ci-dessous qui demande à l'utilisateur, à deux reprises,
quel titre d'Ed Sheeran il souhaite supprimer.

Si le titre est dans la playlist, il sera supprimé suivit du message
[La chanson] "a été supprimée"; sinon, le programme affichera:
[La chanson] "n'est pas dans la playlist!".

Testez votre programme avec les chansons "Perfect" et "Thinking Out Loud".

```{exec} python
:editor: 54649e3e-a3d8-45eb-8a6c-e1177a838797
# Complétez le programme
playlist =[
    "Shape of You",
    "Perfect",
    "The A Team",
    "Photograph",
    "Castle on the Hill",
    "Shivers",
    "Bad Habits",
    "I See Fire",
    "Lego House",
    "Don't",
    "Sing",
    "Happier",
    "Afterglow",
]

# Demandez deux fois à l'utilisateur une chanson à supprimer



print(playlist)
```

````{solution}
```{exec} python
:linenos:
playlist =[
    "Shape of You",
    "Perfect",
    "The A Team",
    "Photograph",
    "Castle on the Hill",
    "Shivers",
    "Bad Habits",
    "I See Fire",
    "Lego House",
    "Don't",
    "Sing",
    "Happier",
    "Afterglow",
]

# Demandez deux fois à l'utilisateur une chanson à supprimer
for _ in range(2):
	chanson = input("Quelle chanson d'Ed Sheeran veux-tu supprimer?")
	if chanson in playlist:
		playlist.remove(chanson)
		print(chanson, "a été supprimée")
	else:
		print(chanson, "n'est pas dans la playlist!")

print(playlist)
```
````
