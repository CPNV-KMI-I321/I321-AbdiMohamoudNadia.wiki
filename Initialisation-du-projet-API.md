
# Initialisation du projet API

Cette page présente la création du squelette de l'API REST avec Express.js, les dépendances utilisées ainsi que les différentes configurations réalisées.

## 1. Création du projet

Le squelette de l'application a été généré avec **Express Generator**, qui fournit une structure initiale ainsi que les fichiers et dépendances nécessaires.

```bash
npx express-generator i321-api
```

Installation des dépendances :

```bash
cd i321-api
npm install
```

La commande `npm install` installe les dépendances déclarées dans `package.json` et génère le dossier `node_modules/` ainsi que le fichier `package-lock.json`.

## 2. Modules et dépendances

### 2.1 Dépendances installées par Express Generator

| Module | Rôle |
|---|---|
| `express` | Framework permettant de développer l'API REST et de gérer les routes HTTP. |
| `morgan` | Journalisation des requêtes HTTP dans la console. |
| `debug` | Affichage des messages de débogage. |


### 2.2 Dépendances ajoutées manuellement

| Module | Rôle |
|---|---|
| `cors` | Gestion des accès Cross-Origin Resource Sharing. |
| `dotenv` | Chargement des variables d'environnement depuis le fichier `.env`. |

Installation :

```bash
npm install cors
npm install dotenv
```

### 2.3 Dépendance de développement

| Module | Rôle |
|---|---|
| `nodemon` | Redémarrage automatique du serveur lors des modifications du code. |

Installation :

```bash
npm install --save-dev nodemon
```

Nodemon est placé dans `devDependencies`, car il est utilisé uniquement pendant le développement.

### 2.4 Module natif Node.js

| Module | Rôle |
|---|---|
| `http` | Module natif de Node.js permettant de créer le serveur HTTP. |

Ce module est utilisé dans `bin/www` et ne nécessite aucune installation supplémentaire.

## 3. Structure du projet

Les principaux fichiers et dossiers de l'application sont organisés comme suit :

```text
i321-api/
│
├── bin/
│   └── www
│
├── public/
│   ├── index.html
│   └── stylesheets/
│       └── style.css
│
├── routes/
│   ├── index.js
│   └── users.js
│
├── app.js
├── package.json
├── package-lock.json
├── .env
├── .env.example
├── .gitignore
└── requests.http
```

### Rôle des principaux fichiers

| Fichier | Description |
|---|---|
| `app.js` | Configuration principale d'Express, des middlewares et des routes. |
| `bin/www` | Chargement des variables d'environnement, configuration du port et démarrage du serveur HTTP. |
| `routes/index.js` | Gestion de la route principale de bienvenue. |
| `routes/users.js` | Gestion des routes relatives aux utilisateurs. |
| `.env` | Variables d'environnement locales. |
| `.env.example` | Exemple de configuration à compléter par chaque développeur. |
| `.gitignore` | Exclusion des fichiers non destinés au dépôt Git. |
| `requests.http` | Requêtes HTTP permettant de tester l'API depuis WebStorm. |
| `package.json` | Déclaration des dépendances et des scripts npm. |
| `package-lock.json` | Enregistrement des versions exactes des dépendances installées. |

## 4. Configuration des variables d'environnement

Les paramètres de configuration sont externalisés dans un fichier `.env` afin d'éviter de coder directement les valeurs dans l'application.

Contenu du fichier `.env` :

```env
PORT=3000
CORS_ORIGIN=*
```

- `PORT` : port sur lequel le serveur écoute.
- `CORS_ORIGIN` : origine autorisée à accéder à l'API.

Le fichier `.env.example` fournit un modèle de configuration sans données confidentielles.

Le chargement des variables est effectué au début du fichier `bin/www` avec :

```javascript
require('dotenv').config();
```

Les variables deviennent ensuite accessibles avec `process.env`.

## 5. Configuration des scripts npm

Les scripts suivants ont été configurés dans `package.json` :

```json
"scripts": {
  "start": "node ./bin/www",
  "dev": "nodemon ./bin/www"
}
```

- `npm start` : démarre le serveur avec Node.js.
- `npm run dev` : démarre le serveur avec Nodemon, qui redémarre automatiquement l'application lors des modifications.

## 6. Middlewares configurés

Les middlewares suivants ont été configurés dans `app.js` :

| Middleware | Fonction |
|---|---|
| `logger('dev')` | Journalise les requêtes HTTP dans la console avec Morgan. |
| `cors()` | Configure les origines autorisées à accéder à l'API. |
| `express.json()` | Analyse les corps des requêtes au format JSON. |
| `express.urlencoded()` | Analyse les données des formulaires URL-encoded. |

## 7. Routes de l'API

Les routes suivantes ont été mises en place :

| Méthode | Endpoint | Description |
|---|---|---|
| GET | `/` | Retourne un message de bienvenue confirmant que l'API fonctionne. |
| GET | `/api/users` | Retourne la liste des utilisateurs. |

Une gestion des routes inexistantes retourne le code HTTP `404 Not Found` avec un message au format JSON.

## 8. Démarrage et tests

Démarrage du serveur :

```bash
npm start
```

Les requêtes HTTP sont regroupées dans le fichier `requests.http` et exécutées directement depuis le client HTTP intégré à WebStorm.

Tests réalisés :

| Requête | Résultat attendu |
|---|---|
| `GET /` | HTTP 200 – Message de bienvenue. |
| `GET /api/users` | HTTP 200 – Liste des utilisateurs. |
| `GET /users` | HTTP 404 – Ressource inexistante. |

## 9. Gestion des versions avec Git

Le projet est versionné avec Git et hébergé sur GitHub.

Deux branches ont été créées :

- `main` : branche principale contenant la version initiale stable du projet.
- `develop` : branche de développement créée à partir de `main`.

Les fichiers suivants sont exclus du dépôt grâce aux fichiers `.gitignore` :

- `.env` : variables d'environnement locales.
- `node_modules/` : dépendances installées.
- `.idea/` : fichiers de configuration de WebStorm.

Le fichier `.env.example` est conservé dans le dépôt afin de fournir un modèle de configuration aux autres développeurs.


