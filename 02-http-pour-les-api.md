[← Chapitre précédent](01-ce-qu-est-une-api.md) · [Sommaire](Readme.md) · [Chapitre suivant →](03-ecrire-une-api-rest.md)

# 02 - HTTP pour les API

## Objectifs

Le chapitre précédent a posé les rôles : un client demande, un serveur répond. Reste
à ouvrir l'enveloppe. Ce chapitre lit de vraies requêtes et de vraies réponses, montre
où placer chaque information, et donne les règles qui rendent un échange prévisible :
une méthode qui dit l'intention, un code qui dit le résultat, des en-têtes qui décrivent
le message.

À l'issue de ce chapitre, vous serez capable de :

- lire une requête et une réponse HTTP, et nommer chaque partie ;
- placer une information au bon endroit : adresse, en-tête ou corps ;
- choisir une méthode selon l'intention, et dire si l'appel peut être rejoué sans risque ;
- interpréter une famille de codes de statut et choisir le code adapté à une réponse.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Requête et réponse](#02-i-requête-et-réponse)
- [II. URL, en-têtes et corps](#02-ii-url-en-têtes-et-corps)
- [III. Méthodes et idempotence](#02-iii-méthodes-et-idempotence)
- [IV. Familles de codes de statut](#02-iv-familles-de-codes-de-statut)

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
  l'état du serveur : parmi les cinq, seul `GET`.
- Une méthode est **idempotente** quand rejouer la même requête plusieurs fois
  produit le même effet sur le serveur qu'un seul appel : toutes les méthodes sûres,
  plus `PUT` et `DELETE`.

| Méthode | Sûre | Idempotente |
| --- | --- | --- |
| `GET` | oui | oui |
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

---

[← Chapitre précédent](01-ce-qu-est-une-api.md) · [Sommaire](Readme.md) · [Chapitre suivant →](03-ecrire-une-api-rest.md)
