# Simple Docker Compose Test

This is a basic test project designed to quickly set up a full-stack environment using Docker Compose.

## Services Included

This setup includes three main services running on an internal network (`app-net`):
* **db**: A PostgreSQL 15 database for data storage (persisted via a local volume).
* **api**: A Node.js 22 container for the backend application.
* **web**: An Nginx web server acting as a frontend or reverse proxy.

## Prerequisites

Make sure you have Docker and the modern Docker Compose plugin (V2) installed on your machine.

## How to Use

1. **Start the environment:**
   Open your terminal in the folder containing the `docker-compose.yml` file and run:
   ```bash
   docker compose up -d
   ```
   This will download the necessary images, create the network and volumes, and start the containers in the background.

2. **Access the services:**
   * API: `http://localhost:3000`
   * Web Server: `http://localhost:5000`

3. **Stop the environment:**
   When you are done testing or when the professor finishes reviewing, you can cleanly stop and remove the containers by running:
   ```bash
   docker compose down
   ```