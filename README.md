# App Note — API

API Express et MongoDB pour créer des comptes, s’authentifier et gérer des notes. Les points d’entrée sont `/api/auth` et `/api/notes`.

## Structure

- `src/server.js` : démarrage du serveur et connexion MongoDB.
- `src/routes/`, `src/controllers/` et `src/models/` : routes, logique et modèles.

## Démarrage

Installe les dépendances avec `npm ci`, renseigne `MONGO_URI` dans un `.env` local (et les paramètres d’authentification attendus par le contrôleur), puis lance `npm run dev`. Le serveur écoute sur le port 5000.
