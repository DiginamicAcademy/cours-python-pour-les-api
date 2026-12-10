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
  section footer { font-size: 0.68em; color: #c8c4d0; left: 70px; right: 70px; bottom: 32px; border-top: 1px solid #3a3542; padding-top: 6px; }
  section tr, section td { background-color: transparent !important; }
  section th { background-color: #272133 !important; font-weight: bolder; }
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
header: "Python pour les API"
footer: "![height:20px](assets/Logo-diginamic-color-blk.png)"
---

<!-- _class: lead -->
<!-- _header: "" -->
<!-- _paginate: false -->

<!-- _footer: "**API** : interface de programmation : ce qu'un programme expose a un autre, sous contrat." -->
# Python pour les API

## Du contrat d'interface à l'API qui tourne en local

---

<!-- _footer: "**API** : interface de programmation : ce qu'un programme expose a un autre, sous contrat." -->
## Une API, un fil conducteur

Le module travaille sur **une seule API**, celle de la réservation de salles, et ne la remplace jamais.

- **Deux ressources** : `salle` (nom de 1 à 60 caractères, capacité de 1 à 500) et `reservation` (salle, début, fin, demandeur, effectif, unicité du couple salle et début).
- **Six routes**, sans préfixe : deux sur les salles, trois sur les réservations, une sur la relation.
- **Quatre refus métier**, une enveloppe `code` et `message` : `salle_deja_connue`, `salle_indisponible`, `capacite_depassee`, `annulation_tardive`.
- Chaque chapitre ajoute **une couche**, et le suivant suppose la précédente en place.

---

<!-- _footer: "**HTTP** : protocole requete et reponse sans etat, ou une methode dit l'intention." -->
## Ce que couvre ce module

- **Lire un échange HTTP** : méthode, adresse, statut, corps, et ce que chacun engage.
- **Écrire des routes FastAPI**, de la première route en mémoire au routeur assemblé.
- **Déclarer un contrat avec Pydantic** : ce qui entre est validé, ce qui sort est filtré.
- **Persister avec SQLModel** : modèle, session, requête, base SQLite, conteneur.

---

<!-- _footer: "**REST** : style d'architecture : ressources nommees, methodes, aucun etat garde cote serveur." -->
## Le programme du module

| # | Chapitre |
| --- | --- |
| 01 | Ce qu'est une API |
| 02 | HTTP et REST pour les API |
| 03 | JSON et première API avec FastAPI |
| 04 | Routes, paramètres et documentation automatique |
| 05 | Pydantic : validation et sérialisation |
| 06 | Construire un CRUD et choisir les codes HTTP |
| 07 | Erreurs, exceptions et validation métier |
| 08 | Modélisation relationnelle pour une API |
| 09 | SQLModel : tables, relations et sessions |
| 10 | CRUD persistant et requêtes |
| 11 | Configuration et structure d'un projet d'API |
| 12 | Tests de base avec pytest et TestClient |
| 13 | Rappel Docker et exécution locale |

---

<!-- _class: intercalaire -->
<!-- header: "01 - Ce qu'est une API" -->
<!-- _header: "" -->

# 01 - Ce qu'est une API

## I. Une interface qui publie ce qu'elle cache

- Un programme qui en appelle un autre
- API locale, bibliothèque et API web
- Client, serveur, ressource et représentation
- Ce qu'une API ne garantit pas

---

## II. Un appel, deux programmes, un contrat

![Un client envoie une requête, le serveur répond, une ressource est lue ou écrite](assets/deck/ch01-contrat.svg)

| Ce qui entre | Ce qui sort | Ce qui échoue |
| --- | --- | --- |
| `{"nom": "Atlantique", "capacite": 12}` | `{"id": 1, "nom": "Atlantique", "capacite": 12}` | `422` champ manquant, `409` nom déjà pris |

- Le code appelant ne voit qu'une **signature** : derrière, tout peut changer.
- Ce qui n'est pas dans la signature peut changer ; le reste est un **engagement**.

---

## III. Quatre choses que le réseau ajoute

- La latence : la réponse arrive en millisecondes, ou pas du tout.
- La panne partielle : le serveur a traité, la réponse s'est perdue.
- Le décalage de version : le service évolue sans vous demander.
- L'observabilité limitée : le client voit ce qu'on accepte de lui montrer.

Ces quatre contraintes expliquent la suite : codes de statut, contrat documenté, tests, gestion des refus.

---

## IV. Trois niveaux sous le même mot

| Niveau | Qui appelle qui | Ce qui circule | Ce qui peut échouer |
| --- | --- | --- | --- |
| fonction | un module appelle une fonction du même programme | des objets Python | une exception |
| bibliothèque | votre code appelle un paquet installé | des objets, des fichiers | une exception, une version incompatible |
| API web | un programme en appelle un autre, ailleurs | du texte : adresse, en-têtes, corps | une panne, une latence, un contrat qui change |

La question de fond ne change pas : que fournit-on, que reçoit-on, que se passe-t-il quand cela se passe mal. Seul le coût de l'échec change.

---

## V. Une API n'est pas un site

| | Un site | Une API |
| --- | --- | --- |
| Destinataire | un humain | un programme |
| Ce qui compte | l'apparence | le contrat |
| Ce qui circule | des pages | des données |
| Comment on juge | à l'oeil | à la réponse |

Un site se juge à l'oeil, une API se juge à son contrat.

---

<!-- _footer: "**JSON** : format texte a six types de valeur, celui que l'API echange." -->
## VI. Quatre mots, et ce que le client ignore

![Le client sait ce qu'il demande et ce qu'il reçoit ; le serveur seul sait comment il a trouvé la ressource](assets/deck/ch01-quatre-mots.svg)

- Client : celui qui demande. Serveur : celui qui détient et décide.
- Ressource : ce dont on parle, désignée par un nom stable.
- Représentation : la forme envoyée de cette ressource, ici un document JSON.
- Le client ignore comment le serveur l'a trouvée : c'est ce qui laisse le serveur libre de changer.

---

<!-- _footer: "**URI** : identifiant d'une ressource ; l'URL en est une forme, qui dit aussi comment la joindre." -->
## VII. Ressource, représentation, URI

- La salle A101 reste la même quelle que soit la façon de la demander.
- Une représentation la décrit à un instant, dans un format : JSON, XML ou HTML.
- Deux clients peuvent demander deux formats de la même ressource, les deux sont légitimes.
- Une représentation est une photographie : rien ne garantit que la suivante sera identique.
- Une URI identifie la ressource ; une URL dit en plus comment la joindre.

---

<!-- _footer: "**HTTP** : protocole requete et reponse sans etat, ou une methode dit l'intention." -->
## VIII. Trois familles d'API web

| Famille | Principe | Où on la rencontre |
| --- | --- | --- |
| REST | des ressources nommées par des adresses, les méthodes HTTP, un échange sans état | services web, API publiques |
| GraphQL | une seule adresse, le client énumère les champs qu'il veut | interfaces qui agrègent plusieurs sources |
| SOAP | des documents XML décrits par un contrat WSDL | systèmes d'entreprise anciens, banques |

REST est retenu ici pour trois raisons : il s'appuie sur HTTP, il se documente automatiquement, il se lit dans un navigateur.

---

## IX. Six choses qu'une API ne garantit pas

- La vérité des données : elle les rend disponibles, leur exactitude dépend de la base.
- L'identité de l'appelant : sans authentification, n'importe quel programme appelle.
- La stabilité du contrat : un champ peut disparaître, d'où les versions.
- La fraîcheur : une réponse peut venir d'un cache et dater de plusieurs minutes.
- De répondre : le réseau, le serveur, un service interne peuvent faire défaut.
- Que sa documentation dit vrai : elle décrit une intention, seul un test constate.

Ce qui n'est pas vérifié est supposé, et une supposition ne se transmet pas à un utilisateur.

---

<!-- _class: exercise -->

## X. Exercices du chapitre 01

Énoncés et corrigés : [exercices 1 et 2](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/01-ce-qu-est-une-api.md#01-exercices).

- 1\. Trois interfaces, trois contrats : les entrées, la sortie, les cas d'échec, et ce que votre code peut corriger.
- 2\. Les quatre étapes d'un échange, ce que le client sait à chacune, et une représentation possible de la réponse.
---

<!-- _class: intercalaire -->
<!-- header: "02 - HTTP et REST pour les API" -->
<!-- _header: "" -->

<!-- _footer: "**REST** : style d'architecture : ressources nommees, methodes, aucun etat garde cote serveur." -->
# 02 - HTTP et REST pour les API

## I. Ce qu'une requête demande, ce qu'une réponse engage

- Requête et réponse
- Méthodes et idempotence
- Familles de codes de statut
- Ressources, collections et conventions REST

Exercices 3 à 5.

---

## II. Un message, trois parties

![La même charpente des deux côtés : une ligne de départ, des en-têtes, une ligne vide, un corps qui peut manquer](assets/deck/ch02-message.svg)

- La ligne de départ porte la méthode, la cible et la version.
- Les en-têtes décrivent le message, ils ne portent pas les données.
- Le corps est facultatif : une requête `GET` n'en a pas.

---

## III. La requête

```http
GET /livres/42 HTTP/1.1
Host: api.mediatheque.example
Accept: application/json
```

- `GET` est la méthode : l'intention, ici lire sans modifier.
- `/livres/42` est la cible : le chemin de la ressource sur ce serveur.
- `Host` est obligatoire en HTTP/1.1 : une adresse IP peut héberger plusieurs services.
- `Accept` annonce le format que le client sait lire.

---

<!-- _footer: "**JSON** : format texte a six types de valeur, celui que l'API echange." -->
## IV. La réponse

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id": 42, "titre": "Les Villes invisibles", "disponible": false}
```

- `200` est le code de statut, `OK` sa phrase de raison.
- `Content-Type` annonce le format du corps : ici du JSON.
- Le corps porte la représentation de la ressource.
- La phrase de raison est décorative : les clients lisent le code.

---

## V. Ce que la réponse ne dit pas

- Un `200` dit que la demande a été traitée ; pas que l'écriture est durable.
- Sans réponse, le client ignore si l'opération a eu lieu.
- Rien dans le protocole ne répare une réponse perdue.
- Le seul juge : l'état du serveur relu, pas l'absence d'erreur.

---

## VI. L'anatomie d'une adresse

![Une adresse se lit de gauche à droite : protocole, hôte, chemin, paramètres, et une ancre qui ne part jamais](assets/deck/ch02-uri.svg)

- Les paramètres après `?` ne sont pas hiérarchiques : leur ordre n'a pas de sens.
- Le fragment ne quitte pas le navigateur : ce qui le suit n'est jamais transmis.

---

## VII. Découper une adresse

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

- `parse_qs` rend des listes : `{'du': ['2026-12-01']}`, pas une chaîne.

---

## VIII. Les en-têtes de la requête

| En-tête | Ce qu'il dit |
| --- | --- |
| `Host` | quelle adresse a été demandée |
| `Accept` | quel format le client sait lire |
| `Authorization` | qui appelle |

- Le nom est insensible à la casse : `Content-Type` et `content-type` sont le même champ.
- Les en-têtes ne portent pas les données métier : un catalogue ne passe pas par là.

Ces trois-là sont écrits par le client : ils décrivent sa demande.

---

## IX. Les en-têtes de la réponse

| En-tête | Ce qu'il dit |
| --- | --- |
| `Content-Type` | comment lire le corps |
| `Location` | l'adresse de la ressource créée, au `201` |
| `Allow` | les méthodes admises ici, au `405` |
| `WWW-Authenticate` | comment s'authentifier, au `401` |

Le serveur les écrit, sauf `Content-Type`, écrit par celui qui émet le corps.

---

## X. Ce que le corps peut contenir

| Ce qu'on envoie | `Content-Type` |
| --- | --- |
| du JSON | `application/json` |
| un formulaire | `application/x-www-form-urlencoded` |
| un fichier | `multipart/form-data` |

- Sans `Content-Type`, le corps n'est qu'un tas d'octets.

---

## XI. Quand il n'y a pas de corps

- Un `GET` n'a pas de corps : les filtres vont dans la chaîne de requête.
- Un `204` n'a pas de corps : y écrire un document est une contradiction.
- Un corps absent et un corps vide ne se lisent pas de la même façon.
- Le corps se lit après le statut : un `422` en a un, un `204` non.

---

## XII. Sept méthodes, deux adjectifs

| Méthode | Intention | Sûre | Idempotente |
| --- | --- | --- | --- |
| `GET` | lire | oui | oui |
| `HEAD` | lire les en-têtes | oui | oui |
| `OPTIONS` | ce qui est permis | oui | oui |
| `POST` | créer | non | non |
| `PUT` | remplacer | non | oui |
| `PATCH` | modifier | non | non garantie |
| `DELETE` | supprimer | non | oui |

- Sûre : la requête ne modifie rien côté serveur.
- Idempotente : rejouée, elle laisse le serveur dans le même état.

---

## XIII. Qui choisit l'adresse

![Sur un POST le serveur attribue l'identifiant et le rend dans Location ; sur un PUT le client impose l'adresse](assets/deck/ch02-post-put.svg)

- Un `PUT` n'est pas une fusion : les champs absents du corps ne sont pas conservés.
- Pour ne changer qu'un champ, c'est `PATCH`.

---

## XIV. Rejouer après une coupure

![Après une coupure la réponse manque : une méthode idempotente se rejoue, un POST se vérifie d'abord](assets/deck/ch02-rejeu.svg)

- Rejouables sans vérification : `GET`, `PUT`, `DELETE`.
- Un `POST` rejoué peut créer deux fois la même chose.
- L'idempotence porte sur l'effet, pas sur la réponse : un second `DELETE` rend `404`.

---

## XV. Cinq classes, et qui doit agir

| Classe | Sens | Qui agit |
| --- | --- | --- |
| `1xx` | information | la pile réseau |
| `2xx` | succès | personne |
| `3xx` | redirection | le client |
| `4xx` | requête en cause | le client |
| `5xx` | serveur en cause | le serveur |

Le code est le seul élément que tout client interprète, même écrit pour une autre API.

---

## XVI. Ce que le premier chiffre dit

![Tout code se lit en deux temps : la classe dit qui doit agir, les deux chiffres suivants disent ce qui s'est passé](assets/deck/ch02-classes.svg)

- `417` se traite sans connaître son nom : la classe suffit.
- La frontière `4xx`/`5xx` dit qui doit agir, pas à quel point c'est grave.
- Un `500` pour un identifiant mal formé envoie l'exploitant chercher une panne absente.

---

## XVII. Les codes de succès

| Code | Quand l'employer |
| --- | --- |
| `200` | succès avec un corps |
| `201` | ressource créée, avec `Location` |
| `202` | accepté, traitement non terminé |
| `204` | succès sans corps, après un `DELETE` |

- Le code de succès accompagne l'intention de la route : il ne se choisit pas après coup.

---

## XVIII. Les codes de refus

| Code | Quand l'employer |
| --- | --- |
| `400` | requête malformée |
| `401` | pas d'authentification |
| `403` | authentifié, sans le droit |
| `404` | la ressource n'existe pas |
| `409` | la demande contredit l'état |
| `415` | format du corps refusé |
| `422` | contenu refusé |
| `500` | erreur non prévue |

---

## XIX. Trois couples à ne pas confondre

| Couple | Ce que chacun veut dire |
| --- | --- |
| `401` / `403` | pas d'authentification / identité connue, droit manquant |
| `400` / `422` | requête malformée / corps bien formé, contenu refusé |
| `415` / `422` | format du corps refusé / contenu refusé |

---

## XX. Ce qui vient du cadre, et ce qui vient de vous

- `422` vient du cadre sur un corps invalide, `400` jamais : votre code le lève.
- Rendre `200` avec un échec dans le corps : le statut est l'information de la machine.
- `404` pour une adresse inconnue et pour un identifiant absent ne dit pas la même chose.

---

## XXI. REST est un style, pas un protocole

- Un style d'architecture décrit par Roy Fielding, ni norme ni certification.
- Il repose sur HTTP sans l'inventer : méthodes, codes et en-têtes existaient avant.
- Une API peut s'appeler REST sans tenir ses contraintes.
- Ce qui engage l'appelant reste le contrat.

---

## XXII. Une ressource est un nom, pas un verbe

| Adresse | Verdict | Pourquoi |
| --- | --- | --- |
| `/salles` | correct | une collection |
| `/salles/12` | correct | un élément de la collection |
| `/getSalle?id=12` | à éviter | le verbe est dans l'adresse |
| `/salles/12/supprimer` | à éviter | `DELETE` dit déjà l'intention |
| `/salles/12.json` | à éviter | le format se négocie par `Accept` |

La convention se choisit une fois et se relit dix fois : c'est le client qui gagne.

---

## XXIII. La table des routes d'une ressource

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

## XXIV. Relations, filtres, actions

| Ce qu'on veut | Où le mettre | Exemple |
| --- | --- | --- |
| une relation | une sous-collection, un niveau | `GET /salles/12/reservations` |
| un filtre, un tri | la chaîne de requête | `GET /reservations?du=2026-12-01` |
| une action sur une ressource | la méthode, sur son adresse | `DELETE /reservations/8` |
| un verbe | nulle part | `POST /annuler-reservation` |

- Une route d'action inévitable se documente : méthode, corps attendu, réponses possibles.

---

## XXV. Sans état : le serveur ne garde rien

![Deux instances servent la même requête sans se souvenir de rien, seul l'état des données vit dans la base](assets/deck/ch02-sans-etat.svg)

- Le serveur ne conserve rien de la requête précédente.
- Chaque requête porte ce qu'il faut pour être traitée, identité comprise.
- Il peut redémarrer ou changer d'instance sans perdre le fil.
- À l'écriture, deux requêtes simultanées ne partagent rien : la base tient l'atomicité.

---

## XXVI. Deux états à ne pas confondre

| | État des données | État de session |
| --- | --- | --- |
| Où il vit | dans la base | dans la requête, porté par un jeton |
| Ce qu'il porte | ce que le service sait | qui appelle, et ce qu'il a déjà fait |
| Qui le détient | tous les serveurs | un seul client, qui le renvoie |

- Un protocole sans état simule une conversation : le client rappelle son identité.

---

## XXVII. Le piège du cache en mémoire

```python
compteur = 0  # une variable de module, recréée à chaque démarrage


def prochain_numero() -> int:
    global compteur
    compteur += 1
    return compteur
```

- Un processus, un compteur : sur un poste, ce code marche.
- Deux processus, deux compteurs ; après un redémarrage, il repart de zéro.
- Ce qui doit survivre à une requête appartient à la base, ou au client.

---

## XXVIII. Ce que le sans état impose

- Une requête se comprend seule, sans consulter l'historique.
- Tout ce qui identifie l'appelant voyage dans la requête.
- Une ligne de journal doit suffire à reconstituer un incident.

C'est cette propriété qui rend l'idempotence exploitable.

---

<!-- _class: exercise -->

## XXIX. Exercices du chapitre 02

Énoncés et corrigés : [exercices 3 à 5](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/02-http-et-rest.md#02-exercices).

- 3\. Lire un échange HTTP : qui écrit chaque en-tête, et ce qu'on peut rejouer.
- 4\. Corriger méthode et code : six erreurs, une justification par ligne.
- 5\. Les routes d'une médiathèque : idempotence, rejeu, routes écartées.

---

<!-- _class: intercalaire -->
<!-- header: "03 - JSON et première API avec FastAPI" -->
<!-- _header: "" -->

<!-- _footer: "**FastAPI** : cadre d'API web pour Python, bati sur Starlette et Pydantic." -->
# 03 - JSON et première API avec FastAPI

## I. Un format strict, un cadre qui documente

- Types JSON et correspondance avec Python
- Créer une application et déclarer une route
- Lire la documentation automatique
- Lancer le serveur de développement

Exercices 6 et 7.

---

## II. Pourquoi un format, et pourquoi celui-là

- Ce qui circule sur le réseau est du texte : sans convention, aucune structure.
- JSON est compact, se lit sans outil, et Python le traite sans dépendance.
- XML, plus verbeux et validé par un schéma séparé, subsiste dans les systèmes anciens.

---

## III. Six types de valeur, et rien d'autre

| Type JSON | Exemple | Type Python après `json.loads()` |
| --- | --- | --- |
| objet | `{"id": 42}` | `dict`, dont les clés sont toujours des chaînes |
| tableau | `[12, 17]` | `list` |
| chaîne | `"Café"` | `str` |
| nombre | `12`, `12.5` | `int` si l'écriture est entière, `float` sinon |
| booléen | `true`, `false` | `bool` |
| null | `null` | `None` |

Une salle, une réservation, un document entier : toujours une composition de ces six types.

---

## IV. Un aller-retour, deux structures

![json.loads défait le texte, json.dumps le refait, et un tuple, un set ou un datetime ne revient pas intact](assets/deck/ch03-aller-retour.svg)

- `json.loads` défait le texte, `json.dumps` le refait.
- Ce qui sort de Python n'y revient pas forcément identique.

---

## V. Trois écritures que JSON refuse

```python
import json

json.loads('{"id": 42,}')          # la virgule finale est refusée
json.loads('{"id": 42} // fin')    # le commentaire est refusé
json.loads("{'id': 42}")           # les guillemets simples sont refusés
```

Python tolère ces trois écritures dans son propre code, JSON n'en tolère aucune.

---

## VI. Deux choses que JSON ne sait pas écrire

- Pas de type date : une date voyage en chaîne, au format ISO 8601.
- Pas de type binaire : aucun octet brut dans un document JSON.
- Convertir dans les deux sens est votre affaire, à l'entrée comme à la sortie.

---

## VII. Un nombre n'a ni entier ni flottant

- La RFC 8259 n'en définit que la syntaxe, pas la représentation mémoire.
- Python choisit `int` ou `float` à la lecture, selon l'écriture.
- En JavaScript, `0.1 + 0.2` vaut `0.30000000000000004`.
- Pour de l'argent, on transporte des centimes entiers.

---

## VIII. Ce que `json.dumps` convertit en silence

```python
import json

print(json.dumps({"tags": ("roman", "italien")}))  # {"tags": ["roman", "italien"]}
print(json.dumps({1: "x"}))                       # {"1": "x"}
print(json.dumps({"titre": "Café"}))              # {"titre": "Caf\u00e9"}
```

- Un `tuple` devient un tableau : la distinction ne survit pas au format.
- Une clé qui n'est pas une chaîne est convertie en chaîne, sans avertissement.
- Les accents sont échappés par défaut ; `ensure_ascii=False` les garde lisibles.

---

## IX. Ce que `json.dumps` refuse

```python
import json
from datetime import datetime

json.dumps({"quand": datetime.now()})
# TypeError: Object of type datetime is not JSON serializable
```

- La conversion se fait avant l'appel : `isoformat()`, ou `list()` pour un ensemble.
- Un `set` et un `Decimal` n'ont pas davantage de représentation.
- `default=str` évite l'exception : acceptable pour un journal, dangereux pour un contrat.

> Ce qui n'est pas sérialisable se décide, il ne se contourne pas.

---

<!-- _footer: "**Pydantic** : bibliotheque qui valide et serialise a partir des annotations de type." -->
## X. Deux bibliothèques, un cadre

![Starlette traite les requêtes, Pydantic valide les données, FastAPI câble les deux et produit le schéma](assets/deck/ch03-anatomie.svg)

- Starlette traite les requêtes : routage, réponses, asynchrone.
- Pydantic valide et sérialise à partir des annotations de type.
- FastAPI n'implémente ni HTTP ni la validation : il assemble et épargne le câblage.

---

<!-- _footer: "**FastAPI** : cadre d'API web pour Python, bati sur Starlette et Pydantic." -->
## XI. Trois lignes, et une application existe

`main.py`

```python
from fastapi import FastAPI

app = FastAPI()
```

- `app` est l'objet que le serveur ira chercher, sous la forme `module:app`.
- L'import ne déclenche aucun effet de bord : rien ne se connecte, rien ne s'écrit.
- La convention cherche un objet `app` dans un fichier `main.py`.

---

## XII. Une route, et ce qu'elle enregistre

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
- Le nom de la fonction ne sert pas au routage : il apparaît dans la documentation.
- La valeur de retour est le corps de la réponse, sérialisée en JSON, statut 200.

---

## XIII. Ce que le serveur fait d'une requête

![La requête entre par Uvicorn, la table de routage choisit la fonction, la valeur de retour devient le corps](assets/deck/ch03-flux-requete.svg)

Le décorateur n'a fait qu'une chose : inscrire la fonction dans la table que le serveur consulte.

---

## XIV. Un paramètre dans le chemin

`main.py`

```python
from fastapi import FastAPI

app = FastAPI()

SALLES = [{"id": 1, "nom": "Atlantique", "capacite": 12}]


@app.get("/salles")
def lister_salles() -> list[dict]:
    return SALLES


@app.get("/salles/{salle_id}")
def lire_salle(salle_id: int) -> dict[str, int]:
    return {"salle_id": salle_id}
```

- Les accolades désignent une portion variable du chemin.
- Le nom entre accolades et le nom de l'argument doivent être identiques.
- Deux routes qui se ressemblent se déclarent de la plus précise à la plus générale.

---

## XV. Ce que le type fait de la valeur

![Deux adresses, deux destins : la valeur convertible atteint la fonction, l'autre est refusée avant](assets/deck/ch03-parametre.svg)

L'annotation `int` convertit `"42"` en `42`, et refuse le reste sans appeler la fonction.

---

## XVI. Ce que la route ne fait pas encore

- Elle rend ce qu'elle a reçu : elle ne cherche encore rien dans `SALLES`.
- C'est volontaire : cela prouve que le paramètre arrive, converti.
- Le type `int` ne dit pas que l'identifiant existe : c'est le rôle du `404`.

---

<!-- _footer: "**Swagger** : nom courant de la page de documentation interactive publiee par FastAPI." -->
## XVII. Pourquoi ces trois adresses existent

![Les décorateurs et les annotations engendrent openapi.json, que deux pages lisent](assets/deck/ch03-doc.svg)

- `/openapi.json` : le document que les clients génèrent, comparent et versionnent.
- `/docs` (Swagger UI) liste les routes et propose `Try it out`.
- `/redoc` donne la même information en lecture seule, plus dense.

---

## XVIII. Ce que le schéma décrit, ce qu'il ignore

| Ce que le schéma décrit | Ce qu'il ignore |
| --- | --- |
| les routes déclarées, leur méthode, leur chemin | le corps de vos fonctions |
| le type annoncé de chaque paramètre | la forme réelle de ce que vous rendez |
| les codes que vous avez déclarés | ceux que vous produisez sans les déclarer |

Un schéma faux ne casse pas l'application : il casse le client qui s'y fie.

---

## XIX. Le rechargement, et ce qu'il vous épargne

![Enregistrer main.py suffit : uvicorn redémarre l'application, le serveur répond, la documentation se met à jour](assets/deck/ch03-cycle-dev.svg)

- `--reload` redémarre l'application à chaque enregistrement, sans rien relancer.
- Un seul processus, sur `127.0.0.1:8000` : de quoi voir répondre, pas de quoi servir.

---

## XX. Installer dans un environnement isolé

Dans le dossier de `main.py` :

```bash
python -m venv .venv
source .venv/bin/activate        # sous Windows : .venv\Scripts\activate
python -m pip install "fastapi[standard]"
```

- L'environnement virtuel isole les dépendances du projet de celles du système.
- L'extra `standard` apporte Uvicorn et la commande `fastapi`.
- Les guillemets autour de `"fastapi[standard]"` ne sont pas décoratifs.

---

## XXI. Démarrer le serveur

Depuis le dossier de `main.py` :

```bash
uvicorn main:app --reload
```

| Partie | Ce qu'elle désigne |
| --- | --- |
| `main` | le module, c'est-à-dire le fichier `main.py` |
| `app` | l'objet qu'il contient, l'équivalent de `from main import app` |
| `--reload` | recharge à chaque enregistrement, à réserver au développement |

Sans `--port`, Uvicorn écoute sur `8000` ; sans `--host`, sur `127.0.0.1`.

---

## XXII. Vérifier que le serveur tourne

- La ligne de démarrage affiche `Uvicorn running on http://127.0.0.1:8000`.
- C'est la première chose à regarder quand rien ne répond.
- `python -m uvicorn` évite les ambiguïtés de chemin d'exécutable.
- `Ctrl+C` dans le terminal arrête le serveur.

---

## XXIII. Ce que ce serveur n'est pas

| Ce qu'il est | Ce qu'il n'est pas |
| --- | --- |
| un serveur de développement, `--reload`, un seul processus | un serveur de production, supervisé |
| des données écrites dans le code | une base : tout disparaît au redémarrage |
| des routes de lecture | un contrat complet : ni modification, ni suppression, ni refus |

`/docs` documente ce que vous avez déclaré, et rien de ce que vous n'avez pas déclaré.

---

<!-- _class: exercise -->

## XXIV. Exercices du chapitre 03

Énoncés et corrigés : [exercices 6 et 7](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/03-json-et-premiere-api-fastapi.md#03-exercices).

- 6\. Un document JSON à traduire en valeurs Python annotées, puis deux erreurs de syntaxe à nommer et corriger.
- 7\. Deux routes de lecture à mettre en service, puis le serveur lancé et la documentation interrogée.

---

## XXV. Ce que ce bloc a posé

- Une API se lit comme un contrat : entrées, sortie, cas d'échec.
- Un échange HTTP a trois parties, et le code de statut décide qui doit agir.
- JSON n'a que six types ; ce qui n'y est pas se transporte autrement.
- FastAPI documente ce que vous déclarez, pas ce que vous faites.

---

<!-- _class: intercalaire -->
<!-- header: "04 - Routes, paramètres et documentation automatique" -->
<!-- _header: "" -->

# 04 - Routes, paramètres et documentation automatique

## I. Où circule chaque information

- Paramètres de chemin et de requête
- Corps de requête
- Contraintes de base
- OpenAPI comme contrat lisible

Exercices 8 et 9.

---

## II. Trois endroits, trois rôles

| Endroit | Ce qu'il désigne | Exemple |
| --- | --- | --- |
| chemin | l'identité de la ressource | `/salles/12` |
| requête | ce qui filtre, trie ou pagine | `/salles?capacite_min=10&page=2` |
| corps | ce qu'on crée ou modifie | `{"nom": "Atelier", "capacite": 8}` |

Le chemin désigne, la requête raffine, le corps transporte.

---

## III. Le nom et le type décident de son origine

![Le chemin, la requête et le corps alimentent chacun un paramètre de la même route](assets/deck/ch04-emplacements.svg)

- Une information au mauvais endroit fait deux contrats pour la même salle.
- Un identifiant dans le corps d'une création serait choisi par le client.
- Une adresse qui porte un verbe se corrige en déplaçant l'intention dans la méthode.

---

<!-- _footer: "**Pydantic** : bibliotheque qui valide et serialise a partir des annotations de type." -->
## IV. Une route qui reçoit les trois

```python
# app/main.py
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()


class SalleCreate(BaseModel):
    nom: str
    capacite: int


@app.put("/salles/{salle_id}")
def remplacer_salle(salle_id: int, salle: SalleCreate, notifier: bool = False) -> dict:
    return {"salle_id": salle_id, "salle": salle, "notifier": notifier}
```

- `salle_id` porte le nom du paramètre d'adresse : il vient du chemin.
- `salle` est un modèle Pydantic : il vient du corps.
- `notifier` n'est ni l'un ni l'autre : il devient paramètre de requête.

---

## V. Une adresse fixe déclarée après le motif à variable

![Une adresse fixe déclarée après le motif à variable tombe dans la conversion en entier](assets/deck/ch04-ordre-des-routes.svg)

- Le client attendait une liste, il reçoit un refus de validation.
- Un `422` (Unprocessable Content) est rendu par le cadre, avant votre fonction.
- Son `loc` commence par `path` : il désigne l'adresse, pas le corps envoyé.

---

## VI. Déclarer les adresses fixes d'abord

```python
# app/main.py
from fastapi import FastAPI, HTTPException

app = FastAPI()

CATALOGUE = {
    1: {"id": 1, "nom": "Atlantique", "capacite": 12},
    2: {"id": 2, "nom": "Boréale", "capacite": 6},
}


@app.get("/salles/grandes")
def salles_grandes() -> list[dict]:
    return [salle for salle in CATALOGUE.values() if salle["capacite"] >= 12]


@app.get("/salles/{salle_id}")
def lire_salle(salle_id: int) -> dict:
    if salle_id not in CATALOGUE:
        raise HTTPException(status_code=404, detail="Salle inconnue")
    return CATALOGUE[salle_id]
```

- Les routes sont comparées dans l'ordre de déclaration : la première qui correspond gagne.
- Un motif à variable accepte tout segment : les adresses fixes s'écrivent avant.

---

## VII. Ce qu'un booléen accepte dans l'adresse

| Valeur reçue | Résultat |
| --- | --- |
| `true`, `True`, `1`, `yes`, `on` | `True` |
| `false`, `0`, `no`, `off` | `False` |
| une valeur vide ou inconnue | `422` |

Une adresse n'a pas de type : la chaîne est convertie, ou refusée.

---

## VIII. Le type décide avant votre code

- `actif: bool = True` se lit dans la chaîne de requête, pas dans le corps.
- Un paramètre absent prend sa valeur par défaut.
- Rien ne distingue « absent » de « égal au défaut » sans le déclarer `None`.

---

## IX. Borner dans l'annotation

```python
# app/main.py
from typing import Annotated

from fastapi import FastAPI, Query

app = FastAPI()


@app.get("/salles")
def lister_salles(
    capacite_min: Annotated[int | None, Query(ge=1)] = None,
    page: Annotated[int, Query(ge=1, le=100)] = 1,
) -> dict:
    return {"capacite_min": capacite_min, "page": page}
```

- `ge`, `gt`, `le`, `lt`, `max_length` sont vérifiés avant votre fonction.
- Le refus sort en `422`, avec le chemin du champ fautif.

---

## X. La contrainte refuse avant d'appeler

![Le cadre vérifie type et bornes avant votre fonction ; l'existence de la ressource reste au code](assets/deck/ch04-validation.svg)

- Le défaut dit ce que vaut l'absence : `page` sans valeur vaut 1.
- `capacite_min` sans valeur ne filtre pas.
- Une valeur hors bornes rend `422` et non `400` : la forme est bonne, la valeur non.

> Une borne écrite dans la déclaration est une ligne de contrat ; une borne vérifiée dans le corps est une ligne de code que quelqu'un oubliera.

---

## XI. Ce qu'une contrainte produit

| Ce qui arrive | Type d'erreur |
| --- | --- |
| un champ absent | `missing` |
| une valeur sous la borne | `greater_than_equal` |
| une valeur au-dessus de la borne | `less_than_equal` |
| une chaîne trop longue | `string_too_long` |
| une chaîne trop courte | `string_too_short` |

- Le refus arrive avant votre fonction : rien de ce qu'elle aurait écrit n'a eu lieu.
- Une contrainte ne dit rien de l'existence de la ressource, ni de l'état du serveur.

---

## XII. Literal, l'ensemble fermé

```python
# app/main.py
from typing import Literal

from fastapi import FastAPI

app = FastAPI()


@app.get("/salles")
def lister_salles(tri: Literal["nom", "capacite"] = "nom") -> dict:
    return {"tri": tri}
```

- Une valeur hors de l'ensemble rend `422`, avec le type `literal_error`.
- Le schéma publie la liste des valeurs admises : le client n'a pas à la deviner.
- Un tri libre vérifié dans le code laisse passer une valeur qui atteindra la base.
- Pour un choix qui grandit, un `Enum` se déclare de la même façon.

---

## XIII. Un document, trois adresses

![Le code produit un document unique que lisent /docs, /redoc et les générateurs de client](assets/deck/ch04-openapi.svg)

- Le schéma est produit à partir des annotations : un type absent du code en est absent.
- Un schéma juste se relit dans un diff ; une interface graphique ne se relit pas.

---

## XIV. Ce qu'une route déclare, et ce qu'elle tait

| Le schéma publie | Le schéma tait |
| --- | --- |
| les paramètres, leurs bornes, leurs types | un `404` levé sans être déclaré |
| les réponses que vous annoncez | la route, alors documentée comme rendant `200` |

- Annoncer ses réponses la rend lisible à qui ne lira pas votre code.

---

## XV. Annoter ses routes, pas les décorer

```python
# app/main.py
from fastapi import FastAPI, HTTPException

app = FastAPI(title="Catalogue des salles", version="0.1.0")

CATALOGUE = {12: {"id": 12, "nom": "Cascade", "capacite": 30}}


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

---

## XVI. Quatre déclarations, quatre effets

| Déclaration | Ce qu'elle publie |
| --- | --- |
| `status_code=` | le code de succès, et c'est lui que le schéma publie |
| `response_model=` | la forme du corps rendu |
| `responses={404: …}` | un refus que le cadre ne peut pas deviner |
| `summary=`, `description=` | le nom et l'explication de la route |

La documentation ne prouve pas le comportement : elle décrit ce que le cadre a compris de vos déclarations.

---

## XVII. Un routeur par domaine

```python
# app/routers/salles.py
from fastapi import APIRouter, HTTPException

router = APIRouter(prefix="/salles", tags=["Salles"])
CATALOGUE = {1: {"nom": "Atlantique", "capacite": 12},
             2: {"nom": "Boréale", "capacite": 6}}


@router.get("/grandes")
def salles_grandes() -> list[dict]:
    return [s for s in CATALOGUE.values() if s["capacite"] >= 12]


@router.get("/{salle_id}")
def lire_salle(salle_id: int) -> dict:
    if salle_id not in CATALOGUE:
        raise HTTPException(status_code=404, detail="Salle inconnue")
    return CATALOGUE[salle_id]
```

- Un préfixe posé ici décale toutes les adresses du routeur.
- Le contrat se lit alors à deux endroits : le préfixe et le chemin.
- Et la règle d'ordre du chapitre vaut à l'intérieur du routeur.

---

## XVIII. Le fichier principal assemble

```python
# app/main.py
from fastapi import FastAPI

from app.routers import salles

app = FastAPI(title="Catalogue des salles", version="0.1.0")
app.include_router(salles.router)
```

- Un routeur déclaré et jamais monté n'existe pas, et aucune erreur ne le signale.
- Les étiquettes ne changent rien à la réponse, seulement le classement.
- `from app.routers import salles` est un import absolu, compté depuis la racine.

---

## XIX. L'arborescence du projet

![La racine du projet, le paquet app, le routeur monté, et le lancement du serveur](assets/deck/ch04-arborescence.svg)

- Les `__init__.py` marquent le paquet ; depuis Python 3.3 ils ne sont plus obligatoires.
- Lancé depuis `app/` au lieu de la racine, l'import échoue en `ModuleNotFoundError`.

---

## XX. Lancer le serveur

```bash
# depuis la racine du projet, le dossier qui contient app/
uvicorn app.main:app --reload
```

- Le module visé contient l'objet `app` : `app.main:app` vaut `from app.main import app`.
- `http://127.0.0.1:8000/docs` liste les routes ; `/openapi.json` sert le schéma.

---

<!-- _class: exercise -->

## XXI. Exercices du chapitre 04

Énoncés et corrigés : [exercices 8 et 9](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/04-routes-parametres-et-documentation.md#04-exercices).

- 8\. Quatre besoins, quatre routes : la méthode, l'adresse complète, l'emplacement de chaque information et la signature.
- 9\. Quatre routes dans un routeur `salles`, et le contrat à retrouver dans le schéma, en corrigeant jusqu'à ce qu'il s'y lise.

---

<!-- _class: intercalaire -->
<!-- header: "05 - Pydantic : validation et sérialisation" -->
<!-- _header: "" -->

# 05 - Pydantic : validation et sérialisation

## I. Le contrat, vérifié des deux côtés

- Modèle de données et annotations
- Validation des champs
- Valeurs par défaut et optionalité
- `response_model` et exposition minimale

Exercices 10 et 11.

---

## II. Pourquoi un modèle : la forme, déclarée une fois

![Le corps reçu traverse le modèle : type, bornes, format, champs inconnus ; il en sort validé, ou en liste d'erreurs](assets/deck/ch05-flux-validation.svg)

- Sans modèle, chaque route reteste ses champs à la main.
- Une forme déclarée une fois sert à tous les points d'entrée.

---

## III. Comment on déclare la forme

```python
# essai_validation.py
from pydantic import BaseModel


class Salle(BaseModel):
    nom: str
    capacite: int


salle = Salle(nom="Amphi B", capacite="40")

print(salle)
print(type(salle.capacite))
```

```text
$ python essai_validation.py
nom='Amphi B' capacite=40
<class 'int'>
```

- Pydantic convertit ce qui peut l'être, puis refuse le reste.

---

## IV. Ce qui ne passe pas lève une exception

```python
# essai_erreurs.py
from pydantic import BaseModel, ValidationError


class Salle(BaseModel):
    nom: str
    capacite: int


for corps in ({"nom": "Amphi B"}, {"nom": "Amphi B", "capacite": "quarante"}):
    try:
        Salle(**corps)
    except ValidationError as erreur:
        for detail in erreur.errors():
            print(detail["loc"], "|", detail["msg"])
```

```text
$ python essai_erreurs.py
('capacite',) | Field required
('capacite',) | Input should be a valid integer, unable to parse string as an integer
```

- L'échec est une exception, jamais un `None` : on la traite à un seul endroit.

---

## V. Ce que le modèle ne fait pas

| La question | Qui y répond |
| --- | --- |
| cette donnée est-elle bien formée ? | le modèle Pydantic |
| cette action est-elle légitime ? | la route et les services |
| cette salle est-elle déjà prise ? | la route, sur le stock |
| cette ligne passera-t-elle en base ? | le stockage, avec ses contraintes |

Un modèle n'est pas une table : ni clé primaire, ni contrainte de base, ni transaction.

---

## VI. Un type ne dit pas tout

- Une salle de huit cents places reste un entier parfaitement typé.
- Pourtant elle n'a rien à faire dans le système.
- Le type dit la nature d'une valeur, pas lesquelles sont acceptables.

---

## VII. Borner un champ

```python
# essai_bornes.py
from pydantic import BaseModel, Field, ValidationError


class SalleStricte(BaseModel):
    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1, le=500)


for corps in ({"nom": "", "capacite": 40}, {"nom": "Amphi B", "capacite": 501}):
    try:
        SalleStricte(**corps)
    except ValidationError as erreur:
        detail = erreur.errors()[0]
        print(detail["loc"], "|", detail["type"])
```

```text
$ python essai_bornes.py
('nom',) | string_too_short
('capacite',) | less_than_equal
```

- Une borne porte le nom de l'inégalité : `ge` et `le` larges, `gt` et `lt` strictes.
- Elle refuse une valeur que le type, lui, accepte.

---

## VIII. Un format que la machine vérifie

```python
# essai_format.py
from pydantic import BaseModel, Field, ValidationError


class Contact(BaseModel):
    telephone: str = Field(pattern=r"^0\d{9}$")


try:
    Contact(telephone="06 12 34 56 78")
except ValidationError as erreur:
    detail = erreur.errors()[0]
    print(detail["loc"], "|", detail["type"])
```

```text
$ python essai_format.py
('telephone',) | string_pattern_mismatch
```

- Un motif se réserve à un format qu'une machine produit ou vérifie.
- Pour du texte libre, la longueur suffit : un nom de salle n'a pas de motif.

---

## IX. Une borne ne regarde qu'un champ

- Comparer deux valeurs du même corps n'est plus une borne.
- Comparer une valeur reçue à une valeur déjà enregistrée non plus.
- Ces règles-là sont métier : elles vivent dans la route, pas dans le modèle.

---

## X. Le champ inconnu disparaît sans un mot

![Un champ non déclaré est ignoré par défaut, ou refusé quand extra vaut forbid](assets/deck/ch05-champ-inconnu.svg)

- Le client reçoit un succès et croit avoir envoyé sa capacité.

---

## XI. Ce que le modèle fait du champ en trop

```python
# essai_ignore.py
from pydantic import BaseModel


class Lache(BaseModel):
    nom: str


lache = Lache(nom="Amphi B", capacite=40)

print(lache)
print("capacite" in lache.model_dump())
```

```text
$ python essai_ignore.py
nom='Amphi B'
False
```

- Le champ est ignoré en silence, et absent du corps traité.

---

## XII. Fermer la porte aux champs inconnus

```python
# essai_strict.py
from pydantic import BaseModel, ConfigDict, ValidationError


class Strict(BaseModel):
    model_config = ConfigDict(extra="forbid")

    nom: str


try:
    Strict(nom="Amphi B", capacite=40)
except ValidationError as erreur:
    print(erreur.errors()[0]["loc"], "|", erreur.errors()[0]["type"])
```

```text
$ python essai_strict.py
('capacite',) | extra_forbidden
```

- Le refus arrive au premier appel, pas au premier incident.
- `model_config` remplace la classe `Config` de Pydantic 1.
- Ce réglage se pose sur un corps d'écriture, jamais sur un modèle de lecture.

---

## XIII. Toutes les erreurs d'un coup

```python
# essai_multiples.py
from pydantic import BaseModel, ConfigDict, Field, ValidationError


class SalleCreate(BaseModel):
    model_config = ConfigDict(extra="forbid")
    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1, le=500)


try:
    SalleCreate(nom="", capacite=0, prix=10)
except ValidationError as erreur:
    print(erreur.error_count())
    for detail in erreur.errors():
        print(detail["loc"], "|", detail["type"])
```

- Pydantic n'abandonne pas au premier défaut : il valide l'objet entier.

---

## XIV. Trois défauts, trois types

```text
$ python essai_multiples.py
3
('nom',) | string_too_short
('capacite',) | greater_than_equal
('prix',) | extra_forbidden
```

- `error_count()` donne le nombre, `errors()` le détail de chaque champ.
- Le client corrige son formulaire en une passe, pas en trois allers-retours.

---

## XV. Trois mots pour un champ absent

| Déclaration | Ce que vaut l'absence | Ce que cela promet |
| --- | --- | --- |
| `courriel: str` | rien | la clé doit être là |
| `langue: str = "fr"` | `"fr"` | la clé peut manquer |
| `second_courriel: str \| None` | rien | la clé doit être là, `null` accepté |

Un `| None` seul décrit la nullabilité, pas l'absence.

---

## XVI. Absent n'est pas null

![Deux silences différents et deux lectures : le dictionnaire complet, ou les seules clés reçues](assets/deck/ch05-absent-null.svg)

- Seules les clés réellement reçues s'écrivent : `exclude_unset=True`.

---

## XVII. Déclarer ce que vaut l'absence

```python
# essai_defauts.py
from pydantic import BaseModel, ValidationError


class Compte(BaseModel):
    courriel: str
    langue: str = "fr"
    telephone: str | None = None
    second_courriel: str | None


try:
    Compte(courriel="a@example.org")
except ValidationError as erreur:
    print(erreur.errors()[0]["loc"], "|", erreur.errors()[0]["type"])

print(Compte(courriel="a@example.org", second_courriel=None))
```

```text
$ python essai_defauts.py
('second_courriel',) | missing
courriel='a@example.org' langue='fr' telephone=None second_courriel=None
```

- Sans défaut, un champ reste obligatoire, même pour y mettre `null`.

---

## XVIII. Un défaut est une décision de contrat

- `int | None = None` accepte `null` ; `int = 0` le refuse et rend `422`.
- Un défaut dit ce que vaut l'absence, pas ce que vaut zéro.
- Changer un défaut change le sens des requêtes écrites, sans changer leur forme.

---

## XIX. Lire ce qui a été envoyé

```python
# essai_absent.py
from pydantic import BaseModel


class Compte(BaseModel):
    courriel: str
    langue: str = "fr"
    telephone: str | None = None


partiel = Compte(courriel="a@example.org", telephone=None)

print(partiel.model_dump())
print(partiel.model_dump(exclude_unset=True))
print(sorted(partiel.model_fields_set))
```

```text
$ python essai_absent.py
{'courriel': 'a@example.org', 'langue': 'fr', 'telephone': None}
{'courriel': 'a@example.org', 'telephone': None}
['courriel', 'telephone']
```

- Écrire `None` sur un champ que personne n'a envoyé écrase une valeur.

---

## XX. Une valeur construite à chaque instance

```python
# essai_factory.py
from pydantic import BaseModel, Field


class Tags(BaseModel):
    libelles: list[str] = Field(default_factory=list)


premier = Tags()
premier.libelles.append("urgent")

print(premier.libelles)
print(Tags().libelles)
```

```text
$ python essai_factory.py
['urgent']
[]
```

- Une liste écrite en défaut est recopiée : deux objets ne la partagent jamais.
- `default_factory` dit l'intention ; `= []` se réserve aux défauts constants.

---

## XXI. Deux promesses, deux modèles

![La même ressource sur une requête : ce qui entre n'a pas d'identifiant, ce qui sort en porte un](assets/deck/ch05-cycle-requete.svg)

- Ce que le client a le droit d'envoyer n'est pas ce qu'il doit recevoir.
- Une seule classe pour les deux usages oblige un côté à mentir.

---

## XXII. Un héritage, deux usages

![h:380 Une base porte les bornes, deux usages en héritent : l'entrée refuse les champs inconnus, la sortie ajoute l'identifiant](assets/deck/ch05-deux-modeles.svg)

- Un champ ajouté demain à la base arrive dans les deux modèles, sans copie.

---

## XXIII. Les modèles dans le projet

```python
# main.py
from fastapi import FastAPI
from pydantic import BaseModel, ConfigDict, Field, ValidationError


app = FastAPI()


class SalleBase(BaseModel):
    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1, le=500)


class SalleCreate(SalleBase):
    model_config = ConfigDict(extra="forbid")


class SalleRead(SalleBase):
    id: int
```

- Les trois classes vivent dans `main.py`, le fichier que lit le serveur.

---

## XXIV. Comment on l'intègre : la route

```python
# main.py
@app.post("/salles", response_model=SalleRead, status_code=201)
def creer_salle(corps: SalleCreate) -> SalleRead:
    return SalleRead(id=1, **corps.model_dump())
```

```text
$ fastapi dev main.py
documentation ouverte sur http://127.0.0.1:8000/docs

POST /salles   {"nom": "Amphi B", "capacite": 40}
201 {"nom": "Amphi B", "capacite": 40, "id": 1}
```

- Le corps reçu devient un objet validé ; la réponse sort par son modèle.

---

## XXV. L'identifiant vient du serveur

```python
# essai_identifiant.py
from pydantic import ValidationError

from main import SalleCreate


try:
    SalleCreate(nom="Amphi B", capacite=40, id=7)
except ValidationError as erreur:
    print(erreur.errors()[0]["loc"], "|", erreur.errors()[0]["type"])
```

```text
$ python essai_identifiant.py
('id',) | extra_forbidden
```

- Le script importe le modèle du projet : aucun `id` n'entre par le corps.

---

## XXVI. Ce que response_model fait

![Trois effets de la déclaration sur la réponse : documenter le schéma, valider ce qui est rendu, filtrer les champs non déclarés](assets/deck/ch05-response-model.svg)

- Le filtre agit à la sérialisation, pas à la construction de l'objet.

---

## XXVII. Le filtre agit à la sérialisation

```python
# essai_filtre.py
from pydantic import BaseModel


class Sortie(BaseModel):
    id: int
    nom: str


class Interne(Sortie):
    capacite: int


interne = Interne(id=1, nom="Amphi B", capacite=40)

print(Sortie.model_validate(interne).model_dump())
```

```text
$ python essai_filtre.py
{'id': 1, 'nom': 'Amphi B', 'capacite': 40}
```

- `model_validate` rend la sous-classe inchangée : Pydantic ne filtre pas là.
- FastAPI filtre à la sérialisation : la même route rend `{"id": 1, "nom": "Amphi B"}`.

---

## XXVIII. Quand le contrat de sortie casse

```python
# main.py
@app.get("/salles/{id}", response_model=SalleRead)
def lire_salle(id: int):
    return {"id": id}
```

```text
GET /salles/1
500 Internal Server Error

{'type': 'missing', 'loc': ('response', 'nom'), 'msg': 'Field required', 'input': {'id': 1}}
{'type': 'missing', 'loc': ('response', 'capacite'), 'msg': 'Field required', 'input': {'id': 1}}
```

- Le serveur a promis une forme : ici, échouer est le bon comportement.
- Mieux vaut une erreur visible qu'une réponse incomplète.

---

## XXIX. Où lire le chemin du champ

- `422` : la requête est lisible, son contenu ne passe pas.
- `500` : le serveur a échoué de son côté.

| `loc` commence par | Ce qui a cédé | Ce que le client reçoit |
| --- | --- | --- |
| `body` | le corps envoyé | `422` |
| `path` | un paramètre d'adresse | `422` |
| `response` | la promesse du serveur | `500` |

Le premier segment suffit à savoir de quel côté de l'échange le contrat a cédé.

---

## XXX. Le 422 est déjà exploitable

```json
{
  "detail": [
    {"type": "missing", "loc": ["body", "nom"],
     "msg": "Field required", "input": {"capacite": 40}}
  ]
}
```

- `loc` commence par `body`, puis donne le chemin dans le corps.
- Un client pointe le champ fautif sans analyser de texte libre.
- Rien à écrire de votre côté : c'est le comportement par défaut.

---

## XXXI. La forme d'une erreur de validation

```text
{'type': 'less_than_equal', 'loc': ('capacite',),
 'msg': 'Input should be less than or equal to 500', 'input': 800,
 'ctx': {'le': 500},
 'url': 'https://errors.pydantic.dev/2.14/v/less_than_equal'}
```

- Quatre clés servent au quotidien : `loc`, `msg`, `type`, `input`.
- `type` est le code stable : c'est sur lui qu'on écrit un traitement.
- `msg` est en anglais et peut être reformulé : ne le comparez jamais.
- `errors()` ajoute une `url` que FastAPI ne transmet pas dans le `422`.

---

## XXXII. Traduire une erreur pour un humain

```python
# main.py
MESSAGES = {
    "missing": "champ obligatoire absent",
    "string_too_short": "chaîne trop courte",
    "less_than_equal": "valeur trop grande",
    "extra_forbidden": "champ non prévu par le contrat",
}


def phrases(erreur: ValidationError) -> list[str]:
    """Rend une erreur de validation sous forme de phrases courtes."""
    sortie = []
    for detail in erreur.errors():
        chemin = ".".join(str(partie) for partie in detail["loc"])
        sortie.append(f"{chemin} : {MESSAGES.get(detail['type'], detail['msg'])}")
    return sortie
```

- La table s'indexe sur `type`, jamais sur `msg`.
- Le `msg` d'origine sert de repli : un message en anglais vaut mieux qu'un muet.

---

## XXXIII. L'essayer sur une erreur réelle

```python
# essai_phrases.py
from pydantic import ValidationError

from main import MESSAGES, SalleCreate, phrases


for corps in (
    {"nom": "", "capacite": 800, "prix": 10},
    {"nom": "Amphi B", "capacite": "quarante"},
):
    try:
        SalleCreate(**corps)
    except ValidationError as erreur:
        print(phrases(erreur))
```

```text
$ python essai_phrases.py
['nom : chaîne trop courte', 'capacite : valeur trop grande', 'prix : champ non prévu par le contrat']
['capacite : Input should be a valid integer, unable to parse string as an integer']
```

- Le second cas n'est pas dans la table : le message d'origine le couvre.

---

<!-- _class: exercise -->

## XXXIV. Exercices du chapitre 05

Énoncés et corrigés : [exercices 10 et 11](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/05-pydantic-validation-serialisation.md#05-exercices).

- 10\. Un corps permissif transformé en contrat validé.
- 11\. Une route de lecture, et le modèle qui garantit la sortie.

---

<!-- _class: intercalaire -->
<!-- header: "06 - Construire un CRUD et choisir les codes HTTP" -->
<!-- _header: "" -->

<!-- _footer: "**CRUD** : les quatre operations de base : creer, lire, modifier, supprimer." -->
# 06 - Construire un CRUD et choisir les codes HTTP

## I. Qui écrit quel code

- Créer, lire, modifier, supprimer
- Ressource unique et collection
- Les codes de succès et de refus
- Identifiants et emplacement

Exercices 12 à 14.

---

<!-- _footer: "**CRUD** : les quatre operations de base : creer, lire, modifier, supprimer." -->
## II. Quatre intentions, et parfois moins

| Intention | Route | Succès |
| --- | --- | --- |
| lire la collection | `GET /salles` | `200` |
| lire un élément | `GET /salles/12` | `200` |
| créer | `POST /salles` | `201`, `Location` |
| remplacer | `PUT /salles/12` | `200` |
| modifier | `PATCH /salles/12` | `200` |
| supprimer | `DELETE /salles/12` | `204` |

- Le CRUD est quatre intentions, pas quatre routes obligatoires.
- Une réservation ne se modifie pas : elle s'annule et se refait.

---

## III. Remplacer ou modifier : ce que le corps efface

![Un corps partiel en PUT est refusé en 422, le même corps en PATCH ne touche qu'un champ](assets/deck/ch06-put-patch.svg)

- `PUT` remplace la ressource entière : un champ absent du corps est effacé.
- `PATCH` n'applique que les champs présents, et laisse les autres.
- Les deux sont utiles : le choix se documente, il ne s'improvise pas.

---

## IV. Deux adresses, et ce qu'elles désignent

| Adresse | Désigne | Méthodes |
| --- | --- | --- |
| `/salles` | la collection | `GET`, `POST` |
| `/salles/{salle_id}` | une salle, par son identifiant | `GET`, `PUT`, `PATCH`, `DELETE` |

- Lire la collection donne les identifiants ; l'élément donne le détail.
- Une API qui n'exposerait que `/salles/3` obligerait son client à deviner.

---

## V. Une collection vide n'est pas une erreur

- `GET /salles` sur un stockage vide rend `200` et `[]`.
- Rien n'a échoué : l'ensemble demandé existe, et il est vide.
- Rendre `404` confond une collection et un membre de cette collection.
- Le client qui reçoit `[]` sait qu'il doit créer.

---

## VI. La barre oblique finale

![Le client demande /salles/, Starlette répond 307 et le client rejoue l'appel sur /salles](assets/deck/ch06-barre-oblique.svg)

- `GET /salles/` ne correspond à aucune route déclarée.
- Starlette répond `307 Temporary Redirect`, sans corps et avec `location`.
- Le `307` préserve la méthode et le corps : un `POST` reste un `POST`.
- La même redirection sort sur `POST /salles/` et sur `GET /salles/1/`.

---

## VII. Trois succès, trois situations

| Code | Quand | Ce que porte le corps |
| --- | --- | --- |
| `200 OK` | lecture, remplacement, modification | la ressource, ou la collection |
| `201 Created` | une ressource existe à une adresse | la ressource, plus `Location` |
| `204 No Content` | le travail est fait, rien à dire | rien, le protocole l'interdit |

- `201` ne dit pas seulement que ça s'est bien passé : il donne une adresse.

---

## VIII. Un 204 ne rend rien, et cela s'écrit

```python
from fastapi import APIRouter, Response, status

router = APIRouter(prefix="/salles")

# SALLES, SalleRead et trouver_ou_404 viennent des sections I.B à I.D


@router.delete("/{salle_id}", status_code=status.HTTP_204_NO_CONTENT)
def supprimer_salle(salle_id: int) -> Response:
    """Supprime une salle, ou 404 si elle n'existe pas."""
    trouver_ou_404(salle_id)
    del SALLES[salle_id]
    return Response(status_code=status.HTTP_204_NO_CONTENT)
```

- Une suppression en `200` n'est pas fausse, mais oblige à lire un corps inutile.
- Annoter la fonction `-> None` laisse un `content-type: application/json` sans corps.
- Déclarer un modèle de retour empêche le démarrage : `204 must not have a response body`.

---

## IX. Le code de la création, exécutable

```python
from itertools import count

from fastapi import APIRouter, Response, status
from pydantic import BaseModel, Field


class SalleCreate(BaseModel):
    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1, le=500)


class SalleRead(SalleCreate):
    id: int


router = APIRouter(prefix="/salles")
SALLES: dict[int, SalleRead] = {}
COMPTEUR = count(1)


@router.post("", status_code=status.HTTP_201_CREATED, response_model=SalleRead)
def creer_salle(donnees: SalleCreate, response: Response) -> SalleRead:
    """Crée une salle, rend 201, son identifiant et l'en-tête Location."""
    salle = SalleRead(id=next(COMPTEUR), **donnees.model_dump())
    SALLES[salle.id] = salle
    response.headers["Location"] = f"/salles/{salle.id}"
    return salle
```

- L'identifiant vient de `next(COMPTEUR)`, jamais du client.
- `Location` porte l'adresse de la ressource : le client enchaîne sans deviner.
- Une fois créée, la ressource ne circule plus que par son adresse : `/salles/2`.

---

## X. Deux refus qui viennent de l'état

| Code | Produit par | Déclencheur | Ce que le client doit faire |
| --- | --- | --- | --- |
| `404` | vous, par exception | l'identifiant ne désigne rien | changer d'adresse, ou créer |
| `409` | vous, par exception | l'état du serveur s'oppose | changer les données |

- L'identifiant est valide, il ne correspond simplement à aucune salle.
- Un `404` non levé ne sortira jamais : le cadre rend `200` et un corps vide.

---

## XI. Deux refus qui viennent de la demande

| Code | Produit par | Déclencheur | Ce que le client doit faire |
| --- | --- | --- | --- |
| `422` | le cadre, automatiquement | corps ou paramètre non conforme | corriger ce qu'il envoie |
| `400` | vous, à la main | aucun déclencheur dans ce module | corriger la demande |

- `GET /salles/abc` rend `422`, pas `404` : la forme est refusée, pas l'existence.
- FastAPI ne produit jamais `400` : tout écart de schéma sort en `422`.

---

## XII. Trois familles sous le même 422

![Le corps d'un 422 porte une liste detail : type dit pourquoi, loc dit où, msg le dit en clair](assets/deck/ch06-422.svg)

- Capacité zéro rend `greater_than_equal`, un nom trop long `string_too_long`.
- Un champ obligatoire absent rend `missing` : les trois sortent avant votre fonction.

---

## XIII. Six codes, et qui les pose

| Code | Produit par | Déclencheur |
| --- | --- | --- |
| `200` | FastAPI, par défaut | lecture, remplacement, modification |
| `201` | vous, `status_code=201` | création réussie |
| `204` | vous, `status_code=204` | suppression réussie |
| `404` | vous, `HTTPException` | identifiant absent |
| `422` | FastAPI, automatiquement | corps ou paramètre non conforme |
| `500` | FastAPI, automatiquement | exception non prévue |

- `500` n'est pas un refus, c'est un refus oublié quelque part.

---

## XIV. Ce que la déclaration ne montre pas

- Un `404` levé sans être déclaré reste documenté comme une route qui rend `200`.
- `/docs` annonce `200`, `201`, `204` et `422`, jamais `404`.
- Un `422` que vous lèveriez vous-même ne se déclencherait pas : la validation passe avant.

---

## XV. L'identifiant et l'adresse naissent côté serveur

![Le client envoie nom et capacité, le serveur attribue l'identifiant et rend l'adresse dans Location](assets/deck/ch06-identifiant.svg)

- Fourni par le client, l'identifiant serait à vérifier à chaque appel.
- Une création refusée ne consomme pas d'identifiant ; un supprimé n'est pas réutilisé.
- `SalleCreate` n'a pas de champ `id` : Pydantic écarte un `id` envoyé, sans le signaler.

---

## XVI. Ce que le dictionnaire ne garantit pas

| Limite | Ce qu'on observe |
| --- | --- |
| L'état meurt avec le processus | un redémarrage vide le dictionnaire, sans erreur ni trace |
| Chaque processus a le sien | deux workers, deux applications, un défaut intermittent |
| Rien n'est atomique | deux requêtes simultanées, l'une des deux est perdue |
| Aucun ordre n'est promis | l'ordre d'insertion n'est pas une clause du contrat |

---

## XVII. Ce qui ne changera pas quand la base arrivera

- Adresses, méthodes, codes et modèles : rien de cela ne bouge.
- Seul l'intérieur des fonctions change ; les signatures restent.
- Un compteur en mémoire suffit ici ; le chapitre 10 le remplace.

---

## XVIII. Ce que rend la séquence

```bash
uvicorn main:app --reload

curl -s -i http://127.0.0.1:8000/salles

curl -s -i -X POST http://127.0.0.1:8000/salles \
  -H "Content-Type: application/json" \
  -d '{"nom": "A101", "capacite": 12}'

curl -s -i http://127.0.0.1:8000/salles/99
```

- Les onze appels du chapitre rendent : `200`, `201`, `200`, `404`, `422`, `422`.
- Puis `422`, `200`, `204`, `404`, et enfin `307`.

---

## XIX. Lire une réponse, dans l'ordre

![Le code d'abord, les en-têtes ensuite, le corps en dernier, et jamais comme une chaîne](assets/deck/ch06-lecture.svg)

- Le code d'abord : il décide du sens du corps, et s'il y a un corps.
- Les en-têtes ensuite : `location` sur un `201`, `content-type` partout ailleurs.
- Le corps enfin : un `422` se lit en parcourant `detail` et le premier élément de `loc`.

---

## XX. Ce qu'un test manuel prouve

- Que l'application démarre et répond.
- Que le chemin nominal rend ce qu'on attend.
- Que les refus prévus sortent, avec leur code.

---

## XXI. Ce qu'il ne prouve pas

- Il ne laisse aucune trace : rien n'échoue quand une réponse change.
- Rejoué sur un stockage déjà rempli, il rend d'autres codes.
- Il ne couvre que les chemins écrits, et n'isole rien.
- Il ne devient une garantie qu'une fois rejoué par une machine, à chaque changement.

---

<!-- _class: exercise -->

## XXII. Exercices du chapitre 06

Énoncés et corrigés : [exercices 12 à 14](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/06-crud-et-codes-http.md#06-exercices).

- 12\. Les deux routes de lecture, leurs codes, et la collection vide.
- 13\. Les quatre routes d'écriture, le statut de chaque issue, celle sans corps.
- 14\. Onze requêtes : le statut, le corps rendu, l'état du stockage après l'appel.

---

## XXIII. Ce que ce bloc a installé

- Trois succès et quatre refus, et chacun a un auteur.
- Le code dit qui doit agir, jamais à quel point c'est grave.
- Le modèle d'entrée valide ce qui arrive, celui de sortie garantit ce qui part.
- L'identifiant et l'adresse naissent côté serveur, et circulent séparément.

---

<!-- _class: intercalaire -->
<!-- header: "07 - Erreurs, exceptions et validation métier" -->
<!-- _header: "" -->

# 07 - Erreurs, exceptions et validation métier

## I. Deux familles de refus, une seule enveloppe

- Erreur de validation et erreur métier
- Exceptions métier dédiées
- Corps d'erreur stable et non bavard
- Journalisation minimale côté serveur

Exercices 15 et 16.

---

## II. Qui décide du refus

| Famille | Ce qui est faux | Qui décide | Code |
| --- | --- | --- | --- |
| validation | la forme ou la valeur reçue | le modèle d'entrée | `422` |
| métier | l'état actuel du serveur | votre code | `409` |
| absence | l'adresse ne désigne rien | votre code | `404` |
| bug | rien n'était prévu | le cadre | `500` |

La famille se lit dans le code, avant tout message.

---

## III. Ce que chaque code promet au client

![Deux questions successives : la forme que décide le modèle d'entrée, puis l'état que décide votre code](assets/deck/ch07-deux-familles.svg)

- Réémettre la même demande sur un `409` donnera le même refus.

---

## IV. Ce que le schéma ne peut pas voir

- Le modèle d'entrée voit le corps reçu, jamais les salles enregistrées.
- A101 passe dans une API vide, et se refuse dès qu'une A101 existe.
- Une règle qui lit un état ne peut pas vivre dans le modèle.
- Un refus métier rendu en `422` fait corriger ce qui n'était pas faux.

---

## V. Pourquoi pas une exception de transport

- Une règle qui lève `HTTPException` dépend du cadre web.
- Elle ne se rejoue pas hors requête : pas de test seule.
- Son statut s'écrit au point de levée, deux copies divergent.
- L'exception métier sépare : la règle lève, le transport traduit.

---

## VI. Une classe de base, une sous-classe par règle

Dans `main.py`, au niveau du module :

```python
class ErreurMetier(Exception):
    """Refus décidé par une règle de gestion, pas par la forme de la requête."""

    statut = 409
    code = "erreur_metier"

    def __init__(self, message: str) -> None:
        super().__init__(message)
        self.message = message


class SalleDejaConnue(ErreurMetier):
    code = "salle_deja_connue"
```

- Le statut se déclare une fois, sur la classe de base.
- La sous-classe ne déclare que son code.
- Elle n'hérite pas d'`HTTPException` : rien ne la confond avec le transport.

---

## VII. Un code est un identifiant, pas une phrase

- Minuscules, sans accent, avec des soulignés.
- Un client programme sur le code, jamais sur le message.
- Un message se reformule ; un code changé casse tous les clients.

---

## VIII. La règle s'écrit où la décision se prend

Dans le module, `SALLES` et `SalleDejaConnue` étant définis :

```python
def verifier_nom_libre(nom: str) -> None:
    """Refuse un nom de salle déjà porté par une salle enregistrée."""
    for salle in SALLES.values():
        if salle.nom == nom:
            raise SalleDejaConnue("Une salle porte déjà ce nom.")
```

- Le schéma ne reçoit que le corps : il ne voit aucun magasin.
- `verifier_nom_libre(donnees.nom)` se place avant l'écriture.

---

## IX. Le gestionnaire qui traduit

Dans `main.py`, sur l'objet `app` :

```python
from fastapi import Request
from fastapi.responses import JSONResponse


@app.exception_handler(ErreurMetier)
async def erreur_metier_handler(
    request: Request, exc: ErreurMetier
) -> JSONResponse:
    """Rend un corps stable pour tout refus métier."""
    return JSONResponse(
        status_code=exc.statut,
        content={"code": exc.code, "message": exc.message},
    )
```

- Le décorateur porte sur la classe de base : les sous-classes en héritent.
- Les deux paramètres sont imposés, même quand l'un ne sert pas encore.
- Le statut vient de `exc.statut`, jamais d'une valeur écrite dans la route.

---

## X. Le trajet, de l'exception à l'enveloppe

![L'exception porte son statut et son code, le gestionnaire la traduit en enveloppe code et message ; sans gestionnaire, le client reçoit un 500 muet](assets/deck/ch07-chemin-du-refus.svg)

- Le gestionnaire ne contrôle rien : il traduit une décision déjà prise.
- Sur une règle qu'aucune route n'appelle, il ne refuse rien.

---

## XI. Ce que le client reçoit

```json
{
  "code": "salle_deja_connue",
  "message": "Une salle porte déjà ce nom."
}
```

- Sans gestionnaire : `500` et `Internal Server Error`, ni code ni message.
- Une panne et un refus deviennent alors indiscernables.

---

## XII. Deux formes, un client qui casse

- `detail` pour le `422` de Pydantic, `code` et `message` pour votre `409`.
- Un client qui branche sur la forme porte deux traitements.
- Le jour où le `422` change, l'un des deux casse, chez le client.

---

## XIII. Trois clés, trois lecteurs

| Clé | Quand | Pour qui |
| --- | --- | --- |
| `code` | toujours | un programme qui branche |
| `message` | toujours | un humain, affiché ou journalisé |
| `details` | plusieurs champs en cause | le formulaire du client |

- Le `422` s'aligne sur cette enveloppe par un gestionnaire de validation.
- Une exception, une seule : l'absence garde `detail` seul.

---

## XIV. Ce qu'un corps d'erreur ne contient jamais

- Une trace d'exécution, un message du moteur de base de données.
- Un nom de table, un nom de champ interne, un jeton.
- Ces éléments renseignent un attaquant et n'aident pas un client.

---

## XV. Une ligne de journal par refus

```python
import logging

from fastapi import Request
from fastapi.responses import JSONResponse

logger = logging.getLogger("reservation")


@app.exception_handler(ErreurMetier)
async def erreur_metier_handler(
    request: Request, exc: ErreurMetier
) -> JSONResponse:
    """Rend un corps stable, et laisse une ligne par refus."""
    logger.warning(
        "%s %s -> %s %s", request.method, request.url.path, exc.statut, exc.code
    )
    return JSONResponse(
        status_code=exc.statut,
        content={"code": exc.code, "message": exc.message},
    )
```

---

## XVI. Ce que la ligne contient

```text
POST /salles -> 409 salle_deja_connue
```

- Quatre éléments : méthode, chemin, statut et code.
- `warning` se justifie : un refus n'est pas un événement normal.
- En `info`, il se noierait dans le bruit d'un serveur en marche.

---

## XVII. Ce qu'elle ne contient pas, et ce qui manque

```text
WARNING:reservation:POST /salles -> 409 salle_deja_connue
```

- Ni le corps de la requête, ni le message rendu, ni les en-têtes.
- Un journal se conserve, s'exporte et se lit par d'autres que vous.
- Uvicorn ne configure que ses journaux : sans `basicConfig`, pas de niveau ni de nom.

---

## XVIII. Le try qui attrape ce qu'il ne comprend pas

- Un `except Exception` attrape le refus légitime et le rend en `500`.
- Le code et le message de la règle sont perdus.
- Les vraies pannes deviennent indiscernables des refus.
- Rendre `200` avec un refus ne déclenche aucun traitement d'erreur.

---

## XIX. N'attraper que ce que l'on sait traduire

| Situation | Avec `except Exception` | Ce que le code juste rend |
| --- | --- | --- |
| nom de salle déjà porté | `500` | `409 salle_deja_connue` |
| nom de 61 caractères | `500` | `422 validation` |
| capacité à 0 | `500` | `422 validation` |
| clé absente dans le code | `500` | `500`, avec la trace côté serveur |

Le `500` de la dernière ligne est correct : ce qui ne l'est pas, c'est de l'obtenir pour les trois premières.

---

## XX. Attraper, ou laisser remonter

![Le try ramène refus et panne au même 500 ; laisser remonter garde le 409 du domaine, le 409 d'une contrainte de base et la trace du 500](assets/deck/ch07-attraper.svg)

---

## XXI. Le 500 est le code honnête

- Un `KeyError`, un `AttributeError` : un défaut de votre code.
- Le `500` dit "j'ai échoué", et la trace reste entière pour corriger.
- Les erreurs inattendues n'ont rien à faire dans le journal.

---

<!-- _class: exercise -->

## XXII. Exercices du chapitre 07

Énoncés et corrigés : [exercices 15 et 16](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/07-erreurs-validation-metier.md#07-exercices).

- 15\. Trois règles de gestion, trois créations tentées, et l'exception de chaque refus.
- 16\. Six situations à trier : le statut, la famille, et qui décide.

---

<!-- _class: intercalaire -->
<!-- header: "08 - Modélisation relationnelle pour une API" -->
<!-- _header: "" -->

# 08 - Modélisation relationnelle pour une API

## I. Ce qu'une colonne déclare

- Table, ligne, colonne et type
- Clé primaire et clé étrangère
- Un-à-plusieurs et plusieurs-à-plusieurs
- Contraintes et nullabilité

Exercices 17 et 18.

---

<!-- _footer: "**SQLModel** : bibliotheque qui reunit modele Pydantic et table SQLAlchemy." -->
## II. Pourquoi un schéma

- Une API garde ses données : elle décide ce qu'elle range avant d'écrire du code.
- Le schéma fixe ce que la base garantit, quel que soit le programme qui écrit.
- Un schéma se juge aux questions qu'il permet de poser, pas à son élégance.
- Le code SQLModel vient ensuite, au chapitre 09.

---

<!-- _footer: "**SQLModel** : bibliotheque qui reunit modele Pydantic et table SQLAlchemy." -->
## III. Le schéma d'une médiathèque

```text
CREATE TABLE auteur (
    id              INTEGER PRIMARY KEY,
    nom             TEXT    NOT NULL,
    prenom          TEXT    NOT NULL,
    annee_naissance INTEGER
);

CREATE TABLE livre (
    id                INTEGER PRIMARY KEY,
    titre             TEXT    NOT NULL,
    annee_publication INTEGER NOT NULL,
    auteur_id         INTEGER NOT NULL REFERENCES auteur(id)
);
```

Chaque ligne est une décision : `NOT NULL` oblige, `PRIMARY KEY` identifie, `REFERENCES` relie. Ce SQL se vérifie dans le client `sqlite3` ; dans le projet, les mêmes tables naîtront du modèle SQLModel (chapitre 09).

---

## IV. Une colonne déclare plus qu'un type

| Ce que la colonne déclare | Ce qu'elle borne | Ce qu'elle ne dit pas |
| --- | --- | --- |
| un type : `INTEGER`, `TEXT`, `REAL` | les valeurs possibles | que la valeur est bonne |
| `NOT NULL` | une présence, toujours | que la valeur est juste |
| `CHECK` | une plage : `capacite` de 1 à 500, `nom` de 1 à 60 | ce qui change avec la politique |

Une base qui accepte tout ce que l'API refuse fait de l'API sa seule gardienne. Une colonne ajoutée après coup n'est pas gratuite : ses lignes ont une valeur, ou n'en ont pas.

---

<!-- _footer: "**SQLite** : moteur SQL sans serveur : la base est un fichier." -->
## V. Le type déclaré n'est pas le type tenu

```text
CREATE TABLE mesuree (annee INTEGER);
INSERT INTO mesuree (annee) VALUES ('douze');
SELECT annee, typeof(annee) FROM mesuree;
-- douze|text
```

```text
CREATE TABLE mesuree_stricte (annee INTEGER) STRICT;
INSERT INTO mesuree_stricte (annee) VALUES ('douze');
-- Erreur : cannot store TEXT value in INTEGER column mesuree_stricte.annee
```

- SQLite applique une affinité de type, pas un contrôle : la déclaration n'a rien empêché.
- Une table `STRICT` tient le type, et l'erreur arrive plus tôt.
- C'est Pydantic qui refuse `'douze'` à la frontière de l'API (chapitre 05).

---

## VI. Les dates n'ont pas de type propre

```text
SELECT '2026-11-04' < '2026-12-01';   -- 1, vrai
SELECT '04/11/2026' < '01/12/2026';   -- 0, faux
```

- Une date se range en `TEXT`, au format `AAAA-MM-JJ`.
- L'ordre alphabétique suit alors l'ordre chronologique : `ORDER BY` trie juste.
- Un format européen perd cette propriété, et le tri devient faux sans erreur.

---

## VII. Une colonne ne dit pas la règle métier

- Une colonne `date_emprunt` déclare une date, et rien de plus.
- Elle ne dit pas que le prêt dure quinze jours, ni qu'il est autorisé.
- Ces règles changent avec la politique, parfois sans toucher au schéma.
- Elles vivent dans le code, avec un message lisible (chapitre 07).

---

## VIII. Ce qui doit toujours être vrai, ce qui dépend du moment

| Dans la base | Dans le code |
| --- | --- |
| un livre a un auteur existant | quinze jours de prêt |
| un titre n'est pas vide | trois emprunts simultanés au maximum |
| vrai quel que soit l'écrivain | change sur décision |

Une contrainte posée trop tôt coûte une migration ; posée trop tard, elle coûte des données à nettoyer.

---

## IX. Deux clés, deux rôles

![Une salle et ses réservations : id identifie la ligne, salle_id la rattache à sa salle](assets/deck/ch08-cles.svg)

- La clé primaire identifie une ligne : unique, jamais NULL, stable dans le temps.
- La clé étrangère se place dans la table dont chaque ligne ne désigne qu'un seul parent.
- Sans index sur la clé étrangère, chaque jointure relit la table visée.

---

<!-- _footer: "**PRAGMA** : instruction SQLite qui regle un comportement du moteur pour la connexion." -->
## X. La clé étrangère n'est tenue qu'après un réglage

![Le sort d'une insertion fautive selon que le PRAGMA a été posé ou non sur la connexion](assets/deck/ch08-fk-connexion.svg)

```text
PRAGMA foreign_keys = ON;
INSERT INTO livre (titre, annee_publication, auteur_id)
VALUES ('Les Villes invisibles', 1972, 99);
-- Erreur : FOREIGN KEY constraint failed
```

- Le réglage vaut pour la connexion, pas pour le fichier : une seconde connexion repart à zéro.
- Il se repose donc à chaque ouverture, là où le programme branche sa session (chapitre 09).

---

## XI. Supprimer un parent, trois réponses

![Une salle supprimée : RESTRICT refuse, CASCADE emporte les réservations, SET NULL détache la réservation](assets/deck/ch08-suppression.svg)

- `RESTRICT` garde l'historique : une salle qui porte des réservations ne se supprime pas.

---

## XII. Le choix se raisonne par le coût de l'erreur

- `RESTRICT` oblige à traiter le cas : réaffecter les lignes, ou refuser avec un message.
- `CASCADE` se réserve aux dépendances réelles, où l'enfant n'existe pas sans son parent.
- `SET NULL` suppose une colonne nullable, donc une relation devenue facultative.

---

## XIII. Plusieurs-à-plusieurs : aucune colonne ne suffit

![Un livre peut avoir plusieurs auteurs et un auteur plusieurs livres : les deux côtés portent la patte multiple](assets/deck/ch08-relations.svg)

- Une colonne contient une valeur, donc un seul auteur : le second écrase le premier.
- La question qui tranche : peut-on avoir plusieurs parents à la fois ?

---

## XIV. La table d'association

![La table livre_auteur entre livre et auteur, sa clé primaire composée des deux clés étrangères](assets/deck/ch08-association.svg)

- Sa clé primaire est composée des deux clés étrangères : la même paire ne peut exister deux fois.
- Elle ne contient que ces deux clés, et se traverse au lieu de se visiter.

---

## XV. L'écrire, et ce que la base refuse

```text
INSERT INTO auteur (id, nom, prenom) VALUES (2, 'Calvino', 'Italo');
INSERT INTO livre (id, titre, annee_publication, auteur_id)
VALUES (3, 'Les Villes invisibles', 1972, 2);

CREATE TABLE livre_auteur (
    livre_id  INTEGER NOT NULL REFERENCES livre(id) ON DELETE RESTRICT,
    auteur_id INTEGER NOT NULL REFERENCES auteur(id) ON DELETE RESTRICT,
    PRIMARY KEY (livre_id, auteur_id)
);

INSERT INTO livre_auteur VALUES (3, 2);
INSERT INTO livre_auteur VALUES (3, 2);
-- Erreur : UNIQUE constraint failed: livre_auteur.livre_id, livre_auteur.auteur_id
```

- L'unicité est tenue par la base, pas par la bonne volonté de l'appelant.

---

## XVI. Quand la liaison devient une entité

![Un emprunt porte son identifiant, ses deux dates et son emprunteur ; le livre le rejoint par livre_id](assets/deck/ch08-entite.svg)

- Dès qu'une liaison porte une date, un rôle ou un état, elle devient une entité avec son `id`.
- Sur un emprunt, la paire n'est plus unique : la même personne peut emprunter le même livre deux fois.

---

## XVII. Ce que l'API en expose

![La table de liaison se traverse par la route du livre, l'entité emprunt se visite par la sienne](assets/deck/ch08-table-ressource.svg)

- Une entité que l'appelant désigne se visite ; un détail d'une autre entité se traverse.
- Une table peut n'être jamais exposée : journal technique, table de travail interne.

---

## XVIII. `NULL` n'est pas une valeur

```text
SELECT count(*), count(date_retour) FROM emprunt;
-- 3|2
```

- `NULL` dit l'absence, pas zéro ni la chaîne vide : `0` et `""` sont des valeurs.
- `NULL = NULL` n'est pas vrai : une comparaison avec `NULL` rend inconnu.
- `count(*)` compte les lignes, `count(date_retour)` les valeurs.

---

## XIX. Le filtre qui écarte une ligne sans rien dire

```text
SELECT id FROM emprunt WHERE date_retour != '2026-11-18';
-- 3

SELECT id FROM emprunt
WHERE date_retour IS NULL OR date_retour != '2026-11-18';
-- 2
-- 3
```

- L'emprunt non rendu n'est ni retenu ni signalé : la comparaison rend inconnu.
- `NOT (date_retour = '2026-11-18')` ne corrige rien : l'inconnu reste inconnu.

---

## XX. Choisir la nullabilité

![Trois questions qui mènent à NOT NULL, à une colonne nullable documentée, ou à une valeur par défaut](assets/deck/ch08-nullabilite.svg)

- Le cas à éviter : la colonne nullable qui ne signifie rien, ouverte faute d'avoir tranché.
- Facultative en base, obligatoire dans l'entrée : cela se paie à la première écriture.
- `NULL = non rendu` vaut mieux qu'une convention que le prochain inversera.

---

## XXI. Ce que les contraintes garantissent

| Contrainte | Ce qu'elle garantit | Ce qu'elle ne fait pas |
| --- | --- | --- |
| `PRIMARY KEY` | une ligne identifiée, unique et non NULL | rien sur le sens de la valeur |
| `NOT NULL` | une valeur toujours présente | rien sur sa validité |
| `UNIQUE` | aucune répétition de la valeur | rien sur le format ni la casse |
| `FOREIGN KEY` | la valeur existe dans la table visée | rien si le contrôle est désactivé |
| `CHECK` | une condition simple, à chaque écriture | rien qui dépende d'une autre table |
| `DEFAULT` | une valeur quand aucune n'est fournie | rien sur la suite |

---

<!-- _footer: "**PRAGMA** : instruction SQLite qui regle un comportement du moteur pour la connexion." -->
## XXII. Un schéma déclaré n'est pas un schéma garanti

- Le type n'est tenu qu'en table `STRICT`.
- La clé étrangère n'est tenue qu'après `PRAGMA foreign_keys = ON`.
- Les deux se vérifient avant de conclure qu'une contrainte fait son travail.

---

<!-- _class: exercise -->

## XXIII. Exercices du chapitre 08

Énoncés et corrigés : [exercices 17 et 18](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/08-modelisation-relationnelle.md#08-exercices).

- 17\. Trois tables à modéliser : colonnes, types, clé primaire, clés étrangères et action de suppression.
- 18\. Le modèle confronté à trois requêtes métier, dont une que le modèle ne peut pas rendre.

---

<!-- _class: intercalaire -->
<!-- header: "09 - SQLModel : tables, relations et sessions" -->
<!-- _header: "" -->

# 09 - SQLModel : tables, relations et sessions

## I. Du schéma au code, et ce que le code ajoute

- Modèle de table et modèle de données
- Moteur et session
- Relations et clés étrangères
- Cycle de vie d'une session

Exercices 19 et 20.

---

## II. Pourquoi deux modèles pour une même forme

Un modèle de table décrit une ligne telle que la base la rend. Un modèle de données valide ce qu'un client envoie. Un seul argument les sépare :

```python
from sqlmodel import Field, Relationship, SQLModel


class Salle(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1, le=500)
    reservations: list["Reservation"] = Relationship(back_populates="salle")
```

- Sans `table=True`, le modèle valide et ne crée aucune table.
- `id: int | None` accepte l'absence : c'est la base qui attribue la valeur.
- `Field()` porte ce que l'annotation ne dit pas : clé, index, longueur.
- Les guillemets de `list["Reservation"]` annoncent une classe définie plus bas.

---

<!-- _footer: "**SQLite** : moteur SQL sans serveur : la base est un fichier." -->
## III. Les deux rôles, en regard

| | Modèle de données | Modèle de table |
| --- | --- | --- |
| Ce qu'il crée | aucune table | la table `salle` |
| Ce qu'il fait | valide une entrée, sérialise | décrit une ligne telle que la base la rend |
| L'identifiant | absent du contrat d'entrée | attribué par la base à l'insertion |
| Ce qu'il protège | l'entrée de l'API | rien : les bornes de valeur ne tiennent pas |

`max_length=80` part en `VARCHAR(80)`, et SQLite accepte une chaîne de 200 caractères. Les deux modèles partagent des champs, pas leur rôle.

---

<!-- _footer: "**URL** : adresse d'une ressource : schema, hote, chemin, parametres." -->
## IV. Pourquoi un moteur, et une session

Le moteur dit où est la base et fabrique les connexions ; la session organise un travail sur cette base. On crée le premier une fois, on ouvre la seconde à chaque travail.

```python
from sqlmodel import create_engine

engine = create_engine("sqlite:///./mediatheque.db")
```

- L'URL dit le dialecte (`sqlite`), puis la cible.
- Le moteur ne se connecte pas à sa création : il garde un pool de connexions.

---

<!-- _footer: "**URL** : adresse d'une ressource : schema, hote, chemin, parametres." -->
## V. Trois formes d'URL, trois cibles

| URL | Ce que désigne |
| --- | --- |
| `sqlite:///./mediatheque.db` | un fichier relatif au dossier courant |
| `sqlite:////chemin/absolu.db` | un chemin absolu, quatre barres obliques |
| `sqlite://` | une base en mémoire, le temps du processus |

Le chemin relatif se résout depuis le dossier de lancement du processus, pas depuis le fichier qui contient l'appel. Une base jetable s'ouvre sur `sqlite://`, ou sur un fichier supprimé avant l'essai.

---

## VI. Moteur, pool, session, objet

![Un moteur unique ouvre des connexions à la demande ; chaque session borne un travail et ne voit que ce qui est validé](assets/deck/ch09-moteur-session.svg)

- `check_same_thread=False` : SQLite refuse qu'une connexion change de fil.

---

<!-- _footer: "**ORM** : couche qui traduit les objets du code en lignes de table, et l'inverse." -->
## VII. L'ORM écrit le SQL à votre place, `echo=True` le montre

```python
from sqlmodel import create_engine

engine = create_engine("sqlite:///./mediatheque.db", echo=True)
```

- Chaque ordre envoyé à la base s'affiche, DDL comme requêtes.
- À garder en développement ; la sortie devient vite bavarde.

---

## VIII. Ce que le DDL révèle

Le modèle `Livre` du chapitre, créé avec `echo=True`, produit ce DDL :

```text
CREATE TABLE livre (
	id INTEGER NOT NULL, 
	titre VARCHAR NOT NULL, 
	annee INTEGER, 
	PRIMARY KEY (id)
)
```

- `titre` sort `NOT NULL`, `annee` ne l'est pas : l'annotation a décidé.
- La nullabilité se lit dans l'annotation, et nulle part ailleurs.

---

## IX. Trois appels, trois façons d'atteindre une ligne

```python
from sqlmodel import Session, select

with Session(engine) as session:
    auteur = session.get(Auteur, 1)
    auteurs = session.exec(select(Auteur)).all()
    calvino = session.exec(select(Auteur).where(Auteur.nom == "Calvino")).one()
```

- `get` lit par clé primaire ; `exec` prend une requête écrite avec `select`.
- `exec` rend un objet de résultat, pas une liste : d'où `all`, `first`, `one`.
- `session.query`, héritée de SQLAlchemy, est obsolète et avertit à l'usage.

---

## X. Ce que chaque appel rend quand la ligne manque

| Appel | Ligne absente |
| --- | --- |
| `session.get(Auteur, 99)` | `None` |
| `session.exec(...).first()` | `None` |
| `session.exec(...).one()` | `NoResultFound` |

`get` et `first` rendent une absence, `one` la refuse : le choix suit le contrat de la route, et c'est l'objet du chapitre 10.

---

## XI. Le `with` borne le travail, il ne le valide pas

```python
from sqlmodel import Session

with Session(engine) as session:
    session.add(salle)
    session.commit()
```

- Le `with` ferme la session ; la validation est le `commit` écrit dans le bloc.
- Sortir du bloc sans `commit` équivaut à un abandon, sans message.

---

## XII. Les états d'un objet

![Un objet passe de construit à ajouté, puis persistant ; le commit l'expire, la fermeture le détache, le rollback le ramène à construit](assets/deck/ch09-etats-objet.svg)

- Le statut décide de ce qu'on peut lire sans requête : expiré, il faut un `SELECT`.
- Détaché, il n'y a plus de session pour le faire : l'accès lève.

---

## XIII. add, flush, commit, rollback

![Un objet passe de l'attente à la base : add le suit, flush écrit, commit valide, rollback abandonne](assets/deck/ch09-cycle-session.svg)

- `commit` appelle `flush` de lui-même.
- Un `flush` explicite ne sert qu'à lire l'identifiant avant la fin.

---

## XIV. Après un rollback, la mémoire garde l'identifiant

Sur un `Livre` ajouté, flushé puis annulé, la trace mesurée :

```text
id avant add        : None
id après add        : None
id après flush      : 1
id en mémoire après rollback : 1
lignes en base      : 0
```

- `rollback` défait le travail de la base, pas celui de la mémoire.
- Un identifiant lu sur un objet après un échec ne prouve rien.
- Après une `IntegrityError`, `rollback` est obligatoire : la session reste invalide.

---

## XV. Ce que fait le commit aux valeurs lues

Après un `commit`, l'objet ne garde que son état interne :

```text
__dict__ de l'objet       : ['_sa_instance_state']
lecture du titre ensuite  : la valeur revient, par un SELECT
```

- Par défaut `expire_on_commit=True` : les valeurs lues quittent l'objet.
- Relire un attribut déclenche alors un `SELECT`, si la session est ouverte.
- Session fermée entre-temps : l'accès lève `DetachedInstanceError`.
- Une relation se charge à la demande ; le message parle de `lazy load`.

---

## XVI. Trois sorties de l'objet détaché

| Sortie | Ce qu'elle coûte |
| --- | --- |
| lire dans la session, rendre un modèle de données | rien de plus, c'est la sortie propre |
| `expire_on_commit=False` | un confort : les valeurs peuvent être périmées |
| rouvrir une session pour relire | une requête de plus |

---

## XVII. La clé étrangère est une colonne, la relation un attribut

- `Relationship` ajoute un attribut Python ; la clé étrangère crée la colonne.
- `back_populates` relie les deux sens : `Auteur.livres` et `Livre.auteur`.
- Une relation sans clé étrangère : du code lisible, aucune contrainte en base.

---

## XVIII. Comment on écrit les deux sens

```python
from sqlmodel import Field, Relationship, SQLModel


class Auteur(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    nom: str
    livres: list["Livre"] = Relationship(back_populates="auteur", passive_deletes="all")


class Livre(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    titre: str
    auteur_id: int | None = Field(default=None, foreign_key="auteur.id", ondelete="RESTRICT")
    auteur: Auteur | None = Relationship(back_populates="livres")
```

- `auteur_id` porte la clé étrangère ; `auteur` et `livres`, la navigation.
- `list["Livre"]` est entre guillemets : la classe est définie plus bas.
- `passive_deletes="all"` laisse la base trancher à la suppression.

---

## XIX. Deux formes de relation, deux écritures

![Un auteur a plusieurs livres par auteur_id ; livres et étiquettes passent par la table livreetiquette](assets/deck/ch09-relations.svg)

- Un-à-plusieurs : la clé étrangère dans l'enfant, la paire déclarée des deux côtés.
- Plusieurs-à-plusieurs : aucune colonne, une table de liaison citée en `link_model`.

---

## XX. Le piège des guillemets

Mettre l'union entière entre guillemets échoue au premier objet construit :

```text
InvalidRequestError: ... expression 'Auteur | None' failed to locate a name
```

- `auteur: "Auteur | None"` : SQLAlchemy cherche une classe de ce nom.
- Les guillemets entourent le nom de classe seul : `list["Livre"]`.
- Quand la classe est déjà connue, l'annotation s'écrit sans guillemets.
- `foreign_key="auteur.id"` nomme table et colonne ; l'annotation dit la nullabilité.

---

## XXI. Plusieurs-à-plusieurs : link_model

| Geste | Ce que la base fait |
| --- | --- |
| insérer deux fois le même couple | `UNIQUE constraint failed: livreetiquette.livre_id, livreetiquette.etiquette_id` |
| retirer une étiquette d'un livre | seule la ligne de liaison disparaît |

- La table de liaison se déclare comme une table, deux clés en clé primaire.
- Les deux côtés citent `link_model` et `back_populates` : une seule ne suffit pas.
- Une table de liaison qui porte des données propres reste utilisable ainsi.

---

## XXII. Pourquoi create_all a besoin des modèles importés

![La classe entre dans le registre des métadonnées ; create_all ne crée que les tables absentes](assets/deck/ch09-create-all.svg)

```python
from sqlmodel import SQLModel

from modele import Auteur, Livre  # noqa: F401  (déclare les tables)

SQLModel.metadata.create_all(engine)
```

- `SQLModel.metadata` ne contient que les classes chargées, d'où l'import.
- Sans cet import, aucune table n'est créée, sans exception ni message.

---

## XXIII. create_all ne fait pas évoluer une base

Sur le même fichier, un second modèle a gagné une colonne `annee` :

```text
OperationalError: no such column: livre.annee
```

- Une colonne ajoutée au modèle n'apparaît pas dans une table existante.
- Le second `create_all` passe sans erreur ; la première lecture échoue.
- En développement, on supprime le fichier ; sur une base peuplée, il faut une migration.

---

## XXIV. Pourquoi brancher les clés étrangères à la connexion

Une clé étrangère SQLite n'est pas appliquée sans réglage, et ce réglage vaut pour la connexion, pas pour le fichier :

```python
from sqlalchemy import event


@event.listens_for(engine, "connect")
def active_les_cles_etrangeres(dbapi_connection, _record):
    """Active le contrôle des clés étrangères sur chaque connexion ouverte."""
    curseur = dbapi_connection.cursor()
    curseur.execute("PRAGMA foreign_keys=ON")
    curseur.close()
```

- La fonction est appelée à chaque connexion ouverte, pas une fois pour toutes.

---

## XXV. Ce que le réglage change, mesuré

| Situation | Sans le réglage | Avec le réglage |
| --- | --- | --- |
| insérer un livre avec `auteur_id = 99` | accepté | `FOREIGN KEY constraint failed` |
| supprimer un auteur qui a encore des livres | accepté, `auteur_id` orphelin | `FOREIGN KEY constraint failed` |

`PRAGMA foreign_keys` rend `0` sans ce branchement et `1` avec. Le second cas laisse des lignes qui ne désignent plus rien, silencieusement.

---

<!-- _class: exercise -->

## XXVI. Exercices du chapitre 09

Énoncés et corrigés : [exercices 19 et 20](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/09-sqlmodel-tables-relations.md#09-exercices).

- 19\. Le schéma de la médiathèque en SQLModel, relations dans les deux sens, et deux refus à provoquer.
- 20\. Étiquettes et table de liaison, puis quatre affirmations sur `flush`, `rollback` et `commit` à trancher sur la sortie.

---

<!-- _class: intercalaire -->
<!-- header: "10 - CRUD persistant et requêtes" -->
<!-- _header: "" -->

# 10 - CRUD persistant et requêtes

## I. De la mémoire à la table, ce qui ne change pas

- Remplacer le stockage mémoire
- Créer et lire
- Filtres, tri et pagination
- Gérer les doublons et les absences

Exercices 21 et 22.

---

## II. Pourquoi une table plutôt qu'un dictionnaire

| Ce que le métier demande | Un dictionnaire | Une table |
| --- | --- | --- |
| garder après un redémarrage | non | oui |
| partager entre deux processus | non | oui |
| refuser un doublon | si le code y pense | la contrainte le fait |
| attribuer un identifiant | au code, un seul écrivain | à la base |

Aucun des quatre ne se rattrape par du code applicatif : la base les tient à la place du code.

---

<!-- _footer: "**ORM** : couche qui traduit les objets du code en lignes de table, et l'inverse." -->
## III. Le trajet d'une requête jusqu'à la base

![La dépendance ouvre la session, la route construit la requête, l'ORM et le moteur la traduisent en SQL, la base rend les lignes, la réponse est sérialisée et la session se referme](assets/deck/ch10-trajet-requete.svg)

- La route ne voit ni le moteur ni le SQL : elle tient une session.
- Une session par requête : elle porte la connexion, puis la rend.

---

## IV. La dépendance : `database.py`

```python
# database.py
from collections.abc import Iterator
from typing import Annotated

from fastapi import Depends
from sqlmodel import Session, create_engine

engine = create_engine(
    "sqlite:///reservations.db",
    connect_args={"check_same_thread": False},
)


def get_session() -> Iterator[Session]:
    """Ouvre une session pour une requête, et la referme quoi qu'il arrive."""
    with Session(engine) as session:
        yield session


SessionDep = Annotated[Session, Depends(get_session)]
```

- `check_same_thread=False` : SQLite refuse par défaut le changement de fil.
- Le `yield` sépare l'ouverture de la route de sa fermeture.

---

<!-- _footer: "**injection** : defaut ou une valeur fournie par l'appelant devient du code execute." -->
## V. L'intégration : la route reçoit une session

```python
# main.py
from fastapi import FastAPI
from sqlmodel import select

from database import SessionDep
from modeles import Salle
from schemas import SalleRead

app = FastAPI()


@app.get("/salles", response_model=list[SalleRead])
def lister_salles(session: SessionDep) -> list[Salle]:
    """Rend toutes les salles."""
    return list(session.exec(select(Salle)).all())
```

- La route reçoit une session, jamais le moteur.
- C'est cette injection qui rend le moteur remplaçable (chapitre 12).
- Ces imports plats supposent les quatre fichiers dans le même dossier.

---

## VI. Ce qu'un `commit` écrit

![add place l'objet sans rien écrire, commit écrit et attribue l'identifiant, refresh relit la ligne, une contrainte refusée lève et impose un rollback](assets/deck/ch10-commit.svg)

- Avant `commit`, rien n'est écrit : l'`id` n'existe pas encore.
- Après `commit`, les attributs sont expirés : `refresh` relit la ligne.

---

## VII. `first`, `one`, `one_or_none` : ce qu'elles font d'un imprévu

| Méthode | Aucun résultat | Un seul | Plusieurs |
| --- | --- | --- | --- |
| `.first()` | `None` | l'objet | le premier, sans erreur |
| `.one()` | lève `NoResultFound` | l'objet | lève `MultipleResultsFound` |
| `.one_or_none()` | `None` | l'objet | lève `MultipleResultsFound` |
| `.all()` | `[]` | une liste d'un élément | tous |

- `.first()` ne signale jamais que plusieurs lignes correspondaient.
- `.all()` rend une liste vide : une réponse valide, pas une erreur.
- Deux lignes pour un identifiant signalent un schéma faux.

---

## VIII. Une route qui filtre, trie et borne

```python
# main.py
from typing import Annotated

from fastapi import Depends, FastAPI, Query
from sqlmodel import Session, select

from database import get_session
from modeles import Salle
from schemas import SalleRead

app = FastAPI()

COLONNES_TRIABLES = {"nom": Salle.nom, "capacite": Salle.capacite}


@app.get("/salles", response_model=list[SalleRead])
def lister_salles(
    session: Annotated[Session, Depends(get_session)],
    capacite_min: int | None = None,
    tri: str = "nom",
    offset: int = 0,
    limit: Annotated[int, Query(ge=1, le=100)] = 10,
) -> list[Salle]:
    """Liste les salles, avec filtre facultatif, tri et pagination."""
    statement = select(Salle)

    if capacite_min is not None:
        statement = statement.where(Salle.capacite >= capacite_min)

    colonne = COLONNES_TRIABLES.get(tri, Salle.nom)
    statement = statement.order_by(colonne).offset(offset).limit(limit)
    return list(session.exec(statement).all())
```

- Un paramètre laissé à `None` n'ajoute aucune condition.
- Sans borne, un client demande un million de lignes et la base les lit.

---

## IX. Le tri vient d'une liste fermée

| Ce que reçoit le client | Ce que la route emploie |
| --- | --- |
| `tri=nom` | `Salle.nom` |
| `tri=capacite` | `Salle.capacite` |
| toute autre valeur | `Salle.nom`, la valeur par défaut |

- Un nom de colonne reçu du client est une requête à composer.
- Le laisser passer, c'est une injection par une autre porte.

---

## X. Une page dit ce qu'elle rend, pas ce qui reste

- Le total et le nombre d'éléments rendus sont deux informations.
- Une pagination qui ne donne que le second laisse deviner la suite.
- Compter la table coûte une seconde requête, à écrire à part.
- Une ligne de plus que la page suffit à savoir s'il existe une suite.

---

## XI. Une collection vide est une réponse, pas une erreur

- `GET /salles` sur une base neuve rend `200` et `[]`.
- `GET /salles/1/reservations` rend `[]` si la salle 1 existe.
- `404` dit que l'adresse ne désigne rien, pas que le résultat est vide.
- Un `404` sur une liste vide fait traiter une erreur qui n'existe pas.

---

## XII. Quatre refus métier, une enveloppe

| Situation | Code | Corps |
| --- | --- | --- |
| la salle est déjà connue | `409` | `salle_deja_connue` |
| la plage chevauche une réservation de la salle | `409` | `salle_indisponible` |
| l'effectif dépasse la capacité de la salle | `409` | `capacite_depassee` |
| l'annulation vise une réservation dont le début est passé | `409` | `annulation_tardive` |
| le corps de la requête est invalide | `422` | `validation` |

- Le refus métier et l'erreur de validation n'ont pas le même statut.
- Ils partagent la même enveloppe, et le client la lit de même.
- Message mesuré d'un recouvrement : "Cette salle est déjà réservée sur cette plage."

---

## XIII. Trois refus à ne pas confondre

| Situation | Code | Ce que le client comprend |
| --- | --- | --- |
| corps incomplet, type faux, hors bornes, plage inversée | `422` | sa charge utile est invalide, il la corrige |
| identifiant inconnu dans l'adresse | `404` | la ressource visée n'existe pas |
| corps valide, contredit l'état de la base | `409` | sa demande est correcte, le moment ne l'est pas |

- Une route qui ne peut produire aucun des trois n'a pas de contrat.
- Un `404` ne suit pas cette enveloppe : il porte `detail`, et c'est voulu.

---

## XIV. L'enveloppe d'un refus, telle qu'elle sort

```json
{
  "code": "validation",
  "message": "Le corps de la requête ne respecte pas le contrat.",
  "details": [
    {"champ": "corps", "message": "Value error, la fin doit être postérieure au début"}
  ]
}
```

- Un `422` : la syntaxe est correcte, le contenu est refusé par le contrat.
- Le `422` ajoute sous `details` la liste des champs en cause.
- Le `409` porte son code et son message, sans autre clé.

---

## XV. Un doublon : trois lignes de défense

![Le test préalable laisse passer deux clients, le commit tranche, la trappe traduit le refus en 409](assets/deck/ch10-doublon-defense.svg)

- La contrainte de table : elle rend le doublon impossible, quel que soit le chemin.
- Le test préalable : il améliore le message, sans rien garantir.

---

## XVI. La trappe `IntegrityError`, dans l'ordre

```python
# main.py, dans la route de création
from sqlalchemy.exc import IntegrityError

from erreurs import SalleIndisponible
from modeles import Reservation

reservation = Reservation.model_validate(donnees)
session.add(reservation)
try:
    session.commit()
except IntegrityError as erreur:
    session.rollback()
    raise SalleIndisponible("Cette salle est déjà réservée à cet instant.") from erreur

session.refresh(reservation)
```

- `rollback` d'abord : sans lui, la session reste inutilisable ensuite.
- `409` ensuite : le corps est valide, c'est l'état de la base qui refuse.
- `from erreur` pour finir : la cause reste aux journaux, pas dans la réponse.

---

## XVII. Un `SELECT` avant l'`INSERT` ne garantit rien

![Deux clients passent le même test et insèrent ; un seul commit aboutit, l'autre lève](assets/deck/ch10-course-select-insert.svg)

- Entre les deux, une autre requête insère la même ligne.
- Un doublon et un recouvrement sont deux règles distinctes.

---

## XVIII. `where()` envoie une valeur, jamais de la syntaxe

```python
# main.py, dans une route qui a reçu session
from sqlmodel import select, text

from modeles import Reservation

# La forme à ne jamais écrire : la valeur devient de la syntaxe
session.exec(text(f"SELECT * FROM reservation WHERE demandeur = '{demandeur}'"))

# La seule forme correcte : la valeur voyage comme paramètre lié
session.exec(select(Reservation).where(Reservation.demandeur == demandeur))
```

- Avec la première, `Camille' OR '1'='1` change le sens de la requête.
- Avec la seconde, la valeur est comparée telle quelle et ne trouve rien.
- Le tri suit la même règle : une colonne traduite, jamais reçue.

---

## XIX. Le chargement différé, et le N+1

![Sans selectinload, une requête pour la liste puis une par ligne ; avec selectinload, deux requêtes en tout](assets/deck/ch10-n-plus-un.svg)

- `reservation.salle.nom` dans une boucle charge une salle par élément.
- Cent réservations sur cinq salles : six requêtes, la session se souvient.
- Les données sont justes, le coût ne l'est pas, rien ne le signale.

---

## XX. Charger ce qu'on va sérialiser

```python
# main.py, dans une route qui a reçu session
from sqlalchemy.orm import selectinload
from sqlmodel import select

from modeles import Reservation

statement = select(Reservation).options(selectinload(Reservation.salle))
reservations = session.exec(statement).all()
```

- `selectinload` charge toutes les salles en une seconde requête.
- Sur un objet détaché, la relation lève : la route charge ce qu'elle sérialise.
- L'ORM ne charge pas ce qu'on ne lui demande pas : ça se paie à la lecture.

---

## XXI. Supprimer un parent qui a des enfants

| Acteur | Ce qu'il décide |
| --- | --- |
| la base | applique `RESTRICT`, `CASCADE` ou `SET NULL` |
| l'ORM | sans `passive_deletes`, il détache les enfants en `NULL` |
| votre code | traduit `IntegrityError` en réponse |

- Sans `passive_deletes`, le `RESTRICT` ne protège plus rien.
- `passive_deletes="all"` laisse la base trancher.
- Le refus mesuré : `FOREIGN KEY constraint failed`, après un `rollback`.
- Pas de route de suppression de salle : sans sens avec des réservations.

---

## XXII. Ce que l'ORM ne fait pas

- Il ne décide pas de l'ordre des lignes : sans `order_by`, aucun ordre.
- Il n'applique pas les contraintes qu'il n'a pas déclarées.
- Il ne traduit pas ses erreurs : `IntegrityError` remonte en `500`.
- Il n'isole pas deux transactions concurrentes : c'est la base.

---

<!-- _class: exercise -->

## XXIII. Exercices du chapitre 10

Énoncés et corrigés : [exercices 21 et 22](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/10-crud-persistant-requetes.md#10-exercices).

- 21\. Le CRUD de réservation porté de la mémoire à SQLModel, clé étrangère comprise.
- 22\. Un script qui interroge l'API : ce que chaque statut apprend de la route.

---

## XXIV. Ce que ce bloc a livré

- Une session par requête, ouverte par une dépendance et refermée.
- Le `commit` écrit, le `rollback` abandonne : seul un `commit` fait exister.
- Quatre refus métier, une enveloppe, un doublon que la base détecte.
- Une requête paramétrée ne laisse aucune valeur devenir de la syntaxe.

---

<!-- _class: intercalaire -->
<!-- header: "11 - Configuration et structure d'un projet d'API" -->
<!-- _header: "" -->

# 11 - Configuration et structure d'un projet d'API

## I. Assembler sans se connecter

- Arborescence minimale
- Routeurs, schémas, modèles et services
- Configuration par variables d'environnement
- Éviter les effets de bord à l'import

Exercices 23 et 24.

---

## II. Ce qui se dégrade dans un fichier unique

| Ce qui se dégrade | Pourquoi ça coûte |
| --- | --- |
| les routes | la table des routes n'est plus lisible d'un coup d'oeil |
| les responsabilités | la chaîne de connexion côtoie les règles métier |
| le code | `with Session(engine)` revient dans chaque route |

Le troisième point est le plus coûteux, parce qu'il ne se voit pas : chaque copie peut oublier `commit`, `refresh` ou la fermeture.

Un fichier unique reste la bonne forme pour une API de trois routes : le seuil n'est pas un nombre de lignes.

---

## III. L'arborescence du projet

![L'arbre réel du projet de réservation : ce qui reste à la racine, et les cinq entrées de app/ avec leur rôle](assets/deck/ch11-arborescence.svg)

- `app/` est le paquet : tout le code importable vit dessous.
- Un dossier dont la responsabilité ne se dit pas en une phrase est à supprimer.

---

<!-- _footer: "**pytest** : outil de test Python : il decouvre les fichiers test_*.py et execute leurs fonctions." -->
## IV. Le fichier qui décrit les dépendances

```text
# requirements.txt
fastapi
uvicorn[standard]
sqlmodel==0.0.24
python-dotenv
```

- Il liste ce que l'application importe pour tourner, et rien de plus.
- L'épingle de `sqlmodel` fige la pile : les sorties montrées dans ce cours viennent de cette version.
- `requirements-dev.txt` le reprend par `-r requirements.txt`, puis ajoute `pytest` et `httpx`.

---

## V. Engendrer la liste, pas la deviner

```bash
python -m pip freeze > requirements.txt
```

- `freeze` liste tout ce que l'environnement contient, dépendances transitives comprises.
- La sortie se relit : on retire ce qui n'est pas un besoin de l'application, on épingle ce qui doit l'être.
- Un fichier écrit de mémoire oublie une dépendance, et le projet ne s'installe plus ailleurs.

---

## VI. L'interpréteur et le dossier de travail

- L'IDE doit pointer l'interpréteur du `.venv`, sinon l'import échoue alors que l'installation a réussi.
- Le dossier de travail doit être la racine du projet : c'est lui qui décide de la résolution des imports.
- Lancé depuis `app/` au lieu de la racine, `uvicorn app.main:app` rend `ModuleNotFoundError: No module named 'app'`.

---

## VII. Une responsabilité par dossier

| Dossier | Responsabilité | Ce qu'il ne fait pas |
| --- | --- | --- |
| `app/routers/` | exposer des routes HTTP | écrire du SQL, lire l'environnement |
| `app/models/` | décrire tables et schémas d'échange | ouvrir une session, connaître une route |
| `app/db/` | fournir un moteur et une session | contenir des règles métier |
| `app/conf/` | lire la configuration | décider quoi faire d'une base absente |

- Chaque dossier importé est un paquet, il porte donc un `__init__.py`.
- Une requête écrite dans une route se déplace mal : elle appartient à un service.

---

## VIII. Le fichier principal assemble

![Deux routeurs montés sous API_PREFIX, et les adresses qu'ils publient](assets/deck/ch11-assemblage.svg)

- `app/main.py` ne connaît ni la base ni les modèles : il monte, il n'interroge pas.
- `tags` ouvre une section par routeur dans `/docs` et dans `/openapi.json`.

---

## IX. Ce que contient `app/main.py`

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
- Le préfixe se pose à un seul endroit : posé deux fois, il décale l'adresse publiée.
- Le chemin vide `""` donne `/reservations` ; `"/"` donnerait une redirection `307`.
- Deux routes sur la même adresse : la première déclarée gagne, l'ordre tranche.

---

## X. Importer dans un paquet : absolu ou relatif

![Deux façons de lancer le même fichier : en module depuis la racine, les deux formes d'import se résolvent ; en script, ni l'une ni l'autre](assets/deck/ch11-imports.svg)

- L'absolu nomme le paquet (`app.db.session`), le relatif la position (`..db.session`).
- La règle : exécuter en module, depuis la racine, avec `python -m app.main`.

---

## XI. Ce que Python répond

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

## XII. La configuration sort du code

- La même application, une autre base : le code ne change pas.
- Une valeur écrite dans le code se change par un commit.
- Un secret écrit dans le code finit dans l'historique, qui ne s'efface pas.
- Une valeur d'environnement se change sans reconstruire l'image.

---

## XIII. Le module de configuration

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
- Une valeur lue une fois au démarrage est figée jusqu'au prochain : c'est un choix.

---

## XIV. Le chemin d'une variable d'environnement

![Deux sources, un seul environnement de processus, puis une seule porte de lecture dans le code](assets/deck/ch11-config.svg)

- `load_dotenv()` n'écrase pas une variable déjà définie dans l'environnement.

---

## XV. Variable absente : silence ou erreur

| Lecture | Si la variable manque | Quand l'erreur apparaît |
| --- | --- | --- |
| `os.environ.get("DATABASE_URL")` | rend `None` | plus loin, dans un message qui ne la nomme pas |
| `os.environ["DATABASE_URL"]` | lève `KeyError` | au démarrage, avec le nom de la variable |

Un repli quand la valeur par défaut est sans danger, une erreur franche quand aucune ne l'est.

---

## XVI. Le `.env.example`, et ce qui ne se commite pas

| Fichier | Versionné | Rôle |
| --- | --- | --- |
| `.env` | non | les valeurs de cette machine |
| `.env.example` | oui | la forme attendue, sans valeur sensible |
| `.gitignore` | oui | exclut `.env`, `__pycache__/`, `*.pyc` et `data/` |

- Sans ce modèle, le nouveau venu lit le code pour deviner les variables, et en oublie une.
- Un secret écrit dans un fichier versionné est perdu, même retiré au commit suivant.

---

## XVII. Le moteur et la session, dans un module

```python
# app/db/session.py
from collections.abc import Iterator

from sqlmodel import Session, create_engine

from app.conf.settings import DATABASE_URL, SQL_ECHO

engine = create_engine(
    DATABASE_URL,
    echo=SQL_ECHO,
    connect_args={"check_same_thread": False},
)


def get_session() -> Iterator[Session]:
    with Session(engine) as session:
        yield session
```

---

## XVIII. Ce que la dépendance fait, et ne fait pas

![La dépendance ouvre la session avant la route, la cède par yield, puis le bloc with la ferme au retour](assets/deck/ch11-session.svg)

- `create_engine` prépare un pool : aucune connexion avant le premier ordre SQL.
- `SessionDep` remplace la signature `session: Session = Depends(get_session)`.
- Une session par requête, fermée en sortie, même si la route lève une exception.
- Elle ne gère pas la transaction : `commit()` reste à votre charge.

---

## XIX. Ce qui peut tourner à l'import

![La frontière passe entre lire le processus et toucher une ressource extérieure : d'un côté l'environnement et le pool, de l'autre la connexion et le schéma](assets/deck/ch11-import.svg)

- La frontière est l'accès à une ressource extérieure : fichier de données, réseau, base.
- `create_all` vit dans `app/db/init.py` : à la main, le schéma est un événement daté.
- Un import qui échoue faute de base est un défaut de structure, pas un incident.
- Un test qui importe l'application hérite de tout ce que l'import a fait.

---

<!-- _class: exercise -->

## XX. Exercices du chapitre 11

Énoncés et corrigés : [exercices 23 et 24](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/11-configuration-structure-projet.md#11-exercices).

- 23\. L'API d'un seul fichier réorganisée, et son `500` de création corrigé.
- 24\. La configuration sortie dans l'environnement, le fichier d'exemple livré,
  et la preuve qu'un import n'ouvre aucune connexion.

---

<!-- _class: intercalaire -->
<!-- header: "12 - Tests de base avec pytest et TestClient" -->
<!-- _header: "" -->

# 12 - Tests de base avec pytest et TestClient

## I. Prouver sans lancer de serveur

- Pourquoi un test de fumée
- Découverte et assertions
- Client de test et base de test

Exercices 25 et 26.

---

## II. Trois vérifications, pas une de plus

- L'application s'importe, et ses modules se trouvent.
- Une route répond avec le statut annoncé par son contrat.
- Le corps de la réponse a la forme attendue, avec les champs attendus.

Un test de fumée ne mesure pas la qualité : il constate que le service tient debout.

---

## III. Ce que le test attrape, ce qu'il laisse passer

| Ce qu'il attrape | Ce qu'il laisse passer |
| --- | --- |
| une route supprimée ou renommée par mégarde | un calcul juste sur l'exemple et faux sur une valeur limite |
| un champ du schéma d'échange qui change de nom | une route qui répond `200` à qui n'a rien à y faire |
| une validation devenue trop stricte, qui refuse une entrée acceptée | une écriture concurrente qui perd une ligne sur deux |
| une exception non traitée qui rend `500` au lieu du `201` | une requête lente, un index manquant, une fuite de mémoire |

---

## IV. Un message n'est pas un contrat

- Un test qui vérifie un message mot pour mot casse à la première reformulation.
- Il n'apprend rien sur le contrat, et il faut le réécrire à chaque fois.

---

## V. Un test qui n'échoue jamais ne protège rien

- Il faut le voir échouer une fois, sans quoi il ne prouve rien.
- On provoque donc le défaut exprès, on lit l'échec, puis on rétablit.
- Un échec lu une fois vaut dix succès.

---

## VI. Un test, trois temps

![Préparer un état connu, appeler une fois, vérifier le code puis le corps](assets/deck/ch12-trois-temps.svg)

- Faites-le échouer d'abord : un test écrit après coup passe souvent du premier coup.
- Chaque temps tient en quelques lignes : un état, un appel, des assertions.
- Une assertion par propriété, avec un nom de test qui dit laquelle.

---

## VII. Ce que pytest regarde

![De la racine du projet aux fonctions exécutées, et ce qui est ignoré](assets/deck/ch12-decouverte.svg)

- À la racine du projet, il prend les fichiers `test_*.py` et `*_test.py`.
- Dans chacun, les fonctions dont le nom commence par `test`, et rien d'autre.
- Une fonction mal nommée est ignorée : `no tests ran` ressemble à une réussite.

---

## VIII. Le plus petit test possible

```python
# tests/test_premier.py
def test_addition():
    assert 1 + 1 == 2
```

- Un fichier, une fonction, un `assert` : aucune classe, aucun héritage, rien à déclarer.
- `assert` est le mot-clé du langage, réécrit par pytest pour montrer les deux côtés.

---

## IX. Lancer la campagne depuis la racine

```bash
python -m pytest -q
```

- Le `-m` passe par l'interpréteur, qui ajoute la racine du projet au chemin d'import.
- `pytest` seul n'ajoute que le dossier du test : `No module named 'app'`, code 2.
- Mesuré sans `tests/__init__.py` : `pytest` rend 2, `python -m pytest` rend `2 passed`.
- `-q` raccourcit le résumé ; le nom du test qui échoue reste affiché.

---

## X. Deux paquets hors de l'application

```text
# requirements-dev.txt
-r requirements.txt
pytest
httpx
```

- `pytest` et `httpx` ne sont pas des dépendances de l'application : ils vivent à part.
- `TestClient` s'appuie sur `httpx`, que l'application n'installe pas pour tourner.

---

## XI. Appeler l'application sans serveur ni port

```python
# tests/test_reservations.py
from fastapi.testclient import TestClient

from app.main import app

client = TestClient(app)


def test_lister_salles_vide() -> None:
    reponse = client.get("/salles")
    assert reponse.status_code == 200
    assert reponse.json() == []
```

- `TestClient(app)` prend l'application en argument, jamais une adresse.
- Sans override, ce client lit la base de développement : le `[]` dépend de son contenu.
- La réponse rend `status_code`, `json()` et `text`, comme une vraie réponse.

---

## XII. Ce que le client de test fait vraiment

![En production le transport est traversé, en test il est court-circuité](assets/deck/ch12-client-test.svg)

- Le chemin reste complet : routage, dépendances, validation, sérialisation, erreurs.
- Seul le transport est court-circuité : ni port, ni uvicorn, ni paquet réseau.
- Un test vert prouve que l'application répond, pas qu'elle démarre.
- `client.post(url, json={...})` pose `Content-Type: application/json`.

---

## XIII. Trois assertions pour une création

```python
# dans le test, après client.post(...)
assert reponse.status_code == 201
assert corps["salle_id"] == 1        # l'entrée du client a été transportée
assert "id" in corps                 # le serveur a décidé quelque chose de plus
```

- Le `201` prouve que la route existe et que l'écriture a abouti.
- Un test qui n'affirme que le `201` passe sur une API qui accepte le corps et le jette.
- C'est la régression qu'on introduit en refactorant une signature.

---

## XIV. Un refus se lit comme un succès

```python
# dans le test, après un POST au corps incomplet
assert reponse.status_code == 422
detail = reponse.json()["detail"]
assert detail[0]["loc"] == ["body", "salle_id"]
```

- Le schéma a refusé le corps avant l'appel de la route, pas une règle métier.
- On affirme `loc`, jamais `msg`, dont la formulation change avec Pydantic.
- `detail[0]` suppose un champ fautif : trois erreurs arrivent dans un ordre non garanti.

---

## XV. Le corps d'un refus, champ par champ

```json
{
  "detail": [
    {
      "type": "missing",
      "loc": ["body", "salle_id"],
      "msg": "Field required"
    }
  ]
}
```

- `type` dit la nature de l'erreur, `loc` son emplacement, `msg` sa formulation.
- `loc` est le chemin lu par un programme ; `msg` est une phrase pour un humain.
- Chaque entrée porte aussi la valeur reçue, omise dans cet extrait.

---

## XVI. Pourquoi une base de test

- Un client construit ainsi lit la base de `DATABASE_URL`, et y écrit une vraie ligne.
- Relancé deux fois, il en écrit deux : le jour où l'API refuse un doublon, il échoue.
- Le verdict dépend alors de l'état du poste, pas du code testé.

---

## XVII. Le moteur, et pourquoi StaticPool

```python
# tests/test_reservations.py - le même fichier, complété
from fastapi.testclient import TestClient
from sqlalchemy.pool import StaticPool
from sqlmodel import Session, SQLModel, create_engine

from app.db.session import get_session
from app.main import app

# Une base SQLite en mémoire, conservée d'une session à l'autre.
MOTEUR_TEST = create_engine(
    "sqlite://",
    connect_args={"check_same_thread": False},
    poolclass=StaticPool,
)
```

- `"sqlite://"` désigne une base en mémoire : aucun fichier à nettoyer après coup.
- `StaticPool` garde une seule connexion ; sinon, chaque accès ouvrirait une base vide.

---

## XVIII. La session de test, et le client neuf

```python
def _session_de_test():
    """Dépendance de session branchée sur la base de test."""
    with Session(MOTEUR_TEST) as session:
        yield session


def client_de_test() -> TestClient:
    """Rend un client branché sur une base de test vide, au schéma créé."""
    SQLModel.metadata.drop_all(MOTEUR_TEST)
    SQLModel.metadata.create_all(MOTEUR_TEST)
    app.dependency_overrides[get_session] = _session_de_test
    return TestClient(app)
```

- `client_de_test()` rend un client neuf, sur une base vidée puis recréée.
- Le remplacement est consulté à chaque requête, pas à la construction du client.
- Un client créé au niveau du module ne déclenche jamais la remise à zéro.

---

## XIX. Le trajet complet, du test à la base

![Le test passe par le client, l'application, puis la session substituée jusqu'à la base en mémoire](assets/deck/ch12-base-test.svg)

- Le test n'ouvre aucun port : la requête entre directement dans l'application.
- `dependency_overrides` substitue la session à chaque requête, sans toucher au code.
- Les routes lisent et écrivent dans la base en mémoire, vidée à chaque test.

---

## XX. Ce que la base de test ne prouve pas

| Limite | Ce qui échappe au test |
| --- | --- |
| Le schéma vient du code, pas de la base réelle | une migration oubliée n'apparaît pas ici |
| SQLite n'impose pas les clés étrangères par défaut | une réservation vers une salle absente passe |
| Deux tests partagent la même base | l'isolation dépend de `drop_all`, pas du test |
| Aucune couverture n'est mesurée | une route jamais appelée ne laisse aucune trace |
| Le transport n'est pas testé | ni port, ni uvicorn, ni conteneur |

---

<!-- _class: exercise -->

## XXI. Exercices du chapitre 12

Énoncés et corrigés : [exercices 25 et 26](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/12-tests-de-base-pytest-testclient.md#12-exercices).

- 25\. Le test de la création réussie, sans écrire une ligne dans la base de développement.
- 26\. Le test de l'entrée invalide : le refus attendu, le champ nommé, et aucune réservation créée.

---

<!-- _class: intercalaire -->
<!-- header: "13 - Rappel Docker et exécution locale" -->
<!-- _header: "" -->

# 13 - Rappel Docker et exécution locale

## I. L'API hors du poste, sans rien réinstaller

- Le fichier SQLite comme base de l'application
- Image, conteneur et volume
- Un fichier de construction simple
- Variables d'environnement et réseau local

Exercices 27 et 28.

---

## II. Un fichier, pas un serveur

![La bibliothèque sqlite3 vit dans le processus de l'API et écrit un fichier du disque, sans serveur à joindre](assets/deck/ch13-fichier.svg)

- Aucun service à démarrer, aucun port à joindre : la base est dans le processus.

---

## III. Lire l'adresse dans l'environnement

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

- Le chemin est relatif au répertoire de travail, pas au fichier `database.py`.
- Sans dossier `data/`, l'échec est net : `unable to open database file`.
- La base ne se versionne pas : `.gitignore` porte `data/*.db`, `.env`, `.venv/`.

---

## IV. Trois objets, et deux façons de monter un dossier

| Objet | Ce que c'est | Ce qui survit |
| --- | --- | --- |
| image | un système de fichiers figé et construit | elle-même, tant qu'on la garde |
| conteneur | un processus lancé depuis l'image | rien : sa couche meurt à l'arrêt |
| volume nommé | un espace de stockage géré par Docker, monté | au conteneur, jusqu'à sa suppression |
| dossier monté | un dossier de l'hôte, monté | à tout : c'est l'hôte qui le détient |

---

## V. Ce qui survit à quoi

![Une image lance un conteneur ; ce qu'il écrit dans sa couche meurt à l'arrêt, seuls le volume nommé et le dossier monté restent](assets/deck/ch13-survie.svg)

---

## VI. Le piège de l'atelier

- Sans montage, la base disparaît avec le conteneur qui l'a écrite.
- Le dossier monté survit à tout et se sauvegarde depuis l'hôte.
- Deux conteneurs sur le même dossier écrivent le même fichier : SQLite le supporte mal.

---

## VII. Les sept instructions du Dockerfile

| Instruction | Rôle |
| --- | --- |
| `FROM` | l'image de départ |
| `ENV` | des variables valables à la construction et au lancement |
| `WORKDIR` | le répertoire de travail, ancrage des chemins relatifs |
| `COPY` | des fichiers du projet dans l'image |
| `RUN` | une commande pendant la construction |
| `EXPOSE` | le port écouté, à titre documentaire |
| `CMD` | la commande lancée au démarrage |

`RUN pip install -r requirements-dev.txt` : l'image installe aussi les outils de test.

---

## VIII. L'ordre des instructions n'est pas cosmétique

![Les dépendances sont copiées et installées avant le code, ce qui garde la couche d'installation réutilisable](assets/deck/ch13-couches.svg)

- Corriger une virgule dans le code ne réinstalle aucune dépendance.
- Copier tout le projet d'abord ferait réinstaller à chaque correction.

---

## IX. Le Dockerfile de l'API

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
- `PYTHONUNBUFFERED=1` : sans elle, les journaux arrivent en retard, ou jamais.

---

## X. Exclure ce qui n'a rien à faire dans l'image

```text
.git
.venv
__pycache__
*.pyc
.pytest_cache
.env
data
```

`tests` n'y figure pas : l'atelier exécute les tests dans le conteneur.

---

## XI. 0.0.0.0, et EXPOSE n'ouvre rien

![Le port publié relie le poste au conteneur ; c'est l'adresse d'écoute du serveur qui décide si la requête arrive](assets/deck/ch13-publication.svg)

- Un oubli de publication ne produit aucune erreur : la requête n'arrive jamais.
- Publier sur un autre port change l'adresse d'entrée, pas les routes du contrat.

---

## XII. La configuration entre par l'environnement

```bash
docker run --rm -p 8000:8000 -e DATABASE_URL=sqlite:///./data/app.db reservation-api:0.1
docker run --rm -p 8000:8000 --env-file .env reservation-api:0.1
```

- La même image sert au poste et ailleurs : seule la configuration change.
- Le `.env` local ne se versionne pas ; le modèle `.env.example`, si.
- Un secret écrit dans un Dockerfile reste dans la couche, définitivement.

---

## XIII. Dans un conteneur, localhost n'est pas le poste

![Le mot localhost ne désigne pas la même machine selon le côté de la frontière du conteneur](assets/deck/ch13-localhost.svg)

- Une API qui interroge `localhost:5432` cherche un serveur dans son propre conteneur.
- Pour SQLite, la question ne se pose pas : il n'y a qu'un fichier monté.

---

## XIV. Un fichier Compose, un seul service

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
- `environment` fixe la configuration, `volumes` monte `data/` : la base survit au `down`.
- La clé `version:` est obsolète : Compose l'ignore et affiche un avertissement.

---

## XV. Lire les journaux, seul terminal du conteneur

```bash
docker compose logs api
docker compose logs --tail 50 api
docker compose logs -f api
```

- `logs` rend l'historique, `--tail 50` le limite, `-f` le suit en continu.
- On y lit la ligne de démarrage : si elle affiche `127.0.0.1`, rien n'arrivera.
- Puis les erreurs de la base, et les traces d'exception au démarrage.

---

## XVI. Arrêter sans rien casser

| Commande | Ce qu'elle fait |
| --- | --- |
| `stop` | arrête les conteneurs, qui restent là |
| `down` | les supprime avec le réseau du projet, les images restent |
| `down -v` | supprime en plus les volumes nommés, pas un dossier monté |

- Docker envoie `SIGTERM`, laisse dix secondes, puis tue : uvicorn ferme ses connexions.
- La sortie qui s'arrête ne prouve pas que le serveur s'est arrêté proprement.

---

## XVII. Lancer une commande ponctuelle

```bash
docker compose run --rm api python -m app.db.init
docker compose run --rm api python -m pytest
```

- `run` démarre un conteneur neuf du même service, exécute, puis le supprime.
- Les tests tournent dans l'environnement de l'image : mêmes dépendances.

---

<!-- _class: exercise -->

## XVIII. Exercices du chapitre 13

Énoncés et corrigés : [exercices 27 et 28](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/13-docker-et-execution-locale.md#13-exercices).

- 27\. L'API sur un fichier SQLite, la base renommée, et le message d'erreur lu puis expliqué.
- 28\. L'image construite et l'API en conteneur, la base sur un montage, et le lancement documenté.

---

<!-- _class: intercalaire -->
<!-- header: "TP-01 - API de réservation" -->
<!-- _header: "" -->

# TP-01 - API de réservation

## XIX. Le socle, de bout en bout

- Le contexte
- Le contrat
- Le travail demandé
- Le livrable et son auto-évaluation

---

## XX. Deux ressources, une relation

![Une salle porte plusieurs réservations ; la réservation ne désigne sa salle que par salle_id](assets/deck/tp01-relation.svg)

- Une salle : un nom, une capacité.
- Une réservation : un demandeur, un effectif, une plage, et sa salle.
- Le nom de la salle vit dans une seule table : rien à corriger ailleurs.

---

## XXI. L'architecture attendue

![Les couches du projet : uvicorn, les routeurs, les modèles, la base, et ce que la configuration et les tests atteignent](assets/deck/tp01-architecture.svg)

- `models/` sépare la table, le modèle d'entrée et le modèle de sortie.
- Les bornes se déclarent dans le modèle d'entrée, jamais dans la route.
- `conf/` porte `DATABASE_URL` : le chemin de la base se règle sans toucher au code.

---

## XXII. Le contrat, en six routes

| Méthode | Route | Succès | Refus |
| --- | --- | --- | --- |
| `GET` | `/salles` | `200` | - |
| `POST` | `/salles` | `201` | `422` |
| `POST` | `/reservations` | `201` | `404`, `409`, `422` |
| `GET` | `/reservations/{id}` | `200` | `404` |
| `DELETE` | `/reservations/{id}` | `204` | `404`, `409` |
| `GET` | `/salles/{id}/reservations` | `200` | `404` |

Quatre `409`, chacun son code : `salle_deja_connue`, `salle_indisponible`, `capacite_depassee`, `annulation_tardive`.

La dernière ligne n'existe que pour la relation : salle inconnue, `404`, pas une liste vide.

---

## XXIII. Ce que le contrat n'écrit pas

- Aucun préfixe : un projet qui en monte un décale l'adresse publiée.
- Ni remplacement, ni modification, ni liste globale des réservations.
- Une réservation ne se modifie pas : elle s'annule et se refait.
- C'est une décision de contrat, pas un oubli.

---

## XXIV. Un refus, trois codes possibles

![Trois questions posées dans l'ordre : corps valide, ressource existante, état du serveur h:330](assets/deck/tp01-refus.svg)

- `404` pour une ressource absente : le corps garde `detail`.
- `409` quand l'état du serveur s'y oppose, et c'est votre code qui le décide.
- Le code fait partie du contrat, le message est libre.

---

## XXV. Les trois règles du domaine

| Ce que le service refuse | Code |
| --- | --- |
| deux plages d'une même salle se recouvrent | `salle_indisponible` |
| l'effectif dépasse la capacité de la salle | `capacite_depassee` |
| une réservation commencée ne s'annule plus | `annulation_tardive` |

- La base n'arrête que deux départs identiques ; le recouvrement décalé, c'est votre code.
- Annuler libère la plage : elle se réserve à nouveau.

---

## XXVI. Ce que le TP ne demande pas

| Écarté | Pourquoi |
| --- | --- |
| authentification, droits | ils arrivent en fin de parcours |
| pagination, filtre, tri | hors du cas d'usage |
| migration outillée | le schéma se crée par un geste explicite |
| Docker | facultatif, le README le dit |

> Un contrat qui ne dit pas ce qu'il exclut laisse croire qu'il demande tout.

Énoncé : [TP-01, API de réservation](https://github.com/DiginamicAcademy/cours-python-pour-les-api/blob/main/14-TP-01-api-crud.md#tp-01-i-le-contexte).

---

## XXVII. Quatre commandes, depuis un clone neuf

```bash
pip install -r requirements-dev.txt
python -m app.db.init
uvicorn app.main:app --reload
python -m pytest
```

- `app.db.init` avant la première requête : sans les tables, la route rend `500`.
- `uvicorn` se lance à la racine : `sqlite:///./data/app.db` part de là.
- Les tests tapent une base en mémoire, jamais le fichier de développement.

---

## XXVIII. Le parcours d'une requête

![De la requête à la réponse : routeur, dépendances, modèles, et les deux sorties d'erreur](assets/deck/tp01-flux.svg)

- Le `422` ne s'écrit pas à la main : il sort du modèle d'entrée.
- Un refus métier lève ; un gestionnaire unique le rend en enveloppe.

---

<!-- _class: lead -->
<!-- _header: "" -->

# Ce qu'on emporte

- Une API est un contrat : ce qui entre est validé, ce qui sort est filtré, ce qui est refusé porte un code.
- Le code de statut dit qui doit agir ; le contrat de la ressource dit ce qu'on peut demander.
- Une session par requête, un `commit` qui écrit, un `rollback` qui n'efface que la base.
- Pydantic tient la forme, SQLModel tient la persistance, le client de test tient la preuve.
- La suite du parcours : les tests logiciels avec Python.

