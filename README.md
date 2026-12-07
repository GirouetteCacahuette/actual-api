# actual-api

API REST au-dessus de `@actual-app/api`.

## Lancer avec Docker

### Serveur Actual + API

`docker-compose.yml` lance le serveur Actual et l'API ensemble. L'API attend que le serveur soit sain avant de démarrer.

```sh
docker compose up -d
```

### API seule, à côté d'un serveur Actual existant

`docker-compose.api.yml` ne lance que l'API. Elle rejoint un network Docker externe déjà existant (par défaut `traefik`) sur lequel tourne le serveur Actual, et le joint par son nom de conteneur.

Variables :

| Variable | Rôle |
| --- | --- |
| `ACTUAL_SERVER_URL` | Obligatoire. URL du serveur Actual depuis le network partagé, par exemple `http://actual_server:5006` (nom du conteneur ou du service, port interne 5006). |
| `ACTUAL_PASSWORD` | Mot de passe du serveur Actual. |
| `ACTUAL_SYNC_ID` | Sync ID du budget. |
| `ACTUAL_BUDGET_ENCRYPTION_KEY` | Clé de chiffrement du budget, si besoin. |
| `TRAEFIK_NETWORK` | Nom du network externe partagé. Défaut : `traefik`. |
| `ACTUAL_API_HOST` | Obligatoire. Domaine sur lequel Traefik expose l'API, par exemple `actual-api.example.com`. |
| `ACTUAL_API_PORT` | Port du conteneur vers lequel Traefik route. Défaut : `3000` (le port d'écoute de l'API). |

```sh
docker compose -f docker-compose.api.yml up -d
```

#### Depuis Portainer (stack liée au dépôt Git)

1. *Stacks* > *Add stack* > *Repository*.
2. Repository URL : `https://github.com/GirouetteCacahuette/actual-api`, reference : `refs/heads/main` (ou la branche voulue). Pour un dépôt privé, activer *Authentication* avec un token GitHub.
3. Compose path : `docker-compose.api.yml`.
4. Dans *Environment variables*, renseigner au moins `ACTUAL_SERVER_URL`, `ACTUAL_API_HOST`, `ACTUAL_PASSWORD` et `ACTUAL_SYNC_ID` (et `TRAEFIK_NETWORK` si le network ne s'appelle pas `traefik`).
5. Optionnel : activer *GitOps updates* pour redéployer à chaque push.

Pour retrouver le nom à mettre dans `ACTUAL_SERVER_URL` : `docker ps` (colonne NAMES) sur l'hôte, ou le nom du conteneur dans Portainer. Les deux conteneurs doivent être sur le même network, ce que l'on vérifie avec `docker network inspect <network>`.

L'API est exposée par Traefik via les `labels` du fichier (router `actual-api`, entrypoint `websecure`), sans port publié sur l'hôte. Pour un accès direct, décommenter la section `ports`.
