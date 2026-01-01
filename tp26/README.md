# TP26 - Microservices Observables et Résilients

Ce projet est une adaptation du TP-26, réécrit avec des commentaires différents. Il met en œuvre deux microservices Spring Boot :

- **book-service** : gestion des livres, communication avec le service de tarification
- **pricing-service** : fournit les prix des livres

## Lancement

1. Construire les images Docker :
   ```sh
   docker-compose build
   ```
2. Démarrer les services :
   ```sh
   docker-compose up
   ```

## Architecture

- Chaque service est indépendant et communique via HTTP.
- Les configurations sont adaptées pour l'environnement Docker.

## Dossiers
- `book-service/` : code source du service de gestion des livres
- `pricing-service/` : code source du service de tarification

## Auteur
Adapté par [Votre Nom] en 2026.