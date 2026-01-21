# Distributed Systems – Assignment 2 (2025–2026)
## Asynchronous Communication – Monitoring Microservice (RabbitMQ)

**Student:** Rafa Ioana (30243)  
**Repository:** ds2025_30243_rafa_ioana_assignment_2 (branch: assignment2)

---

## 1. Overview

Acest proiect extinde Assignment 1 prin introducerea comunicarii asincrone cu **RabbitMQ**.
Sunt simulate masuratori de la contoare inteligente (Producer), iar **Monitoring Microservice** (Consumer)
proceseaza mesajele, calculeaza consumul total pe ora si salveaza rezultatele in baza sa de date.

Componente principale (din `docker-compose.yml`):
- Reverse proxy / API gateway: **Traefik**
- Microservicii: **auth-service**, **user-service**, **device-service**, **monitoring-service**
- Broker: **RabbitMQ** (cu management UI)
- Baze de date: **PostgreSQL** (cate una per microserviciu)

Componente rulate separat (in afara docker-compose-ului):
- **Frontend (React)** – in folderul `frontend/`
- **Device Data Simulator (Java)** – in folderul `device-simulator/` (poate rula local sau in container)

---

## 2. Arhitectura (pe scurt)

### 2.1 Data Collection (asincron)
- Device Simulator publica mesaje JSON in coada `device.measurements`
- Monitoring Microservice consuma si agregheaza valori pe intervale orare
- Rezultatul este salvat in `monitoring-db`

### 2.2 Synchronization (event-based)
- Cand se adauga un **user** in User Service, se publica un eveniment de sincronizare in RabbitMQ
- Cand se adauga un **device** in Device Service, se publica un eveniment de sincronizare in RabbitMQ
- Microserviciile care au nevoie de aceste informatii consuma evenimentele si isi sincronizeaza DB-ul local

> Nota: numele cozilor / exchange-urilor poate fi verificat in codul serviciilor.

---

## 3. Rulare cu Docker (recomandat)

### Cerinte
- Docker + Docker Compose

### Start (toate serviciile din compose)
Din radacina proiectului:
```bash
docker compose up --build
```

### Acces
- **Traefik (HTTP entrypoint):** http://localhost/
- **Traefik dashboard:** http://localhost:8080
- **RabbitMQ Management UI:** http://localhost:15672  
  - user: `admin`
  - pass: `admin`

Rute prin Traefik (PathPrefix):
- `http://localhost/auth/...`  -> auth-service
- `http://localhost/users/...` -> user-service
- `http://localhost/devices/...` -> device-service
- `http://localhost/monitoring/...` -> monitoring-service

---

## 4. Frontend (React)

Frontend-ul nu este inclus in docker-compose. Rulare locala:

```bash
cd frontend
npm install
npm start
```

Aplicatia porneste, de regula, pe:
- http://localhost:3000

---

## 5. Device Data Simulator (Producer)

Simulatorul este in `device-simulator/` si citeste configurarea din `config.properties`.

### Config important (device-simulator/config.properties)
- `device.id` – device-ul simulat
- `rabbitmq.host` – daca RabbitMQ ruleaza in docker pe aceeasi masina, ramane `localhost`
- `rabbitmq.port` – 5672
- `rabbitmq.username` / `rabbitmq.password` – admin/admin
- `rabbitmq.queue` – `device.measurements`
- `interval.minutes` – interval de generare (in minute). Cerinta spune 10 minute; in proiect poate fi setat la 10.

### Rulare locala (Maven)
```bash
cd device-simulator
./mvnw -DskipTests package
java -jar target/*.jar
```

### Rulare ca imagine Docker (optional)
```bash
cd device-simulator
docker build -t device-simulator .
docker run --rm --network host device-simulator
```

---

## 6. Baze de date (PostgreSQL)

In `docker-compose.yml` exista cate un container Postgres pentru:
- `user-db` (userdb)
- `device-db` (devicedb)
- `auth-db` (authdb)
- `monitoring-db` (monitoringdb)

Conexiunile sunt facute intern (in reteaua docker `mynet`), fara port mapping public (default).

---

## 7. Fisiere utile

- `docker-compose.yml` – pornirea intregii solutii
- `reverse-proxy/` – configurare Traefik
- `device-simulator/config.properties` – configurare simulator (device id, RabbitMQ, interval)

---

## 8. Deliverables (conform cerintei)
- Readme (acest fisier)
- UML Deployment Diagram (fisier separat: `deployment_diagram.png`)
