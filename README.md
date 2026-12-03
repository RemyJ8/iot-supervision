# IoT Supervision

Sensor monitoring platform: C/C++ firmware, Java Spring Boot backend and Angular frontend.
Development practices are inspired by DO-178C (traced requirements, MISRA, structural coverage) as a learning exercise. The project is not certified.

## Architecture

Smartphone (Sensor Logger) -> C/C++ firmware -> MQTT (Mosquitto) -> Spring Boot backend -> PostgreSQL -> Angular frontend

The data source is isolated behind the `SensorSource` interface: smartphone or simulation today, real sensor (ESP32) later.

## Structure

| Folder | Content |
|---|---|
| `firmware/` | C/C++ code and unit tests |
| `backend/` | Java Spring Boot API |
| `frontend/` | Angular interface |
| `docs/` | Requirements, traceability, development plan |
| `infra/` | Service configuration (Mosquitto) |

## Run the infrastructure

```bash
cp .env.example .env
docker compose up -d
```

The backend and frontend containers will be added as those components are developed.

## Progress

- [x] Week 1: repository, infrastructure, requirements
- [ ] Week 2: firmware, tests, static analysis
- [ ] Week 3: Java backend
- [ ] Week 4: frontend, documentation
