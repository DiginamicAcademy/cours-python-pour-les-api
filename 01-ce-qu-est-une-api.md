[Sommaire](Readme.md) · [Chapitre suivant →](02-http-et-rest.md)

# 01 - Ce qu'est une API

## Objectifs

Vous avez déjà appelé une interface de programmation sans le savoir : `print()`,
`sorted()`, `json.loads()` sont des interfaces publiées par d'autres, avec un
mode d'emploi. Ce chapitre pose le vocabulaire commun à tout le parcours : ce
qu'est un contrat d'interface, ce qui change quand l'appel franchit le réseau,
et ce qu'elle ne promet jamais.

À l'issue de ce chapitre, vous serez capable de :

- expliquer ce qu'une interface de programmation décrit, et ce qu'elle laisse caché ;
- distinguer un appel de fonction, une bibliothèque et une interface web ;
- décrire un échange client-serveur avec les mots ressource et représentation ;
- reconnaître les limites d'une interface documentée.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Un programme qui appelle un autre programme](#01-i-un-programme-qui-appelle-un-autre-programme)
- [II. API locale, bibliothèque et API web](#01-ii-api-locale-bibliothèque-et-api-web)
- [III. Client, serveur, ressource et représentation](#01-iii-client-serveur-ressource-et-représentation)
- [IV. Ce qu'une API ne garantit pas](#01-iv-ce-quune-api-ne-garantit-pas)
- [Exercices](#01-exercices)

<a id="01-i-un-programme-qui-appelle-un-autre-programme"></a>

## I. Un programme qui appelle un autre programme

Une interface de programmation applicative (API, *Application Programming
Interface*) est la partie d'un logiciel qu'un autre logiciel a le droit
d'utiliser. Elle décrit trois choses : ce qu'on peut demander, comment on le
demande, et ce qu'on reçoit en retour.

L'exemple le plus proche est une fonction de la bibliothèque standard.

```python
notes = [12, 8, 17]
tri = sorted(notes)

print(tri)   # [8, 12, 17]
```

Ce qui rend `sorted()` utilisable sans en lire le code, c'est son contrat :

- elle prend un itérable, et accepte des arguments nommés (`key`, `reverse`) ;
- elle rend une **nouvelle** liste, elle ne modifie pas `notes` ;
- elle échoue avec `TypeError` si les éléments ne sont pas comparables entre eux.

Trois informations, et rien d'autre : vous savez tout ce qu'il faut pour
l'appeler. La façon dont Python trie réellement (Timsort, en CPython : un tri
par fusion adaptatif, complété par de l'insertion binaire sur les petits blocs)
ne vous concerne pas, et peut changer d'une version à l'autre sans vous
prévenir. C'est précisément ce que l'API protège : elle fige la surface, elle
laisse l'intérieur libre.

Le même raisonnement vaut pour un module. `json.loads()` vous laisse ignorer
l'analyseur syntaxique ; `pathlib` vous laisse ignorer les appels système. À
chaque fois, un programme passe un contrat à un autre programme, et n'a besoin
de connaître que ce contrat.

Un programme qui appelle un autre programme, c'est donc le geste de base de
toute cette formation. Ce qui va changer maintenant, c'est la distance entre les
deux.

### A. Ce que le réseau ajoute

Tant que l'appel reste dans le même processus, l'échec a une cause unique : le
code appelé. Dès que l'appel traverse un réseau, quatre choses nouvelles
apparaissent.

- **La latence** : la réponse arrive en millisecondes, pas en nanosecondes.
- **La panne partielle** : le serveur peut ne pas répondre du tout, et vous ne
  saurez pas s'il a traité la demande.
- **Le décalage de version** : le service appelé évolue sans vous, sur un rythme
  que vous ne choisissez pas.
- **L'observabilité limitée** : vous ne voyez de l'autre côté que ce qu'il
  accepte de montrer dans sa réponse.

Ces quatre contraintes expliquent la plupart des règles qui suivent dans le
parcours : codes de statut, contrats documentés, tests, gestion d'erreurs.

<a id="01-ii-api-locale-bibliothèque-et-api-web"></a>

## II. API locale, bibliothèque et API web

Le mot API recouvre trois niveaux, qui se ressemblent par le contrat et
diffèrent par ce qui circule.

| Niveau | Qui appelle qui | Ce qui circule | Ce qui peut échouer |
| --- | --- | --- | --- |
| Fonction | un bout de code appelle une fonction du même programme | des valeurs, en mémoire | une exception |
| Bibliothèque | votre programme appelle un paquet installé | des valeurs, en mémoire | une exception, une version incompatible |
| API web | un programme appelle un service sur une autre machine | des documents, par le réseau | tout ce qui précède, plus le réseau et le service distant |

La question de fond ne change pas d'un niveau à l'autre : que dois-je fournir,
qu'est-ce que je reçois, que se passe-t-il si cela se passe mal ? Ce sont les
trois lignes à écrire dans une fiche de révision, et les trois questions d'un
entretien technique.

### A. Une API web n'est pas un site web

Un site web rend des pages à destination d'un humain : la mise en page, les
couleurs et la navigation font partie du résultat. Une API web rend des données
à destination d'un programme : la forme du document compte, son apparence non.

Concrètement, le site d'une médiathèque et son API peuvent exposer le même
catalogue :

- le site renvoie une page HTML avec le titre du livre, son résumé et un bouton
  d'emprunt ;
- l'API renvoie un document JSON avec l'identifiant, le titre, l'auteur et la
  disponibilité, sans aucune mise en forme.

C'est pourquoi une API web n'a pas besoin de navigateur pour être consommée : un
script Python, une application mobile ou un autre service s'en servent de la
même façon.

### B. Une API est un engagement, pas un slogan

Les offres commerciales emploient le mot API pour désigner l'accès à un service
par programme : paiement, envoi de courriel, cartographie. Le sens reste le
même, mais l'engagement devient contractuel : ce que le fournisseur s'engage à
maintenir, la durée de préavis avant un changement, et le prix de l'appel.

Retenez la distinction : une API décrit **comment faire quelque chose par
programme** ; elle ne dit rien de la qualité du service rendu derrière.

<a id="01-iii-client-serveur-ressource-et-représentation"></a>

## III. Client, serveur, ressource et représentation

Un échange d'API web met deux rôles en présence.

- Le **client** envoie une demande. C'est lui qui prend l'initiative.
- Le **serveur** reçoit la demande, la traite, et renvoie une réponse.

Les rôles sont définis par l'échange, pas par la machine : votre script Python
est client quand il interroge une API de paiement, et il sera serveur au
chapitre 03, quand il exposera sa propre API.

### A. La requête et la réponse

Une requête porte quatre éléments : une méthode (ce qu'on veut faire), une
adresse (sur quoi), des en-têtes (des métadonnées) et parfois un corps (les
données envoyées). Une réponse porte un code de statut (le résultat), des
en-têtes et, en général, un corps.

Le chapitre suivant détaille ces quatre éléments et leur signification exacte.
Pour l'instant, retenez qu'une requête est **lisible** : elle tient en une ligne
et se recopie dans un cahier.

```text
GET /livres/42
```

Cette ligne dit : "donne-moi le livre dont l'identifiant est 42". L'adresse
`/livres/42` désigne la ressource ; `GET` est la méthode de lecture, celle qui
demande sans modifier.

### B. Ressource et représentation

Une **ressource** est une chose nommée par une adresse : un livre, un client,
une facture, une liste de créneaux. Elle existe indépendamment de la façon dont
on la demande.

Une **représentation** est le document qui décrit cette ressource à un instant
donné, dans un format donné. Pour la ressource `/livres/42`, le serveur peut
rendre un document JSON, du XML (*Extensible Markup Language*) ou du HTML :
trois représentations de la même chose.

La distinction n'est pas théorique. Elle explique pourquoi :

- la ressource peut ne pas changer alors que sa représentation change (on ajoute
  un champ, on renomme une clé) ;
- deux clients peuvent demander deux formats différents de la même ressource ;
- une représentation est une **photographie**, et rien ne garantit qu'une autre
  requête rendra la même.

Une adresse qui identifie une ressource s'appelle un identifiant de ressource
uniforme (URI, *Uniform Resource Identifier*). Une URL en est le cas le plus
courant : elle dit en plus comment joindre la ressource.

### C. Trois familles d'API web

Le parcours travaille REST, mais il faut savoir que les autres existent.

- **REST** (*REpresentational State Transfer*) désigne un style d'architecture
  décrit par Roy Fielding dans sa thèse de 2000 : des ressources nommées par des
  adresses, manipulées par les méthodes du protocole HTTP, sans état conservé
  côté serveur entre deux requêtes. C'est la famille dominante des API web.
- **GraphQL** a été créé en 2012 chez Facebook, puis publié en logiciel libre en
  2015. Une seule adresse sert toutes les demandes, et c'est le client qui
  énumère les champs qu'il veut recevoir.
- **SOAP** (*Simple Object Access Protocol*) est une norme plus ancienne, à base
  de documents XML et de descriptions formelles (WSDL, *Web Services Description
  Language*). On la rencontre encore
  dans les systèmes bancaires et les applications d'entreprise anciennes.

REST est retenu ici pour trois raisons : il s'appuie directement sur HTTP, il se
documente automatiquement, et il se lit dans un navigateur. Le chapitre suivant
en pose les règles.

<a id="01-iv-ce-quune-api-ne-garantit-pas"></a>

## IV. Ce qu'une API ne garantit pas

Une API documentée donne l'illusion d'un service fiable. Six réserves, toutes
rencontrées en production, valent d'être posées dès maintenant.

- **Elle ne garantit pas la vérité des données.** Elle rend disponibles des
  données ; leur exactitude dépend de la base et des procédures qui l'alimentent.
- **Elle ne garantit pas l'identité de l'appelant.** Sans authentification,
  n'importe quel programme peut appeler. Ce point est traité dans le module de
  sécurité logicielle, en fin de parcours.
- **Elle ne garantit pas la stabilité de son contrat.** Un champ peut
  disparaître, un format changer. C'est pourquoi on date les versions d'une API.
- **Elle ne garantit pas la fraîcheur.** Une réponse peut venir d'un cache
  intermédiaire et dater de plusieurs minutes.
- **Elle ne garantit pas de répondre.** Le réseau, le serveur ou un service
  interne peuvent faire défaut, sans que votre code soit en cause.
- **Elle ne garantit pas que sa documentation dit vrai.** La documentation
  décrit une intention ; seul un test exécuté constate un comportement.

La dernière réserve est celle qui structure tout le parcours : ce qui n'est pas
vérifié est supposé, et une supposition ne se transmet pas à un utilisateur.

<a id="01-exercices"></a>

## Exercices

### Exercice 1 - Nommer entrées, sorties et erreurs (durée ~15 min)

Pour chacune de ces trois interfaces, écrivez le contrat en trois lignes : les
entrées attendues, la sortie rendue, les cas d'échec.

1. `sorted(notes)` en Python, sur une liste de nombres.
2. `httpx.get(url)` en Python, pour joindre une API web.
3. `GET /meteo/villes/{code_postal}` sur une API météo imaginaire.

Classez ensuite les échecs en deux colonnes : ceux que votre code peut corriger,
et ceux qui dépendent d'un autre système.

<details>
<summary>Corrigé - Exercice 1</summary>

| Interface | Entrées | Sortie | Échecs |
| --- | --- | --- | --- |
| `sorted(notes)` | un itérable comparable | une nouvelle liste triée | `TypeError` si les éléments ne sont pas comparables |
| `httpx.get(url)` | une URL valide | un objet réponse (statut, en-têtes, corps) | erreur de connexion, délai dépassé, statut d'erreur rendu par le serveur |
| `GET /meteo/villes/{code_postal}` | un code postal | un document JSON (température, conditions) | code postal inconnu, service indisponible, réponse trop lente |

Les deux colonnes :

- **corrigeable par votre code** : une URL mal écrite, un code postal non
  numérique, une liste de valeurs non comparables ;
- **dépendant d'un autre système** : le réseau coupé, le service distant éteint,
  une réponse lente.

C'est la distinction qui décide où va le traitement : valider une entrée chez
soi, prévoir une panne chez l'autre.

</details>

### Exercice 2 - Dessiner un échange client-serveur (durée ~10 min)

Sans outil, sur papier : une application mobile veut afficher la fiche du livre
`42` d'une médiathèque.

Écrivez les quatre étapes de l'échange (demande, traitement, réponse, affichage)
et, pour chacune, ce que le client sait et ce qu'il ignore. Indiquez enfin une
représentation possible de la réponse.

<details>
<summary>Corrigé - Exercice 2</summary>

1. **Demande** : le client envoie `GET /livres/42`. Il sait l'adresse et la
   méthode ; il ignore comment le serveur trouvera le livre.
2. **Traitement** : le serveur interroge sa base, applique ses règles d'accès. Le
   client n'en voit rien.
3. **Réponse** : le serveur renvoie un code de statut et un document. Le client
   sait lire le statut ; il ignore pourquoi le livre existe ou non.
4. **Affichage** : le client met en forme les champs reçus. Le serveur ignore
   l'apparence finale.

Une représentation possible :

```json
{
  "id": 42,
  "titre": "Les Villes invisibles",
  "auteur": "Italo Calvino",
  "disponible": false
}
```

Le point à retenir : chaque côté ne connaît que le contrat. Le client ne sait
pas comment le livre est stocké, le serveur ne sait pas comment il sera affiché.
Toute la solidité de l'échange tient dans cette ignorance partagée.

</details>

---

[Sommaire](Readme.md) · [Chapitre suivant →](02-http-et-rest.md)
