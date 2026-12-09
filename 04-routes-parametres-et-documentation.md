[← Chapitre précédent](03-json-et-premiere-api-fastapi.md) · [Sommaire](Readme.md) · [Chapitre suivant →](05-pydantic-validation-serialisation.md)

# 04 - Routes, paramètres et documentation automatique

## Objectifs

Une route ne se contente pas de répondre : elle décide où circule chaque
information. Un identifiant voyage dans l'adresse, un filtre passe après le point
d'interrogation, une fiche complète arrive dans le corps de la requête. Ce
chapitre apprend à choisir l'emplacement, à contraindre la valeur reçue, et à
faire relire ses choix par le document que FastAPI produit tout seul.

À l'issue de ce chapitre, vous serez capable de :

- écrire une route dont l'adresse porte un identifiant, et prévoir la réponse à
  une adresse mal formée ;
- choisir entre paramètre de chemin, paramètre de requête et corps, selon ce que
  l'information désigne ;
- poser une contrainte de forme sur une valeur reçue, sans écrire de test ;
- lire un schéma OpenAPI et le confronter à un contrat écrit d'avance ;
- répartir les routes d'une application dans un routeur.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Paramètres de chemin](#04-i-paramètres-de-chemin)
- [II. Paramètres de requête](#04-ii-paramètres-de-requête)
- [III. Corps de requête](#04-iii-corps-de-requête)
- [IV. Contraintes de base](#04-iv-contraintes-de-base)
- [V. OpenAPI comme contrat lisible](#04-v-openapi-comme-contrat-lisible)
- [VI. Organiser un premier routeur](#04-vi-organiser-un-premier-routeur)
- [Exercices](#04-exercices)

<a id="04-i-paramètres-de-chemin"></a>

## I. Paramètres de chemin

Une route est d'abord un motif d'adresse. Jusqu'ici, ce motif était fixe : il
désignait toujours la même chose. Un segment entre accolades le rend variable.

### A. Une variable dans l'adresse

```python
from fastapi import FastAPI, HTTPException

app = FastAPI()

CATALOGUE = {
    1: {"id": 1, "modele": "Route", "taille": "M", "prix_jour": 18.0},
    2: {"id": 2, "modele": "VTT", "taille": "L", "prix_jour": 22.0},
    12: {"id": 12, "modele": "Ville", "taille": "S", "prix_jour": 12.5},
}


@app.get("/velos/{velo_id}")
def lire_velo(velo_id: int) -> dict:
    if velo_id not in CATALOGUE:
        raise HTTPException(status_code=404, detail="Vélo inconnu")
    return CATALOGUE[velo_id]
```

Une adresse à variable se lit ainsi : le nom entre accolades devient un
paramètre de la fonction, qui doit porter exactement le même nom, et l'annotation
`int` se charge de la conversion. Mais tout ne se convertit pas : un appel à
`/velos/abc` est refusé avant même d'atteindre la fonction, et le refus est
explicite :

```json
{
  "detail": [
    {
      "type": "int_parsing",
      "loc": ["path", "velo_id"],
      "msg": "Input should be a valid integer, unable to parse string as an integer",
      "input": "abc"
    }
  ]
}
```

Le corps dit trois choses utiles : où (`loc`, ici `path` puis le nom du
paramètre), pourquoi (`msg`) et avec quoi (`input`). Votre fonction n'a pas été
appelée : il n'y avait rien à lui passer. Ce refus porte le code 422
(Unprocessable Content).

Le code 404 de la fonction est délibéré. Le choix raisonné des codes de statut
n'est pas l'objet de ce chapitre : retenez seulement qu'une route qui ne trouve
rien doit le dire, plutôt que laisser remonter une exception interne.

### B. Une adresse fixe avant une adresse à variable

Une route à variable est gourmande : elle accepte tout segment. Deux routes qui
pourraient répondre à la même adresse se départagent par l'ordre de déclaration,
le premier motif inscrit gagnant.

```python
@app.get("/velos/economiques")
def velos_economiques() -> list[dict]:
    return [velo for velo in CATALOGUE.values() if velo["prix_jour"] <= 20.0]


@app.get("/velos/{velo_id}")
def lire_velo(velo_id: int) -> dict:
    ...
```

Déclarée dans cet ordre, `/velos/economiques` répond par la première route.
Inversez les deux blocs et l'adresse tombe dans `lire_velo` : le segment
`economiques` est lu comme un identifiant, la conversion en entier échoue, et
l'appelant reçoit une 422. Le motif à variable ne "sait" pas qu'une adresse
fixe existe plus bas.

Règle pratique : les adresses fixes avant les adresses à variable, et jamais
deux fois le même motif. Deux routes identiques ne se complètent pas, la
seconde ne sert jamais.

### C. Ce que le chemin ne porte pas

Un paramètre de chemin **identifie** une chose unique. Il ne filtre pas une
liste, il ne trie pas, il ne transporte pas une fiche. Un besoin de sélection se
dit autrement, et c'est l'objet de la section suivante.

<a id="04-ii-paramètres-de-requête"></a>

## II. Paramètres de requête

### A. Après le point d'interrogation

Tout paramètre de la fonction qui n'apparaît pas dans le chemin devient un
paramètre de requête, sauf s'il s'agit d'un modèle Pydantic, qui vient du corps
(section III).

```python
@app.get("/velos")
def lister_velos(taille: str | None = None, page: int = 1) -> dict:
    return {"taille": taille, "page": page}
```

Trois appels, trois situations :

- `/velos` : aucun paramètre fourni, `taille` vaut `None` et `page` vaut `1` ;
- `/velos?taille=M` : `taille` vaut `"M"`, `page` garde sa valeur par défaut ;
- `/velos?taille=M&page=3` : les deux sont fournis, séparés par `&`.

Les valeurs arrivent sous forme de texte, parce qu'elles font partie de
l'adresse. L'annotation s'occupe de la conversion, comme pour le chemin.

### B. Un paramètre de requête peut être obligatoire

Un paramètre de requête n'est pas facultatif par nature. Ce n'est pas son
emplacement dans l'adresse qui décide, c'est sa valeur par défaut : sans défaut,
il est obligatoire.

```python
@app.get("/velos")
def lister_velos(taille: str, page: int = 1) -> dict:
    return {"taille": taille, "page": page}
```

Ici `taille` n'a pas de défaut : l'appeler sans elle rend une 422, et la
fonction n'est pas exécutée. Pour rendre un paramètre facultatif, écrivez
`taille: str | None = None` : le type accepte l'absence et le défaut la produit.

### C. Les valeurs booléennes

Un booléen dans une adresse n'a pas de forme unique, alors FastAPI en accepte
plusieurs. `?disponible=1`, `true`, `True`, `on` et `yes` donnent `True` ;
`0`, `false`, `off` et `no` donnent `False`. Les majuscules et les minuscules
sont acceptées indifféremment. Une valeur vide (`?disponible=`) ou non reconnue
(`?disponible=peut-etre`) rend une 422.

### D. Chemin ou requête : la question à se poser

| Ce que l'information désigne | Où elle va | Exemple |
| --- | --- | --- |
| une chose unique, désignée par son identité | le chemin | `/velos/12` |
| un critère de sélection sur une collection | la requête | `/velos?taille=M&page=3` |
| une fiche à créer ou à remplacer | le corps | `POST /velos` |

Le test qui tranche : si je retire ce segment de l'adresse, est-ce que je
désigne encore la même chose ? Retirer `/12` de `/velos/12` ne désigne plus un
vélo, c'est un identifiant. Retirer `?taille=M` laisse la collection des vélos
intacte, seulement plus large, c'est un filtre.

<a id="04-iii-corps-de-requête"></a>

## III. Corps de requête

### A. Un document, pas une adresse

Une adresse a une longueur limitée et reste visible dans les journaux du
serveur, des proxys et du navigateur. Une fiche complète n'y a pas sa place.
Le corps de la requête transporte un document, le plus souvent du JSON.

Les méthodes qui portent un corps sont `POST` (la plus courante), `PUT`,
`PATCH` et `DELETE`. Envoyer un corps avec `GET` a un comportement non défini
dans les spécifications : FastAPI l'accepte, mais l'interface Swagger UI ne le
documente pas et les intermédiaires réseau peuvent le perdre. On ne le fait pas.

### B. Le modèle décrit ce qui est attendu

```python
from pydantic import BaseModel


class VeloCreate(BaseModel):
    modele: str
    taille: str
    prix_jour: float


@app.post("/velos")
def creer_velo(velo: VeloCreate) -> VeloCreate:
    return velo
```

La fonction ne reçoit pas un dictionnaire, elle reçoit un objet `VeloCreate`
déjà rempli et validé : `velo.modele` existe, c'est une chaîne, et votre éditeur
le sait.

Une règle suffit pour lire le modèle : un attribut qui porte une valeur par
défaut est facultatif, les autres sont obligatoires. Le corps reçu doit donc
contenir `modele`, `taille` et `prix_jour`. S'il en manque un, ou si un type ne
convient pas, la réponse est une 422 qui indique précisément où et sur quoi la
validation a échoué, et la fonction n'est pas appelée.

Ce chapitre s'arrête à ce premier niveau. Les règles de validation fines, les
modèles d'entrée et de sortie distincts et la maîtrise de ce qui sort dans la
réponse ne sont pas traités ici.

### C. Les trois emplacements dans une même route

```python
@app.put("/velos/{velo_id}")
def remplacer_velo(velo_id: int, velo: VeloCreate, notifier: bool = False) -> dict:
    return {"velo_id": velo_id, "velo": velo, "notifier": notifier}
```

FastAPI répartit tout seul : `velo_id` porte le nom d'un paramètre du chemin, il
vient de l'adresse ; `velo` est un modèle Pydantic, il vient du corps ;
`notifier` n'est ni l'un ni l'autre, il devient un paramètre de requête. Un
appel à `PUT /velos/12?notifier=true` avec un corps JSON renseigne les trois.

C'est la règle de lecture à garder : **le nom et le type de chaque paramètre
décident de son origine**. Aucune déclaration supplémentaire n'est nécessaire,
et aucune ne doit venir contredire cette lecture.

<a id="04-iv-contraintes-de-base"></a>

## IV. Contraintes de base

Un type dit de quelle nature est une valeur. Une contrainte dit lesquelles, à
l'intérieur de cette nature, sont acceptables. FastAPI lit les deux dans la même
annotation et les recopie dans sa documentation.

### A. Sur un nombre

```python
from typing import Annotated

from fastapi import Path, Query


@app.get("/velos/{velo_id}")
def lire_velo(
    velo_id: Annotated[int, Path(ge=1, le=999, description="Identifiant du vélo")],
) -> dict:
    ...


@app.get("/velos")
def lister_velos(
    taille: str | None = None,
    page: Annotated[int, Query(ge=1, le=100)] = 1,
) -> dict:
    ...
```

`ge` et `le` bornent au sens large, `gt` et `lt` au sens strict. La contrainte
s'écrit dans l'annotation, jamais dans le corps de la fonction : c'est le cadre
qui refuse, avant l'appel.

Cette forme, dite `Annotated`, est celle que recommande la documentation actuelle
de FastAPI. Les exemples plus anciens, y compris ceux qui circulent dans les
supports, écrivent `velo_id: int = Path(ge=1)` : cela fonctionne encore, mais
`Annotated` est la forme à retenir pour du code neuf.

### B. Sur un texte

```python
@app.get("/velos")
def lister_velos(
    taille: Annotated[str | None, Query(max_length=50)] = None,
) -> dict:
    ...
```

`min_length` et `max_length` comptent les caractères. Le défaut reste `None` :
le paramètre demeure facultatif, mais s'il est fourni, il est borné.

### C. Un jeu fermé de valeurs

Pour une taille de cadre, trois valeurs existent et aucune autre. Un type
énuméré le dit mieux qu'une contrainte de longueur.

```python
from enum import StrEnum


class Taille(StrEnum):
    S = "S"
    M = "M"
    L = "L"


@app.get("/velos")
def lister_velos(taille: Taille | None = None, page: int = 1) -> dict:
    return {"taille": taille, "page": page}
```

Un membre de `StrEnum` est une chaîne : la documentation sait annoncer un type
`string`, et la liste des valeurs acceptées apparaît dans l'interface. Une
valeur hors du jeu rend une 422.

### D. Ce qu'une contrainte produit, et ce qu'elle ne produit pas

- Elle est **appliquée avant la fonction** : rien à écrire dans le corps, rien à
  oublier.
- Elle est **publiée dans le schéma** : la borne et la description se retrouvent
  dans `/docs` comme dans `/openapi.json`, donc chez le client.
- Elle **ne remplace pas une règle métier**. `ge=1` accepte l'identifiant 999
  même si aucun vélo 999 n'existe : la contrainte vérifie la forme, pas
  l'existence. C'est toute la distance entre ce que l'interface garantit et ce
  que le service doit tenir.

<a id="04-v-openapi-comme-contrat-lisible"></a>

## V. OpenAPI comme contrat lisible

### A. Un document, et trois adresses

Le document qui décrit l'API est servi à `/openapi.json` ; `/docs` et `/redoc` le
lisent. Ces trois adresses sont des réglages : les paramètres `openapi_url`,
`docs_url` et `redoc_url` de `FastAPI()` les déplacent, et la valeur `None` les
éteint. Éteindre `openapi_url` éteint du même coup les deux interfaces, qui
n'ont plus rien à lire.

Ce document suit OpenAPI 3.1.0. Ce n'est pas un format maison : c'est une norme,
ce qui explique que d'autres outils que les deux pages de lecture puissent le
consommer, y compris des générateurs de clients qui produisent un kit d'appel
dans un autre langage à partir du même document.

### B. Ce qu'on observe dans l'interface

Ouvrez `/docs`. La page liste les routes de l'application, regroupées par
étiquette. Chaque ligne porte la méthode (`GET`, `POST`) dans une pastille
colorée, l'adresse, et le résumé fourni à la déclaration. Un clic déplie
l'entrée : la description, les paramètres avec leur type et leur caractère
obligatoire, un panneau de schéma pour le corps attendu, et les réponses
documentées. Un bouton d'essai permet de remplir les champs, d'envoyer la
requête depuis la page et de lire la réponse, son code et ses en-têtes.

`/redoc` présente le même document en lecture continue : une colonne de
navigation à gauche, le détail au centre, les schémas de données à droite. Rien
n'y est modifiable, tout y est plus lisible quand on cherche une information
précise dans une API qu'on ne connaît pas.

Les deux pages lisent le même fichier. Tout ce qui manque à l'une manque à
l'autre, et tout ce qui y figure vient du code, non d'un document écrit à part.

### C. Lire le schéma plutôt que l'interface

Le document s'ouvre sur la version de la spécification suivie, puis sur un bloc
`info` qui porte le titre et la version de votre application. Le corps utile
commence à `paths`.

- Chaque clé de `paths` est une adresse, écrite telle que le routeur la produit.
- Sous une adresse, chaque clé est une méthode : `get`, `post`, `put`.
- Sous la méthode, on trouve `parameters` (nom, emplacement, type, bornes,
  description), `requestBody` pour le corps attendu, et `responses` pour les
  réponses annoncées.
- Les modèles cités par `requestBody` sont écrits une seule fois dans
  `components.schemas`, puis référencés depuis chaque route qui les utilise.

C'est ce document qu'un client lit pour savoir quoi envoyer, et c'est lui qu'on
compare à un contrat écrit d'avance.

### D. Annoter ses routes, pas les décorer

Voici les annotations qui alimentent réellement le document.

```python
from fastapi import FastAPI

app = FastAPI(
    title="Catalogue de vélos",
    description="API de démonstration du parcours Python pour les API.",
    version="0.1.0",
)


@app.get(
    "/velos/{velo_id}",
    tags=["Vélos"],
    summary="Lire la fiche d'un vélo",
    responses={404: {"description": "Aucun vélo ne porte cet identifiant"}},
)
def lire_velo(velo_id: int) -> dict:
    """Renvoie un vélo du catalogue.

    L'identifiant est celui attribué à la mise en service du vélo.
    """
    ...
```

- `title`, `description` et `version` remplissent le bloc `info` du schéma, et
  l'en-tête des deux interfaces. La version est celle de **votre** application,
  pas celle d'OpenAPI.
- `tags` regroupe les routes sous une même étiquette dans l'interface. Le
  paramètre `openapi_tags` de `FastAPI()` décrit ces étiquettes et fixe leur
  ordre d'affichage.
- `summary` donne la ligne courte affichée dans la liste. Sans résumé écrit,
  l'interface affiche le nom de la fonction mis en forme, ce que le § V.D
  mesure sur un schéma non annoté.
- La chaîne de documentation de la fonction devient la description longue,
  affichée quand l'entrée est dépliée. C'est du Markdown, il est rendu.
- `responses` documente les réponses autres que le succès.

### E. Ce que la documentation ne prouve pas

Le schéma est engendré à partir du code : il ne peut pas décrire une route qui
n'existe pas, et il ne peut pas oublier une route déclarée. C'est un progrès sur
un document écrit à la main, qui vieillit sans prévenir.

Il ne prouve pas pour autant que l'API tient ses promesses.

- Une route déclarée sans annotation apparaît, mais sans résumé écrit ni description :
  le schéma est aussi précis que ce qu'on y a mis.
- Le schéma décrit ce que la fonction **dit** rendre. Sans modèle de réponse
  déclaré, rien ne garantit que le document rendu y ressemble.
- Aucune règle métier n'y figure. `ge=1` est dans le schéma, "cet identifiant
  doit exister dans le catalogue" n'y est pas.

Une documentation décrit une intention ; seule une exécution constate un
comportement.

<a id="04-vi-organiser-un-premier-routeur"></a>

## VI. Organiser un premier routeur

### A. Un fichier ne suffit pas longtemps

Quatre routes tiennent dans `main.py`. Quarante n'y tiennent plus : on cherche,
on duplique, on oublie. FastAPI fournit un objet qui regroupe des routes par
domaine, l'équivalent des plans d'une application web classique.

### B. Un routeur par domaine

```python
# app/routers/velos.py
from fastapi import APIRouter

router = APIRouter(prefix="/velos", tags=["Vélos"])


@router.get("/")
def lister_velos(taille: str | None = None, page: int = 1) -> dict:
    return {"taille": taille, "page": page}


@router.get("/{velo_id}")
def lire_velo(velo_id: int) -> dict:
    ...
```

Un `APIRouter` s'utilise comme une application : mêmes décorateurs, mêmes
paramètres. Il accepte en plus des réglages communs, appliqués à toutes ses
routes : `prefix`, `tags`, `responses`, `dependencies`.

- `prefix` s'ajoute devant chaque chemin : le préfixe `/velos` et le chemin
  `/{velo_id}` donnent l'adresse `/velos/{velo_id}`. L'adresse finale garde la
  barre finale du chemin déclaré : `/` sous le préfixe donne `/velos/`.
- `tags` évite de répéter l'étiquette sur chaque route.
- La règle d'ordre de la section I.B vaut **à l'intérieur du routeur** : les
  chemins fixes s'écrivent avant les chemins à variable.

### C. Le fichier principal assemble

```python
# app/main.py
from fastapi import FastAPI

from app.routers import velos

app = FastAPI(title="Catalogue de vélos", version="0.1.0")
app.include_router(velos.router)
```

```text
app/
├── __init__.py
├── main.py
└── routers/
    ├── __init__.py
    └── velos.py
```

Les `__init__.py` marquent le paquet. Depuis Python 3.3 ils ne sont plus
obligatoires : les imports, relatifs compris, fonctionnent sans eux. On les garde
par convention, et pour que les outils trouvent le paquet. Le serveur de
développement se lance en visant le module qui contient l'objet `app` : ici,
`app.main:app`, depuis le dossier qui contient `app/`.

Cette arborescence est un point de départ, pas un modèle complet. La séparation
des schémas, des services et de la configuration, l'injection de dépendances,
les variables d'environnement et la base de données viennent après.

<a id="04-exercices"></a>

## Exercices

### Exercice 8 - Placer chaque information au bon endroit
Le catalogue de vélos contient les trois fiches suivantes :

| Identifiant | Modèle | Taille | Prix par jour |
| --- | --- | --- | --- |
| 1 | Route | M | 18,00 |
| 2 | VTT | L | 22,00 |
| 12 | Ville | S | 12,50 |

Quatre besoins sont exprimés :

1. lire la fiche du vélo 12 ;
2. lister les vélos d'une taille donnée, page 2 ;
3. enregistrer un nouveau vélo, décrit par son modèle, sa taille et son prix par
   jour ;
4. lire la fiche du vélo 12 en signalant, si on le demande, s'il est disponible.

Pour chacun, donnez la méthode, l'adresse complète, l'emplacement de chaque
information (chemin, requête ou corps) et la signature Python de la fonction.
Ajoutez les contraintes qui vous paraissent utiles sur la taille et sur la page,
puis répondez à deux questions :

- que rend un appel à `/velos/abc`, et pourquoi la fonction n'est-elle pas
  appelée ?
- pourquoi le besoin 4 ne se règle-t-il pas avec une adresse
  `/velos/12/disponible` ?

<details>
<summary>Corrigé - Exercice 8</summary>

| Besoin | Méthode et adresse | Chemin | Requête | Corps |
| --- | --- | --- | --- | --- |
| 1 | `GET /velos/12` | `velo_id` | aucune | aucun |
| 2 | `GET /velos?taille=M&page=2` | aucun | `taille`, `page` | aucun |
| 3 | `POST /velos` | aucun | aucun | modèle, taille, prix par jour |
| 4 | `GET /velos/12?disponible=true` | `velo_id` | `disponible` | aucun |

Les signatures correspondantes :

```python
from enum import StrEnum
from typing import Annotated

from fastapi import FastAPI, Query
from pydantic import BaseModel

app = FastAPI()


class Taille(StrEnum):
    S = "S"
    M = "M"
    L = "L"


class VeloCreate(BaseModel):
    modele: str
    taille: Taille
    prix_jour: float


@app.get("/velos/{velo_id}")
def lire_velo(velo_id: int, disponible: bool = False) -> dict:
    ...  # besoin 1 quand disponible est omis, besoin 4 quand il est fourni


@app.get("/velos")
def lister_velos(
    taille: Taille | None = None,
    page: Annotated[int, Query(ge=1)] = 1,
) -> list[dict]:
    ...  # besoin 2


@app.post("/velos")
def creer_velo(velo: VeloCreate) -> VeloCreate:
    ...  # besoin 3
```

Le besoin 1 et le besoin 4 tiennent dans la même route : un paramètre de requête
facultatif suffit à couvrir les deux, et l'adresse reste celle de la ressource.
Un seul besoin, une seule route.

**`/velos/abc`** rend une 422 avec un corps qui cite `path`, `velo_id` et la
valeur reçue. La conversion en entier échoue dans le cadre, avant l'appel : la
fonction n'a jamais de valeur à recevoir, elle n'est donc pas exécutée.

**`/velos/12/disponible`** serait une adresse qui désigne une autre chose, comme
si la disponibilité était une ressource à part entière. Elle l'est parfois, mais
pas ici : la disponibilité est un attribut de la fiche, pas une chose qu'on
consulte séparément. Une adresse de plus, c'est un contrat de plus à maintenir
et un appel de plus à faire côté client pour afficher une seule fiche.

</details>

### Exercice 9 - Le catalogue face à son contrat
Voici le contrat attendu de l'API du catalogue, écrit avant tout code.

| Méthode | Adresse | Entrées | Réponse attendue |
| --- | --- | --- | --- |
| `GET` | `/velos` | `taille` facultatif, parmi `S`, `M`, `L` ; `page` entier, au moins 1, défaut 1 | la liste des vélos |
| `GET` | `/velos/{velo_id}` | `velo_id` entier, au moins 1 | un vélo, ou une 404 |
| `POST` | `/velos` | corps portant `modele`, `taille`, `prix_jour` | le vélo enregistré |
| `GET` | `/velos/economiques` | aucune | les vélos à 20,00 par jour au plus |

1. Écrivez les quatre routes correspondantes, dans un routeur `velos` monté par
   `app/main.py`. N'ajoutez aucune annotation de documentation pour l'instant.
2. Lancez l'application et ouvrez `/openapi.json`.
3. Pour chaque ligne du contrat, retrouvez l'information dans le schéma : la clé
   de `paths`, le paramètre, son type, sa borne, le corps attendu. Notez ce qui
   manque et ce qui ne correspond pas.
4. Corrigez le code, puis rouvrez le schéma. Recommencez jusqu'à ce que les
   quatre lignes du contrat s'y lisent sans effort.
5. Ouvrez `/docs` et vérifiez que les quatre routes y apparaissent avec un
   résumé lisible.

Auto-évaluation, à cocher au fur et à mesure :

- [ ] les quatre adresses du contrat figurent dans `paths`, à la barre finale près
- [ ] chaque paramètre annonce son type et ses bornes dans le schéma
- [ ] le corps attendu est décrit par un modèle nommé
- [ ] `/velos/economiques` répond sans être capturée par `/velos/{velo_id}`
- [ ] chaque route porte un résumé écrit à la main et une étiquette
- [ ] aucune adresse du contrat ne manque, aucune adresse en trop ne subsiste

<details>
<summary>Corrigé - Exercice 9</summary>

**1. Le code, sans annotation de documentation.**

```python
# app/routers/velos.py
from enum import StrEnum

from fastapi import APIRouter, HTTPException
from pydantic import BaseModel

router = APIRouter(prefix="/velos")


class Taille(StrEnum):
    S = "S"
    M = "M"
    L = "L"


class VeloCreate(BaseModel):
    modele: str
    taille: Taille
    prix_jour: float


CATALOGUE = {
    1: {"id": 1, "modele": "Route", "taille": "M", "prix_jour": 18.0},
    2: {"id": 2, "modele": "VTT", "taille": "L", "prix_jour": 22.0},
    12: {"id": 12, "modele": "Ville", "taille": "S", "prix_jour": 12.5},
}


@router.get("/economiques")
def velos_economiques() -> list[dict]:
    return [velo for velo in CATALOGUE.values() if velo["prix_jour"] <= 20.0]


@router.get("/")
def lister_velos(taille: Taille | None = None, page: int = 1) -> list[dict]:
    return list(CATALOGUE.values())


@router.get("/{velo_id}")
def lire_velo(velo_id: int) -> dict:
    if velo_id not in CATALOGUE:
        raise HTTPException(status_code=404, detail="Vélo inconnu")
    return CATALOGUE[velo_id]


@router.post("/")
def creer_velo(velo: VeloCreate) -> VeloCreate:
    return velo
```

**2 et 3. Ce que le schéma montre, et ce qu'il ne montre pas.**

Dans `/openapi.json`, la clé `paths` liste les adresses atteignables. Chaque
entrée porte une clé par méthode, et sous cette clé les paramètres, le corps et
les réponses. Le squelette est toujours celui-ci :

```text
paths
└── "/velos/{velo_id}"
    └── "get"
        ├── "parameters"   : nom, emplacement (path, query), type, bornes
        ├── "requestBody"  : le modèle attendu, par référence
        └── "responses"    : les codes documentés
```

Après l'étape 1, le schéma est complet mais muet. Les écarts à relever, dans
l'ordre où on les rencontre :

- **`summary`** automatique : chaque opération en porte un, fabriqué par FastAPI
  à partir du nom de la fonction (`Lister Velos`, `Lire Velo`). Ce n'est pas un
  résumé, c'est le nom de votre fonction rendu au client. Le résumé qui sert se
  écrit à la main.
- **`/velos` et `/velos/`** ne sont pas la même clé. Le contrat demande `/velos` ;
  le routeur, avec un préfixe `/velos` et un chemin `/`, produit `/velos/`. Le
  schéma affiche l'adresse réellement déclarée, pas celle qu'on croit avoir
  écrite.
- **les filtres ne sont pas appliqués.** `lister_velos` accepte `taille` et
  `page`, et rend tout le catalogue. Le schéma décrit les paramètres, il ne dit
  rien de leur usage : c'est l'écart qu'aucun schéma ne révèle.
- **`taille`** est documenté comme une énumération de `S`, `M`, `L` grâce à
  `Taille`, mais **`page` n'a aucune borne** : `page: int` sans contrainte est
  documenté comme un simple entier, alors que le contrat demande au moins 1.
- **`velo_id`** n'a pas de borne non plus : le contrat veut au moins 1.
- **`/velos/economiques`** est correctement placé avant `/{velo_id}` ; le
  déplacer après la route à variable la ferait disparaître du comportement, tout
  en restant dans `paths`. Le schéma ne détecterait pas l'erreur.
- **la 404** n'apparaît pas dans `responses` : elle est rendue par le code, mais
  elle n'est pas annoncée au client.
- **le corps** de `POST` est bien décrit, par référence à un modèle de
  `components.schemas` construit à partir de `VeloCreate`.

**4. Le code corrigé.**

```python
from enum import StrEnum
from typing import Annotated

from fastapi import APIRouter, HTTPException, Path, Query
from pydantic import BaseModel

router = APIRouter(prefix="/velos", tags=["Vélos"])


class Taille(StrEnum):
    S = "S"
    M = "M"
    L = "L"


class VeloCreate(BaseModel):
    modele: str
    taille: Taille
    prix_jour: float


# CATALOGUE est inchangé, c'est celui de l'étape 1.


@router.get("/economiques", summary="Lister les vélos économiques")
def velos_economiques() -> list[dict]:
    return [velo for velo in CATALOGUE.values() if velo["prix_jour"] <= 20.0]


@router.get("/", summary="Lister le catalogue")
def lister_velos(
    taille: Taille | None = None,
    page: Annotated[int, Query(ge=1, description="Page demandée, au moins 1")] = 1,
) -> list[dict]:
    velos = list(CATALOGUE.values())
    if taille is not None:
        velos = [velo for velo in velos if velo["taille"] == taille]
    return velos


@router.get(
    "/{velo_id}",
    summary="Lire la fiche d'un vélo",
    responses={404: {"description": "Aucun vélo ne porte cet identifiant"}},
)
def lire_velo(
    velo_id: Annotated[int, Path(ge=1, description="Identifiant du vélo")],
) -> dict:
    """Renvoie un vélo du catalogue."""
    if velo_id not in CATALOGUE:
        raise HTTPException(status_code=404, detail="Vélo inconnu")
    return CATALOGUE[velo_id]


@router.post("/", summary="Enregistrer un vélo")
def creer_velo(velo: VeloCreate) -> VeloCreate:
    return velo
```

`page` reste déclarée et non utilisée : la pagination n'est pas au programme de
cet exercice. L'écart est assumé, et le schéma ne le montre toujours pas.

Reste la barre finale. La route de collection rend `/velos/`, parce que le
préfixe est commun aux quatre routes. Ici, c'est **le contrat qui s'amende** :
un préfixe partagé vaut mieux qu'une adresse exacte au caractère près. L'arbitrage
inverse se défend aussi, à condition d'être pris une fois. Ce qui ne se négocie
pas, c'est que le schéma et le contrat affichent la même adresse.

**5. La leçon de l'exercice.** Le schéma ne se compare pas à l'intention, il se
compare à un contrat écrit. Un schéma bien formé peut documenter une API qui ne
tient pas son contrat : des routes justes, sans résumé écrit, sans borne et sans
réponse d'erreur annoncée. La comparaison ligne à ligne est le seul contrôle qui
les trouve.

</details>

---

[← Chapitre précédent](03-json-et-premiere-api-fastapi.md) · [Sommaire](Readme.md) · [Chapitre suivant →](05-pydantic-validation-serialisation.md)
