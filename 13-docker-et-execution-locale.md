[← Chapitre précédent](12-tests-de-base-pytest-testclient.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)

# 13 - Rappel Docker et exécution locale

## Objectifs

Votre API tourne sur votre poste, avec les paquets que vous avez installés un par un, dans un environnement que personne d'autre ne reproduira à l'identique. Ce chapitre fait deux choses, dans cet ordre : il installe l'API sur un fichier SQLite dont on sait où il se trouve et ce qu'il advient de lui, puis il enferme l'application dans une image Docker pour que l'environnement cesse d'être une variable. Le build multi-stage, le registre d'images et le déploiement appartiennent à un module ultérieur : il n'en est pas question ici.

À l'issue de ce chapitre, vous serez capable de :

- situer le fichier SQLite de l'application et le tenir hors du dépôt ;
- distinguer une image, un conteneur et un volume, et dire ce qui survit à quoi ;
- écrire un Dockerfile minimal et construire l'image d'une API ;
- passer la configuration par variables d'environnement et publier un port ;
- lire les journaux d'un conteneur et l'arrêter sans perdre de données.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Le fichier SQLite comme base de l'application](#13-i-le-fichier-sqlite-comme-base-de-lapplication)
- [II. Image, conteneur et volume](#13-ii-image-conteneur-et-volume)
- [III. Un Dockerfile simple pour l'API](#13-iii-un-dockerfile-simple-pour-lapi)
- [IV. Variables d'environnement et réseau local](#13-iv-variables-denvironnement-et-reseau-local)
- [V. Lire les journaux et arrêter proprement](#13-v-lire-les-journaux-et-arreter-proprement)
- [VI. Ce qui reste hors périmètre](#13-vi-ce-qui-reste-hors-perimetre)
- [Exercices](#13-exercices)

<a id="13-i-le-fichier-sqlite-comme-base-de-lapplication"></a>

## I. Le fichier SQLite comme base de l'application

SQLite n'est pas un serveur de bases de données : c'est une bibliothèque, livrée avec Python, qui lit et écrit un fichier unique. Ce choix, arrêté pour tout le module, a trois conséquences pratiques.

- Il n'y a aucun service à démarrer et aucune connexion réseau à ouvrir : la base est un fichier, que l'API ouvre en lecture-écriture.
- Ce fichier est un état, pas du code : il ne se versionne pas, il se sauvegarde.
- Son emplacement dépend du répertoire de travail du processus. C'est indifférent tant que vous lancez tout depuis la racine du projet, et cela devient un vrai sujet dès que le processus change de machine, ce qui est exactement le sujet de ce chapitre.

### A. Lire l'adresse de la base dans l'environnement

L'adresse est une variable d'environnement, avec une valeur par défaut pour le poste de développement. Le chapitre 11 a posé le principe ; voici sa forme minimale pour SQLite.

```python
import os

from sqlmodel import Session, SQLModel, create_engine

DATABASE_URL = os.environ.get("DATABASE_URL", "sqlite:///./data/app.db")

engine = create_engine(DATABASE_URL, connect_args={"check_same_thread": False})


def creer_les_tables() -> None:
    SQLModel.metadata.create_all(engine)


def get_session():
    with Session(engine) as session:
        yield session
```

Deux points de lecture.

- `sqlite:///./data/app.db` est un chemin **relatif** : le fichier est cherché depuis le répertoire courant du processus, pas depuis le dossier du fichier `database.py`. Un dossier `data/` à la racine du projet donne `./data/app.db` quand vous lancez `uvicorn` depuis cette racine.
- `check_same_thread` à `False` est l'argument documenté par FastAPI pour SQLite. Sans lui, le module `sqlite3` refuse qu'une connexion créée dans un thread soit utilisée dans un autre, ce qui arrive dès qu'une route synchrone part dans le groupe de threads de FastAPI. Cet argument n'a de sens que pour SQLite.

### B. Le dossier doit exister

SQLite ouvre le fichier ; il ne crée pas l'arborescence. Si le dossier `data/` manque, l'échec est net et vaut la peine d'être reconnu :

```text
sqlite3.OperationalError: unable to open database file
```

Ce message a deux causes possibles : le dossier parent n'existe pas, ou le chemin n'est pas accessible en écriture. Le réflexe est donc de créer `data/` avant le premier lancement, et de vérifier les droits si le dossier existe déjà.

### C. Ce qui ne va pas dans le dépôt

Trois familles de fichiers restent hors du dépôt : la base elle-même, les valeurs de configuration locales, et les environnements virtuels.

```gitignore
data/*.db
.env
.venv/
__pycache__/
.pytest_cache/
```

Le fichier `.env.example`, lui, est versionné : il documente les variables attendues, sans leur valeur.

```text
DATABASE_URL=sqlite:///./data/app.db
```

> ⚠️ Une base committée reste dans l'historique. La retirer du dernier commit ne la retire pas des commits précédents : un fichier de base n'a rien à faire dans un dépôt, même une fois.

<a id="13-ii-image-conteneur-et-volume"></a>

## II. Image, conteneur et volume

Les problèmes que Docker adresse sont d'abord des problèmes d'équipe : une version de Python différente, une bibliothèque installée chez l'un et pas chez l'autre, un système d'exploitation qui ne réagit pas pareil, un bug impossible à reproduire, un déploiement qui ne ressemble à aucune machine de développement. Un conteneur embarque le code **et** son environnement : c'est ce qui rend l'expression "ça marche chez moi" sans objet.

Trois objets, à ne pas confondre.

| Objet | Ce que c'est | Durée de vie | Où il vit |
| --- | --- | --- | --- |
| Image | un modèle figé : un système minimal, les dépendances, le code, une commande par défaut | ne change pas ; on en construit une nouvelle version | dans le magasin d'images du poste ou d'un registre |
| Conteneur | un processus lancé depuis une image, avec son système de fichiers et son réseau propres | le temps du processus ; supprimé, il ne reste rien de ce qu'il a écrit dans sa couche | en mémoire et sur disque, tant qu'il existe |
| Volume | un espace de stockage monté dans le conteneur | survit au conteneur, jusqu'à suppression explicite | dans l'espace Docker du poste, ou dans un dossier de l'hôte |

L'image est la recette imprimée, le conteneur est le plat servi : ce que vous ajoutez dans l'assiette ne modifie pas la recette, et une assiette vide ne laisse aucune trace du repas.

### A. Ce qui survit à quoi

Cette question décide de tout pour un fichier SQLite.

- Un fichier écrit dans le conteneur, sans volume, disparaît avec le conteneur. Vos données aussi.
- Un **volume nommé** survit à l'arrêt et à la suppression du conteneur, et disparaît si vous demandez explicitement sa suppression.
- Un **dossier de l'hôte monté** dans le conteneur (bind mount) n'est pas dans Docker du tout : c'est votre dossier. Il survit à tout, y compris à la suppression des volumes déclarés.

### B. Deux façons de monter un dossier

| | Dossier de l'hôte monté | Volume nommé |
| --- | --- | --- |
| Déclaration | `./data:/app/data` | `donnees:/app/data`, plus une section `volumes:` |
| Où sont les fichiers | dans votre arborescence de projet | dans l'espace Docker, à un chemin que vous ne manipulez pas |
| Pour quoi faire | voir, copier, sauvegarder un fichier de base pendant le développement | les données d'un service que personne ne lit à la main, un serveur de bases par exemple |
| Ce qu'il faut surveiller | il masque ce que l'image contenait à cet endroit | il grossit sans bruit |

Le dernier point du tableau se paie cher quand on l'ignore : monter un dossier sur `/app/data` remplace le contenu de l'image à cet endroit, il ne s'y ajoute pas.

Pour un fichier SQLite en développement, le dossier de l'hôte est le bon choix : la base reste lisible à côté du code, et une suppression de conteneur ne l'emporte pas.

### C. Ce que Docker ne fait pas

Un conteneur ne corrige aucun bug, ne remplace aucun test, n'accélère aucune requête lente, et ne protège aucun secret écrit dans une image. Il fige un environnement. C'est déjà beaucoup, et c'est tout.

<a id="13-iii-un-dockerfile-simple-pour-lapi"></a>

## III. Un Dockerfile simple pour l'API

Un Dockerfile est un script de construction : chaque instruction produit une couche, et Docker réutilise les couches inchangées d'une construction à l'autre.

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

RUN mkdir -p /app/data

COPY requirements.txt requirements-dev.txt ./
RUN pip install --no-cache-dir -r requirements-dev.txt -r requirements.txt

COPY app ./app
COPY tests ./tests

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

| Instruction | Rôle |
| --- | --- |
| `FROM` | l'image de départ, ici une image Python officielle allégée |
| `ENV` | des variables d'environnement valables pendant la construction et à l'exécution |
| `WORKDIR` | le répertoire de travail dans le conteneur, donc le point d'ancrage des chemins relatifs |
| `COPY` | copie des fichiers du projet dans l'image |
| `RUN` | exécution d'une commande pendant la construction, ici l'installation des dépendances |
| `EXPOSE` | déclaration du port que l'application écoute, à titre documentaire |
| `CMD` | la commande lancée au démarrage du conteneur |

L'image installe `requirements-dev.txt`, donc les outils de développement en plus des dépendances de l'application : c'est une image de travail, faite pour construire, lancer et tester. C'est ce qui permet à l'atelier d'y exécuter les tests, et le chapitre 12 le dit dans ces termes. Une image de production, qui n'embarquerait ni pytest ni httpx, n'est pas l'objet de ce chapitre.

La ligne `RUN mkdir -p /app/data` applique la section I : SQLite ne crée pas les dossiers, et celui de la base n'est pas dans l'image puisque `.dockerignore` exclut `data`. Sans elle, le premier accès à la base échoue sur `unable to open database file`, le message vu plus haut. Les tables, elles, ne se créent pas au démarrage : depuis le chapitre 11, `create_all` vit dans `app/db/init.py` et s'appelle par `python -m app.db.init`, en local comme dans le conteneur. L'atelier de la fin du chapitre le lance avant le premier appel.

Les chemins `app` et `tests` sont ceux du projet de ce module ; si votre arborescence diffère, ce sont les deux lignes `COPY` qu'il faut adapter, pas le reste.

### A. L'ordre des instructions n'est pas cosmétique

Les deux fichiers de dépendances sont copiés, puis installés, **avant** la copie du code. Ce n'est pas une manie : tant qu'ils ne changent pas, Docker réutilise la couche d'installation. Copier tout le projet d'abord ferait réinstaller toutes les dépendances à chaque correction d'une virgule dans le code.

Les deux variables `ENV` ont chacune une raison précise. `PYTHONDONTWRITEBYTECODE` évite de semer des fichiers `.pyc` dans une image qui n'en a pas besoin. `PYTHONUNBUFFERED` empêche Python de retenir sa sortie standard quand elle n'est pas un terminal : sans elle, les messages de l'application arrivent en retard, ou pas du tout avant l'arrêt. La section V en dépend directement.

### B. Écouter sur 0.0.0.0

Par défaut, uvicorn écoute sur `127.0.0.1`, la boucle locale. Dans un conteneur, la boucle locale est celle du conteneur : un serveur qui y est attaché refuse tout ce qui vient d'ailleurs, y compris du poste, et cela même si le port est publié. `--host 0.0.0.0` attache le serveur à toutes les interfaces du conteneur, ce qui rend la publication utile.

Contrôle immédiat dans les journaux : si la ligne de démarrage d'uvicorn affiche `127.0.0.1`, la publication du port ne joindra rien.

### C. EXPOSE n'ouvre rien

`EXPOSE 8000` ne publie pas le port. L'instruction documente le port que l'application écoute, à l'intention de la personne qui construira ou lancera l'image. Seule la publication, `-p` en ligne de commande ou `ports:` dans un fichier Compose, rend le port joignable depuis l'hôte. Un oubli de publication ne produit aucune erreur : la requête n'arrive simplement jamais.

### D. Exclure ce qui n'a rien à faire dans l'image

Le contexte de construction est envoyé au démon Docker, puis filtré par `.dockerignore`. On y met ce qui est lourd, local ou sensible.

```text
.git
.venv
__pycache__
*.pyc
.pytest_cache
.env
data
```

`tests` n'y figure pas : l'atelier exécute les tests dans le conteneur, ils doivent donc être dans l'image.

### E. Construire et lancer

```bash
docker build -t reservation-api:0.1 .
docker run --rm -p 8000:8000 reservation-api:0.1
```

Le point final de `docker build` est le contexte : le dossier envoyé au démon, `.dockerignore` appliqué. `-t` donne un nom et une étiquette à l'image. `-p 8000:8000` publie le port, sous la forme `hôte:conteneur`. `--rm` supprime le conteneur à son arrêt, ce qui évite d'accumuler des conteneurs morts pendant les essais.

> 💡 Si Docker n'est pas disponible sur votre poste : `docker version` échoue, ou `docker run --rm hello-world` ne rend rien. Le chapitre reste faisable. L'API s'exécute alors dans un environnement virtuel classique, avec `uvicorn app.main:app --reload --port 8000` et les tests par `python -m pytest`, et les livrables attendus sont les mêmes, sans l'image. Les sections I, IV et V gardent tout leur sens : le fichier SQLite est toujours un fichier, la configuration passe toujours par l'environnement, les journaux sont ceux du terminal.

<a id="13-iv-variables-denvironnement-et-reseau-local"></a>

## IV. Variables d'environnement et réseau local

Une image contient du code et des dépendances ; elle ne contient pas la configuration. C'est ce qui permet de lancer la même image en développement, en recette et en production, avec des valeurs différentes.

### A. Trois façons de passer une variable

```bash
docker run --rm -p 8000:8000 -e DATABASE_URL=sqlite:///./data/app.db reservation-api:0.1
docker run --rm -p 8000:8000 --env-file .env reservation-api:0.1
```

La première passe une variable à la main, la seconde lit un fichier de lignes `CLE=valeur`. La troisième, celle de l'atelier, déclare les variables dans le fichier Compose.

Deux règles, sans exception.

- Le fichier d'environnement local ne se versionne pas. Le modèle, si.
- Un secret écrit dans un Dockerfile reste dans la couche, définitivement, même si une instruction ultérieure supprime le fichier. Une valeur passée à l'exécution, elle, n'est pas dans l'image.

### B. Un fichier Compose pour un seul service

Docker Compose décrit plusieurs conteneurs dans un seul fichier, avec leurs ports, leurs volumes et leurs variables. Un seul service suffit ici, puisque SQLite n'est pas un service.

```yaml
services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: "sqlite:///./data/app.db"
    volumes:
      - ./data:/app/data
```

- `build: .` construit l'image depuis le Dockerfile du dossier courant, au lieu de partir d'une image toute faite.
- `ports` publie `8000` sur le poste vers `8000` dans le conteneur.
- `environment` fixe la configuration. La valeur reste la même que sur le poste, mais elle est maintenant résolue depuis `/app`, le répertoire de travail posé par le Dockerfile : le fichier atterrit dans `/app/data/app.db`.
- `volumes` monte le dossier `data/` du projet sur `/app/data`. C'est ce montage, et lui seul, qui fait survivre la base à la suppression du conteneur.

La clé `version:`, longtemps présente en tête de ces fichiers, est obsolète : Compose l'ignore et affiche un avertissement. Elle n'a plus lieu d'être.

### C. Deux réseaux qui n'en sont pas un

Dans un conteneur, `localhost` désigne le conteneur lui-même, pas le poste qui l'héberge. C'est la source de la confusion la plus fréquente : une API qui interroge `localhost:5432` depuis son conteneur cherche un serveur de bases **dans son propre conteneur**, où il n'y en a pas.

- Depuis le poste vers le conteneur, on passe par le port publié : `http://localhost:8000`.
- Entre deux services d'un même fichier Compose, on passe par le nom du service, que Docker résout en adresse interne.
- Pour SQLite, la question ne se pose pas : il n'y a aucun échange réseau, seulement un fichier partagé par un montage.

Le jour où la base deviendra un serveur, il faudra un second service et le nom de ce service comme hôte. C'est un autre module.

<a id="13-v-lire-les-journaux-et-arreter-proprement"></a>

## V. Lire les journaux et arrêter proprement

### A. Où vont les messages

Tout ce que l'application écrit sur sa sortie standard et sa sortie d'erreur est capturé par Docker. `print`, `logging` et les messages d'uvicorn atterrissent au même endroit : dans les journaux du conteneur. Il n'y a pas de terminal à regarder dans un conteneur ; les journaux le remplacent.

```bash
docker compose logs api
docker compose logs --tail 50 api
docker compose logs -f api
```

La première commande rend l'historique, la deuxième le limite aux cinquante dernières lignes, la troisième suit en continu jusqu'à interruption. C'est là qu'on lit la ligne de démarrage d'uvicorn, les erreurs de la base (dossier absent, fichier verrouillé) et les traces d'exception au démarrage, qui sont les trois choses à vérifier quand un conteneur tourne mais ne répond pas.

### B. Arrêter sans rien casser

```bash
docker compose stop
docker compose down
docker compose down -v
```

- `stop` arrête les conteneurs, qui restent là.
- `down` arrête puis supprime les conteneurs et le réseau du projet. Les images restent.
- `down -v` supprime en plus les volumes nommés déclarés dans le fichier et les volumes anonymes attachés aux conteneurs. Un dossier de l'hôte monté, lui, n'est pas un volume : il n'est pas touché. C'est pourquoi la base SQLite de l'atelier survit à cette commande.

À l'arrêt, Docker envoie un signal d'arrêt (SIGTERM) au processus principal du conteneur et laisse un délai de grâce, dix secondes par défaut, avant de le tuer. Un serveur qui traite une requête longue a donc le temps de finir, à condition d'écouter ce signal, ce que fait uvicorn. Un conteneur arrêté par ce signal rend un code de sortie 143.

### C. Lancer une commande ponctuelle

```bash
docker compose run --rm api python -m pytest
```

`run` démarre un conteneur neuf à partir du même service, y exécute une commande, puis le supprime grâce à `--rm`. C'est la façon de lancer les tests dans l'environnement de l'image plutôt que dans celui du poste : mêmes dépendances, même système, même résultat, puisque l'image installe `requirements-dev.txt` (section III).

<a id="13-vi-ce-qui-reste-hors-perimetre"></a>

## VI. Ce qui reste hors périmètre

L'image construite ici est une image de développement, qui installe `requirements-dev.txt`, et plusieurs sujets qui comptent en production en sont absents par décision, pas par oubli.

- **Le build multi-stage** : construire les dépendances dans une étape, puis ne copier que le nécessaire dans une image finale plus petite.
- **L'image de production** : plusieurs processus de serveur, un utilisateur non privilégié, une commande sans rechargement automatique.
- **Le registre et les étiquettes** : publier l'image, la versionner, la retrouver.
- **L'intégration continue** : construire l'image et lancer les tests à chaque envoi de code.
- **Les stratégies de redémarrage et les tests de santé** : ce qui décide si un conteneur mort est relancé.
- **Le reverse proxy et les certificats** : terminer le chiffrement TLS (Transport Layer Security) devant l'API.
- **La gestion de secrets** : ne pas les mettre dans des variables d'environnement en clair.
- **Le serveur de bases de données et l'orchestration de plusieurs services** : un service par composant, un réseau entre eux.

Ces sujets arrivent dans le module de qualité et d'intégration continue pour les deux premiers, dans le module de sécurité logicielle pour les secrets et la surface d'exposition. Ce chapitre vous laisse une image qui construit, qui se lance, qui écrit ses journaux et qu'on arrête sans perdre la base.

<a id="13-exercices"></a>

## Exercices

### Exercice 27 - Faire tourner l'API sur un fichier SQLite (durée ~20 min)

Vous partez de l'API du chapitre 12, dont la racine contient `app/`, `tests/` et `requirements.txt`. Vous travaillez sans Docker, sur le poste.

1. Créez le dossier `data/` à la racine du projet, puis ajoutez au `.gitignore` le fichier de base `data/*.db`, le fichier `.env` et le dossier `.venv/`.
2. Initialisez les tables avec `python -m app.db.init`, lancez l'API avec `uvicorn app.main:app --port 8000`, créez une ressource depuis `/docs`, puis arrêtez le serveur avec `Ctrl+C`.
3. Vérifiez la présence du fichier `data/app.db` et sa taille.
4. Renommez `data/` en `data-sauve/`, relancez l'API, lisez le message d'erreur. Remettez `data/` en place.
5. Répondez en trois lignes : parmi le code, le fichier de base et l'environnement virtuel, lesquels se versionnent ?

Cochez ce que vous avez fait avant de regarder le corrigé :

- [ ] le dossier `data/` existe et le `.gitignore` le protège
- [ ] `python -m app.db.init` a créé les tables avant le premier appel
- [ ] l'API a répondu depuis `/docs`
- [ ] le fichier de base est retrouvé après l'arrêt du serveur
- [ ] le message d'erreur du dossier absent a été lu et sa cause comprise

<details>
<summary>Corrigé - Exercice 27</summary>

1. Le dossier `data/` est créé à la main, une fois. SQLite ne crée pas l'arborescence : il ouvre un fichier.
2. `python -m app.db.init` crée les tables : sans lui, la route de création rend `500` sur `no such table: reservation`, puisque rien ne crée le schéma au démarrage (chapitre 11). Le lancement se fait ensuite depuis la racine du projet, ce qui rend `./data/app.db` valide, et une requête de création depuis `/docs` écrit une ligne, donc une page dans le fichier.
3. Le fichier existe et pèse quelques kilooctets. Sa taille n'est pas un indicateur fiable de son contenu : SQLite écrit par pages, et un fichier de quelques kilooctets peut ne contenir qu'une ligne.
4. Le message est celui de la section I :

```text
sqlite3.OperationalError: unable to open database file
```

Le fichier n'est pas en cause, c'est son dossier. L'erreur remonte au premier accès à la base, que ce soit `python -m app.db.init` ou une requête ; la cause est la même. Une fois `data-sauve/` renommé en `data/`, le serveur redémarre et les données sont là : elles n'ont jamais quitté le fichier.

5. Le code se versionne, le fichier de base non, l'environnement virtuel non. Le fichier de base est un état local, et un état local committé est un état qu'on ne sait plus distinguer d'une donnée de référence. L'environnement virtuel, lui, se reconstruit depuis `requirements.txt` : le versionner revient à committer une machine.

</details>

### Exercice 28 - Construire l'image et exécuter l'API en conteneur (durée ~70 min)

Atelier. Vous produisez l'image de l'API de l'exercice 27 et vous l'exécutez dans un conteneur, avec la base sur un montage.

Livrables attendus, à la racine du projet :

- un fichier `Dockerfile` ;
- un fichier `.dockerignore` ;
- un fichier `docker-compose.yml` ;
- une section de lancement ajoutée au `README.md` : les commandes, dans l'ordre, et le port.

Contraintes, à respecter telles quelles.

- image de base `python:3.12-slim` ;
- image nommée `reservation-api:0.1` ;
- service nommé `api`, port publié `8000` sur `8000` ;
- base SQLite écrite dans `/app/data/app.db` dans le conteneur, montée depuis le dossier `data/` du projet ;
- configuration par la variable `DATABASE_URL` dans le fichier Compose, jamais dans le Dockerfile ;
- l'image contient `app/` et `tests/`.

Déroulé.

1. Écrivez le `.dockerignore` et le `Dockerfile`, puis construisez l'image.
2. Lancez le conteneur seul, vérifiez que `/docs` répond, arrêtez-le. Constatez ce que devient la base.
3. Passez au fichier Compose. Initialisez les tables une fois avec `docker compose run --rm api python -m app.db.init`, puis lancez le service, créez une ressource, et vérifiez que la base survit à un `down` suivi d'un `up`.
4. Lisez les journaux du service et repérez la ligne de démarrage d'uvicorn : l'adresse d'écoute doit être `0.0.0.0`.
5. Exécutez les deux tests de fumée du chapitre 12 dans le conteneur.
6. Arrêtez et nettoyez, sans supprimer le dossier `data/`.

Repli si Docker est indisponible : exécutez les étapes 2 et 5 dans un environnement virtuel, produisez quand même le `Dockerfile`, le `.dockerignore`, le fichier Compose et la section du `README.md`, et notez dans ce `README.md` la commande qui aurait été lancée. Le livrable est le même, l'exécution diffère.

Cochez au fur et à mesure :

- [ ] l'image se construit sans erreur
- [ ] `/docs` répond sur `http://localhost:8000`
- [ ] `docker compose run --rm api python -m app.db.init` a créé les tables avant la première création
- [ ] la base créée dans le conteneur réapparaît après un `down` puis un `up`
- [ ] la ligne de démarrage affiche `0.0.0.0`
- [ ] les deux tests passent dans le conteneur, ou dans l'environnement virtuel en repli
- [ ] le dossier `data/` est toujours là après le nettoyage

<details>
<summary>Corrigé - Exercice 28</summary>

**1. Le `.dockerignore`.** Il exclut ce qui est lourd, local ou sensible, et garde `tests` puisque l'étape 5 s'exécute dans le conteneur.

```text
.git
.venv
__pycache__
*.pyc
.pytest_cache
.env
data
```

`data` est exclu : la base entre par le montage, pas par l'image. Une base copiée dans l'image serait de toute façon masquée par le montage au même endroit.

**2. Le `Dockerfile`.** Les dépendances avant le code, pour que la couche d'installation soit réutilisée tant que `requirements.txt` ne change pas.

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

RUN mkdir -p /app/data

COPY requirements.txt requirements-dev.txt ./
RUN pip install --no-cache-dir -r requirements-dev.txt -r requirements.txt

COPY app ./app
COPY tests ./tests

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Construction et lancement seul :

```bash
docker build -t reservation-api:0.1 .
docker run --rm -p 8000:8000 -e DATABASE_URL=sqlite:///./data/app.db reservation-api:0.1
```

À ce stade, la base s'écrit dans `/app/data/app.db`, dans la couche du conteneur. Au `Ctrl+C`, le conteneur est supprimé par `--rm` et la base avec lui : c'est le comportement attendu d'un conteneur sans volume, et c'est précisément ce que l'étape 3 corrige. Une création depuis `/docs` échouerait de toute façon ici : les tables ne sont pas créées, faute d'initialisation (chapitre 11). C'est l'étape 3 qui la pose.

**3. Le fichier Compose.** Un seul service, un montage, une variable.

```yaml
services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: "sqlite:///./data/app.db"
    volumes:
      - ./data:/app/data
```

```bash
docker compose run --rm api python -m app.db.init
docker compose up --build
```

Les données créées avant le `down` réapparaissent après le `up` : elles sont dans `data/`, sur le poste, pas dans le conteneur. `down` supprime les conteneurs et le réseau, pas le dossier monté.

L'initialisation passe avant la première création : `docker compose run --rm api python -m app.db.init` démarre un conteneur jetable sur le même service, avec le même montage, y crée les tables, puis le supprime. Sans elle, la première création rendrait `500` sur `no such table: reservation` : le fichier de base existerait, ses tables non.

**4. Les journaux.**

```bash
docker compose logs api
```

La ligne de démarrage doit annoncer une écoute sur `0.0.0.0:8000`. Si elle annonce `127.0.0.1`, le serveur n'accepte que la boucle locale du conteneur et rien n'arrivera depuis le poste, malgré la publication du port. La correction est dans le `CMD`, pas dans le fichier Compose.

**5. Les tests dans le conteneur.**

```bash
docker compose run --rm api python -m pytest
```

Cette commande démarre un conteneur neuf sur le même service, y lance `python -m pytest`, puis le supprime. Les deux tests de fumée du chapitre 12 s'exécutent dans l'environnement de l'image, pas dans celui du poste : c'est le seul moyen de savoir que l'image est réellement utilisable. L'image installe `requirements-dev.txt`, pytest et httpx compris, donc les tests y trouvent leurs outils comme l'application trouve ses dépendances.

En repli, sans Docker :

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements-dev.txt
python -m app.db.init
python -m pytest
```

**6. Nettoyage.**

```bash
docker compose down
```

Le dossier `data/` est intact, et c'est vérifiable par `ls data/`. Pour tout effacer, `docker compose down -v` supprimerait les volumes nommés du fichier Compose ; ici il n'y en a pas, et un dossier monté n'en est pas un. Ajouter `-v` ne détruirait donc pas la base, mais ne pas le faire reste la bonne habitude tant qu'on n'a pas relu le fichier.

**Ce que le correcteur regarde.** L'ordre des instructions du Dockerfile, la présence de `--host 0.0.0.0`, l'absence de valeur de configuration en dur dans le Dockerfile, la présence du montage, et un `README.md` qui permet à quelqu'un d'autre de relancer l'ensemble sans vous demander.

</details>

---

[← Chapitre précédent](12-tests-de-base-pytest-testclient.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)
