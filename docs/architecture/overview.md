# Architecture — vue d'ensemble

MedConnect suit une architecture **microservices** avec découverte de services, configuration centralisée, gateway et authentification externalisée.

```mermaid
flowchart TB
  subgraph client [Client]
    FE[Frontend Next.js :3000]
  end

  subgraph edge [Entrée]
    GW[API Gateway :8080]
    KC[Keycloak :8180]
  end

  subgraph infra [Infrastructure]
    EU[Eureka :8761]
    CS[Config Server :8888]
    RMQ[RabbitMQ]
  end

  subgraph ms [Microservices]
    US[user-service]
    AS[appointment-service]
    NS[nurse-service]
    PS[pharmacy-service]
    NTS[notification-service]
    ES[emergency-service]
    MRS[medical-record-service]
  end

  subgraph data [Persistance]
    MYSQL[(MySQL)]
    SQLS[(SQL Server)]
    MONGO[(MongoDB)]
  end

  FE -->|JWT + /api/*| GW
  FE -->|login| KC
  GW -->|valide JWT| KC
  GW --> US & AS & NS & PS & NTS & ES & MRS
  US & AS & NS & PS & NTS & ES --> EU
  US & AS & NS & PS & NTS & ES --> CS
  AS & NS & PS -->|events| RMQ
  RMQ --> NTS
  US & NTS & ES & NS & PS --> MYSQL
  AS --> SQLS
  MRS --> MONGO
```

## Principes

1. **Un service = un domaine métier** (users, RDV, pharmacie…)
2. **Pas d'accès direct** aux MS depuis le navigateur → tout passe par la **Gateway**
3. **Auth centralisée** Keycloak → JWT Bearer
4. **Config externalisée** via Config Server
5. **Découverte** via Eureka (`lb://SERVICE-NAME`)
6. **Events asynchrones** via RabbitMQ pour les notifications

## Dossiers principaux

| Chemin | Rôle |
|--------|------|
| `medconnect-backend/` | Microservices Java/.NET + infra |
| `medconnect-frontend/` | UI Next.js |
| `docker-compose.yml` | Orchestration globale |
| `docs/` | Cette documentation MkDocs |
