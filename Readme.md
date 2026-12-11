<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/Logo-diginamic-color-blk.png">
    <img src="assets/Logo-diginamic-color.svg" alt="Diginamic Formation" width="358">
  </picture>
</p>

# Python pour les API

Module de 3 jours du parcours API Python, pour le titre de Concepteur
développeur d'applications (CDA, RNCP37873).

## Prérequis

Le socle persistant est **acquis avant ce module** : SQL pour le modèle
relationnel et SQLModel pour les tables, les relations, le moteur et la session.
Ce socle est rappelé au chapitre 09 et utilisé par le TP-01, mais il n'est pas
enseigné ici.

S'y ajoutent les cours Python impératif et Python orienté objet, ou un niveau
équivalent : fonctions, classes, exceptions, annotations de type et
environnements virtuels. Un positionnement est prévu à l'entrée du parcours.

- **Python 3.12 ou plus récent.** Les exemples du cours sont écrits pour cette version.
- **Droits d'installation de logiciels** sur la machine, pour `pip`.
- **Docker** n'est nécessaire qu'au chapitre 10 et au TP, et reste facultatif :
  le repli local y est décrit.

## Objectifs

À l'issue de ce module, vous serez capable de :

- **expliquer** ce qu'est une interface de programmation applicative (API) et reconnaître ses grandes familles ;
- **construire** une API REST avec FastAPI, du contrat OpenAPI aux codes de statut ;
- **organiser** un projet d'API : arborescence, routeurs, configuration lue dans l'environnement ;
- **exécuter** l'API localement, sur un fichier SQLite puis dans un conteneur.

## Sommaire

| # | Chapitre | # | Chapitre |
| --- | --- | --- | --- |
| 01 | [Ce qu'est une API](01-ce-qu-est-une-api.md) | 06 | [Pydantic : validation et sérialisation](06-pydantic-validation-serialisation.md) |
| 02 | [HTTP pour les API](02-http-pour-les-api.md) | 07 | [Construire un CRUD et choisir les codes HTTP](07-crud-et-codes-http.md) |
| 03 | [Écrire une API REST](03-ecrire-une-api-rest.md) | 08 | [Erreurs, exceptions et validation métier](08-erreurs-validation-metier.md) |
| 04 | [JSON et première API avec FastAPI](04-json-et-premiere-api-fastapi.md) | 09 | [Configuration et structure d'un projet d'API](09-configuration-structure-projet.md) |
| 05 | [Routes, paramètres et documentation automatique](05-routes-parametres-et-documentation.md) | 10 | [Rappel Docker et exécution locale](10-docker-et-execution-locale.md) |
| A | [Glossaire et ressources](A-Glossaire-et-ressources.md) | | |

### Travaux dirigés

|  | Support |
| --- | --- |
| 📝 | [TD-01 - Concevoir une API](03-td-01-concevoir-une-api.md) : à faire après le chapitre 03 |

### Et après les chapitres

|  | Support |
| --- | --- |
| 🔴 | [TP-01 - API de réservation](TP-01-api-crud.md) |

## Organisation

- Durée : 3 jours.
- Modalité : mixte (présentiel ou distanciel).
- Encadrement : formateur.
- Auteur : Robin Hotton (robinhotton).
