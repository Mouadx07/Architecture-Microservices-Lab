# TP23 – Migration Eureka → Consul (Service Discovery)

Dans ce TP, j'ai repris l'architecture Client / Voiture avec Gateway et RestTemplate (projet `ms_rest_template` du professeur, copié directement dans `tp23/`)
et j'ai **remplacé Eureka par Consul** pour la découverte de services. La base MySQL tourne maintenant dans un **conteneur Docker**.

---

## Sommaire

1. [Objectifs](#1-objectifs)
2. [Architecture](#2-architecture)
3. [Technologies utilisées](#3-technologies-utilisées)
4. [Structure du projet](#4-structure-du-projet)
5. [Étape 1 – Base de données MySQL avec Docker](#5-étape-1--base-de-données-mysql-avec-docker)
6. [Étape 2 – Consul](#6-étape-2--consul)
7. [Étape 3 – Migration des services (Eureka → Consul)](#7-étape-3--migration-des-services-eureka--consul)
8. [Endpoints](#8-endpoints)
9. [Lancer le projet](#9-lancer-le-projet)
10. [Tests et captures d'écran](#10-tests-et-captures-décran)
11. [Problèmes rencontrés](#11-problèmes-rencontrés)
12. [Notions à retenir](#12-notions-à-retenir)
13. [Conclusion](#13-conclusion)

---

## 1. Objectifs

- Remplacer **Eureka** par **Consul** comme annuaire de services, sans toucher au code métier.
- Enlever la dépendance Eureka Client et ajouter le starter **Consul Discovery**.
- Configurer l'accès à Consul (`localhost:8500`) dans `application.yml`.
- Garder `@EnableDiscoveryClient` sur les classes principales pour que ce soit clair.
- Faire tourner MySQL dans **Docker** au lieu de XAMPP.
- Vérifier que la Gateway trouve toujours les services et que `SERVICE-CAR` peut toujours appeler `SERVICE-CLIENT`.

## 2. Architecture

```mermaid
flowchart LR
    U([Navigateur / Postman]) -->|:8888| G[GATEWAY<br/>:8888]
    G -->|/SERVICE-CLIENT/**| C[SERVICE-CLIENT<br/>:8088]
    G -->|/SERVICE-CAR/**| V[SERVICE-CAR<br/>:8089]
    V -->|RestTemplate<br/>:8888/SERVICE-CLIENT/api/client| G
    C --- DB[(MySQL Docker<br/>:3309)]
    V --- DB
    C -. s'enregistre .-> K{{Consul<br/>:8500}}
    V -. s'enregistre .-> K
    G -. s'enregistre + lit le catalogue .-> K
```

| Service | Port | Nom dans Consul | Rôle |
|---------|------|-----------------|------|
| Consul (`consul agent -dev`) | 8500 | `consul` | Annuaire des services + health checks |
| gateway | 8888 | `GATEWAY` | Point d'entrée, routes créées à partir de Consul |
| client | 8088 | `SERVICE-CLIENT` | CRUD des clients |
| car | 8089 | `SERVICE-CAR` | Voitures + appel de SERVICE-CLIENT avec RestTemplate |
| MySQL (Docker) | 3309 → 3306 | – | Bases `clientservicedb` et `carservicedb` |

Le module `server_eureka` est toujours dans le dossier, mais **il n'est plus lancé**.

**Ce qui change par rapport à Eureka :**

- Avec Eureka, c'est le **service** qui envoie des « heartbeats » au serveur.
- Avec Consul, c'est **Consul** qui interroge le service (**health check** HTTP sur `/actuator/health` toutes les 10 s).
  Si le check échoue, le service passe en `critical` dans l'interface Consul.
- La Gateway n'a pas changé : le bean `DiscoveryClientRouteDefinitionLocator` utilise le `ReactiveDiscoveryClient`.
  Avant, c'était celui d'Eureka. Maintenant, c'est celui de Consul.

## 3. Technologies utilisées

| Outil | Version | Rôle |
|-------|---------|------|
| Java | 17+ (testé avec 21) | Langage |
| Spring Boot | 3.2.0 | Framework |
| Spring Cloud | 2023.0.0 | Gateway + Consul Discovery |
| Spring Cloud Consul | (BOM) | Enregistrement / découverte |
| Spring Boot Actuator | (Boot) | `/actuator/health` pour les health checks Consul |
| Spring Data JPA / REST | (Boot) | Accès aux données |
| HashiCorp Consul | 2.1.0 | Service registry |
| MySQL | 8.0 (Docker) | Base de données |
| Lombok | (Boot) | Getters / setters / builder |

## 4. Structure du projet

```
tp23/
├── README.md
├── screenshots/
├── docker-compose.yml           (MySQL 8 sur le port 3309)
├── docker/init.sql              (création des 2 bases)
├── gateway/
│   └── src/main/
│       ├── java/com/fateway/gateway/GatewayApplication.java
│       └── resources/application.yml
├── client/
│   └── src/main/
│       ├── java/com/example/client/
│       │   ├── ClientApplication.java      (+ 3 clients insérés au démarrage)
│       │   ├── controllers/ClientController.java
│       │   ├── entities/Client.java
│       │   ├── repositories/ClientRepository.java
│       │   └── services/ClientService.java
│       └── resources/application.yml
├── car/
│   └── src/main/
│       ├── java/com/example/car/
│       │   ├── CarApplication.java         (bean RestTemplate)
│       │   ├── controllers/CarController.java
│       │   ├── entities/Car.java, Client.java (DTO)
│       │   ├── models/CarResponse.java     (voiture + client)
│       │   ├── repositories/CarRepository.java
│       │   └── services/CarService.java    (appel de SERVICE-CLIENT via la Gateway)
│       └── resources/application.yml
└── server_eureka/               (plus utilisé)
```

## 5. Étape 1 – Base de données MySQL avec Docker

Fichier `docker-compose.yml` :

```yaml
services:
  mysql:
    image: mysql:8.0
    container_name: tp23-mysql
    environment:
      MYSQL_ALLOW_EMPTY_PASSWORD: "yes"
    ports:
      - "3309:3306"
    volumes:
      - mysql-data:/var/lib/mysql
      - ./docker/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
```

- Le port **3309** de la machine est relié au port 3306 du conteneur. Il n'y a donc **pas de conflit avec XAMPP** (3306). Le sujet utilise aussi 3309.
- `root` n'a pas de mot de passe, comme avec XAMPP. On n'a pas besoin de changer `username`/`password` dans les services.
- Le volume `mysql-data` garde les données quand on redémarre le conteneur.
- `init.sql` crée `clientservicedb` et `carservicedb` au premier démarrage.

## 6. Étape 2 – Consul

Consul est installé en local (`C:\consul\consul.exe`) et lancé en **mode développement** :

```bash
consul agent -dev
```

- Le mode `-dev` crée un seul nœud (serveur + client), en mémoire, sans configuration.
- Interface web : **http://localhost:8500**.
- Au début, on voit seulement le service `consul`.

## 7. Étape 3 – Migration des services (Eureka → Consul)

### 7.1 Dépendances (`pom.xml` de client, car et gateway)

```xml
<!-- supprimé -->
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>

<!-- ajouté -->
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-consul-discovery</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

**Actuator** est nécessaire : sans `/actuator/health`, le health check de Consul échoue et le service apparaît en `critical`.
`client` l'avait déjà. Je l'ai ajouté à `car` et à `gateway`.

### 7.2 Configuration (`application.yml`)

Exemple pour le service client :

```yaml
spring:
  application:
    name: SERVICE-CLIENT
  cloud:
    consul:
      host: localhost
      port: 8500
      discovery:
        service-name: SERVICE-CLIENT
        prefer-ip-address: true
  datasource:
    url: jdbc:mysql://localhost:3309/clientservicedb?createDatabaseIfNotExist=true
    username: root
    password: ""
    driver-class-name: com.mysql.cj.jdbc.Driver
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true
    properties:
      hibernate:
        format_sql: true

server:
  port: 8088
```

- `spring.application.name` : identifiant logique du service. C'est ce nom qu'on utilise dans les URL de la Gateway.
- `spring.cloud.consul.host/port` : adresse de l'agent Consul.
- `discovery.service-name` : le sujet écrit `discovery: SERVICE-CLIENT`, mais `discovery` attend un objet et non une chaîne. Il faut donc écrire `discovery.service-name`.
- `prefer-ip-address: true` : le service s'enregistre avec son **IP** au lieu du nom du PC. On a eu le même problème au TP21.
- Côté **car**, c'est la même configuration avec `SERVICE-CAR`, le port `8089` et la base `carservicedb`.
- Côté **gateway**, j'ai supprimé les propriétés `eureka.*` et ajouté le même bloc `consul` avec `service-name: GATEWAY`.

### 7.3 Activer la découverte

Dans `ClientApplication`, `CarApplication` et `GatewayApplication` :

```java
@SpringBootApplication
@EnableDiscoveryClient
public class ClientApplication { ... }
```

Depuis Spring Cloud Edgware, l'annotation n'est plus obligatoire (le starter suffit). Je l'ai gardée pour que ce soit clair, comme le demande le sujet.
Il ne reste aucune annotation ni propriété Eureka dans les trois services.

### 7.4 Vérification de la compilation

```bash
./mvnw -q -DskipTests clean package
```

Cette commande passe sans erreur pour `client`, `car` et `gateway`.

## 8. Endpoints

| Méthode | URL | Description |
|---------|-----|-------------|
| GET | `localhost:8888/SERVICE-CLIENT/api/client` | Liste des clients (via Gateway) |
| GET | `localhost:8888/SERVICE-CLIENT/api/client/{id}` | Un client |
| POST | `localhost:8888/SERVICE-CLIENT/api/client` | Ajouter un client |
| GET | `localhost:8888/SERVICE-CAR/api/car` | Toutes les voitures + leur client |
| GET | `localhost:8888/SERVICE-CAR/api/car/{id}` | Une voiture + son client |
| POST | `localhost:8089/cars` | Ajouter une voiture (Spring Data REST) |
| GET | `localhost:8088/api/client` | Accès direct au service client (sans Gateway) |
| GET | `localhost:8500` | Interface Consul |

## 9. Lancer le projet

**Prérequis :** JDK 17+ (attention : si `java -version` affiche 1.8, il faut utiliser le JDK 17/21 dans IntelliJ ou dans `JAVA_HOME`), Docker Desktop et Consul.

Ordre de démarrage (un terminal par commande) :

```bash
docker compose up -d                             # MySQL
```
```bash
consul agent -dev                                # Consul
```
```bash
cd client  && ./mvnw spring-boot:run
```
```bash
cd car     && ./mvnw spring-boot:run
```
```bash
cd gateway && ./mvnw spring-boot:run
```

`mvnw` se trouve dans **chaque module**, pas à la racine de `tp23`.

Ajout de voitures de test :

```bash
curl -X POST localhost:8089/cars -H "Content-Type: application/json" -d '{"brand":"Toyota","model":"Yaris","matricule":"A-1234-5","client_id":1}'
curl -X POST localhost:8089/cars -H "Content-Type: application/json" -d '{"brand":"Renault","model":"Clio","matricule":"B-5678-9","client_id":2}'
curl -X POST localhost:8089/cars -H "Content-Type: application/json" -d '{"brand":"Peugeot","model":"208","matricule":"C-9012-3","client_id":3}'
```

Pour arrêter la base : `docker compose down`. Pour arrêter la base **et supprimer ses données** : `docker compose down -v`.

## 10. Tests et captures d'écran

**1. Catalogue Consul** : `GATEWAY`, `SERVICE-CAR` et `SERVICE-CLIENT` sont enregistrés et `Passing`.

![Consul services](screenshots/01-consul-services.png)

**2. Instance SERVICE-CLIENT** : port 8088, enregistrée avec son IP (`prefer-ip-address`), tous les health checks passent.

![Consul SERVICE-CLIENT](screenshots/02-consul-service-client.png)

**3. Instance SERVICE-CAR** : port 8089, tous les health checks passent.

![Consul SERVICE-CAR](screenshots/03-consul-service-car.png)

**4. Service client en direct** : `GET http://localhost:8088/api/client`. Les 3 clients sont insérés au démarrage dans MySQL (Docker).

![Clients direct](screenshots/04-clients-direct.png)

**5. Service client via la Gateway** : `GET http://localhost:8888/SERVICE-CLIENT/api/client`. La Gateway a trouvé `SERVICE-CLIENT` dans **Consul**.

![Clients gateway](screenshots/05-clients-gateway.png)

**6. Un client par id** : `GET http://localhost:8888/SERVICE-CLIENT/api/client/1`

![Client par id](screenshots/06-client-par-id.png)

**7. Voitures enrichies via la Gateway** : `GET http://localhost:8888/SERVICE-CAR/api/car`.
Pour remplir le champ `client` de chaque voiture, `SERVICE-CAR` appelle `SERVICE-CLIENT` avec RestTemplate en passant par la Gateway.

![Voitures gateway](screenshots/07-voitures-gateway.png)

**8. Une voiture par id** : `GET http://localhost:8888/SERVICE-CAR/api/car/1`

![Voiture par id](screenshots/08-voiture-par-id.png)

**9. Voiture inexistante** : `GET http://localhost:8888/SERVICE-CAR/api/car/99`. Le service lance `Exception("Invalid Car Id")`, ce qui renvoie une erreur **500** au lieu d'un 404 (voir les améliorations).

![Voiture inexistante](screenshots/09-voiture-inexistante.png)

## 11. Problèmes rencontrés

| Problème | Cause | Solution |
|----------|-------|----------|
| `'mvnw.cmd' n'est pas reconnu` | La commande a été lancée à la racine du projet | Se placer dans le module (`cd client`) avant de lancer `mvnw.cmd spring-boot:run` |
| `UnsupportedClassVersionError ... class file version 61.0` | Le `java` du PATH est Java 8 | Utiliser le JDK 17/21 (`JAVA_HOME`, SDK du projet dans IntelliJ) |
| La Gateway ne trouvait pas les services | car/client étaient passés à Consul, mais la Gateway utilisait encore Eureka | Migrer aussi la Gateway vers Consul |
| `discovery: SERVICE-CLIENT` ne fonctionne pas | `discovery` est un objet de configuration et non une chaîne | Utiliser `discovery.service-name: SERVICE-CLIENT` |
| `Communications link failure` au démarrage | Le jar avait été construit **avant** le passage au port 3309 | Refaire `mvnw clean package` après chaque modification du `application.yml` |
| Service en `critical` dans Consul | Pas d'endpoint `/actuator/health` | Ajouter `spring-boot-starter-actuator` |
| `Port 8888 was already in use` | Une autre instance du service tournait déjà (IntelliJ) | Arrêter l'ancienne instance avant d'en relancer une |

## 12. Notions à retenir

- **Consul** : registre de services (comme Eureka), avec en plus des **health checks actifs**, un **Key/Value store** et une interface plus riche.
- **Heartbeat (Eureka) vs health check (Consul)** : avec Eureka, le service dit « je suis vivant ». Avec Consul, c'est Consul qui vérifie l'état du service.
- **L'abstraction `DiscoveryClient`** : le code métier (Gateway, RestTemplate) ne dépend pas de l'implémentation. Pour passer d'Eureka à Consul, on change seulement une **dépendance** et la **configuration**.
- **`@EnableDiscoveryClient`** : annotation générique, valable pour Eureka, Consul ou Zookeeper. Elle n'est plus obligatoire, mais elle reste explicite.
- **Docker pour la base** : le mapping `3309:3306` évite les conflits avec un MySQL local, et le volume garde les données.

**Comparaison Eureka / Consul :**

| | Eureka | Consul |
|---|---|---|
| Serveur | Application Spring Boot (`@EnableEurekaServer`) | Binaire séparé (`consul agent`) |
| Santé | Heartbeats envoyés par le client | Health checks HTTP lancés par Consul |
| Interface | Dashboard simple (`:8761`) | UI complète (`:8500`) : services, nœuds, KV, intentions |
| Fonctions en plus | – | Key/Value (config), DNS, service mesh |
| Statut | En maintenance chez Netflix | Activement maintenu par HashiCorp |

## 13. Conclusion

Ce TP montre que la découverte de services est **interchangeable** dans Spring Cloud. Pour passer d'Eureka à Consul, il a suffi de changer une dépendance,
d'ajouter quelques lignes de configuration et d'ajouter Actuator pour les health checks. Les controllers, les services et RestTemplate n'ont pas changé.
L'appel `SERVICE-CAR → Gateway → SERVICE-CLIENT` fonctionne comme avant, et la base MySQL est maintenant lancée avec une seule commande Docker.

Améliorations possibles :
- renvoyer un vrai **404** pour une voiture inexistante (`@ResponseStatus` ou `@ControllerAdvice`) ;
- corriger la faute `matricue` dans `CarResponse` ;
- utiliser `@LoadBalanced` sur le RestTemplate pour appeler `http://SERVICE-CLIENT` directement depuis Consul, sans passer par la Gateway ;
- stocker la configuration dans le **Key/Value store** de Consul (Spring Cloud Consul Config) ;
- lancer aussi Consul et les services dans `docker-compose.yml`.
