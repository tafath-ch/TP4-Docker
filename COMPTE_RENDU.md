# Compte rendu TP N° 4 : Docker



## Exercice 1 



**Q1.** D'après le message de `hello-world`, Docker suit 4 étapes :
1. Le client contacte le démon Docker.
2. Le démon télécharge l'image `hello-world` depuis Docker Hub.
3. Il crée un conteneur à partir de cette image et exécute le binaire qui affiche le texte.
4. Il renvoie la sortie vers le client qui l'affiche dans notre terminal.

**Q2.** L'option `-i` garde l'entrée standard (STDIN) ouverte pour pouvoir taper des commandes, et `-t` alloue un pseudo-terminal (TTY) pour avoir un affichage interactif propre.

**Q3.** Un conteneur reste actif tant que son processus principal (PID 1) tourne. Ici c'est `sh`, donc dès qu'on fait `exit`, `sh` s'arrête et le conteneur s'arrête avec lui.

**Q4.** Oui, `/fichier-test` est toujours présent. Quand un conteneur est seulement arrêté, sa couche d'écriture reste sauvegardée tant qu'on ne le supprime pas.

**Q5.** Non, après `docker rm alpine1` le fichier n'est plus là dans le nouveau conteneur. On en déduit que le système de fichiers d'un conteneur est éphémère : ses modifications disparaissent dès qu'on le supprime.

**Q6.** L'option `--rm` sert à supprimer automatiquement le conteneur dès qu'il s'arrête, ce qui évite de garder plein de conteneurs en état `Exited`.

**Q7.** Dans `docker inspect web` :
- Adresse IP du conteneur : `172.17.0.2`
- Mapping de ports : le port `80/tcp` du conteneur est redirigé vers `0.0.0.0:8080` (et `[::]:8080`) sur la machine hôte.

**Q8.** `docker run` crée et démarre un nouveau conteneur depuis une image, alors que `docker exec` lance une commande à l'intérieur d'un conteneur qui tourne déjà.

**Q9.** Non, la modification n'est pas conservée, on retombe sur la page d'accueil par défaut de nginx. La modif était dans l'ancien conteneur qui a été supprimé, et le nouveau repart de l'image `nginx` d'origine.

**Q10.** Sans `-it`, le programme affiche le titre puis plante avec `EOFError: EOF when reading a line` au moment de lire le nom (`input(...)`). Comme STDIN est fermé, Python reçoit directement EOF et le conteneur se termine en `Exited (1)`.

**Q11.** Une image est un modèle figé en lecture seule qui contient le système, les dépendances et le code. Un conteneur est une instance lancée à partir de cette image, avec sa propre couche en lecture/écriture et son isolation.

---

## Exercice 2 — Les volumes

**Q1.** Le fichier `/data.txt` a disparu parce qu'il était enregistré dans la couche d'écriture du conteneur `sans-volume`, qui a été détruite avec `docker rm`. Le deuxième conteneur repart d'une image `alpine` neuve.

**Q2.** Oui, on retrouve `persistant` dans `/data/message.txt`. Le fichier a été écrit dans le volume nommé `mes-donnees`, qui est géré par Docker séparément des conteneurs et survit à leur suppression.

**Q3.** Par exemple, une application web qui écrit des fichiers uploadés (images, documents) ou des logs dans un volume partagé, et un conteneur nginx ou un agent de logs qui lit ces mêmes fichiers dans ce volume.

**Q4.** Oui, la modification de `ex2/site/index.html` apparaît tout de suite au rechargement de la page. Avec un bind mount, Docker monte directement le dossier de notre machine dans le conteneur sans faire de copie.

**Q5.** La commande échoue avec une erreur `Read-only file system` parce que le montage a été fait avec `:ro` (lecture seule), donc le conteneur n'a pas le droit d'écrire dedans.

**Q6.** Comparaison entre volume nommé et bind mount :
- Volume nommé : géré par Docker (`docker volume ...`), stocké dans le dossier interne de Docker (`/var/lib/docker/volumes/<nom>/_data`), utilisé surtout en production pour la persistance des bases de données et des données applicatives.
- Bind mount : géré manuellement via les dossiers de la machine hôte, stocké à l'emplacement choisi sur l'hôte (par exemple `$(pwd)/ex2/site`), utilisé surtout en développement local (rechargement en direct du code) ou pour monter des fichiers de configuration.

**Q7.** Oui, la table `etudiants` et les deux lignes (`Amine`, `Lina`) sont toujours là. PostgreSQL écrit dans `/var/lib/postgresql/data` qui pointe vers le volume `pgdata`. Même avec `docker rm -f pg`, le volume reste intact et le nouveau conteneur le réutilise.

**Q8.** D'après `docker volume inspect pgdata`, le point de montage (`Mountpoint`) est `/var/lib/docker/volumes/pgdata/_data` (dans la VM Linux de Docker Desktop sous Windows).

**Étape 12 — Sauvegarde du volume `pgdata` :**

Sous PowerShell :
```powershell
docker run --rm -v pgdata:/source:ro -v "${PWD}:/backup" alpine tar czf /backup/pgdata-backup.tgz -C /source .
```
(Sous Linux/WSL2, on remplace `${PWD}` par `$(pwd)`.)

---

## Exercice 3 — Les réseaux

**Q1.**
- `bridge` (ici sous-réseau `172.17.0.0/16`, passerelle `172.17.0.1`) : réseau virtuel privé par défaut sur l'hôte qui relie les conteneurs entre eux et vers Internet via NAT.
- `host` : le conteneur utilise directement le réseau et les ports de la machine hôte, sans isolation réseau.
- `none` : coupe tout accès réseau du conteneur (il ne garde que `lo`).

**Q2.** Sur le réseau `bridge` par défaut, Docker n'active pas la résolution DNS automatique entre conteneurs. On peut donc joindre un autre conteneur par son IP, mais pas par son nom.

**Q3.** `tp-net` est un réseau bridge créé manuellement (`docker network create tp-net`). Sur ce type de réseau, Docker active son DNS interne (`127.0.0.11`), ce qui permet aux conteneurs de se pinger par nom.

**Q4.** Publier un port (`-p`) sert uniquement à exposer le service vers la machine hôte. Entre conteneurs sur le même réseau `tp-net`, ils communiquent directement entre eux sur le port `80` via le nom `web`.

**Q5.** Non, `http://localhost:8082` ne répond pas depuis le navigateur parce qu'aucun port n'a été publié vers l'hôte avec `-p`.

**Q6.** L'accès par nom de conteneur (`http://web`) fonctionne uniquement en interne entre conteneurs d'un même réseau Docker. L'accès par port publié (`-p 8082:80` / `localhost:8082`) permet d'atteindre le conteneur depuis l'hôte ou l'extérieur.

**Q7.** Dans une vraie application, isoler les réseaux permet de cloisonner les services : par exemple empêcher le serveur web ou un service exposé publiquement de contacter directement la base de données, ce qui limite les risques en cas de faille.



## Exercice 4 — Docker Compose : premier projet

**Q1.** On copie `requirements.txt` et on fait `pip install` avant de copier `app.py` pour profiter du cache Docker. Si on modifie seulement `app.py`, Docker réutilise la couche des dépendances déjà installées sans tout retélécharger.

**Q2.** Oui, le compteur est conservé. `docker compose down` arrête et supprime les conteneurs et le réseau, mais il garde le volume nommé `redis-data`.

**Q3.** Non, après `docker compose down -v`, le compteur repart à 1 parce que l'option `-v` supprime aussi les volumes associés au projet.

**Q4.** Docker Compose crée un réseau dédié au projet (`ex4_default`) et y connecte `web` et `redis`. Grâce au DNS interne de ce réseau, `web` résout simplement le nom `redis` (`REDIS_HOST=redis`).

**Q5.** `docker compose up -d --scale web=2` échoue à cause d'un conflit sur le port `5000` de l'hôte : dans `docker-compose.yml`, le port est fixé à `5000:5000`, et deux conteneurs ne peuvent pas écouter en même temps sur le même port de l'hôte.

---

## Exercice 5 — Projet de synthèse : API de tâches multi-services

**Q1.** Seul `proxy` (nginx) expose le port `8080` vers l'hôte afin de servir de point d'entrée unique (reverse proxy). L'API reste accessible uniquement sur les réseaux internes, sans exposition directe vers l'extérieur.

**Q2.** `depends_on` simple attend juste que le conteneur `db` soit lancé, pas que PostgreSQL soit prêt à recevoir des requêtes. Avec `condition: service_healthy` et le `healthcheck` (`pg_isready`), Compose attend que la base réponde vraiment avant de démarrer `api`.

**Q3.**
- Après `docker compose down`, les tâches sont conservées grâce au volume `pgdata`.
- Après `docker compose down -v`, les données modifiées sont perdues car le volume est supprimé.
- Les deux tâches initiales réapparaissent au redémarrage suivant parce que PostgreSQL voit un volume vide et ré-exécute `db/init.sql` placé dans `/docker-entrypoint-initdb.d/`.

**Q4.** Résultats des trois `ping` :
- `tp5_frontend` → `ping api` : fonctionne (`172.18.0.2`), car `api` est connecté au réseau `tp5_frontend`.
- `tp5_frontend` → `ping db` : échoue (`bad address 'db'`), car `db` n'est que sur `tp5_backend`.
- `tp5_backend` → `ping proxy` : échoue (`bad address 'proxy'`), car `proxy` n'est que sur `tp5_frontend`.

**Q5.** Dans Adminer, le nom de serveur à mettre est `db` (le nom du service Compose). Il ne faut pas mettre `localhost`, car dans le conteneur Adminer, `localhost` désigne Adminer lui-même et pas le conteneur PostgreSQL.

**Q6.** Quand on arrête `db` (`docker compose stop db`), l'API tente de se connecter puis renvoie `HTTP 503 Service Unavailable` avec `{"error": "Base de données indisponible"}` sans planter. Dès qu'on relance `db` (`docker compose start db`), l'API répond de nouveau `HTTP 200 OK` avec les tâches.

**Q7.** On met les identifiants dans `.env` pour ne pas écrire de mots de passe en clair dans `docker-compose.yml` et pouvoir changer de configuration selon l'environnement. Avec Git, il faut mettre `.env` dans `.gitignore` pour ne pas le publier, et versionner uniquement `.env.example` comme modèle.

*(Bonus réalisés dans `ex5/` : ajout de `ex5/app/.dockerignore`, exécution de l'API avec un utilisateur non-root `appuser`, et ajout d'un `healthcheck` sur le service `api`.)*
