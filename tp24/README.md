# TP24 – Smart Home : Spring Boot + Angular + MySQL avec Docker Compose

Dans ce TP, j'ai conteneurisé une application **Smart Home** complète avec **Docker Compose**. L'application permet de gérer les
**appareils** (devices) d'une maison et leurs **catégories** : ajouter un appareil avec une photo, l'allumer ou l'éteindre,
tout allumer ou tout éteindre d'un coup, et gérer les catégories (CRUD).

Toute la stack démarre avec une seule commande : `docker compose up -d`.

---

## Sommaire

1. [Objectifs](#1-objectifs)
2. [Architecture](#2-architecture)
3. [Technologies utilisées](#3-technologies-utilisées)
4. [Structure du projet](#4-structure-du-projet)
5. [Backend – Spring Boot](#5-backend--spring-boot)
6. [Frontend – Angular](#6-frontend--angular)
7. [Docker et Docker Compose](#7-docker-et-docker-compose)
8. [Endpoints](#8-endpoints)
9. [Lancer le projet](#9-lancer-le-projet)
10. [Captures d'écran](#10-captures-décran)
11. [Problèmes rencontrés](#11-problèmes-rencontrés)
12. [Notions à retenir](#12-notions-à-retenir)
13. [Conclusion](#13-conclusion)

---

## 1. Objectifs

- Écrire un **Dockerfile** pour un backend Spring Boot et pour un frontend Angular (build multi-étapes).
- Orchestrer **4 conteneurs** avec `docker-compose.yml` : MySQL, backend, frontend et phpMyAdmin.
- Faire communiquer les conteneurs **par leur nom de service** (`mysql`) sur le réseau Docker.
- Surcharger la configuration Spring (`application.properties`) avec des **variables d'environnement**.
- Tester l'application de bout en bout dans le navigateur.

## 2. Architecture

```mermaid
flowchart LR
    U([Navigateur]) -->|:80| F[frontend<br/>nginx + Angular]
    U -->|appels HTTP<br/>localhost:8085| B[backend<br/>Spring Boot :8085]
    U -->|:8081| P[phpMyAdmin]
    B -->|jdbc:mysql://mysql:3306| M[(mysql<br/>smart-house)]
    P -->|mysql:3306| M
    subgraph Réseau Docker tp24_default
        F
        B
        M
        P
    end
```

| Service | Image | Port (PC → conteneur) | Rôle |
|---------|-------|-----------------------|------|
| `mysql` | `mysql:latest` | 3306 → 3306 | Base de données `smart-house` |
| `backend` | construite depuis `Smart_Home_back/` | 8085 → 8085 | API REST Spring Boot |
| `frontend` | construite depuis `smartHome-front/` | 80 → 80 | Application Angular servie par nginx |
| `phpmyadmin` | `phpmyadmin/phpmyadmin` | 8081 → 80 | Interface web pour consulter la base |

**Point important :** l'application Angular tourne **dans le navigateur**, pas dans le conteneur. C'est donc le navigateur qui
appelle le backend, avec l'URL `http://localhost:8085/api/controller/` (définie dans `environment.ts`). C'est pour ça que le
port 8085 doit être publié sur le PC, et que les controllers ont `@CrossOrigin` (le front est sur le port 80, le back sur le 8085 :
ce sont deux origines différentes).

À l'inverse, le backend parle à MySQL **à l'intérieur** du réseau Docker : il utilise le nom du service `mysql`, pas `localhost`.

## 3. Technologies utilisées

| Outil | Version | Rôle |
|-------|---------|------|
| Java | 17 | Langage du backend |
| Spring Boot | 3.1.5 | Framework backend |
| Spring Data JPA / Hibernate | (Boot) | Accès aux données |
| Lombok | (Boot) | Getters, setters et constructeurs générés |
| MySQL | `latest` | Base de données |
| Angular | 14 | Framework frontend |
| PrimeNG | 14 | Composants UI (dialog, table, switch, upload) |
| Tailwind CSS + Bootstrap | 3.3 / 5.2 | Style |
| nginx | alpine | Serveur web du frontend |
| Docker / Docker Compose | – | Conteneurisation et orchestration |

## 4. Structure du projet

```
tp24/
├── docker-compose.yml                   (les 4 services)
├── .env
├── Smart_Home_back/
│   ├── Dockerfile
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/example/appareil/
│       │   ├── AppareilApplication.java
│       │   ├── entity/
│       │   │   ├── Appareil.java        (@ManyToOne vers Categorie)
│       │   │   └── Categorie.java       (@OneToMany vers Appareil)
│       │   ├── repository/              (AppareilRepository, CategorieRepository)
│       │   ├── service/                 (AppareilService, CategorieService)
│       │   └── cotroller/               (AppareilController, CategorieController)
│       └── resources/application.properties
├── smartHome-front/
│   ├── Dockerfile
│   ├── angular.json
│   └── src/
│       ├── environments/environment.ts  (URL du backend)
│       └── app/
│           ├── controller/
│           │   ├── model/               (Appareil.ts, Categorie.ts)
│           │   └── service/             (appareils.service.ts, categorie.service.ts)
│           └── modules/
│               ├── navbar/
│               ├── list-appareil/       (page Devices)
│               └── categories/          (page Categories)
└── screenshots/
```

## 5. Backend – Spring Boot

### Entités

**`Categorie`** : `id`, `label` et la liste de ses appareils.

```java
@OneToMany(targetEntity = Appareil.class, mappedBy = "categorie", fetch = FetchType.EAGER)
@JsonIgnoreProperties({"categorie"})
List<Appareil> appareilList;
```

- `mappedBy = "categorie"` : la clé étrangère est dans la table `appareil`, côté `Appareil`.
- `@JsonIgnoreProperties({"categorie"})` évite une **boucle infinie** en JSON : catégorie → appareils → catégorie → appareils…

**`Appareil`** : `id`, `label`, `description`, `state` (allumé / éteint), `photo` et sa catégorie.

```java
@Lob
@Column(columnDefinition = "LONGTEXT")
private String photo;      // image encodée en base64 (data URL)

@ManyToOne
private Categorie categorie;
```

La photo n'est pas un fichier sur le disque : le front la lit avec `FileReader.readAsDataURL()` et l'envoie sous forme de texte
base64 (`data:image/jpeg;base64,...`). C'est pour ça que la colonne est en `LONGTEXT`.

### Service

`AppareilService.save()` recharge la catégorie depuis la base avant d'enregistrer l'appareil :

```java
Optional<Categorie> categorie = categorieRepository.findById(appareil.getCategorie().getId());
if (categorie.isEmpty()) {
    throw new RuntimeException("Category not found.");
}
appareil.setCategorie(categorie.get());
return appareilRepository.save(appareil);
```

Les autres méthodes : `findAll`, `findById`, `deleteById`, `update` (change seulement `state`) et `updateAll(state)`, qui
allume ou éteint tous les appareils d'un coup.

### Configuration

`application.properties` est écrit pour un lancement **sans Docker** (MySQL sur `localhost`, mot de passe vide) :

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/smart-house?serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=
spring.jpa.hibernate.ddl-auto = update
server.port=8085
```

Dans Docker, ces valeurs sont **remplacées par les variables d'environnement** du `docker-compose.yml`. Spring Boot fait la
correspondance automatiquement : `SPRING_DATASOURCE_URL` ↔ `spring.datasource.url`. Aucun changement de code n'est nécessaire.

`ddl-auto = update` : Hibernate crée les tables `appareil` et `categorie` au premier démarrage.

## 6. Frontend – Angular

| Route | Composant | Rôle |
|-------|-----------|------|
| `/` et `/devices` | `ListAppareilComponent` | Liste des appareils, ajout, suppression, switch on/off, tout allumer / tout éteindre |
| `/category` | `CategoriesComponent` | Tableau des catégories, ajout, modification, suppression |

- Les services (`appareils.service.ts`, `categorie.service.ts`) utilisent `HttpClient` avec l'URL de `environment.URL`.
- Le formulaire **Add Device** est un `p-dialog` PrimeNG. La catégorie est choisie dans un `<select>` rempli par
  `GET /categorie/`, et `compareWithIds` compare les catégories par leur `id`.
- Le `p-inputSwitch` de chaque carte appelle `PUT /appareil/id/{id}` pour changer l'état d'un seul appareil.

## 7. Docker et Docker Compose

### Dockerfile du backend

```dockerfile
FROM maven:3.8.4-openjdk-17 AS builder
WORKDIR /app
COPY ./src ./src
COPY ./pom.xml .
RUN mvn clean package

FROM eclipse-temurin:17-jre-alpine
VOLUME /tmp
ARG JAR_FILE=target/*.jar
COPY ${JAR_FILE} app.jar
ENTRYPOINT ["java","-jar","/app.jar"]
```

- **Étape 1** (`builder`) : compile le projet avec Maven dans une image qui contient le JDK.
- **Étape 2** : image finale légère (JRE seulement, Alpine) qui lance le `.jar`.

> **Attention :** la ligne `COPY ${JAR_FILE} app.jar` n'a pas `--from=builder`. Elle copie donc le jar **déjà présent sur le PC**
> (`Smart_Home_back/target/app.jar`), pas celui compilé par l'étape 1. Si on modifie le code Java, il faut relancer
> `mvn package` en local avant `docker compose build`. Sinon l'image contient l'ancien code.
> La correction serait : `COPY --from=builder /app/target/*.jar app.jar`.

### Dockerfile du frontend

```dockerfile
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=builder /app/dist/smart-home /usr/share/nginx/html
```

- **Étape 1** : installe les dépendances et lance `ng build`. Le résultat est dans `dist/smart-home` (`outputPath` de `angular.json`).
- **Étape 2** : nginx sert seulement les fichiers statiques (HTML, JS, CSS). Node n'est plus dans l'image finale.
- `package*.json` est copié **avant** le reste du code : tant que les dépendances ne changent pas, Docker réutilise la couche
  `npm install` en cache.

### docker-compose.yml

```yaml
services:
  mysql:
    image: mysql:latest
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: smart-house       # base créée au premier démarrage
    ports:
      - "3306:3306"

  backend:
    build:
      context: ./Smart_Home_back
    ports:
      - "8085:8085"
    depends_on:
      mysql:
        condition: service_started
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/smart-house   # "mysql" = nom du service
      SPRING_DATASOURCE_USERNAME: root
      SPRING_DATASOURCE_PASSWORD: root

  frontend:
    build:
      context: ./smartHome-front
    ports:
      - "80:80"
    depends_on:
      backend:
        condition: service_started

  phpmyadmin:
    image: phpmyadmin/phpmyadmin
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
    ports:
      - "8081:80"
```

- Compose crée un réseau `tp24_default`. Chaque conteneur y est joignable **par le nom de son service** grâce au DNS de Docker.
- `depends_on` fixe seulement l'**ordre de démarrage**. Avec `service_started`, Compose n'attend pas que MySQL soit prêt à
  accepter des connexions (voir la section 11).

## 8. Endpoints

Base : `http://localhost:8085/api/controller`

**Appareils**

| Méthode | URL | Description |
|---------|-----|-------------|
| GET | `/appareil/` | Liste des appareils |
| GET | `/appareil/id/{id}` | Un appareil |
| POST | `/appareil/` | Ajouter un appareil (la catégorie est **obligatoire**) |
| PUT | `/appareil/id/{id}` | Changer l'état (`state`) d'un appareil |
| DELETE | `/appareil/id/{id}` | Supprimer un appareil |
| GET | `/appareil/update/state/{true\|false}` | Allumer ou éteindre **tous** les appareils |

**Catégories**

| Méthode | URL | Description |
|---------|-----|-------------|
| GET | `/categorie/` | Liste des catégories (avec leurs appareils) |
| GET | `/categorie/id/{id}` | Une catégorie |
| POST | `/categorie/` | Ajouter une catégorie |
| PUT | `/categorie/id/{id}` | Modifier le label |
| DELETE | `/categorie/id/{id}` | Supprimer une catégorie |

Exemple avec curl :

```bash
curl -X POST localhost:8085/api/controller/categorie/ -H "Content-Type: application/json" -d '{"label":"pc"}'
curl -X POST localhost:8085/api/controller/appareil/ -H "Content-Type: application/json" \
     -d '{"label":"PC1","description":"pc1 test","state":false,"categorie":{"id":1}}'
curl localhost:8085/api/controller/appareil/update/state/true
```

## 9. Lancer le projet

**Prérequis :** Docker Desktop, et le port **3306** libre sur le PC (pas de XAMPP ni d'autre conteneur MySQL qui tourne).

```bash
cd tp24
docker compose up -d --build
docker compose ps
```

| Interface | URL |
|-----------|-----|
| Application | http://localhost |
| API | http://localhost:8085/api/controller/appareil/ |
| phpMyAdmin | http://localhost:8081 (utilisateur `root`, mot de passe `root`) |

Si le backend s'arrête au démarrage (MySQL pas encore prêt), il suffit de le relancer :

```bash
docker compose restart backend
```

Pour tout arrêter : `docker compose stop`. `docker compose down` supprime les conteneurs, et comme MySQL n'a pas de volume nommé,
**les données sont perdues** au prochain `up`.

**Ordre d'utilisation :** créer d'abord une **catégorie**, puis un appareil (voir la section 11).

## 10. Captures d'écran

**1. Page Devices** : `http://localhost`. Chaque carte affiche la photo, la catégorie (badge), le label, la description, le switch
on/off et le bouton de suppression.

![Devices](screenshots/01-devices.png)

**2. Formulaire Add Device** : bouton **new**. Label, description, photo (PrimeNG FileUpload), catégorie et état initial.

![Add Device](screenshots/02-add-device-dialog.png)

**3. Switch All On** : `GET /appareil/update/state/true` allume tous les appareils d'un coup, puis la liste est rechargée.

![Switch All On](screenshots/03-switch-all-on.png)

**4. Page Categories** : tableau PrimeNG avec les boutons Delete et Update.

![Categories](screenshots/04-categories.png)

**5. Formulaire Add Category**

![Add Category](screenshots/05-add-category-dialog.png)

**6. Erreur 404 nginx** en ouvrant directement `http://localhost/category` (expliquée dans la section 11).

![404 nginx](screenshots/06-404-direct-url.png)

## 11. Problèmes rencontrés

| Problème | Cause | Solution |
|----------|-------|----------|
| **Erreur 500** en cliquant sur Save dans Add Device. Log : `NullPointerException: ... Appareil.getCategorie() is null` | Aucune catégorie n'existait, donc la liste déroulante était vide et l'appareil était envoyé **sans catégorie**. `AppareilService.save()` appelle `getCategorie().getId()` sans vérifier `null` | Créer une catégorie d'abord. Amélioration : vérifier `null` dans `save()` et renvoyer une **400** avec un message clair au lieu d'une 500 |
| Le backend s'arrête juste après `docker compose up`. Log : `Communications link failure` | `depends_on: service_started` n'attend pas que MySQL soit prêt. Spring démarre trop tôt et s'arrête | `docker compose restart backend`. Mieux : un `healthcheck` sur `mysql` + `condition: service_healthy` + `restart: on-failure` sur le backend |
| `Bind for 0.0.0.0:3306 failed: port is already allocated` | Un autre conteneur MySQL (d'un autre projet) publiait déjà le port 3306 | `docker stop <autre-conteneur>`, ou publier tp24 sur un autre port : `"3307:3306"` (le backend utilise toujours `mysql:3306` à l'intérieur du réseau) |
| Backend arrêté avec `UnknownHostException: mysql`, alors que MySQL est « Up » | Le conteneur `mysql` avait été créé pendant l'échec du port 3306 : il tournait **sans réseau** et sans port publié. Un simple `up -d` relance ce même conteneur cassé | `docker compose up -d --force-recreate mysql` puis `docker compose restart backend` |
| Le conteneur `mysql` est recréé « tout seul » | `image: mysql:latest` : quand une nouvelle version est téléchargée, Compose recrée le conteneur | Fixer la version : `image: mysql:8.0` |
| Le backend reste toujours en `health: starting` | Le `healthcheck` du backend lance `/usr/bin/mysql`, qui n'existe pas dans l'image Java | Déplacer ce healthcheck sur le service `mysql` |
| **404 nginx** en ouvrant `http://localhost/category` directement ou après un F5 | nginx cherche un fichier `/category` qui n'existe pas. Le routage est géré par Angular **dans le navigateur** | Naviguer avec les liens du menu. Correction : une config nginx avec `try_files $uri $uri/ /index.html;` |
| Les changements dans le code Java n'apparaissent pas dans le conteneur | Le Dockerfile copie `target/*.jar` du PC au lieu du jar compilé dans l'étape `builder` | `mvn package` en local avant `docker compose build`, ou `COPY --from=builder ...` |

## 12. Notions à retenir

- **Build multi-étapes** : une image pour compiler (Maven / Node), une image légère pour exécuter (JRE / nginx). L'image finale ne
  contient ni le code source ni les outils de build.
- **Réseau Compose** : les conteneurs se trouvent par le **nom du service** (`mysql`). `localhost` dans un conteneur désigne le
  conteneur lui-même, pas le PC.
- **Ports** : `"PC:conteneur"`. Le port du PC n'est utile que pour ce qui vient de l'extérieur (navigateur, outils). Entre conteneurs,
  on utilise toujours le port interne.
- **Variables d'environnement** : `SPRING_DATASOURCE_URL` remplace `spring.datasource.url` sans toucher au code. Le même jar
  fonctionne en local et dans Docker.
- **`depends_on`** gère l'ordre de démarrage, pas la disponibilité. Pour attendre qu'un service soit prêt : `healthcheck` +
  `condition: service_healthy`.
- **Données** : sans volume, les données vivent dans le conteneur. Un volume nommé (`mysql-data:/var/lib/mysql`) les garde après
  `docker compose down`.
- **SPA + nginx** : une application Angular n'a qu'un seul vrai fichier (`index.html`). Le serveur doit renvoyer `index.html` pour
  toutes les routes inconnues.
- **JPA bidirectionnel** : `@ManyToOne` / `@OneToMany(mappedBy)` + `@JsonIgnoreProperties` pour éviter la récursion JSON.

## 13. Conclusion

Ce TP m'a permis de conteneuriser une application complète (base de données, API Spring Boot, front Angular et phpMyAdmin) et de la
lancer avec une seule commande. J'ai surtout appris à lire les logs des conteneurs (`docker compose logs backend`) pour trouver la
vraie cause d'une erreur : une catégorie manquante pour l'erreur 500, un conflit de port et un conteneur sans réseau pour l'arrêt du
backend.

Améliorations possibles : healthcheck sur MySQL et `service_healthy`, `restart: on-failure`, image MySQL avec une version fixe,
volume nommé pour les données, config nginx avec `try_files` pour les routes Angular, `COPY --from=builder` dans le Dockerfile du
backend, et une vraie gestion des erreurs (400 / 404) au lieu des 500.
