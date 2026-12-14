# Marais'R'Site – API Flask et déploiement Docker

Partie **API** et **conteneurisation** du projet Marais'R'Site, une application web de surveillance de la qualité de l'air, réalisée en équipe dans le cadre du BTS CIEL option Informatique et Réseaux (2024-2026).

Les autres parties du projet ont été réalisées par mes camarades.

## Présentation

Les mesures de qualité de l'air sont transmises en MQTT, stockées dans une base de données MariaDB, exposées par une API Flask et visualisées sous forme de graphiques avec Grafana. L'ensemble des services est déployé avec Docker Compose.

## Technologies

- **Python / Flask** : API
- **Docker et Docker Compose** : conteneurisation et déploiement
- **MariaDB** : stockage des mesures
- **phpMyAdmin** : administration de la base de données
- **Grafana** : graphiques et tableaux de bord
- **Mosquitto (MQTT)** : réception des mesures des capteurs


## Lancement

```bash
docker compose up -d
```



## Structure du dépôt

- `Dockerfile` : image de l'API Flask
- `docker-compose.yml` : définition et lancement des services
- Code de l'API Flask

## Équipe

Projet réalisé avec Antoine Séjourner et Silas Bouhallier.
