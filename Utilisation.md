# Utilisation

## Côté patient

Le patient crée un compte, puis choisit une consultation, un médecin, un jour et une heure encore libre. Le serveur revérifie le créneau avant d'enregistrer : deux patients ne peuvent pas prendre la même heure. Il peut annuler en ligne jusqu'à 2 h avant le rendez-vous.

![Prise de rendez-vous](https://raw.githubusercontent.com/Ahmedht69/projet-rendez-vous/main/docs/captures/07-reserver.png)

![Carnet du patient](https://raw.githubusercontent.com/Ahmedht69/projet-rendez-vous/main/docs/captures/06-mes-rendez-vous.png)

## Côté cabinet

Le compte administrateur voit la semaine du cabinet, confirme ou annule les demandes, tient le registre et gère les médecins et les consultations.

![Semaine du cabinet](https://raw.githubusercontent.com/Ahmedht69/projet-rendez-vous/main/docs/captures/11-admin-semaine.png)

![Registre des rendez-vous](https://raw.githubusercontent.com/Ahmedht69/projet-rendez-vous/main/docs/captures/12-admin-rendez-vous.png)

## Règles métier

- Ouvert du lundi au samedi, de 9 h à 18 h, créneaux de 30 minutes.
- Aucun chevauchement pour un même médecin ; un rendez-vous annulé libère sa place.
- Statuts : en attente → confirmé → terminé, ou annulé.
- Un e-mail part à la création, à la confirmation et à l'annulation.
