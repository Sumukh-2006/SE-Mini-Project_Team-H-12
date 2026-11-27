<div align="center">

# 🏥 Hospital Management System

**A practical, role-based hospital workflow manager for the terminal.**

Built with C++17 and SQLite for the Software Engineering mini-project, Team H-12.

[![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?logo=sqlite&logoColor=white)](https://sqlite.org/)
[![CMake](https://img.shields.io/badge/Build-CMake-064F8C?logo=cmake&logoColor=white)](https://cmake.org/)
[![CI](https://github.com/Sumukh-2006/SE-Mini-Project_Team-H-12/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Sumukh-2006/SE-Mini-Project_Team-H-12/actions/workflows/ci.yml)

</div>

A local-first hospital management system for patient records, doctor availability, appointments, and reports. The application is a **console program**, with business rules enforced in the service layer and data stored in a local SQLite database.

> **Project scope:** This is an academic mini-project, not a production clinical system. It does not provide a web/GUI client, networked service, billing, pharmacy, online payments, or audit logging.

## What you can do

| Role | Workflows |
|---|---|
| **Admin** | Add doctors, set weekly availability, create user accounts, view appointment totals, and export reports. |
| **Receptionist** | Register and find patients, update contact details, filter doctors, and book, cancel, or reschedule appointments. |
| **Doctor** | Search patient records, view their own daily schedule, and complete their own appointments. |

Patients are managed as records; they do not have a separate login role. Appointments use 15-minute slots and are checked against doctor availability and existing bookings.

## How it fits together

The console handles interaction, the HMS service layer validates requests and enforces role permissions, and the database layer manages SQLite statements and transactions.

```mermaid
flowchart LR
    User[Admin · Receptionist · Doctor] --> Console[Console UI]
    Console --> Services[HMS services\nAuthentication · Patients · Doctors\nAppointments · Reports]
    Services --> DAL[SQLite data access\nPrepared statements · Transactions]
    DAL --> DB[(Local SQLite database)]
```

## Technologies

- **C++17** for the application and domain services
- **CMake** for configuring and building the project
- **SQLite 3** for local persistence, relational constraints, indexes, and transactional updates
- **OpenSSL Crypto** for random salts and SHA-256 password hashing
- **GoogleTest** for core unit tests; Python scripts exercise console and system behavior
- **GitHub Actions**, **cppcheck**, and **Valgrind** for the configured CI, static-analysis, and memory-check workflows

## Engineering principles

- **Layered design:** Keep console interaction, business rules, and persistence responsibilities separate.
- **Enforce permissions at the service boundary:** Role checks protect operations independently of the menu presented by the console.
- **Validate and bind input:** Validate domain data and use prepared, parameterized SQL statements rather than building queries from user input.
- **Preserve consistency:** Use database constraints and transactions for related changes; appointment booking and rescheduling either complete together or leave the prior state unchanged.
- **Make behavior testable:** Exercise rules with unit tests and verify real console flows and failure cases in the CI workflow.

### Credential-hashing note

Passwords are stored as salted SHA-256 hashes, using a random salt from OpenSSL. This follows the project's stated specification, but SHA-256 is **not** a slow password-hashing algorithm; use a dedicated password KDF and a broader security review before adapting this coursework project for real-world use.

## Build and run

On Ubuntu or another Linux environment with the development dependencies installed:

```sh
sudo apt-get update
sudo apt-get install -y build-essential cmake libsqlite3-dev libssl-dev libgtest-dev
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
./build/hms_app
```

The first run prompts you to create an administrator. The default database path is `.local/hms.db`; choose a different path with `./build/hms_app --db PATH`. For the Windows/WSL launcher and full setup details, see [Build and setup](docs/Part2/Setup.md).

## Tests and checks

```sh
ctest --test-dir build --output-on-failure
```

The repository also includes console/system checks and CI steps for cppcheck and Valgrind. See the [CI workflow](.github/workflows/ci.yml) for the full check sequence and [`deliverables/evidence/`](deliverables/evidence/) for recorded local verification results.

## Project documentation

- [Architecture overview](docs/Part2/Architecture.md) · [Implementation clarifications](docs/Part2/Deviations.md)
- [Software Requirements Specification v1.1](docs/SRS/HMS_SRS_v1.1.docx) · [Architecture and Design v1.1](docs/Architecture_Design/HMS_ArchDesign_v1.1.docx) · [Test Plan v1.1](docs/TestPlan/HMS_TestPlan_v1.1.docx)
- [Requirements traceability](deliverables/planning/Traceability.md) · [Backlog](deliverables/planning/Backlog.md) · [Delivery index](deliverables/Deliverables.md)
- [Sprint 1 demo](deliverables/videos/Sprint-1-Demo.mp4) · [Sprint 2 demo](deliverables/videos/Sprint-2-Demo.mp4)

Original v1.0 documents and project diagrams are retained alongside the updated materials.