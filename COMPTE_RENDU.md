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
