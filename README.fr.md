[🇬🇧 English](README.md) · [🇫🇷 Français](README.fr.md)

# PlantDataBridge 🌱

**Fédération, normalisation, enrichissement et recherche de données de recherche végétale via BrAPI.**

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/) [![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)](https://www.java.com/) [![Spring Boot](https://img.shields.io/badge/Spring_Boot-API_REST-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot) [![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/) [![Elasticsearch](https://img.shields.io/badge/Elasticsearch-8-005571?logo=elasticsearch&logoColor=white)](https://www.elastic.co/elasticsearch)

PlantDataBridge est un prototype léger qui fédère des jeux de données hétérogènes issus de plateformes de recherche végétale exposant des endpoints BrAPI.

Le projet explore des problématiques d’interopérabilité proches de celles rencontrées dans des infrastructures telles que FAIDARE / URGI : collecter des sources distribuées, normaliser les métadonnées dans un modèle commun, enrichir les enregistrements à partir de ressources BrAPI liées, indexer les données dans Elasticsearch et les exposer via une API REST Spring Boot. Il ne vise pas à reproduire FAIDARE.

## Architecture

```mermaid
flowchart TD
  A[Sources BrAPI v2<br/>Test Server · Cassavabase] --> B[ETL Python<br/>Extraction · Validation · Normalisation · Enrichissement]
  B --> C[Modèle commun d’études<br/>Identifiants fédérés · Métadonnées · Provenance]
  C --> D[(Elasticsearch<br/>Index fédéré)]
  D --> E[API REST Spring Boot<br/>/api/health · /api/search]
```

Sources BrAPI externes (BrAPI Test Server, Cassavabase et sources futures) → ETL Python (extraction, validation, normalisation, enrichissement, provenance) → modèle commun d’études → index Elasticsearch → API REST Spring Boot.

## Technologies

- **Intégration** : Python 3, BrAPI v2, Requests, Pydantic, client Python Elasticsearch.
- **Backend** : Java 21, Spring Boot, client Java Elasticsearch, Maven.
- **Infrastructure** : Docker, Docker Compose, Elasticsearch 8 et Git.

## Fonctionnalités actuelles

- Collecte des ressources BrAPI /studies avec pagination ;
- nom et endpoint de source configurables ;
- validation et normalisation des études ;
- identifiants fédérés et conservation de la provenance ;
- enrichissement géographique via /locations/{locationDbId} ;
- récupération du pays et extraction des coordonnées GeoJSON ;
- indexation Elasticsearch en masse et multi-source ;
- recherche plein texte via Spring Boot ;
- résilience aux erreurs des API externes (reprises, délais d’attente et gestion des rejets) ;
- tests Python et Java/Maven ;
- persistance Elasticsearch via volumes Docker.

## Modèle de données fédéré

Chaque étude est convertie vers une représentation commune qui conserve notamment la source, l’identifiant d’origine, l’endpoint, le nom et la description de l’étude, le type d’étude, la culture, les informations de localisation, l’essai, le programme, les dates et les saisons.

Les identifiants suivent le format SOURCE:SOURCE_ID, par exemple Cassavabase:3637 ou BrAPITestServer:study1, afin d’éviter les collisions entre fournisseurs indépendants.

## Enrichissement géographique

Lorsqu’une étude fournit un locationDbId sans métadonnées géographiques complètes, le pipeline appelle GET /locations/{locationDbId} pour récupérer le nom de la localité, le pays, la longitude et la latitude. Les coordonnées suivent la convention GeoJSON : [longitude, latitude].

## Résultats de validation documentés

- **BrAPI Test Server** : 3 enregistrements récupérés, 3 valides, 0 rejeté et 3 indexés.
- **Cassavabase** : lors d’un test contrôlé, 2 enregistrements récupérés, 2 valides, 2 localisations enrichies et 2 indexés (durée observée : 3,92 s).
- **Index fédéré** : 5 enregistrements issus des deux sources dans l’index plant-studies-real.

Ces chiffres correspondent aux exécutions de validation documentées dans le dépôt, pas à une mesure de performance générale.

## API de recherche

Vérification de santé :

    curl http://localhost:8080/api/health

Recherche plein texte :

    curl "http://localhost:8080/api/search?q=study"

Les champs de recherche comprennent notamment le nom et la description de l’étude, le nom scientifique, la culture, les caractères, la localité, l’essai et le programme.

## Démarrage rapide

Prérequis : Docker, Docker Compose et Python 3.11+ pour le développement local de l’ETL.

    git clone https://github.com/mahdibiotech/plant-data-bridge.git
    cd plant-data-bridge
    docker compose up -d elasticsearch backend

Préparer l’environnement ETL :

    cd etl
    python -m venv .venv
    source .venv/bin/activate
    python -m pip install --upgrade pip
    python -m pip install -e .
    python -m pytest -q

Exemple de collecte depuis le serveur de test BrAPI :

    ELASTICSEARCH_URL=http://localhost:9200 ELASTICSEARCH_INDEX=plant-studies-real python -m plantbridge.cli harvest --source BrAPITestServer --base-url https://test-server.brapi.org/brapi/v2 --page-size 5 --max-pages 1

La commande python -m plantbridge.cli --help affiche les commandes disponibles (demo-index, harvest).

## Fiabilité, tests et évolutions

Le prototype gère les délais d’attente, les reprises HTTP avec backoff exponentiel, la validation avant indexation, les rejets par enregistrement et les échecs non bloquants d’enrichissement géographique. Les tests Python s’exécutent avec python -m pytest -q. Les tests Java peuvent être lancés dans le conteneur Maven documenté dans le README anglais.

Pistes d’évolution : découverte des capacités via /serverinfo, configuration YAML des sources, filtres et facettes Elasticsearch, intégration des variables d’observation, nouvelles sources BrAPI, interface Angular, rapports ETL, export en graphe de connaissances et exploration de la recherche augmentée.

## Auteur

**Mahdi Attabi** · Bioinformatique / Data Engineering · [GitHub](https://github.com/mahdibiotech)