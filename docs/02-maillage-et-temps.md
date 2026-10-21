# Architecture Zigbee, maillage et synchronisation

## Topologie
Une centrale **coordonateur Zigbee unique** gère un réseau PAN IEEE 802.15.4. Chaque unité de place équipée d'un ESP32-C6, si alimentée durablement et configurée comme **routeur Zigbee**, peut participer à la retransmission. Un **end device** ne relaie pas. Le routage n'est pas obligatoirement P10 → P9 → … → P1 : il est déterminé par la topologie et la qualité de liaison.

```text
                         [CENTRALE / COORDONATEUR]
                          /     |          \\
                       P01----P02----P03----P04----P05
                        |    /  |       /      \\   |
                       P06----P07----P08----P09----P10
                         réseau illustratif, liens non garantis
```

Sur une maquette de seulement 70 cm de large, **la centrale peut probablement joindre directement les 10 stations** ; le maillage doit donc être considéré comme une **fonction à démontrer par essai de masquage / éloignement / affaiblissement radio**, et non comme un besoin prouvé par la distance sur le plateau.

## Interférences radio
À 2,45 GHz, λ ≈ 0,1224 m et **FSPL(dB) = 20 log10(4πd/λ)**. Le modèle d'espace libre suppose la zone lointaine et ne prédit pas convenablement les trajets très proches, l'orientation des antennes ou les réflexions de la maquette. Les collisions Zigbee dépendent aussi de l'accès CSMA/CA, des retransmissions, des rapports signal/bruit/interférence et des réseaux Wi-Fi voisins. Il n'existe pas de distance universelle en dessous de laquelle deux stations brouillent systématiquement leurs transmissions.

## NTP et cadence de mesure
**NTP** est un protocole sur IP ; il ne constitue pas directement un mécanisme de synchronisation de nœuds Zigbee natifs. Une centrale peut être mise à l'heure via NTP en IP puis diffuser une référence temporelle **applicative** à ses stations.

Pour la maquette, planning conservateur de **10 créneaux de 100 ms**, soit **un cycle de 1 seconde**. Déclenchements P01 à 0 ms, P02 à 100 ms, …, P10 à 900 ms. Les transmissions Zigbee ne doivent pas servir d'horloge de déclenchement submilliseconde sans contrôle de dérive et de gigue.

Trame indicative : `SYNC(cycle_id, epoch_ref, t0, slot_ms=100, valid_until, plan_version)`. En absence de synchronisation fraîche, un nœud cesse ses émissions ultrasonores programmées ou passe en mode sûr convenu. Autre solution à tester : commande unitaire « mesure maintenant » puis accusé de réception avant de commander la station suivante.

## Pannes à tester
Arrêt d'un routeur, arrêt de la centrale, brouillage Wi-Fi, perte de trames SYNC, réassociation et reprise automatique. L'affichage local et le comportement de sûreté doivent être définis séparément de la disponibilité de la supervision.
