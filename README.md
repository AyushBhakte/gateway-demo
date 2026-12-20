# Gateway-Demo (2-Project Beginner Microservices Example)

This folder contains **two separate Spring Boot projects** based on the beginner Spring Cloud Gateway notes (no Eureka Server, no database, no authentication):

```text
Gateway-Demo/
|-- gateway-service/   (port 8080 - API Gateway, reactive WebFlux)
|-- user-service/      (port 8091 - Backend REST service)
```

> **Note:** The original notes included a third project (`product-service` on port `8082`). As requested, only **two** projects were created here: `gateway-service` and `user-service`. Route 2 (`/products/**`) was omitted from `gateway-service/src/main/resources/application.properties` so there is no dead route pointing to a missing service.

---

## Versions Used

- **Spring Boot:** `3.4.5`
- **Spring Cloud:** `2024.0.1`
- **Java target version:** `17` (`<java.version>17</java.version>`)

---

## What You Need to Install (or Already Have)

For this beginner microservices demo, you do **not** need Docker, Eureka Server, MySQL/PostgreSQL, Redis, Kafka, or any cloud account. You only need:

1. **JDK 17 or later** (LTS recommended: **JDK 17** or **JDK 21**)
   - On this PC, `C:\Program Files\Java\jdk-25.0.2` is already installed.
   - If you ever hit compatibility errors with older Spring/Maven plugins, install **Eclipse Temurin JDK 17 or 21** from https://adoptium.net/ and set `JAVA_HOME` to it.
2. **Apache Maven**
   - `mvn` is not currently installed on your global Windows `PATH`.
   - However, this workspace already includes portable Maven 3.9.9 at:
     `C:\Wine Shop\.tools\apache-maven-3.9.9\bin\mvn.cmd`
   - Optional: install Maven globally (`winget install Apache.Maven` or download from https://maven.apache.org/download.cgi) and add its `bin` folder to `PATH`.
3. **An IDE (optional, makes running/debugging easier)**
   - Spring Tool Suite (STS), IntelliJ IDEA, or VS Code with **Extension Pack for Java** and **Spring Boot Extension Pack**.
4. **A browser or Postman** (for testing `GET` requests).

---

## How to Run Both Services

You must run **both** projects at the same time in **two separate terminals** (or two IDE Run configurations). Start `user-service` first, then `gateway-service`.

### Terminal 1: Start `user-service` (port 8091)

```powershell
$env:JAVA_HOME = "C:\Program Files\Java\jdk-25.0.2"
cd "C:\Gateway-Demo\user-service"
& "c:\Wine Shop\.tools\apache-maven-3.9.9\bin\mvn.cmd" spring-boot:run
```

Wait until you see:
`Tomcat started on port 8091`

### Terminal 2: Start `gateway-service` (port 8080)

Open a **new** PowerShell window and run:

```powershell
$env:JAVA_HOME = "C:\Program Files\Java\jdk-25.0.2"
cd "C:\Gateway-Demo\gateway-service"
& "c:\Wine Shop\.tools\apache-maven-3.9.9\bin\mvn.cmd" spring-boot:run
```

Wait until you see:
`Netty started on port 8080`

> The **first** time you run each project, Maven will download Spring Boot 3.4.5 and Spring Cloud 2024.0.1 libraries from the internet (requires internet access). Later runs are much faster.

> **Port `8080` note:** On this machine, port `8080` was already in use during testing (for example, by another running service such as Wine Shop backend). If `gateway-service` says `Port 8080 was already in use`, either stop the other app using `8080` or start the gateway on another port like `8090`:
>
> ```powershell
> $env:JAVA_HOME = "C:\Program Files\Java\jdk-25.0.2"
> cd "C:\Gateway-Demo\gateway-service"
> & "c:\Wine Shop\.tools\apache-maven-3.9.9\bin\mvn.cmd" spring-boot:run "-Dspring-boot.run.arguments=--server.port=8090"
> ```
> Then test `http://localhost:8090/users` instead of `http://localhost:8080/users`.

### Running from an IDE (STS / IntelliJ / Eclipse)

1. Import `C:\Gateway-Demo\user-service` as a **Maven Project** (separate project).
2. Import `C:\Gateway-Demo\gateway-service` as a **Maven Project** (separate project).
3. Run `UserServiceApplication.java` (port `8091`).
4. Run `GatewayServiceApplication.java` (port `8080`).

---

## How to Test

Open your browser or Postman and test:

| Method | URL | Expected Response |
| ------ | --- | ----------------- |
| `GET` | `http://localhost:8080/users` | `Welcome to User Service` |
| `GET` | `http://localhost:8091/users` | `Welcome to User Service` (direct to backend, bypassing gateway) |

When you request `http://localhost:8080/users`, the request hits **Gateway Service** (`8080`), matches the `Path=/users/**` rule, and is forwarded to **User Service** (`8091`).

---

## Common Errors and Fixes

| Problem | Fix |
| ------- | --- |
| `Connection refused` on `/users` | Make sure `user-service` is running on port `8091`. |
| `404 Not Found` | Check `@GetMapping("/users")` in `UserController.java` and `Path=/users/**` in `gateway-service/src/main/resources/application.properties`. |
| `Port 8080 or 8091 already in use` | Stop the other app using that port, or change `server.port` in `application.properties` (if you change `user-service`'s port, update `uri=http://localhost:<new-port>` in `gateway-service` too). |
| `JAVA_HOME` error or `mvn` not recognized | Use the exact PowerShell lines above, or set `JAVA_HOME` and add Maven's `bin` folder to Windows Environment Variables. |
| Gateway fails to start (Web/MVC conflict) | Do **not** add `spring-boot-starter-web` to `gateway-service/pom.xml`. Only `spring-cloud-starter-gateway` should be there. |

---

## Adding `product-service` Later (Optional)

If your class later requires the third project, create `Gateway-Demo/product-service` on port `8082` and add these lines back to `gateway-service/src/main/resources/application.properties`:

```properties
# Route 2: Product Service
spring.cloud.gateway.routes[1].id=product-service
spring.cloud.gateway.routes[1].uri=http://localhost:8082
spring.cloud.gateway.routes[1].predicates[0]=Path=/products/**
```
