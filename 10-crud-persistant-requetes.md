[← Chapitre précédent](09-sqlmodel-tables-relations.md) · [Sommaire](Readme.md) · [Chapitre suivant →](11-configuration-structure-projet.md)

# 10 - CRUD persistant et requêtes

## Objectifs

Un CRUD (*Create, Read, Update, Delete*), c'est-à-dire la création, la lecture, la mise
à jour et la suppression d'une ligne, fonctionne en mémoire jusqu'au premier
redémarrage. Ce chapitre remplace le dictionnaire par une table, écrit ces quatre
opérations en SQLModel, puis traite ce qui distingue une vraie API d'une démonstration :
la ligne absente, la ligne en double, et la collection vide.

À l'issue de ce chapitre, vous serez capable de :

- remplacer un stockage en mémoire par des requêtes SQLModel ;
- écrire les quatre opérations CRUD dans une route FastAPI, avec la session injectée ;
- filtrer, trier et paginer une collection sans deviner combien de lignes existent ;
- distinguer une absence, un doublon et une erreur de validation, et choisir le code
  de statut qui va avec ;
- reconnaître une API SQLAlchemy historique dans du code existant, et écrire sa forme
  actuelle.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Remplacer le stockage mémoire](#10-i-remplacer-le-stockage-mémoire)
- [II. Créer et lire](#10-ii-créer-et-lire)
- [III. Modifier et supprimer](#10-iii-modifier-et-supprimer)
- [IV. Filtres, tri et pagination simple](#10-iv-filtres-tri-et-pagination-simple)
- [V. Gérer les doublons et les absences](#10-v-gérer-les-doublons-et-les-absences)
- [VI. Requêtes paramétrées et limites de l'ORM](#10-vi-requêtes-paramétrées-et-limites-de-lorm)
- [Exercices](#10-exercices)

<a id="10-i-remplacer-le-stockage-mémoire"></a>

## I. Remplacer le stockage mémoire

### A. Ce qu'un dictionnaire ne garantit pas

Un dictionnaire Python rend trois services : il garde les objets, il les retrouve par
une clé, il les rend dans l'ordre où ils sont arrivés. C'est assez pour écrire un
contrat d'API, et c'est tout ce qu'il fait.

Quatre choses lui manquent, et aucune ne se rattrape par du code applicatif.

- **La durée.** Au redémarrage, le contenu disparaît. Un `--reload` d'Uvicorn suffit à
  vider la base.
- **Le partage.** Deux processus, deux dictionnaires. Avec plusieurs workers, deux
  clients ne voient pas les mêmes données.
- **Les contraintes.** Un dictionnaire accepte deux réservations identiques de la même
  salle au même horaire. La règle métier n'existe que si quelqu'un pense à l'écrire, et
  elle n'est vérifiée qu'à l'endroit où il l'a écrite.
- **Les identifiants.** `prochain_id += 1` fonctionne tant qu'il n'y a qu'un seul
  écrivain.

Une table apporte ces quatre propriétés, et elle les apporte à la place du code plutôt
qu'en plus du code : c'est la base qui attribue l'identifiant, c'est elle qui refuse une
ligne qui viole une contrainte, et elle seule survit à un redémarrage.

### B. Le modèle de table

Le modèle de table est celui du chapitre précédent : une classe SQLModel avec
`table=True`, une clé primaire entière facultative, et les colonnes du domaine.

```python
# reservations.py
from datetime import datetime

from sqlalchemy import UniqueConstraint
from sqlmodel import Field, SQLModel


class ReservationBase(SQLModel):
    salle_id: int = Field(gt=0)
    debut: datetime
    duree_minutes: int = Field(gt=0, le=480)
    demandeur: str = Field(min_length=1, max_length=80)


class Reservation(ReservationBase, table=True):
    id: int | None = Field(default=None, primary_key=True)

    # Une salle ne peut pas être réservée deux fois au même instant.
    __table_args__ = (UniqueConstraint("salle_id", "debut", name="unique_salle_debut"),)
```

Quatre points de lecture.

- `id: int | None` avec `default=None` : `None` avant l'insertion, un entier après.
  C'est la base qui décide de la valeur, pas le code.
- `salle_id` est un identifiant, pas un nom de salle : les salles du chapitre 06 en
  portent un, de 1 à 3. L'entier est comparé tel quel, et rien dans cette table ne
  garantit encore qu'il désigne une salle existante ; le chapitre 11 en fait une clé
  étrangère.
- La contrainte d'unicité porte sur le couple `(salle_id, debut)`. Elle est déclarée
  dans `__table_args__`, et elle sera créée avec la table : ce n'est pas une politesse
  de rédaction, c'est une règle que SQLite fera respecter.
- `ReservationBase` porte les champs communs, et la table y ajoute la clé. Les schémas
  d'échange en héritent, ce qui évite de décrire deux fois le même domaine.

### C. Une session par requête

Une session est une unité de travail : elle ouvre une connexion, garde en mémoire les
objets chargés, et ferme à la fin. Elle ne se partage pas entre deux requêtes.

```python
# database.py
from collections.abc import Generator

from sqlmodel import Session, create_engine

engine = create_engine(
    "sqlite:///reservations.db",
    connect_args={"check_same_thread": False},
)


def get_session() -> Generator[Session, None, None]:
    """Ouvre une session pour une requête, et la referme quoi qu'il arrive."""
    with Session(engine) as session:
        yield session
```

`check_same_thread=False` est propre à SQLite : FastAPI exécute une route ordinaire dans
un fil d'exécution différent de celui qui a ouvert la connexion, et SQLite refuse ce
transfert par défaut. C'est un réglage propre au moteur, à ne recopier tel quel sur
aucun autre.

La dépendance déclare une session par requête, jamais une session globale : une session
partagée entre deux requêtes mélange deux transactions et finit par rendre des objets
incohérents.

Côté application, la table se crée une fois au démarrage.

```python
# main.py
from contextlib import asynccontextmanager

from fastapi import FastAPI
from sqlmodel import SQLModel

from database import engine

from reservations import Reservation  # noqa: F401  (déclare la table)


@asynccontextmanager
async def lifespan(app: FastAPI):
    SQLModel.metadata.create_all(engine)
    yield


app = FastAPI(lifespan=lifespan)
```

`create_all` crée les tables absentes et ne modifie pas les tables existantes : il ne
remplace pas une migration. En développement, sur un fichier SQLite qu'on peut
supprimer, c'est suffisant. Sur une base qui contient des données, une colonne
renommée ne sera pas renommée dans la table.

L'import de `Reservation` n'est pas décoratif : sans lui, la classe n'est pas chargée au
moment de l'appel, `SQLModel.metadata` l'ignore, et `create_all` ne crée rien.

### D. Les schémas d'échange

Le modèle de table décrit le stockage. Il ne décide pas de ce qui entre ni de ce qui
sort.

```python
# schemas.py
from datetime import datetime

from sqlmodel import Field, SQLModel


class ReservationCreate(SQLModel):
    salle_id: int = Field(gt=0)
    debut: datetime
    duree_minutes: int = Field(gt=0, le=480)
    demandeur: str = Field(min_length=1, max_length=80)


class ReservationRead(ReservationCreate):
    id: int


class ReservationPatch(SQLModel):
    salle_id: int | None = Field(default=None, gt=0)
    debut: datetime | None = None
    duree_minutes: int | None = Field(default=None, gt=0, le=480)
    demandeur: str | None = Field(default=None, min_length=1, max_length=80)
```

`ReservationCreate` ne porte pas d'identifiant : un `id` envoyé dans le corps est ignoré,
la valeur ne vient pas du client. `ReservationRead` impose un identifiant en sortie : une
ressource rendue sans identifiant ne serait pas rappelable. `ReservationPatch` rend tous
ses champs facultatifs, ce qui permet de distinguer un champ absent d'un champ fourni à
`null`.

<a id="10-ii-créer-et-lire"></a>

## II. Créer et lire

### A. Insérer une ligne

```python
# main.py
from typing import Annotated

from fastapi import Depends, FastAPI
from sqlmodel import Session

from database import get_session
from reservations import Reservation
from schemas import ReservationCreate, ReservationRead


@app.post("/reservations", response_model=ReservationRead, status_code=201)
def creer_reservation(
    donnees: ReservationCreate,
    session: Annotated[Session, Depends(get_session)],
) -> Reservation:
    """Crée une réservation et rend la ligne telle qu'elle est en base."""
    reservation = Reservation.model_validate(donnees)
    session.add(reservation)
    session.commit()
    session.refresh(reservation)
    return reservation
```

Le déroulé mérite d'être lu ligne à ligne, parce que chaque ligne a un rôle distinct.

1. `model_validate` fabrique un objet de table à partir du schéma validé. Les champs
   inconnus du client ont déjà été écartés par Pydantic.
2. `add` place l'objet dans la session. Rien n'est encore écrit.
3. `commit` écrit la transaction. C'est ici que la base attribue l'`id`, et c'est ici
   qu'une contrainte peut refuser la ligne.
4. `refresh` relit la ligne. Après un `commit`, les attributs de l'objet sont expirés :
   les lire déclenche de toute façon un `SELECT`, et `refresh` le fait explicitement,
   au lieu de le laisser arriver au milieu d'une sérialisation.

Le `201` n'est pas une décoration : il dit que la requête a créé quelque chose. Le corps
de la réponse contient la ressource créée, identifiant compris.

### B. Lire une collection

```python
# main.py
from sqlmodel import select


@app.get("/reservations", response_model=list[ReservationRead])
def lister_reservations(
    session: Annotated[Session, Depends(get_session)],
) -> list[Reservation]:
    """Rend toutes les réservations."""
    return list(session.exec(select(Reservation)).all())
```

`select()` construit la requête, `session.exec()` l'exécute, `.all()` rend la liste. Une
table vide rend une liste vide, avec un `200` : ce n'est pas une erreur, c'est une
collection sans élément. La section IV revient sur cette requête pour la filtrer, la
trier et la borner.

### C. Lire une ligne par sa clé

```python
@app.get("/reservations/{reservation_id}", response_model=ReservationRead)
def lire_reservation(
    reservation_id: int,
    session: Annotated[Session, Depends(get_session)],
) -> Reservation:
    """Rend une réservation par son identifiant, ou 404."""
    reservation = session.get(Reservation, reservation_id)
    if reservation is None:
        raise HTTPException(status_code=404, detail="Réservation inconnue")
    return reservation
```

`session.get()` prend la classe et la valeur de clé primaire, et rend `None` si la ligne
n'existe pas. C'est la lecture la plus directe, et celle qui doit remplacer
`query(...).get(...)` partout où vous la croiserez.

### D. `first`, `one`, `one_or_none` : choisir le bon

Ces trois méthodes s'appliquent au résultat d'une requête, pas à une clé primaire. Elles
ne se distinguent pas par leur confort, mais par ce qu'elles font d'un résultat
inattendu.

| Méthode | Aucun résultat | Un seul | Plusieurs |
| --- | --- | --- | --- |
| `.first()` | `None` | l'objet | le premier, sans erreur |
| `.one()` | lève `NoResultFound` | l'objet | lève `MultipleResultsFound` |
| `.one_or_none()` | `None` | l'objet | lève `MultipleResultsFound` |
| `.all()` | `[]` | une liste d'un élément | tous |

La règle de choix tient en une phrase : employez `.one()` quand plusieurs résultats
seraient un défaut de vos données, `.first()` quand vous voulez délibérément le premier
d'une liste ordonnée, et `.one_or_none()` quand l'unicité est une règle métier que vous
voulez voir signalée.

```python
# La réservation la plus proche dans une salle donnée
statement = (
    select(Reservation)
    .where(Reservation.salle_id == 1)
    .order_by(Reservation.debut)
)
prochaine = session.exec(statement).first()   # None si la salle n'a aucune réservation
```

Ici `.first()` est le bon choix : une salle sans réservation n'est pas une anomalie, et
l'absence se traduit par `None`, que l'appelant décide de rendre ou non.

<a id="10-iii-modifier-et-supprimer"></a>

## III. Modifier et supprimer

### A. Modifier une ligne

Un objet chargé dans une session est suivi : la session connaît son état d'origine et
son état courant. Modifier un attribut suffit donc à préparer un `UPDATE`, que le
`commit` exécute.

```python
@app.patch("/reservations/{reservation_id}", response_model=ReservationRead)
def modifier_reservation(
    reservation_id: int,
    donnees: ReservationPatch,
    session: Annotated[Session, Depends(get_session)],
) -> Reservation:
    """Applique les champs fournis, et seulement ceux-là."""
    reservation = session.get(Reservation, reservation_id)
    if reservation is None:
        raise HTTPException(status_code=404, detail="Réservation inconnue")

    for champ, valeur in donnees.model_dump(exclude_unset=True).items():
        setattr(reservation, champ, valeur)

    session.commit()
    session.refresh(reservation)
    return reservation
```

`exclude_unset=True` est le cœur du PATCH : il ne rend que les champs réellement
présents dans le corps reçu. Sans lui, un client qui n'envoie que `duree_minutes`
verrait les autres colonnes écrasées par les valeurs par défaut du schéma, c'est-à-dire
par du vide.

Deux remarques sur le geste.

- `session.add()` n'est pas nécessaire ici : l'objet est déjà suivi, puisqu'il a été
  chargé par cette même session. L'appeler n'est pas faux, mais il n'ajoute rien.
- Un objet construit à la main, hors session (par exemple `Reservation(id=3, ...)`),
  n'est pas suivi. `add()` est alors indispensable, et le `commit` fera un `UPDATE`
  parce que la clé primaire existe déjà.

### B. Supprimer une ligne

```python
@app.delete("/reservations/{reservation_id}", status_code=204)
def supprimer_reservation(
    reservation_id: int,
    session: Annotated[Session, Depends(get_session)],
) -> None:
    """Supprime une réservation existante."""
    reservation = session.get(Reservation, reservation_id)
    if reservation is None:
        raise HTTPException(status_code=404, detail="Réservation inconnue")

    session.delete(reservation)
    session.commit()
```

Une suppression réussie rend `204` et **aucun corps** : il n'y a rien à décrire. La
valeur de retour `None` n'est pas une coquetterie de typage, c'est ce qui empêche
FastAPI d'écrire `null` dans une réponse qui doit être vide.

Un `204` sur un identifiant déjà supprimé est un piège classique : le client ne saura
pas si sa première requête a abouti. Le `404` ci-dessus est le choix explicite de dire
la vérité sur l'état de la ressource, et il se discute : une API qui veut rendre DELETE
idempotent répond `204` dans les deux cas. Ce qui ne se discute pas, c'est de faire les
deux à moitié.

### C. Un contre-exemple à corriger

Voici un dépôt de code SQLAlchemy réel, réduit à ses méthodes de lecture et d'écriture.

```python
# api/repositories/client_repository.py, extrait
from sqlalchemy.orm import Session


class ClientRepository:
    def get_all_clients(self, db: Session):
        return list(db.query(Client).all())

    def get_client_by_id(self, db: Session, id: int):
        return db.query(Client).get(id)

    def patch_client(self, db: Session, id: int, donnees_client: dict):
        client = db.query(Client).get(id)
        for key, value in donnees_client.items():
            setattr(client, key, value)
        db.commit()
        db.refresh(client)
        return client
```

Ce code fonctionne encore, et c'est ce qui le rend dangereux : il enseigne une forme que
SQLAlchemy ne recommande plus.

- **`db.query(...)` et `Query.get()` sont l'API historique.** Depuis SQLAlchemy 2.0,
  l'objet `Query` est documenté comme un construit historique, conservé pour ne pas
  casser les applications existantes ; la forme actuelle est `select()` exécuté par la
  session. `Query.get()` cède la place à `Session.get()`. Dans SQLModel, `session.query()`
  existe encore et fonctionne, mais son appel émet un `DeprecationWarning` qui renvoie
  vers `session.exec()` : c'est cette voie que le cours emploie.
- **La liste n'a ni borne ni filtre.** `get_all_clients()` charge toute la table, sans
  limite de taille. Sur dix lignes, personne ne le remarque ; sur dix mille, la réponse
  devient inutilisable et la mémoire du serveur avec.
- **Le commit n'a aucune trappe.** Une violation de contrainte remonte en exception non
  traitée, donc en `500`, alors que le client a envoyé une donnée qui contredit l'état
  de la base.
- **`patch_client` accepte un dictionnaire non typé.** Aucune validation, aucun champ
  autorisé, aucun refus d'un champ inconnu : le schéma d'échange ne protège plus rien.
- **`id` et `db` sont des noms trompeurs.** `id` masque la fonction native, et `db` est
  une `Session`, pas une base.

La version actuelle, dans le vocabulaire de ce chapitre :

```python
def get_all_clients(self, session: Session, offset: int = 0, limit: int = 50):
    statement = select(Client).order_by(Client.id).offset(offset).limit(limit)
    return list(session.exec(statement).all())


def get_client_by_id(self, session: Session, client_id: int) -> Client | None:
    return session.get(Client, client_id)


def patch_client(self, session: Session, client_id: int, donnees: ClientPatch) -> Client:
    client = session.get(Client, client_id)
    if client is None:
        raise HTTPException(status_code=404, detail="Client inconnu")
    for champ, valeur in donnees.model_dump(exclude_unset=True).items():
        setattr(client, champ, valeur)
    try:
        session.commit()
    except IntegrityError as erreur:
        session.rollback()
        raise HTTPException(
            status_code=409,
            detail="Conflit avec une autre ligne",
        ) from erreur
    session.refresh(client)
    return client
```

Le reste du dépôt n'est pas à jeter : les schémas Pydantic qui séparent l'entrée de la
sortie, la session injectée par `Depends`, les codes de statut explicites sur la création
et la lecture sont de bonnes pratiques. Ce sont les requêtes et les commits qui datent.

<a id="10-iv-filtres-tri-et-pagination-simple"></a>

## IV. Filtres, tri et pagination simple

### A. Filtrer sur une colonne

`where()` prend une comparaison entre une colonne du modèle et une valeur Python. La
route de liste du point II.B s'étend ainsi :

```python
# main.py
from datetime import datetime

from fastapi import Query


@app.get("/reservations", response_model=list[ReservationRead])
def lister_reservations(
    session: Annotated[Session, Depends(get_session)],
    salle_id: int | None = None,
    apres: datetime | None = None,
    offset: int = 0,
    limit: Annotated[int, Query(ge=1, le=100)] = 10,
) -> list[Reservation]:
    """Liste les réservations, avec filtres facultatifs, tri et pagination."""
    statement = select(Reservation)

    if salle_id is not None:
        statement = statement.where(Reservation.salle_id == salle_id)

    if apres is not None:
        statement = statement.where(Reservation.debut >= apres)

    statement = statement.order_by(Reservation.debut).offset(offset).limit(limit)
    return list(session.exec(statement).all())
```

Un paramètre de route déclaré `int | None = None` devient un paramètre de requête
facultatif : FastAPI l'expose dans le schéma OpenAPI, et la route n'applique le filtre
que s'il est fourni. C'est ce qui distingue la liste complète de la seule salle 1.

`Query(ge=1, le=100)` borne `limit`. Sans borne, un client peut demander un million de
lignes : la base les lira toutes, et le serveur les sérialisera toutes.

### B. Combiner plusieurs conditions

Deux `where()` successifs se combinent en ET.

```python
statement = (
    select(Reservation)
    .where(Reservation.salle_id == 1)
    .where(Reservation.debut >= debut_de_journee)
)
```

Pour un OU, il faut le dire explicitement.

```python
from sqlalchemy import or_

statement = select(Reservation).where(
    or_(Reservation.salle_id == 1, Reservation.salle_id == 2)
)
```

Un `where()` oublié ne produit pas d'erreur : il produit des résultats trop larges. Une
route qui rend des lignes qu'elle ne devrait pas est plus difficile à repérer qu'une
route qui plante.

### C. Trier

`order_by()` prend une colonne, et l'ordre est croissant par défaut.

```python
from sqlalchemy import desc

statement = select(Reservation).order_by(desc(Reservation.debut)).limit(20)
```

Un tri sans `order_by()` n'a aucun ordre garanti. SQLite rend souvent les lignes dans
l'ordre d'insertion, ce qui donne l'illusion d'un tri : après une suppression, ou sur une
autre version du moteur, cet ordre peut changer sans prévenir. Une pagination qui
s'appuie sur un ordre non déclaré saute ou répète des lignes.

### D. Paginer sans deviner s'il reste des lignes

`offset` saute des lignes, `limit` en garde un nombre. Les deux vont ensemble, et le tri
doit être explicite.

Reste une question : comment savoir s'il existe une page suivante sans compter toute la
table ? On demande une ligne de plus que nécessaire, et on ne la rend pas.

```python
def page_de_reservations(
    session: Session, offset: int, limit: int
) -> tuple[list[Reservation], bool]:
    """Rend la page demandée, et indique s'il existe une suite."""
    statement = (
        select(Reservation)
        .order_by(Reservation.debut)
        .offset(offset)
        .limit(limit + 1)
    )
    lignes = list(session.exec(statement).all())
    a_une_suite = len(lignes) > limit
    return lignes[:limit], a_une_suite
```

Le surcoût est d'une ligne, et il évite une requête de comptage sur des tables qui
grossissent. Compter le total reste nécessaire si l'interface affiche un nombre de pages :
c'est alors une seconde requête, à écrire à part.

### E. Une liste vide est une réponse, pas une erreur

Un filtre qui ne retient rien rend `[]` avec un `200`. Le `404` est réservé à une
ressource nommée qui n'existe pas : `/reservations/42` quand la ligne 42 n'est pas là.
Un client qui interroge une collection filtre un ensemble ; un ensemble vide est un
résultat.

La confusion coûte cher en pratique : une API qui répond `404` sur une liste vide oblige
chaque client à traiter un cas d'erreur qui n'en est pas un, et brouille la lecture des
tableaux de bord.

<a id="10-v-gérer-les-doublons-et-les-absences"></a>

## V. Gérer les doublons et les absences

### A. Absence : le code la décide

Une ligne absente ne lève aucune exception. `session.get()` rend `None`, une requête rend
une liste vide, et le code décide de la suite. C'est pour cela que le `404` s'écrit
toujours de la même façon, trois lignes, une par route concernée.

```python
reservation = session.get(Reservation, reservation_id)
if reservation is None:
    raise HTTPException(status_code=404, detail="Réservation inconnue")
```

Sans ce test, la route de mise à jour lèverait une `AttributeError` sur `None`, devenue
un `500`. Un `500` dit "mon serveur a un défaut" ; ici, c'est le client qui vise une
ressource inexistante. Le code de statut n'est pas un détail de style : il décide qui va
chercher la cause.

### B. Doublon : la contrainte est la garantie

La contrainte déclarée au point I.B refuse la seconde réservation de la même salle au
même instant. Cette règle est vraie pour tout le monde : le code applicatif, un script
d'import, un collègue dans un client SQL. Une vérification écrite dans une seule route ne
protège que cette route.

Reste à traduire le refus en réponse HTTP lisible.

```python
from sqlalchemy.exc import IntegrityError


@app.post("/reservations", response_model=ReservationRead, status_code=201)
def creer_reservation(
    donnees: ReservationCreate,
    session: Annotated[Session, Depends(get_session)],
) -> Reservation:
    """Crée une réservation, ou répond 409 si le créneau est déjà pris."""
    reservation = Reservation.model_validate(donnees)
    session.add(reservation)
    try:
        session.commit()
    except IntegrityError as erreur:
        session.rollback()
        raise HTTPException(
            status_code=409,
            detail="Ce créneau est déjà réservé dans cette salle",
        ) from erreur

    session.refresh(reservation)
    return reservation
```

Trois gestes, dans cet ordre.

1. **`rollback()` d'abord.** Après une erreur, la transaction est avortée côté base mais
   la session garde un état incohérent ; sans `rollback`, la session reste inutilisable
   pour la suite de la requête, et l'erreur suivante sera incompréhensible.
2. **`409` ensuite.** Le conflit porte sur l'état de la base, pas sur la forme du corps :
   `422` serait faux, le corps est valide. `400` serait faux aussi, la requête est bien
   formée.
3. **`from erreur` pour finir.** La cause d'origine reste attachée à l'exception levée,
   ce qui la fait apparaître dans les journaux côté serveur sans la faire fuiter dans la
   réponse.

### C. Pourquoi vérifier avant d'insérer ne suffit pas

On écrit souvent ceci :

```python
existe = session.exec(
    select(Reservation)
    .where(Reservation.salle_id == donnees.salle_id)
    .where(Reservation.debut == donnees.debut)
).first()

if existe is not None:
    raise HTTPException(status_code=409, detail="Créneau déjà réservé")
```

Le message est plus précis, et c'est un vrai progrès pour l'utilisateur. Ce n'est pas une
garantie pour autant : entre le `SELECT` et l'`INSERT`, une autre requête peut insérer la
ligne. Deux clients simultanés passent tous les deux le test, et l'un des deux `commit`
échoue de toute façon.

La bonne combinaison est donc les deux, dans cet ordre d'importance :

- la **contrainte** de table, qui rend le doublon impossible quel que soit le chemin ;
- le **test préalable**, qui améliore le message quand il n'y a pas de course ;
- la **trappe `IntegrityError`**, qui rattrape la course quand elle a lieu.

### D. Les trois refus à ne pas confondre

| Situation | Code | Ce que le client doit comprendre |
| --- | --- | --- |
| corps incomplet, type faux, champ hors bornes | `422` | sa charge utile est invalide, à corriger |
| identifiant inconnu dans l'URL | `404` | la ressource visée n'existe pas |
| corps valide, mais contredit l'état de la base | `409` | sa demande est correcte, le moment ne l'est pas |

Un exercice utile : pour chaque route du chapitre, se demander lequel des trois peut
arriver. Une route qui ne peut produire aucun des trois n'a pas encore de contrat.

<a id="10-vi-requêtes-paramétrées-et-limites-de-lorm"></a>

## VI. Requêtes paramétrées et limites de l'ORM

Une API qui range ses données dans des objets Python et les écrit dans une base utilise
un ORM (*Object-Relational Mapping*) : une couche qui traduit les objets en lignes et les
attributs en colonnes. Cette traduction rend le code lisible, et elle cache des requêtes
qu'il faut savoir lire.

### A. Ce que `where()` envoie réellement

`Reservation.demandeur == demandeur` ne produit pas un morceau de SQL : l'expression
construit un objet de requête, et la valeur voyage comme **paramètre lié** : le pilote
l'envoie séparément du texte SQL.

Cette propriété est ce qui vous protège de l'injection SQL (ou *SQL injection*), la
technique qui consiste à faire exécuter du SQL par une entrée utilisateur. L'exemple
porte sur `demandeur` : un identifiant entier ne transporte pas de charge utile, un
champ texte libre si. Comparez.

```python
# À ne jamais écrire
session.exec(text(f"SELECT * FROM reservation WHERE demandeur = '{demandeur}'"))

# La forme correcte, et la seule à employer
session.exec(select(Reservation).where(Reservation.demandeur == demandeur))
```

Avec la première ligne, une valeur comme `Camille' OR '1'='1` change le sens de la
requête. Avec la seconde, elle est comparée telle quelle, et ne trouve rien.

La même règle vaut pour un tri : un `order_by` ne prend pas le nom d'une colonne reçu du
client. On traduit le paramètre vers une colonne connue, par un dictionnaire ou une
enum.

```python
COLONNES_TRIABLES = {"debut": Reservation.debut, "salle_id": Reservation.salle_id}
colonne = COLONNES_TRIABLES.get(tri, Reservation.debut)
statement = select(Reservation).order_by(colonne)
```

### B. Relations et chargement différé

Le chapitre précédent a relié deux tables par `Relationship` et `back_populates`. La
navigation qui en résulte est commode à l'écriture et coûteuse à l'exécution, parce
qu'elle charge à la demande. On reprend le couple auteur et livre, réduit à ce qui sert
ici.

```python
# modele.py, rappel de la relation du chapitre précédent
from sqlmodel import Field, Relationship, SQLModel


class Auteur(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    nom: str

    livres: list["Livre"] = Relationship(
        back_populates="auteur",
        passive_deletes="all",
    )


class Livre(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    titre: str

    auteur_id: int | None = Field(
        default=None,
        foreign_key="auteur.id",
        ondelete="RESTRICT",
    )
    auteur: Auteur | None = Relationship(back_populates="livres")
```

Avec cette relation, une boucle innocente interroge la base une fois de plus par ligne dont la dépendance n'est pas encore chargée.

```python
# Cent livres sur cent auteurs : cent une requêtes
for livre in session.exec(select(Livre)).all():
    print(livre.auteur.nom)
```

C'est le problème dit du N+1 : une requête pour la liste, puis une par élément. Mesuré, le compte dépend des données : cent livres sur cinq auteurs donnent six requêtes, parce que la session se souvient d'un auteur déjà lu ; cent livres sur cent auteurs en donnent cent une. Les données rendues sont justes, le coût ne l'est pas, et rien ne le signale.

La réponse consiste à demander les objets liés en même temps que la liste.

```python
from sqlalchemy.orm import selectinload

statement = select(Livre).options(selectinload(Livre.auteur))
livres = session.exec(statement).all()
```

`selectinload` émet une seconde requête qui charge tous les auteurs concernés en une
fois. On paie deux requêtes, quel que soit le nombre de lignes.

Le chargement différé se paie aussi en sortie de session : lire `livre.auteur` sur un
objet détaché, une fois la session fermée, lève une erreur de chargement. C'est un
symptôme utile : il indique presque toujours qu'un objet a été rendu hors de la session
qui l'a chargé, et que la route doit charger ce qu'elle va sérialiser.

### C. Supprimer un parent qui a des enfants

On supprime un auteur qui a des livres. Trois acteurs décident du résultat, et les
confondre est la source de la plupart des surprises.

- **La base** applique l'action déclarée sur la clé étrangère : `RESTRICT` refuse,
  `CASCADE` supprime en chaîne, `SET NULL` détache. Sans déclaration, elle applique son
  propre défaut, et ce défaut n'est pas le même d'un moteur à l'autre.
- **L'ORM** décide de ce qu'il envoie. Sans `passive_deletes`, il détache les enfants
  avant de supprimer le parent, en mettant leur clé étrangère à `NULL` : le `RESTRICT` de
  la base ne voit alors plus rien à protéger, et la suppression passe. `passive_deletes` à
  `"all"` lui dit de ne pas s'en mêler, et de laisser la base trancher.
- **Votre code** traduit le refus en réponse, comme il traduit le doublon.

```python
@app.delete("/auteurs/{auteur_id}", status_code=204)
def supprimer_auteur(
    auteur_id: int,
    session: Annotated[Session, Depends(get_session)],
) -> None:
    """Supprime un auteur, ou répond 409 s'il a encore des livres."""
    auteur = session.get(Auteur, auteur_id)
    if auteur is None:
        raise HTTPException(status_code=404, detail="Auteur inconnu")

    session.delete(auteur)
    try:
        session.commit()
    except IntegrityError as erreur:
        session.rollback()
        raise HTTPException(
            status_code=409,
            detail="Des livres sont encore rattachés à cet auteur",
        ) from erreur
```

Le `409` est ici la traduction d'une règle de modélisation en réponse HTTP : le client
doit d'abord traiter les livres, puis revenir. Le message le dit, et c'est tout ce qu'une
API peut faire de mieux dans ce cas.

Une réserve qui vaut pour tout le chapitre : **SQLite n'applique pas les clés étrangères
par défaut**. Le moteur accepte une clé qui ne désigne aucune ligne, et `RESTRICT` ne
protège rien, tant que la connexion n'a pas exécuté `PRAGMA foreign_keys=ON`. Le réglage
se pose à l'ouverture de chaque connexion, pas dans le schéma. Vérifiez donc le
comportement avant de conclure qu'un `RESTRICT` vous protège.

### D. Ce que l'ORM ne fait pas

Un ORM écrit du SQL à votre place ; il ne le remplace pas. Quatre limites valent d'être
connues avant de le croire sur parole.

- **Il ne migre pas.** `create_all` crée les tables absentes. Renommer une colonne,
  changer un type, ajouter une contrainte sur une table pleine : c'est un travail de
  migration, hors de sa portée.
- **Il ne choisit pas d'index.** Une colonne filtrée en permanence sans index fait lire
  toute la table. Le modèle se déclare, l'index se décide en regardant les requêtes.
- **Il n'optimise pas vos boucles.** Une requête dans une boucle reste une requête dans
  une boucle. L'ORM rend l'écriture lisible, pas l'algorithme efficace.
- **Il ne rend pas les transactions gratuites.** Deux requêtes simultanées qui lisent
  puis écrivent la même ligne se marchent dessus si rien ne les sérialise. C'est
  précisément ce que la contrainte d'unicité du point V.B rattrape.

Le réflexe utile : lire la requête que l'ORM a réellement envoyée. `create_engine(...,
echo=True)` l'affiche dans la console, et c'est souvent la première chose à faire quand
une route est lente.

<a id="10-exercices"></a>

## Exercices

### Exercice 21 - Porter le CRUD de réservation sur SQLModel
Voici le point de départ : le CRUD de réservation en mémoire, dans la forme du chapitre
06. Vous le portez sur SQLModel.

```python
# Le point de départ, à porter
from datetime import datetime

from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()


class ReservationCreate(BaseModel):
    salle_id: int
    debut: datetime
    duree_minutes: int
    demandeur: str


class ReservationRead(ReservationCreate):
    id: int


reservations: dict[int, ReservationRead] = {}
prochain_id = 0


@app.post("/reservations", response_model=ReservationRead, status_code=201)
def creer(donnees: ReservationCreate):
    global prochain_id
    prochain_id += 1
    reservation = ReservationRead(id=prochain_id, **donnees.model_dump())
    reservations[reservation.id] = reservation
    return reservation


@app.get("/reservations/{reservation_id}", response_model=ReservationRead)
def lire(reservation_id: int):
    if reservation_id not in reservations:
        raise HTTPException(status_code=404, detail="Réservation inconnue")
    return reservations[reservation_id]
```

Il manque la liste, la mise à jour, la suppression et la persistance. Travail demandé :

1. écrire le modèle de table `Reservation` avec une clé primaire entière et une
   contrainte d'unicité sur le couple `(salle_id, debut)` ;
2. écrire une dépendance `get_session` et la brancher sur les routes ;
3. écrire les cinq routes : création (`201`), liste (`200`), lecture d'une ligne,
   modification partielle, suppression (`204`) ;
4. répondre `404` sur une ligne absente, en lecture comme en modification et en
   suppression ;
5. vérifier que la création rend un identifiant, et qu'un second appel identique rend
   `409` ;
6. vérifier que la liste d'une table vide rend `[]` et `200`.

Contraintes : pas de vérification de doublon dans la route de liste, les doublons se
règlent à l'insertion. Les bornes de validation restent celles du point I.B.

Auto-évaluation, à cocher avant de comparer :

- [ ] le dictionnaire et le compteur global ont disparu du code
- [ ] chaque route reçoit sa session par `Depends`, aucune session globale
- [ ] les cinq routes rendent le code de statut prévu
- [ ] la contrainte d'unicité est déclarée dans `__table_args__`
- [ ] la ligne absente rend `404` dans les trois routes concernées
- [ ] un `IntegrityError` est traduit en `409`, avec un `rollback` avant

<details>
<summary>Corrigé - Exercice 21</summary>

```python
# reservations.py
from datetime import datetime

from sqlalchemy import UniqueConstraint
from sqlmodel import Field, SQLModel


class ReservationBase(SQLModel):
    salle_id: int = Field(gt=0)
    debut: datetime
    duree_minutes: int = Field(gt=0, le=480)
    demandeur: str = Field(min_length=1, max_length=80)


class Reservation(ReservationBase, table=True):
    id: int | None = Field(default=None, primary_key=True)

    __table_args__ = (UniqueConstraint("salle_id", "debut", name="unique_salle_debut"),)


class ReservationCreate(ReservationBase):
    """Ce que le client a le droit d'envoyer : les champs du domaine, sans clé."""


class ReservationRead(ReservationBase):
    """Ce que l'API rend : les mêmes champs, avec la clé attribuée par la base."""

    id: int


class ReservationPatch(SQLModel):
    salle_id: int | None = Field(default=None, gt=0)
    debut: datetime | None = None
    duree_minutes: int | None = Field(default=None, gt=0, le=480)
    demandeur: str | None = Field(default=None, min_length=1, max_length=80)
```

```python
# database.py
from collections.abc import Generator

from sqlmodel import Session, create_engine

engine = create_engine(
    "sqlite:///reservations.db",
    connect_args={"check_same_thread": False},
)


def get_session() -> Generator[Session, None, None]:
    with Session(engine) as session:
        yield session
```

```python
# main.py
from contextlib import asynccontextmanager
from typing import Annotated

from fastapi import Depends, FastAPI, HTTPException
from sqlalchemy.exc import IntegrityError
from sqlmodel import Session, SQLModel, select

from database import engine, get_session
from reservations import (
    Reservation,
    ReservationCreate,
    ReservationPatch,
    ReservationRead,
)


@asynccontextmanager
async def lifespan(app: FastAPI):
    SQLModel.metadata.create_all(engine)
    yield


app = FastAPI(lifespan=lifespan)


@app.post("/reservations", response_model=ReservationRead, status_code=201)
def creer_reservation(
    donnees: ReservationCreate,
    session: Annotated[Session, Depends(get_session)],
) -> Reservation:
    reservation = Reservation.model_validate(donnees)
    session.add(reservation)
    try:
        session.commit()
    except IntegrityError as erreur:
        session.rollback()
        raise HTTPException(
            status_code=409,
            detail="Ce créneau est déjà réservé dans cette salle",
        ) from erreur
    session.refresh(reservation)
    return reservation


@app.get("/reservations", response_model=list[ReservationRead])
def lister_reservations(
    session: Annotated[Session, Depends(get_session)],
) -> list[Reservation]:
    return list(session.exec(select(Reservation)).all())


@app.get("/reservations/{reservation_id}", response_model=ReservationRead)
def lire_reservation(
    reservation_id: int,
    session: Annotated[Session, Depends(get_session)],
) -> Reservation:
    reservation = session.get(Reservation, reservation_id)
    if reservation is None:
        raise HTTPException(status_code=404, detail="Réservation inconnue")
    return reservation


@app.patch("/reservations/{reservation_id}", response_model=ReservationRead)
def modifier_reservation(
    reservation_id: int,
    donnees: ReservationPatch,
    session: Annotated[Session, Depends(get_session)],
) -> Reservation:
    reservation = session.get(Reservation, reservation_id)
    if reservation is None:
        raise HTTPException(status_code=404, detail="Réservation inconnue")

    for champ, valeur in donnees.model_dump(exclude_unset=True).items():
        setattr(reservation, champ, valeur)

    try:
        session.commit()
    except IntegrityError as erreur:
        session.rollback()
        raise HTTPException(
            status_code=409,
            detail="Ce créneau est déjà réservé dans cette salle",
        ) from erreur

    session.refresh(reservation)
    return reservation


@app.delete("/reservations/{reservation_id}", status_code=204)
def supprimer_reservation(
    reservation_id: int,
    session: Annotated[Session, Depends(get_session)],
) -> None:
    reservation = session.get(Reservation, reservation_id)
    if reservation is None:
        raise HTTPException(status_code=404, detail="Réservation inconnue")

    session.delete(reservation)
    session.commit()
```

Ce qui change, et pourquoi :

- **Le compteur disparaît.** `id` est attribué par la base au `commit` ; c'est la seule
  façon d'avoir un identifiant juste quand deux requêtes créent en même temps.
- **Le dictionnaire devient une table.** Les données survivent au redémarrage, et deux
  processus voient la même chose.
- **`response_model=ReservationRead` borne la sortie.** Le schéma de lecture ne contient
  que les champs du domaine et l'identifiant : un champ interne ajouté plus tard à la
  table ne sortira pas par accident.
- **La session est une dépendance.** Elle est ouverte et fermée par requête ; aucune
  route ne construit la sienne ni ne la garde.
- **`404` dans les trois routes concernées.** La suppression en a besoin autant que la
  lecture : sans le test, `session.delete(None)` lève une erreur de programmation, pas
  une réponse HTTP.
- **Le `409` est posé sur les deux écritures.** Un PATCH peut lui aussi créer un doublon,
  en déplaçant une réservation sur un créneau déjà pris. Le placer seulement sur le POST
  laisse un trou.

La modification partielle mérite un mot : elle utilise `ReservationPatch`, dont tous les
champs sont facultatifs. Passer directement `ReservationBase` obligerait le client à
renvoyer les quatre champs à chaque modification, et transformerait un PATCH en PUT.

</details>

### Exercice 22 - Vérifier 404, 409 et liste vide
L'API de l'exercice 21 tourne sur `127.0.0.1:8000`. Vous écrivez un script de vérification
qui couvre les trois cas limites, et vous lisez chaque réponse.

```python
# verifie.py
import httpx

BASE = "http://127.0.0.1:8000"

creneau = {
    "salle_id": 1,
    "debut": "2027-01-12T09:00:00",
    "duree_minutes": 90,
    "demandeur": "Camille Roy",
}


def appel(methode: str, chemin: str, **kwargs) -> httpx.Response:
    reponse = httpx.request(methode, f"{BASE}{chemin}", **kwargs)
    print(methode, chemin, reponse.status_code, reponse.text[:120])
    return reponse


# 1. la table est vide au départ
appel("GET", "/reservations")

# 2. une création qui doit aboutir
appel("POST", "/reservations", json=creneau)

# 3. la même, encore : le créneau est pris
appel("POST", "/reservations", json=creneau)

# 4. une ligne absente
appel("GET", "/reservations/9999")
```

Travail demandé :

1. lancer l'API et exécuter le script ; noter les quatre codes obtenus ;
2. compléter le script avec une modification d'un identifiant absent et une suppression
   d'un identifiant absent ;
3. provoquer un `422` en envoyant une durée hors bornes (`0` minute, alors que le modèle
   accepte de 1 à 480), puis expliquer ce qui distingue ce refus du `409` ;
4. répondre en une phrase, pour chaque code obtenu : est-ce la base qui a refusé, ou le
   code applicatif ?

Auto-évaluation, à cocher avant de comparer :

- [ ] la liste vide rend `200` et le corps `[]`, pas `404`
- [ ] la seconde création rend `409`, pas `500`
- [ ] les trois routes sur identifiant absent rendent `404`
- [ ] le `422` vient d'une validation, et le corps est valide dans le cas du `409`
- [ ] après le `409`, l'API répond encore normalement à la requête suivante

<details>
<summary>Corrigé - Exercice 22</summary>

Codes attendus, dans l'ordre du script.

| Appel | Code attendu | Qui décide |
| --- | --- | --- |
| `GET /reservations` sur une base vide | `200`, corps `[]` | le code applicatif rend la liste telle quelle |
| `POST /reservations`, première fois | `201`, corps avec `id` | la base attribue la clé |
| `POST /reservations`, seconde fois | `409` | la base refuse la contrainte, le code traduit |
| `GET /reservations/9999` | `404` | le code applicatif, sur un `None` |
| `PATCH /reservations/9999` | `404` | le code applicatif, avant tout `commit` |
| `DELETE /reservations/9999` | `404` | le code applicatif, avant tout `delete` |
| `POST` avec `duree_minutes: 0` | `422` | Pydantic, avant d'atteindre la base |

Le script complété pour les deux derniers cas :

```python
appel("PATCH", "/reservations/9999", json={"duree_minutes": 60})
appel("DELETE", "/reservations/9999")
appel("POST", "/reservations", json={**creneau, "duree_minutes": 0})
```

Ce que chaque écart révèle :

- **`500` à la place du `409`.** La contrainte fonctionne, mais aucune trappe ne traduit
  l'exception. Cherchez le `try` manquant autour du `commit`, et non la contrainte.
- **`200` avec `[]` à la place du `404` sur `/reservations/9999`.** Confusion entre
  collection et ressource : la route de lecture a probablement été écrite avec un
  `select(...).where(...).all()` au lieu d'un `session.get()`.
- **`201` deux fois de suite.** La contrainte d'unicité n'a pas été créée : soit
  `__table_args__` manque, soit le fichier SQLite date d'avant son ajout, et
  `create_all` ne modifie pas une table existante. Supprimez le fichier et relancez.
- **`404` sur une liste vide.** La route confond ensemble vide et ressource absente.
  C'est le cas le plus fréquent, et le plus coûteux pour les clients.
- **`500` après un `409`.** Le `rollback` manque : la session est restée dans un état
  invalide, et la requête suivante échoue. Un `409` suivi d'un `201` prouve que la
  session est saine.

Le point de méthode : ces vérifications ne sont pas des tests. Elles se font à la main,
une fois, et elles se perdent au premier changement. Les transformer en tests automatisés
est l'objet du chapitre 12 ; ici, elles servent à constater que le contrat tient avant
d'aller plus loin.

</details>

---

[← Chapitre précédent](09-sqlmodel-tables-relations.md) · [Sommaire](Readme.md) · [Chapitre suivant →](11-configuration-structure-projet.md)
