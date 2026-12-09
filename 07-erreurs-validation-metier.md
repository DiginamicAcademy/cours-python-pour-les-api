[← Chapitre précédent](06-crud-et-codes-http.md) · [Sommaire](Readme.md) · [Chapitre suivant →](08-modelisation-relationnelle.md)

# 07 - Erreurs, exceptions et validation métier

## Objectifs

Une interface de programmation applicative (API) qui ne sait dire que oui n'est pas finie. Votre API accepte, lit, modifie et supprime ; il lui reste le geste qui décide de sa tenue en production : refuser. Un refus se juge sur trois choses, le code de statut envoyé, le message rendu au client et la trace gardée côté serveur.

Ce chapitre sépare les deux familles d'erreurs, celle que Pydantic produit seul et celle que votre domaine décide, puis leur donne la même forme. Nous repartons de l'API de réservation du chapitre 06 : ses salles, ses créneaux, son stockage en mémoire.

À l'issue de ce chapitre, vous serez capable de :

- distinguer une erreur de validation d'une erreur métier, et dire qui décide de chacune ;
- écrire une exception métier qui porte son code et son message ;
- enregistrer un gestionnaire d'exceptions et lui faire rendre un corps stable ;
- journaliser un refus sans exposer les données du client ;
- refuser une erreur inattendue sans la transformer en 500 trompeur.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Erreur de validation et erreur métier](#07-i-erreur-de-validation-et-erreur-métier)
- [II. Exceptions métier dédiées](#07-ii-exceptions-métier-dédiées)
- [III. Gestionnaires d'exceptions](#07-iii-gestionnaires-dexceptions)
- [IV. Corps d'erreur stable et non bavard](#07-iv-corps-derreur-stable-et-non-bavard)
- [V. Journalisation minimale côté serveur](#07-v-journalisation-minimale-côté-serveur)
- [VI. Ne pas transformer toute erreur en 500](#07-vi-ne-pas-transformer-toute-erreur-en-500)
- [Exercices](#07-exercices)

<a id="07-i-erreur-de-validation-et-erreur-métier"></a>

## I. Erreur de validation et erreur métier

Une requête peut échouer de deux façons qui n'ont rien en commun, et c'est le code de statut qui apprend au client laquelle des deux. Le protocole de transfert hypertexte (HTTP, *HyperText Transfer Protocol*) réserve le 422 à un contenu dont la syntaxe est correcte mais dont le serveur ne peut pas traiter les instructions, et le 409 à un conflit avec l'état actuel de la ressource. FastAPI emploie le premier pour un corps que le schéma refuse. C'est le second que votre domaine emploiera.

Le contrat de réservation du parcours suffit à montrer les deux.

```python
class ReservationCreate(BaseModel):
    """Corps attendu pour réserver un créneau."""

    creneau_id: int
    demandeur: str = Field(min_length=1, max_length=80)
    effectif: int = Field(ge=1)
```

Un effectif à 0 ne sort jamais de Pydantic. Le client reçoit ce document, sans que vous ayez écrit une ligne de traitement :

```json
{
  "detail": [
    {
      "type": "greater_than_equal",
      "loc": ["body", "effectif"],
      "msg": "Input should be greater than or equal to 1",
      "input": 0,
      "ctx": {"ge": 1}
    }
  ]
}
```

Quatre clés y disent la même chose à quatre lecteurs : `type` pour un programme, `loc` pour retrouver le champ, `msg` pour l'humain, `input` pour la valeur reçue. Aucune ne connaît votre métier. Notez aussi la langue : ces messages viennent de Pydantic, pas de vous.

Une règle qui ne dépend que du corps reçu a sa place dans le schéma, même quand elle ressemble à du métier. La fin d'un créneau doit suivre son début : c'est le modèle qui le porte. Vous ajoutez donc ce validateur à celui du chapitre 06, sans en changer les trois champs.

```python
    # dans CreneauCreate, chapitre 06, à la suite des trois champs
    @model_validator(mode="after")
    def fin_apres_debut(self) -> "CreneauCreate":
        if self.fin <= self.debut:
            raise ValueError("la fin doit être postérieure au début")
        return self
```

`model_validator` s'importe depuis `pydantic`. Le refus sort en 422, avec `"loc": ["body"]` : le défaut ne tient à aucun champ isolé, il tient à leur combinaison.

Cette règle a une limite, et elle tient à ce que le schéma peut voir. `CreneauPatch` ne reçoit qu'une partie des champs : avec `fin` seule, il n'a rien à comparer, et le contrôle ne peut pas vivre dans le modèle. Il vit dans la route, qui lit le créneau stocké avant d'appliquer la modification. Le schéma protège le corps complet, le domaine protège l'objet qui existe déjà.

Le domaine, lui, décide sur un état qu'il est seul à connaître. Deux demandes identiques peuvent recevoir deux réponses différentes selon ce qui est déjà enregistré. Un effectif de 13 est accepté dans une salle de 30 places et refusé dans une salle de 12. Pydantic ne peut pas trancher, il ne voit pas les salles.

| Qui décide | Ce qu'il regarde | Code | Exemple dans ce chapitre |
| --- | --- | --- | --- |
| Pydantic | la forme du corps reçu | 422 | effectif à 0, fin avant début, demandeur numérique |
| votre domaine | l'état enregistré | 409 | créneau déjà réservé, salle trop petite, annulation trop tard |
| le serveur | une exception non prévue | 500 | une clé absente dans un dictionnaire |

Deux conséquences pratiques.

- Une requête bien formée n'est pas un 400. Le 400 dit que la syntaxe du message est illisible, pas que la demande est refusée.
- Une règle de gestion ne s'écrit pas en 422 par commodité. La définition du 422 ajoute que réémettre la même requête sans la modifier échouera de la même manière : le 422 dit au client "corrige ton envoi". Si le refus venait en réalité de votre stock, le client corrigera une demande qui n'avait rien de faux, et se heurtera au même refus.

Les définitions de ces deux codes sont dans la RFC 9110 (*Request for Comments*, le nom des documents de normalisation de l'Internet Engineering Task Force, l'IETF), <https://www.rfc-editor.org/rfc/rfc9110>.

<a id="07-ii-exceptions-métier-dédiées"></a>

## II. Exceptions métier dédiées

La tentation est de lever `HTTPException` partout, comme au chapitre 06. Cela fonctionne, et cela coûte cher à mesure que le domaine grossit : la fonction de vérification importe FastAPI, elle connaît le transport, et le même refus recopié à trois endroits finit par partir avec trois statuts différents.

Une exception métier est une exception ordinaire qui porte deux informations : un code métier, stable et lisible par un programme, et un message, écrit pour un humain. Le statut s'y ajoute, une seule fois, sur la classe de base.

```python
class ErreurMetier(Exception):
    """Refus décidé par une règle de gestion, pas par la forme de la requête."""

    statut = 409
    code = "erreur_metier"

    def __init__(self, message: str) -> None:
        super().__init__(message)
        self.message = message


class CreneauIndisponible(ErreurMetier):
    code = "creneau_indisponible"


class CapaciteDepassee(ErreurMetier):
    code = "capacite_depassee"


class AnnulationTardive(ErreurMetier):
    code = "annulation_tardive"
```

Les trois sous-classes ne déclarent que leur code. C'est ce qui rend le mécanisme tenable : le statut est décidé une fois, le code est lisible dans la liste des règles, et le message est écrit là où le fait est constaté.

Les vérifications lisent deux magasins : ceux du chapitre 06, et un second, propre à ce chapitre, qui reçoit les réservations.

```python
RESERVATIONS: dict[int, dict] = {}
```

Viennent les vérifications. Elles prennent l'état en paramètre, ne rendent rien et lèvent quand la règle s'oppose à la demande.

```python
def verifier_creneau_libre(creneau: CreneauRead) -> None:
    """Refuse un créneau qui porte déjà une réservation."""
    for resa in RESERVATIONS.values():
        if resa["creneau_id"] == creneau.id:
            raise CreneauIndisponible(
                f"Le créneau du {creneau.debut:%d/%m/%Y} de "
                f"{creneau.debut:%H:%M} à {creneau.fin:%H:%M} est déjà réservé."
            )


def verifier_capacite(creneau: CreneauRead, effectif: int) -> None:
    """Refuse un effectif supérieur à la capacité de la salle du créneau."""
    salle = SALLES[creneau.salle_id]
    if effectif > salle.capacite:
        raise CapaciteDepassee(
            f"La salle {salle.nom} accueille {salle.capacite} personnes au "
            f"maximum, {effectif} demandées."
        )


def verifier_annulation(resa: dict) -> None:
    """Refuse l'annulation d'une réservation dont le créneau a commencé."""
    creneau = CRENEAUX[resa["creneau_id"]]
    if creneau.debut <= datetime.now():
        raise AnnulationTardive(
            "Une réservation dont le créneau a commencé ne peut plus être annulée."
        )
```

Une règle d'accès vaut pour tout le chapitre : `CRENEAUX` et `SALLES` contiennent des objets Pydantic, on les lit donc par attribut (`creneau.debut`, `salle.capacite`) ; `RESERVATIONS` contient des dictionnaires, on le lit par indice (`resa["creneau_id"]`). Les deux formes ne se mélangent pas.

Reste à les appeler depuis les routes, dans l'ordre où un client les rencontre. L'absence d'abord : un créneau inconnu garde son 404 et reste une `HTTPException`, car aucun client ne doit confondre "ce créneau n'existe pas" avec "ce créneau refuse votre demande". Les règles ensuite.

```python
@app.post("/reservations", status_code=201)
def creer_reservation(corps: ReservationCreate) -> dict:
    """Réserve un créneau, si les règles de gestion l'autorisent."""
    creneau = CRENEAUX.get(corps.creneau_id)
    if creneau is None:
        raise HTTPException(
            status_code=404, detail=f"Le créneau {corps.creneau_id} est inconnu."
        )
    verifier_creneau_libre(creneau)
    verifier_capacite(creneau, corps.effectif)
    resa_id = max(RESERVATIONS, default=0) + 1
    RESERVATIONS[resa_id] = {
        "id": resa_id,
        "creneau_id": creneau.id,
        "demandeur": corps.demandeur,
        "effectif": corps.effectif,
    }
    return RESERVATIONS[resa_id]


@app.delete("/reservations/{resa_id}", status_code=204)
def annuler_reservation(resa_id: int) -> Response:
    """Annule une réservation encore annulable."""
    resa = RESERVATIONS.get(resa_id)
    if resa is None:
        raise HTTPException(
            status_code=404, detail=f"La réservation {resa_id} est inconnue."
        )
    verifier_annulation(resa)
    del RESERVATIONS[resa_id]
    return Response(status_code=204)
```

En l'état, ces exceptions ne sont attrapées par personne. Le client ne reçoit ni 409, ni code, ni message : il reçoit un 500 `Internal Server Error`. C'est le sujet de la section suivante.

Un mot sur le code de référence du parcours. Un projet antérieur range ses erreurs autrement : une classe `AppException(status_code, detail)` et six sous-classes, dont une pour l'absence, une pour le conflit et une pour une limitation de débit. Le principe est le même, trois détails diffèrent et méritent d'être repérés à la lecture. Le statut y est passé à chaque levée plutôt que déclaré une fois sur la classe. Le message par défaut y est en anglais et recopié dans chaque sous-classe. Et les erreurs d'authentification y figurent alors qu'aucune route de ce parcours n'en a besoin avant le module de sécurité.

<a id="07-iii-gestionnaires-dexceptions"></a>

## III. Gestionnaires d'exceptions

FastAPI laisse enregistrer une fonction qui traite une classe d'exception à la place du comportement par défaut.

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

- Le décorateur porte sur la classe de base `ErreurMetier`. Un seul gestionnaire suffit donc pour les trois règles, et pour celles que vous ajouterez : les sous-classes en héritent. Vérifié en exécutant les trois refus, qui rendent chacun leur propre code.
- La fonction est `async`, et sa signature prend deux paramètres : la requête et l'exception. Les deux sont imposés, même quand l'un ne sert pas encore.
- Le statut vient de `exc.statut`, jamais d'une valeur écrite dans la route. Une règle qui devrait rendre un autre statut le déclare dans sa sous-classe, à un seul endroit.

Les trois refus sortent maintenant ainsi.

```json
{
  "code": "creneau_indisponible",
  "message": "Le créneau du 12/01/2027 de 09:00 à 10:00 est déjà réservé."
}
```

```json
{
  "code": "capacite_depassee",
  "message": "La salle A101 accueille 12 personnes au maximum, 13 demandées."
}
```

```json
{
  "code": "annulation_tardive",
  "message": "Une réservation dont le créneau a commencé ne peut plus être annulée."
}
```

Ce que le gestionnaire remplace n'est pas anodin. Sans lui, mesuré sur le refus de capacité, le client recevait `500 Internal Server Error` en texte brut : ni code, ni message, et aucun moyen de distinguer une règle de gestion d'une panne du serveur.

Les exemples de ce chapitre complètent le module du chapitre 06. Trois autres symboles s'y ajoutent : `Request` (depuis `fastapi`), `JSONResponse` (depuis `fastapi.responses`) et `RequestValidationError` (depuis `fastapi.exceptions`).

Une précision de vocabulaire : le gestionnaire d'exceptions ne remplace pas le contrôle. La règle est vérifiée avant la levée ; le gestionnaire ne fait que traduire une décision déjà prise en réponse HTTP.

<a id="07-iv-corps-derreur-stable-et-non-bavard"></a>

## IV. Corps d'erreur stable et non bavard

Vous avez désormais deux formes de corps d'erreur : `detail` pour le 422 de Pydantic, `code` et `message` pour vos 409. Un client qui doit brancher sur la forme du document écrit un code fragile, et le jour où l'une des deux change, il casse.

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

Le même envoi fautif rend maintenant ceci.

```json
{
  "code": "validation",
  "message": "Le corps de la requête ne respecte pas le contrat.",
  "details": [
    {"champ": "effectif", "message": "Input should be greater than or equal to 1"}
  ]
}
```

Un défaut de modèle, qui ne tient à aucun champ, prend le nom `corps` :

```json
{
  "code": "validation",
  "message": "Le corps de la requête ne respecte pas le contrat.",
  "details": [
    {"champ": "corps", "message": "Value error, la fin doit être postérieure au début"}
  ]
}
```

Et un corps vide produit une entrée par champ manquant, pas une seule. C'est le cas d'un objet `{}` :

```json
{
  "code": "validation",
  "message": "Le corps de la requête ne respecte pas le contrat.",
  "details": [
    {"champ": "creneau_id", "message": "Field required"},
    {"champ": "demandeur", "message": "Field required"},
    {"champ": "effectif", "message": "Field required"}
  ]
}
```

Un corps absent n'est pas un corps vide. Quand la requête n'envoie aucun corps, `loc` ne porte que `body` : `champ_fautif` ne trouve aucun segment à joindre et rend `corps`. Une seule entrée, et c'est ce que produit un `curl -X POST` sans `-d`.

```json
{
  "code": "validation",
  "message": "Le corps de la requête ne respecte pas le contrat.",
  "details": [
    {"champ": "corps", "message": "Field required"}
  ]
}
```

La règle de forme tient en une phrase : `code` et `message` pour un refus de contenu ou de règle, `details` en plus quand plusieurs champs peuvent être en cause. Le 404 d'absence garde `detail`, pour la raison donnée à la section II : aucun client ne doit confondre "ce créneau n'existe pas" avec "ce créneau refuse votre demande". Le client lit `code` pour brancher, `message` pour afficher ou journaliser, `details` pour désigner les champs dans son formulaire.

Ce que cette réduction jette, et pourquoi.

- `input` recopie la valeur reçue, et pour une erreur de modèle, le corps entier. Rien ne justifie de renvoyer au client des données qu'il vient d'envoyer, ni de gonfler la réponse.
- `ctx` porte le contexte de la règle. Sur le défaut de modèle, il s'écrit `"ctx": {"error": {}}` : un objet vide, sans information exploitable.
- `type` est utile à un client qui branche finement, et sans intérêt pour les autres. Si votre contrat publie le `type`, gardez-le et documentez-le ; sinon, ne le publiez pas à moitié.

Ce qu'un corps d'erreur ne contient jamais : une trace d'exécution, un message du moteur de base de données, un nom de table, un nom de champ interne, un jeton. Ces éléments renseignent un attaquant et n'aident pas un client.

Dernier point de tenue : ces messages sont écrits en français dans ce cours. Une API publique les centralise dans un seul module et les traduit selon l'en-tête de langue de la requête ; ce sera un module de plus dans l'arborescence du chapitre 11.

<a id="07-v-journalisation-minimale-côté-serveur"></a>

## V. Journalisation minimale côté serveur

Le client a reçu son message, vous n'en savez rien. Une ligne de journal par refus suffit à rendre l'événement visible, et elle s'écrit dans le gestionnaire, à l'endroit où le refus est déjà traduit. Le module importe `logging` pour cela.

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

Une première réservation sur un créneau libre passe sans rien écrire. La seconde, refusée, produit exactement cette ligne, sur la sortie d'erreur du terminal du serveur.

```text
POST /reservations -> 409 creneau_indisponible
```

Ni le niveau, ni le nom du journal n'y figurent, et ce n'est pas un oubli de votre code. Uvicorn ne configure que ses propres journaux : celui de l'application n'hérite d'aucun formateur, et c'est le gestionnaire de dernier recours de `logging` qui écrit le message seul sur la sortie d'erreur. Le niveau et le nom apparaissent dès que la journalisation est configurée, par exemple par un `logging.basicConfig(level=logging.WARNING)` au démarrage de l'application :

```text
WARNING:reservation:POST /reservations -> 409 creneau_indisponible
```

Quatre éléments, dans les deux cas, et chacun a sa raison d'être là : la méthode et le chemin disent quelle route a été appelée, le statut et le code disent ce qui a été décidé. Chaque refus laisse ainsi exactement une ligne, qui se compte, se filtre et se cherche.

Ce qui n'y figure pas compte autant.

- Le corps de la requête, qui porte le nom du demandeur. Un journal se conserve, s'exporte et se lit par des gens qui n'ont pas à connaître vos clients.
- Le message rendu au client, qui répète le code et double la taille de chaque ligne.
- Les en-têtes, dont l'en-tête d'authentification quand il existera.

Sur le niveau, `warning` se justifie : un refus n'est pas un événement normal. En `info`, il se noierait dans le bruit d'un serveur en fonctionnement, et personne ne verrait qu'une règle refuse anormalement souvent.

Reste la question des erreurs inattendues. Il n'y a rien à écrire pour elles, et c'est volontaire : une exception non prévue sort de l'application, le serveur qui l'exécute écrit sa trace, et le client reçoit un 500. Pour le constater, lancez l'application avec `uvicorn`, provoquez une erreur dans une route, et regardez le terminal du serveur : la trace y est, avec le fichier et la ligne. Votre code n'a rien ajouté, et c'est le comportement souhaitable.

<a id="07-vi-ne-pas-transformer-toute-erreur-en-500"></a>

## VI. Ne pas transformer toute erreur en 500

Le réflexe du `try` autour de la route entière produit exactement le défaut que les sections précédentes ont corrigé.

```python
@app.post("/reservations", status_code=201)
def creer_reservation(corps: ReservationCreate) -> dict:
    try:
        creneau = CRENEAUX[corps.creneau_id]
        verifier_creneau_libre(creneau)
        verifier_capacite(creneau, corps.effectif)
    except Exception:
        return JSONResponse(
            status_code=500,
            content={"code": "erreur_interne", "message": "Une erreur est survenue."},
        )
    return {"recu": corps.creneau_id}
```

Mesuré : la même demande qu'à la section III, 13 personnes dans la salle de 12 places, rend ici 500 au lieu de 409. Le refus légitime a été attrapé par un `except Exception` qui ne savait pas ce qu'il attrapait. Le client reçoit l'information la plus fausse possible : il apprend que le serveur a échoué, alors que le serveur a parfaitement fonctionné et a même pris la bonne décision.

Deux dégâts collatéraux, moins visibles.

- Le code et le message de la règle sont perdus. Ni le client ni le journal ne savent quelle règle a refusé, et le support n'a rien à se mettre sous la dent.
- Les vraies pannes deviennent indiscernables des refus. Un serveur dont tout sort en 500 ne se surveille plus : il n'y a plus de signal.

La variante inverse existe, et elle est pire. Une route qui rend toujours 200 avec `{"ok": false}` dans le corps ne ment pas moins : elle dit au client que tout s'est bien passé, donc aucun de ses traitements d'erreur ne se déclenche, et la supervision compte un succès. Le statut est une information machine ; le corps est une information humaine ; on ne remplace pas l'une par l'autre.

Ce qu'il faut faire à la place tient en une règle : n'attrapez que ce que vous savez traduire.

- Le refus métier déjà codé remonte jusqu'au gestionnaire de la section III. Il n'a pas besoin d'être attrapé sur place.
- Une contrainte violée par la base se traduit, elle, à un seul endroit. Avec SQLModel, aux chapitres 09 et 10, c'est `IntegrityError` qui joue ce rôle : elle signale qu'une contrainte SQL a été violée, et se convertit en 409 au même point du code.
- Tout le reste remonte. Un `KeyError`, un `AttributeError`, un appel à un service absent sont des défauts de votre code, et le 500 est le code honnête : il dit "j'ai échoué", ce qui est exactement ce qui vient de se passer, et la trace reste entière pour la correction.

| Situation | Ce que rend le `except Exception` | Ce que doit rendre le code juste |
| --- | --- | --- |
| salle trop petite | 500 | 409 `capacite_depassee` |
| créneau déjà réservé | 500 | 409 `creneau_indisponible` |
| créneau inconnu | 500 | 404 avec le détail de l'absence |
| clé absente dans le code | 500 | 500, avec la trace côté serveur |

La dernière ligne du tableau n'est pas une coquille : le 500 y est correct. Ce qui ne l'est pas, c'est de l'obtenir pour les trois premières.

<a id="07-exercices"></a>

## Exercices

### Exercice 15 - Trois règles métier avec leur exception

Votre API de réservation garde ses salles et ses créneaux en mémoire. Pour cet exercice, les salles du chapitre 06 portent en plus une date de fin de travaux, les réservations d'un demandeur sont consultables, et l'heure courante est le 12 janvier 2027 à 08:00.

```python
class SalleEnTravaux(Salle):
    """Salle du chapitre 06, plus la date de fin de ses travaux."""

    fermee_jusqua: datetime | None = None


SALLES: dict[int, SalleEnTravaux] = {
    1: SalleEnTravaux(id=1, nom="A101", capacite=12, fermee_jusqua=datetime(2027, 1, 15)),
    2: SalleEnTravaux(id=2, nom="B204", capacite=20),
}
```

Le demandeur Camille Dupont a déjà deux réservations le 12 janvier 2027, l'une à 09:00, l'autre à 14:00. Un créneau visé commence à 09:00 le 12 janvier 2027, dans la salle A101.

Ajoutez trois règles de gestion :

1. une salle fermée n'accepte aucune réservation avant la fin de ses travaux ;
2. un demandeur ne peut pas dépasser deux réservations sur une même journée ;
3. un créneau ne peut pas être réservé moins de deux heures avant son début.

Pour chacune, donnez le nom de l'exception, son `code` en minuscules avec des soulignés, le statut qu'elle rend et le message exact qui doit sortir pour les données ci-dessus. Précisez aussi ce qu'il faut ajouter, ou non, au gestionnaire d'exceptions du chapitre.

Question suivante, à traiter sans code : le contrôle "un créneau dure au plus quatre heures" relève-t-il du schéma Pydantic ou du domaine ? Justifiez en une phrase.

<details>
<summary>Corrigé - Exercice 15</summary>

Les trois règles dépendent d'un état enregistré : la date de fermeture de la salle, l'historique du demandeur, l'heure qu'il est. Elles vont donc au domaine, en 409.

```python
class SalleFermee(ErreurMetier):
    code = "salle_fermee"


class QuotaDepasse(ErreurMetier):
    code = "quota_depasse"


class DelaiInsuffisant(ErreurMetier):
    code = "delai_insuffisant"


def verifier_ouverture(salle: SalleEnTravaux, debut: datetime) -> None:
    """Refuse un créneau qui commence pendant la fermeture de la salle."""
    fermeture = salle.fermee_jusqua
    if fermeture is not None and debut < fermeture:
        raise SalleFermee(
            f"La salle {salle.nom} est fermée jusqu'au {fermeture:%d/%m/%Y}."
        )


def verifier_quota(deja: list[datetime], debut: datetime) -> None:
    """Refuse plus de deux réservations d'un demandeur sur une même journée."""
    meme_jour = [quand for quand in deja if quand.date() == debut.date()]
    if len(meme_jour) >= 2:
        raise QuotaDepasse(f"Ce demandeur a déjà 2 réservations le {debut:%d/%m/%Y}.")


def verifier_delai(debut: datetime, maintenant: datetime) -> None:
    """Refuse une réservation demandée moins de deux heures avant le créneau."""
    if debut - maintenant < timedelta(hours=2):
        raise DelaiInsuffisant("Un créneau se réserve au moins 2 heures à l'avance.")
```

Le tableau attendu.

| Règle | Exception | Code | Statut | Message rendu |
| --- | --- | --- | --- | --- |
| salle fermée | `SalleFermee` | `salle_fermee` | 409 | La salle A101 est fermée jusqu'au 15/01/2027. |
| quota journalier | `QuotaDepasse` | `quota_depasse` | 409 | Ce demandeur a déjà 2 réservations le 12/01/2027. |
| délai avant créneau | `DelaiInsuffisant` | `delai_insuffisant` | 409 | Un créneau se réserve au moins 2 heures à l'avance. |

Rien à ajouter au gestionnaire : il est enregistré sur `ErreurMetier`, donc il attrape les trois nouvelles sous-classes sans modification. C'est le bénéfice de la classe de base, et c'est ce qui rend le mécanisme supportable quand l'API comptera vingt règles.

Deux détails de conception, qui comptent autant que le résultat.

- `verifier_delai` reçoit `maintenant` en paramètre au lieu d'appeler `datetime.now()` à l'intérieur. Le chapitre 12 testera ce refus sans attendre la vraie heure : une règle qui lit l'horloge elle-même n'est pas testable de façon fiable.
- `verifier_quota` reçoit la liste des dates déjà réservées, pas la structure entière. La règle ne connaît ainsi que ce dont elle a besoin, et se relit seule.

Le contrôle de durée maximale, lui, relève de Pydantic : il ne compare que `debut` et `fin`, deux valeurs du corps reçu, sans consulter aucun état. Il s'écrit dans `CreneauCreate`, à la suite de la règle sur l'ordre des bornes.

```python
    # dans CreneauCreate, après fin_apres_debut
    @model_validator(mode="after")
    def duree_maximale(self) -> "CreneauCreate":
        if self.fin - self.debut > timedelta(hours=4):
            raise ValueError("un créneau dure au plus quatre heures")
        return self
```

Le corrigé suppose les imports `from datetime import datetime, timedelta` en tête du module.

</details>

### Exercice 16 - Trier six erreurs

Pour chacune des six situations, donnez le statut rendu, la famille (validation, métier, absence, bug) et qui décide. Si un statut vous paraît faux, dites ce qu'il faudrait changer dans le code.

1. `POST /reservations` avec `"effectif": 0`.
2. `POST /creneaux` avec `salle_id`, `debut` et `fin`, les deux bornes à la même heure.
3. `POST /reservations` sur un créneau qui porte déjà une réservation.
4. `DELETE /reservations/57` alors que la réservation 57 n'existe pas.
5. `POST /reservations` avec `"participants": 8` au lieu d'`"effectif": 8`.
6. `GET /creneaux/77/salle` alors que le créneau 77 n'existe pas, la route lisant `CRENEAUX[77]`.

<details>
<summary>Corrigé - Exercice 16</summary>

| Cas | Statut | Famille | Qui décide | Ce qui se passe exactement |
| --- | --- | --- | --- | --- |
| 1 | 422 | validation | Pydantic | `greater_than_equal` sur `effectif` |
| 2 | 422 | validation | Pydantic | `value_error` sur le corps, sans champ désigné |
| 3 | 409 | métier | le domaine | `creneau_indisponible` |
| 4 | 404 | absence | la route | `HTTPException`, avec le détail de l'absence |
| 5 | 422 | validation | Pydantic | `effectif` manquant |
| 6 | 500 | bug | le serveur | `KeyError`, trace côté serveur |

Le cas 5 mérite un arrêt, parce qu'il est le plus trompeur. La requête ne produit pas d'erreur sur `participants` : Pydantic ignore un champ qu'il ne connaît pas, et refuse sur `effectif` manquant, avec `Field required`. Un client qui croit envoyer un effectif de 8 reçoit donc un message sur un autre champ que le sien, et rien ne lui dit que son vocabulaire est faux.

Si vous préférez un refus explicite, Pydantic sait interdire les champs inconnus : `model_config = ConfigDict(extra="forbid")` ajoute alors une erreur `extra_forbidden` sur `participants`. Mesure faite, les deux erreurs sortent ensemble, `effectif` manquant et `participants` refusé. À réserver aux contrats fermés, car un client qui ajoute un champ verra sa requête refusée en bloc.

Le cas 6 est un défaut, pas un cas limite. La route doit rendre un 404 : elle lit le dictionnaire avec `CRENEAUX.get(creneau_id)`, teste le `None` et lève une `HTTPException`, comme les deux routes de la section II. Un 500 sur l'un des cas 1 à 4 est également un défaut du code, jamais un comportement acceptable.

</details>

---

[← Chapitre précédent](06-crud-et-codes-http.md) · [Sommaire](Readme.md) · [Chapitre suivant →](08-modelisation-relationnelle.md)
