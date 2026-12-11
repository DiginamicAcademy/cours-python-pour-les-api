<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/Logo-diginamic-color-blk.png">
    <img src="assets/Logo-diginamic-color.svg" alt="Diginamic Formation" width="358">
  </picture>
</p>

# Python pour les API

Module de 4 jours du parcours API Python, pour le titre de Concepteur
développeur d'applications (CDA, RNCP37873).

## Objectifs

À l'issue de ce module, vous serez capable de :

- **expliquer** ce qu'est une interface de programmation applicative (API) et reconnaître ses grandes familles ;
- **modéliser** une base de données relationnelle avec SQLModel ;
- **construire** une API REST avec FastAPI, du contrat OpenAPI aux codes de statut ;
- **construire** une image simple et exécuter l'API avec sa base localement via Compose.

## Sommaire

| # | Chapitre | # | Chapitre |
| --- | --- | --- | --- |
| 01 | [Ce qu'est une API](01-ce-qu-est-une-api.md) | 08 | [Erreurs, exceptions et validation métier](08-erreurs-validation-metier.md) |
| 02 | [HTTP pour les API](02-http-pour-les-api.md) | 09 | [Modélisation relationnelle pour une API](09-modelisation-relationnelle.md) |
| 03 | [Écrire une API REST](03-ecrire-une-api-rest.md) | 10 | [SQLModel : tables, relations et sessions](10-sqlmodel-tables-relations.md) |
| 04 | [JSON et première API avec FastAPI](04-json-et-premiere-api-fastapi.md) | 11 | [CRUD persistant et requêtes](11-crud-persistant-requetes.md) |
| 05 | [Documentation des routes](05-routes-parametres-et-documentation.md) | 12 | [Configuration et structure d'un projet d'API](12-configuration-structure-projet.md) |
| 06 | [Pydantic : validation et sérialisation](06-pydantic-validation-serialisation.md) | 13 | [Rappel Docker et exécution locale](13-docker-et-execution-locale.md) |
| 07 | [Construire un CRUD et choisir les codes HTTP](07-crud-et-codes-http.md) | A | [Glossaire et ressources](A-Glossaire-et-ressources.md) |

### Travaux dirigés

|  | Support |
| --- | --- |
| 📝 | [TD-01 - Concevoir une API](03-td-01-concevoir-une-api.md) : à faire après le chapitre 03 |

### Et après les chapitres

|  | Support |
| --- | --- |
| 🔴 | [TP-01 - API de réservation](14-TP-01-api-crud.md) |

## Organisation

- Durée : 4 jours.
- Modalité : mixte (présentiel ou distanciel).
- Encadrement : formateur.
- Auteur : Robin Hotton (robinhotton).

## Prérequis

Les cours Python impératif et Python orienté objet, ou un niveau équivalent,
sont nécessaires : fonctions, classes, exceptions, annotations de type et
environnements virtuels. Un positionnement est prévu à l'entrée du parcours.

- **Python 3.12 ou plus récent.** Les exemples du cours sont écrits pour cette version.
- **Droits d'installation de logiciels** sur la machine, pour `pip`.
- **Docker** n'est nécessaire qu'aux chapitres 13 et au TP, et reste facultatif :
  le repli local y est décrit.
