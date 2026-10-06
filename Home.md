# Comparatif des hébergeurs

Bienvenue sur le Wiki du projet **Comparatif des hébergeurs**.

Ce projet a pour objectif de comparer différentes solutions d'hébergement pouvant accueillir l'application **DocuBlériot**.

DocuBlériot est un projet réalisé au **Lycée Louis Blériot** dans le cadre de la formation en **CS Cybersécurité**.

---

## Objectif du projet

L'objectif est de trouver un serveur pouvant être accessible depuis Internet et permettant d'héberger les différents services nécessaires à DocuBlériot.

Le serveur devra notamment pouvoir accueillir :

- l'application PHP
- l'API utilisée par l'application Android
- MySQL ou MariaDB
- DocuSeal
- les documents numériques
- HTTPS

L'objectif est également de pouvoir accéder à l'application depuis l'extérieur du lycée.

---

## Hébergeurs étudiés

Plusieurs fournisseurs ont été comparés :

- **OVHcloud**
- **LWS**
- **Scaleway**
- **IONOS**

Les offres sont comparées selon plusieurs critères :

- CPU
- mémoire RAM
- stockage
- débit réseau
- trafic
- prix
- localisation du serveur
- accès administrateur

---

## Architecture envisagée

```text
                         🌍 INTERNET
                              │
                              │ HTTPS
                              ▼
                    ┌──────────────────┐
                    │    SERVEUR VPS   │
                    │     🇫🇷 France    │
                    │                  │
                    │      Linux       │
                    │      PHP         │
                    │      MySQL       │
                    │      API         │
                    │     DocuSeal     │
                    │      HTTPS       │
                    └────────┬─────────┘
                             │
                  ┌──────────┴──────────┐
                  │                     │
                  ▼                     ▼
                Android                Web
              DocuBlériot           DocuBlériot