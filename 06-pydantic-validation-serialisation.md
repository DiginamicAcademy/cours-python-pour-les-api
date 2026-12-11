[← Chapitre précédent](05-routes-parametres-et-documentation.md) · [Sommaire](Readme.md) · [Chapitre suivant →](07-crud-et-codes-http.md)

# 06 - Pydantic : validation et sérialisation

## Objectifs

Au chapitre précédent, un corps de requête est devenu un objet typé : la
fonction reçoit un modèle déjà rempli, et un type qui ne convient pas rend une
réponse 422 sans que la fonction soit appelée. Ce premier niveau s'arrêtait là,
et le disait : les règles fines, la séparation des modèles d'entrée et de sortie
et la maîtrise de ce qui sort de l'API restaient à traiter. Ce chapitre installe
ces trois choses, aux deux bords de l'échange.

À l'issue de ce chapitre, vous serez capable de :

- écrire un modèle Pydantic et lire l'erreur qu'il produit ;
- contraindre un champ par sa longueur, ses bornes ou son format, et refuser les
  champs inconnus ;
- distinguer un champ obligatoire, un champ à valeur par défaut et un champ nullable ;
- séparer le modèle d'entrée du modèle de sortie, et dire quelle promesse porte chacun ;
- configurer une route pour que la réponse ne contienne que les champs déclarés ;
- traduire une erreur de validation en message exploitable.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

> ℹ️ Versions mesurées. Les sorties de ce chapitre ont été obtenues avec Python 3.13.5, FastAPI 0.166.0 et Pydantic 2.14.4. Un message d'erreur, un code de type ou l'ordre des clés d'une réponse dépendent de ces versions : une sortie recopiée d'une autre installation peut différer sans que le code soit faux.

## Sommaire

- [I. Modèle de données et annotations](#06-i-modèle-de-données-et-annotations)
- [II. Validation des champs](#06-ii-validation-des-champs)
- [III. Valeurs par défaut et optionalité](#06-iii-valeurs-par-défaut-et-optionalité)
- [IV. Modèles d'entrée et de sortie](#06-iv-modèles-dentrée-et-de-sortie)
- [V. response_model et exposition minimale](#06-v-response_model-et-exposition-minimale)
- [VI. Messages d'erreur lisibles](#06-vi-messages-derreur-lisibles)
- [Exercices](#06-exercices)

<a id="06-i-modèle-de-données-et-annotations"></a>

## I. Modèle de données et annotations

Une classe de modèle ne dit pas seulement quels champs existent. Elle fixe, à
un seul endroit et avant tout traitement, ce qui est accepté, ce qui est
converti et ce qui est refusé. Cette section montre comment elle le fait, et où
s'arrête son pouvoir.

### A. Une classe qui décrit une forme

Pydantic lit les annotations d'une classe pour en déduire la forme attendue.
Vous n'écrivez ni constructeur, ni série de `if` de contrôle : vous déclarez les
champs.

```python
from pydantic import BaseModel


class Salle(BaseModel):
    nom: str
    capacite: int
```

`BaseModel` fournit d'office le constructeur, l'affichage, l'égalité par valeur
et les deux méthodes de sérialisation employées plus bas. Un modèle n'est pas
une classe ordinaire : ses attributs sont validés à la construction, et la
classe sait décrire son propre schéma, ce dont FastAPI se sert pour la
documentation.

### B. Instancier, c'est valider

```python
salle = Salle(nom="Amphi B", capacite="40")

print(salle)                    # nom='Amphi B' capacite=40
print(type(salle.capacite))     # <class 'int'>
```

La chaîne `"40"` est devenue un entier : Pydantic convertit ce qui peut l'être,
puis refuse le reste. Deux échecs courants, avec le message exact qu'ils
produisent :

```python
from pydantic import ValidationError

for corps in ({"nom": "Amphi B"}, {"nom": "Amphi B", "capacite": "quarante"}):
    try:
        Salle(**corps)
    except ValidationError as erreur:
        for detail in erreur.errors():
            print(detail["loc"], "|", detail["msg"])
# ('capacite',) | Field required
# ('capacite',) | Input should be a valid integer, unable to parse string as an integer
```

Le premier cas est un champ manquant, le second un type inconvertible. Notez la
forme de l'échec : une exception, pas un retour `None`. Votre code n'a donc pas à
tester la validité d'une donnée déjà construite ; il traite l'erreur à un seul
endroit.

### C. Ce que le modèle ne fait pas

Un modèle décrit une forme, pas une autorisation. Il ne sait pas si l'appelant a
le droit d'écrire, si la valeur convient à un autre objet déjà enregistré, ni si
le stockage acceptera la ligne. Ces vérifications vivent dans la route et dans
les services. La frontière tient en une phrase : Pydantic répond à "cette donnée
est-elle bien formée ?", jamais à "cette action est-elle légitime ?".

Un modèle Pydantic n'est pas non plus une table. Il ne connaît ni clé primaire,
ni contrainte de base, ni transaction. Une valeur qu'il accepte peut encore être
refusée par le stockage, et c'est au stockage de le dire.

<a id="06-ii-validation-des-champs"></a>

## II. Validation des champs

Un type dit de quelle nature est une valeur ; il ne dit pas lesquelles sont
acceptables à l'intérieur de cette nature. Cette section pose les trois outils
qui manquent ensuite partout : les bornes, le format, et le refus de ce qui
n'est pas au contrat.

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

Un type ne dit pas tout. Une salle de huit cents places n'est pas moins bien
typée qu'une salle de quarante : c'est un entier dans les deux cas, et pourtant
la première ne devrait pas entrer dans le système. `Field` ajoute ces bornes au
modèle.

```python
from pydantic import BaseModel, Field


class SalleStricte(BaseModel):
    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1, le=500)
```

Ces deux champs portent le contrat de la ressource : un nom non vide de soixante
caractères au plus, une capacité entre une et cinq cents places. Violées une à
une, les règles rendent les messages que voici.

```python
# SalleStricte(nom="", capacite=40)
#   ('nom',) String should have at least 1 character          string_too_short
# SalleStricte(nom="x" * 61, capacite=40)
#   ('nom',) String should have at most 60 characters         string_too_long
# SalleStricte(nom="Amphi B", capacite=0)
#   ('capacite',) Input should be greater than or equal to 1  greater_than_equal
# SalleStricte(nom="Amphi B", capacite=501)
#   ('capacite',) Input should be less than or equal to 500   less_than_equal
```

Les bornes portent les noms habituels des inégalités : `ge` et `le` pour les
inégalités larges, `gt` et `lt` pour les strictes. Le format, lui, passe par une
expression régulière.

```python
class Contact(BaseModel):
    telephone: str = Field(pattern=r"^0\d{9}$")


Contact(telephone="06 12 34 56 78")
# ('telephone',) String should match pattern '^0\d{9}$'
#                string_pattern_mismatch
```

Une expression régulière est un contrat lisible par la machine et illisible par
un humain pressé. Elle sert à un format qu'une machine produit ou vérifie (un
horodatage, une référence) ; pour un texte libre, la longueur suffit. C'est le
cas des deux champs d'une salle : un nom et une capacité bornée se passent de
motif.

Une borne, enfin, ne regarde qu'un champ à la fois. Une règle qui compare deux
valeurs du même corps, ou une valeur reçue à une valeur déjà enregistrée, n'est
plus une borne : c'est une règle métier, et un modèle de forme ne la porte pas.

### C. Refuser les champs inconnus

Par défaut, un champ que le modèle ne déclare pas est ignoré, sans un mot.

```python
class Loose(BaseModel):
    nom: str


lache = Loose(nom="Amphi B", capacite=40)

print(lache)                              # nom='Amphi B'
print("capacite" in lache.model_dump())   # False
```

Le client qui écrit `capaciter` au lieu de `capacite` reçoit une réponse de
succès et croit avoir envoyé sa capacité. Le modèle strict ferme cette porte.

```python
from pydantic import ConfigDict


class Strict(BaseModel):
    model_config = ConfigDict(extra="forbid")

    nom: str


Strict(nom="Amphi B", capacite=40)
# ('capacite',) Extra inputs are not permitted    extra_forbidden
```

`model_config` remplace la classe `Config` de Pydantic 1 : c'est un attribut de
classe qui reçoit un `ConfigDict`. Pour un corps d'écriture, `extra="forbid"`
est le réglage à préférer : le refus est explicite, et le client apprend son
erreur au premier appel plutôt qu'au premier incident.

### D. Toutes les erreurs d'un coup

Pydantic n'abandonne pas au premier défaut : il valide l'objet entier et rend la
liste complète. Voici le modèle de la ressource, avec ses bornes et son refus des
champs inconnus.

```python
class SalleBase(BaseModel):
    """Champs communs à tous les usages d'une salle."""

    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1, le=500)


class SalleCreate(SalleBase):
    """Corps attendu par la route de création."""

    model_config = ConfigDict(extra="forbid")


try:
    SalleCreate(nom="", capacite=0, prix=10)
except ValidationError as erreur:
    print(erreur.error_count())   # 3
```

Trois défauts d'un seul tenant, et trois types différents : `string_too_short`
sur `nom`, `greater_than_equal` sur `capacite`, `extra_forbidden` sur `prix`.
C'est ce qui permet à un client de corriger son formulaire en une passe au lieu
de découvrir les défauts un par un.

<a id="06-iii-valeurs-par-défaut-et-optionalité"></a>

## III. Valeurs par défaut et optionalité

Deux champs obligatoires suffisent à décrire une salle. Dès qu'un champ devient
facultatif, trois situations différentes se cachent derrière le mot, et les
confondre coûte des données écrasées.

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

### C. Absent et null ne se confondent pas

Un champ facultatif transporte deux silences différents : le client n'a pas
envoyé la clé, ou il l'a envoyée à `null`. Pydantic les distingue, à condition de
le lui demander.

```python
partiel = Compte(courriel="a@example.org", second_courriel=None)

print(partiel.model_dump())
# {'courriel': 'a@example.org', 'langue': 'fr', 'telephone': None,
#  'second_courriel': None}

print(partiel.model_dump(exclude_unset=True))
# {'courriel': 'a@example.org', 'second_courriel': None}

print(sorted(partiel.model_fields_set))
# ['courriel', 'second_courriel']
```

`model_dump()` rend tous les champs, valeurs par défaut comprises : le silence du
client et son `null` explicite sortent tous deux en `None`, indiscernables.
`exclude_unset=True` ne rend que les clés réellement reçues, et
`model_fields_set` nomme ces clés.

La conséquence pratique est directe. Écrire `None` sur un champ que personne n'a
envoyé écrase une valeur que personne n'a demandé d'effacer. Toute écriture qui
applique un modèle partiel à une donnée existante doit donc lire
`exclude_unset=True`, jamais le dictionnaire complet.

<a id="06-iv-modèles-dentrée-et-de-sortie"></a>

## IV. Modèles d'entrée et de sortie

Un même objet a plusieurs formes selon le moment de l'échange. Ce que le client
envoie à la création n'a pas d'identifiant, ce que l'API renvoie en a un.
Écrire une seule classe pour les deux usages oblige l'un des deux côtés à
mentir, et le mensonge ne se voit qu'au premier client qui s'y fie.

### A. Une classe par usage

Trois classes : une base commune qui porte les bornes, et deux usages.

```python
from pydantic import BaseModel, ConfigDict, Field


class SalleBase(BaseModel):
    """Champs communs à tous les usages d'une salle."""

    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1, le=500)


class SalleCreate(SalleBase):
    """Corps attendu par la route de création : la base, champs inconnus refusés."""

    model_config = ConfigDict(extra="forbid")


class SalleRead(SalleBase):
    """Ce que l'API renvoie : la base plus l'identifiant."""

    id: int
```

Deux écarts avec les projets écrits pour Pydantic 1, et la règle de structure qui
va avec :

- `Optional[str] = None` devient `str | None = None`. La syntaxe d'union date de
  Python 3.10 et remplace `typing.Optional`, plus verbeux et longtemps confondu
  avec l'optionalité alors qu'il ne décrit que la nullabilité.
- `class Config: extra = "forbid"` devient un `model_config` qui reçoit un
  `ConfigDict`. Même réglage, autre emplacement, et il est typé : une clé
  inconnue dans ce dictionnaire se voit à la relecture.
- Une contrainte ne se réécrit pas dans la classe fille. `SalleRead` hérite de
  `SalleBase` et n'ajoute que l'identifiant : les bornes du nom et de la capacité
  sont écrites une fois, et un champ ajouté demain à la base arrive dans les deux
  modèles sans copie.

### B. Pourquoi le modèle d'entrée ne devient pas le modèle de sortie

Le modèle d'entrée est une promesse faite au client sur ce qu'il peut envoyer.
Le modèle de sortie est une promesse faite au client sur ce qu'il recevra. Les
deux promesses ne vont pas dans le même sens, et rien n'oblige qu'elles aient la
même forme.

L'identifiant en donne l'exemple le plus net. Il est décidé par le serveur : il
n'est donc pas dans `SalleCreate`, et un client qui essaie de le fournir est
refusé.

```python
SalleCreate(nom="Amphi B", capacite=40, id=7)
# ('id',) Extra inputs are not permitted    extra_forbidden
```

Symétriquement, `SalleRead` porte l'identifiant et `SalleCreate` ne le porte pas.
Déclarer le modèle de création comme modèle de réponse ne laisse donc pas la
réponse inchangée : elle perd le champ que la fonction avait produit. La section
suivante le mesure sur une route réelle.

### C. Trois formes pour un même objet

| Moment | Modèle | Contient |
| --- | --- | --- |
| forme commune | `SalleBase` | le nom et la capacité, avec leurs bornes |
| création | `SalleCreate` | les champs fournis par le client, champs inconnus refusés |
| réponse | `SalleRead` | l'identifiant et les champs publics |

Un modèle d'entrée ne sert jamais de modèle de sortie, et l'inverse est vrai
aussi. La duplication de quelques lignes d'annotations est le prix de cette
séparation, et elle se paie une fois.

<a id="06-v-response_model-et-exposition-minimale"></a>

## V. response_model et exposition minimale

Une route peut déclarer la forme de ce qu'elle rend. Cette déclaration n'est pas
décorative : elle documente, elle valide et elle filtre. Les trois effets se
mesurent, et le troisième surprend.

### A. Ce que la route déclare

`response_model` attache un modèle à la réponse d'une route. FastAPI s'en sert à
trois fins : documenter le schéma dans OpenAPI, valider ce que la fonction
retourne, et filtrer les champs que ce modèle ne déclare pas.

```python
from fastapi import FastAPI

app = FastAPI()


@app.post("/salles", response_model=SalleRead, status_code=201)
def creer_salle(corps: SalleCreate) -> SalleRead:
    return SalleRead(id=1, **corps.model_dump())
```

Appelée avec un corps valide, la route rend exactement les champs du modèle de
sortie :

```json
{
  "nom": "Amphi B",
  "capacite": 40,
  "id": 1
}
```

L'ordre des clés surprend un lecteur habitué à voir l'identifiant en tête : il
suit l'ordre de déclaration des champs, `nom` et `capacite` venant de la base et
`id` étant déclaré ensuite. Un document JSON (JavaScript Object Notation) n'a
pas d'ordre significatif, donc aucun client correct ne s'en plaint ; c'est la
lecture de la documentation qui demande un moment d'attention.

### B. Le filtre agit à la sérialisation, pas avant

Le point mérite d'être vérifié, parce qu'une intuition fausse traîne ici. Si la
route retourne une instance d'une sous-classe du modèle de sortie, FastAPI filtre
quand même.

```python
class Sortie(BaseModel):
    id: int
    nom: str


class Interne(Sortie):
    capacite: int


interne = Interne(id=1, nom="Amphi B", capacite=40)

Sortie.model_validate(interne).model_dump()
# {'id': 1, 'nom': 'Amphi B', 'capacite': 40}
```

`model_validate` reconnaît une instance de la classe, ou d'une sous-classe, et la
rend inchangée : la sous-classe garde son champ. Pydantic ne filtre pas là.
C'est FastAPI qui filtre, au moment de sérialiser la réponse, et la même route
déclarée avec `response_model=Sortie` rend bien :

```json
{"id": 1, "nom": "Amphi B"}
```

Le défaut inverse se mesure aussi, et il est plus coûteux parce qu'il est
silencieux. La même route de création, déclarée avec le modèle d'entrée pour
modèle de sortie, rend un `201` dont le corps a perdu l'identifiant :

```json
{"nom": "Amphi B", "capacite": 40}
```

Le client ne peut plus désigner la salle qu'il vient de créer. Rien n'a échoué,
aucun journal n'en porte trace, et la perte ne se voit qu'à l'usage.

Conséquence pratique : ne comptez jamais sur une annotation de retour pour
masquer un champ, ni sur l'héritage pour en ajouter un. C'est `response_model`
qui décide, et lui seul.

### C. Quand le contrat casse

Si la fonction retourne un objet auquel il manque un champ du modèle de sortie,
la réponse échoue.

```python
@app.get("/salles/{id}", response_model=SalleRead)
def lire_salle(id: int):
    return {"id": id}
```

Pydantic lève une `ResponseValidationError`, et le détail porte les deux champs
manquants :

```text
{'type': 'missing', 'loc': ('response', 'nom'), 'msg': 'Field required', 'input': {'id': 1}}
{'type': 'missing', 'loc': ('response', 'capacite'), 'msg': 'Field required', 'input': {'id': 1}}
```

Le client, lui, reçoit un statut `500` et le corps `Internal Server Error`. Le
`loc` commence par `response`, non par `body` : cela suffit à savoir de quel côté
de l'échange le contrat a cédé. Un `500` est ici le bon comportement : le serveur
a promis une forme et ne la tient pas. Mieux vaut une erreur visible qu'une
réponse incomplète que le client interprétera de travers.

<a id="06-vi-messages-derreur-lisibles"></a>

## VI. Messages d'erreur lisibles

Une erreur de validation utile désigne un champ, un motif et une valeur reçue.
Pydantic produit déjà tout cela ; le travail restant est de le lire sans en
dépendre mot à mot.

### A. La forme d'une erreur de validation

`ValidationError.errors()` rend une liste de dictionnaires. Quatre clés servent
au quotidien : `loc` (le chemin du champ fautif), `msg` (le message), `type` (le
code de la règle violée) et `input` (la valeur reçue). Certains détails portent
en plus `ctx`, le contexte de la règle.

```python
# Détail d'une erreur de borne, tel que le rend errors() appelé directement :
# {'type': 'less_than_equal', 'loc': ('capacite',),
#  'msg': 'Input should be less than or equal to 500', 'input': 800,
#  'ctx': {'le': 500},
#  'url': 'https://errors.pydantic.dev/2.14/v/less_than_equal'}
```

`errors()` inclut une clé `url` qui pointe vers la documentation du code, et qui
nomme au passage la version de Pydantic qui a produit le message. FastAPI ne la
transmet pas : le corps du `422` ne la porte pas, comme le montre le paragraphe
suivant.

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
      "loc": ["body", "nom"],
      "msg": "Field required",
      "input": {"capacite": 12}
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
    "string_too_short": "chaîne trop courte",
    "string_too_long": "chaîne trop longue",
    "greater_than_equal": "valeur trop petite",
    "less_than_equal": "valeur trop grande",
    "string_pattern_mismatch": "format attendu non respecté",
    "extra_forbidden": "champ non prévu par le contrat",
}


def phrases(erreur: ValidationError) -> list[str]:
    """Rend une erreur de validation sous forme de phrases courtes."""
    sortie = []
    for detail in erreur.errors():
        chemin = ".".join(str(partie) for partie in detail["loc"])
        texte = MESSAGES.get(detail["type"], detail["msg"])
        sortie.append(f"{chemin} : {texte}")
    return sortie


class SalleBase(BaseModel):
    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1, le=500)


class SalleCreate(SalleBase):
    model_config = ConfigDict(extra="forbid")


try:
    SalleCreate(nom="", capacite=800, prix=10)
except ValidationError as erreur:
    print(phrases(erreur))
# ['nom : chaîne trop courte',
#  'capacite : valeur trop grande',
#  'prix : champ non prévu par le contrat']
```

Le `msg` d'origine sert de repli : une erreur non prévue par la table sort en
anglais technique plutôt que de disparaître. Un message manquant vaut mieux
qu'un message muet.

Le chemin rendu ici est court parce que le modèle a été construit directement.
Quand la même erreur vient d'une requête, `loc` commence par `body`, et le chemin
se lit `body.nom`. Une fonction de traduction qui reçoit les deux cas doit donc
accepter le préfixe plutôt que le retirer.

Ce que la réponse ne doit jamais contenir : la trace d'exécution, le contenu
complet de la requête, ni le message d'une exception interne. Le `422` de FastAPI
s'arrête au détail des champs, et cette limite est la bonne.

<a id="06-exercices"></a>

## Exercices

### Exercice 10 - Transformer un corps permissif en contrat validé
Une API de salles accepte aujourd'hui n'importe quel corps. Voici la route en
place :

```python
from fastapi import FastAPI

app = FastAPI()

salles = []


@app.post("/salles")
def creer_salle(salle: dict) -> dict:
    salle["id"] = len(salles) + 1
    salles.append(salle)
    return salle
```

Appelée avec `{"nom": "A"}`, elle rend un `200` et le corps
`{"nom": "A", "id": 1}` : une salle sans capacité entre dans la liste, et rien
ne l'a signalé.

Le contrat attendu, à appliquer :

- `nom` : texte de 1 à 60 caractères, obligatoire ;
- `capacite` : entier de 1 à 500, obligatoire ;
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


class SalleBase(BaseModel):
    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1, le=500)


class SalleCreate(SalleBase):
    model_config = ConfigDict(extra="forbid")


class SalleRead(SalleBase):
    id: int


app = FastAPI()
salles: list[SalleRead] = []


@app.post("/salles", response_model=SalleRead, status_code=201)
def creer_salle(corps: SalleCreate) -> SalleRead:
    ligne = SalleRead(id=len(salles) + 1, **corps.model_dump())
    salles.append(ligne)
    return ligne
```

Le corps valide rend un `201` :

```json
{
  "nom": "Amphi B",
  "capacite": 40,
  "id": 1
}
```

Les refus, tous mesurés sur cette route, avec leur code et leur `type` :

| Corps envoyé | Statut | `loc` | `type` |
| --- | --- | --- | --- |
| `nom` valant `""` | 422 | `body.nom` | `string_too_short` |
| `capacite` valant `800` | 422 | `body.capacite` | `less_than_equal` |
| `capacite` valant `0` | 422 | `body.capacite` | `greater_than_equal` |
| un champ `prix` en plus | 422 | `body.prix` | `extra_forbidden` |
| `capacite` absent | 422 | `body.capacite` | `missing` |

1. Deux règles violées à la fois, par exemple `nom` valant `""` et `capacite`
   valant `800`, rendent un `422` unique dont `detail` porte les deux erreurs :
   Pydantic valide l'objet entier avant de rendre la liste. C'est ce qui permet
   au client de tout corriger en une passe.
2. Côté client, trois changements. Le refus arrive avant tout traitement, donc
   aucune ligne invalide n'entre dans la liste. Le corps de la réponse d'erreur
   désigne le champ fautif par un chemin stable, ce qui autorise un affichage
   automatique. Enfin `extra="forbid"` transforme une faute de frappe en erreur
   visible, là où l'ancienne route l'enregistrait en silence.

Le choix de `response_model` n'est pas décoratif : sans lui, la réponse
contiendrait tout ce que la fonction retourne, et un champ ajouté plus tard à
l'objet rendu sortirait sans revue.

</details>

### Exercice 11 - Déclarer la sortie pour garantir sa forme
Une route de lecture rend le stock tel quel :

```python
from fastapi import FastAPI

app = FastAPI()

salles = [
    {"id": 1, "nom": "Amphi B", "capacite": 40},
    {"id": 2, "nom": "Salle 12"},
]


@app.get("/salles")
def lister_salles() -> list[dict]:
    return salles
```

Appelée, elle rend un `200` et le corps
`[{"id": 1, "nom": "Amphi B", "capacite": 40}, {"id": 2, "nom": "Salle 12"}]` :
une des deux salles arrive sans capacité, et le client n'a aucun moyen de le
savoir.

1. Déclarez la sortie pour que la réponse ne contienne que `id`, `nom` et
   `capacite`, sans rien changer au stock.
2. Une fois la déclaration posée, que reçoit le client, et où le serveur
   l'apprend-il ?

<details>
<summary>Corrigé - Exercice 11</summary>

Un modèle de sortie et sa déclaration sur la route :

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field


class SalleRead(BaseModel):
    id: int
    nom: str = Field(min_length=1, max_length=60)
    capacite: int = Field(ge=1, le=500)


@app.get("/salles", response_model=list[SalleRead])
def lister_salles():
    return salles
```

1. La route déclare une liste de `SalleRead`, et non un `list[dict]`. La forme de
   chaque élément est désormais celle du contrat de sortie, sans que le stock ait
   été touché : ses dictionnaires restent tels quels.

2. Le client reçoit un statut `500` et le corps `Internal Server Error`. Le
   serveur, lui, porte la cause dans son journal :

```text
{'type': 'missing', 'loc': ('response', 1, 'capacite'), 'msg': 'Field required', 'input': {'id': 2, 'nom': 'Salle 12'}}
```

Le `loc` se lit de gauche à droite : `response` dit que le contrat a cédé du côté
de la réponse, `1` désigne le deuxième élément de la liste, et `capacite` le
champ manquant. Une ligne incomplète n'est plus servie en silence : elle fait
échouer la réponse.

La correction ne consiste donc pas à rendre le modèle de sortie plus permissif,
mais à réparer le stock : une salle sans capacité n'est pas une salle, et
`capacite` est obligatoire dans les deux modèles comme dans le contrat.

</details>

---

[← Chapitre précédent](05-routes-parametres-et-documentation.md) · [Sommaire](Readme.md) · [Chapitre suivant →](07-crud-et-codes-http.md)
