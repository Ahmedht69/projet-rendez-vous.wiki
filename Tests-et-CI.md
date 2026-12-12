# Tests et CI

## Les tests

| Fichier | Tests | Ce qui est vérifié |
|---|---|---|
| `tests/test_services.py` | 15 | règles métier : créneau pris, dimanche, horaires, demi-heure, annulation à moins de 2 h |
| `tests/test_routes.py` | 12 | pages, inscription, connexion, réservation complète, 403 pour un patient sur `/admin`, 404 |
| `tests/test_monitoring.py` | 7 | `/metrics`, compteurs, routes de simulation d'erreur |

34 tests, 85 % du code couvert. Ils passent sur SQLite et sur un vrai PostgreSQL.

## Le pipeline GitHub Actions

| Étape | Ce qu'elle fait |
|---|---|
| Lint | flake8 |
| Tests unitaires | pytest sur SQLite + couverture |
| Tests d'intégration | pytest sur un service PostgreSQL 16 |
| Audit des dépendances | pip-audit |
| Monitoring | promtool, amtool, `docker compose config` |
| Image Docker | build, test de fumée (`/health`, `/metrics`), scan Trivy |
| Déploiement (simulé) | validation des manifestes Kubernetes avec kubeconform |

![Pipeline GitHub Actions réussi](https://raw.githubusercontent.com/Ahmedht69/projet-rendez-vous/main/docs/captures/38-github-actions.png)

Au premier push, l'audit des dépendances a échoué : pip-audit signalait une faille connue dans Flask 3.1.2. Flask a été mis à jour en 3.1.3, les tests relancés, et le pipeline est passé au vert.

## Sécurité

- Mots de passe hachés, jeton CSRF sur les formulaires, pages du cabinet réservées à l'administrateur.
- Secrets dans les variables d'environnement, jamais dans le code.
- Image Docker sans root, mise à jour, sans pip ; le scan Trivy ne trouve aucune faille HIGH ou CRITICAL.

## Kubernetes

Le dossier `k8s/` contient le namespace, la configuration (ConfigMap et Secret), PostgreSQL avec un volume persistant, et l'application en 2 réplicas avec des sondes readiness et liveness.

```bash
kubectl apply -f k8s/
kubectl get pods -n planirdv
```
