[← Chapitre précédent](06-pydantic-validation-serialisation.md) · [Sommaire](Readme.md) · [Chapitre suivant →](08-erreurs-validation-metier.md)

# 07 - Construire un CRUD et choisir les codes HTTP

## Objectifs

Un contrat qui refuse les mauvais corps ne fait encore rien. Ce chapitre assemble les quatre opérations qui font vivre une ressource, créer, lire, modifier, supprimer, ce qu'on appelle le CRUD (*Create, Read, Update, Delete*), puis fixe la seule chose que le client verra vraiment : le code de statut et le corps de chaque réponse.

À l'issue de ce chapitre, vous serez capable de :

- écrire les routes d'un CRUD et les relier aux méthodes du protocole de transfert hypertexte (HTTP, *HyperText Transfer Protocol*) ;
- distinguer une ressource unique de sa collection, et choisir l'adresse de chacune ;
- choisir entre 200, 201, 204, 400, 404, 409 et 422 selon ce qui a échoué ;
- placer correctement l'identifiant et l'en-tête `Location` ;
- justifier un stockage en mémoire et énoncer ce qu'il ne garantit pas ;
- rejouer une séquence d'appels et en lire le résultat.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

> ℹ️ Versions mesurées. Les sorties citées dans ce chapitre ont été obtenues avec FastAPI 0.166.0, Pydantic 2.14.4 et Python 3.13. Les messages d'erreur viennent des bibliothèques et peuvent changer d'une version à l'autre. Les codes de statut, eux, ne changent pas.

## Sommaire

- [I. Créer, lire, modifier, supprimer](#07-i-créer-lire-modifier-supprimer)
- [II. Ressource unique et collection](#07-ii-ressource-unique-et-collection)
- [III. 200, 201, 204, 400, 404, 409 et 422](#07-iii-200-201-204-400-404-409-et-422)
- [IV. Identifiants et emplacement](#07-iv-identifiants-et-emplacement)
- [V. Stockage en mémoire pour isoler le contrat](#07-v-stockage-en-mémoire-pour-isoler-le-contrat)
- [VI. Premiers tests manuels reproductibles](#07-vi-premiers-tests-manuels-reproductibles)
- [Exercices](#07-exercices)

<a id="07-i-créer-lire-modifier-supprimer"></a>

## I. Créer, lire, modifier, supprimer

Une ressource ne se lit pas seulement : elle apparaît, se corrige et disparaît. HTTP associe une méthode à chacune de ces intentions, et FastAPI se contente de relier une fonction Python à un couple méthode plus adresse, pour exposer une interface de programmation applicative (API).

Le fil conducteur du chapitre est une salle, décrite par un nom et une capacité. Le domaine est volontairement pauvre, parce que rien de ce qui s'apprend ici n'en dépend : les quatre opérations, les codes et les réflexes s'écrivent de la même façon sur un livre, un client ou un ticket. Ce qui compte est la forme de l'échange, pas le métier.

### A. Ce qui reste à décider

Les routes d'une ressource se décrivent dans une table : une méthode, une adresse, un code de succès, un code d'échec. Ce chapitre remplit cette table pour la salle, et deux décisions y restent ouvertes.

La première est le partage entre `PUT` et `PATCH`. Les deux modifient, et ils ne modifient pas de la même façon. `PUT` remplace la ressource entière : ce que le corps ne contient pas est effacé. Un client qui envoie un `PUT` incomplet détruit donc des données sans le savoir, et le serveur le lui signale en refusant la demande. `PATCH` n'applique que les champs présents dans le corps, et laisse les autres intacts. Les deux sont utiles ; le choix se documente, il ne s'improvise pas.

La seconde est la forme de chaque réponse : quel corps, quel code, et quels en-têtes. C'est ce que le client lit, et c'est là que se joue la différence entre une API qu'on consomme sans se poser de questions et une API qu'on interroge à tâtons.

### B. Trois modèles, parce que le client ne dit pas tout

Les modèles d'entrée et de sortie ne coïncident pas, et c'est l'identifiant de la salle qui les sépare : le client ne le fournit jamais, le serveur le rend toujours.

```python
from itertools import count

from fastapi import APIRouter, HTTPException, Response, status
from pydantic import BaseModel, Field

router = APIRouter(prefix="/salles", tags=["salles"])


class SalleCreate(BaseModel):
    """Ce que le client fournit : jamais l'identifiant de la salle."""

    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1, le=500)


class SallePatch(BaseModel):
    """Modification partielle : chaque champ peut manquer."""

    nom: str | None = Field(default=None, min_length=1, max_length=60)
    capacite: int | None = Field(default=None, ge=1, le=500)


class SalleRead(SalleCreate):
    """Ce que l'API rend : les champs fournis, plus l'identifiant de la salle."""

    id: int
```

Les trois noms suivent une convention lisible : `Create` pour ce qu'on reçoit, `Patch` pour une mise à jour partielle, `Read` pour ce qu'on rend. `SalleRead` hérite de `SalleCreate` : la réponse contient tout ce que le corps fournissait, plus l'identifiant. L'héritage va dans ce sens et pas dans l'autre, sans quoi une route de création pourrait recevoir un `id`.

`SalleCreate` sert deux fois, à la création et au remplacement, parce que les deux exigent exactement les mêmes champs. `SallePatch` a une autre forme : ses deux champs sont facultatifs, et c'est leur absence qui porte le sens. Il n'hérite pas de `SalleCreate`, parce qu'un champ obligatoire ajouté demain à la création passerait sinon dans le corps d'une modification partielle.

Les bornes sont répétées dans `SallePatch`, et ce n'est pas de la prudence excessive. Sans elles, le `PATCH` accepterait une capacité de zéro que la création refuse : la validation serait contournable par la porte de derrière. Un nom vide ou une capacité hors bornes sont refusés sans qu'une ligne de vérification soit écrite, sur les trois routes d'écriture, parce que `Field` s'en charge.

Cette factorisation a une limite, et il faut la connaître : le jour où la création demandera un champ que le remplacement ne doit pas toucher (une date de création, une référence de facture), les deux usages se séparent. Deux modèles identiques aujourd'hui ne prouvent pas qu'ils resteront identiques.

### C. Le routeur et le stockage du chapitre

```python
SALLES: dict[int, SalleRead] = {}
COMPTEUR = count(1)
```

Un dictionnaire indexé par identifiant, vide au démarrage, et un compteur qui fournit les suivants. Le dictionnaire conserve l'ordre d'insertion, donc la collection sort dans l'ordre des créations. Ce choix de stockage est examiné à la section V ; retenez pour l'instant qu'il tient lieu de base de données et que rien d'autre n'en dépend dans le code qui suit.

Le `prefix="/salles"` du routeur rassemble les adresses sous une racine commune : les chemins déclarés plus bas s'écrivent donc par rapport à elle, et le montage dans l'application reste un `include_router` sur l'instance `FastAPI`.

### D. Les routes

```python
def trouver_ou_404(salle_id: int) -> SalleRead:
    """Rend la salle demandée, ou lève un 404."""
    salle = SALLES.get(salle_id)
    if salle is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Salle inconnue",
        )
    return salle


@router.get("", response_model=list[SalleRead])
def lire_salles() -> list[SalleRead]:
    """Rend toutes les salles connues, liste vide comprise."""
    return list(SALLES.values())


@router.get("/{salle_id}", response_model=SalleRead)
def lire_salle(salle_id: int) -> SalleRead:
    """Rend une salle, ou 404 si elle n'existe pas."""
    return trouver_ou_404(salle_id)


@router.post("", status_code=status.HTTP_201_CREATED, response_model=SalleRead)
def creer_salle(donnees: SalleCreate, response: Response) -> SalleRead:
    """Crée une salle, rend 201, son identifiant et l'en-tête Location."""
    salle = SalleRead(id=next(COMPTEUR), **donnees.model_dump())
    SALLES[salle.id] = salle
    response.headers["Location"] = f"/salles/{salle.id}"
    return salle


@router.put("/{salle_id}", response_model=SalleRead)
def remplacer_salle(salle_id: int, donnees: SalleCreate) -> SalleRead:
    """Remplace une salle entière, ou 404 si elle n'existe pas."""
    trouver_ou_404(salle_id)
    salle = SalleRead(id=salle_id, **donnees.model_dump())
    SALLES[salle_id] = salle
    return salle


@router.patch("/{salle_id}", response_model=SalleRead)
def modifier_salle(salle_id: int, donnees: SallePatch) -> SalleRead:
    """Applique les seuls champs fournis, ou 404 si elle n'existe pas."""
    actuelle = trouver_ou_404(salle_id)
    changements = donnees.model_dump(exclude_unset=True, exclude_none=True)
    modifiee = actuelle.model_copy(update=changements)
    SALLES[salle_id] = modifiee
    return modifiee


@router.delete("/{salle_id}", status_code=status.HTTP_204_NO_CONTENT)
def supprimer_salle(salle_id: int) -> Response:
    """Supprime une salle, ou 404 si elle n'existe pas."""
    trouver_ou_404(salle_id)
    del SALLES[salle_id]
    return Response(status_code=status.HTTP_204_NO_CONTENT)
```

Quatre remarques sur ce bloc.

`trouver_ou_404` sert quatre fois, à la lecture d'une salle, au remplacement, à la modification et à la suppression. Le refus est écrit une fois, avec son code et son message ; une route qui l'oublierait rendrait `500` sur un identifiant absent, puisque l'accès au dictionnaire échouerait sans lui.

`exclude_unset=True` écarte les champs absents du corps, `exclude_none=True` écarte ceux envoyés explicitement à `null`. Le second n'est pas une coquetterie. `SallePatch` accepte un `null`, puisque ses champs sont facultatifs et donc nullables ; sans `exclude_none`, la valeur remplace la capacité par rien. Mesuré en retirant le drapeau : un `PATCH /salles/1` avec `{"capacite": null}` rend `200` et le corps `{"nom":"A101","capacite":null,"id":1}`, une ressource qui ne respecte plus son propre contrat de sortie. Avec le drapeau, la même requête rend `200` et la salle inchangée : un `null` explicite veut dire "je ne touche pas à ce champ".

`model_copy` ne revalide pas. Les valeurs ont déjà été validées par `SallePatch`, et les recopier telles quelles est exactement ce qu'on veut ici.

La dernière route ne rend aucun corps. On l'écrit avec une `Response` vide plutôt qu'en annotant la fonction `-> None`, et la différence se mesure : la version `-> None` laisse un en-tête `content-type: application/json` qui annonce un corps absent, là où la `Response` explicite n'envoie que `date` et `server`, sans `content-length`. Annoncer un type de retour qui produit un corps, comme un modèle, empêche carrément le démarrage : FastAPI refuse la déclaration avec `AssertionError: Status code 204 must not have a response body`.

<a id="07-ii-ressource-unique-et-collection"></a>

## II. Ressource unique et collection

Une ressource est une chose nommable, et sa collection est l'ensemble de ces choses. HTTP distingue les deux par l'adresse et non par la méthode, ce qui permet à un client de deviner où agir sans lire la documentation.

### A. Deux adresses, un préfixe

`/salles` désigne la collection, `/salles/3` en désigne un membre. Le routeur écrit les deux avec un chemin vide et un chemin paramétré, et le préfixe fournit la racine commune.

| Adresse | Désigne | Méthodes de ce chapitre |
| --- | --- | --- |
| `/salles` | la collection | `GET`, `POST` |
| `/salles/{salle_id}` | une salle, par son identifiant | `GET`, `PUT`, `PATCH`, `DELETE` |

Ce découpage n'est pas une affaire de style. Il décide de ce qu'un client peut faire sans rien savoir du serveur : lire une collection pour trouver un identifiant, puis lire cet identifiant pour connaître le détail, puis agir dessus. Une API qui exposerait `/salles/3` sans exposer `/salles` obligerait son client à deviner les identifiants un par un.

Le chemin vide mérite un mot. Sous un préfixe `/salles`, `""` désigne `/salles`, alors que `"/"` désignerait `/salles/`, qui est une autre adresse. C'est la source de bien des surprises, et la section suivante en donne la mesure.

### B. Ce qu'une collection vide vaut

Une collection vide n'est pas une erreur. `GET /salles` sur un stockage vide rend `200`, un corps de deux octets, `[]`, et un en-tête `content-type: application/json`. Rien n'a échoué : l'ensemble demandé existe, et il est vide.

La tentation est de rendre `404` dans ce cas, au motif qu'il n'y a rien à voir. C'est confondre une collection et un membre de cette collection. Un `404` dit "cette adresse ne désigne rien" ; or `/salles` désigne toujours la collection des salles, même quand elle est vide. Le client qui reçoit `[]` sait qu'il doit créer ; celui qui reçoit `404` se demande s'il s'est trompé d'adresse.

Une liste vide est donc une réponse, et une réponse utile : elle porte une information, à savoir qu'il n'y a rien.

### C. La barre oblique finale

Les adresses de ce chapitre n'ont pas de barre oblique finale, et ce n'est pas une préférence graphique. `GET /salles/` ne correspond à aucune route déclarée : Starlette, qui sert les routes sous FastAPI, répond alors par une redirection.

Mesuré sur l'application du chapitre : `GET /salles/` rend `307 Temporary Redirect`, sans corps, avec l'en-tête `location: http://127.0.0.1:8000/salles`. La même redirection sort sur `POST /salles/`, et sur `GET /salles/1/`.

Un `307` est la variante de redirection qui préserve la méthode et le corps : un client qui la suit rejoue bien son `POST` sur la nouvelle adresse. C'est ce qui distingue ce code de la redirection historique, qui transformait un `POST` en `GET` et perdait le corps au passage.

Deux conclusions pratiques. Côté client, écrivez l'adresse exactement comme la route la déclare, sans barre oblique finale, pour éviter un aller-retour inutile. Côté serveur, sachez que cette redirection existe : elle explique pourquoi certains clients voient deux requêtes là où vous n'en avez écrit qu'une.

<a id="07-iii-200-201-204-400-404-409-et-422"></a>

## III. 200, 201, 204, 400, 404, 409 et 422

Un client ne lit pas votre code : il lit un code de statut, des en-têtes et un corps. Le code de statut est le seul élément que tout client interprète, y compris celui qui n'a pas été écrit pour votre API.

### A. Trois codes de succès, trois situations

`200 OK` accompagne une lecture, un remplacement ou une modification réussis. Le corps porte la ressource, ou la collection.

`201 Created` accompagne une création. Il ne dit pas seulement "ça s'est bien passé" : il dit "une ressource existe désormais à une adresse que je vous indique". C'est ce qui permet au client d'enchaîner sans deviner, et c'est pourquoi `201` s'accompagne d'un en-tête `Location`.

`204 No Content` accompagne une suppression. Le travail est fait et il n'y a rien à dire. Une réponse `204` ne doit porter aucun corps : le protocole l'interdit, et FastAPI le sait, ce qui lui permet de documenter une réponse sans corps. En pratique, on rend une `Response` vide et on déclare le code sur le décorateur :

```python
@router.delete("/{salle_id}", status_code=status.HTTP_204_NO_CONTENT)
def supprimer_salle(salle_id: int) -> Response:
    ...
    return Response(status_code=status.HTTP_204_NO_CONTENT)
```

Une suppression répondant `200` avec la salle supprimée n'est pas fausse, mais elle oblige le client à analyser un corps dont il n'a rien à faire, et elle rend ambiguë la question "que renvoie une suppression ?".

### B. Quatre codes de refus, quatre responsabilités

`404 Not Found` : l'adresse ne désigne rien. L'identifiant est valide, il correspond simplement à une salle qui n'existe pas, ou plus. C'est le code des quatre routes qui visent une salle précise, et il porte le message que la fonction de recherche a levé : `{"detail": "Salle inconnue"}`.

Un piège classique : `GET /salles/abc` ne rend pas `404`, mais `422`. La route a bien été reconnue, la valeur du paramètre n'est pas un entier : le refus porte sur la forme de la demande, pas sur l'existence de la ressource. Mesuré, le corps rendu est celui-ci :

```json
{"detail":[{"type":"int_parsing","loc":["path","salle_id"],"msg":"Input should be a valid integer, unable to parse string as an integer","input":"abc"}]}
```

Ce qui est nouveau ici, c'est que `loc` commence par `path` et non par `body`. Le client n'a donc pas à deviner l'origine du refus : la première clé de `loc` la lui donne. Un corps refusé porte `["body", "nom"]`, un paramètre de chemin refusé porte `["path", "salle_id"]`.

`422 Unprocessable Content` couvre trois familles de refus, et il vaut la peine de les distinguer, parce que le client les corrige différemment. Une valeur hors bornes, comme une capacité de zéro, rend `greater_than_equal` sur `["body", "capacite"]`. Une valeur de la mauvaise longueur, comme un nom de soixante et un caractères, rend `string_too_long` sur `["body", "nom"]`. Un champ obligatoire absent rend `missing` sur le champ en question. Les trois sortent du même mécanisme, avant que votre fonction soit appelée.

`409 Conflict` : la demande est bien formée, c'est l'état actuel qui la refuse. Aucune des six routes de ce chapitre ne dépend de l'état d'une autre ressource : il n'en sort donc aucun `409`. Le code reste dans le tableau, parce qu'un client doit savoir le lire et parce qu'une règle métier en produit un dès qu'elle existe, par exemple quand deux demandes ne peuvent pas coexister. Rejouer la même requête ne changera rien : c'est la demande qu'il faut changer, pas le moment.

`400 Bad Request` : la requête est recevable, mais inexploitable comme un tout. FastAPI ne produit jamais ce code de lui-même, et cela se vérifie : un corps JSON mal formé rend `422` avec `json_invalid`, un corps absent rend `422` avec `missing`. Sur une API FastAPI, un `400` est donc toujours un choix, jamais un défaut : soit une donnée ne correspond pas au schéma et c'est `422`, soit votre code lève explicitement une `HTTPException` en `400`. Ce chapitre n'en a pas besoin.

Un dernier code, qu'on n'écrit pas mais qu'on subit : `500 Internal Server Error`. Il signale une exception que personne n'a prévue, et il est le signe qu'un refus a été oublié quelque part.

### C. Qui produit quoi

| Code | Produit par | Déclencheur dans ce chapitre | Ce que le client doit faire |
| --- | --- | --- | --- |
| 200 | FastAPI, par défaut | lecture, remplacement, modification | lire le corps |
| 201 | vous, `status_code=201` | création réussie | lire le corps, retenir `Location` |
| 204 | vous, `status_code=204` | suppression réussie | ne rien lire |
| 400 | vous, à la main | aucun déclencheur ici | corriger la demande |
| 404 | vous, `HTTPException` | identifiant absent | changer d'adresse, ou créer |
| 409 | vous, `HTTPException` | aucun déclencheur ici | changer les données |
| 422 | FastAPI, automatiquement | corps ou paramètre non conforme | corriger le schéma envoyé |
| 500 | FastAPI, automatiquement | exception non prévue | remonter le défaut |

Ce tableau est la contribution du chapitre : il ne dit pas ce que chaque code signifie, mais qui l'écrit. La distinction n'est pas décorative. Un `404` que vous oubliez de lever ne sortira jamais, et un `422` que vous lèveriez vous-même ne se déclencherait pas sur une donnée invalide, puisque la validation de FastAPI passe avant votre fonction.

Une conséquence pratique, souvent découverte trop tard : la documentation automatique n'annonce que ce que vous déclarez. Mesuré sur cette application, la page `/docs` annonce `200`, `201`, `204` et `422`, et jamais `404`, alors que quatre routes en rendent un. Une route qui lève un `404` sans rien déclarer reste documentée comme une route qui rend toujours `200`. FastAPI permet d'annoncer ces réponses dans le décorateur, et c'est ce qui rend `/docs` utilisable par quelqu'un qui ne lira pas votre code.

<a id="07-iv-identifiants-et-emplacement"></a>

## IV. Identifiants et emplacement

Une ressource créée a deux informations à retenir : l'identifiant qu'elle a reçu et l'adresse où la trouver. Les deux se décident côté serveur, et circulent dans deux endroits différents.

### A. L'identifiant se décide côté serveur

C'est la route de création qui appelle `next(COMPTEUR)`, jamais le client. Un identifiant fourni par le client serait une donnée à vérifier à chaque appel : rien n'empêcherait deux clients de proposer le même, ni un client de proposer celui d'une autre ressource.

Deux comportements de ce compteur méritent d'être connus, et ils sont mesurés. Une création refusée ne consomme pas d'identifiant : un `POST` avec une capacité de zéro rend `422` avant que la fonction soit appelée, et la création suivante reçoit bien l'identifiant attendu. Un identifiant supprimé n'est pas réutilisé : après la suppression de la salle 1, la création suivante reçoit 3, pas 1.

Ce compteur suffit pour un chapitre et ne suffit pas pour une API. Ses identifiants sont prévisibles, donc énumérables, et ils révèlent le nombre de créations passées ; ils ne sont uniques que dans un processus ; enfin ils ne résistent pas à un redémarrage, puisque le compteur repart de un alors que le stockage, lui, est vide. Un identifiant opaque, du type identifiant unique universel (UUID, *Universally Unique Identifier*), évite les trois défauts, au prix d'une valeur plus longue et moins lisible.

### B. L'en-tête Location

`201` s'accompagne d'un en-tête `Location` qui porte l'adresse de la ressource créée. C'est le serveur qui la construit, à partir du préfixe et de l'identifiant qu'il vient d'attribuer : mesuré, la création d'une salle rend `location: /salles/1`.

L'adresse peut être relative, comme ici, ou absolue ; un client la résout contre l'adresse de la requête. La forme relative a un avantage : elle reste juste derrière un mandataire inverse ou un changement de nom d'hôte, parce qu'elle ne fige pas un nom de machine dans une réponse.

Sans cet en-tête, le client doit reconstruire l'adresse lui-même en recollant le préfixe et l'identifiant. C'est faisable, c'est fragile, et cela revient à demander au client de connaître une convention interne du serveur.

### C. L'identifiant dans le chemin, jamais dans le corps

Un corps de création n'a pas à porter d'identifiant, et le modèle le dit : `SalleCreate` n'a pas de champ `id`. Pydantic ignore par défaut les champs inconnus, donc un `id` envoyé dans le corps n'est pas refusé, il est écarté sans bruit.

Mesuré : un `POST /salles` avec `{"id": 42, "nom": "B204", "capacite": 20}` rend `201`, le corps `{"nom":"B204","capacite":20,"id":2}` et un `Location` sur l'identifiant 2, soit celui que le compteur a décidé. La valeur envoyée n'a servi à rien, et rien ne l'a signalé.

Le même silence s'applique à tout champ inconnu : un `POST` avec un champ `couleur` superflu rend `201` et ignore la couleur. Ce n'est pas toujours souhaitable, et il existe un moyen de refuser les champs en trop plutôt que de les écarter. Le choix se fait dans le modèle, et il doit être explicite : une API qui ignore silencieusement la moitié d'un corps fait perdre une heure à celui qui l'appelle.

Une fois la ressource créée, son identifiant ne circule plus que dans le chemin : `/salles/2`. C'est ce qui rend une adresse copiable, partageable, et vérifiable dans un journal d'accès.

<a id="07-v-stockage-en-mémoire-pour-isoler-le-contrat"></a>

## V. Stockage en mémoire pour isoler le contrat

Un dictionnaire de module suffit à faire tourner les six routes. Ce choix a un but précis, et il a un prix.

### A. Un dictionnaire suffit pour ce chapitre

Une base de données, un modèle de table, une session et des migrations répondent à une autre question que celle du contrat. Les introduire maintenant obligerait à traiter deux sujets à la fois : la forme de l'échange, et la manière de conserver des données. Quand une erreur apparaîtrait, il faudrait choisir entre deux causes possibles, et c'est ainsi qu'on perd une demi-journée sur un `422` qui venait d'une session mal fermée.

Un dictionnaire suffit à prouver tout ce que ce chapitre avance : qu'une collection peut être vide, qu'un identifiant absent rend `404`, qu'une création rend `201` avec une adresse, qu'une modification partielle laisse le reste intact. Ces quatre faits ne dépendent pas du stockage, et c'est précisément ce qu'il faut démontrer avant d'en ajouter un.

### B. Ce que cela coûte

Quatre limites, toutes lisibles dans le code qu'on vient d'écrire.

**L'état meurt avec le processus.** Un redémarrage vide le dictionnaire. Toute salle créée avant est perdue, sans erreur et sans trace.

**Chaque processus a son dictionnaire.** Lancée avec deux workers, l'application en a deux : une création traitée par l'un est invisible pour l'autre, et une lecture qui tombe sur le second peut rendre une collection vide alors qu'une salle vient d'être créée. Ce défaut est intermittent, donc coûteux à diagnostiquer.

**Rien n'est atomique.** La modification lit la salle, en construit une nouvelle, puis la réécrit. Deux requêtes simultanées sur la même salle peuvent partir de la même lecture : la seconde réécrit alors un objet construit avant les changements de la première, et l'un des deux est perdu. Une base de données sait isoler deux transactions concurrentes ; un dictionnaire Python ne le sait pas.

**Aucun ordre n'est promis.** Le dictionnaire conserve l'ordre d'insertion, et la collection sort donc dans l'ordre des créations. C'est un comportement de l'implémentation, pas une clause du contrat : un client qui s'appuie dessus casse le jour où le stockage change. Si l'ordre compte, il se demande explicitement.

### C. Ce qui ne changera pas quand la base arrivera

Les adresses, les méthodes, les codes de succès et de refus, les trois modèles, l'en-tête `Location` et la forme des corps : rien de tout cela ne bouge quand le dictionnaire devient une table.

Ce qui changera tient à l'intérieur des fonctions. Une lecture deviendra une requête au lieu d'un accès au dictionnaire ; une écriture deviendra une transaction validée au lieu d'une affectation ; une contrainte aujourd'hui vérifiée par du code pourra être déclarée dans la table, qui la fera respecter pour tout le monde. Les signatures, elles, resteront : c'est le signe qu'elles décrivent le contrat et non le stockage.

C'est tout l'intérêt du détour. Le contrat est la partie stable, le stockage la partie remplaçable ; écrire le contrat d'abord, sur un stockage jetable, oblige à le traiter comme ce qu'il est.

<a id="07-vi-premiers-tests-manuels-reproductibles"></a>

## VI. Premiers tests manuels reproductibles

Avant d'écrire une ligne de plus, il faut pouvoir rejouer la séquence et lire ce qu'elle rend. C'est ce qu'on appelle un test manuel, et sa valeur tient entière dans sa reproductibilité : mêmes appels, même état de départ, mêmes réponses.

### A. Une séquence à rejouer

Lancez l'application avec `uvicorn main:app --reload`, puis, dans un second terminal, ces appels dans cet ordre. L'option `-i` de `curl` affiche le code et les en-têtes en plus du corps.

```bash
# 1. la collection, vide au démarrage
curl -s -i http://127.0.0.1:8000/salles

# 2. création : code, en-têtes et corps
curl -s -i -X POST http://127.0.0.1:8000/salles \
  -H "Content-Type: application/json" \
  -d '{"nom": "A101", "capacite": 12}'

# 3. la même ressource, par son adresse
curl -s -i http://127.0.0.1:8000/salles/1

# 4. un identifiant qui n'existe pas
curl -s -i http://127.0.0.1:8000/salles/99

# 5. un identifiant qui n'est pas un entier
curl -s -i http://127.0.0.1:8000/salles/abc

# 6. une capacité hors bornes
curl -s -i -X POST http://127.0.0.1:8000/salles \
  -H "Content-Type: application/json" \
  -d '{"nom": "B204", "capacite": 0}'

# 7. un remplacement incomplet
curl -s -i -X PUT http://127.0.0.1:8000/salles/1 \
  -H "Content-Type: application/json" \
  -d '{"nom": "A102"}'

# 8. une modification partielle
curl -s -i -X PATCH http://127.0.0.1:8000/salles/1 \
  -H "Content-Type: application/json" \
  -d '{"capacite": 18}'

# 9. une suppression, puis la même, rejouée
curl -s -i -X DELETE http://127.0.0.1:8000/salles/1
curl -s -i -X DELETE http://127.0.0.1:8000/salles/1

# 10. l'adresse avec une barre oblique finale, redirection comprise
curl -s -i http://127.0.0.1:8000/salles/
```

Ces onze appels rendent, dans l'ordre : `200` et `[]` ; `201` avec `location: /salles/1` ; `200` et la salle ; `404` et `{"detail":"Salle inconnue"}` ; `422` sur `["path","salle_id"]` ; `422` sur `["body","capacite"]` ; `422` sur un champ `capacite` manquant ; `200` et la salle avec sa nouvelle capacité ; `204` sans corps ; `404` de nouveau ; `307` vers `/salles`.

La réponse de la création, en-têtes de transport retirés, se lit ainsi :

```text
HTTP/1.1 201 Created
content-length: 35
content-type: application/json
location: /salles/1

{"nom":"A101","capacite":12,"id":1}
```

Quand vous ne voulez que le code, `curl -s -o /dev/null -w "%{http_code}\n" <adresse>` suffit, et c'est ce qu'on utilise pour une vérification rapide.

### B. Lire une réponse, dans l'ordre

Trois choses, et toujours dans cet ordre : le code, les en-têtes, le corps.

Le code d'abord, parce qu'il décide de ce que le corps signifie et s'il y a un corps. Un `204` sans corps n'est pas une réponse vide au sens d'un échec : c'est un succès qui n'a rien à dire. Lire le corps avant le code conduit à interpréter `{"detail": "Salle inconnue"}` comme une donnée.

Les en-têtes ensuite, et surtout deux d'entre eux. `location` sur un `201`, qui évite de reconstruire l'adresse. `content-type` partout ailleurs, qui dit comment lire le corps : du JSON ici, et rien du tout sur un `204`.

Le corps enfin, et jamais comme une chaîne de caractères. Un `422` se lit en parcourant `detail`, et en regardant le premier élément de `loc` : `path` désigne l'adresse, `body` désigne le corps envoyé. Un `200` se lit en vérifiant sa forme avant son contenu : une liste là où l'on attend un objet est un signe de route mal écrite, pas de données surprenantes.

### C. Ce qu'un test manuel ne prouve pas

Il prouve que l'application démarre, que le chemin nominal répond, et que les refus prévus sortent. C'est déjà beaucoup, et c'est le minimum avant d'aller plus loin.

Il ne prouve rien d'autre, et il faut le savoir. Il ne laisse aucune trace : personne ne rejoue la séquence, et rien n'échoue le jour où une réponse change. Il dépend d'un état de départ et d'un ordre : rejoué sur un stockage déjà rempli, il rend d'autres codes, et le même `POST` peut réussir ou échouer selon ce qui s'est passé avant. Il ne couvre que les chemins qu'on a eus l'idée d'écrire, et il n'isole rien : une régression sur un cas voisin passe inaperçue, puisqu'aucun appel ne la vise.

Une séquence de ce genre ne devient une garantie qu'une fois rejouée par une machine, à chaque changement, avec un état de départ imposé et un verdict qui ne dépend pas de la fatigue de celui qui lit. C'est exactement ce qu'un test automatique ajoute, et rien de plus.

<a id="07-exercices"></a>

## Exercices

### Exercice 12 - Les routes de lecture
On dispose des modèles du chapitre : `SalleCreate` (`nom`, `capacite`), `SalleRead` (`id`, `nom`, `capacite`), et du stockage `SALLES` de type `dict[int, SalleRead]`.

Écrivez les deux routes de lecture :

1. `GET /salles`, qui rend toutes les salles connues ;
2. `GET /salles/{salle_id}`, qui rend une salle ou refuse.

Pour chacune, indiquez le code de statut des deux issues possibles (trouvé, absent), et répondez à cette question : que rend la première route quand le stockage est vide ?

Auto-évaluation, à cocher avant de lire le corrigé.

- [ ] mes deux routes déclarent un `response_model`
- [ ] le chemin vide `""` désigne bien la collection
- [ ] un identifiant absent rend 404, et non 500
- [ ] je sais ce que rend la collection quand elle est vide

<details>
<summary>Corrigé - Exercice 12</summary>

```python
def trouver_ou_404(salle_id: int) -> SalleRead:
    """Rend la salle demandée, ou lève un 404."""
    salle = SALLES.get(salle_id)
    if salle is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Salle inconnue",
        )
    return salle


@router.get("", response_model=list[SalleRead])
def lire_salles() -> list[SalleRead]:
    """Rend toutes les salles connues, liste vide comprise."""
    return list(SALLES.values())


@router.get("/{salle_id}", response_model=SalleRead)
def lire_salle(salle_id: int) -> SalleRead:
    """Rend une salle, ou 404 si elle n'existe pas."""
    return trouver_ou_404(salle_id)
```

Les codes : `200` quand la salle existe, `404` quand elle n'existe pas. La première route rend `200` et `[]` sur un stockage vide.

Trois gestes méritent d'être explicités.

`list(SALLES.values())` : `.values()` rend une vue, pas une liste. La sérialisation fonctionnerait souvent sur une vue, mais le type annoncé est `list[SalleRead]`, et rendre ce qu'on annonce évite de découvrir l'écart en production.

`""` comme chemin : sous un préfixe `/salles`, cela désigne `/salles`. Écrire `"/"` désignerait `/salles/`, une autre adresse, et un client qui appellerait celle-là recevrait une redirection au lieu de sa liste.

`raise` plutôt que `return` : une `HTTPException` interrompt le traitement de la requête. Le `return salle` écrit plus bas ne s'exécute donc jamais quand l'identifiant est absent, et c'est ce qui rend la factorisation sûre.

</details>

### Exercice 13 - Les routes d'écriture
Toujours sur le même fichier, écrivez les quatre routes d'écriture :

1. `POST /salles`, qui crée une salle et indique l'adresse de la ressource créée ;
2. `PUT /salles/{salle_id}`, qui remplace une salle entière ;
3. `PATCH /salles/{salle_id}`, qui ne modifie que les champs reçus ;
4. `DELETE /salles/{salle_id}`, qui supprime.

Les bornes de la ressource sont celles du modèle : un nom de un à soixante caractères, une capacité de un à cinq cents.

Donnez pour chacune le code de statut de chaque issue, et précisez laquelle rend un corps vide.

Auto-évaluation, à cocher avant de lire le corrigé.

- [ ] la création déclare 201 et pose l'en-tête `Location`
- [ ] une capacité hors bornes rend 422, et rien n'est écrit
- [ ] le `PATCH` n'écrase pas les champs absents du corps
- [ ] un `null` explicite dans un `PATCH` ne détruit pas la valeur
- [ ] la suppression rend 204 sans aucun corps

<details>
<summary>Corrigé - Exercice 13</summary>

```python
@router.post("", status_code=status.HTTP_201_CREATED, response_model=SalleRead)
def creer_salle(donnees: SalleCreate, response: Response) -> SalleRead:
    """Crée une salle, rend 201, son identifiant et l'en-tête Location."""
    salle = SalleRead(id=next(COMPTEUR), **donnees.model_dump())
    SALLES[salle.id] = salle
    response.headers["Location"] = f"/salles/{salle.id}"
    return salle


@router.put("/{salle_id}", response_model=SalleRead)
def remplacer_salle(salle_id: int, donnees: SalleCreate) -> SalleRead:
    """Remplace une salle entière, ou 404 si elle n'existe pas."""
    trouver_ou_404(salle_id)
    salle = SalleRead(id=salle_id, **donnees.model_dump())
    SALLES[salle_id] = salle
    return salle


@router.patch("/{salle_id}", response_model=SalleRead)
def modifier_salle(salle_id: int, donnees: SallePatch) -> SalleRead:
    """Applique les seuls champs fournis, ou 404 si elle n'existe pas."""
    actuelle = trouver_ou_404(salle_id)
    changements = donnees.model_dump(exclude_unset=True, exclude_none=True)
    modifiee = actuelle.model_copy(update=changements)
    SALLES[salle_id] = modifiee
    return modifiee


@router.delete("/{salle_id}", status_code=status.HTTP_204_NO_CONTENT)
def supprimer_salle(salle_id: int) -> Response:
    """Supprime une salle, ou 404 si elle n'existe pas."""
    trouver_ou_404(salle_id)
    del SALLES[salle_id]
    return Response(status_code=status.HTTP_204_NO_CONTENT)
```

Les codes, route par route. La création rend `201`, ou `422` si le corps ne passe pas la validation. Le remplacement rend `200`, `404` si la salle n'existe pas, `422` si le corps est incomplet : un champ obligatoire manquant n'est pas une tolérance, c'est un refus. La modification rend `200`, `404` ou `422`. La suppression rend `204`, `404` si la salle a déjà disparu. Seule la suppression rend un corps vide, et c'est le `204` qui le dit.

Quatre points de vigilance.

La borne se vérifie au modèle, pas dans la route : un `POST` avec une capacité de zéro rend `422` avant d'entrer dans la fonction, et rien n'est écrit. Le corollaire compte autant : quand la validation échoue, aucune ligne de votre code ne s'exécute, donc rien n'est laissé à moitié fait.

Le compteur n'avance qu'une fois la validation passée : un `POST` refusé en `422` n'attribue aucun identifiant, et la création suivante reçoit celui qu'on attendait. C'est une propriété du cadre, pas de votre code, et elle vaut la peine d'être constatée.

`exclude_unset=True` écarte les champs absents du corps ; `exclude_none=True` écarte les `null` explicites. Sans le second, un `PATCH` envoyant `{"capacite": null}` écrit un `null` dans la ressource, et la réponse rend alors une salle qui ne respecte plus son propre modèle de sortie.

Le `404` se lève avant toute écriture : dans le remplacement, la modification et la suppression, l'appel à la fonction de recherche précède l'opération sur le dictionnaire. Un identifiant absent ne peut donc rien détruire au passage.

</details>

### Exercice 14 - Le tableau des réponses
Le serveur vient de démarrer. `SALLES` contient deux salles, et le compteur attend l'identifiant 3.

- salle 1 : `A101`, capacité 12
- salle 2 : `B204`, capacité 20

Onze requêtes sont exécutées dans cet ordre. Complétez un tableau à quatre colonnes : numéro, code de statut, corps rendu (ou "aucun corps"), état du stockage après l'appel.

| # | Requête | Corps envoyé |
| --- | --- | --- |
| 1 | `GET /salles` | aucun |
| 2 | `GET /salles/2` | aucun |
| 3 | `GET /salles/7` | aucun |
| 4 | `GET /salles/abc` | aucun |
| 5 | `POST /salles` | `{"nom": "C305", "capacite": 8}` |
| 6 | `POST /salles` | `{"nom": "D406", "capacite": 0}` |
| 7 | `POST /salles` | `{"nom": "E507"}` |
| 8 | `PATCH /salles/1` | `{"capacite": 14}` |
| 9 | `PUT /salles/2` | `{"nom": "B205", "capacite": 24}` |
| 10 | `DELETE /salles/3` | aucun |
| 11 | `DELETE /salles/3` | aucun |

Indiquez enfin, pour les requêtes 5, 7 et 10, ce que le client peut faire ensuite.

Auto-évaluation, à cocher avant de lire le corrigé.

- [ ] je distingue 404 et 422 sur un identifiant mal formé
- [ ] je distingue un 422 de valeur hors bornes d'un 422 de champ manquant
- [ ] j'indique l'état du stockage après chaque appel
- [ ] je dis ce que le client fait après un 422 et après un 204

<details>
<summary>Corrigé - Exercice 14</summary>

| # | Requête | Code | Corps rendu | État après |
| --- | --- | --- | --- | --- |
| 1 | `GET /salles` | 200 | les salles 1 et 2 | inchangé |
| 2 | `GET /salles/2` | 200 | la salle 2 | inchangé |
| 3 | `GET /salles/7` | 404 | `{"detail": "Salle inconnue"}` | inchangé |
| 4 | `GET /salles/abc` | 422 | `detail` en liste, sur `["path", "salle_id"]` | inchangé |
| 5 | `POST /salles` | 201 | la salle 3, en-tête `Location: /salles/3` | 3 salles |
| 6 | `POST /salles` | 422 | `detail` en liste, `greater_than_equal` sur `["body", "capacite"]` | inchangé |
| 7 | `POST /salles` | 422 | `detail` en liste, `missing` sur `["body", "capacite"]` | inchangé |
| 8 | `PATCH /salles/1` | 200 | la salle 1, capacité 14 | salle 1 modifiée |
| 9 | `PUT /salles/2` | 200 | la salle 2, nommée `B205`, capacité 24 | salle 2 remplacée |
| 10 | `DELETE /salles/3` | 204 | aucun corps | 2 salles |
| 11 | `DELETE /salles/3` | 404 | `{"detail": "Salle inconnue"}` | inchangé |

Ce que chaque ligne enseigne.

La requête 4 n'est pas un `404`. La route existe, le paramètre est mal formé : c'est `422`. Un client qui traite `404` comme "la salle n'existe pas" et `422` comme "ma requête est mal écrite" n'a aucune raison de confondre les deux, et la première clé de `loc` le lui dit sans ambiguïté.

Les requêtes 6 et 7 sont deux refus différents. La sixième envoie une valeur hors bornes, la septième oublie un champ obligatoire. Le même code `422` les couvre, mais `detail` ne porte pas le même `type` : `greater_than_equal` d'un côté, `missing` de l'autre. Un client qui affiche le champ fautif a besoin du second, pas seulement du code.

Le compteur n'a pas avancé sur les requêtes 6 et 7 : la validation passe avant l'attribution de l'identifiant, si bien que la création suivante recevrait bien 4. C'est le genre de détail qui explique un décalage d'identifiants inexplicable en production.

La requête 8 ne touche que la capacité. Le nom reste `A101` et l'identifiant reste 1, parce que `exclude_unset=True` a écarté le champ non envoyé. Sur un `PUT`, le même corps aurait rendu `422`, le nom manquant étant exigé.

La requête 9 est un remplacement complet : le nom change, la capacité change, l'identifiant ne change pas. C'est le comportement à connaître d'un `PUT` : il réécrit la ressource sans lui donner une nouvelle identité.

La requête 10 rend `204` : le code dit "fait", et le corps est absent, pas vide. La requête 11 rend `404` : la ressource n'est plus là. `DELETE` est idempotent au sens où l'état visé est atteint dès le premier appel ; le second le confirme en signalant que la ressource a déjà disparu. Les deux comportements se défendent, à condition de choisir et de documenter.

Ce que le client fait ensuite. Après la requête 5, il retient l'adresse donnée par `Location` et cesse de deviner : c'est `/salles/3`. Après la requête 7, il complète son corps avec la capacité manquante et rejoue la même adresse, puisque rien n'a été écrit. Après la requête 10, il n'a plus rien à faire ; un `404` sur la 11 lui apprend que quelqu'un d'autre a déjà supprimé, ou que son propre code a rejoué une suppression.

</details>

---

[← Chapitre précédent](06-pydantic-validation-serialisation.md) · [Sommaire](Readme.md) · [Chapitre suivant →](08-erreurs-validation-metier.md)
