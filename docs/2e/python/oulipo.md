% Copyright 2026 Caroline Blank <caro@c-space.org>
% SPDX-License-Identifier: CC-BY-NC-SA-4.0

```{defaults} exec
:editor-config: store: 'cloud'
```

# Oulipo - Outil d'analyse de texte

Sept textes ont été stockés dans les variables `texte1`, `texte2`, `texte3`,
`texte4`, `texte5`, `texte6` et `texte7`.

Les fonctions `suppression_accents(texte)`, `suppression_pontuation(texte)`,
`suppression_caracteres_speciaux(texte)`, `suppression_chiffres(texte)` et
`analyse(texte, lettre)` ont été définies ci-dessous.

Pour chacun des textes:

{.lower-alpha-paren}
1.  Supprimez les accents, la ponctuation, les caractères spéciaux et les
    chiffres en appelant les 4 fonctions correctement.
2.  Affichez le texte "nettoyé" pour vous assurez que toutes les suppressions
    ont été faites correctement.
3.  Effectuez l'analyse de fréquence des lettres "e", "a", "t", "r", "u", "l",
    "p", "f", "x" et "w" et complétez les valeurs dans le tableau.

```{exec} python
:include: textes.py
:name: textes
:class: hidden
```

```{exec} python
:after: textes
:editor: 20ef7108-e211-41ba-961a-e88a9bf4b92c
def suppression_accents(texte):
  texte = texte.replace("é", "e")
  texte = texte.replace("è", "e")
  texte = texte.replace("ê", "e")
  texte = texte.replace("ë", "e")
  texte = texte.replace("à", "a")
  texte = texte.replace("â", "a")
  texte = texte.replace("î", "i")
  texte = texte.replace("ï", "i")
  texte = texte.replace("ô", "o")
  texte = texte.replace("ù", "u")
  texte = texte.replace("û", "u")
  texte = texte.replace("ü", "u")
  texte = texte.replace("ç", "c")
  return texte

def suppression_pontuation(texte):
  texte = texte.replace(" ", "")
  texte = texte.replace("'", "")
  texte = texte.replace(",", "")
  texte = texte.replace(".", "")
  texte = texte.replace(":", "")
  texte = texte.replace(";", "")
  texte = texte.replace("!", "")
  texte = texte.replace("?", "")
  texte = texte.replace('"', "")
  texte = texte.replace("’", "")
  texte = texte.replace("'", "")
  texte = texte.replace("«", "")
  texte = texte.replace("»", "")
  texte = texte.replace("“", "")
  texte = texte.replace("”", "")
  texte = texte.replace("-", "")
  texte = texte.replace("*", "")
  texte = texte.replace("…", "")
  return texte

def suppression_caracteres_speciaux(texte):
  texte = texte.replace("_", "")
  texte = texte.replace("\n", "")
  texte = texte.replace("(", "")
  texte = texte.replace(")", "")
  texte = texte.replace("[", "")
  texte = texte.replace("]", "")
  return texte

def suppression_chiffres(texte):
  texte = texte.replace("0", "")
  texte = texte.replace("1", "")
  texte = texte.replace("2", "")
  texte = texte.replace("3", "")
  texte = texte.replace("4", "")
  texte = texte.replace("5", "")
  texte = texte.replace("6", "")
  texte = texte.replace("7", "")
  texte = texte.replace("8", "")
  texte = texte.replace("9", "")
  return texte

def analyse(texte, lettre):
  total = len(texte)
  n = texte.count(lettre)
  f = n/total
  return round(f * 100, 2)

# "Nettoyez" le texte

# Affichez le texte "nettoyé"

# Effectuez l'analyse de fréquence
```

````{solution}
```{exec} python
:after: textes
:editor:
def suppression_accents(texte):
  texte = texte.replace("é", "e")
  texte = texte.replace("è", "e")
  texte = texte.replace("ê", "e")
  texte = texte.replace("ë", "e")
  texte = texte.replace("à", "a")
  texte = texte.replace("â", "a")
  texte = texte.replace("î", "i")
  texte = texte.replace("ï", "i")
  texte = texte.replace("ô", "o")
  texte = texte.replace("ù", "u")
  texte = texte.replace("û", "u")
  texte = texte.replace("ü", "u")
  texte = texte.replace("ç", "c")
  return texte

def suppression_pontuation(texte):
  texte = texte.replace(" ", "")
  texte = texte.replace("'", "")
  texte = texte.replace(",", "")
  texte = texte.replace(".", "")
  texte = texte.replace(":", "")
  texte = texte.replace(";", "")
  texte = texte.replace("!", "")
  texte = texte.replace("?", "")
  texte = texte.replace('"', "")
  texte = texte.replace("’", "")
  texte = texte.replace("'", "")
  texte = texte.replace("«", "")
  texte = texte.replace("»", "")
  texte = texte.replace("“", "")
  texte = texte.replace("”", "")
  texte = texte.replace("-", "")
  texte = texte.replace("*", "")
  texte = texte.replace("…", "")
  return texte

def suppression_caracteres_speciaux(texte):
  texte = texte.replace("_", "")
  texte = texte.replace("\n", "")
  texte = texte.replace("(", "")
  texte = texte.replace(")", "")
  texte = texte.replace("[", "")
  texte = texte.replace("]", "")
  return texte

def suppression_chiffres(texte):
  texte = texte.replace("0", "")
  texte = texte.replace("1", "")
  texte = texte.replace("2", "")
  texte = texte.replace("3", "")
  texte = texte.replace("4", "")
  texte = texte.replace("5", "")
  texte = texte.replace("6", "")
  texte = texte.replace("7", "")
  texte = texte.replace("8", "")
  texte = texte.replace("9", "")
  return texte

def analyse(texte, lettre):
  total = len(texte)
  n = texte.count(lettre)
  f = n/total
  return round(f * 100, 2)

# "Nettoyez" le texte
txt = texte1
txt = txt.lower()
txt = suppression_accents(txt)
txt = suppression_pontuation(txt)
txt = suppression_caracteres_speciaux(txt)
txt = suppression_chiffres(txt)

# Affichez le texte "nettoyé"
print(txt)

# Effectuez l'analyse de fréquence
print(analyse(txt, "e"))
print(analyse(txt, "a"))
print(analyse(txt, "t"))
print(analyse(txt, "r"))
print(analyse(txt, "u"))
print(analyse(txt, "l"))
print(analyse(txt, "p"))
print(analyse(txt, "f"))
print(analyse(txt, "x"))
print(analyse(txt, "w"))
```
````





