# 🗳️ Application de Vote Distribuée

Une application de vote en temps réel construite avec une architecture microservices et orchestrée via Docker Compose.

## 📋 Description

Cette application permet aux utilisateurs de voter pour leur outil DevOps préféré parmi :
- **Ansible**
- **Chef**
- **Puppet**
- **SaltStack**

Les résultats sont affichés en temps réel grâce à WebSockets.

## 🏗️ Architecture

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│    Poll     │────▶│    Redis    │◀────│   Worker    │
│  (Python)   │     │   (Cache)   │     │   (Java)    │
│   :5000     │     │             │     │             │
└─────────────┘     └─────────────┘     └──────┬──────┘
                                               │
                                               ▼
                    ┌─────────────┐     ┌─────────────┐
                    │   Result    │◀────│  PostgreSQL │
                    │  (Node.js)  │     │    (DB)     │
                    │   :5001     │     │             │
                    └─────────────┘     └─────────────┘
```

### Services

| Service | Technologie | Port | Description |
|---------|-------------|------|-------------|
| **poll** | Python / Flask | 5000 | Interface de vote |
| **redis** | Redis Alpine | 6379 (interne) | File d'attente des votes |
| **worker** | Java | - | Traitement des votes |
| **db** | PostgreSQL 15 | 5432 (interne) | Stockage persistant |
| **result** | Node.js / Express | 5001 | Affichage des résultats |

### Réseaux

- `poll-tier` : Communication entre Poll et Redis
- `back-tier` : Communication entre Redis, Worker et PostgreSQL
- `result-tier` : Communication entre PostgreSQL et Result

## 🚀 Démarrage

### Prérequis

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

### Configuration

Créez un fichier `.env` à la racine du projet :

```env
POSTGRES_PORT=5432
POSTGRES_DB=votes
POSTGRES_USER=postgres
POSTGRES_PASSWORD=votre_mot_de_passe
```

### Lancement

```bash
# Construire et démarrer tous les services
docker compose up --build

# Ou en arrière-plan
docker compose up --build -d
```

### Accès

- **Interface de vote** : http://localhost:5000
- **Résultats en temps réel** : http://localhost:5001

## 🛑 Arrêt

```bash
# Arrêter les services
docker compose down

# Arrêter et supprimer les volumes (reset des données)
docker compose down -v
```

## 📁 Structure du Projet

```
.
├── compose.yml          # Configuration Docker Compose
├── schema.sql           # Schéma de la base de données
├── poll/                # Service de vote (Python)
│   ├── Dockerfile
│   ├── app.py
│   ├── requirements.txt
│   ├── templates/
│   └── static/
├── worker/              # Worker de traitement (Java)
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/
└── result/              # Service de résultats (Node.js)
    ├── Dockerfile
    ├── package.json
    ├── server.js
    └── views/
```

## 🔄 Flux de données

1. L'utilisateur vote via l'interface **Poll** (port 5000)
2. Le vote est envoyé dans la file **Redis**
3. Le **Worker** récupère le vote de Redis
4. Le Worker enregistre/met à jour le vote dans **PostgreSQL**
5. Le service **Result** interroge PostgreSQL et diffuse les résultats via WebSocket

## 🛠️ Développement

### Reconstruction d'un service spécifique

```bash
docker compose up --build poll
```

### Voir les logs

```bash
# Tous les services
docker compose logs -f

# Un service spécifique
docker compose logs -f worker
```

### Accéder à la base de données

```bash
docker compose exec db psql -U postgres -d votes
```

## 📝 Variables d'environnement

| Variable | Description | Défaut |
|----------|-------------|--------|
| `POSTGRES_HOST` | Hôte PostgreSQL | db |
| `POSTGRES_PORT` | Port PostgreSQL | 5432 |
| `POSTGRES_DB` | Nom de la base | votes |
| `POSTGRES_USER` | Utilisateur PostgreSQL | postgres |
| `POSTGRES_PASSWORD` | Mot de passe PostgreSQL | - |
| `REDIS_HOST` | Hôte Redis | redis |
| `OPTION_A` | Option de vote A | Ansible |
| `OPTION_B` | Option de vote B | Chef |
| `OPTION_C` | Option de vote C | Puppet |
| `OPTION_D` | Option de vote D | SaltStack |

---

*Projet réalisé dans le cadre d'un cours sur Docker et les architectures microservices.*

