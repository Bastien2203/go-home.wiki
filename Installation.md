# Installation Guide 🚀

The easiest way to run `go-home` is using Docker Compose.

## 1. Prerequisites
* Docker & Docker Compose installed.
* A Linux environment is recommended for Plugins requiring host network access.

## 2. Core Setup (Required)
Create a `docker-compose.yml` file with the MQTT broker and the Core service:

```yaml
services:
  mqtt:
    image: eclipse-mosquitto:2
    container_name: gohome-mqtt
    restart: unless-stopped
    ports:
      - "1883:1883"
      - "9001:9001"
    volumes:
      - ./config:/mosquitto/config
      - /volumes/gohome/mosquitto/data:/mosquitto/data
      - /volumes/gohome/mosquitto/log:/mosquitto/log

  gohome-core:
    image: ghcr.io/bastien2203/go-home-core:latest
    container_name: gohome-core
    ports:
      - "9880:9880"
    depends_on:
      - mqtt
    volumes:
      - ./data:/app/data
    restart: unless-stopped
    environment:
      - BROKER_URL=tcp://mqtt:1883
      - SQLITE_DB_PATH=./data/gohome.db
      - API_PORT=9880
      - ENV=production
      - SESSION_SECRET=change_me_please
```
Transformer un simple README.md en un Wiki est une excellente idée pour un projet modulaire comme go-home. Un README doit être une "carte de visite", tandis qu'un Wiki est le "manuel d'utilisation complet".

Voici une proposition de structure pour organiser ton Wiki, en découpant ton contenu actuel de manière logique et scalable.
🧱 La Structure (Menu latéral)

Dans un Wiki GitHub (ou autre), tu as une barre latérale (_Sidebar.md). Voici l'arborescence recommandée :

    Home (Accueil & Architecture)

    Installation (Core & MQTT)

    Plugins

        Bluetooth Scanner

        HomeKit Adapter

    Configuration (Variables d'env)

    Roadmap (TODOs)

📄 Contenu des pages

Voici comment répartir ton texte actuel dans ces pages.
1. Page: Home (L'accueil)

C'est la page par défaut. Elle doit être très simple.
Markdown

# Welcome to go-home 🏠

**go-home** is a lightweight bridge for home devices written in Go. It is designed to be modular, fast, and easy to deploy using Docker.

## Architecture
The system consists of two main parts:
1.  **Core Service**: Manages the state and logic.
2.  **Plugins**: Optional services (Bluetooth, HomeKit, etc.) that communicate via MQTT.



👉 **Ready to start? Go to the [[Installation]] page.**

2. Page: Installation

Ici, on ne met que le strict nécessaire pour avoir le système "en vie" (Core + MQTT).
Markdown

# Installation Guide 🚀

The easiest way to run `go-home` is using Docker Compose.

## 1. Prerequisites
* Docker & Docker Compose installed.
* A Linux environment is recommended for Plugins requiring host network access.

## 2. Core Setup (Required)
Create a `docker-compose.yml` file with the MQTT broker and the Core service:

```yaml
services:
  mqtt:
    image: eclipse-mosquitto:2
    container_name: gohome-mqtt
    restart: unless-stopped
    ports:
      - "1883:1883"
      - "9001:9001"
    volumes:
      - ./config:/mosquitto/config
      - /volumes/gohome/mosquitto/data:/mosquitto/data
      - /volumes/gohome/mosquitto/log:/mosquitto/log

  gohome-core:
    image: ghcr.io/bastien2203/go-home-core:latest
    container_name: gohome-core
    ports:
      - "9880:9880"
    depends_on:
      - mqtt
    volumes:
      - ./data:/app/data
    restart: unless-stopped
    environment:
      - BROKER_URL=tcp://mqtt:1883
      - SQLITE_DB_PATH=./data/gohome.db
      - API_PORT=9880
      - ENV=production
      - SESSION_SECRET=change_me_please
```

## 3. Mosquitto Configuration

Create a file at `./config/mosquitto.conf`:

```conf
listener 1883
allow_anonymous true
persistence true
persistence_location /mosquitto/data/
log_dest file /mosquitto/log/mosquitto.log
```


Run docker-compose up -d and access the core at http://localhost:9880.