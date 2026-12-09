[← Chapitre précédent](01-ce-qu-est-une-api.md) · [Sommaire](Readme.md) · [Chapitre suivant →](03-json-et-premiere-api-fastapi.md)

# 02 - HTTP et REST pour les API

## Objectifs

Le chapitre précédent a posé les rôles : un client demande, un serveur répond. Reste
à ouvrir l'enveloppe. Ce chapitre lit de vraies requêtes et de vraies réponses,
montre où placer chaque information, et donne les règles qui rendent une API
prévisible : des méthodes qui disent l'intention, des codes qui disent le résultat,
des adresses qui nomment des choses.

À l'issue de ce chapitre, vous serez capable de :

- lire une requête et une réponse HTTP, et nommer chaque partie ;
- placer une information au bon endroit : adresse, en-tête ou corps ;
- choisir une méthode selon l'intention, et dire si l'appel peut être rejoué sans risque ;
- interpréter une famille de codes de statut et choisir le code adapté à une réponse ;
- nommer les routes d'une API REST à partir des ressources d'un domaine ;
- expliquer ce qu'impose l'absence d'état côté serveur.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Requête et réponse](#02-i-requête-et-réponse)
- [II. URL, en-têtes et corps](#02-ii-url-en-têtes-et-corps)
- [III. Méthodes et idempotence](#02-iii-méthodes-et-idempotence)
- [IV. Familles de codes de statut](#02-iv-familles-de-codes-de-statut)
- [V. Ressources, collections et conventions REST](#02-v-ressources-collections-et-conventions-rest)
- [VI. Statelessness](#02-vi-statelessness)
- [Exercices](#02-exercices)

<a id="02-i-requête-et-réponse"></a>

## I. Requête et réponse

HTTP (HyperText Transfer Protocol, protocole de transfert hypertexte) est le format
de ces messages. Sa sémantique est fixée par la RFC 9110 (Request for Comments,
texte de normalisation publié en juin 2022) : elle définit ce que signifient une
méthode, un en-tête et un code, indépendamment de la version du protocole, qu'il
s'agisse de HTTP/1.1, de HTTP/2 ou de HTTP/3. Elle reprend et remplace les RFC
7231 à 7233 et 7235, ainsi qu'une partie de la 7230 ; la 7234, consacrée aux
caches, est reprise par la RFC 9111.

Un échange HTTP est un texte. On peut le lire, le recopier dans un cahier, le
comparer à ce qu'un client a réellement envoyé. C'est la première raison de
commencer par là : tout le reste du parcours ne fait que fabriquer ces deux
messages.

### A. La requête

Une requête tient en trois parties : une ligne de départ, des champs d'en-tête,
un corps éventuel. La ligne de départ porte la méthode, la cible et la version.

```http
GET /livres/42 HTTP/1.1
Host: api.mediatheque.example
Accept: application/json
```

- `GET` est la **méthode** : l'intention du client, ici lire sans modifier.
- `/livres/42` est la **cible** : le chemin de la ressource sur ce serveur.
- `HTTP/1.1` est la **version** du protocole employée pour cet échange.
- `Host` désigne le service demandé. En HTTP/1.1, il est obligatoire, parce qu'une
  même adresse IP peut héberger plusieurs services distincts.
- `Accept` annonce le format de représentation que le client sait lire.

Une ligne vide sépare toujours les en-têtes du corps. Ici elle est immédiatement
suivie de la fin du message : une requête `GET` n'a pas de corps défini par la
norme.

### B. La réponse

Le serveur répond selon la même grammaire : une ligne de départ, des en-têtes, un
corps.

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{"id": 42, "titre": "Les Villes invisibles", "auteur": "Italo Calvino", "disponible": false}
```

- `200` est le **code de statut**, `OK` sa phrase de raison.
- `Content-Type` annonce le format du corps : ici du JSON.
- Le corps porte la **représentation** de la ressource, au sens du chapitre 1.

La phrase de raison est décorative. Les clients lisent le code, jamais le texte
qui l'accompagne : un serveur peut écrire `200 Très bien` sans changer le sens de
la réponse. Ne mettez donc jamais d'information utile dans cette phrase.

### C. Ce que la réponse ne dit pas

Une réponse arrive après une requête, mais rien ne garantit qu'elle arrive. Le
réseau peut perdre la réponse alors que le serveur a déjà traité la demande. Le
client se retrouve alors devant une question sans réponse : l'opération a-t-elle
eu lieu ?

C'est cette incertitude, et non l'élégance, qui justifie les deux sections qui
suivent. La méthode dit si l'appel peut être rejoué sans conséquence (section III),
et le code dit ce qui s'est réellement passé (section IV). Sans ces deux
informations, un client n'a que deux mauvais choix : abandonner une opération
peut-être réussie, ou la rejouer peut-être deux fois.

<a id="02-ii-url-en-têtes-et-corps"></a>

## II. URL, en-têtes et corps

Une requête offre trois emplacements pour l'information : l'adresse, les en-têtes
et le corps. Chacun a un rôle, et l'erreur de placement est la première cause
d'API illisible.

### A. L'adresse

Une URL (Uniform Resource Locator) est la forme la plus courante d'un URI
(Uniform Resource Identifier, identifiant de ressource uniforme). Elle se décompose
en parties stables.

| Partie | Exemple | Rôle |
| --- | --- | --- |
| schéma | `https` | le protocole employé |
| autorité | `api.mediatheque.example` | l'hôte, et le port s'il n'est pas celui par défaut |
| chemin | `/livres/42` | la ressource visée sur cet hôte |
| chaîne de requête | `?disponible=false&tri=titre` | les paramètres, sous forme de couples clé-valeur |
| fragment | `#resume` | une ancre interne au document |

Le fragment mérite une mention : il n'est jamais envoyé au serveur. Il reste chez
le client, qui s'en sert pour se positionner dans un document déjà reçu. Une API
ne le voit donc jamais, et il ne peut pas servir de paramètre.

Python découpe une adresse sans bibliothèque supplémentaire.

```python
from urllib.parse import parse_qs, urlsplit

adresse = "https://api.mediatheque.example/livres/42?disponible=false&tri=titre#resume"
parties = urlsplit(adresse)

print(parties.scheme)            # https
print(parties.netloc)            # api.mediatheque.example
print(parties.path)              # /livres/42
print(parties.query)             # disponible=false&tri=titre
print(parties.fragment)          # resume
print(parse_qs(parties.query))   # {'disponible': ['false'], 'tri': ['titre']}
```

Deux remarques sur ce que l'on voit. Le chemin désigne la ressource et ne contient
aucun verbe : `/livres/42`, pas `/getLivre?id=42`. Les paramètres de la chaîne de
requête, eux, ne sont pas hiérarchiques : leur ordre n'a pas de sens, et
`parse_qs` rend toujours une liste de valeurs par clé, parce qu'une même clé peut
apparaître plusieurs fois (`?tag=roman&tag=essai`).

### B. Les en-têtes

Les en-têtes sont des métadonnées, écrites `Nom: valeur`. Leur nom est insensible
à la casse : `Content-Type` et `content-type` désignent le même champ.

Quelques-uns suffisent à lire la plupart des échanges.

| En-tête | Sens | Écrit par |
| --- | --- | --- |
| `Host` | service demandé | le client, obligatoire en HTTP/1.1 |
| `Accept` | format de réponse accepté | le client |
| `Content-Type` | format du corps envoyé ou rendu | l'émetteur du corps |
| `Authorization` | preuve d'identité de l'appelant | le client |
| `Location` | adresse de la ressource créée | le serveur, avec un `201` |
| `Allow` | méthodes admises sur cette ressource | le serveur, avec un `405` |
| `WWW-Authenticate` | mode d'authentification attendu | le serveur, avec un `401` |

Les en-têtes ne sont pas faits pour transporter des données métier. Ils sont lus
par des intermédiaires (proxies, caches, journaux) et leur taille est bornée en
pratique par les serveurs. Un catalogue de cent livres ne passe pas par un
en-tête.

### C. Le corps

Le corps porte les données. Dans une requête, il apparaît avec `POST`, `PUT` et
`PATCH`, et son format est annoncé par `Content-Type`. Dans une réponse, il porte
la représentation, ou le détail d'une erreur.

Trois règles pratiques.

- Un `GET` n'a pas de corps défini par la norme : n'y comptez pas pour filtrer.
  Les filtres vont dans la chaîne de requête.
- Un `204 No Content` n'a pas de corps du tout. Y écrire un document est une
  contradiction.
- Le JSON (JavaScript Object Notation) transmis est du texte encodé en UTF-8 ;
  `application/json` n'a donc pas besoin d'un paramètre `charset`. Le chapitre
  suivant détaille ce format.

<a id="02-iii-méthodes-et-idempotence"></a>

## III. Méthodes et idempotence

La méthode dit l'intention, et le protocole attribue à chaque intention des
propriétés précises. Ces propriétés ne sont pas décoratives : elles décident de ce
qu'un client a le droit de faire quand il doute.

### A. Cinq méthodes, cinq intentions

| Méthode | Intention | Exemple | Codes de succès courants |
| --- | --- | --- | --- |
| `GET` | lire une ressource | `GET /livres/42` | `200` |
| `POST` | créer dans une collection, ou déclencher un traitement | `POST /livres` | `201` |
| `PUT` | créer ou remplacer la ressource à une adresse connue | `PUT /livres/42` | `200`, `204` |
| `PATCH` | modifier une partie d'une ressource | `PATCH /livres/42` | `200`, `204` |
| `DELETE` | supprimer une ressource | `DELETE /livres/42` | `204` |

Deux méthodes servent surtout à l'outillage : `HEAD` demande les en-têtes sans le
corps, `OPTIONS` demande ce que la ressource accepte.

Une précision de vocabulaire qui évite les confusions en revue de code : `PATCH`
n'est pas défini par la RFC 9110 mais par la RFC 5789. Le protocole prévoit d'en
ajouter d'autres ; un serveur doit répondre `501 Not Implemented` à une méthode
qu'il ne connaît pas, et `405 Method Not Allowed` à une méthode connue mais
refusée sur cette ressource.

### B. Sûre et idempotente

Deux propriétés, souvent confondues, portent des noms précis.

- Une méthode est **sûre** (safe) quand elle ne demande aucune modification de
  l'état du serveur : `GET`, `HEAD`, `OPTIONS` et `TRACE`.
- Une méthode est **idempotente** quand rejouer la même requête plusieurs fois
  produit le même effet sur le serveur qu'un seul appel : toutes les méthodes sûres,
  plus `PUT` et `DELETE`.

| Méthode | Sûre | Idempotente |
| --- | --- | --- |
| `GET` | oui | oui |
| `HEAD` | oui | oui |
| `OPTIONS` | oui | oui |
| `PUT` | non | oui |
| `DELETE` | non | oui |
| `POST` | non | non |
| `PATCH` | non | non garantie |

L'idempotence porte sur l'effet, pas sur la réponse. Supprimer deux fois le livre
42 laisse le serveur dans le même état, mais le premier appel rend `204` et le
second `404` : c'est toujours la même ressource absente.

Voilà pourquoi ces deux propriétés décident de la reprise. Après une coupure
réseau, un client peut rejouer sans risque un `GET`, un `PUT` ou un `DELETE`.
Rejouer un `POST` peut créer deux fois la même chose : le client doit d'abord
vérifier l'état, ou s'appuyer sur une clé d'idempotence fournie par l'éditeur de
l'API, convention utile mais absente de la norme.

### C. Qui décide de l'adresse

La différence entre `POST` et `PUT` ne porte pas sur le corps, mais sur qui choisit
l'adresse de la ressource.

- `POST /livres` : le client envoie un livre sans identifiant, le serveur décide.
  Il répond `201 Created` et indique dans `Location` l'adresse de la ressource
  créée, par exemple `/livres/57`.
- `PUT /livres/42` : le client impose l'adresse. Le serveur crée la ressource si
  elle n'existe pas, ou remplace son état par celui du corps.

Attention au mot remplacer. Un `PUT` n'est pas une fusion : les champs absents du
corps ne sont pas conservés, ils disparaissent ou prennent leur valeur par défaut.
Pour n'envoyer que le champ modifié, c'est `PATCH` qu'il faut employer, et non un
`PUT` partiel. Le format des instructions de `PATCH` est défini par la requête
elle-même : JSON Merge Patch (RFC 7396) est le plus courant.

<a id="02-iv-familles-de-codes-de-statut"></a>

## IV. Familles de codes de statut

Le code de statut est un entier de trois chiffres. Le premier chiffre donne la
classe, les deux suivants précisent le cas. Un client peut donc traiter une réponse
dont il ignore le sens exact : `417` lui dit déjà qu'il s'agit d'une erreur
imputable à sa requête, même s'il ne connaît pas le nom de ce code.

### A. Les cinq classes

| Classe | Sens | Exemples | Qui doit réagir |
| --- | --- | --- | --- |
| `1xx` | information, réponse intermédiaire | `100 Continue` | la pile réseau, jamais votre code |
| `2xx` | succès | `200 OK`, `201 Created`, `204 No Content` | personne |
| `3xx` | redirection | `301 Moved Permanently` | le client, qui suit l'indication |
| `4xx` | erreur imputable à la requête | `400`, `401`, `403`, `404` | le client, qui doit corriger sa demande |
| `5xx` | erreur imputable au serveur | `500 Internal Server Error`, `503 Service Unavailable` | le serveur, ou l'exploitant |

La frontière entre `4xx` et `5xx` n'est pas une nuance de politesse : elle dit qui
doit agir. Renvoyer `500` pour un identifiant mal formé envoie l'équipe
d'exploitation chercher une panne qui n'existe pas.

### B. Les codes qu'on écrit réellement

| Code | Nom | Quand l'employer |
| --- | --- | --- |
| `200` | OK | succès avec un corps |
| `201` | Created | une ressource vient d'être créée, avec `Location` |
| `202` | Accepted | la demande est acceptée mais le traitement n'est pas terminé |
| `204` | No Content | succès sans corps, typiquement après un `DELETE` |
| `400` | Bad Request | la requête est malformée, ou un paramètre est invalide |
| `401` | Unauthorized | l'appelant ne s'est pas authentifié, avec `WWW-Authenticate` |
| `403` | Forbidden | l'appelant est authentifié mais n'a pas le droit |
| `404` | Not Found | la ressource n'existe pas à cette adresse |
| `405` | Method Not Allowed | la méthode n'est pas admise sur cette ressource, avec `Allow` |
| `409` | Conflict | la demande contredit l'état actuel de la ressource |
| `415` | Unsupported Media Type | le format du corps envoyé n'est pas accepté |
| `422` | Unprocessable Content | le corps est bien formé, mais son contenu est refusé |
| `500` | Internal Server Error | une erreur non prévue a interrompu le traitement |
| `503` | Service Unavailable | le service est momentanément indisponible |

Les classes `3xx` concernent surtout les navigateurs et les caches. Une API les
écrit rarement, sauf pour signaler qu'une ressource a changé d'adresse de façon
définitive.

### C. Trois pièges classiques

**Deux codes qui portent mal leur nom.** `401 Unauthorized` signifie en réalité
non authentifié : aucune preuve d'identité valable n'a été fournie. `403
Forbidden` signifie authentifié, mais pas autorisé. Un `401` s'accompagne d'un
en-tête `WWW-Authenticate` qui indique comment s'authentifier ; un `403` n'en a pas
besoin, puisque la solution n'est pas de fournir une meilleure preuve.

**Quatre codes qui ne sont pas interchangeables.** `400` pour une
requête malformée. `415` quand le format du corps n'est pas accepté, par exemple du
texte envoyé à une route qui n'accepte que du JSON. `409` quand la demande est
correcte mais contredit l'état actuel, comme créer un livre dont l'ISBN
(International Standard Book Number, numéro international normalisé du livre) est
déjà enregistré. `422` quand le format est bon mais le contenu refuse d'être traité :
un titre vide, une date de retour antérieure à la date d'emprunt.

**Un succès qui n'en est pas un.** Un client qui teste le code pour
décider du succès traitera une erreur comme un succès. Si le traitement n'a pas
abouti, le code doit le dire.

Le code situe le résultat, le corps en donne le détail. L'un ne remplace pas
l'autre : un `404` nu laisse le client deviner, un corps explicite lui dit quoi
faire.

<a id="02-v-ressources-collections-et-conventions-rest"></a>

## V. Ressources, collections et conventions REST

REST (REpresentational State Transfer) est un style d'architecture décrit par Roy
Fielding dans sa thèse de 2000. Ce n'est pas un protocole, ni une norme, ni un
cahier des charges : c'est un ensemble de contraintes qui, tenues ensemble,
donnent un système prévisible. Six contraintes le définissent :

1. séparation client-serveur ;
2. absence d'état côté serveur, traitée à la section VI ;
3. réponses déclarées cacheables ou non ;
4. interface uniforme ;
5. système en couches, un client ignorant les intermédiaires ;
6. code à la demande, contrainte facultative et rarement mise en oeuvre.

Les quatre premières suffisent à décrire ce qu'on appelle aujourd'hui une API REST.
L'interface uniforme se résume à trois gestes : nommer les ressources par des
adresses, les manipuler par les méthodes du protocole, et faire porter aux messages
de quoi se décrire eux-mêmes (`Content-Type`, `Accept`).

### A. Une ressource est un nom, pas un verbe

La règle la plus utile du style REST tient en une phrase : l'adresse nomme une
chose, la méthode dit ce qu'on lui veut.

| Adresse | Verdict | Raison |
| --- | --- | --- |
| `/livres` | correct | une collection |
| `/livres/42` | correct | un élément de la collection |
| `/getLivre?id=42` | à éviter | le verbe est dans l'adresse |
| `/livres/42/supprimer` | à éviter | `DELETE` dit déjà l'intention |
| `/Livres/42` | à éviter | deux conventions de casse dans la même API |

Quelques conventions, sans valeur normative mais très répandues : pluriel pour les
collections, minuscules, pas d'extension de fichier (`/livres/42`, pas
`/livres/42.json` : c'est `Accept` qui choisit le format), et une seule façon
d'écrire les séparateurs, trait d'union de préférence.

### B. La table des routes d'une ressource

Pour une collection et ses éléments, le jeu de routes est toujours le même.

| Intention | Méthode | Chemin | Succès | Échec courant |
| --- | --- | --- | --- | --- |
| lister | `GET` | `/livres` | `200` | `400` si un filtre est invalide |
| lire | `GET` | `/livres/42` | `200` | `404` |
| créer | `POST` | `/livres` | `201` + `Location` | `409`, `422` |
| remplacer | `PUT` | `/livres/42` | `200` ou `204` | `404`, `422` |
| modifier | `PATCH` | `/livres/42` | `200` | `404`, `422` |
| supprimer | `DELETE` | `/livres/42` | `204` | `404` |

Cette table se lit comme un contrat. Un client qui la connaît pour une ressource
la devine pour toutes les autres : c'est là tout le bénéfice du style, et la raison
pour laquelle une exception non documentée coûte cher.

### C. Relations, filtres et actions

Une relation se traduit par une adresse imbriquée, sur un seul niveau :
`/auteurs/7/livres` liste les livres de l'auteur 7. Au-delà d'un niveau, l'adresse
devient illisible et l'information passe mieux en filtre : `/livres?auteur=7`.

Les filtres, le tri et la pagination vivent dans la chaîne de requête, jamais dans
le chemin :

```text
/livres?disponible=true&tri=titre&page=2&taille=20
```

Ces noms de paramètres sont une convention d'API, pas une règle du protocole.
Chaque éditeur choisit les siens ; il les documente et ne les change plus.

Reste le cas qui ne se plie pas au CRUD (create, read, update, delete : créer,
lire, modifier, supprimer) : une action qui n'est ni une création ni une
suppression franche. Rendre un livre emprunté peut s'écrire `DELETE /emprunts/31`
si le retour clôt l'emprunt, ou `POST /emprunts/31/retour` si l'on
veut garder la trace du retour. Les deux se défendent ; ce qui ne se défend pas,
c'est de changer d'option d'une route à l'autre sans le documenter.

<a id="02-vi-statelessness"></a>

## VI. Statelessness

La RFC 9110 ouvre sa présentation par cette phrase : HTTP est un protocole sans
état au niveau applicatif. Statelessness, ou absence d'état, est la contrainte la
plus structurante du style REST, et celle qui se paie le plus cher quand on
l'oublie.

### A. Ce que cela veut dire

Le serveur ne conserve rien de la requête précédente. Pour traiter la requête
`GET /livres/42`, il n'a besoin que d'elle : la méthode, l'adresse, les
en-têtes et le corps éventuel suffisent à décider de la réponse.

Trois conséquences directes.

- Le serveur peut redémarrer entre deux requêtes sans perdre le fil.
- Plusieurs instances peuvent répondre à la suite, sans partager de mémoire.
- Un intermédiaire peut retenter ou déplacer une requête sans casser la logique.

### B. État des données et état de session

Absence d'état ne veut pas dire absence de mémoire. Elle distingue deux choses.

- L'**état des données** est partagé et durable : il vit dans la base de données.
  Un livre emprunté le reste, quel que soit le nombre de serveurs.
- L'**état de session** est propre à un client et à un moment : qui il est, ce
  qu'il a déjà fait. Dans un protocole sans état, il voyage avec chaque requête,
  porté par un jeton ou un cookie que le client renvoie à chaque appel.

C'est ainsi qu'un protocole sans état simule une conversation suivie : le client
rappelle son identité à chaque fois, le serveur ne la mémorise pas. Le module de
sécurité logicielle, en fin de parcours, détaille ces mécanismes.

### C. Le piège du cache en mémoire

Le contresens le plus fréquent consiste à ranger une information de session dans
une variable du programme.

```python
compteur = 0  # une variable de module, recréée à chaque démarrage du processus


def prochain_numero() -> int:
    global compteur
    compteur += 1
    return compteur
```

Ce code fonctionne sur un poste, avec un seul processus. Dès qu'un second
processus sert des requêtes, les deux compteurs divergent ; après un redémarrage,
le compteur repart de zéro. L'information n'était pas dans le service, elle était
dans un des serveurs qui l'exécutaient.

Le raisonnement vaut pour un cache de session, une liste de clients connectés ou
un compteur d'appels. Ce qui doit survivre à une requête appartient à la base, ou
au client.

### D. Ce que cela impose à l'écriture

- Une requête doit être compréhensible seule, sans consulter l'historique.
- Tout ce qui identifie l'appelant voyage dans la requête.
- Une ligne de journal doit suffire à reconstituer un incident.

C'est cette propriété qui rend l'idempotence exploitable : si une requête se suffit
à elle-même, la rejouer ne dépend d'aucun contexte perdu.

<a id="02-exercices"></a>

## Exercices

### Exercice 3 - Lire un échange HTTP (durée ~15 min)

Voici trois échanges avec l'API d'une médiathèque.

Échange A :

```http
GET /livres/42 HTTP/1.1
Host: api.mediatheque.example
Accept: application/json
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

{"id": 42, "titre": "Les Villes invisibles", "auteur": "Italo Calvino", "disponible": false}
```

Échange B :

```http
POST /livres HTTP/1.1
Host: api.mediatheque.example
Content-Type: application/json

{"titre": "Le Nom de la rose", "auteur": "Umberto Eco"}
```

```http
HTTP/1.1 201 Created
Location: /livres/57
Content-Type: application/json

{"id": 57, "titre": "Le Nom de la rose", "auteur": "Umberto Eco", "disponible": true}
```

Échange C :

```http
DELETE /livres/99 HTTP/1.1
Host: api.mediatheque.example
```

```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{"detail": "Livre 99 introuvable"}
```

Pour chacun, répondez par écrit :

1. la méthode, la cible et le code de statut ;
2. ce que le client a appris, en une phrase ;
3. qui a écrit chaque en-tête affiché : le client ou le serveur ;
4. si l'appel peut être rejoué sans risque après une coupure réseau, et pourquoi.

<details>
<summary>Corrigé - Exercice 3</summary>

| Échange | Méthode et cible | Statut | Ce que le client apprend |
| --- | --- | --- | --- |
| A | `GET /livres/42` | `200` | le livre 42 existe, en voici la représentation |
| B | `POST /livres` | `201` | le livre est créé, son adresse est `/livres/57` |
| C | `DELETE /livres/99` | `404` | aucun livre 99 à supprimer |

Qui écrit quoi :

- `Host` et `Accept` sont écrits par le client : ils décrivent sa demande.
- `Content-Type` est écrit par l'émetteur du corps : par le client en B, par le
  serveur en A et en C.
- `Location` est écrit par le serveur, en B : c'est lui qui a attribué
  l'identifiant 57, le client ne pouvait donc pas le connaître.

Reprise après coupure :

- A (`GET`) : rejouable, la méthode est sûre et idempotente.
- B (`POST`) : non rejouable en l'état. Si la réponse s'est perdue, le client ne
  sait pas si le livre a été créé ; un second `POST` produirait un doublon. Il doit
  d'abord vérifier, par exemple avec `GET /livres?tri=titre`.
- C (`DELETE`) : rejouable, la méthode est idempotente. Le second appel rendra un
  nouveau `404`, et le serveur restera dans le même état : le livre 99 absent.

</details>

### Exercice 4 - Corriger méthode et code (durée ~15 min)

Six intentions, six requêtes proposées, six réponses proposées. Chaque ligne
contient au moins une erreur de méthode, d'adresse ou de code. Corrigez et
justifiez en une phrase.

| # | Intention | Requête proposée | Réponse proposée |
| --- | --- | --- | --- |
| 1 | lire le livre 42 | `GET /livres/42` | `201 Created` |
| 2 | créer un livre | `POST /livres` | `200 OK` |
| 3 | supprimer le livre 42, qui existe | `POST /livres/42/supprimer` | `200 OK`, corps vide |
| 4 | modifier le seul titre du livre 42 | `PUT /livres/42` avec `{"titre": "..."}` | `204 No Content` |
| 5 | créer un livre dont l'ISBN est déjà enregistré | `POST /livres` | `404 Not Found` |
| 6 | créer un livre avec un corps envoyé en `text/plain` | `POST /livres` | `400 Bad Request` |

<details>
<summary>Corrigé - Exercice 4</summary>

| # | Correction | Justification |
| --- | --- | --- |
| 1 | `200 OK` | une lecture réussie n'a rien créé ; `201` annonce une création |
| 2 | `201 Created`, avec `Location` | la ressource vient d'être créée et le serveur en donne l'adresse |
| 3 | `DELETE /livres/42`, réponse `204 No Content` | la méthode porte l'intention, l'adresse nomme la ressource, et un succès sans corps se dit `204` |
| 4 | `PATCH /livres/42` | un `PUT` remplace l'état complet : les autres champs du livre seraient perdus |
| 5 | `409 Conflict` | la requête est correcte, mais elle contredit l'état actuel : l'ISBN est déjà pris |
| 6 | `415 Unsupported Media Type` | la requête est bien formée, c'est le format du corps qui n'est pas accepté |

Deux remarques sur les lignes 1 et 3 : le `201` de la ligne 1 est un code de
succès, donc un client naïf n'aurait pas vu l'erreur, et rien dans la réponse ne
l'aurait signalée ; un `500` au moins se remarque. Et le verbe dans l'adresse de
la ligne 3 rend la route impossible à deviner pour un client qui connaît déjà
`/livres/42` par sa lecture.

</details>

### Exercice 5 - Les routes d'une médiathèque (durée ~25 min)

On veut une API pour une petite médiathèque. Les besoins exprimés sont les
suivants :

- un catalogue de livres, chacun décrit par un identifiant, un titre, un auteur,
  un ISBN et une disponibilité ;
- des auteurs, qui ont plusieurs livres ;
- des emprunts : un livre emprunté par un abonné, avec une date de retour prévue ;
- la liste des livres disponibles, et la liste des livres d'un auteur ;
- l'enregistrement d'un emprunt, et le retour d'un livre.

Rendez un tableau de routes ayant quatre colonnes : méthode, chemin, intention,
code de succès. Ajoutez une colonne pour le principal code d'échec attendu, puis
deux colonnes de plus répondant à ces deux questions :

1. la route est-elle idempotente ?
2. après une coupure réseau, le client peut-il la rejouer sans vérification ?

Terminez par un paragraphe justifiant le choix retenu pour le retour d'un livre,
et par la liste des routes que vous avez volontairement écartées.

Cases à cocher avant de rendre :

- [ ] chaque ligne porte une méthode et un chemin, sans verbe dans le chemin
- [ ] les collections sont au pluriel et les éléments identifiés dans l'adresse
- [ ] les filtres sont dans la chaîne de requête, pas dans le chemin
- [ ] chaque code de succès correspond à la méthode employée
- [ ] les colonnes d'idempotence et de reprise sont remplies pour toutes les lignes

<details>
<summary>Corrigé - Exercice 5</summary>

Une table possible. Les noms de paramètres de filtre sont une convention d'API :
d'autres choix sont acceptables, à condition d'être tenus partout.

| Méthode | Chemin | Intention | Succès | Échec courant | Idempotente | Rejouable après coupure |
| --- | --- | --- | --- | --- | --- | --- |
| `GET` | `/livres` | lister, filtrer par disponibilité | `200` | `400` | oui | oui |
| `GET` | `/livres/42` | lire un livre | `200` | `404` | oui | oui |
| `POST` | `/livres` | créer un livre | `201` + `Location` | `409`, `422` | non | non, vérifier d'abord |
| `PUT` | `/livres/42` | remplacer un livre | `200` | `404`, `422` | oui | oui |
| `PATCH` | `/livres/42` | modifier la fiche | `200` | `404`, `422` | non garantie | non, vérifier d'abord |
| `DELETE` | `/livres/42` | supprimer un livre | `204` | `404` | oui | oui |
| `GET` | `/auteurs` | lister les auteurs | `200` | `400` | oui | oui |
| `GET` | `/auteurs/7/livres` | les livres d'un auteur | `200` | `404` | oui | oui |
| `GET` | `/emprunts` | lister les emprunts en cours | `200` | `400` | oui | oui |
| `POST` | `/emprunts` | enregistrer un emprunt | `201` + `Location` | `409`, `422` | non | non, vérifier d'abord |
| `POST` | `/emprunts/31/retour` | rendre un livre | `200` | `404`, `409` | non | non, vérifier d'abord |

Le filtrage se fait par la chaîne de requête : `/livres?disponible=true` et
`/livres?auteur=7` plutôt qu'une route par critère. `/auteurs/7/livres` reste
utile, parce qu'il répond à une relation et non à un filtre : un seul niveau
d'imbrication, au-delà duquel on repasse en filtre.

Sur le retour d'un livre, deux options se défendent :

- `DELETE /emprunts/31` si le retour clôt l'emprunt et que la ligne disparaît. La
  méthode dit la suppression, la route est idempotente, et un second appel rend
  `404`.
- `POST /emprunts/31/retour` si l'on garde la trace du retour, avec sa date. On
  crée alors un fait, ce que `POST` exprime correctement, mais la route n'est pas
  idempotente : il faut vérifier l'état avant de rejouer, ou refuser un second
  retour avec `409 Conflict`.

Le corrigé retient la seconde option, parce que l'énoncé demande une date de retour
prévue et que la trace du retour réel a une valeur métier. Un choix inverse se
défend aussi : ce qui compte est de l'écrire, et de ne pas changer d'option d'une
route à l'autre.

Les routes écartées, et pourquoi :

- `/livres/42/supprimer`, `/getLivre` : verbes dans l'adresse, la méthode dit déjà
  l'intention ;
- `/livres/42.json` : le format se négocie par `Accept`, il n'appartient pas à
  l'adresse ;
- `/livres/disponibles` : c'est un filtre, donc une chaîne de requête. Le garder
  comme route créerait une deuxième façon de lister, à maintenir en parallèle ;
- `/emprunts/31` en `PUT` pour rendre le livre : un `PUT` remplacerait l'emprunt
  entier, alors que seul son état change.

</details>

---

[← Chapitre précédent](01-ce-qu-est-une-api.md) · [Sommaire](Readme.md) · [Chapitre suivant →](03-json-et-premiere-api-fastapi.md)
