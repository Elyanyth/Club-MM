# 02 — Lire et écrire des fichiers

**Ce que tu vas apprendre :** faire **retenir** des choses à ton programme, même après qu'il s'est arrêté, en les écrivant dans un fichier.

Jusqu'ici, tout disparaissait à la fin du programme. Ton meilleur score au nombre mystère ? Oublié. Tes loisirs dans ta carte d'identité ? À retaper à chaque fois. Les variables vivent dans la **mémoire** de l'ordinateur, qui se vide quand le programme s'arrête. Un **fichier**, lui, reste sur le disque.

---

## Écrire dans un fichier

Crée un programme `ecrire.py` dans ton dossier **Club-Programmation**, **enregistre-le**, puis lance-le :

```python
with open("message.txt", "w", encoding="utf-8") as fichier:
    fichier.write("Bonjour!\n")
    fichier.write("Ceci est écrit par Python.\n")

print("C'est écrit.")
```

Rien ne s'affiche sauf « C'est écrit. »… mais ouvre ton dossier **Club-Programmation** dans l'Explorateur de fichiers de Windows : un nouveau fichier `message.txt` est apparu! Ouvre-le (double-clic) pour voir son contenu.

- `open("message.txt", "w", …)` ouvre le fichier `message.txt`. Le `"w"` (*write*) veut dire « pour écrire ». Si le fichier n'existe pas, il est créé.
- `with … as fichier:` donne le nom `fichier` au fichier ouvert. Le bloc décalé travaille avec lui, puis Python le **referme** tout seul à la fin du bloc.
- `fichier.write(…)` écrit du texte dans le fichier.

> [!important] Le `\n` : changer de ligne
> `write`, contrairement à `print`, ne change **pas** de ligne tout seul. Il faut l'écrire toi-même avec `\n`, qui veut dire « nouvelle ligne ». Sans les `\n`, tout serait collé : `Bonjour!Ceci est écrit par Python.` Essaie `print("Ligne 1\nLigne 2")` dans la console pour le voir.

> [!tip] Où est mon fichier ?
> Thonny crée le fichier **dans le même dossier que ton programme**. C'est pour ça qu'il faut enregistrer ton programme avant de le lancer. Et le `encoding="utf-8"` ? C'est ce qui permet aux accents (é, à, ç) de s'écrire correctement. Mets-le toujours.

## `"w"` ou `"a"` : remplacer ou ajouter

| Mode | Veut dire | Si le fichier existe déjà |
|---|---|---|
| `"w"` | *write*, écrire | son contenu est **effacé**, puis on écrit |
| `"a"` | *append*, ajouter | on écrit **à la fin**, après ce qui est déjà là |
| `"r"` | *read*, lire | on le lit (et s'il n'existe pas, c'est une erreur) |

Lance `ecrire.py` trois fois, puis ouvre `message.txt` : il n'y a qu'un seul « Bonjour! ». Remplace `"w"` par `"a"`, relance trois fois et regarde de nouveau.

> [!important] `"w"` efface sans prévenir
> Ouvrir un fichier en mode `"w"` efface tout ce qu'il contenait, **sans demander**, et sans passer par la corbeille. Vérifie toujours le nom du fichier avant de lancer ton programme.

## Écrire des nombres

`write` accepte seulement du texte :

```python
score = 85
with open("score.txt", "w", encoding="utf-8") as fichier:
    fichier.write(score)         # TypeError!
```

Il faut d'abord le convertir : `fichier.write(str(score))`. Ou, plus pratique, une f-string : `fichier.write(f"{score}\n")`.

## Lire un fichier

```python
with open("message.txt", "r", encoding="utf-8") as fichier:
    contenu = fichier.read()

print(contenu)
```

`fichier.read()` donne **tout** le contenu du fichier, en un seul texte. Pour le traiter **ligne par ligne**, on fait une boucle `for` directement sur le fichier, exactement comme sur une liste :

```python
with open("message.txt", "r", encoding="utf-8") as fichier:
    for ligne in fichier:
        print(ligne.strip())
```

Chaque ligne lue se termine par son `\n`. Sans `strip()` (vu au [guide 10](../Bloc1/10-mini-projet.md#étape-1--une-seule-question)), `print` ajouterait son propre changement de ligne, et tu aurais une ligne vide entre chaque ligne.

> [!important] Ce qu'on lit est toujours du texte
> Comme `input`, la lecture d'un fichier donne **toujours** du texte. Si ton fichier contient `85`, tu obtiens `"85"`. Pour calculer avec, convertis-le avec `int()`, comme au [guide 03](../Bloc1/03-variables-types.md#le-piège-de-input--tout-est-du-texte).

## Quand le fichier n'existe pas encore

La première fois que ton programme cherche à lire `score.txt`, le fichier n'existe pas, et Python plante avec `FileNotFoundError`. On peut **attraper** cette erreur avec `try` / `except` :

```python
try:
    with open("score.txt", "r", encoding="utf-8") as fichier:
        meilleur = int(fichier.read())
except FileNotFoundError:
    meilleur = 0

print(f"Meilleur score : {meilleur}")
```

Python **essaie** le bloc `try`. Si le fichier n'existe pas, au lieu de planter, il exécute le bloc `except` : ici, on part d'un meilleur score de `0`. (Tu as peut-être déjà vu `try` / `except` dans la section [Pour aller plus loin](../Bloc1/10-mini-projet.md#pour-aller-plus-loin--les-erreurs-de-saisie) du guide 10.)

## Les fichiers CSV : des tableaux dans un fichier

Un fichier **CSV** (*comma-separated values*, « valeurs séparées par des virgules ») range un tableau dans un simple fichier texte. Chaque ligne est une rangée, et les virgules séparent les colonnes. La première ligne donne souvent le nom des colonnes.

Crée un fichier `notes.csv` dans Thonny (**File → New**, puis enregistre-le sous `notes.csv`) avec ce contenu :

```
nom,matiere,note
Léa,maths,85
Noah,maths,72
Léa,français,90
Noah,français,78
```

Le module `csv` sait lire ce genre de fichier. Avec `csv.DictReader`, chaque ligne devient un **dictionnaire** dont les clés sont les noms des colonnes :

```python
import csv

with open("notes.csv", "r", encoding="utf-8") as fichier:
    for rangee in csv.DictReader(fichier):
        print(f"{rangee['nom']} a eu {rangee['note']} en {rangee['matiere']}.")
```

```
Léa a eu 85 en maths.
Noah a eu 72 en maths.
...
```

Lance-le dans le debugger et regarde `rangee` dans le panneau **Variables** à chaque tour de boucle : c'est un dictionnaire, comme au [guide 08](../Bloc1/08-dictionnaires.md). Et comme toujours, `rangee['note']` est du **texte**.

### Écrire un fichier CSV

```python
import csv

with open("scores.csv", "w", encoding="utf-8", newline="") as fichier:
    ecrivain = csv.writer(fichier)
    ecrivain.writerow(["joueur", "score"])
    ecrivain.writerow(["Léa", 85])
    ecrivain.writerow(["Noah", 72])
```

`writerow` reçoit une **liste** : une case par colonne. Il ajoute lui-même les virgules et le changement de ligne, et il accepte les nombres.

> [!important] `newline=""` pour écrire un CSV
> Pour **écrire** un CSV, ajoute `newline=""` dans le `open`. Sans lui, Windows ajoute une ligne vide entre chaque rangée. Pour le lire, ce n'est pas nécessaire.

> [!tip] Et Excel ?
> Tu peux ouvrir un fichier CSV dans Excel ou Google Sheets. Mais un Excel en français attend souvent des points-virgules `;` plutôt que des virgules, et peut tout afficher dans une seule colonne. Pour ce guide, crée et modifie tes CSV dans Thonny.

---

### Exercice 1 — Le journal de bord

Écris un programme `journal.py` qui demande « Qu'as-tu fait aujourd'hui? » et **ajoute** la réponse à la fin du fichier `journal.txt`, précédée de la date du jour (le module `datetime` du [guide 01](01-modules.md#le-module-datetime--les-dates)) :

```
2026-11-27 : J'ai appris les fichiers.
2026-11-28 : J'ai fini mon quiz.
```

Lance-le plusieurs fois, puis ouvre `journal.txt` : les anciennes entrées doivent toujours être là.

<details>
<summary>💡 Indice (clique pour afficher)</summary>

Si tu ne vois qu'une seule entrée, relis le tableau de [`"w"` ou `"a"`](#w-ou-a--remplacer-ou-ajouter). Si tes entrées sont collées sur une seule ligne, relis l'encadré sur le `\n`.

</details>

Ajoute ensuite un deuxième programme, `lire_journal.py`, qui affiche tout le journal avec le nombre d'entrées à la fin.

### Exercice 2 — Le meilleur score

Reprends ton nombre mystère de l'[exercice 2 du guide 01](01-modules.md#exercice-2--le-nombre-mystère-enfin-au-hasard). Garde le **meilleur score** (le plus petit nombre d'essais) dans un fichier `meilleur.txt` :

1. au début, le programme lit le meilleur score et l'affiche (s'il n'y a pas encore de fichier, il n'y a pas encore de record) ;
2. à la fin d'une partie, si le joueur a battu le record, le programme le félicite et écrit le nouveau record dans le fichier.

Ferme Thonny, rouvre-le et rejoue : le record est toujours là.

<details>
<summary>💡 Indice (clique pour afficher)</summary>

Au tout début, il n'y a pas de record. Quelle valeur de départ choisir pour que **n'importe quel** premier score le batte ? Dans l'exemple de [Quand le fichier n'existe pas encore](#quand-le-fichier-nexiste-pas-encore), un score plus **grand** est meilleur ; ici, c'est un nombre d'essais plus **petit**.

</details>

### Exercice 3 — Le bulletin

Avec le fichier `notes.csv` de ce guide, affiche la moyenne de chaque élève :

```
Léa : 87.5
Noah : 75.0
```

Ajoute ensuite quelques rangées à `notes.csv` (un nouvel élève, une nouvelle matière) : ton programme doit marcher sans autre modification.

<details>
<summary>💡 Indice (clique pour afficher)</summary>

Le défi bonus « carnet de notes » du [guide 08](../Bloc1/08-dictionnaires.md#défi-bonus) rangeait une **liste** de notes dans un dictionnaire. Ici, quelle devrait être la clé ? Remplis ce dictionnaire en lisant le fichier, puis calcule les moyennes dans une deuxième boucle.

</details>

### Exercice 4 — Le quiz dans un fichier

Dans ton quiz du [guide 10](../Bloc1/10-mini-projet.md), les questions sont écrites dans le code. Déplace-les dans un fichier `questions.csv` avec les colonnes `question` et `reponse`, et fais lire ce fichier par ton quiz.

Maintenant, ton voisin peut créer **son propre** quiz sans toucher à ton code : il suffit de lui donner un autre fichier `questions.csv`.

> [!tip] Une virgule dans une question
> Si une question contient une virgule (`Paris, Rome ou Londres?`), le CSV va croire qu'il y a une colonne de plus. Entoure le texte de guillemets dans le fichier : `"Paris, Rome ou Londres?",Paris`.

## Défi bonus

1. **Les mots d'un livre :** sur le site du [Projet Gutenberg](https://www.gutenberg.org/ebooks/search/?query=l%3Afr), télécharge un livre en français au format **Plain Text UTF-8** (par exemple *Vingt mille lieues sous les mers*, de Jules Verne) et déplace-le dans ton dossier **Club-Programmation**. Compte le nombre total de mots, puis affiche le mot le plus fréquent et combien de fois il apparaît.

   <details>
   <summary>💡 Indice (clique pour afficher)</summary>

   Tu as déjà fait presque tout ce travail au défi « le mot le plus fréquent » du [guide 08](../Bloc1/08-dictionnaires.md#défi-bonus). La seule différence : les mots viennent d'un fichier au lieu d'un `input`. Pense aussi à `"Le"` et `"le"` : sont-ils le même mot pour ton programme ?

   </details>

2. **Ta carte qui se souvient :** au premier lancement, ta carte d'identité pose ses questions et enregistre les réponses dans `carte.csv`. Aux lancements suivants, elle lit le fichier et affiche ta carte sans rien demander, puis propose de la modifier.
3. **Le tableau des champions :** au lieu d'un seul record, garde dans `scores.csv` le nom et le score de chaque partie de ton nombre mystère. À la fin d'une partie, affiche les 5 meilleurs. Pour trier des rangées selon une colonne, `sorted` accepte une fonction qui dit quoi comparer : `sorted(rangees, key=donne_score)`, où `donne_score(rangee)` donne `int(rangee["score"])`.

## Pour aller plus loin : le format JSON

Le CSV est parfait pour un tableau. Mais pour sauvegarder un dictionnaire qui contient des listes (comme ta carte d'identité du guide 08), le format **JSON** est plus pratique : il garde la structure telle quelle.

```python
import json

carte = {"nom": "Léa", "age": 15, "loisirs": ["soccer", "dessin"]}

with open("carte.json", "w", encoding="utf-8") as fichier:
    json.dump(carte, fichier, ensure_ascii=False, indent=2)

with open("carte.json", "r", encoding="utf-8") as fichier:
    copie = json.load(fichier)

print(copie["loisirs"])   # ['soccer', 'dessin'] : une vraie liste!
```

Ouvre `carte.json` : ça ressemble beaucoup à du Python. JSON est le format qu'utilisent la plupart des sites et des applications pour échanger des données.

---

Suite : [03 — Automatiser : les fichiers et les dossiers](03-automatisation.md)
