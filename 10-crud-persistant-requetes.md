[← Chapitre précédent](09-sqlmodel-tables-relations.md) · [Sommaire](Readme.md) · [Chapitre suivant →](11-configuration-structure-projet.md)

# 10 - CRUD persistant et requêtes

## Objectifs

Un CRUD (*Create, Read, Update, Delete*), c'est-à-dire la création, la lecture, la mise
à jour et la suppression d'une ligne, fonctionne en mémoire jusqu'au premier
redémarrage. Le chapitre précédent a posé la classe, la table et la session ; celui-ci
s'en sert pour vider le dictionnaire qui portait les salles, y brancher une deuxième
table, et traiter ce qui sépare une vraie API d'une démonstration : la ligne absente, la
ligne en double, et la collection vide.

Le domaine change au seuil de ce chapitre, la mécanique non. La médiathèque des
chapitres 08 et 09 a servi à apprendre les relations sur un cas qui les porte toutes ;
ce chapitre construit le projet du parcours, une API de réservation de salles. Les deux
tables du projet, `salle` et `reservation`, sont décrites à la section I.B, avec la clé
étrangère qui les relie et la contrainte d'unicité qui interdit deux réservations de la
même salle au même instant.

À l'issue de ce chapitre, vous serez capable de :

- remplacer un stockage en mémoire par des requêtes SQLModel ;
- écrire les opérations de lecture et d'écriture dans une route FastAPI, avec la session
  injectée ;
- relier deux tables par une clé étrangère, et dire ce que la base garantit à votre
  place ;
- filtrer, trier et paginer une collection sans deviner combien de lignes existent ;
- distinguer une absence, un conflit d'état et une erreur de validation, et choisir le
  code de statut qui va avec ;
- reconnaître une API SQLAlchemy historique dans du code existant, et écrire sa forme
  actuelle.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

> ℹ️ Versions mesurées. Les sorties de ce chapitre ont été obtenues avec Python 3.13.5, FastAPI 0.166.0, SQLModel 0.0.50, SQLAlchemy 2.1.10 et Pydantic 2.14.4. Un message d'erreur, un compte de requêtes ou le décalage horaire d'un horodatage dépendent de ces versions : une sortie recopiée d'une autre installation peut différer sans que le code soit faux.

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
- **Les contraintes.** Un dictionnaire accepte deux réservations de la même salle sur
  des plages qui se recouvrent, et il accepte une réservation qui désigne une salle
  supprimée. Une règle métier n'existe que si quelqu'un pense à l'écrire, et elle n'est
  vérifiée qu'à l'endroit où il l'a écrite.
- **Les identifiants.** `prochain_id += 1` fonctionne tant qu'il n'y a qu'un seul
  écrivain.

Une table apporte ces quatre propriétés, et elle les apporte à la place du code plutôt
qu'en plus du code : c'est la base qui attribue l'identifiant, c'est elle qui refuse une
ligne qui viole une contrainte, et elle seule survit à un redémarrage.

### B. Le modèle de table

Deux tables remplacent les deux dictionnaires : la salle, et la réservation qui la vise.

```python
# modeles.py
from datetime import datetime

from pydantic import model_validator
from sqlalchemy import CheckConstraint, UniqueConstraint
from sqlmodel import Field, Relationship, SQLModel


class SalleBase(SQLModel):
    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1, le=500)


class Salle(SalleBase, table=True):
    id: int | None = Field(default=None, primary_key=True)

    reservations: list["Reservation"] = Relationship(
        back_populates="salle",
        passive_deletes="all",
    )

    __table_args__ = (
        CheckConstraint("length(nom) BETWEEN 1 AND 60", name="ck_salle_nom"),
        CheckConstraint("capacite BETWEEN 1 AND 500", name="ck_salle_capacite"),
    )


class ReservationBase(SQLModel):
    salle_id: int = Field(foreign_key="salle.id", ondelete="RESTRICT", gt=0)
    debut: datetime
    fin: datetime
    demandeur: str = Field(min_length=1, max_length=80)
    effectif: int = Field(ge=1)

    @model_validator(mode="after")
    def verifier_la_plage(self) -> "ReservationBase":
        """Exige un décalage horaire, et une fin postérieure au début."""
        if self.debut.tzinfo is None or self.fin.tzinfo is None:
            raise ValueError("un horodatage doit porter son décalage horaire")
        if self.fin <= self.debut:
            raise ValueError("la fin doit être postérieure au début")
        return self


class Reservation(ReservationBase, table=True):
    id: int | None = Field(default=None, primary_key=True)
    salle: Salle | None = Relationship(back_populates="reservations")

    __table_args__ = (
        UniqueConstraint("salle_id", "debut", name="uq_reservation_salle_debut"),
        CheckConstraint("fin > debut", name="ck_reservation_fin_apres_debut"),
        CheckConstraint("effectif >= 1", name="ck_reservation_effectif"),
    )
```

Six points de lecture.

- `id: int | None` avec `default=None` : `None` avant l'insertion, un entier après.
  C'est la base qui décide de la valeur, pas le code.
- `salle_id` porte à la fois une clé étrangère et une borne : `foreign_key="salle.id"`
  dit vers quoi elle pointe, `gt=0` refuse un identifiant nul. C'est ce champ qui
  interdit une réservation orpheline.
- `ondelete="RESTRICT"` est la règle posée sur la base : une salle qui porte encore une
  réservation ne se supprime pas. Le point VI.C montre ce qu'elle fait réellement.
- Les bornes écrites dans `Field` ne descendent pas dans la base. `Field(ge=1, le=500)`
  valide l'entrée et rend `422` ; c'est le `CheckConstraint` qui empêche une capacité
  aberrante d'arriver par un script. Les deux couches ne servent pas à la même chose.
- La contrainte d'unicité porte sur le couple `(salle_id, debut)`. Elle attrape deux
  réservations de la même salle à la même seconde, pas deux plages qui se recouvrent :
  le point V.B traite ce second cas, qui demande une requête.
- Le validateur de `ReservationBase` refuse un horodatage sans décalage horaire et une
  fin antérieure ou égale au début, avec un `422`. SQLModel range ensuite la valeur en
  temps universel coordonné (UTC) : envoyé à `09:00+02:00`, il est rendu à
  `07:00:00Z`. Mesuré sur les deux champs, aller et retour.

`SalleBase` et `ReservationBase` portent les champs du domaine, les tables y ajoutent la
clé. Les schémas d'échange en héritent, ce qui évite de décrire deux fois le même
domaine.

### C. Une session par requête

Une session est une unité de travail : elle ouvre une connexion, garde en mémoire les
objets chargés, et ferme à la fin. Elle ne se partage pas entre deux requêtes.

```python
# database.py
from collections.abc import Generator

from sqlalchemy import event
from sqlmodel import Session, create_engine

engine = create_engine(
    "sqlite:///reservations.db",
    connect_args={"check_same_thread": False},
)


@event.listens_for(engine, "connect")
def activer_cles_etrangeres(dbapi_connection, _record) -> None:
    """SQLite n'applique les clés étrangères que si on le demande, connexion par connexion."""
    curseur = dbapi_connection.cursor()
    curseur.execute("PRAGMA foreign_keys=ON")
    curseur.close()


def get_session() -> Generator[Session, None, None]:
    """Ouvre une session pour une requête, et la referme quoi qu'il arrive."""
    with Session(engine) as session:
        yield session
```

`check_same_thread=False` est propre à SQLite : FastAPI exécute une route ordinaire dans
un fil d'exécution différent de celui qui a ouvert la connexion, et SQLite refuse ce
transfert par défaut. C'est un réglage propre au moteur, à ne recopier tel quel sur
aucun autre.

> ⚠️ SQLite n'applique pas les clés étrangères par défaut. Sans le `PRAGMA` ci-dessus, une réservation peut désigner une salle inexistante : mesuré, la ligne est acceptée sans un mot. Le réglage se pose à l'ouverture de chaque connexion, pas dans le schéma, et il ne se devine pas à la lecture du modèle de table.

La dépendance déclare une session par requête, jamais une session globale : une session
partagée entre deux requêtes mélange deux transactions et finit par rendre des objets
incohérents.

Côté application, les tables se créent une fois au démarrage.

```python
# main.py
from contextlib import asynccontextmanager

from fastapi import FastAPI
from sqlmodel import SQLModel

from database import engine

from modeles import Reservation, Salle  # noqa: F401  (déclare les tables)


@asynccontextmanager
async def lifespan(app: FastAPI):
    SQLModel.metadata.create_all(engine)
    yield


app = FastAPI(lifespan=lifespan)
```

`create_all` crée les tables absentes et ne modifie pas les tables existantes : il ne
remplace pas une migration. En développement, sur un fichier SQLite qu'on peut
supprimer, c'est suffisant. Sur une base qui contient des données, une colonne renommée
ne sera pas renommée dans la table.

L'import des deux classes n'est pas décoratif : sans lui, elles ne sont pas chargées au
moment de l'appel, `SQLModel.metadata` les ignore, et `create_all` ne crée rien.

### D. Les schémas d'échange

Le modèle de table décrit le stockage. Il ne décide pas de ce qui entre ni de ce qui
sort.

```python
# schemas.py
from sqlmodel import SQLModel

from modeles import ReservationBase, SalleBase


class SalleCreate(SalleBase):
    """Ce que le client envoie pour créer une salle."""


class SalleRead(SalleBase):
    """Ce que l'API rend : les champs du domaine et la clé attribuée par la base."""

    id: int


class ReservationCreate(ReservationBase):
    """Ce que le client envoie pour réserver : la salle visée et la plage demandée."""


class ReservationRead(ReservationBase):
    """Ce que l'API rend, identifiant compris."""

    id: int
```

`SalleCreate` ne porte pas d'identifiant : un `id` envoyé dans le corps est ignoré, la
valeur ne vient pas du client. `SalleRead` impose un identifiant en sortie : une
ressource rendue sans identifiant ne serait pas rappelable.

Le contrat de cette API ne porte pas de route de mise à jour, et donc pas de schéma
`Patch`. Une réservation qui change de plage s'annule puis se recrée : les deux règles
qui l'encadrent, l'unicité de l'instant et le refus d'annuler ce qui a commencé,
s'appliquent alors au même endroit, au lieu d'être contournées par un `PATCH` qui
déplacerait une réservation sans passer par elles.

<a id="10-ii-créer-et-lire"></a>

## II. Créer et lire

### A. Insérer une ligne

La création d'une salle est l'insertion la plus simple : rien à vérifier, la base
attribue la clé.

```python
# main.py
from typing import Annotated

from fastapi import Depends, FastAPI
from sqlmodel import Session

from database import get_session
from modeles import Salle
from schemas import SalleCreate, SalleRead


@app.post("/salles", response_model=SalleRead, status_code=201)
def creer_salle(
    donnees: SalleCreate,
    session: Annotated[Session, Depends(get_session)],
) -> Salle:
    """Crée une salle et rend la ligne telle qu'elle est en base."""
    salle = Salle.model_validate(donnees)
    session.add(salle)
    session.commit()
    session.refresh(salle)
    return salle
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

La réservation s'insère de la même façon, à une vérification près : la salle visée doit
exister.

```python
@app.post("/reservations", response_model=ReservationRead, status_code=201)
def creer_reservation(
    donnees: ReservationCreate,
    session: Annotated[Session, Depends(get_session)],
) -> Reservation:
    """Crée une réservation. Les règles métier arrivent au point V.B."""
    salle = session.get(Salle, donnees.salle_id)
    if salle is None:
        raise HTTPException(status_code=404, detail="Salle inconnue")

    reservation = Reservation.model_validate(donnees)
    session.add(reservation)
    session.commit()
    session.refresh(reservation)
    return reservation
```

Cette version est incomplète, et deux mesures le disent. Deux réservations qui se
recouvrent dans la même salle passent toutes les deux, `201` chacune : deux lignes en
base, dont une seule est vraie. Et deux réservations de la même salle au même début
sortent en `500`, parce que le `commit` lève une `IntegrityError` que personne
n'attrape. Le point V.B ajoute les deux règles et la trappe qui manquent.

### B. Lire une collection

Il y a deux collections dans cette API : toutes les salles, et les réservations d'une
salle.

```python
# main.py
from sqlmodel import select


@app.get("/salles", response_model=list[SalleRead])
def lister_salles(
    session: Annotated[Session, Depends(get_session)],
) -> list[Salle]:
    """Rend toutes les salles."""
    return list(session.exec(select(Salle)).all())


@app.get("/salles/{salle_id}/reservations", response_model=list[ReservationRead])
def lister_reservations_de_la_salle(
    salle_id: int,
    session: Annotated[Session, Depends(get_session)],
) -> list[Reservation]:
    """Rend les réservations d'une salle, ou 404 si la salle n'existe pas."""
    salle = session.get(Salle, salle_id)
    if salle is None:
        raise HTTPException(status_code=404, detail="Salle inconnue")

    statement = select(Reservation).where(Reservation.salle_id == salle_id)
    return list(session.exec(statement.order_by(Reservation.debut)).all())
```

`select()` construit la requête, `session.exec()` l'exécute, `.all()` rend la liste. Une
table vide rend une liste vide, avec un `200` : ce n'est pas une erreur, c'est une
collection sans élément.

La seconde route montre un cas que la première n'a pas : la collection est celle d'un
parent, et un parent inconnu rend `404` avant toute requête sur les réservations. Rendre
`[]` pour une salle qui n'existe pas serait un mensonge poli. La section IV revient sur
ces deux requêtes pour les filtrer, les trier et les borner.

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
`commit` exécute. Le geste ne demande pas de route pour être observé.

```python
# La mécanique, sans route : un objet suivi par la session
reservation = session.get(Reservation, 1)
reservation.demandeur = "Camille Roy-Leroy"
session.commit()
```

Mesuré : la valeur relue dans une autre session est bien la nouvelle. La session n'a
envoyé qu'un `UPDATE`, sur la seule colonne modifiée.

Deux remarques sur le geste.

- `session.add()` n'est pas nécessaire ici : l'objet est déjà suivi, puisqu'il a été
  chargé par cette même session. L'appeler n'est pas faux, mais il n'ajoute rien.
- Un objet construit à la main, hors session (par exemple `Reservation(id=3, ...)`),
  n'est pas suivi. `add()` est alors indispensable, et le `commit` fera un `UPDATE`
  parce que la clé primaire existe déjà.

Une modification peut aussi se heurter à une contrainte. Déplacer une réservation sur un
début déjà pris dans la même salle ne produit pas une seconde ligne : le `commit` lève
une `IntegrityError`, dont le message mesuré est
`UNIQUE constraint failed: reservation.salle_id, reservation.debut`. Sans trappe,
c'est un `500`.

### B. Supprimer une ligne

```python
@app.delete("/reservations/{reservation_id}", status_code=204)
def annuler_reservation(
    reservation_id: int,
    session: Annotated[Session, Depends(get_session)],
) -> None:
    """Annule une réservation qui n'a pas commencé."""
    reservation = session.get(Reservation, reservation_id)
    if reservation is None:
        raise HTTPException(status_code=404, detail="Réservation inconnue")

    if reservation.debut <= datetime.now(timezone.utc):
        raise AnnulationTardive("Cette réservation a déjà commencé, elle ne s'annule plus.")

    session.delete(reservation)
    session.commit()
```

Une suppression réussie rend `204` et **aucun corps** : il n'y a rien à décrire. La
valeur de retour `None` n'est pas une coquetterie de typage, c'est ce qui empêche
FastAPI d'écrire `null` dans une réponse qui doit être vide. Mesuré : la réponse d'un
`DELETE` accepté a un corps de zéro octet.

Le refus, lui, est une règle métier et non une absence. Une réservation dont le début est
passé ne s'annule plus : le client reçoit `409` et le code `annulation_tardive`. La
frontière retenue ici est le début de la réservation lui-même, sans délai de prévenance ;
c'est un choix de contrat, et il doit être écrit quelque part, parce qu'un client a
besoin de savoir à quelle heure il perd le droit d'annuler.

Un `404` sur un identifiant déjà supprimé est un piège classique : le client ne saura
pas si sa première requête a abouti. Le `404` ci-dessus est le choix explicite de dire
la vérité sur l'état de la ressource, et il se discute : une API qui veut rendre DELETE
idempotent répond `204` dans les deux cas. Ce qui ne se discute pas, c'est de faire les
deux à moitié.

### C. Un contre-exemple à corriger

Voici le même dépôt d'accès aux données, écrit dans la forme qu'on rencontre encore dans
beaucoup de projets.

```python
# api/repositories/reservation_repository.py, forme historique
from sqlalchemy.orm import Session


class ReservationRepository:
    def get_all_reservations(self, db: Session):
        return list(db.query(Reservation).all())

    def get_reservation_by_id(self, db: Session, id: int):
        return db.query(Reservation).get(id)

    def create_reservation(self, db: Session, donnees: dict):
        reservation = Reservation(**donnees)
        db.add(reservation)
        db.commit()
        db.refresh(reservation)
        return reservation
```

Ce code fonctionne encore, et c'est ce qui le rend dangereux : il enseigne une forme que
SQLAlchemy ne recommande plus.

- **`db.query(...)` et `Query.get()` sont l'API historique.** Depuis SQLAlchemy 2.0,
  l'objet `Query` est documenté comme un construit historique, conservé pour ne pas
  casser les applications existantes ; la forme actuelle est `select()` exécuté par la
  session. `Query.get()` cède la place à `Session.get()`. Mesuré sur cette installation :
  `Query.get()` émet un `LegacyAPIWarning` qui annonce la dépréciation, et
  `session.query()` émet un `DeprecationWarning` qui renvoie vers `session.exec()`.
- **La liste n'a ni borne ni filtre.** `get_all_reservations()` charge toute la table,
  sans limite de taille. Sur dix lignes, personne ne le remarque ; sur dix mille, la
  réponse devient inutilisable et la mémoire du serveur avec.
- **Le commit n'a aucune trappe.** Une violation de contrainte remonte en exception non
  traitée, donc en `500`, alors que le client a envoyé une donnée qui contredit l'état
  de la base.
- **`create_reservation` accepte un dictionnaire non typé.** Aucune validation, aucun
  champ autorisé, aucun refus d'un champ inconnu : le schéma d'échange ne protège plus
  rien.
- **`id` et `db` sont des noms trompeurs.** `id` masque la fonction native, et `db` est
  une `Session`, pas une base.

La version actuelle, dans le vocabulaire de ce chapitre :

```python
# depot.py
from sqlalchemy.exc import IntegrityError
from sqlmodel import Session, select

from erreurs import SalleIndisponible
from modeles import Reservation
from schemas import ReservationCreate


def lister(session: Session, offset: int = 0, limit: int = 50) -> list[Reservation]:
    """Rend une page de réservations, dans un ordre déclaré et borné."""
    statement = select(Reservation).order_by(Reservation.debut).offset(offset).limit(limit)
    return list(session.exec(statement).all())


def lire(session: Session, reservation_id: int) -> Reservation | None:
    """Rend une réservation par sa clé, ou None."""
    return session.get(Reservation, reservation_id)


def creer(session: Session, donnees: ReservationCreate) -> Reservation:
    """Crée une réservation, ou lève SalleIndisponible si l'instant est déjà pris."""
    reservation = Reservation.model_validate(donnees)
    session.add(reservation)
    try:
        session.commit()
    except IntegrityError as erreur:
        session.rollback()
        raise SalleIndisponible("Cette salle est déjà réservée à cet instant.") from erreur
    session.refresh(reservation)
    return reservation
```

Mesuré sur ce fichier : `creer` rend la ligne avec `id` à `1`, `lister` borne la page,
`lire` rend l'objet puis `None` sur une clé absente, et un second `creer` avec les mêmes
données lève `SalleIndisponible`, de statut `409` et de code `salle_indisponible`.

Le reste du dépôt n'est pas à jeter : les schémas Pydantic qui séparent l'entrée de la
sortie, la session injectée par `Depends`, les codes de statut explicites sur la création
et la lecture sont de bonnes pratiques. Ce sont les requêtes et les commits qui datent.

<a id="10-iv-filtres-tri-et-pagination-simple"></a>

## IV. Filtres, tri et pagination simple

### A. Filtrer sur une colonne

`where()` prend une comparaison entre une colonne du modèle et une valeur Python. La
route de liste des salles s'étend ainsi :

```python
# main.py
from fastapi import Query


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

Un paramètre de route déclaré `int | None = None` devient un paramètre de requête
facultatif : FastAPI l'expose dans le schéma OpenAPI, et la route n'applique le filtre
que s'il est fourni. C'est ce qui distingue la liste complète de celle des salles qui
accueillent au moins douze personnes.

`Query(ge=1, le=100)` borne `limit`. Sans borne, un client peut demander un million de
lignes : la base les lira toutes, et le serveur les sérialisera toutes.

### B. Combiner plusieurs conditions

Deux `where()` successifs se combinent en ET. La route des réservations d'une salle
reçoit ainsi une fenêtre de dates, en plus du filtre de parenté.

```python
statement = select(Reservation).where(Reservation.salle_id == salle_id)

if apres is not None:
    statement = statement.where(Reservation.debut >= apres)
if avant is not None:
    statement = statement.where(Reservation.debut < avant)

return list(session.exec(statement.order_by(Reservation.debut)).all())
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

statement = select(Salle).order_by(desc(Salle.capacite)).limit(20)
```

Le nom de la colonne ne vient jamais du client : il est traduit vers une colonne connue,
par un dictionnaire. Un `order_by` construit à partir d'une chaîne reçue est une
injection SQL par une autre porte.

```python
COLONNES_TRIABLES = {"nom": Salle.nom, "capacite": Salle.capacite}
colonne = COLONNES_TRIABLES.get(tri, Salle.nom)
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
def page_de_salles(
    session: Session, offset: int, limit: int
) -> tuple[list[Salle], bool]:
    """Rend la page demandée, et indique s'il existe une suite."""
    statement = (
        select(Salle)
        .order_by(Salle.nom)
        .offset(offset)
        .limit(limit + 1)
    )
    lignes = list(session.exec(statement).all())
    a_une_suite = len(lignes) > limit
    return lignes[:limit], a_une_suite
```

Mesuré sur vingt-cinq salles et une page de dix : à `offset` 0 la fonction rend dix
lignes et annonce une suite ; à `offset` 20 elle en rend cinq et n'annonce plus rien ; à
`offset` 24 elle en rend une, sans suite. Le surcoût est d'une ligne, et il évite une
requête de comptage sur des tables qui grossissent. Compter le total reste nécessaire si
l'interface affiche un nombre de pages : c'est alors une seconde requête, à écrire à
part.

### E. Une liste vide est une réponse, pas une erreur

Un filtre qui ne retient rien rend `[]` avec un `200`. Le `404` est réservé à une
ressource nommée qui n'existe pas : `/reservations/42` quand la ligne 42 n'est pas là, ou
`/salles/42/reservations` quand la salle 42 n'est pas là. Un client qui interroge une
collection filtre un ensemble ; un ensemble vide est un résultat.

La confusion coûte cher en pratique : une API qui répond `404` sur une liste vide oblige
chaque client à traiter un cas d'erreur qui n'en est pas un, et brouille la lecture des
tableaux de bord. Mesuré sur une base neuve : `GET /salles` rend `200` et `[]`, et
`GET /salles/1/reservations` rend `200` et `[]` dès que la salle 1 existe.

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

Sans ce test, la route de suppression lèverait une `AttributeError` sur `None`, devenue
un `500`. Un `500` dit "mon serveur a un défaut" ; ici, c'est le client qui vise une
ressource inexistante. Le code de statut n'est pas un détail de style : il décide qui va
chercher la cause.

Le corps d'un `404` ne suit pas l'enveloppe des refus métier, et c'est voulu : mesuré, il
vaut `{"detail": "Réservation inconnue"}`. Une adresse qui ne mène nulle part n'est pas
un refus du domaine, et aucun client ne doit confondre les deux.

### B. Doublon et recouvrement : deux règles, pas une

La contrainte d'unicité du point I.B refuse deux réservations de la même salle au même
début. Elle ne refuse pas deux réservations qui se recouvrent partiellement : `10:00` et
`10:30` sont deux débuts distincts, et la table les accepte. Le recouvrement est donc une
règle du code, appuyée sur une requête.

```python
# main.py
def salle_libre(session: Session, salle_id: int, debut: datetime, fin: datetime) -> bool:
    """Deux plages se recouvrent si chacune commence avant que l'autre ne finisse."""
    statement = select(Reservation).where(
        Reservation.salle_id == salle_id,
        Reservation.debut < fin,
        Reservation.fin > debut,
    )
    return session.exec(statement).first() is None
```

La route de création complète, avec les trois refus qu'elle peut produire.

```python
@app.post("/reservations", response_model=ReservationRead, status_code=201)
def creer_reservation(
    donnees: ReservationCreate,
    session: Annotated[Session, Depends(get_session)],
) -> Reservation:
    """Crée une réservation, ou répond 404, 409 selon ce qui l'empêche."""
    salle = session.get(Salle, donnees.salle_id)
    if salle is None:
        raise HTTPException(status_code=404, detail="Salle inconnue")

    if donnees.effectif > salle.capacite:
        raise CapaciteDepassee(
            f"La salle {salle.nom} accueille au plus {salle.capacite} personnes."
        )

    if not salle_libre(session, donnees.salle_id, donnees.debut, donnees.fin):
        raise SalleIndisponible("Cette salle est déjà réservée sur cette plage.")

    reservation = Reservation.model_validate(donnees)
    session.add(reservation)
    try:
        session.commit()
    except IntegrityError as erreur:
        session.rollback()
        raise SalleIndisponible("Cette salle est déjà réservée à cet instant.") from erreur

    session.refresh(reservation)
    return reservation
```

Les deux règles métier héritent de l'exception métier du cours, `ErreurMetier`, et le
gestionnaire enregistré sur cette classe de base les attrape sans modification : il rend le
corps `code` et `message` et le statut `409` déclaré dans la classe.

Trois gestes de la trappe, dans cet ordre.

1. **`rollback()` d'abord.** Après une erreur, la transaction est avortée côté base mais
   la session garde un état incohérent ; sans `rollback`, la session reste inutilisable
   pour la suite de la requête, et l'erreur suivante sera incompréhensible.
2. **`409` ensuite.** Le conflit porte sur l'état de la base, pas sur la forme du corps :
   `422` serait faux, le corps est valide. `400` serait faux aussi, la requête est bien
   formée.
3. **`from erreur` pour finir.** La cause d'origine reste attachée à l'exception levée,
   ce qui la fait apparaître dans les journaux côté serveur sans la faire fuiter dans la
   réponse.

L'ordre des deux contrôles, capacité puis disponibilité, est un choix : une demande qui
violerait les deux règles reçoit `capacite_depassee`. Ce qui ne se choisit pas, c'est de
n'en écrire aucun des deux et de laisser la base refuser.

### C. Pourquoi vérifier avant d'insérer ne suffit pas

On écrit souvent ceci :

```python
existe = session.exec(
    select(Reservation)
    .where(Reservation.salle_id == donnees.salle_id)
    .where(Reservation.debut == donnees.debut)
).first()

if existe is not None:
    raise SalleIndisponible("Cet instant est déjà réservé dans cette salle")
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
| corps incomplet, type faux, champ hors bornes, plage inversée | `422` | sa charge utile est invalide, à corriger |
| identifiant inconnu dans l'URL, salle visée absente | `404` | la ressource visée n'existe pas |
| corps valide, mais contredit l'état de la base | `409` | sa demande est correcte, le moment ne l'est pas |

Les trois corps, mesurés sur cette installation. Le `422` porte l'enveloppe unique des
refus, avec la liste des champs en cause.

```json
{
  "code": "validation",
  "message": "Le corps de la requête ne respecte pas le contrat.",
  "details": [
    {"champ": "corps", "message": "Value error, la fin doit être postérieure au début"}
  ]
}
```

Les trois refus métier portent leur code et leur message, sans autre clé.

| Code | Message mesuré |
| --- | --- |
| `salle_indisponible` | Cette salle est déjà réservée sur cette plage. |
| `capacite_depassee` | La salle Atelier accueille au plus 8 personnes. |
| `annulation_tardive` | Cette réservation a déjà commencé, elle ne s'annule plus. |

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
client, il prend une colonne traduite depuis un paramètre, comme au point IV.C.

### B. Relations et chargement différé

La relation entre les deux tables est celle du point I.B : `Salle.reservations` et
`Reservation.salle`, reliées par `back_populates`, la clé étrangère du côté de la
réservation. La navigation qui en résulte est commode à l'écriture et coûteuse à
l'exécution, parce qu'elle charge à la demande.

```python
# Cent réservations sur cent salles : cent une requêtes
for reservation in session.exec(select(Reservation)).all():
    print(reservation.salle.nom)
```

C'est le problème dit du N+1 : une requête pour la liste, puis une par élément. Mesuré,
le compte dépend des données : cent réservations sur cinq salles donnent six requêtes,
parce que la session se souvient d'une salle déjà lue ; cent réservations sur cent salles
en donnent cent une. Les données rendues sont justes, le coût ne l'est pas, et rien ne le
signale.

La réponse consiste à demander les objets liés en même temps que la liste.

```python
from sqlalchemy.orm import selectinload

statement = select(Reservation).options(selectinload(Reservation.salle))
reservations = session.exec(statement).all()
```

`selectinload` émet une seconde requête qui charge toutes les salles concernées en une
fois. Mesuré sur les deux jeux de données ci-dessus : deux requêtes, quel que soit le
nombre de lignes.

Le chargement différé se paie aussi en sortie de session : lire `reservation.salle` sur
un objet détaché, une fois la session fermée, lève une erreur de chargement. C'est un
symptôme utile : il indique presque toujours qu'un objet a été rendu hors de la session
qui l'a chargé, et que la route doit charger ce qu'elle va sérialiser.

### C. Supprimer un parent qui a des enfants

Une salle qui porte encore des réservations ne se supprime pas. Trois acteurs décident
du résultat, et les confondre est la source de la plupart des surprises.

- **La base** applique l'action déclarée sur la clé étrangère : `RESTRICT` refuse,
  `CASCADE` supprime en chaîne, `SET NULL` détache. Sans déclaration, elle applique son
  propre défaut, et ce défaut n'est pas le même d'un moteur à l'autre.
- **L'ORM** décide de ce qu'il envoie. Sans `passive_deletes`, il détache les enfants
  avant de supprimer le parent, en mettant leur clé étrangère à `NULL` : le `RESTRICT` de
  la base ne voit alors plus rien à protéger, et la suppression passe. `passive_deletes`
  à `"all"` lui dit de ne pas s'en mêler, et de laisser la base trancher.
- **Votre code** traduit le refus en réponse, comme il traduit un doublon.

Le contrat de cette API ne porte pas de route de suppression de salle, précisément parce
que cette suppression n'a pas de sens tant que des réservations existent. La mécanique
s'observe donc à la session, et elle est mesurée : `session.delete()` sur une salle qui
porte une réservation, puis `commit`, lève une `IntegrityError` dont le message est
`FOREIGN KEY constraint failed`, et la salle est toujours en base après le `rollback`.

```python
salle = session.get(Salle, salle_id)
session.delete(salle)
try:
    session.commit()
except IntegrityError as erreur:
    session.rollback()
    raise HTTPException(
        status_code=409,
        detail="Des réservations sont encore rattachées à cette salle",
    ) from erreur
```

Le `409` est ici la traduction d'une règle de modélisation en réponse HTTP : le client
doit d'abord traiter les réservations, puis revenir. Le message le dit, et c'est tout ce
qu'une API peut faire de mieux dans ce cas.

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

Voici le point de départ : les salles en mémoire, dans la forme du chapitre 06. Vous le
portez sur SQLModel, avec la table des salles, la table des réservations et sa clé
étrangère.

```python
# Le point de départ, à porter
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

salles: dict[int, dict] = {
    1: {"nom": "Atelier", "capacite": 8},
    2: {"nom": "Amphi", "capacite": 120},
}
prochain_id = 3


class SalleCreate(BaseModel):
    nom: str
    capacite: int


@app.get("/salles")
def lister_salles() -> list[dict]:
    return [{"id": identifiant, **salle} for identifiant, salle in salles.items()]


@app.post("/salles", status_code=201)
def creer_salle(donnees: SalleCreate) -> dict:
    global prochain_id
    salle = {"id": prochain_id, **donnees.model_dump()}
    salles[prochain_id] = salle
    prochain_id += 1
    return salle


@app.get("/salles/{salle_id}")
def lire_salle(salle_id: int) -> dict:
    if salle_id not in salles:
        raise HTTPException(status_code=404, detail="Salle inconnue")
    return {"id": salle_id, **salles[salle_id]}
```

Écrivez ensuite les quatre routes de la réservation : création, lecture par identifiant,
annulation, et liste des réservations d'une salle. Une réservation porte la salle visée,
un début et une fin horodatés avec décalage horaire, un demandeur et un effectif.

Trois règles s'appliquent, avec l'enveloppe de refus du cours : une salle inconnue rend
`404` ; un effectif supérieur à la capacité de la salle rend `409` avec le code
`capacite_depassee` ; deux réservations qui se recouvrent dans la même salle rendent
`409` avec le code `salle_indisponible`. Une annulation qui vise une réservation déjà
commencée rend `409` avec le code `annulation_tardive`.

<details>
<summary>Corrigé - Exercice 21</summary>

Les deux premiers fichiers sont ceux du chapitre : `database.py` au point I.C et
`erreurs.py` au chapitre 07, avec les trois sous-classes de `ErreurMetier` que l'énoncé
nomme. Le modèle et les schémas changent, puisque la réservation entre dans le domaine.

```python
# modeles.py
from datetime import datetime

from pydantic import model_validator
from sqlalchemy import CheckConstraint, UniqueConstraint
from sqlmodel import Field, Relationship, SQLModel


class SalleBase(SQLModel):
    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1, le=500)


class Salle(SalleBase, table=True):
    id: int | None = Field(default=None, primary_key=True)
    reservations: list["Reservation"] = Relationship(
        back_populates="salle",
        passive_deletes="all",
    )
    __table_args__ = (
        CheckConstraint("length(nom) BETWEEN 1 AND 60", name="ck_salle_nom"),
        CheckConstraint("capacite BETWEEN 1 AND 500", name="ck_salle_capacite"),
    )


class ReservationBase(SQLModel):
    salle_id: int = Field(foreign_key="salle.id", ondelete="RESTRICT", gt=0)
    debut: datetime
    fin: datetime
    demandeur: str = Field(min_length=1, max_length=80)
    effectif: int = Field(ge=1)

    @model_validator(mode="after")
    def verifier_la_plage(self) -> "ReservationBase":
        """Exige un décalage horaire, et une fin postérieure au début."""
        if self.debut.tzinfo is None or self.fin.tzinfo is None:
            raise ValueError("un horodatage doit porter son décalage horaire")
        if self.fin <= self.debut:
            raise ValueError("la fin doit être postérieure au début")
        return self


class Reservation(ReservationBase, table=True):
    id: int | None = Field(default=None, primary_key=True)
    salle: Salle | None = Relationship(back_populates="reservations")
    __table_args__ = (
        UniqueConstraint("salle_id", "debut", name="uq_reservation_salle_debut"),
        CheckConstraint("fin > debut", name="ck_reservation_fin_apres_debut"),
        CheckConstraint("effectif >= 1", name="ck_reservation_effectif"),
    )
```

```python
# schemas.py
from sqlmodel import SQLModel

from modeles import ReservationBase, SalleBase


class SalleCreate(SalleBase):
    """Ce que le client envoie pour créer une salle."""


class SalleRead(SalleBase):
    id: int


class ReservationCreate(ReservationBase):
    """Ce que le client envoie pour réserver."""


class ReservationRead(ReservationBase):
    id: int
```

```python
# main.py
from datetime import datetime, timezone
from typing import Annotated

from fastapi import Depends, HTTPException, Query
from sqlalchemy.exc import IntegrityError
from sqlmodel import Session, select

from database import get_session
from erreurs import AnnulationTardive, CapaciteDepassee, SalleIndisponible
from modeles import Reservation, Salle
from schemas import ReservationCreate, ReservationRead, SalleCreate, SalleRead

COLONNES_TRIABLES = {"nom": Salle.nom, "capacite": Salle.capacite}


def salle_libre(session: Session, salle_id: int, debut: datetime, fin: datetime) -> bool:
    """Deux plages se recouvrent si chacune commence avant que l'autre ne finisse."""
    statement = select(Reservation).where(
        Reservation.salle_id == salle_id,
        Reservation.debut < fin,
        Reservation.fin > debut,
    )
    return session.exec(statement).first() is None


@app.post("/salles", response_model=SalleRead, status_code=201)
def creer_salle(
    donnees: SalleCreate,
    session: Annotated[Session, Depends(get_session)],
) -> Salle:
    salle = Salle.model_validate(donnees)
    session.add(salle)
    session.commit()
    session.refresh(salle)
    return salle


@app.get("/salles", response_model=list[SalleRead])
def lister_salles(
    session: Annotated[Session, Depends(get_session)],
    capacite_min: int | None = None,
    tri: str = "nom",
    offset: int = 0,
    limit: Annotated[int, Query(ge=1, le=100)] = 10,
) -> list[Salle]:
    statement = select(Salle)
    if capacite_min is not None:
        statement = statement.where(Salle.capacite >= capacite_min)
    colonne = COLONNES_TRIABLES.get(tri, Salle.nom)
    statement = statement.order_by(colonne).offset(offset).limit(limit)
    return list(session.exec(statement).all())


@app.get("/salles/{salle_id}/reservations", response_model=list[ReservationRead])
def lister_reservations_de_la_salle(
    salle_id: int,
    session: Annotated[Session, Depends(get_session)],
    apres: datetime | None = None,
    avant: datetime | None = None,
) -> list[Reservation]:
    if session.get(Salle, salle_id) is None:
        raise HTTPException(status_code=404, detail="Salle inconnue")
    statement = select(Reservation).where(Reservation.salle_id == salle_id)
    if apres is not None:
        statement = statement.where(Reservation.debut >= apres)
    if avant is not None:
        statement = statement.where(Reservation.debut < avant)
    return list(session.exec(statement.order_by(Reservation.debut)).all())


@app.post("/reservations", response_model=ReservationRead, status_code=201)
def creer_reservation(
    donnees: ReservationCreate,
    session: Annotated[Session, Depends(get_session)],
) -> Reservation:
    salle = session.get(Salle, donnees.salle_id)
    if salle is None:
        raise HTTPException(status_code=404, detail="Salle inconnue")
    if donnees.effectif > salle.capacite:
        raise CapaciteDepassee(
            f"La salle {salle.nom} accueille au plus {salle.capacite} personnes."
        )
    if not salle_libre(session, donnees.salle_id, donnees.debut, donnees.fin):
        raise SalleIndisponible("Cette salle est déjà réservée sur cette plage.")
    reservation = Reservation.model_validate(donnees)
    session.add(reservation)
    try:
        session.commit()
    except IntegrityError as erreur:
        session.rollback()
        raise SalleIndisponible("Cette salle est déjà réservée à cet instant.") from erreur
    session.refresh(reservation)
    return reservation


@app.get("/reservations/{reservation_id}", response_model=ReservationRead)
def lire_reservation(
    reservation_id: int,
    session: Annotated[Session, Depends(get_session)],
) -> Reservation:
    reservation = session.get(Reservation, reservation_id)
    if reservation is None:
        raise HTTPException(status_code=404, detail="Réservation inconnue")
    return reservation


@app.delete("/reservations/{reservation_id}", status_code=204)
def annuler_reservation(
    reservation_id: int,
    session: Annotated[Session, Depends(get_session)],
) -> None:
    reservation = session.get(Reservation, reservation_id)
    if reservation is None:
        raise HTTPException(status_code=404, detail="Réservation inconnue")
    if reservation.debut <= datetime.now(timezone.utc):
        raise AnnulationTardive("Cette réservation a déjà commencé, elle ne s'annule plus.")
    session.delete(reservation)
    session.commit()
```

Le point de départ portait une lecture d'une salle par identifiant : elle ne figure pas
au contrat de cette API, où la seule lecture par identifiant porte sur une réservation et
où la liste des salles suffit au cas d'usage. Elle disparaît du portage, et c'est une
décision de contrat, pas un oubli.

Ce corrigé a été exécuté : quatorze tests couvrent les six routes et leurs refus, du
`422` de validation aux trois codes métier, en passant par les contraintes de la base et
le compte de requêtes du chargement différé. Tous passent, et les codes rendus sont ceux
du tableau du point V.D.

**La consigne facultative.** Écrire le test qui prouve que deux réservations contiguës,
fin de l'une égale au début de l'autre, ne sont pas refusées : c'est la différence entre
un recouvrement et une succession.

</details>

### Exercice 22 - Vérifier 404, 409 et liste vide

Le script ci-dessous interroge une API qui tourne sur `127.0.0.1:8000`, base vide au
départ. Lancez-le sur votre application, puis dites, pour chaque appel, ce que le statut
et le corps vous apprennent sur la route qui a répondu.

```python
# verifie.py
import httpx

BASE = "http://127.0.0.1:8000"

salle = {"nom": "Atelier", "capacite": 8}

reservation = {
    "salle_id": 1,
    "debut": "2027-01-12T09:00:00+02:00",
    "fin": "2027-01-12T11:00:00+02:00",
    "demandeur": "Camille Roy",
    "effectif": 4,
}


def appel(methode: str, chemin: str, **kwargs) -> httpx.Response:
    reponse = httpx.request(methode, f"{BASE}{chemin}", **kwargs)
    print(methode, chemin, reponse.status_code, reponse.text[:120])
    return reponse


# 1. la base est vide au demarrage
appel("GET", "/salles")

# 2. la salle qui portera les reservations
appel("POST", "/salles", json=salle)

# 3. la collection d'une salle sans reservation
appel("GET", "/salles/1/reservations")

# 4. une creation qui doit aboutir
appel("POST", "/reservations", json=reservation)

# 5. la meme salle, une heure plus tard : les deux plages se recouvrent
appel(
    "POST",
    "/reservations",
    json={**reservation, "debut": "2027-01-12T10:00:00+02:00",
          "fin": "2027-01-12T12:00:00+02:00"},
)

# 6. un effectif au-dela de la capacite de la salle
appel(
    "POST",
    "/reservations",
    json={**reservation, "debut": "2027-01-12T14:00:00+02:00",
          "fin": "2027-01-12T15:00:00+02:00", "effectif": 9},
)

# 7. une ligne absente
appel("GET", "/reservations/9999")

# 8. une suppression d'une ligne absente
appel("DELETE", "/reservations/9999")

# 9. une plage inversee
appel(
    "POST",
    "/reservations",
    json={**reservation, "debut": "2027-01-12T16:00:00+02:00",
          "fin": "2027-01-12T15:00:00+02:00"},
)

# 10. un horodatage sans decalage horaire
appel(
    "POST",
    "/reservations",
    json={**reservation, "debut": "2027-01-12T17:00:00", "fin": "2027-01-12T18:00:00"},
)

# 11. une reservation dont le debut est deja passe
appel(
    "POST",
    "/reservations",
    json={**reservation, "debut": "2026-12-01T09:00:00+01:00",
          "fin": "2026-12-01T10:00:00+01:00"},
)

# 12. son annulation, refusee : elle a commence
appel("DELETE", "/reservations/2")

# 13. l'annulation de la reservation a venir, acceptee
appel("DELETE", "/reservations/1")
```

<details>
<summary>Corrigé - Exercice 22</summary>

La sortie réelle du script, sur le corrigé de l'exercice 21 et une base neuve, avec
httpx 0.29.0.

```text
GET /salles 200 []
POST /salles 201 {"nom":"Atelier","capacite":8,"id":1}
GET /salles/1/reservations 200 []
POST /reservations 201 {"salle_id":1,"debut":"2027-01-12T07:00:00Z","fin":"2027-01-12T09:00:00Z","demandeur":"Camille Roy","effectif":4,"id":1}
POST /reservations 409 {"code":"salle_indisponible","message":"Cette salle est déjà réservée sur cette plage."}
POST /reservations 409 {"code":"capacite_depassee","message":"La salle Atelier accueille au plus 8 personnes."}
GET /reservations/9999 404 {"detail":"Réservation inconnue"}
DELETE /reservations/9999 404 {"detail":"Réservation inconnue"}
POST /reservations 422 {"code":"validation","message":"Le corps de la requête ne respecte pas le contrat.","details":[{"champ":"corps","message
POST /reservations 422 {"code":"validation","message":"Le corps de la requête ne respecte pas le contrat.","details":[{"champ":"corps","message
POST /reservations 201 {"salle_id":1,"debut":"2026-12-01T08:00:00Z","fin":"2026-12-01T09:00:00Z","demandeur":"Camille Roy","effectif":4,"id":2}
DELETE /reservations/2 409 {"code":"annulation_tardive","message":"Cette réservation a déjà commencé, elle ne s'annule plus."}
DELETE /reservations/1 204
```

Ce que la sortie établit, appel par appel.

| Appel | Ce qu'il vérifie |
| --- | --- |
| 1 et 3 | une collection vide rend `200` et `[]`, jamais `404` |
| 2 | la base attribue l'identifiant, le client ne le fournit pas |
| 4 | l'aller-retour horaire : `09:00+02:00` sort à `07:00:00Z` |
| 5 | le recouvrement est refusé par le code, avec son code métier |
| 6 | la capacité vient de la ligne de la salle, pas du corps envoyé |
| 7 et 8 | l'absence rend `404` avec la clé `detail`, sans enveloppe métier |
| 9 et 10 | la validation rend `422` avec l'enveloppe unique des refus |
| 11 et 12 | l'annulation est jugée sur l'heure du début, pas sur la date d'envoi |
| 13 | une annulation acceptée rend un corps de zéro octet |

Les corps des deux `422` sont tronqués à cent vingt caractères par le script : le premier
porte le message `Value error, la fin doit être postérieure au début`, le second
`Value error, un horodatage doit porter son décalage horaire`, tous deux sur le champ
`corps`.

**La consigne facultative.** Rejouer le script deux fois de suite sans vider la base : les
appels 1 à 4 changent de réponse, et ce n'est pas un défaut du script mais la preuve que
l'état de la base fait partie de la réponse.

</details>

---

[← Chapitre précédent](09-sqlmodel-tables-relations.md) · [Sommaire](Readme.md) · [Chapitre suivant →](11-configuration-structure-projet.md)
