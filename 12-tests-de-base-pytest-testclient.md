[← Chapitre précédent](11-configuration-structure-projet.md) · [Sommaire](Readme.md) · [Chapitre suivant →](13-docker-et-execution-locale.md)

# 12 - Tests de base avec pytest et TestClient

## Objectifs

Votre API répond, mais rien ne le prouve sinon vous, un terminal ouvert et une requête
tapée à la main. Ce chapitre installe le plus petit filet possible : deux tests qui
appellent l'API sans démarrer de serveur, et qui échouent à votre place quand une route
disparaît ou qu'un champ change de nom.

À l'issue de ce chapitre, vous serez capable de :

- expliquer ce qu'un test de fumée vérifie, et ce qu'il laisse passer ;
- écrire un test que pytest découvre et exécute ;
- appeler une route depuis un test, sans serveur ni port ;
- distinguer l'assertion d'un succès de celle d'un refus ;
- brancher les tests sur une base isolée sans toucher aux données de développement.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Pourquoi un test de fumée](#12-i-pourquoi-un-test-de-fumée)
- [II. Découverte et assertions pytest](#12-ii-découverte-et-assertions-pytest)
- [III. Client de test FastAPI](#12-iii-client-de-test-fastapi)
- [IV. Un succès et une erreur](#12-iv-un-succès-et-une-erreur)
- [V. Base de test minimale et limites](#12-v-base-de-test-minimale-et-limites)
- [VI. Ce qui sera approfondi ensuite](#12-vi-ce-qui-sera-approfondi-ensuite)
- [Exercices](#12-exercices)

<a id="12-i-pourquoi-un-test-de-fumée"></a>

## I. Pourquoi un test de fumée

Un test de fumée (*smoke test*) vérifie qu'un programme démarre et que ses chemins
principaux répondent. L'expression vient du matériel électronique : on branche la carte,
on met sous tension, et on regarde si quelque chose fume. On ne mesure pas la
consommation, on constate que rien n'a brûlé.

Transposé à une API, cela donne trois vérifications, et pas une de plus :

- l'application s'importe, et ses modules se trouvent ;
- une route répond avec le statut annoncé par son contrat ;
- le corps de la réponse a la forme attendue, avec les champs attendus.

### A. Ce qu'un tel test attrape

- une route supprimée ou renommée par mégarde pendant un découpage ;
- un champ du schéma d'échange qui change de nom, et le client qui ne le voit pas ;
- une règle de validation devenue trop stricte, qui refuse une entrée jusque-là
  acceptée ;
- une exception non traitée qui transforme un `201` attendu en `500`.

Ce sont les pannes d'un projet qui bouge vite : celles qu'on introduit en croyant ne
toucher qu'un fichier.

### B. Ce qu'il n'attrape pas

Un test de fumée ne mesure pas la qualité, il constate que le service tient debout.

- un calcul juste sur l'exemple et faux sur une valeur limite ;
- une route qui répond `200` à tout le monde, y compris à qui n'a rien à y faire ;
- une écriture concurrente qui perd une ligne sur deux ;
- une requête lente, un index manquant, une fuite de mémoire.

Le 4 juin 1996, au premier vol d'Ariane 5, la perte complète des informations de guidage
survient 37 secondes après l'allumage du moteur principal, et le lanceur se désintègre
peu après. La commission d'enquête de l'Agence spatiale européenne conclut à une erreur
de spécification et de conception dans le logiciel du système de référence inertielle,
qui a traité une valeur hors des bornes qu'il avait prévues sans que ce cas ait été
testé. La leçon n'est pas qu'il fallait tout tester ; c'est qu'un cas jamais exécuté est
un cas supposé.

### C. Pourquoi maintenant

L'API vient d'être découpée en routeurs, modèles et dépendances au chapitre précédent, et
le chapitre suivant l'enferme dans une image Docker. Deux tests de dix lignes suffisent à
savoir si ce déplacement a cassé quelque chose. C'est le meilleur rapport entre l'effort
et le risque couvert, et c'est la raison de le faire avant d'écrire les tests plus fins.

> ℹ️ Le présent chapitre n'est pas une stratégie de test : deux tests qui passent ne
> disent rien de ce qui n'est pas testé. La stratégie, les fixtures, les doublures et la
> couverture sont traitées dans le module de tests logiciels qui suit.

<a id="12-ii-découverte-et-assertions-pytest"></a>

## II. Découverte et assertions pytest

pytest est un outil de test qui s'installe à côté de Python : il ne fait pas partie de la
bibliothèque standard, contrairement à `unittest`. Il n'impose ni classe ni héritage, et
repose sur l'instruction `assert` du langage.

pytest n'est pas une dépendance de l'application, et `httpx` ne le sera pas davantage
(section III). Les deux se rangent dans un fichier de développement séparé,
`requirements-dev.txt`, posé à côté de `requirements.txt` ; le chapitre 11 le place dans
l'arborescence du projet, en voici le rappel :

```text
# requirements-dev.txt
-r requirements.txt
pytest
httpx
```

```bash
pip install -r requirements-dev.txt
```

L'image du chapitre 13 est une image de développement : elle installe ce fichier-là en
plus de `requirements.txt`, et c'est pour cela que les tests y tournent aussi. Séparer les
deux fichiers ne sert donc pas à écarter pytest de l'image, mais à garder la trace de ce
qui est un outil et de ce qui est une dépendance de l'application.

### A. Un fichier, une fonction

```python
# tests/test_premier.py
def test_addition():
    assert 1 + 1 == 2
```

```bash
python -m pytest
```

La commande s'écrit depuis la racine du projet. pytest y cherche les fichiers nommés
`test_*.py` ou `*_test.py`, puis, dans chacun, les fonctions dont le nom commence par
`test`. Rien d'autre n'est exécuté.

Le corollaire surprend une première fois : une fonction mal nommée est ignorée en
silence, et la campagne se termine par `no tests ran`, qu'on lit d'abord comme une
bonne nouvelle.

### B. L'assertion

`assert` est le mot-clé ordinaire de Python. pytest le réécrit à la compilation pour
savoir ce qui est comparé, et, en cas d'échec, il affiche le nom du test, la ligne
fautive, la valeur des deux membres et un résumé de campagne terminé par
`1 failed`.

Deux conséquences pratiques :

- une assertion par propriété vérifiée, avec un nom de test qui dit laquelle : quand
  l'une tombe, vous savez quoi lire ;
- un message ajouté après une virgule ne remplace pas l'affichage de pytest, il
  l'explique : `assert reponse.status_code == 201, f"réponse reçue : {reponse.text}"`.

### C. Où lancer la commande

Toujours depuis la racine du projet, celle qui contient le dossier `app/`, et toujours
sous la forme `python -m pytest`.

Le `-m` n'est pas décoratif. `python -m pytest` exécute pytest comme un module de
l'interpréteur, qui ajoute alors le dossier courant à son chemin d'import : le
`from app.main import app` du test trouve le paquet `app`. La commande `pytest` seule
lance l'exécutable installé dans l'environnement virtuel, sans passer par l'interpréteur,
et le dossier courant n'arrive pas au chemin d'import : pytest y ajoute le dossier du
fichier de test, pas la racine du projet. Le premier test s'arrête alors sur
`ModuleNotFoundError: No module named 'app'`.

Mesuré sur le projet des chapitres 11 et 12, sans `tests/__init__.py` : `pytest` rend le
code 2 sur ce message, `python -m pytest` rend `2 passed`. Contre-mesure, même projet avec
le fichier `tests/__init__.py` : les deux formes rendent `2 passed`. Le défaut dépend donc
de la disposition des fichiers, pas de votre code, et une campagne qui passe aujourd'hui
peut casser au premier déplacement de test. `python -m pytest` marche dans les deux cas :
c'est la seule forme que ce cours emploie.

Deux options utiles au passage : `python -m pytest -q` pour un résumé court, et
`python -m pytest tests/test_reservations.py::test_creation_reservation_reussie` pour ne
lancer qu'un test pendant la mise au point.

<a id="12-iii-client-de-test-fastapi"></a>

## III. Client de test FastAPI

FastAPI fournit un client de test construit sur HTTPX, une bibliothèque cliente HTTP pour
Python. Le paquet `httpx` doit être installé pour que `TestClient` fonctionne, même si
l'application, elle, n'en a pas besoin pour tourner.

```python
# tests/test_reservations.py
"""Tests de fumée des routes de réservation."""

from fastapi.testclient import TestClient

from app.main import app

ENDPOINT_RESERVATIONS = "/reservations"

client = TestClient(app)


def test_liste_des_reservations():
    reponse = client.get(ENDPOINT_RESERVATIONS)
    assert reponse.status_code == 200
    assert isinstance(reponse.json(), list)
```

L'adresse vient de `API_PREFIX`, lu dans l'environnement au chapitre 11, et vide par
défaut : le chemin se réduit donc au préfixe du routeur. Une adresse recopiée dans dix
tests transforme un changement d'adresse en dix corrections, dont une oubliée : d'où la
constante en haut du module.

Ce test lit la base de développement, à condition qu'elle ait été initialisée par
`python -m app.db.init` (chapitre 11). Mesuré sans cette étape : la table n'existe pas, la
route rend `500` sur `no such table: reservation`, et le test échoue alors qu'il est juste.
Le verdict dépend donc de l'état du poste, ce qui est une dépendance encombrante ; la
section V montre comment s'en affranchir.

### A. Ce qui se passe réellement

Le client fabrique une requête et la remet directement à l'application, dans le même
processus. Aucun port n'est ouvert, aucun serveur uvicorn n'est lancé, aucun paquet ne
traverse une carte réseau.

Le chemin parcouru reste pourtant complet : routage, dépendances, validation Pydantic,
sérialisation, gestion des erreurs. Ce qui est court-circuité, c'est le transport.

La conséquence tient en deux phrases. Un test vert prouve que l'application répond, pas
qu'elle démarre : ni le port, ni la commande de lancement, ni le conteneur ne sont
vérifiés ici. Le chapitre suivant s'en charge autrement.

### B. Envoyer un corps, lire une réponse

`client.post(url, json={...})` sérialise le dictionnaire en JSON (JavaScript Object
Notation) et pose l'en-tête `Content-Type: application/json`. À la lecture,
`reponse.json()` fait l'inverse, `reponse.status_code` donne le code de statut et
`reponse.text` le corps brut, utile quand la réponse n'est pas du JSON.

<a id="12-iv-un-succès-et-une-erreur"></a>

## IV. Un succès et une erreur

Un test d'API se lit en deux temps : le code de statut, puis le corps de la réponse. Le
statut seul dit qu'il s'est passé quelque chose de la famille attendue ; le corps seul ne
dit pas si le serveur a répondu `201` ou `500`.

### A. L'assertion d'un succès

Pour une création, trois propriétés distinctes méritent chacune leur ligne :

```python
assert reponse.status_code == 201
assert corps["salle_id"] == 1        # l'entrée du client a été transportée
assert "id" in corps                 # le serveur a décidé quelque chose de plus
```

- le `201` prouve que la route existe et que l'écriture a abouti ;
- la valeur de `salle_id` prouve que le corps envoyé a été lu, et non ignoré ;
- la présence de `id` prouve que la réponse contient la ressource créée, pas un accusé
  de réception vide.

Un test qui n'affirme que le `201` passe sur une API qui accepte le corps et le jette.
C'est exactement le genre de régression qu'on introduit en refactorant une signature.

### B. L'assertion d'un refus

FastAPI valide le corps avec Pydantic avant d'appeler la route. Un champ absent ou d'un
type impossible produit un `422`, dont le corps détaille chaque erreur :

```json
{
  "detail": [
    {
      "type": "missing",
      "loc": ["body", "salle_id"],
      "msg": "Field required"
    }
  ]
}
```

Chaque entrée porte le type d'erreur, son emplacement, un message destiné à un humain et
la valeur reçue, omise dans cet extrait.

Ce que l'on affirme, c'est le code, puis l'emplacement de l'erreur :

```python
assert reponse.status_code == 422
detail = reponse.json()["detail"]
assert detail[0]["loc"] == ["body", "salle_id"]
```

`loc` est le chemin de l'erreur, lu par un programme ; `msg` est une phrase destinée à un
humain, et sa formulation peut changer d'une version de Pydantic à l'autre. On n'affirme
jamais sur `msg`.

`detail[0]` suppose un corps invalide pour une seule raison. Si trois champs manquent, le
serveur en signale trois, dans un ordre que rien ne garantit : gardez l'entrée fautive sur
un seul champ, ou cherchez l'emplacement dans la liste au lieu de l'indexer.

<a id="12-v-base-de-test-minimale-et-limites"></a>

## V. Base de test minimale et limites

Le client de la section III utilise l'application telle qu'elle est configurée, donc la
base pointée par `DATABASE_URL`, c'est-à-dire `sqlite:///./data/app.db`. Un test de
création y écrit une vraie ligne. Relancé deux fois, il en écrit deux, et le jour où
l'API refuse un doublon, le second passage échoue pour une raison qui n'a rien à voir avec
le code testé.

### A. Remplacer la dépendance de session

Le chapitre 11 a montré que la session arrive dans les routes par une dépendance,
`get_session`. FastAPI permet de lui substituer une autre fonction pendant les tests, sans
toucher au code de l'application :

```python
# tests/test_reservations.py - le même fichier, complété
from fastapi.testclient import TestClient
from sqlalchemy.pool import StaticPool
from sqlmodel import Session, SQLModel, create_engine

from app.db.session import get_session
from app.main import app

# Une base SQLite en mémoire, conservée d'une session à l'autre.
MOTEUR_TEST = create_engine(
    "sqlite://",
    connect_args={"check_same_thread": False},
    poolclass=StaticPool,
)


def _session_de_test():
    """Dépendance de session branchée sur la base de test."""
    with Session(MOTEUR_TEST) as session:
        yield session


def client_de_test() -> TestClient:
    """Rend un client branché sur une base de test vide, au schéma créé."""
    SQLModel.metadata.drop_all(MOTEUR_TEST)
    SQLModel.metadata.create_all(MOTEUR_TEST)
    app.dependency_overrides[get_session] = _session_de_test
    return TestClient(app)
```

Trois détails portent tout le mécanisme.

- `"sqlite://"` désigne une base en mémoire, sans fichier : rien à nettoyer après la
  campagne.
- `StaticPool` garde une seule connexion pour tous les usages. Sans lui, une base en
  mémoire ouverte par une autre connexion serait une base neuve, donc vide.
- `drop_all` avant `create_all` garantit que chaque test part de zéro. Le moteur, lui,
  vit aussi longtemps que le processus : sans cette ligne, le deuxième test hérite des
  lignes du premier.

Deux points d'ordre, souvent confondus. Le remplacement de dépendance est consulté à
chaque requête, pas à la construction du client : le poser après `TestClient(app)`
fonctionne, et ce qui compte est qu'il soit en place avant l'appel. La remise à zéro, elle,
n'a lieu que dans `client_de_test()` : un test qui garde le client de module de la
section III ne la déclenche jamais, et son verdict dépend alors de l'état du poste.

La table des modèles est construite à partir des classes SQLModel, pas d'une migration :
c'est ce qui rend l'installation tenable en six lignes, et c'est aussi sa principale
limite, énoncée juste après.

### B. Ce que cette base ne prouve pas

- **Le schéma vient du code, pas de la base réelle.** Une migration oubliée, une colonne
  ajoutée à la main en développement : rien de tout cela n'apparaît ici.
- **SQLite n'impose pas les clés étrangères par défaut.** Le réglage `PRAGMA foreign_keys`
  vaut `0` à l'ouverture, et une insertion pointant vers une salle absente passe sans
  erreur. Le test de création ne prouve donc pas que la salle existe.
- **Deux tests peuvent se voir.** La base est partagée par le moteur : l'isolation dépend
  de la ligne `drop_all`, pas de la structure du test.
- **Aucune couverture n'est mesurée.** Une route jamais appelée ne laisse aucune trace
  dans le résumé de campagne.
- **Le transport n'est pas testé.** Ni port, ni uvicorn, ni conteneur, ni proxy.

### C. Une autre voie, écartée

On peut aussi poser `DATABASE_URL=sqlite:///./test.db` dans l'environnement avant de
lancer `python -m pytest`. C'est plus court à écrire, plus fragile à l'usage : la
configuration est lue à l'import, donc le résultat dépend de l'ordre des imports, et la
campagne laisse un fichier derrière elle. La substitution de dépendance dit explicitement
ce qu'elle remplace ; c'est ce qui la rend préférable dans un test.

<a id="12-vi-ce-qui-sera-approfondi-ensuite"></a>

## VI. Ce qui sera approfondi ensuite

Ce chapitre a posé un filet, pas une méthode. Le module Tests logiciels avec Python, qui
suit ce parcours, reprend exactement ces deux tests comme point de départ, et comble ce
qui manque ici :

- **les fixtures** : le `client_de_test()` ci-dessus est la version pauvre du mécanisme,
  recopié à chaque fichier de test ;
- **les doublures** : remplacer un service externe, simuler une panne réseau, tester une
  règle sans base du tout ;
- **la couverture** : mesurer ce qui n'est jamais exécuté, et savoir ce que le chiffre ne
  dit pas ;
- **la stratégie** : combien de tests unitaires, combien de tests d'intégration, combien
  de bout en bout, et pourquoi dans ces proportions ;
- **les cas limites et les erreurs métier** : `404`, `409`, chevauchement de réservations,
  écrits systématiquement plutôt qu'à l'occasion ;
- **l'exécution en continu** : la suite lancée à chaque proposition de modification, dans
  le module Qualité logicielle, avec la question du temps d'exécution.

Ce que vous savez faire en sortant d'ici suffit à un livrable : prouver, en une commande,
que l'API répond encore à ce qu'elle promettait.

<a id="12-exercices"></a>

## Exercices

Les deux exercices complètent le fichier `tests/test_reservations.py` amorcé plus haut. Ils
se font à la suite, dans un projet dont l'arborescence est celle du chapitre 11.

### Exercice 25 - Le test de la création réussie
Écrivez la fonction `test_creation_reservation_reussie` dans `tests/test_reservations.py`.

Contraintes :

1. le test ne doit rien écrire dans la base de développement ;
2. il envoie sur `POST /reservations` un corps complet, celui du schéma d'entrée :
   `salle_id` à 1, `debut` à `2027-01-11T09:00:00+01:00`, `fin` à
   `2027-01-11T12:00:00+01:00`, `demandeur` à `Camille Roy`, `effectif` à 4 ;
3. il vérifie le code de statut, la valeur de `salle_id` dans la réponse et la présence
   d'un `id` ;
4. il passe avec `python -m pytest` lancé depuis la racine du projet, et repasse si on le
   relance.

Le corps porte les cinq champs que le client envoie, plus l'identifiant que seul le serveur
décide. Un champ manquant ne rend pas `201` mais `422` : la validation du schéma refuse le
corps avant d'appeler la route, et le test ne peut pas passer.

Le point 4 est celui qui fait la différence entre un test et une écriture : lancez la
campagne deux fois de suite.

<details>
<summary>Corrigé - Exercice 25</summary>

Le test utilise le client et la base isolée de la section V. Le fichier, en-tête et
`client_de_test()` compris ; le test de liste de la section III peut rester à côté, à
condition de prendre `client_de_test()` comme les autres, sans quoi il lit la base de
développement et son verdict dépend de l'état du poste :

```python
# tests/test_reservations.py
"""Tests de fumée des routes de réservation."""

from fastapi.testclient import TestClient
from sqlalchemy.pool import StaticPool
from sqlmodel import Session, SQLModel, create_engine

from app.db.session import get_session
from app.main import app

ENDPOINT_RESERVATIONS = "/reservations"

MOTEUR_TEST = create_engine(
    "sqlite://",
    connect_args={"check_same_thread": False},
    poolclass=StaticPool,
)


def _session_de_test():
    """Dépendance de session branchée sur la base de test."""
    with Session(MOTEUR_TEST) as session:
        yield session


def client_de_test() -> TestClient:
    """Rend un client branché sur une base de test vide, au schéma créé."""
    SQLModel.metadata.drop_all(MOTEUR_TEST)
    SQLModel.metadata.create_all(MOTEUR_TEST)
    app.dependency_overrides[get_session] = _session_de_test
    return TestClient(app)


def test_creation_reservation_reussie():
    client = client_de_test()

    reponse = client.post(
        ENDPOINT_RESERVATIONS,
        json={
            "salle_id": 1,
            "debut": "2027-01-11T09:00:00+01:00",
            "fin": "2027-01-11T12:00:00+01:00",
            "demandeur": "Camille Roy",
            "effectif": 4,
        },
    )

    assert reponse.status_code == 201
    corps = reponse.json()
    assert corps["salle_id"] == 1
    assert "id" in corps
```

Ce que chaque ligne défend :

- `client_de_test()` reconstruit une base vide à chaque appel, et branche la dépendance
  `get_session` sur elle. C'est le point 1 de l'énoncé : la base de développement n'est
  jamais touchée.
- le corps envoyé est celui de l'énoncé, recopié sans transformation. Les dates sont des
  chaînes au format ISO 8601, la norme d'écriture des dates ; c'est Pydantic qui les
  convertit en `datetime` côté serveur. Elles portent un décalage horaire, comme tous les
  horodatages du socle : une date sans décalage est refusée en `422` par le validateur du
  chapitre 10, et, si le corps passait outre, en `StatementError` par l'épingle
  `sqlmodel==0.0.50` du chapitre 11 ; le test échoue alors sur cette erreur au lieu de
  lire le `201` attendu.
- `corps["salle_id"] == 1` attrape une route qui aurait cessé de lire le corps ;
  `"id" in corps` attrape une réponse qui ne rendrait plus la ressource créée.

Le test ne crée pas de salle, et ce n'est pas un oubli : la base de test n'impose pas la
clé étrangère (section V.B), donc la réservation est acceptée sans salle. Le jour où l'API
vérifiera que la salle existe, ce test devra créer la sienne avant d'envoyer la
réservation.

Le point 4 se vérifie en lançant deux fois `python -m pytest` : la seconde campagne doit
afficher le même nombre de tests passés. Si elle échoue sur un doublon, c'est que la base
a survécu d'une campagne à l'autre, donc que `drop_all` a été oublié.

</details>

### Exercice 26 - Le test de l'entrée invalide
Écrivez la fonction `test_creation_reservation_entree_invalide` dans le même fichier.

Le corps envoyé est celui de l'exercice 25, `salle_id` retiré : `debut` à
`2027-01-11T09:00:00+01:00`, `fin` à `2027-01-11T12:00:00+01:00`, `demandeur` à
`Camille Roy`, `effectif` à 4. Le champ `salle_id` est absent, et c'est la seule chose qui
cloche.

Le test vérifie trois choses :

1. le code de statut vaut `422` ;
2. l'erreur est signalée à l'emplacement `["body", "salle_id"]` ;
3. aucune réservation n'a été créée.

Pour la troisième, relisez la collection avec `GET /reservations` après le refus.
Une entrée invalide ne doit rien écrire.

<details>
<summary>Corrigé - Exercice 26</summary>

Le test s'ajoute au fichier de l'exercice 25, dont il reprend l'en-tête et
`client_de_test()`.

```python
def test_creation_reservation_entree_invalide():
    client = client_de_test()

    reponse = client.post(
        ENDPOINT_RESERVATIONS,
        json={
            "debut": "2027-01-11T09:00:00+01:00",
            "fin": "2027-01-11T12:00:00+01:00",
            "demandeur": "Camille Roy",
            "effectif": 4,
        },
    )

    assert reponse.status_code == 422
    detail = reponse.json()["detail"]
    assert detail[0]["loc"] == ["body", "salle_id"]

    assert client.get(ENDPOINT_RESERVATIONS).json() == []
```

Trois assertions, trois idées différentes :

- `422` et non `400` : le corps n'est pas refusé par une règle métier, il est refusé par
  la validation du schéma, avant même que la route soit appelée. C'est la distinction que
  l'API doit tenir, et ce test la tient.
- `detail[0]["loc"]` vaut `["body", "salle_id"]`, et pas `["query", "salle_id"]` ni
  `["body"]` seul : on vérifie où le serveur a cherché le champ manquant, pas seulement
  qu'il a refusé.
- la collection relue est vide : c'est l'assertion que personne n'écrit et qui attrape
  les routes qui enregistrent avant de valider.

Pour voir ce que pytest affiche vraiment, cassez volontairement la deuxième assertion,
remplacez `"salle_id"` par `"salle"`, relancez `python -m pytest`, lisez, puis
rétablissez. Un échec lu une fois vaut dix succès.

</details>

---

[← Chapitre précédent](11-configuration-structure-projet.md) · [Sommaire](Readme.md) · [Chapitre suivant →](13-docker-et-execution-locale.md)
