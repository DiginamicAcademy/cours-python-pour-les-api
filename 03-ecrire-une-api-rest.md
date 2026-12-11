[← Chapitre précédent](02-http-pour-les-api.md) · [Sommaire](Readme.md) · [Chapitre suivant →](04-json-et-premiere-api-fastapi.md)

# 03 - Écrire une API REST

## Objectifs

HTTP dit comment un message voyage ; il ne dit pas comment nommer les choses. C'est le
rôle de REST, un style d'architecture qui repose sur HTTP sans l'inventer. Ce chapitre
en donne les conventions, montre comment en déduire les routes d'un domaine, et dit ce
qu'elles imposent au serveur.

À l'issue de ce chapitre, vous serez capable de :

- nommer les routes d'une API REST à partir des ressources d'un domaine ;
- distinguer une collection d'un élément, et placer filtres, relations et actions ;
- expliquer ce qu'impose l'absence d'état côté serveur.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Ressources, collections et conventions REST](#03-i-ressources-collections-et-conventions-rest)
- [II. Statelessness](#03-ii-statelessness)

<a id="03-i-ressources-collections-et-conventions-rest"></a>

## V. Ressources, collections et conventions REST

REST (REpresentational State Transfer) est un style d'architecture décrit par Roy
Fielding dans sa thèse de 2000. Ce n'est pas un protocole, ni une norme, ni un
cahier des charges : c'est un ensemble de contraintes qui, tenues ensemble,
donnent un système prévisible. Six contraintes le définissent :

1. séparation client-serveur ;
2. absence d'état côté serveur, traitée à la section VI ;
3. réponses déclarées cacheables ou non ;
4. interface uniforme ;
5. système en couches, un client ignorant les intermédiaires ;
6. code à la demande, contrainte facultative et rarement mise en oeuvre.

Les quatre premières suffisent à décrire ce qu'on appelle aujourd'hui une API REST.
L'interface uniforme se résume à trois gestes : nommer les ressources par des
adresses, les manipuler par les méthodes du protocole, et faire porter aux messages
de quoi se décrire eux-mêmes (`Content-Type`, `Accept`).

### A. Une ressource est un nom, pas un verbe

La règle la plus utile du style REST tient en une phrase : l'adresse nomme une
chose, la méthode dit ce qu'on lui veut.

| Adresse | Verdict | Raison |
| --- | --- | --- |
| `/livres` | correct | une collection |
| `/livres/42` | correct | un élément de la collection |
| `/getLivre?id=42` | à éviter | le verbe est dans l'adresse |
| `/livres/42/supprimer` | à éviter | `DELETE` dit déjà l'intention |
| `/Livres/42` | à éviter | deux conventions de casse dans la même API |

Quelques conventions, sans valeur normative mais très répandues : pluriel pour les
collections, minuscules, pas d'extension de fichier (`/livres/42`, pas
`/livres/42.json` : c'est `Accept` qui choisit le format), et une seule façon
d'écrire les séparateurs, trait d'union de préférence.

### B. La table des routes d'une ressource

Pour une collection et ses éléments, le jeu de routes est toujours le même.

| Intention | Méthode | Chemin | Succès | Échec courant |
| --- | --- | --- | --- | --- |
| lister | `GET` | `/livres` | `200` | `400` si un filtre est invalide |
| lire | `GET` | `/livres/42` | `200` | `404` |
| créer | `POST` | `/livres` | `201` + `Location` | `409`, `422` |
| remplacer | `PUT` | `/livres/42` | `200` ou `204` | `404`, `422` |
| modifier | `PATCH` | `/livres/42` | `200` | `404`, `422` |
| supprimer | `DELETE` | `/livres/42` | `204` | `404` |

Cette table se lit comme un contrat. Un client qui la connaît pour une ressource
la devine pour toutes les autres : c'est là tout le bénéfice du style, et la raison
pour laquelle une exception non documentée coûte cher.

### C. Relations, filtres et actions

Une relation se traduit par une adresse imbriquée, sur un seul niveau :
`/auteurs/7/livres` liste les livres de l'auteur 7. Au-delà d'un niveau, l'adresse
devient illisible et l'information passe mieux en filtre : `/livres?auteur=7`.

Les filtres, le tri et la pagination vivent dans la chaîne de requête, jamais dans
le chemin :

```text
/livres?disponible=true&tri=titre&page=2&taille=20
```

Ces noms de paramètres sont une convention d'API, pas une règle du protocole.
Chaque éditeur choisit les siens ; il les documente et ne les change plus.

Reste le cas qui ne se plie pas au CRUD (create, read, update, delete : créer,
lire, modifier, supprimer) : une action qui n'est ni une création ni une
suppression franche. Rendre un livre emprunté peut s'écrire `DELETE /emprunts/31`
si le retour clôt l'emprunt, ou `POST /emprunts/31/retour` si l'on
veut garder la trace du retour. Les deux se défendent ; ce qui ne se défend pas,
c'est de changer d'option d'une route à l'autre sans le documenter.

<a id="03-ii-statelessness"></a>

## VI. Statelessness

La RFC 9110 ouvre sa présentation par cette phrase : HTTP est un protocole sans
état au niveau applicatif. Statelessness, ou absence d'état, est la contrainte la
plus structurante du style REST, et celle qui se paie le plus cher quand on
l'oublie.

### A. Ce que cela veut dire

Le serveur ne conserve rien de la requête précédente. Pour traiter la requête
`GET /livres/42`, il n'a besoin que d'elle : la méthode, l'adresse, les
en-têtes et le corps éventuel suffisent à décider de la réponse.

Trois conséquences directes.

- Le serveur peut redémarrer entre deux requêtes sans perdre le fil.
- Plusieurs instances peuvent répondre à la suite, sans partager de mémoire.
- Un intermédiaire peut retenter ou déplacer une requête sans casser la logique.

### B. État des données et état de session

Absence d'état ne veut pas dire absence de mémoire. Elle distingue deux choses.

- L'**état des données** est partagé et durable : il vit dans la base de données.
  Un livre emprunté le reste, quel que soit le nombre de serveurs.
- L'**état de session** est propre à un client et à un moment : qui il est, ce
  qu'il a déjà fait. Dans un protocole sans état, il voyage avec chaque requête,
  porté par un jeton ou un cookie que le client renvoie à chaque appel.

C'est ainsi qu'un protocole sans état simule une conversation suivie : le client
rappelle son identité à chaque fois, le serveur ne la mémorise pas. Le module de
sécurité logicielle, en fin de parcours, détaille ces mécanismes.

### C. Le piège du cache en mémoire

Le contresens le plus fréquent consiste à ranger une information de session dans
une variable du programme.

```python
compteur = 0  # une variable de module, recréée à chaque démarrage du processus


def prochain_numero() -> int:
    global compteur
    compteur += 1
    return compteur
```

Ce code fonctionne sur un poste, avec un seul processus. Dès qu'un second
processus sert des requêtes, les deux compteurs divergent ; après un redémarrage,
le compteur repart de zéro. L'information n'était pas dans le service, elle était
dans un des serveurs qui l'exécutaient.

Le raisonnement vaut pour un cache de session, une liste de clients connectés ou
un compteur d'appels. Ce qui doit survivre à une requête appartient à la base, ou
au client.

### D. Ce que cela impose à l'écriture

- Une requête doit être compréhensible seule, sans consulter l'historique.
- Tout ce qui identifie l'appelant voyage dans la requête.
- Une ligne de journal doit suffire à reconstituer un incident.

C'est cette propriété qui rend l'idempotence exploitable : si une requête se suffit
à elle-même, la rejouer ne dépend d'aucun contexte perdu.

---

[← Chapitre précédent](02-http-pour-les-api.md) · [Sommaire](Readme.md) · [Chapitre suivant →](03-td-01-concevoir-une-api.md)
