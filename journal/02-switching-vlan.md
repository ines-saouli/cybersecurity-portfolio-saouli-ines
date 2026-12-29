# 🌐 Jour 02 — Switching et VLAN

> 29 décembre 2026 · Révisions Bachelor AIS · Cisco Packet Tracer

## 🎯 Objectif

Consolider la segmentation réseau et comprendre comment les switches assurent la connectivité et la redondance.

## 📋 Mes exercices et résultats

| Étape | Ce que j'ai réalisé | Résultat |
|---|---|---|
| Rappel IPv4 / OSI | Quiz sur les notions du jour 1 | 6/6, dont une réponse complétée après relance |
| VLAN et trunk | Création des VLAN 10 et 20, ports access et trunk sur 2 switches, sans aide | Ping réussi |
| Troubleshooting | Retrait du VLAN 10 de la liste autorisée du trunk SW2 | Cause identifiée ; ping rétabli après restauration et convergence |
| STP | Ajout d'une liaison redondante | Fa0/24 bloqué sur SW2 pour le VLAN 10 |
| EtherChannel | Agrégation LACP de Fa0/23 et Fa0/24 (commandes rappelées) | Ping réussi avec deux liens, puis avec un seul |

## 🖥️ Mise en pratique

```mermaid
graph LR
    A["PC-A<br/>192.168.10.70/26"] ---|"Access VLAN 10"| S1["SW1"]
    S1 ---|"Fa0/23 - LACP"| S2["SW2"]
    S1 ---|"Fa0/24 - LACP"| S2
    S2 ---|"Access VLAN 10"| B["PC-B<br/>192.168.10.90/26"]
```

**Test de redondance :** après la création du Port-channel, j'ai retiré le câble Fa0/24. Le ping entre les deux PC fonctionnait toujours grâce au lien Fa0/23.

## 🔍 Ce que j'ai appris du dépannage

Quand j'ai réautorisé le VLAN 10, la sortie de `show interfaces trunk` indiquait qu'il était autorisé et actif, mais pas encore en forwarding. Après avoir attendu la convergence, la connectivité est revenue.

J'ai compris qu'un trunk configuré correctement ne suffit pas toujours : il faut vérifier l'état réel du transfert des VLAN avant de modifier à nouveau la configuration.

## 📈 Ma progression

| Notion | Bilan |
|---|---|
| VLAN, access et trunk | Configuration réalisée seule |
| STP | Comportement observé dans la maquette |
| EtherChannel / LACP | Configuré avec un rappel des commandes ; redondance testée |
| DTP / VTP | Différences à mémoriser ; négociation auto/auto corrigée |
| 802.1Q | Rôle du tag VLAN revu |

**Prochaine étape :** routage inter-VLAN et routage statique.
