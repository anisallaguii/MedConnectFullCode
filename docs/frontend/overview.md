# Frontend — vue d'ensemble

**Stack** : Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS, Zustand, Framer Motion.

## Structure

```text
medconnect-frontend/src/
├── app/                    # Routes (dashboard, login…)
│   ├── (dashboard)/        # Pages authentifiées
│   └── api/auth/           # Proxy login/refresh Keycloak
├── components/             # UI + layout (Sidebar, Topbar)
├── features/               # Vues métier
├── hooks/                  # useAppointments, useNotifications…
├── services/api/           # Client HTTP + endpoints
├── lib/                    # mappers, auth-storage
└── types/                  # DTOs + modèles UI
```

## Rôles UI

| Rôle | Navigation principale |
|------|------------------------|
| admin | Patients, doctors, RDV, home nurse, pharmacy, emergency |
| doctor | Patients, schedule, records, pharmacy, teleconsult |
| patient | RDV, home nurse, prescriptions, records, teleconsult |
| nurse | Visites à domicile |
| pharmacist | Pharmacie (stock + dispense) |

## Docker

Image multi-stage (`output: 'standalone'`).  
Variables importantes :

| Variable | Docker | Rôle |
|----------|--------|------|
| `API_GATEWAY_URL` | `http://api-gateway:8080` | Rewrites serveur |
| `KEYCLOAK_URL` | `http://keycloak:8080` | Login serveur |
| `NEXT_PUBLIC_KEYCLOAK_URL` | `http://localhost:8180` | Navigateur |
