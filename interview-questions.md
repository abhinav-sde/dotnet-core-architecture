# .NET Architecture Interview Questions & Answers

This guide covers essential .NET architecture patterns and concepts, ranging from traditional layered structures to modern microservices and serverless designs.

## Table of Contents

| No. | Question |
| --- | :--- |
| **I** | **Layered Architecture (N-Tier)** |
| 1 | [What is N-Tier Architecture and what are its standard layers?](#1-what-is-n-tier-architecture-and-what-are-its-standard-layers) |
| 2 | [What are the common pitfalls of Layered Architecture (e.g., "shared database" dependency)?](#2-what-are-the-common-pitfalls-of-layered-architecture) |
| **II** | **Clean Architecture** |
| 3 | [What is Clean Architecture and what is the "Dependency Rule"?](#3-what-is-clean-architecture-and-what-is-the-dependency-rule) |
| 4 | [How does Clean Architecture differ from N-Tier Architecture?](#4-how-does-clean-architecture-differ-from-n-tier-architecture) |
| **III** | **Onion Architecture** |
| 5 | [Explain the core philosophy of Onion Architecture.](#5-explain-the-core-philosophy-of-onion-architecture) |
| 6 | [What resides in the "Core" or center of the Onion?](#6-what-resides-in-the-core-or-center-of-the-onion) |
| **IV** | **Hexagonal Architecture (Ports & Adapters)** |
| 7 | [What is Hexagonal Architecture and what problem does it solve?](#7-what-is-hexagonal-architecture-and-what-problem-does-it-solve) |
| 8 | [Explain the concepts of "Ports" and "Adapters".](#8-explain-the-concepts-of-ports-and-adapters) |
| **V** | **CQRS (Command Query Responsibility Segregation)** |
| 9 | [What is CQRS and when should you use it?](#9-what-is-cqrs-and-when-should-you-use-it) |
| 10 | [What is the difference between specific database-per-model vs. logical separation in CQRS?](#10-what-is-the-difference-between-specific-database-per-model-vs-logical-separation-in-cqrs) |
| **VI** | **Vertical Slice Architecture** |
| 11 | [What is Vertical Slice Architecture and how does it contrast with Layered Architecture?](#11-what-is-vertical-slice-architecture-and-how-does-it-contrast-with-layered-architecture) |
| 12 | [How do you handle shared code handling in Vertical Slices?](#12-how-do-you-handle-shared-code-handling-in-vertical-slices) |
| **VII** | **Domain-Driven Design (DDD)** |
| 13 | [Define "Ubiquitous Language" and "Bounded Context".](#13-define-ubiquitous-language-and-bounded-context) |
| 14 | [What is an Aggregate Root and why is it important?](#14-what-is-an-aggregate-root-and-why-is-it-important) |
| **VIII** | **Modular Monolith Architecture** |
| 15 | [What is a Modular Monolith and how does it differ from a traditional Monolith?](#15-what-is-a-modular-monolith-and-how-does-it-differ-from-a-traditional-monolith) |
| 16 | [How do modules communicate in a Modular Monolith?](#16-how-do-modules-communicate-in-a-modular-monolith) |
| **IX** | **Microservices Architecture** |
| 17 | [What are the key characteristics of Microservices Architecture?](#17-what-are-the-key-characteristics-of-microservices-architecture) |
| 18 | [How do you handle distributed transactions in Microservices (Saga Pattern)?](#18-how-do-you-handle-distributed-transactions-in-microservices-saga-pattern) |
| **X** | **Plugin Architecture** |
| 19 | [What is Plugin Architecture and what are its main benefits?](#19-what-is-plugin-architecture-and-what-are-its-main-benefits) |
| **XI** | **Event-Driven Architecture (EDA)** |
| 20 | [What is Event-Driven Architecture and what are the Producer/Consumer roles?](#20-what-is-event-driven-architecture-and-what-are-the-producerconsumer-roles) |
| 21 | [Differentiate between a Message Queue and an Event Bus.](#21-differentiate-between-a-message-queue-and-an-event-bus) |
| **XII** | **Serverless Architecture** |
| 22 | [What are the pros and cons of Serverless Architecture (e.g., Azure Functions)?](#22-what-are-the-pros-and-cons-of-serverless-architecture) |
| **XIII** | **API Gateway + BFF** |
| 23 | [What is the role of an API Gateway?](#23-what-is-the-role-of-an-api-gateway) |
| 24 | [What is the Backend for Frontend (BFF) pattern?](#24-what-is-the-backend-for-frontend-bff-pattern) |

---

## 1. What is N-Tier Architecture and what are its standard layers?

**Answer:**
N-Tier (usually 3-Tier) architecture separates an application into logical and physical layers, promoting separation of concerns.
*   **Presentation Layer (UI):** Handling user interaction and display.
*   **Business Logic Layer (BLL):** implementing core business rules and calculations.
*   **Data Access Layer (DAL):** communicating with the database or data stores.
*   **Database Layer:** The physical data server.

Ideally, each layer only communicates with the layer directly below it.

[Back to Top](#table-of-contents)

---

## 2. What are the common pitfalls of Layered Architecture?

**Answer:**
*   **Tight Coupling / Transitive Dependencies:** Changes in the Database schema often bubble up through the DAL and BLL to the UI.
*   **Anemic Domain Model:** Business logic often leaks into services, leaving domain entities as mere data holders (getters/setters) without behavior.
*   **Performance Overhead:** Passing data through multiple layers (UI -> BLL -> DAL -> DB) can introduce latency if not managed well.

[Back to Top](#table-of-contents)

---

## 3. What is Clean Architecture and what is the "Dependency Rule"?

**Answer:**
Clean Architecture (promoted by Robert C. Martin) is a design philosophy that places the **Domain/Business Logic** at the center of the system, independent of frameworks, databases, or UIs.

**The Dependency Rule:**
Source code dependencies must **only point inward**, towards higher-level policies.
*   **Inner Circle:** Entities (Enterprise Business Rules).
*   **Use Cases:** Application Business Rules.
*   **Interface Adapters:** Controllers, Gateways, Presenters.
*   **Outer Circle:** Frameworks, Drivers, Database, UI.

The core (Entities/Use Cases) knows **nothing** about the outer layers (DB, Web).

[Back to Top](#table-of-contents)

---

## 4. How does Clean Architecture differ from N-Tier Architecture?

**Answer:**
*   **Direction of Dependencies:** In N-Tier, dependencies usually flow **down** (UI -> BLL -> DAL -> Database), making the Database the core dependency. In Clean Architecture, dependencies flow **inward** (Database -> Adapters -> Use Cases -> Entities), making the **Domain** the core.
*   **Testability:** Clean Architecture is highly testable because the core logic doesn't depend on the database or UI.
*   **Flexibility:** You can swap out the database or UI framework in Clean Architecture with minimal impact on business logic.

[Back to Top](#table-of-contents)

---

## 5. Explain the core philosophy of Onion Architecture.

**Answer:**
Proposed by Jeffrey Palermo, Onion Architecture is very similar to Clean Architecture. Key principles:
*   The application is built around an independent object model (Domain).
*   Inner layers define interfaces; outer layers implement them.
*   **Dependency Inversion:** Use Dependency Injection to provide implementations (like Repositories) to the core at runtime.
*   The infrastructure (Database, File System) is an external detail, not the foundation.

[Back to Top](#table-of-contents)

---

## 6. What resides in the "Core" or center of the Onion?

**Answer:**
The Core consists of:
*   **Domain Entities:** Classes representing business objects and behavior.
*   **Repository Interfaces:** Contracts defining how data is accessed (but not *how* it is stored).
*   **Domain Services:** Logic that spans multiple entities.

It contains **pure C# (or language-specific) code** with no references to external libraries like Entity Framework or HTTP adapters.

[Back to Top](#table-of-contents)

---

## 7. What is Hexagonal Architecture and what problem does it solve?

**Answer:**
Also known as **Ports and Adapters** (Alistair Cockburn), it aims to allow an application to be essentially driven by users, programs, automated tests, or batch scripts, and to be developed and tested in isolation from its eventual run-time devices and databases.

It solves the problem of business logic accidentally leaking into UI code or becoming dependent on database details.

[Back to Top](#table-of-contents)

---

## 8. Explain the concepts of "Ports" and "Adapters".

**Answer:**
*   **Ports:** Interfaces defined by the core application.
    *   **Primary (Driving) Ports:** How the outside world talks *to* the app (e.g., `IUserService`).
    *   **Secondary (Driven) Ports:** How the app talks *out* to the world (e.g., `IUserRepository`, `IEmailSender`).
*   **Adapters:** Implementations of these ports.
    *   **Primary Adapters:** REST Controllers, Console Apps, Test Runners.
    *   **Secondary Adapters:** SQL Repository, SMTP Client, Third-party API Client.

[Back to Top](#table-of-contents)

---

## 9. What is CQRS and when should you use it?

**Answer:**
**Command Query Responsibility Segregation** separates read and write operations into different models.
*   **Command:** Mutates state. Returns void (usually). "Do something."
*   **Query:** Reads state. Returns data. Does not mutate state.

**Use it when:**
*   You have high read/write disparity (e.g., 1000 reads for every 1 write).
*   The read model needs to be denormalized or optimized differently than the write model.
*   You have complex business logic on writes but simple reads.
*   **Don't** use it for simple CRUD apps; it adds unnecessary complexity.

[Back to Top](#table-of-contents)

---

## 10. What is the difference between specific database-per-model vs. logical separation in CQRS?

**Answer:**
*   **Logical Separation:** Using the *same* database but different classes/objects for Reads (DTOs) and Writes (Domain Entities). This is the simplest form of CQRS.
*   **Physical Separation:** Using *different* databases (e.g., SQL for Writes, generic NoSQL or Read-Optimized Views for Reads). This requires **synchronization** (usually via events) and introduces **Eventual Consistency**.

[Back to Top](#table-of-contents)

---

## 11. What is Vertical Slice Architecture and how does it contrast with Layered Architecture?

**Answer:**
Vertical Slice Architecture (popularized by Jimmy Bogard) organizes code by **Features** rather than **Technical Layers**.
*   **Layered:** "Controllers" folder, "Services" folder, "Repositories" folder. To change one feature, you touch 3+ files in different places.
*   **Vertical Slice:** "Features/AddToCart" folder containing the Controller, Command, Handler, and Data access logic for that specific feature together.

It minimizes coupling *between* features. Each slice can decide its own internal complexity (e.g., one slice puts SQL in the controller, another uses a full Domain Model).

[Back to Top](#table-of-contents)

---

## 12. How do you handle shared code handling in Vertical Slices?

**Answer:**
Shared code (logging, validation pipelines, common utilities) is handled via **Cross-Cutting Concerns** (Middleware, MediatR Behaviors, Filters).
Domain entities can still be shared if necessary, but the logic specific to a use case stays within the slice. If multiple slices need the exact same complex logic, it can be refactored into a shared Domain Service, but "Don't Repeat Yourself" (DRY) is applied pragmatically—duplication is often better than wrong abstractions.

[Back to Top](#table-of-contents)

---

## 13. Define "Ubiquitous Language" and "Bounded Context".

**Answer:**
*   **Ubiquitous Language:** A common, rigorous language shared by developers and domain experts. The code (class names, methods) should match the spoken language of the business (e.g., "PlaceOrder", not "InsertOrderRow").
*   **Bounded Context:** A clear boundary within which a specific domain model is defined and applicable. The term "Customer" might mean something different in the "Sales Context" vs. the "Support Context".

[Back to Top](#table-of-contents)

---

## 14. What is an Aggregate Root and why is it important?

**Answer:**
An **Aggregate** is a cluster of domain objects that can be treated as a single unit.
The **Aggregate Root** is the only entity inside this cluster that other objects are allowed to reference directly.
*   **Consistency:** The Root is responsible for maintaining the consistency and invariants of the entire cluster.
*   **Transaction Boundary:** Typically, a transaction updates one whole aggregate.

Example: `Order` is the Root. `OrderItem` is a child. You cannot retrieve or modify an `OrderItem` without going through the `Order`.

[Back to Top](#table-of-contents)

---

## 15. What is a Modular Monolith and how does it differ from a traditional Monolith?

**Answer:**
A **Modular Monolith** is a single deployable unit (like a regular Monolith) but strictly structured into independent modules (similar to Microservices) internally.
*   **Traditional Monolith:** Spaghetti code, high coupling, one big database everyone touches.
*   **Modular Monolith:** Defined boundaries (Modules). Module A cannot call Module B's internal classes; it must use a public API/Contract. Data for Module A is logically (or physically) separated from Module B.

It offers the simplicity of a Monolith (easy deployment, debugging) with the maintainability of Microservices.

[Back to Top](#table-of-contents)

---

## 16. How do modules communicate in a Modular Monolith?

**Answer:**
*   **Synchronous:** Method calls via public interfaces (In-Process).
*   **Asynchronous:** In-memory integration events (e.g., MediatR Notifications) to decouple side effects.
*   **Data:** Modules should NOT query each other's tables directly. They should ask for data via the module's public API.

[Back to Top](#table-of-contents)

---

## 17. What are the key characteristics of Microservices Architecture?

**Answer:**
*   **Independently Deployable:** You can deploy Service A without deploying Service B.
*   **Decentralized Data:** Each service owns its database. No shared databases.
*   **Technology Agnostic:** Service A can be .NET/SQL, Service B can be Node/Mongo.
*   **Organized around Business Capabilities:** Not technical layers.
*   **Smart Endpoints and Dumb Pipes:** Logic is in the services, not the message bus.

[Back to Top](#table-of-contents)

---

## 18. How do you handle distributed transactions in Microservices (Saga Pattern)?

**Answer:**
Since you can't have a single ACID transaction across multiple databases/services, you use **Sagas**:
*   **Sequence of local transactions:** Each service performs its transaction and publishes an event.
*   **Compensating Actions:** If one step fails, the Saga executes "undo" operations (compensating transactions) for the steps that already succeeded to return the system to a consistent state.
    *   **Choreography:** Services listen to events and decide what to do (decentralized).
    *   **Orchestration:** A central coordinator tells services what to do (centralized).

[Back to Top](#table-of-contents)

---

## 19. What is Plugin Architecture and what are its main benefits?

**Answer:**
Also known as **Microkernel Architecture**. It consists of a Core System (Microkernel) and independent Plug-in modules.
*   The Core contains the minimal logic to run and managing plugins.
*   Plugins contain specific features and custom logic.

**Benefits:** Extensibility. You can add features to an application without recompiling or redeploying the core system. Used in IDEs (VS Code), CMSs, and customizable Product implementations.

[Back to Top](#table-of-contents)

---

## 20. What is Event-Driven Architecture and what are the Producer/Consumer roles?

**Answer:**
An architecture coupled by **Events** (something that happened) rather than Requests (do this).
*   **Producer:** Detects an event and sends a message (e.g., "OrderPlaced"). It doesn't know who listens.
*   **Consumer:** Subscribes to events it cares about and processes them.
*   **Broker:** The middleware (RabbitMQ, Azure Service Bus, Kafka) that transports messages.

This creates highly decoupled systems where producers and consumers don't need to know about each other.

[Back to Top](#table-of-contents)

---

## 21. Differentiate between a Message Queue and an Event Bus.

**Answer:**
*   **Message Queue (Point-to-Point):** A message is sent to a queue and processed by **one** consumer. Used for command processing / load balancing. (One-to-One).
*   **Event Bus (Publish/Subscribe):** An event is published and can be received by **multiple** subscribers. Used for notifying the system that something happened. (One-to-Many).

[Back to Top](#table-of-contents)

---

## 22. What are the pros and cons of Serverless Architecture?

**Answer:**
**Pros:**
*   **No Infrastructure Management:** Cloud provider handles OS, patching, scaling.
*   **Cost:** Pay only for execution time (often cheaper for bursty workloads).
*   **Automatic Scaling:** Scales to zero or thousands of instances instantly.

**Cons:**
*   **Cold Starts:** Latency when a function runs for the first time after being idle.
*   **Vendor Lock-in:** Hard to move from Azure Functions to AWS Lambda.
*   **Monitoring/Debugging:** Can be harder to trace requests across many distributed functions.
*   **State:** Functions are stateless; managing state requires external storage.

[Back to Top](#table-of-contents)

---

## 23. What is the role of an API Gateway?

**Answer:**
An API Gateway sits between clients and backend services.
*   **Routing:** Directs requests to the correct service.
*   **Aggregation:** Combines results from multiple services into one response.
*   **Cross-Cutting Concerns:** Handles Auth/AuthZ, SSL termination, Rate Limiting, Caching, Logging, and CORS in one place, offloading this burden from individual microservices.

[Back to Top](#table-of-contents)

---

## 24. What is the Backend for Frontend (BFF) pattern?

**Answer:**
Instead of one general-purpose API Gateway for all clients, BFF creates a **separate backend service** for each specific frontend experience.
*   `Mobile BFF`: Optimized for mobile (smaller payloads, less chatty).
*   `Web BFF`: Optimized for desktop web.
*   `Public API BFF`: For 3rd party integrators.

This prevents the "General Purpose API" from becoming a bottleneck or a bloatware that tries to satisfy everyone poorly.

[Back to Top](#table-of-contents)
