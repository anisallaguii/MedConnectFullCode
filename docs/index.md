# MedConnect

Plateforme de gestion hospitalière basée sur une **architecture microservices** (Spring Cloud + Next.js), sécurisée avec **Keycloak**, orchestrée avec **Docker Compose**.

## Objectif

MedConnect permet de gérer :

- Patients, médecins, infirmiers, pharmaciens
- Rendez-vous médicaux
- Urgences
- Dossiers médicaux
- Visites d'**infirmier à domicile** (créneaux de 2 heures)
- **Pharmacie** (médicaments & ordonnances)
- Notifications temps réel (RabbitMQ)
- Téléconsultation (Jitsi)

## Stack technique

| Couche | Technologies |
|--------|----------------|
| Frontend | Next.js 15, React 19, TypeScript, Tailwind, Framer Motion |
| Backend | Spring Boot 3.3, Spring Cloud, OpenFeign, Eureka, Config Server, Gateway |
| Auth | Keycloak (OIDC / JWT) |
| Messaging | RabbitMQ |
| Données | MySQL, SQL Server, MongoDB |
| Conteneurisation | Docker Compose |

## Démarrage rapide

```bash
cd WebDistribué
docker compose up -d --build
```

| Service | URL |
|---------|-----|
| Application | http://localhost:3000 |
| API Gateway | http://localhost:8080 |
| Keycloak | http://localhost:8180 |
| Eureka | http://localhost:8761 |
| RabbitMQ | http://localhost:15672 |
| **Cette documentation** | http://localhost:8000 |

## Comptes de démo

| Rôle | Username | Password |
|------|----------|----------|
| Admin | `admin` | `admin123` |
| Médecin | `doctor` | `doctor123` |
| Patient | `patient` | `patient123` |
| Infirmier | `nurse` | `nurse123` |
| Pharmacien | `pharmacist` | `pharma123` |

!!! tip "Documentation locale sans Docker"
    ```bash
    pip install mkdocs-material
    mkdocs serve
    ```
    Puis ouvrir http://127.0.0.1:8000
