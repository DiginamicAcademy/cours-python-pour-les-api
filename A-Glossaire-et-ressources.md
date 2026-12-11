[← Chapitre précédent](10-docker-et-execution-locale.md) · [Sommaire](Readme.md)

# A - Glossaire et ressources

> **Nature :** annexe de référence · **Usage :** tout au long du cours

Les termes sont définis ici dans le sens que leur donne ce module. Le chapitre
entre parenthèses est celui qui les travaille.

## Glossaire

- **API** (interface de programmation applicative, *Application Programming Interface*) : la partie d'un logiciel qu'un autre logiciel a le droit d'utiliser, décrite par un contrat, c'est-à-dire ce qu'on peut demander, comment on le demande et ce qu'on reçoit en retour. Le mot couvre aussi bien une fonction de la bibliothèque standard qu'un service joint par le réseau, et il ne dit rien de la qualité du service rendu derrière. *(chapitre 1)*
- **Bind mount** (*bind mount*, montage de dossier de l'hôte) : un dossier de la machine hôte monté dans un conteneur à un chemin donné. Docker ne le gère pas : les fichiers restent ceux du poste, modifiables avec les outils habituels, et ils survivent à la suppression du conteneur comme à `docker compose down -v`. C'est le montage adapté à un fichier SQLite de développement, parce qu'il reste lisible à côté du code ; le volume nommé sert aux données qu'on ne lit pas à la main. *(chapitre 10)*
- **Cardinalité** (*cardinality*) : le nombre d'occurrences que chaque côté d'une relation peut prendre, c'est-à-dire un-à-un, un-à-plusieurs ou plusieurs-à-plusieurs. Elle se décide sur le schéma, avant la requête : une clé étrangère posée du côté "plusieurs" suffit pour un un-à-plusieurs, alors qu'un plusieurs-à-plusieurs réclame une table d'association. *(prérequis SQL et ORM)*
- **Clé étrangère** (*foreign key*) : colonne qui reprend la clé primaire d'une autre table pour désigner l'une de ses lignes, et qui porte de ce fait une contrainte de référence. Dans le socle du cours, `reservation.salle_id` désigne la ligne de `salle` où se tient la réservation : la base refuse alors une réservation qui renvoie à une salle absente. SQLite ne vérifie cette contrainte qu'après `PRAGMA foreign_keys = ON`, la vérification étant désactivée par défaut. *(chapitre 9)*
- **Clé primaire** (*primary key*) : colonne qui identifie une ligne de façon unique et jamais nulle, et que le moteur indexe de lui-même. Elle se distingue d'un identifiant métier comme l'ISBN (*International Standard Book Number*) : la première n'a de sens que pour la base, le second pour un humain. *(prérequis SQL et ORM)*
- **Code métier** : étiquette stable et lisible par un programme, jointe à un refus pour que l'appelant sache quelle règle a été enfreinte, là où un message change de formulation d'une version à l'autre. Le socle du cours en pose trois : `salle_indisponible` quand la salle est déjà prise, `capacite_depassee` quand l'effectif dépasse la capacité de la salle, `annulation_tardive` quand l'annulation arrive trop près du début. Le code voyage dans le corps de la réponse, jamais dans le statut. *(chapitre 8)*
- **Conteneur** (*container*) : instance exécutable d'une image, c'est-à-dire un processus isolé, avec son propre système de fichiers en couches dont la couche supérieure est inscriptible. Il partage le noyau de la machine hôte, à la différence d'une machine virtuelle, et sa couche inscriptible disparaît avec lui. *(chapitre 10)*
- **Contrainte** (*constraint*) : règle imposée par la base et vérifiée à chaque écriture : colonne obligatoire (`NOT NULL`), valeur unique (`UNIQUE`), clé étrangère qui doit désigner une ligne existante, ou condition (`CHECK`). Elle vaut pour tous les clients de la base, ce qu'un contrôle écrit dans une seule route ne fait pas. SQLite ne vérifie les clés étrangères qu'après `PRAGMA foreign_keys = ON`. *(prérequis SQL et ORM)*
- **Contrainte d'unicité** (*unique constraint*) : règle qui interdit deux lignes de même valeur sur une colonne, ou sur un groupe de colonnes, et que la base fait respecter à l'écriture. Le socle du cours la pose sur le couple (`salle_id`, `debut`) : une salle ne peut pas être réservée deux fois au même instant. Elle se déclare dans `__table_args__` pour que la table soit créée avec, et une violation remonte en `UNIQUE constraint failed`. *(prérequis SQL et ORM)*
- **CRUD** (*Create, Read, Update, Delete*) : les quatre opérations de base sur une ressource : créer, lire, modifier et supprimer. Le style REST (*REpresentational State Transfer*) les projette sur des méthodes distinctes, avec POST pour créer, GET pour lire, PUT ou PATCH pour modifier et DELETE pour supprimer. *(chapitre 7)*
- **Docker** : plateforme de conteneurisation. Elle construit des images depuis un Dockerfile, les garde dans un magasin local ou un registre, et lance des conteneurs à partir d'elles. Elle ne corrige aucun bug, ne remplace aucun test et n'accélère aucune requête : elle fige un environnement. *(chapitre 10)*
- **Dockerfile** : fichier texte qui décrit la construction d'une image, une instruction par ligne (`FROM`, `COPY`, `RUN`, `CMD`). Chaque instruction produit une couche, et Docker réutilise les couches inchangées d'une construction à l'autre : d'où l'ordre qui copie les dépendances avant le code. *(chapitre 10)*
- **En-tête** (*header*) : métadonnée d'une requête ou d'une réponse HTTP (*HyperText Transfer Protocol*), écrite sur sa propre ligne sous la forme `Nom: valeur`. `Content-Type: application/json` annonce le format du corps envoyé et `Accept` le format souhaité en retour ; les en-têtes qualifient l'échange, ils ne portent pas les données. *(chapitre 2)*
- **Enveloppe de refus** : corps de réponse unique par lequel le service dit non, de la même forme quelle que soit la règle enfreinte : un objet JSON (*JavaScript Object Notation*) à deux clés, `code` et `message`, la première pour le programme, la seconde pour l'humain. Une seule enveloppe pour les trois refus du socle évite à l'appelant d'écrire un cas par route. *(chapitre 8)*
- **FastAPI** : cadre de construction d'API (interface de programmation applicative) web pour Python, bâti sur Starlette pour la partie serveur et sur Pydantic pour la validation. Il déduit des annotations de type le schéma des entrées et des sorties, et publie une documentation interactive sur `/docs`. *(chapitre 4)*
- **Fixture** : dans pytest, fonction de préparation déclarée par le décorateur `@pytest.fixture`, reçue en paramètre par les tests qui en ont besoin ; pytest l'exécute avant chacun d'eux et libère ce qu'elle a ouvert après le dernier. C'est le mécanisme qui évite d'écrire la même préparation au début de chaque test.
- **HTTP** (*HyperText Transfer Protocol*) : protocole de requête et de réponse sans état, dont la sémantique est normalisée par la RFC 9110 (*Request for Comments*) et commune à toutes ses versions. Une requête porte une méthode, une cible, des en-têtes et parfois un corps ; une réponse porte un code de statut, des en-têtes et un corps. *(chapitre 2)*
- **HTTPX** : bibliothèque cliente HTTP (*HyperText Transfer Protocol*) pour Python, disponible en synchrone et en asynchrone, sur laquelle s'appuie le `TestClient` de FastAPI : c'est elle qui reçoit la requête fabriquée par le test et rend la réponse, sans ouvrir de port ni démarrer de serveur.
- **Idempotence** : propriété d'une requête qui, rejouée à l'identique, laisse le serveur dans l'état où un seul envoi l'aurait laissé. GET, HEAD, PUT et DELETE sont idempotentes et POST ne l'est pas, ce qui interdit de rejouer une création à l'aveugle après une coupure ; idempotent ne veut dire ni sans effet ni identique, seulement rejouable sans dégât supplémentaire. *(chapitre 7)*
- **Image** : modèle en lecture seule, avec son système de fichiers et ses métadonnées, construit depuis un Dockerfile et conservé en local ou dans un registre. Un conteneur est lancé à partir d'elle : l'image ne change pas, tout ce qui se modifie pendant l'exécution vit dans le conteneur. *(chapitre 10)*
- **Index** : structure annexe qu'une base tient à jour pour retrouver des lignes sans parcourir la table entière, au prix d'espace et d'un peu d'écriture à chaque insertion. Un index unique interdit en plus les doublons. Sans index, un filtre ou une jointure lit toute la table : invisible sur dix lignes, coûteux sur un million. *(prérequis SQL et ORM)*
- **ISBN** (*International Standard Book Number*) : numéro normalisé qui identifie une édition précise d'un livre, treize chiffres depuis 2007. C'est un identifiant métier, attribué à l'extérieur, qu'on distingue d'une clé technique de base de données : le premier a un sens pour un humain, la seconde pour le moteur. *(prérequis SQL et ORM)*
- **ISO** (*International Organization for Standardization*) : organisme international de normalisation ; par extension, une norme ISO désigne un document qu'il publie. La norme ISO 8601 fixe l'écriture des dates et des heures, par exemple `2026-12-09` ou `2026-12-09T14:30:00Z`, ce qui évite l'ambiguïté entre `09/12` et `12/09` selon le pays. *(chapitre 4)*
- **JSON** (*JavaScript Object Notation*) : format texte d'échange de données défini par la RFC 8259 (*Request for Comments*), qui connaît les objets, les tableaux, les chaînes, les nombres, les booléens et `null`, et rien de plus. Une date, un montant décimal ou un fichier binaire n'y ont pas de type propre et passent par une chaîne, ce qui est un choix de contrat à écrire noir sur blanc. *(chapitre 4)*
- **Méthode** (*method*) : verbe d'une requête HTTP (*HyperText Transfer Protocol*) qui annonce l'intention : GET lit, POST crée, PUT remplace, PATCH modifie en partie, DELETE supprime. Ce que le serveur fait réellement reste son affaire : la méthode dit ce que le client demande, et cette convention partagée est ce qui rend un service prévisible. *(chapitre 2)*
- **Migration** : évolution du schéma décrite dans un script versionné, qui fait passer une base existante d'un état à un autre : ajout d'une colonne, changement de type, déplacement d'une contrainte. Elle se distingue de la création initiale du schéma, qui part d'une base vide. Ce cours n'emploie pas d'outil de migration : le schéma se crée par `python -m app.db.init`, geste explicite. *(chapitre 9)*
- **N+1** : schéma d'accès où une première requête rend N lignes, puis une requête par ligne pour lire ce qui s'y rattache, soit N+1 requêtes là où une jointure ou un chargement groupé suffirait. Le symptôme est une réponse lente qui empire avec le nombre de lignes, pas avec leur taille. *(prérequis SQL et ORM)*
- **NULL** : en SQL (*Structured Query Language*), l'absence de valeur, qui n'est ni zéro ni la chaîne vide, mais l'état d'une colonne dont la valeur est inconnue ou non renseignée. Il se teste avec `IS NULL` et non avec `= NULL`, puisque NULL n'est égal à rien, pas même à lui-même, et il fausse silencieusement un filtre `!=` en écartant les lignes concernées. *(prérequis SQL et ORM)*
- **ORM** (*Object-Relational Mapping*, correspondance objet-relationnelle) : bibliothèque qui fait correspondre classes et tables, instances et lignes, attributs et colonnes, pour écrire du Python là où il faudrait du SQL à la main. SQLAlchemy est l'ORM sur lequel SQLModel s'appuie. *(prérequis SQL et ORM)*
- **Pydantic** : bibliothèque Python qui valide et convertit des données d'après les annotations de type ; on déclare les champs et leurs types, elle refuse le reste avec un message qui dit où et pourquoi. Dans FastAPI, c'est elle qui valide les corps de requête et met les réponses en forme. *(chapitre 6)*
- **Réservation** : la seconde ressource du socle, un intervalle de temps retenu dans une salle, décrit par `debut` et `fin`, le `demandeur` et l'`effectif` attendu, et rattaché à sa salle par `salle_id`. Elle se crée par `POST /reservations`, se lit par `GET /reservations/{id}`, et s'annule par `DELETE /reservations/{id}`, qui refuse une annulation tardive ; les réservations d'une salle se listent par `GET /salles/{id}/reservations`. *(prérequis SQL et ORM)*
- **REST** (*REpresentational State Transfer*) : style d'architecture décrit par Roy Fielding dans sa thèse de 2000, où des ressources nommées par des URI (*Uniform Resource Identifier*) sont manipulées par les méthodes HTTP (*HyperText Transfer Protocol*), chaque requête portant de quoi être comprise seule, sans état conservé entre deux appels. C'est la famille dominante des services web, et celle que ce cours pratique. *(chapitre 3)*
- **Routeur** (*router*, `APIRouter`) : dans FastAPI, objet qui regroupe les routes d'un même domaine avec leur préfixe et leurs étiquettes, puis s'attache à l'application par `include_router`. Il évite d'inscrire les routes d'un projet entier dans le fichier qui crée l'application : c'est le découpage du chapitre 09. *(chapitre 9)*
- **Salle** : la première ressource du socle, une salle réservable décrite par `id`, `nom` (1 à 60 caractères) et `capacite` (1 à 500 places). Elle se liste par `GET /salles` et se crée par `POST /salles` ; ses réservations se lisent par `GET /salles/{id}/reservations`. Une réservation y renvoie par sa clé étrangère `salle_id`. *(chapitre 4)*
- **Sérialisation** (*serialization*) : passage d'un objet en mémoire à une forme transportable ou stockable, ici du texte JSON (*JavaScript Object Notation*), puis l'opération inverse, la désérialisation. En Pydantic, `model_dump()` rend un dictionnaire et `model_dump_json()` une chaîne ; sérialiser ne fait aucune requête, cela met en forme. *(chapitre 6)*
- **Session** : en SQLModel comme en SQLAlchemy, l'unité de travail qui ouvre une connexion, suit les objets chargés et valide les changements au `commit()`, ou les annule au `rollback()`. Dans FastAPI elle arrive par une dépendance et ne dure que le temps d'une requête, à ne pas confondre avec la session HTTP (*HyperText Transfer Protocol*), état conservé entre deux requêtes par un cookie. *(prérequis SQL et ORM)*
- **SQL** (*Structured Query Language*) : langage d'interrogation et de définition des bases de données relationnelles, normalisé, qui écrit ce qu'on veut lire (`SELECT`), insérer, modifier ou supprimer, ainsi que la structure des tables. Un ORM (*Object-Relational Mapping*) en produit à votre place, ce qui ne dispense pas de savoir le lire quand une requête est lente ou fausse. *(prérequis SQL et ORM)*
- **SQLAlchemy** : bibliothèque Python de correspondance objet-relationnelle, la plus répandue, sur laquelle SQLModel s'appuie : elle porte le moteur, les sessions, la construction des requêtes et la traduction des erreurs du moteur en exceptions. Ce cours la rencontre à travers SQLModel, sauf quand un message d'erreur cite son nom. *(prérequis SQL et ORM)*
- **SQLite** : moteur de base de données relationnelle embarqué, sans serveur à lancer, où une base complète tient dans un seul fichier que Python ouvre par le module `sqlite3`. C'est le confort du poste local, avec une limite assumée, un seul écrivain à la fois. *(prérequis SQL et ORM)*
- **SQLModel** : couche mince au-dessus de Pydantic et de SQLAlchemy, écrite par l'auteur de FastAPI, où une classe annotée est à la fois un modèle Pydantic et une table SQLAlchemy, `table=True` faisant la différence. Elle évite de décrire deux fois le même objet, une fois pour la base et une fois pour l'échange. *(prérequis SQL et ORM)*
- **Statut** (*status*, code de statut) : code à trois chiffres renvoyé dans chaque réponse et classé par famille : 1xx pour l'information, 2xx pour le succès, 3xx pour la redirection, 4xx pour l'erreur venue du client et 5xx pour l'erreur venue du serveur. 201 signale une création, 204 une réponse sans corps, 404 une ressource absente et 422 un corps lisible mais invalide, code emprunté à WebDAV (*Web Distributed Authoring and Versioning*). *(chapitre 7)*
- **Test de fumée** (*smoke test*) : test minimal qui vérifie que l'application démarre et que son chemin principal répond, par exemple une création réussie et une entrée refusée. Il ne mesure pas la couverture et ne prouve pas la justesse : il constate qu'un montage n'est pas cassé, avant d'aller plus loin.
- **URI** (*Uniform Resource Identifier*, identifiant de ressource uniforme) : la chaîne qui désigne une ressource : `/livres/42` vue du serveur, `http://exemple.fr/livres/42` vue du dehors. Une URL (*Uniform Resource Locator*) est le cas le plus courant, une URI qui dit en plus comment joindre la ressource. *(chapitre 2)*
- **uvicorn** : serveur HTTP (*HyperText Transfer Protocol*) asynchrone qui implémente l'interface ASGI (*Asynchronous Server Gateway Interface*), celle que FastAPI expose. C'est lui qui ouvre le port et reçoit les requêtes, en développement comme en production, lancé par `uvicorn app.main:app`, avec `--reload` pour recharger le code à chaque modification. *(chapitre 4)*
- **Volume** : stockage persistant créé et géré par Docker, monté dans un conteneur à un chemin donné, dont le contenu survit à la suppression du conteneur, contrairement à la couche inscriptible. Il est fait pour les données qu'on ne lit pas à la main, celles d'un serveur de bases par exemple ; pour un fichier SQLite de développement, le dossier de l'hôte monté est préférable, parce qu'il reste lisible à côté du code. *(chapitre 10)*

## Ressources officielles

Les liens ci-dessous sont les sources de référence du cours : les normes pour HTTP
et JSON, la documentation officielle pour les bibliothèques et les outils. Une RFC
(*Request for Comments*) est un document de spécification publié par l'IETF
(*Internet Engineering Task Force*).

### Les normes

- **RFC 9110, HTTP Semantics** : <https://www.rfc-editor.org/rfc/rfc9110.html> - la
  sémantique d'HTTP, commune à toutes ses versions : méthodes, codes de statut,
  champs, ressources et représentations. Publiée en juin 2022, elle obsolète les
  RFC 7231 à 7233 et 7235, et une partie de la 7230. (consulté le 10 décembre 2026)
- **RFC 8259, JSON Data Interchange Format** :
  <https://www.rfc-editor.org/rfc/rfc8259.html> - la grammaire de JSON, ses six
  types et ses points d'interopérabilité, décembre 2017. (consulté le 10 décembre
  2026)

### Les bibliothèques

- **FastAPI, documentation** : <https://fastapi.tiangolo.com/> - le tutoriel
  complet, la référence des paramètres et des réponses, et la documentation
  interactive qu'un service expose de lui-même. (consulté le 10 décembre 2026)
- **Pydantic, documentation** : <https://pydantic.dev/docs/validation/latest/concepts/models/> -
  les modèles, les types, les validateurs et les messages d'erreur de la version 2.
  (consulté le 10 décembre 2026)
- **SQLModel, documentation** : <https://sqlmodel.tiangolo.com/> - les modèles,
  les relations et les sessions ; la page d'accueil rappelle que SQLModel est une
  couche mince posée sur Pydantic et SQLAlchemy. (consulté le 10 décembre 2026)
- **SQLAlchemy, documentation** : <https://docs.sqlalchemy.org/en/21/> - l'ORM sous
  SQLModel : types de colonnes, relations, sessions et écriture des requêtes.
  (consulté le 10 décembre 2026)
- **Python, module sqlite3** : <https://docs.python.org/3/library/sqlite3.html> -
  l'ouverture du fichier de base, les curseurs, les transactions et l'activation
  des clés étrangères par `PRAGMA foreign_keys`. (consulté le 10 décembre 2026)

### Les tests et le client HTTP

- **pytest, documentation** : <https://docs.pytest.org/en/stable/> - la découverte
  des fichiers `test_*.py`, les assertions, les fixtures et l'exécution. (consulté
  le 10 décembre 2026)
- **HTTPX, documentation** : <https://www.python-httpx.org/> - le client HTTP
  synchrone et asynchrone, celui sur lequel s'appuie le client de test de FastAPI.
  (consulté le 10 décembre 2026)

### Les conteneurs

- **Docker, documentation** : <https://docs.docker.com/> - les images, les
  conteneurs, les volumes et l'écriture d'un Dockerfile, à consulter au chapitre
  14 en même temps que l'atelier. (consulté le 10 décembre 2026)

---

[← Chapitre précédent](10-docker-et-execution-locale.md) · [Sommaire](Readme.md)
