# Journal des décisions — Parking-Lab

| Date | Décision / hypothèse | Statut |
|---|---|---|
| 2026-10-21 | Projet de maquette de parking avec 10 emplacements et remontée centrale Zigbee | Principe arrêté |
| 2026-10-21 | 10 unités ESP32 avec capteur ultrasonore et indication par LEDs | Architecture fonctionnelle retenue |
| 2026-10-21 | Géométrie maquette **1:43**, places **7 cm × 14 cm** | Décision retenue |
| 2026-10-21 | Entraxe nominal capteurs **7 cm**, P1–P10 **63 cm**, rangée **70 cm** | Déduit du plan de principe |
| 2026-10-21 | Hauteur expérimentale des capteurs **15 cm** | Hypothèse de montage à vérifier |
| 2026-10-21 | ESP32-C6 pour Zigbee natif ; coordonnateur ESP32-C6 | Choix technique proposé, carte à confirmer |
| 2026-10-21 | HC-SR04P / HSR04P | Référence exacte à confirmer |
| 2026-10-21 | Séquencement ultrasonore **10 × 100 ms = 1 s** | Stratégie provisoire de départ |
| 2026-10-21 | NTP à la centrale, temps applicatif vers les stations | Proposition, précision à mesurer |

Les performances radio et acoustiques ne sont **pas démontrées** par les seules équations : leur validation nécessite une maquette instrumentée.
