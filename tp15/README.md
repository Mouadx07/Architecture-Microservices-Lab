# TP 15 — Spring Boot GraphQL Bank Accounts API

A Spring Boot application exposing a GraphQL API for managing bank accounts (`Compte`), backed by Spring Data JPA and an in-memory H2 database.

## Tech Stack

- **Java**: 17
- **Spring Boot**: 4.2.0
- **Spring for GraphQL** (`spring-boot-starter-graphql`)
- **Spring Data JPA** (`spring-boot-starter-data-jpa`)
- **H2 Database** (in-memory)
- **Lombok**

## Project Structure

```text
tp15/
├── screenshots/
│   └── Screenshot 2026-12-03 114416.png
├── src/main/
│   ├── java/om/example/tp15/
│   │   ├── Tp15Application.java
│   │   ├── controller/
│   │   │   └── CompteControllerGraphQL.java
│   │   ├── exception/
│   │   │   └── GraphQLExceptionHandler.java
│   │   ├── model/
│   │   │   ├── Compte.java
│   │   │   └── TypeCompte.java
│   │   └── repository/
│   │       └── CompteRepository.java
│   └── resources/
│       ├── application.properties
│       └── graphql/
│           └── schema.graphqls
└── pom.xml
```

## Configuration

Configured in `src/main/resources/application.properties`:

- **Server Port**: `8082`
- **H2 Database**: `jdbc:h2:mem:banque` (H2 Console enabled at `/h2-console`)
- **GraphiQL UI**: enabled at `/graphiql`

## GraphQL Schema

Defined in `src/main/resources/graphql/schema.graphqls`:

- **Enums**: `TypeCompte` (`COURANT`, `EPARGNE`)
- **Types**: `Compte`, `SoldeStats`
- **Inputs**: `CompteRequest`
- **Queries**:
  - `allComptes: [Compte]` — returns all stored accounts
  - `compteById(id: ID): Compte` — returns an account by ID (throws `Compte <id> not found` via `GraphQLExceptionHandler` when missing)
  - `totalSolde: SoldeStats` — returns account `count`, `sum`, and `average` balance
- **Mutations**:
  - `saveCompte(compte: CompteRequest): Compte` — creates or updates an account

## Getting Started

1. Run the application (requires JDK 17+):
   ```bash
   ./mvnw spring-boot:run
   ```
2. Open GraphiQL in your browser:
   - GraphiQL: `http://localhost:8082/graphiql`
   - GraphQL Endpoint: `http://localhost:8082/graphql`
   - H2 Console: `http://localhost:8082/h2-console` (JDBC URL: `jdbc:h2:mem:banque`, user: `sa`, empty password)

## Example Operations

### Create an Account (`saveCompte`)

```graphql
mutation {
  saveCompte(compte: {
    solde: 1500.0,
    dateCreation: "2024/11/18",
    type: COURANT
  }) {
    id
    solde
    type
  }
}
```

### Query All Accounts (`allComptes`)

```graphql
query {
  allComptes {
    id
    solde
    dateCreation
    type
  }
}
```

### Query Account by ID (`compteById`)

```graphql
query($id: ID) {
  compteById(id: $id) {
    id
    solde
    dateCreation
    type
  }
}
```

### Query Balance Statistics (`totalSolde`)

```graphql
query {
  totalSolde {
    count
    sum
    average
  }
}
```

## Screenshots

### GraphiQL — `allComptes` Query & `saveCompte` Mutation

![GraphiQL Query and Mutation](./screenshots/Screenshot%202026-12-03%20114416.png)
