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

## Quatre choses que le réseau ajoute

- La latence : la réponse arrive en millisecondes, et parfois pas du tout.
- La panne partielle : le serveur peut avoir traité la demande sans que la réponse revienne.
- Le décalage de version : le service évolue à un rythme que le client ne choisit pas.
- L'observabilité limitée : le client ne voit que ce que le service accepte de montrer.
- Ces quatre contraintes expliquent la suite : codes de statut, contrat documenté, tests, gestion des refus.

---

## Trois niveaux sous le même mot

| Niveau | Qui appelle qui | Ce qui circule | Ce qui peut échouer |
| --- | --- | --- | --- |
| fonction | un module appelle une fonction du même programme | des objets Python | une exception |
| bibliothèque | votre code appelle un paquet installé | des objets, des fichiers | une exception, une version incompatible |
| API web | un programme en appelle un autre, ailleurs | du texte : adresse, en-têtes, corps | une panne, une latence, un contrat qui change |

- La question de fond est la même aux trois niveaux : que fournit-on, que reçoit-on, que se passe-t-il quand cela se passe mal.
- Ce qui change est le coût de l'échec : local il est immédiat et visible, distant il peut être silencieux.

---

## Une API n'est pas un site

- Un site rend des pages à un humain : mise en page, couleurs et navigation font partie du résultat.
- Une API rend des données à un programme : la forme compte, l'apparence n'existe pas.
- Même catalogue, deux sorties : une page avec titre, résumé et bouton, ou un document JSON avec identifiant, titre, auteur et disponibilité.
- Aucun navigateur n'est nécessaire : un script, une application mobile ou un autre service appellent la même adresse.
- Un site se juge à l'oeil, une API se juge à son contrat.

---

## Quatre mots, et ce que le client ignore

- Client : celui qui demande. Serveur : celui qui détient les données et décide.
- Ressource : ce dont on parle, désignée par un nom stable, `salle` et `reservation` ici.
- Représentation : la forme envoyée de cette ressource, un document JSON dans ce module.
- Le client sait ce qu'il a demandé et ce qu'il a reçu ; il ignore comment le serveur l'a trouvé. C'est exactement ce qui laisse le serveur libre de changer.
- Une API web n'est pas un site : elle ne rend pas de page, elle rend des données, et son client est un programme.
- Ce qu'elle ne garantit pas : que le client fasse bon usage du contrat, ni que la ressource existe.

---

## Ressource, représentation, URI

- Une ressource existe indépendamment de la façon dont on la demande : la salle A101 reste la même.
- Une représentation décrit cette ressource à un instant, dans un format : JSON, XML ou HTML pour la même adresse.
- La ressource peut ne pas changer alors que sa représentation change : un champ ajouté, une clé renommée.
- Deux clients peuvent demander deux formats de la même ressource, et les deux sont légitimes.
- Une représentation est une photographie : rien ne garantit qu'une seconde requête rendra la même.
- Une adresse qui identifie une ressource est une URI ; une URL en est le cas le plus courant, et dit en plus comment la joindre.

---

## Trois familles d'API web

| Famille | Principe | Où on la rencontre |
| --- | --- | --- |
| REST | des ressources nommées par des adresses, les méthodes HTTP, un échange sans état | services web, API publiques |
| GraphQL | une seule adresse, le client énumère les champs qu'il veut | interfaces qui agrègent plusieurs sources |
| SOAP | des documents XML décrits par un contrat WSDL | systèmes d'entreprise anciens, banques |

- GraphQL a été créé en 2012 chez Facebook, puis publié en logiciel libre en 2015.
- SOAP est une norme plus ancienne : documents XML et descriptions formelles.
- REST est retenu ici pour trois raisons : il s'appuie sur HTTP, il se documente automatiquement, il se lit dans un navigateur.

---

## Six choses qu'une API ne garantit pas

- La vérité des données : elle rend disponibles des données, leur exactitude dépend de la base.
- L'identité de l'appelant : sans authentification, n'importe quel programme appelle.
- La stabilité du contrat : un champ peut disparaître, un format changer, d'où les versions.
- La fraîcheur : une réponse peut venir d'un cache intermédiaire et dater de plusieurs minutes.
- De répondre : le réseau, le serveur ou un service interne peuvent faire défaut.
- Que sa documentation dit vrai : elle décrit une intention, seul un test constate un comportement.
- Ce qui n'est pas vérifié est supposé, et une supposition ne se transmet pas à un utilisateur.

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

## Ce que la réponse ne dit pas

- Un `200` dit que le serveur a traité la demande ; il ne dit pas que l'écriture est durable.
- Sans réponse, le client ne sait pas si l'opération a eu lieu : la demande a pu être traitée avant la coupure.
- Cette incertitude justifie la méthode et le code : relire après une création ambiguë, ne pas rejouer un `POST` à l'aveugle.
- Rien dans le protocole ne répare une réponse perdue : c'est au contrat de prévoir comment vérifier.
- Le seul juge est l'état du serveur relu ensuite, jamais l'absence d'erreur côté client.

---

## L'anatomie d'une adresse

| Partie | Exemple | Rôle |
| --- | --- | --- |
| schéma | `http://` | le protocole employé |
| hôte et port | `127.0.0.1:8000` | où joindre le serveur |
| chemin | `/salles/12/reservations` | quelle ressource est visée |
| chaîne de requête | `?du=2026-12-01&au=2026-12-05` | les paramètres facultatifs |
| fragment | `#section` | jamais envoyé au serveur |

- `urlsplit` découpe ces parties ; `parse_qs` rend la chaîne de requête sous forme de dictionnaire.
- `parse_qs` rend des listes : `?du=2026-12-01` donne `{'du': ['2026-12-01']}`, pas une chaîne.
- Le fragment ne quitte pas le navigateur : ce qui le suit n'est jamais transmis.

---

## Six en-têtes qui suffisent

| En-tête | Sens | Ce qu'il dit |
| --- | --- | --- |
| `Host` | requête | quelle adresse a été demandée |
| `Accept` | requête | quel format le client accepte |
| `Content-Type` | les deux | comment lire le corps |
| `Authorization` | requête | qui appelle |
| `Location` | réponse | l'adresse de la ressource créée |
| `Allow` | réponse | les méthodes admises sur cette adresse |

- Un en-tête s'écrit `Nom: valeur`, et le nom est insensible à la casse.
- Sans `Content-Type`, le corps n'est qu'un tas d'octets : c'est lui qui distingue JSON, formulaire et binaire.

---

## Trois règles pour le corps

- Un `GET` n'a pas de corps : ce qu'il demande tient dans l'adresse.
- Un `204` n'a pas de corps : ni le protocole ni le client ne l'attendent.
- Un corps JSON s'écrit en UTF-8 et se déclare par `Content-Type: application/json`.
- Un formulaire passe par `application/x-www-form-urlencoded`, un fichier par `multipart/form-data`.
- Un corps absent et un corps vide ne se lisent pas de la même façon dans le code.
- Le corps se lit après le statut, jamais avant : un `422` a un corps, un `204` n'en a pas.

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

## Trois pièges dans les codes

- Confondre `401` et `403` : le premier dit qu'il manque une authentification, le second que l'identité est connue et n'a pas le droit.
- Rendre `200` avec un échec dans le corps : le statut est l'information de la machine, il ne se remplace pas.
- Utiliser `400` pour une validation : sur une API FastAPI, un corps invalide rend `422` sans que votre code intervienne.
- Répondre `404` pour une adresse inconnue et pour un identifiant absent se ressemble, et ne veut pas dire la même chose.
- Un code de succès ne se choisit pas après coup : il accompagne l'intention de la route.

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

## REST est un style, pas un protocole

- REST désigne un style d'architecture décrit par Roy Fielding ; ce n'est ni une norme ni une certification.
- Il repose sur HTTP sans l'inventer : méthodes, codes et en-têtes existaient avant lui.
- Une API peut s'appeler REST sans respecter tout le style : le mot est un usage, pas une preuve.
- Ce qui engage l'appelant reste le contrat : adresses, méthodes, codes, formes du corps et des erreurs.

---

## Relations, filtres, actions

- Une relation se lit comme une sous-collection : `GET /salles/12/reservations`, sans nouvelle route.
- Un filtre se met dans la chaîne de requête : `GET /reservations?du=2026-12-01&au=2026-12-05`.
- Une action sur une ressource existante garde l'adresse de la ressource : `DELETE /reservations/8`.
- Un verbe dans le chemin est le signe d'une ressource mal nommée : `/annuler-reservation` n'est pas une adresse.
- Une route d'action, quand elle est inévitable, se documente : méthode, corps attendu, réponses possibles.

---

## Sans état, deux états à distinguer

- Sans état, côté serveur : chaque requête porte tout ce qu'il faut pour être traitée.
- L'état des données, lui, vit dans la base : ce n'est pas la même chose, et il ne disparaît pas entre deux appels.
- Aucune session serveur ne garde le fil : le client renvoie son identité à chaque requête.
- À l'écriture, deux requêtes simultanées ne partagent rien : ce qui doit être atomique l'est en base.
- Un cache en mémoire entre deux requêtes marche tant qu'il n'y a qu'un processus, et ment dès qu'il y en a deux.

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

## Ce que Python refuse de sérialiser

- `json.dumps` refuse un `datetime`, un `set`, un `Decimal`, un objet métier : `TypeError: Object of type datetime is not JSON serializable`.
- La conversion se fait avant l'appel : `isoformat()` pour une date, `list()` pour un ensemble.
- `default=str` évite l'exception et produit du texte : acceptable pour un journal, dangereux pour un contrat.
- Un dictionnaire à clés non textuelles est accepté puis converti : `{1: 'a'}` sort en `{"1": "a"}`.
- Ce qui n'est pas sérialisable se décide, il ne se contourne pas.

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

## Lancer, et vérifier

- Installation dans un environnement isolé : `pip install fastapi uvicorn`, jamais dans l'interpréteur du système.
- `uvicorn main:app --reload` : le premier terme est le module, le second l'objet application.
- `--reload` redémarre le serveur à chaque enregistrement ; en production, il se retire.
- Sans `--port`, uvicorn écoute sur `8000` ; sans `--host`, sur `127.0.0.1`.
- La ligne de démarrage affiche `Uvicorn running on http://127.0.0.1:8000` : c'est la première chose à vérifier quand rien ne répond.
- `python -m uvicorn` évite les ambiguïtés de chemin d'exécutable.

---

## La documentation est un livrable

- `/openapi.json` est le document que les clients génèrent, comparent et versionnent ; `/docs` en est une interface d'essai.
- Ce qu'affiche `/docs` vient du code : un paramètre non déclaré n'y figure pas, un code non déclaré non plus.
- Un paramètre déclaré `int` y figure comme entier ; le client n'a pas à deviner la forme de la chaîne.
- Un schéma faux ne casse pas votre application : il casse le client qui s'y fie, et il casse plus tard.
- Un contrat qu'on peut essayer se discute moins qu'un contrat qu'on raconte.

---

## Un paramètre dans le chemin

- Une valeur variable s'écrit entre accolades : `@app.get("/salles/{salle_id}")`.
- Le type de l'argument décide de la conversion : `salle_id: int` rend `422` sur `/salles/abc`.
- Le nom entre accolades et le nom de l'argument doivent être identiques.
- Deux routes qui se ressemblent se déclarent de la plus précise à la plus générale.
- Ce que la route ne vérifie pas : que l'identifiant désigne quelque chose. C'est le rôle du `404`.

---

## Ce que ce serveur n'est pas

- Un serveur de développement : `--reload`, un seul processus, aucune supervision.
- Un serveur sans base : ce que les routes rendent est écrit dans le code et disparaît au redémarrage.
- Un contrat complet : trois routes ne couvrent ni la modification, ni la suppression, ni les refus.
- `/docs` documente ce que vous avez déclaré, et rien de ce que vous n'avez pas déclaré.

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

## Une adresse fixe passe avant une adresse à variable

- Les routes sont comparées dans l'ordre de leur déclaration, et la première qui correspond gagne.
- `/salles/{salle_id}` déclaré avant `/salles/disponibles` capture le mot : `salle_id: int` rend alors `422` avec `int_parsing`.
- Les adresses fixes se déclarent donc avant les adresses à variable.
- Le symptôme est trompeur : le client reçoit un refus de validation là où il attendait une liste.
- Un `422` dont le `loc` commence par `path` désigne l'adresse, pas le corps envoyé.

---

## Un booléen dans l'adresse n'est pas un booléen

- `actif: bool = True` se lit dans la chaîne de requête, pas dans le corps.
- `true`, `1`, `yes`, `on` valent vrai ; `false`, `0`, `no`, `off` valent faux.
- Toute autre valeur rend `422` : le type décide avant votre code.
- Un paramètre absent prend sa valeur par défaut, et rien ne distingue "absent" de "égal au défaut" sans le déclarer `None`.
- La liste des valeurs admises est fermée, et elle s'écrit dans la documentation.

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

## Literal, l'ensemble fermé

- `tri: Literal["nom", "capacite"] = "nom"` n'accepte que les valeurs nommées.
- Une valeur hors de l'ensemble rend `422` avec le type `literal_error`.
- Le schéma OpenAPI publie la liste des valeurs admises : le client n'a pas à la deviner.
- Un tri libre vérifié dans le code laisse passer une valeur qui atteindra la base : l'ensemble fermé l'arrête avant.
- Pour un choix qui grandit, un `Enum` Python se déclare de la même façon et se documente pareil.

---

## Ce qu'une contrainte produit, et ce qu'elle ne produit pas

- Un champ absent rend `422` avec le type `missing`, sur le chemin du champ.
- Une valeur hors bornes rend `greater_than_equal` ou `less_than_equal`.
- Une chaîne trop longue rend `string_too_long`, trop courte `string_too_short`.
- Le refus arrive avant votre fonction : rien de ce qu'elle aurait écrit n'a eu lieu.
- Une contrainte ne dit rien de l'existence de la ressource, ni de l'état du serveur : cela reste au code.

---

## Le schéma plutôt que l'interface

- `/openapi.json` est le document ; `/docs` en est une lecture graphique, et elle ne montre que ce que le schéma contient.
- Chaque route y entre avec ses paramètres, leurs bornes, leurs types, et les réponses que vous déclarez.
- Un `404` levé sans être déclaré n'apparaît nulle part : la route reste documentée comme rendant toujours `200`.
- Annoncer ses réponses dans le décorateur est ce qui rend la documentation utilisable par quelqu'un qui ne lira pas votre code.
- Un schéma juste se relit dans un diff ; une interface graphique ne se relit pas.

---

## Trois adresses pour le même contrat

- `/docs` sert l'interface interactive, `/redoc` une lecture plus sobre du même contenu.
- `/openapi.json` sert le schéma lui-même : c'est lui que consomment les outils et les générateurs de client.
- Le schéma est produit à partir des annotations : un type absent du code est absent du schéma.
- La documentation ne prouve pas le comportement : elle décrit ce que le cadre a compris de vos déclarations.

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

## Annoncer ses réponses dans le décorateur

- `status_code=` déclare le code de succès, et c'est lui que le schéma publie.
- `response_model=` déclare la forme du corps rendu.
- `responses={404: {"description": "Salle inconnue"}}` annonce un refus que le cadre ne peut pas deviner.
- `summary=` et `description=` nomment et expliquent la route dans l'interface.
- Sans déclaration, une route qui lève un `404` reste documentée comme rendant toujours `200`.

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

## Ce que le modèle ne fait pas

- Un modèle décrit une forme, pas une autorisation : il ne sait pas qui appelle.
- Il ne sait pas si la valeur convient à un autre objet déjà enregistré : une salle prise reste valide.
- Il ne sait pas si le stockage acceptera la ligne : une unicité se décide en base.
- Un modèle Pydantic n'est pas une table : ni clé primaire, ni contrainte de base, ni transaction.
- La frontière tient en une phrase : Pydantic répond à "cette donnée est-elle bien formée", jamais à "cette action est-elle légitime".

---

## `Field` ajoute ce que le type ne dit pas

- `nom: str = Field(min_length=1, max_length=60)` borne une chaîne, `capacite: int = Field(ge=1, le=500)` un entier.
- Les bornes portent les noms des inégalités : `ge` et `le` larges, `gt` et `lt` strictes.
- Le format passe par une expression régulière : `Field(pattern=r"^0\\d{9}$")` sur un téléphone.
- Un motif se réserve à un format qu'une machine produit ou vérifie ; pour du texte libre, la longueur suffit.
- Une borne ne regarde qu'un champ : comparer deux valeurs du même corps est une règle métier, pas une contrainte de forme.

---

## Refuser les champs inconnus

- Par défaut, un champ que le modèle ne déclare pas est ignoré sans un mot, et disparaît du corps traité.
- Un client qui écrit `capaciter` au lieu de `capacite` reçoit une réponse de succès et croit avoir envoyé sa capacité.
- `model_config = ConfigDict(extra="forbid")` ferme la porte : le refus arrive au premier appel, pas au premier incident.
- `model_config` remplace la classe `Config` de Pydantic 1 : c'est un attribut de classe qui reçoit un `ConfigDict`.
- Ce réglage se pose sur tout corps d'écriture, jamais sur un modèle de lecture.

---

## Toutes les erreurs d'un coup

- Pydantic n'abandonne pas au premier défaut : il valide l'objet entier et rend la liste complète.
- `SalleCreate(nom="", capacite=0, prix=10)` produit trois défauts, de trois types différents.
- `string_too_short` sur `nom`, `greater_than_equal` sur `capacite`, `extra_forbidden` sur `prix`.
- `erreur.error_count()` donne le nombre, `erreur.errors()` la liste détaillée.
- C'est ce qui permet au client de corriger son formulaire en une passe au lieu de découvrir les défauts un par un.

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

## Une valeur construite à chaque instance

- Une liste écrite en valeur par défaut est recopiée par Pydantic : deux objets distincts ne partagent pas la même liste.
- Le piège de Python pur, où la valeur par défaut mutable est commune à tous les appels, n'existe donc pas ici.
- `Field(default_factory=list)` reste la forme qui dit l'intention : la valeur est construite, non recopiée.
- Réservez `= []` aux défauts réellement constants.
- Dès que la valeur est construite, une liste, un dictionnaire ou la date du jour, `default_factory` s'écrit.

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

## Une classe par usage

- Une base commune porte les bornes, deux usages en héritent : `SalleBase`, `SalleCreate`, `SalleRead`.
- `SalleRead` ajoute `id` ; `SalleCreate` refuse les champs inconnus.
- Une seule classe pour les deux usages oblige l'un des deux côtés à mentir, et le mensonge ne se voit qu'au premier client.
- `model_dump()` rend toutes les valeurs, défauts compris ; `exclude_unset=True` ne rend que les clés réellement reçues.
- `model_fields_set` nomme ces clés : c'est ce qui distingue "non envoyé" de "envoyé à null".
- Écrire `None` sur un champ que personne n'a envoyé écrase une valeur que personne n'a demandé d'effacer.

---

## Quand le contrat de sortie casse

- Si la fonction rend un objet auquel il manque un champ du modèle de sortie, la réponse échoue.
- Pydantic lève une `ResponseValidationError`, et le client reçoit `500` avec `Internal Server Error`.
- Le `loc` de l'erreur commence par `response` et non par `body` : cela suffit à savoir de quel côté le contrat a cédé.
- Un `500` est ici le bon comportement : le serveur a promis une forme et ne la tient pas.
- Mieux vaut une erreur visible qu'une réponse incomplète que le client interpréterait de travers.

---

## La forme d'une erreur de validation

- `ValidationError.errors()` rend une liste de dictionnaires, avec quatre clés utiles.
- `loc` donne le chemin du champ fautif, `msg` le message, `type` le code de la règle violée, `input` la valeur reçue.
- `type` est le code stable : c'est sur lui qu'on écrit un traitement conditionnel.
- `msg` est en anglais et Pydantic peut le reformuler : ne le comparez jamais à une chaîne.
- `errors()` ajoute une clé `url` vers la documentation du code, et FastAPI ne la transmet pas dans le `422`.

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

## La barre oblique finale

- `GET /salles/` ne correspond à aucune route déclarée quand la route est `/salles`.
- Starlette répond alors par une redirection `307 Temporary Redirect`, sans corps, avec `location: http://127.0.0.1:8000/salles`.
- Le `307` préserve la méthode et le corps : un `POST` suit la redirection en restant un `POST`.
- Côté client, écrivez l'adresse exactement comme la route la déclare, sans barre oblique finale.
- Côté serveur, sachez qu'elle existe : elle explique deux requêtes là où vous en avez écrit une.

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

## Six codes, et qui les pose

| Code | Produit par | Déclencheur | Ce que le client fait |
| --- | --- | --- | --- |
| `200` | FastAPI, par défaut | lecture, remplacement, modification | lire le corps |
| `201` | vous, `status_code=201` | création réussie | lire le corps, retenir `Location` |
| `204` | vous, `status_code=204` | suppression réussie | ne rien lire |
| `404` | vous, `HTTPException` | identifiant absent | changer d'adresse, ou créer |
| `422` | FastAPI, automatiquement | corps ou paramètre non conforme | corriger le schéma envoyé |
| `500` | FastAPI, automatiquement | exception non prévue | remonter le défaut |

- Un `404` que vous oubliez de lever ne sortira jamais.
- Un `422` que vous lèveriez vous-même ne se déclencherait pas : la validation passe avant votre fonction.

---

## L'identifiant et l'adresse naissent côté serveur

- Un identifiant fourni par le client serait une donnée à vérifier à chaque appel : deux clients peuvent proposer le même.
- Une création refusée ne consomme pas d'identifiant ; un identifiant supprimé n'est pas réutilisé.
- `Location` porte l'adresse de la ressource créée, en en-tête : le client enchaîne sans deviner.
- L'identifiant ne se met pas dans le corps d'une création ; il se lit dans la réponse, et dans `Location`.
- Un compteur en mémoire suffit à isoler le contrat, et il ne survit pas au redémarrage : c'est le chapitre 10 qui le remplace.

---

## Ce que le dictionnaire ne garantit pas

- L'état meurt avec le processus : un redémarrage vide le dictionnaire, sans erreur et sans trace.
- Chaque processus a son dictionnaire : lancé avec deux workers, l'application en a deux, et le défaut est intermittent.
- Rien n'est atomique : deux requêtes simultanées peuvent partir de la même lecture, et l'une des deux est perdue.
- Aucun ordre n'est promis : le dictionnaire conserve l'ordre d'insertion, ce n'est pas une clause du contrat.
- Les adresses, les méthodes, les codes et les modèles ne bougeront pas quand la base arrivera : le contrat est la partie stable.

---

## Une séquence à rejouer

- `uvicorn main:app --reload` dans un terminal, les appels dans un second.
- `curl -s -i` affiche le code et les en-têtes en plus du corps.
- Pour ne lire que le code : `curl -s -o /dev/null -w "%{http_code}" <adresse>`.
- La séquence couvre le nominal et les refus : collection vide, création, ressource par son adresse, identifiant absent, identifiant non entier, capacité hors bornes.
- Une création rend `201` avec `location: /salles/1` et le corps de la ressource, identifiant compris.
- La relecture se fait toujours dans le même ordre : le code, les en-têtes, le corps.

---

## Ce qu'un test manuel ne prouve pas

- Il prouve que l'application démarre, que le chemin nominal répond et que les refus prévus sortent.
- Il ne laisse aucune trace : personne ne rejoue la séquence, et rien n'échoue le jour où une réponse change.
- Il dépend d'un état de départ et d'un ordre : rejoué sur un stockage déjà rempli, il rend d'autres codes.
- Il ne couvre que les chemins qu'on a eu l'idée d'écrire, et n'isole rien : une régression voisine passe inaperçue.
- Il ne devient une garantie qu'une fois rejoué par une machine, à chaque changement, avec un verdict qui ne dépend pas de la fatigue.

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

## Pourquoi pas une exception de transport partout

- Une vérification qui lève `HTTPException` est une règle de gestion qui dépend du cadre web.
- Elle ne se rejoue pas hors d'une requête, donc elle ne se teste pas seule.
- Son statut est écrit au point de levée : deux copies de la même règle peuvent diverger sans que rien ne le signale.
- L'exception métier sépare les deux : la règle lève, le transport traduit, le statut est déclaré une fois.
- Une classe de base porte `statut` et `code` ; chaque sous-classe ne déclare que son code.
- Un code métier s'écrit en minuscules, sans accent, avec des soulignés : un client programme dessus.

---

## Le gestionnaire qui traduit

- `@app.exception_handler(ErreurMetier)` enregistre le traitement sur la classe de base : les sous-classes en héritent.
- La fonction est `async` et prend deux paramètres imposés, `request: Request` et `exc: ErreurMetier`.
- Le statut vient de `exc.statut`, jamais d'une valeur écrite dans la route.
- `JSONResponse(status_code=..., content={"code": ..., "message": ...})` rend le corps stable.
- Sans gestionnaire, le client reçoit `500` et `Internal Server Error` : ni code, ni message, ni distinction avec une panne.
- Le gestionnaire ne remplace pas le contrôle : il traduit une décision déjà prise.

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

## Une ligne de journal par refus

- `logger = logging.getLogger("reservation")`, puis `logger.warning` dans le gestionnaire.
- La ligne contient quatre éléments : méthode, chemin, statut, code, par exemple `POST /salles -> 409 salle_deja_connue`.
- Le niveau `warning` se justifie : un refus n'est pas un événement normal, et en `info` il se noierait.
- Uvicorn ne configure que ses propres journaux : sans `logging.basicConfig`, le niveau et le nom n'apparaissent pas.
- La ligne ne porte ni le corps de la requête, ni le message rendu au client, ni les en-têtes : un journal se conserve et s'exporte.
- Les erreurs inattendues n'ont rien à y faire : la trace est écrite par le serveur, et votre code n'ajoute rien.

---

## N'attraper que ce que l'on sait traduire

| Situation | Avec `except Exception` | Ce que le code juste rend |
| --- | --- | --- |
| nom de salle déjà porté | `500` | `409 salle_deja_connue` |
| nom de 61 caractères | `500` | `422 validation` |
| capacité à 0 | `500` | `422 validation` |
| clé absente dans le code | `500` | `500`, avec la trace côté serveur |

- Un `except Exception` autour de la route attrape le refus légitime et le transforme en panne.
- Deux dégâts collatéraux : le code et le message de la règle sont perdus, et les vraies pannes deviennent indiscernables.
- Rendre `200` avec un refus dans le corps ne ment pas moins : aucun traitement d'erreur du client ne se déclenche.
- Une contrainte violée par la base se traduit à un seul endroit : `IntegrityError` vers `409`.
- Tout le reste remonte, et le `500` est le code honnête.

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

## Le type déclaré n'est pas le type tenu

- SQLite applique une affinité de type, pas un contrôle : une colonne `INTEGER` accepte la chaîne `'douze'` et la stocke en texte.
- `typeof(annee)` rend alors `text` : la déclaration n'a rien empêché.
- Une table déclarée `STRICT` tient le type : la même insertion est refusée, `cannot store TEXT value in INTEGER column`.
- Les dates n'ont pas de type propre : du `TEXT` au format `AAAA-MM-JJ`, dont l'ordre alphabétique suit l'ordre chronologique.
- `04/11/2026` perd cette propriété : le tri alphabétique n'y est plus chronologique.
- C'est le code, à la frontière, qui refuse `'douze'` : Pydantic valide avant la base.

---

## Ce qui doit toujours être vrai, ce qui dépend du moment

- Ce qui doit toujours être vrai, quel que soit l'écrivain, se déclare dans la base : un livre a un auteur existant, un titre n'est pas vide.
- Ce qui dépend d'une décision du moment vit dans le code : quinze jours de prêt, trois emprunts simultanés au maximum.
- Une politique change sans migration ; une contrainte de base change par migration.
- Une colonne décrit un domaine de valeurs, jamais la légitimité d'une valeur.
- Poser une contrainte trop tôt coûte une migration, la poser trop tard coûte des données à nettoyer.

---

## Deux clés, deux rôles

- La clé primaire identifie une ligne : unique, non nulle, et stable dans le temps.
- La clé étrangère pointe une ligne d'une autre table ; elle empêche une réservation de viser une salle qui n'existe pas.
- L'action de suppression décide du sort des enfants : `RESTRICT` refuse, `CASCADE` emporte, `SET NULL` détache.
- `RESTRICT` sur la salle garde l'historique : supprimer une salle qui porte des réservations n'est pas une opération de nettoyage.
- Une clé étrangère se joint à chaque lecture : sans index, chaque jointure relit la table visée.

---

## Supprimer un parent, trois réponses

- `RESTRICT` refuse la suppression tant qu'une ligne enfant pointe le parent.
- `CASCADE` emporte les enfants avec le parent.
- `SET NULL` détache les enfants, et exige une colonne nullable.
- SQLite n'applique pas les clés étrangères par défaut : `PRAGMA foreign_keys = ON` se pose à chaque connexion.
- Une contrainte déclarée mais non appliquée est pire qu'aucune : elle donne confiance sans protéger.
- `RESTRICT` sur la salle garde l'historique : supprimer une salle qui porte des réservations n'est pas du nettoyage.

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

## La table d'association, et quand elle devient une entité

- Sa clé primaire est composée des deux clés étrangères : la même paire ne peut pas exister deux fois, `UNIQUE constraint failed`.
- Elle ne contient que les deux clés : c'est ce qui la distingue d'une entité.
- Dès qu'elle porte une date, un rôle ou un état, elle devient une entité avec son propre `id`.
- Sur un emprunt, la paire n'est plus unique : la même personne peut emprunter le même livre deux fois, à deux dates.
- Une table d'association se traverse, elle ne se visite pas : `/livres/3/auteurs`, pas `/livre_auteur`.
- Une entité avec identifiant propre se visite : `/emprunts` existe, `/livre_auteur` non.

---

## `NULL` n'est pas une valeur

- `NULL` dit l'absence, pas zéro ni la chaîne vide : `0` et `""` sont des valeurs, et se comparent.
- `NULL = NULL` n'est pas vrai : toute comparaison avec `NULL` rend inconnu, et une ligne inconnue n'est pas rendue.
- La nullabilité se décide au schéma, colonne par colonne : ajoutée après coup, elle laisse des lignes sans réponse.
- Une colonne facultative dans la base et obligatoire dans le modèle d'entrée est une incohérence qui se paie à la première écriture.
- Une colonne facultative dans l'entrée et obligatoire en base oblige à décider qui comble le vide, et ce n'est pas la base.

---

## Choisir la nullabilité

- La valeur est-elle toujours connue à la création ? Si oui, `NOT NULL`.
- Son absence porte-t-elle un sens ? Une date de retour absente dit "en cours", une année de naissance absente dit "inconnue".
- L'API doit-elle distinguer "absent" de "vide" ? Sinon la nullabilité complique pour rien, et un défaut suffit.
- Le cas à éviter est la colonne nullable qui ne signifie rien : elle devient un champ optionnel que personne n'interprète.
- Une colonne nullable par choix se documente : `NULL = non rendu` vaut mieux qu'une convention implicite.

---

## Ce que les contraintes garantissent

| Contrainte | Ce qu'elle garantit | Ce qu'elle ne fait pas |
| --- | --- | --- |
| `PRIMARY KEY` | une ligne identifiée, unique et non NULL | rien sur le sens de la valeur |
| `NOT NULL` | une valeur toujours présente | rien sur sa validité |
| `UNIQUE` | aucune répétition de la valeur | rien sur le format ni la casse |
| `FOREIGN KEY` | la valeur existe dans la table visée | rien si le contrôle est désactivé |
| `CHECK` | une condition simple, à chaque écriture | rien qui dépende d'une autre table |
| `DEFAULT` | une valeur quand aucune n'est fournie | rien sur la suite |

- Un schéma déclaré n'est pas un schéma garanti : le type et la clé étrangère se vérifient avant de conclure.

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

## Le moteur, et son URL

- `create_engine("sqlite:///./mediatheque.db")` : le dialecte d'abord, la cible ensuite.
- `sqlite:///./fichier.db` désigne un fichier relatif, `sqlite:////chemin/absolu.db` un chemin absolu, `sqlite://` une base en mémoire.
- Le moteur ne se connecte pas à sa création : il garde un pool, ouvre à la demande et réutilise.
- On le crée une fois, au chargement du module, et on le partage comme un objet qui vit aussi longtemps que l'application.
- `echo=True` affiche le SQL émis : le moyen le plus court de voir ce que l'ORM écrit, et de vérifier quelles colonnes sont nullables.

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

## Trois gestes pour interroger

- `session.get(Auteur, 1)` lit par clé primaire.
- `session.exec(select(Auteur)).all()` rend une liste.
- `session.exec(select(Auteur).where(Auteur.nom == "Calvino")).one()` rend un objet, ou lève.

| Appel | Ligne absente |
| --- | --- |
| `session.get(Auteur, 99)` | `None` |
| `session.exec(...).first()` | `None` |
| `session.exec(...).one()` | `NoResultFound` |

- `session.exec` rend un objet de résultat, pas une liste : c'est lui qui offre `all`, `first` et `one`.
- `session.query`, héritée de SQLAlchemy, est marquée obsolète par SQLModel et émet un `DeprecationWarning`.

---

## Le `with` ne commit pas

- `add` place l'objet en attente : rien n'est envoyé à la base, et l'identifiant reste vide.
- `flush` envoie le SQL sans valider la transaction : c'est là que la base attribue l'identifiant, et qu'il devient lisible.
- `commit` valide et expire les objets ; `rollback` abandonne ce qui est en attente depuis le dernier `commit`.
- Sortir du `with` sans `commit` équivaut à un abandon : les modifications en attente sont perdues, sans message.
- `rollback` défait le travail de la base, pas celui de la mémoire : l'objet garde l'identifiant qu'il a reçu alors que la ligne n'existe plus.
- Après une erreur d'intégrité, la session reste dans un état invalide tant qu'on ne l'a pas remise à zéro.

---

## add, flush, commit, rollback

- `session.add(objet)` met en attente : rien n'est envoyé à la base, et l'identifiant reste `None`.
- `session.flush()` envoie le SQL sans valider : c'est là que la base attribue l'identifiant.
- `session.commit()` valide la transaction et expire les objets ; il appelle `flush` de lui-même.
- `session.rollback()` abandonne ce qui est en attente depuis le dernier `commit`.
- `rollback` défait le travail de la base, pas celui de la mémoire : l'objet Python garde l'identifiant reçu.
- Après une `IntegrityError`, le `rollback` est obligatoire : sans lui, la session reste invalide et toute requête suivante échoue.

---

## expire_on_commit, et l'objet détaché

- Par défaut `expire_on_commit` vaut `True` : les valeurs lues quittent l'objet au `commit`.
- Seul `_sa_instance_state` subsiste dans `__dict__` ; relire un attribut déclenche un `SELECT`.
- Si la session est fermée entre-temps, l'accès lève `DetachedInstanceError`.
- Trois sorties : lire ce qu'il faut dans la session et rendre un modèle de données, ouvrir avec `expire_on_commit=False`, ou rouvrir une session.
- `expire_on_commit=False` est un confort, pas une correction : les valeurs peuvent être périmées.
- Une relation ne se rafraîchit pas pareil : elle se charge à la demande, et le message parle de `lazy load`.

---

## La relation ne crée pas la colonne

- `Relationship` ne crée aucune colonne : c'est la clé étrangère qui la crée, et `back_populates` qui relie les deux sens.
- Une relation plusieurs-à-plusieurs passe par une table de liaison déclarée en `link_model` ; sa clé primaire est le couple.
- Après un `commit`, les valeurs chargées sont expirées : y accéder à nouveau déclenche une lecture, si la session est encore ouverte.
- Un objet lu hors de sa session est détaché : ses relations ne se chargent plus, et l'accès lève.
- Déclarer la relation et oublier la clé étrangère donne du code qui se lit bien et une base qui n'a aucune contrainte.

---

## back_populates, et le piège des guillemets

- `Relationship` ajoute un attribut Python, pas une colonne : il n'existe que dans le code.
- Il se déclare des deux côtés : `Auteur.livres` et `Livre.auteur` se nomment par `back_populates`.
- Une classe citée avant sa définition s'écrit entre guillemets : `list["Livre"]`.
- `auteur: "Auteur | None"` échoue au premier objet construit : `InvalidRequestError: ... failed to locate a name`.
- Les guillemets entourent le nom de classe seul, ou disparaissent quand la classe est déjà connue.
- `foreign_key="auteur.id"` nomme la table et la colonne ; l'annotation décide de la nullabilité.

---

## Plusieurs-à-plusieurs : link_model

- La table de liaison se déclare comme une table : deux clés étrangères en clé primaire composée.
- Les deux côtés citent `link_model=LivreEtiquette` et déclarent `back_populates` : une seule des deux déclarations ne suffit pas.
- Réinsérer le même couple lève `UNIQUE constraint failed: livreetiquette.livre_id, livreetiquette.etiquette_id`.
- Retirer une étiquette ne supprime ni le livre ni l'étiquette, seulement la ligne de liaison.
- Une table de liaison qui porte des données propres reste utilisable comme `link_model`.
- Le nom de table par défaut est le nom de classe en minuscules, sauf `__tablename__` déclaré.

---

## Créer les tables, et ce que create_all ne fait pas

- `SQLModel.metadata.create_all(engine)` crée les tables absentes du fichier de base.
- Il ne modifie aucune table existante : une colonne ajoutée au modèle n'apparaît pas en base.
- Il ne remplace pas une migration : suffisant en développement, insuffisant ailleurs.
- Une base jetable s'ouvre sur `sqlite://`, ou sur un fichier supprimé avant l'essai.
- `PRAGMA foreign_keys = ON` se pose à chaque connexion : sans lui, `ondelete` ne s'applique pas.
- `echo=True` sur le moteur montre le DDL réellement exécuté.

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

## Trois refus à ne pas confondre

| Situation | Code | Ce que le client comprend |
| --- | --- | --- |
| corps incomplet, type faux, hors bornes, plage inversée | `422` | sa charge utile est invalide, il la corrige |
| identifiant inconnu dans l'adresse | `404` | la ressource visée n'existe pas |
| corps valide, contredit l'état de la base | `409` | sa demande est correcte, le moment ne l'est pas |

- Le `422` porte l'enveloppe unique, avec la liste des champs en cause sous `details`.
- Un `409` porte son code et son message, sans autre clé : `salle_indisponible`, `capacite_depassee`, `annulation_tardive`.
- Une route qui ne peut produire aucun des trois n'a pas encore de contrat.

---

## Vérifier avant d'insérer ne suffit pas

- Un `SELECT` avant l'`INSERT` améliore le message, il ne garantit rien.
- Entre les deux, une autre requête peut insérer la même ligne : les deux passent le test, et l'un des deux `commit` échoue.
- L'ordre de priorité : la contrainte de table d'abord, le test préalable ensuite, la trappe `IntegrityError` enfin.
- `IntegrityError` vient de `sqlalchemy.exc` et se traduit en `409`, au même endroit que les autres refus.
- Le message mesuré pour un recouvrement : "Cette salle est déjà réservée sur cette plage."
- Un doublon et un recouvrement sont deux règles distinctes, pas une seule vérifiée deux fois.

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

## Le chargement différé, et le N+1

- `reservation.salle.nom` dans une boucle charge une salle par élément.
- Cent réservations sur cent salles donnent cent une requêtes ; sur cinq salles, six.
- Les données sont justes, le coût ne l'est pas, et rien ne le signale.
- `selectinload(Reservation.salle)` charge toutes les salles en une seconde requête, quel que soit le nombre de lignes.
- Lire une relation sur un objet détaché lève une erreur de chargement : la route doit charger ce qu'elle sérialise.

---

## Supprimer un parent qui a des enfants

- La base applique l'action déclarée sur la clé étrangère : `RESTRICT`, `CASCADE` ou `SET NULL`.
- L'ORM décide de ce qu'il envoie : sans `passive_deletes`, il détache les enfants en mettant leur clé à `NULL`, et le `RESTRICT` ne protège plus rien.
- `passive_deletes="all"` lui dit de ne pas s'en mêler et de laisser la base trancher.
- Votre code traduit le refus : `IntegrityError` avec `FOREIGN KEY constraint failed`, après un `rollback`.
- Le contrat de cette API ne porte pas de route de suppression de salle : elle n'a pas de sens tant que des réservations existent.

---

## Ce que l'ORM ne fait pas

- Il ne décide pas de l'ordre des lignes : sans `order_by`, aucun ordre n'est garanti.
- Il n'applique pas les contraintes qu'il n'a pas déclarées : la base reste le dernier juge.
- Il ne traduit pas ses erreurs : `IntegrityError` remonte en `500` tant que personne ne la traduit.
- Il ne charge pas ce qu'on ne lui demande pas : la relation se paie à la lecture.
- Il n'isole pas deux transactions concurrentes pour vous : c'est le rôle de la base.
- `where()` envoie la valeur comme paramètre lié, jamais concaténée dans le texte SQL : c'est ce qui ferme l'injection.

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

## Ce qui se dégrade dans un fichier unique

- Les routes se cherchent : la table des routes n'est plus lisible d'un coup d'oeil.
- Les responsabilités se mélangent : la chaîne de connexion côtoie les règles métier.
- Le code se répète : `with Session(engine) as session:` revient dans chaque route.
- Le troisième point est le plus coûteux, parce qu'il ne se voit pas : chaque copie est une occasion d'oublier `commit`, `refresh` ou la fermeture.
- Un fichier unique reste la bonne forme pour une API de trois routes : le seuil n'est pas un nombre de lignes.

---

## Une responsabilité par dossier

| Dossier | Responsabilité | Ce qu'il ne fait pas |
| --- | --- | --- |
| `app/routers/` | exposer des routes HTTP | écrire du SQL, lire l'environnement |
| `app/models/` | décrire tables et schémas d'échange | ouvrir une session, connaître une route |
| `app/db/` | fournir un moteur et une session | contenir des règles métier |
| `app/conf/` | lire la configuration | décider quoi faire d'une base absente |

- Chaque dossier importé porte un `__init__.py` : sans lui, `from app.routers import reservations` échoue.
- Un dossier dont la responsabilité ne se nomme pas en une phrase est un dossier à supprimer, pas à remplir.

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

## Le fichier principal assemble

- `app = FastAPI(title="Réservation de salles")`, puis un `include_router` par domaine.
- FastAPI concatène les préfixes dans l'ordre du montage : `API_PREFIX` puis le préfixe du routeur.
- `main.py` ne connaît ni la base ni les modèles : il assemble.
- Le chemin vide `""` d'un routeur donne `/reservations` ; `"/"` donnerait `/reservations/` et une redirection `307`.
- `tags=[...]` regroupe les routes par section dans `/docs` et dans `/openapi.json`.
- `SessionDep` remplace la signature `session: Session = Depends(get_session)` : la route ne nomme plus la dépendance.

---

## Le `.env.example`, et ce qui ne se commite pas

- `.env` est propre à chaque machine et ne se commite pas ; `.env.example` publie la forme attendue, sans valeur sensible.
- `.gitignore` contient au minimum `.env`, `__pycache__/`, `*.pyc` et `data/`.
- Un nouveau venu copie le modèle, adapte et démarre ; sans lui, il lit le code pour deviner les variables, et il en oublie une.
- Une variable déjà définie dans l'environnement réel garde la priorité sur le fichier : `load_dotenv()` ne l'écrase pas.
- Un secret écrit dans un fichier versionné est un secret perdu, même s'il est retiré au commit suivant.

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

## Variable absente : silence ou erreur

- `os.environ.get("DATABASE_URL")` rend `None` si la variable manque.
- `os.environ["DATABASE_URL"]` lève `KeyError` : le démarrage échoue, ce qui est parfois exactement ce qu'on veut.
- Un repli silencieux convient à une valeur locale sans risque ; il est dangereux pour un secret ou un hôte de production.
- Le module de configuration lit l'environnement une fois, à l'import, et expose des valeurs déjà typées.
- Le reste du code n'appelle plus `os.environ` : une seule porte, un seul endroit à relire.

---

## Ce qui peut tourner à l'import

- Lire une variable d'environnement est une opération locale, sans réseau ni fichier de données : acceptable à l'import.
- Ouvrir une connexion, appeler un service ou créer les tables à l'import rend le module impossible à importer sans effet.
- Un test qui importe l'application hérite alors de tout ce que l'import a fait.
- `create_all` vit dans `app/db/init.py` et s'appelle par `python -m app.db.init`, jamais au chargement du module.
- Un import qui échoue faute de base n'est pas un défaut du code : c'est un défaut de l'import.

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

## Un test, trois temps

- Mise en place : un état de départ connu, une base vide, un client.
- Action : un seul appel, avec des valeurs choisies.
- Vérification : les assertions, d'abord sur le code, ensuite sur le corps.
- Un test écrit après coup passe souvent du premier coup : le rouge d'abord prouve qu'il regarde quelque chose.
- `pytest` découvre les fichiers `test_*.py` et les fonctions `test_*` ; un `assert` ordinaire suffit.
- `python -m pytest -q` rend un résumé court, et le nom du test qui a échoué.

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

## Ce que le client de test fait vraiment

- `TestClient(app)` fabrique une requête et la remet directement à l'application, dans le même processus.
- Aucun port n'est ouvert, aucun uvicorn n'est lancé, aucun paquet ne traverse une carte réseau.
- Le chemin reste complet : routage, dépendances, validation, sérialisation, gestion des erreurs.
- Seul le transport est court-circuité : un test vert prouve que l'application répond, pas qu'elle démarre.
- `client.post(url, json={...})` pose `Content-Type: application/json` ; `reponse.json()`, `reponse.status_code` et `reponse.text` rendent le reste.

---

## Trois assertions pour une création

- `assert reponse.status_code == 201` prouve que la route existe et que l'écriture a abouti.
- `assert corps["salle_id"] == 1` prouve que le corps envoyé a été lu, et non ignoré.
- `assert "id" in corps` prouve que la réponse porte la ressource créée, pas un accusé de réception vide.
- Un test qui n'affirme que le `201` passe sur une API qui accepte le corps et le jette.
- Un refus se lit de la même façon : le code, puis le `type` et le `loc` du premier élément de `detail`.

---

## Une base de test, et pourquoi StaticPool

- `create_engine("sqlite://", connect_args={"check_same_thread": False}, poolclass=StaticPool)` ouvre une base en mémoire.
- `StaticPool` garde une seule connexion : sans lui, une base en mémoire rouverte par une autre connexion serait une base neuve, donc vide.
- `app.dependency_overrides[get_session] = _session_de_test` remplace la dépendance sans toucher au code de l'application.
- Le remplacement est consulté à chaque requête, pas à la construction du client : ce qui compte est qu'il soit en place avant l'appel.
- `drop_all` avant `create_all` remet chaque test à zéro ; le moteur, lui, vit aussi longtemps que le processus.

---

## Ce que la base de test ne prouve pas

- Le schéma vient du code, pas de la base réelle : une migration oubliée n'apparaît pas ici.
- SQLite n'impose pas les clés étrangères par défaut : une insertion pointant vers une salle absente passe sans erreur.
- Deux tests peuvent se voir : l'isolation dépend de `drop_all`, pas de la structure du test.
- Aucune couverture n'est mesurée : une route jamais appelée ne laisse aucune trace dans le résumé.
- Le transport n'est pas testé : ni port, ni uvicorn, ni conteneur.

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

## Les sept instructions du Dockerfile

| Instruction | Rôle |
| --- | --- |
| `FROM` | l'image de départ |
| `ENV` | des variables valables à la construction et à l'exécution |
| `WORKDIR` | le répertoire de travail, point d'ancrage des chemins relatifs |
| `COPY` | des fichiers du projet dans l'image |
| `RUN` | une commande pendant la construction |
| `EXPOSE` | le port écouté, à titre documentaire |
| `CMD` | la commande lancée au démarrage |

- `RUN pip install --no-cache-dir -r requirements-dev.txt` installe les dépendances dans l'image.
- Les dépendances se copient et s'installent avant le code : la couche reste réutilisée tant que les fichiers ne changent pas.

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

## 0.0.0.0, et EXPOSE n'ouvre rien

- Par défaut, uvicorn écoute sur `127.0.0.1`, qui dans un conteneur est la boucle locale du conteneur.
- `--host 0.0.0.0` attache le serveur à toutes les interfaces et rend la publication utile.
- Contrôle immédiat : si la ligne de démarrage affiche `127.0.0.1`, le port publié ne joindra rien.
- `EXPOSE 8000` documente le port, il ne le publie pas : seule la publication `-p` ou `ports:` le rend joignable.
- Un oubli de publication ne produit aucune erreur : la requête n'arrive simplement jamais.
- `PYTHONUNBUFFERED=1` empêche Python de retenir sa sortie : sans elle, les journaux arrivent en retard ou pas du tout avant l'arrêt.
- `.dockerignore` exclut `.git`, `.venv`, `__pycache__`, `.env` et `data`, mais garde `tests`, que l'atelier exécute dans l'image.

---

## Variables, journaux, arrêt propre

- La configuration entre par l'environnement : la même image sert au poste et dans le conteneur, et l'adresse de la base décide du reste.
- Suivre la sortie d'un service se fait depuis l'hôte ; un arrêt qui coupe la sortie ne prouve pas que l'application s'est arrêtée proprement.
- Un signal d'interruption demande au serveur de fermer les connexions en cours avant de rendre la main.
- Dans un réseau de services, un service joint l'autre par son nom, pas par la boucle locale : la boucle locale, dans un conteneur, c'est le conteneur.
- Publier un port sur un autre port de l'hôte change l'adresse d'entrée, pas les routes : le contrat commence après le port.

---

## Un fichier Compose, et deux réseaux qui n'en sont pas un

- `build: .` construit depuis le Dockerfile du dossier courant ; `ports: "8000:8000"` publie le port de l'hôte vers le conteneur.
- `environment` fixe la configuration dans le conteneur ; `volumes` monte un dossier de l'hôte.
- C'est le montage, et lui seul, qui fait survivre la base à la suppression du conteneur.
- Dans un conteneur, `localhost` désigne le conteneur lui-même, pas le poste qui l'héberge.
- Entre deux services d'un même fichier, l'adresse est le nom du service, résolu par Docker.
- La clé `version:`, longtemps en tête de ces fichiers, est obsolète : Compose l'ignore et affiche un avertissement.

---

## Lire les journaux, arrêter proprement

- `docker compose logs api` rend l'historique, `--tail 50` le limite, `-f` le suit en continu.
- `stop` arrête les conteneurs et les laisse ; `down` les supprime avec le réseau ; `down -v` supprime en plus les volumes nommés.
- Un dossier de l'hôte monté n'est pas un volume : `down -v` ne le touche pas.
- Docker envoie `SIGTERM`, laisse un délai de grâce de dix secondes, puis tue : uvicorn écoute le signal.
- `docker compose run --rm api python -m pytest` lance les tests dans l'environnement de l'image.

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

