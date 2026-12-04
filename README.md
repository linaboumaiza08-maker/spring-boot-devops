# Spring Boot DevOps - Pipeline CI/CD

## Presentation

Projet realise dans le cadre du module DevOps
a ESPRIT - Annee universitaire 2026-2027.

Etudiante : Lina Boumaiza

## Objectif

Automatiser la construction, les tests, la publication
et le deploiement d'une application Spring Boot
avec Jenkins et Docker.

## Technologies

- Spring Boot 4.1.0
- Java 17
- Maven
- Jenkins
- Docker
- MySQL 8.0
- H2 pour les tests

## Etapes du pipeline

1. Checkout Git
2. Build et Test Maven
3. Docker Build
4. Docker Push vers un registre prive
5. Deploiement MySQL
6. Deploiement du backend
7. Verification des conteneurs et des logs

## Images Docker

Image locale : backend-app:latest

Registre prive : linaa12m/backend-app:latest

## Conteneurs

- mysql
- backend-app

## Configuration Jenkins

Credentials necessaires :

- dockerhub-credentials
- mysql-credentials
- mysql-root-password

Les mots de passe ne sont pas stockes dans Git.

## Infrastructure

- Reseau Docker : cd-network
- Volume persistant : cd-mysql-data
- Port backend : 8083
- Port MySQL interne : 3306

## Verification

docker ps

docker logs backend-app

curl http://192.168.33.10:8083/entreprise/all

## Tests

mvn clean verify

Les tests utilisent une base H2 en memoire.
Le deploiement utilise MySQL.

## Conclusion

Ce pipeline automatise le processus CI/CD,
depuis la recuperation du code source jusqu'a
la verification du deploiement.
