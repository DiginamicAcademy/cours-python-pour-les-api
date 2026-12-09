[← Chapitre précédent](05-pydantic-validation-serialisation.md) · [Sommaire](Readme.md) · [Chapitre suivant →](07-erreurs-validation-metier.md)

# 06 - Construire un CRUD et choisir les codes HTTP

## Objectifs

Un contrat qui valide ses entrées ne fait encore rien : il faut créer, relire,
corriger et supprimer. Ce chapitre assemble ces quatre opérations, forme le CRUD
(*Create, Read, Update, Delete*), sur une ressource unique de créneaux de
réservation, puis fixe la seule chose que le client verra vraiment : le code de
statut et le corps de chaque réponse.

À l'issue de ce chapitre, vous serez capable de :

- écrire les routes d'un CRUD et les relier aux méthodes du protocole de
  transfert hypertexte (HTTP, *HyperText Transfer Protocol*) ;
- distinguer une ressource unique de sa collection, et choisir l'adresse de
  chacune ;
- choisir entre 200, 201, 204, 400, 404, 409 et 422 selon ce qui a échoué ;
- placer correctement l'identifiant et l'en-tête `Location` ;
- justifier un stockage en mémoire et énoncer ce qu'il ne garantit pas ;
- rejouer une séquence d'appels et en lire le résultat.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Créer, lire, modifier, supprimer](#06-i-créer-lire-modifier-supprimer)
- [II. Ressource unique et collection](#06-ii-ressource-unique-et-collection)
- [III. 200, 201, 204, 400, 404, 409 et 422](#06-iii-200-201-204-400-404-409-et-422)
- [IV. Identifiants et emplacement](#06-iv-identifiants-et-emplacement)
- [V. Stockage en mémoire pour isoler le contrat](#06-v-stockage-en-mémoire-pour-isoler-le-contrat)
- [VI. Premiers tests manuels reproductibles](#06-vi-premiers-tests-manuels-reproductibles)
- [Exercices](#06-exercices)

<a id="06-i-créer-lire-modifier-supprimer"></a>

## I. Créer, lire, modifier, supprimer

Une ressource ne se lit pas seulement : elle apparaît, se corrige et disparaît.
HTTP associe une méthode à chacune de ces intentions, et FastAPI se contente de
relier une fonction Python à un couple méthode plus adresse, pour exposer une
interface de programmation applicative (API).

Le fil conducteur du chapitre est un créneau de réservation de salle : une salle,
une heure de début, une heure de fin, et un identifiant attribué par le serveur.
La salle y figure comme une référence : un identifiant qui désigne une entrée
d'un petit magasin de salles. Le chapitre 08 en fera une entité à part, et le
chapitre 09 la relation entre les deux. Le domaine est volontairement pauvre.
Ce qui compte ici n'est pas le métier, mais la forme de l'échange.

### A. Ce qui reste à décider

La table des routes d'une ressource a été posée au chapitre 02 : six routes, des
codes de succès et d'échec connus d'avance. Ce chapitre les écrit, et il ne reste
que deux décisions à prendre.

La première est le partage entre `PUT` et `PATCH`. Les deux modifient, et ils ne
modifient pas de la même façon. `PUT` remplace la ressource entière : ce que le
corps ne contient pas est effacé. Un client qui envoie un `PUT` incomplet détruit
donc des données sans le savoir. `PATCH` n'applique que les champs présents dans
le corps, et laisse les autres intacts. Les deux sont utiles ; le choix se
documente, il ne s'improvise pas.

La seconde est la forme de chaque réponse : quel corps, quel code, et quels
en-têtes. C'est ce que le client lit, et c'est là que se joue la différence entre
une API qu'on consomme sans se poser de questions et une API qu'on interroge à
tâtons.

### B. Trois modèles, parce que le client ne dit pas tout

Les modèles d'entrée et de sortie ne coïncident pas, et c'est l'identifiant du
créneau qui les sépare : le client ne le fournit jamais, le serveur le rend
toujours.

```python
from datetime import datetime
from itertools import count

from fastapi import APIRouter, HTTPException, Response, status
from pydantic import BaseModel, Field

router = APIRouter(prefix="/creneaux", tags=["creneaux"])


class CreneauCreate(BaseModel):
    """Ce que le client fournit : jamais l'identifiant du créneau."""

    salle_id: int = Field(gt=0)
    debut: datetime
    fin: datetime


class CreneauPatch(BaseModel):
    """Modification partielle : chaque champ peut manquer."""

    salle_id: int | None = Field(default=None, gt=0)
    debut: datetime | None = None
    fin: datetime | None = None


class CreneauRead(CreneauCreate):
    """Ce que l'API rend : les champs fournis, plus l'identifiant du créneau."""

    id: int
```

Les trois noms suivent la convention posée au chapitre 05 : `Create` pour ce
qu'on reçoit, `Patch` pour une mise à jour partielle, `Read` pour ce qu'on rend.
`CreneauRead` hérite de `CreneauCreate` : la réponse contient tout ce que le
corps fournissait, plus l'identifiant. L'héritage va dans ce sens et pas dans
l'autre, sans quoi une route de création pourrait recevoir un `id`.

`CreneauCreate` sert deux fois, à la création et au remplacement, parce que les
deux exigent exactement les mêmes champs. `CreneauPatch` a une autre forme : ses
trois champs sont facultatifs, et c'est leur absence qui porte le sens. Il
n'hérite pas de `CreneauCreate`, pour la raison donnée au chapitre précédent :
un champ obligatoire ajouté demain à la création passerait sinon dans le corps
d'une modification partielle.

Les contraintes de `salle_id` sont répétées dans `CreneauPatch`, et ce n'est pas
de la prudence excessive. Sans elles, le `PATCH` accepterait un identifiant nul
que la création refuse : la validation serait contournable par la porte de
derrière.

Cette factorisation a une limite, et il faut la connaître : le jour où la création
demandera un champ que le remplacement ne doit pas toucher (une date de création,
une référence de facture), les deux usages se séparent. Deux modèles
identiques aujourd'hui ne prouvent pas qu'ils resteront identiques.

Un identifiant de salle nul ou négatif est refusé sans qu'une ligne de
vérification soit écrite : c'est `Field` qui s'en charge, sur les trois routes
d'écriture.

### C. Le routeur et le stockage du chapitre

```python
class Salle(BaseModel):
    """Une salle réservable : ce qu'un créneau référence."""

    id: int
    nom: str
    capacite: int


SALLES: dict[int, Salle] = {
    1: Salle(id=1, nom="A101", capacite=12),
    2: Salle(id=2, nom="B204", capacite=20),
    3: Salle(id=3, nom="C305", capacite=8),
}

CRENEAUX: dict[int, CreneauRead] = {}
COMPTEUR = count(1)
```

Un dictionnaire indexé par identifiant, et un compteur qui fournit les suivants.
Les salles suivent la même forme, à une différence près : leur dictionnaire est
rempli d'avance et l'API ne le modifie jamais. Il ne sert qu'à répondre à une
question, celle de savoir si un identifiant désigne une salle. Ce choix de
stockage est examiné à la section V ; retenez pour l'instant qu'il tient lieu de
base de données et que rien d'autre n'en dépend dans le code qui suit.

Le `prefix="/creneaux"` du routeur rassemble les adresses sous une racine
commune : les chemins déclarés plus bas s'écrivent donc par rapport à elle.

### D. Les routes

```python
def trouver_ou_404(creneau_id: int) -> CreneauRead:
    """Rend le créneau demandé, ou lève un 404."""
    creneau = CRENEAUX.get(creneau_id)
    if creneau is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Créneau inconnu",
        )
    return creneau


def trouver_salle_ou_404(salle_id: int) -> Salle:
    """Rend la salle demandée, ou lève un 404."""
    salle = SALLES.get(salle_id)
    if salle is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Salle inconnue",
        )
    return salle


@router.get("", response_model=list[CreneauRead])
def lire_creneaux() -> list[CreneauRead]:
    """Rend tous les créneaux connus, liste vide comprise."""
    return list(CRENEAUX.values())


@router.get("/{creneau_id}", response_model=CreneauRead)
def lire_creneau(creneau_id: int) -> CreneauRead:
    """Rend un créneau, ou 404 s'il n'existe pas."""
    return trouver_ou_404(creneau_id)


@router.post("", status_code=status.HTTP_201_CREATED, response_model=CreneauRead)
def creer_creneau(donnees: CreneauCreate, response: Response) -> CreneauRead:
    """Crée un créneau, rend 201, son identifiant et l'en-tête Location."""
    trouver_salle_ou_404(donnees.salle_id)
    for existant in CRENEAUX.values():
        if existant.salle_id == donnees.salle_id and existant.debut == donnees.debut:
            raise HTTPException(
                status_code=status.HTTP_409_CONFLICT,
                detail="Un créneau commence déjà dans cette salle à cette heure",
            )
    creneau = CreneauRead(id=next(COMPTEUR), **donnees.model_dump())
    CRENEAUX[creneau.id] = creneau
    response.headers["Location"] = f"/creneaux/{creneau.id}"
    return creneau


@router.put("/{creneau_id}", response_model=CreneauRead)
def remplacer_creneau(creneau_id: int, donnees: CreneauCreate) -> CreneauRead:
    """Remplace un créneau entier, ou 404 s'il n'existe pas."""
    trouver_ou_404(creneau_id)
    trouver_salle_ou_404(donnees.salle_id)
    creneau = CreneauRead(id=creneau_id, **donnees.model_dump())
    CRENEAUX[creneau_id] = creneau
    return creneau


@router.patch("/{creneau_id}", response_model=CreneauRead)
def modifier_creneau(creneau_id: int, donnees: CreneauPatch) -> CreneauRead:
    """Applique les seuls champs fournis, ou 404 s'il n'existe pas."""
    actuel = trouver_ou_404(creneau_id)
    if donnees.salle_id is not None:
        trouver_salle_ou_404(donnees.salle_id)
    modifie = actuel.model_copy(update=donnees.model_dump(exclude_unset=True))
    CRENEAUX[creneau_id] = modifie
    return modifie


@router.delete("/{creneau_id}", status_code=status.HTTP_204_NO_CONTENT)
def supprimer_creneau(creneau_id: int) -> Response:
    """Supprime un créneau, ou 404 s'il n'existe pas."""
    trouver_ou_404(creneau_id)
    del CRENEAUX[creneau_id]
    return Response(status_code=status.HTTP_204_NO_CONTENT)
```

Quatre remarques sur ce bloc.

La première porte sur la fonction `trouver_ou_404`. Trois routes peuvent échouer
de la même façon, sur la même cause. Écrire le message une seule fois garantit
qu'un même refus se lira toujours pareil, et qu'une correction future ne sera pas
appliquée à deux endroits sur trois.

La deuxième porte sur `exclude_unset=True`, déjà expliqué au chapitre 05 : sans
lui, le `PATCH` écraserait par `None` les champs que le client n'a pas envoyés,
ce qui est le comportement du `PUT` appliqué par erreur. Notez d'ailleurs que
`model_copy` ne revalide pas les valeurs reçues : elles sont déjà validées par
`CreneauPatch`, ce qui suffit ici.

La troisième porte sur le contrôle de doublon. Il parcourt tous les créneaux, ce
qui est acceptable sur un dictionnaire de démonstration et inacceptable sur une
table de production. Ce contrôle deviendra une contrainte d'unicité dans la base,
au chapitre 10, et le code de refus ne changera pas.

La quatrième porte sur la vérification de la salle. Elle passe avant toute
écriture, et sur les trois routes d'écriture : `POST` et `PUT` l'exigent, `PATCH`
seulement quand le corps nomme une salle. Le geste est celui de `trouver_ou_404`,
appliqué à un autre dictionnaire, et pour la même raison : un refus écrit une
fois se lira toujours pareil. Reste à savoir quel code rendre, et c'est la
section III qui le tranche.

Pour monter ce routeur dans une application :

```python
from fastapi import FastAPI

from creneaux import router as creneaux_router

app = FastAPI(title="Reservation de salles")
app.include_router(creneaux_router)
```

<a id="06-ii-ressource-unique-et-collection"></a>

## II. Ressource unique et collection

Une adresse désigne une chose. La question à trancher est donc : quelle chose ?

### A. Deux adresses, un préfixe

- `/creneaux` désigne la **collection** : l'ensemble des créneaux connus.
- `/creneaux/3` désigne une **ressource unique** : le créneau dont l'identifiant
  vaut 3.

Le préfixe du routeur évite de répéter la racine six fois. Le chemin vide `""`
désigne le préfixe lui-même, d'où `/creneaux` ; `"/{creneau_id}"` désigne un
élément, et la partie entre accolades devient un paramètre de chemin, converti
d'après l'annotation `int`.

C'est au niveau de la collection qu'on crée : `POST /creneaux`. Le serveur décide
ensuite de l'adresse de la chose créée, et la communique. Créer à l'adresse d'un
élément, par exemple `POST /creneaux/3`, signifie tout autre chose (créer un
élément à l'intérieur du créneau 3), et n'a pas de sens ici.

Ce découpage a une conséquence qu'on oublie souvent : la collection n'est pas une
ressource comme les autres. Son contenu change à chaque création et à chaque
suppression, alors que l'adresse ne bouge pas. Un cache qui garderait
`GET /creneaux` une heure servirait donc une liste fausse. Mettre une réponse en
cache est une décision, jamais un réglage par défaut.

### B. Ce qu'une collection vide vaut

Une collection qui ne contient rien reste une collection. `GET /creneaux` rend
donc `200` et un tableau vide :

```json
[]
```

Pas `404`. Une réponse `404` signifie "cette adresse ne désigne rien" : elle
parlerait de l'application entière, pas de son contenu. Un service de réservation
interrogé en janvier sur les créneaux de juillet doit pouvoir répondre "aucun",
et ce n'est pas une anomalie.

Un `204` serait également un mauvais choix : ce code dit "aucun corps", et le
client n'aurait alors aucun moyen de distinguer "la liste est vide" de "la
requête n'a rien rendu". Une collection vide et une liste pleine sont la même
réponse, avec un contenu différent.

### C. La barre oblique finale

`/creneaux` et `/creneaux/` ne sont pas la même adresse. Le routeur de Starlette,
sur lequel repose FastAPI, redirige l'une vers l'autre par une réponse `307`
lorsque la route correspond à l'autre forme. Un `307` conserve la méthode : un
`POST` redirigé reste un `POST`, et le corps est renvoyé tel quel.

Ce confort a un coût : deux écritures d'adresse pour une seule route, et un client
qui dépend d'une redirection qu'il n'a pas demandée. Choisissez une forme, celle
que déclarent vos routes, et ne misez pas sur la redirection dans un test.

<a id="06-iii-200-201-204-400-404-409-et-422"></a>

## III. 200, 201, 204, 400, 404, 409 et 422

Un client ne lit pas votre code : il lit un code de statut, des en-têtes et un
corps. Le code de statut est le seul élément que tout client interprète, y compris
celui qui n'a pas été écrit pour votre API.

### A. Trois codes de succès, trois situations

`200 OK` accompagne une lecture, un remplacement ou une modification réussis. Le
corps porte la ressource, ou la collection.

`201 Created` accompagne une création. Il ne dit pas seulement "ça s'est bien
passé" : il dit "une ressource existe désormais à une adresse que je vous
indique". C'est ce qui permet au client d'enchaîner sans deviner, et c'est
pourquoi `201` s'accompagne d'un en-tête `Location`.

`204 No Content` accompagne une suppression. Le travail est fait et il n'y a rien
à dire. Une réponse `204` ne doit porter aucun corps : le protocole l'interdit, et
FastAPI le sait, ce qui lui permet de documenter une réponse sans corps. En
pratique, on rend une `Response` vide et on déclare le code sur le décorateur :

```python
@router.delete("/{creneau_id}", status_code=status.HTTP_204_NO_CONTENT)
def supprimer_creneau(creneau_id: int) -> Response:
    ...
    return Response(status_code=status.HTTP_204_NO_CONTENT)
```

Une suppression répondant `200` avec le créneau supprimé n'est pas fausse, mais
elle oblige le client à analyser un corps dont il n'a rien à faire, et elle rend
ambiguë la question "que renvoie une suppression ?".

### B. Quatre codes de refus, quatre responsabilités

`404 Not Found` : l'adresse ne désigne rien. L'identifiant est valide, il
correspond simplement à un créneau qui n'existe pas, ou plus.

Une salle inconnue relève du même code, et pour la même logique : la demande est
bien formée, elle désigne une chose qui n'existe pas. Ce n'est pas un `422` : le
schéma est satisfait, un entier reste un entier, et FastAPI n'a rien à y redire.
Ce n'est pas non plus un `409` : l'état ne refuse pas la demande, il ne contient
pas la salle qu'elle nomme. Le corps de la réponse dit laquelle manque :
`{"detail": "Salle inconnue"}`.

Un piège classique : `GET /creneaux/abc` ne rend pas `404`, mais `422`. La route a
bien été reconnue, la valeur du paramètre n'est pas un entier : le refus porte sur
la forme de la demande, pas sur l'existence de la ressource.

`409 Conflict` : la demande est bien formée, c'est l'état actuel qui la refuse.
Notre création en double (même salle, même heure de début) relève de ce code. Le
client peut corriger en changeant les données ; rejouer la même requête ne
changera rien.

`400 Bad Request` : la requête est recevable, mais inexploitable comme un tout.
FastAPI ne produit jamais ce code de lui-même : soit une donnée ne correspond pas
au schéma et c'est `422`, soit votre code lève explicitement une `HTTPException`
en `400`. Ce chapitre n'en a pas besoin, et c'est un enseignement en soi : sur une
API FastAPI, un `400` est toujours un choix, jamais un défaut.

`422 Unprocessable Content` : le corps ou un paramètre ne correspond pas au
schéma. FastAPI le produit seul, avant d'appeler votre fonction. Le corps est
celui décrit au chapitre 05 : un objet `detail` qui porte une liste, chaque entrée
situant le champ fautif par son `loc`.

Ce qui est nouveau ici, c'est que `loc` commence par `path` et non par `body`
quand le refus vient d'un paramètre de chemin. `GET /creneaux/abc` rend un `422`
dont l'entrée porte `["path", "creneau_id"]`. Le client n'a donc pas à deviner
l'origine du refus : la première clé de `loc` la lui donne.

Un dernier code, qu'on n'écrit pas mais qu'on subit : `500 Internal Server Error`.
Il signale une exception que personne n'a prévue. Le chapitre suivant est consacré
à le tenir à distance.

### C. Qui produit quoi

| Code | Produit par | Déclencheur dans ce chapitre | Ce que le client doit faire |
| --- | --- | --- | --- |
| 200 | FastAPI, par défaut | lecture, remplacement, modification | lire le corps |
| 201 | vous, `status_code=201` | création réussie | lire le corps, retenir `Location` |
| 204 | vous, `status_code=204` | suppression réussie | ne rien lire |
| 400 | vous, à la main | demande incohérente dans son ensemble | corriger la demande |
| 404 | vous, `HTTPException` | identifiant absent, salle inconnue | changer d'adresse, créer, ou corriger la salle visée |
| 409 | vous, `HTTPException` | état incompatible avec la demande | changer les données |
| 422 | FastAPI, automatiquement | corps ou paramètre non conforme | corriger le schéma envoyé |
| 500 | FastAPI, automatiquement | exception non prévue | remonter le défaut |

Ce tableau est la contribution du chapitre : il ne dit pas ce que chaque code
signifie, mais qui l'écrit. La distinction n'est pas décorative. Un `404` que vous
oubliez de lever ne sortira jamais, et un `422` que vous lèveriez vous-même ne se
déclencherait pas sur une donnée invalide, puisque la validation de FastAPI passe
avant votre fonction.

Les familles de codes et la règle de réaction du client ont été posées au
chapitre 02 ; elles ne changent pas ici.

Une conséquence pratique, souvent découverte trop tard : la documentation
automatique n'annonce que ce que vous déclarez. Une route qui lève un `404` sans
rien déclarer reste documentée comme une route qui rend toujours `200`. FastAPI
permet d'annoncer ces réponses dans le décorateur, et c'est ce qui rend la page
`/docs` utilisable par quelqu'un qui ne lira pas votre code.

<a id="06-iv-identifiants-et-emplacement"></a>

## IV. Identifiants et emplacement

### A. L'identifiant se décide côté serveur

Le client décrit ce qu'il veut créer ; le serveur décide de l'identité de ce qu'il
crée. Trois raisons.

Un identifiant choisi par le client finit par entrer en collision avec un
identifiant existant, et la seule réponse possible est alors un refus que le
client ne peut pas corriger sans interroger l'API.

Un identifiant choisi par le client est une donnée d'entrée comme une autre : il
faut la valider, la contrôler, la refuser. C'est du travail pour un champ que
personne ne vous demande.

Un identifiant choisi par le serveur peut rester interne : il ne porte aucune
information métier, donc rien à apprendre pour qui l'observe.

Notre `next(COMPTEUR)` a deux défauts qu'il faut nommer. Les identifiants sont
séquentiels, donc énumérables : rien n'empêche un client de parcourir `/creneaux/1`
à `/creneaux/10000`. Et leur valeur révèle le nombre de créneaux créés depuis le
démarrage. En production, on préfère un identifiant opaque (un UUID, *Universally
Unique Identifier*, identifiant unique universel) ou une séquence gérée
par la base. Le contrat, lui, ne change pas : le client s'en moque tant que
l'adresse reste stable.

### B. L'en-tête Location

Une création répond `201` et indique où. C'est le rôle de `Location`, et il
s'ajoute par l'objet `Response` que FastAPI injecte dans la fonction :

```python
def creer_creneau(donnees: CreneauCreate, response: Response) -> CreneauRead:
    ...
    creneau = CreneauRead(id=next(COMPTEUR), **donnees.model_dump())
    CRENEAUX[creneau.id] = creneau
    response.headers["Location"] = f"/creneaux/{creneau.id}"
    return creneau
```

Le paramètre `response: Response` n'est pas une donnée de la requête : FastAPI le
fournit pour que vous puissiez poser des en-têtes, puis sérialise la valeur
rendue. Rendre un objet `Response` à la place remplacerait toute la réponse, code
compris, et ferait perdre le `response_model`.

`Location` accepte une adresse relative (`/creneaux/3`) ou absolue
(`http://127.0.0.1:8000/creneaux/3`). La forme relative suffit et ne lie pas
l'API à un nom d'hôte.

L'identifiant figure alors deux fois dans la réponse : dans le corps, et dans
l'adresse. Ce n'est pas une redondance inutile. Le corps est une donnée, que le
client stocke ou affiche ; `Location` est une information de transport, qui dit où
la chose se trouve, et c'est elle qu'un client bien élevé suit pour relire la
ressource.

### C. L'identifiant dans le chemin, jamais dans le corps

Aucun de nos modèles d'entrée ne porte l'`id` du créneau. Ce n'est pas un oubli.

L'identifiant d'une route `PUT /creneaux/3` est dans l'adresse. S'il figurait
aussi dans le corps, il faudrait décider quoi faire quand les deux diffèrent :
refuser, ignorer l'un, faire confiance à l'autre. Trois réponses défendables, donc
une ambiguïté à ne pas créer.

`salle_id` n'est pas une exception : c'est une donnée de la demande, qui désigne
une autre ressource, pas l'identité de celle qu'on crée. Le serveur la reçoit du
client précisément parce qu'il ne la fabrique pas.

Que se passe-t-il si un client envoie tout de même un `id` dans le corps ? Pydantic
ignore par défaut les champs inconnus : la valeur est écartée sans erreur, et
l'identifiant retenu est celui du chemin. Le comportement est cohérent, mais
silencieux. Une configuration de Pydantic permet de refuser explicitement les
champs non prévus, quand c'est ce que vous voulez ; par défaut, ils sont ignorés.

<a id="06-v-stockage-en-mémoire-pour-isoler-le-contrat"></a>

## V. Stockage en mémoire pour isoler le contrat

### A. Un dictionnaire suffit pour ce chapitre

Une base de données, un modèle de table, des sessions et des migrations arrivent
aux chapitres 08 à 10. Les introduire maintenant mélangerait deux questions : quel
contrat offrir au client, et comment conserver les données. Ce sont deux
problèmes, et le second se résout sans le premier.

Un dictionnaire rend les deux services dont ce chapitre a besoin : retrouver un
créneau par son identifiant, et parcourir la collection. Il ne rend rien d'autre,
et c'est précisément l'intérêt. Celui des salles rend un seul service, dire si un
identifiant désigne une salle, et il le rend sans jamais changer.

### B. Ce que cela coûte

Quatre limites, toutes réelles, toutes à connaître avant de présenter cette API à
quelqu'un.

**L'état meurt avec le processus.** Un arrêt du serveur vide la collection. Avec
`uvicorn --reload`, chaque enregistrement de fichier redémarre le processus :
"Ces données ont disparu" n'est pas un défaut, c'est le fonctionnement annoncé.

**Chaque processus a son propre dictionnaire.** `uvicorn --workers 4` lance quatre
processus, donc quatre dictionnaires. Un créneau créé sur l'un peut renvoyer `404`
sur un autre, et le contrôle de doublon ne voit que son propre stock. Tant que
vous lancez un seul processus, la question ne se pose pas ; le jour où vous en
lancez deux, elle se pose d'un coup.

**Rien n'est atomique.** Les routes déclarées en `def` (et non `async def`) sont
exécutées dans un pool de fils d'exécution. Un `get` ou un `set` isolé sur un
dictionnaire ne pose pas de problème, mais notre création enchaîne une lecture
(le contrôle de doublon) puis une écriture. Deux requêtes simultanées peuvent
passer toutes les deux le contrôle avant que l'une des deux n'écrive. Aucun verrou
n'est posé ici : c'est acceptable pour une démonstration, jamais pour un service.

**Aucun ordre n'est promis.** Le dictionnaire de Python conserve l'ordre
d'insertion, et `GET /creneaux` rend donc les créneaux dans l'ordre de création.
Ne l'inscrivez pas au contrat : le jour où le stockage change, cet ordre disparaît.
Si l'ordre compte, il s'obtient par un tri explicite, et il se documente.

### C. Ce qui ne changera pas quand la base arrivera

Les six routes, leurs adresses, leurs codes, la forme des corps et l'en-tête
`Location` survivront au remplacement du dictionnaire par une table SQLite. Seuls
les corps de fonctions changeront : un `select` au lieu d'un `get`, un `commit` au
lieu d'une affectation, une contrainte d'unicité au lieu d'un balayage, une clé
étrangère vers la table des salles au lieu d'une entrée de `SALLES`.

C'est la raison d'être de ce chapitre. Un contrat décidé avant le stockage ne
porte aucune trace du stockage ; un contrat décidé après en porte partout, et
chaque changement de base devient une rupture pour les clients.

<a id="06-vi-premiers-tests-manuels-reproductibles"></a>

## VI. Premiers tests manuels reproductibles

### A. Une séquence à rejouer

Le serveur se lance comme au chapitre 03, et ces appels supposent un stockage
vide. Les valeurs sont fictives ; les dates suivent la norme ISO 8601, qui écrit
une date et une heure sous la forme `2027-01-06T09:00:00`. Les salles ne bougent
pas : 1 pour `A101`, 2 pour `B204`, 3 pour `C305`.

```bash
# 1. la collection est vide
curl -s -i http://127.0.0.1:8000/creneaux

# 2. une creation
curl -s -i -X POST http://127.0.0.1:8000/creneaux \
  -H "Content-Type: application/json" \
  -d '{"salle_id": 1, "debut": "2027-01-06T09:00:00", "fin": "2027-01-06T10:30:00"}'

# 3. la meme creation, une seconde fois : refus attendu
curl -s -i -X POST http://127.0.0.1:8000/creneaux \
  -H "Content-Type: application/json" \
  -d '{"salle_id": 1, "debut": "2027-01-06T09:00:00", "fin": "2027-01-06T10:30:00"}'

# 4. l'element cree
curl -s -i http://127.0.0.1:8000/creneaux/1

# 5. un identifiant absent
curl -s -i http://127.0.0.1:8000/creneaux/99

# 6. un identifiant mal forme
curl -s -i http://127.0.0.1:8000/creneaux/abc

# 7. une salle inconnue
curl -s -i -X POST http://127.0.0.1:8000/creneaux \
  -H "Content-Type: application/json" \
  -d '{"salle_id": 9, "debut": "2027-01-07T09:00:00", "fin": "2027-01-07T11:00:00"}'

# 8. une suppression, puis sa repetition
curl -s -i -X DELETE http://127.0.0.1:8000/creneaux/1
curl -s -i -X DELETE http://127.0.0.1:8000/creneaux/1
```

L'option `-i` affiche la ligne de statut et les en-têtes avant le corps. Pour ne
vouloir que le code, on écrit :

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8000/creneaux
```

Les mêmes appels sont possibles depuis la page `/docs`, où chaque route se déplie
et s'exécute. L'intérêt de `curl` n'est pas la performance : c'est que la commande
se copie dans un cahier, se rejoue et se compare.

### B. Lire une réponse, dans l'ordre

Trois éléments, et dans cet ordre.

1. **Le code.** Il décide de tout le reste. Un corps parfait sous un `500` ne vaut
   rien, et un corps illisible sous un `200` est un défaut de votre sérialisation.
2. **Les en-têtes.** `Location` après une création, `Content-Type` pour vérifier
   qu'on parle bien JSON (JavaScript Object Notation).
3. **Le corps.** Sa forme doit correspondre au code : une ressource pour `200` et
   `201`, un objet `detail` pour `404` et `409`, une liste sous `detail` pour
   `422`, rien du tout pour `204`.

Une confusion à lever : "aucun corps" et "corps vide" ne sont pas la même chose.
`204` ne rend aucun octet, et le client n'attend rien. Un `200` dont le corps
serait vide laisse au contraire le client devant un document qu'il ne peut pas
analyser : le code annonce une ressource, et rien ne suit.

### C. Ce qu'un test manuel ne prouve pas

Il prouve qu'un appel a fonctionné une fois, sur votre machine, aujourd'hui. Il ne
prouve rien sur le prochain changement de code, rien sur un autre environnement,
et rien pour vos collègues.

Ce n'est pas une raison pour s'en passer : c'est une raison de le traiter comme un
brouillon. La séquence ci-dessus deviendra un test au chapitre 12, et c'est à ce
moment qu'elle protégera quelque chose. En attendant, rejouez-la après chaque
modification, et notez les codes obtenus.

<a id="06-exercices"></a>

## Exercices

Les exercices 12 et 13 construisent le fichier du chapitre, bloc par bloc.
L'exercice 14 porte sur un état donné et se traite sans écrire de code.

### Exercice 12 - Les routes de lecture
On dispose des modèles du chapitre : `CreneauCreate` (`salle_id`, `debut`, `fin`),
`CreneauRead` (`id`, `salle_id`, `debut`, `fin`), et du stockage `CRENEAUX` de
type `dict[int, CreneauRead]`.

Écrivez les deux routes de lecture :

1. `GET /creneaux`, qui rend tous les créneaux connus ;
2. `GET /creneaux/{creneau_id}`, qui rend un créneau ou refuse.

Pour chacune, indiquez le code de statut des deux issues possibles (trouvé,
absent), et répondez à cette question : que rend la première route quand le
stockage est vide ?

Auto-évaluation, à cocher avant de lire le corrigé.

- [ ] mes deux routes déclarent un `response_model`
- [ ] le chemin vide `""` désigne bien la collection
- [ ] un identifiant absent rend 404, et non 500
- [ ] je sais ce que rend la collection quand elle est vide

<details>
<summary>Corrigé - Exercice 12</summary>

```python
def trouver_ou_404(creneau_id: int) -> CreneauRead:
    """Rend le créneau demandé, ou lève un 404."""
    creneau = CRENEAUX.get(creneau_id)
    if creneau is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Créneau inconnu",
        )
    return creneau


@router.get("", response_model=list[CreneauRead])
def lire_creneaux() -> list[CreneauRead]:
    """Rend tous les créneaux connus, liste vide comprise."""
    return list(CRENEAUX.values())


@router.get("/{creneau_id}", response_model=CreneauRead)
def lire_creneau(creneau_id: int) -> CreneauRead:
    """Rend un créneau, ou 404 s'il n'existe pas."""
    return trouver_ou_404(creneau_id)
```

Les codes : `200` quand le créneau existe, `404` quand il n'existe pas. La
première route rend `200` et `[]` sur un stockage vide.

Trois gestes méritent d'être explicités.

`list(CRENEAUX.values())` : `.values()` rend une vue, pas une liste. La
sérialisation fonctionnerait souvent sur une vue, mais le type annoncé est
`list[CreneauRead]`, et rendre ce qu'on annonce évite de découvrir l'écart en
production.

`""` comme chemin : sous un préfixe `/creneaux`, cela désigne `/creneaux`. Écrire
`"/"` désignerait `/creneaux/`, une autre adresse.

`raise` plutôt que `return` : une `HTTPException` interrompt le traitement de la
requête. Le `return creneau` écrit plus bas ne s'exécute donc jamais quand
l'identifiant est absent, et c'est ce qui rend la factorisation sûre.

</details>

### Exercice 13 - Les routes d'écriture
Toujours sur le même fichier, écrivez les quatre routes d'écriture :

1. `POST /creneaux`, qui crée, refuse un doublon (même salle et même heure de
   début), et indique l'adresse de la ressource créée ;
2. `PUT /creneaux/{creneau_id}`, qui remplace un créneau entier ;
3. `PATCH /creneaux/{creneau_id}`, qui ne modifie que les champs reçus ;
4. `DELETE /creneaux/{creneau_id}`, qui supprime.

Les salles sont celles du chapitre : un créneau ne peut désigner qu'une salle qui
existe.

Donnez pour chacune le code de statut de chaque issue, et précisez laquelle rend
un corps vide.

Auto-évaluation, à cocher avant de lire le corrigé.

- [ ] la création déclare 201 et pose l'en-tête `Location`
- [ ] le doublon rend 409 avec son propre message, distinct des 404
- [ ] une salle absente est refusée, et rien n'est écrit
- [ ] le `PATCH` n'écrase pas les champs absents du corps
- [ ] la suppression rend 204 sans aucun corps

<details>
<summary>Corrigé - Exercice 13</summary>

```python
def trouver_salle_ou_404(salle_id: int) -> Salle:
    """Rend la salle demandée, ou lève un 404."""
    salle = SALLES.get(salle_id)
    if salle is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Salle inconnue",
        )
    return salle


@router.post("", status_code=status.HTTP_201_CREATED, response_model=CreneauRead)
def creer_creneau(donnees: CreneauCreate, response: Response) -> CreneauRead:
    """Crée un créneau, rend 201, son identifiant et l'en-tête Location."""
    trouver_salle_ou_404(donnees.salle_id)
    for existant in CRENEAUX.values():
        if existant.salle_id == donnees.salle_id and existant.debut == donnees.debut:
            raise HTTPException(
                status_code=status.HTTP_409_CONFLICT,
                detail="Un créneau commence déjà dans cette salle à cette heure",
            )
    creneau = CreneauRead(id=next(COMPTEUR), **donnees.model_dump())
    CRENEAUX[creneau.id] = creneau
    response.headers["Location"] = f"/creneaux/{creneau.id}"
    return creneau


@router.put("/{creneau_id}", response_model=CreneauRead)
def remplacer_creneau(creneau_id: int, donnees: CreneauCreate) -> CreneauRead:
    """Remplace un créneau entier, ou 404 s'il n'existe pas."""
    trouver_ou_404(creneau_id)
    trouver_salle_ou_404(donnees.salle_id)
    creneau = CreneauRead(id=creneau_id, **donnees.model_dump())
    CRENEAUX[creneau_id] = creneau
    return creneau


@router.patch("/{creneau_id}", response_model=CreneauRead)
def modifier_creneau(creneau_id: int, donnees: CreneauPatch) -> CreneauRead:
    """Applique les seuls champs fournis, ou 404 s'il n'existe pas."""
    actuel = trouver_ou_404(creneau_id)
    if donnees.salle_id is not None:
        trouver_salle_ou_404(donnees.salle_id)
    modifie = actuel.model_copy(update=donnees.model_dump(exclude_unset=True))
    CRENEAUX[creneau_id] = modifie
    return modifie


@router.delete("/{creneau_id}", status_code=status.HTTP_204_NO_CONTENT)
def supprimer_creneau(creneau_id: int) -> Response:
    """Supprime un créneau, ou 404 s'il n'existe pas."""
    trouver_ou_404(creneau_id)
    del CRENEAUX[creneau_id]
    return Response(status_code=status.HTTP_204_NO_CONTENT)
```

Les codes : `201` à la création, `409` sur un doublon, `200` sur un remplacement
ou une modification, `204` sur une suppression, `404` quand un identifiant est
absent, celui du créneau comme celui de la salle. Seule la suppression ne rend
aucun corps.

Cinq points de vigilance.

Le `409` est levé **avant** `next(COMPTEUR)` : le compteur n'avance pas sur une
création refusée. Un compteur qui avance quand même laisserait des trous dans la
numérotation, sans bénéfice.

`PUT` relit d'abord l'existence, mais il ne modifie pas le créneau lu : il en
construit un neuf à partir du corps, identifiant du chemin compris. C'est la
définition du remplacement, et c'est pourquoi un `PUT` incomplet efface.

`PATCH` a besoin de `exclude_unset=True`, sans quoi les champs non envoyés
vaudraient `None` et écraseraient les valeurs en place.

`DELETE` rend une `Response` vide, et non `None`. Déclarer `status_code=204` sur
le décorateur documente la réponse sans corps dans le schéma OpenAPI (la
description lisible de l'API), et rendre la `Response` garantit qu'aucun octet
ne part.

La salle est vérifiée avant tout le reste. Sur `POST` et `PUT`, une salle absente
rend `404` sans qu'aucun créneau soit écrit. Sur `PATCH`, la vérification est
conditionnée par la présence du champ, faute de quoi un corps qui ne parle pas de
la salle serait refusé pour une salle qu'il ne nomme pas.

</details>

### Exercice 14 - Le tableau des réponses
Le serveur vient de démarrer. `CRENEAUX` contient deux créneaux, et le compteur
attend l'identifiant 3.

- créneau 1 : salle `A101` (identifiant 1), début `2027-01-06T09:00:00`, fin `2027-01-06T10:30:00`
- créneau 2 : salle `B204` (identifiant 2), début `2027-01-06T14:00:00`, fin `2027-01-06T16:00:00`

Onze requêtes sont exécutées dans cet ordre. Complétez un tableau à quatre
colonnes : numéro, code de statut, corps rendu (ou "aucun corps"), état du stockage
après l'appel.

| # | Requête | Corps envoyé |
| --- | --- | --- |
| 1 | `GET /creneaux` | aucun |
| 2 | `GET /creneaux/2` | aucun |
| 3 | `GET /creneaux/7` | aucun |
| 4 | `GET /creneaux/abc` | aucun |
| 5 | `POST /creneaux` | `{"salle_id": 3, "debut": "2027-01-07T09:00:00", "fin": "2027-01-07T11:00:00"}` |
| 6 | `POST /creneaux` | `{"salle_id": 1, "debut": "2027-01-06T09:00:00", "fin": "2027-01-06T11:00:00"}` |
| 7 | `POST /creneaux` | `{"salle_id": 3, "debut": "2027-01-07T09:00:00"}` |
| 8 | `PATCH /creneaux/1` | `{"fin": "2027-01-06T11:00:00"}` |
| 9 | `PUT /creneaux/2` | `{"salle_id": 2, "debut": "2027-01-08T14:00:00", "fin": "2027-01-08T16:00:00"}` |
| 10 | `DELETE /creneaux/3` | aucun |
| 11 | `DELETE /creneaux/3` | aucun |

Indiquez enfin, pour les requêtes 6 et 10, ce que le client peut faire ensuite.

Auto-évaluation, à cocher avant de lire le corrigé.

- [ ] je distingue 404 et 422 sur un identifiant mal formé
- [ ] je distingue 409 et 422 sur un corps valide mais en conflit
- [ ] j'indique l'état du stockage après chaque appel
- [ ] je dis ce que le client fait après un 409 et après un 204

<details>
<summary>Corrigé - Exercice 14</summary>

| # | Requête | Code | Corps rendu | État après |
| --- | --- | --- | --- | --- |
| 1 | `GET /creneaux` | 200 | les créneaux 1 et 2 | inchangé |
| 2 | `GET /creneaux/2` | 200 | le créneau 2 | inchangé |
| 3 | `GET /creneaux/7` | 404 | `{"detail": "Créneau inconnu"}` | inchangé |
| 4 | `GET /creneaux/abc` | 422 | `detail` en liste, sur le paramètre de chemin | inchangé |
| 5 | `POST /creneaux` | 201 | le créneau 3, en-tête `Location: /creneaux/3` | 3 créneaux |
| 6 | `POST /creneaux` | 409 | `{"detail": "Un créneau commence déjà dans cette salle à cette heure"}` | inchangé |
| 7 | `POST /creneaux` | 422 | `detail` en liste, champ `fin` manquant | inchangé |
| 8 | `PATCH /creneaux/1` | 200 | le créneau 1, fin à 11:00 | créneau 1 modifié |
| 9 | `PUT /creneaux/2` | 200 | le créneau 2, au 2027-01-08 | créneau 2 remplacé |
| 10 | `DELETE /creneaux/3` | 204 | aucun corps | 2 créneaux |
| 11 | `DELETE /creneaux/3` | 404 | `{"detail": "Créneau inconnu"}` | inchangé |

Ce que chaque ligne enseigne.

La requête 4 n'est pas un `404`. La route existe, le paramètre est mal formé :
c'est `422`. Un client qui traite `404` comme "le créneau n'existe pas" et `422`
comme "ma requête est mal écrite" n'a aucune raison de confondre les deux.

La requête 6 est un `409`, pas un `422` : le corps est valide, c'est l'état qui
refuse. Rien n'a changé, et le compteur n'a pas avancé : la vérification précède
l'attribution de l'identifiant, si bien que la création suivante recevra bien 4.

La requête 7 est un `422`, et le corps d'erreur porte sur `fin`. Le champ est
absent, Pydantic le signale comme manquant, et `loc` contient `["body", "fin"]`.

La requête 8 ne touche que `fin`. La salle reste `A101` et le début reste 09:00,
parce que `exclude_unset=True` a écarté les deux champs non envoyés. Sur un `PUT`,
le même corps aurait produit un `422`, les deux champs manquants étant exigés.

La requête 10 rend `204` : le code dit "fait", et le corps est absent, pas vide.
La requête 11 rend `404` : la ressource n'est plus là. `DELETE` est idempotent au
sens où l'état visé est atteint dès le premier appel ; le second le confirme en
signalant que la ressource a déjà disparu. Les deux comportements se défendent,
à condition de choisir et de documenter.

Ce que le client fait ensuite : après la 6, il doit changer les données (autre
salle, autre heure) et non rejouer la même requête ; après la 10, il n'a plus rien
à faire, et un `404` sur la 11 lui apprend que quelqu'un d'autre a déjà supprimé,
ou que son propre code a rejoué une suppression.

</details>

---

[← Chapitre précédent](05-pydantic-validation-serialisation.md) · [Sommaire](Readme.md) · [Chapitre suivant →](07-erreurs-validation-metier.md)
