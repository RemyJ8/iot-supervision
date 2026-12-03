# IoT Supervision

Plateforme de supervision de capteurs : firmware C/C++, backend Java Spring Boot, frontend Angular.
Les pratiques de développement s'inspirent de DO-178C (exigences, traçabilité, MISRA, couverture structurelle) à titre d'exercice. Le projet n'est pas certifié.

## Architecture

Téléphone (Sensor Logger) -> firmware C/C++ -> MQTT (Mosquitto) -> backend Spring Boot -> PostgreSQL -> frontend Angular

La source de données est isolée derrière l'interface `SensorSource` : téléphone ou simulation aujourd'hui, capteur réel (ESP32) plus tard.

## Structure

| Dossier | Contenu |
|---|---|
| `firmware/` | Code C/C++ et tests unitaires |
| `backend/` | API Java Spring Boot |
| `frontend/` | Interface Angular |
| `docs/` | Exigences, traçabilité, plan de développement |
| `infra/` | Configuration des services (Mosquitto) |

## Lancer l'infrastructure

```bash
cp .env.example .env
docker compose up -d
```

## Avancement

- [x] Semaine 1 : dépôt, infrastructure, exigences
- [ ] Semaine 2 : firmware, tests, analyse statique
- [ ] Semaine 3 : backend Java
- [ ] Semaine 4 : frontend, documentation
