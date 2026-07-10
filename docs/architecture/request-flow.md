# Flux de requêtes

## Login

```mermaid
sequenceDiagram
  participant U as Utilisateur
  participant FE as Frontend
  participant API as /api/auth/login
  participant KC as Keycloak

  U->>FE: username + password
  FE->>API: POST JSON
  API->>KC: password grant
  KC-->>API: access_token + refresh_token
  API-->>FE: tokens
  FE->>FE: stocke JWT + rôle (realm_access)
```

## Appel API métier

```mermaid
sequenceDiagram
  participant FE as Frontend
  participant GW as API Gateway
  participant EU as Eureka
  participant MS as Microservice
  participant DB as Base de données

  FE->>GW: GET /api/appointments + Bearer JWT
  GW->>GW: Valide JWT (JWKS Keycloak)
  GW->>EU: Résout APPOINTMENT-SERVICE
  GW->>MS: Forward
  MS->>DB: Query
  DB-->>MS: Data
  MS-->>FE: JSON
```

## Notification RabbitMQ (exemple RDV)

```mermaid
sequenceDiagram
  participant AS as appointment-service
  participant RMQ as RabbitMQ
  participant NS as notification-service
  participant DB as NOTIFICATION_DB
  participant FE as Frontend

  AS->>RMQ: publish appointment.created
  RMQ->>NS: queue notification.appointment.queue
  NS->>DB: INSERT notification
  FE->>NS: GET /api/notifications/user/{id} (poll 30s)
  NS-->>FE: liste + toast UI
```

## Proxy frontend

Le navigateur appelle `/api/backend/*`.  
Next.js réécrit vers la gateway (`API_GATEWAY_URL`) :

```text
http://localhost:3000/api/backend/api/users
  → http://api-gateway:8080/api/users   (Docker)
  → http://localhost:8080/api/users     (dev local)
```
