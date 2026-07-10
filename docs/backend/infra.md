# Config Server & Eureka

## Config Server (`:8888`)

- Profil `native` : lit les fichiers dans `config-server/config-repo/`
- Chaque service a un fichier `{APPLICATION-NAME}.yml`
- Exemples : `USER-SERVICE.yml`, `APPOINTMENT-SERVICE.yml`, `API-GATEWAY.yml`, `NURSE-SERVICE.yml`…

Bootstrap typique d'un MS :

```yaml
spring:
  application:
    name: NURSE-SERVICE
  config:
    import: configserver:http://config-server:8888
```

## Eureka (`:8761`)

- Enregistrement automatique des instances
- Gateway : `uri: lb://USER-SERVICE`
- UI : http://localhost:8761
- **Config Server** s'enregistre aussi sous le nom `CONFIG-SERVER` (visible dans Eureka)

## Ordre de démarrage Docker

1. config-server (healthy) — démarre avant Eureka, puis s'enregistre dès qu'Eureka est UP
2. eureka-server
3. mysql / mongo / rabbitmq / keycloak
4. microservices métier
5. api-gateway
6. frontend
7. docs (MkDocs)