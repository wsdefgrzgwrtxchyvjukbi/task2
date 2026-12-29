# Task 2 – Product REST API

Danyil Danyliuk · EN75634

I used Spring Boot, Spring Data JPA and an in-memory H2 database. Each product has a name and an ID generated when the product is saved.

## Running the app

Stop Task 1 first because both apps use port 8080. With Java 17 installed, run `.\mvnw.cmd spring-boot:run` on Windows or `./mvnw spring-boot:run` on macOS or Linux.

Open [Swagger UI](http://localhost:8080/swagger-ui/index.html) to try the five endpoints. You can also run the [Postman collection](Products.postman_collection.json) on a fresh start. Restarting the app clears the database.

![Product endpoints in Swagger UI](screenshots/overview.png)

## What I tested

I started with an empty list and sent five POST requests to `/api/v1/products`. The first body was `{"name":"one"}`. The server returned `201 Created` with ID 1. I checked that product in the browser, Swagger and Postman.

I then changed product 2 from `two` to `twoAfterUpdate` with PUT and used GET to check that the ID stayed the same. Deleting product 4 returned `204 No Content`. After that, GET, PUT and DELETE for ID 4 all returned `404`.

To check the changes directly, I opened the [H2 console](http://localhost:8080/console/) with `jdbc:h2:mem:testdb`, user `sa` and a blank password. I ran `SELECT * FROM PRODUCTS ORDER BY ID;`. The updated name is in row 2 and ID 4 is gone.

![H2 showing products 1, 2, 3 and 5 after the update and deletion](screenshots/deleted.png)

## How a request works

For POST, Spring reads the JSON into a `ProductRequest`. The service uses the mapper to create a `Product`, saves it through the repository and returns the saved ID and name in a `ProductResponse`.

For `GET /api/v1/products/1`, the controller takes the ID from the URL and passes it to the service. The service calls `findById`. If the product exists, the mapper converts it to a response. Otherwise, the exception handler returns a 404 with a message. For GET all, the service maps each product in the list, so an empty database returns `[]`.

## Why is ProductRepository empty?

`ProductRepository` extends `JpaRepository<Product, Long>`, so Java already knows the methods `save`, `findById`, `findAll` and `deleteById`. Spring Data creates a proxy at startup and injects it into the service. The proxy delegates those calls to the standard JPA repository implementation, and Hibernate runs the SQL against H2.
