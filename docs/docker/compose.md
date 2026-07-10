# Docker Compose

Le fichier **racine** `WebDistribué/docker-compose.yml` orchestre **tout** le projet (backend + frontend + docs).

## Commandes

```powershell
cd WebDistribué
docker compose up -d --build
docker compose ps
docker compose logs -f frontend
docker compose down
```

## Services inclus

- Infra : config-server, eureka, keycloak, mysql, mongo, rabbitmq
- Métier : user, appointment, nurse, pharmacy, notification, emergency, medical-record
- Edge : api-gateway
- UI : frontend (Next.js)
- Docs : mkdocs (port 8000)

## Conflits de noms

Si erreur `container name already in use` :

```powershell
docker rm -f rabbitmq mysql mongo keycloak
docker compose up -d
```

## Compose backend seul

`medconnect-backend/docker-compose.yml` reste disponible pour un run backend-only (déprécié pour le stack complet).
