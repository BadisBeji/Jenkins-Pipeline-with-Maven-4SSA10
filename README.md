# spring-boot-devops — Atelier 3 : CD avec Jenkinsfile

Backend Spring Boot (Java 17) construit, testé, publié dans un registre privé puis déployé avec Docker.

## Étapes du pipeline

| Étape | Rôle |
|---|---|
| Git | Récupère le code |
| Build & Test Maven | `mvn clean package` (tests sur H2 en mémoire) |
| Docker Build | Construit `backend-app:latest` |
| Docker Push | Authentification (credential Jenkins `registry-creds`) puis push vers `localhost:5001` |
| Déploiement MySQL | Lance le conteneur `mysql` sur le réseau `backend-net` |
| Déploiement backend-app | Arrête et supprime l'ancien conteneur, pull, puis run |
| Vérification avec logs | `docker ps`, `docker logs backend-app`, appel de l'API |

## Commandes Docker utilisées

`docker build`, `docker login`, `docker tag`, `docker push`, `docker network create`, `docker run`,
`docker stop`, `docker rm`, `docker pull`, `docker ps`, `docker logs`, `docker logout`.

L'API répond sur http://localhost:8088/projet/all.
