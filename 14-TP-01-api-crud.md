[← Chapitre précédent](13-docker-et-execution-locale.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)

# TP-01 - API de réservation

> **Nature :** TP de fin de cours · **Notation :** aucune note attribuée à ce jour · **Docker :** facultatif

## Objectifs

Une salle, une réservation : deux ressources suffisent pour rencontrer tout ce que le module a posé, un contrat à tenir, des entrées à valider, des refus à distinguer, une relation à faire vivre et deux tests à écrire. Ce TP ne vous demande pas d'inventer une architecture : il vous demande de mener un contrat jusqu'au bout, sur une base qui survit au redémarrage du serveur.

À l'issue de ce TP, vous serez capable de :

- lire un contrat d'interface de programmation applicative (API) et en déduire les routes, les modèles et les refus attendus ;
- implémenter deux ressources liées par une relation un-à-plusieurs ;
- distinguer un refus de validation d'un refus métier, et choisir le code de statut qui va avec ;
- exécuter l'API sur un fichier SQLite et vérifier qu'une donnée écrite survit au redémarrage ;
- écrire deux tests de fumée et lire leur verdict sans vous raconter d'histoire ;
- remettre un dépôt que quelqu'un d'autre peut lancer sans vous demander comment.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Le contexte](#tp-01-i-le-contexte)
- [II. Le contrat](#tp-01-ii-le-contrat)
- [III. Le travail demandé](#tp-01-iii-le-travail-demandé)
- [IV. Le livrable](#tp-01-iv-le-livrable)
- [V. Auto-évaluation](#tp-01-v-auto-évaluation)

<a id="tp-01-i-le-contexte"></a>

## I. Le contexte

Un centre de formation loue ses salles à des groupes extérieurs. Le planning vit dans un tableur partagé : deux personnes y posent la même salle sur la même plage horaire sans le voir, et personne ne sait quelle version fait foi. Vous reprenez ce planning sous forme d'API.

Deux notions suffisent, et ce sont exactement les deux ressources du TP :

- une **salle** : un nom et une capacité d'accueil ;
- une **réservation** : un demandeur, un effectif, une plage horaire, et la salle qu'elle occupe.

### A. Le schéma relationnel

```text
salle 1 ──── (*) reservation
```

Une relation un-à-plusieurs. La clé étrangère se trouve du côté "plusieurs" : `reservation.salle_id`. Une réservation ne désigne sa salle que par cet identifiant, et le nom de la salle n'est pas recopié dans chaque ligne de réservation : une seule source de vérité, et une colonne de moins à tenir à jour.

### B. Les deux tables

Table `salle` :

| Colonne | Type | Contrainte |
| --- | --- | --- |
| `id` | entier | clé primaire, attribuée par la base |
| `nom` | texte | obligatoire, de 1 à 60 caractères |
| `capacite` | entier | obligatoire, de 1 à 500 |

Table `reservation` :

| Colonne | Type | Contrainte |
| --- | --- | --- |
| `id` | entier | clé primaire, attribuée par la base |
| `salle_id` | entier | clé étrangère vers `salle.id`, obligatoire |
| `debut` | horodatage | obligatoire, avec son décalage horaire |
| `fin` | horodatage | obligatoire, strictement postérieure à `debut` |
| `demandeur` | texte | obligatoire, de 1 à 80 caractères |
| `effectif` | entier | obligatoire, supérieur ou égal à 1 |

La table `reservation` porte en plus une contrainte d'unicité sur le couple (`salle_id`, `debut`) : deux réservations ne commencent pas au même instant dans la même salle. Deux plages qui se recouvrent sans commencer ensemble, elles, restent acceptables pour la base : c'est le service qui les refuse.

ISO 8601 est la norme internationale d'écriture des dates et des heures, édictée par l'ISO (Organisation internationale de normalisation). Un horodatage s'écrit `2027-01-11T09:00:00+01:00` : la date, la lettre `T`, l'heure, puis le décalage par rapport à UTC (Coordinated Universal Time, temps universel coordonné). Le décalage n'est pas décoratif : `09:00:00` sans décalage ne dit pas de quel fuseau on parle. Un même instant s'écrit de plusieurs façons, et `2027-01-11T08:00:00Z` est le même moment que `2027-01-11T09:00:00+01:00`. Une API qui accepte l'un et rend l'autre a raison : mesuré sur le socle de ce TP, une réservation envoyée à `09:00:00+01:00` se relit à `08:00:00Z`. Ce n'est pas une erreur de votre code, c'est le même instant écrit autrement.

### C. Un jeu de données de travail

| `nom` | `capacite` |
| --- | --- |
| Atelier | 8 |
| Amphithéâtre | 60 |

| `salle_id` | `debut` | `fin` | `demandeur` | `effectif` |
| --- | --- | --- | --- | --- |
| 1 | `2027-01-11T09:00:00+01:00` | `2027-01-11T11:00:00+01:00` | Groupe A | 6 |
| 1 | `2027-01-11T14:00:00+01:00` | `2027-01-11T17:00:00+01:00` | Groupe B | 8 |
| 2 | `2027-01-12T09:00:00+01:00` | `2027-01-12T12:00:00+01:00` | Groupe C | 40 |

Les identifiants des salles et des réservations sont ceux que la base attribue, dans l'ordre d'insertion : `1` et `2` pour les salles, `1`, `2` puis `3` pour les réservations. Ce jeu sert aux vérifications manuelles de la partie III ; il n'est pas à livrer, votre README montre vos propres appels.

<a id="tp-01-ii-le-contrat"></a>

## II. Le contrat

### A. Le tableau des routes

| Méthode | Route | Ce qu'elle fait | Succès | Refus |
| --- | --- | --- | --- | --- |
| `GET` | `/salles` | liste toutes les salles | 200 | - |
| `POST` | `/salles` | crée une salle | 201 | 422 |
| `POST` | `/reservations` | réserve une plage dans une salle | 201 | 404, 409, 422 |
| `GET` | `/reservations/{reservation_id}` | lit une réservation | 200 | 404 |
| `DELETE` | `/reservations/{reservation_id}` | annule une réservation | 204 | 404, 409 |
| `GET` | `/salles/{salle_id}/reservations` | liste les réservations d'une salle | 200 | 404 |

Six routes, deux ressources. Une seule n'existe que pour la relation : `GET /salles/{salle_id}/reservations` rend les réservations d'une salle, et `404` si la salle n'existe pas.

Les chemins sont écrits sans préfixe, et c'est ainsi que le contrat les fixe. Un projet qui monte un préfixe décale l'adresse publiée sans rien changer à ce qui suit le préfixe.

Il n'y a ni `PUT`, ni `PATCH`, ni `GET /reservations` : une réservation ne se modifie pas, elle s'annule et se refait. C'est une décision de contrat, pas un oubli.

### B. Les corps de requête

Création d'une salle :

```json
{
  "nom": "Atelier",
  "capacite": 8
}
```

Création d'une réservation :

```json
{
  "salle_id": 1,
  "debut": "2027-01-11T09:00:00+01:00",
  "fin": "2027-01-11T11:00:00+01:00",
  "demandeur": "Groupe A",
  "effectif": 6
}
```

Ce qu'une route rend : la ressource créée, `id` compris, pour un `201` ; la liste des ressources pour un `200` ; rien du tout pour un `204`. Le document rendu ne porte que les colonnes de sa table, et c'est le modèle de réponse déclaré sur la route qui garantit cette retenue. Obtenu du socle de ce TP pour la réservation ci-dessus :

```json
{
  "id": 1,
  "salle_id": 1,
  "debut": "2027-01-11T08:00:00Z",
  "fin": "2027-01-11T10:00:00Z",
  "demandeur": "Groupe A",
  "effectif": 6
}
```

Un `201` porte aussi l'en-tête `Location`, l'adresse de la ressource créée, comme au chapitre 06 : c'est ce qui permet à un client de la retrouver sans deviner son identifiant. Rendu pour cette même réservation : `/reservations/1`.

### C. Les refus attendus

Deux familles, à ne jamais confondre.

- **Le refus de validation** (`422`) : la requête est mal formée, et elle est rejetée avant d'atteindre votre code. `nom` vide, `capacite` à `0`, `fin` antérieure ou égale à `debut`, `effectif` à `0`, champ obligatoire absent, type inattendu.
- **Le refus métier** (`409`) : la requête est bien formée, c'est l'état du serveur qui s'y oppose. Aucune bibliothèque ne peut le deviner : c'est votre code qui le décide.

À côté des deux, l'absence (`404`) : la ressource désignée n'existe pas. Elle n'appartient à aucune des deux familles, parce qu'elle ne dit rien de la demande sinon qu'elle vise à côté.

| Situation | Code | Corps | Qui le décide |
| --- | --- | --- | --- |
| La salle désignée n'existe pas | `404` | `detail` | votre code |
| La réservation désignée n'existe pas | `404` | `detail` | votre code |
| La plage chevauche une réservation de la même salle | `409` | `salle_indisponible` | votre code |
| L'effectif dépasse la capacité de la salle | `409` | `capacite_depassee` | votre code |
| L'annulation vise une réservation dont le début est passé | `409` | `annulation_tardive` | votre code |
| Le corps de la requête est invalide | `422` | `validation` | le modèle d'entrée |

Les corps sont ceux du chapitre 07, et il n'y a qu'une enveloppe à retenir : `code` et `message`, avec `details` en plus pour la validation. Rendue par le socle de ce TP, une plage qui en recouvre une autre dans la même salle :

```json
{
  "code": "salle_indisponible",
  "message": "La salle Atelier est déjà réservée sur cette plage."
}
```

Le code fait partie du contrat, le message est libre. Un client programme sur le code ; un test qui affirme le message mot pour mot casse à la première reformulation sans rien apprendre sur le contrat.

L'absence fait exception, et le chapitre 07 le dit explicitement : elle garde `detail`, parce qu'une adresse qui ne mène nulle part n'est pas un refus du domaine.

```json
{"detail": "La salle 99 est inconnue."}
```

### D. Ce que le contrat ne demande pas

- pas d'authentification ni de droits : ils arrivent en fin de parcours ;
- pas de pagination, pas de filtre, pas de tri ;
- pas de modification d'une réservation ;
- pas de `GET /salles/{salle_id}` : la liste des salles suffit au cas d'usage, et la seule lecture par identifiant du contrat porte sur une réservation ;
- pas de migration de schéma outillée : le schéma se crée par un geste explicite, sans outil de migration ;
- pas de Docker obligatoire.

Un contrat qui ne dit pas ce qu'il exclut laisse croire qu'il demande tout, et le rendu se juge alors sur des choses que personne n'a demandées.

<a id="tp-01-iii-le-travail-demandé"></a>

## III. Le travail demandé

Six morceaux, dans cet ordre, et un septième facultatif. Le contrat de la partie II est fourni : vous n'avez ni routes ni codes à inventer.

### A. Les routes

Les six routes du tableau, aux chemins exacts. Si votre code des ateliers en porte déjà une partie, ce TP ne vous demande pas de la réécrire : il demande que l'ensemble tienne debout sur une base fichier et passe vos tests. Les noms de fonctions et de fichiers restent libres ; les chemins, les méthodes et les codes sont imposés.

Un point de méthode : dès qu'une route rend une ressource, elle déclare son modèle de réponse. Sans cette déclaration, la documentation automatique perd le contrat, et la réponse se met à suivre la forme de la table plutôt que celle du contrat.

### B. La validation des entrées

Toutes les bornes de la partie I.B se déclarent dans les modèles d'entrée, jamais dans le corps des routes : longueur minimale et maximale, valeur minimale et maximale, et un contrôle de modèle pour la seule règle qui compare deux champs, la fin strictement postérieure au début.

Séparez le modèle de table du modèle d'échange. La table décrit ce que la base stocke ; le modèle d'entrée décrit ce qu'un client a le droit d'envoyer, et c'est lui qui porte les bornes. La différence n'est pas cosmétique : sans elle, une route de création accepte un `id`, et une colonne interne devient un champ public.

Le refus de validation ne s'écrit pas dans la route : il sort du modèle, et il sort tout seul. Tout au plus le ramène-t-on à l'enveloppe du chapitre 07, dans un gestionnaire unique qui vaut pour toutes les routes. Ne le transformez pas en `400` : le statut est juste, c'est le corps qu'il fallait aligner.

### C. Les trois erreurs métier

Trois règles, toutes en `409`, chacune avec son code. Ce sont celles du chapitre 07.

1. **Salle indisponible.** Deux réservations de la même salle ne se recouvrent pas. Code `salle_indisponible`.
2. **Capacité dépassée.** L'effectif d'une réservation ne dépasse pas la capacité de la salle qu'elle occupe. Code `capacite_depassee`.
3. **Annulation tardive.** Une réservation dont le début est passé ne s'annule plus. Code `annulation_tardive`.

Et l'absence, qui n'est pas une règle du domaine mais qui se code à côté : une salle inconnue, une réservation inconnue, et c'est `404`.

La première règle mérite un détour, parce que le schéma ne la tient qu'à moitié. La contrainte d'unicité sur (`salle_id`, `debut`) attrape deux réservations qui commencent au même instant, et rien de plus : mesuré sur le socle de ce TP, la base refuse la seconde avec `UNIQUE constraint failed: reservation.salle_id, reservation.debut`, alors qu'une plage de 09:00 à 11:00 et une autre de 09:30 à 10:00 cohabitent sans que rien ne proteste. Le recouvrement décalé, c'est votre code qui le refuse, et c'est la promesse de l'API que le client lit, pas celle de la base. Si une erreur d'intégrité remonte malgré tout, elle doit sortir en `409` avec le même code, jamais en `500`.

Et le corollaire que l'on oublie : une réservation annulée libère sa plage. Après un `DELETE` sur une réservation à venir, la même plage doit se réserver à nouveau en `201`. Un code qui marque la plage comme prise sans jamais la rendre passera toutes les vérifications d'erreur et échouera sur celle-là.

### D. La relation de la salle vers ses réservations

Une relation un-à-plusieurs, une clé étrangère et un nom de relation dans chaque sens :

- une salle porte plusieurs réservations, une réservation appartient à une seule salle.

La route de relation rend ce que le schéma promet : les réservations d'une salle, et `404` si le parent n'existe pas. Une salle inconnue rend une liste vide ou un `404` ? Le contrat tranche : `404`, parce qu'une salle qui n'existe pas n'a pas de réservations, et le silence d'une liste vide ne distingue pas les deux cas.

Une précaution de plus, mesurée : SQLite n'applique pas la clé étrangère déclarée tant que le pragma `foreign_keys` reste à zéro, et c'est son réglage par défaut. Une ligne de réservation pointant une salle absente s'insère donc sans protestation. Votre route ne s'en aperçoit pas après coup : elle vérifie la salle avant d'écrire, et rend `404`.

### E. L'exécution locale sur un fichier SQLite

L'API tourne sur un fichier, pas en mémoire :

```bash
uvicorn app.main:app --reload
```

Le chemin du fichier se règle par la variable d'environnement `DATABASE_URL`, avec une valeur de développement par défaut du genre `sqlite:///./data/app.db`. `.env.example` la documente ; le fichier de base lui-même n'est jamais versionné. Attention au chemin relatif : `./data/app.db` se cherche depuis le répertoire où vous lancez `uvicorn`, pas depuis le dossier du module. Lancez depuis la racine du projet, avec le dossier `data/` créé.

Le schéma ne se crée pas à l'import d'un module. Le geste reste explicite : `python -m app.db.init` lancé à la main, ou un `lifespan` exécuté au démarrage. Le chapitre 11 donne les deux et dit pourquoi le premier est préféré. Sans cette étape, les tables n'existent pas : la première route qui touche la base rend `500` sur `no such table`.

Trois vérifications, à faire dans cet ordre :

1. Ouvrir la documentation automatique à l'adresse `/docs` et compter les routes : les six doivent y être, avec leurs modèles.
2. Créer une salle et une réservation, puis **arrêter le serveur** et le relancer. Un `GET /salles` rend toujours la salle. Une base en mémoire ne survit pas à l'arrêt du processus : après relance, il ne reste que ce que le code sème au démarrage, et ce n'est pas votre donnée.
3. Supprimer le fichier à la main pour repartir d'une base vide, puis relancer `python -m app.db.init` : le code n'a pas à prévoir un mode de remise à zéro, c'est le privilège du fichier.

### F. Les deux tests de fumée

Deux tests, pas un de plus, dans `tests/test_reservations.py` et exécutés par `python -m pytest` depuis la racine du projet :

1. **Une réservation valide rend `201`**, et le document rendu porte la salle et le demandeur demandés.
2. **Un effectif nul rend `422`**. C'est le refus de validation, celui qui ne doit pas dépendre de votre code métier.

Un test de fumée ne cherche pas la couverture : il vérifie que le service respire, par le chemin normal et par un refus. Les deux tests sont indépendants l'un de l'autre : chacun construit les données dont il a besoin, et l'ordre d'exécution ne change rien.

La mécanique ne se réinvente pas. Le chapitre 12 remplace la dépendance de session par un moteur SQLite en mémoire, partagé par un `StaticPool`, et rend un client de test branché dessus. Reprenez cette fixture, le travail demandé ici est de l'appliquer à vos routes.

Deux pièges qui coûtent des heures. Un test qui tape sur le fichier de développement laisse ses traces et échoue au deuxième passage, pour une raison qui n'a rien à voir avec votre code. Et les remplacements de dépendance se nettoient entre deux tests : sans quoi le suivant hérite d'un moteur que plus personne ne remplit.

### G. Docker, facultatif

Si le poste le permet, l'API se construit en image et répond depuis le conteneur, avec un montage du dossier `data/` de l'hôte pour le fichier SQLite (chapitre 13), sans quoi les données meurent avec le conteneur. Les commandes sont celles du chapitre 13 : ce TP n'en introduit aucune.

Si Docker n'est pas disponible, le TP se rend quand même, en exécution locale, et le README le dit. Ce qui n'est jamais supprimé, c'est le reste : les routes, les refus, la relation et les deux tests.

<a id="tp-01-iv-le-livrable"></a>

## IV. Le livrable

### A. Le dépôt

Un dépôt individuel, versionné, dont voici l'ossature minimale :

```text
mon-tp-api/
├── app/
│   ├── main.py
│   ├── conf/
│   ├── db/
│   ├── models/
│   └── routers/
├── data/
├── tests/
│   └── test_reservations.py
├── .env.example
├── .gitignore
├── README.md
├── requirements.txt
└── requirements-dev.txt
```

C'est l'ossature du chapitre 11. L'organisation interne de `app/` est la vôtre : routeurs, modèles, services, ce même chapitre en donne les raisons et les interdits. Ce que le rendu exige tient en trois commandes qui doivent fonctionner depuis la racine d'un clone neuf : `python -m app.db.init`, `uvicorn app.main:app` et `python -m pytest`.

`requirements.txt` liste les dépendances avec leurs versions, celles de vos ateliers ; `requirements-dev.txt` porte les outils de test, `pytest` et `httpx` (chapitre 12). `.gitignore` exclut le fichier de base et l'environnement virtuel.

### B. Le README de lancement

Il se lit par quelqu'un qui n'a pas votre machine, et il répond à six questions :

- ce qu'est le projet, en trois lignes ;
- comment installer les dépendances ;
- comment lancer le serveur, et à quelle adresse s'ouvre la documentation ;
- où se trouve le fichier de base de données et comment son chemin se règle ;
- comment lancer les tests ;
- ce qui est facultatif : Docker, et son état sur votre rendu.

### C. Le schéma relationnel et le tableau des routes

Les deux vivent dans le README, sous forme de tableaux : les deux tables avec leurs colonnes, la clé étrangère et la contrainte d'unicité ; les six routes avec la méthode, le chemin et les codes de succès et d'erreur. Un lecteur doit pouvoir reconstruire le contrat sans ouvrir votre code.

Aucune image n'est demandée. Un schéma en texte et deux tableaux se lisent dans un terminal, se diffent dans un commit, et ne vieillissent pas mal.

### D. Les résultats des tests

La sortie de `python -m pytest`, recopiée telle quelle, avec son compte de tests et son temps. Une sortie verte collée dans un README vaut mieux qu'une phrase qui affirme que les tests passent.

Un test laissé en échec et recopié tel quel sera lu comme un test en échec : c'est le seul cas où la copie fidèle dessert son auteur.

### E. Comment votre rendu sera relu

| Ce qui est regardé | Ce qui le montre |
| --- | --- |
| Le contrat | Les six routes existent, aux chemins du tableau, avec les codes annoncés |
| La validation | Les bornes vivent dans les modèles d'entrée ; une entrée invalide rend `422` sans que la route s'exécute |
| Les erreurs métier | Les trois règles produisent `409` avec leur code, l'absence `404`, et le corps suit le contrat d'erreur du chapitre 07 |
| La relation | La relation est modélisée et lisible par sa route ; annuler une réservation libère sa plage |
| L'exécution locale | L'API tourne sur un fichier, la donnée survit au redémarrage, la documentation liste les routes |
| Les tests de fumée | Deux tests indépendants, verts, lancés par `python -m pytest` depuis la racine |
| La documentation | Le README permet de lancer le projet sans aide, et porte le schéma et le tableau des routes |
| Docker, facultatif | L'image se construit, une route répond depuis le conteneur, le fichier de base est dans un dossier monté |

Ces critères servent la relecture. La part de ce TP dans l'évaluation du module n'est pas fixée à ce jour, et aucune note n'est attribuée ici.

<a id="tp-01-v-auto-évaluation"></a>

## V. Auto-évaluation

Avant de rendre, cochez honnêtement. Une case cochée sans avoir été vérifiée ne trompe que vous.

- [ ] Mon dépôt démarre depuis un clone neuf : `pip install -r requirements-dev.txt`, `python -m app.db.init`, puis `uvicorn app.main:app --reload`, et la documentation s'ouvre.
- [ ] Les six routes répondent aux chemins du contrat, avec les codes de succès du tableau, et mes `201` portent l'en-tête `Location`.
- [ ] Un `nom` vide, une `capacite` à `0`, une `fin` antérieure ou égale au `debut` et un `effectif` à `0` rendent `422`, sans que ma route soit exécutée.
- [ ] Réserver une plage qui en recouvre une autre, dans la même salle, rend `409` avec le code `salle_indisponible` ; la même plage dans une autre salle rend `201`.
- [ ] Après un `DELETE` sur une réservation à venir, la même plage se réserve à nouveau en `201`.
- [ ] Un effectif supérieur à la capacité de la salle rend `409` avec le code `capacite_depassee`.
- [ ] Annuler une réservation dont le début est passé rend `409` avec le code `annulation_tardive`.
- [ ] `/salles/999/reservations` et `/reservations/999` rendent `404` avec un corps à clé `detail`.
- [ ] Mes deux tests passent, et passent encore quand je les relance deux fois de suite.
- [ ] Mon fichier SQLite n'est pas versionné, et son chemin se règle par une variable d'environnement documentée dans `.env.example`.
- [ ] J'ai arrêté le serveur, je l'ai relancé, et `GET /salles` rend toujours mes salles.
- [ ] Mon README porte le schéma relationnel, le tableau des routes, la façon de lancer, l'emplacement de la base et la sortie de `python -m pytest`.
- [ ] Si j'ai fait Docker : l'image se construit, une route répond depuis le conteneur, les données survivent à un redémarrage. Sinon, mon README le dit.

---

[← Chapitre précédent](13-docker-et-execution-locale.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)
