# Jour 06 — Sécurisation et disponibilité réseau

**2 janvier 2027**

## Objectif

Comprendre comment contrôler les communications, maintenir une passerelle disponible et administrer les équipements à distance de façon sécurisée.

```mermaid
flowchart LR
  P["Postes"] --> S["Switch / Port Security"]
  S --> R1["Routeur actif"]
  S --> R2["Routeur standby"]
  R1 -->|"ACL de filtrage"| V["Serveurs"]
  R2 -.->|"Reprise en cas de panne"| V
  A["Poste admin"] -->|"SSH"| S
  R1 -->|"Sauvegarde TFTP"| B["Serveur de fichiers"]
```

## Exercices et résultats

| Situation | Mon raisonnement / résultat |
|---|---|
| Interdire un ping sans bloquer le web | J'ai choisi une ACL étendue pour distinguer ICMP du trafic web. |
| ACL avec un deny seul | J'ai identifié qu'il faut autoriser le trafic restant pour éviter le deny implicite. |
| Panne du routeur HSRP actif | J'ai conservé l'adresse IP virtuelle comme passerelle du PC. |
| Retour du routeur prioritaire | J'ai retrouvé la commande `standby 10 preempt` pour reprendre le rôle actif. |
| Nouvelle machine sur un port sécurisé | J'ai reconnu que la MAC inconnue n'est pas autorisée ; après correction, je sais que le mode shutdown place le port en err-disabled. |
| Interdire Telnet | J'ai revu la différence entre les lignes VTY, `login local` et `transport input ssh`. |
| Ping réussi mais sauvegarde TFTP en échec | J'ai compris qu'un ping seul ne confirme pas le fonctionnement du service. |
| Nouveau VLAN absent du PAT | J'ai identifié l'absence du réseau dans l'ACL ; après correction, j'ai distingué sélection de traduction et filtrage IP. |

## Progression

| Notion | État |
|---|---|
| ACL étendue et deny implicite | Réussi sur les scénarios |
| Passerelle virtuelle HSRP et preempt | Réussi sur les scénarios |
| Port Security et réaction à une violation | Cause identifiée ; états à consolider |
| SSH et lignes VTY | À consolider |
| Vérification de service TFTP | Distinction ICMP / transfert comprise |
| ACL de sélection PAT vs ACL de filtrage | Compris après correction |

## Prochaine étape

Tester mes connaissances sur l'ensemble des six séances à travers un examen blanc et des scénarios de dépannage. Aujourd'hui, j'ai travaillé sur des cas théoriques guidés, sans nouvelle configuration réalisée dans Packet Tracer.
