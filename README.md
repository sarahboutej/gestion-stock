# 📦 StockPro — Application de Gestion de Stock

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.x-green)
![Vue.js](https://img.shields.io/badge/Vue.js-3.4-brightgreen)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

Application de gestion de stock complète basée sur une architecture **microservices**, construite avec **Spring Boot 3** pour le backend et **Vue.js 3** pour le frontend.

---

## 📋 Table des matières

- [Présentation](#-présentation)
- [Architecture](#-architecture)
- [Services](#-services)
- [Stack technique](#-stack-technique)
- [Prérequis](#-prérequis)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Lancement](#-lancement)
- [Documentation API](#-documentation-api)
- [Tests](#-tests)
- [Déploiement](#-déploiement)
- [Structure du projet](#-structure-du-projet)
- [Contribuer](#-contribuer)
- [Licence](#-licence)

---

## 🎯 Présentation

StockPro permet de gérer l'intégralité du cycle de vie des stocks d'une entreprise :

- **Catalogue produits** — gestion des produits, catégories, SKU, codes-barres
- **Gestion des stocks** — niveaux par entrepôt, mouvements d'entrée/sortie/transfert
- **Alertes intelligentes** — seuils min/max, notifications temps réel (WebSocket)
- **Commandes fournisseurs** — bons de commande, réceptions, workflow d'approbation
- **Rapports & exports** — PDF, Excel, valorisation du stock, KPIs
- **Sécurité** — authentification JWT, rôles (Admin, Magasinier, Lecteur)

### Captures d'écran

```
Dashboard → KPIs, graphiques mouvements, alertes critiques
Produits  → Catalogue avec recherche, filtres, pagination
Stock     → Niveaux par entrepôt, barres de progression
Commandes → Workflow complet avec statuts
Rapports  → Exports PDF et Excel
```

---

## 🏗 Architecture

```
                        ┌─────────────────┐
                        │   Vue.js SPA    │
                        │   :3000         │
                        └────────┬────────┘
                                 │ HTTP / WebSocket
                        ┌────────▼────────┐
                        │   API Gateway   │ ← Point d'entrée unique
                        │   :8080         │   JWT · Rate Limiting · Routing
                        └────────┬────────┘
                                 │
          ┌──────────────────────┼──────────────────────┐
          │                      │                      │
 ┌────────▼────────┐   ┌────────▼────────┐   ┌────────▼────────┐
 │  Auth Service   │   │ Produit Service │   │  Stock Service  │
 │  :8081          │   │  :8082          │   │  :8083          │
 │  JWT · BCrypt   │   │  CRUD · MinIO   │   │  Kafka · Redis  │
 └─────────────────┘   └─────────────────┘   └─────────────────┘
          │                      │                      │
 ┌────────▼────────┐   ┌────────▼────────┐   ┌────────▼────────┐
 │Commande Service │   │ Rapport Service │   │Notif. Service   │
 │  :8084          │   │  :8085          │   │  :8086          │
 │  Saga Pattern   │   │  PDF · Excel    │   │  WS · Email     │
 └─────────────────┘   └─────────────────┘   └─────────────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              │                  │                  │
     ┌────────▼───┐    ┌────────▼───┐    ┌────────▼───┐
     │  Eureka    │    │   Config   │    │   Kafka    │
     │  :8761     │    │   :8888    │    │   :9092    │
     └────────────┘    └────────────┘    └────────────┘
```

### Patterns utilisés

| Pattern | Service | Description |
|---|---|---|
| API Gateway | Spring Cloud Gateway | Point d'entrée unique, JWT filter |
| Service Registry | Eureka | Découverte dynamique des services |
| Config centralisée | Spring Cloud Config | Configuration par environnement |
| Saga | Commande Service | Transactions distribuées compensatoires |
| CQRS partiel | Rapport Service | Séparation lecture/écriture via Kafka |
| Circuit Breaker | Tous services | Resilience4j — fallback automatique |
| Cache-Aside | Stock Service | Redis pour les niveaux de stock |

---

## 🔧 Services

### Backend (Spring Boot 3)

| Service | Port | Base de données | Description |
|---|---|---|---|
| `eureka-server` | 8761 | — | Service registry |
| `config-server` | 8888 | Git | Configuration centralisée |
| `api-gateway` | 8080 | Redis | Routage, JWT, rate limiting |
| `auth-service` | 8081 | PostgreSQL | Authentification, JWT, rôles |
| `produit-service` | 8082 | PostgreSQL | Catalogue produits |
| `stock-service` | 8083 | PostgreSQL + Redis | Niveaux de stock, mouvements |
| `commande-service` | 8084 | PostgreSQL | Commandes fournisseurs |
| `rapport-service` | 8085 | MongoDB | Rapports, PDF, Excel |
| `notification-service` | 8086 | PostgreSQL | Email, WebSocket |

### Frontend (Vue.js 3)

| Technologie | Usage |
|---|---|
| Vue 3 + Composition API | Framework principal |
| Pinia | State management |
| Vue Router | Navigation SPA |
| Axios + intercepteurs | Appels API + refresh token auto |
| Chart.js | Graphiques dashboard |
| STOMP/SockJS | Notifications temps réel |
| Tailwind CSS | Styles |

---

## 🛠 Stack technique

### Backend
- **Java 21** (Virtual Threads)
- **Spring Boot 3.2.x**
- **Spring Cloud 2023.x** (Gateway, Eureka, Config, OpenFeign)
- **Spring Security 6** + JWT (JJWT 0.12.x)
- **Spring Data JPA** + Hibernate
- **Apache Kafka 3.6** — messaging asynchrone
- **Flyway** — migrations base de données
- **MapStruct** — mapping DTOs
- **Resilience4j** — circuit breaker

### Bases de données
- **PostgreSQL 15** — données relationnelles
- **MongoDB 7** — rapports et agrégats
- **Redis 7** — cache et blacklist tokens

### Infrastructure
- **Docker** + **Docker Compose**
- **Kubernetes** (production)
- **MinIO** — stockage objets (images produits)
- **Apache Kafka** + Zookeeper

### Observabilité
- **Prometheus** — métriques
- **Grafana** — dashboards
- **Zipkin** — tracing distribué
- **ELK Stack** — logs centralisés (optionnel)

### Sécurité
- **Keycloak 23** (optionnel, remplace Auth Service)
- **HashiCorp Vault** (optionnel, gestion des secrets)

---

## ✅ Prérequis

```bash
# Obligatoires
Java 21+
Maven 3.9+
Docker 24+
Docker Compose 2.20+
Node.js 20+
npm 10+

# Vérifier les versions
java -version
mvn -version
docker --version
docker compose version
node --version
```

---

## 🚀 Installation

### 1. Cloner le dépôt

```bash
git clone https://github.com/ton-compte/gestion-stock.git
cd gestion-stock
```

### 2. Configurer les variables d'environnement

```bash
cp .env.example .env
```

Éditer `.env` :

```env
# Base de données
DB_USER=stockadmin
DB_PASSWORD=stockpass123

# JWT
JWT_SECRET=<générer avec: openssl rand -base64 64>

# Redis
REDIS_PASSWORD=redispass456

# MinIO
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=miniopass789

# Email
MAIL_USERNAME=notifications@monentreprise.com
MAIL_PASSWORD=motdepasseemail
```

### 3. Démarrer l'infrastructure

```bash
# Lancer PostgreSQL, MongoDB, Redis, Kafka, MinIO
docker compose up -d postgres mongodb redis kafka zookeeper minio

# Vérifier que tout est prêt
docker compose ps
```

### 4. Compiler les services Spring Boot

```bash
cd services
mvn clean package -DskipTests -q
cd ..
```

### 5. Installer le frontend

```bash
cd frontend
npm install
cd ..
```

---

## ⚙️ Configuration

### Config Server (config-repo/)

Les configurations sont dans le dossier `config-repo/` :

```
config-repo/
├── application.yml              # Config commune à tous les services
├── auth-service.yml
├── produit-service.yml
├── stock-service.yml
├── commande-service.yml
├── notification-service.yml
└── rapport-service.yml
```

### Variables importantes

```yaml
# application.yml (commun)
spring:
  kafka:
    bootstrap-servers: kafka:9092
  data:
    redis:
      host: redis
      port: 6379

# auth-service.yml
jwt:
  secret: ${JWT_SECRET}
  access-expiration: 900000    # 15 minutes
  refresh-expiration: 604800000 # 7 jours
```

---

## ▶️ Lancement

### Mode développement (recommandé)

```bash
# 1. Toute l'infrastructure en arrière-plan
docker compose up -d

# 2. Vérifier Eureka (attendre ~30s)
open http://localhost:8761

# 3. Lancer le frontend
cd frontend && npm run dev

# 4. Accéder à l'application
open http://localhost:3000
```

### Via Docker Compose (tous les services)

```bash
# Build et démarrage complet
docker compose -f docker-compose.prod.yml --env-file .env up -d

# Vérifier les logs
docker compose logs -f stock-service

# Arrêter
docker compose down
```

### Comptes par défaut

| Utilisateur | Mot de passe | Rôle |
|---|---|---|
| `admin` | `Admin@123` | ADMIN |
| `magasinier1` | `Mag@123` | MAGASINIER |
| `lecteur1` | `Lec@123` | LECTEUR |

### URLs des services

| Service | URL |
|---|---|
| Application | http://localhost:3000 |
| API Gateway | http://localhost:8080 |
| Eureka Dashboard | http://localhost:8761 |
| Grafana | http://localhost:3001 |
| MinIO Console | http://localhost:9001 |
| Zipkin | http://localhost:9411 |

---

## 📚 Documentation API

### Authentification

```bash
# Login
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"Admin@123"}'

# Réponse
{
  "accessToken":  "eyJhbGci...",
  "refreshToken": "eyJhbGci...",
  "username":     "admin",
  "roles":        ["ADMIN"]
}
```

### Exemples d'appels API

```bash
# Lister les produits
curl http://localhost:8080/api/produits \
  -H "Authorization: Bearer <token>"

# Créer un produit
curl -X POST http://localhost:8080/api/produits \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "nom": "Dell Latitude 5540",
    "sku": "SKU-DELL-001",
    "prixUnitaire": 1299.99,
    "categorieId": 1
  }'

# Entrée de stock
curl -X PATCH http://localhost:8080/api/stock/1/entree \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "quantite": 50,
    "type": "ENTREE_ACHAT",
    "motif": "Livraison Dell France",
    "reference": "BL-2026-001"
  }'

# Télécharger le rapport PDF
curl http://localhost:8080/api/rapports/export/pdf/valorisation \
  -H "Authorization: Bearer <token>" \
  --output rapport-stock.pdf
```

### Topics Kafka

| Topic | Producteur | Consommateurs |
|---|---|---|
| `stock.alerte` | Stock Service | Notification, Rapport |
| `stock.mouvement` | Stock Service | Rapport |
| `commande.creee` | Commande Service | Notification, Rapport |
| `commande.validee` | Commande Service | Notification |
| `reception.validee` | Commande Service | Stock, Notification |

---

## 🧪 Tests

### Lancer tous les tests

```bash
# Tests unitaires (rapides, ~3 min)
mvn test -pl services -Dgroups="unitaire" -q

# Tests d'intégration (avec Docker, ~8 min)
mvn test -pl services -Dgroups="integration" -q

# Tous les tests + rapport de couverture
mvn verify -pl services

# Ouvrir le rapport JaCoCo
open services/stock-service/target/site/jacoco/index.html
```

### Tests de charge (Gatling)

```bash
# Lancer la simulation complète
mvn gatling:test -pl load-tests \
  -DBASE_URL=http://localhost:8080 \
  -DUSERS_MAX=100 \
  -DRAMP_UP_SECONDS=30

# Ouvrir le rapport
open load-tests/target/gatling-reports/*/index.html
```

### Couverture minimale requise

| Service | Seuil |
|---|---|
| auth-service | 70% |
| stock-service | 70% |
| commande-service | 70% |
| produit-service | 65% |

---

## 🚢 Déploiement

### Docker Compose (staging/prod)

```bash
# Production
docker compose -f docker-compose.prod.yml \
  --env-file .env.prod \
  up -d --build

# Vérifier la santé des services
docker compose ps
curl http://localhost:8080/actuator/health
```

### Kubernetes

```bash
# Créer le namespace
kubectl apply -f k8s/namespace.yml

# Déployer toute l'infrastructure
kubectl apply -f k8s/

# Vérifier les pods
kubectl get pods -n gestion-stock

# Voir les logs d'un service
kubectl logs -f deployment/stock-service -n gestion-stock

# Scaling manuel
kubectl scale deployment stock-service \
  --replicas=3 -n gestion-stock
```

### CI/CD (GitHub Actions)

Le pipeline se déclenche automatiquement :

| Événement | Action |
|---|---|
| Pull Request | Tests unitaires + intégration + SonarQube |
| Merge sur `main` | Build Docker + déploiement Staging |
| Git tag `v*.*.*` | Déploiement Production (approbation requise) |
| Cron quotidien 3h | Scan sécurité (OWASP + Trivy) |

---

## 📁 Structure du projet

```
gestion-stock/
│
├── .github/
│   └── workflows/
│       ├── ci.yml                    # CI — tests & qualité
│       ├── cd-staging.yml            # CD — déploiement staging
│       ├── cd-production.yml         # CD — déploiement production
│       └── security-scan.yml         # Scan sécurité quotidien
│
├── config-repo/                      # Configurations centralisées
│   ├── application.yml
│   └── *-service.yml
│
├── services/                         # Tous les microservices Java
│   ├── pom.xml                       # POM parent
│   ├── eureka-server/
│   ├── config-server/
│   ├── api-gateway/
│   ├── auth-service/
│   ├── produit-service/
│   ├── stock-service/
│   ├── commande-service/
│   ├── notification-service/
│   └── rapport-service/
│
├── frontend/                         # Application Vue.js
│   ├── src/
│   │   ├── views/                    # Pages (Dashboard, Produits...)
│   │   ├── components/               # Composants réutilisables
│   │   ├── stores/                   # Pinia stores
│   │   ├── services/                 # Axios + WebSocket
│   │   └── router/                   # Vue Router
│   └── vite.config.js
│
├── load-tests/                       # Tests de charge Gatling
│   └── src/gatling/scala/
│
├── k8s/                              # Manifestes Kubernetes
│   ├── namespace.yml
│   └── */deployment.yml, service.yml, configmap.yml
│
├── monitoring/                       # Configuration observabilité
│   ├── prometheus.yml
│   ├── otel-collector.yml
│   └── grafana/dashboards/
│
├── elk/                              # ELK Stack
│   ├── logstash/pipeline/
│   └── filebeat/
│
├── vault/                            # HashiCorp Vault
│   └── scripts/init-vault.sh
│
├── docker-compose.yml                # Dev local
├── docker-compose.prod.yml           # Production
├── Dockerfile                        # Multi-stage build
├── .env.example                      # Template variables
└── Makefile                          # Raccourcis commandes
```

---

## 🤝 Contribuer

### Workflow Git

```bash
# 1. Créer une branche feature
git checkout -b feature/nom-de-la-feature

# 2. Coder + tester
mvn test -pl services/stock-service

# 3. Commit (Conventional Commits)
git commit -m "feat(stock): ajouter la gestion des transferts entre entrepôts"
git commit -m "fix(auth): corriger l'expiration des refresh tokens"
git commit -m "docs(readme): mettre à jour la section installation"

# 4. Push + Pull Request
git push origin feature/nom-de-la-feature
```

### Conventions de commit

| Préfixe | Usage |
|---|---|
| `feat` | Nouvelle fonctionnalité |
| `fix` | Correction de bug |
| `docs` | Documentation |
| `test` | Ajout/modification de tests |
| `refactor` | Refactoring sans nouvelle feature |
| `chore` | Tâches de maintenance |

### Règles de la PR

- ✅ Tous les tests passent
- ✅ Couverture de code ≥ 70%
- ✅ SonarQube Quality Gate vert
- ✅ Au moins 1 reviewer approuve
- ✅ Pas de secrets dans le code

---

## 🔐 Sécurité

En cas de découverte d'une vulnérabilité, merci de **ne pas ouvrir une issue publique** mais d'envoyer un email à : `security@monentreprise.com`

---

## 📄 Licence

Ce projet est sous licence **MIT**. Voir le fichier [LICENSE](LICENSE) pour plus de détails.

---

## 👥 Équipe

| Rôle | Contact |
|---|---|
| Développeur principal | admin@monentreprise.com |
| DevOps | devops@monentreprise.com |

---

<div align="center">

**StockPro** — Gestion de stock microservices  
Spring Boot 3 · Vue.js 3 · Kafka · Docker · Kubernetes

</div>
