[← Chapitre précédent](03-ecrire-une-api-rest.md) · [Sommaire](Readme.md) · [Chapitre suivant →](04-json-et-premiere-api-fastapi.md)

# TD-01 - Concevoir une API

> **Nature :** TD de conception, sur papier · **Code :** aucun · **Livrable :** une page

## Objectifs

Ce TD ne demande pas d'écrire une API. Il demande de la lire, de la juger, puis de la refaire. C'est l'exercice le plus proche du travail réel : la plupart du temps, on ne conçoit pas une interface de programmation applicative (API) de zéro, on hérite d'une qui existe et qui ne va pas.

À l'issue de ce TD, vous serez capable de :

- reconnaître un contrat qui confond l'action et la ressource ;
- nommer la règle qu'une route viole, au lieu de dire seulement qu'elle est bizarre ;
- choisir un code de statut en fonction de la cause du refus ;
- compléter une API existante sans casser ce qu'elle promet déjà.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Le contexte et le livrable](#td-01-i-le-contexte-et-le-livrable)
- [II. Partie 1 - Repérer](#td-01-ii-partie-1---repérer)
- [III. Partie 2 - Corriger](#td-01-iii-partie-2---corriger)
- [IV. Partie 3 - Compléter](#td-01-iv-partie-3---compléter)
- [V. Auto-évaluation](#td-01-v-auto-évaluation)

<a id="td-01-i-le-contexte-et-le-livrable"></a>

## I. Le contexte et le livrable

Un cinéma indépendant veut exposer son catalogue à une application mobile. Un prestataire a livré la spécification ci-dessous. Elle fonctionne, au sens où le serveur répond : la personne qui l'a écrite a testé chaque route, et chacune renvoie quelque chose. Ce n'est pas la question.

Le cinéma loue trois salles, projette des films et ouvre des séances. Une séance, c'est un film, une salle, une date et une heure. Le catalogue compte deux cents films et une dizaine de séances par jour.

Le livrable tient sur une page, en trois temps. Vous rendez une seule copie pour les trois parties : ce que vous repérez, ce que vous corrigez, et ce que vous ajoutez.

<a id="td-01-ii-partie-1---repérer"></a>

## II. Partie 1 - Repérer

Voici la spécification reçue, telle quelle.

| Méthode | Adresse | Ce qu'elle fait | Code renvoyé |
| --- | --- | --- | --- |
| `GET` | `/getFilms` | liste tous les films | `200`, ou `404` quand le catalogue est vide |
| `GET` | `/Film/{id}` | renvoie un film | `200`, ou `500` quand l'identifiant est inconnu |
| `POST` | `/films/creer` | crée un film | `200` |
| `PUT` | `/films/{id}` | change un champ du film | `200` |

| Méthode | Adresse | Ce qu'elle fait | Code renvoyé |
| --- | --- | --- | --- |
| `GET` | `/films/{id}/supprimer` | supprime le film | `200` avec `{"ok": true}` |
| `GET` | `/films/titre/{titre}` | cherche par titre | `200` |
| `PATCH` | `/salles/{id}?capacite=30` | change la capacité d'une salle | `200` |
| `POST` | `/films` | crée un film | `422` quand le titre existe déjà |

Les quatre précisions qui accompagnent la spécification :

- le corps d'un `POST /films/creer` porte `{"id": 12, "titre": "…", "duree": 118}` : l'identifiant est fourni par le client ;
- le corps d'un `PUT /films/{id}` porte un seul champ, celui qui change ;
- aucune route ne déclare de code `409`, `422`, `400` ni `204` ;
- la recherche par titre est déclarée en chemin, parce que « c'est une ressource aussi, le titre ».

**Votre travail.** Repérez au moins dix défauts dans cette spécification. Pour chacun, remplissez une ligne d'un tableau à trois colonnes :

| La route | Ce qui ne va pas | La règle violée |
| --- | --- | --- |

Ne corrigez rien à ce stade, et ne réécrivez aucune route. Un défaut se juge sur ce que la route promet, pas sur la façon dont on l'écrirait.

Deux défauts sont plus difficiles à voir que les autres. Cherchez-les.

<a id="td-01-iii-partie-2---corriger"></a>

## III. Partie 2 - Corriger

Reprenez maintenant la spécification et réécrivez-la. Vous produisez une table des routes complète, avec, pour chaque route :

- la méthode et l'adresse corrigées ;
- le code de succès, et ce que le corps rend dans ce cas ;
- les codes de refus, chacun avec la situation qui le déclenche.

Trois questions à trancher en même temps, par écrit, en une phrase chacune :

- **La création.** Qui décide de l'identifiant, et où le client l'apprend-il ?
- **La suppression.** Que reçoit un client qui supprime deux fois le même film ?
- **La recherche.** Pourquoi le titre ne peut pas être un segment de chemin ?

<a id="td-01-iv-partie-3---compléter"></a>

## IV. Partie 3 - Compléter

La spécification ne couvre que les films. Ajoutez les deux ressources qui manquent, sans toucher à celles que vous venez de corriger.

**Les séances.** Une séance porte un film, une salle, une date et une heure. Elle se consulte par le catalogue, par jour, et par salle. Elle se crée, et elle s'annule. Le cinéma refuse une séance dans une salle déjà occupée à cette heure-là, et refuse une séance pour un film qui n'existe pas.

**Les salles.** Une salle porte un nom et une capacité. Elle se consulte, se crée et se modifie. Elle ne se supprime pas : elle se ferme, et une salle fermée n'accepte plus de séance.

Pour ces deux ressources, rendez :

- les routes, avec méthode, adresse et codes ;
- les trois cas limites que vous avez trouvés, et le code que vous leur donnez ;
- une phrase sur ce que vous avez choisi de **ne pas** exposer, et pourquoi.

C'est la dernière rubrique qui distingue une conception d'une liste de routes.

<a id="td-01-v-auto-évaluation"></a>

## V. Auto-évaluation

Cochez ce que vous avez réellement fait, sans complaisance. Une case non cochée est une piste de révision, pas une faute.

- [ ] J'ai trouvé au moins dix défauts, et j'ai nommé la règle pour chacun.
- [ ] J'ai distingué un problème d'adresse d'un problème de code de statut.
- [ ] J'ai vu que l'identifiant fourni par le client est un défaut.
- [ ] J'ai vu que le `PUT` qui ne change qu'un champ est un défaut.
- [ ] J'ai choisi un code de refus en fonction de la cause, pas de l'humeur.
- [ ] J'ai expliqué ce que reçoit un client qui supprime deux fois.
- [ ] J'ai ajouté les séances et les salles sans casser les films.
- [ ] J'ai écrit au moins une chose que j'ai décidé de ne pas exposer.

<details>
<summary>Corrigé - Partie 1, les douze défauts</summary>

| La route | Ce qui ne va pas | La règle violée |
| --- | --- | --- |
| `GET /getFilms` | un verbe dans l'adresse | une adresse nomme une ressource, jamais l'action |
| `GET /Film/{id}` | majuscule et singulier | une collection se nomme au pluriel, en minuscules |
| `GET /getFilms` | `404` sur une liste vide | une collection vide est un succès : `200` avec `[]` |
| `GET /Film/{id}` | `500` sur un identifiant inconnu | un `500` dit « le serveur a échoué », pas « je ne connais pas cet identifiant » : c'est un `404` |
| `POST /films/creer` | un verbe dans l'adresse | le verbe est la méthode, pas un segment |
| `POST /films/creer` | `200` à la création | une création qui crée quelque chose répond `201` |
| `POST /films/creer` | identifiant fourni par le client | l'identifiant naît côté serveur ; le client l'apprend par la réponse |
| `PUT /films/{id}` | `PUT` pour changer un seul champ | `PUT` remplace la représentation entière ; un changement partiel se fait en `PATCH` |
| `GET /films/{id}/supprimer` | suppression par `GET` | un `GET` ne modifie rien, et il est rejouable sans conséquence |
| `GET /films/{id}/supprimer` | `200` avec `{"ok": true}` | une suppression sans corps de réponse répond `204` |
| `GET /films/titre/{titre}` | un filtre en segment de chemin | un filtre est un paramètre de requête, pas une ressource |
| `PATCH /salles/{id}?capacite=30` | la valeur à écrire dans l'adresse | une donnée qui change va dans le corps ; l'adresse décrit la cible |
| `POST /films` | `422` pour un doublon | `422` dit « la forme est bonne, le contenu est invalide » ; un conflit avec l'état existant est un `409` |
| le corps du `POST` | `id` aussi dans le corps | la même information ne se met jamais à deux endroits |

Les deux défauts difficiles à voir sont l'identifiant fourni par le client, qui suppose que le client connaisse l'état du serveur, et le `PUT` employé pour un changement partiel, qui efface en silence les champs absents du corps.

</details>

<details>
<summary>Corrigé - Partie 2, la table corrigée</summary>

| Méthode | Adresse | Succès | Refus |
| --- | --- | --- | --- |
| `GET` | `/films` | `200`, la collection, éventuellement `[]` | aucun |
| `GET` | `/films?titre=...` | `200`, la collection filtrée | `400` si le filtre est mal formé |
| `GET` | `/films/{id}` | `200`, le film | `404` si l'identifiant est inconnu |
| `POST` | `/films` | `201`, le film avec son `id`, et l'en-tête `Location` | `422` si le corps est invalide, `409` si le titre existe déjà |
| `PATCH` | `/films/{id}` | `200`, le film à jour | `404` si inconnu, `422` si le corps est invalide |
| `DELETE` | `/films/{id}` | `204`, sans corps | `404` si inconnu |

Les trois questions, tranchées :

- **La création.** L'identifiant est décidé par le serveur : lui seul connaît l'état de la base. Le client l'apprend dans le corps de la réponse `201`, et dans l'en-tête `Location`, qui porte l'adresse de la ressource créée.
- **La suppression.** Le second `DELETE` répond `404` : la ressource n'existe plus. C'est la seule réponse honnête, et elle rend la route idempotente au sens où l'état du serveur ne change pas d'un appel à l'autre.
- **La recherche.** Le titre est une valeur cherchée, pas une ressource : il change à chaque requête, il peut contenir des espaces, des barres obliques et des accents. Un segment de chemin le forcerait à être encodé et deviendrait un chemin par film. Un paramètre de requête est optionnel par nature, se combine avec d'autres, et ne crée pas d'adresse.

</details>

<details>
<summary>Corrigé - Partie 3, les séances et les salles</summary>

| Méthode | Adresse | Succès | Refus |
| --- | --- | --- | --- |
| `GET` | `/seances?date=...&salle=...` | `200`, la collection filtrée | `400` si la date est mal formée |
| `GET` | `/seances/{id}` | `200`, la séance | `404` si inconnue |
| `POST` | `/seances` | `201`, la séance avec son `id` | `404` si le film ou la salle est inconnu, `409` si la salle est occupée, `422` si le corps est invalide |
| `DELETE` | `/seances/{id}` | `204`, sans corps | `404` si inconnue |
| `GET` | `/salles` | `200`, la collection | aucun |
| `GET` | `/salles/{id}` | `200`, la salle | `404` si inconnue |
| `POST` | `/salles` | `201`, la salle avec son `id` | `422` si le corps est invalide |
| `PATCH` | `/salles/{id}` | `200`, la salle à jour | `404` si inconnue, `422` si le corps est invalide |

Les trois cas limites attendus :

- une séance dans une salle déjà occupée à cette heure-là : `409`, c'est un conflit avec l'état existant, pas une erreur de forme ;
- une séance pour un film qui n'existe pas : `404`, la ressource référencée manque, et le corps d'erreur dit laquelle ;
- une séance sur une salle fermée : `409` également, avec un code métier qui distingue les deux causes, sinon le client ne peut pas les traiter différemment.

Ce qu'on choisit de ne pas exposer : les séances d'un film se lisent par un filtre, `GET /seances?film=12`, pas par une adresse dédiée. Une adresse de plus serait une seconde façon de dire la même chose, et deux façons de dire la même chose finissent toujours par diverger. De même, la fermeture d'une salle passe par un `PATCH` sur un champ d'état, pas par une route `fermer`. Une route qui change l'état de la ressource n'ajoute rien qu'un champ ne dise déjà.

</details>

---

[← Chapitre précédent](03-ecrire-une-api-rest.md) · [Sommaire](Readme.md) · [Chapitre suivant →](04-json-et-premiere-api-fastapi.md)
