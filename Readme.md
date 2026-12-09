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
- **écrire** et exécuter des tests avec pytest et le client de test ;
- **construire** une image simple et exécuter l'API avec sa base localement via Compose.

## Sommaire

| # | Chapitre | # | Chapitre |
| --- | --- | --- | --- |
| 01 | [Ce qu'est une API](01-ce-qu-est-une-api.md) | 08 | [Modélisation relationnelle pour une API](08-modelisation-relationnelle.md) |
| 02 | [HTTP et REST pour les API](02-http-et-rest.md) | 09 | [SQLModel : tables, relations et sessions](09-sqlmodel-tables-relations.md) |
| 03 | [JSON et première API avec FastAPI](03-json-et-premiere-api-fastapi.md) | 10 | [CRUD persistant et requêtes](10-crud-persistant-requetes.md) |
| 04 | [Routes, paramètres et documentation automatique](04-routes-parametres-et-documentation.md) | 11 | [Configuration et structure d'un projet d'API](11-configuration-structure-projet.md) |
| 05 | [Pydantic : validation et sérialisation](05-pydantic-validation-serialisation.md) | 12 | [Tests de base avec pytest et TestClient](12-tests-de-base-pytest-testclient.md) |
| 06 | [Construire un CRUD et choisir les codes HTTP](06-crud-et-codes-http.md) | 13 | [Rappel Docker et exécution locale](13-docker-et-execution-locale.md) |
| 07 | [Erreurs, exceptions et validation métier](07-erreurs-validation-metier.md) | A | [Glossaire et ressources](A-Glossaire-et-ressources.md) |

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
