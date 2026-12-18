# CitoyenCloud Maroc

Plateforme citoyenne d'information électorale, déployée sur une **architecture multicloud** (Azure, Render, Oracle Cloud, AWS).

> Projet de Cloud Computing – ESI, 3e année.

---

## Présentation

CitoyenCloud Maroc est une plateforme web citoyenne et neutre qui aide les Marocains à comprendre le système politique et à suivre l'actualité électorale. Elle regroupe quatre fonctionnalités :

- **Comprendre** : articles courts en darija sur les institutions, les partis, le Parlement et les élections.
- **Dashboard KPI** : indicateurs de santé et d'éducation du Maroc, avec son classement dans le monde, en Afrique et dans la région MENA.
- **Chat anonyme** : discussion en temps réel par salons thématiques, avec pseudonyme aléatoire et modération.
- **Actualités** : nouvelles lois et décisions, en particulier électorales, avec une alerte Telegram à chaque publication.

L'objectif est de mettre en œuvre et d'interconnecter des services cloud **IaaS, PaaS et FaaS** répartis sur plusieurs fournisseurs, plus que de produire une application complète.

---

## Architecture

Six services indépendants, chacun avec son fournisseur, son type de service, sa technologie et sa **base de données propre**.

```mermaid
flowchart TD
    CIT["Citoyens<br/>navigateur web"] --> WEB
    ADM["Admin<br/>connexion Firebase (jeton d'identité)"] --> WEB

    WEB["<b>1. Site web et espace admin</b><br/>Azure · PaaS (App Service Linux)<br/>React servi par Node + Express<br/>Aucune base : chaque API a la sienne"]

    ART["<b>2. Articles et partis</b><br/>Render · PaaS<br/>API Node.js, GitHub auto<br/>Base : Firestore (NoSQL managée)"]
    KPI["<b>3. API KPI</b><br/>Render · PaaS (Docker)<br/>Python + FastAPI, GitHub<br/>Base : MongoDB Atlas (DBaaS)"]
    CHAT["<b>4. Chat anonyme</b><br/>Oracle Cloud · IaaS (VM)<br/>Docker : Node.js + Socket.io, Caddy<br/>Aucune base : messages en mémoire"]

    ETL["<b>5. Collecte et entrepôt KPI</b><br/>AWS · IaaS (EC2 Paris)<br/>Docker Compose : ETL Python + health<br/>Base : PostgreSQL (volume dédié)"]
    NEWS["<b>6. Actualités</b><br/>AWS · FaaS (Lambda)<br/>2 Lambdas : API news + alerte<br/>(déclenchée par DynamoDB Streams)<br/>Base : DynamoDB (interne AWS)"]

    SRC["<b>Sources ouvertes</b><br/>Banque mondiale<br/>Our World in Data<br/>FMI (fichier WEO)"]
    TG["<b>Canal Telegram</b><br/>alerte à chaque actu"]

    WEB -- "REST HTTPS" --> ART
    WEB -- "REST HTTPS" --> KPI
    WEB -- "WebSocket (wss)" --> CHAT
    WEB -- "REST HTTPS" --> NEWS

    SRC -- "extraction 1 x / semaine" --> ETL
    ETL == "POST /kpi/ingest<br/>HTTPS + clé d'API<br/>SEUL flux cloud à cloud" ==> KPI
    NEWS -- "alerte" --> TG
```

### Types de services

| Type | Définition |
|------|------------|
| **IaaS** | machine à administrer |
| **PaaS** | plateforme gérée |
| **FaaS** | fonction événementielle |

**Une base de données par service.**

### Vue d'ensemble des services

| # | Service | Fournisseur | Type | Technologie | Base de données |
|---|---------|-------------|------|-------------|-----------------|
| 1 | Site web et espace admin | Azure | PaaS (App Service, Linux) | React servi par Node + Express | Aucune (chaque API a la sienne) |
| 2 | Articles et partis | Render | PaaS | API Node.js, déploiement GitHub automatique | Firestore (NoSQL managée, Google) |
| 3 | API KPI | Render | PaaS (Docker) | Python + FastAPI, déploiement GitHub | MongoDB Atlas (DBaaS) |
| 4 | Chat anonyme | Oracle Cloud | IaaS (VM) | Docker : Node.js + Socket.io, Caddy | Aucune (messages en mémoire) |
| 5 | Collecte et entrepôt KPI | AWS | IaaS (EC2 Paris) | Docker Compose : ETL Python + health | PostgreSQL (volume dédié) |
| 6 | Actualités | AWS | FaaS (Lambda) | 2 Lambdas : API news + alerte (déclenchée par DynamoDB Streams) | DynamoDB (interne AWS) |

Services complémentaires et externes : **Firebase Authentication** (connexion admin), **Canal Telegram** (alertes), **Sources ouvertes** (Banque mondiale, Our World in Data, FMI – fichier WEO).

---

## Fonctionnement et flux des données

### A. Consultation
1. Le citoyen ouvre le site servi par Azure App Service.
2. Le navigateur appelle l'API articles (Render), qui lit Firestore.
3. Le navigateur appelle l'API KPI (Render) pour le dashboard, et l'API actualités (Lambda).
4. Le navigateur ouvre une connexion `wss` vers le chat (Oracle Cloud) ; le serveur attribue un pseudonyme aléatoire et ne stocke aucune identité.

### B. Collecte KPI (1 fois par semaine)
5. Un `cron` lance sur EC2 le conteneur ETL, qui télécharge les indicateurs depuis les sources ouvertes.
6. L'ETL nettoie les données, contrôle leur qualité (doublons, valeurs plausibles, présence du Maroc), calcule le classement et enregistre chaque étape dans PostgreSQL.
7. L'ETL envoie le lot validé à l'API KPI en HTTPS (`POST /kpi/ingest`) avec une clé d'API ; l'API l'enregistre dans MongoDB Atlas. **C'est le seul flux de cloud à cloud.**

### C. Publication d'une actualité
8. L'administrateur se connecte avec Firebase Authentication et obtient un jeton d'identité.
9. Le site envoie l'actualité à la Lambda API avec le jeton ; elle le vérifie et écrit dans DynamoDB.
10. DynamoDB Streams déclenche la Lambda d'alerte, qui envoie le message au canal Telegram.

---

## Principes cloud native

- Services indépendants, un fournisseur et une base propre par service.
- Conteneurs Docker et services managés.
- Mise à l'échelle automatique là où la plateforme le permet.
- Configuration par variables d'environnement.
- Observabilité : point `/health` sur chaque service et journaux natifs de chaque plateforme.
- Aucun appel de base de données entre clouds.
- Offres gratuites et crédits étudiants uniquement.

---

## Sécurité et exploitation

- HTTPS partout, et `wss` pour le chat car le site est en HTTPS.
- Jeton Firebase vérifié par les API avant toute écriture ; chaque API n'accepte que l'adresse du site (CORS).
- Secrets hors du dépôt (variables d'environnement, secrets des plateformes, GitHub Secrets).
- Moindre privilège : droits IAM minimaux, groupes de sécurité fermés sauf SSH pour l'équipe, ports 80 et 443 seulement sur la VM du chat, PostgreSQL non exposé.
- Alertes de budget sur chaque compte cloud.

---

## Structure du dépôt

```
citoyen-maroc-cloud/
├── web/        # Site React + serveur Node/Express (Azure App Service)
├── articles/   # API articles et partis (Render, Firestore)
├── kpi-api/    # API KPI FastAPI (Render, Docker, MongoDB Atlas)
├── kpi-etl/    # ETL Python + PostgreSQL (AWS EC2, Docker Compose, cron)
├── chat/       # Chat anonyme Socket.io + Caddy (Oracle Cloud, Docker Compose)
├── news/       # Lambdas API actualités + alerte Telegram (AWS)
└── docs/       # Documentation et fiche technique
```

---

## Technologies

React · Node.js · Express · Socket.io · Python · FastAPI · PostgreSQL · MongoDB Atlas · Firestore · DynamoDB · Docker · Docker Compose · Caddy · Firebase Authentication · GitHub Actions

---

## Déploiement

Chaque service est déployé sur la plateforme de son fournisseur (Azure, Render, Oracle Cloud, AWS). Les services Render et Azure se redéploient automatiquement à chaque push sur `main` ; les autres services sont déployés via GitHub Actions.

Chaque dossier contient le code de son service ; la configuration passe par des variables d'environnement (jamais de secrets dans le dépôt).
