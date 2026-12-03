# Requirements

Target level (exercise only): DAL C, for training purposes. This project is not certified.

Rules: one requirement = one verifiable behavior. Each requirement must point to the code that implements it and to at least one test that verifies it.

## Firmware (C/C++)

| ID | Requirement | Code | Test | Status |
|---|---|---|---|---|
| REQ-001 | The firmware shall acquire measurements through an abstract `SensorSource` interface, independent of the data origin (smartphone, simulation, real sensor). | | | To implement |
| REQ-002 | The firmware shall publish the latest available measurement at a fixed, configurable period, 100 ms by default, with a maximum jitter of 10 ms measured on the simulated source. | | | To implement |
| REQ-003 | Each published message shall be JSON and contain: `sensor_id`, `timestamp` (UTC, milliseconds), `type`, `value`, `unit` and `sequence` (increasing counter). | | | To implement |
| REQ-004 | The firmware shall not publish an invalid measurement (NaN value or value outside the range defined for its type) and shall increment an error counter. | | | To implement |
| REQ-005 | If the connection to the MQTT broker is lost, the firmware shall attempt to reconnect every 2 seconds without blocking acquisition and without terminating. | | | To implement |
| REQ-006 | During a disconnection, the firmware shall keep at most the 100 latest measurements and discard the oldest one when the buffer is full. | | | To implement |
| REQ-007 | If the smartphone source provides no data for more than 2 seconds, the firmware shall publish a `SOURCE_TIMEOUT` status message and stop publishing measurements until data resumes. | | | To implement |
| REQ-008 | The firmware shall read its configuration (broker address, topic, period) at startup and exit with an explicit error code if it is missing or invalid. | | | To implement |

## Backend (Java Spring Boot)

| ID | Requirement | Code | Test | Status |
|---|---|---|---|---|
| REQ-009 | The backend shall subscribe to the measurement topic and store every valid message in PostgreSQL. | | | To implement |
| REQ-010 | The backend shall reject any message that does not comply with the format in REQ-003, write it to the logs and keep running. | | | To implement |
| REQ-011 | The backend shall expose a REST API returning the latest measurement and the measurement history filtered by time range. | | | To implement |
| REQ-012 | When a measurement exceeds the threshold configured for its type, the backend shall record an alert and make it available through the REST API. | | | To implement |

## Frontend (Angular), to be added in week 4

To be written together with the real-time display and the alert list (REQ-013 onwards).

## Traceability

The "Code" column will hold the file and function (e.g. `firmware/src/publisher.cpp : Publisher::tick`). The "Test" column will hold the test name (e.g. `PublisherTest.PublishesAtFixedPeriod`). The status changes to "Verified" when the test passes in continuous integration.
