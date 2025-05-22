**Documentation Technique : Artway**

![getartway app_](https://github.com/user-attachments/assets/05dd4268-6c32-41a9-82bb-1b788f2bd089)

**I. Introduction**

*   **Présentation du Projet :**
    *   Artway est une application mobile conçue pour recenser et rendre accessible l'information concernant les expositions artistiques et culturelles locales. Elle répond à un besoin d'accès facilité à l'art de proximité, en particulier pour les jeunes adultes et les étudiants.
    *   Le but du projet est de créer une plateforme intuitive et engageante, modernisant l'approche de l'art et valorisant la diversité des expressions artistiques contemporaines.
    *   Artway se distingue par son approche axée sur la communauté, la géolocalisation et une offre de contenus exclusifs.
*   **Public Cible :**
    *   Cette documentation technique s'adresse principalement aux développeurs impliqués dans le projet.

**II. Conception et Architecture**

*   **Architecture Globale :**
    *   L'application Artway suit une architecture client-serveur.
    *   Le client (application mobile) communique avec le serveur (API) via des requêtes HTTP.
    *   Le serveur accède à la base de données pour récupérer et stocker les données.
*   **Description Détaillée des Modules/Composants Clés :**
    *   **Application Mobile (React Native) :**
        *   Gère l'interface utilisateur, la navigation, la géolocalisation, l'affichage de la carte et la communication avec l'API.
        *   Utilise des contextes React pour gérer l'état global de l'application (position de l'utilisateur, état de la carte, etc.).
        *   Les composants UI réutilisables sont organisés dans des répertoires spécifiques.
    *   **API (Elysia.js) :**
        *   Fournit des endpoints pour accéder aux données des expositions, des utilisateurs, actualités, etc.
        *   Valide les données entrantes et sortantes à l'aide de DTOs.
        *   Gère l'authentification et l'autorisation des utilisateurs.
        *   Utilise Prisma pour interagir avec la base de données.
        *   Utiliser TypeScript pour typer les données sur l'ensemble du projet.
    *   **Base de Données (PostgreSQL/PostGIS) :**
        *   Stocke les données des expositions, des artistes, des catégories, des utilisateurs, des actualités, etc.
        *   Utilise l'extension PostGIS pour effectuer des requêtes géospatiales (par exemple, pour trouver les expositions à proximité d'une position géographique donnée).
    *   **Interface Utilisateur :**
        *   L'interface utilisateur est conçue pour être simple, intuitive et facile à utiliser sur les appareils mobiles.
        *   L'écran principal est une carte interactive affichant les expositions à proximité de l'utilisateur.
        *   Les utilisateurs peuvent rechercher, filtrer et explorer les expositions en utilisant différents critères.

**III. Tests**

*   :building_construction: :building_construction: :building_construction: :building_construction: :building_construction: 

**IV. Implémentation**

*   **IV.A. Structure du Code**
    *   **Dépôt racine :** [github.com/baptiste-jullion/getartway.app/](https://github.com/baptiste-jullion/getartway.app)
    *   **Répertoires Principaux :**
        *   `    api/`: Contient le code source de l'API et de la base de donnée.
        *   ` mobile/`: Contient le code source de l'application mobile (React Native).
        *   ` shared/`: Contient des définitions de types partagées.
        *   `website/`: Contient le code source du site web.
        *   `.github/`: Contient des configurations de workflow GitHub Actions.

*   **IV.B. API (Répertoire `api/`)**

    *   **Langage :** TypeScript (Bun.js runtime)
    *   **Framework:** Elysia.js
    *   **ORM :** Prisma
    *   **Base de données:** PostgreSQL
    *   **Structure du Code :**

        *   `src/index.ts`: Point d'entrée principal de l'API.
        *   `src/utils.ts`: Fonctions utilitaires.
        *   `src/controllers/`: Gère les routes.
        *   `src/database/`: Configuration et middlewares de la base de données.
        *   `src/dtos/`: Data Transfer Objects (DTOs) pour la validation et la documentation des données.
        *   `src/services/`: Logique métier (accès aux données, etc.).
        *   `prisma/`: Configuration de Prisma (schéma, migrations, seed).
        *   `medias/`: Images utilisées par l'API.

    *   **Scripts d'entrée (entrypoint)**
        *   `entrypoint.dev.sh`: pour le développement, exécute les migrations Prisma, le seeding de la base de données et démarre le serveur en mode watch.
        *   `entrypoint.prod.sh`: pour la production, exécute les migrations Prisma et démarre le serveur.

*   **IV.C. Application Mobile (Répertoire `mobile/`)**

    *   **Framework :** React Native (Expo)
    *   **Langage :** TypeScript
    *   **Librairies Importantes :**
        *   `@rnmapbox/maps`: Pour l'affichage de la carte.
        *   `expo-location`: Pour l'accès à la géolocalisation de l'utilisateur.
        *   `react-native-actions-sheet`: Pour l'affichage des feuilles d'actions (bottom sheets).
        *   `@elysiajs/eden`: Client Eden pour communiquer avec l'API Bun (ElysiaJS).
    *   **Structure du Code :**
        *   `App.tsx`: Composant racine de l'application.
        *   `src/contexts/`: Contextes React pour la gestion d'état global.
        *   `src/screens/`: Composants représentant les écrans de l'application.
        *   `src/components/`: Composants UI réutilisables.
        *   `src/hooks/`: Hooks React personnalisés.
        *   `assets/`: Contient les images, les icônes et les données GeoJSON pour la carte.
        *   `app.config.ts`: Contient des informations et des configurations sur l'application Mobile

*   **IV.D. Site Web (Répertoire `website/`)**

    *   :building_construction: :building_construction: :building_construction: :building_construction: :building_construction: 

**V. Infrastructure et Déploiement**

*   **V.A. Docker Compose**
    *   Utilisé pour orchestrer les services de l'API (base de données et serveur).
    *   Fichiers :
        *   `docker-compose.yml`: Définit les services (base de données PostgreSQL avec PostGIS, API), leurs dépendances, les volumes et les ports.
        *   `docker-compose.prod.yml`: Spécifique à la production (peut contenir des configurations différentes, comme des variables d'environnement).
        *   `docker-compose.override.yml`: Surcharge la configuration pour le développement local (par exemple, en montant le code source dans le conteneur).

*   **V.B. Déploiement Continu (GitHub Actions)**
    *   Un workflow GitHub Actions (`.github/workflows/deploy.yml`) est configuré pour déployer automatiquement l'API à chaque *push* sur la branche `main`.
    *   Le workflow :
        1.  Se connecte au serveur via SSH en utilisant une clé SSH stockée en tant que secret GitHub Actions.
        2.  Navigue vers le répertoire du projet.
        3.  Effectue un `git pull` pour récupérer les dernières modifications.
        4.  Exécute `docker compose down` pour arrêter les conteneurs en cours d'exécution.
        5.  Exécute `docker compose up --build -d` pour reconstruire et redémarrer les conteneurs avec le nouveau code.
    *   **Variables d'Environnement :** Les variables d'environnement spécifiques à la production (comme les clés API, les informations de connexion à la base de données) sont stockées en tant que secrets GitHub Actions et transmises au serveur via le fichier `.env.prod`.

**VI. Références**

*   [Dépôt GitHub](https://github.com/baptiste-jullion/getartway.app)
*   [Documentation de React Native](https://reactnative.dev/)
*   [Documentation d'Expo](https://docs.expo.dev/)
*   [Documentation d'Elysia.js](https://elysiajs.com/at-glance.html)
*   [Documentation de Prisma](https://www.prisma.io/docs)
*   [Documentation de Mapbox](https://docs.mapbox.com/)

Cette version est maintenant complète. N'hésitez pas si vous avez d'autres questions !