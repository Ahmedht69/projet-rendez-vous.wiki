# Architecture

![Les six conteneurs](https://raw.githubusercontent.com/wiki/Ahmedht69/projet-rendez-vous/images/architecture.png)

| Conteneur | Image | Port | Rôle |
|---|---|---|---|
| app | construite depuis le `Dockerfile` | 5000 | Flask + Gunicorn, expose `/metrics` et `/health` |
| db | postgres:16-alpine | 5432 | base de données, volume `donnees-db` |
| prometheus | prom/prometheus:v2.55.1 | 9090 | lit `/metrics` toutes les 5 s, évalue les règles |
| alertmanager | prom/alertmanager:v0.27.0 | 9093 | regroupe et envoie les alertes |
| mailpit | axllent/mailpit | 8025 | boîte e-mail de test |
| grafana | grafana/grafana:11.3.0 | 3000 | tableau de bord |

Les conteneurs se parlent par leur nom de service (`db:5432`, `app:5000`, `alertmanager:9093`) sur le réseau créé par Docker Compose.

## Le chemin d'une réservation

1. Le navigateur envoie le formulaire à `/rendez-vous/nouveau` avec son jeton CSRF.
2. Gunicorn transmet la requête à Flask ; `before_request` note l'heure de début.
3. Flask-Login vérifie que le patient est connecté.
4. `reserver()` (`app/services.py`) vérifie les règles : jour ouvré, 9 h–18 h, demi-heure, pas dans le passé, pas de chevauchement.
5. SQLAlchemy enregistre le rendez-vous dans PostgreSQL ; le compteur `planirdv_rdv_crees_total` augmente.
6. Un e-mail « demande enregistrée » part vers Mailpit.
7. `after_request` compte la requête et sa durée.
8. Au plus tard 5 s après, Prometheus lit les nouveaux chiffres ; Grafana les affiche.

L'application ne pousse rien : elle garde ses compteurs en mémoire et Prometheus vient les lire. C'est pourquoi Gunicorn tourne avec un seul processus (et 8 threads) : les chiffres restent cohérents.

## Organisation du code

| Dossier | Contenu |
|---|---|
| `app/` | fabrique `create_app()`, configuration, modèles, règles métier, métriques, e-mails |
| `app/routes/` | une partie du site par fichier : accueil, connexion, patient, cabinet, API, simulation, erreurs |
| `app/templates/`, `app/static/` | pages HTML et design |
| `monitoring/` | configuration de Prometheus, Alertmanager et Grafana |
| `tests/` | les 34 tests pytest |
| `k8s/` | manifestes Kubernetes |
| `.github/workflows/ci.yml` | le pipeline |
