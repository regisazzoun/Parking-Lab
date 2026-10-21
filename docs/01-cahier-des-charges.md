# Cahier des charges — Parking-Lab V2.1

**Statut :** étude technique, 21 octobre 2026. **Maquette à l'échelle 1:43**.

## Objectif
Réaliser une maquette de parking de **10 places**, avec détection de présence par capteur ultrasonore **HC-SR04P / HSR04P (référence exacte à contrôler)**, indication lumineuse et remontée des états vers une centrale par **Zigbee**.

## Configuration prévue
- 10 stations, chacune composée d'un ESP32 compatible Zigbee (**ESP32-C6 proposé**), d'un capteur ultrasonore et de LEDs d'état.
- 1 centrale/coordonateur Zigbee avec interface de supervision à définir.
- Géométrie retenue : 10 places adjacentes de **70 × 140 mm** ; rangée de **700 mm** ; axes des capteurs espacés de **70 mm**.
- Capteurs placés **150 mm au-dessus du plateau** (hauteur expérimentale, pas mise à l'échelle réaliste de l'installation).
- États : LIBRE, OCCUPÉ, INCONNU, DÉFAUT.

## Critères de recette proposés (non encore validés)
- Mesures répétables avec et sans miniature, chaque place voisine occupée ou libre.
- Absence de déclenchements hors créneaux après perte de synchronisation.
- États conservateurs INCONNU/DÉFAUT si capteur ou réseau indisponible.
- Traçabilité des mesures brutes, des changements d'état et des pertes radio.

## Points ouverts
Modèle et tension exacts du capteur ; modèle exact des cartes ESP32 et brochage ; positionnement des transducteurs ; couleurs et nombres de LEDs ; alimentation et implantation centrale ; mécanique/supports et voie de circulation.

Voir [dimensionnement](03-echelle-et-interferences.md), [réseau](02-maillage-et-temps.md), [câblage](04-architecture-materielle.md) et [essais](05-plan-de-validation.md).
