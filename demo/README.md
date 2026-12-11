# Démonstration du cours Python pour les API

Ce dossier contient un seul fichier de requêtes, `api.http`, organisé en sections qui
suivent l'ordre des chapitres. Il sert à deux choses : le formateur montre chaque étape
en direct, l'apprenant rejoue les mêmes appels sur son propre code et compare ce qu'il
obtient avec ce qui est annoncé.

Chaque section suppose que le code du chapitre correspondant tourne. Les routes changent
d'un chapitre à l'autre, donc on exécute une section à la fois, jamais le fichier entier.

## Lancer le serveur

Les chapitres 01 et 02 ne construisent aucune application : il n'y a rien à lancer.

### Chapitres 03 à 07

Le code tient dans un fichier `main.py`, à la racine du dossier de travail du chapitre.
Depuis ce dossier :

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install "fastapi[standard]"
uvicorn main:app --reload
```

Le serveur écoute sur `http://127.0.0.1:8000`. Un autre port se choisit avec
`--port 8001`, et il faut alors changer la variable `@baseUrl` du fichier de requêtes.

Les chapitres 04 à 07 n'ajoutent aucune dépendance : l'extra `standard` de FastAPI a déjà
posé Uvicorn et le reste. Le chapitre 03 explique ce que cet extra installe.

### Chapitre 10

Toujours un seul fichier `main.py`, mais avec une base SQLite. Une dépendance s'ajoute :

```bash
python -m pip install "fastapi[standard]" sqlmodel==0.0.50
uvicorn main:app --reload
```

La base `reservations.db` est créée au démarrage par le `lifespan`, à côté de `main.py`.
Ce chemin relatif se résout depuis le dossier où la commande est lancée, pas depuis le
fichier : lancez `uvicorn` depuis le dossier qui contient `main.py`.

### Chapitre 11

Le projet est devenu un paquet `app/`. `python-dotenv` s'ajoute, et la base se range dans
`data/app.db`. Depuis la racine du projet, celle qui contient le dossier `app/` :

```bash
pip install -r requirements-dev.txt
mkdir -p data
python -m app.db.init
uvicorn app.main:app --reload
```

`mkdir -p data` n'est pas décoratif : SQLite crée le fichier de base, jamais le dossier,
et sans lui l'initialisation s'arrête sur `unable to open database file`. `python -m
app.db.init` crée les tables une fois ; sans lui, l'application démarre et toute route qui
touche la base rend `500`.

### Repartir d'une base neuve

Les identifiants annoncés dans `api.http` supposent une base vide. Pour rejouer une
section depuis le début, arrêtez le serveur, supprimez le fichier de base
(`reservations.db` au chapitre 10, `data/app.db` au chapitre 11), puis relancez. Au
chapitre 11, relancez aussi `python -m app.db.init`.

## Ouvrir le fichier de requêtes

### VS Code

Installez l'extension `REST Client`, de l'éditeur humao (`humao.rest-client`). Ouvrez
`api.http` : un lien `Send Request` apparaît au-dessus de chaque requête, et
`Ctrl+Alt+R` envoie celle qui est sous le curseur. La réponse s'affiche dans un onglet à
droite, avec le statut, les en-têtes et le corps.

Les variables du type `@baseUrl` sont lues en tête de fichier. Le séparateur `###` ferme
une requête et ouvre la suivante.

### JetBrains (IntelliJ IDEA, PyCharm, WebStorm)

Le client HTTP est intégré, aucune extension n'est nécessaire. Ouvrez `api.http` : une
icône de flèche apparaît dans la marge, à côté de chaque requête, et un bouton `Run all
requests in file` s'affiche en haut. La syntaxe est la même, `###` compris, et les
variables `@baseUrl` sont reconnues.

Un enchaînement de requêtes se lance aussi depuis le panneau du client HTTP, en
sélectionnant plusieurs blocs.

### Sans extension

Deux appels suffisent à vérifier que le serveur répond, et tout le reste s'écrit de la
même façon. Dans un second terminal, au chapitre 10 :

```bash
# la collection : 200 et []
curl -s -i http://127.0.0.1:8000/salles

# une création : 201, location: /salles/1, et la salle avec son identifiant
curl -s -i -X POST http://127.0.0.1:8000/salles \
  -H "Content-Type: application/json" \
  -d '{"nom": "Atelier", "capacite": 8}'
```

L'option `-i` affiche le code de statut et les en-têtes avant le corps, ce qui est
précisément ce qu'on veut lire ici. Pour ne garder que le code :
`curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:8000/salles`.

### Le chemin le plus rapide, à la souris

FastAPI publie deux adresses qui ne demandent aucun fichier : `http://127.0.0.1:8000/docs`
et `http://127.0.0.1:8000/openapi.json`.

Sur `/docs`, chaque route apparaît avec son formulaire : on remplit les champs, on clique
sur `Try it out` puis `Execute`, et la réponse s'affiche avec son code. C'est le moyen le
plus court de tester une route sans écrire une ligne, et c'est aussi le plus fidèle,
puisque le formulaire est engendré par le schéma réel de l'application.

`/openapi.json` donne le même contrat en JSON, à lire plutôt qu'à cliquer : c'est ce
document que le fichier `api.http` respecte.

## Dans quel ordre faire les requêtes

Une réservation désigne une salle : la salle doit exister avant la réservation. Dans le
fichier, l'ordre est déjà le bon, section par section, et les commentaires disent ce que
chaque appel suppose.

Au chapitre 06, la séquence est : créer une salle, la relire, la remplacer, la modifier, la
supprimer, rejouer la suppression. Au chapitre 07, deux créations du même nom se suivent :
la seconde est refusée exprès, parce que la première a réussi, et c'est ce qui montre le
`409`.

Au chapitre 10, l'ordre est : lister les salles, créer la salle 1 puis la salle 2, lire la
collection d'une salle, créer une réservation, provoquer les trois refus métier, lire la
réservation, l'annuler, rejouer l'annulation. Une réservation déjà commencée ne s'annule
plus : la requête sur la plage de 2020 est là pour obtenir ce `409`.

Au chapitre 11, aucune route ne crée de salle. La table `salle` se remplit par un script
ou par `sqlite3`, et la seule route d'écriture du chapitre est `POST /reservations`.

## Ce que le fichier ne peut pas montrer

- Les chapitres 08 et 09 ne déclarent aucune route : leurs sections le disent en une
  ligne, sans requête inventée.
- Les messages d'erreur de Pydantic sont en anglais et dépendent de la version installée.
  Une sortie recopiée d'une autre installation peut différer sans que le code soit faux.
- Le chapitre 11 sort `API_PREFIX` dans l'environnement, mais sa valeur par défaut est la
  chaîne vide : les adresses restent `/salles` et `/reservations`. La dernière requête du
  fichier montre la forme préfixée, valable seulement si `API_PREFIX=/api` est posé dans
  `.env`.
