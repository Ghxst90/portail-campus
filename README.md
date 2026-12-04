# Portail de campus avec Docker Compose - Groupe 07

INGE4 SRT - Virtualisation, conteneurs et cloud - Devoir pratique Docker Compose

Dépôt : https://github.com/Ghxst90/portail-campus

## Groupe 07

| Membre | Partie du déploiement |
|---|---|
| AROUNG | Reverse proxy `gateway` : routage, répartition, journaux, `/sante` |
| NTANDZI | Image `portail-campus:1.0` : Dockerfile, page, en-tête X-Served-By, `web-a` et `web-b` |
| NOUMBO | Base de données : MariaDB, Adminer, `.env`, volume `db_data`, réseaux `admin_net` et `data_net` |

## Schéma du déploiement

```
                 Poste hôte (VM Ubuntu Server)
                           |
                   127.0.0.1:8080  (seul port publié)
                           |
                 +---------v---------+
                 |      gateway      |   nginx:1.28.0-alpine
                 |  reverse proxy    |   localhost     -> portail
                 +----+---------+----+   db.localhost  -> adminer
                      |         |        /sante        -> 200 OK
          web_net     |         |     admin_net
        +-------------+--+      +----------+
        |                |                 |
  +-----v-----+   +------v----+      +-----v-----+
  |   web-a   |   |   web-b   |      |  adminer  |  adminer:4.8.1
  +-----------+   +-----------+      +-----+-----+
   image portail-campus:1.0                |  data_net (interne)
   (une seule image, deux conteneurs)      |
                                     +-----v-----+
                                     |    db     |  mariadb:11.4.4
                                     +-----+-----+
                                           |
                                    volume db_data
```

| Réseau | Membres | Rôle |
|---|---|---|
| `web_net` | gateway, web-a, web-b | le proxy joint les deux serveurs du portail |
| `admin_net` | gateway, adminer | le proxy joint l'interface d'administration |
| `data_net` | adminer, db | seul Adminer joint la base ; réseau interne, sans Internet |

`gateway` et `db` ne partagent aucun réseau : la base n'est pas joignable depuis le proxy.

## Contenu du dépôt

```
.
├── compose.yaml          # 5 services, 3 réseaux, 1 volume
├── .env.example          # paramètres de démonstration (copier en .env)
├── .gitignore            # exclut .env
├── README.md
├── portail/
│   ├── Dockerfile        # image portail-campus:1.0 (base nginx:1.28.0-alpine)
│   ├── default.conf      # serveur web + en-tête X-Served-By
│   └── index.html        # « Portail du campus » + numéro de groupe
└── proxy/
    └── default.conf      # gateway : routage, répartition, délais, nouvelles tentatives, journaux
```

## Démarrage

Sur la VM Ubuntu Server, depuis le dossier du dépôt :

```bash
cp .env.example .env
docker compose config
docker compose build web-a
docker compose up -d
docker compose ps
docker compose exec gateway nginx -t
```

Résultat attendu : les cinq services sont `Up`, `db` est `(healthy)`, et seul `gateway` affiche un port :
`127.0.0.1:8080->80/tcp`.

### Accès depuis le navigateur du PC hôte (Ubuntu Server n'a pas de navigateur)

Le port est publié sur `127.0.0.1` de la VM, donc il n'est **pas** joignable directement depuis le PC hôte.
On ouvre un tunnel SSH depuis l'hôte (PowerShell sous Windows) :

```powershell
ssh -L 8080:127.0.0.1:8080 utilisateur@IP_DE_LA_VM
```

Tant que cette session SSH reste ouverte, le navigateur de l'hôte ouvre :

- `http://localhost:8080/` : le portail
- `http://db.localhost:8080/` : Adminer (Chrome et Firefox envoient `*.localhost` vers 127.0.0.1)
- `http://localhost:8080/sante` : `OK`

Si `db.localhost` ne s'ouvre pas, ajouter la ligne `127.0.0.1 db.localhost` au fichier hosts de l'hôte
(`C:\Windows\System32\drivers\etc\hosts`, éditeur lancé en administrateur), ou tester dans la VM avec :
`curl -i -H 'Host: db.localhost' http://127.0.0.1:8080/`

Connexion Adminer : système **MySQL**, serveur **db**, utilisateur **etudiant**, mot de passe de `.env`, base **campus**.

## Tests

Pour chaque test : les commandes, le résultat observé et ce que le test prouve.
Les résultats ci-dessous viennent d'une exécution de référence ; remplacez-les par vos propres captures.

### A. Construction et accès

```bash
git clone https://github.com/Ghxst90/portail-campus.git
cd portail-campus
cp .env.example .env
docker compose up -d
docker compose ps
curl -i http://localhost:8080/
curl -i http://db.localhost:8080/
curl -i http://localhost:8080/sante
docker compose images web-a web-b
```

Résultat observé :

```
db        Up 30 seconds (healthy)   3306/tcp
gateway   Up 25 seconds             127.0.0.1:8080->80/tcp
...
HTTP/1.1 200 OK
X-Served-By: web-a                      <- portail
<title>Login - Adminer</title>          <- db.localhost
HTTP/1.1 200 OK ... OK                  <- /sante
CONTAINER  REPOSITORY      TAG  IMAGE ID
web-a      portail-campus  1.0  3bfa06a08199
web-b      portail-campus  1.0  3bfa06a08199
```

Ce que cela prouve : le projet démarre depuis un clone, la base est en bonne santé, les trois adresses
répondent, et web-a et web-b utilisent **la même image** (même ID).

### B. Répartition

```bash
for i in $(seq 1 10); do curl -si http://localhost:8080/ | grep -i x-served-by; done
docker compose logs gateway | tail -10
```

Premier résultat observé, sur la VM d'AROUNG avec la partie gateway seule (web-a et web-b temporaires,
sur les mêmes IP fixes) : six requêtes, toutes en `200`, et des journaux qui alternent entre les deux serveurs :

```
host=localhost "GET /" status=200 upstream=172.28.10.11:80 upstream_status=200 temps=0.001
host=localhost "GET /" status=200 upstream=172.28.10.12:80 upstream_status=200 temps=0.002
host=localhost "GET /" status=200 upstream=172.28.10.11:80 upstream_status=200 temps=0.001
```

`172.28.10.11` est web-a et `172.28.10.12` est web-b (IP fixes sur `web_net`). Les lignes
`adminer could not be resolved` du journal sont normales tant qu'Adminer n'est pas encore dans le projet.

À refaire après l'assemblage avec la boucle de 10 requêtes ci-dessus : 5 réponses `X-Served-By: web-a` et
5 `X-Served-By: web-b`, en alternance. Remplacer alors cette capture par la capture finale.

Ce que cela prouve : gateway répartit les requêtes à tour de rôle (round robin) et journalise le chemin, le code HTTP et le serveur utilisé.

### C. Réseaux et ports

```bash
docker network inspect portail-campus_web_net   --format '{{range .Containers}}{{.Name}} {{end}}'
docker network inspect portail-campus_admin_net --format '{{range .Containers}}{{.Name}} {{end}}'
docker network inspect portail-campus_data_net  --format '{{range .Containers}}{{.Name}} {{end}}'
docker compose ps --format '{{.Service}} {{.Ports}}'
docker inspect gateway db --format '{{.Name}}: {{range $k,$v := .NetworkSettings.Networks}}{{$k}} {{end}}'
```

(Le préfixe `portail-campus_` est le nom du dossier ; vérifier avec `docker network ls`.)

Résultat observé :

```
web_net:   gateway web-a web-b
admin_net: gateway adminer
data_net:  db adminer
gateway 127.0.0.1:8080->80/tcp     <- seul port publié
web-a 80/tcp   web-b 80/tcp   adminer 8080/tcp   db 3306/tcp   (exposés, non publiés)
/gateway: portail-campus_admin_net portail-campus_web_net
/db: portail-campus_data_net
```

Ce que cela prouve : les réseaux sont conformes, seul gateway publie un port (et seulement sur 127.0.0.1),
et gateway et db n'ont aucun réseau en commun.

### D. Panne d'un serveur web

```bash
docker compose stop web-a
for i in 1 2 3 4 5; do curl -s -o /dev/null -w '%{http_code} ' http://localhost:8080/; curl -si http://localhost:8080/ | grep -i x-served-by; done
docker compose start web-a
sleep 15
for i in 1 2 3 4; do curl -si http://localhost:8080/ | grep -i x-served-by; done
```

Résultat observé : cinq fois `200 X-Served-By: web-b` pendant la panne, puis de nouveau `web-a` et `web-b`
après le redémarrage de web-a, **sans redémarrer gateway**.

Ce que cela prouve : le portail reste disponible quand un serveur tombe. `proxy_next_upstream` renvoie la requête
vers l'autre serveur, et `max_fails`/`fail_timeout` écartent le serveur en panne pendant 10 s. web-a et web-b ont une
IP fixe sur `web_net` (`ipv4_address`) : après `start`, web-a revient à la même adresse et gateway le réutilise
dès la fin des 10 s, sans redémarrer.

### E. Panne de la base

```bash
docker compose stop db
# Adminer : nouvelle connexion -> échec
curl -i http://localhost:8080/
curl -i http://localhost:8080/sante
docker compose start db
docker compose ps db        # attendre (healthy), puis se reconnecter dans Adminer
```

Résultat observé : Adminer affiche `php_network_getaddresses: getaddrinfo failed: Name or service not known`
(le nom `db` n'existe plus sur le réseau). Le portail répond `200` et `/sante` répond `OK`.
Après `start`, db repasse `(healthy)` et la connexion Adminer fonctionne.

Ce que cela prouve : la panne de la base n'affecte que la partie administration ; le portail et le proxy sont indépendants de la base.

### F. Persistance

Dans Adminer, base `campus`, onglet **Requête SQL** :

```sql
CREATE TABLE verification (message VARCHAR(80));
INSERT INTO verification VALUES ('Groupe 07');
```

Puis :

```bash
docker compose down
docker compose up -d
```

Se reconnecter dans Adminer et ouvrir la table `verification` : la ligne `Groupe 07` est toujours là.
Vérification en ligne de commande :
`docker compose exec db sh -c 'mariadb -u"$MARIADB_USER" -p"$MARIADB_PASSWORD" campus -e "SELECT * FROM verification;"'`

Ce que cela prouve : `down` supprime les conteneurs et les réseaux, mais pas le volume nommé `db_data`, donc les données survivent.

**Et avec `-v` ?** `docker compose down -v` supprime aussi les volumes nommés déclarés dans `compose.yaml`, donc `db_data` :
la table `verification` serait perdue, et MariaDB recréerait une base `campus` vide au démarrage suivant.

## Limites et améliorations

**Si gateway s'arrête :** plus rien n'est accessible (portail, Adminer, `/sante`), même si web-a, web-b et db fonctionnent.
gateway est un point de défaillance unique.

**Si le poste hôte s'arrête :** tous les conteneurs s'arrêtent avec lui, car tout tourne sur une seule machine.
Au redémarrage, `restart: unless-stopped` relance les services, et les données de `db_data` sont conservées.

**Proposition pour réduire un risque :** ajouter un healthcheck sur gateway, `restart: always`, et surtout
une deuxième instance de gateway derrière une adresse IP virtuelle (keepalived), ou passer à un orchestrateur
(Docker Swarm, Kubernetes) avec plusieurs nœuds pour couvrir la panne du poste hôte.

## Problème rencontré

Sur la VM d'AROUNG, `docker compose up -d` échouait dès le premier conteneur :

```
failed to mount /tmp/containerd-mount...: mount source: "overlay" ... err: invalid argument
```

Les commandes qui nous ont aidés :

```bash
df -h /      # /cow de 958 Mo seulement
findmnt /    # FSTYPE overlay, lowerdir sur ubuntu-server-minimal...squashfs
lsblk        # disque sda de 20 Go, inutilisé
```

Cause : la VM tournait en mode « live » depuis l'ISO d'installation. Ubuntu n'était pas installé sur le disque :
le système de fichiers racine était un overlay gardé en mémoire (`/cow`). Docker range ses images avec
overlayfs, et overlayfs ne peut pas être empilé sur un autre overlay, d'où le `invalid argument`.

Solution : installer Ubuntu Server sur le disque sda, en agrandissant dans l'installateur le volume logique
`ubuntu-lv` de 10 Go (taille proposée par défaut) à 18,2 Go, puis réinstaller Docker. Ensuite, `findmnt /`
affiche `ext4` et le projet démarre normalement.

Deuxième problème : pendant le test D, environ une requête sur quarante répondait `504`. Avec
`docker compose logs gateway`, on a vu `web-a could not be resolved` juste au moment de l'échec : Nginx relisait
le DNS pendant la requête. Solution : une IP fixe pour web-a et web-b, sans relecture DNS pour le portail.
Ensuite, 50 requêtes sur 50 ont répondu `200`.

Problème vu pendant la préparation du projet : `adminer` restait en `Restarting`, et `docker compose logs adminer`
affichait `Failed to listen on :::8080`. L'image Adminer écoute par défaut en IPv6 ; on la force en IPv4 avec
`command: ["php", "-S", "0.0.0.0:8080", "-t", "/var/www/html"]`.

## Commandes utiles

| Commande | Usage |
|---|---|
| `docker compose logs -f gateway` | suivre les journaux du proxy |
| `docker compose exec gateway nginx -t` | vérifier la configuration du proxy |
| `docker compose up -d --force-recreate gateway` | appliquer une modification de `proxy/default.conf` |
| `docker compose build web-a && docker compose up -d` | reconstruire l'image après modification du portail |
| `docker compose down` | arrêter et supprimer conteneurs et réseaux (le volume reste) |
| `docker compose down -v` | idem et suppression du volume `db_data` |

## Tests et résultats

### A. Démarrage
Les 5 conteneurs sont `Up` et `db` est `healthy`. Le portail et Adminer répondent `200 OK`, et `/sante` renvoie `OK`. web-a et web-b ont le même IMAGE ID : une seule image est construite et partagée.
![test-a](captures/test-a.png)

### B. Répartition de charge
Sur 10 requêtes, la gateway alterne entre web-a et web-b (5 chacun). Ses logs montrent l'alternance des upstreams 172.28.10.11 et 172.28.10.12.
![test-b](captures/test-b.png)

### C. Isolation des réseaux
`web_net` : gateway, web-a, web-b. `admin_net` : gateway, adminer. `data_net` : adminer, db. Seul Adminer peut joindre la base.
![test-c](captures/test-c.png)

### D. Panne d'un serveur web
Avec web-a arrêté, toutes les requêtes répondent `200`, servies par web-b. Une fois redémarré, web-a revient dans l'alternance.
![test-d](captures/test-d.png)

### E. Panne de la base
Avec `db` arrêtée, le portail répond toujours `200 OK` : le site public ne dépend pas de la base.
![test-e](captures/test-e.png)

### F. Persistance des données
La ligne écrite dans la table `test_f` est toujours là après `docker compose down` puis `up` : les données sont stockées dans un volume nommé.
![test-f](captures/test-f.png)

### Vérification depuis le navigateur de l'hôte
Via le tunnel SSH, le portail « Groupe 07 » s'affiche sur `http://localhost:8080`. Adminer est accessible sur `http://db.localhost:8080`, et la connexion à la base `campus` fonctionne.
![portail](captures/portail.png)
![adminer](captures/adminer.png)
![adminer-connecte](captures/adminer-connecte.png)
