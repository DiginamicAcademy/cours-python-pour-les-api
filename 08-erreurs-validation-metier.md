[← Chapitre précédent](07-crud-et-codes-http.md) · [Sommaire](Readme.md) · [Chapitre suivant →](09-configuration-structure-projet.md)

# 08 - Erreurs, exceptions et validation métier

## Objectifs

Une interface de programmation applicative (API) qui ne sait dire que oui n'est pas finie. Votre API accepte, lit, modifie et supprime ; il lui reste le geste qui décide de sa tenue en production : refuser. Un refus se juge sur trois choses, le code de statut envoyé, le message rendu au client et la trace gardée côté serveur.

Ce chapitre sépare les deux familles d'erreurs, celle que Pydantic produit seul et celle que votre domaine décide, puis leur donne la même forme. Nous repartons des salles du chapitre 7, de leurs noms, de leurs capacités et de leur stockage en mémoire.

À l'issue de ce chapitre, vous serez capable de :

- distinguer une erreur de validation d'une erreur métier, et dire qui décide de chacune ;
- écrire une exception métier qui porte son code et son message ;
- enregistrer un gestionnaire d'exceptions et lui faire rendre un corps stable ;
- journaliser un refus sans exposer les données du client ;
- refuser une erreur inattendue sans la transformer en 500 trompeur.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

> ℹ️ Versions mesurées. Les sorties de ce chapitre ont été obtenues avec Python 3.13.5, FastAPI 0.166.0 et Pydantic 2.14.4. Un message d'erreur, un code de type ou l'ordre des clés d'une réponse dépendent de ces versions : une sortie recopiée d'une autre installation peut différer sans que le code soit faux.

## Sommaire

- [I. Erreur de validation et erreur métier](#08-i-erreur-de-validation-et-erreur-métier)
- [II. Exceptions métier dédiées](#08-ii-exceptions-métier-dédiées)
- [III. Gestionnaires d'exceptions](#08-iii-gestionnaires-dexceptions)
- [IV. Corps d'erreur stable et non bavard](#08-iv-corps-derreur-stable-et-non-bavard)
- [V. Journalisation minimale côté serveur](#08-v-journalisation-minimale-côté-serveur)
- [VI. Ne pas transformer toute erreur en 500](#08-vi-ne-pas-transformer-toute-erreur-en-500)
- [Exercices](#08-exercices)

<a id="08-i-erreur-de-validation-et-erreur-métier"></a>

## I. Erreur de validation et erreur métier

Une requête peut échouer de deux façons qui n'ont rien en commun, et c'est le code de statut qui apprend au client laquelle des deux. Le protocole de transfert hypertexte (HTTP, *HyperText Transfer Protocol*) réserve le 422 à un contenu dont la syntaxe est correcte mais dont le serveur ne peut pas traiter les instructions, et le 409 à un conflit avec l'état actuel de la ressource. FastAPI emploie le premier pour un corps que le schéma refuse. C'est le second que votre domaine emploiera.

### A. Deux refus que le code de statut sépare

Les deux codes disent deux choses différentes à qui les reçoit. Le 422 dit au client que sa requête est mal écrite, et qu'il peut la réécrire. Le 409 dit que la requête est bien écrite, que le serveur l'a comprise, et que l'état actuel ne la permet pas : réémettre la même demande sans changer ni le corps ni l'état produira le même refus.

Cette distinction n'est pas décorative, elle commande ce que le client fait ensuite. Sur un 422, il corrige son formulaire. Sur un 409, il change ce qu'il demande, ou attend que l'état change. Un client qui reçoit l'un à la place de l'autre corrige ce qui n'était pas faux.

### B. Ce que le schéma décide seul

Le corps attendu pour créer une salle tient en deux champs, et les bornes sont dans le schéma. Ces objets viennent du chapitre 7 ; ils sont rappelés ici parce que tout ce qui suit s'écrit dessus.

```python
from itertools import count


class SalleCreate(BaseModel):
    """Corps attendu pour créer une salle."""

    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1, le=500)


class SalleRead(SalleCreate):
    """Une salle enregistrée : ce que rend l'API, identifiant compris."""

    id: int


SALLES: dict[int, SalleRead] = {}
COMPTEUR = count(1)
```

Une capacité à 0 ne sort jamais de Pydantic. Le client reçoit ce document, sans que vous ayez écrit une ligne de traitement.

Mesuré sur `POST /salles` avec `{"nom": "A101", "capacite": 0}` :

```json
{
  "detail": [
    {
      "type": "greater_than_equal",
      "loc": ["body", "capacite"],
      "msg": "Input should be greater than or equal to 1",
      "input": 0,
      "ctx": {"ge": 1}
    }
  ]
}
```

Quatre clés y disent la même chose à quatre lecteurs : `type` pour un programme, `loc` pour retrouver le champ, `msg` pour l'humain, `input` pour la valeur reçue. Aucune ne connaît votre métier. Notez aussi la langue : ces messages viennent de Pydantic, pas de vous.

Rien, dans cette famille, ne demande votre intervention. Un nom vide rend `string_too_short`, un nom de 61 caractères rend `string_too_long`, un corps vide rend une entrée `missing` par champ absent. Le schéma fait son travail, et le vôtre commence là où il s'arrête.

### C. Ce que le schéma ne peut pas voir

Le domaine, lui, décide sur un état qu'il est seul à connaître. Deux demandes identiques peuvent recevoir deux réponses différentes selon ce qui est déjà enregistré : une salle nommée A101 est acceptée dans une API vide, et refusée dès qu'une autre A101 existe. Pydantic ne peut pas trancher, il ne voit pas les salles enregistrées.

| Qui décide | Ce qu'il regarde | Code | Exemple dans ce chapitre |
| --- | --- | --- | --- |
| Pydantic | la forme du corps reçu | 422 | capacité à 0, nom vide, nom de 61 caractères |
| votre domaine | l'état enregistré | 409 | un nom de salle déjà porté |
| le serveur | une exception non prévue | 500 | une clé absente dans un dictionnaire |

Deux conséquences pratiques.

- Une requête bien formée n'est pas un 400. Le 400 dit que la syntaxe du message est illisible, pas que la demande est refusée.
- Une règle de gestion ne s'écrit pas en 422 par commodité. La définition du 422 ajoute que réémettre la même requête sans la modifier échouera de la même manière : le 422 dit au client "corrige ton envoi". Si le refus venait en réalité de votre stock, le client corrigera une demande qui n'avait rien de faux, et se heurtera au même refus.

Les définitions de ces deux codes sont dans la RFC 9110 (*Request for Comments*, le nom des documents de normalisation de l'Internet Engineering Task Force, l'IETF), <https://www.rfc-editor.org/rfc/rfc9110>.

<a id="08-ii-exceptions-métier-dédiées"></a>

## II. Exceptions métier dédiées

La tentation est de lever `HTTPException` partout, comme dans les routes déjà écrites. Cela fonctionne, et cela coûte cher à mesure que le domaine grossit : la fonction de vérification importe FastAPI, elle connaît le transport, et le même refus recopié à trois endroits finit par partir avec trois statuts différents.

### A. Pourquoi pas une exception de transport partout

Une vérification qui lève `HTTPException` est une règle de gestion qui dépend du cadre web. Deux conséquences se paient plus tard. Elle ne se rejoue pas hors d'une requête, donc elle ne se teste pas seule. Et son statut est écrit au point de levée, donc deux copies de la même règle peuvent diverger sans que rien ne le signale.

L'exception métier sépare les deux. La règle lève, le transport traduit, et le statut est déclaré une fois.

### B. Une classe de base, une sous-classe par règle

Une exception métier est une exception ordinaire qui porte deux informations : un code métier, stable et lisible par un programme, et un message, écrit pour un humain. Le statut s'y ajoute, une seule fois, sur la classe de base.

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

La sous-classe ne déclare que son code. C'est ce qui rend le mécanisme tenable : le statut est décidé une fois, le code est lisible dans la liste des règles, et le message est écrit là où le fait est constaté.

Le code est un identifiant, pas une phrase. Il s'écrit en minuscules, sans accent, avec des soulignés, parce qu'un client programme dessus et qu'une majuscule y ferait une branche morte.

### C. La règle s'écrit là où la décision se prend

La vérification prend le nom, ne rend rien et lève quand la règle s'oppose à la demande.

```python
def verifier_nom_libre(nom: str) -> None:
    """Refuse un nom de salle déjà porté par une salle enregistrée."""
    for salle in SALLES.values():
        if salle.nom == nom:
            raise SalleDejaConnue("Une salle porte déjà ce nom.")
```

`SALLES` contient des objets Pydantic : on les lit par attribut (`salle.nom`), jamais par indice.

Cette vérification n'a rien à faire dans `SalleCreate`. Le schéma ne reçoit que le corps de la requête, il ne voit aucun magasin, et une règle qui interroge un état enregistré ne peut pas vivre là où il n'y a pas d'état. C'est la ligne de partage de la section I, appliquée au code : la forme dans le modèle, la décision dans la fonction.

Reste à l'appeler depuis la route, à l'endroit où la décision se prend, c'est-à-dire avant d'écrire dans le magasin.

```python
@router.post("", status_code=status.HTTP_201_CREATED, response_model=SalleRead)
def creer_salle(donnees: SalleCreate, response: Response) -> SalleRead:
    """Crée une salle si son nom est libre, rend 201, l'identifiant et Location."""
    verifier_nom_libre(donnees.nom)
    salle = SalleRead(id=next(COMPTEUR), **donnees.model_dump())
    SALLES[salle.id] = salle
    response.headers["Location"] = f"/salles/{salle.id}"
    return salle
```

Tout, dans cette route, vient du chapitre 7, à une ligne près : `verifier_nom_libre(donnees.nom)`. C'est la place exacte de la décision, juste avant l'écriture dans le magasin, et l'ordre des deux lignes n'est pas indifférent.

Deux limites de ce contrôle méritent d'être dites, parce qu'elles décident de ce qu'on pourra lui demander plus tard. Une vérification en mémoire ne tient pas deux processus : deux serveurs lancés côte à côte accepteraient chacun la même salle, et la vraie réponse est une contrainte d'unicité en base, qui arrive avec la persistance. Et la comparaison se fait ici au caractère près : un nom suivi d'une espace passe le contrôle et crée un doublon déguisé, si bien que resserrer la comparaison est une décision à écrire, pas un détail de style.

En l'état, cette exception n'est attrapée par personne. Le client ne reçoit ni 409, ni code, ni message : il reçoit un 500 `Internal Server Error`. C'est le sujet de la section suivante.

<a id="08-iii-gestionnaires-dexceptions"></a>

## III. Gestionnaires d'exceptions

FastAPI laisse enregistrer une fonction qui traite une classe d'exception à la place du comportement par défaut.

### A. Enregistrer un gestionnaire sur la classe de base

```python
@app.exception_handler(ErreurMetier)
async def erreur_metier_handler(request: Request, exc: ErreurMetier) -> JSONResponse:
    """Rend un corps stable pour tout refus métier."""
    return JSONResponse(
        status_code=exc.statut,
        content={"code": exc.code, "message": exc.message},
    )
```

Trois choses à lire dans ces quelques lignes.

- Le décorateur porte sur la classe de base `ErreurMetier`. Un seul gestionnaire suffit donc pour la règle de ce chapitre, et pour celles que vous ajouterez : les sous-classes en héritent.
- La fonction est `async`, et sa signature prend deux paramètres : la requête et l'exception. Les deux sont imposés, même quand l'un ne sert pas encore.
- Le statut vient de `exc.statut`, jamais d'une valeur écrite dans la route. Une règle qui devrait rendre un autre statut le déclare dans sa sous-classe, à un seul endroit.

### B. Ce que le client reçoit maintenant

Le refus de doublon sort ainsi, mesuré sur une seconde création du nom A101.

```json
{
  "code": "salle_deja_connue",
  "message": "Une salle porte déjà ce nom."
}
```

Ce que le gestionnaire remplace n'est pas anodin. Sans lui, mesuré sur la même demande, le client recevait un 500 et rien d'autre : le corps entier valait `Internal Server Error`, en texte brut, sans code, sans message, et sans aucun moyen de distinguer une règle de gestion d'une panne du serveur.

### C. Ce que le gestionnaire ne fait pas

Une précision de vocabulaire : le gestionnaire d'exceptions ne remplace pas le contrôle. La règle est vérifiée avant la levée ; le gestionnaire ne fait que traduire une décision déjà prise en réponse HTTP. Un gestionnaire enregistré sur une règle qu'aucune route n'appelle ne refuse rien.

Les exemples de ce chapitre complètent le module du chapitre 7. Trois autres symboles s'y ajoutent : `Request` (depuis `fastapi`), `JSONResponse` (depuis `fastapi.responses`) et `RequestValidationError` (depuis `fastapi.exceptions`).

<a id="08-iv-corps-derreur-stable-et-non-bavard"></a>

## IV. Corps d'erreur stable et non bavard

Vous avez désormais deux formes de corps d'erreur : `detail` pour le 422 de Pydantic, `code` et `message` pour votre 409. Un client qui doit brancher sur la forme du document écrit un code fragile, et le jour où l'une des deux change, il casse.

### A. Deux formes, un client qui casse

Le premier corps est une liste d'objets techniques, le second un objet à deux clés. Un client qui lit `reponse["detail"][0]["loc"]` d'un côté et `reponse["code"]` de l'autre porte deux traitements pour une même question, savoir ce qui a été refusé. Le jour où le 422 change de forme, un seul des deux casse, et il casse en production, chez le client, pas chez vous.

### B. Ramener le 422 à la même enveloppe

La sortie est d'aligner les deux familles sur la même enveloppe. Pydantic laisse remplacer son gestionnaire de validation.

```python
def champ_fautif(erreur: dict) -> str:
    """Chemin du champ fautif, sans le premier segment technique (body, query)."""
    chemin = [str(morceau) for morceau in erreur["loc"][1:]]
    return ".".join(chemin) or "corps"


@app.exception_handler(RequestValidationError)
async def validation_handler(
    request: Request, exc: RequestValidationError
) -> JSONResponse:
    """Ramène le corps 422 de Pydantic à la même enveloppe."""
    details = [
        {"champ": champ_fautif(erreur), "message": erreur["msg"]}
        for erreur in exc.errors()
    ]
    return JSONResponse(
        status_code=422,
        content={
            "code": "validation",
            "message": "Le corps de la requête ne respecte pas le contrat.",
            "details": details,
        },
    )
```

Le même envoi fautif, une capacité à 0, rend maintenant ceci.

```json
{
  "code": "validation",
  "message": "Le corps de la requête ne respecte pas le contrat.",
  "details": [
    {"champ": "capacite", "message": "Input should be greater than or equal to 1"}
  ]
}
```

Un corps vide produit une entrée par champ manquant, pas une seule. Mesuré sur `{}` :

```json
{
  "code": "validation",
  "message": "Le corps de la requête ne respecte pas le contrat.",
  "details": [
    {"champ": "nom", "message": "Field required"},
    {"champ": "capacite", "message": "Field required"}
  ]
}
```

Un corps absent n'est pas un corps vide. Quand la requête n'envoie aucun corps, `loc` ne porte que `body` : `champ_fautif` ne trouve aucun segment à joindre et rend `corps`. Une seule entrée, mesurée sur un `POST /salles` sans corps.

```json
{
  "code": "validation",
  "message": "Le corps de la requête ne respecte pas le contrat.",
  "details": [
    {"champ": "corps", "message": "Field required"}
  ]
}
```

La règle de forme tient en une phrase : `code` et `message` pour un refus de contenu ou de règle, `details` en plus quand plusieurs champs peuvent être en cause. Le client lit `code` pour brancher, `message` pour afficher ou journaliser, `details` pour désigner les champs dans son formulaire.

Une exception à cette enveloppe, et une seule : l'absence. Un identifiant qui ne désigne rien garde la clé `detail` seule, parce qu'une adresse qui ne mène nulle part n'est pas un refus du domaine. Aucun client ne doit confondre "cette salle n'existe pas" avec "cette salle refuse votre demande".

### C. Ce que la réduction jette, et ce qu'un corps ne contient jamais

Ce que la réduction jette, et pourquoi.

- `input` recopie la valeur reçue, et pour un défaut de modèle, le corps entier. Rien ne justifie de renvoyer au client des données qu'il vient d'envoyer, ni de gonfler la réponse.
- `ctx` porte le contexte de la règle : `{"ge": 1}` sur une borne, et sur un défaut de modèle il s'écrit `"ctx": {"error": {}}`, un objet vide sans information exploitable.
- `type` est utile à un client qui branche finement, et sans intérêt pour les autres. Si votre contrat publie le `type`, gardez-le et documentez-le ; sinon, ne le publiez pas à moitié.

Ce qu'un corps d'erreur ne contient jamais : une trace d'exécution, un message du moteur de base de données, un nom de table, un nom de champ interne, un jeton. Ces éléments renseignent un attaquant et n'aident pas un client.

Dernier point de tenue : ces messages sont écrits en français dans ce cours. Une API publique les centralise dans un seul module et les traduit selon l'en-tête de langue de la requête, plutôt que de les écrire au fil des routes.

<a id="08-v-journalisation-minimale-côté-serveur"></a>

## V. Journalisation minimale côté serveur

Le client a reçu son message, vous n'en savez rien. Une ligne de journal par refus suffit à rendre l'événement visible, et elle s'écrit dans le gestionnaire, à l'endroit où le refus est déjà traduit. Le module importe `logging` pour cela.

### A. Une ligne par refus, écrite dans le gestionnaire

```python
logger = logging.getLogger("reservation")


@app.exception_handler(ErreurMetier)
async def erreur_metier_handler(request: Request, exc: ErreurMetier) -> JSONResponse:
    """Rend un corps stable pour tout refus métier."""
    logger.warning(
        "%s %s -> %s %s", request.method, request.url.path, exc.statut, exc.code
    )
    return JSONResponse(
        status_code=exc.statut,
        content={"code": exc.code, "message": exc.message},
    )
```

Une première création passe sans rien écrire. La seconde, refusée, produit exactement cette ligne, sur la sortie d'erreur du terminal du serveur.

```text
POST /salles -> 409 salle_deja_connue
```

Ni le niveau, ni le nom du journal n'y figurent, et ce n'est pas un oubli de votre code. Uvicorn ne configure que ses propres journaux : celui de l'application n'hérite d'aucun formateur, et c'est le gestionnaire de dernier recours de `logging` qui écrit le message seul sur la sortie d'erreur. Le niveau et le nom apparaissent dès que la journalisation est configurée, par exemple par un `logging.basicConfig(level=logging.WARNING)` au démarrage de l'application.

```text
WARNING:reservation:POST /salles -> 409 salle_deja_connue
```

### B. Ce que la ligne contient, et ce qu'elle ne contient pas

Quatre éléments, dans les deux cas, et chacun a sa raison d'être là : la méthode et le chemin disent quelle route a été appelée, le statut et le code disent ce qui a été décidé. Chaque refus laisse ainsi exactement une ligne, qui se compte, se filtre et se cherche.

Sur le niveau, `warning` se justifie : un refus n'est pas un événement normal. En `info`, il se noierait dans le bruit d'un serveur en fonctionnement, et personne ne verrait qu'une règle refuse anormalement souvent.

Ce qui n'y figure pas compte autant.

- Le corps de la requête, qui porte le nom de la salle demandée et, ailleurs dans l'API, le nom du demandeur. Un journal se conserve, s'exporte et se lit par des gens qui n'ont pas à connaître vos clients.
- Le message rendu au client, qui répète le code et double la taille de chaque ligne.
- Les en-têtes, dont l'en-tête d'authentification quand il existera.

### C. Les erreurs inattendues n'ont rien à y faire

Il n'y a rien à écrire pour elles, et c'est volontaire : une exception non prévue sort de l'application, le serveur qui l'exécute écrit sa trace, et le client reçoit un 500. Pour le constater, lancez l'application avec `uvicorn`, provoquez une erreur dans une route, et regardez le terminal du serveur : la trace y est, avec le fichier et la ligne. Votre code n'a rien ajouté, et c'est le comportement souhaitable.

<a id="08-vi-ne-pas-transformer-toute-erreur-en-500"></a>

## VI. Ne pas transformer toute erreur en 500

Le réflexe du `try` autour de la route entière produit exactement le défaut que les sections précédentes ont corrigé.

### A. Le try qui attrape ce qu'il ne comprend pas

```python
@router.post("", status_code=status.HTTP_201_CREATED, response_model=SalleRead)
def creer_salle(
    donnees: SalleCreate, response: Response
) -> SalleRead | JSONResponse:
    try:
        verifier_nom_libre(donnees.nom)
    except Exception:
        return JSONResponse(
            status_code=500,
            content={"code": "erreur_interne", "message": "Une erreur est survenue."},
        )
    salle = SalleRead(id=next(COMPTEUR), **donnees.model_dump())
    SALLES[salle.id] = salle
    return salle
```

Mesuré : la même demande qu'à la section III, une seconde salle nommée A101, rend ici 500 au lieu de 409. Le refus légitime a été attrapé par un `except Exception` qui ne savait pas ce qu'il attrapait. Le client reçoit l'information la plus fausse possible : il apprend que le serveur a échoué, alors que le serveur a parfaitement fonctionné et a même pris la bonne décision.

Deux dégâts collatéraux, moins visibles.

- Le code et le message de la règle sont perdus. Ni le client ni le journal ne savent quelle règle a refusé, et le support n'a rien à se mettre sous la dent.
- Les vraies pannes deviennent indiscernables des refus. Un serveur dont tout sort en 500 ne se surveille plus : il n'y a plus de signal.

### B. La variante qui rend 200 avec un refus dans le corps

Une route qui rend toujours 200 avec `{"ok": false}` dans le corps ne ment pas moins : elle dit au client que tout s'est bien passé, donc aucun de ses traitements d'erreur ne se déclenche, et la supervision compte un succès. Le statut est une information machine ; le corps est une information humaine ; on ne remplace pas l'une par l'autre.

### C. N'attraper que ce que l'on sait traduire

Ce qu'il faut faire à la place tient en une règle : n'attrapez que ce que vous savez traduire.

- Le refus métier déjà codé remonte jusqu'au gestionnaire de la section III. Il n'a pas besoin d'être attrapé sur place.
- Une contrainte violée par la base se traduit, elle, à un seul endroit. Avec SQLModel, c'est `IntegrityError` qui joue ce rôle : elle signale qu'une contrainte de la base a été violée, et se convertit en 409 au même point du code.
- Tout le reste remonte. Un `KeyError`, un `AttributeError`, un appel à un service absent sont des défauts de votre code, et le 500 est le code honnête : il dit "j'ai échoué", ce qui est exactement ce qui vient de se passer, et la trace reste entière pour la correction.

| Situation | Ce que rend le `except Exception` | Ce que doit rendre le code juste |
| --- | --- | --- |
| nom de salle déjà porté | 500 | 409 `salle_deja_connue` |
| nom de 61 caractères | 500 | 422 `validation` |
| capacité à 0 | 500 | 422 `validation` |
| clé absente dans le code | 500 | 500, avec la trace côté serveur |

La dernière ligne du tableau n'est pas une coquille : le 500 y est correct. Ce qui ne l'est pas, c'est de l'obtenir pour les trois premières.

<a id="08-exercices"></a>

## Exercices

### Exercice 15 - Trois règles métier avec leur exception

L'API garde ses salles en mémoire. Pour cet exercice, elle porte trois règles de gestion supplémentaires : le magasin n'accepte pas plus de trois salles, le nom d'une salle supprimée reste bloqué trente jours, et deux noms qui ne diffèrent que par la casse ou les espaces désignent la même salle. La date courante est le 12 janvier 2027.

```python
from datetime import date

SALLES: dict[int, SalleRead] = {
    1: SalleRead(id=1, nom="A101", capacite=12),
    2: SalleRead(id=2, nom="B204", capacite=20),
    3: SalleRead(id=3, nom="C305", capacite=8),
}

SUPPRIMEES: dict[str, date] = {"D406": date(2027, 1, 5)}
```

Trois créations sont tentées, chacune sur l'état qui la concerne.

1. E507 en 10 places, alors que le magasin compte déjà A101, B204 et C305.
2. D406 en 6 places, alors que le magasin compte A101 et B204, et que D406 a été supprimée le 5 janvier 2027.
3. " a101" en 9 places, alors que le magasin compte A101.

Pour chacune, donnez le nom de l'exception, son `code` en minuscules avec des soulignés, le statut qu'elle rend et le message exact qui doit sortir pour ces données. Précisez aussi ce qu'il faut ajouter, ou non, au gestionnaire d'exceptions du chapitre.

Question suivante, à traiter sans code : le contrôle "une salle dont le nom commence par Amphi accueille au moins 50 places" relève-t-il du schéma Pydantic ou du domaine ? Justifiez en une phrase.

<details>
<summary>Corrigé - Exercice 15</summary>

Les trois règles dépendent d'un état enregistré : le nombre de salles déjà présentes, la date de libération d'un nom, les noms en circulation. Elles vont donc au domaine, en 409.

```python
class QuotaDepasse(ErreurMetier):
    code = "quota_depasse"


class NomIndisponible(ErreurMetier):
    code = "nom_indisponible"


class NomProche(ErreurMetier):
    code = "nom_proche"


def verifier_quota(salles: dict[int, SalleRead]) -> None:
    """Refuse une salle de plus quand le plafond de trois est atteint."""
    if len(salles) >= 3:
        raise QuotaDepasse(
            f"L'API compte déjà {len(salles)} salles, aucune de plus n'est acceptée."
        )


def verifier_disponibilite(
    nom: str, supprimees: dict[str, date], maintenant: date
) -> None:
    """Refuse un nom libéré depuis moins de trente jours."""
    normalise = nom.strip().casefold()
    for libere, liberation in supprimees.items():
        if libere.strip().casefold() != normalise:
            continue
        if maintenant - liberation < timedelta(days=30):
            raise NomIndisponible(
                f"Le nom {nom.strip()} a été libéré le {liberation:%d/%m/%Y} "
                f"et reste bloqué 30 jours."
            )


def verifier_nom_proche(nom: str, salles: dict[int, SalleRead]) -> None:
    """Refuse un nom qui ne diffère d'un nom connu que par la casse ou les espaces."""
    normalise = nom.strip().casefold()
    for salle in salles.values():
        if salle.nom.strip().casefold() == normalise:
            raise NomProche(f"Une salle porte déjà un nom équivalent : {salle.nom}.")
```

Le tableau attendu.

| Règle | Exception | Code | Statut | Message rendu |
| --- | --- | --- | --- | --- |
| plafond de trois salles | `QuotaDepasse` | `quota_depasse` | 409 | L'API compte déjà 3 salles, aucune de plus n'est acceptée. |
| nom libéré depuis moins de trente jours | `NomIndisponible` | `nom_indisponible` | 409 | Le nom D406 a été libéré le 05/01/2027 et reste bloqué 30 jours. |
| nom équivalent | `NomProche` | `nom_proche` | 409 | Une salle porte déjà un nom équivalent : A101. |

Rien à ajouter au gestionnaire : il est enregistré sur `ErreurMetier`, donc il attrape les trois nouvelles sous-classes sans modification. C'est le bénéfice de la classe de base, et c'est ce qui rend le mécanisme supportable quand l'API comptera vingt règles.

Deux détails de conception, qui comptent autant que le résultat.

- Chaque vérification reçoit l'état dont elle a besoin en paramètre, plutôt que de lire la variable globale. `verifier_disponibilite` reçoit `maintenant` au lieu d'appeler `date.today()` : une règle qui lit l'horloge elle-même n'est pas testable de façon fiable.
- La fenêtre de trente jours se compare avec `timedelta(days=30)`. Un nom libéré il y a exactement trente jours n'est plus refusé, puisque la comparaison est stricte ; c'est un choix, et il s'écrit ici plutôt que dans six mois.

Le contrôle "Amphi", lui, relève de Pydantic : il ne compare que `nom` et `capacite`, deux valeurs du corps reçu, sans consulter aucun état. Il s'écrit dans `SalleCreate`.

```python
    # dans SalleCreate, à la suite des deux champs
    @model_validator(mode="after")
    def amphi_assez_grande(self) -> "SalleCreate":
        if self.nom.startswith("Amphi") and self.capacite < 50:
            raise ValueError("une salle Amphi accueille au moins 50 places")
        return self
```

`model_validator` s'importe depuis `pydantic`. Mesuré sur `{"nom": "Amphi Sud", "capacite": 30}`, le refus part en 422 avec `"msg": "Value error, une salle Amphi accueille au moins 50 places"` et une `loc` réduite à `["body"]` : le défaut ne tient à aucun champ isolé, il tient à leur combinaison, et le gestionnaire du chapitre le nomme `corps`.

</details>

### Exercice 16 - Trier six erreurs

Pour chacune des six situations, donnez le statut rendu, la famille (validation, métier, absence, bug) et qui décide. Si un statut vous paraît faux, dites ce qu'il faudrait changer dans le code. L'état de départ est celui-ci : A101, B204 et C305 sont enregistrées, et les routes sont celles du chapitre.

1. `POST /salles` avec `{"nom": "D406", "capacite": 0}`.
2. `POST /salles` avec `{"nom": "", "capacite": 6}`.
3. `POST /salles` avec `{"nom": "B204", "capacite": 20}`.
4. `POST /salles` avec `{"nom": "E507", "places": 10}`.
5. `POST /salles` avec `{"nom": "B204 ", "capacite": 18}`, l'espace final comprise.
6. `GET /salles` dont le code lit `SALLES[1].capacite` pour un magasin vide.

<details>
<summary>Corrigé - Exercice 16</summary>

| Cas | Statut | Famille | Qui décide | Ce qui se passe exactement |
| --- | --- | --- | --- | --- |
| 1 | 422 | validation | Pydantic | `greater_than_equal` sur `capacite` |
| 2 | 422 | validation | Pydantic | `string_too_short` sur `nom` |
| 3 | 409 | métier | le domaine | `salle_deja_connue` |
| 4 | 422 | validation | Pydantic | `capacite` manquant, `Field required` |
| 5 | 201 | métier | le domaine | la salle est créée : la règle compare au caractère près |
| 6 | 500 | bug | le serveur | `KeyError`, trace côté serveur |

Le cas 4 mérite un arrêt, parce qu'il est le plus trompeur. La requête ne produit pas d'erreur sur `places` : Pydantic ignore un champ qu'il ne connaît pas, et refuse sur `capacite` manquant, avec `Field required`. Un client qui croit envoyer une capacité de 10 reçoit donc un message sur un autre champ que le sien, et rien ne lui dit que son vocabulaire est faux.

Si vous préférez un refus explicite, Pydantic sait interdire les champs inconnus : `model_config = ConfigDict(extra="forbid")` ajoute alors une erreur `extra_forbidden` sur `places`. Mesure faite, les deux erreurs sortent ensemble, `capacite` manquant et `places` refusé. À réserver aux contrats fermés, car un client qui ajoute un champ verra sa requête refusée en bloc.

Le cas 5 est celui qui apprend le plus, et il ne produit aucune erreur. Le corps est valide, le nom est libre au sens du contrôle écrit à la section II, et la réponse est un 201 : l'API enregistre deux salles dont les noms ne diffèrent que par une espace. La règle existe, elle est simplement incomplète. Deux corrections possibles, et il faut en choisir une plutôt que les empiler : normaliser avant de comparer, avec `strip()` et `casefold()`, comme le fait le corrigé de l'exercice précédent ; ou déplacer la garantie dans la base, par une contrainte d'unicité posée sur une colonne normalisée. La première suffit à ce stade, la seconde est la seule qui tienne face à deux processus.

Le cas 6 est un défaut, pas un cas limite. Une route qui liste une collection n'a aucune raison de lire une clé précise : elle parcourt `SALLES.values()` et rend une liste vide, ce qui est une réponse parfaitement valide pour une collection vide. Un 500 sur l'un des cas 1 à 4 est également un défaut du code, jamais un comportement acceptable.

</details>

---

[← Chapitre précédent](07-crud-et-codes-http.md) · [Sommaire](Readme.md) · [Chapitre suivant →](09-configuration-structure-projet.md)
