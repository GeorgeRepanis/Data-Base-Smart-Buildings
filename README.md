# Data-Base-Smart-Buildings
SmartBuildingsDB — Relational database design for IoT-enabled smart building complexes (sites/buildings/units), assets (systems/devices/sensors/energy meters), time-series readings, and maintenance task management with example SQL queries.

# SmartBuildingsDB

A database design project for managing **smart building complexes** and their IoT ecosystem: buildings/units/residents, installed systems and devices, sensor & energy-meter readings, and maintenance workflows (tasks + technician assignments).

## What this project covers
- **Facility hierarchy**: Site → Building → Unit → Resident
- **IoT assets**: System → Device → (Sensors, Energy Meters)
- **Time-series data**: Sensor readings & energy readings with timestamps
- **Maintenance operations**: Tasks linked to assets and assigned to technicians

## Data model overview (high level)
- **Site**: location and identity of a complex (country/city/street/zip)
- **Building**: belongs to a site (type, area, floors, year built)
- **Unit**: apartments/offices inside a building (floor + door)
- **Resident**: occupants linked to a unit
- **System**: building-level or unit-level systems (e.g., HVAC, elevators, lighting)
- **Device**: belongs to a system (type/model/manufacturer, IP, serial, firmware)
- **Sensor**: belongs to a device (type/model/manufacturer, serial)
- **Energy Meter**: belongs to a device (model/manufacturer, serial)
- **Sensor Reading / Energy Reading**: value + timestamp per sensor/meter
- **Task (supertype)**: a maintenance ticket (priority, status, deadline, timestamps, comments)
  - Subtypes (depending on implementation in your schema/report):
    - `System_Task`
    - `Device_Task` (e.g., warranty eligibility, part replaced, firmware update flags)
    - `Sensor_Task` (e.g., calibration/cleaning actions, last valid reading reference)
    - `Energy_Meter_Task`
- **Technician** and **Assigned_to**: task assignment (supports one-to-many or many-to-many depending on constraints)

## Repository files
- `Final.drawio.png` — ER/EER-style diagram (conceptual model)
- `Final.png` — relational schema diagram (tables + keys)
- `SmartBuildingsDB.docx` — full project report
- `SmartBuildingsDB 2.pdf` — report export / final document
- `query1.sql` … `query6.sql` — example SQL queries (analytics + maintenance workflows)

## Example queries included
- **query1.sql**: High-priority *device tasks* for a specific building (includes device model/type + task flags)
- **query2.sql**: Temperature sensor readings above a threshold for a specific system
- **query3.sql**: List a resident’s unit and related systems/devices (including device IP address)
- **query4.sql**: Devices in a building that have **both** sensors and energy meters
- **query5.sql**: High-priority tasks that are **not assigned** to any technician yet
- **query6.sql**: Count system-related tasks per building

> Tip: Most queries are parameterized by IDs (e.g., `building_id`, `system_id`) — change them to match your dataset.

## How to run (generic)
1. Create a database in your DBMS (MySQL/MariaDB/PostgreSQL).
2. Create the tables according to the relational model (`Final.png`) and the report.
3. Load your sample data (if you have a dataset).
4. Execute the provided SQL files.

### MySQL / MariaDB example
```sql
CREATE DATABASE smart_buildings_db;
USE smart_buildings_db;

-- 1) Run your DDL (create tables) here
-- 2) Load data (optional)

-- Run a query file (from MySQL CLI):
SOURCE query1.sql;
