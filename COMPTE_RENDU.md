# Compte rendu — TP N° 4 : Docker

## Exercice 1 — Docker simple et interaction

### Partie A — Vérification de l'installation

- **Client Docker** : `Docker version 29.10.1, build c48360f`
- **Serveur Docker** : `29.2.1`

**Q1.** Le client Docker contacte le daemon Docker. Il télécharge l'image `hello-world` depuis Docker Hub, crée un conteneur à partir de cette image et exécute son programme, puis il affiche la sortie (output) dans le terminal.

---

### Partie B — Shell interactif dans un conteneur

**Q2.** `-i` (*interactive*) garde l'entrée standard (`stdin`) ouverte, ce qui permet de taper des commandes. `-t` (*tty*) alloue un pseudo-terminal, ce qui donne un prompt et un affichage correct. Les deux ensemble donnent un shell utilisable.

**Q3.** Un conteneur vit tant que son processus principal tourne. Dans le `ps`, le PID 1 est `sh`. Quand on fait `exit`, `sh` se termine, donc le conteneur s'arrête.

**Q4.** Oui, le fichier `/fichier-test` existe toujours. Le conteneur a seulement été arrêté, pas supprimé, donc sa couche d'écriture est conservée.

**Q5.** Non, le fichier n'existe plus. `docker rm` supprime le conteneur et sa couche d'écriture. Conclusion : le système de fichiers d'un conteneur est lié à la vie du conteneur.

**Q6.** `--rm` supprime automatiquement le conteneur dès qu'il s'arrête. Après `exit`, `docker ps -a` ne le montre plus.

---

### Partie C — Conteneur en arrière-plan : un serveur web

**Q7.** D'après `docker inspect web` :
- **Adresse IP** : `172.17.0.2` (sur le réseau `bridge` par défaut)
- **Mapping de ports** : `80/tcp` → `0.0.0.0:8080` (et `:::8080`), soit le port `8080` de l'hôte redirigé vers le port `80` du conteneur.

**Q8.** `docker run` crée et démarre un **nouveau** conteneur à partir d'une image, tandis que `docker exec` exécute une commande supplémentaire dans un conteneur **déjà en cours d'exécution**.

**Q9.** Non, la modification n'est pas conservée : la page par défaut de nginx (*Welcome to nginx!*) réapparaît. En supprimant le conteneur avec `docker rm web`, sa couche d'écriture (où `index.html` avait été modifié) a été détruite ; le nouveau conteneur repart de la couche en lecture seule de l'image `nginx`.

---

### Partie D — Votre première image

Fichier créé : [`ex1/app/Dockerfile`](ex1/app/Dockerfile).

**Q10.** Sans `-it`, `stdin` est fermé. Lorsque `hello.py` appelle `input("Quel est votre nom ? ")`, Python lève immédiatement une exception `EOFError: EOF when reading a line` et le conteneur s'arrête avec le code de sortie `1` (`Exited (1)` dans `docker ps -a`).

**Q11.**
- Une **image** est un modèle immuable (en lecture seule) composé de couches contenant le système de fichiers, les dépendances et la configuration de démarrage.
- Un **conteneur** est une instance exécutable (vivante ou arrêtée) créée à partir d'une image, qui ajoute une couche fine en lecture/écriture au-dessus de l'image.

---

## Exercice 2 — Les volumes

### Partie A — Sans volume

**Q1.** Le fichier `/data.txt` a disparu parce qu'il a été écrit dans la couche d'écriture du conteneur `sans-volume`. Lors de la suppression du conteneur (`docker rm sans-volume`), cette couche d'écriture a été détruite ; le nouveau conteneur repart d'une image `alpine` vierge.

---

### Partie B — Volume nommé

**Q2.** Oui, le fichier `/data/message.txt` (`persistant`) est retrouvé depuis le second conteneur. Un volume nommé (`mes-donnees`) a un cycle de vie indépendant des conteneurs : même lorsque le premier conteneur (`--rm`) est supprimé, les données restent stockées dans le volume et sont accessibles à tout conteneur qui le monte.

**Q3.** Cas d'usage réel du partage d'un volume entre deux conteneurs :
- Un conteneur **application web** écrit ses logs ou fichiers uploadés dans un volume partagé, et un conteneur **collecteur de logs** (Fluentd/Logstash/Promtail) ou un serveur web (Nginx servant des fichiers statiques générés par l'application) lit ce même volume en parallèle.

---

### Partie C — Bind mount : développer un site statique

**Q4.** Oui, la modification de `ex2/site/index.html` sur l'hôte est visible immédiatement (après rechargement du navigateur) sans redémarrer le conteneur, car un *bind mount* monte directement le répertoire de l'hôte dans le conteneur : toute modification sur l'hôte est instantanément visible dans le conteneur.

**Q5.** La commande `docker exec site sh -c "echo test > /usr/share/nginx/html/test.txt"` échoue avec `Read-only file system` parce que le bind mount a été monté avec l'option `:ro` (*read-only*).

**Q6.** Comparaison entre volume nommé et bind mount :

| Critère | Volume nommé (`-v nom:/chemin`) | Bind mount (`-v /chemin/hote:/chemin`) |
| --- | --- | --- |
| **Gestion par Docker** | Géré entièrement par Docker (`docker volume create/ls/inspect/rm`) | Non géré par Docker (dépend de l'arborescence de l'hôte) |
| **Emplacement** | Répertoire géré par Docker sur l'hôte (`/var/lib/docker/volumes/<nom>/_data`) | Chemin explicite choisi sur le système de fichiers de l'hôte |
| **Cas d'usage typique** | Persistance des données d'applications en production (bases de données, Redis, uploads) | Développement local (code source, configuration Nginx, rechargement à chaud) |

---

### Partie D — Persistance d'une base PostgreSQL

**Q7.** Oui, les données (`Amine` et `Lina` dans la table `etudiants`) sont toujours présentes après `docker rm -f pg` et recréation du conteneur. La suppression du conteneur ne supprime pas le volume nommé `pgdata` ; le nouveau conteneur `pg` retrouve l'état complet de la base dans `/var/lib/postgresql/data`.

**Q8.** D'après `docker volume inspect pgdata`, le volume est stocké sur l'hôte (dans la VM Docker Desktop sous Linux) à l'emplacement :
`/var/lib/docker/volumes/pgdata/_data`

---

### Partie E — Sauvegarde d'un volume

Commande exécutée pour sauvegarder le volume `pgdata` dans une archive `.tgz` du dossier courant :

```bash
docker run --rm -v pgdata:/data -v "$(pwd)":/backup alpine tar czf /backup/pgdata-backup.tgz -C /data .
```

---

## Exercice 3 — Les réseaux

### Partie A — Découverte

Sous-réseau et passerelle du réseau `bridge` par défaut :
- **Sous-réseau** : `172.17.0.0/16`
- **Passerelle** : `172.17.0.1`

**Q1.** Rôle des réseaux par défaut :
- **`bridge`** : réseau virtuel privé par défaut sur l'hôte Docker ; les conteneurs reçoivent une IP privée (ex. `172.17.0.x`), peuvent communiquer entre eux par IP, et accèdent à l'extérieur via NAT.
- **`host`** : le conteneur partage directement la pile réseau de la machine hôte (aucune isolation réseau, pas de mappage `-p` nécessaire).
- **`none`** : désactive complètement le réseau pour le conteneur (seule l'interface `lo` est présente), pour une isolation réseau totale.

---

### Partie B — Le réseau bridge par défaut

**Q2.** Sur le réseau `bridge` par défaut, le ping par IP (`172.17.0.3`) réussit, mais le ping par nom (`c2`) échoue (`ping: bad address 'c2'`), car le réseau `bridge` par défaut ne fournit **pas** de résolution DNS automatique entre noms de conteneurs.

---

### Partie C — Réseau défini par l'utilisateur

**Q3.** Sur le réseau défini par l'utilisateur (`tp-net`), Docker active son **serveur DNS interne** (`127.0.0.11`). Celui-ci résout automatiquement le nom de chaque conteneur (`c2` → `172.20.0.3`) pour tous les conteneurs connectés au même réseau.

---

### Partie D — Serveur web et client

**Q4.** `wget -qO- http://web` fonctionne sans publier de port (`-p`) parce que les deux conteneurs (`web` et le client `alpine`) appartiennent au même réseau Docker `tp-net`. Au sein d'un réseau Docker, tous les ports exposés par un conteneur (ici le port `80` de `nginx`) sont directement accessibles aux autres conteneurs du même réseau.

**Q5.** Non, `http://localhost:8082` n'est pas accessible depuis l'hôte avant l'étape 11, car aucun port du conteneur `web` n'a été publié vers l'hôte avec `-p`. L'hôte ne route pas directement vers le réseau interne `tp-net`.

**Q6.** Différence entre accès par nom de conteneur et accès par port publié :
- **Accès par nom de conteneur** (`http://web:80`) : communication **inter-conteneurs** sur un même réseau Docker utilisateur, via le DNS interne de Docker, sans exposer le service à l'extérieur.
- **Accès par port publié** (`-p 8082:80` → `http://localhost:8082`) : redirige un port de la machine hôte vers un port du conteneur, rendant le service accessible depuis l'hôte (navigateur, `curl`) ou l'extérieur.

---

### Partie E — Isolation entre réseaux

**Q7.** L'isolation par réseaux permet de **segmenter** une application en zones de confiance (principe du moindre privilège) : par exemple, placer le reverse proxy dans un réseau `frontend` et la base de données dans un réseau `backend` afin qu'un conteneur compromis ou externe sur `frontend` ne puisse pas joindre directement la base de données.

#### Schéma des réseaux (Partie E)

```text
Avant `docker network connect` :
  [autre-net] : (intrus) ──X── (ne peut pas joindre web)
  [tp-net]    : (web)

Après `docker network connect tp-net intrus` :
  [autre-net] ── (intrus) ── [tp-net] ──► (web)   [ping OK]

Après `docker network disconnect tp-net intrus` :
  [autre-net] : (intrus) ──X── [tp-net] : (web)   [ping échoue]
```

---

## Exercice 4 — Docker Compose : premier projet

Livrables créés : [`ex4/app/Dockerfile`](ex4/app/Dockerfile) et [`ex4/docker-compose.yml`](ex4/docker-compose.yml).

**Q1.** On copie `requirements.txt` et on exécute `pip install` **avant** de copier `app.py` afin de tirer parti du **cache des couches Docker** : tant que `requirements.txt` ne change pas, Docker réutilise la couche contenant les dépendances installées sans les retélécharger ni les réinstaller à chaque modification du code Python (`app.py`).

**Q2.** Oui, le compteur est conservé après `docker compose down` puis `docker compose up -d` : après 3 visites (`3`), la visite suivante affiche `4 fois`. En effet, `docker compose down` supprime les conteneurs et le réseau, mais **conserve** le volume nommé `ex4_redis-data` (et Redis écrit ses données sur disque avec `--appendonly yes`).

**Q3.** Non, après `docker compose down -v`, le compteur repart à `1`. L'option `-v` (`--volumes`) demande à Docker Compose de supprimer également les volumes nommés déclarés dans le fichier (`ex4_redis-data`), effaçant les données persistées par Redis.

**Q4.** Docker Compose crée automatiquement un réseau bridge dédié au projet (`ex4_default`) auquel sont connectés les services `web` et `redis`. Grâce au DNS interne de Docker sur ce réseau, le service `web` résout le nom de service `redis` (passé via `REDIS_HOST=redis`) vers l'adresse IP du conteneur `ex4-redis-1`.

**Q5.** `docker compose up -d --scale web=2` échoue lors du démarrage du deuxième conteneur (`ex4-web-2`) avec l'erreur :
`Bind for 0.0.0.0:5000 failed: port is already allocated`.
Car le service `web` publie un port fixe sur l'hôte (`5000:5000`), et deux conteneurs sur la même machine ne peuvent pas écouter simultanément sur le même port `5000` de l'hôte (pour scaler `web`, il faudrait supprimer le mappage fixe ou placer un reverse proxy / load balancer devant, comme dans l'exercice 5).

---

## Exercice 5 (supplémentaire) — Projet de synthèse : API de tâches multi-services

Livrables créés :
- [`ex5/app/Dockerfile`](ex5/app/Dockerfile) (avec utilisateur non-root `appuser` — Bonus)
- [`ex5/app/.dockerignore`](ex5/app/.dockerignore) (Bonus)
- [`ex5/docker-compose.yml`](ex5/docker-compose.yml) (avec `healthcheck` sur `db` et `api` — Bonus)
- `ex5/.env` (créé à partir de [`ex5/.env.example`](ex5/.env.example), ignoré par Git)

**Q1.** Seul `proxy` publie un port (`8080:80`) pour l'API afin de centraliser et contrôler l'accès depuis l'extérieur via un point d'entrée unique (reverse proxy Nginx). L'API Flask (`api`) n'est pas exposée directement sur l'hôte, ce qui réduit la surface d'attaque et permet d'ajouter facilement du TLS, du filtrage ou de la répartition de charge au niveau de `proxy`.

**Q2.** `depends_on` seul garantit uniquement que le conteneur `db` a été **démarré** par Docker, mais pas que PostgreSQL à l'intérieur a fini son initialisation et accepte des connexions TCP/SQL. Avec `condition: service_healthy`, Docker Compose attend que le `healthcheck` (`pg_isready`) de `db` réussisse (`healthy`) avant de démarrer `api`.

**Q3.**
- Après `docker compose down` puis `up -d`, les tâches créées/modifiées **survivent** car le volume nommé `tp5_pgdata` est conservé.
- Après `docker compose down -v`, les tâches créées **disparaissent** car `-v` supprime le volume `tp5_pgdata`.
- Les deux tâches initiales (`Installer Docker`, `Lancer docker compose`) réapparaissent après `down -v` parce que le volume est recréé vide : PostgreSQL exécute alors automatiquement le script `/docker-entrypoint-initdb.d/init.sql` au premier démarrage sur un répertoire de données vide.

**Q4.** Résultats des trois `ping` (étape 6) :
- `tp5_frontend` → `ping api` : **réussit** (`api` est connecté à `frontend`).
- `tp5_frontend` → `ping db` : **échoue** (`ping: bad address 'db'`), car `db` est uniquement sur `backend`.
- `tp5_backend` → `ping proxy` : **échoue** (`ping: bad address 'proxy'`), car `proxy` est uniquement sur `frontend`.
Cela prouve l'isolation entre `frontend` et `backend` : seul `api` appartient aux deux réseaux et fait le pont entre `proxy` et `db`.

**Q5.** Dans Adminer, il faut saisir **`db`** comme nom de serveur (le nom du service Compose sur le réseau `backend`). On ne peut pas utiliser `localhost` car, à l'intérieur du conteneur `adminer`, `localhost` désigne le conteneur `adminer` lui-même, et non le conteneur `db`.

**Q6.** Pendant la panne (`docker compose stop db`), `curl -i http://localhost:8080/tasks` retourne **`HTTP/1.1 503 SERVICE UNAVAILABLE`** (`{"error":"Base de données indisponible"}`), car `api` intercepte `psycopg2.OperationalError` après 3 tentatives. Au redémarrage (`docker compose start db`), la base redevient joignable et l'appel suivant retourne **`HTTP/1.1 200 OK`** avec la liste des tâches.

**Q7.** Stocker les identifiants dans `.env` évite d'écrire des mots de passe en clair dans `docker-compose.yml` et permet de changer de configuration selon l'environnement (dev, staging, prod) sans modifier le fichier Compose. Avec Git, il faut **exclure `.env` via `.gitignore`** (pour ne jamais commiter de secrets) et fournir un fichier modèle sans secrets sensibles comme [`.env.example`](ex5/.env.example).
