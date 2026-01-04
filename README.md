# Microservices Architecture Project

## Objectif

Ce projet a pour objectif de démontrer une architecture microservices complète utilisant Spring Cloud. Il implémente un système de gestion de voitures et de clients avec les composants suivants :

- **Eureka Server** : Service de découverte et d'enregistrement des microservices
- **API Gateway** : Point d'entrée unique pour toutes les requêtes, utilisant Spring Cloud Gateway
- **Client Service** : Microservice dédié à la gestion des clients
- **Voiture Service** : Microservice dédié à la gestion des voitures, qui communique avec le Client Service pour enrichir les données

L'objectif principal est de mettre en pratique les concepts de microservices, la communication inter-services via REST, la découverte de services avec Eureka, et le routage via une API Gateway.

## Screenshots

### Image 1

![Screenshot 1](Screens/1.png)

Cette capture d'écran montre l'interface du serveur Eureka avec les services enregistrés. On peut voir les différents microservices (CLIENT-SERVICE, SERVICE-CLIENT, GATEWAY) qui sont actuellement disponibles et enregistrés dans le serveur de découverte.

### Image 2

![Screenshot 2](Screens/2.png)

### Image 3

![Screenshot 3](Screens/3.png)

