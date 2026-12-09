[← Chapitre précédent](04-routes-parametres-et-documentation.md) · [Sommaire](Readme.md) · [Chapitre suivant →](06-crud-et-codes-http.md)

# 05 - Pydantic : validation et sérialisation

## Objectifs

Au chapitre précédent, une route acceptait un corps JSON (JavaScript Object
Notation) sans en vérifier la forme : tout ce qui arrive est un dictionnaire, et
la première erreur survient au milieu du traitement, au moment où vous lisez une
clé qui n'existe pas. Ce chapitre installe le contrat aux deux bords : des
classes qui refusent une donnée mal formée avant votre code, et des modèles qui
décident ce qui sort de l'API.

À l'issue de ce chapitre, vous serez capable de :

- écrire un modèle Pydantic et lire l'erreur qu'il produit ;
- contraindre un champ par sa longueur, ses bornes ou son format, et refuser les
  champs inconnus ;
- distinguer un champ obligatoire, un champ à valeur par défaut et un champ
  nullable ;
- séparer les modèles d'entrée, de sortie et internes ;
- configurer une route pour qu'un champ interne ne sorte jamais ;
- traduire une erreur de validation en message exploitable.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Modèle de données et annotations](#05-i-modèle-de-données-et-annotations)
- [II. Validation des champs](#05-ii-validation-des-champs)
- [III. Valeurs par défaut et optionalité](#05-iii-valeurs-par-défaut-et-optionalité)
- [IV. Modèles d'entrée et de sortie](#05-iv-modèles-dentrée-et-de-sortie)
- [V. response_model et exposition minimale](#05-v-response_model-et-exposition-minimale)
- [VI. Messages d'erreur lisibles](#05-vi-messages-derreur-lisibles)
- [Exercices](#05-exercices)

<a id="05-i-modèle-de-données-et-annotations"></a>

## I. Modèle de données et annotations

### A. Une classe qui décrit une forme

Pydantic lit les annotations d'une classe pour en déduire la forme attendue.
Vous n'écrivez ni constructeur, ni série de `if` de contrôle : vous déclarez les
champs.

```python
from pydantic import BaseModel


class User(BaseModel):
    name: str
    age: int
```

`BaseModel` fournit d'office le constructeur, l'affichage, l'égalité par valeur
et les deux méthodes de sérialisation employées plus bas. Un modèle n'est pas
une classe ordinaire : ses attributs sont validés à la construction, et la
classe sait décrire son propre schéma, ce dont FastAPI se sert pour la
documentation.

### B. Instancier, c'est valider

```python
utilisateur = User(name="Alice", age="30")

print(utilisateur)            # User(name='Alice', age=30)
print(type(utilisateur.age))  # <class 'int'>
```

La chaîne `"30"` est devenue un entier : Pydantic convertit ce qui peut l'être,
puis refuse le reste. Deux échecs courants, avec le message exact qu'ils
produisent :

```python
from pydantic import ValidationError

for corps in ({"name": "Alice"}, {"name": "Alice", "age": "trente"}):
    try:
        User(**corps)
    except ValidationError as erreur:
        for detail in erreur.errors():
            print(detail["loc"], "|", detail["msg"])
# ('age',) | Field required
# ('age',) | Input should be a valid integer, unable to parse string as an integer
```

Le premier cas est un champ manquant, le second un type inconvertible. Notez la
forme de l'échec : une exception, pas un retour `None`. Votre code n'a donc pas à
tester la validité d'une donnée déjà construite ; il traite l'erreur à un seul
endroit.

### C. Ce que le modèle ne fait pas

Un modèle décrit une forme, pas une autorisation. Il ne sait pas si l'appelant a
le droit d'écrire, si la salle est déjà réservée, ni si la base acceptera la
ligne. Ces vérifications vivent dans la route et dans les services. La frontière
tient en une phrase : Pydantic répond à "cette donnée est-elle bien formée ?",
jamais à "cette action est-elle légitime ?".

Un modèle Pydantic n'est pas non plus une table. Le chapitre 09 présentera
SQLModel, dont les classes de table sont précisément des modèles Pydantic
enrichis d'un lien vers la base.

<a id="05-ii-validation-des-champs"></a>

## II. Validation des champs

### A. Ce qui est converti, ce qui est refusé

| Reçu | Attendu | Résultat |
| --- | --- | --- |
| `"30"` | `int` | `30` |
| `0` | `bool` | `False` |
| `1` | `bool` | `True` |
| `3` | `bool` | refus, type `bool_parsing` |
| `"oui"` | `bool` | refus, type `bool_parsing` |
| `"trente"` | `int` | refus, type `int_parsing` |

La conversion n'est pas de la complaisance : un formulaire envoie du texte, une
base rend parfois `0` pour faux. Pydantic absorbe ces écarts de transport, mais
il ne devine rien. `"oui"` reste une chaîne, et `3` reste un entier trop grand
pour un booléen.

### B. Contraindre avec Field

Un type ne dit pas tout. Une réservation de quinze personnes pour une salle de
douze n'est pas moins bien typée qu'une réservation de dix personnes : elle est
invalide. `Field` ajoute ces bornes au modèle.

```python
from pydantic import BaseModel, Field


class Inscription(BaseModel):
    pseudo: str = Field(min_length=3, max_length=20)
    age: int = Field(ge=18, le=120)
    tags: list[str] = Field(default_factory=list)
```

Deux de ces règles, violées, rendent les messages que voici :

```python
# Inscription(pseudo="ro", age=42)
#   ('pseudo',) String should have at least 3 characters          string_too_short
# Inscription(pseudo="robin", age=17)
#   ('age',) Input should be greater than or equal to 18          greater_than_equal
```

Les bornes portent les noms habituels des inégalités : `ge` et `le` pour les
inégalités larges, `gt` et `lt` pour les strictes. Le format, lui, passe par une
expression régulière.

```python
class Creneau(BaseModel):
    debut: str = Field(pattern=r"^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}$")


Creneau(debut="12/01/2027")
# ('debut',) String should match pattern '^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}$'
#            string_pattern_mismatch
```

Une expression régulière est un contrat lisible par la machine et illisible par
un humain pressé. Elle sert à un format que le client produit à la machine
(horodatage, référence) ; pour un texte libre, la longueur suffit.

### C. Refuser les champs inconnus

Par défaut, un champ que le modèle ne déclare pas est ignoré, sans un mot.

```python
class Loose(BaseModel):
    nom: str


print(Loose(nom="a", prix=10))               # nom='a'
print("prix" in Loose(nom="a", prix=10).model_dump())  # False
```

Le client qui écrit `prix` au lieu de `tarif` reçoit un `200` et croit avoir
envoyé son prix. Le modèle strict ferme cette porte.

```python
from pydantic import ConfigDict


class Strict(BaseModel):
    model_config = ConfigDict(extra="forbid")

    nom: str


Strict(nom="a", prix=10)
# ('prix',) Extra inputs are not permitted    extra_forbidden
```

`model_config` remplace la classe `Config` de Pydantic 1 : c'est un attribut de
classe qui reçoit un `ConfigDict`. Pour un corps d'écriture, `extra="forbid"`
est le réglage à préférer : le refus est explicite, et le client apprend son
erreur au premier appel plutôt qu'au premier incident.

### D. Toutes les erreurs d'un coup

Pydantic n'abandonne pas au premier défaut : il valide l'objet entier et rend la
liste complète.

```python
class Reservation(BaseModel):
    salle: str = Field(min_length=2)
    debut: str = Field(pattern=r"^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}$")
    personnes: int = Field(ge=1, le=20)


try:
    Reservation(salle="A", debut="demain", personnes=0)
except ValidationError as erreur:
    print(erreur.error_count())  # 3
```

Trois erreurs d'un seul tenant. C'est ce qui permet à un client de corriger son
formulaire en une passe au lieu de découvrir les défauts un par un.

<a id="05-iii-valeurs-par-défaut-et-optionalité"></a>

## III. Valeurs par défaut et optionalité

### A. Un mot, trois situations

En Pydantic 2, "facultatif" veut dire "qui a une valeur par défaut". Un champ
nullable n'est pas forcément facultatif, et l'inverse est vrai aussi.

```python
class Compte(BaseModel):
    courriel: str                    # obligatoire, jamais None
    langue: str = "fr"               # facultatif, vaut "fr" si absent
    telephone: str | None = None     # facultatif, peut valoir None
    second_courriel: str | None      # obligatoire, mais peut valoir None
```

La dernière ligne surprend. Sans valeur par défaut, le champ reste obligatoire :
l'appelant doit l'écrire, même pour y mettre `null`.

```python
Compte(courriel="a@example.org")
# ('second_courriel',) Field required    missing

Compte(courriel="a@example.org", second_courriel=None)
# Compte(courriel='a@example.org', langue='fr', telephone=None,
#        second_courriel=None)
```

Règle de rédaction : un champ qui peut manquer porte `= None`, un champ qui doit
être fourni n'en porte pas. Le `| None` seul décrit la nullabilité, pas
l'absence.

### B. La valeur construite à chaque instance

Une liste écrite en valeur par défaut est recopiée par Pydantic pour chaque
instance : deux objets distincts ne partagent jamais la même liste. Le piège de
Python pur, où une valeur par défaut mutable est commune à tous les appels,
n'existe donc pas ici. `default_factory` reste la forme qui dit l'intention : la
valeur est construite à chaque instance, non recopiée.

```python
class Tags(BaseModel):
    libelles: list[str] = Field(default_factory=list)


premier = Tags()
premier.libelles.append("urgent")

print(premier.libelles)   # ['urgent']
print(Tags().libelles)    # []
```

Réservez `= []` aux défauts réellement constants. Dès que la valeur est
construite (une liste, un dictionnaire, la date du jour), `default_factory` dit
au lecteur ce qui se passe.

### C. Le cas de la mise à jour partielle

Une mise à jour ne transporte que les champs modifiés. Un modèle où tout est
facultatif rend la distinction entre "champ absent" et "champ mis à `null`".

```python
class MajClient(BaseModel):
    nom: str | None = None
    courriel: str | None = None
    ville: str | None = None


maj = MajClient(courriel="x@example.org")

print(maj.model_dump())
# {'nom': None, 'courriel': 'x@example.org', 'ville': None}

print(maj.model_dump(exclude_unset=True))
# {'courriel': 'x@example.org'}
```

Sans `exclude_unset=True`, les deux `None` écraseraient le nom et la ville du
client alors que le client n'a rien demandé. Ce paramètre sera votre outil de
base au chapitre 10, quand la mise à jour touchera la base.

<a id="05-iv-modèles-dentrée-et-de-sortie"></a>

## IV. Modèles d'entrée et de sortie

### A. Une classe par usage

Un même objet a plusieurs formes selon le moment de l'échange : ce que le client
envoie à la création n'a pas d'identifiant, ce que l'API renvoie n'a pas de
note interne, et ce que l'application garde porte les deux. Quatre classes donc,
dont une base commune.

Voici la réécriture en Pydantic 2 d'un petit schéma client, tel qu'on le
rencontre dans un projet réel :

```python
from pydantic import BaseModel, ConfigDict, Field


class ClientBase(BaseModel):
    """Champs communs a tous les usages d'un client."""

    nom: str = Field(min_length=1, max_length=60)
    prenom: str = Field(min_length=1, max_length=60)
    courriel: str
    ville: str
    newsletter: bool = False


class ClientCreation(ClientBase):
    """Corps attendu par la route de creation : rien de plus que la base."""


class ClientMaj(BaseModel):
    """Corps d'une mise a jour partielle : tout est facultatif."""

    nom: str | None = Field(default=None, min_length=1, max_length=60)
    prenom: str | None = Field(default=None, min_length=1, max_length=60)
    courriel: str | None = None
    ville: str | None = None
    newsletter: bool | None = None


class ClientLecture(ClientBase):
    """Ce que l'API renvoie : la base plus l'identifiant."""

    codcli: int


class ClientEnBase(ClientLecture):
    """Modele interne : porte en plus ce qui ne sort jamais."""

    model_config = ConfigDict(from_attributes=True)

    score_risque: float = 0.0
```

Quatre écarts avec ce que l'on trouve dans les projets écrits pour Pydantic 1,
et leur raison :

- `Optional[str] = None` devient `str | None = None`. La syntaxe d'union date de
  Python 3.10 et remplace `typing.Optional`, plus verbeux et longtemps confondu
  avec l'optionalité alors qu'il ne décrit que la nullabilité.
- `class Config: from_attributes = True` devient un `model_config` qui reçoit un
  `ConfigDict`. Sans cette option, valider un objet qui n'est pas un dictionnaire
  échoue avec le type `model_type`.
- `newsletter: Optional[int] = 0` devient `newsletter: bool = False`. Le `0` et
  le `1` d'une vieille colonne restent acceptés, et le type dit la vérité.
- `ClientMaj` n'hérite pas de `ClientBase`. Un héritage ferait passer tout champ
  obligatoire ajouté demain à la base dans le corps de mise à jour, sans que
  personne ne l'ait décidé.

### B. Pourquoi ne pas réutiliser le modèle interne

Il est tentant de déclarer la route avec `ClientEnBase` et de laisser sortir
l'objet tel quel. Deux choses alors voyagent vers le client sans décision : le
score de risque et la note interne. Un champ ajouté plus tard au modèle interne
partirait de même, sans revue.

Le modèle de sortie est une décision, pas un reflet. Il nomme ce que l'API
s'engage à rendre, et il vieillit à son rythme.

### C. Quatre formes pour un même objet

| Moment | Modèle | Contient |
| --- | --- | --- |
| création | `ClientCreation` | les champs fournis par le client |
| mise à jour | `ClientMaj` | les seuls champs modifiés |
| réponse | `ClientLecture` | l'identifiant et les champs publics |
| usage interne | `ClientEnBase` | tout, y compris ce qui ne sort jamais |

Un modèle d'entrée ne sert jamais de modèle de sortie, et l'inverse est vrai
aussi. La duplication de quelques lignes d'annotations est le prix de cette
séparation, et elle se paie une fois.

<a id="05-v-response_model-et-exposition-minimale"></a>

## V. response_model et exposition minimale

### A. Ce que la route déclare

`response_model` attache un modèle à la réponse d'une route. FastAPI s'en sert à
trois fins : documenter le schéma dans OpenAPI, valider ce que la fonction
retourne, et filtrer les champs que ce modèle ne déclare pas.

```python
from fastapi import FastAPI
from pydantic import BaseModel, ConfigDict, Field


class ClientIn(BaseModel):
    model_config = ConfigDict(extra="forbid")

    nom: str = Field(min_length=1, max_length=60)
    courriel: str
    remise_pct: int = Field(default=0, ge=0, le=50)


class ClientOut(BaseModel):
    id: int
    nom: str
    courriel: str


class ClientRecord(ClientIn):
    """Le modele interne : tout ce que l'application garde."""

    id: int
    score_risque: float = 0.0


app = FastAPI()


@app.post("/clients", response_model=ClientOut, status_code=201)
def creer_client(client: ClientIn) -> ClientRecord:
    return ClientRecord(id=1, score_risque=0.82, **client.model_dump())
```

Appelée avec un corps valide, la route rend exactement les champs du modèle de
sortie :

```json
{
  "id": 1,
  "nom": "Dupont",
  "courriel": "dupont@example.org"
}
```

Ni `score_risque`, ni `remise_pct` n'y figurent, alors que l'objet retourné les
portait tous les deux. Le filtrage est fait par la déclaration, pas par la
fonction.

### B. Le filtre agit à la sérialisation, pas avant

Le point mérite d'être vérifié, parce qu'une intuition fausse traîne ici. Si la
route retourne une instance d'une sous-classe du modèle de sortie, FastAPI filtre
quand même.

```python
class Lecture(BaseModel):
    id: int
    nom: str


class Interne(Lecture):
    score_risque: float = 0.0


interne = Interne(id=1, nom="Dupont", score_risque=0.82)

Lecture.model_validate(interne).model_dump()
# {'id': 1, 'nom': 'Dupont', 'score_risque': 0.82}
```

`model_validate` reconnaît une instance de la classe et la rend inchangée : la
sous-classe garde son champ. Pydantic ne filtre pas là. C'est FastAPI qui filtre,
au moment de sérialiser la réponse, et la même route déclarée avec
`response_model=Lecture` rend bien :

```json
{"id": 1, "nom": "Dupont"}
```

Conséquence pratique : ne comptez jamais sur une annotation de retour pour
masquer un champ. C'est `response_model` qui décide, et lui seul.

### C. Quand le contrat casse

Si la fonction retourne un objet auquel il manque un champ du modèle de sortie,
la réponse échoue. Pydantic lève une `ResponseValidationError`, FastAPI rend un
statut `500`, et le journal du serveur porte la ligne :

```text
{'type': 'missing', 'loc': ('response', 'nom'), 'msg': 'Field required', 'input': {'id': 1}}
```

Le `loc` commence par `response`, non par `body` : cela suffit à savoir de quel
côté de l'échange le contrat a cédé. Un `500` est ici le bon comportement : le
serveur a promis une forme et ne la tient pas. Mieux vaut une erreur visible
qu'une réponse incomplète que le client interprétera de travers.

<a id="05-vi-messages-derreur-lisibles"></a>

## VI. Messages d'erreur lisibles

### A. La forme d'une erreur de validation

`ValidationError.errors()` rend une liste de dictionnaires. Quatre clés servent
au quotidien : `loc` (le chemin du champ fautif), `msg` (le message), `type` (le
code de la règle violée) et `input` (la valeur reçue). Certains détails portent
en plus `ctx`, le contexte de la règle.

```python
# {'type': 'less_than_equal', 'loc': ['body', 'remise_pct'],
#  'msg': 'Input should be less than or equal to 50', 'input': 80,
#  'ctx': {'le': 50}}
```

`type` est le code stable de l'erreur : c'est la clé sur laquelle écrire un
traitement conditionnel. `msg`, lui, est en anglais et Pydantic peut le
reformuler ; ne le comparez jamais à une chaîne.

### B. Ce que FastAPI en fait déjà

Une erreur de validation sur un corps de requête ne produit pas une exception
jusqu'au client : FastAPI renvoie un statut `422` du protocole HTTP (HyperText
Transfer Protocol) et un corps JSON détaillé.

```json
{
  "detail": [
    {
      "type": "missing",
      "loc": ["body", "courriel"],
      "msg": "Field required",
      "input": {"nom": "Dupont"}
    }
  ]
}
```

`loc` commence par `body` : la première clé désigne l'emplacement dans la
requête, les suivantes le chemin dans le corps. Un client peut donc pointer le
champ fautif sans analyser de texte libre. Rien à écrire de votre côté : c'est
le comportement par défaut, et il est déjà exploitable.

### C. Traduire pour un humain

Reste l'interface graphique, qui n'affichera pas `string_too_short`. Une table
de correspondance suffit, appuyée sur `type` et jamais sur `msg`.

```python
from pydantic import BaseModel, ConfigDict, Field, ValidationError

MESSAGES = {
    "missing": "champ obligatoire absent",
    "int_parsing": "un nombre entier est attendu",
    "string_too_short": "chaine trop courte",
    "string_too_long": "chaine trop longue",
    "greater_than_equal": "valeur trop petite",
    "less_than_equal": "valeur trop grande",
    "string_pattern_mismatch": "format attendu non respecte",
    "extra_forbidden": "champ non prevu par le contrat",
}


def phrases(erreur: ValidationError) -> list[str]:
    """Rend une erreur de validation sous forme de phrases courtes."""
    sortie = []
    for detail in erreur.errors():
        chemin = ".".join(str(partie) for partie in detail["loc"])
        texte = MESSAGES.get(detail["type"], detail["msg"])
        sortie.append(f"{chemin} : {texte}")
    return sortie


class ReservationStricte(BaseModel):
    model_config = ConfigDict(extra="forbid")

    salle: str = Field(min_length=2, max_length=40)
    personnes: int = Field(ge=1, le=12)


try:
    ReservationStricte(salle="A", personnes=20, couleur="bleu")
except ValidationError as erreur:
    print(phrases(erreur))
# ['salle : chaine trop courte',
#  'personnes : valeur trop grande',
#  'couleur : champ non prevu par le contrat']
```

Le `msg` d'origine sert de repli : une erreur non prévue par la table sort en
anglais technique plutôt que de disparaître. Un message manquant vaut mieux
qu'un message muet.

Ce que la réponse ne doit jamais contenir : la trace d'exécution, le contenu
complet de la requête, ni le message d'une exception interne. Le `422` de FastAPI
s'arrête au détail des champs, et cette limite est la bonne.

<a id="05-exercices"></a>

## Exercices

### Exercice 10 - Transformer un corps permissif en contrat validé (durée ~20 min)

Une API de réservation de salles accepte aujourd'hui n'importe quel corps. Voici
la route en place :

```python
from fastapi import FastAPI

app = FastAPI()

reservations = []


@app.post("/reservations")
def creer_reservation(reservation: dict) -> dict:
    reservation["id"] = len(reservations) + 1
    reservations.append(reservation)
    return reservation
```

Le contrat attendu, à appliquer :

- `salle` : texte de 2 à 40 caractères, obligatoire ;
- `debut` : texte au format `AAAA-MM-JJTHH:MM`, obligatoire, soit l'année sur
  quatre chiffres, le mois, le jour, un `T`, puis l'heure et les minutes, comme
  `2027-01-12T09:00` ;
- `personnes` : entier de 1 à 12, obligatoire ;
- `options` : liste de textes, vide par défaut ;
- tout autre champ est refusé.

Écrivez les modèles d'entrée et de sortie, adaptez la route, puis répondez :

1. Quel statut HTTP et quel corps le client reçoit-il pour un corps qui viole
   deux règles à la fois ?
2. Qu'est-ce qui change, côté client, par rapport à la version qui acceptait un
   dictionnaire libre ?

<details>
<summary>Corrigé - Exercice 10</summary>

Les deux modèles, puis la route :

```python
from fastapi import FastAPI
from pydantic import BaseModel, ConfigDict, Field


class ReservationIn(BaseModel):
    model_config = ConfigDict(extra="forbid")

    salle: str = Field(min_length=2, max_length=40)
    debut: str = Field(pattern=r"^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}$")
    personnes: int = Field(ge=1, le=12)
    options: list[str] = Field(default_factory=list)


class ReservationOut(BaseModel):
    id: int
    salle: str
    debut: str
    personnes: int
    options: list[str]


app = FastAPI()
reservations: list[ReservationOut] = []


@app.post("/reservations", response_model=ReservationOut, status_code=201)
def creer_reservation(corps: ReservationIn) -> ReservationOut:
    ligne = ReservationOut(id=len(reservations) + 1, **corps.model_dump())
    reservations.append(ligne)
    return ligne
```

Le corps valide rend un `201` :

```json
{
  "id": 1,
  "salle": "Amphi B",
  "debut": "2027-01-12T09:00",
  "personnes": 10,
  "options": []
}
```

Les refus, tous mesurés sur cette route, avec leur code et leur `type` :

| Corps envoyé | Statut | `loc` | `type` |
| --- | --- | --- | --- |
| `salle` valant `"A"` | 422 | `body.salle` | `string_too_short` |
| `debut` valant `"12/01/2027"` | 422 | `body.debut` | `string_pattern_mismatch` |
| `personnes` valant `15` | 422 | `body.personnes` | `less_than_equal` |
| un champ `couleur` en plus | 422 | `body.couleur` | `extra_forbidden` |
| `personnes` absent | 422 | `body.personnes` | `missing` |

1. Deux règles violées à la fois, par exemple `salle` valant `"A"` et
   `personnes` valant `15`, rendent un `422` unique dont `detail` porte les deux
   erreurs : Pydantic valide l'objet entier avant de rendre la liste. C'est ce
   qui permet au client de tout corriger en une passe.
2. Côté client, trois changements. Le refus arrive avant tout traitement, donc
   aucune ligne invalide n'entre dans la liste. Le corps de la réponse d'erreur
   désigne le champ fautif par un chemin stable, ce qui autorise un affichage
   automatique. Enfin `extra="forbid"` transforme une faute de frappe en erreur
   visible, là où l'ancienne route l'enregistrait en silence.

Le choix de `response_model` n'est pas décoratif : sans lui, la réponse
contiendrait tout ce que la fonction retourne, et un champ ajouté plus tard au
modèle interne sortirait sans revue.

</details>

### Exercice 11 - Faire disparaître un champ interne (durée ~15 min)

Une route de lecture rend aujourd'hui l'objet interne complet :

```python
from fastapi import FastAPI
from pydantic import BaseModel


class ClientEnBase(BaseModel):
    codcli: int
    nom: str
    courriel: str
    score_risque: float = 0.0
    note_interne: str | None = None


interne = ClientEnBase(
    codcli=42,
    nom="Dupont",
    courriel="d@example.org",
    score_risque=0.82,
    note_interne="relance a faire",
)

app = FastAPI()


@app.get("/clients/{codcli}")
def lire_client(codcli: int) -> ClientEnBase:
    return interne
```

La réponse porte `score_risque` et `note_interne`, deux informations qui ne
doivent pas sortir de l'application.

1. Modifiez la route pour que la réponse ne contienne plus que `codcli`, `nom` et
   `courriel`, sans retirer les deux champs du modèle interne.
2. Un champ `ville` est ajouté au modèle de sortie alors que l'objet retourné ne
   le porte pas. Que reçoit le client, et où le serveur l'apprend-il ?

<details>
<summary>Corrigé - Exercice 11</summary>

Un modèle de sortie séparé, et `response_model` sur la route :

```python
class ClientLecture(BaseModel):
    codcli: int
    nom: str
    courriel: str


@app.get("/clients/{codcli}", response_model=ClientLecture)
def lire_client(codcli: int) -> ClientEnBase:
    return interne
```

Avant, la réponse était :

```json
{
  "codcli": 42,
  "nom": "Dupont",
  "courriel": "d@example.org",
  "score_risque": 0.82,
  "note_interne": "relance a faire"
}
```

Après, elle est réduite au modèle déclaré :

```json
{"codcli": 42, "nom": "Dupont", "courriel": "d@example.org"}
```

Le modèle interne n'a pas changé : les deux champs restent disponibles pour le
code, ils ne sont simplement plus déclarés dans le contrat de sortie.

Une précision utile : c'est bien la déclaration de la route qui filtre. La même
instance passée par `ClientLecture.model_validate(interne)` garde son champ
supplémentaire, parce que Pydantic reconnaît la sous-classe et rend l'objet tel
quel. Ne tirez donc aucune conclusion d'un essai fait hors de la route.

2. Le champ `ville` étant obligatoire dans le modèle de sortie et absent de
   l'objet retourné, la sérialisation échoue : Pydantic lève une
   `ResponseValidationError` et le client reçoit un statut `500` avec un corps
   `Internal Server Error`. Le journal du serveur porte le détail :

```text
{'type': 'missing', 'loc': ('response', 'ville'), 'msg': 'Field required', 'input': ...}
```

Le contrat a cédé du côté `response`, pas du côté `body`. Un `500` en dit long
sur le sérieux du modèle de sortie, et c'est précisément pourquoi il ne faut
jamais y déclarer un champ que la fonction ne fournit pas.

</details>

---

[← Chapitre précédent](04-routes-parametres-et-documentation.md) · [Sommaire](Readme.md) · [Chapitre suivant →](06-crud-et-codes-http.md)
