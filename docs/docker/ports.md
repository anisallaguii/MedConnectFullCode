# Ports & volumes

## Ports exposés

| Port | Service |
|------|---------|
| 3000 | Frontend Next.js |
| 8000 | Documentation MkDocs |
| 8080 | API Gateway |
| 8180 | Keycloak |
| 8761 | Eureka UI |
| 8888 | Config Server |
| 15672 | RabbitMQ Management |

Ports internes non exposés : MySQL `3306`, Mongo `27017`, RabbitMQ AMQP `5672`, MS `8080`.

## Volumes Docker

| Volume | Contenu |
|--------|---------|
| `mysql-data` | Bases MySQL persistantes |
| `mongo-data` | MongoDB |

## Variables `.env` (racine)

```env
APPOINTMENT_DB_PASSWORD=P@ssw0rd2021
MYSQL_ROOT_PASSWORD=root
```

## Réseau

Tous les conteneurs sont sur `medconnect-network` (bridge) et se joignent par **nom de service** (`http://api-gateway:8080`, `http://keycloak:8080`, …).
