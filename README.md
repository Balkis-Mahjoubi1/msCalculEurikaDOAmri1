# msCalculEurikaDOA

Architecture microservices Spring Boot / Spring Cloud, conteneurisée avec Docker Compose, supervisée avec Prometheus et Grafana, et intégrée dans un pipeline CI/CD GitHub Actions.

## Architecture

| Service | Rôle | Port |
|---|---|---|
| Eureka-Service | Annuaire de services (découverte) | 8761 |
| Gateway-Service | Point d'entrée unique (routage) | 8181 |
| Caculatrice-Service | Calculs, résultats enregistrés dans MySQL | 8084 |
| CalculStatistique-Service | Calculs statistiques (appelle la calculatrice via Feign) | 8083 |
| MySQL 8.0 | Base de données `calculdb1` | 3307 (hôte) |

Technologies : Java 17, Spring Boot 3.5.7, Spring Cloud 2025.0.0, Maven, Docker, Docker Compose, Actuator, Micrometer, Prometheus, Grafana, GitHub Actions.

## Prérequis

- Java 17
- Docker Desktop
- Git

## Lancer le projet

### 1. Générer les JAR

Dans le dossier de chaque service :

```powershell
.\mvnw.cmd clean package -DskipTests
```

### 2. Démarrer les conteneurs

À la racine du projet :

```powershell
docker compose up -d --build
```

Attendez environ une minute que les services s'enregistrent dans Eureka.

### 3. Vérifier

```powershell
docker compose ps -a
```

## Adresses utiles

| Outil | URL |
|---|---|
| Eureka | http://localhost:8761 |
| Somme (via Gateway) | http://localhost:8181/calculatrice-service/api/calcul/somme?a=10&b=20 |
| Moyenne (via Gateway) | http://localhost:8181/calculstatistique-service/api/stats/moyenne?a=10&b=20 |
| Métriques calculatrice | http://localhost:8084/actuator/prometheus |
| Métriques statistique | http://localhost:8083/actuator/prometheus |
| Prometheus | http://localhost:9091 (cibles : `/targets`) |
| Grafana | http://localhost:3000 |

## Supervision (Prometheus et Grafana)

Les deux services de calcul exposent leurs métriques sur `/actuator/prometheus`
(dépendances `spring-boot-starter-actuator` et `micrometer-registry-prometheus`).

Lancement de Prometheus et Grafana sur le réseau `calcul-network` :

```powershell
docker run -d --name prometheus --network calcul-network -p 9091:9090 -v "${PWD}\prometheus.yml:/etc/prometheus/prometheus.yml" prom/prometheus
docker run -d --name grafana --network calcul-network -p 3000:3000 grafana/grafana
```

Dans Grafana, la source de données Prometheus utilise l'URL `http://prometheus:9090`.

Panneaux du dashboard « Monitoring Microservices » :

| Panneau | Requête PromQL |
|---|---|
| Disponibilité des microservices | `up` |
| Mémoire JVM utilisée | `sum by (job) (jvm_memory_used_bytes)` |
| Threads JVM | `jvm_threads_live_threads` |

## Pipeline CI/CD

Le fichier `.github/workflows/ci-cd.yml` se déclenche à chaque `push` sur `main`.

1. **Build** : compilation Maven des 4 services.
2. **Déploiement** : `docker compose up -d --build` sur la machine GitHub.
3. **Vérification** : appels HTTP de test via la Gateway (somme et moyenne).
4. **Release** : construction et publication des images sur GitHub Container Registry (ghcr.io).
5. **Artefacts** : sauvegarde des JAR générés.

Les étapes de téléchargement par miroir (Maven, MySQL, image Java) contournent les limites de requêtes de Docker Hub et de Maven Central sur les machines partagées de GitHub.

Suivi des exécutions : onglet **Actions** du dépôt.

## Arrêter le projet

```powershell
docker compose down
```

## Auteur

Balkis Mahjoubi, Master Recherche en informatique, Faculté des Sciences de Sfax.