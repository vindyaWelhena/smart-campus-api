## Report - Answers to the questions from the course-work specification

## Part 1: Service Architecture & Setup 

## Qs 1.1 
By default, JAX-RS creates a new instance of a resource class for every incoming HTTP request. This is known as the per-request lifecycle. Each request gets its own fresh object, which means any instance variables would be reset between requests.

This has a critical implication for managing in-memory data. If data were stored as instance variables inside the resource class, it would be lost after every single request since a new instance is created each time. To prevent this, the data must be stored outside the resource class in a shared location that persists across requests.

In this project, all data is stored in the `DataStore` class using static `ConcurrentHashMap` fields. Because the maps are static, they belong to the class itself rather than any instance, meaning they persist in memory for the entire lifetime of the application. `ConcurrentHashMap` is used instead of a regular `HashMap` to prevent race conditions when multiple requests try to read or write data simultaneously.

## Qs 1.2
Hypermedia as the Engine of Application State (HATEOAS) is the principle that API responses should include links to related resources and available actions, rather than just returning raw data. For example, when a client fetches a room, the response might include links to its sensors, a link to delete the room, and a link back to the rooms collection.

This benefits client developers in several ways. First, clients do not need to hardcode URLs — they can discover available actions dynamically from the responses themselves. Second, if the API changes its URL structure, clients that follow links rather than hardcoding paths will continue to work without modification. Third, it reduces the dependency on external documentation since the API itself guides the client through available interactions. This makes the API self-documenting and more resilient to change.


## Part 2 — Room Management

## Qs 2.1 
Returning only IDs is more bandwidth-efficient since less data is transferred over the network. However, the client must then make additional requests to fetch the full details of each room, which increases the number of round trips and adds latency.

Returning full room objects transfers more data in a single response but is more convenient for the client since all the information is immediately available without further requests. This approach is better when clients consistently need the full details of every room in the list.

The right choice depends on the use case. For a dashboard that only needs room names and IDs, returning only IDs is sufficient. For a page that displays full room details, returning full objects avoids unnecessary extra requests.

## Qs 2.2 
Yes, the DELETE operation is idempotent in this implementation. Idempotency means that making the same request multiple times produces the same result as making it once.

In this API, the first DELETE request for a room removes it from the DataStore and returns 200 OK. If the same DELETE request is sent again, the room no longer exists in the DataStore, so the API returns 404 Not Found. The server state is the same after both calls — the room does not exist. The response code differs between the first and subsequent calls, but the state of the server remains consistent, which satisfies the definition of idempotency in REST.


## Part 3 — Sensor Operations & Linking

## Qs 3.1
When a POST endpoint is annotated with `@Consumes(MediaType.APPLICATION_JSON)`, JAX-RS will only accept requests where the `Content-Type` header is set to `application/json`. If a client sends data with a different content type, such as `text/plain` or `application/xml`, JAX-RS will reject the request before it even reaches the resource method and return an HTTP 415 Unsupported Media Type response. This is handled automatically by the JAX-RS runtime, which checks the incoming content type against what the endpoint declares it can consume.

## Qs 3.2
Using a query parameter such as `/api/v1/sensors?type=CO2` is superior to a path-based approach like `/api/v1/sensors/type/CO2` for several reasons.

Query parameters are semantically designed for filtering, searching, and optional modifications of a collection. They make it clear that the type is a filter criterion rather than a resource identifier. Path parameters, on the other hand, are meant to identify a specific resource uniquely.

Query parameters are also more flexible — multiple filters can be combined easily, such as `?type=CO2&status=ACTIVE`, whereas nesting multiple filters in a path becomes awkward and hard to read. Additionally, the base URL `/api/v1/sensors` still returns all sensors when no query parameter is provided, which is the expected behaviour for a collection endpoint.


## Part 4 — Deep Nesting with Sub-Resources

## Qs 4.1
The Sub-Resource Locator pattern allows a resource class to delegate handling of a sub-path to a separate dedicated class. In this project, `SensorResource` delegates requests to `/{sensorId}/readings` to a separate `SensorReadingResource` class.

This approach has several architectural benefits. First, it promotes separation of concerns — each class has a single responsibility. `SensorResource` handles sensor-level operations while `SensorReadingResource` handles reading-level operations. Second, it keeps individual classes smaller and more manageable, making the codebase easier to understand and maintain. Third, it allows each sub-resource class to be developed, tested, and modified independently without affecting the parent resource. In large APIs with many nested resources, this pattern prevents any single controller class from becoming unmanageably large.


## Part 5 — Advanced Error Handling, Exception Mapping & Logging

## Qs 5.2
A 404 Not Found response means the requested URL endpoint does not exist on the server. In the case of posting a sensor with a non-existent roomId, the endpoint `/api/v1/sensors` absolutely exists and is reachable — so a 404 would be misleading.

The actual problem is that the JSON payload is syntactically valid but semantically invalid — it references a roomId that does not exist in the system. HTTP 422 Unprocessable Entity is specifically designed for this scenario: the request was well-formed and understood by the server, but it could not be processed because of a logical error in the content. Using 422 gives the client a much clearer signal that the problem is with the data they submitted rather than the URL they used.

## Qs 5.4
Exposing raw Java stack traces to external clients is a serious security risk for several reasons. Stack traces reveal the internal structure of the application including package names, class names, method names, and line numbers. An attacker can use this information to identify the frameworks and libraries being used and look up known vulnerabilities for those specific versions.

Stack traces can also reveal the application's logic flow, making it easier to craft targeted attacks such as injection attacks or targeted exploitation of specific methods. Furthermore, error messages in stack traces sometimes include sensitive data such as database connection strings, file paths, or configuration details.

By implementing a global exception mapper that catches all unexpected errors and returns a generic 500 response, the API ensures that no internal details are ever leaked to external consumers, significantly reducing the attack surface.

## Qs 5.5
Using JAX-RS filters for logging is superior to manual logging in every method for several reasons. First, it follows the DRY (Don't Repeat Yourself) principle — the logging logic is written once in the filter and automatically applied to every request and response without touching individual resource methods. Second, if the logging format needs to change, only the filter needs to be updated rather than every method across every resource class. Third, resource methods remain focused on their business logic and are not cluttered with cross-cutting concerns. Fourth, filters are applied consistently — there is no risk of accidentally forgetting to add logging to a new endpoint. This approach makes the codebase cleaner, more maintainable, and easier to extend.


