# Architecture matérielle — 10 ESP32, capteurs, LEDs et centrale

## Vue fonctionnelle
```text
  Place 01                   Place 02                     Place 10
  ┌────────────────┐         ┌────────────────┐           ┌────────────────┐
  │ ESP32-C6       │         │ ESP32-C6       │    ...    │ ESP32-C6       │
  │ HC-SR04P (*)   │         │ HC-SR04P (*)   │           │ HC-SR04P (*)   │
  │ LED rouge/verte│         │ LED rouge/verte│           │ LED rouge/verte│
  └───────┬────────┘         └───────┬────────┘           └───────┬────────┘
          ╰───────────────────────────┴······························╯
                              Zigbee / IEEE 802.15.4
                                     │
                            ┌────────▼─────────┐
                            │ CENTRALE         │
                            │ ESP32-C6 proposé │
                            │ Coordonnateur    │
                            │ Synchronisation  │
                            │ États / historique│
                            └──────────────────┘
  (*) Désignation exacte du modèle de capteur à confirmer.
```

## Principe électrique d'une station
```text
                     alimentation régulée à définir
                                │
          ┌─────────────────────┴─────────────────────┐
          │                ESP32-C6                    │
          │  GPIO TRIG ────────────────► TRIG          │
          │  GPIO ECHO ◄─ [adaptation 5V/3,3V ?] ECHO │ HC-SR04P
          │  GPIO LED1 ── R ──► LED rouge ── GND       │
          │  GPIO LED2 ── R ──► LED verte ── GND       │
          │  GND commun ────────────────► GND          │
          └───────────────────────────────────────────┘
```

**Sécurité logique :** ne jamais injecter un ECHO 5 V dans un GPIO 3,3 V. Si la sortie est réellement à 5 V, exemple indicatif de diviseur : 10 kΩ depuis ECHO et 20 kΩ vers masse, donnant ~3,33 V pour 5 V en entrée. Les niveaux électriques, la plage d'alimentation, les broches réelles et les contraintes de démarrage **restent à valider selon les références exactes**.

Pour une LED : **R = (Vcc − Vf) / I**. À 3,3 V, Vf = 2,0 V et I = 5 mA : R = 260 Ω → **270 Ω** valeur normalisée indicative. Vérifier courant admissible par GPIO et luminosité souhaitée.

## Quantités prévisionnelles
| Élément | Quantité | Statut |
|---|---:|---|
| ESP32-C6 station | 10 | Proposition compatible Zigbee natif |
| HC-SR04P / HSR04P | 10 | Référence à valider |
| LEDs rouge / verte | 10 + 10 | Convention couleur à valider |
| ESP32-C6 centrale | 1 | Proposition coordonnateur |
| Résistances, câbles, support(s) et alimentation(s) | Selon câblage | À dimensionner |

Une carte ESP32 classique sans radio IEEE 802.15.4 ne peut pas implémenter Zigbee **nativement**. ESP32-C6 proposé car il intègre IEEE 802.15.4 ; vérifier coexistence avec Wi-Fi selon le scénario final.

## Firmware de principe
Initialisation → association au réseau → réception du planning → mesure uniquement au créneau autorisé → filtrage/hystérésis → indication LED → publication des états et diagnostic. États de défaut séparés de l'occupation réelle ; numéros de séquence et heartbeat recommandés.

Sources constructeur : [ESP32-C6](https://documentation.espressif.com/esp32-c6_datasheet_en.html), [coexistence radio ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/stable/esp32c6/api-guides/coexist.html).
