# 03 — Automatiser : les fichiers et les dossiers

**Ce que tu vas apprendre :** faire faire à ton programme le travail long et répétitif que tu ferais à la main dans l'Explorateur de fichiers : lister, ranger et renommer des centaines de fichiers en une seconde.

Renommer 100 photos de vacances une par une, ça prend une heure et c'est ennuyant. Avec une boucle, c'est 5 lignes de code et une seconde. C'est ça, **automatiser** : laisser l'ordinateur faire ce qu'il fait mieux que toi, répéter sans se tromper ni se lasser.

> [!important] Python ne demande pas « Es-tu sûr? »
> Quand Python renomme, déplace ou écrase un fichier, c'est **immédiat**, sans corbeille et sans `Ctrl+Z`. Une erreur dans ta boucle peut abîmer 100 fichiers d'un coup. Dans ce guide, tu travailles **seulement** dans un dossier d'exercice, le « bac à sable », jamais sur tes vrais fichiers.

---

## Préparer le bac à sable

Dans ton dossier **Club-Programmation**, crée et lance ce programme, `preparer.py`. Il crée un dossier `bac-a-sable` avec 100 fausses photos et un dossier de téléchargements en désordre :

```python
from pathlib import Path

bac = Path("bac-a-sable")

photos = bac / "photos"
photos.mkdir(parents=True, exist_ok=True)
for i in range(100):
    (photos / f"IMG_{2047 + i * 3}.jpg").write_text("une photo")

desordre = bac / "telechargements"
desordre.mkdir(exist_ok=True)
noms = ["devoir_maths.pdf", "chanson.mp3", "selfie.jpg", "recette.txt", "affiche.png",
        "horaire.pdf", "musique.mp3", "notes.txt", "fond_ecran.jpg", "rapport.docx"]
for nom in noms:
    (desordre / nom).write_text("contenu")

print("Le bac à sable est prêt!")
```

Ouvre `bac-a-sable` dans l'Explorateur de fichiers pour voir ce qu'il contient. Tu ne comprends pas encore tout ce programme : c'est normal, tu le comprendras à la fin du guide.

> [!tip] Recommencer à zéro
> Tu as tout mélangé ? Supprime le dossier `bac-a-sable` dans l'Explorateur de fichiers, puis relance `preparer.py`. Tu retrouves un bac à sable tout neuf. C'est tout l'intérêt d'avoir un programme qui le prépare.

## Les chemins avec `pathlib`

Un **chemin** (*path*) est l'adresse d'un fichier ou d'un dossier : `bac-a-sable\photos\IMG_2047.jpg`. Le module `pathlib` le représente avec le type `Path` :

```python
from pathlib import Path

photos = Path("bac-a-sable") / "photos"
une_photo = photos / "IMG_2047.jpg"

print(une_photo)            # bac-a-sable\photos\IMG_2047.jpg
print(une_photo.exists())   # True : le fichier existe
print(une_photo.is_file())  # True : c'est un fichier, pas un dossier
```

Le `/` entre deux morceaux ne divise rien : avec un `Path`, il veut dire « à l'intérieur de ». Python met lui-même le bon séparateur (`\` sous Windows).

Un `Path` connaît les morceaux de son nom :

| Écriture | Résultat pour `bac-a-sable\photos\IMG_2047.jpg` |
|---|---|
| `une_photo.name` | `"IMG_2047.jpg"` : le nom complet |
| `une_photo.stem` | `"IMG_2047"` : le nom sans l'extension |
| `une_photo.suffix` | `".jpg"` : l'extension, avec son point |
| `une_photo.parent` | `bac-a-sable\photos` : le dossier qui le contient |

> [!tip] Les extensions sous Windows
> Par défaut, l'Explorateur de fichiers cache les extensions (`.jpg`, `.pdf`). Pour les voir : menu **Affichage → Afficher → Extensions de noms de fichiers**.

## Lister le contenu d'un dossier

```python
from pathlib import Path

desordre = Path("bac-a-sable") / "telechargements"
for fichier in sorted(desordre.iterdir()):
    print(fichier.name)
```

- `iterdir()` donne, un à un, tout ce que contient le dossier (fichiers **et** sous-dossiers).
- `sorted` les met en ordre alphabétique. Sans lui, l'ordre n'est pas garanti.

Pour ne garder que certains fichiers, `glob` accepte un **motif**, où `*` veut dire « n'importe quoi » :

```python
photos = Path("bac-a-sable") / "photos"
for photo in sorted(photos.glob("*.jpg")):
    print(photo.name)
```

`glob("*.jpg")` donne tous les fichiers qui finissent par `.jpg`. `glob("IMG_*")`, tous ceux qui commencent par `IMG_`.

## Créer un dossier

```python
rangement = Path("bac-a-sable") / "rangement"
rangement.mkdir(exist_ok=True)
```

`exist_ok=True` veut dire « si le dossier existe déjà, ce n'est pas grave ». Sans lui, le deuxième lancement de ton programme planterait avec `FileExistsError`.

## Renommer et déplacer : `rename`

```python
ancien = Path("bac-a-sable") / "telechargements" / "selfie.jpg"
nouveau = ancien.parent / "moi.jpg"
ancien.rename(nouveau)
```

`rename` reçoit le **nouveau chemin complet** du fichier. Si ce chemin est dans un autre dossier, le fichier est **déplacé** :

```python
ancien = Path("bac-a-sable") / "telechargements" / "chanson.mp3"
ancien.rename(Path("bac-a-sable") / "rangement" / ancien.name)
```

> [!important] Le piège du nom seul
> `ancien.rename("moi.jpg")` ne renomme pas le fichier dans son dossier : il le **déplace** dans le dossier de ton programme! Sans dossier dans le chemin, Python le met là où ton programme tourne. Construis toujours le nouveau chemin à partir du dossier : `ancien.parent / "moi.jpg"`.

## La répétition générale : afficher avant de faire

Avant de lancer une boucle qui modifie 100 fichiers, les programmeurs font une **répétition générale** (*dry run* en anglais) : la boucle **affiche** ce qu'elle va faire, sans rien toucher.

```python
from pathlib import Path

REPETITION = True    # mets False quand tout est bon

photos = Path("bac-a-sable") / "photos"
for photo in sorted(photos.glob("*.jpg")):
    nouveau = photo.parent / f"photo_{photo.stem}.jpg"
    if REPETITION:
        print(f"{photo.name} → {nouveau.name}")
    else:
        photo.rename(nouveau)
```

Lance-le une fois avec `REPETITION = True` : lis la liste et vérifie que **chaque** nouveau nom est celui que tu veux. Seulement ensuite, mets `False` et relance. Prends cette habitude pour tous les programmes de ce guide.

> [!tip] Un nom en majuscules
> Écrire `REPETITION` en majuscules, c'est une convention : ça signale une variable de **réglage**, qu'on change à la main en haut du fichier, et que le programme ne modifie jamais.

---

### Exercice 1 — Explore le bac à sable

Écris un programme qui affiche le nom de chaque fichier du dossier `photos`, puis le nombre total de fichiers. Lance-le dans le debugger (`Ctrl+F5`), avance avec `F6` et regarde la variable de ta boucle dans le panneau **Variables** : quel est son type ?

### Exercice 2 — Le rapport

Pour le dossier `telechargements`, affiche combien il y a de fichiers de chaque extension :

```
.docx : 1
.jpg : 2
.mp3 : 2
.pdf : 2
.png : 1
.txt : 2
```

<details>
<summary>💡 Indice (clique pour afficher)</summary>

Compter combien de fois chaque chose apparaît, tu l'as fait au [guide 08](../Bloc1/08-dictionnaires.md#exercice-3--le-compteur-de-lettres) avec des lettres. Qu'est-ce qui remplace la lettre, ici ? Regarde le tableau de [Les chemins avec `pathlib`](#les-chemins-avec-pathlib).

</details>

### Exercice 3 — Ranger les téléchargements

Range le dossier `telechargements` : chaque fichier va dans un sous-dossier nommé selon son extension (`pdf`, `mp3`, `jpg`…). Les sous-dossiers sont créés par ton programme.

```
telechargements\pdf\devoir_maths.pdf
telechargements\pdf\horaire.pdf
telechargements\mp3\chanson.mp3
...
```

L'extension `".mp3"` a un point en trop pour un nom de dossier. Pour enlever le premier caractère d'un texte, écris `[1:]` après lui : `".mp3"[1:]` donne `"mp3"`.

Commence par la répétition générale!

<details>
<summary>💡 Indice (clique pour afficher)</summary>

Pour un seul fichier, quelles sont les étapes ? Fais-les à la main dans l'Explorateur de fichiers pour `chanson.mp3`, en notant chacune. Ensuite, demande-toi quelle étape peut échouer la **deuxième** fois qu'on range un `.mp3` (relis [Créer un dossier](#créer-un-dossier)).

</details>

Relance ton programme une deuxième fois, sur le dossier déjà rangé. Que se passe-t-il ? Est-ce que ça devrait se passer ?

### Exercice 4 — Les 100 photos de vacances

Renomme les 100 photos du dossier `photos` : `vacances_001.jpg`, `vacances_002.jpg`, …, `vacances_100.jpg`, dans l'ordre de leurs anciens noms.

Pour écrire un nombre sur 3 chiffres avec des zéros devant, ajoute `:03` dans les accolades de la f-string : `f"{7:03}"` donne `"007"`, et `f"{42:03}"` donne `"042"`. Pourquoi des zéros ? Sans eux, l'ordre alphabétique met `vacances_10` avant `vacances_2`.

<details>
<summary>💡 Indice (clique pour afficher)</summary>

Il te faut un compteur qui augmente de 1 à chaque photo, en plus de la photo elle-même. Tu as déjà construit ce genre de compteur au bloc 1, dans plusieurs boucles. Et pour le nom, relis le piège de [Renommer et déplacer](#renommer-et-déplacer--rename).

</details>

Demande ensuite à l'utilisateur le nom à utiliser (`vacances`, `anniversaire`…) au lieu de l'écrire dans le code.

### Exercice 5 — Le bouton « annuler »

Python n'a pas de `Ctrl+Z`… alors construis-en un! Modifie ton programme de l'exercice 4 pour qu'il écrive, en renommant, un fichier `renommage.csv` avec deux colonnes : l'ancien nom et le nouveau nom (le [guide 02](02-fichiers.md#écrire-un-fichier-csv) t'a montré comment). Puis écris `annuler.py`, qui lit ce fichier et redonne à chaque photo son ancien nom.

Teste : renomme, vérifie dans l'Explorateur, annule, vérifie encore.

## Défi bonus

1. **La taille du dossier :** affiche la taille de chaque fichier et la taille totale du bac à sable. `fichier.stat().st_size` donne la taille d'un fichier en **octets**. Pour fouiller aussi dans les sous-dossiers, utilise `rglob` au lieu de `glob` : `bac.rglob("*")` donne tout ce qui se trouve dans `bac`, à n'importe quelle profondeur. Essaie ensuite sur ton dossier **Club-Programmation** au complet (lire ne modifie rien, aucun danger).
2. **Le chercheur :** demande un mot, et affiche le chemin de chaque fichier du bac à sable dont le nom contient ce mot, peu importe les majuscules.
3. **Trier par date :** `fichier.stat().st_mtime` donne le moment où le fichier a été modifié pour la dernière fois, et `datetime.fromtimestamp(fichier.stat().st_mtime)` le transforme en `datetime` (du [guide 01](01-modules.md#le-module-datetime--les-dates)). Range les fichiers dans des dossiers par mois de modification, comme `2026-11`. Utilise `.strftime("%Y-%m")` pour obtenir ce nom.

## Pour aller plus loin : le module `os`

Avant `pathlib`, on utilisait le module `os`, et tu le verras encore dans beaucoup de programmes sur Internet : `os.listdir("dossier")` donne la liste des noms d'un dossier, `os.rename(ancien, nouveau)` renomme, et `os.path.join("dossier", "fichier.txt")` construit un chemin. Ça fait la même chose, en plus long. Essaie de réécrire ton exercice 1 avec `os`.

Pour **copier** un fichier, plutôt que le déplacer, regarde le module `shutil` : `shutil.copy(source, destination)`.

---

Suite : 04 — Penser en algorithme *(à venir)*
