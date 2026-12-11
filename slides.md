---
marp: true
theme: default
style: |
  section {
    background: #121114;
    color: #ccc;
    font-size: 20px;
    padding: 60px;
    font-family: "Segoe UI", "Noto Sans", sans-serif;
  }
  h1, h2, h3 { color: #8393f0; }
  h1 { font-size: 50px; }
  h2 { font-size: 34px; }
  h3 { font-size: 26px; }
  strong { color: inherit; font-weight: 700; }
  table { font-size: 0.85em; }
  section img { max-height: 360px; }
  section pre { font-size: 0.9em; }
  section .glossaire { position: absolute; left: 150px; right: 90px; bottom: 31px; font-size: 0.6em; line-height: 1.3; color: #c8c4d0; text-align: center; white-space: pre-line; }
  section tr, section td { background-color: transparent !important; }
  section th { background-color: #272133 !important; font-weight: bolder; }
  th { color: #8393f0; }
  pre { background: #17151a; color: #ccc; }
  pre code, pre code.hljs, .hljs { color: inherit !important; }
  blockquote { border-left: 4px solid #67b26f; padding-left: 16px; color: inherit; opacity: 0.9; font-style: normal; }
  header { color: inherit; opacity: 0.7; font-size: 0.6em; }
  section.lead { justify-content: center; text-align: center; }
  section.lead footer, section.intercalaire footer { display: none; }
  section.lead h1 { font-size: 60px; }
  section.lead h2 { font-size: 26px; color: inherit; opacity: 0.72; font-weight: normal; }
  section.statement { justify-content: center; }
  section.statement h1 { font-size: 44px; }
  section.intercalaire { justify-content: center; text-align: center; }
  section.intercalaire h1 { font-size: 42px; }
  section.intercalaire h2 { font-size: 24px; color: inherit; opacity: 0.72; font-weight: normal; }
  section.intercalaire ul { font-size: 0.8em; text-align: left; display: inline-block; margin: 1.2em auto 0; }
  section.exercise { border-top: 10px solid #4a90d9; }
  section .demo { margin-top: 10px; padding: 6px 0 6px 12px; border-left: 3px solid #7c5ce6; font-size: 0.78em; line-height: 1.35; }
  section.split { display: grid; grid-template-columns: 1fr 1fr; column-gap: 30px; align-items: center; }
  section.split > h2 { grid-column: 1 / -1; }
  section.split > *:not(h2):not(ul):not(ol) { grid-column: 1; }
  section.split > ul, section.split > ol { grid-column: 2; }
  section.split img { max-height: 430px; width: auto; }
  section .demo code { font-size: 0.95em; }
  section .demo strong { color: inherit; }
  section.correction { border-top: 10px solid #67b26f; }
  .hljs-keyword, .hljs-built_in { color: #8261f1; }
  .hljs-string { color: #298b52; }
  .hljs-number { color: #d24e45; }
  .hljs-comment { color: #717c88; }
  .hljs-title, .hljs-function { color: #9d6d0e; }
  .hljs-type, .hljs-params { color: #118797; }
paginate: true
header: "Python pour les API"
footer: "![height:20px](assets/Logo-diginamic-color-blk.png)"
---

<!-- _class: lead -->
<!-- _header: "" -->
<!-- _paginate: false -->

# Python pour les API

## Du contrat d'interface à l'API qui tourne en local

---

## Ce que couvre ce module

- **Lire un échange HTTP** : méthode, adresse, statut, corps, et ce que chacun engage.
- Écrire des routes FastAPI, de la première route en mémoire au routeur assemblé.
- **Déclarer un contrat avec Pydantic** : ce qui entre est validé, ce qui sort est filtré.
- **Organiser et configurer le projet** : arborescence, routeurs, variables d'environnement.
- **Exécuter l'API localement** : fichier SQLite, puis conteneur Docker, facultatif.

> Le socle persistant (modèles, tables, session) est acquis en amont, dans le bloc SQL et ORM. Il n'est pas réenseigné ici.

---

## Le programme du module

| # | Chapitre | # | Chapitre |
| --- | --- | --- | --- |
| 01 | Ce qu'est une API | 06 | Pydantic : validation et sérialisation |
| 02 | HTTP pour les API | 07 | Construire un CRUD et choisir les codes HTTP |
| 03 | Écrire une API REST | 08 | Erreurs, exceptions et validation métier |
| 04 | JSON et première API avec FastAPI | 09 | Configuration et structure d'un projet d'API |
| 05 | Routes, paramètres et documentation automatique | 10 | Rappel Docker et exécution locale |

---

<!-- _class: intercalaire -->
<!-- header: "01 - Ce qu'est une API" -->
<!-- _header: "" -->

# 01 - Ce qu'est une API

---

## I. Une interface qui publie ce qu'elle cache

Une API est la partie d'un logiciel qu'un autre logiciel a le droit d'utiliser.

| Ce qu'elle dit | Ce qu'elle cache |
| --- | --- |
| les opérations qu'on peut demander | comment elles sont réalisées |
| les paramètres qu'elles acceptent | comment elles sont traitées |
| ce qu'elles rendent, et leurs échecs | ce qui se passe derrière |

---

## II. Trois niveaux sous le même mot

| Niveau | Qui appelle qui | Ce qui circule | Ce qui peut échouer |
| --- | --- | --- | --- |
| fonction | un module appelle une fonction du même programme | des objets Python | une exception |
| bibliothèque | votre code appelle un paquet installé | des objets, des fichiers | une exception, une version incompatible |
| API web | un programme en appelle un autre, ailleurs | du texte : adresse, en-têtes, corps | une panne, une latence, un contrat qui change |

La question de fond ne change pas : que fournit-on, que reçoit-on, que se passe-t-il quand cela se passe mal. Seul le coût de l'échec change.

---

## III. Un appel, deux programmes, quatre mots

![Le client envoie une requête sur une ressource ; le serveur seul sait comment il l'a obtenue](assets/deck/ch01-echange.svg)

- **Client** : celui qui demande. **Serveur** : celui qui détient et décide.
- **Ressource** : ce dont on parle, désignée par un nom stable.
- **Représentation** : la forme envoyée de cette ressource, ici un document JSON.
- **URI** : identifiant uniforme de ressource. **URL** : comment la joindre.

<div class="glossaire"><strong>JSON</strong> : JavaScript Object Notation, format texte à six types de valeur que l'API échange.
<strong>HTTP</strong> : HyperText Transfer Protocol, protocole de requête et de réponse sans état.
<strong>REST</strong> : REpresentational State Transfer, style d'architecture à ressources nommées.</div>

---

## IV. Trois familles d'API web

| Famille | Principe | Où on la rencontre |
| --- | --- | --- |
| REST | des ressources nommées par des adresses, les méthodes HTTP, un échange sans état | services web, API publiques |
| GraphQL | une seule adresse, le client énumère les champs qu'il veut | interfaces qui agrègent plusieurs sources |
| SOAP | des documents XML décrits par un contrat WSDL | systèmes d'entreprise anciens, banques |

REST est retenu ici pour trois raisons : il s'appuie sur HTTP, il se documente automatiquement, il se lit dans un navigateur.
<div class="glossaire"><strong>HTTP</strong> : HyperText Transfer Protocol, protocole de requête et de réponse sans état où une méthode dit l'intention.</div>

---


## V. Ce que le réseau ajoute, ce qu'une API ne garantit pas

![Chaque limite naît à un endroit précis du trajet : personne ne sait qui appelle, le réseau ajoute latence, perte et cache, le serveur peut changer le contrat, la base peut contenir du faux, et la documentation décrit une intention](assets/deck/ch01-limites.svg)

Ce qui n'est pas vérifié est supposé, et une supposition ne se transmet pas à un utilisateur.

---

<!-- _class: intercalaire -->
<!-- header: "02 - HTTP pour les API" -->
<!-- _header: "" -->

# 02 - HTTP pour les API

---


## I. La requête

URL complète : `https://api.mediatheque.example/livres/42`

```http
GET /livres/42 HTTP/1.1
Host: api.mediatheque.example
Accept: application/json
```

- `GET` est la méthode : l'intention, ici lire sans modifier.
- **L'URL dit tout** : `https` et l'hôte donnent `Host`, le chemin est la cible.
- `Host` est obligatoire en HTTP/1.1 : une adresse IP peut héberger plusieurs services.
- `Accept` annonce le format que le client sait lire.

<!-- Faire lire l'URL complète, puis le bloc, et demander où sont passés le schéma et l'hôte. Réponse attendue : le schéma disparaît, l'hôte passe dans `Host`, le chemin reste seul dans la ligne de départ. Faire refaire le trajet inverse, du bloc vers l'URL. Erreur courante : recopier l'URL entière dans la ligne de départ, alors que la cible n'y est que le chemin. -->

---

## II. La réponse

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id": 42, "titre": "Les Villes invisibles", "disponible": false}
```

- `200` est le code de statut, `OK` sa phrase de raison.
- `Content-Type` annonce le format du corps : ici du JSON.
- Le corps porte la représentation de la ressource.
- La phrase de raison est **décorative** : les clients lisent le code.

---

## Rappel : ce qu'est JSON

Un format texte, six types de valeur, et rien d'autre. Les corps qu'on vient de lire en sont.

```json
{"id": 12, "nom": "Amphi B", "capacite": 20, "disponible": true, "tags": ["rdc", "projet"]}
```

- **Des accolades pour un objet**, des crochets pour un tableau : les deux se combinent.
- **Des clés toujours entre guillemets doubles**, jamais en simple.
- **Six types seulement** : chaîne, nombre, booléen, `null`, objet, tableau. Pas de date, pas d'entier distinct du flottant.

---

## III. Cinq classes, et qui doit agir

Le code est le seul élément que tout client interprète, même écrit pour une autre API.

![Les cinq familles et, pour chacune, qui agit et où chercher la cause. En vert ce qui marche, en rouge ce qui échoue, en gris ce qui demande surtout de ne pas s'inquiéter : un 2xx dit que l'appel est passé, un 3xx que l'adresse a bougé ou que le cache répond, un 4xx que l'appel est fautif, un 5xx qu'il faut lire les journaux](assets/deck/ch02-familles-codes.svg)

- `417` se traite sans connaître son nom : la classe suffit.
- La frontière `4xx`/`5xx` dit **qui doit agir**, pas à quel point c'est grave.
- Un `500` pour un identifiant mal formé envoie l'exploitant chercher une panne absente.
- Un chat par code sur [http.cat](https://http.cat) : devinez la classe avant de lire le code.

<!--
Ouvrir http.cat en salle et afficher des codes sans les annoncer, un 301, un
418, un 503 : le groupe devine la classe avant de lire le chiffre, puis on
vérifie ensemble en cliquant sur le code. Le site ne sert qu'à l'oral, aucune
de ses images n'est reprise dans le support : leurs licences ne sont pas
vérifiables. Les codes de succès (200, 201, 202, 204), les codes de refus
(400, 401, 403, 404, 409, 415, 422, 500) et les trois couples à ne pas
confondre (401/403, 400/422, 415/422) se disent ici à l'oral : ils n'ont plus
de diapositive, et le chapitre écrit les garde.
-->

---

## IV. Ce que la réponse ne dit pas

- Un `200` dit que la demande a été traitée ; pas que l'écriture est **durable**.
- Sans réponse, le client ignore si l'opération a eu lieu.
- Rien dans le protocole ne répare une réponse perdue.
- **Le seul juge** : l'état du serveur relu, pas l'absence d'erreur.

---

## V. L'anatomie d'une adresse

![Une adresse se lit de gauche à droite : protocole, hôte, chemin, paramètres, et une ancre qui ne part jamais](assets/deck/ch02-uri.svg)

```python
from urllib.parse import parse_qs, urlsplit

adresse = "https://api.mediatheque.example/livres/42?disponible=false&tri=titre#resume"
parties = urlsplit(adresse)

print(parties.scheme)           # https
print(parties.netloc)           # api.mediatheque.example
print(parties.path)             # /livres/42
print(parties.fragment)         # resume
print(parse_qs(parties.query))  # {'disponible': ['false'], 'tri': ['titre']}
```

- Les paramètres après `?` ne sont pas **hiérarchiques** : leur ordre n'a pas de sens.
- **Le fragment ne quitte pas le navigateur** : ce qui le suit n'est jamais transmis.
- `parse_qs` rend des listes : `{'du': ['2026-12-01']}`, pas une chaîne.

<!--
Faire tourner ce script avant de le commenter : le groupe annonce chaque
sortie, on compare, puis on corrige les pronostics faux. Deux erreurs
reviennent : croire que l'ordre des paramètres porte un sens, et prendre
parties.query pour un dictionnaire déjà découpé alors que c'est la chaîne
brute que parse_qs transforme. Faire constater que le fragment resume ne part
jamais au serveur, en relisant l'adresse côté client. Question à poser au
groupe : pourquoi parse_qs rend-il une liste plutôt qu'une seule valeur ?
-->

---

## VI. Cinq méthodes, deux adjectifs

![Les cinq méthodes avec un appel réel sur la ressource des salles, l'effet obtenu, et à droite leur caractère sûr et idempotent](assets/deck/ch02-methodes-exemples.svg)

- **Sûre** : la requête ne modifie rien côté serveur.
- **Idempotente** : rejouée, elle laisse le serveur dans le même état.
- Un `PUT` n'est pas une **fusion** : les champs absents du corps ne sont pas conservés.
- Pour ne changer qu'un champ, c'est `PATCH`.

---

## VII. Quand il n'y a pas de corps

- Un `GET` n'a pas de corps : les filtres vont dans la chaîne de requête.
- Un `204` n'a pas de corps : y écrire un document est une contradiction.
- Un corps absent et un corps **vide** ne se lisent pas de la même façon.
- **Le corps se lit après le statut** : un `422` en a un, un `204` non.

---

<!-- _class: split -->

## VIII. Rejouer après une coupure

![Après une coupure la réponse manque : une méthode idempotente se rejoue, un POST se vérifie d'abord](assets/deck/ch02-rejeu.svg)

- **Rejouables sans vérification** : `GET`, `PUT`, `DELETE`.
- Un `POST` rejoué peut créer deux fois la même chose.
- L'idempotence porte sur l'**effet**, pas sur la réponse : un second `DELETE` rend `404`.

---

<!-- _class: intercalaire -->
<!-- header: "03 - Écrire une API REST" -->
<!-- _header: "" -->

# 03 - Écrire une API REST


---

## I. REST est un style, pas un protocole

- Un style d'architecture décrit par Roy Fielding, ni norme ni certification.
- **Il repose sur HTTP sans l'inventer** : méthodes, codes et en-têtes existaient avant.
- Une API peut s'appeler REST sans tenir ses contraintes.
- Ce qui engage l'appelant reste le contrat.

<div class="glossaire"><strong>REST</strong> : REpresentational State Transfer, style d'architecture à ressources nommées et sans état serveur.</div>

---

## II. Comment écrire son adresse REST

![Le schéma du domaine : une salle, ses réservations, et les adresses qui se lisent sur les entités et sur leur lien](assets/deck/ch03-entites-adresses.svg)

| Règle | À faire | À éviter |
| --- | --- | --- |
| Nommer la ressource, pas l'action | `/salles/12` | `/getSalle?id=12` |
| Le pluriel pour la collection | `/salles` | `/salle` |
| Imbriquer pour hiérarchiser | `/salles/12/reservations` | `/reservations?numero=12` |

---

## III. Une ressource est un nom, pas un verbe

| Adresse | Verdict | Pourquoi | Adresse | Verdict | Pourquoi |
| --- | --- | --- | --- | --- | --- |
| `/salles` | correct | une collection | `/salles/12/supprimer` | à éviter | `DELETE` dit déjà l'intention |
| `/salles/12` | correct | un élément de la collection | `/salles/12.json` | à éviter | le format se négocie par `Accept` |
| `/getSalle?id=12` | à éviter | le verbe est dans l'adresse |  |  |  |

La convention se choisit une fois et se relit dix fois : c'est le client qui gagne.

---

## IV. La table des routes d'une ressource

| Intention | Méthode | Chemin | Succès | Échec courant |
| --- | --- | --- | --- | --- |
| lister | `GET` | `/salles` | `200` | `400` |
| lire | `GET` | `/salles/12` | `200` | `404` |
| créer | `POST` | `/salles` | `201` + `Location` | `409`, `422` |
| remplacer | `PUT` | `/salles/12` | `200` ou `204` | `404`, `422` |
| modifier | `PATCH` | `/salles/12` | `200` | `404`, `422` |
| supprimer | `DELETE` | `/salles/12` | `204` | `404` |

Cette table se lit comme un contrat : connue pour une ressource, elle se devine pour les autres.

---

## V. Deux routes, découpées

![Deux routes lues segment par segment : la méthode, le chemin, l'identifiant en path param, les filtres en query param, et le body qui ne fait pas partie de l'adresse](assets/deck/ch03-deux-routes.svg)

- **Le chemin dit quoi**, la chaîne de requête dit **comment la voir**, le body dit **ce qu'on envoie**.
- Un `GET` n'a pas de body ; un `PATCH` en a un, et son adresse ne le porte pas.
- La même information ne se met jamais à deux endroits : l'identifiant va dans le chemin, pas aussi dans le body.

---

## VI. Le TD-01

La suite du module se joue sur une page, sans une ligne de code : [TD-01 - Concevoir une API](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/03-td-01-concevoir-une-api.md).

Une API volontairement cassée à juger, la même à corriger, puis à compléter.

---

<!-- _class: intercalaire -->
<!-- header: "04 - JSON et première API avec FastAPI" -->
<!-- _header: "" -->

# 04 - JSON et première API avec FastAPI




---

## I. Du texte à un service qui tourne

Ce bloc fait deux choses, dans cet ordre.

- **Le format d'abord** : ce qui circule dans une API est du texte, et il faut une convention pour y mettre une structure.
- **Le cadre ensuite** : un serveur qui écoute, reçoit, valide et répond, en trois lignes de Python.
- **Le résultat** : une API qui tourne sur votre machine et répond à des appels réels.

---

## II. Un aller-retour, deux structures

![json.loads défait le texte, json.dumps le refait, et un tuple, un set ou un datetime ne revient pas intact](assets/deck/ch03-aller-retour.svg)

- `json.loads` défait le texte, `json.dumps` le refait. Ce qui sort de Python n'y revient **pas forcément identique**.

| Ce que Python tolère | Ce que JSON en dit |
| --- | --- |
| `{"id": 42,}` | virgule finale refusée |
| `{"id": 42} // fin` | commentaire refusé |
| `{'id': 42}` | guillemets simples refusés |

---

## III. Ce que JSON ne sait pas écrire

- **Pas de type date** : une date voyage en chaîne au format ISO 8601, et la conversion se fait **avant l'appel**, avec `isoformat()`.
- **Pas de type binaire** : aucun octet brut dans un document JSON.
- **Ni `set`, ni `Decimal`, ni `datetime`** : `json.dumps` lève `TypeError`. `default=str` évite l'exception, ce qui est acceptable pour un journal et dangereux pour un contrat.
- **Pas d'entier distinct du flottant** : la RFC 8259 ne définit que la syntaxe, pas la représentation mémoire. En JavaScript, `0.1 + 0.2` vaut `0.30000000000000004` ; pour de l'argent, on transporte des **centimes entiers**.

```python
import json
from datetime import datetime

json.dumps({"quand": datetime.now()})
# TypeError: Object of type datetime is not JSON serializable
```

> Ce qui n'est pas sérialisable **se décide**, il ne se contourne pas.

---

## IV. Deux bibliothèques, un cadre

![Starlette traite les requêtes, Pydantic valide les données, FastAPI câble les deux et produit le schéma](assets/deck/ch03-anatomie.svg)

- **Starlette traite les requêtes** : routage, réponses, asynchrone.
- Pydantic valide et sérialise à partir des annotations de type.
- **FastAPI n'implémente ni HTTP ni la validation** : il assemble et épargne le câblage.
<div class="glossaire"><strong>Pydantic</strong> : bibliothèque qui valide et sérialise à partir des annotations de type.</div>

---

## V. Trois lignes, et une application existe

`main.py`

```python
from fastapi import FastAPI

app = FastAPI()
```

- `app` est l'objet que le serveur ira chercher, sous la forme `module:app`.
- **L'import ne déclenche aucun effet de bord** : rien ne se connecte, rien ne s'écrit.
- La convention cherche un objet `app` dans un fichier `main.py`.
<div class="glossaire"><strong>FastAPI</strong> : cadre d'API web pour Python, bâti sur Starlette et Pydantic.</div>

---

## VI. Une route, et ce qu'elle enregistre

`main.py`

```python
from fastapi import FastAPI

app = FastAPI()

SALLES = [{"id": 1, "nom": "Atlantique", "capacite": 12}]


@app.get("/salles")
def lister_salles() -> list[dict]:
    return SALLES
```

- Le décorateur inscrit la fonction dans la table de routage, sur `GET` et `/salles`.
- Le nom de la fonction **ne sert pas au routage** : il apparaît dans la documentation.
- La valeur de retour est le corps de la réponse, sérialisée en JSON, statut 200.
<div class="demo"><strong>À tester</strong> : <code>curl -i http://127.0.0.1:8000/salles</code> → <code>200</code> et la liste des salles</div>

<!--
Faire voir que le fichier ne fait que s'allonger depuis la diapositive
précédente : les trois lignes d'avant sont toujours là, deux blocs s'y ajoutent.
Désigner le décorateur, puis faire nommer par le groupe ce qu'il reçoit : la
méthode par son nom, le chemin par son argument. Poser la question qui prépare
la suite : que reste-t-il du nom de la fonction si on le change, et qu'est-ce
qui change alors dans /docs. Signaler le piège avant de lancer le serveur : ce
que rend la fonction est le corps de la réponse, et le statut 200 n'est écrit
nulle part dans le code.
-->

---

## VII. Ce que le serveur fait d'une requête

![La requête entre par Uvicorn, la table de routage choisit la fonction, la valeur de retour devient le corps](assets/deck/ch03-flux-requete.svg)

Le décorateur n'a fait qu'une chose : inscrire la fonction dans la table que le serveur consulte.

---

## VIII. Un paramètre dans le chemin

```python
from fastapi import FastAPI

app = FastAPI()
SALLES = [{"id": 1, "nom": "Atlantique", "capacite": 12}]

@app.get("/salles")
def lister_salles() -> list[dict]:
    return SALLES

@app.get("/salles/{salle_id}")
def lire_salle(salle_id: int) -> dict:
    for salle in SALLES:
        if salle["id"] == salle_id:
            return salle
    return {}
```

- Les accolades désignent une portion variable du chemin.
- Le nom entre accolades et le nom de l'argument doivent être identiques.
<div class="demo"><strong>À tester</strong> : <code>curl -i http://127.0.0.1:8000/salles/1</code> → <code>200</code> et la salle <code>{"id": 1, "nom": "Atlantique", "capacite": 12}</code></div>

<!--
Le fichier grandit encore : la route de la diapositive précédente est toujours
là, la seconde s'ajoute dessous. Faire lire à voix haute les deux noms côte à
côte, celui des accolades et celui de l'argument, et laisser le groupe constater
qu'ils sont identiques. Demander ce que le serveur rend pour /salles/deux, et à
quel moment la fonction est appelée, sans trancher : la diapositive suivante y
répond. Signaler ce que la route fait d'un identifiant inconnu : elle rend un
objet vide, et c'est faux ; le 404 viendra au chapitre 07.
-->

---

## IX. Le corps, déclaré sans modèle

```python
from fastapi import FastAPI

app = FastAPI()
SALLES = []


@app.post("/salles")
def creer_salle(salle_data: dict) -> dict:
    salle_data["id"] = len(SALLES) + 1
    SALLES.append(salle_data)
    return salle_data
```

- **Un paramètre annoté `dict` est lu dans le corps** : le client envoie un objet JSON, la fonction reçoit un dictionnaire.
- Aucune vérification : ni les clés, ni leurs types. Une clé en trop, une valeur en texte là où on attend un nombre, passent toutes.
- Un modèle remplacera ce dictionnaire au chapitre suivant.

<!--
Faire lire la signature avant le corps de la fonction. Demander d'ou sort
salle_data, et laisser chercher : pas de l'adresse, pas de la chaine de requete,
mais du corps. Faire l'essai dans /docs : l'objet JSON envoyé arrive tel quel,
sans controle. Annoncer que le modele du chapitre suivant ajoute la
verification.
-->

---

## X. Ce que le type fait de la valeur

![Deux adresses, deux destins : la valeur convertible atteint la fonction, l'autre est refusée avant](assets/deck/ch03-parametre.svg)

L'annotation `int` convertit `"42"` en `42`, et refuse le reste **sans appeler la fonction**.
<div class="demo"><strong>À tester</strong> : <code>curl -i http://127.0.0.1:8000/salles/deux</code> → <code>422</code> et le motif du refus, la fonction n'est jamais appelée</div>

---

## XI. L'écrasement de chemin

```python
@app.get("/salles/{salle_id}")
def lire_salle(salle_id: int) -> dict: ...

@app.get("/salles/grandes")
def salles_grandes() -> list[dict]: ...
```

- **Les routes sont essayées dans l'ordre du fichier** : la première qui correspond gagne, la seconde n'est jamais atteinte.
- `/salles/grandes` correspond au motif : `grandes` part en conversion entière, elle échoue, le serveur répond `422`.
<div class="demo"><strong>À tester</strong> : <code>curl -i http://127.0.0.1:8000/salles/grandes</code> → <code>422</code>, et pas la liste</div>

<!--
Faire chercher pourquoi la liste n'arrive jamais. Le groupe propose d'abord une
faute de code, puis finit par voir l'ordre. Faire inverser les deux blocs et
relancer : la route fixe reprend la main. Nommer le phénomène : l'écrasement de
chemin. C'est l'ordre de déclaration qui décide, rien d'autre.
-->

---

## XII. Pourquoi ces trois adresses existent

![Les décorateurs et les annotations engendrent openapi.json, que deux pages lisent](assets/deck/ch03-doc.svg)

- `/openapi.json` : le document que les clients génèrent, comparent et versionnent.
- `/docs` (Swagger UI) liste les routes et propose `Try it out`.
- `/redoc` donne la même information en lecture seule, plus dense.
<div class="glossaire"><strong>Swagger</strong> : nom courant de la page de documentation interactive publiée par FastAPI.</div>
<div class="demo"><strong>À tester</strong> : <code>curl -i http://127.0.0.1:8000/openapi.json</code> → <code>200</code> et le schéma des deux routes déclarées</div>

---

## XIII. Ce que le schéma décrit, ce qu'il ignore

| Ce que le schéma décrit | Ce qu'il ignore |
| --- | --- |
| les routes déclarées, leur méthode, leur chemin | le corps de vos fonctions |
| le type annoncé de chaque paramètre | la forme réelle de ce que vous rendez |
| les codes que vous avez déclarés | ceux que vous produisez sans les déclarer |

Un schéma faux ne casse pas l'application : il casse le client qui s'y fie.

---

## XIV. Le rechargement, et ce qu'il vous épargne

![Enregistrer main.py suffit : uvicorn redémarre l'application, le serveur répond, la documentation se met à jour](assets/deck/ch03-cycle-dev.svg)

- `--reload` redémarre l'application à chaque enregistrement, sans rien relancer.
- Un seul processus, sur `127.0.0.1:8000` : de quoi voir répondre, **pas de quoi servir**.

---

## XV. Installer dans un environnement isolé

Dans le dossier de `main.py` :

```bash
python -m venv .venv
source .venv/bin/activate        # sous Windows : .venv\Scripts\activate
python -m pip install "fastapi[standard]"
```

- L'environnement virtuel isole les dépendances du projet de celles du système.
- L'extra `standard` apporte Uvicorn et la commande `fastapi`.
- Les guillemets autour de `"fastapi[standard]"` **ne sont pas décoratifs**.

---

## XVI. Démarrer le serveur

Depuis le dossier de `main.py` :

```bash
uvicorn main:app --reload
```

| Partie | Ce qu'elle désigne |
| --- | --- |
| `main` | le module, c'est-à-dire le fichier `main.py` |
| `app` | l'objet qu'il contient, l'équivalent de `from main import app` |
| `--reload` | recharge à chaque enregistrement, à réserver au développement |

- **Si `main.py` vit dans un dossier**, le module porte le chemin de ce dossier : `uvicorn app.main:app --reload` pour `app/main.py`, lancé depuis la racine du projet.

Sans `--port`, Uvicorn écoute sur `8000` ; sans `--host`, sur `127.0.0.1`.

---

## XVII. Tester, vérifier, et ce que ce serveur n'est pas

- **Une ligne à regarder** au démarrage : `Uvicorn running on http://127.0.0.1:8000`. C'est la première chose à vérifier quand rien ne répond, et `Ctrl+C` arrête le serveur.
- **Une porte pour tester** : le navigateur sur `http://127.0.0.1:8000/docs`, avec `Try it out`.

| Ce qu'il est | Ce qu'il n'est pas |
| --- | --- |
| un serveur de développement, `--reload`, un seul processus | un serveur de production, supervisé |
| des données écrites dans le code | une base : tout disparaît au redémarrage |
| des routes de lecture | un contrat complet : ni modification, ni suppression, ni refus |

---

<!-- _class: exercise -->

## XVIII. Exercices du chapitre 4

Énoncés et corrigés : [exercices 6 et 7](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/04-json-et-premiere-api-fastapi.md#04-exercices).

- 6\. Un document JSON à traduire en valeurs Python annotées, puis deux erreurs de syntaxe à nommer et corriger.
- 7\. Deux routes de lecture à mettre en service, puis le serveur lancé et la documentation interrogée.

---

<!-- _class: intercalaire -->
<!-- header: "05 - Routes, paramètres et documentation automatique" -->
<!-- _header: "" -->

# 05 - Routes, paramètres et documentation automatique

---


## I. Le schéma remplace le `body`

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()


class SalleCreate(BaseModel):
    nom: str
    capacite: int


@app.post("/salles")
def creer_salle(salle: SalleCreate) -> dict:
    return salle.model_dump()
```

- **Un seul paramètre, et il vient du corps** : le schéma prend la place du dictionnaire anonyme.
- Les champs du schéma sont exactement ceux que le client doit envoyer, et rien d'autre.
- **Le type est converti, pas seulement contrôlé** : `capacite="40"` reçu en texte ressort en entier `40`.
- **Pour un `PATCH`**, `model_dump(exclude_unset=True)` ne rend que les champs réellement reçus : les autres gardent leur valeur en base.

<!--
Partir du dictionnaire du chapitre precedent, salle_data: dict, et faire ecrire
la meme route avec le schema. Demander ce qui a change a l'ecran : le corps
attendu est nomme, ses champs sont connus. Ne pas parler encore de validation
fine, le chapitre suivant s'en charge. Faire l'essai dans /docs.
-->

---

## II. Les bornes vivent dans le schéma

```python
from pydantic import BaseModel, Field


class SalleCreate(BaseModel):
    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1, le=200)
```

- **La borne s'écrit sur l'attribut**, une fois, dans le schéma.
- Toute route qui reçoit ce schéma hérite des bornes, sans les répéter.
- Un champ écrit avec `Field` reste **obligatoire** : `Field` ne donne pas de valeur par défaut.

<!--
Faire relire les deux attributs et demander ou est la borne : plus dans la
signature de la route, mais dans le modele. Faire l'essai dans /docs avec une
capacite a 0 puis a 201, et lire la borne dans le corps du refus. Ne pas ouvrir
Field en entier, le chapitre 6 le fait.
-->

---


## III. Facultatif, format, et ce qui a été reçu

```python
class Contact(BaseModel):
    courriel: str
    telephone: str | None = None
    code_postal: str = Field(pattern=r"^\d{5}$")


partiel = Contact(courriel="a@example.org")
print(partiel.model_dump(exclude_unset=True))
# {'courriel': 'a@example.org'}
```

- **`str | None = None` rend le champ facultatif** : absent, il vaut `None`. Mais écrire `None` sur un champ que personne n'a envoyé écrase une valeur en base.
- **`Field(pattern=...)` réserve un format qu'une machine produit ou vérifie** : un code postal, un téléphone. Pour du texte libre, la longueur suffit, un nom de salle n'a pas de motif.
- **`exclude_unset=True` ne rend que les clés réellement reçues** : c'est ce qui rend un `PATCH` sûr, et c'est la seule façon de distinguer « absent » de « mis à `None` ».

---

## IV. La contrainte refuse avant d'appeler

![Le cadre vérifie type et bornes avant votre fonction ; l'existence de la ressource reste au code](assets/deck/ch04-validation.svg)

- **Le défaut dit ce que vaut l'absence** : `page` sans valeur vaut 1.
- `capacite_min` sans valeur ne filtre pas.
- Une valeur hors bornes rend `422` et non `400` : la forme est bonne, la valeur non.

> Une borne écrite dans la déclaration est une **ligne de contrat** ; une borne vérifiée dans le corps est une ligne de code que quelqu'un oubliera.
<div class="demo"><strong>À tester</strong> : <code>curl -i http://127.0.0.1:8000/salles/0</code> → <code>422</code> et le refus de la borne, avant l'appel de la fonction</div>

<!--
Faire annoncer le code de statut par le groupe avant de lancer la commande,
puis lire dans le corps du refus la borne exacte et le champ qui la porte.
Rappeler que le cadre n'a pas interrogé la ressource : il a refusé la forme.
-->

---

## V. Annoter ses routes, pas les décorer

```python
# app/main.py
from fastapi import FastAPI, HTTPException

app = FastAPI(title="Catalogue des salles", version="0.1.0")

CATALOGUE = {12: {"id": 12, "nom": "Cascade", "capacite": 30}}
```

<!--
Cette diapositive n'est encore que le haut du fichier : l'application, ses deux
réglages, et un catalogue d'une seule salle. Faire nommer par le groupe ce que
title et version remplissent dans le schéma, puis le vérifier dans l'en-tête de
/docs. Laisser ouverte la question de ce que devient ce titre côté client, la
diapositive suivante y répond par la route elle-même.
-->

---


## La route annotée, ligne par ligne

```python
@app.get(
    "/salles/{salle_id}",
    tags=["Salles"],
    summary="Lire la fiche d'une salle",
    responses={404: {"description": "Aucune salle ne porte cet identifiant"}},
)
def lire_salle(salle_id: int) -> dict:
    """Renvoie une salle du catalogue."""
    if salle_id not in CATALOGUE:
        raise HTTPException(status_code=404, detail="Salle inconnue")
    return CATALOGUE[salle_id]
```

- `tags` regroupe les routes sous une même étiquette dans l'interface.
- La chaîne de documentation de la fonction devient la description longue.
<div class="demo"><strong>À tester</strong> : <code>curl -i http://127.0.0.1:8000/salles/99</code> → <code>404</code> et <code>{"detail": "Salle inconnue"}</code></div>

<!--
Dérouler le décorateur de haut en bas, une ligne à la fois, en faisant dire au
groupe ce que le lecteur du schéma y gagne. Montrer /docs avant puis après
summary, pour que le changement se voie dans la liste des routes. Insister sur
responses : c'est la seule ligne qui apprenne au client qu'un 404 est possible.
Terminer en dépliant la docstring dans l'interface, elle y est rendue en
Markdown.
-->

---

## VI. L'arborescence du projet

![La racine du projet, le paquet app, le routeur monté, et le lancement du serveur](assets/deck/ch04-arborescence.svg)

- Les `__init__.py` marquent le paquet ; depuis Python 3.3 ils ne sont plus obligatoires.
- Lancé depuis `app/` au lieu de la racine, l'import échoue en `ModuleNotFoundError`.


---


## VII. Un routeur par domaine

```python
# app/routers/salles.py
from fastapi import APIRouter

router = APIRouter(prefix="/salles", tags=["Salles"])
CATALOGUE = {1: {"nom": "Atlantique", "capacite": 12},
             2: {"nom": "Boréale", "capacite": 6}}


@router.get("/grandes")
def salles_grandes() -> list[dict]:
    return [s for s in CATALOGUE.values() if s["capacite"] >= 12]
```

- **Le préfixe décale les adresses** : `/salles` plus `/grandes` donne `/salles/grandes`.
- **Le contrat se lit à deux endroits** : le préfixe posé à la construction, et le chemin posé sur la route.
<div class="demo"><strong>À tester</strong> : <code>curl -i http://127.0.0.1:8000/salles/grandes</code> → <code>200</code> et les deux salles de 12 places et plus</div>

<!--
Faire nommer les deux reglages passes a la construction du routeur, puis faire
ecrire l'adresse complete de la route avant de la montrer dans /docs. Signaler
que le contrat se lit desormais a deux endroits et que la relecture doit faire
la somme.
-->

---


## VIII. Le fichier principal assemble

```python
# app/main.py
from fastapi import FastAPI

from app.routers import salles

app = FastAPI(title="Catalogue des salles", version="0.1.0")
app.include_router(salles.router)
```

- Un routeur déclaré et jamais monté n'existe pas, et **aucune erreur ne le signale**.
- Les étiquettes ne changent rien à la réponse, seulement le classement.
- `from app.routers import salles` est un import absolu, compté depuis la racine.

<!--
Projeter le fichier principal tel qu'il doit finir, puis le commenter du bas
vers le haut. Demander ce que rend l'API si include_router est oublié, et
laisser le groupe découvrir qu'aucune erreur ne le signale. Faire l'essai : le
serveur démarre, /docs ne montre aucune route des salles. Signaler enfin que
l'import se compte depuis la racine du projet, pas depuis app/.
-->

---


<!-- _class: exercise -->

## IX. Exercices du chapitre 5

Énoncés et corrigés : [exercices 8 et 9](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/05-routes-parametres-et-documentation.md#05-exercices).

- 8\. Quatre besoins, quatre routes : la méthode, l'adresse complète, l'emplacement de chaque information et la signature.
- 9\. Quatre routes dans un routeur `salles`, et le contrat à retrouver dans le schéma, en corrigeant jusqu'à ce qu'il s'y lise.

---

<!-- _class: intercalaire -->
<!-- header: "06 - Pydantic : validation et sérialisation" -->
<!-- _header: "" -->

# 06 - Pydantic : validation et sérialisation




---

## I. Deux promesses, deux modèles

![La même ressource sur une requête : ce qui entre n'a pas d'identifiant, ce qui sort en porte un](assets/deck/ch05-cycle-requete.svg)

- Ce que le client a le droit d'envoyer n'est pas ce qu'il doit recevoir.
- Une seule classe pour les deux usages oblige un côté à mentir.

---

## II. Un héritage, deux usages

![h:380 Une base porte les bornes, deux usages en héritent : l'entrée refuse les champs inconnus, la sortie ajoute l'identifiant](assets/deck/ch05-deux-modeles.svg)

- Un champ ajouté demain à la base arrive dans les deux modèles, sans copie.

---

## III. Les modèles dans le projet

```python
# main.py
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI()


class SalleBase(BaseModel):
    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1, le=500)


class SalleCreate(SalleBase):
    pass


class SalleRead(SalleBase):
    id: int
```

- Les modèles vivent dans `main.py`, le fichier que lit le serveur.
- **Une base, deux usages** : l'entrée reprend la base telle quelle, la sortie lui ajoute l'identifiant.

<!--
Situer le fichier : main.py est celui que lit le serveur, et c'est la que vivent
les modeles dans ce chapitre. Demander pourquoi une base plutot que trois classes
independantes, et faire repondre qu'une borne ecrite deux fois finit par diverger.
Faire comparer les deux classes filles ligne a ligne : ce que chacune ajoute a la
base. Signaler ce que la base garantit pour la suite : les bornes sont ecrites une
fois, et un champ ajoute demain y arrive dans les deux modeles sans copie.
-->

---

## IV. Comment on l'intègre : la route

```python
# main.py
@app.post("/salles", response_model=SalleRead, status_code=201)
def creer_salle(corps: SalleCreate) -> SalleRead:
    donnees = {**corps.model_dump(), "id": 1}
    return SalleRead.model_validate(donnees)
```

- Le corps reçu devient un objet validé ; la réponse sort par son modèle.
- **`model_validate` bâtit un modèle depuis un dictionnaire** : les champs sont contrôlés et convertis comme à l'entrée d'une route.
<div class="demo"><strong>À tester dans <code>/docs</code></strong> : <code>POST /salles</code> avec <code>{"nom": "Amphi B", "capacite": 40}</code> → <code>201</code> et l'objet rendu, <code>id</code> compris</div>

---

<!-- _class: exercise -->

## V. Exercices du chapitre 6

Énoncés et corrigés : [exercices 10 et 11](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/06-pydantic-validation-serialisation.md#06-exercices).

- 10\. Un corps permissif transformé en contrat validé.
- 11\. Une route de lecture, et le modèle qui garantit la sortie.

---

<!-- _class: intercalaire -->
<!-- header: "07 - Construire un CRUD et choisir les codes HTTP" -->
<!-- _header: "" -->

# 07 - Construire un CRUD et choisir les codes HTTP

---


## Ce chapitre se lit dans le support écrit

Chapitre complet : [07 - Construire un CRUD et choisir les codes HTTP](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/07-crud-et-codes-http.md).

- Exercices 12, 13 et 14 : [énoncés et corrigés](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/07-crud-et-codes-http.md#07-exercices).

---

<!-- _class: intercalaire -->
<!-- header: "08 - Erreurs, exceptions et validation métier" -->
<!-- _header: "" -->

# 08 - Erreurs, exceptions et validation métier

---

## I. Un middleware, c'est quoi

> Un composant intercalé **entre le client et la route**. Il reçoit chaque requête avant elle, chaque réponse après elle, et peut modifier l'une comme l'autre.

- Il s'exécute sur **toutes** les routes, sans qu'aucune n'ait à le savoir.
- C'est ce qui le rend bon pour du transversal, un journal, un filet d'erreurs, et mauvais pour une règle métier.

<!--
Faire dire ce qu'un middleware a en commun avec un decorateur de route, et ce qui
les separe : le decorateur connait sa route, le middleware ne connait rien.
-->

---

## II. Ce qu'il voit, ce qu'il ne voit pas

- Il voit la **requête** : méthode, chemin, en-têtes, corps.
- Il voit la **réponse** : statut, en-têtes, corps.
- Il ne voit ni la route qui a répondu, ni ses paramètres, ni son modèle Pydantic.

<!--
Annoncer la consequence avant de la donner : ou placerait-on une regle metier dans
un objet qui ignore sur quelle route il passe ? Nulle part. C'est un poste
d'observation, pas un poste de decision.
-->

---

## III. Le journal, en huit lignes

```python
import time

from fastapi import FastAPI, Request

app = FastAPI()


@app.middleware("http")
async def journal(request: Request, call_next):
    debut = time.perf_counter()
    reponse = await call_next(request)
    duree = (time.perf_counter() - debut) * 1000
    print(f"{request.method} {request.url.path} {reponse.status_code} {duree:.0f} ms")
    return reponse
```

- `call_next(request)` rend la réponse de la suite, quelle qu'elle soit.
- Le chronomètre se pose **avant** l'appel et se lit après.

---

## IV. Ce qu'une ligne de journal ne contient jamais

- Pas de **corps de requête** : un mot de passe y passerait.
- Pas d'en-tête `Authorization` : le jeton y passerait.
- Le chemin suffit à retrouver l'appel, et l'identifiant de la ressource y est déjà.

<div class="demo"><strong>À tester</strong> : deux appels dans <code>/docs</code>, puis relire la console → deux lignes, deux durées différentes</div>

---

## V. Le filet, autour du même appel

```python
import traceback

from fastapi.responses import JSONResponse


@app.middleware("http")
async def filet(request: Request, call_next):
    try:
        return await call_next(request)
    except Exception:
        traceback.print_exc()
        return JSONResponse(status_code=500, content={"detail": "erreur interne"})
```

- **Sans filet**, Starlette rend `Internal Server Error` en texte brut, et le client reçoit autre chose que du JSON.
- **Avec**, le client reçoit une enveloppe JSON et la trace reste dans la console.

<!--
Mesure faite le 11/12/2026 sur FastAPI : une exception levee dans une route remonte
a travers call_next. Le middleware la voit donc, et peut repondre a sa place.
Sans interception, le 500 est produit par Starlette en text/plain.
-->

---

## VI. L'essayer sur une route qui casse

```python
@app.get("/salles/boom")
def boom() -> dict:
    raise ValueError("casse exprès")
```

```text
$ curl -i http://127.0.0.1:8000/salles/boom
HTTP/1.1 500 Internal Server Error
content-type: application/json

{"detail":"erreur interne"}
```

- **Le client reçoit du JSON**, jamais la trace de l'exception.
- **La console, elle, garde la trace entière** : `traceback.print_exc()` l'écrit.
- Sans le filet, le même appel rendrait `Internal Server Error` en texte brut.

---

## VII. Ce que le filet ne doit pas avaler

- Un `404` de route inconnue **n'est pas une panne** : il traverse le middleware comme une réponse ordinaire, et repart tel quel.
- Une erreur déjà traduite, un `409` par exemple, ne se retraduit pas : on n'attrape que ce qui remonte.
- Attraper `Exception` se justifie ici, et **seulement** ici : c'est le dernier filet.

<!--
Mesure du 11/12/2026 : /inconnu traverse le middleware et ressort en 404 sans que
le except soit declenche. Faire verifier au groupe que le filet ne changing rien
aux refus deja propres.
-->

---

## VIII. L'ordre : le dernier déclaré passe en premier

```text
declaration :  premier  puis  second
entree      :  second   puis  premier
sortie      :  premier  puis  second
```

- À l'entrée, la requête traverse les middlewares du **dernier déclaré** vers le premier.
- À la sortie, elle remonte dans l'ordre inverse.
- **Conséquence** : un journal déclaré en dernier voit la durée totale, erreur comprise.

<!--
Mesure du 11/12/2026 : deux @app.middleware("http") successifs, second avant
premier a l'entree, premier apres second a la sortie. Faire inverser les deux
declarations et relire la trace avant de conclure.
-->

---

## IX. Exercices du chapitre 8

Énoncés et corrigés : [exercices 15 et 16](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/08-erreurs-validation-metier.md#08-exercices).

- 15\. Un journal qui ajoute un identifiant de requête, et deux appels qui ne se confondent plus.
- 16\. Un filet qui compte les `5xx` sans avaler les `404`, et la ligne à écrire dans chaque cas.

---

<!-- _class: intercalaire -->
<!-- header: "09 - Configuration et structure d'un projet d'API" -->
<!-- _header: "" -->

# 09 - Configuration et structure d'un projet d'API




---

## I. Ce qui se dégrade dans un fichier unique

| Ce qui se dégrade | Pourquoi ça coûte |
| --- | --- |
| les routes | la table des routes n'est plus lisible d'un coup d'oeil |
| les responsabilités | la chaîne de connexion côtoie les règles métier |
| le code | `with Session(engine)` revient dans chaque route |

Le troisième point est le plus coûteux, parce qu'il ne se voit pas : chaque copie peut oublier `commit`, `refresh` ou la fermeture.

Un fichier unique reste la bonne forme pour une API de trois routes : le seuil n'est pas un nombre de lignes.

---

## II. L'arborescence du projet

![L'arbre réel du projet de réservation : ce qui reste à la racine, et les cinq entrées de app/ avec leur rôle](assets/deck/ch11-arborescence.svg)

- `app/` est le paquet : tout le code importable vit dessous.
- Un dossier dont la responsabilité ne se dit pas en une phrase est à supprimer.

---

## III. Le fichier qui décrit les dépendances

```text
# requirements.txt
fastapi
uvicorn[standard]
sqlmodel==0.0.50
python-dotenv
```

- Il liste ce que l'application importe pour tourner, et rien de plus.
- L'épingle de `sqlmodel` fige la pile : les sorties montrées dans ce cours viennent de cette version.

---

## IV. Engendrer la liste, pas la deviner

```bash
python -m pip freeze > requirements.txt
```

- `freeze` liste tout ce que l'environnement contient, dépendances transitives comprises.
- **La sortie se relit** : on retire ce qui n'est pas un besoin de l'application, on épingle ce qui doit l'être.
- Un fichier **écrit de mémoire** oublie une dépendance, et le projet ne s'installe plus ailleurs.

---

## V. L'interpréteur et le dossier de travail

- L'IDE doit pointer l'interpréteur du `.venv`, sinon l'import échoue alors que l'installation a réussi.
- Le dossier de travail doit être **la racine du projet** : c'est lui qui décide de la résolution des imports.
- Lancé depuis `app/` au lieu de la racine, `uvicorn app.main:app` rend `ModuleNotFoundError: No module named 'app'`.

---

## VI. Une responsabilité par dossier

| Dossier | Responsabilité | Ce qu'il ne fait pas |
| --- | --- | --- |
| `app/routers/` | exposer des routes HTTP | écrire du SQL, lire l'environnement |
| `app/models/` | décrire tables et schémas d'échange | ouvrir une session, connaître une route |
| `app/db/` | fournir un moteur et une session | contenir des règles métier |
| `app/conf/` | lire la configuration | décider quoi faire d'une base absente |

- Chaque dossier importé est un paquet, il porte donc un `__init__.py`.
- **Une requête écrite dans une route se déplace mal** : elle appartient à un service.

---

## VII. Le fichier principal assemble

![Deux routeurs montés sous API_PREFIX, et les adresses qu'ils publient](assets/deck/ch11-assemblage.svg)

- `app/main.py` ne connaît ni la base ni les modèles : il monte, il n'interroge pas.
- `tags` ouvre une section par routeur dans `/docs` et dans `/openapi.json`.
<div class="demo"><strong>À tester</strong> : <code>curl -i http://127.0.0.1:8000/salles</code> → <code>200</code> et <code>[]</code> sur une base neuve</div>

<!--
Le curl de cette diapositive est la preuve que la restructuration tient : mêmes
routes et mêmes réponses qu'au chapitre 4, servies depuis un paquet. Enchaîner
les deux adresses publiées, /salles puis /reservations, et faire constater
qu'aucune n'a bougé.
-->

---

## VIII. Ce que contient `app/main.py`

```python
# app/main.py
from fastapi import FastAPI

from app.conf.settings import API_PREFIX
from app.routers import reservations, salles

app = FastAPI(title="Réservation de salles")
app.include_router(salles.router, prefix=API_PREFIX)
app.include_router(reservations.router, prefix=API_PREFIX)
```

- Un routeur déclaré et jamais monté n'existe pas, et rien ne le signale.
- **Le préfixe se pose à un seul endroit** : posé deux fois, il décale l'adresse publiée.
- Le chemin vide `""` donne `/reservations` ; `"/"` donnerait une redirection `307`.
- Deux routes sur la même adresse : la première déclarée gagne, **l'ordre tranche**.
<div class="demo"><strong>À tester</strong> : <code>curl -i http://127.0.0.1:8000/api/reservations</code> → <code>404</code> tant que <code>API_PREFIX</code> est vide, <code>200</code> et <code>[]</code> avec <code>/api</code> posé dans le <code>.env</code></div>

<!--
Ouvrir app/main.py dans l'IDE plutôt que de le projeter fini : neuf lignes, et
c'est l'écart avec le fichier unique du chapitre 4 qui porte. Faire nommer les
trois imports et constater qu'aucun ne touche la base ni un modèle. Demander ce
que produit un routeur déclaré mais jamais monté, laisser chercher, puis
trancher : rien, aucune erreur, l'adresse n'existe pas. Signaler le piège du
préfixe posé deux fois : l'adresse publiée se décale, et c'est la table de /docs
qui le montre.
-->

---

## IX. Importer dans un paquet : absolu ou relatif

![Deux façons de lancer le même fichier : en module depuis la racine, les deux formes d'import se résolvent ; en script, ni l'une ni l'autre](assets/deck/ch11-imports.svg)

- L'absolu nomme le paquet (`app.db.session`), le relatif la position (`..db.session`).
- **La règle** : exécuter en module, depuis la racine, avec `python -m app.main`.

---

## X. Ce que Python répond

```python
# app/main.py
from app.routers import salles          # absolu : nomme le paquet

# app/routers/salles.py
from ..db.session import DATABASE_URL   # relatif : nomme la position
```

```text
$ python app/main.py
ModuleNotFoundError: No module named 'app'
$ python app/routers/salles.py
ImportError: attempted relative import with no known parent package
```

`python -m app.main` depuis la racine : les deux formes d'import se résolvent.

---

## XI. La configuration sort du code

- **La même application, une autre base** : le code ne change pas.
- Une valeur écrite dans le code se change par un commit.
- Un secret écrit dans le code finit dans l'historique, **qui ne s'efface pas**.
- Une valeur d'environnement se change sans reconstruire l'image.

---

## XII. Le module de configuration

```python
# app/conf/settings.py
import os

from dotenv import load_dotenv

load_dotenv()

DATABASE_URL = os.environ.get("DATABASE_URL", "sqlite:///./data/app.db")
API_PREFIX = os.environ.get("API_PREFIX", "")
SQL_ECHO = os.environ.get("SQL_ECHO", "false").lower() == "true"
```

- Le défaut doit rester non sensible, et rester lisible dans le dépôt.
- **Une valeur lue une fois au démarrage est figée jusqu'au prochain** : c'est un choix.

<!--
Écrire ce fichier devant le groupe, une ligne à la fois, plutôt que l'afficher
déjà fait : chaque ligne se justifie en une phrase. Faire nommer les trois
valeurs lues et le défaut de chacune, puis demander d'où vient la valeur quand
le shell et le fichier .env la donnent tous les deux. Faire remarquer que
load_dotenv() précède les lectures : placé après, il ne servirait à rien et rien
ne le signalerait. Signaler que SQL_ECHO sort de l'environnement en texte, et
que la comparaison à "true" est le vrai typage de cette ligne.
-->

---

## XIII. Le chemin d'une variable d'environnement

![Deux sources, un seul environnement de processus, puis une seule porte de lecture dans le code](assets/deck/ch11-config.svg)

- `load_dotenv()` **n'écrase pas** une variable déjà définie dans l'environnement.

---

## XIV. Variable absente : silence ou erreur

| Lecture | Si la variable manque | Quand l'erreur apparaît |
| --- | --- | --- |
| `os.environ.get("DATABASE_URL")` | rend `None` | plus loin, dans un message qui ne la nomme pas |
| `os.environ["DATABASE_URL"]` | lève `KeyError` | au démarrage, avec le nom de la variable |

Un repli quand la valeur par défaut est sans danger, **une erreur franche** quand aucune ne l'est.

---

## XV. Le `.env.example`, et ce qui ne se commite pas

| Fichier | Versionné | Rôle |
| --- | --- | --- |
| `.env` | non | les valeurs de cette machine |
| `.env.example` | oui | la forme attendue, sans valeur sensible |
| `.gitignore` | oui | exclut `.env`, `__pycache__/`, `*.pyc` et `data/` |

- Sans ce modèle, le nouveau venu lit le code pour deviner les variables, et en oublie une.
- Un secret écrit dans un fichier versionné est perdu, **même retiré au commit suivant**.

---

## XVI. Le moteur et la session viennent du socle

```python
# app/db/session.py, fourni par le socle
@event.listens_for(engine, "connect")
def activer_cles_etrangeres(dbapi_connection, _record) -> None:
    curseur = dbapi_connection.cursor()
    curseur.execute("PRAGMA foreign_keys=ON")
    curseur.close()


def get_session() -> Iterator[Session]:
    with Session(engine) as session:
        yield session


SessionDep = Annotated[Session, Depends(get_session)]
```

- Le socle fournit `engine`, `get_session` et `SessionDep`, lus depuis `DATABASE_URL`.
- L'écouteur ouvre les clés étrangères de SQLite à chaque connexion : sans lui, une réservation qui pointe une salle absente passe.
- Vous n'écrivez ni `create_engine`, ni `with Session(engine)` : la session vous est donnée.

<!--
Ne pas réécrire ce module en séance : il appartient au bloc SQL et ORM, et il est
déjà dans le socle. Montrer seulement l'import, puis faire nommer ce que la route
reçoit réellement quand elle écrit session: SessionDep dans sa signature. La
question à poser est celle du partage du travail : la dépendance ouvre et ferme,
la route décide quand valider.
-->

---

## XVII. Ce que la dépendance fait, et ne fait pas

![La dépendance ouvre la session avant la route, la cède par yield, puis le bloc with la ferme au retour](assets/deck/ch11-session.svg)

- `SessionDep` remplace la signature `session: Session = Depends(get_session)`.
- Une session par requête, fermée en sortie, même si la route lève une exception.
- Elle ne gère pas la transaction : `commit()` **reste à votre charge**.
- Quand la route commence, la session est déjà ouverte : elle ne s'y crée plus.

---

## XVIII. Ce qui peut tourner à l'import

![La frontière passe entre lire le processus et toucher une ressource extérieure : d'un côté l'environnement et le pool, de l'autre la connexion et le schéma](assets/deck/ch11-import.svg)

- **La frontière est l'accès à une ressource extérieure** : fichier de données, réseau, base.
- `create_all` vit dans `app/db/init.py` : à la main, le schéma est un événement daté.
- Un import qui échoue faute de base est un défaut de structure, pas un incident.
- Un test qui importe l'application hérite de tout ce que l'import a fait.

---

<!-- _class: exercise -->

## XIX. Exercices du chapitre 9

Énoncés et corrigés : [exercices 17 et 18](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/09-configuration-structure-projet.md#09-exercices).

- 23\. L'API d'un seul fichier réorganisée, et son `500` de création corrigé.
- 24\. La configuration sortie dans l'environnement, le fichier d'exemple livré,
  et la preuve qu'un import n'ouvre aucune connexion.

---

<!-- _class: intercalaire -->
<!-- header: "10 - Rappel Docker et exécution locale" -->
<!-- _header: "" -->

# 10 - Rappel Docker et exécution locale




---

## I. Un fichier, pas un serveur

![La bibliothèque sqlite3 vit dans le processus de l'API et écrit un fichier du disque, sans serveur à joindre](assets/deck/ch13-fichier.svg)

- **Aucun service à démarrer, aucun port à joindre** : la base est dans le processus.

---

## II. Lire l'adresse dans l'environnement

```python
import os

from sqlmodel import create_engine

DATABASE_URL = os.environ.get("DATABASE_URL", "sqlite:///./data/app.db")
engine = create_engine(DATABASE_URL, connect_args={"check_same_thread": False})
```

```bash
python -m app.db.init
uvicorn app.main:app --port 8000
```

- Le chemin est relatif **au répertoire de travail**, pas au fichier `database.py`.
- Sans dossier `data/`, l'échec est net : `unable to open database file`.
- **La base ne se versionne pas** : `.gitignore` porte `data/*.db`, `.env`, `.venv/`.

<!--
Lancer l'API depuis la racine du projet pour montrer qu'elle démarre sans rien de plus.
Refaire le lancement depuis un sous-dossier, sans changer une ligne, et laisser le groupe lire l'erreur à voix haute.
Demander ce qu'ils vérifieraient en premier, du dossier ou des droits d'écriture, puisque ce message couvre les deux causes.
Signaler enfin que l'initialisation des tables se lance avant le premier appel à l'API, jamais après.
-->

---

## III. Trois objets, et deux façons de monter un dossier

| Objet | Ce que c'est | Ce qui survit |
| --- | --- | --- |
| image | un système de fichiers figé et construit | elle-même, tant qu'on la garde |
| conteneur | un processus lancé depuis l'image | rien : sa couche meurt à l'arrêt |
| volume nommé | un espace de stockage géré par Docker, monté | au conteneur, jusqu'à sa suppression |
| dossier monté | un dossier de l'hôte, monté | à tout : c'est l'hôte qui le détient |

---

## IV. Ce qui survit à quoi

![Une image lance un conteneur ; ce qu'il écrit dans sa couche meurt à l'arrêt, seuls le volume nommé et le dossier monté restent](assets/deck/ch13-survie.svg)

---

## V. Le piège de l'atelier

- Sans montage, la base **disparaît avec le conteneur** qui l'a écrite.
- Le dossier monté survit à tout et se sauvegarde depuis l'hôte.
- **Deux conteneurs sur le même dossier écrivent le même fichier** : SQLite le supporte mal.

---

## VI. Les sept instructions du Dockerfile

| Instruction | Rôle | Instruction | Rôle |
| --- | --- | --- | --- |
| `FROM` | l'image de départ | `RUN` | une commande pendant la construction |
| `ENV` | des variables valables à la construction et au lancement | `EXPOSE` | le port écouté, à titre documentaire |
| `WORKDIR` | le répertoire de travail, ancrage des chemins relatifs | `CMD` | la commande lancée au démarrage |
| `COPY` | des fichiers du projet dans l'image | | |

`RUN pip install -r requirements-dev.txt` : l'image installe aussi les outils de test.

---

## VII. L'ordre des instructions n'est pas cosmétique

![Les dépendances sont copiées et installées avant le code, ce qui garde la couche d'installation réutilisable](assets/deck/ch13-couches.svg)

- Corriger une virgule dans le code ne réinstalle aucune dépendance.
- Copier tout le projet d'abord ferait réinstaller à chaque correction.

---

## VIII. Le Dockerfile de l'API

```dockerfile
FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
WORKDIR /app
RUN mkdir -p /app/data
COPY requirements.txt requirements-dev.txt ./
RUN pip install --no-cache-dir -r requirements-dev.txt -r requirements.txt
COPY app ./app
COPY tests ./tests
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```bash
docker build -t reservation-api:0.1 .
docker run --rm -p 8000:8000 reservation-api:0.1
```

- `RUN mkdir -p /app/data` : SQLite ne crée pas les dossiers, et `data` est exclu.
- `PYTHONUNBUFFERED=1` : sans elle, les journaux arrivent **en retard, ou jamais**.
<div class="demo"><strong>À tester</strong> : <code>curl -i http://127.0.0.1:8000/salles</code> → <code>500</code> : l'image répond, les tables manquent</div>

<!--
Construire l'image devant le groupe, puis relancer la même construction sans rien modifier et faire constater les couches réutilisées.
Demander à quoi sert le point final de la commande de construction, que peu de gens devinent.
Lancer le conteneur et ouvrir la documentation interactive depuis le poste.
Poser la question qui compte : que faudrait-il de plus si le serveur restait attaché à la boucle locale du conteneur ?
-->

---

## IX. Exclure ce qui n'a rien à faire dans l'image

```text
.git
.venv
__pycache__
*.pyc
.env
data
```

`tests` n'y figure pas : l'atelier exécute les tests dans le conteneur.

<!--
Faire ouvrir le `.dockerignore` et le Dockerfile côte à côte, puis demander ce qui est filtré, du contexte envoyé au démon ou de l'image finie.
Poser la question inverse : lequel de ces noms, s'il manquait, casserait l'atelier plutôt que la construction ?
Faire justifier par le groupe l'absence de `tests` dans la liste, qui passe inaperçue.
Signaler qu'un dossier lourd laissé ici alourdit chaque construction sans rien changer à l'image finale.
-->

---

## X. 0.0.0.0, et EXPOSE n'ouvre rien

![Le port publié relie le poste au conteneur ; c'est l'adresse d'écoute du serveur qui décide si la requête arrive](assets/deck/ch13-publication.svg)

- Un oubli de publication ne produit aucune erreur : **la requête n'arrive jamais**.
- Publier sur un autre port change l'adresse d'entrée, pas les routes du contrat.

---

## XI. La configuration entre par l'environnement

```bash
docker run --rm -p 8000:8000 -e DATABASE_URL=sqlite:///./data/app.db reservation-api:0.1
docker run --rm -p 8000:8000 --env-file .env reservation-api:0.1
```

- **La même image sert au poste et ailleurs** : seule la configuration change.
- Le `.env` local ne se versionne pas ; le modèle `.env.example`, si.
- Un secret écrit dans un Dockerfile reste dans la couche, **définitivement**.

---

## XII. Dans un conteneur, localhost n'est pas le poste

![Le mot localhost ne désigne pas la même machine selon le côté de la frontière du conteneur](assets/deck/ch13-localhost.svg)

- Une API qui interroge `localhost:5432` cherche un serveur dans son propre conteneur.
- **Pour SQLite, la question ne se pose pas** : il n'y a qu'un fichier monté.

---

## XIII. Un fichier Compose, un seul service

```yaml
services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: "sqlite:///./data/app.db"
    volumes:
      - ./data:/app/data
```

```bash
docker compose up --build
```

- `build: .` construit depuis le Dockerfile du dossier courant.
- `ports` publie `8000` du poste vers `8000` du conteneur.
- `environment` fixe la configuration, `volumes` monte `data/` : la base **survit au `down`**.
- La clé `version:` est obsolète : Compose l'ignore et affiche un avertissement.
<div class="demo"><strong>À tester</strong> : <code>curl -i http://127.0.0.1:8000/salles</code> → <code>200</code> et <code>[]</code> : les tables viennent du montage</div>

<!--
Monter le service devant le groupe, appeler une route, puis tout arrêter et remonter : les lignes écrites sont toujours là.
Demander d'où vient cette survie, alors que la valeur de la base est la même que sur le poste et ne dit rien du conteneur.
Faire relire le fichier pour trouver la seule ligne qui l'explique.
Signaler qu'un service unique n'a pas de réseau à déclarer, et que le jour où la base devient un serveur, ce fichier change de nature.
-->

---

## XIV. Lire les journaux, seul terminal du conteneur

```bash
docker compose logs api
docker compose logs --tail 50 api
docker compose logs -f api
```

- `logs` rend l'historique, `--tail 50` le limite, `-f` le suit en continu.
- On y lit la ligne de démarrage : si elle affiche `127.0.0.1`, **rien n'arrivera**.
- Puis les erreurs de la base, et les traces d'exception au démarrage.

---

## XV. Arrêter sans rien casser

| Commande | Ce qu'elle fait |
| --- | --- |
| `stop` | arrête les conteneurs, qui restent là |
| `down` | les supprime avec le réseau du projet, les images restent |
| `down -v` | supprime en plus les volumes nommés, pas un dossier monté |

- Docker envoie `SIGTERM`, laisse dix secondes, puis tue : uvicorn ferme ses connexions.
- La sortie qui s'arrête **ne prouve pas** que le serveur s'est arrêté proprement.

---

## XVI. Lancer une commande ponctuelle

```bash
docker compose run --rm api python -m app.db.init
docker compose run --rm api python -m app.db.init
```

- `run` démarre un conteneur neuf du même service, exécute, puis le supprime.
- **Les tests tournent dans l'environnement de l'image** : mêmes dépendances.

---

<!-- _class: exercise -->

## XVII. Exercices du chapitre 10

Énoncés et corrigés : [exercices 19 et 20](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/10-docker-et-execution-locale.md#10-exercices).

- 25\. L'API sur un fichier SQLite, la base renommée, et le message d'erreur lu puis expliqué.
- 26\. L'image construite et l'API en conteneur, la base sur un montage, et le lancement documenté.

---

<!-- _class: intercalaire -->
<!-- header: "TP-01 - API de réservation" -->
<!-- _header: "" -->

# TP-01 - API de réservation



---

## XVIII. Deux ressources, une relation

![Une salle porte plusieurs réservations ; la réservation ne désigne sa salle que par salle_id](assets/deck/tp01-relation.svg)

- **Une salle** : un nom, une capacité.
- **Une réservation** : un demandeur, un effectif, une plage, et sa salle.
- **Le nom de la salle vit dans une seule table** : rien à corriger ailleurs.

---

## XIX. L'architecture attendue

![Les couches du projet : uvicorn, les routeurs, les modèles, la base, et ce que la configuration et les tests atteignent](assets/deck/tp01-architecture.svg)

- `models/` sépare la table, le modèle d'entrée et le modèle de sortie.
- Les bornes se déclarent dans le modèle d'entrée, **jamais dans la route**.
- `conf/` porte `DATABASE_URL` : le chemin de la base se règle sans toucher au code.

---

## XX. Le contrat, en six routes

| Méthode | Route | Succès | Refus | Méthode | Route | Succès | Refus |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `GET` | `/salles` | `200` | - | `GET` | `/reservations/{id}` | `200` | `404` |
| `POST` | `/salles` | `201` | `422` | `DELETE` | `/reservations/{id}` | `204` | `404`, `409` |
| `POST` | `/reservations` | `201` | `404`, `409`, `422` | `GET` | `/salles/{id}/reservations` | `200` | `404` |

Trois `409`, chacun son code : `salle_indisponible`, `capacite_depassee`, `annulation_tardive`.

La dernière ligne n'existe que pour la relation : salle inconnue, `404`, pas une liste vide.
<div class="demo"><strong>À tester</strong> : <code>curl -i http://127.0.0.1:8000/salles</code> → <code>200</code> et la liste, vide sur une base neuve</div>

---

## XXI. Ce que le contrat n'écrit pas

- **Aucun préfixe** : un projet qui en monte un décale l'adresse publiée.
- Ni remplacement, ni modification, ni liste globale des réservations.
- **Une réservation ne se modifie pas** : elle s'annule et se refait.
- C'est une décision de contrat, pas un oubli.

---

## XXII. Un refus, trois codes possibles

![Trois questions posées dans l'ordre : corps valide, ressource existante, état du serveur h:330](assets/deck/tp01-refus.svg)

- `404` pour une ressource absente : le corps garde `detail`.
- `409` quand l'état du serveur s'y oppose, et c'est votre code qui le décide.
- Le code fait partie du contrat, le message est libre.
<div class="demo"><strong>À tester</strong> : <code>curl -i http://127.0.0.1:8000/reservations/99</code> → <code>404</code> et <code>{"detail": "Réservation inconnue"}</code></div>

---

## XXIII. Les trois règles du domaine

| Ce que le service refuse | Code |
| --- | --- |
| deux plages d'une même salle se recouvrent | `salle_indisponible` |
| l'effectif dépasse la capacité de la salle | `capacite_depassee` |
| une réservation commencée ne s'annule plus | `annulation_tardive` |

- La base n'arrête **que deux départs identiques** ; le recouvrement décalé, c'est votre code.
- **Annuler libère la plage** : elle se réserve à nouveau.
<div class="demo"><strong>À tester</strong> : <code>curl -i -X POST http://127.0.0.1:8000/reservations -H "Content-Type: application/json" -d '{"salle_id": 1, "debut": "2027-01-12T10:00:00+01:00", "fin": "2027-01-12T12:00:00+01:00", "demandeur": "Noa Perrin", "effectif": 6}'</code> → <code>409</code> et <code>{"code": "salle_indisponible"}</code>, la plage de 09:00 à 11:00 étant déjà prise</div>

---

## XXIV. Ce que le TP ne demande pas

| Écarté | Pourquoi |
| --- | --- |
| authentification, droits | ils arrivent en fin de parcours |
| pagination, filtre, tri | hors du cas d'usage |
| migration outillée | le schéma se crée par un geste explicite |
| Docker | facultatif, le README le dit |

> Un contrat qui ne dit pas ce qu'il exclut laisse croire qu'il demande tout.

Énoncé : [TP-01, API de réservation](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/TP-01-api-crud.md#tp-01-i-le-contexte).

---

## XXV. Trois commandes, depuis un clone neuf

```bash
pip install -r requirements.txt
python -m app.db.init
uvicorn app.main:app --reload
```

- `app.db.init` avant la première requête : sans les tables, la route rend `500`.
- `uvicorn` se lance à la racine : `sqlite:///./data/app.db` part de là.
- Les tests tapent une base en mémoire, jamais le fichier de développement.

---

## XXVI. Le parcours d'une requête

![De la requête à la réponse : routeur, dépendances, modèles, et les deux sorties d'erreur](assets/deck/tp01-flux.svg)

- Le `422` **ne s'écrit pas à la main** : il sort du modèle d'entrée.
- Un refus métier lève ; un gestionnaire unique le rend en enveloppe.
<div class="demo"><strong>À tester</strong> : <code>curl -i -X POST http://127.0.0.1:8000/reservations -H "Content-Type: application/json" -d '{"salle_id": 1, "debut": "2027-01-15T11:00:00+01:00", "fin": "2027-01-15T09:00:00+01:00", "demandeur": "Noa Perrin", "effectif": 2}'</code> → <code>422</code> et l'enveloppe <code>validation</code>, la fin placée avant le début</div>

---

<!-- _class: lead -->
<!-- _header: "" -->

# Ce qu'on emporte

- **Une API est un contrat** : ce qui entre est validé, ce qui sort est filtré, ce qui est refusé porte un code.
- Le code de statut dit qui doit agir ; le contrat de la ressource dit ce qu'on peut demander.
- Une session par requête, un `commit` qui écrit, un `rollback` qui n'efface que la base.
- Pydantic tient la forme, SQLModel tient la persistance, le client de test tient la preuve.
- **La suite du parcours** : les tests logiciels avec Python.

