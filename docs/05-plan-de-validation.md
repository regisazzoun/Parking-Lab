# Plan d'essais et critères de validation — V2.1

Tous les critères ci-dessous sont des **objectifs de recette proposés**, pas des résultats de tests.

| ID | Essai | Mesure | Objectif provisoire |
|---|---|---|---|
| E01 | Réseau Zigbee, 10 stations | Réception des rapports sur 24 h | ≥ 99 % |
| E02 | Occupation / libération | 100 cycles par place | ≥ 99 % de décisions correctes |
| E03 | Ultrason simultané puis séquencé | Faux positifs sur 1000 cycles | 0 faux positif induit en mode séquencé |
| E04 | Extinction d'un routeur | Temps et qualité de rétablissement | Mesurer / documenter |
| E05 | SYNC retardée ou perdue | Triggers hors créneau | Aucun |
| E06 | Trafic Wi-Fi 2,4 GHz voisin | Pertes, latence, retries | Caractériser |
| E07 | Redémarrage stations/centrale | État initial et reprise | INCONNU avant première mesure valide |

## Mesures de géométrie
Mesurer en priorité l'écho à vide à 150 mm, avec miniature à hauteur connue, puis comparer P1–P2, P1–P5, P1–P10, en conditions isolées et en émissions simultanées. Photographier l'implantation, enregistrer mesures brutes, états filtrés et horodatages.

## Traçabilité
Pour chaque essai : date, version du firmware, identifiant station, modèle exact de carte et de capteur, distance/hauteur, alimentation, canal Zigbee, résultats et anomalies.
