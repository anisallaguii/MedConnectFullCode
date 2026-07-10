# Keycloak

## Rôle

Keycloak est le serveur d'**identité** (IAM) :

- authentifie les utilisateurs
- émet des **JWT**
- gère les **rôles** du realm `medconnect`

Il ne stocke **pas** les données métier (patients, RDV) — c'est le rôle de `user-service`.

## Configuration Docker

- Image : `quay.io/keycloak/keycloak:24.0.5`
- Port hôte : **8180**
- Import realm : `medconnect-backend/infra/keycloak/medconnect-realm.json`

## Clients

| Client ID | Type | Usage |
|-----------|------|-------|
| `medconnect-frontend` | public | Login app (password grant) |
| `medconnect-api` | confidential | API (optionnel) |

## Rôles realm

`ADMIN`, `DOCTOR`, `PATIENT`, `RECEPTIONIST`, `EMERGENCY_STAFF`, `NURSE`, `PHARMACIST`

## Token

Claims utiles :

- `sub` : UUID Keycloak
- `preferred_username`
- `email`
- `realm_access.roles` : rôles utilisés par le front et la gateway

!!! note
    L'ID métier (MySQL) ≠ `sub` Keycloak. Le frontend résout l'id backend via email (`useBackendUserId`).
