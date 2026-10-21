# Parking-Lab — Maquette de parking connecté

**Documentation technique V2.1 · 21 octobre 2026**

Étude et prototypage d'une maquette de **10 places** avec détection ultrasonore individuelle, voyants LEDs et remontée vers une centrale via un réseau **Zigbee**.

## Dimensions retenues à l'échelle 1:43

| Paramètre | Valeur sur la maquette |
|---|---:|
| Nombre de places | 10 |
| Place individuelle | **7 × 14 cm** |
| Largeur totale des places | **70 cm** |
| Entraxe des capteurs | **7 cm** |
| Distance axes P1 → P10 | **63 cm** |
| Hauteur expérimentale des capteurs | **15 cm** |
| Ordonnancement de départ | **10 × 100 ms = 1 s** |

> La hauteur des capteurs est un choix expérimental, **pas** une hauteur réelle réduite au 1:43. Le modèle de capteur exact, le montage et les seuils de détection restent à vérifier.

![Plan coté des dix places](figures/plan-10-places.svg)

## Sommaire technique

1. [Cahier des charges](docs/01-cahier-des-charges.md)
2. [Maillage Zigbee et temps réseau](docs/02-maillage-et-temps.md)
3. [Mise à l'échelle et calculs d'interférences](docs/03-echelle-et-interferences.md)
4. [Architecture matérielle et câblage](docs/04-architecture-materielle.md)
5. [Plan de validation](docs/05-plan-de-validation.md)
6. [Journal des décisions](docs/06-journal-decisions.md)

## Architecture retenue ou à valider

- 10 cartes ESP32, avec **ESP32-C6 proposé** car il intègre une radio IEEE 802.15.4 pour Zigbee.
- 10 capteurs de la famille **HC-SR04P / HSR04P**, références et caractéristiques à confirmer.
- LEDs locales par place, couleurs/quantités à valider.
- Centrale Zigbee avec coordonnateur et supervision ; possibilité de stations routeurs.
- Synchronisation via centrale, éventuellement synchronisée en NTP côté IP, puis planning applicatif Zigbee.

**État :** dossier de conception / hypothèses de prototypage. Aucun essai de portée ni de précision n'est présenté comme déjà réalisé.

## Sources techniques

- [ESP32-C6, documentation Espressif](https://documentation.espressif.com/esp32-c6_datasheet_en.html)
- [Coexistence Wi-Fi / IEEE 802.15.4, ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c6/api-guides/coexist.html)
