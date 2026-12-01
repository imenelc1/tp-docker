# TP Docker n° 4 --- Réponses aux questions

## Exercice 1 --- Découverte de Docker

### Q1. Décrire les étapes réalisées par Docker lors de l'exécution de `docker run hello-world`.

Docker réalise quatre étapes :

1.  Le client Docker contacte le Docker Daemon.
2.  Le Docker Daemon télécharge l'image `hello-world` depuis Docker Hub
    si elle n'est pas déjà disponible localement.
3.  Le Docker Daemon crée un conteneur à partir de cette image et
    exécute le programme qu'elle contient.
4.  Le Docker Daemon transmet le résultat au client Docker, qui
    l'affiche dans le terminal.

### Q2. Quel est le rôle des options `-i` et `-t` ?

-   `-i` (*interactive*) permet de garder l'entrée standard (STDIN)
    ouverte afin de pouvoir interagir avec le conteneur.
-   `-t` (*TTY*) permet d'allouer un pseudo-terminal pour disposer d'un
    shell interactif.

### Q3. Pourquoi le conteneur Alpine s'arrête-t-il lorsque l'on exécute `exit` ?

Le shell `sh` est le processus principal du conteneur. Lorsque
l'utilisateur exécute `exit`, ce processus se termine, ce qui entraîne
l'arrêt du conteneur.

### Q4. Les modifications effectuées dans un conteneur sont-elles conservées après son arrêt ?

Oui. L'arrêt du conteneur ne supprime pas sa couche inscriptible. Les
modifications sont conservées tant que le conteneur n'est pas supprimé.

### Q5. Les modifications sont-elles conservées après la suppression puis la recréation du conteneur ?

Non. On en conclut que les modifications effectuées dans la couche
inscriptible d'un conteneur disparaissent lorsque celui-ci est supprimé.

### Q6. Quel est le rôle de l'option `--rm` ?

Elle permet de supprimer automatiquement un conteneur lorsqu'il
s'arrête.

### Q7. Identifier l'adresse IP et les ports du conteneur Nginx.

-   Adresse IP du conteneur : `172.17.0.2`.
-   Port du conteneur : `80`.
-   Port de la machine hôte : `8080`.
-   Le mapping est donc `8080:80`.

### Q8. Quelle est la différence entre `docker run` et `docker exec` ?

-   `docker run` permet de créer et de démarrer un nouveau conteneur à
    partir d'une image.
-   `docker exec` permet d'exécuter une commande dans un conteneur déjà
    en cours d'exécution, sans en créer un nouveau.

### Q9. Le fichier HTML modifié dans le conteneur Nginx est-il conservé après sa suppression ?

Non. Le fichier était enregistré dans la couche inscriptible du
conteneur. Lorsque celui-ci est supprimé, cette couche est également
supprimée.

### Q10. Pourquoi le programme Python provoque-t-il une erreur `EOFError` sans l'option `-i` ?

Le programme utilise la fonction `input()` pour demander des
informations à l'utilisateur. Sans l'option `-i`, l'entrée standard
(STDIN) n'est pas maintenue ouverte, ce qui empêche la lecture des
saisies et provoque une erreur `EOFError`. L'option `-t` permet
d'allouer un terminal interactif.

### Q11. Quelle est la différence entre une image et un conteneur Docker ?

-   Une image Docker est un modèle contenant les instructions, les
    fichiers et les dépendances nécessaires à l'exécution d'une
    application. Elle sert de base à la création des conteneurs.
-   Un conteneur est une instance créée à partir d'une image. Il possède
    une couche inscriptible permettant de stocker les modifications
    effectuées pendant son exécution.

------------------------------------------------------------------------

## Exercice 2 --- Volumes et persistance des données

### Q1. Pourquoi le fichier a-t-il disparu après la suppression du conteneur ?

Le fichier était enregistré dans la couche inscriptible du conteneur.
Lorsqu'on supprime le conteneur, cette couche est supprimée avec lui.

### Q2. Les données du volume nommé `mes-donnees` sont-elles conservées après la suppression du conteneur ?

Oui, car le volume nommé `mes-donnees` conserve les données
indépendamment du cycle de vie des conteneurs. La suppression d'un
conteneur ne supprime donc pas le volume.

### Q3. Donner un exemple d'utilisation d'un volume partagé entre deux conteneurs.

Une application peut être composée de deux conteneurs :

-   Un conteneur reçoit et stocke les fichiers envoyés par les
    utilisateurs.
-   Un deuxième conteneur traite ces fichiers.

Les deux conteneurs utilisent le même volume Docker pour accéder aux
mêmes données.

### Q4. La modification du fichier HTML sur la machine hôte est-elle visible dans le conteneur ?

Oui, la modification est visible. Cela s'explique par le bind mount, qui
permet au conteneur d'accéder directement au dossier de la machine hôte.
Les modifications effectuées sur le fichier HTML depuis Ubuntu, mon
système d'exploitation, sont donc automatiquement visibles dans le
conteneur.

### Q5. Pourquoi l'écriture dans le dossier partagé échoue-t-elle ?

L'écriture échoue parce que le bind mount a été configuré avec l'option
`:ro` (*read-only*), qui signifie « lecture seule ». Le conteneur peut
consulter les fichiers du dossier partagé, mais il ne peut ni les
modifier ni en créer de nouveaux.

### Q6. Quelle est la différence entre un volume nommé et un bind mount ?

-   Un volume nommé est créé et géré par Docker. Il est principalement
    utilisé pour conserver les données des conteneurs, même après leur
    suppression.
-   Un bind mount permet de partager directement un dossier ou un
    fichier de la machine hôte avec un conteneur. Il est notamment
    utilisé pendant le développement pour que les modifications
    effectuées sur les fichiers de l'hôte soient visibles immédiatement
    dans le conteneur.

### Q7. Les données PostgreSQL sont-elles conservées après la suppression et la recréation du conteneur ?

Oui. Le volume nommé `pgdata` conserve les fichiers de la base de
données indépendamment du conteneur. Lors de la recréation du conteneur,
le même volume est monté dans `/var/lib/postgresql/data`, ce qui permet
à PostgreSQL de retrouver les données précédemment enregistrées.

### Q8. Où se trouve le point de montage du volume `pgdata` sur la machine hôte ?

Le point de montage est :

``` text
/var/lib/docker/volumes/pgdata/_data
```

------------------------------------------------------------------------

## Exercice 3 --- Réseaux Docker

### Q1. Présenter les trois réseaux Docker principaux.

-   **bridge** : réseau virtuel par défaut qui permet aux conteneurs de
    communiquer entre eux et d'accéder au réseau extérieur.
-   **host** : permet au conteneur de partager directement la pile
    réseau de la machine hôte.
-   **none** : désactive la connectivité réseau du conteneur, à
    l'exception de l'interface loopback.

### Q2. Pourquoi le ping par adresse IP fonctionne-t-il sur le réseau `bridge` par défaut, contrairement au ping par nom ?

Sur le réseau `bridge` par défaut, les conteneurs peuvent communiquer en
utilisant leurs adresses IP, mais la résolution automatique des noms de
conteneurs n'est pas activée. C'est pourquoi le ping par adresse IP
fonctionne, contrairement au ping par nom.

### Q3. Pourquoi le ping par nom fonctionne-t-il sur un réseau personnalisé ?

Le ping par nom fonctionne sur un réseau personnalisé parce que Docker
fournit un système DNS intégré qui permet de résoudre automatiquement
les noms des conteneurs en adresses IP. Contrairement au réseau `bridge`
par défaut, les conteneurs peuvent donc communiquer directement en
utilisant leurs noms.

### Q4. Pourquoi la communication entre deux conteneurs fonctionne-t-elle sans publier de port ?

La communication fonctionne même sans publier de port, car les deux
conteneurs appartiennent au même réseau Docker `tp-net`. Ils peuvent
communiquer directement en utilisant le nom du conteneur et son port
interne (`80`).

### Q5. Peut-on accéder à Nginx depuis le navigateur de la machine hôte sans publier de port ?

Non, car aucun port du conteneur n'a été publié. Le serveur Nginx
fonctionne uniquement à l'intérieur du réseau Docker `tp-net` et reste
accessible aux autres conteneurs de ce réseau.

### Q6. Quelle est la différence entre l'accès par nom de conteneur et l'accès par port publié ?

-   L'accès par nom de conteneur (`http://web`) permet aux conteneurs
    appartenant au même réseau Docker personnalisé de communiquer entre
    eux grâce au DNS intégré de Docker.
-   L'accès par port publié (`http://localhost:8082`) permet à la
    machine hôte d'accéder au service du conteneur.

### Q7. Quel est l'intérêt de l'isolation des réseaux Docker ?

L'isolation des réseaux permet de séparer les différents services d'une
application afin de limiter les communications entre les conteneurs.
Elle améliore la sécurité en empêchant les conteneurs d'accéder aux
services auxquels ils ne devraient pas avoir accès. Seuls les conteneurs
qui doivent communiquer sont connectés au même réseau.

------------------------------------------------------------------------

## Exercice 4 --- Docker Compose et application multi-services

### Q1. Pourquoi copier `requirements.txt` avant le code de l'application dans le Dockerfile ?

On copie d'abord `requirements.txt` pour profiter du système de cache de
Docker. Ainsi, si le code de l'application change mais que les
dépendances restent identiques, Docker peut réutiliser la couche
d'installation des bibliothèques sans les réinstaller. Cela accélère la
reconstruction de l'image.

### Q2. Le compteur Redis conserve-t-il sa valeur après `docker compose down` puis `docker compose up` ?

Le compteur doit conserver sa valeur après `down` puis `up`, car le
volume nommé est conservé.

### Q3. Que se passe-t-il après `docker compose down -v` ?

Après `down -v`, le compteur repart de zéro, car le volume contenant les
données Redis est supprimé.

### Q4. Comment les conteneurs Flask et Redis communiquent-ils ?

Docker Compose crée automatiquement un réseau dédié au projet, appelé
`ex4_default`. Les conteneurs Flask et Redis sont connectés à ce réseau.
Grâce au DNS interne de Docker, Flask peut accéder à Redis en utilisant
son nom de service (`redis`) au lieu de son adresse IP. Cette
configuration facilite la communication entre les services sans avoir
besoin de connaître leurs adresses IP.

### Q5. Pourquoi la commande `docker compose up -d --scale web=2` peut-elle provoquer un conflit ?

La commande `docker compose up -d --scale web=2` permet de demander deux
instances du service `web`. Cependant, notre configuration utilise un
port hôte fixe (`5000:5000`). Les deux instances ne peuvent donc pas
utiliser simultanément le même port sur la machine hôte. Le démarrage de
la deuxième instance échoue à cause d'un conflit de port.

------------------------------------------------------------------------

## Exercice 5 --- Projet de synthèse : API de tâches multi-services

### Q1. Pourquoi seul le proxy expose-t-il un port sur la machine hôte ?

Pour centraliser les accès à l'application. Le proxy Nginx constitue le
point d'entrée, tandis que l'API et la base de données restent
accessibles uniquement sur les réseaux internes.

### Q2. Pourquoi utiliser `condition: service_healthy` au lieu d'un simple `depends_on` ?

Un simple `depends_on` garantit l'ordre de démarrage des conteneurs,
mais pas que PostgreSQL soit prêt à accepter les connexions.
`service_healthy` attend que le healthcheck confirme que la base est
opérationnelle.

### Q3. Que se passe-t-il avec les données après `down` et `down -v` ?

-   **`down`** : les données persistent grâce au volume nommé `pgdata`.
-   **`down -v`** : le volume est supprimé, donc les données ajoutées
    disparaissent. Les données initiales sont recréées grâce à
    `init.sql`.

### Q4. Expliquer les résultats des tests d'isolation des réseaux.

-   Depuis `frontend`, l'API est accessible car elle appartient à ce
    réseau.
-   Depuis `frontend`, PostgreSQL est inaccessible car il appartient
    uniquement à `backend`.
-   Depuis `backend`, le proxy est inaccessible car il appartient
    uniquement à `frontend`.

### Q5. Pourquoi Adminer utilise-t-il `db` comme serveur et non `localhost` ?

Parce que `db` est le nom du service PostgreSQL résolu automatiquement
par le DNS interne de Docker Compose. `localhost` désignerait le
conteneur Adminer lui-même.

### Q6. Que se passe-t-il lorsque PostgreSQL est arrêté ?

L'API tente trois connexions à la base de données. Si elles échouent,
elle retourne une réponse HTTP `503` indiquant que la base de données
est indisponible. Après le redémarrage de PostgreSQL, les requêtes
peuvent fonctionner à nouveau.

### Q7. Pourquoi utiliser un fichier `.env` ?

Il permet de séparer les informations de configuration et les
identifiants du fichier Compose. Il facilite la modification des
paramètres sans toucher à la configuration des services. Il ne faut pas
publier `.env` sur GitHub.

------------------------------------------------------------------------

## Bonus --- Améliorations de sécurité et de supervision

Trois améliorations ont été ajoutées au projet de synthèse :

1.  **`.dockerignore`** : exclut du contexte de construction les
    fichiers inutiles, comme les environnements virtuels, les fichiers
    temporaires et les secrets.
2.  **Utilisateur non root** : l'API s'exécute avec un utilisateur dédié
    (`appuser`) plutôt qu'avec les privilèges root, ce qui améliore la
    sécurité du conteneur.
3.  **Healthcheck de l'API** : Docker vérifie périodiquement l'état de
    l'API en interrogeant son endpoint `/health`. Le conteneur est
    marqué `healthy` si le contrôle réussit.
