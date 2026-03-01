# Hevo_Assignment 1
PIPELINE CREATION/DATA INGESTION/TRANSFORMATION
#OVERVIEW
This assignment demonstrates the implementation of an end to end data pipeline using:
PostgreSQL (Dockerized) as the source system
Logical Replication (CDC) using WAL
Hevo Data for ingestion and transformation
Snowflake as the cloud data warehouse

The objective was to simulate a real world production grade data pipeline including secure connectivity, change data capture, transformation, and data validation.

#Architecture Overview
Source (PostgreSQL via Docker)→ Logical Replication (WAL – CDC Enabled)→ Secure Tunnel (ngrok)→ Hevo Pipeline (Ingestion + Transformer)→ Snowflake (Raw + Modeled Data)

1.PostgreSQL Setup (Docker)
#Docker Container Creation

PostgreSQL was deployed locally using Docker:
docker run --name hevo-postgres -p 5432:5432 -e POSTGRES_USER=hevo -e POSTGRES_PASSWORD=hevo123 -e POSTGRES_DB=hevo_db -e TZ=Asia/Kolkata -d postgres:14 -c wal_level=logical -c max_replication_slots=5 -c max_wal_senders=5

Creates a PostgreSQL container
Sets database credentials
Maps container port 5432 to local machine
Runs container in detached mode

#WAL Configuration (CDC Enablement)
To enable logical replication for Change Data Capture:
ALTER SYSTEM SET wal_level = logical;
wal_level = logical allows external systems like Hevo to read change events.
Required for creating replication slots and publications.

2.Database & Table Setup
Connection established using DBeaver.

#Tables Created:
customers
orders
products
feedback

#CSV Data Import
Data was imported using DBeaver’s import wizard:
Verified delimiter
Validated column mapping
Ensured datatype compatibility
Checked timestamp formats

#Timezone Issue
A timestamp shift issue occurred during import.
Resolved by: enabling Replace legacy Timezone in dbeaver

#Feedback Table Constraint Issue
Initially, a unique constraint was applied on order_id in the feedback table.
However, CSV data contained multiple feedback entries per order.
To prevent data loss, the constraint was removed:
No data cleanup was performed as per assignment scope.
Container was restarted after applying changes.

3.Replication Setup (PostgreSQL)
Publication and replication role were created:
QUERY USED:
CREATE PUBLICATION hevo_publication FOR ALL TABLES;
CREATE ROLE hevo_rep WITH REPLICATION LOGIN PASSWORD 'hevo123';
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO hevo_rep;
GRANT USAGE ON SCHEMA public TO hevo_rep;
GRANT CONNECT ON DATABASE hevo_db TO hevo_rep;

Purpose:
Publication exposes tables for logical replication.
Replication role allows Hevo to read WAL logs.
Grants ensure proper access.


#Snowflake Setup
Database & Warehouse Configuration
QUERY USED:
CREATE DATABASE HEVO_DB;
CREATE SCHEMA RAW;
CREATE WAREHOUSE HEVO_WH
WAREHOUSE_SIZE = 'XSMALL'
AUTO_SUSPEND = 60
AUTO_RESUME = TRUE;
CREATE ROLE HEVO_ROLE;
GRANT USAGE ON WAREHOUSE HEVO_WH TO ROLE HEVO_ROLE;
GRANT USAGE ON DATABASE HEVO_DB TO ROLE HEVO_ROLE;
GRANT USAGE ON SCHEMA HEVO_DB.RAW TO ROLE HEVO_ROLE;
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA HEVO_DB.RAW TO ROLE HEVO_ROLE;

This ensures Hevo can create and load tables into Snowflake.

5.Connectivity Challenge – Local to Cloud

Since PostgreSQL was running locally, Hevo (cloud-based) could not connect directly.

Solution: ngrok TCP Tunnel
ngrok config add-authtoken <token>
ngrok tcp 5432
This generated a public TCP endpoint mapped to local port 5432.
Hevo was configured using:
ngrok host
ngrok port
Replication user
Publication name
Replication slot

6.Hevo Pipeline Setup
Source: PostgreSQL
Host: ngrok endpoint
Port: ngrok port
User: hevo_rep
Publication: hevo_publication
Replication Slot: hevo_slot
Destination: Snowflake
Account URL
Username & Password
Database: HEVO_DB
Schema: RAW
Warehouse: HEVO_WH
Pipeline was activated with continuous sync.

7.Event-Level Transformer Implementation
A Python-based transformer was implemented in Hevo.

Transformer Code
What It Does:
For orders:
Creates a new table order_events
Maps order status to event type
Keeps original orders table intact

For customers:
Extracts username from email
Adds new column before loading


8️. Validation in Snowflake
Record count validation:
SELECT COUNT(*) FROM RAW.CUSTOMERS;
SELECT COUNT(*) FROM RAW.ORDERS;
SELECT COUNT(*) FROM RAW.ORDER_EVENTS;

Column validation:
SELECT email, username FROM RAW.CUSTOMERS LIMIT 10;
Transformer results were successfully reflected in Snowflake.

##Outcome
Successfully implemented:
Dockerized source system
CDC using WAL logical replication
Secure tunnel for cloud connectivity
Hevo ingestion pipeline
Event-level transformation
Snowflake data validation
This demonstrates practical understanding of data pipeline architecture, replication mechanisms, transformation logic, and cross-system troubleshooting.






