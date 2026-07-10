# Fonctionnalités frontend

| Page | Route | Description |
|------|-------|-------------|
| Dashboard | `/dashboard` | Stats selon le rôle |
| Patients | `/patients` | Liste / détail |
| Doctors | `/doctors` | Liste médecins |
| Appointments | `/appointments` | Calendrier CRUD |
| Home Nurse | `/home-visits` | Réservation 2h |
| Pharmacy | `/pharmacy` | Médicaments + ordonnances |
| Emergency | `/emergency` | Cas urgents |
| Records | `/records` | Dossiers médicaux |
| Teleconsult | `/teleconsultation` | Jitsi Meet |
| Settings | `/settings` | Profil / notifs |

## Notifications UI

- Polling 30 s (`useNotifications`)
- Badge compteur sur la cloche
- **Toasts** animés en haut à droite à l'arrivée d'une nouvelle notif
- Dropdown liste + marquer lu / supprimer

## Formulaires

Modales : `AppointmentFormModal`, `MedicalRecordFormModal`, formulaires inline Home Visits / Pharmacy / Emergency.
