[← Chapitre précédent](07-erreurs-validation-metier.md) · [Sommaire](Readme.md) · [Chapitre suivant →](09-sqlmodel-tables-relations.md)

# 08 - Modélisation relationnelle pour une API

## Objectifs

Une API qui garde ses données doit décider, avant la première ligne de code, ce
qu'elle range et dans quel ordre. Ce chapitre traite ce travail : décrire des
tables, placer les clés, choisir les cardinalités, et vérifier que le schéma
répond aux questions que l'API devra servir. Le chapitre suivant traduit ce
schéma en SQLModel ; ici, on reste sur le modèle lui-même.

À l'issue de ce chapitre, vous serez capable de :

- décrire une table par ses colonnes, leurs types et leurs contraintes ;
- choisir une clé primaire et placer une clé étrangère du bon côté d'une
  relation ;
- distinguer un-à-plusieurs et plusieurs-à-plusieurs, et décider quand une table
  d'association est nécessaire ;
- décider ce qui peut être NULL et ce qui ne doit jamais l'être ;
- confronter un schéma aux questions que l'API devra servir.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Table, ligne, colonne et type](#08-i-table-ligne-colonne-et-type)
- [II. Clé primaire et clé étrangère](#08-ii-clé-primaire-et-clé-étrangère)
- [III. Un-à-plusieurs et plusieurs-à-plusieurs](#08-iii-un-à-plusieurs-et-plusieurs-à-plusieurs)
- [IV. Table d'association](#08-iv-table-d-association)
- [V. Contraintes et nullabilité](#08-v-contraintes-et-nullabilité)
- [VI. Du schéma au contrat d'API](#08-vi-du-schéma-au-contrat-d-api)
- [Exercices](#08-exercices)

<a id="08-i-table-ligne-colonne-et-type"></a>

## I. Table, ligne, colonne et type

Un modèle relationnel range les données dans des **tables**. Une table est un
ensemble de lignes de même forme : toutes les lignes d'une table décrivent la
même chose, avec les mêmes attributs.

- **Une table** : un type d'objet que l'application connaît. `auteur`, `livre`,
  `emprunt`.
- **Une ligne** : un objet précis de ce type. Un livre, un auteur, un emprunt.
- **Une colonne** : un attribut, commun à toutes les lignes, avec un type. Le
  titre, l'année de publication, l'identifiant de l'auteur.

La base employée dans ce parcours est **SQLite** : une base tient dans un seul
fichier, sans serveur à installer. Le fichier et son exécution sont traités au
chapitre 13 ; ici, on écrit le schéma.

Une table se définit avec le langage de requête structuré (SQL, *Structured
Query Language*). Un schéma de médiathèque, réduit à deux tables :

```text
-- une ligne par personne ayant écrit au moins un livre
CREATE TABLE auteur (
    id              INTEGER PRIMARY KEY,
    nom             TEXT    NOT NULL,
    prenom          TEXT    NOT NULL,
    annee_naissance INTEGER
);

-- un livre a un seul auteur, d'où la colonne auteur_id
CREATE TABLE livre (
    id                INTEGER PRIMARY KEY,
    titre             TEXT    NOT NULL,
    annee_publication INTEGER NOT NULL,
    auteur_id         INTEGER NOT NULL REFERENCES auteur(id)
);
```

Chaque ligne de cette définition est une décision. `NOT NULL` dit qu'une valeur
est obligatoire. `PRIMARY KEY` désigne la colonne qui identifie la ligne.
`REFERENCES auteur(id)` déclare un lien vers une autre table. La suite du
chapitre reprend ces décisions une par une.

Un point de vocabulaire pour éviter une confusion durable : ce cours nomme les
tables au singulier (`livre`, pour ce que contient une ligne) et les routes au
pluriel (`/livres`, pour la collection exposée). Ce sont deux conventions
distinctes, l'une sur la base, l'autre sur l'interface. Tenez-les chacune de
votre côté, sans chercher à les accorder.

### A. Le type d'une colonne

Le type annonce ce que la colonne accepte : `INTEGER` pour un nombre entier,
`TEXT` pour du texte, `REAL` pour un nombre à virgule.

Ce n'est pas une garantie de la base. SQLite applique une **affinité** de type,
pas un contrôle : une colonne déclarée `INTEGER` accepte la chaîne `'douze'`, et
la stocke telle quelle, comme du texte. Mesuré sur une base de test :

```text
CREATE TABLE mesuree (annee INTEGER);

INSERT INTO mesuree (annee) VALUES ('douze');

SELECT annee, typeof(annee) FROM mesuree;
-- douze|text
```

Le type reste utile : il documente l'intention, il guide l'outil qui vous écrit
le code, et il décide de la façon dont SQLite compare et trie. Mais c'est votre
code qui doit refuser `'douze'` à la frontière de l'API, là où Pydantic valide
(chapitre 05).

SQLite accepte une table **STRICT**, où le type est alors tenu. La même
insertion est refusée :

```text
CREATE TABLE mesuree_stricte (annee INTEGER) STRICT;

INSERT INTO mesuree_stricte (annee) VALUES ('douze');
-- Erreur : cannot store TEXT value in INTEGER column mesuree_stricte.annee
```

Une base neuve peut être déclarée STRICT, et c'est un bon réflexe quand vous
écrivez le schéma à la main : l'erreur arrive plus tôt, quand la donnée fautive
est encore une ligne de code.

**Les dates n'ont pas de type propre.** SQLite n'offre pas de type date : on
range une date en `TEXT`, au format de la norme d'écriture des dates de
l'Organisation internationale de normalisation (ISO, *International Organization
for Standardization*), soit `AAAA-MM-JJ`. Ce format a une propriété qui compte :
l'ordre alphabétique suit l'ordre chronologique, donc `ORDER BY date_emprunt`
trie correctement, et `'2026-11-04' < '2026-12-01'` vaut vrai. Un autre format,
`04/11/2026`, perd cette propriété.

### B. Ce qu'une colonne ne dit pas

Une colonne `date_emprunt` déclare une date, et rien de plus. Elle ne dit pas
que la date est passée, ni que le prêt ne dépasse pas quinze jours, ni que
l'emprunteur a le droit d'emprunter.

Ce sont des **règles métier**. Elles changent avec la politique de
l'établissement, parfois sans toucher au schéma. Distinguez donc deux choses dès
la conception :

- ce qui doit **toujours** être vrai, quel que soit le programme qui écrit :
  un livre a un auteur existant, un titre n'est pas vide. Cela se déclare dans
  la base (section V) ;
- ce qui dépend d'une **décision du moment** : quinze jours de prêt, trois
  emprunts simultanés au maximum. Cela vit dans le code, avec un message lisible
  pour l'appelant (chapitre 07).

<a id="08-ii-clé-primaire-et-clé-étrangère"></a>

## II. Clé primaire et clé étrangère

### A. La clé primaire

Une **clé primaire** est la colonne qui identifie une ligne : unique, jamais
NULL, jamais réutilisée. Deux lignes ne peuvent pas la partager, et une ligne ne
peut pas en être dépourvue.

Deux façons de la choisir.

- **Une clé technique** : un entier attribué par la base, `id`. C'est le choix de
  ce cours.
- **Une clé naturelle** : une valeur qui existe déjà dans le métier, par exemple
  le numéro international normalisé du livre (ISBN, *International Standard Book
  Number*) ou l'adresse de courriel d'un compte.

La clé naturelle paraît plus honnête : elle évite un identifiant abstrait. Elle a
deux défauts. D'abord, elle **change** : un ISBN change avec l'édition, une
adresse de courriel change quand la personne change d'employeur. Ensuite, une clé
primaire est recopiée dans les tables qui pointent vers celle-ci : la modifier
oblige à modifier ces tables, et à chaque oubli une ligne pointe dans le vide.

Le compromis tient en deux gestes : un `id` technique comme clé primaire, et une
contrainte `UNIQUE` sur la valeur métier qui ne doit pas se répéter.

```text
CREATE TABLE reference (
    id    INTEGER PRIMARY KEY,
    isbn  TEXT UNIQUE,
    annee INTEGER CHECK (annee > 0)
);
```

Mesuré : insérer deux fois le même ISBN est refusé
(`UNIQUE constraint failed: reference.isbn`), et une année négative est refusée
par le `CHECK`. L'unicité est tenue par la base, pas par la bonne volonté de
l'appelant.

### B. La clé étrangère

Une **clé étrangère** est une colonne qui contient la clé primaire d'une autre
table. `auteur_id` dans `livre` contient un `id` de la table `auteur`.

La question de conception n'est pas "faut-il une clé étrangère" mais
"**de quel côté** la mettre". La règle est mécanique : la clé étrangère se place
dans la table dont chaque ligne ne peut désigner **qu'un seul** parent.

- "un livre a un seul auteur" : chaque livre désigne un auteur, donc
  `auteur_id` est dans `livre`.
- "un auteur a plusieurs livres" : chaque auteur en désigne plusieurs, une
  colonne ne suffirait pas, donc l'auteur ne porte rien.

C'est de là que vient l'asymétrie de la section III : une relation
un-à-plusieurs se range toujours d'un seul côté, celui du "plusieurs".

Un piège de SQLite, mesuré sur ce schéma : **les clés étrangères ne sont pas
appliquées par défaut**. Sans réglage, un livre peut désigner l'auteur `99`, qui
n'existe pas, et l'insertion passe. Il faut activer le contrôle sur la
connexion :

```text
PRAGMA foreign_keys = ON;
```

Une fois activé, la même insertion est refusée
(`FOREIGN KEY constraint failed`). Le réglage vaut **pour la connexion**, pas
pour le fichier : une seconde connexion repart à zéro. Autrement dit, déclarer
`REFERENCES` ne suffit pas à faire respecter la référence, il faut une ligne de
code à chaque ouverture de la base, posée là où votre programme branche sa
session (chapitres 09 et 10).

### C. Supprimer un parent : trois réponses

Une clé étrangère oblige à décider ce qui arrive quand on supprime la ligne
visée. Trois comportements couvrent presque tous les cas.

| Action déclarée | Ce qui arrive aux lignes qui pointent vers le parent supprimé |
| --- | --- |
| `ON DELETE RESTRICT` | la suppression est refusée tant qu'elles existent |
| `ON DELETE CASCADE` | elles sont supprimées avec le parent |
| `ON DELETE SET NULL` | leur clé étrangère passe à NULL, la ligne survit |

```text
CREATE TABLE livre (
    ...
    auteur_id INTEGER NOT NULL REFERENCES auteur(id) ON DELETE RESTRICT
);
```

Mesuré, sur un parent relié à un enfant par chaque action : `RESTRICT` fait
échouer la suppression du parent ; `CASCADE` supprime l'enfant ; `SET NULL`
conserve la ligne et vide sa clé.

Le choix se raisonne par le coût de l'erreur. Supprimer un auteur qui a des
livres ne doit pas emporter le catalogue : `RESTRICT` vous force à traiter le cas
explicitement, déplacer les livres ou refuser la suppression. `CASCADE` se réserve
aux dépendances réelles, où l'enfant n'a aucun sens sans son parent. `SET NULL`
suppose une colonne nullable, donc une relation devenue facultative : à n'employer
que si l'absence a un sens métier.

<a id="08-iii-un-à-plusieurs-et-plusieurs-à-plusieurs"></a>

## III. Un-à-plusieurs et plusieurs-à-plusieurs

### A. Le un-à-plusieurs

C'est la relation la plus fréquente : un auteur a plusieurs livres, et chaque
livre n'a qu'un auteur. Elle se lit dans les deux sens, et c'est cette double
lecture qui décide où va la clé étrangère :

- en partant de l'auteur : "un auteur a plusieurs livres" ;
- en partant du livre : "un livre a un seul auteur".

La seconde phrase est la contraignante : elle dit qu'une colonne suffit, du côté
livre. Si la seconde phrase devient "un livre a plusieurs auteurs", la
section B s'applique.

Une variante mérite d'être nommée, le **un-à-un** : un livre a une fiche de
conservation, et une fiche ne concerne qu'un livre. Le schéma ressemble au
un-à-plusieurs, avec une contrainte `UNIQUE` sur la clé étrangère, qui interdit
deux fiches pour le même livre. Ce cas se décide souvent par la question inverse :
la relation est-elle vraiment obligatoire des deux côtés ? Si la réponse est non,
deux tables séparées reliées par une clé nullable suffisent.

### B. Le plusieurs-à-plusieurs

Un livre peut avoir **plusieurs** auteurs, et un auteur peut écrire
**plusieurs** livres. Aucune colonne ne peut porter cela : une colonne contient
une valeur, donc un auteur. Mesuré sur le schéma de la section II, la table
`livre` offre exactement une colonne pouvant désigner un auteur, et elle contient
une seule valeur. Écrire un second auteur dans `auteur_id` écrase le premier.

| Relation | Exemple | Où va la clé étrangère |
| --- | --- | --- |
| un-à-un | un livre et sa fiche de conservation | dans l'une des deux tables, avec `UNIQUE` sur la clé |
| un-à-plusieurs | un auteur et ses livres | dans la table du côté "plusieurs" |
| plusieurs-à-plusieurs | un livre et ses auteurs | dans une table d'association |

La question qui tranche entre les deux dernières lignes : **"peut-on avoir
plusieurs parents à la fois ?"**. Si oui, une colonne ne suffira jamais, et il
faut une table de plus.

<a id="08-iv-table-d-association"></a>

## IV. Table d'association

### A. Une troisième table

Le SQL ne connaît pas la relation plusieurs-à-plusieurs. Elle s'écrit toujours
avec une **table d'association** (on dit aussi table de liaison), qui contient
deux clés étrangères : une vers chaque côté.

```text
CREATE TABLE livre_auteur (
    livre_id  INTEGER NOT NULL REFERENCES livre(id) ON DELETE RESTRICT,
    auteur_id INTEGER NOT NULL REFERENCES auteur(id) ON DELETE RESTRICT,
    PRIMARY KEY (livre_id, auteur_id)
);
```

Deux détails portent tout le mécanisme.

- La clé primaire est **composée des deux clés étrangères**. Une même paire ne
  peut donc pas exister deux fois : mesuré, réinsérer le couple `(3, 2)` est
  refusé (`UNIQUE constraint failed`).
- La table ne contient que les deux clés. C'est ce qui la distingue d'une entité :
  elle n'a pas d'attributs propres.

Avec elle, un livre porte deux auteurs, et la même paire se retire sans toucher
ni au livre ni à l'auteur.

Reste une décision que la table n'impose pas : faut-il **supprimer** la colonne
`auteur_id` de `livre` ? Garder les deux crée deux sources pour la même
information, et tôt ou tard elles divergeront. Soit `livre.auteur_id` devient un
"auteur principal" assumé, avec une règle écrite, soit elle disparaît. Sans
besoin exprimé, elle disparaît.

### B. Quand la liaison devient une entité

Une table d'association cesse d'être une simple liaison dès qu'elle porte des
données qui lui appartiennent : une date, un rôle, un état. L'emprunt en est le
cas type. Il relie un livre et un emprunteur, et il porte **deux dates** qui
n'existent nulle part ailleurs. C'est une entité, avec son propre identifiant.

Ce changement de nature a une conséquence concrète sur la clé. Sur une table de
liaison, la paire de clés étrangères est unique. Sur un emprunt, elle ne l'est
pas : la même personne peut emprunter le même livre deux fois, à deux dates
différentes. Mesuré, deux emprunts identiques quant au livre et à l'emprunteur
coexistent sans erreur. La clé primaire devient donc un `id` propre, et l'unicité
de la paire disparaît.

Une table d'emprunt, avec les décisions des sections précédentes :

```text
CREATE TABLE emprunt (
    id            INTEGER PRIMARY KEY,
    livre_id      INTEGER NOT NULL REFERENCES livre(id) ON DELETE RESTRICT,
    emprunteur    TEXT    NOT NULL,
    date_emprunt  TEXT    NOT NULL,
    date_retour   TEXT
);
```

`date_retour` n'a pas de `NOT NULL` : un emprunt non rendu n'a pas de date de
retour. C'est la section V.

### C. Ce que l'API en expose

Une table d'association n'a pas forcément de route. `livre_auteur` ne se visite
pas : ses lignes s'obtiennent par `/livres/3/auteurs`, et s'ajoutent par le corps
d'un `POST` sur cette adresse ou par une route dédiée. Un emprunt, lui, est une
ressource : il a un identifiant, des dates, et une existence propre, donc une
route `/emprunts`. Le critère n'est pas "table" contre "pas table", mais
"entité que l'appelant désigne" contre "détail d'une autre entité". La
section VI en tire les conséquences.

<a id="08-v-contraintes-et-nullabilité"></a>

## V. Contraintes et nullabilité

### A. NULL n'est pas une valeur

NULL signifie "inconnu", "non renseigné", "pas encore". Ce n'est ni la
chaîne vide, ni zéro : c'est l'absence d'information. Une date de retour NULL
n'est pas une date vide, c'est un livre qui n'est pas revenu.

Cette définition a des effets surprenants, tous mesurés sur les trois emprunts du
chapitre :

- `count(*)` compte les lignes, `count(date_retour)` compte les valeurs. Sur
  trois emprunts dont un non rendu : `count(*)` rend 3, `count(date_retour)`
  rend 2.
- `NULL = NULL` ne vaut ni vrai ni faux : la comparaison rend NULL. Un test
  d'égalité sur une colonne nullable n'affirme donc jamais l'absence. On écrit
  `IS NULL` ou `IS NOT NULL`.
- Un filtre `date_retour != '2026-11-18'` écarte la ligne non rendue, sans rien
  dire : elle n'est ni retenue ni signalée. Des trois emprunts, ce filtre n'en
  rend qu'un. Pour retrouver les deux autres, il faut écrire
  `date_retour IS NULL OR date_retour != '2026-11-18'`.
- L'inverse ne corrige rien : `NOT (date_retour = '2026-11-18')` rend le même
  compte, parce que la négation d'une comparaison sur NULL est encore NULL.

Retenez la conséquence pratique : **toute colonne nullable appelle un `IS NULL`
explicite** dans les questions qui comptent, et un soin particulier dans les
agrégats.

### B. Choisir la nullabilité

Chaque colonne reçoit une réponse à trois questions, au moment de la conception.

1. La valeur est-elle **toujours connue** au moment où la ligne est créée ? Si
   oui, `NOT NULL`.
2. Son **absence porte-t-elle un sens** ? Une date de retour absente dit "en
   cours". Une année de naissance absente dit "inconnue". Dans ces deux cas,
   la colonne est nullable, et l'absence est une information.
3. L'API a-t-elle besoin de distinguer "absent" de "vide" ? Si non, la
   nullabilité est une complication inutile : une valeur par défaut suffit.

Le cas à éviter est la colonne nullable qui ne signifie rien : celle qu'on laisse
ouverte faute d'avoir tranché. Elle se propage dans le contrat d'API, où elle
devient un champ optionnel que personne ne sait interpréter (chapitre 05).

Une colonne nullable par choix se documente. Un commentaire dans le schéma, ou
une ligne dans le modèle, qui dit "NULL = non rendu", vaut mieux qu'une
convention implicite que le prochain développeur inversera.

### C. Les contraintes et ce qu'elles garantissent

| Contrainte | Ce qu'elle garantit | Ce qu'elle ne fait pas |
| --- | --- | --- |
| `PRIMARY KEY` | une ligne identifiée, unique et non NULL | rien sur le sens de la valeur |
| `NOT NULL` | une valeur est toujours présente | rien sur sa validité |
| `UNIQUE` | aucune répétition de la valeur | rien sur le format ni sur la casse |
| `FOREIGN KEY` | la valeur existe dans la table visée | rien si le contrôle n'est pas activé |
| `CHECK` | une condition simple, à chaque écriture | rien qui dépende d'une autre table |
| `DEFAULT` | une valeur quand aucune n'est fournie | rien sur la suite |

Deux limites de SQLite, mesurées plus haut, méritent d'être retenues ensemble :
le **type** n'est pas tenu (sauf table STRICT) et la **clé étrangère** n'est pas
appliquée (sauf `PRAGMA foreign_keys = ON`). Un schéma déclaré n'est pas un
schéma garanti : les deux réglages se vérifient avant de conclure qu'une
contrainte fait son travail.

### D. Contrainte en base, règle dans le code

Les deux endroits ne s'opposent pas, ils ne couvrent pas la même chose.

La base garantit ce qui doit être vrai **quel que soit l'écrivain** : votre API,
un script de maintenance, une console ouverte par un collègue. Un `NOT NULL` sur
`titre` tient même si le code qui écrit oublie de vérifier.

Le code garantit ce qui a besoin d'un **message** et d'un **contexte** : refuser
un emprunt parce que le quota est atteint, avec une phrase que l'appelant peut
comprendre, et un code de statut qui dit de quel refus il s'agit. Le code porte
aussi les règles qui changent : la durée de prêt se modifie par une décision, pas
par une migration.

Règle pratique : ce qui reste vrai dans dix ans va dans le schéma ; ce qui peut
changer sur décision va dans le code, doublé d'un `CHECK` seulement quand la
condition est stable. Une contrainte posée trop tôt coûte une migration, et une
contrainte posée trop tard coûte des données incohérentes à nettoyer.

<a id="08-vi-du-schéma-au-contrat-d-api"></a>

## VI. Du schéma au contrat d'API

### A. Une table n'est pas une ressource

Le schéma range les données ; l'API expose des ressources. Les deux listes ne se
superposent pas.

- Une table d'association se traverse, elle ne se visite pas : `livre_auteur`
  n'a pas de route, ses lignes apparaissent sous le livre.
- Une entité avec identifiant et données propres se visite : `emprunt` mérite
  `/emprunts`, parce que l'appelant veut désigner un emprunt précis.
- Une table peut n'être **jamais** exposée : une table de travail interne, un
  journal technique.

Le document rendu, lui, est composé. Le schéma normalise (l'auteur est ailleurs,
dans sa table) ; la réponse peut aplatir ou imbriquer. Deux formes du même fait :

```json
{
  "id": 1,
  "titre": "Les Villes invisibles",
  "annee_publication": 1972,
  "auteur_id": 1
}
```

```json
{
  "id": 1,
  "titre": "Les Villes invisibles",
  "annee_publication": 1972,
  "auteur": {"id": 1, "nom": "Calvino", "prenom": "Italo"}
}
```

Aucune des deux n'est fausse. La première oblige le client à un second appel ;
la seconde le dispense, au prix d'un document plus lourd. C'est un choix d'API,
pas une conséquence du schéma, et il se documente.

### B. Ce que le schéma impose au document

Chaque contrainte du schéma se traduit en comportement visible pour l'appelant.
Ce tableau est la raison d'être de ce chapitre : une colonne mal décidée devient
une promesse floue.

| Dans le schéma | Ce que l'appelant en voit |
| --- | --- |
| colonne `NOT NULL` | champ requis dans le corps ; absent, la requête est refusée en validation (422) |
| colonne nullable | champ facultatif ; son absence est une information, pas un oubli |
| colonne `UNIQUE` | un doublon est un refus : 409, à condition de le traduire |
| clé étrangère | un parent inexistant est un refus : 404 sur la ressource visée, ou une erreur de validation |
| `CHECK` | un refus pour valeur hors bornes, à traduire en message lisible |

Les deux dernières lignes se paient. La base lève une erreur d'intégrité, et
FastAPI ne la traduit pas en 409 ni en 404 : non traitée, elle remonte en 500,
c'est-à-dire en "le serveur a échoué" alors que l'appelant a simplement fourni
une valeur déjà prise. Le code de refus se choisit au chapitre 06 ; la trappe
qui rattrape l'erreur d'intégrité et la rend en 409 s'écrit au chapitre 10,
celui du CRUD persistant.

### C. Ce que le document ne reprend pas

Le schéma contient des colonnes que l'API n'a aucune raison de publier :
l'identifiant technique d'une table d'association, une note interne, un champ de
suivi. Le document se construit à partir de ce que l'appelant doit savoir, pas
par recopie de la table.

C'est le rôle du modèle de sortie du chapitre 05, et c'est une décision de
conception, pas un filtre appliqué après coup : un champ exposé par erreur se
retire difficilement, un champ oublié s'ajoute sans douleur.

### D. Vérifier un modèle par ses questions

Un schéma ne se juge pas à son élégance, mais à sa capacité à répondre. La
méthode tient en trois gestes, à faire **avant** d'écrire le code.

1. Écrire les questions que l'API devra servir, en français, sans jargon.
2. Pour chacune, nommer les tables et les colonnes qui y répondent. Si une
   question n'a pas de réponse dans le schéma, il manque une colonne, une table,
   ou la question sort du périmètre.
3. Vérifier qu'aucune réponse n'a **deux sources**. Une colonne `disponible` en
   plus de `date_retour` en est l'exemple type : deux façons de dire la même
   chose, qui finiront par se contredire. Une seule des deux reste.

Deux détails à garder en tête quand on écrit ces questions.

SQLite n'a pas de type booléen, plus précisément pas de classe de stockage
booléenne : les cinq classes sont `NULL`, `INTEGER`, `REAL`, `TEXT` et `BLOB`. Une
colonne déclarée `BOOLEAN` reçoit l'affinité `NUMERIC` : elle accepte n'importe
quelle valeur, et un booléen s'y écrit en entier, `1` pour vrai, `0` pour faux.
Les littéraux `TRUE` et `FALSE` sont admis depuis la version 3.23 (2018) et valent
eux aussi `1` et `0`. Ce n'est pas un obstacle, mais cela confirme qu'un indicateur
calculable ne mérite pas une colonne : il se calcule à la lecture, à partir des
emprunts.

Une question mal posée produit une réponse fausse sans erreur. "Les livres
disponibles" suppose de définir "disponible" : jamais emprunté, ou rendu à ce
jour ? Le schéma ne tranche pas à votre place ; l'énoncé de la question, si.

<a id="08-exercices"></a>

## Exercices

### Exercice 17 - Modéliser une médiathèque (durée ~30 min)

Une médiathèque veut exposer par API ses auteurs, ses livres et ses emprunts.
Voici les règles recueillies auprès du service.

- Un livre a **un seul** auteur ; un auteur peut avoir écrit plusieurs livres.
- Un livre peut être emprunté **plusieurs fois**, à des dates différentes.
- Un emprunt retient le **nom de l'emprunteur** (du texte, en attendant un vrai
  fichier d'adhérents), la date d'emprunt, et la date de retour. La date de
  retour est vide tant que le livre n'est pas rendu.
- Le titre d'un livre, son année de publication et le nom d'un auteur sont
  obligatoires. L'année de naissance d'un auteur peut manquer : elle n'est pas
  toujours connue.
- Les identifiants d'auteur, de livre et d'emprunt sont des entiers attribués par
  la base.

Rendez, pour chacune des trois tables :

1. son nom, ses colonnes, avec le type de chacune ;
2. sa clé primaire ;
3. ses clés étrangères, la table visée, et l'action de suppression choisie, avec
   la raison en une phrase ;
4. pour chaque colonne nullable, ce que signifie son absence.

Ajoutez une dernière réponse : quel changement d'énoncé ferait tomber ce modèle,
et quelle table faudrait-il alors ajouter ?

Une liste à puces suffit. Le corrigé écrit le schéma en SQL, à titre de
vérification.

<details>
<summary>Corrigé - Exercice 17</summary>

```text
CREATE TABLE auteur (
    id              INTEGER PRIMARY KEY,
    nom             TEXT    NOT NULL,
    prenom          TEXT    NOT NULL,
    annee_naissance INTEGER
);

CREATE TABLE livre (
    id                INTEGER PRIMARY KEY,
    titre             TEXT    NOT NULL,
    annee_publication INTEGER NOT NULL,
    auteur_id         INTEGER NOT NULL REFERENCES auteur(id) ON DELETE RESTRICT
);

CREATE TABLE emprunt (
    id            INTEGER PRIMARY KEY,
    livre_id      INTEGER NOT NULL REFERENCES livre(id) ON DELETE RESTRICT,
    emprunteur    TEXT    NOT NULL,
    date_emprunt  TEXT    NOT NULL,
    date_retour   TEXT
);
```

**Les clés étrangères.** `livre.auteur_id` porte la relation parce que chaque
livre ne désigne qu'un auteur : la colonne est du côté "plusieurs". Même
raisonnement pour `emprunt.livre_id` : un livre a plusieurs emprunts, chaque
emprunt ne vise qu'un livre.

**L'action de suppression.** `RESTRICT` des deux côtés. Supprimer un auteur qui a
des livres emporterait le catalogue si l'on choisissait `CASCADE`, et viderait
silencieusement `auteur_id` si la colonne était nullable. Le refus oblige à
traiter le cas : réaffecter les livres, ou refuser la suppression avec un
message. Même raisonnement côté livre : un livre qui a un historique d'emprunts
ne s'efface pas d'un clic.

**Les colonnes nullables.** Deux, et chacune a un sens.

- `auteur.annee_naissance` : NULL veut dire "inconnue". Ce n'est pas zéro, et ce
  n'est pas une chaîne vide.
- `emprunt.date_retour` : NULL veut dire "livre non rendu". C'est l'information
  la plus utile de la table, celle qui répond à "qu'est-ce qui est sorti ?".

`emprunteur` et `date_emprunt` sont `NOT NULL` : un emprunt sans emprunteur n'est
pas un emprunt.

**Les dates en `TEXT`.** SQLite n'a pas de type date : le format `AAAA-MM-JJ`
(range en `TEXT`) garde l'ordre chronologique dans le tri et dans les
comparaisons.

**Ce qui ferait tomber le modèle.** Une phrase : "un livre peut avoir plusieurs
auteurs". La colonne `auteur_id` ne peut tenir qu'un auteur, et en écrire un
second écrase le premier. Il faudrait alors une table d'association :

```text
CREATE TABLE livre_auteur (
    livre_id  INTEGER NOT NULL REFERENCES livre(id) ON DELETE RESTRICT,
    auteur_id INTEGER NOT NULL REFERENCES auteur(id) ON DELETE RESTRICT,
    PRIMARY KEY (livre_id, auteur_id)
);
```

Et une décision de plus : `livre.auteur_id` disparaît, ou devient un "auteur
principal" documenté comme tel. Garder les deux sans le dire crée deux sources
pour la même information.

**L'emprunteur en texte, dette assumée.** L'énoncé l'impose pour aller vite. Dans
un vrai système, l'emprunteur serait une quatrième table, et l'emprunt une
relation entre deux entités. Le modèle d'aujourd'hui ne saurait pas dire combien
de livres une même personne a empruntés : il ne connaît que des noms, et deux
homonymes s'y confondent.

</details>

### Exercice 18 - Confronter le modèle à trois requêtes métier (durée ~25 min)

Reprenez le schéma de l'exercice 17 et chargez ces données.

Auteurs : Italo Calvino (1923), Ursula Le Guin (1929).
Livres : Les Villes invisibles (1972, Calvino), Le Baron perché (1957, Calvino),
La Main gauche de la nuit (1969, Le Guin).
Emprunts : Les Villes invisibles, Aline, du 2026-11-04 au 2026-11-18 ; Les Villes
invisibles, Boris, depuis le 2026-12-01, non rendu ; La Main gauche de la nuit,
Aline, du 2026-10-12 au 2026-10-26.

Les trois questions du service :

1. Les livres d'Italo Calvino, avec le nombre d'emprunts de chacun, **y compris
   les livres jamais empruntés**.
2. Les livres **actuellement** empruntés, avec l'emprunteur et la date
   d'emprunt.
3. Les livres écrits par **deux auteurs**.

Pour chacune : nommez les tables et les colonnes qui répondent, et dites ce que
le résultat serait. Si une question n'a pas de réponse dans le modèle, dites
laquelle et pourquoi, sans écrire de code.

<details>
<summary>Corrigé - Exercice 18</summary>

**Question 1.** Trois tables : `auteur` pour filtrer, `livre` pour la liste,
`emprunt` pour le compte.

```text
SELECT l.titre, count(e.id)
FROM livre AS l
JOIN auteur AS a ON a.id = l.auteur_id
LEFT JOIN emprunt AS e ON e.livre_id = l.id
WHERE a.nom = 'Calvino'
GROUP BY l.id
ORDER BY l.titre;
```

```text
Le Baron perché|0
Les Villes invisibles|2
```

Le mot qui porte la question est **"y compris les livres jamais empruntés"**.
Une jointure ordinaire (`JOIN`) ne garde que les livres qui ont au moins un
emprunt : Le Baron perché disparaîtrait, et le compte n'aurait plus de base de
comparaison. `LEFT JOIN` conserve la ligne du livre, et `count(e.id)` rend 0
parce qu'il compte les valeurs, pas les lignes : c'est la leçon de la section V,
retournée en avantage.

Le filtre passe par le nom de l'auteur et non par `auteur_id = 1` : les
identifiants sont attribués par la base, donc un corrigé ne peut pas les
supposer. Une jointure sur `auteur` coûte une ligne et ne dépend d'aucun état.

**Question 2.** Trois colonnes de deux tables suffisent : `emprunt.date_retour`
porte le critère, `emprunt.emprunteur` et `emprunt.date_emprunt` donnent la
réponse, `livre.titre` la rend lisible.

```text
SELECT l.titre, e.emprunteur, e.date_emprunt
FROM emprunt AS e
JOIN livre AS l ON l.id = e.livre_id
WHERE e.date_retour IS NULL;
```

```text
Les Villes invisibles|Boris|2026-12-01
```

Écrire `date_retour = NULL` ne rendrait rien : la comparaison vaut NULL, jamais
vrai. Et c'est ici que la nullabilité choisie à l'exercice 17 se paie ou se
rembourse : sans une colonne nullable, un emprunt non rendu devrait porter une
date inventée, et la question ne serait plus posable.

Une colonne `disponible` aurait paru plus simple. Elle aurait aussi créé une
seconde source de vérité, à mettre à jour à chaque emprunt et à chaque retour, et
qui finirait par mentir.

**Question 3.** Aucune réponse, et c'est le résultat de l'exercice.

`livre` n'a qu'une colonne `auteur_id`, donc un seul auteur par livre. Il faut la
table `livre_auteur` vue au corrigé précédent, puis une jointure sur cette table
pour compter les auteurs :

```text
SELECT l.titre, count(la.auteur_id)
FROM livre AS l
JOIN livre_auteur AS la ON la.livre_id = l.id
GROUP BY l.id
HAVING count(la.auteur_id) > 1;
```

Sur les données fournies, cette requête ne rend aucune ligne : aucun livre n'a
deux auteurs. Le modèle d'origine, lui, ne pouvait même pas poser la question.

**Ce que l'exercice enseigne.** Un schéma se juge sur les questions qu'il permet
de poser. Les deux premières ont trouvé leur réponse sans colonne ajoutée : le
modèle était bon pour elles. La troisième a désigné exactement ce qui manquait.
C'est le geste de la section VI : écrire les questions avant le code, et
accepter qu'une question sans réponse soit un défaut de modèle, pas un défaut de
requête.

</details>

---

[← Chapitre précédent](07-erreurs-validation-metier.md) · [Sommaire](Readme.md) · [Chapitre suivant →](09-sqlmodel-tables-relations.md)
