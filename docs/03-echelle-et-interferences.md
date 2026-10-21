# Géométrie à l'échelle 1:43 et interférences ultrasonores

## Dimensions arrêtées pour la maquette
| Paramètre | Maquette | Équivalent 1:1 |
|---|---:|---:|
| Largeur d'une place | **7 cm** | 3,01 m |
| Profondeur d'une place | **14 cm** | 6,02 m |
| 10 places adjacentes | **70 cm** | 30,10 m |
| Entraxe des capteurs | **7 cm** | 3,01 m |
| P01 à P10 (9 intervalles) | **63 cm** | 27,09 m |
| Hauteur des capteurs | **15 cm** | 6,45 m, équivalent uniquement géométrique |

**Attention :** la hauteur de 15 cm est imposée par le montage expérimental, et n'est pas la transposition d'une hauteur réaliste de capteur de parking.

## Plan coté (vue de dessus, schéma de principe)

```text
                              700 mm (10 × 70 mm)
          <------------------------------------------------------------>
         ┌──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┬──────┐
         │  P1  │  P2  │  P3  │  P4  │  P5  │  P6  │  P7  │  P8  │  P9  │ P10  │
         │  ●   │  ●   │  ●   │  ●   │  ●   │  ●   │  ●   │  ●   │  ●   │  ●   │ ↑
         │      │      │      │      │      │      │      │      │      │      │ │ 140 mm
         │      │      │      │      │      │      │      │      │      │      │ ↓
         └──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┴──────┘
                   <--> axes voisins : 70 mm
         ● = axe de capteur à h = 150 mm au-dessus du plateau
         Axe P1 ↔ axe P10 = 9 × 70 mm = 630 mm
```

Le dessin n'est pas un plan de fabrication coté avec tolérances. Les axes sont centrés sur les places dans cette hypothèse de représentation ; leur position longitudinale exacte reste à préciser.

## Distances entre capteurs
Écart horizontal théorique des axes : **d(Pi,Pj) = |i−j| × 0,07 m**. Exemples : P1–P2 = 0,07 m ; P1–P5 = 0,28 m ; P1–P10 = 0,63 m.

## Temps de propagation acoustique (hypothèses à 20 °C)
Vitesse du son **c ≈ 343 m/s**. Propagation directe entre axes : **t = d/c**.

| Trajet | Distance | Temps direct |
|---|---:|---:|
| P1–P2 | 0,07 m | 0,204 ms |
| P1–P5 | 0,28 m | 0,816 ms |
| P1–P10 | 0,63 m | 1,837 ms |

Écho vertical idéal sur plateau nu à 15 cm : **t = 2 × 0,15 / 343 ≈ 0,875 ms**. Si voiture miniature haute de 4 cm sous le capteur : trajet vertical ~11 cm, **t ≈ 0,641 ms**. Ces différences sont théoriques et nécessitent des mesures réelles. Les objets latéraux et les parois peuvent créer des trajets réfléchis supplémentaires.

## Risques et mesures préconisées
La **diaphonie ultrasonore** peut survenir même si les capteurs ne sont pas alignés : un émetteur peut être entendu par un récepteur voisin ou après réflexion. L'ouverture acoustique réelle et la zone morte du **HC-SR04P/HSR04P** dépendent de la référence exacte, non encore validée. Le modèle de faisceau **r(d) = d tan(α/2)** est utile pour une première enveloppe géométrique mais ne démontre pas l'absence d'interférences.

**Décision de conception à tester :** une émission ultrasonore à la fois, par créneaux de **100 ms pour chacune des 10 places**, soit un cycle de **1 s**. La V2 initiale étudiait aussi 30 ms × 10 = 300 ms, mais ce scénario plus rapide **n'est pas retenu comme valeur de départ pour la maquette**. Un déclenchement simultané ne doit être autorisé qu'après campagne de tests.

## Références
Équations de propagation acoustique et géométrique ; valeurs calculées à partir de c = 343 m/s et de la géométrie retenue. La géométrie n'implique pas que les signaux radio ni les angles des ultrasons se réduisent d'un facteur 43.
