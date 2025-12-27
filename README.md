<p align="center">
  <img src="https://img.shields.io/badge/Spring%20Boot-3.2.0-brightgreen?style=for-the-badge&logo=spring-boot" alt="Spring Boot"/>
  <img src="https://img.shields.io/badge/Consul-1.22.2-pink?style=for-the-badge&logo=consul" alt="Consul"/>
  <img src="https://img.shields.io/badge/Docker-Compose-blue?style=for-the-badge&logo=docker" alt="Docker"/>
  <img src="https://img.shields.io/badge/Java-17-orange?style=for-the-badge&logo=openjdk" alt="Java"/>
</p>

<h1 align="center">🔄 Migration Eureka → Consul</h1>

<p align="center">
  <strong>Microservices avec Spring Cloud & HashiCorp Consul</strong>
</p>

<p align="center">
  <em>Un guide pratique pour migrer de Netflix Eureka vers HashiCorp Consul</em>
</p>

---

## 📚 À Propos du Projet

Ce projet démontre la **migration d'une architecture microservices** basée sur **Netflix Eureka** vers **HashiCorp Consul** pour la découverte de services. Il inclut :

- ✅ Service de gestion des **Clients**
- ✅ Service de gestion des **Voitures** (Cars)
- ✅ **API Gateway** avec routage dynamique
- ✅ **Consul** comme registre de services
- ✅ Configuration **Docker Compose** complète

---

## 🏗️ Architecture

```
                    ┌─────────────────────────────────────────┐
                    │         🟢 CONSUL (Port 8500)           │
                    │      Service Discovery & Health         │
                    └───────────────────┬─────────────────────┘
                                        │
            ┌───────────────────────────┼───────────────────────────┐
            │                           │                           │
            ▼                           ▼                           ▼
    ┌───────────────┐           ┌───────────────┐           ┌───────────────┐
    │   🌐 GATEWAY  │           │  👤 CLIENT    │           │  🚗 CAR       │
    │   Port 8888   │◄─────────►│   Port 8081   │           │   Port 8082   │
    │               │           │               │           │               │
    └───────────────┘           └───────┬───────┘           └───────┬───────┘
                                        │                           │
                                        ▼                           ▼
                                ┌───────────────┐           ┌───────────────┐
                                │   🗄️ MySQL    │           │   🗄️ MySQL    │
                                │ clientservicedb│           │ carservicedb  │
                                └───────────────┘           └───────────────┘
```

---

## 🖼️ Captures d'Écran

### 📊 Consul Dashboard - Services Enregistrés
<p align="center">
  <img src="Scrennshots/Services.png" alt="Consul Services Dashboard" width="800"/>
</p>

### 👤 Service Client - API Response
<p align="center">
  <img src="Scrennshots/Clients.png" alt="Client Service API" width="800"/>
</p>

### 🚗 Service Car - API Response
<p align="center">
  <img src="Scrennshots/Cars.png" alt="Car Service API" width="800"/>
</p>

---

## 🛠️ Technologies Utilisées

| Technologie | Version | Description |
|-------------|---------|-------------|
| ![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat&logo=spring-boot&logoColor=white) | 3.2.0 | Framework Java |
| ![Spring Cloud](https://img.shields.io/badge/-Spring%20Cloud-6DB33F?style=flat&logo=spring&logoColor=white) | 2023.0.0 | Microservices |
| ![Consul](https://img.shields.io/badge/-Consul-F24C53?style=flat&logo=consul&logoColor=white) | 1.22.2 | Service Discovery |
| ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat&logo=mysql&logoColor=white) | 8.0 | Base de données |
| ![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat&logo=docker&logoColor=white) | Latest | Conteneurisation |
| ![Java](https://img.shields.io/badge/-Java-ED8B00?style=flat&logo=openjdk&logoColor=white) | 17 | Langage |

---

## 📦 Structure du Projet

```
tp23/
├── 📁 client/                    # Service Client
│   ├── src/main/java/...
│   ├── src/main/resources/
│   │   └── application.yml      # Config Consul
│   ├── Dockerfile
│   └── pom.xml
├── 📁 car/                       # Service Voiture
│   ├── src/main/java/...
│   ├── src/main/resources/
│   │   └── application.yml      # Config Consul
│   ├── Dockerfile
│   └── pom.xml
├── 📁 gateway/                   # API Gateway
│   ├── src/main/java/...
│   ├── src/main/resources/
│   │   └── application.yml      # Config Consul + Routes
│   ├── Dockerfile
│   └── pom.xml
├── 📁 server_eureka/             # ⚠️ Ancien (non utilisé)
├── 📁 Scrennshots/               # Captures d'écran
├── 📄 docker-compose.yml         # Orchestration Docker
└── 📄 README.md
```

---

## 🚀 Démarrage Rapide

### Prérequis

- ☕ Java 17+
- 📦 Maven 3.6+
- 🐳 Docker & Docker Compose
- 🔍 Consul (pour mode local)

### 💻 Mode Local (Développement)

**1. Démarrer Consul**
```powershell
# Windows
C:\consul_1.22.2_windows_386\consul.exe agent -dev

# Linux/macOS
consul agent -dev
```

**2. Démarrer MySQL (Docker)**
```powershell
docker run -d --name mysql-consul -e MYSQL_ALLOW_EMPTY_PASSWORD=yes -p 3306:3306 mysql:8.0
```

**3. Compiler et lancer les services**
```powershell
# Client Service
cd client && mvn spring-boot:run

# Car Service (nouveau terminal)
cd car && mvn spring-boot:run

# Gateway (nouveau terminal)
cd gateway && mvn spring-boot:run
```

### 🐳 Mode Docker (Production)

```powershell
# Construire les JARs
cd client && mvn clean package -DskipTests && cd ..
cd car && mvn clean package -DskipTests && cd ..
cd gateway && mvn clean package -DskipTests && cd ..

# Lancer avec Docker Compose
docker-compose up --build -d
```

---

## 🌐 Endpoints

### Services Directs

| Service | URL | Description |
|---------|-----|-------------|
| 🟢 Consul UI | http://localhost:8500 | Dashboard Consul |
| 👤 Client | http://localhost:8081/clients | Liste des clients |
| 🚗 Car | http://localhost:8082/cars | Liste des voitures |

### Via Gateway

| Route | URL |
|-------|-----|
| Clients | http://localhost:8888/service-client/clients |
| Cars | http://localhost:8888/service-car/cars |

### Health Checks

```bash
# Vérifier la santé des services
curl http://localhost:8081/actuator/health
curl http://localhost:8082/actuator/health
curl http://localhost:8888/actuator/health
```

---

## 🔄 Migration Eureka → Consul

### Ce qui a changé

| Aspect | Avant (Eureka) | Après (Consul) |
|--------|----------------|----------------|
| **Dépendance** | `spring-cloud-starter-netflix-eureka-client` | `spring-cloud-starter-consul-discovery` |
| **Configuration** | `eureka.client.*` | `spring.cloud.consul.*` |
| **Port Serveur** | 8761 | 8500 |
| **UI Dashboard** | Eureka Dashboard | Consul UI |
| **Health Checks** | Heartbeat | HTTP/TCP checks |

### Avantages de Consul

- ✅ **Multi-datacenter** natif
- ✅ **Key/Value store** intégré
- ✅ **Health checks** avancés
- ✅ **Service mesh** ready
- ✅ **ACL** et sécurité robuste

---

## 📋 Configuration Consul (Exemple)

```yaml
spring:
  cloud:
    consul:
      host: localhost
      port: 8500
      discovery:
        service-name: SERVICE-CLIENT
        health-check-interval: 10s
```

---

## 👨‍💻 Auteur

<p align="center">
  <img src="https://img.shields.io/badge/Made%20with%20❤️%20by-Karzouz%20Saad-red?style=for-the-badge" alt="Author"/>
</p>

<p align="center">
  <strong>Karzouz Saad</strong>
</p>

<p align="center">
  <a href="https://github.com/Saadkarz">
    <img src="https://img.shields.io/badge/GitHub-Saadkarz-181717?style=flat&logo=github" alt="GitHub"/>
  </a>
</p>

---

## 📄 Licence

Ce projet est réalisé dans un cadre éducatif.

---

<p align="center">
  <strong>⭐ Si ce projet vous a aidé, n'hésitez pas à lui donner une étoile !</strong>
</p>
