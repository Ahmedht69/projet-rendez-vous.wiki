# PlaniRDV

**Application de gestion des rendez-vous avec monitoring et alertes.**

PlaniRDV est le site de prise de rendez-vous d'un cabinet médical. Les patients réservent une demi-heure libre auprès d'un médecin ; le cabinet confirme, annule et gère son agenda. Autour de l'application, toute la chaîne DevOps : conteneurs Docker, métriques Prometheus, alertes par e-mail avec Alertmanager, tableau de bord Grafana, tests automatisés, pipeline GitHub Actions et manifestes Kubernetes.

![Page d'accueil de PlaniRDV](https://raw.githubusercontent.com/Ahmedht69/projet-rendez-vous/main/docs/captures/01-accueil.png)

## En chiffres

| | |
|---|---|
| Conteneurs | 6 : application, PostgreSQL, Prometheus, Alertmanager, Mailpit, Grafana |
| Alertes | 6 règles, envoyées par e-mail selon leur gravité |
| Tests | 34 tests pytest, 85 % du code couvert |
| Pipeline | 7 étapes GitHub Actions, toutes vertes |
| Kubernetes | 4 manifestes, 8 ressources validées |

## Les pages du wiki

1. [Installation](Installation) : lancer le projet en une commande
2. [Architecture](Architecture) : les conteneurs et le chemin d'une requête
3. [Utilisation](Utilisation) : le parcours patient et le parcours cabinet
4. [Monitoring et alertes](Monitoring-et-alertes) : métriques, règles, e-mails, Grafana
5. [Tests et CI](Tests-et-CI) : les tests, le pipeline et la sécurité
6. [Démo pas à pas](Démo-pas-à-pas) : le déroulé de la soutenance

## Le groupe

Ahmed Ntambwe · Adam Rami · Abderrahman el Brahmi · Jaafar El Ouafi
