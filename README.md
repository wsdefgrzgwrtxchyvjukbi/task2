# Task 2 · Product REST API

This Spring Boot application creates, reads, updates and deletes products. Each product has a generated numeric ID and a name. The API uses Java 17, Maven, Spring Boot 3.0.13, Spring Web, Spring Data JPA, Hibernate, H2, DevTools and springdoc OpenAPI 2.0.0.

## Run locally

Use JDK 17. From the repository root, run `.\mvnw.cmd spring-boot:run` in Windows PowerShell or `./mvnw spring-boot:run` on macOS or Linux. Both exercises use port 8080, so stop the other app first.

Open [Swagger UI](http://localhost:8080/swagger-ui/index.html) to run requests, inspect the [OpenAPI JSON](http://localhost:8080/v3/api-docs), or use the [H2 console](http://localhost:8080/console/). The database starts empty and resets when the application stops.

## Endpoints

| Method | Path | Successful result |
| --- | --- | --- |
| POST | `/api/v1/products` | 201 with the new ID and name |
| GET | `/api/v1/products` | 200 with an array, initially `[]` |
| GET | `/api/v1/products/{id}` | 200 with one product |
| PUT | `/api/v1/products/{id}` | 200 with the updated product |
| DELETE | `/api/v1/products/{id}` | 204 with an empty body |

![All five operations in Swagger UI](screenshots/overview.png)

## Postman results

Import the [Postman collection](Products.postman_collection.json) and run it once in order against a fresh application. The collection checks status codes and response bodies. The run below used Newman, the Postman command-line runner. All 28 assertions passed across 14 requests.

![Newman run showing the request and response for every step](screenshots/newman.png)

## Swagger requests and database changes

This second run started with an empty database. In Swagger UI, expand an operation, select **Try it out**, enter the parameters and choose **Execute**. The screenshots show actual server responses. Swagger also displays generated examples below them.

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


## Creating a product

Spring reads the JSON request body into a `ProductRequest`. The controller calls `ProductService.create`, and the mapper converts the request into a `Product`. The repository saves it and generates an ID. The mapper copies the ID and name into a `ProductResponse`, which the controller returns as JSON with status `201 Created`.

## Finding a product

For `GET /api/v1/products/1`, Spring binds the path variable to the ID 1. The controller calls `ProductService.find`, which looks up the product with `findById`. If the product exists, the mapper builds the response and the controller returns `200 OK`. Otherwise, the service throws `ProductNotFoundException`, and the exception handler returns `404 Not Found` with a JSON error message.

## Why can ProductRepository be empty?

`ProductRepository` extends `JpaRepository<Product, Long>`, so it inherits the declarations of `save`, `findById`, `findAll` and `deleteById`. Java can therefore check those method calls at compile time. At startup, Spring Data JPA creates a repository proxy and injects it into the service. The proxy delegates these calls to `SimpleJpaRepository`, which uses the JPA entity manager. Hibernate translates the operations into SQL for H2.


## Updating and deleting

The [service](src/main/java/pl/edu/vistula/firstrestapispring/product/service/ProductService.java) checks that the requested ID exists before either operation. The mapper changes the existing entity’s name and the repository saves the updated product. Deletion calls `deleteById`. The controller returns an empty response on success.

In the earlier in-memory implementation, a counter assigned IDs and a map stored products by ID. The final implementation delegates those responsibilities to JPA and H2. The entity maps to `PRODUCTS` with a `BIGINT` primary key and a `VARCHAR(255)` name.
