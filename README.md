# SupplyFlow Backend API

The backend for the SupplyFlow Enterprise Inventory & Order Management system is built as a robust monolithic REST API using Java and Spring Boot. 

## Tech Stack

* **Java 11**
* **Spring Boot (2.7.x)**
* **Spring Data JPA / Hibernate:** For ORM and seamless database interactions.
* **MySQL:** Relational database for storing users, product inventory, categories, carts, and order workflows.
* **Spring Security:** For securing endpoints and managing application access.
* **Log4j2:** For comprehensive application logging.
* **Maven:** Dependency and build management.

## Core Modules

* **User Module:** Handles user registration, authentication, and profile data management securely.
* **Inventory & Product Module:** Centralized catalog management. Allows administrators to track stock levels, add new products, categorize items, and manage real-time inventory adjustments.
* **Cart Module:** Session-based shopping cart functionality allowing users to stage items before checkout.
* **Order Fulfillment Module:** Manages the complete lifecycle of a customer order, from generation to delivery status tracking.
* **Media Storage Module:** Localized file storage system mapped dynamically to securely handle and serve product images.

## How to Run Locally

### Prerequisites
* Java Development Kit (JDK 11) installed.
* Maven 3.x installed.
* MySQL Server running locally on port 3306.

### Database Setup
Ensure you have MySQL running. Check the `src/main/resources/application.properties` file to verify your database credentials. 
The system is configured with `createDatabaseIfNotExist=true` and `ddl-auto=update`, meaning Spring Boot will automatically create the `supplyflow_db` database and all required tables upon starting the application.

### Steps
1. Open your terminal and navigate to the root directory of the project (where the `pom.xml` is located).
2. Clean previous builds and install dependencies:
```bash
mvn clean install
```
3. Run the Spring Boot application:
```bash
mvn spring-boot:run
```
4. The API server will start locally. By default, it runs on http://localhost:8080.