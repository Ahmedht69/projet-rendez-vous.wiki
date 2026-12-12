# Démo pas à pas

| # | Action | Ce qu'on montre |
|---|---|---|
| 1 | `docker compose up -d --build` puis `docker compose ps` | 6 conteneurs, `app` et `db` healthy |
| 2 | Ouvrir http://localhost:5000 | l'accueil et la prochaine heure libre |
| 3 | Se connecter en patient (`sara@planirdv.local` / `Client123!`) | le carnet du patient |
| 4 | Prendre rendez-vous | les heures libres, le récapitulatif, la demande en attente, l'e-mail dans Mailpit |
| 5 | Se connecter en cabinet (`admin@planirdv.local` / `Admin123!`) | la semaine, confirmer la demande, le registre |
| 6 | Ouvrir http://localhost:5000/metrics | les compteurs publiés par l'application |
| 7 | Prometheus → Status → Targets | les 3 cibles UP |
| 8 | Lancer `python scripts/generer_trafic.py --duree 180 --erreurs --intrusion --lenteur` | Grafana qui monte, les alertes pending puis firing |
| 9 | Ouvrir Mailpit (http://localhost:8025) | les e-mails d'alerte, critique et avertissement |
| 10 | `docker compose stop db`, attendre 40 s, puis `start db` | `/health` dégradé, alerte critique, puis e-mail RESOLVED |
| 11 | Ouvrir l'onglet Actions du dépôt | le pipeline en 7 étapes, tout vert |

Lancer le générateur de trafic 2 à 3 minutes avant de parler des alertes : une alerte doit rester vraie au moins une minute avant de passer « firing ».
