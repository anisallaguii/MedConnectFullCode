# Comptes de test

## Application (Keycloak — realm `medconnect`)

| Rôle | Username | Password | Accès UI |
|------|----------|----------|----------|
| Administrateur | `admin` | `admin123` | Patients, médecins, RDV, urgences, infirmier, pharmacie |
| Médecin | `doctor` | `doctor123` | Planning, dossiers, pharmacie, téléconsult |
| Patient | `patient` | `patient123` | RDV, dossiers, infirmier, ordonnances |
| Infirmier | `nurse` | `nurse123` | Visites à domicile |
| Pharmacien | `pharmacist` | `pharma123` | Stock médicaments, dispense |

## Consoles d'administration

| Outil | URL | Identifiants |
|-------|-----|--------------|
| Keycloak Admin | http://localhost:8180/admin | `admin` / `admin` |
| RabbitMQ | http://localhost:15672 | `guest` / `guest` |
| Eureka | http://localhost:8761 | — |
| Config Server | http://localhost:8888 | — |

!!! warning "Deux admins différents"
    - **Keycloak console** : `admin` / `admin` (compte master Keycloak)
    - **Application MedConnect** : `admin` / `admin123` (utilisateur realm `medconnect`)

## Users métier (user-service)

Seed MySQL au démarrage (si absents) :

| Email | Rôle |
|-------|------|
| alice.martin@medconnect.tn | PATIENT |
| karim.bensalah@medconnect.tn | DOCTOR |
| nurse@medconnect.tn | NURSE |
| pharmacist@medconnect.tn | PHARMACIST |

Ces IDs numériques sont utilisés dans les RDV, notifications, etc. (différents de l'UUID Keycloak).
