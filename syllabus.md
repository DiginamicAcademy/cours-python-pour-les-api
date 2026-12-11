# Syllabus - Python pour les API

## Fiche signalétique

| Rubrique | Information |
| --- | --- |
| Intitulé | Python pour les API |
| Durée | 3 jours, soit 21 heures |
| Mode de déroulement | Mixte : présentiel, distanciel ou combiné |
| Encadrement | Formation animée par un formateur ou une formatrice |
| Titre visé | TP - Concepteur développeur d'applications (RNCP37873), niveau 6 |
| Certificateur | Ministère du Travail et des Solidarités |
| Blocs de compétences | BC01 et BC02, obligatoires |
| Langue | Français |

## Public visé

Ce module s'adresse aux adultes en formation continue ou en apprentissage qui préparent le titre professionnel TP - Concepteur développeur d'applications (RNCP37873), niveau 6. Il porte sur les trois blocs obligatoires du titre, BC01, BC02 et BC03, et mobilise les acquis des modules de Python impératif et de Python orienté objet, ou un niveau équivalent.

## Prérequis

Le socle persistant est acquis avant ce module, dans le bloc SQL et ORM qui le précède.

- Maîtriser le modèle relationnel : tables, colonnes, clés primaires et étrangères, contraintes.
- Savoir écrire un modèle SQLModel, un moteur et une session, et créer les tables d'une base SQLite.
- Maîtriser les fonctions, les classes, les exceptions, les annotations de type et les environnements virtuels en Python.
- Disposer de Python 3.12 ou d'une version plus récente.
- Pouvoir installer des paquets avec pip sur la machine de travail.
- Un positionnement est prévu à l'entrée du parcours.
- Docker n'est nécessaire qu'au chapitre 10 et au TP ; il reste facultatif, et un repli en exécution locale est décrit.

## Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

1. Expliquer ce qu'est une API et reconnaître ses grandes familles : appel de fonction, bibliothèque et API web.
2. Construire une API REST avec FastAPI, du contrat OpenAPI aux codes de statut : routes et paramètres, validation Pydantic, CRUD et erreurs métier.
3. Organiser et configurer un projet d'API : arborescence, routeurs, variables d'environnement.
4. Construire une image simple et exécuter l'API avec sa base localement via Compose.

### Contribution au titre et aux blocs

Le titre comporte trois blocs de compétences, tous obligatoires. Le module contribue aux compétences suivantes.

**BC01 - Développer une application sécurisée**

- Installer et configurer son environnement de travail en fonction du projet.
- Développer des composants métier.

**BC02 - Concevoir et développer une application sécurisée organisée en couches**

- Définir l'architecture logicielle d'une application.
- Développer des composants d'accès aux données SQL.

## Programme

La formation se déroule sur 3 journées. Chaque journée va de 9h00 à 12h30 et de 13h30 à 17h00, avec une pause déjeuner de 12h30 à 13h30.

### Journée 1 - Contrat, protocole, conception et premières routes

| Horaire | Phase |
| --- | --- |
| 9h00-9h15 | Accueil, présentation des objectifs et positionnement |
| 9h15-10h30 | Chapitre 01 - Ce qu'est une API |
| 10h30-10h45 | Pause |
| 10h45-12h30 | Chapitre 02 - HTTP pour les API |
| 12h30-13h30 | Pause déjeuner |
| 13h30-14h30 | Chapitre 03 - Écrire une API REST |
| 14h30-15h15 | TD-01 - Concevoir une API |
| 15h15-15h30 | Pause |
| 15h30-16h30 | Chapitre 04 - JSON et première API avec FastAPI |
| 16h30-17h00 | Exercices des chapitres 01 à 04 et synthèse de la journée |

### Journée 2 - Validation, CRUD et refus

| Horaire | Phase |
| --- | --- |
| 9h00-9h15 | Reprise, questions et rappel des objectifs |
| 9h15-10h30 | Chapitre 05 - Routes, paramètres et documentation automatique |
| 10h30-10h45 | Pause |
| 10h45-12h30 | Chapitre 06 - Pydantic : validation et sérialisation |
| 12h30-13h30 | Pause déjeuner |
| 13h30-15h00 | Chapitre 07 - Construire un CRUD et choisir les codes HTTP |
| 15h00-15h15 | Pause |
| 15h15-17h00 | Chapitre 08 - Erreurs, exceptions et validation métier |

### Journée 3 - Structure, exécution locale et TP

| Horaire | Phase |
| --- | --- |
| 9h00-9h15 | Reprise, questions et rappel des objectifs |
| 9h15-10h45 | Chapitre 09 - Configuration et structure d'un projet d'API |
| 10h45-11h00 | Pause |
| 11h00-12h30 | Chapitre 10 - Rappel Docker et exécution locale |
| 12h30-13h30 | Pause déjeuner |
| 13h30-16h45 | TP-01 - API de réservation |
| 16h45-17h00 | Synthèse du module |

## Méthodes pédagogiques

La formation est animée par un formateur ou une formatrice. Elle peut se dérouler en présentiel, à distance ou en mode mixte, avec le même contenu et les mêmes activités.

- Chaque notion est introduite par un exposé court et une démonstration exécutée devant les apprenants.
- Les apprenants pratiquent ensuite sur leur poste : exercices guidés, lecture de sorties, correction collective et reprises individuelles.
- Les chapitres suivent une progression continue, du contrat d'API jusqu'à l'exécution locale. Le TP-01 reprend l'ensemble sur un cas complet, en partant du socle persistant acquis en amont.
- Les corrections des exercices sont intégrées aux chapitres et consultables après la recherche personnelle.
- Le formateur ou la formatrice ajuste le rythme selon les questions et les difficultés observées, en présentiel comme à distance.

## Moyens

- Un formateur ou une formatrice pour animer les séances, en présentiel ou à distance.
- Un poste de travail par apprenant, avec Python 3.12 ou plus récent, un éditeur de code, un terminal et les droits d'installation avec pip.
- Un environnement virtuel Python par projet, le socle persistant fourni avec ses modèles et sa session, un fichier SQLite pour la persistance et, lorsque le poste le permet, Docker et Docker Compose.
- Un repli en exécution locale pour les apprenants qui ne peuvent pas utiliser Docker.
- Les supports de cours, les exercices corrigés et le QCM dans un outil d'évaluation en ligne / LMS.
- En présentiel, une salle équipée pour le travail sur poste ; à distance, une connexion stable, un micro et un partage d'écran.

## Modalités d'évaluation

L'évaluation du module est formative.

- Les exercices des chapitres sont corrigés et commentés ; leurs corrigés sont consultables dans les supports.
- Un QCM formatif porte sur les chapitres 01 à 10. Il se déroule en une seule tentative, sans limitation de temps ni note minimale, avec une correction commentée ; aucune note n'est reportée au bulletin.
- Le TP-01 - API de réservation est un livrable individuel. Il est relu selon des critères explicites : routes du contrat, validation des entrées, erreurs métier, relation entre les ressources, exécution sur un fichier SQLite et documentation de lancement.
- Aucune note n'est attribuée au TP-01 à ce jour.
- Ce module ne délivre pas le titre ; les modalités de certification sont celles du certificateur.

## Accessibilité

La formation peut se dérouler en présentiel, à distance ou en mode mixte. Les supports sont consultables en ligne, et les activités peuvent être adaptées au rythme et aux besoins de chaque apprenant.

Les personnes en situation de handicap peuvent signaler leurs besoins à l'organisme de formation, qui étudie les adaptations nécessaires : aménagement des horaires, adaptation des supports, modalités de rendu du TP ou aides techniques. En présentiel, l'accessibilité du lieu est vérifiée avec l'organisme ; à distance, un poste de travail et une connexion adaptés sont nécessaires.

## Ressources

Les ressources ci-dessous sont les chapitres, le TD, le TP et l'annexe du cours. Chaque entrée indique ce qu'elle apporte et les objectifs pédagogiques qu'elle sert.

**Chapitre 01 - Ce qu'est une API.** Le chapitre pose le vocabulaire du contrat d'interface, distingue un appel de fonction, une bibliothèque et une API web, puis décrit un échange client-serveur avec les notions de ressource et de représentation. Portée pédagogique : objectif 1, en donnant les mots et les distinctions nécessaires à la lecture de tout le parcours.

**Chapitre 02 - HTTP pour les API.** Il détaille la requête et la réponse HTTP, l'emplacement des informations dans l'adresse, les en-têtes et le corps, les méthodes et l'idempotence, les familles de codes de statut, les conventions REST et l'absence d'état côté serveur. Portée pédagogique : objectifs 1 et 2, en reliant le contrat d'API aux règles du protocole qui rendent une API REST prévisible.

**Chapitre 03 - Écrire une API REST.** Il transforme les conventions du protocole en décisions de conception : nommer les ressources, choisir les chemins et les méthodes, décider ce qui entre et ce qui sort. Portée pédagogique : objectif 2, en séparant la conception du contrat de son écriture.

**Chapitre 04 - JSON et première API avec FastAPI.** Il traduit les types JSON en structures Python, crée une application FastAPI minimale, déclare des routes de lecture et montre la documentation automatique et le serveur de développement. Portée pédagogique : objectif 2, en faisant passer de la lecture d'un échange à l'écriture d'un service qui répond.

**Chapitre 05 - Routes, paramètres et documentation automatique.** Il traite les paramètres de chemin, de requête et de corps, les contraintes de forme, la lecture d'un schéma OpenAPI et l'organisation des routes dans un routeur. Portée pédagogique : objectif 2, en apprenant à placer chaque information et à confronter l'implémentation au contrat publié.

**Chapitre 06 - Pydantic : validation et sérialisation.** Il construit des modèles Pydantic, contraint les champs, distingue les valeurs par défaut et l'optionalité, sépare les modèles d'entrée et de sortie et rend les erreurs de validation exploitables. Portée pédagogique : objectif 2, en installant la validation et la maîtrise de ce qui sort de l'API.

**Chapitre 07 - Construire un CRUD et choisir les codes HTTP.** Il assemble les quatre opérations d'un CRUD, distingue une ressource de sa collection, choisit les codes 200, 201, 204, 400, 404, 409 et 422, et rejoue une séquence d'appels reproductible. Portée pédagogique : objectif 2, en reliant les routes, les méthodes et les réponses attendues.

**Chapitre 08 - Erreurs, exceptions et validation métier.** Il sépare l'erreur de validation de l'erreur métier, écrit des exceptions dédiées, enregistre des gestionnaires, stabilise le corps d'erreur et journalise les refus sans exposer les données du client. Portée pédagogique : objectif 2, en donnant à l'API des refus lisibles et cohérents.

**Chapitre 09 - Configuration et structure d'un projet d'API.** Il organise l'arborescence, découpe l'application en routeurs, lit la configuration dans l'environnement, documente un fichier `.env.example` et évite les effets de bord à l'import. Le socle persistant y est rappelé, jamais réenseigné. Portée pédagogique : objectifs 2 et 3, en rendant le projet lisible, configurable et prêt à être exécuté localement.

**Chapitre 10 - Rappel Docker et exécution locale.** Il situe le fichier SQLite, distingue image, conteneur et volume, écrit un Dockerfile minimal, passe la configuration par variables d'environnement, publie un port, lit les journaux et arrête proprement les conteneurs, avec un fichier Compose. Portée pédagogique : objectif 4, en rendant l'environnement d'exécution reproductible sans introduire le déploiement sur serveur.

**TP-01 - API de réservation.** Le TP demande de lire un contrat, d'implémenter deux ressources liées par une relation un-à-plusieurs sur le socle persistant fourni, de valider les entrées, de distinguer les refus métier, d'exécuter l'API sur un fichier SQLite et de remettre un dépôt lançable. Portée pédagogique : objectifs 1 à 4, avec une mise en œuvre complète des objectifs 2, 3 et 4.

**Annexe A - Glossaire et ressources.** L'annexe rassemble le vocabulaire du cours, chaque terme étant relié au chapitre qui le travaille ou au prérequis SQL et ORM, ainsi que les sources de référence sur HTTP, JSON, FastAPI, Pydantic, SQLModel, SQLAlchemy et Docker. Portée pédagogique : objectifs 1 à 4, comme référence commune pour lire les supports et nommer précisément les notions.

## Mise à jour

- Dernière mise à jour : 11 décembre 2026.
- Référentiel RNCP consulté le 10 décembre 2026 : fiche RNCP37873, https://www.francecompetences.fr/recherche/rncp/37873/.
