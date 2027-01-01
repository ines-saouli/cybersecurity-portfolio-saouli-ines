# Jour 05 — DHCP, NAT et PAT

**1er janvier 2027**

## Objectif

Comprendre la différence entre la configuration automatique des postes et la traduction du trafic sortant, puis analyser des incidents de connectivité.

```mermaid
flowchart LR
  A["PC sans configuration"] -->|"Discover"| R["Passerelle / relais DHCP"]
  R --> S["Serveur DHCP central"]
  S -->|"Bail et options"| A
  B["PC configuré"] --> N["Routeur PAT"]
  N -->|"IP et port traduits"| X["Serveur externe"]
```

J'ai revu deux fonctions distinctes utilisées dans mon projet multi-sites : le DHCP distribue la configuration du poste ; le PAT traduit les flux pour permettre le partage d'une adresse externe.

## Mise en pratique

| Situation | Mon raisonnement / résultat |
|---|---|
| Nouveau VLAN avec une adresse APIPA | J'ai d'abord pensé à vérifier les baux. Après correction, j'ai distingué les baux sur le serveur et le relais sur la passerelle. |
| Étape finale DORA | J'ai identifié le DHCP ACK. |
| IP et masque valides mais réseau distant injoignable | J'ai revu l'option default-router, qui distribue la passerelle. |
| 100 PC avec une IP publique | J'ai choisi PAT. |
| Commande overload | J'ai expliqué que plusieurs PC partagent l'IP de l'interface externe. |
| Un VLAN absent des traductions NAT | J'ai identifié l'ACL de sélection des sources comme vérification pertinente. |
| Entrée de traduction présente | J'ai compris après correction que cela ne prouve pas la réception d'une réponse. |

## Progression

| Notion | État |
|---|---|
| PAT, overload et ACL de sélection | Réussi sur les exercices |
| DORA | ACK identifié |
| Relais DHCP et options du bail | À consolider |
| Traduction et communication de bout en bout | Compris après correction |

## Prochaine étape

Revoir les ACL de filtrage en les distinguant des ACL de sélection NAT. Cette séance était basée sur des scénarios guidés ; je n'ai pas réalisé de nouvelle configuration Packet Tracer aujourd'hui.
