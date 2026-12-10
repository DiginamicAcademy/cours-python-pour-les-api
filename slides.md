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
  th { color: #8393f0; }
  pre { background: #17151a; color: #ccc; }
  pre code, pre code.hljs, .hljs { color: inherit !important; }
  blockquote { border-left: 4px solid #67b26f; padding-left: 16px; color: inherit; opacity: 0.9; font-style: normal; }
  header { color: inherit; opacity: 0.7; font-size: 0.6em; }
  section.lead { justify-content: center; text-align: center; }
  section.lead h1 { font-size: 60px; }
  section.lead h2 { font-size: 26px; color: inherit; opacity: 0.72; font-weight: normal; }
  section.statement { justify-content: center; }
  section.statement h1 { font-size: 44px; }
  section.intercalaire { justify-content: center; text-align: center; }
  section.intercalaire h1 { font-size: 42px; }
  section.intercalaire h2 { font-size: 24px; color: inherit; opacity: 0.72; font-weight: normal; }
  section.intercalaire ul { font-size: 0.8em; text-align: left; display: inline-block; margin: 1.2em auto 0; }
  section.exercise { border-top: 10px solid #4a90d9; }
  section.correction { border-top: 10px solid #67b26f; }
  .hljs-keyword, .hljs-built_in { color: #8261f1; }
  .hljs-string { color: #298b52; }
  .hljs-number { color: #d24e45; }
  .hljs-comment { color: #717c88; }
  .hljs-title, .hljs-function { color: #9d6d0e; }
  .hljs-type, .hljs-params { color: #118797; }
paginate: true
header: "Module 3 - Python pour les API"
footer: "![height:20px](assets/Logo-diginamic-color-blk.png)"
---

<!-- _class: lead -->
<!-- _header: "" -->
<!-- _paginate: false -->

# Python pour les API

## Module 3 - Du contrat d'interface à l'API qui tourne en local

---

<!-- _class: statement -->
<!-- _header: "" -->

# Une API ne se juge pas à ce qu'elle affiche, mais à ce qu'elle promet.

Six routes, deux ressources, quatre refus. Une route qui répond n'a rien prouvé tant que personne n'a écrit ce qu'elle doit refuser, ni dans quelle forme.

---

## Ce que couvre ce module

- Lire un échange HTTP : méthode, adresse, statut, corps, et ce que chacun engage.
- Écrire des routes FastAPI, de la première route en mémoire au routeur assemblé.
- Déclarer un contrat avec Pydantic : ce qui entre est validé, ce qui sort est filtré.
- Persister avec SQLModel : modèle, session, requête, base SQLite, conteneur.

Deux ressources, six routes, quatre refus métier : le socle est le même du premier chapitre au TP.

---

## Le programme du module

| # | Chapitre | Ce qu'il traite |
| --- | --- | --- |
| 01 | Ce qu'est une API | une interface, pas un programme |
| 02 | HTTP et REST pour les API | méthode, statut, ressource |
| 03 | JSON et première API avec FastAPI | du document à la route |
| 04 | Routes, paramètres et documentation automatique | où circule chaque information |
| 05 | Pydantic : validation et sérialisation | le contrat vérifié |
| 06 | Construire un CRUD et choisir les codes HTTP | qui écrit quel code |
| 07 | Erreurs, exceptions et validation métier | deux familles de refus |

---

## Le programme du module (suite)

| # | Chapitre | Ce qu'il traite |
| --- | --- | --- |
| 08 | Modélisation relationnelle pour une API | table, clé, relation |
| 09 | SQLModel : tables, relations et sessions | du schéma au code |
| 10 | CRUD persistant et requêtes | de la mémoire à la base |
| 11 | Configuration et structure d'un projet d'API | assembler et configurer |
| 12 | Tests de base avec pytest et TestClient | prouver sans serveur |
| 13 | Rappel Docker et exécution locale | l'API dans un conteneur |

- TP-01 : l'API de réservation, de bout en bout
- Glossaire et ressources du module

---

## Une API, un fil conducteur

Le module travaille sur une seule API, celle de la réservation de salles, et ne la remplace jamais.

- Deux ressources : `salle` (nom de 1 à 60 caractères, capacité de 1 à 500) et `reservation` (salle, début, fin, demandeur, effectif, et l'unicité du couple salle et début).
- Six routes, sans préfixe : deux sur les salles, trois sur les réservations, une sur la relation.
- Quatre refus métier, une enveloppe `code` et `message` : `salle_deja_connue`, `salle_indisponible`, `capacite_depassee`, `annulation_tardive`.
- Chaque chapitre ajoute une couche, et le suivant suppose la précédente en place.

---

<!-- _class: intercalaire -->
<!-- header: "Module 3 · 01 - Ce qu'est une API" -->
<!-- _header: "" -->

# 01 - Ce qu'est une API

## Une interface qui publie ce qu'elle cache

- Un programme qui en appelle un autre
- API locale, bibliothèque et API web
- Client, serveur, ressource et représentation
- Ce qu'une API ne garantit pas

Exercices 1 et 2.

---

## Un appel, deux programmes, un contrat

- Le code appelant ne voit qu'une signature : ce qui se passe derrière ne le regarde pas, et peut changer.
- `sorted(notes)` a déjà le contrat d'une API : une entrée, une sortie, des cas d'échec. Aucun réseau, pourtant.
- Ce que le réseau ajoute : un intermédiaire qui peut échouer, ralentir, ou répondre autre chose que ce qu'on attendait.
- Une API web publie ce contrat sur une adresse ; le client n'a ni le code source, ni la base, ni le droit de savoir comment c'est fait.
- Le contrat tient en trois lignes : les entrées attendues, la sortie rendue, les cas d'échec.

> Une API est un engagement : ce qui est publié reste, ce qui n'est pas publié peut changer sans prévenir personne.

---

## Quatre mots, et ce que le client ignore

- Client : celui qui demande. Serveur : celui qui détient les données et décide.
- Ressource : ce dont on parle, désignée par un nom stable, `salle` et `reservation` ici.
- Représentation : la forme envoyée de cette ressource, un document JSON dans ce module.
- Le client sait ce qu'il a demandé et ce qu'il a reçu ; il ignore comment le serveur l'a trouvé. C'est exactement ce qui laisse le serveur libre de changer.
- Une API web n'est pas un site : elle ne rend pas de page, elle rend des données, et son client est un programme.
- Ce qu'elle ne garantit pas : que le client fasse bon usage du contrat, ni que la ressource existe.

---

<!-- _class: exercise -->

## Exercices du chapitre 01

Énoncés et corrigés : [exercices 1 et 2](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/01-ce-qu-est-une-api.md#01-exercices).

- 1\. Trois interfaces, trois contrats : les entrées, la sortie, les cas d'échec, et ce que votre code peut corriger.
- 2\. Les quatre étapes d'un échange, ce que le client sait à chacune, et une représentation possible de la réponse.

---

<!-- _class: intercalaire -->
<!-- header: "Module 3 · 02 - HTTP et REST pour les API" -->
<!-- _header: "" -->

# 02 - HTTP et REST pour les API

## Ce qu'une requête demande, ce qu'une réponse engage

- Requête et réponse
- Méthodes et idempotence
- Familles de codes de statut
- Ressources, collections et conventions REST

Exercices 3 à 5.

---

## Une requête, une réponse, et rien d'autre

```http
GET /livres/42 HTTP/1.1
Host: api.mediatheque.example
Accept: application/json
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id": 42, "titre": "Les Villes invisibles", "disponible": false}
```

- La ligne de requête porte la méthode, l'adresse et la version ; puis les en-têtes, puis un corps facultatif.
- `Host` et `Accept` sont écrits par le client ; `Content-Type` par celui qui émet le corps, donc le client en entrée et le serveur en sortie.
- `Location` n'est écrit que par le serveur : c'est lui qui a attribué l'identifiant, le client ne pouvait pas le connaître.
- Le code de statut est le seul élément que tout client interprète, y compris celui qui n'a pas été écrit pour votre API.

---

## Cinq méthodes, et deux adjectifs

| Méthode | Intention | Sûre | Idempotente |
| --- | --- | --- | --- |
| `GET` | lire | oui | oui |
| `POST` | créer | non | non |
| `PUT` | remplacer | non | oui |
| `PATCH` | modifier | non | non |
| `DELETE` | supprimer | non | oui |

- Sûre : la requête ne modifie rien côté serveur. Idempotente : rejouée, elle laisse le serveur dans le même état.
- Ce n'est pas une nuance de style : après une coupure réseau, un client peut rejouer une requête idempotente, et doit vérifier avant de rejouer les autres.
- Une ressource est un nom, pas un verbe : `POST /livres/42/supprimer` se réécrit `DELETE /livres/42`.
- Un second `DELETE` rend `404` et laisse le serveur dans le même état : l'erreur ne défait pas l'idempotence.

---

## Cinq classes, et les codes qu'on écrit

- Le premier chiffre donne la classe, les deux suivants précisent le cas : `417` dit déjà que la requête est en cause, même sans connaître son nom.
- `2xx` succès : `200` avec un corps, `201` avec `Location`, `204` sans aucun corps.
- `4xx` la requête est en cause, `5xx` le serveur : la frontière dit qui doit agir, pas à quel point c'est grave.
- `400` n'est jamais produit par le cadre : soit une valeur ne respecte pas le schéma et c'est `422`, soit votre code lève explicitement.
- `409` : la demande est bien formée, c'est l'état actuel du serveur qui la refuse.
- Renvoyer `500` pour un identifiant mal formé envoie l'exploitation chercher une panne qui n'existe pas.

---

## Ressource, collection, état

- Une collection se nomme au pluriel (`/salles`), un élément par son identifiant (`/salles/12`).
- Une relation se lit comme une sous-collection : `/salles/12/reservations`.
- Pas de verbe dans le chemin, pas d'extension à la fin : le format se négocie par `Accept`.
- Sans état : chaque requête porte ce qu'il faut pour être traitée, et le serveur ne se souvient pas de la précédente.
- Un cache en mémoire du serveur est un état partagé : deux instances, et deux clients voient deux réponses différentes.
- La convention se choisit une fois et se relit dix fois. C'est le client qui gagne, pas le serveur.
- REST n'est pas un protocole mais un style d'architecture : ses contraintes disent ce qu'une API gagne à respecter, et le sans état en fait partie.

---

<!-- _class: exercise -->

## Exercices du chapitre 02

Énoncés et corrigés : [exercices 3 à 5](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/02-http-et-rest.md#02-exercices).

- 3\. Trois échanges de la médiathèque : qui écrit chaque en-tête, et ce qu'on peut rejouer après une coupure.
- 4\. Six intentions, six erreurs : corriger la méthode, l'adresse ou le code, et justifier en une phrase.
- 5\. Le tableau des routes d'une médiathèque, avec idempotence, rejeu, et les routes volontairement écartées.

---

<!-- _class: intercalaire -->
<!-- header: "Module 3 · 03 - JSON et première API avec FastAPI" -->
<!-- _header: "" -->

# 03 - JSON et première API avec FastAPI

## Un format strict, un cadre qui documente

- Types JSON et correspondance avec Python
- Créer une application et déclarer une route
- Lire la documentation automatique
- Lancer le serveur de développement

Exercices 6 et 7.

---

## Six types, et trois écritures refusées

| Type JSON | Exemple | Type Python après lecture |
| --- | --- | --- |
| objet | `{"id": 42}` | `dict`, dont les clés sont toujours des chaînes |
| tableau | `[12, 17]` | `list` |
| chaîne | `"Café"` | `str` |
| nombre | `12`, `12.5` | `int` si l'écriture est entière, `float` sinon |
| booléen | `true`, `false` | `bool` |
| null | `null` | `None` |

- Trois écritures que JSON refuse et que Python tolère : la virgule finale, le commentaire, et les guillemets simples.
- Aucun type date, aucun type binaire : une date voyage en chaîne ISO 8601, et c'est votre code qui la convertit dans les deux sens.
- Un nombre JSON n'a ni entier ni flottant dans la norme : l'implémentation choisit. Pour de l'argent, on transporte des centimes entiers.

---

## Un fichier, un serveur, deux adresses

```python
from fastapi import FastAPI

app = FastAPI()

SALLES = [{"id": 1, "nom": "Atlantique", "capacite": 12}]


@app.get("/salles")
def lister_salles() -> list[dict]:
    return SALLES
```

- `app` est l'objet que le serveur sert, et uvicorn le désigne par `module:app`.
- Le décorateur attache une fonction à un couple méthode et adresse, et rien d'autre.
- L'annotation de retour ne change pas la réponse : elle change la documentation de la réponse.
- `/docs` se remplit seule, `/openapi.json` est le même contrat en JSON lisible par une machine.
- Une route sans annotation de retour reste documentée comme rendant n'importe quoi.

---

## La documentation est un livrable

- `/openapi.json` est le document que les clients génèrent, comparent et versionnent ; `/docs` en est une interface d'essai.
- Ce qu'affiche `/docs` vient du code : un paramètre non déclaré n'y figure pas, un code non déclaré non plus.
- Un paramètre déclaré `int` y figure comme entier ; le client n'a pas à deviner la forme de la chaîne.
- Un schéma faux ne casse pas votre application : il casse le client qui s'y fie, et il casse plus tard.
- Un contrat qu'on peut essayer se discute moins qu'un contrat qu'on raconte.

---

<!-- _class: exercise -->

## Exercices du chapitre 03

Énoncés et corrigés : [exercices 6 et 7](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/03-json-et-premiere-api-fastapi.md#03-exercices).

- 6\. Un document JSON à traduire en valeurs Python annotées, puis deux erreurs de syntaxe à nommer et corriger.
- 7\. Deux routes de lecture à mettre en service, puis le serveur lancé et la documentation interrogée.

---

## Ce que ce bloc a posé

- Une API se lit comme un contrat : entrées, sortie, cas d'échec.
- Un échange HTTP a trois parties, et le code de statut suffit à décider qui doit agir.
- JSON n'a que six types ; ce qui n'y est pas se transporte autrement.
- FastAPI attache une fonction à un couple méthode et adresse, et documente ce que vous déclarez, pas ce que vous faites.

---

<!-- _class: intercalaire -->
<!-- header: "Module 3 · 04 - Routes, paramètres et documentation automatique" -->
<!-- _header: "" -->

# 04 - Routes, paramètres et documentation automatique

## Où circule chaque information

- Paramètres de chemin et de requête
- Corps de requête
- Contraintes de base
- OpenAPI comme contrat lisible

Exercices 8 et 9.

---

## Chemin, requête, corps : trois endroits, trois rôles

| Endroit | Ce qu'il désigne | Exemple |
| --- | --- | --- |
| chemin | l'identité de la ressource | `/salles/12` |
| requête | ce qui filtre, trie ou pagine | `/salles?capacite_min=10&page=2` |
| corps | ce qu'on crée ou modifie | `{"nom": "Atelier", "capacite": 8}` |

- Le chemin désigne, la requête raffine, le corps transporte : un identifiant dans le corps d'une création serait un identifiant choisi par le client.
- Une information placée au mauvais endroit se paie en incohérence : deux façons de désigner la même salle, et deux codes d'erreur pour la même absence.
- Le cadre décide de l'emplacement d'après la déclaration : paramètre présent dans l'adresse, paramètre simple, ou modèle de corps.
- Une adresse qui porte un verbe se corrige en déplaçant l'intention dans la méthode.

---

## Borner avant de traiter

```python
from typing import Annotated
from fastapi import FastAPI, Query

app = FastAPI()


@app.get("/salles")
def lister_salles(
    capacite_min: Annotated[int | None, Query(ge=1)] = None,
    page: Annotated[int, Query(ge=1)] = 1,
) -> list[dict]:
    ...
```

- `ge`, `gt`, `le`, `lt`, `max_length` sont vérifiés avant votre fonction : le refus sort en `422`, avec le chemin du champ.
- Une borne écrite dans la déclaration est une ligne de contrat ; une borne vérifiée dans le corps de la fonction est une ligne de code que quelqu'un oubliera.
- Le défaut dit ce que vaut l'absence : `page` sans valeur vaut 1, `capacite_min` sans valeur ne filtre pas.
- Une valeur hors bornes rend `422` et non `400` : la forme est bonne, la valeur ne l'est pas.

---

## Le schéma plutôt que l'interface

- `/openapi.json` est le document ; `/docs` en est une lecture graphique, et elle ne montre que ce que le schéma contient.
- Chaque route y entre avec ses paramètres, leurs bornes, leurs types, et les réponses que vous déclarez.
- Un `404` levé sans être déclaré n'apparaît nulle part : la route reste documentée comme rendant toujours `200`.
- Annoncer ses réponses dans le décorateur est ce qui rend la documentation utilisable par quelqu'un qui ne lira pas votre code.
- Un schéma juste se relit dans un diff ; une interface graphique ne se relit pas.

---

## Un routeur par domaine

```python
from fastapi import APIRouter

routeur = APIRouter(prefix="/salles", tags=["salles"])


@routeur.get("")
def lister() -> list[dict]:
    ...


# app/main.py
app.include_router(routeur)
```

- Un routeur regroupe des routes, et le fichier principal les monte : il assemble au lieu de tout contenir.
- Un préfixe posé ici décale toutes les adresses du routeur : le contrat se lit alors à deux endroits.
- Un routeur déclaré et jamais monté n'existe pas, et aucune erreur ne le signale.
- Les étiquettes ne changent rien à la réponse, seulement le classement dans la documentation.

---

<!-- _class: exercise -->

## Exercices du chapitre 04

Énoncés et corrigés : [exercices 8 et 9](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/04-routes-parametres-et-documentation.md#04-exercices).

- 8\. Quatre besoins, quatre routes : la méthode, l'adresse complète, l'emplacement de chaque information et la signature.
- 9\. Quatre routes dans un routeur `salles`, et le contrat à retrouver dans le schéma, en corrigeant jusqu'à ce qu'il s'y lise.

---

<!-- _class: intercalaire -->
<!-- header: "Module 3 · 05 - Pydantic : validation et sérialisation" -->
<!-- _header: "" -->

# 05 - Pydantic : validation et sérialisation

## Le contrat, vérifié des deux côtés

- Modèle de données et annotations
- Validation des champs
- Valeurs par défaut et optionalité
- `response_model` et exposition minimale

Exercices 10 et 11.

---

## Instancier, c'est valider

```python
from pydantic import BaseModel, Field


class SalleCreate(BaseModel):
    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1, le=500)
```

- Construire un modèle, c'est le valider : `SalleCreate(nom="", capacite=0)` lève avant que la route s'exécute.
- Une annotation sans contrainte n'interdit que le mauvais type : `nom: str` accepte la chaîne vide.
- Le refus sort en `422` avec le chemin du champ, `["body", "nom"]` pour un corps, `["path", "salle_id"]` pour un paramètre d'adresse.
- Le type se convertit quand la conversion est sûre : `"8"` devient `8` sur un champ entier, `"huit"` est refusé.
- Un corps absent n'est pas un corps vide : les deux rendent `422`, mais l'un nomme chaque champ manquant, l'autre nomme le corps.

---

## Trois déclarations qu'on confond

| Déclaration | Ce que vaut l'absence | Ce que cela promet |
| --- | --- | --- |
| `nom: str` | champ obligatoire | la clé doit être là |
| `capacite: int = 8` | 8 | la clé peut manquer |
| `fin: datetime \| None = None` | `None` | la valeur peut être nulle |

- Obligatoire, valeur par défaut, nullable : trois déclarations, trois contrats différents, et un client qui les confond envoie trois choses différentes.
- `int | None = None` accepte `null` ; `int = 0` le refuse et rend `422`.
- Une valeur par défaut est une décision de contrat : elle dit ce que vaut l'absence, pas ce que vaut zéro.
- Changer un défaut change la signification des requêtes déjà écrites, sans changer leur forme.

---

## Deux modèles pour une table

```python
class SalleRead(BaseModel):
    id: int
    nom: str
    capacite: int


@app.post("/salles", response_model=SalleRead, status_code=201)
def creer_salle(corps: SalleCreate) -> SalleRead:
    return SalleRead(id=1, **corps.model_dump())
```

- `response_model` documente, valide et filtre : un champ que le modèle de sortie ne déclare pas ne sort pas.
- Le filtre agit à la sérialisation : une colonne ajoutée demain ne fuit pas tant que le modèle de sortie ne la déclare pas.
- Un modèle d'entrée ne reprend pas la table : l'identifiant vient du serveur, jamais du corps.
- Deux modèles pour une table sont deux contrats, et c'est voulu : ce qui entre et ce qui sort n'ont pas les mêmes règles.

---

<!-- _class: exercise -->

## Exercices du chapitre 05

Énoncés et corrigés : [exercices 10 et 11](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/05-pydantic-validation-serialisation.md#05-exercices).

- 10\. Un corps permissif transformé en contrat validé : la route cesse d'accepter n'importe quel dictionnaire.
- 11\. Une route de lecture qui rend le stock tel quel, et le modèle de sortie qui garantit la forme de ce qui part.

---

<!-- _class: intercalaire -->
<!-- header: "Module 3 · 06 - Construire un CRUD et choisir les codes HTTP" -->
<!-- _header: "" -->

# 06 - Construire un CRUD et choisir les codes HTTP

## Qui écrit quel code

- Créer, lire, modifier, supprimer
- Ressource unique et collection
- Les codes de succès et de refus
- Identifiants et emplacement

Exercices 12 à 14.

---

## Quatre intentions, et parfois moins

| Intention | Méthode | Adresse | Succès |
| --- | --- | --- | --- |
| lire une collection | `GET` | `/salles` | `200` |
| lire un élément | `GET` | `/salles/12` | `200` |
| créer | `POST` | `/salles` | `201` avec `Location` |
| remplacer | `PUT` | `/salles/12` | `200` |
| modifier | `PATCH` | `/salles/12` | `200` |
| supprimer | `DELETE` | `/salles/12` | `204` |

- Le CRUD, créer, lire, modifier et supprimer, n'est pas quatre routes obligatoires : c'est quatre intentions, et une ressource a le droit d'en refuser une.
- Une réservation ne se modifie pas : elle s'annule et se refait. C'est une décision de contrat, pas un oubli.
- La collection et l'élément sont deux adresses, deux codes et deux corps : les confondre produit une route qui ne sait pas ce qu'elle rend.

---

## Trois succès, trois situations

- `200 OK` : lecture, remplacement, modification ; le corps porte la ressource ou la collection.
- `201 Created` : une ressource existe désormais à une adresse que je vous indique, d'où l'en-tête `Location`.
- `204 No Content` : le travail est fait et il n'y a rien à dire ; le protocole interdit un corps.
- Une suppression qui répond `200` avec la ressource n'est pas fausse, mais elle oblige le client à lire un corps dont il n'a rien à faire.
- Le code se déclare sur le décorateur, et une `204` se rend avec une réponse vide, sans quoi le cadre ajoute un corps que le protocole refuse.

---

## Quatre refus, quatre responsabilités

| Code | Produit par | Déclencheur | Ce que le client doit faire |
| --- | --- | --- | --- |
| `404` | vous, par exception | l'identifiant ne désigne rien | changer d'adresse, ou créer |
| `422` | le cadre, automatiquement | corps ou paramètre non conforme | corriger ce qu'il envoie |
| `409` | vous, par exception | l'état du serveur s'oppose | changer les données |
| `400` | vous, à la main | aucun déclencheur dans ce module | corriger la demande |

- Un `404` que vous oubliez de lever ne sortira jamais : le cadre rendra `200` et un corps vide.
- Un `422` que vous lèveriez vous-même ne se déclencherait pas sur une donnée invalide : la validation passe avant votre fonction.
- `GET /salles/abc` rend `422`, pas `404` : l'adresse désigne bien quelque chose, mais la valeur n'est pas un entier.
- `500` n'est pas un refus, c'est un refus oublié quelque part.

---

## L'identifiant et l'adresse naissent côté serveur

- Un identifiant fourni par le client serait une donnée à vérifier à chaque appel : deux clients peuvent proposer le même.
- Une création refusée ne consomme pas d'identifiant ; un identifiant supprimé n'est pas réutilisé.
- `Location` porte l'adresse de la ressource créée, en en-tête : le client enchaîne sans deviner.
- L'identifiant ne se met pas dans le corps d'une création ; il se lit dans la réponse, et dans `Location`.
- Un compteur en mémoire suffit à isoler le contrat, et il ne survit pas au redémarrage : c'est le chapitre 10 qui le remplace.

---

<!-- _class: exercise -->

## Exercices du chapitre 06

Énoncés et corrigés : [exercices 12 à 14](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/06-crud-et-codes-http.md#06-exercices).

- 12\. Les deux routes de lecture, leurs codes, et ce que rend la collection quand le stockage est vide.
- 13\. Les quatre routes d'écriture, le statut de chaque issue, et celle qui rend un corps vide.
- 14\. Onze requêtes dans l'ordre : le statut, le corps rendu et l'état du stockage après l'appel.

---

## Ce que ce bloc a installé

- Le contrat d'une ressource se compose de trois succès et de quatre refus, et chacun a un auteur.
- Le code de statut dit qui doit agir, jamais à quel point c'est grave.
- Le modèle d'entrée valide ce qui arrive, le modèle de sortie garantit ce qui part.
- L'identifiant et l'adresse naissent côté serveur, et circulent dans deux endroits différents.

---

<!-- _class: intercalaire -->
<!-- header: "Module 3 · 07 - Erreurs, exceptions et validation métier" -->
<!-- _header: "" -->

# 07 - Erreurs, exceptions et validation métier

## Deux familles de refus, une seule enveloppe

- Erreur de validation et erreur métier
- Exceptions métier dédiées
- Corps d'erreur stable et non bavard
- Journalisation minimale côté serveur

Exercices 15 et 16.

---

## Qui décide du refus

| Famille | Ce qui est faux | Qui décide | Code |
| --- | --- | --- | --- |
| validation | la forme ou la valeur reçue | le modèle d'entrée | `422` |
| métier | l'état actuel du serveur | votre code | `409` |
| absence | l'adresse ne désigne rien | votre code | `404` |
| bug | rien n'était prévu | le cadre | `500` |

- Le modèle d'entrée ne peut pas deviner que la salle est déjà prise : cette information n'est pas dans la requête.
- Un refus métier rendu en `422` apprend au client à corriger sa requête, et il ne peut pas.
- La distinction n'est pas de la nuance : elle change ce que le client peut faire ensuite, et ce qu'il a le droit d'ignorer.
- L'absence n'appartient à aucune des deux familles : elle ne dit rien de la demande, sinon qu'elle vise à côté.

---

## Une exception qui porte son code et son message

```python
class RefusMetier(Exception):
    def __init__(self, statut: int, code: str, message: str) -> None:
        super().__init__(message)
        self.statut = statut
        self.code = code
        self.message = message


raise RefusMetier(409, "salle_indisponible", "La salle Atelier est déjà réservée.")
```

- L'exception sépare la décision de la forme : la route lève, le gestionnaire rend.
- Le code voyage avec l'exception ; c'est sur lui qu'un client programme, pas sur le message.
- Un message se reformule sans rien casser ; un code se change une fois, et tous les clients cassent.
- Une exception métier qui hérite d'une exception technique se rattrape par erreur : elle doit se distinguer.

---

## Une seule enveloppe, et rien de bavard

```json
{
  "code": "salle_indisponible",
  "message": "La salle Atelier est déjà réservée sur cette plage."
}
```

- Deux formes de corps obligent le client à deux traitements pour une même question, et l'une des deux cassera en production.
- La sortie est d'aligner le `422` du cadre sur la même enveloppe, par un gestionnaire de validation : `code`, `message`, et `details` quand plusieurs champs sont en cause.
- Le corps d'erreur ne contient jamais une trace d'exécution, un message du moteur de base, un nom de table, ni un jeton : cela renseigne un attaquant et n'aide pas un client.
- Une exception à l'enveloppe, une seule : l'absence garde `detail`, parce qu'une adresse qui ne mène nulle part n'est pas un refus du domaine.

---

<!-- _class: exercise -->

## Exercices du chapitre 07

Énoncés et corrigés : [exercices 15 et 16](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/07-erreurs-validation-metier.md#07-exercices).

- 15\. Trois règles de gestion, trois créations tentées, et l'exception qui porte chaque refus.
- 16\. Six situations à trier : le statut, la famille, et qui décide.

---

<!-- _class: intercalaire -->
<!-- header: "Module 3 · 08 - Modélisation relationnelle pour une API" -->
<!-- _header: "" -->

# 08 - Modélisation relationnelle pour une API

## Ce qu'une colonne déclare

- Table, ligne, colonne et type
- Clé primaire et clé étrangère
- Un-à-plusieurs et plusieurs-à-plusieurs
- Contraintes et nullabilité

Exercices 17 et 18.

---

## Une colonne déclare plus qu'un type

- Une table est un ensemble de lignes de même forme ; une colonne est une promesse tenue pour chaque ligne.
- Le type borne les valeurs possibles ; la contrainte les borne davantage : un nom de 1 à 60 caractères, une capacité de 1 à 500.
- `NOT NULL` dit que l'absence n'est pas une valeur de ce domaine ; il ne dit pas que la valeur est bonne.
- Une colonne ajoutée après coup n'est pas gratuite : les lignes existantes ont une valeur, ou n'en ont pas.
- Une base qui accepte tout ce que l'API refuse fait de l'API la seule gardienne de ses règles, et la deuxième porte d'entrée les contourne.

---

## Deux clés, deux rôles

- La clé primaire identifie une ligne : unique, non nulle, et stable dans le temps.
- La clé étrangère pointe une ligne d'une autre table ; elle empêche une réservation de viser une salle qui n'existe pas.
- L'action de suppression décide du sort des enfants : `RESTRICT` refuse, `CASCADE` emporte, `SET NULL` détache.
- `RESTRICT` sur la salle garde l'historique : supprimer une salle qui porte des réservations n'est pas une opération de nettoyage.
- Une clé étrangère se joint à chaque lecture : sans index, chaque jointure relit la table visée.

---

## Trois relations qu'on confond

| Relation | Exemple | Où va la clé |
| --- | --- | --- |
| un-à-plusieurs | une salle, ses réservations | du côté du plusieurs |
| plusieurs-à-plusieurs | un livre, ses étiquettes | dans une table d'association |
| un-à-un | une réservation, son annulation | d'un côté, avec une contrainte d'unicité |

- Une relation plusieurs-à-plusieurs sans table d'association duplique la même étiquette autant de fois qu'il y a de livres.
- La table d'association porte deux clés étrangères, et fait souvent de leur couple sa clé primaire : la même paire ne peut pas exister deux fois.
- Le sens de lecture se vérifie dans les deux sens : ce qu'on lit d'une salle, et ce qu'on lit d'une réservation.
- Une relation déclarée d'un seul côté rend le code asymétrique, et la première jointure inverse se paie en code.

---

## `NULL` n'est pas une valeur

- `NULL` dit l'absence, pas zéro ni la chaîne vide : `0` et `""` sont des valeurs, et se comparent.
- `NULL = NULL` n'est pas vrai : toute comparaison avec `NULL` rend inconnu, et une ligne inconnue n'est pas rendue.
- La nullabilité se décide au schéma, colonne par colonne : ajoutée après coup, elle laisse des lignes sans réponse.
- Une colonne facultative dans la base et obligatoire dans le modèle d'entrée est une incohérence qui se paie à la première écriture.
- Une colonne facultative dans l'entrée et obligatoire en base oblige à décider qui comble le vide, et ce n'est pas la base.

---

<!-- _class: exercise -->

## Exercices du chapitre 08

Énoncés et corrigés : [exercices 17 et 18](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/08-modelisation-relationnelle.md#08-exercices).

- 17\. Trois tables à modéliser : colonnes et types, clé primaire, clés étrangères avec l'action de suppression et sa raison.
- 18\. Le modèle confronté à trois requêtes métier, dont une que le modèle ne peut pas rendre.

---

<!-- _class: intercalaire -->
<!-- header: "Module 3 · 09 - SQLModel : tables, relations et sessions" -->
<!-- _header: "" -->

# 09 - SQLModel : tables, relations et sessions

## Du schéma au code, et ce que le code ajoute

- Modèle de table et modèle de données
- Moteur et session
- Relations et clés étrangères
- Cycle de vie d'une session

Exercices 19 et 20.

---

## `table=True` change la nature du modèle

```python
from sqlmodel import Field, Relationship, SQLModel


class Salle(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1, le=500)
    reservations: list["Reservation"] = Relationship(back_populates="salle")
```

- Sans `table=True`, un modèle reste un modèle de données : il valide, il ne crée aucune table.
- `id: int | None` accepte l'absence avant l'écriture, parce que c'est la base qui attribue la valeur.
- Les contraintes du modèle de table se recopient dans le schéma : c'est ce qui fait refuser une ligne par la base, et plus seulement par l'API.
- Un modèle de table et un modèle de données peuvent partager leurs champs sans partager leur rôle ; les fusionner fige le contrat sur la table.

---

## Moteur, session, et rien entre les deux

```python
from sqlmodel import Session, create_engine

engine = create_engine(
    DATABASE_URL,
    echo=False,
    connect_args={"check_same_thread": False},
)

with Session(engine) as session:
    session.add(salle)
    session.commit()
```

- `create_engine` prépare un pool sans se connecter : la connexion s'ouvre au premier usage, pas à l'import.
- La session est l'unité de travail : elle suit les objets, accumule les modifications et les écrit au `commit`.
- `check_same_thread` est propre à SQLite, qui refuse par défaut qu'une connexion change de fil d'exécution.
- Deux sessions sur la même ligne ne partagent rien : la seconde voit ce que la première a validé, pas ce qu'elle prépare.

---

## Le `with` ne commit pas

- `add` place l'objet en attente : rien n'est envoyé à la base, et l'identifiant reste vide.
- `flush` envoie le SQL sans valider la transaction : c'est là que la base attribue l'identifiant, et qu'il devient lisible.
- `commit` valide et expire les objets ; `rollback` abandonne ce qui est en attente depuis le dernier `commit`.
- Sortir du `with` sans `commit` équivaut à un abandon : les modifications en attente sont perdues, sans message.
- `rollback` défait le travail de la base, pas celui de la mémoire : l'objet garde l'identifiant qu'il a reçu alors que la ligne n'existe plus.
- Après une erreur d'intégrité, la session reste dans un état invalide tant qu'on ne l'a pas remise à zéro.

---

## La relation ne crée pas la colonne

- `Relationship` ne crée aucune colonne : c'est la clé étrangère qui la crée, et `back_populates` qui relie les deux sens.
- Une relation plusieurs-à-plusieurs passe par une table de liaison déclarée en `link_model` ; sa clé primaire est le couple.
- Après un `commit`, les valeurs chargées sont expirées : y accéder à nouveau déclenche une lecture, si la session est encore ouverte.
- Un objet lu hors de sa session est détaché : ses relations ne se chargent plus, et l'accès lève.
- Déclarer la relation et oublier la clé étrangère donne du code qui se lit bien et une base qui n'a aucune contrainte.

---

<!-- _class: exercise -->

## Exercices du chapitre 09

Énoncés et corrigés : [exercices 19 et 20](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/09-sqlmodel-tables-relations.md#09-exercices).

- 19\. Le schéma de la médiathèque en SQLModel, relations dans les deux sens, et deux refus à provoquer.
- 20\. Étiquettes et table de liaison, puis quatre affirmations sur `flush`, `rollback` et `commit` à trancher sur la sortie.

---

<!-- _class: intercalaire -->
<!-- header: "Module 3 · 10 - CRUD persistant et requêtes" -->
<!-- _header: "" -->

# 10 - CRUD persistant et requêtes

## De la mémoire à la table, ce qui ne change pas

- Remplacer le stockage mémoire
- Créer et lire
- Filtres, tri et pagination
- Gérer les doublons et les absences

Exercices 21 et 22.

---

## Une session par requête, injectée

```python
def get_session() -> Iterator[Session]:
    with Session(engine) as session:
        yield session


SessionDep = Annotated[Session, Depends(get_session)]


@app.get("/salles")
def lister_salles(session: SessionDep) -> list[SalleRead]:
    return session.exec(select(Salle)).all()
```

- La dépendance ouvre une session pour la durée d'une requête, et la ferme même si la route lève.
- Le `yield` sépare ce qui s'exécute avant la route de ce qui s'exécute après : c'est là que la session se ferme.
- Une session partagée entre requêtes fait voir à l'un ce que l'autre n'a pas encore validé.
- La route ne connaît pas le moteur : elle reçoit une session, et c'est ce qui rend la substitution possible au chapitre 12.

---

## `first`, `one`, `one_or_none`

- `first()` rend le premier résultat ou rien : il ne dit jamais que plusieurs lignes correspondaient.
- `one()` rend l'unique résultat, et lève si aucune ligne ne correspond ou si plusieurs le font : la forme vérifie l'unicité.
- `one_or_none()` distingue l'absence de l'ambiguïté, et laisse le code décider quoi en faire.
- Une recherche par identifiant qui rend deux lignes signale un schéma faux, pas une requête à corriger.
- `all()` rend une liste, vide si rien ne correspond : une liste vide est une réponse valide, pas une erreur.

---

## Filtrer, trier, paginer, répondre vide

- Un filtre absent ne filtre pas : il ne se traduit pas par une borne arbitraire choisie dans le code.
- La pagination a deux nombres, et l'un des deux se borne : une page au moins 1, une taille entre 1 et 100.
- Le tri se choisit dans une liste fermée de colonnes : un nom de colonne reçu du client est une requête à composer, donc une injection.
- Une collection vide rend `200` avec une liste vide : `404` dit que l'adresse ne désigne rien, pas que le résultat est vide.
- Le total et le nombre d'éléments rendus sont deux informations différentes ; une pagination qui ne donne que le second laisse le client deviner s'il doit demander la suite.

---

## Quatre refus, une enveloppe

| Situation | Code | Corps |
| --- | --- | --- |
| la salle est déjà connue | `409` | `salle_deja_connue` |
| la plage chevauche une réservation de la salle | `409` | `salle_indisponible` |
| l'effectif dépasse la capacité de la salle | `409` | `capacite_depassee` |
| l'annulation vise une réservation dont le début est passé | `409` | `annulation_tardive` |
| le corps de la requête est invalide | `422` | `validation` |

- Les quatre refus métier du socle ne partagent pas le même code de statut, mais partagent la même enveloppe.
- Un doublon détecté par la base remonte en erreur d'intégrité : c'est à la route de la traduire en refus, pas au client de lire une trace.
- Le contrôle en mémoire avant l'écriture perd la course entre deux requêtes simultanées ; la contrainte de la base ne la perd pas.
- Un code de refus se documente : le client programme dessus, et un refus non annoncé est un refus qu'il découvrira en production.

---

## `where()` est paramétré, et l'ORM cache des requêtes

```python
# La forme à ne jamais écrire : la valeur devient de la syntaxe
session.exec(text(f"SELECT * FROM reservation WHERE demandeur = '{demandeur}'"))

# La seule forme correcte : la valeur voyage comme paramètre lié
session.exec(select(Reservation).where(Reservation.demandeur == demandeur))
```

- Avec la première ligne, une valeur comme `Camille' OR '1'='1` change le sens de la requête ; avec la seconde, elle est comparée telle quelle et ne trouve rien.
- Le tri suit la même règle : une colonne reçue du client se traduit depuis une liste fermée, jamais depuis son nom.
- Le chargement différé coûte une requête par objet : cent réservations lues, cent une requêtes.
- Charger la relation en une requête de plus fait cesser le coût de dépendre du volume.

---

<!-- _class: exercise -->

## Exercices du chapitre 10

Énoncés et corrigés : [exercices 21 et 22](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/10-crud-persistant-requetes.md#10-exercices).

- 21\. Le CRUD de réservation porté de la mémoire à SQLModel, clé étrangère comprise.
- 22\. Un script qui interroge l'API : ce que chaque statut et chaque corps apprennent sur la route qui a répondu.

---

## Ce que ce bloc a livré

- Une session par requête, ouverte par une dépendance et fermée même en cas d'échec.
- Le `commit` écrit, le `rollback` abandonne, et seul un `commit` fait exister la ligne.
- Quatre refus métier, une enveloppe, et un doublon que la base détecte mieux que le code.
- Une requête paramétrée ne laisse aucune valeur devenir de la syntaxe.

---

<!-- _class: intercalaire -->
<!-- header: "Module 3 · 11 - Configuration et structure d'un projet d'API" -->
<!-- _header: "" -->

# 11 - Configuration et structure d'un projet d'API

## Assembler sans se connecter

- Arborescence minimale
- Routeurs, schémas, modèles et services
- Configuration par variables d'environnement
- Éviter les effets de bord à l'import

Exercices 23 et 24.

---

## Une arborescence, une responsabilité par dossier

- Le fichier principal assemble : il monte les routeurs et ne contient aucune requête.
- Les routes reçoivent et rendent ; les schémas déclarent les contrats d'entrée et de sortie ; les modèles portent les tables.
- La base garde le moteur, la session et l'initialisation du schéma : trois choses qu'on remplace ensemble.
- Une requête écrite dans une route se déplace mal : elle appartient à un service, pas à une fonction qui répond.
- Le découpage ne se justifie pas par la taille du projet, mais par ce qu'on veut pouvoir remplacer sans toucher au reste.

---

## La configuration sort du code

```python
from os import getenv

DATABASE_URL = getenv("DATABASE_URL", "sqlite:///./data/app.db")
SQL_ECHO = getenv("SQL_ECHO", "false").lower() == "true"
API_PREFIX = getenv("API_PREFIX", "")
```

- Une valeur d'environnement se change sans reconstruire l'image, et sans modifier le dépôt.
- Le défaut est une décision de développement : il doit rester non sensible, et rester lisible dans le dépôt.
- Le fichier d'exemple liste les clés attendues et les commente ; le fichier réel reste hors du dépôt.
- Une valeur absente ne se remplace pas par une valeur de production trouvée dans le code : elle fait échouer le démarrage, ou elle prend un défaut explicite.
- Une variable lue à chaque appel se relit dans le code à chaque route ; la lire une fois au démarrage la fige, et c'est un choix.

---

## La dépendance n'ouvre rien à l'import

```python
engine = create_engine(
    DATABASE_URL,
    echo=SQL_ECHO,
    connect_args={"check_same_thread": False},
)


def get_session() -> Iterator[Session]:
    with Session(engine) as session:
        yield session
```

- `create_engine` prépare un pool : la connexion s'ouvre au premier usage, pas à l'import.
- Un module qui crée les tables à l'import rend tout import dépendant d'une base joignable, y compris pour lire une constante.
- Un geste explicite d'initialisation fait du schéma un événement daté : on sait quand il a eu lieu, et sur quelle base.
- Un import qui échoue sur une base absente est un défaut de structure, pas un incident d'environnement.

---

## Le fichier principal assemble

```python
from fastapi import FastAPI

from app.routes import reservations, salles

app = FastAPI(title="Reservation")
app.include_router(salles.routeur)
app.include_router(reservations.routeur)
```

- Le fichier principal se lit en dix lignes : ce qui est monté, et sous quel préfixe.
- Un routeur déclaré et jamais monté n'existe pas, et rien ne le signale avant l'appel du client.
- Le préfixe se pose à un seul endroit : posé deux fois, il décale l'adresse publiée sans casser les tests écrits sur le routeur.
- L'ordre des montages ne change pas le routage, sauf si deux routes se disputent la même adresse : la première déclarée gagne.

---

<!-- _class: exercise -->

## Exercices du chapitre 11

Énoncés et corrigés : [exercices 23 et 24](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/11-configuration-structure-projet.md#11-exercices).

- 23\. L'API d'un seul fichier réorganisée, et le `500` de la création de réservation corrigé.
- 24\. La configuration sortie dans l'environnement, le fichier d'exemple livré, et la preuve qu'un import n'ouvre aucune connexion.

---

<!-- _class: intercalaire -->
<!-- header: "Module 3 · 12 - Tests de base avec pytest et TestClient" -->
<!-- _header: "" -->

# 12 - Tests de base avec pytest et TestClient

## Prouver sans lancer de serveur

- Pourquoi un test de fumée
- Découverte et assertions
- Client de test et base de test

Exercices 25 et 26.

---

## Ce qu'un test de fumée attrape, et ce qu'il laisse passer

- Un test de fumée appelle la route et vérifie que le contrat tient : le code de statut, la forme du corps, la présence d'un identifiant.
- Il attrape ce qui empêche la route de répondre, et ce qui change de forme sans prévenir.
- Il ne prouve ni la justesse d'un calcul, ni la cohérence des données, ni le comportement sous charge.
- Un test qui vérifie un message mot pour mot casse à la première reformulation sans rien apprendre sur le contrat.
- Un test qui n'échoue jamais ne protège rien : il faut le voir échouer une fois, sur un défaut provoqué exprès.

---

## Appeler l'application sans serveur ni port

```python
from fastapi.testclient import TestClient

from app.main import app

client = TestClient(app)


def test_lister_salles_vide() -> None:
    reponse = client.get("/salles")
    assert reponse.status_code == 200
    assert reponse.json() == []
```

- Le client appelle l'application en mémoire : aucun port, aucun processus, aucun réseau.
- `assert` suffit : l'outil lit l'expression et affiche les deux côtés quand elle est fausse.
- Un fichier nommé `test_` et une fonction nommée `test_` sont découverts sans déclaration.
- La dépendance de session se remplace pendant les tests, sans toucher au code de l'application.
- Une base en mémoire a besoin d'une connexion unique gardée : sans cela, chaque accès ouvre une base vide.

---

<!-- _class: exercise -->

## Exercices du chapitre 12

Énoncés et corrigés : [exercices 25 et 26](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/12-tests-de-base-pytest-testclient.md#12-exercices).

- 25\. Le test de la création réussie, sans écrire une ligne dans la base de développement.
- 26\. Le test de l'entrée invalide : le refus attendu, le champ nommé, et aucune réservation créée.

---

<!-- _class: intercalaire -->
<!-- header: "Module 3 · 13 - Rappel Docker et exécution locale" -->
<!-- _header: "" -->

# 13 - Rappel Docker et exécution locale

## L'API hors du poste, sans rien réinstaller

- Le fichier SQLite comme base de l'application
- Image, conteneur et volume
- Un fichier de construction simple
- Variables d'environnement et réseau local

Exercices 27 et 28.

---

## Image, conteneur, volume, montage

| Objet | Ce que c'est | Ce qui survit |
| --- | --- | --- |
| image | un système de fichiers figé, construit par un fichier de construction | tant qu'elle n'est pas supprimée |
| conteneur | un processus lancé depuis une image, avec sa couche d'écriture | rien, à l'arrêt il disparaît |
| volume | un espace géré par Docker, monté dans le conteneur | à la suppression du conteneur |
| montage d'un dossier | un dossier de l'hôte, monté dans le conteneur | tout, c'est l'hôte qui le détient |

- Une base écrite dans la couche d'écriture du conteneur est perdue au premier `down` : c'est le piège de l'atelier.
- Le volume nommé survit au conteneur ; le montage d'un dossier survit à tout et se sauvegarde depuis l'hôte.
- Deux conteneurs qui montent le même dossier écrivent dans le même fichier, et SQLite supporte mal deux écrivains.

---

## Une construction, dans le bon ordre

```dockerfile
FROM python:3.12-slim
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
WORKDIR /app
RUN mkdir -p /app/data
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt
COPY app ./app
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

- Les dépendances se copient et s'installent avant le code : tant qu'elles ne changent pas, la couche est réutilisée.
- Le dossier de la base se crée dans l'image : SQLite ne crée pas les dossiers, et celui des données n'est pas copié.
- L'hôte `0.0.0.0` attache le serveur à toutes les interfaces du conteneur ; sur la boucle locale, rien n'arrive de l'extérieur.
- `EXPOSE` documente le port, il ne le publie pas : seule la publication rend le port joignable, et un oubli ne produit aucune erreur.
- `PYTHONUNBUFFERED` empêche Python de retenir sa sortie : sans elle, les journaux arrivent en retard, ou pas du tout avant l'arrêt.

---

## Variables, journaux, arrêt propre

- La configuration entre par l'environnement : la même image sert au poste et dans le conteneur, et l'adresse de la base décide du reste.
- Suivre la sortie d'un service se fait depuis l'hôte ; un arrêt qui coupe la sortie ne prouve pas que l'application s'est arrêtée proprement.
- Un signal d'interruption demande au serveur de fermer les connexions en cours avant de rendre la main.
- Dans un réseau de services, un service joint l'autre par son nom, pas par la boucle locale : la boucle locale, dans un conteneur, c'est le conteneur.
- Publier un port sur un autre port de l'hôte change l'adresse d'entrée, pas les routes : le contrat commence après le port.

---

<!-- _class: exercise -->

## Exercices du chapitre 13

Énoncés et corrigés : [exercices 27 et 28](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/13-docker-et-execution-locale.md#13-exercices).

- 27\. L'API sur un fichier SQLite, la base renommée, et le message d'erreur lu puis expliqué.
- 28\. L'image construite et l'API en conteneur, la base sur un montage, et le lancement documenté.

---

<!-- _class: intercalaire -->
<!-- header: "Module 3 · TP-01 - API de réservation" -->
<!-- _header: "" -->

# TP-01 - API de réservation

## Le socle, de bout en bout

- Le contexte
- Le contrat
- Le travail demandé
- Le livrable et son auto-évaluation

---

## Le contrat, en six routes

| Méthode | Route | Succès | Refus |
| --- | --- | --- | --- |
| `GET` | `/salles` | `200` | - |
| `POST` | `/salles` | `201` | `422` |
| `POST` | `/reservations` | `201` | `404`, `409`, `422` |
| `GET` | `/reservations/{id}` | `200` | `404` |
| `DELETE` | `/reservations/{id}` | `204` | `404`, `409` |
| `GET` | `/salles/{id}/reservations` | `200` | `404` |

- Deux ressources, six routes, aucun préfixe : un projet qui monte un préfixe décale l'adresse publiée sans rien changer à ce qui suit.
- Ni remplacement, ni modification, ni liste globale des réservations : une réservation ne se modifie pas, elle s'annule et se refait.
- Chaque `409` porte son code : `salle_deja_connue`, `salle_indisponible`, `capacite_depassee`, `annulation_tardive`.
- L'absence garde `detail` ; le refus du domaine porte `code` et `message`.

---

## Ce que le TP ne demande pas

- Pas d'authentification, pas de droits : ils arrivent plus loin dans le parcours.
- Pas de pagination, ni filtre, ni tri.
- Pas de migration outillée : le schéma se crée par un geste explicite.
- Pas de conteneur obligatoire.
- Un contrat qui ne dit pas ce qu'il exclut laisse croire qu'il demande tout, et le rendu se juge alors sur des choses que personne n'a demandées.

Énoncé : [TP-01, API de réservation](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/14-TP-01-api-crud.md#tp-01-i-le-contexte).

---

## Le parcours d'une requête

- L'adresse arrive au serveur, qui la passe à l'application.
- Le routeur choisit la fonction sur le couple méthode et adresse.
- Les dépendances s'exécutent : la session s'ouvre pour la durée de la requête.
- Le modèle d'entrée valide le corps ; un refus sort en `422`, avant votre code.
- La route lit ou écrit, la session valide, le modèle de sortie filtre ce qui part.
- Le refus métier lève, le gestionnaire rend l'enveloppe, et la session se ferme.

---

<!-- _class: lead -->
<!-- _header: "" -->

# Ce qu'on emporte

- Une API est un contrat : ce qui entre est validé, ce qui sort est filtré, ce qui est refusé porte un code.
- Le code de statut dit qui doit agir ; le contrat de la ressource dit ce qu'on peut demander.
- Une session par requête, un `commit` qui écrit, un `rollback` qui n'efface que la base.
- Pydantic tient la forme, SQLModel tient la persistance, le client de test tient la preuve.
- La suite du parcours : les tests logiciels avec Python.

