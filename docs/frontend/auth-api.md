# Auth & API (frontend)

## Authentification

1. Formulaire login → `POST /api/auth/login` (route Next.js)
2. La route appelle Keycloak (password grant)
3. JWT stocké dans `localStorage`
4. Rôle extrait de `realm_access.roles`
5. Refresh via `/api/auth/refresh`

Fichiers clés :

- `src/app/api/auth/login/route.ts`
- `src/services/api/auth.service.ts`
- `src/lib/auth-storage.ts`

## Client API

`src/services/api/client.ts` :

- Base URL : `NEXT_PUBLIC_API_URL` (`/api/backend`)
- Header `Authorization: Bearer …`
- Refresh auto si token expiré
- Mode mock si `NEXT_PUBLIC_USE_MOCK_DATA=true`

## Endpoints centralisés

`src/services/api/endpoints.ts` — users, appointments, emergency, nurse, pharmacy, notifications, medical-records.

## Mapping DTO → UI

`src/lib/mappers.ts` convertit les réponses backend (IDs numériques, statuts `SCHEDULED`…) vers les modèles affichés (`Confirmed`, string ids…).
