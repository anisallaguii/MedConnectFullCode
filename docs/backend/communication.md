# Communication entre microservices

## 1. Synchrone — OpenFeign

Plusieurs services appellent `USER-SERVICE` via Eureka :

```java
@FeignClient(name = "USER-SERVICE")
public interface UserClient {
    @GetMapping("/api/users/{id}")
    UserDto getUserById(@PathVariable("id") Long id);
}
```

Utilisé par : appointment, nurse, pharmacy, emergency.

## 2. Asynchrone — RabbitMQ

**Exchange** : `medconnect.events` (topic)

| Publisher | Routing key | Queue consumer |
|-----------|-------------|----------------|
| appointment-service | `appointment.created` / `appointment.cancelled` | `notification.appointment.queue` |
| nurse-service | `nurse.reservation.created` / `cancelled` | `notification.nurse.queue` |
| pharmacy-service | `prescription.created` / `dispensed` | `notification.pharmacy.queue` |

Patterns de binding : `appointment.*`, `nurse.*`, `prescription.*`.

### Vérifier RabbitMQ

1. UI : http://localhost:15672 (`guest`/`guest`)
2. Onglet **Queues** → 3 queues `running`
3. Logs : `docker logs notification-service --tail 50`  
   → `Received event appointment.created for appointment X`

## 3. Via API Gateway

Le frontend ne parle qu'à la gateway ; le routage `lb://SERVICE` utilise Eureka.
