# API Gateway & sécurité

## Spring Cloud Gateway

Fichier de routes : `config-repo/API-GATEWAY.yml`

Exemples :

```yaml
- id: nurse-service
  uri: lb://NURSE-SERVICE
  predicates:
    - Path=/api/nurse-reservations/**
- id: pharmacy-service
  uri: lb://PHARMACY-SERVICE
  predicates:
    - Path=/api/pharmacy/**
```

## JWT Resource Server

La gateway valide chaque requête (sauf actuator) avec :

- `issuer-uri` : `http://localhost:8180/realms/medconnect` (côté navigateur / token)
- `jwk-set-uri` : `http://keycloak:8080/.../certs` (côté Docker)

## Autorisations (`SecurityConfig`)

Exemples de règles :

| Path | Rôles |
|------|-------|
| `/api/users/**` (GET) | ADMIN, DOCTOR, PATIENT, NURSE, PHARMACIST… |
| `/api/users/**` (écriture) | ADMIN |
| `/api/appointments/**` | ADMIN, DOCTOR, PATIENT, RECEPTIONIST |
| `/api/nurse-reservations/**` | ADMIN, NURSE, PATIENT, DOCTOR… |
| `/api/pharmacy/medications/**` | ADMIN, PHARMACIST, DOCTOR |
| `/api/pharmacy/prescriptions/**` | ADMIN, PHARMACIST, DOCTOR, PATIENT |
| `/api/emergency/**` | ADMIN, EMERGENCY_STAFF, DOCTOR |

Sans Bearer token valide → **401**.  
Rôle insuffisant → **403**.
