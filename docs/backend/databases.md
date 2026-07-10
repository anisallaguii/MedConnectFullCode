# Bases de données

| Base | Moteur | Service(s) | Init |
|------|--------|------------|------|
| `USER_DB` | MySQL (Docker) | user-service | `scripts/init-mysql.sql` |
| `NOTIFICATION_DB` | MySQL | notification-service | idem |
| `EMERGENCY_DB` | MySQL | emergency-service | idem |
| `NURSE_DB` | MySQL | nurse-service | idem |
| `PHARMACY_DB` | MySQL | pharmacy-service | idem |
| `APPOINTMENT_DB` | **SQL Server** (hôte Windows) | appointment-service | `scripts/init-appointment-db.sql` |
| `MEDICAL_RECORD_DB` | MongoDB (Docker) | medical-record-service | auto |

## Pourquoi plusieurs bases ?

Chaque microservice possède sa **propre base** (pattern Database-per-service) pour :

- autonomie de déploiement
- choix de techno adapté (SQL vs document)
- isolation des pannes

## Connexion Docker

- MySQL : `jdbc:mysql://mysql:3306/...`
- Mongo : `mongodb://mongo:27017`
- SQL Server : `host.docker.internal:1433` (profil `docker` de appointment-service)

## Tables

Créées automatiquement par Hibernate (`ddl-auto: update`) au démarrage des services Java.
