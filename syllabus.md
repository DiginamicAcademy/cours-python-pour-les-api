# Syllabus - Python pour les API

## Fiche signalétique

| Rubrique | Information |
| --- | --- |
| Intitulé | Python pour les API |
| Durée | 4 jours, soit 28 heures |
| Mode de déroulement | Mixte : présentiel, distanciel ou combiné |
| Encadrement | Formation animée par un formateur ou une formatrice |
| Titre visé | TP - Concepteur développeur d'applications (RNCP37873), niveau 6 |
| Certificateur | Ministère du Travail et des Solidarités |
| Blocs de compétences | BC01, BC02 et BC03, tous obligatoires |
| Langue | Français |

## Public visé

Ce module s'adresse aux adultes en formation continue ou en apprentissage qui préparent le titre professionnel TP - Concepteur développeur d'applications (RNCP37873), niveau 6. Il mobilise les acquis des modules de Python impératif et de Python orienté objet du parcours, ou un niveau équivalent.

## Prérequis

- Maîtriser les fonctions, les classes, les exceptions, les annotations de type et les environnements virtuels en Python.
- Disposer de Python 3.12 ou d'une version plus récente.
- Pouvoir installer des paquets avec pip sur la machine de travail.
- Un positionnement est prévu à l'entrée du parcours.
- Docker n'est nécessaire qu'au chapitre 13 et au TP ; il reste facultatif, et un repli en exécution locale est décrit.

## Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

1. Expliquer ce qu'est une API, distinguer une API locale, une bibliothèque et une API web, et décrire un échange client-serveur avec les notions de ressource et de représentation.
2. Lire une requête et une réponse HTTP, placer chaque information au bon endroit, et choisir une méthode, un code de statut et une route REST adaptés.
3. Construire une API avec FastAPI : routes et paramètres, modèles Pydantic d'entrée et de sortie, CRUD, erreurs métier et documentation OpenAPI.
4. Concevoir un schéma relationnel et le mettre en œuvre avec SQLModel : tables, clés, relations, sessions et requêtes persistantes.
5. Structurer et configurer un projet d'API, puis l'exécuter localement sur un fichier SQLite, avec Docker et Compose lorsque l'environnement le permet.
6. Écrire et exécuter des tests avec pytest et le client de test, puis mobiliser l'ensemble dans un TP de bout en bout.

### Contribution au titre et aux blocs

Le titre comporte trois blocs de compétences, tous obligatoires. Le module contribue aux compétences suivantes.

**BC01 - Développer une application sécurisée**

- Installer et configurer son environnement de travail en fonction du projet.
- Développer des composants métier.

**BC02 - Concevoir et développer une application sécurisée organisée en couches**

- Définir l'architecture logicielle d'une application.
- Concevoir et mettre en place une base de données relationnelle.
- Développer des composants d'accès aux données SQL.

**BC03 - Préparer le déploiement d'une application sécurisée**

- Préparer et exécuter les plans de tests d'une application.

Les autres compétences de ces blocs, notamment le développement d'interfaces utilisateur, l'analyse des besoins et le maquettage, la documentation du déploiement et la contribution à la mise en production dans une démarche DevOps, ne sont pas travaillées par ce module.

## Programme

La formation se déroule sur 4 journées. Chaque journée va de 9h00 à 12h30 et de 13h30 à 17h00, avec une pause déjeuner de 12h30 à 13h30.

### Journée 1 - Contrat, protocole et premières routes

| Horaire | Phase |
| --- | --- |
| 9h00-9h15 | Accueil, présentation des objectifs et positionnement |
| 9h15-10h30 | Chapitre 01 - Ce qu'est une API |
| 10h30-10h45 | Pause |
| 10h45-12h30 | Chapitre 02 - HTTP et REST pour les API |
| 12h30-13h30 | Pause déjeuner |
| 13h30-14h45 | Chapitre 03 - JSON et première API avec FastAPI |
| 14h45-15h00 | Pause |
| 15h00-16h15 | Chapitre 04 - Routes, paramètres et documentation automatique |
| 16h15-17h00 | Exercices des chapitres 01 à 04 et synthèse de la journée |

### Journée 2 - Validation, CRUD et refus

| Horaire | Phase |
| --- | --- |
| 9h00-9h15 | Reprise, questions et rappel des objectifs |
| 9h15-10h45 | Chapitre 05 - Pydantic : validation et sérialisation |
| 10h45-11h00 | Pause |
| 11h00-12h30 | Chapitre 06 - Construire un CRUD et choisir les codes HTTP, première partie |
| 12h30-13h30 | Pause déjeuner |
| 13h30-14h30 | Chapitre 06, suite et exercices |
| 14h30-14h45 | Pause |
| 14h45-16h15 | Chapitre 07 - Erreurs, exceptions et validation métier |
| 16h15-17h00 | Exercices du chapitre 07 et synthèse de la journée |

### Journée 3 - Modèle relationnel et persistance

| Horaire | Phase |
| --- | --- |
| 9h00-9h15 | Reprise, questions et rappel des objectifs |
| 9h15-10h30 | Chapitre 08 - Modélisation relationnelle pour une API |
| 10h30-10h45 | Pause |
| 10h45-12h30 | Chapitre 09 - SQLModel : tables, relations et sessions |
| 12h30-13h30 | Pause déjeuner |
| 13h30-15h00 | Chapitre 10 - CRUD persistant et requêtes, première partie |
| 15h00-15h15 | Pause |
| 15h15-16h30 | Chapitre 10, suite et exercices |
| 16h30-17h00 | Synthèse et préparation du TP-01 |

### Journée 4 - Structure, tests, exécution locale et TP

| Horaire | Phase |
| --- | --- |
| 9h00-10h15 | Chapitre 11 - Configuration et structure d'un projet d'API |
| 10h15-10h30 | Pause |
| 10h30-11h45 | Chapitre 12 - Tests de base avec pytest et TestClient |
| 11h45-12h30 | Chapitre 13 - Rappel Docker et exécution locale, première partie |
| 12h30-13h30 | Pause déjeuner |
| 13h30-14h30 | Chapitre 13, suite et exercices |
| 14h30-14h45 | Pause |
| 14h45-17h00 | TP-01 - API de réservation |

## Méthodes pédagogiques

La formation est animée par un formateur ou une formatrice. Elle peut se dérouler en présentiel, à distance ou en mode mixte, avec le même contenu et les mêmes activités.

- Chaque notion est introduite par un exposé court et une démonstration exécutée devant les apprenants.
- Les apprenants pratiquent ensuite sur leur poste : exercices guidés, lecture de sorties, correction collective et reprises individuelles.
- Les chapitres suivent une progression continue, du contrat d'API jusqu'à l'exécution locale et aux tests. Le TP-01 reprend l'ensemble sur un cas complet.
- Les corrections des exercices sont intégrées aux chapitres et consultables après la recherche personnelle.
- Le formateur ou la formatrice ajuste le rythme selon les questions et les difficultés observées, en présentiel comme à distance.

## Moyens

- Un formateur ou une formatrice pour animer les séances, en présentiel ou à distance.
- Un poste de travail par apprenant, avec Python 3.12 ou plus récent, un éditeur de code, un terminal et les droits d'installation avec pip.
- Un environnement virtuel Python par projet, un fichier SQLite pour la persistance et, lorsque le poste le permet, Docker et Docker Compose.
- Un repli en exécution locale pour les apprenants qui ne peuvent pas utiliser Docker.
- Les supports de cours, les exercices corrigés et le QCM dans un outil de formation en ligne / LMS.
- En présentiel, une salle équipée pour le travail sur poste ; à distance, une connexion stable, un micro et un partage d'écran.

## Modalités d'évaluation

L'évaluation du module est formative.

- Les exercices des chapitres sont corrigés et commentés ; leurs corrigés sont consultables dans les supports.
- Un QCM formatif de 22 questions à choix unique porte sur les chapitres 01 à 13. Il se déroule en une seule tentative, sans limitation de temps ni note minimale, avec une correction commentée ; aucune note n'est reportée au bulletin.
- Le TP-01 - API de réservation est un livrable individuel. Il est relu selon des critères explicites : routes du contrat, validation des entrées, erreurs métier, relation entre les ressources, exécution sur un fichier SQLite, tests de fumée et documentation de lancement.
- Aucune note n'est attribuée au TP-01 à ce jour.
- Ce module ne délivre pas le titre ; les modalités de certification sont celles du certificateur.

## Accessibilité

La formation peut se dérouler en présentiel, à distance ou en mode mixte. Les supports sont consultables en ligne, et les activités peuvent être adaptées au rythme et aux besoins de chaque apprenant.

Les personnes en situation de handicap peuvent signaler leurs besoins à l'organisme de formation, qui étudie les adaptations nécessaires : aménagement des horaires, adaptation des supports, modalités de rendu du TP ou aides techniques. En présentiel, l'accessibilité du lieu est vérifiée avec l'organisme ; à distance, un poste de travail et une connexion adaptés sont nécessaires.

## Ressources

Les ressources ci-dessous sont les chapitres, le TP et l'annexe du cours. Chaque entrée indique ce qu'elle apporte et les objectifs pédagogiques qu'elle sert.

**Chapitre 01 - Ce qu'est une API.** Le chapitre pose le vocabulaire du contrat d'interface, distingue un appel de fonction, une bibliothèque et une API web, puis décrit un échange client-serveur avec les notions de ressource et de représentation. Portée pédagogique : objectif 1, en donnant les mots et les distinctions nécessaires à la lecture de tout le parcours.

**Chapitre 02 - HTTP et REST pour les API.** Il détaille la requête et la réponse HTTP, l'emplacement des informations dans l'adresse, les en-têtes et le corps, les méthodes et l'idempotence, les familles de codes de statut, les conventions REST et l'absence d'état côté serveur. Portée pédagogique : objectifs 1 et 2, en reliant le contrat d'API aux règles du protocole.

**Chapitre 03 - JSON et première API avec FastAPI.** Il traduit les types JSON en structures Python, crée une application FastAPI minimale, déclare des routes de lecture et montre la documentation automatique et le serveur de développement. Portée pédagogique : objectif 3, en faisant passer de la lecture d'un échange à l'écriture d'un service qui répond.

**Chapitre 04 - Routes, paramètres et documentation automatique.** Il traite les paramètres de chemin, de requête et de corps, les contraintes de forme, la lecture d'un schéma OpenAPI et l'organisation des routes dans un routeur. Portée pédagogique : objectifs 2 et 3, en apprenant à placer chaque information et à confronter l'implémentation au contrat publié.

**Chapitre 05 - Pydantic : validation et sérialisation.** Il construit des modèles Pydantic, contraint les champs, distingue les valeurs par défaut et l'optionalité, sépare les modèles d'entrée et de sortie et rend les erreurs de validation exploitables. Portée pédagogique : objectif 3, en installant la validation et la maîtrise de ce qui sort de l'API.

**Chapitre 06 - Construire un CRUD et choisir les codes HTTP.** Il assemble les quatre opérations d'un CRUD, distingue une ressource de sa collection, choisit les codes 200, 201, 204, 400, 404, 409 et 422, et rejoue une séquence d'appels reproductible. Portée pédagogique : objectifs 2 et 3, en reliant les routes, les méthodes et les réponses attendues.

**Chapitre 07 - Erreurs, exceptions et validation métier.** Il sépare l'erreur de validation de l'erreur métier, écrit des exceptions dédiées, enregistre des gestionnaires, stabilise le corps d'erreur et journalise les refus sans exposer les données du client. Portée pédagogique : objectif 3, en donnant à l'API des refus lisibles et cohérents.

**Chapitre 08 - Modélisation relationnelle pour une API.** Il décrit les tables, les colonnes et leurs types, place les clés primaires et étrangères, distingue les cardinalités, décide de la nullabilité et confronte le schéma aux questions que l'API devra servir. Portée pédagogique : objectif 4, en préparant un modèle de données avant toute écriture de code.

**Chapitre 09 - SQLModel : tables, relations et sessions.** Il traduit le schéma en classes SQLModel, met en place un moteur et une session, crée les tables dans une base SQLite jetable, écrit les relations et décrit le cycle de vie d'une session. Portée pédagogique : objectif 4, en faisant le lien entre le modèle relationnel et le code Python.

**Chapitre 10 - CRUD persistant et requêtes.** Il remplace le stockage en mémoire par des requêtes SQLModel, injecte la session dans les routes, relie deux tables, filtre, trie et pagine les collections, et distingue absence, conflit et erreur de validation. Portée pédagogique : objectif 4, en transformant une démonstration en API qui conserve ses données.

**Chapitre 11 - Configuration et structure d'un projet d'API.** Il organise l'arborescence, découpe l'application en routeurs, lit la configuration dans l'environnement, documente un fichier `.env.example`, injecte la session avec `Depends` et évite les effets de bord à l'import. Portée pédagogique : objectif 5, en rendant le projet lisible, configurable et prêt à être testé.

**Chapitre 12 - Tests de base avec pytest et TestClient.** Il explique le test de fumée, la découverte des tests et les assertions pytest, appelle une route avec le client de test, vérifie un succès et un refus, et branche les tests sur une base isolée. Portée pédagogique : objectif 6, en installant un premier filet de sécurité automatique.

**Chapitre 13 - Rappel Docker et exécution locale.** Il situe le fichier SQLite, distingue image, conteneur et volume, écrit un Dockerfile minimal, passe la configuration par variables d'environnement, publie un port, lit les journaux et arrête proprement les conteneurs, avec un fichier Compose. Portée pédagogique : objectif 5, en rendant l'environnement d'exécution reproductible sans introduire le déploiement sur serveur.

**TP-01 - API de réservation.** Le TP demande de lire un contrat, d'implémenter deux ressources liées par une relation un-à-plusieurs, de valider les entrées, de distinguer les refus métier, d'exécuter l'API sur un fichier SQLite, d'écrire deux tests de fumée et de remettre un dépôt lançable. Portée pédagogique : objectifs 1 à 6, avec une mise en œuvre complète des objectifs 3, 4, 5 et 6.

**Annexe A - Glossaire et ressources.** L'annexe rassemble le vocabulaire du cours, chaque terme étant relié au chapitre qui le travaille. Portée pédagogique : objectifs 1 à 6, comme référence commune pour lire les supports et nommer précisément les notions.

## Mise à jour

- Dernière mise à jour : 10 décembre 2026.
- Version du cours : v0.0.1.
- Référentiel RNCP consulté le 10 décembre 2026 : fiche RNCP37873, https://www.francecompetences.fr/recherche/rncp/37873/.
