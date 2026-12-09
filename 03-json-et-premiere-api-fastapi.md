[← Chapitre précédent](02-http-et-rest.md) · [Sommaire](Readme.md) · [Chapitre suivant →](04-routes-parametres-et-documentation.md)

# 03 - JSON et première API avec FastAPI

## Objectifs

Au chapitre précédent, l'échange HTTP était une grammaire à lire. Ici, vous écrivez le fichier qui répond : vous le lancez, vous l'interrogez, et vous lisez la documentation qu'il produit de lui-même. Vous verrez aussi le format dans lequel une API parle, JSON, et ce qu'il accepte ou refuse de représenter.

À l'issue de ce chapitre, vous serez capable de :

- traduire un document JSON en structures Python, et nommer ce qui change au passage ;
- expliquer ce que FastAPI emprunte à Starlette et à Pydantic ;
- déclarer une route de lecture, avec et sans paramètre ;
- lire la documentation qu'une application expose sans que personne ne l'ait écrite ;
- lancer un serveur de développement, vérifier sa réponse et l'arrêter.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Types JSON et correspondance avec Python](#03-i-types-json-et-correspondance-avec-python)
- [II. Créer une application FastAPI](#03-ii-créer-une-application-fastapi)
- [III. Déclarer une route et un paramètre](#03-iii-déclarer-une-route-et-un-paramètre)
- [IV. Lire la documentation automatique](#03-iv-lire-la-documentation-automatique)
- [V. Lancer le serveur de développement](#03-v-lancer-le-serveur-de-développement)
- [Exercices](#03-exercices)

<a id="03-i-types-json-et-correspondance-avec-python"></a>

## I. Types JSON et correspondance avec Python

Une API web échange des documents : c'est la leçon du chapitre précédent. Le format de ces documents décide de tout ce que deux programmes peuvent se dire sans se connaître. Quelles valeurs existent, comment elles s'imbriquent, et surtout ce qui n'a aucune représentation. Une interface de programmation applicative (API) qui rend du JSON parle une langue que Python, JavaScript, Go et un navigateur lisent avec le même code.

### A. Pourquoi un format, et pourquoi celui-là

Ce qui circule sur le réseau est du texte. Pour que l'autre côté en retrouve une structure, il faut une convention d'écriture : un format d'échange.

JSON (*JavaScript Object Notation*) est le format dominant des API web. Il descend de la syntaxe des objets du langage JavaScript, d'où son nom, mais il n'appartient plus à ce langage : c'est un format texte normalisé, décrit par la RFC 8259 (*Request for Comments*), un document de normalisation de l'internet. Trois raisons expliquent cette position.

- Il est compact, donc rapide à transmettre.
- Une personne le lit sans outil.
- La bibliothèque standard de Python le traite entièrement, sans dépendance à installer.

XML (*Extensible Markup Language*) l'a précédé et subsiste dans les systèmes d'entreprise et les API SOAP (*Simple Object Access Protocol*). Il est plus verbeux, et sa validation passe par un schéma séparé (XSD, *XML Schema Definition*). Vous le rencontrerez en maintenance, pas dans ce parcours : tous les exemples qui suivent échangent du JSON.

### B. Six types de valeur

Un document JSON n'est fait que de six types de valeur. Tout le reste est une composition de ceux-là.

| Type JSON | Exemple | Type Python après `json.loads()` |
| --- | --- | --- |
| objet | `{"id": 42}` | `dict`, dont les clés sont toujours des `str` |
| tableau | `[12, 17]` | `list` |
| chaîne | `"Café"` | `str` |
| nombre | `12`, `12.5` | `int` si l'écriture est entière, `float` sinon |
| booléen | `true`, `false` | `bool` |
| null | `null` | `None` |

Le trajet dans un sens suffit à voir la correspondance.

```python
import json

document = '{"id": 42, "titre": "Café", "disponible": false}'
charge = json.loads(document)

print(charge)                                # {'id': 42, 'titre': 'Café', 'disponible': False}
print(type(charge["id"]).__name__)           # int
print(type(charge["titre"]).__name__)        # str
print(type(charge["disponible"]).__name__)   # bool
```

### C. Ce que JSON refuse d'écrire

JSON est une syntaxe stricte, plus stricte que ce que Python tolère dans son propre code. Trois écritures fautives, fréquentes quand on recopie une valeur depuis un fichier de configuration ou un extrait de code Python.

```python
import json

# Chacun de ces trois appels échoue, sur une JSONDecodeError.
json.loads('{"id": 42,}')          # la virgule finale est refusée
json.loads('{"id": 42} // fin')    # le commentaire est refusé
json.loads("{'id': 42}")           # les guillemets simples sont refusés
```

Deux conséquences de fond, qui reviennent plus loin dans le parcours.

- **Aucun type date, aucun type binaire.** Une date se transporte comme une chaîne, au format ISO 8601 (`"2026-12-09"`), et c'est à votre code de la convertir dans les deux sens.
- **Un nombre JSON n'a ni type entier ni type flottant** : la RFC 8259 (§ 6) n'en définit que la syntaxe, un signe optionnel, des chiffres, un point et un exposant optionnels, et laisse chaque implémentation choisir la représentation en mémoire. Python choisit `int` ou `float` à la lecture, selon l'écriture du nombre (voir le tableau ci-dessus) ; la plupart des autres langages, JavaScript compris, lisent tout nombre en double précision (IEEE 754), d'où `0.1 + 0.2` qui vaut `0.30000000000000004` et non `0.3`. Pour de l'argent, on transporte des entiers en centimes plutôt que des décimales.

### D. Ce que Python refuse de sérialiser

L'autre sens du trajet réserve d'autres surprises. `json.dumps` ne se plaint pas toujours : il convertit parfois en silence.

```python
import json

print(json.dumps({"tags": ("roman", "italien")}))          # {"tags": ["roman", "italien"]}
print(json.dumps({1: "x"}))                               # {"1": "x"}
print(json.dumps({"titre": "Café"}))                      # {"titre": "Caf\u00e9"}
print(json.dumps({"titre": "Café"}, ensure_ascii=False))  # {"titre": "Café"}
```

- Un `tuple` devient un tableau : la distinction entre liste et tuple ne survit pas au format.
- Une clé qui n'est pas une chaîne est convertie en chaîne, sans avertissement. Le dictionnaire relu ne contient plus la clé `1`, mais la clé `"1"`.
- Les accents sont échappés par défaut (`ensure_ascii=True`). Le document reste juste, il devient seulement illisible pour une personne.
- Certains types n'ont aucune représentation et lèvent une `TypeError` : un `set`, un objet `datetime`. À vous de les convertir avant l'appel.

Retenez la formule : ce qui sort de Python et y revient n'est pas le même objet. C'est exactement la distinction entre ressource et représentation du chapitre 01, vue depuis le code.

<a id="03-ii-créer-une-application-fastapi"></a>

## II. Créer une application FastAPI

### A. Deux bibliothèques, un cadre

FastAPI, publié en 2018, n'implémente ni le protocole HTTP ni la validation des données. Il assemble deux bibliothèques existantes et vous épargne le câblage.

- **Starlette** traite les requêtes HTTP : routage, réponses, asynchrone.
- **Pydantic** valide et sérialise les données à partir des annotations de type de Python.

L'intérêt tient en une phrase : vous déclarez des types, le cadre en tire la conversion, la validation et la documentation. Le reste du parcours consiste à vérifier que cette promesse tient vraiment.

### B. Le fichier minimal

```python
from fastapi import FastAPI

app = FastAPI()
```

Trois lignes, et une application existe : elle ne répond encore à rien, mais elle est chargeable. Deux détails décident de la suite.

- `app` est l'objet que le serveur ira chercher. FastAPI n'impose pas ce nom, mais c'est celui que vous passerez à la commande de lancement, sous la forme `module:objet`.
- L'import ne déclenche aucun effet de bord : rien ne se connecte, rien ne s'écrit sur le disque. C'est ce qui permettra au serveur de recharger l'application à chaque modification, en section V.

Le nom du fichier compte aussi. Les outils de FastAPI cherchent par défaut un objet nommé `app` dans un fichier `main.py` ; c'est la convention que suivent tous les exemples ci-dessous.

<a id="03-iii-déclarer-une-route-et-un-paramètre"></a>

## III. Déclarer une route et un paramètre

### A. Le décorateur qui enregistre une route

```python
@app.get("/")
def racine() -> dict[str, str]:
    return {"service": "catalogue", "version": "0.1"}
```

Trois choses à lire sur ces trois lignes.

- `@app.get("/")` enregistre la fonction sur l'application, pour la méthode `GET` et le chemin `/`. Le décorateur rend la fonction inchangée : il l'a seulement inscrite dans la table de routage. La méthode est portée par le nom du décorateur, le chemin par son argument.
- Le nom de la fonction ne sert pas au routage. Il apparaît dans la documentation, rien de plus.
- La valeur de retour est le corps de la réponse. FastAPI la sérialise en JSON, et le code de statut vaut 200 tant que rien d'autre n'est déclaré.

Une remarque sur `def` et `async def`. Une fonction `def` ordinaire est exécutée par FastAPI dans un fil séparé ; une fonction `async def` est exécutée dans la boucle d'événements. Tant que le code d'une route ne fait que construire une réponse, `def` suffit, et c'est la forme employée ici. L'asynchrone devient nécessaire dès qu'une route attend une entrée-sortie, ce qui sera traité plus loin dans le parcours.

### B. Une route de collection

```python
LIVRES = [
    {"id": 42, "titre": "Les Villes invisibles", "auteur": "Italo Calvino", "disponible": False},
    {"id": 43, "titre": "La Horde du Contrevent", "auteur": "Alain Damasio", "disponible": True},
]


@app.get("/livres")
def lister_livres() -> list[dict[str, object]]:
    return LIVRES
```

La réponse est un tableau JSON de deux objets. `object` dans l'annotation désigne une valeur de type quelconque : les champs d'un livre ne sont pas tous des chaînes, et `dict[str, str]` serait faux.

Une précision que la spécification impose : un objet JSON n'a pas d'ordre garanti entre ses clés. L'écriture les conserve, un client ne doit pas en dépendre.

### C. Un paramètre dans le chemin

```python
@app.get("/livres/{id_livre}")
def lire_livre(id_livre: int) -> dict[str, int]:
    return {"id_livre": id_livre}
```

- Les accolades désignent une portion variable du chemin.
- Le nom du paramètre de la fonction reprend celui des accolades : c'est le seul lien entre l'adresse et le code, et les deux doivent s'écrire exactement pareil.
- L'annotation `int` fait deux travaux. Elle convertit `"42"` en `42`, et elle refuse le reste : pour `/livres/sept`, FastAPI renvoie une réponse d'erreur de validation, de code 422, sans appeler la fonction.

Cette route ne cherche encore rien dans `LIVRES` : elle rend ce qu'elle a reçu. C'est volontaire, et suffisant pour prouver que le paramètre arrive et qu'il est converti. La recherche dans la liste et la réponse 404 arrivent au chapitre 06 ; les paramètres de chemin sont repris en détail au début du chapitre suivant.

### D. Ce que ces routes ne font pas encore

Autant le dire maintenant, pour ne pas prendre l'application de ce chapitre pour une API finie. Aucun modèle de réponse n'est déclaré, donc le schéma décrit une intention plutôt qu'une forme vérifiée. Aucune règle métier n'est contrôlée, aucun code autre que 200 n'est produit, aucune donnée n'est conservée entre deux démarrages. Les chapitres 05 et 06 apportent les modèles, la validation et le CRUD (*Create, Read, Update, Delete*), c'est-à-dire la création, la lecture, la modification et la suppression.

<a id="03-iv-lire-la-documentation-automatique"></a>

## IV. Lire la documentation automatique

### A. Un schéma avant les pages

FastAPI produit un document qui décrit l'API au format OpenAPI, servi à l'adresse `/openapi.json`. Ce document est fabriqué à partir de vos déclarations, pas écrit à la main : chaque route y figure avec sa méthode, son chemin, ses paramètres et leur type, et la forme annoncée de ses réponses.

Sa structure est stable : le champ `openapi` donne la version de la spécification utilisée (3.1.0 dans les exemples de la documentation officielle), puis viennent un bloc `info`, qui porte le titre et la version de l'application, et un bloc `paths`, qui contient les routes.

### B. Deux interfaces pour le lire

Deux pages lisent ce même document.

- `/docs` : Swagger UI. La liste des routes, et pour chacune un bouton `Try it out` qui envoie réellement la requête depuis le navigateur.
- `/redoc` : ReDoc. La même information, en lecture seule, plus dense et plus confortable pour parcourir un contrat entier.

Ces trois adresses existent sans que vous ayez écrit une ligne de documentation : elles sont une conséquence directe des décorateurs de la section III. C'est le sens de l'expression documentation automatique.

### C. Ce que la documentation prouve, et ce qu'elle ne prouve pas

Le schéma est engendré par les déclarations. Il décrit donc ce que vous avez annoncé, et il le décrit fidèlement tant que vos annotations sont justes.

Il ne lit pas le corps de vos fonctions. Une route peut annoncer un paramètre entier et rendre un texte : sans modèle de réponse, rien ne l'arrête, et la documentation continuera d'afficher l'annonce. La page est un contrat, pas un constat d'exécution.

La réserve du chapitre 01 s'applique ici mot pour mot : ce qui n'est pas vérifié est supposé, et une supposition ne se transmet pas à un utilisateur.

<a id="03-v-lancer-le-serveur-de-développement"></a>

## V. Lancer le serveur de développement

### A. Installer dans un environnement isolé

```bash
python -m venv .venv
source .venv/bin/activate        # sous Windows : .venv\Scripts\activate
python -m pip install "fastapi[standard]"
```

L'environnement virtuel isole les dépendances du projet de celles du système, ce qui évite qu'une version installée pour un autre projet casse celui-ci. Les guillemets autour de `"fastapi[standard]"` ne sont pas décoratifs : sans eux, certains terminaux interprètent les crochets.

L'extra `standard` apporte, entre autres, le serveur Uvicorn et la commande `fastapi` ; la documentation officielle précise que `fastapi[standard]` installe `uvicorn[standard]` au passage. La variante en deux temps, `python -m pip install fastapi` puis `python -m pip install "uvicorn[standard]"`, produit le même résultat et se rencontre dans les projets existants.

Au moment de la rédaction de ce chapitre, en décembre 2026, cette commande installe FastAPI 0.166.0. Les métadonnées du paquet annoncent la prise en charge de Python 3.11 à 3.15, ce qui couvre le Python 3.12 du parcours.

### B. Démarrer le serveur

Deux commandes, un seul serveur derrière.

```bash
fastapi dev main.py
```

La commande lit `main.py`, y trouve l'application, et démarre Uvicorn en mode développement : rechargement automatique à chaque modification du code, écoute sur `127.0.0.1:8000`, et affichage de l'adresse de la documentation au démarrage.

```bash
uvicorn main:app --reload
```

Même serveur, sans la commande FastAPI. `main` désigne le module, c'est-à-dire le fichier `main.py` ; `app` désigne l'objet qu'il contient ; l'ensemble équivaut à `from main import app`. L'option `--reload` recharge l'application à chaque modification : la documentation de FastAPI rappelle qu'elle consomme beaucoup plus de ressources et qu'elle est moins stable, et qu'elle ne doit servir qu'au développement.

Sans option, Uvicorn écoute sur `127.0.0.1:8000`. `--host` et `--port` changent ces deux valeurs, par exemple `uvicorn main:app --reload --port 8001` quand le port 8000 est déjà pris.

Pour un service destiné à durer, la commande est `fastapi run` : elle écoute sur `0.0.0.0` et désactive le rechargement. Le déploiement est traité plus loin dans le parcours, ce n'est pas le sujet ici.

### C. Vérifier que cela tourne

Ouvrez `http://127.0.0.1:8000/docs`. Les routes déclarées y figurent avec leur méthode ; pour chacune, `Try it out` puis `Execute` envoie la requête et affiche le corps de la réponse ainsi que le code de statut.

Sans navigateur, un client HTTP suffit.

```bash
curl http://127.0.0.1:8000/livres
```

Le corps de la réponse est le tableau JSON des deux livres, exactement ce que rend la fonction : un client n'obtient rien de plus que ce que le serveur a sérialisé. Pour arrêter le serveur, `Ctrl+C` dans le terminal qui le fait tourner.

Deux incidents fréquents, et leur cause.

- **Le serveur ne recharge pas après une modification** : l'outil surveille le dossier depuis lequel il a été lancé. Un lancement depuis un autre dossier que celui du fichier explique la plupart des cas.
- **Le port est déjà utilisé** : un autre serveur tourne, souvent un lancement précédent oublié. Fermez-le, ou choisissez un autre port.

### D. Ce que ce serveur n'est pas

C'est un serveur de développement : une seule instance, un rechargement permanent, une écoute limitée à votre machine. Il sert à voir votre API répondre, rien de plus. Les pages de documentation qu'il expose sont d'ailleurs publiques pour quiconque atteint le port : un contrat lisible est un contrat lisible par tous, et c'est une raison de plus de le tenir à jour.

<a id="03-exercices"></a>

## Exercices

### Exercice 6 - Traduire un document JSON en structures Python (durée ~15 min)

Un service de boissons renvoie ce document.

```json
{
  "id": 7,
  "nom": "Café glacé",
  "prix": 3.5,
  "tags": ["boisson", "été"],
  "disponible": true,
  "remise": null
}
```

1. Écrivez la valeur Python que produit `json.loads` sur ce document, en annotant le type de chaque valeur.
2. Dans le document ci-dessous, deux types d'erreur de syntaxe se sont glissés. Nommez-les et donnez la version correcte.

```json
{
  "id": 7,   // identifiant interne
  "nom": "Café glacé",
  "tags": ["boisson", "été",],
}
```

3. Que produit `json.dumps` sur un dictionnaire dont une valeur est un tuple ? Et sur un dictionnaire dont une valeur est un objet `datetime` ?

<details>
<summary>Corrigé - Exercice 6</summary>

1. La structure d'ensemble est un dictionnaire. Chaque valeur garde son type d'origine.

| Clé | Valeur Python | Type |
| --- | --- | --- |
| `id` | `7` | `int` |
| `nom` | `"Café glacé"` | `str` |
| `prix` | `3.5` | `float` |
| `tags` | `["boisson", "été"]` | `list` de `str` |
| `disponible` | `True` | `bool` |
| `remise` | `None` | `NoneType` |

Deux remarques. `null` ne devient pas une chaîne vide ni un zéro : il devient `None`, et le champ reste présent. `prix` est un `float` parce que son écriture porte une partie décimale ; écrit `3`, il serait un `int`, et la différence se voit ensuite dans les calculs.

2. Les deux erreurs :

- le commentaire `// identifiant interne` : JSON n'admet aucun commentaire, ni `//` ni `#` ;
- la virgule avant `]` et la virgule avant `}` : JSON refuse la virgule finale, alors que Python l'accepte dans une liste ou un dictionnaire écrits à la main.

Version correcte :

```json
{
  "id": 7,
  "nom": "Café glacé",
  "tags": ["boisson", "été"]
}
```

3. Un tuple devient un tableau : `{"tags": ["boisson", "été"]}`. La distinction liste et tuple n'existe pas en JSON, elle ne survit donc pas au trajet.

Un objet `datetime` n'a aucune représentation JSON : `json.dumps` lève une `TypeError`. Il faut le convertir soi-même avant l'appel, par exemple avec `une_date.isoformat()`, ce qui donne une chaîne au format ISO 8601. C'est la convention de la section I, et l'analyse dans l'autre sens devra refaire la conversion.

</details>

### Exercice 7 - Mettre en service deux routes de lecture (durée ~30 min)

Un service de réservation de salles veut sa première API. Le contrat tient en deux routes.

- `GET /salles` rend le tableau JSON des salles.
- `GET /salles/{id_salle}` rend `{"id_salle": <nombre>}`.

Les données disponibles :

```python
SALLES = [
    {"id": 1, "nom": "Atlantique", "capacite": 12},
    {"id": 2, "nom": "Boréale", "capacite": 6},
]
```

1. Écrivez `main.py`, avec les annotations de type sur les paramètres et sur les valeurs de retour.
2. Installez FastAPI dans un environnement isolé, lancez le serveur, puis ouvrez la page de documentation interactive. Les deux routes y figurent-elles ?
3. Ouvrez `/openapi.json`. Quels chemins le document déclare-t-il, et que déclare-t-il pour le paramètre de `GET /salles/{id_salle}` ?
4. Obtenez la réponse de `/salles` avec un client HTTP en ligne de commande. Que renvoie le serveur pour `/salles/2`, et pour `/salles/deux` ?
5. Le serveur refuse de démarrer sur une erreur d'import. Citez deux causes possibles, autres qu'une faute de syntaxe dans le code Python.

Auto-évaluation, à cocher avant de lire le corrigé.

- [ ] je crée un environnement virtuel et j'y installe FastAPI
- [ ] je lance le serveur de développement, je l'interroge et je l'arrête
- [ ] je déclare une route avec un paramètre de chemin typé
- [ ] j'explique ce que contient `/openapi.json` et d'où il vient

<details>
<summary>Corrigé - Exercice 7</summary>

1. Le fichier, nommé `main.py`.

```python
from fastapi import FastAPI

app = FastAPI()

SALLES = [
    {"id": 1, "nom": "Atlantique", "capacite": 12},
    {"id": 2, "nom": "Boréale", "capacite": 6},
]


@app.get("/salles")
def lister_salles() -> list[dict[str, object]]:
    return SALLES


@app.get("/salles/{id_salle}")
def lire_salle(id_salle: int) -> dict[str, int]:
    return {"id_salle": id_salle}
```

`object` est nécessaire dans `list[dict[str, object]]` : les valeurs d'une salle ne sont pas toutes des chaînes, un nom et une capacité n'ont pas le même type. Le second retour est `dict[str, int]` parce qu'il ne contient qu'une clé et un entier.

2. Les trois commandes, dans l'ordre.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install "fastapi[standard]"
fastapi dev main.py
```

Puis `http://127.0.0.1:8000/docs`. Les deux routes y figurent, toutes deux en `GET`, avec le paramètre `id_salle` visible sur la seconde. Un serveur qui ne les affiche pas n'a pas chargé le fichier attendu : le nom du fichier et le nom de l'objet sont les deux premières choses à vérifier.

3. Le bloc `paths` du document déclare deux chemins, `/salles` et `/salles/{id_salle}`, chacun avec la méthode `get`. Pour le paramètre, le document déclare un paramètre de chemin nommé `id_salle`, de type entier et obligatoire : un paramètre de chemin ne peut pas être omis, l'adresse ne serait plus la même.

4. La commande et les deux réponses attendues.

```bash
curl http://127.0.0.1:8000/salles
```

Le corps est le tableau JSON des deux salles. `/salles/2` rend `{"id_salle": 2}` avec le code 200 : la route rend le paramètre reçu, elle ne cherche pas encore dans `SALLES`. `/salles/deux` rend une réponse de validation de code 422 : la conversion en entier échoue, la fonction n'est pas appelée, et le corps de l'erreur désigne le paramètre fautif.

Le second cas mérite qu'on s'y arrête : le refus se produit avant votre code. C'est la première différence concrète entre valider soi-même et déclarer un type.

5. Trois causes fréquentes, toutes vérifiables en une commande.

- Le fichier n'a pas le nom attendu : la commande dit `main:app`, donc le module doit être `main`, c'est-à-dire `main.py` dans le dossier courant.
- L'objet n'a pas le nom attendu : `app = FastAPI()`, pas `application = FastAPI()`.
- Le serveur a été lancé depuis un autre dossier, ou sans l'environnement virtuel activé : le module n'est pas trouvé, ou `fastapi` n'est pas importable.

</details>

---

[← Chapitre précédent](02-http-et-rest.md) · [Sommaire](Readme.md) · [Chapitre suivant →](04-routes-parametres-et-documentation.md)
