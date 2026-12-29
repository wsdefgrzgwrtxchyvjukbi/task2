# Task 2 · Product REST API

## About the Project

This API manages products with a generated ID and a name. The exercise follows a product from a JSON request through the service and repository to an H2 row. The tests check both the HTTP response and the resulting database changes.

## Technologies Used

| Purpose | Tools |
| --- | --- |
| Application | Java 17, Spring Boot 3.0.13, Spring Web, Maven, DevTools |
| Persistence | Spring Data JPA, Hibernate, H2 |
| Documentation | springdoc OpenAPI 2.0.0, Swagger UI |
| Testing | Postman collection, Newman, Chrome, H2 console |

## How to Run

Install JDK 17 and open the repository root in a terminal. The Maven wrapper downloads dependencies on the first run.

| Platform | Command |
| --- | --- |
| Windows PowerShell | `.\mvnw.cmd spring-boot:run` |
| macOS or Linux | `./mvnw spring-boot:run` |

Both exercises use port 8080. Press Ctrl+C to stop one before starting the other.

## Swagger UI

Open [Swagger UI](http://localhost:8080/swagger-ui/index.html) to explore the five operations or view the [OpenAPI document](http://localhost:8080/v3/api-docs). Start with POST and submit `{"name":"one"}`. Use the returned ID for the individual GET, PUT and DELETE operations.

## Database Configuration

Open the [H2 console](http://localhost:8080/console/) while the app is running.

| Setting | Value |
| --- | --- |
| Driver | `org.h2.Driver` |
| JDBC URL | `jdbc:h2:mem:testdb` |
| User | `sa` |
| Password | Leave blank |

The database lives in memory. Restarting the application clears the rows and resets the ID sequence. Hibernate logs SQL statements at DEBUG level.

```sql
SELECT * FROM PRODUCTS ORDER BY ID;
```

## REST API Endpoints

| Method | Path | Successful result |
| --- | --- | --- |
| POST | `/api/v1/products` | 201 with the new ID and name |
| GET | `/api/v1/products` | 200 with an array, initially `[]` |
| GET | `/api/v1/products/{id}` | 200 with one product |
| PUT | `/api/v1/products/{id}` | 200 with the updated product |
| DELETE | `/api/v1/products/{id}` | 204 with an empty body |

## Project Structure

```text
src/main/
├── java/pl/edu/vistula/firstrestapispring/
│   ├── FirstRestApiSpringApplication.java
│   ├── product/
│   │   ├── api/          ProductController, request and response DTOs
│   │   ├── domain/       Product entity
│   │   ├── repository/   ProductRepository
│   │   ├── service/      ProductService
│   │   └── support/      Mapper and exception handling
│   └── shared/api/response/ErrorMessageResponse.java
└── resources/application.properties
```

## Architecture

`ProductController → ProductService → ProductRepository → H2`

The controller handles HTTP, the service coordinates the operation, and the repository persists the entity. The mapper keeps the JSON request and response types separate from the database entity.

### Creating a product

The controller marks its `ProductRequest` parameter with `@RequestBody` so Spring deserializes the incoming JSON into that object. The controller calls `ProductService.create`, and the mapper converts the request into a `Product`. The repository saves it and generates an ID. The mapper copies the ID and name into a `ProductResponse`, which the controller wraps in a `ResponseEntity` with status `201 Created`. Spring serializes the response body to JSON.

### Finding a product

1. The controller’s `@RequestMapping("/api/v1/products")` and `@GetMapping("/{id}")` select the handler for `GET /api/v1/products/1`. The `@Operation` annotation describes this handler in Swagger UI.
2. Spring uses `@PathVariable` to bind `1` to the `Long id` parameter. The controller passes it to `ProductService.find`.
3. The service calls `findById`. If the returned `Optional` contains a product, `ProductMapper` copies the ID and name into a `ProductResponse`. The controller returns `200 OK`.
4. If the result is empty, `orElseThrow` uses `ProductExceptionSupplier` to create a `ProductNotFoundException`. The `@ControllerAdvice` handler returns an `ErrorMessageResponse` with status `404 Not Found`.

### Listing all products

`ProductRepository.findAll()` returns a list of entities. The service streams that list, maps each entity through `ProductMapper.toProductResponse` and collects the responses into a list. When there are no products, the same steps produce an empty array with status 200. A missing individual ID instead returns 404.

### Why can ProductRepository be empty?

`ProductRepository` extends `JpaRepository<Product, Long>`, so it inherits the declarations of `save`, `findById`, `findAll` and `deleteById`. Java can therefore check those method calls at compile time. At startup, Spring Data JPA creates a repository proxy and injects it into the service. The proxy delegates these calls to `SimpleJpaRepository`, which uses the JPA entity manager. Hibernate translates the operations into SQL for H2.

### Updating and deleting

The [service](src/main/java/pl/edu/vistula/firstrestapispring/product/service/ProductService.java) checks that the requested ID exists before either operation. The mapper changes the existing entity’s name and the repository saves the updated product. For DELETE, the service calls `deleteById` with the existing product’s ID. The controller returns `204 No Content` with an empty body. A second DELETE for that ID returns 404.

In the earlier in-memory implementation, a counter assigned IDs and a map stored products by ID. The final implementation delegates those responsibilities to JPA and H2. The entity maps to `PRODUCTS` with a `BIGINT` primary key and a `VARCHAR(255)` name.

## API Testing

Import the [Postman collection](Products.postman_collection.json) and run it once in order against a fresh application. The collection checks status codes and response bodies. The run below used Newman, the Postman command-line runner. All 28 assertions passed across 14 requests.

For a repeatable run, start the collection before adding any products manually. The tests verify the updated name with a second GET and check that GET, PUT and DELETE all return 404 for the deleted ID.

## Application Screenshots

### Swagger overview

![All five operations in Swagger UI](screenshots/overview.png)

### Postman collection results

![Newman run showing the request and response for every step](screenshots/newman.png)

### First product test · slides 24 and 34

On a fresh database, `GET /api/v1/products` returned `200 OK` and `[]`. Sending `POST /api/v1/products` with `{"name":"first product"}` returned `201 Created` and `{"id":1,"name":"first product"}`.

Opening [product 1](http://localhost:8080/api/v1/products/1) directly in the browser and executing the same GET in Swagger UI both returned `200 OK` with that ID and name. The Postman collection above also checks ID 1 in a separate run, where the first product is named `one`.

![Product 1 returned directly in Chrome](screenshots/browser-id1.png)

![Swagger GET for product 1 with the first product response](screenshots/swagger-id1.png)

### Swagger requests and database changes

This five-product run started with an empty database. In Swagger UI, expand an operation, select **Try it out**, enter the parameters and choose **Execute**. The screenshots show actual server responses. Swagger also displays generated examples below them.

### Connect to H2

Use `jdbc:h2:mem:testdb`, user `sa` and a blank password. Run `SELECT * FROM PRODUCTS ORDER BY ID;` after each change.

![Connect to H2](screenshots/connection.png)

### Create a product

POST `{"name":"one"}` returned `201` with ID 1.

![Create a product](screenshots/create.png)

### Check the inserted rows

Four more POST requests added two, three, four and five. H2 now contained five rows.

![Check the inserted rows](screenshots/created.png)

### Read product 2

GET `/api/v1/products/2` returned `{"id":2,"name":"two"}`.

![Read product 2](screenshots/find.png)

### Update product 2

PUT `{"id":2,"name":"twoAfterUpdate"}` changed the name while retaining the ID.

![Update product 2](screenshots/update.png)

### Check the updated row

The table still contained five rows. Only the name at ID 2 changed.

![Check the updated row](screenshots/updated.png)

### Delete product 4

DELETE `/api/v1/products/4` returned `204 No Content`.

![Delete product 4](screenshots/delete.png)

### Check the remaining rows

The final IDs were 1, 2, 3 and 5. The name at ID 2 remained twoAfterUpdate.

![Check the remaining rows](screenshots/deleted.png)

### List all products

GET `/api/v1/products` returned the same four products as the final SQL query.

![List all products](screenshots/list.png)

### Request a missing product

GET for deleted ID 4 returned `404` and `{"message":"Product with 4 not found"}`. The Postman run also verified 404 for PUT and DELETE on that ID.

![Request a missing product](screenshots/missing.png)

## Learning Outcomes

- Map JSON requests to Java objects and return the appropriate HTTP status for each operation.
- Replace a map-based repository with Spring Data JPA while keeping the API endpoints unchanged.
- Handle missing products consistently and verify database changes independently of the HTTP response.

## Author

**Danyil Danyliuk** · EN75634

Vistula University · Exercise 16 — First Two Spring Framework Apps
