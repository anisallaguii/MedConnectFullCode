# Installation

## Prérequis

- Docker Desktop (WSL2 activé sur Windows)
- Virtualisation firmware activée (VT-x / SVM)
- Ports libres : `3000`, `8080`, `8180`, `8761`, `8888`, `15672`, `8000`
- SQL Server local (pour `appointment-service`) avec la base `APPOINTMENT_DB`

## Structure du dépôt

```text
WebDistribué/
├── docker-compose.yml      # Stack complet
├── .env                    # Secrets (MySQL, SQL Server)
├── mkdocs.yml              # Documentation
├── docs/                   # Pages MkDocs
├── medconnect-backend/     # Microservices Spring / .NET
└── medconnect-frontend/    # Next.js
```

## Lancer tout le stack

```powershell
cd C:\Users\anisa\Desktop\ESPRIT-CORSE\WebDistribué

# Copier l'env si besoin
copy .env.example .env

# Build + démarrage
docker compose up -d --build
```

Vérifier :

```powershell
docker compose ps
```

## Frontend en local (dev)

```powershell
cd medconnect-frontend
npm install
npm run dev
```

Configurer `.env.local` :

```env
NEXT_PUBLIC_API_URL=/api/backend
API_GATEWAY_URL=http://localhost:8080
KEYCLOAK_URL=http://127.0.0.1:8180
NEXT_PUBLIC_USE_MOCK_DATA=false
```

## SQL Server (rendez-vous)

Exécuter le script :

`medconnect-backend/scripts/init-appointment-db.sql`

Mot de passe `sa` dans `.env` :

```env
APPOINTMENT_DB_PASSWORD=P@ssw0rd2021
```

## Seed Keycloak (nurse / pharmacist)

Si les comptes infirmier/pharmacien manquent (realm déjà importé) :

```powershell
cd medconnect-backend
powershell -ExecutionPolicy Bypass -File scripts/seed-keycloak-users.ps1
```

## Arrêt

```powershell
docker compose down
# avec volumes (reset données MySQL/Mongo) :
docker compose down -v
```
