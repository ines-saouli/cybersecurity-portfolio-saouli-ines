# Jour 03 — Routage inter-VLAN et statique

**Séance rattrapée le 31 décembre 2026**

## Objectif
Revoir le rôle de la passerelle, les deux architectures inter-VLAN et la lecture d'une table de routage IPv4.

## Architecture étudiée

```mermaid
flowchart LR
  A["PC VLAN 10"] --> SW["Switch L2"]
  SW -->|"Trunk 802.1Q"| R["Routeur<br/>Sous-interfaces"]
  R -->|"VLAN 20"| SW
  SW --> B["PC VLAN 20"]
  C["PC VLAN 10"] --> L3["Switch L3<br/>SVI + ip routing"]
  L3 --> D["PC VLAN 20"]
```

J'ai revu deux modèles que j'avais déjà utilisés dans mon projet multi-sites : router-on-a-stick et routage sur switch L3.

## Mise en pratique et raisonnement

| Exercices | Résultat |
|---|---|
| Identifier la passerelle dans les deux architectures | J'ai distingué les sous-interfaces du routeur et les SVI du switch L3 après correction. |
| Construire une route statique de retour | J'ai identifié le réseau de destination ; j'ai corrigé le prochain saut pour utiliser l'IP du voisin. |
| Lire une table de routage | J'ai identifié la route correspondant au réseau distant et son prochain saut. |

```mermaid
flowchart LR
  A["LAN A<br/>192.168.10.0/24"] --- R1["R1<br/>10.0.0.1"]
  R1 ---|"10.0.0.0/30"| R2["R2<br/>10.0.0.2"]
  R2 --- B["LAN B<br/>192.168.20.0/24"]
```

## Progression

| Notion | État |
|---|---|
| Identifier la route correspondant à une IP | Réussi sur l'exercice |
| Passerelle et équipement L3 | Compris après correction |
| Prochain saut et route de retour | À consolider |
| Routes par défaut et routes résumées | Revu, à appliquer en TP |

## Prochaine étape
Vérifier dans un futur TP les routes aller/retour, le choix du prochain saut et la communication entre VLAN. Aujourd'hui, les exercices étaient guidés à partir de schémas, sans nouvelle configuration Packet Tracer.
