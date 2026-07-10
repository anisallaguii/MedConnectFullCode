# MedConnect

Plateforme santé microservices (Spring Cloud + Next.js + Keycloak).

## Documentation

- **En ligne (Docker)** : http://localhost:8000  
- **Sources** : dossier [`docs/`](docs/) + [`mkdocs.yml`](mkdocs.yml)

```powershell
docker compose up -d docs
# ou en local :
pip install -r docs/requirements.txt
mkdocs serve
```

## Démarrage stack

```powershell
docker compose up -d --build
```

Application : http://localhost:3000  

Voir la doc complète pour l'architecture, les comptes, Docker, la sécurité et la grille d'évaluation.
