# Installation

## Prérequis

- [Git](https://git-scm.com/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)

## Lancer toute la pile

```bash
git clone https://github.com/Ahmedht69/projet-rendez-vous.git
cd projet-rendez-vous
docker compose up -d --build
docker compose ps
```

Au premier démarrage, l'application crée ses tables et des données de démonstration. Les six conteneurs doivent être « running », et `app` et `db` « healthy ».

## Adresses

| Service | Adresse | Accès |
|---|---|---|
| Application | http://localhost:5000 | voir les comptes ci-dessous |
| Prometheus | http://localhost:9090 | libre |
| Alertmanager | http://localhost:9093 | libre |
| Grafana | http://localhost:3000 | lecture libre, `admin` / `admin` pour modifier |
| Mailpit | http://localhost:8025 | libre |

## Comptes de démonstration

| Rôle | E-mail | Mot de passe |
|---|---|---|
| Cabinet | `admin@planirdv.local` | `Admin123!` |
| Patient | `sara@planirdv.local` | `Client123!` |

## Commandes utiles

```bash
docker compose logs -f app     # suivre les logs de l'application
docker compose stop db         # simuler une panne de la base
docker compose start db        # la relancer
docker compose down            # tout arrêter (les données restent)
docker compose down -v         # tout arrêter et effacer les données
```

## Lancer les tests en local

```bash
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt -r requirements-dev.txt
.venv\Scripts\python -m pytest --cov=app
```
