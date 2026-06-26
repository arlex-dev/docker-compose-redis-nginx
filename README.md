# 🐳 Multi-Container App — nginx + Redis + Sentinel

**Arlex | Cloud & DevOps Engineer | github.com/arlex-dev**

---

## 📋 Overview
Multi-container application using Docker Compose with nginx
as a reverse proxy, Redis for caching, and Redis Sentinel
for high availability.

---

## 🏗️ Architecture
---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Docker Compose | Multi-container orchestration |
| nginx | Reverse proxy |
| Redis | Caching layer |
| Redis Sentinel | High availability & failover |

---

## 📁 Project Structure
---

## 🚀 How to Run

```bash
# Start all containers in background
docker compose up -d

# Check running containers
docker ps

# View logs
docker compose logs -f

# Stop all containers
docker compose down
```

---

## 🔑 Key Concepts

- nginx acts as reverse proxy routing traffic to the app
- Redis handles caching to improve performance
- 3 Sentinel instances monitor Redis and handle
  automatic failover if master goes down

---

## 👤 Author
Arlex — github.com/arlex-dev
