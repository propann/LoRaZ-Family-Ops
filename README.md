<p align="center">
  <img src="assets/banniere.svg" alt="LoRaZ — un réseau radio pour la famille, quand Internet tombe" width="100%">
</p>

# 📡 LoRaZ Family Ops — un réseau radio pour la famille

L'idée de départ est simple : si Internet et le réseau mobile tombent, la famille doit pouvoir continuer à se parler et savoir où chacun se trouve. LoRaZ, c'est **un réseau radio maillé, à nous**, pensé pour fonctionner quand tout le reste est coupé. Il transmet des messages, des positions GPS, un bouton d'urgence, et prévient si le chien a fugué.

L'histoire est racontée sur le ton de l'apocalypse zombie, parce que c'est plus drôle, mais derrière, il y a une vraie petite infrastructure : radio, passerelle, messagerie, supervision et sécurité.

> **État du projet** : expérimental et documenté. Un premier prototype existe (v1 : 3 canaux, passerelle MQTT sur Raspberry Pi 3B+) ; la v2 décrit une infrastructure plus complète, dont tous les morceaux ne sont pas encore en service.

## 🧩 Comment c'est construit

```
 À la maison (réseau local protégé)              Sur un VPS (public)
 ┌───────────────────────────────┐              ┌──────────────────────────────────┐
 │ Balises Meshtastic (LoRa)     │              │ Nginx : HTTPS, limite de débit,  │
 │  humains · enfants · chien ·  │              │         authentification         │
 │  voiture · maison             │              │ MQTT hub : agrège et filtre      │
 │        │ radio LoRa            │   pont MQTT  │ Node-RED · n8n : automatisations │
 │ Passerelle Meshtastic ── MQTT ├──── TLS ────►│ InfluxDB + Grafana : tableaux    │
 └───────────────────────────────┘              │ Suricata : détection d'intrusion │
                                                └──────────────────────────────────┘
```

| Brique | Rôle |
|---|---|
| **Meshtastic** (T-Beam, TinyLoRa) | Les balises radio : chaque boîtier relaie les messages des autres, sans antenne relais ni opérateur |
| **Passerelle + Mosquitto (MQTT)** | Fait le lien entre la radio et le réseau informatique |
| **Pont MQTT chiffré (TLS)** | Envoie seulement ce qui est utile de la maison vers le VPS, avec des droits limités par sujet (ACL) |
| **Node-RED et n8n** | Les automatisations : alerte si quelqu'un sort de la zone, bouton d'urgence, bascule de modes, surveillance de la santé des boîtiers |
| **InfluxDB et Grafana** | L'historique et les tableaux de bord : positions, alertes, état du réseau |
| **Nginx** | La seule porte d'entrée : HTTPS, en-têtes de sécurité, limite de débit, et une authentification devant tout ce qui est privé |
| **Suricata** | Surveille le trafic à la recherche de comportements suspects |
| **Docker Compose** | Chaque service dans son conteneur, avec contrôles de santé et rotation des journaux |

## 🔐 Les règles de sécurité que je me suis fixées

- **Aucun secret dans le dépôt** : les clés radio ne sont jamais écrites en clair, seulement des références (`PSK_REF`) ; mots de passe et certificats vivent dans un `.env` non publié.
- **Aucune donnée personnelle** : positions, adresses et identifiants restent hors de Git.
- **Le moins de choses publiques possible** : seule la page d'accueil est ouverte, tout le reste passe par l'authentification.
- **Le moins de droits possible** : le pont MQTT n'a accès qu'aux sujets dont il a besoin.

## 🚀 Démarrage rapide

```bash
cp .env.example .env     # puis renseigner l'authentification, les références de clés, MQTT et TLS
docker compose -f serveurs/docker/docker-compose.yml up -d
docker compose ps        # tous les services doivent être « healthy »
```

<details>
<summary>🔧 Exemple de configuration Nginx (reverse proxy)</summary>

Fichier `/etc/nginx/conf.d/loraz.conf` :

```nginx
map $http_upgrade $connection_upgrade { default upgrade; '' close; }
limit_req_zone $binary_remote_addr zone=api_rl:10m rate=$NGINX_RATE_LIMIT;

server {
  listen 443 ssl http2;
  server_name ${DOMAIN};
  ssl_certificate ${TLS_CERT_PATH};
  ssl_certificate_key ${TLS_KEY_PATH};

  add_header Referrer-Policy "strict-origin-when-cross-origin";
  add_header X-Content-Type-Options "nosniff";
  add_header X-Frame-Options "SAMEORIGIN";
  add_header X-XSS-Protection "1; mode=block";
  add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

  location = / { proxy_pass http://control-node/; }
  location /status { proxy_pass http://status/; auth_request /auth; limit_req zone=api_rl burst=$NGINX_BURST; }
  location /grafana/ { proxy_pass http://grafana:3000/; auth_request /auth; proxy_set_header X-Scope-OrgID "1"; }
  location /n8n-/ { proxy_pass http://n8n:5678/; auth_request /auth; }
  location /mesh { proxy_pass http://mesh-dashboard/; auth_request /auth; proxy_set_header X-Forwarded-Prefix /mesh; }

  location = /auth { internal; proxy_pass http://sso-auth/; }
}
```

Astuce Grafana : dans `grafana.ini`, définir `root_url = %(protocol)s://%(domain)s/grafana`.

</details>

<details>
<summary>🔧 Exemple de pont MQTT maison → VPS</summary>

Fichier `/etc/mosquitto/conf.d/bridge.conf` :

```conf
connection loraz-hub
address ${MQTT_BROKER_HOST}:${MQTT_BROKER_PORT}
topic mesh/# out 1
topic alerts/# both 1
remote_username ${MQTT_USERNAME}
remote_password ${MQTT_PASSWORD}
bridge_capath ${MQTT_TLS_CA_CERT_PATH}
bridge_cafile ${MQTT_TLS_CA_CERT_PATH}
bridge_tls_version tlsv1.2
restart_timeout 10
```

Ajouter une ACL côté broker (`acl_file /etc/mosquitto/acl`) pour limiter aux sujets nécessaires.

</details>

## 🧰 Exploitation

| Action | Commande |
|---|---|
| Démarrer | `docker compose up -d` |
| Vérifier | `docker compose ps`, puis `docker compose logs reverse-proxy` |
| Sauvegarder | `docker compose down`, puis copier les volumes (InfluxDB, n8n, flows Node-RED sans secrets) |
| Restaurer | remettre les volumes, puis `docker compose up -d` |

## 📚 Pour aller plus loin

- [Architecture](docs/ARCHITECTURE.md) · [Exploitation du réseau radio](docs/MESH_OPS.md) · [Matériel](docs/hardware.md) · [Sécurité](SECURITY.md)
- Les flows Node-RED commentés : [configs/nodered](configs/nodered)
- Les plans des boîtiers (humain, enfant, chien, voiture, maison, drone) : [hardware](hardware)
- Et pour l'ambiance : [le scénario de l'apocalypse zombie](docs/apocalypse_zombie.md) 🧟

## 📝 Ce que ce projet m'a appris

- Qu'un réseau, ce n'est pas que des câbles : la radio a ses propres règles (portée, relais, nombre de canaux limité).
- Qu'on ne publie **jamais** une position ou une clé, même « juste pour tester ».
- Qu'un système de secours doit être **simple** : le jour où il sert, personne n'a le temps de lire la doc.
