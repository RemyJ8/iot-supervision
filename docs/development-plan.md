# Simplified development plan

- **Objective**: monitor sensor measurements end to end (firmware, backend, frontend).
- **Target level (exercise)**: DAL C, with no claim of certification.
- **Standards**: MISRA C/C++ (checked with Cppcheck), requirement-based tests, statement and branch coverage.
- **Configuration management**: Git, pull requests, GitHub issues.
- **Data source**: smartphone or simulated values for now, behind the `SensorSource` interface. A real sensor (e.g. ESP32) will be added later without changing the rest of the system.
