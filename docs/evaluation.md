# Grille d'évaluation — couverture MedConnect

Référence projet académique **Web Distribué** (20 pts).

## Travail individuel (4 pts)

| Critère | Pts | Couverture |
|---------|-----|------------|
| Micro-service Spring Boot | 1 | ✅ Chaque membre peut présenter un MS |
| Compréhension du code | 3 | ⚠️ Démonstration orale |

## Travail d'équipe (16 pts)

| Critère | Pts | Couverture | Preuve |
|---------|-----|------------|--------|
| Micro-service avancé + BD | 2 | ✅ | nurse, pharmacy, medical-record + MySQL/SQL Server/Mongo |
| Eureka | 1 | ✅ | `eureka-server` |
| Config Server | 1 | ✅ | `config-server` + `config-repo` |
| Gateway | 1 | ✅ | `api-gateway` |
| Sécurité | 2,5 | ✅ | Keycloak + JWT gateway |
| Git et documentation | 1 | ✅ | Repos Git + **cette doc MkDocs** |
| Docker Compose | 2 | ✅ | `docker-compose.yml` racine |
| Partie front | 1,5 | ✅ | Next.js complet |
| Communication entre MS | 2 | ✅ | Feign + RabbitMQ |
| Valeurs ajoutées | 2 | ✅ | Infirmier 2h, pharmacie, téléconsult, toasts notifs |

## Démos recommandées

1. `docker compose up` → tous les services healthy  
2. Eureka `:8761` → instances UP  
3. Login multi-rôles  
4. Créer un RDV → notification RabbitMQ  
5. Réserver une visite infirmier (2h)  
6. Dispenser une ordonnance  
7. Ouvrir la doc MkDocs `:8000`
