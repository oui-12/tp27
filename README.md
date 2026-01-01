# 📚 Système de Gestion de Librairie avec Microservices

## 🌟 Aperçu

Ce projet est une application de gestion de librairie moderne basée sur une architecture microservices, offrant des fonctionnalités avancées de gestion de livres et de tarification. L'application est conçue pour être évolutive, résiliente et facile à surveiller.

## 🚀 Fonctionnalités

- **📖 Gestion des livres** : CRUD complet pour les livres
- **💰 Service de tarification** : Gestion dynamique des prix
- **⚡ Résilience** : Intégration avec Resilience4j pour la gestion des pannes
- **📊 Observabilité** : Métriques et surveillance avec Actuator
- **🔒 Gestion des accès concurrents** : Verrous de base de données pour l'intégrité des données
- **🐳 Docker** : Configuration Docker Compose pour un déploiement facile

## 🛠️ Architecture

Le projet est composé de plusieurs services :

- **book-service** (3 instances) : Service principal de gestion des livres
- **pricing-service** : Service de gestion des tarifs
- **MySQL** : Base de données relationnelle

## 🚀 Démarrage rapide

### Prérequis

- Docker et Docker Compose installés
- Java 17 ou supérieur
- Maven

### Installation

1. Clonez le dépôt :
   ```bash
   git clone [URL_DU_REPO]
   cd 27-Test-de-charge-Observabilit-Concurrence-Verrou-DB-Resilience4j-Actuator-Metrics-main
   ```

2. Lancez les services avec Docker Compose :
   ```bash
   docker-compose up --build
   ```

3. Accédez aux services :
   - Book Service 1: http://localhost:8081
   - Book Service 2: http://localhost:8083
   - Book Service 3: http://localhost:8084
   - Pricing Service: http://localhost:8082

## 📡 Endpoints API

### Book Service
- `GET /api/books` - Lister tous les livres
- `GET /api/books/{id}` - Obtenir un livre par ID
- `POST /api/books` - Créer un nouveau livre
- `PUT /api/books/{id}` - Mettre à jour un livre
- `DELETE /api/books/{id}` - Supprimer un livre

### Pricing Service
- `GET /api/prices` - Obtenir tous les prix
- `GET /api/prices/{bookId}` - Obtenir le prix d'un livre
- `POST /api/prices` - Définir un nouveau prix

## 🛡️ Résilience et Observabilité

L'application utilise :
- **Resilience4j** pour la gestion des pannes
- **Actuator** pour l'observabilité
- **Health Checks** intégrés
- **Métriques** en temps réel

## 📈 Tests de charge

Des scripts de test de charge sont disponibles dans le dossier `scripts/`.

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à ouvrir une issue ou une pull request.

## 📄 Licence

Ce projet est sous licence MIT. Voir le fichier `LICENSE` pour plus de détails.

---

Développé avec ❤️ par [Votre Nom]
