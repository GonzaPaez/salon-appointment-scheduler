# Salon Appointment Scheduler

This repository contains my solution for the **Salon Appointment Scheduler** project from freeCodeCamp's **Relational Database** certification.

The project consists of a Bash script (`salon.sh`) that interacts with a PostgreSQL database (`salon`) to manage salon appointments.  
It allows users to select a service, provide their contact information, and schedule an appointment.

## Files

- `salon.sh` — Main Bash script that handles user input and database interaction.
- `salon.sql` — SQL file used to create and populate the PostgreSQL database.

## How to Run

1. Make sure PostgreSQL is installed and running.

2. Create the database using:
   ```bash
   psql -U postgres < salon.sql

3. ./salon.sh
