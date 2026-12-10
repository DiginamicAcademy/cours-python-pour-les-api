[← Chapitre précédent](08-modelisation-relationnelle.md) · [Sommaire](Readme.md) · [Chapitre suivant →](10-crud-persistant-requetes.md)

# 09 - SQLModel : tables, relations et sessions

## Objectifs

Le chapitre précédent a écrit un schéma sur le papier : des tables, des colonnes, des clés. Celui-ci le fait passer dans du code Python, avec SQLModel. Une classe devient une table, un attribut une colonne, une annotation une contrainte. Ce pont entre deux mondes porte un nom, la correspondance objet-relationnel (ORM), et il a ses règles : ce que la classe déclare, ce que la base applique, et ce qui se passe entre les deux.

À l'issue de ce chapitre, vous serez capable de :

- distinguer un modèle de table d'un modèle de données, et dire à quoi sert chacun ;
- créer un moteur et ouvrir une session bornée par un `with` ;
- créer les tables dans une base SQLite jetable, et vérifier le schéma réellement obtenu ;
- écrire une relation un-à-plusieurs et une relation plusieurs-à-plusieurs, avec leurs clés étrangères ;
- décrire le cycle de vie d'une session, du `add` au `commit`, du `flush` au `rollback`.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

Les sorties citées dans ce chapitre viennent d'exécutions réelles, sur la pile fixée par le `requirements.txt` du chapitre 11 : SQLModel 0.0.24, SQLAlchemy 2.0, Pydantic 2. Les messages d'erreur appartiennent à ces bibliothèques : une version différente peut les formuler autrement.

## Sommaire

- [I. Modèle de table et modèle de données](#09-i-modèle-de-table-et-modèle-de-données)
- [II. Moteur et session](#09-ii-moteur-et-session)
- [III. Créer les tables dans un environnement jetable](#09-iii-créer-les-tables-dans-un-environnement-jetable)
- [IV. Relations et clés étrangères](#09-iv-relations-et-clés-étrangères)
- [V. Cycle de vie d'une session](#09-v-cycle-de-vie-d-une-session)
- [VI. SQLModel, SQLAlchemy et Pydantic](#09-vi-sqlmodel-sqlalchemy-et-pydantic)
- [Exercices](#09-exercices)

<a id="09-i-modèle-de-table-et-modèle-de-données"></a>

## I. Modèle de table et modèle de données

Une classe SQLModel rend deux services à la fois. Elle décrit la forme d'un objet Python, et, si on le lui demande, elle décrit une table. Les deux usages partent du même héritage, et un seul argument les sépare : `table=True`.

### A. `table=True` : la classe devient une table

```python
from sqlmodel import Field, SQLModel


class Livre(SQLModel, table=True):
    """Modèle de table : une table `livre` est créée."""

    id: int | None = Field(default=None, primary_key=True)
    titre: str
    annee: int | None = None
```

Trois choses se lisent dans ces six lignes.

**Le nom de la table** est le nom de la classe passé en minuscules : `Livre` donne `livre`. Pour en choisir un autre, on l'écrit dans la classe : `__tablename__ = "livres"`. C'est ce nom-là que la base connaîtra, et celui qu'il faudra citer dans une clé étrangère.

**Chaque attribut annoté est une colonne.** `titre: str` donne une colonne `titre` non nullable ; `annee: int | None = None` donne une colonne nullable, qui vaut NULL tant qu'on ne lui donne rien. La nullabilité se lit dans l'annotation, et nulle part ailleurs : c'est exactement la décision du chapitre 08, écrite ici en Python.

**`id: int | None` avec `primary_key=True`** est nullable dans le code et non nullable dans la base. La nuance est utile : la valeur est attribuée par la base au moment de l'insertion, donc avant, elle n'existe pas. Écrire `id: int` obligerait à fournir un identifiant à la construction, ce que personne ne peut faire.

`Field()` porte tout ce que l'annotation ne dit pas : clé primaire, clé étrangère, index, longueur, valeur par défaut. Un index se déclare `Field(index=True)` et prend un nom déduit de la table et de la colonne : mesuré, `index=True` sur `nom` d'une table `auteurs` crée l'index `ix_auteurs_nom`.

### B. Le modèle de données ne crée aucune table

La même forme, sans `table=True`, ne produit aucun SQL :

```python
class LivreCreate(SQLModel):
    """Modèle de données : aucune table, un contrat."""

    titre: str
    annee: int | None = None
```

Mesuré : `LivreCreate` n'a pas d'attribut `__table__`, `SQLModel.metadata` ne la connaît pas, et `select(LivreCreate)` échoue sur `ArgumentError: Column expression, FROM clause, or other columns clause element expected`. Aucune session ne peut l'ouvrir, puisqu'il n'y a rien à ouvrir.

Ce qu'elle sait faire, en revanche, c'est valider. `LivreCreate(titre="Solaris", annee=1961)` se construit sans base, et `LivreCreate(titre=None)` lève `ValidationError`. La section VI explique pourquoi cette validation est ici et pas dans le modèle de table : ce n'est pas un détail d'implémentation, c'est ce qui décide où placer vos garde-fous.

### C. Les deux se composent

Recopier les champs trois fois serait une faute d'entretien. Une base commune porte le domaine, la table y ajoute la clé, les contrats en héritent :

```python
class AuteurBase(SQLModel):
    nom: str = Field(min_length=1, max_length=80)
    annee_naissance: int | None = None


class Auteur(AuteurBase, table=True):
    id: int | None = Field(default=None, primary_key=True)


class AuteurCreate(AuteurBase):
    """Ce que le client envoie : les champs du domaine, sans identifiant."""


class AuteurRead(AuteurBase):
    """Ce que l'API rend : les champs du domaine, avec identifiant."""

    id: int
```

Mesuré sur ce bloc : la table `auteur` porte `nom VARCHAR(80) NOT NULL`, `annee_naissance INTEGER NULL`, puis `id INTEGER NOT NULL`, dans cet ordre. `AuteurBase` n'a pas de `__table__` : c'est un modèle de données, pas une table. Le chapitre 10 reprend cette composition pour les schémas d'échange d'une API.

<a id="09-ii-moteur-et-session"></a>

## II. Moteur et session

Deux objets, deux rôles, souvent confondus. Le moteur sait où est la base et fabrique des connexions. La session organise un travail sur cette base. On crée le premier une fois, on ouvre la seconde à chaque fois.

### A. Le moteur

```python
from sqlmodel import create_engine

engine = create_engine("sqlite:///./mediatheque.db")
```

L'URL dit deux choses : le dialecte (`sqlite`) et la cible (un fichier). Trois formes suffisent à couvrir les besoins du parcours :

- `sqlite:///./mediatheque.db` : un fichier relatif au dossier courant ;
- `sqlite:////chemin/absolu/mediatheque.db` : un chemin absolu, reconnaissable à ses quatre barres obliques ;
- `sqlite://` : une base en mémoire, qui n'existe que le temps du processus.

Le moteur ne se connecte pas à sa création. Il garde un pool de connexions, les ouvre à la demande et les réutilise. On le crée donc une fois, au chargement du module, et on le partage : c'est un objet prévu pour vivre aussi longtemps que l'application.

`echo=True` fait afficher le SQL émis. Sur le modèle de la section I, mesuré :

```text
CREATE TABLE livre (
	id INTEGER NOT NULL, 
	titre VARCHAR NOT NULL, 
	annee INTEGER, 
	PRIMARY KEY (id)
)
INSERT INTO livre (titre, annee) VALUES (?, ?)
SELECT livre.id, livre.titre, livre.annee 
FROM livre
```

C'est le moyen le plus court de voir ce que l'ORM écrit à votre place, et de vérifier au passage que `annee` est bien nullable quand `titre` ne l'est pas. À garder en développement ; la sortie devient vite bavarde.

### B. La session

Une session est une unité de travail. Elle ouvre une connexion, garde les objets chargés dans une mémoire de travail interne, enregistre les modifications en attente, et n'écrit qu'au `commit`.

```python
from sqlmodel import Session

with Session(engine) as session:
    ...
```

Le `with` ferme la session en sortie, y compris si une exception traverse le bloc. Cette fermeture n'est pas une formalité : c'est elle qui rend les objets inutilisables ensuite (section V.C).

Une session n'est pas partagée. La documentation de SQLAlchemy lui consacre une question explicite : elle n'est pas conçue pour être utilisée par deux fils d'exécution à la fois. Un moteur, oui ; une session, non. Le chapitre 10 en tire la conséquence côté HTTP, avec une session par requête.

### C. Interroger

Trois gestes suffisent dans ce chapitre.

```python
from sqlmodel import select

# par clé primaire
auteur = session.get(Auteur, 1)

# une requête, ramenée à une liste
auteurs = session.exec(select(Auteur)).all()

# une requête filtrée
calvino = session.exec(select(Auteur).where(Auteur.nom == "Calvino")).one()
```

Ce qu'ils rendent, mesuré :

| Appel | Ligne absente |
| --- | --- |
| `session.get(Auteur, 99)` | `None` |
| `session.exec(...).first()` | `None` |
| `session.exec(...).one()` | `NoResultFound` |

`session.exec` rend un objet de résultat, pas une liste. C'est lui qui offre `all`, `first` et `one`, et c'est pour cela qu'on ne trouvera jamais `session.exec(...)[0]`. `session.query()`, héritée de SQLAlchemy, existe toujours mais SQLModel l'a marquée obsolète et émet un `DeprecationWarning` à l'usage ; `session.execute()` reste l'API courante de SQLAlchemy 2.0 et n'émet aucun avertissement. Le chapitre 10 revient sur le choix entre `first`, `one` et `one_or_none` selon le contrat de la route.

<a id="09-iii-créer-les-tables-dans-un-environnement-jetable"></a>

## III. Créer les tables dans un environnement jetable

Un modèle décrit une table ; il ne la crée pas. Entre la classe et le fichier SQLite, il y a un appel, et une condition.

### A. Le registre et l'appel

```python
SQLModel.metadata.create_all(engine)
```

`SQLModel.metadata` est le registre des tables connues du programme. `create_all` le parcourt et crée celles qui manquent, dans un ordre qui respecte les dépendances : une table citée par une clé étrangère est créée avant celle qui la cite. Mesuré sur le schéma auteur, livre, emprunt : l'ordre est `auteur`, `livre`, `emprunt`.

Le registre ne contient que les classes **chargées**. Si les modèles vivent dans un autre module, il faut les importer, même si le nom ne sert pas dans le fichier :

```python
from modele import Auteur, Emprunt, Livre  # noqa: F401  (déclare les tables)
```

Sans cet import, les classes n'existent pas au moment de l'appel, le registre les ignore, et `create_all` ne crée rien. C'est une erreur silencieuse : aucune exception, aucune table.

L'appel est idempotent. Mesuré : un second `create_all` sur la même base ne lève rien et ne touche pas aux lignes déjà présentes.

### B. Ce que `create_all` ne fait pas

`create_all` n'est pas une migration. Mesuré, sur le même fichier, en deux exécutions successives :

1. premier modèle, `livre(id, titre)` : la table est créée, une ligne est insérée ;
2. second modèle, `livre(id, titre, annee)` : `create_all` passe **sans erreur**, la table garde ses deux colonnes, et la première lecture échoue sur `OperationalError: no such column: livre.annee`.

Le silence est le piège. `create_all` ne compare pas le modèle au schéma réel, il ne voit qu'une table qui existe déjà et passe son chemin. En développement, sur un fichier jetable, la réponse est de supprimer le fichier et de repartir. Sur une base qui contient des données, il faut une migration, et c'est un autre sujet.

### C. Une base jetable, et les clés étrangères

Une base de développement jetable tient dans quelques lignes :

```python
import tempfile
from pathlib import Path

dossier = Path(tempfile.mkdtemp(prefix="mediatheque-"))
fichier = dossier / "dev.db"
engine = create_engine(f"sqlite:///{fichier}")
```

Deux propriétés en découlent : on peut supprimer le fichier pour repartir d'un schéma neuf (`fichier.unlink()`), et il ne traîne pas dans le dépôt. La seconde compte : le `.gitignore` de ce dépôt n'ignore pas `*.db`, donc une base laissée à la racine peut être committée par mégarde. Un fichier temporaire supprimé en fin de script ferme la question.

Le chapitre 08 a mesuré qu'une clé étrangère SQLite n'est pas appliquée sans réglage. Ce réglage se pose là où le programme branche sa session, c'est-à-dire sur le moteur :

```python
from sqlalchemy import event


@event.listens_for(engine, "connect")
def active_les_cles_etrangeres(dbapi_connection, _record):
    """Active le contrôle des clés étrangères sur chaque connexion ouverte."""
    curseur = dbapi_connection.cursor()
    curseur.execute("PRAGMA foreign_keys=ON")
    curseur.close()
```

La fonction est appelée à chaque ouverture de connexion, pas une fois pour toutes : le réglage vaut pour la connexion, pas pour le fichier. Mesuré, `PRAGMA foreign_keys` rend `0` sans ce branchement et `1` avec. Les conséquences, toujours mesurées :

| Situation | Sans le réglage | Avec le réglage |
| --- | --- | --- |
| insérer un livre avec `auteur_id = 99`, qui n'existe pas | accepté | `FOREIGN KEY constraint failed` |
| supprimer un auteur qui a encore des livres, clé en `RESTRICT` | accepté, les livres gardent un `auteur_id` qui ne désigne plus rien | `FOREIGN KEY constraint failed` |

Le second cas mérite d'être vu une fois : sans le réglage, la suppression passe et laisse des lignes orphelines, silencieusement.

### D. Vérifier ce qui a été créé

Un schéma se vérifie, il ne se suppose pas. Trois lectures, sans SQL à écrire :

```python
from sqlmodel import SQLModel

print([table.name for table in SQLModel.metadata.sorted_tables])

for table in SQLModel.metadata.sorted_tables:
    print(table.name, [(colonne.name, str(colonne.type),
                        "NULL" if colonne.nullable else "NOT NULL")
                       for colonne in table.columns])

for table in SQLModel.metadata.sorted_tables:
    for cle in table.foreign_keys:
        print(table.name, cle.parent.name, "->", cle.column.table.name,
              cle.column.name, cle.ondelete)
```

Mesuré sur le schéma de l'exercice 19 (extrait ; la sortie complète est au corrigé de cet exercice) :

```text
['auteur', 'livre', 'emprunt']
auteur [('id', 'INTEGER', 'NOT NULL'), ('nom', 'VARCHAR(80)', 'NOT NULL'), ...]
livre [('id', 'INTEGER', 'NOT NULL'), ('titre', 'VARCHAR(200)', 'NOT NULL'), ('annee_publication', 'INTEGER', 'NOT NULL'), ('auteur_id', 'INTEGER', 'NOT NULL')]
livre auteur_id -> auteur id RESTRICT
emprunt livre_id -> livre id RESTRICT
```

`SQLModel.metadata.sorted_tables` est le même ordre que celui employé par `create_all`. Si une colonne manque ici, elle ne sera pas dans le fichier ; inutile de chercher plus loin.

Une réserve sur les types : `VARCHAR(80)` est une déclaration, pas une garantie. Mesuré, SQLite accepte et conserve une chaîne de 200 caractères dans une colonne déclarée `VARCHAR(80)`. Le chapitre 08 a décrit ce comportement, l'affinité de type. La borne ne protège que si quelque chose la vérifie, et ce quelque chose n'est pas la base (section VI.D).

<a id="09-iv-relations-et-clés-étrangères"></a>

## IV. Relations et clés étrangères

Le chapitre 08 a décidé **où** placer les clés. SQLModel écrit cette décision, puis offre en plus une navigation en Python.

### A. La clé étrangère est une colonne

```python
class Livre(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    titre: str
    annee_publication: int
    auteur_id: int = Field(foreign_key="auteur.id", ondelete="RESTRICT")
```

Quatre lectures.

- **`foreign_key="auteur.id"`** nomme une table et une colonne, séparées par un point. Le nom de table est celui de la base : `__tablename__` s'il a été fixé, le nom de classe en minuscules sinon.
- **L'annotation décide de la nullabilité.** `auteur_id: int` donne `NOT NULL` ; `int | None` donnerait une colonne nullable. C'est la décision du chapitre 08, transférée telle quelle.
- **`ondelete` s'écrit dans le même `Field`** et part dans le DDL. Mesuré : la contrainte du modèle rend `ondelete='RESTRICT'`, et la base refuse la suppression quand le contrôle des clés étrangères est actif.
- **`ondelete="SET NULL"` sur une colonne non nullable est refusé à la définition de la classe**, avec `RuntimeError: ondelete="SET NULL" requires nullable=True`. Le refus arrive avant la base, ce qui est préférable : la déclaration était contradictoire.

### B. `Relationship` ne crée aucune colonne

`Relationship` ajoute un attribut Python, pas une colonne. Il n'existe que dans le code, et il faut le déclarer des deux côtés pour pouvoir naviguer dans les deux sens :

```python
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

`back_populates` nomme l'attribut qui répond en face : `Auteur.livres` et `Livre.auteur` se désignent mutuellement. Sans la paire, la relation reste utilisable d'un seul côté, et la seconde moitié du code ne trouve rien.

L'annotation qui cite une classe écrite plus bas se met entre guillemets : `list["Livre"]`, puisque `Livre` n'existe pas encore quand `Auteur` est défini. Quand la classe existe déjà, comme `Auteur` pour `Livre`, l'annotation s'écrit normalement. Un piège mesuré : `auteur: "Auteur | None"` échoue au premier objet construit, sur `InvalidRequestError: ... expression 'Auteur | None' failed to locate a name`. Les guillemets doivent entourer le nom de classe seul, `Optional["Auteur"]`, ou disparaître quand la classe est déjà connue. Mettre l'union entière entre guillemets ne veut rien dire pour SQLAlchemy, qui cherche une classe de ce nom.

`passive_deletes="all"` accompagne ici la relation : il indique à l'ORM de ne pas s'occuper des enfants au moment d'une suppression, et de laisser la base trancher. Ce que ce levier décide exactement, et comment il se combine avec `ondelete`, est l'objet du chapitre 10.

Dans une session, la navigation est immédiate :

```python
with Session(engine) as session:
    calvino = session.exec(select(Auteur).where(Auteur.nom == "Calvino")).one()
    print([livre.titre for livre in calvino.livres])
```

### C. Plusieurs-à-plusieurs : `link_model`

Une relation plusieurs-à-plusieurs n'a pas de colonne pour la porter : le chapitre 08 l'a réglée avec une table d'association. SQLModel la déclare en trois morceaux, la table de liaison d'abord :

```python
class LivreEtiquette(SQLModel, table=True):
    """La table de liaison : deux clés étrangères, une clé primaire composée."""

    livre_id: int = Field(foreign_key="livre.id", primary_key=True)
    etiquette_id: int = Field(foreign_key="etiquette.id", primary_key=True)


class Livre(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    titre: str = Field(max_length=200)
    etiquettes: list["Etiquette"] = Relationship(
        back_populates="livres",
        link_model=LivreEtiquette,
    )


class Etiquette(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    libelle: str = Field(max_length=40)
    livres: list[Livre] = Relationship(
        back_populates="etiquettes",
        link_model=LivreEtiquette,
    )
```

Trois points.

**La table de liaison n'a pas d'identifiant propre.** Sa clé primaire est le couple des deux clés étrangères, exactement comme au chapitre 08. Une même paire ne peut donc pas exister deux fois : mesuré, insérer deux fois le couple lève `UNIQUE constraint failed: livreetiquette.livre_id, livreetiquette.etiquette_id`. Le nom `livreetiquette` est le nom de classe passé en minuscules, faute de `__tablename__`.

**Les deux côtés citent `link_model`**, et les deux déclarent `back_populates`. Une seule des deux déclarations ne suffit pas à rendre la navigation symétrique.

**La table de liaison peut porter des données propres.** Rien n'oblige à s'en tenir aux deux clés : un emprunt de médiathèque est une liaison entre un livre et un adhérent qui retient en plus une date de retour. Elle devient alors une entité à part entière, ce que le chapitre 08 avait déjà nommé. En SQLModel, elle reste utilisable comme `link_model` tant qu'elle porte les deux clés.

Retirer une étiquette d'un livre ne supprime ni le livre ni l'étiquette, seulement la ligne de liaison :

```python
with Session(engine) as session:
    roman = session.exec(select(Livre).where(Livre.titre == "Dune")).one()
    aventure = session.exec(select(Etiquette).where(Etiquette.libelle == "aventure")).one()
    roman.etiquettes.remove(aventure)
    session.add(roman)
    session.commit()
```

Mesuré après ce bloc : ni le livre ni l'étiquette ne disparaissent, seule la ligne de liaison s'en va.

### D. L'ordre des écritures

Une clé étrangère impose un ordre : la ligne visée doit exister avant celle qui la cite. SQLAlchemy s'en charge, et il le fait sur ce que la clé étrangère déclare, pas sur la `Relationship` : mesuré sur deux modèles reliés par la seule clé étrangère, `add_all([Livre(auteur_id=1), Auteur(id=1)])` passe, et l'ordre inverse aussi. La session trie ses `INSERT` d'après la dépendance de tables, qu'elle lit dans le schéma.

Ce qui casse, c'est un `flush` intercalé entre l'enfant et le parent : la dépendance est alors consommée avant que la ligne visée existe, et l'erreur tombe sur le `flush`, avant le `commit`.

```text
IntegrityError: FOREIGN KEY constraint failed
```

La `Relationship` propage la clé du parent dans l'enfant et sert à naviguer dans le graphe d'objets. L'ordre des `INSERT`, lui, vient de la dépendance que la clé étrangère déclare entre les tables. Écrire l'enfant et le parent dans une même session, sans `flush` entre les deux, suffit à l'ordre.

<a id="09-v-cycle-de-vie-d-une-session"></a>

## V. Cycle de vie d'une session

Une session naît à l'ouverture, accumule des modifications, les écrit au `commit`, et meurt à la fermeture. Entre ces quatre moments, ce que contiennent les objets change, et c'est là que se cachent les surprises.

### A. La frontière : le `with`

```python
with Session(engine) as session:
    ...
```

Le bloc délimite le travail. À la sortie, la session est fermée : les objets restent en mémoire, mais ils ne sont plus rattachés à rien. Cette fermeture a lieu même si le bloc lève une exception, ce qui évite de laisser une connexion ouverte derrière une erreur.

Le `with` ne commit pas. Ce point surprend souvent : sortir du bloc sans `commit` équivaut à un abandon, les modifications en attente sont perdues.

### B. `add`, `flush`, `commit`, `rollback`

Quatre gestes, dans l'ordre où ils se présentent.

- **`session.add(objet)`** place l'objet en attente. Rien n'est envoyé à la base, et l'identifiant reste `None`.
- **`session.flush()`** envoie le SQL, sans valider la transaction. C'est là que la base attribue l'identifiant, et qu'il devient lisible dans l'objet. `commit` appelle `flush` de lui-même : on n'écrit un `flush` explicite que lorsqu'on a besoin de l'identifiant avant la fin.
- **`session.commit()`** valide la transaction et expire les objets (section C).
- **`session.rollback()`** abandonne ce qui est en attente depuis le dernier `commit`.

Mesuré, sur un `Livre` ajouté puis annulé :

```text
id avant add        : None
id après add        : None
id après flush      : 1
id en mémoire après rollback : 1
lignes en base      : 0
```

La dernière ligne surprend, et elle est importante : `rollback` défait le travail de la base, pas celui de la mémoire. L'objet Python garde l'identifiant qu'il a reçu, alors que la ligne n'existe plus. Un identifiant lu sur un objet après un échec ne prouve donc rien ; seule une relecture en base prouve quelque chose.

`rollback` est aussi obligatoire après une erreur : une session qui vient de recevoir un `IntegrityError` reste dans un état invalide, et toute requête suivante échoue tant qu'on ne l'a pas remise à zéro.

### C. `expire_on_commit` et l'objet détaché

Par défaut, une session retire de ses objets les valeurs chargées au moment du `commit` : c'est l'option `expire_on_commit`, à `True`. La valeur n'est pas perdue, elle est considérée comme périmée ; y accéder à nouveau déclenche un `SELECT`, si la session est encore ouverte.

Mesuré, après un `commit` :

```text
__dict__ de l'objet       : ['_sa_instance_state']
lecture du titre ensuite  : la valeur revient, par un SELECT
```

Seul `_sa_instance_state` subsiste : c'est l'état que SQLAlchemy attache à l'objet pour savoir ce qu'il a chargé, pas une donnée. Les valeurs lues, elles, ont bien quitté `__dict__`.

Si la session est fermée entre-temps, le `SELECT` ne peut plus partir, et l'accès lève :

```text
DetachedInstanceError
Instance <Livre at ...> is not bound to a Session; attribute refresh operation
cannot proceed
```

Une relation ne se rafraîchit pas de la même façon : elle se charge à la demande, et l'erreur le dit avec d'autres mots.

```text
DetachedInstanceError
Parent instance <Auteur at ...> is not bound to a Session; lazy load operation
of attribute 'livres' cannot proceed
```

SQLAlchemy termine chacun de ces messages par un renvoi vers sa documentation (`Background on this error at: ...`), omis ici.

C'est l'erreur la plus fréquente au début : un objet rendu par une route après la fermeture de la session, et la sérialisation qui échoue. Trois sorties, par ordre de préférence :

1. **lire ce qu'il faut dans la session**, et rendre autre chose qu'un objet rattaché : un modèle de données construit par `model_validate` (section VI.C) ;
2. **passer `expire_on_commit=False`** à l'ouverture, `Session(engine, expire_on_commit=False)`, qui garde les valeurs déjà chargées. Mesuré : l'attribut reste lisible après fermeture, alors qu'une relation, elle, lève toujours. C'est un confort, pas une correction, puisque les valeurs peuvent être périmées ;
3. **rouvrir une session** pour relire, ce qui coûte une requête de plus.

Le chapitre 10 montre le cas des relations, dont le chargement est différé par défaut, et pourquoi il rend le problème plus visible encore.

### D. Une session par travail

Trois règles, qui découlent de ce qui précède.

- **Jamais une session globale.** Deux requêtes qui la partageraient mélangeraient deux transactions, et la seconde hériterait des objets de la première.
- **Jamais une session partagée entre deux fils d'exécution.** La documentation de SQLAlchemy le dit explicitement. Le moteur, lui, se partage sans réserve.
- **Une session par unité de travail**, bornée par un `with`, fermée à la sortie.

Côté HTTP, l'unité de travail est la requête : le chapitre 10 écrit cette dépendance, et le chapitre 11 la range dans la structure du projet.

<a id="09-vi-sqlmodel-sqlalchemy-et-pydantic"></a>

## VI. SQLModel, SQLAlchemy et Pydantic

Un modèle de table hérite de deux bibliothèques à la fois. Comprendre ce que chacune apporte évite deux erreurs symétriques : attendre de la base une validation qu'elle ne fait pas, et attendre d'un modèle une garantie qu'il n'offre pas.

### A. Trois couches dans un objet

- **Pydantic** valide et sérialise. C'est lui qui parle de types Python, de bornes, de champs obligatoires, et qui produit `model_dump()`.
- **SQLAlchemy** fait le mapping : table, colonnes, clés, sessions, SQL émis.
- **SQLModel** tient les deux ensemble dans une seule classe, avec les mêmes annotations.

`class Livre(SQLModel, table=True)` est donc à la fois un modèle Pydantic et une classe mappée par SQLAlchemy. C'est pratique, et c'est là que naît la confusion : les deux ne s'activent pas au même moment.

### B. Ce qu'un modèle de table ne valide pas

Mesuré, sur deux classes de forme identique, l'une avec `table=True`, l'autre sans :

| Expression | Résultat |
| --- | --- |
| `AuteurBase(nom="")` | `ValidationError`, `string_too_short` |
| `Auteur(nom="")` avec `table=True` | accepté, la valeur vide passe |
| `Auteur(nom=123)` | accepté, l'entier est conservé tel quel |
| `Auteur(nom="x" * 200)` pour un `max_length=80` | accepté, et la base le range |
| `Auteur.model_validate({"nom": "x" * 200})` | `ValidationError` |

La dernière ligne est la plus instructive : la validation existe dans la classe, mais elle ne se déclenche pas à la construction d'un modèle de table. Le comportement se comprend si l'on voit ce modèle comme la description d'une ligne telle que la base la rend : une ligne relue ne doit pas être rejetée par une règle de formulaire. Quelle qu'en soit la raison exacte, la conséquence est ferme : **un modèle de table ne protège pas une entrée**. C'est un modèle de stockage.

### C. Le modèle de données garde la frontière

La protection se place donc du côté des modèles de données, à l'entrée et à la sortie.

À l'entrée, un modèle sans clé :

```python
class AuteurCreate(SQLModel):
    nom: str = Field(min_length=1, max_length=80)
    prenom: str = Field(min_length=1, max_length=80)
    annee_naissance: int | None = None
```

Mesuré : `AuteurCreate(nom="")` lève `ValidationError`, avec `string_too_short` sur `nom` et `missing` sur `prenom` ; `AuteurCreate(nom="Calvino", prenom="Italo", annee_naissance="1923")` convertit la chaîne en entier `1923` ; et `AuteurCreate.model_validate({"nom": "Ada"})` échoue sur `missing`.

À la sortie, un modèle construit depuis une ligne, dans la session :

```python
with Session(engine) as session:
    calvino = session.get(Auteur, 1)
    rendu = AuteurRead.model_validate(calvino)
    print(rendu.model_dump())
```

Mesuré : `AuteurRead.model_validate(ligne)` fonctionne directement sur un objet chargé, et `{'nom': 'Calvino', 'prenom': 'Italo', 'annee_naissance': 1923, 'id': 1}` est produit sans que l'objet quitte la session. C'est la sortie propre de la section V.C : on construit le contrat à l'intérieur, on rend le contrat, et plus aucun objet rattaché ne circule.

### D. Où poser les bornes

La conséquence pratique, en une phrase : **une borne déclarée sur un modèle de table ne protège rien**.

`Field(max_length=80)` sur un modèle de table part dans le DDL sous la forme `VARCHAR(80)`, et c'est tout. Mesuré : une chaîne de 200 caractères est acceptée et relue entière, SQLite ne tient pas la longueur. De même, la nullabilité est bien tenue, parce qu'elle est une contrainte de colonne, mais les bornes de valeur ne le sont pas.

Les bornes se posent donc sur les modèles de données, à l'entrée de l'API. Le modèle de table peut les répéter, à titre de documentation ; il ne faut pas en attendre une garantie.

<a id="09-exercices"></a>

## Exercices

### Exercice 19 - Écrire le schéma de la médiathèque en SQLModel
Reprenez le schéma de l'exercice 17 et écrivez-le en SQLModel. Voici le schéma à traduire, tel qu'il avait été arrêté.

- `auteur` : identifiant entier attribué par la base ; `nom` et `prenom` obligatoires, 80 caractères au plus ; `annee_naissance` facultative.
- `livre` : identifiant entier ; `titre` obligatoire, 200 caractères au plus ; `annee_publication` obligatoire ; `auteur_id` obligatoire, vers `auteur`, en `RESTRICT`.
- `emprunt` : identifiant entier ; `livre_id` obligatoire, vers `livre`, en `RESTRICT` ; `emprunteur` obligatoire, 80 caractères au plus ; `date_emprunt` obligatoire ; `date_retour` facultative.
- Un auteur a plusieurs livres, un livre a un auteur. Un livre a plusieurs emprunts, un emprunt vise un livre.

Travail demandé :

1. écrire les trois modèles de table, avec leurs clés étrangères et les relations déclarées dans les deux sens ;
2. écrire deux modèles de données : `AuteurCreate` (nom, prenom, annee_naissance, avec les bornes) et `AuteurRead` (les mêmes champs plus l'identifiant) ;
3. créer la base dans un fichier temporaire, avec le contrôle des clés étrangères activé ;
4. afficher l'ordre de création, les colonnes avec leur nullabilité, et les clés étrangères avec leur `ondelete` ;
5. charger ces données et constater qu'elles passent : auteurs Italo Calvino (1923) et Ursula Le Guin (1929) ; livres Les Villes invisibles (1972, Calvino), Le Baron perché (1957, Calvino), La Main gauche de la nuit (1969, Le Guin) ; emprunts Les Villes invisibles par Aline du 2026-11-04 au 2026-11-18, Les Villes invisibles par Boris depuis le 2026-12-01 non rendu, La Main gauche de la nuit par Aline du 2026-10-12 au 2026-10-26 ;
6. provoquer deux refus et les citer : l'insertion d'un livre dont `auteur_id` vaut `99`, et la suppression de l'auteur d'identifiant `1` ;
7. construire un `AuteurRead` depuis la ligne de l'auteur d'identifiant `1` et afficher `model_dump()`.

Auto-évaluation, à cocher avant de comparer :

- [ ] mes trois modèles de table portent `table=True`, et aucun autre ne le porte
- [ ] `auteur_id` et `livre_id` sont annotés `int`, donc `NOT NULL`
- [ ] `annee_naissance` et `date_retour` sont annotés `int | None` et `date | None`
- [ ] les deux relations déclarent `back_populates` des deux côtés
- [ ] la classe citée avant sa définition est entre guillemets
- [ ] le contrôle des clés étrangères est branché sur `connect`, pas une fois pour toutes
- [ ] le fichier de base est supprimé en fin de script

<details>
<summary>Corrigé - Exercice 19</summary>

```python
# mediatheque.py
from datetime import date

from sqlmodel import Field, Relationship, SQLModel


class Auteur(SQLModel, table=True):
    """Un auteur écrit des livres."""

    id: int | None = Field(default=None, primary_key=True)
    nom: str = Field(max_length=80)
    prenom: str = Field(max_length=80)
    annee_naissance: int | None = None

    livres: list["Livre"] = Relationship(back_populates="auteur", passive_deletes="all")


class Livre(SQLModel, table=True):
    """Un livre a un auteur, et peut être emprunté plusieurs fois."""

    id: int | None = Field(default=None, primary_key=True)
    titre: str = Field(max_length=200)
    annee_publication: int
    auteur_id: int = Field(foreign_key="auteur.id", ondelete="RESTRICT")

    auteur: Auteur | None = Relationship(back_populates="livres")
    emprunts: list["Emprunt"] = Relationship(back_populates="livre", passive_deletes="all")


class Emprunt(SQLModel, table=True):
    """Un emprunt retient qui a pris le livre, et quand il l'a rendu."""

    id: int | None = Field(default=None, primary_key=True)
    livre_id: int = Field(foreign_key="livre.id", ondelete="RESTRICT")
    emprunteur: str = Field(max_length=80)
    date_emprunt: date
    date_retour: date | None = None

    livre: Livre | None = Relationship(back_populates="emprunts")


class AuteurCreate(SQLModel):
    """Ce que le client a le droit d'envoyer."""

    nom: str = Field(min_length=1, max_length=80)
    prenom: str = Field(min_length=1, max_length=80)
    annee_naissance: int | None = None


class AuteurRead(AuteurCreate):
    """Ce que l'API rend."""

    id: int
```

```python
# base.py
import tempfile
from pathlib import Path

from sqlalchemy import event
from sqlmodel import SQLModel, create_engine

dossier = Path(tempfile.mkdtemp(prefix="mediatheque-"))
fichier = dossier / "dev.db"
engine = create_engine(f"sqlite:///{fichier}")


@event.listens_for(engine, "connect")
def active_les_cles_etrangeres(dbapi_connection, _record):
    """Active le contrôle des clés étrangères sur chaque connexion ouverte."""
    curseur = dbapi_connection.cursor()
    curseur.execute("PRAGMA foreign_keys=ON")
    curseur.close()


# Sans cet import, `create_all` ne connaît aucune table : les classes n'ont pas
# encore été déclarées, le schéma reste vide, et rien ne le signale. C'est
# l'erreur silencieuse que le § III.A décrit pour `main.py`.
import mediatheque  # noqa: F401,E402

SQLModel.metadata.create_all(engine)
```

**Question 4, le schéma réel.** Mesuré :

```text
ordre de création : ['auteur', 'livre', 'emprunt']
  auteur  : [('id', 'INTEGER', 'NOT NULL'), ('nom', 'VARCHAR(80)', 'NOT NULL'),
             ('prenom', 'VARCHAR(80)', 'NOT NULL'), ('annee_naissance', 'INTEGER', 'NULL')]
  livre   : [('id', 'INTEGER', 'NOT NULL'), ('titre', 'VARCHAR(200)', 'NOT NULL'),
             ('annee_publication', 'INTEGER', 'NOT NULL'), ('auteur_id', 'INTEGER', 'NOT NULL')]
  emprunt : [('id', 'INTEGER', 'NOT NULL'), ('livre_id', 'INTEGER', 'NOT NULL'),
             ('emprunteur', 'VARCHAR(80)', 'NOT NULL'), ('date_emprunt', 'DATE', 'NOT NULL'),
             ('date_retour', 'DATE', 'NULL')]
  clé : livre.auteur_id -> auteur.id, ondelete='RESTRICT'
  clé : emprunt.livre_id -> livre.id, ondelete='RESTRICT'
```

Une précision sur l'ordre des colonnes : il est celui de la déclaration. Si vous passez par une base commune `AuteurBase` comme en section I.C, les colonnes héritées viennent d'abord et `id` se retrouve en dernier ; l'affichage ci-dessus correspond à la version à plat du corrigé, où l'identifiant est déclaré en premier.

L'ordre suit les dépendances : `auteur` avant `livre`, `livre` avant `emprunt`. Une table ne se crée pas avant celle qu'elle cite, et `create_all` s'en charge sans qu'on ait à trier les appels soi-même.

**Les dates.** `date_emprunt: date` déclare une colonne `DATE`. SQLite n'a pas de type date à lui : il range un texte au format `AAAA-MM-JJ`. Mesuré, `typeof(date_emprunt)` rend `text`, et l'ordre alphabétique reste l'ordre chronologique. C'est le même rangement que le chapitre 08 décrivait en `TEXT`, déclaré autrement ; à la relecture, l'attribut redevient un `datetime.date`.

**Questions 5 et 6, les données et les deux refus.** Le script importe `Session` et `select` de `sqlmodel`, et `IntegrityError` de `sqlalchemy.exc`.

```python
with Session(engine) as session:
    calvino = Auteur(nom="Calvino", prenom="Italo", annee_naissance=1923)
    leguin = Auteur(nom="Le Guin", prenom="Ursula", annee_naissance=1929)
    villes = Livre(titre="Les Villes invisibles", annee_publication=1972, auteur=calvino)
    baron = Livre(titre="Le Baron perché", annee_publication=1957, auteur=calvino)
    main = Livre(titre="La Main gauche de la nuit", annee_publication=1969, auteur=leguin)
    session.add_all([villes, baron, main])
    session.commit()

    session.add_all([
        Emprunt(livre_id=villes.id, emprunteur="Aline",
                date_emprunt=date(2026, 11, 4), date_retour=date(2026, 11, 18)),
        Emprunt(livre_id=villes.id, emprunteur="Boris", date_emprunt=date(2026, 12, 1)),
        Emprunt(livre_id=main.id, emprunteur="Aline",
                date_emprunt=date(2026, 10, 12), date_retour=date(2026, 10, 26)),
    ])
    session.commit()
```

Deux remarques sur ce bloc. Les livres sont liés à leur auteur par la relation (`auteur=calvino`), pas par `auteur_id` : c'est la relation qui renseigne la clé, et l'ordre des insertions suit la dépendance entre les tables (§ IV.D). Les emprunts, eux, sont insérés après le `commit` des livres, avec `villes.id` déjà attribué.

```python
try:
    with Session(engine) as session:
        session.add(Livre(titre="Fantôme", annee_publication=2000, auteur_id=99))
        session.commit()
except IntegrityError as erreur:
    print("auteur inexistant :", erreur.orig)

try:
    with Session(engine) as session:
        session.delete(session.get(Auteur, 1))
        session.commit()
except IntegrityError as erreur:
    print("auteur avec livres :", erreur.orig)
```

Mesuré :

```text
auteur inexistant : FOREIGN KEY constraint failed
auteur avec livres : FOREIGN KEY constraint failed
```

Sans le branchement `connect` de `base.py`, les deux cas passeraient : l'insertion serait acceptée, et la suppression aussi, laissant trois livres avec un `auteur_id` qui ne désigne plus personne. C'est le contrôle à refaire en premier quand un `RESTRICT` semble ne rien protéger.

**Question 7.**

```python
with Session(engine) as session:
    calvino = session.get(Auteur, 1)
    print(AuteurRead.model_validate(calvino).model_dump())
```

```text
{'nom': 'Calvino', 'prenom': 'Italo', 'annee_naissance': 1923, 'id': 1}
```

**Ce que l'exercice enseigne.** Le schéma du chapitre 08 se traduit ligne pour ligne, sans décision nouvelle. Les deux seules décisions qui restent sont celles que SQLModel ajoute : où placer la relation, et où placer la validation. La première ne change pas le schéma, la seconde non plus ; les deux changent le code qui s'en sert.

</details>

### Exercice 20 - Étiquettes et cycle de vie d'une session
Une médiathèque veut étiqueter ses livres : un livre peut porter plusieurs étiquettes, une étiquette peut désigner plusieurs livres. Voici la forme retenue.

- `etiquette` : identifiant entier ; `libelle` obligatoire, 40 caractères au plus.
- `livreetiquette` : `livre_id` vers `livre`, `etiquette_id` vers `etiquette`, les deux formant la clé primaire.
- Un livre et une étiquette se déclarent chacun avec une relation vers l'autre, et la table de liaison est désignée comme `link_model`.

Travail demandé, dans un même script sur une base jetable.

1. Écrire les trois modèles, créer les tables, afficher l'ordre de création.
2. Créer le livre `Dune` avec les étiquettes `science-fiction` et `aventure`, et afficher ses étiquettes.
3. Retirer l'étiquette `aventure` de `Dune`, puis compter les livres, les étiquettes et les liens restants.
4. Trancher par l'expérience les quatre affirmations suivantes, en citant la sortie qui le fait :
   - après `session.add(livre)` et avant tout `flush`, `livre.id` porte déjà l'identifiant attribué par la base ;
   - après un `rollback`, l'identifiant reçu par l'objet en mémoire redevient `None` ;
   - après un `commit` puis la fermeture de la session, lire `livre.titre` fonctionne encore ;
   - retirer une étiquette d'un livre supprime le livre.
5. Vérifier qu'insérer deux fois la même paire de clés est refusé, et citer l'erreur.

Auto-évaluation, à cocher avant de comparer :

- [ ] ma table de liaison n'a pas d'identifiant propre
- [ ] mes deux relations citent `link_model` et `back_populates`
- [ ] j'ai tranché les quatre affirmations par l'expérience, sans deviner
- [ ] je distingue l'état de l'objet en mémoire de l'état de la base
- [ ] je sais pourquoi un objet perd ses attributs après un `commit`

<details>
<summary>Corrigé - Exercice 20</summary>

```python
# etiquettes.py
from sqlmodel import Field, Relationship, SQLModel


class LivreEtiquette(SQLModel, table=True):
    """La table de liaison : deux clés étrangères, une clé primaire composée."""

    livre_id: int = Field(foreign_key="livre.id", primary_key=True)
    etiquette_id: int = Field(foreign_key="etiquette.id", primary_key=True)


class Livre(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    titre: str = Field(max_length=200)
    etiquettes: list["Etiquette"] = Relationship(
        back_populates="livres",
        link_model=LivreEtiquette,
    )


class Etiquette(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    libelle: str = Field(max_length=40)
    livres: list[Livre] = Relationship(
        back_populates="etiquettes",
        link_model=LivreEtiquette,
    )
```

**Question 1.** Mesuré : `['etiquette', 'livre', 'livreetiquette']`. `livreetiquette` est le nom de classe passé en minuscules, la table n'ayant pas de `__tablename__`.

La base jetable s'installe comme à l'exercice 19 (`tempfile`, `create_engine`, `create_all`), et les blocs suivants importent `Session` et `select` de `sqlmodel`.

**Question 2.**

```python
with Session(engine) as session:
    roman = Livre(titre="Dune")
    sf = Etiquette(libelle="science-fiction")
    aventure = Etiquette(libelle="aventure")
    roman.etiquettes = [sf, aventure]
    session.add(roman)
    session.commit()
```

Mesuré : `['science-fiction', 'aventure']`. Les deux étiquettes sont créées par la même session, et les deux lignes de liaison sont écrites après elles, sans que l'ordre ait à être précisé : la dépendance entre les tables le règle (§ IV.D).

**Question 3.** Le retrait se fait sur la liste de l'objet, et c'est un `commit` qui écrit la suppression du lien.

```python
with Session(engine) as session:
    roman = session.exec(select(Livre).where(Livre.titre == "Dune")).one()
    aventure = session.exec(select(Etiquette).where(Etiquette.libelle == "aventure")).one()
    roman.etiquettes.remove(aventure)
    session.add(roman)
    session.commit()

with Session(engine) as session:
    print("livres :", [livre.titre for livre in session.exec(select(Livre)).all()])
    print("étiquettes :", [e.libelle for e in session.exec(select(Etiquette)).all()])
    print("liens :", len(session.exec(select(LivreEtiquette)).all()))
```

Mesuré :

```text
livres : ['Dune']
étiquettes : ['science-fiction', 'aventure']
liens : 1
```

Le livre est toujours là, l'étiquette aussi, seul le lien a disparu. Retirer une liaison n'est pas supprimer une ligne d'entité, et c'est bien ce qu'on veut ici : l'étiquette `aventure` sert encore à d'autres livres.

**Question 4, les quatre affirmations.**

*Affirmation 1, fausse.*

```text
id avant add   : None
id après add   : None
id après flush : 2
```

Le 2 s'explique : `Dune` porte déjà l'identifiant 1. `add` met en attente, il n'écrit pas. L'identifiant vient de la base, donc il n'existe qu'après un envoi : `flush` ou `commit`.

*Affirmation 2, fausse.* Le même objet, après le `rollback` :

```text
en mémoire : 2
en base    : 1
```

`rollback` défait le travail de la base, pas la mémoire de l'objet. Une seule ligne subsiste en base, `Dune`, et l'objet garde un identifiant 2 qui ne désigne rien : c'est exactement le piège de la section V.B.

*Affirmation 3, fausse.*

```text
lecture après fermeture : DetachedInstanceError
```

Le `commit` a expiré les attributs ; la session est fermée, donc le `SELECT` de rafraîchissement ne peut pas partir. La sortie propre est de construire un modèle de données à l'intérieur de la session.

*Affirmation 4, fausse.* Voir la question 3 : seul le lien disparaît.

**Question 5.** Mesuré :

```text
UNIQUE constraint failed: livreetiquette.livre_id, livreetiquette.etiquette_id
```

Le refus vient de la clé primaire composée, pas d'une vérification dans le code. C'est la même garantie que celle décrite au chapitre 08, et elle vaut même si deux processus écrivent en même temps, ce qu'un `if` en Python ne saurait pas faire.

**Ce que l'exercice enseigne.** Une session n'est pas un cache ni un miroir de la base. C'est un carnet de travail : ce que l'objet porte en mémoire, ce que la base contient, et ce que la transaction a validé sont trois états distincts, et les confondre produit des identifiants fantômes et des objets détachés. Les quatre affirmations de la question 4 sont toutes fausses pour la même raison, lue sous quatre angles.

</details>

La médiathèque a servi de support aux chapitres 08 et 09, et c'est un choix. Un livre, un emprunt et une étiquette portent à eux trois tout ce que ces deux chapitres doivent montrer : une relation un-à-plusieurs avec sa clé étrangère, une relation plusieurs-à-plusieurs avec sa table d'association, et cette table qui devient ensuite une entité à part entière. Un cas plus pauvre aurait obligé à inventer ce qui manque, ou à laisser la difficulté de côté.

Le projet du parcours, lui, est une API de réservation de salles : une salle, une réservation, une relation entre les deux. Le chapitre suivant y revient et ne la quitte plus. Le domaine change ; la mécanique que vous venez d'acquérir, la classe de table, la session, la clé étrangère, la contrainte, ne change pas d'une ligne. C'est le point de ce passage : les relations ont été apprises sur un cas qui les porte toutes, pour être appliquées sur un cas qui n'en porte qu'une.

---

[← Chapitre précédent](08-modelisation-relationnelle.md) · [Sommaire](Readme.md) · [Chapitre suivant →](10-crud-persistant-requetes.md)
