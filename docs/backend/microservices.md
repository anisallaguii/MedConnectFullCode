# Microservices

Tous les services Java exposent le port **8080** en interne et s'enregistrent dans Eureka.

| Service | Eureka name | API | Techno |
|---------|-------------|-----|--------|
| user-service | `USER-SERVICE` | `/api/users` | Spring + MySQL |
| appointment-service | `APPOINTMENT-SERVICE` | `/api/appointments` | Spring + SQL Server + RabbitMQ |
| nurse-service | `NURSE-SERVICE` | `/api/nurse-reservations` | Spring + MySQL + RabbitMQ |
| pharmacy-service | `PHARMACY-SERVICE` | `/api/pharmacy/**` | Spring + MySQL + RabbitMQ |
| notification-service | `NOTIFICATION-SERVICE` | `/api/notifications` | Spring + MySQL + RabbitMQ consumer |
| emergency-service | `EMERGENCY-SERVICE` | `/api/emergency` | Spring + MySQL |
| medical-record-service | — (hostname Docker) | `/api/medical-records` | .NET + MongoDB |
| api-gateway | — | `/*` | Spring Cloud Gateway |
| eureka-server | — | UI `:8761` | Netflix Eureka |
| config-server | — | `:8888` | Spring Cloud Config |

## Domaines métier

### user-service
CRUD utilisateurs (rôles `PATIENT`, `DOCTOR`, `NURSE`, `PHARMACIST`, …).

### appointment-service
Rendez-vous patient/médecin. Enrichit les réponses via **Feign** vers user-service. Publie `appointment.created` / `appointment.cancelled`.

### nurse-service
Réservations d'infirmier à domicile. **Créneau fixe de 2 heures**. Contrôle de conflits d'agenda. Events `nurse.reservation.*`.

### pharmacy-service
- Médicaments (stock, prix)
- Ordonnances (PENDING → DISPENSED)
- Events `prescription.created` / `prescription.dispensed`

### notification-service
Persistance des notifications + listeners RabbitMQ.

### emergency-service
Cas d'urgence (priorité, statut ACTIVE/RESOLVED).

### medical-record-service
Dossiers médicaux (diagnostic, traitements, prescriptions texte) en MongoDB.
