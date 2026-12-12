# Monitoring et alertes

## Les métriques

L'application publie ses chiffres sur `/metrics` avec `prometheus_client` : requêtes par route et par code, temps de réponse (histogramme), exceptions, rendez-vous créés, annulés et confirmés, connexions réussies et échouées, e-mails envoyés, et des jauges recalculées à chaque lecture (rendez-vous par statut, base disponible).

## Prometheus

![Cibles Prometheus](https://raw.githubusercontent.com/Ahmedht69/projet-rendez-vous/main/docs/captures/30-prometheus-cibles.png)

## Les six règles d'alerte

| Alerte | Condition | Délai | Gravité |
|---|---|---|---|
| ApplicationIndisponible | `up == 0` | 30 s | critique |
| BaseDeDonneesIndisponible | `planirdv_base_disponible == 0` | 30 s | critique |
| TauxErreursEleve | plus de 5 % de réponses 5xx sur 2 min | 1 min | critique |
| LatenceElevee | 95e centile au-dessus de 1 s | 1 min | avertissement |
| EchecsConnexionNombreux | plus de 5 échecs de connexion en 5 min | — | avertissement |
| PicAnnulations | plus de 5 annulations en 10 min | — | avertissement |

Une alerte passe d'abord « pending » (condition vraie, mais pas encore assez longtemps), puis « firing ».

![Alertes dans Prometheus](https://raw.githubusercontent.com/Ahmedht69/projet-rendez-vous/main/docs/captures/31-prometheus-alertes.png)

## Alertmanager et e-mails

Alertmanager regroupe les alertes par nom et gravité, envoie les **critiques** à `astreinte@planirdv.local` et les **avertissements** à `exploitation@planirdv.local`, puis un e-mail « RESOLVED » quand le problème disparaît. Mailpit reçoit ces e-mails en local.

![E-mail d'alerte dans Mailpit](https://raw.githubusercontent.com/Ahmedht69/projet-rendez-vous/main/docs/captures/35-mailpit-alerte.png)

## Grafana

Le tableau de bord (13 panneaux) est chargé automatiquement au démarrage, depuis `monitoring/grafana/`.

![Tableau de bord Grafana](https://raw.githubusercontent.com/Ahmedht69/projet-rendez-vous/main/docs/captures/36-grafana.png)

## Déclencher les alertes

```bash
python scripts/generer_trafic.py --duree 180 --erreurs --intrusion --lenteur
```

Pour l'alerte de base de données : `docker compose stop db`, attendre 40 s, puis `docker compose start db`.
