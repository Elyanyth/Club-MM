# 01 — Les modules

**Ce que tu vas apprendre :** utiliser du code que d'autres ont déjà écrit pour toi : tirer au hasard, faire des calculs mathématiques, connaître la date du jour.

Au bloc 1, tu as écrit tes propres fonctions. Mais beaucoup de problèmes ont déjà été réglés par d'autres programmeurs : choisir un nombre au hasard, calculer une racine carrée, savoir quel jour on est… Python vient avec des centaines de **modules** : des fichiers remplis de fonctions prêtes à l'emploi. L'ensemble de ces modules s'appelle la **bibliothèque standard**.

---

## Importer un module avec `import`

```python
import random

de = random.randint(1, 6)
print(f"Tu as obtenu {de}!")
```

Lance ce programme plusieurs fois : le résultat change à chaque fois.

- `import random` charge le module `random` (« hasard » en anglais). Mets tes `import` **tout en haut** du fichier.
- Pour utiliser une fonction du module, on écrit le nom du module, un point, puis le nom de la fonction : `random.randint(1, 6)`.
- `randint(1, 6)` donne un entier au hasard entre 1 et 6, **les deux compris**. Attention : c'est différent de `range(1, 6)`, qui s'arrête avant 6.

## Le module `random` : le hasard

| Écriture | Ce qu'elle donne |
|---|---|
| `random.randint(1, 10)` | un entier entre 1 et 10 (compris) |
| `random.choice(jeux)` | un élément de la liste `jeux`, au hasard |
| `random.shuffle(jeux)` | mélange la liste `jeux` (elle est modifiée, rien n'est donné) |
| `random.random()` | un `float` entre 0 et 1 (1 non compris) |

```python
import random

couleurs = ["rouge", "vert", "bleu", "jaune"]
print(random.choice(couleurs))

random.shuffle(couleurs)
print(couleurs)
```

> [!important] `shuffle` ne donne rien
> `couleurs = random.shuffle(couleurs)` est un bug classique : `shuffle` mélange la liste **sur place** et donne `None`, comme une fonction sans `return` (tu te souviens du [guide 09](../Bloc1/09-fonctions.md#return--faire-donner-une-réponse-à-la-fonction) ?). Ta liste est alors remplacée par `None`. Écris seulement `random.shuffle(couleurs)`.

## Le module `math` : les calculs

```python
import math

print(math.sqrt(16))    # 4.0 : la racine carrée
print(math.pi)          # 3.141592653589793
print(math.floor(3.7))  # 3 : arrondi vers le bas
print(math.ceil(3.2))   # 4 : arrondi vers le haut
```

`math.pi` n'a pas de parenthèses : ce n'est pas une fonction, c'est une **variable** rangée dans le module.

> [!tip] Arrondir un résultat
> Pour arrondir à un certain nombre de décimales, pas besoin de module : `round(3.14159, 2)` donne `3.14`, et `round(3.7)` donne `4`.

## Importer seulement ce dont tu as besoin : `from … import`

Écrire `math.` partout, c'est long. Avec `from`, tu importes une fonction précise et tu l'utilises directement par son nom :

```python
from math import sqrt, pi

print(sqrt(25))   # 5.0
print(pi)
```

Les deux façons marchent. `import math` a un avantage : en lisant `math.sqrt`, on sait tout de suite d'où vient la fonction.

## Le module `datetime` : les dates

```python
from datetime import date

aujourd_hui = date.today()
print(aujourd_hui)            # par exemple 2026-11-27
print(aujourd_hui.year)       # 2026
print(aujourd_hui.month)      # 11

noel = date(2026, 12, 25)     # année, mois, jour
attente = noel - aujourd_hui
print(f"Noël dans {attente.days} jours!")
```

- `date.today()` donne la date du jour ; `date(2026, 12, 25)` crée la date de ton choix.
- `.year`, `.month` et `.day` donnent chaque morceau de la date, sous forme de nombre.
- Quand on soustrait deux dates, on obtient une **durée**. `.days` donne cette durée en jours.

Lance ce programme dans le debugger (`Ctrl+F5`) et regarde le panneau **Variables** : `aujourd_hui` n'est ni un `int` ni un `str`, c'est un nouveau type, `date`.

> [!tip] L'heure aussi
> `from datetime import datetime`, puis `datetime.now()`, donne la date **et** l'heure. Pour l'afficher à ta façon : `datetime.now().strftime("%H:%M")` donne par exemple `"14:05"`.

## Trouver ce qu'il y a dans un module

Personne ne connaît tous les modules par cœur. Les programmeurs cherchent dans la documentation **tout le temps**, c'est normal.

- Dans la console de Thonny, `help(random.randint)` affiche l'explication d'une fonction (en anglais).
- La [documentation officielle](https://docs.python.org/fr/3/library/index.html) décrit tous les modules de la bibliothèque standard, en français. Par exemple, la page de [`random`](https://docs.python.org/fr/3/library/random.html).

> [!important] Ne nomme jamais ton fichier comme un module
> Si tu enregistres ton programme sous le nom `random.py`, `import random` charge **ton** fichier au lieu du vrai module, et tu obtiens une erreur étrange comme `AttributeError: module 'random' has no attribute 'randint'`. Choisis des noms comme `de.py` ou `jeu_hasard.py`, jamais `random.py`, `math.py` ou `datetime.py`.

## Ton propre module

Un module, c'est simplement un fichier `.py`. Tu peux donc créer le tien! Dans ton dossier **Club-Programmation**, crée `outils.py` :

```python
def double(n):
    return n * 2

def saluer(nom):
    print(f"Bonjour {nom}!")
```

Puis, **dans le même dossier**, crée `essai.py` :

```python
import outils

outils.saluer("Léa")
print(outils.double(21))
```

Lance `essai.py` : il utilise les fonctions écrites dans `outils.py`. C'est comme ça qu'on range un gros programme en plusieurs fichiers.

---

### Exercice 1 — Le dé au ralenti

Lance le premier exemple (le dé) dans le debugger. Sur la ligne `de = random.randint(1, 6)`, avance avec `F6` et regarde la valeur de `de` dans le panneau **Variables**. Recommence trois fois : la valeur change-t-elle ? Avant chaque lancer, essaie de **deviner** : tu n'y arriveras pas, et c'est bien le but du hasard.

### Exercice 2 — Le nombre mystère, enfin au hasard

Reprends le défi « nombre mystère » du [guide 06](../Bloc1/06-boucles.md#défi-bonus) (ou écris-le maintenant) : au lieu de `secret = 42`, le programme choisit le nombre secret au hasard entre 1 et 100.

<details>
<summary>💡 Indice (clique pour afficher)</summary>

Une seule ligne change dans ton ancien programme, plus une ligne à ajouter tout en haut. Laquelle des fonctions du tableau de [Le module `random`](#le-module-random--le-hasard) donne un entier ?

</details>

Pendant que tu testes, c'est difficile de savoir si ton programme marche quand tu ne connais pas le secret. Astuce de programmeur : affiche-le temporairement avec un `print`, puis enlève ce `print` quand tout fonctionne.

### Exercice 3 — Le quiz mélangé

Reprends ton quiz du [guide 10](../Bloc1/10-mini-projet.md) : à chaque partie, les questions sont posées dans un ordre différent.

### Exercice 4 — Ton âge en jours

Demande l'année, le mois et le jour de naissance de l'utilisateur, puis affiche combien de jours la personne a vécu.

```
Année de naissance : 2011
Mois : 4
Jour : 15
Tu as vécu 5705 jours!
```

(Ce résultat est calculé le 27 novembre 2026 : le tien sera différent.)

<details>
<summary>💡 Indice (clique pour afficher)</summary>

Relis l'exemple de Noël dans [Le module `datetime`](#le-module-datetime--les-dates) : il calcule le nombre de jours entre deux dates. Quelles sont tes deux dates ici ? Et rappelle-toi que `input` donne du texte, alors que `date(…)` veut des nombres ([guide 03](../Bloc1/03-variables-types.md#le-piège-de-input--tout-est-du-texte)).

</details>

### Exercice 5 — Ton module à toi

Crée un module `geometrie.py` avec deux fonctions : `aire_cercle(rayon)` et `perimetre_cercle(rayon)`. Chacune utilise `math.pi` et **donne** le résultat avec `return`. Dans un autre fichier, importe `geometrie` et affiche l'aire et le périmètre d'un cercle de rayon 5, arrondis à 2 décimales.

## Défi bonus

1. **Le générateur de mots de passe :** demande une longueur, puis crée un mot de passe de cette longueur avec des lettres et des chiffres choisis au hasard. Le module `string` contient des textes tout prêts : `string.ascii_letters` donne toutes les lettres (`"abc…XYZ"`) et `string.digits` donne `"0123456789"`. Bonus du bonus : vérifie ton mot de passe avec ta fonction `est_solide` du [guide 09](../Bloc1/09-fonctions.md#défi-bonus).

   <details>
   <summary>💡 Indice (clique pour afficher)</summary>

   `random.choice` marche avec une liste, mais aussi avec un texte : il choisit alors un caractère. Et comment construisais-tu un texte qui grandit, morceau par morceau, au bloc 1 ?

   </details>

2. **1000 lancers de dé :** lance un dé 1000 fois et compte combien de fois chaque face sort, dans un dictionnaire. Les six faces sortent-elles à peu près autant ? Essaie avec 100 000 lancers.

   <details>
   <summary>💡 Indice (clique pour afficher)</summary>

   C'est le même problème que le compteur de lettres de l'[exercice 3 du guide 08](../Bloc1/08-dictionnaires.md#exercice-3--le-compteur-de-lettres), sauf que les lettres sont remplacées par des lancers.

   </details>

3. **Le jour de la semaine :** sur quel jour de la semaine es-tu né ? Cherche dans la [documentation de `datetime`](https://docs.python.org/fr/3/library/datetime.html#date-objects) une méthode des objets `date` qui donne le jour de la semaine. C'est exactement ce que font les programmeurs quand ils ne connaissent pas une fonction!

## Pour aller plus loin : la récursivité

Au [guide 09](../Bloc1/09-fonctions.md#défi-bonus), tu as vu une fonction qui s'appelle elle-même. Essaie d'écrire `factorielle(n)`, qui donne `1 × 2 × 3 × … × n`, de cette façon : la factorielle de `n`, c'est `n` fois la factorielle de `n - 1`, et la factorielle de `1`, c'est `1`. Vérifie ton résultat avec `math.factorial(5)`, qui donne `120`. Puis regarde ta fonction s'appeler avec `F7` dans le debugger.

---

Suite : [02 — Lire et écrire des fichiers](02-fichiers.md)
