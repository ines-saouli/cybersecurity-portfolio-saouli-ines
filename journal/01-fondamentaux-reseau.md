# 🌐 Jour 01 — Fondamentaux réseau

> 28 décembre 2026 | Bachelor AIS

## 🎯 Objectif

Consolider l'adressage IPv4 et comprendre le trajet d'un paquet à travers un réseau.

## 🧪 Exercices réalisés

| Exercice | Résultat |
|---|---|
| Calcul réseau et broadcast /26 | ✅ Réussi |
| Comparaison de deux sous-réseaux /28 | ✅ Réussi |
| Choix d'un masque /30 entre deux routeurs | ✅ Compris après explication |
| Communication locale ou distante | ✅ Corrigé |
| Modèles OSI et TCP/IP | 🔄 À consolider |

## 🔍 Exemple de raisonnement

À partir de `192.168.10.70/26`, j'ai identifié les limites du sous-réseau en utilisant la représentation binaire.

```text
192.168.10.64       .65 ───────── .126       .127
    Réseau               Hôtes              Broadcast
```

J'ai ensuite étudié le chemin du paquet vers une destination distante :

```mermaid
graph LR
    A[PC source] --> B[Passerelle]
    B --> C[Hôte distant]
```

**Ce que j'ai retenu :** l'adresse IP de destination reste la même, tandis que la trame est envoyée à la MAC de la passerelle sur le premier lien.

## 📊 Suivi de progression

| Notion | État |
|---|---|
| Subnetting | 🟢 Exercices réussis |
| Rôle de la passerelle | 🟢 Compris après correction |
| MAC et IP | 🟠 À renforcer |
| TCP et UDP | 🟢 Différence comprise |
| OSI, TCP/IP et ICMP | 🟠 À revoir |

## 🚀 Prochaine étape

Réviser le switching, les VLAN et les mécanismes de communication au niveau de la couche 2.
