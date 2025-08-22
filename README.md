# TravelG16 – Travel Agency (Java + Database)

## Overview
TravelG16 is a **Java** project for a travel agency with a **relational database** backend.  
It manages core entities such as **destinations, packages, customers, and bookings** with full CRUD operations and search filters.

This repository contains a classic Java (Ant/NetBeans) layout:
- `src/` – application source code
- `test/` – unit tests (if available)
- `build.xml` – Ant build script
- `nbproject/` – NetBeans project metadata
- `.idea/` – IntelliJ project metadata (can be ignored)

## Features
- Create/Read/Update/Delete for destinations, packages, customers, bookings
- Search and filter by destination/date/price range
- Database persistence via JDBC (or your ORM if used)
- Basic validation and error handling
- Logs for troubleshooting

## Tech Stack
- **Java 17** (adjust if you use a different version)
- **Ant** (NetBeans) build (`build.xml`)
- **JDBC** (or JPA/Hibernate if applicable)
- **MySQL** or **PostgreSQL** (specify the one you use)

## Prerequisites
- JDK 17+
- A running database (MySQL/PostgreSQL)
- A DB user with permissions to create/read/write tables

## Database Setup
Create a database (example: `travelg16`) and run your schema script.  
If you keep SQL scripts, place them under `docs/` (e.g., `docs/schema.sql`).

## Configuration
Provide DB credentials through a properties file (recommended):
Create `src/resources/config.properties`:
