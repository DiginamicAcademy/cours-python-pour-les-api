[← Chapitre précédent](10-crud-persistant-requetes.md) · [Sommaire](Readme.md) · [Chapitre suivant →](12-tests-de-base-pytest-testclient.md)

# 11 - Configuration et structure d'un projet d'API

**Le modèle évolue.** Ce chapitre n'ajoute aucune route, mais il change ce que le
chapitre 10 laissait hors de la base. Autant le dire avant de lire le code, sinon le
travail du chapitre précédent semble avoir disparu. Trois écarts, et une colonne qui
change de nature.

- **La salle devient une table.** Le chapitre 10 renvoyait à une salle par un
  identifiant, sans rien persister de la salle elle-même : `salle_id` y était un
  entier ordinaire, qu'aucune contrainte ne reliait à quoi que ce soit. Les salles
  du chapitre 06, elles, vivent encore dans le dictionnaire `SALLES`. `Salle`
  rejoint ici `Reservation` dans la base, avec son nom et sa capacité, et
  `salle_id` devient une clé étrangère déclarée vers `salle.id`. Déclarée, pas
  encore garantie : SQLite ne fait respecter une clé étrangère qu'avec
  `PRAGMA foreign_keys=ON`, comme le rappelle le § VI.C du chapitre 10 ;
- **la réservation gagne sa fin.** `debut` et `duree_minutes` cèdent la place à
  `debut` et `fin`. La réservation porte ses deux bornes, et la durée se calcule au
  lieu de se stocker ;
- **l'unicité ne bouge pas, ce qu'elle compare si.** La contrainte du chapitre 10
  portait sur le couple `(salle_id, debut)` ; elle est reprise à l'identique au
  § II.C, sur la même paire de colonnes. Ce qui change n'est pas la paire, c'est ce
  que `salle_id` désigne : un entier comparé devient une référence à une ligne de
  `salle`.

Les quatre colonnes de la réservation restent celles du chapitre 10 : la salle, les
deux bornes, le demandeur et l'effectif. Seule la façon de désigner la salle change.

Le `409` du chapitre 10 reste donc juste : il traduisait la violation de cette
contrainte, et la violation existe toujours, sur les deux mêmes colonnes. Ce qui
change, c'est ce que la base compare, pas le raisonnement qui rattrape l'erreur. La
route du § II.A ne la rattrape pas, en revanche : raccourcie pour la lecture, elle
laisse remonter un `500` sur un doublon. La trappe `IntegrityError` du chapitre 10
s'y recolle telle quelle le jour où l'on y tient.

La base du chapitre 10, `reservations.db`, n'a pas de table `salle`, et sa table
`reservation` n'a pas de colonne `fin` : ce chapitre part d'un fichier neuf,
`data/app.db` (§ III.B), plutôt que de convertir l'ancien. Convertir une base qui
contient déjà des lignes est une migration, et elle n'est pas au programme de ce
parcours.

## Objectifs

L'API de réservation fonctionne, et elle tient dans un seul fichier. Ce chapitre ne
lui ajoute aucune route : il la range. Une arborescence lisible, des routeurs par
ressource, des paramètres sortis du code et une session injectée plutôt que
recopiée. Ce sont les gestes qui rendent la suite possible, à commencer par les
tests.

À l'issue de ce chapitre, vous serez capable de :

- décrire une arborescence de projet et la responsabilité de chaque dossier ;
- découper une application en routeurs montés par `include_router` ;
- lire une configuration depuis l'environnement et livrer un `.env.example` ;
- distinguer une valeur de développement d'un secret, et placer chacun ;
- injecter une session de base avec `Depends` au lieu de l'ouvrir dans chaque route ;
- démontrer qu'importer votre application n'ouvre aucune connexion.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Arborescence minimale](#11-i-arborescence-minimale)
- [II. Routeurs, schémas, modèles et services](#11-ii-routeurs-schémas-modèles-et-services)
- [III. Configuration par variables d'environnement](#11-iii-configuration-par-variables-denvironnement)
- [IV. Valeurs de développement non sensibles](#11-iv-valeurs-de-développement-non-sensibles)
- [V. Dépendance de session](#11-v-dépendance-de-session)
- [VI. Éviter les effets de bord à l'import](#11-vi-éviter-les-effets-de-bord-à-limport)
- [Exercices](#11-exercices)

<a id="11-i-arborescence-minimale"></a>

## I. Arborescence minimale

### A. Ce qui se dégrade quand tout tient dans un fichier

Un fichier unique n'est pas un défaut en soi : c'est même la bonne forme pour une
API de trois routes. Il devient gênant pour trois raisons précises, et aucune
n'est un nombre de lignes.

- **Les routes se cherchent.** Vous ouvrez le fichier, puis vous utilisez la
  recherche de l'éditeur pour retrouver `@app.post`. La table des routes n'est
  plus lisible d'un coup d'oeil.
- **Les responsabilités se mélangent.** La chaîne de connexion côtoie les règles
  métier ; modifier un paramètre de déploiement oblige à relire du code qui n'a
  rien à voir.
- **Le code se répète.** `with Session(engine) as session:` revient dans chaque
  route, et la moindre évolution de ce bloc demande autant de modifications.

Le troisième point est le plus coûteux, parce qu'il ne se voit pas : chaque copie
est une occasion d'oublier `commit()`, `refresh()` ou la fermeture.

### B. Une responsabilité par dossier

Voici l'arborescence du projet de réservation, celle que les exercices
construisent :

```text
reservation/
├── app/
│   ├── __init__.py
│   ├── main.py              # crée l'application et monte les routeurs
│   ├── conf/
│   │   ├── __init__.py
│   │   └── settings.py      # paramètres lus dans l'environnement
│   ├── db/
│   │   ├── __init__.py
│   │   ├── session.py       # moteur et dépendance de session
│   │   └── init.py          # création du schéma, appelée à la main
│   ├── models/
│   │   ├── __init__.py
│   │   ├── salle.py         # table et schémas d'échange
│   │   └── reservation.py
│   └── routers/
│       ├── __init__.py
│       ├── salles.py
│       └── reservations.py
├── tests/
│   └── test_reservations.py
├── .env.example
├── .gitignore
├── requirements.txt
└── requirements-dev.txt
```

Chaque dossier a une responsabilité, et rien d'autre :

| Dossier | Responsabilité | Ce qu'il ne fait pas |
| --- | --- | --- |
| `app/routers/` | exposer des routes HTTP | écrire du SQL, lire l'environnement |
| `app/models/` | décrire les tables et les schémas d'échange | ouvrir une session, connaître une route |
| `app/db/` | fournir un moteur et une session | contenir des routes ou des règles métier |
| `app/conf/` | lire la configuration | décider quoi faire d'une base absente |

Deux règles de nommage évitent les mauvaises surprises :

- chaque dossier importé est un paquet, donc il porte un `__init__.py` ; sans lui,
  `from app.routers import reservations` échoue ;
- un dossier dont vous ne savez pas nommer la responsabilité en une phrase est un
  dossier à supprimer, pas à remplir.

L'arborescence annonce deux fichiers de dépendances. Voici leur contenu, donné une
fois pour tout le parcours : les chapitres suivants y renvoient sans le réécrire.

```text
# requirements.txt
fastapi
uvicorn[standard]
sqlmodel==0.0.50
python-dotenv
```

```text
# requirements-dev.txt
-r requirements.txt
pytest
httpx
```

`requirements-dev.txt` reprend le premier par `-r requirements.txt`, puis ajoute ce
qui ne sert qu'à développer : `pytest`, et `httpx`, dont le client de test de
FastAPI a besoin (chapitre 12). Une installation de travail tient donc en une
commande, `pip install -r requirements-dev.txt`, qui couvre les deux fichiers.

L'épingle `sqlmodel==0.0.50` n'est pas décorative : c'est la pile du banc
d'exécution du cours, et toutes les sorties citées viennent de ce banc. Une
version antérieure range l'horodatage tel qu'il arrive, décalage perdu, et le
rend sans fuseau : une réservation envoyée à `09:00+01:00` se relit `09:00`,
que le validateur du socle refuse ensuite. Celle-ci convertit le décalage en
temps universel coordonné et le restitue, et c'est ce qui rend reproductibles
les sorties des chapitres 10 et 12.

Ce fichier s'engendre plutôt qu'il ne s'écrit de mémoire :

```bash
python -m pip freeze > requirements.txt
```

`freeze` liste tout ce que l'environnement contient, dépendances transitives
comprises. La sortie se relit ensuite : on retire ce qui n'est pas un besoin de
l'application, on épingle ce qui doit l'être. Recopié à la main, le fichier
oublie une dépendance, et le projet ne s'installe plus sur une autre machine.

### C. L'interpréteur et le dossier de travail

Deux réglages décident si le projet démarre, et aucun ne se voit dans le code.

L'interpréteur d'abord : l'éditeur doit pointer celui du `.venv`, pas celui du
système. Sinon `from fastapi import FastAPI` échoue alors que l'installation a
réussi, et le message d'erreur parle d'un module absent, pas d'un mauvais
interpréteur.

Le dossier de travail ensuite : il doit être la racine du projet, celle qui
contient `app/`. C'est lui qui décide de la résolution des imports absolus. Un
serveur lancé depuis `app/` au lieu de la racine rend
`ModuleNotFoundError: No module named 'app'`, alors que la commande est
correcte.

### D. Ce qu'on ne crée pas

Une arborescence grossit par imitation : un projet vu ailleurs a six dossiers,
donc on en crée six. Le critère est ailleurs.

- **Pas de `services/` pour une route qui ne fait qu'un `session.get()`.** Une
  couche qui se contente de transmettre ajoute un fichier à lire et ne supprime
  aucune décision.
- **Pas de classe abstraite tant qu'il n'existe qu'une implémentation.** Un
  contrat à une seule version est une hypothèse, pas une abstraction.
- **Pas de `utils.py`.** Un fourre-tout attire tout ce qu'on ne sait pas ranger ;
  il grossit jusqu'à devenir le dossier qu'on n'ose plus ouvrir. Nommez le besoin
  (`dates.py`, `pagination.py`) ou laissez le code où il sert.

Le chapitre 10 a déjà montré qu'un CRUD persistant tient dans un fichier. La
structure ajoute ce qui manque quand deux personnes y touchent : des frontières.

<a id="11-ii-routeurs-schémas-modèles-et-services"></a>

## II. Routeurs, schémas, modèles et services

### A. Un routeur par ressource

Un routeur (`APIRouter`) est un groupe de routes déclaré dans son propre module,
puis monté sur l'application. Il porte son préfixe et son étiquette, ce qui évite
de les répéter sur chaque route.

```python
# app/routers/reservations.py
"""Routes de la ressource réservation."""

from fastapi import APIRouter, HTTPException, status
from sqlmodel import select

from app.db.session import SessionDep
from app.models import Reservation, ReservationCreate, ReservationRead

router = APIRouter(prefix="/reservations", tags=["réservations"])


@router.get("", response_model=list[ReservationRead])
def lister(session: SessionDep) -> list[Reservation]:
    return list(session.exec(select(Reservation)).all())


@router.get("/{reservation_id}", response_model=ReservationRead)
def lire(reservation_id: int, session: SessionDep) -> Reservation:
    reservation = session.get(Reservation, reservation_id)
    if reservation is None:
        raise HTTPException(
            status_code=status.HTTP_404_NOT_FOUND,
            detail="Réservation inconnue",
        )
    return reservation


@router.post(
    "",
    response_model=ReservationRead,
    status_code=status.HTTP_201_CREATED,
)
def creer(payload: ReservationCreate, session: SessionDep) -> Reservation:
    reservation = Reservation(**payload.model_dump())
    session.add(reservation)
    session.commit()
    session.refresh(reservation)
    return reservation
```

Deux détails de forme, qui se paient plus tard quand on les découvre en
production :

- le chemin vide `""` donne exactement `/reservations`. Avec `"/"`, l'adresse
  deviendrait `/reservations/` et un appel à `/reservations` recevrait une
  redirection 307 vers la variante avec barre finale ;
- `SessionDep` remplace la signature `session: Session = Depends(get_session)`
  (§ V) : la route ne nomme plus la fonction de dépendance, et son type reste
  lisible.

### B. Monter les routeurs dans l'application

`main.py` devient un assemblage : il crée l'application, monte les routeurs, et
ne connaît ni la base ni les modèles.

```python
# app/main.py
"""Assemblage de l'application. Aucun accès à la base dans ce fichier."""

from fastapi import FastAPI

from app.conf.settings import API_PREFIX
from app.routers import reservations, salles

app = FastAPI(title="Réservation de salles")

app.include_router(salles.router, prefix=API_PREFIX)
app.include_router(reservations.router, prefix=API_PREFIX)
```

FastAPI concatène les préfixes dans l'ordre du montage : `API_PREFIX` puis le
préfixe du routeur (`/reservations`). Les deux ensemble donnent l'adresse finale,
et c'est le second qui la nomme aujourd'hui : `API_PREFIX` vaut la chaîne vide par
défaut, donc l'adresse est `/reservations`. Le préfixe de version est une décision
d'exploitation, prise le jour où l'API a des clients à ne pas casser, et ce
parcours ne la prend pas.

Les étiquettes (`tags`) regroupent les routes dans la documentation interactive,
une section par routeur. La liste des routes reste disponible sur `/docs`, et le
schéma complet sur `/openapi.json`.

`app/routers/salles.py` suit le même patron, en lecture seule. Un routeur par
ressource : c'est ce découpage qui rend l'ajout d'une ressource sans effet sur les
autres.

### C. Tables et schémas d'échange

SQLModel permet de déclarer une table et les schémas d'échange dans le même
module, à condition de ne pas les confondre.

```python
# app/models/reservation.py
"""Table réservation et ses schémas d'échange."""

from datetime import datetime

from sqlalchemy import UniqueConstraint
from sqlmodel import Field, SQLModel


class ReservationBase(SQLModel):
    salle_id: int = Field(foreign_key="salle.id")
    debut: datetime
    fin: datetime
    demandeur: str = Field(min_length=1, max_length=80)
    effectif: int = Field(ge=1, le=500)


class Reservation(ReservationBase, table=True):
    id: int | None = Field(default=None, primary_key=True)

    # Une salle ne peut pas être réservée deux fois au même instant.
    __table_args__ = (UniqueConstraint("salle_id", "debut", name="unique_salle_debut"),)


class ReservationCreate(ReservationBase):
    """Ce que le client a le droit d'envoyer."""


class ReservationRead(ReservationBase):
    """Ce que l'API rend, identifiant compris."""

    id: int
```

La contrainte d'unicité du chapitre 10 est reprise ici, sur le même couple
`(salle_id, debut)` : elle est créée avec la table, et c'est elle que la trappe
`IntegrityError` du chapitre 10 traduisait en `409`. La paire de colonnes n'a pas
bougé ; ce que `salle_id` désigne, si : une ligne de `salle`, et non plus un entier
comparé.

La séparation entre la table et les schémas n'est pas décorative. En acceptant
`Reservation` en entrée, l'API laisserait le client imposer la clé primaire : la
ligne serait créée avec son numéro, ou la requête rendrait `500` avec
`UNIQUE constraint failed` si l'identifiant est déjà pris. Ni l'un ni l'autre n'est
une mise à jour : `session.add()` prépare un `INSERT`, c'est `session.merge()` qui
met à jour une ligne existante. `ReservationCreate` ne contient que les champs que
le client choisit ; `ReservationRead` ajoute ce que le serveur décide. Le chapitre
05 a posé le principe, l'arborescence lui donne un fichier.

`app/models/salle.py` suit la même forme, un cran plus court :

```python
# app/models/salle.py
"""Salle : une table, et le schéma de lecture qui va avec."""

from sqlmodel import Field, SQLModel


class SalleBase(SQLModel):
    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1)


class Salle(SalleBase, table=True):
    id: int | None = Field(default=None, primary_key=True)


class SalleRead(SalleBase):
    id: int
```

`app/models/__init__.py` réexporte les noms, pour que les routeurs écrivent
`from app.models import Reservation` sans connaître le découpage interne :

```python
# app/models/__init__.py
"""Modèles SQLModel : tables et schémas d'échange."""

from app.models.reservation import Reservation, ReservationCreate, ReservationRead
from app.models.salle import Salle, SalleRead

__all__ = [
    "Reservation",
    "ReservationCreate",
    "ReservationRead",
    "Salle",
    "SalleRead",
]
```

### D. Services et repositories, quand ils se justifient

Le découpage complet d'un projet d'entreprise ajoute deux couches sous les
routeurs : les `services/` (règles métier) et les `repositories/` (accès aux
données). Elles ont un sens quand une règle est appelée par plusieurs routes,
quand une requête est réutilisée hors d'une route, ou quand la logique doit être
testée sans passer par HTTP.

Tant que ce n'est pas le cas, elles coûtent : deux fichiers à traverser pour lire
une route de dix lignes, et un risque de voir la règle métier remonter dans le
routeur d'un côté, redescendre dans le repository de l'autre.

Le repère pratique : le jour où la même règle apparaît une deuxième fois, on
l'extrait. Pas avant, et pas par principe.

<a id="11-iii-configuration-par-variables-denvironnement"></a>

## III. Configuration par variables d'environnement

### A. Pourquoi sortir les valeurs du code

Une valeur écrite dans un module est recopiée dans le dépôt, dans l'historique
Git, et dans chaque copie du projet. Trois conséquences :

- la même application doit tourner sur le poste de développement et sur un
  serveur avec une autre base : le code n'a pas à changer ;
- une valeur modifiée demande une modification de fichier, donc un commit ;
- une valeur secrète écrite dans le code finit dans l'historique, et l'historique
  ne s'efface pas.

La variable d'environnement règle les trois : le système fournit la valeur au
processus, le code la lit, le dépôt n'en contient rien.

### B. Le fichier .env et load_dotenv

Python ne lit aucun fichier `.env` par lui-même. Il lit l'environnement du
processus. Le fichier `.env` est une commodité de développement, lue par la
bibliothèque `python-dotenv` :

```text
# .env - jamais commité
DATABASE_URL=sqlite:///./data/app.db
SQL_ECHO=true
# Vide : les routes sont nues. Un préfixe de version s'ajoute le jour où l'API a
# des clients à ne pas casser.
API_PREFIX=
```

Le chemin `./data/app.db` remplace le `reservations.db` que le chapitre 10 écrivait à la
racine du projet : en passant au paquet `app/`, la base se range dans un dossier `data/`,
à créer une fois, et que le `.gitignore` exclut. Un chemin relatif se résout depuis le
répertoire où vous lancez la commande, pas depuis le fichier qui le contient.

Un appel à `load_dotenv()` cherche ce fichier et place ses entrées dans
l'environnement du processus. Par défaut, une variable déjà définie dans le vrai
environnement **garde la priorité** sur le fichier : c'est le comportement
souhaitable, le fichier ne servant que de valeurs locales par défaut.

```bash
pip install python-dotenv
```

### C. Un module de configuration en lecture seule

Le module de configuration lit l'environnement une fois, à l'import, et expose des
valeurs déjà typées. Le reste du code n'appelle plus `os.environ`.

```python
# app/conf/settings.py
"""Paramètres de l'application, lus dans l'environnement."""

import os

from dotenv import load_dotenv

# Lit .env s'il existe. Une variable déjà définie dans l'environnement réel
# garde la priorité : le fichier ne sert que de valeurs locales par défaut.
load_dotenv()


def _drapeau(nom: str, defaut: bool = False) -> bool:
    """Lit un booléen d'environnement : "true", "1" ou "oui" valent vrai."""
    valeur = os.environ.get(nom)
    if valeur is None:
        return defaut
    return valeur.strip().lower() in {"1", "true", "oui", "yes"}


# Base SQLite locale : aucune valeur sensible, un repli est acceptable.
DATABASE_URL = os.environ.get("DATABASE_URL", "sqlite:///./data/app.db")

# Préfixe commun à toutes les routes. Vide : les routes sont nues.
API_PREFIX = os.environ.get("API_PREFIX", "")

# Trace des requêtes SQL : confort de développement, jamais en production.
SQL_ECHO = _drapeau("SQL_ECHO")
```

Lire l'environnement à l'import de ce module est acceptable : c'est une opération
locale, sans réseau ni fichier de données. La nuance compte, et le § VI explique
où passe la frontière.

### D. Le .env.example

Le fichier `.env` est propre à chaque machine et ne se commite pas. Ce qui se
commite est sa forme attendue, sans valeurs sensibles : le `.env.example`.

```text
# .env.example - copiez ce fichier en .env, puis adaptez.
# Aucune valeur secrète ici : ce fichier est versionné.

# Chemin de la base SQLite (fichier local, sans identifiants).
DATABASE_URL=sqlite:///./data/app.db

# Trace des requêtes SQL dans la console : true en développement.
SQL_ECHO=true

# Préfixe commun à toutes les routes. Vide : les routes sont nues, un préfixe de
# version s'ajoutant le jour où l'API a des clients à ne pas casser.
API_PREFIX=
```

Le `.gitignore` du projet doit contenir au minimum :

```text
.env
__pycache__/
*.pyc
data/
```

Un nouveau venu lit le `.env.example`, copie, adapte, et démarre. Sans ce fichier,
il lit le code pour deviner les variables, et il en oublie une.

### E. Variable absente : choisir entre silence et erreur

Deux façons de lire l'environnement, et le choix n'est pas anodin.

```python
import os

valeur = os.environ.get("DATABASE_URL")   # None si absente
autre = os.environ["DATABASE_URL"]        # KeyError: 'DATABASE_URL'
```

`os.environ.get` rend `None`, et l'erreur surgit bien plus loin, dans un message
qui parle de `NoneType` et ne nomme pas la variable manquante. `os.environ[...]`
échoue au démarrage, avec le nom de la variable dans le message.

La règle de lecture : un repli quand la valeur par défaut est sans danger (une
base SQLite locale, un préfixe d'API), une erreur franche quand aucune valeur par
défaut n'est acceptable (l'adresse d'une base de production).

<a id="11-iv-valeurs-de-développement-non-sensibles"></a>

## IV. Valeurs de développement non sensibles

### A. Trois familles de valeurs

Toutes les valeurs de configuration ne se traitent pas de la même façon.

| Famille | Exemple | Où elle vit | Versionnée |
| --- | --- | --- | --- |
| constante partagée | nom de l'API, préfixe d'URL | un module, ou une valeur par défaut | oui |
| variable par machine | chemin de la base, port, niveau de trace | `.env`, avec un exemple versionné | la forme, pas la valeur |
| secret | identifiant de base, jeton, clé | coffre ou environnement du serveur | jamais |

Le test est simple : si la valeur change d'une machine à l'autre sans que le code
change, c'est une variable. Si elle doit rester inconnue de toute personne qui lit
le dépôt, c'est un secret. Entre les deux, elle est une constante.

Une valeur de développement non sensible est une valeur que l'on peut lire sans
risque : `sqlite:///./data/app.db`, `8080`, la chaîne vide d'`API_PREFIX`. La base
SQLite du module en est l'exemple parfait, puisqu'elle n'a aucun identifiant.

### B. Trois défauts à ne pas recopier

Trois travers se rencontrent régulièrement dans les projets d'API, et le module
les montre plutôt que de les corriger en silence.

**Un compte d'administration en repli.** Un moteur qui retombe sur un compte
d'administration quand les variables manquent fonctionne sur le poste du
développeur et ouvre un accès complet ailleurs. Un repli de développement doit
être identifiable comme tel, et refusé dès que l'environnement n'est pas local.

**Une trace SQL en production.** `echo=True` écrit chaque requête, valeurs
comprises, dans la sortie du serveur. Utile pour comprendre une requête lente ;
dangereux dès qu'une table contient des données personnelles, puisque la trace
part dans les journaux. C'est pourquoi `SQL_ECHO` est une variable, et non une
constante.

**Deux noms pour la même variable.** Un projet du corpus livre un modèle de
fichier d'environnement qui définit `USERNAME`, `PASSWORD`, `HOST`, `PORT` et
`DATABASE`, tandis que le code lit `DB_USERNAME`, `DB_PASSWORD`, `DB_HOST`,
`DB_PORT` et `DB_NAME`. Les deux listes ne se rencontrent jamais : le code reçoit
`None` partout, sans erreur. Le même projet n'appelait d'ailleurs jamais
`load_dotenv()`, alors que la bibliothèque était installée : le fichier décrit
dans son README n'était pas chargé du tout.

Le nom d'une variable est un contrat entre deux fichiers qui ne se lisent pas
l'un l'autre. Le `.env.example` est ce qui rend l'écart visible ; sans lui, il ne
se découvre qu'au moment où la base refuse la connexion, avec un message qui
parle de la base et non de la variable.

### C. Placer un identifiant dans une adresse de connexion

Une adresse de connexion intercale l'utilisateur et son mot de passe entre le
protocole et l'hôte : les deux sont séparés par un deux-points, et le tout est
suivi d'une arobase. Un mot de passe qui contient lui-même un deux-points, une
arobase, une barre oblique ou une espace casse cette lecture, parce qu'on ne sait
plus où finit le mot de passe. Il s'encode :

```python
from urllib.parse import quote_plus

valeur = "un espace et un : deux-points"
print(quote_plus(valeur))
# un+espace+et+un+%3A+deux-points
```

Deux règles qui découlent de ce qui précède :

- l'adresse complète ne s'affiche jamais, ni dans un journal, ni dans un message
  d'erreur : elle contient le mot de passe ;
- quand l'adresse doit être montrée, on la masque. Pour un message de diagnostic,
  on garde l'hôte et la base, et on remplace le reste.

Pour le module, la question ne se pose pas : SQLite ne prend ni utilisateur ni mot
de passe. C'est aussi pourquoi il est un bon premier terrain, et pourquoi les
identifiants arrivent avec le module de sécurité, en fin de parcours.

<a id="11-v-dépendance-de-session"></a>

## V. Dépendance de session

### A. La fonction génératrice

Une dépendance est une fonction que FastAPI appelle avant la route et dont le
résultat est passé en argument. Pour une session de base, cette fonction est un
générateur : elle ouvre la session, la cède par `yield`, puis reprend son
exécution quand la requête est terminée.

```python
# app/db/session.py
"""Moteur de base et dépendance de session."""

from collections.abc import Iterator
from typing import Annotated

from fastapi import Depends
from sqlmodel import Session, create_engine

from app.conf.settings import DATABASE_URL, SQL_ECHO

# create_engine prépare un pool, sans se connecter : la connexion n'est
# ouverte qu'au premier usage. check_same_thread est propre à SQLite, qui
# refuse par défaut qu'une connexion change de fil d'exécution.
engine = create_engine(
    DATABASE_URL,
    echo=SQL_ECHO,
    connect_args={"check_same_thread": False},
)


def get_session() -> Iterator[Session]:
    """Ouvre une session pour la durée d'une requête, puis la ferme."""
    with Session(engine) as session:
        yield session


SessionDep = Annotated[Session, Depends(get_session)]
```

Trois points valent d'être lus ligne à ligne.

- `create_engine` ne se connecte pas. Il construit un objet qui ouvrira des
  connexions à la demande. C'est `Session(engine)` puis un premier ordre SQL qui
  touchent réellement la base.
- `with Session(engine) as session:` ferme la session à la sortie du bloc, y
  compris si la route lève une exception. Le `session.close()` explicite est donc
  inutile : le contexte s'en charge.
- `check_same_thread` n'existe que pour SQLite. Une route `def` (synchrone) est
  exécutée dans un fil du pool de FastAPI, et SQLite refuse par défaut qu'une
  connexion créée dans un fil serve dans un autre. Avec un autre moteur, ce
  paramètre disparaît.

### B. Injecter la session dans une route

`SessionDep` est un alias de type : `Annotated[Session, Depends(get_session)]`.
FastAPI y voit une dépendance, votre éditeur y voit un `Session`, et la route
n'écrit plus `Depends` :

```python
@router.get("/{reservation_id}", response_model=ReservationRead)
def lire(reservation_id: int, session: SessionDep) -> Reservation:
    ...
```

L'ordre des paramètres suit Python : ceux qui ont une valeur par défaut viennent
après les autres. `SessionDep` en porte une, via `Depends` ; il se place donc
après le corps et les paramètres de chemin.

### C. Ce que la dépendance garantit, et ce qu'elle ne garantit pas

Elle garantit trois choses : une session par requête, une fermeture systématique,
et un point unique à remplacer dans les tests (chapitre 12).

Elle ne garantit rien sur la transaction. `commit()` reste à votre charge, dans la
route ou dans un service, au moment où l'écriture est complète. Une dépendance de
session n'est pas un gestionnaire de transaction.

### D. Le contre-exemple de l'import

Un projet du corpus ouvre sa connexion au chargement du module, avec dix
tentatives espacées de trois secondes :

```python
# extrait du projet d'origine : imports omis (time, OperationalError, create_engine)
max_retries = 10
retry_delay = 3

engine = None
for attempt in range(max_retries):
    try:
        engine = create_engine(CONNECTION_STRING, echo=True)
        with engine.connect() as conn:
            break
    except OperationalError:
        time.sleep(retry_delay)
else:
    raise Exception("Impossible de se connecter après plusieurs tentatives.")
```

Les valeurs sont dans le projet d'origine : dix tentatives, trois secondes
d'attente, soit jusqu'à trente secondes de blocage. Ce bloc s'exécute à l'import,
donc au démarrage du serveur, mais aussi au premier import par un outil qui ne
veut rien savoir de la base : générateur de documentation, outil de typage,
collecte des tests. Le serveur refuse alors de démarrer pour une raison qui
n'appartient pas à la commande lancée.

<a id="11-vi-éviter-les-effets-de-bord-à-limport"></a>

## VI. Éviter les effets de bord à l'import

### A. Ce qu'un import exécute

Importer un module exécute son code de premier niveau, une seule fois, puis le
garde en mémoire dans `sys.modules`. Ce n'est pas un détail de Python : c'est ce
qui rend les effets de bord contagieux. Celui qui importe hérite de tout ce que le
module fait en haut de fichier.

Un `import app.main` peut donc, sans que la ligne le dise :

- ouvrir une connexion à une base ;
- créer ou détruire des tables ;
- attendre trente secondes qu'une base distante réponde ;
- échouer, et rendre le module inutilisable pour tout le reste.

### B. Ce qui a le droit d'être en haut du fichier

| En haut du module | Effet | Verdict |
| --- | --- | --- |
| `DATABASE_URL = os.environ.get(...)` | lit une variable du processus | acceptable |
| `engine = create_engine(...)` | prépare un pool, sans connexion | acceptable |
| `with engine.connect() as conn:` | ouvre une connexion | à proscrire |
| `SQLModel.metadata.create_all(engine)` | se connecte et écrit le schéma | à proscrire |
| `SQLModel.metadata.drop_all(engine)` | supprime les tables | à proscrire sans condition |

La frontière est l'accès à une ressource extérieure : fichier de données, réseau,
base. Lire l'environnement reste local, et c'est pourquoi le module de
configuration du § III peut le faire à l'import.

### C. Où mettre la création du schéma

`create_all` a sa place, mais dans un geste explicite : un module dédié, exécuté
quand on le décide.

```python
# app/db/init.py
"""Création du schéma : appelée explicitement, jamais à l'import."""

from sqlmodel import SQLModel

import app.models  # enregistre les tables dans SQLModel.metadata
from app.db.session import engine


def init_db() -> None:
    """Crée les tables absentes. Ne détruit rien."""
    SQLModel.metadata.create_all(engine)


if __name__ == "__main__":
    init_db()
```

L'appel devient une étape de mise en place, écrite dans le README du projet, et
c'est désormais la seule chose qui crée les tables. Deux commandes, depuis la
racine du projet :

```bash
mkdir -p data          # SQLite crée le fichier, pas le dossier
python -m app.db.init
```

Les deux oublis possibles ont chacun leur message, mesurés sur le projet de ce
chapitre :

- sans le dossier `data/`, l'initialisation s'arrête sur
  `sqlalchemy.exc.OperationalError: (sqlite3.OperationalError) unable to open
  database file`, et la commande rend le code 1 ;
- sans l'initialisation, l'application démarre quand même, et toute route qui
  touche la base rend `500`. Le corps de la réponse est `Internal Server Error` ;
  la cause est dans le journal du serveur, `no such table: reservation` pour les
  réservations et `no such table: salle` pour les salles.

Après les deux, les mêmes routes répondent : `GET /reservations` rend une
liste vide, et `POST` rend `201`.

L'alternative est un `lifespan` passé à `FastAPI(...)`, exécuté au démarrage du
serveur et non à l'import. Les deux se défendent ; le module explicite a
l'avantage de séparer visiblement la préparation du lancement, et de ne rien faire
quand un test importe l'application.

Un `drop_all` à l'import est d'un autre ordre : il détruit le schéma à chaque
rechargement du serveur, et la collecte des tests peut le déclencher avant même
d'avoir choisi la base de test. C'est un geste de remise à zéro, à n'exécuter que
sur une base jetable, et jamais depuis un module importé.

### D. Le vérifier

Le contrôle tient en deux commandes, depuis la racine du projet :

```bash
DATABASE_URL="sqlite:///./preuve.db" python -c "import app.main"
ls preuve.db
```

`ls` doit répondre que le fichier est absent. SQLite crée le fichier au premier
accès réel, donc son existence à cet instant prouverait qu'une connexion a été
ouverte pendant l'import.

Le contre-contrôle : lancez le serveur, appelez une route, et le fichier
apparaît. Il apparaît aussi après `python -m app.db.init`, puisque `create_all`
ouvre une connexion.

Cette vérification est courte, reproductible, et elle ne demande aucune
connaissance de l'intérieur de FastAPI. C'est le genre de contrôle qui devrait
exister avant qu'un incident ne le réclame.

<a id="11-exercices"></a>

## Exercices

### Exercice 23 - Réorganiser l'API de réservation
Voici l'API de réservation dans son état d'un seul fichier. Elle démarre, elle
liste, elle lit ; un seul geste ne passe pas. `POST /reservations` rend `500` sur
toute création, parce que la route reçoit la table `Reservation` comme modèle
d'entrée. Le corriger fait partie de l'exercice (étape 5), et la cause est
expliquée au § II.C.

```python
"""API de réservation de salles, tout dans un seul fichier."""

from datetime import datetime

from fastapi import FastAPI, HTTPException
from sqlalchemy import UniqueConstraint
from sqlmodel import Field, Session, SQLModel, create_engine, select

DATABASE_URL = "sqlite:///./data/app.db"

engine = create_engine(
    DATABASE_URL, connect_args={"check_same_thread": False}
)


class Salle(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    nom: str
    capacite: int


class Reservation(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    salle_id: int = Field(foreign_key="salle.id")
    debut: datetime
    fin: datetime
    demandeur: str = Field(min_length=1, max_length=80)
    effectif: int = Field(ge=1, le=500)

    __table_args__ = (UniqueConstraint("salle_id", "debut", name="unique_salle_debut"),)


# Le schéma se crée ici, une fois les tables déclarées : create_all ne connaît que
# ce qui est déjà enregistré au moment où il s'exécute.
SQLModel.metadata.create_all(engine)

app = FastAPI(title="Réservation de salles")


@app.get("/salles")
def lister_salles():
    with Session(engine) as session:
        return session.exec(select(Salle)).all()


@app.get("/reservations")
def lister_reservations():
    with Session(engine) as session:
        return session.exec(select(Reservation)).all()


@app.get("/reservations/{reservation_id}")
def lire_reservation(reservation_id: int):
    with Session(engine) as session:
        reservation = session.get(Reservation, reservation_id)
    if reservation is None:
        raise HTTPException(status_code=404, detail="Réservation inconnue")
    return reservation


@app.post("/reservations", status_code=201)
def creer_reservation(reservation: Reservation):
    with Session(engine) as session:
        session.add(reservation)
        session.commit()
        session.refresh(reservation)
        return reservation
```

1. Écrivez l'arborescence cible, un rôle par dossier, et justifiez chaque dossier
   en une phrase.
2. Créez deux routeurs : `salles` en lecture seule, `reservations` avec les trois
   routes existantes.
3. Montez-les dans `app/main.py`, avec une étiquette par routeur.
4. Vérifiez dans `/docs` que les routes apparaissent en deux groupes et que
   `/reservations` répond.
5. Corrigez la création, qui rend `500` : la route doit recevoir un modèle d'entrée
   et non la table, et le client ne doit pas pouvoir proposer un `id`. Dites
   pourquoi la table, en entrée, laisse passer une date sous forme de chaîne.

Dites enfin ce que vous n'avez pas créé, et pourquoi.

<details>
<summary>Corrigé - Exercice 23</summary>

**1. Arborescence.** Cinq éléments sous `app/`, chacun avec sa phrase :

```text
app/
├── main.py              # crée l'application et monte les routeurs
├── conf/settings.py     # paramètres lus dans l'environnement (exercice 24)
├── db/session.py        # moteur et dépendance de session
├── models/              # tables et schémas d'échange
└── routers/             # routes HTTP
```

Plus `tests/`, `.env.example`, `.gitignore`, `requirements.txt` et
`requirements-dev.txt` à la racine.

`db/init.py` ne figure pas encore dans cette arborescence : l'exercice laisse
`create_all` à l'import, et c'est l'exercice 24 qui le sort dans ce module. À
partir de là, les tables se créent par `python -m app.db.init` (§ VI.C).

**2 et 3. Les routeurs.** Le contenu de `app/routers/reservations.py` est celui du
§ II.A ; `app/routers/salles.py` en est la version en lecture seule :

```python
# app/routers/salles.py
"""Routes de la ressource salle."""

from fastapi import APIRouter
from sqlmodel import select

from app.db.session import SessionDep
from app.models import Salle, SalleRead

router = APIRouter(prefix="/salles", tags=["salles"])


@router.get("", response_model=list[SalleRead])
def lister(session: SessionDep) -> list[Salle]:
    return list(session.exec(select(Salle)).all())
```

`app/main.py` monte les deux routeurs, sans préfixe d'application (§ II.B). Les
adresses finales sont `/salles`, `/reservations` et
`/reservations/{reservation_id}`.

**4. Les deux groupes.** `/docs` affiche une section par étiquette : `salles` et
`réservations`. Si une route apparaît dans le mauvais groupe, c'est l'étiquette du
routeur qui est en cause, pas la route.

**5. Le modèle d'entrée, et le `500`.** La ligne `def
creer_reservation(reservation: Reservation)` acceptait la table en entrée. Deux
conséquences, dans cet ordre.

D'abord le `500` sur toute création. Un modèle `table=True` ne valide rien : il
décrit ce que la base rend, pas ce que le client envoie. La date restait donc la
chaîne reçue, et SQLite refuse une chaîne dans une colonne `DateTime` au moment de
l'insertion. Le message, mesuré sur ce fichier, remonte sous la forme d'un
`StatementError` dont voici la cause :

```text
TypeError: SQLite DateTime type only accepts Python datetime and date objects as input.
```

Ensuite la clé primaire. Le client pouvait imposer un `id` : la ligne était créée
avec son numéro, ou la requête rendait `500` avec `UNIQUE constraint failed` si
l'identifiant était déjà pris. Ni l'un ni l'autre n'est une mise à jour :
`session.add()` prépare un `INSERT`, c'est `session.merge()` qui met à jour.

La correction est celle du § II.C : `ReservationCreate` en entrée, sans `id` et
avec de vrais `datetime`, `ReservationRead` en sortie, et
`Reservation(**payload.model_dump())` pour construire la ligne.

**Ce qu'on n'a pas créé.** Pas de `services/` : aucune route ne fait plus qu'un
`session.get`, `session.exec` ou `session.add` suivi d'un `commit`. Pas de
`repositories/` pour la même raison. Pas de `schemas/` séparé de `models/` :
SQLModel porte les deux, et les schémas ne divergent pas encore. Le jour où une
règle métier est appelée par deux routes, la question se reposera.

</details>

### Exercice 24 - Sortir la configuration et prouver un import sans connexion
À partir du projet de l'exercice 23 :

1. Sortez dans l'environnement les trois valeurs `DATABASE_URL`, `SQL_ECHO` et
   `API_PREFIX`, avec les mêmes valeurs par défaut qu'aujourd'hui.
2. Livrez un `.env.example` commenté et complétez le `.gitignore`.
3. Sortez `SQLModel.metadata.create_all(engine)` de l'import, dans un module
   exécutable à la main.
4. Démontrez, commandes à l'appui, que `import app.main` n'ouvre aucune connexion.
5. Expliquez pourquoi `check_same_thread=False` reste nécessaire et ce qui se
   passerait sans lui.

<details>
<summary>Corrigé - Exercice 24</summary>

**1. Le module de configuration** est celui du § III.C : `load_dotenv()`, un
utilitaire `_drapeau` pour les booléens, `DATABASE_URL` avec un repli SQLite,
`API_PREFIX` vide par défaut, `SQL_ECHO` à faux.

**2. Le `.env.example` et le `.gitignore`** sont ceux du § III.D. Le point à ne pas
manquer : `.env` figure dans le `.gitignore`, `.env.example` non. Un `git status`
propre après création du `.env` le confirme.

**3. La création du schéma** passe dans `app/db/init.py` (§ VI.C), appelée depuis la
racine du projet par `python -m app.db.init`, après `mkdir -p data`. Trois détails
font échouer la manœuvre si on les oublie : le module doit importer `app.models`
pour que les tables soient enregistrées dans `SQLModel.metadata` ; l'exécution doit
se faire depuis la racine du projet, sinon `python -m app.db.init` ne trouve pas le
paquet `app` ; et le dossier `data/` doit exister, sinon SQLite répond `unable to
open database file`.

**4. La preuve.** La base de travail est celle du `.env`, donc on impose une autre
adresse pour ne pas confondre les deux :

```bash
DATABASE_URL="sqlite:///./preuve.db" python -c "import app.main"
ls preuve.db
```

`ls` répond que le fichier n'existe pas. C'est la démonstration : rien n'a été
créé, donc aucune connexion n'a été ouverte. Dans la version d'origine, le
`create_all` en haut du fichier aurait créé `preuve.db` à cet instant.

Le contre-contrôle, dans l'ordre :

```bash
python -m app.db.init   # data/app.db doit maintenant exister
```

Puis, avec `uvicorn app.main:app --reload`, un `GET /reservations` suffit à
montrer que la base est utilisée : c'est le premier ordre SQL qui ouvre la
connexion, pas l'import.

**5. check_same_thread.** Une route déclarée `def` est synchrone : FastAPI
l'exécute dans un fil du pool, et deux requêtes successives peuvent tomber sur
deux fils différents. SQLite refuse par défaut qu'une connexion créée dans un fil
serve dans un autre, et lève une erreur au premier ordre SQL. Le paramètre lève
cette protection. Il ne concerne que SQLite : avec un autre moteur, il n'a pas de
sens et fait échouer la connexion.

</details>

---

[← Chapitre précédent](10-crud-persistant-requetes.md) · [Sommaire](Readme.md) · [Chapitre suivant →](12-tests-de-base-pytest-testclient.md)
