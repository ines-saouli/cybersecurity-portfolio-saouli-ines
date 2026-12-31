# Jour 04 — Routage dynamique : RIP, EIGRP, OSPF

**31 décembre 2026**

## Objectif
Distinguer les trois protocoles de routage dynamique et comprendre comment vérifier un défaut d'annonce de réseau.

## Les trois approches

| Protocole | Critère de choix revu | Vérification |
|---|---|---|
| RIP | Nombre de sauts | Route R |
| EIGRP | Bande passante et délai | Voisinage, route D |
| OSPF | Coût cumulé | Voisinage, route O |

## Mise en pratique

| Situation | Mon raisonnement | Résultat |
|---|---|---|
| Deux chemins, l'un plus court mais plus lent | RIP choisit le nombre de sauts le plus faible. | Réussi |
| Deux voisins EIGRP avec des AS différents | Ils ne peuvent pas former de voisinage. | Réussi |
| Deux processus OSPF avec des ID différents | Le numéro de processus est local. | Réussi |
| Panne du DR OSPF | Le BDR reprend son rôle. | Réussi |
| Voisinage EIGRP établi mais réseau absent | J'ai d'abord proposé la commande voisins ; j'ai ensuite appris à vérifier les lignes network et la table de routage. | Compris après correction |
| Ping entre routeurs OK mais PC distants injoignables | La liaison directe ne suffit pas à valider le routage des LAN. | Réussi |

```mermaid
flowchart TD
 A["Incident : ping LAN distant KO"] --> B["Tester la passerelle locale"]
 B --> C["Contrôler le lien de transit"]
 C --> D["Vérifier voisinage si protocole dynamique"]
 D --> E["Vérifier annonces et routes aller-retour"]
 E --> F["Retester le ping entre PC"]
```

## Progression

- **Réussi après révision :** différences RIP / EIGRP / OSPF, AS EIGRP, ID OSPF et rôle du BDR.
- **À consolider :** choisir les bonnes commandes lorsque le voisinage fonctionne mais qu'une route manque.
- **Prochain TP :** mettre en pratique ce diagnostic avec un réseau non annoncé.

Les exercices du jour ont été réalisés sur des scénarios de lecture et de dépannage, sans nouvelle maquette Packet Tracer ni test de configuration réelle.
