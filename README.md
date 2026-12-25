# Catalog Inventory Service

A REST API backend application built using Java and Spring Boot to manage catalog and inventory-related operations.

## Tech Stack

- **Java 21**
- **Spring Boot**
- **MySQL**
- **Maven**
- **Spring Data JPA**
- **Hibernate**

## Prerequisites

Make sure you have installed:

- Java JDK 21 or later
- MySQL Server
- Apache Maven 3.10.2 or later
- Eclipse IDE or any Java IDE

## Run Locally

### 1. Clone the repository

```bash
git clone <https://github.com/navaneethniru-ops/catalog-inventory-service.git>
cd catalog-inventory-service
```

### 2. Create the MySQL database

Log in to MySQL and execute:

```sql
CREATE DATABASE catalog_db;
```

### 3. Configure database credentials

Set your MySQL credentials using environment variables:

```text
DB_PASSWORD=your_mysql_password
```

The application uses `application.yml` to connect to the database.

### 4. Build the project

```bash
mvn clean install
```

### 5. Run the application

```bash
mvn spring-boot:run
```

The application starts at:

```text
http://localhost:8080
```

## API Endpoint

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/health` | Check application health |

### Sample Response

```json
{
  "status": "UP",
  "service": "catalog-inventory-service"
}
```

## Author

Developed as a Java Full Stack backend learning project.https://github.com/navaneethniru-ops/catalog-inventory-service.git